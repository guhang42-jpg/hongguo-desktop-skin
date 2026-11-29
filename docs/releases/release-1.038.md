# v1.038 —— 网络被指到假地址时自己绕开，分集失联时换一条源

发版日期：2026-11-29
上一版：[v1.037](release-1.037.md)

## 一句话

这版不碰界面、不碰取流主线，只补两个此前只能干瞪眼的死角：**DNS 被解析成假地址**，和**core 的分集接口偶发 EOF**。

## 两个毛病，各自独立

11-28 晚上点后面的集，界面报：

```
分集获取失败：Get "https://hongguoduanju.com/detail?series_id=7708957509595188286": EOF
```

同一时间取流时快时慢。查下来是两件不相干的事：

1. **DNS**：本机把 `hongguoduanju.com` 解析到 `198.18.3.53`，过一会儿又跳 `198.18.0.10` —— 这是 Fake-IP 池的地址，不是真服务器。真实 CDN 是 `36.110.141.x / 220.181.136.x`。机器上没有 TUN 网卡、也没有接管本机流量的代理，假地址是路由器那层的 DNS 分流给的。实测直连真 IP `0.52 秒 / HTTP 200`，走假地址 `3.3–4.8 秒`甚至超时。
2. **分集接口**：core 的 `series/detail` 偶尔整条失联（EOF 是 TCP 层直接断了，不是返回错误码）。

## 改法一：解析改成三层（`helper/hg_serve.py`）

```
系统解析
  └─ 结果里只要有一个真地址 → 直接用（老行为，不动）
  └─ 全是 198.18.0.0/15、fc00::/18、::ffff:198.18.x 这类假地址，或干脆抛 gaierror
       → 清空这批结果，改走加密 DNS
            ├─ https://223.5.5.5/resolve
            └─ https://1.1.1.1/dns-query      （两个端点线程竞速，先到的算）
            参数：3.5 秒超时 / Accept: application/dns-json / TTL 上限 60 秒 / 缓存 256 条
       → 还是不行，才落到内置的固定 IP 表（第三级兜底，保留未删）
```

思路照 [`jackotom/hongguo-drama`](https://github.com/jackotom/hongguo-drama) v8.5 的 `src/native/web-media-guard.js`（它的 `resolvePublicAddresses()` 同样是 `Promise.any` 竞速两个 DoH 端点、TTL 60 秒、缓存 256 条），但**只替换本进程的 `getaddrinfo`**：不改系统 DNS、不改 hosts、不改路由、不装驱动。

验证：

| 检查 | 结果 |
|---|---|
| `fake_or_private('198.18.3.53')` | `True` |
| `fake_or_private('127.0.0.1')` | `False`（本机地址放行） |
| `fake_or_private('36.110.141.32')` | `False` |
| `_doh_resolve('hongguoduanju.com')` | `1.71.154.101 / 220.181.165.170 / 219.144.78.x` |
| 真机 `getaddrinfo` | 打出「全是假地址，改走 DoH」，解析到 `1.71.154.101` |
| 同一集取流字节数（改前 / 改后） | `4,077,207 B` / `4,077,207 B`（一致） |

## 改法二：分集多一条源（`ohg.exe`）

引入社区匿名 SDK [`beilunyang/openhongguo`](https://github.com/beilunyang/openhongguo) 的 CLI（`v0.4.1`，**Apache-2.0**，README 明写「用匿名设备发送所有请求，不需要登录」）。

- `helper/ohg.exe`（6,498,816 B）+ `helper/openhongguo-LICENSE.txt`
- helper 新增 `series_lookup(sid)`：`ohg info` + `ohg episodes` 合成 detail，字段形状与 core 对齐（`series_id / title / intro / cover / episode_count / accessible_episode_cnt / vid / vid_list / episodes[]`，另加 `source: "openhongguo"`）
- 外壳新增 `GET /hgseries?sid=`：把 helper 整理好的 detail **原样透传**给前端，不做二次 JSON 解析（省转义坑）
- 前端 `openDetail`：core 的 `series/detail` 失败时先问这条，补上了照常渲染，抽屉右上角标「共 N 集 · 社区源」

实测（series `7708957509595188286`，116 集）：

| 环节 | 结果 |
|---|---|
| `ohg episodes <sid> --json`（CLI 直测） | 723 ms / 53,246 B |
| helper 内部 `series_lookup` | **783 ms**，`episode_count=116`、`vid_list` 116 个 |
| 经外壳 `/hgseries` 往返 | **1,167 ms** / `HTTP 200` / 11,751 B |
| 前三个片号 | `7708957516905843736 / 7708957517115575320 / 7708957518306741272` |
| 末集片号 | `7709892633505614873` |

集数与每集片号和 core 给的完全一致，不是另一套编号。

## 顺手修的一个编码坑

helper 的 `sys.stdout` 是 UTF-8，外壳的 `ProcessStartInfo` 没显式指定 `StandardOutputEncoding`，于是按系统默认（GBK）去解 —— 分集兜底回来的标题变成 `搴囨姢鏉戝簞…` 这种乱码。现在显式按 UTF-8 读（`StandardOutputEncoding` / `StandardErrorEncoding`），标题、简介正常。

## 边界（没有变的东西）

- 社区源**只补分集列表**，不参与取流。播放仍是三条路：1080P 助手 → core → 官网页兜底。
- 两条分集源都失败时才报一句，并把两边原因一起写出来（能分清「这集没公开」还是网络问题）。
- 轻量版没有 `helper/`，兜底那条会明说「没有 1080P 助手，补不了分集」，不会假装在等 —— 实测 lite 包 `/hgseries` 回 `404 {"ok":false,"error":"no_helper"}`。
- DoH 只在「系统解析全为假地址或失败」时才触发，正常网络下不多花一个请求。

## 包

| 包 | 体积 | SHA256 |
|---|---|---|
| 轻量版 `hongguo-skin-1.038-win64.zip` | 7,000,359 B | `DB8ED920B48A7F520A019EE6A27E68E2750D075C7D55CC2C3323C6A240FA4DA2` |
| 高清版 `hongguo-skin-1.038-win64-hd.zip` | 68,782,338 B | `5489476937114806E5B7B25D77F24FD6FC25F99EB6299EC873D40E378DC7158C` |

烟测：lite 包解压到干净目录、`--dbg` 启动，10 秒内界面起、片源代理端口就位、`/hgseries` 如预期回 `no_helper`。
