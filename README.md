# ACL4SSR_Private

更新时间：2026-12-17 14:59:47 UTC

- `ACL4SSR_Online_Full.ini`：SubConverter 完整分流配置；`_CN.ini` 使用 CNB 规则地址。
- `Clash/GeneralClashConfig.yml`：共享基础模板；`Clash/pref.ini`：SubConverter 本地配置示例。
- 适配 [FlClash 0.9.6](https://github.com/concord-net/FlClash/releases/tag/v0.9.6) 的 Concord 核心，同时保留 Mihomo 兼容性。共享模板使用标准策略组，未启用仅 Concord 支持的功能；Stash 的 `url-rewrite` 仅保留为注释示例。
- 所有策略组测速统一使用 `https://cp.cloudflare.com/generate_204`。
- Xboard 使用数据库中的订阅模板；仓库更新不会自动覆盖其后台模板。

`master` 分支推送后，由 GitHub Actions 同步到 [CNB](https://cnb.cool/TomyJan/ACL4SSR_Private/-/tree/master)。
