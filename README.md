# LibreTV 源列表自动更新

每天自动重建 LibreTV 订阅内容（点播源 + 直播源），由 GitHub Actions 在云端跑，
源列表随社区更新自动换新。**不过滤成人源**——成人源全部保留，只打 `isAdult` 标记，
由 LibreTV 端决定是否过滤。

## 订阅地址

把下面这个地址填进 LibreTV 的订阅即可（24h 自动刷新）：

```
https://cdn.jsdelivr.net/gh/themonument/libretv_source@main/sources.json
```

> 国内访问备选（jsDelivr 有缓存，更新可能滞后一会儿，属正常）：
> - `https://raw.githubusercontent.com/themonument/libretv_source/main/sources.json`（直连，时通时不通）
> - `https://ghproxy.net/https://raw.githubusercontent.com/themonument/libretv_source/main/sources.json`（ghproxy 代理）

## 工作原理

```
GitHub Actions（每天 02:00 北京时间）
   → 拉社区最新源目录
   → 逐个实测「能不能搜到结果」（不是"接口活着"）
   → 成人源保留（打 isAdult 标记，不过滤）
   → 合并直播源 → 生成 sources.json + live.m3u 并提交
        ↓
LibreTV 订阅上面的 JSON → 每 24h 静默刷新 → 源列表自动更新
```

## 接进 LibreTV

LibreTV 部署时加一个环境变量 `DEFAULT_SUBSCRIPTIONS`（JSON 数组）：

```yaml
environment:
  - PASSWORD=${PASSWORD:?请设置 PASSWORD}
  - DEFAULT_SUBSCRIPTIONS=["https://cdn.jsdelivr.net/gh/themonument/libretv_source@main/sources.json"]
```

若用 `docker run` 直跑，加一行：

```bash
-e 'DEFAULT_SUBSCRIPTIONS=["https://cdn.jsdelivr.net/gh/themonument/libretv_source@main/sources.json"]'
```

此后：首次访问自动导入订阅里的源；超 24 小时启动时静默刷新；拉取失败保留上次数据、下次重试。

## 关于成人源

- 本仓库**默认不过滤成人源**，所有成人源保留并打上 `isAdult: true` 标记。
- LibreTV 端「开启成人过滤」时会自动跳过带标记的源；「关闭过滤」即可正常使用。
- 如将来想剔除，在 workflow 里设 `FILTER_ADULT: "1"`（或改 `build_sources.py` 默认值）。

## 手动触发 / 查看结果

- 仓库 → Actions → `update-sources` → Run workflow。
- 跑完 `sources.json` / `live.m3u` 会更新，Actions 的 Summary 里有本次实测出的源清单。

## 本地调试

```bash
python build_sources.py          # 生成 sources.json + live.m3u
SKIP_LIVE=1 python build_sources.py   # 只跑点播源，跳过直播源（更快）
```
