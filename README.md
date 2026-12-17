# ACL4SSR_Private

更新时间：2026-12-18 00:49:59 Asia/Singapore

- `ACL4SSR_Online_Full.ini`：SubConverter 完整分流配置；`_CN.ini` 使用 CNB 规则地址。
- `Clash/GeneralClashConfig.yml`：共享基础模板；`Clash/pref.ini`：SubConverter 本地配置示例。
- 适配 [FlClash 0.9.6](https://github.com/concord-net/FlClash/releases/tag/v0.9.6) 的 Concord 核心，同时保留 Mihomo 兼容性。共享模板使用标准策略组，未启用仅 Concord 支持的功能；Stash 的 `url-rewrite` 仅保留为注释示例。
- 所有策略组测速统一使用 `https://cp.cloudflare.com/generate_204`。
- Xboard 使用数据库中的订阅模板；仓库更新不会自动覆盖其后台模板。仅 Clash/ClashMeta 格式下发真实节点，其余格式仅发三条客户端使用提示。
- `Xboard/unsupported/` 保存精简提示模板。生产端同时在 `ClientController::doSubscribe()` 替换真实节点；升级 Xboard 时需保留该分支，单独清空模板不能阻止节点自动注入。

`master` 分支推送后，由 GitHub Actions 同步到 [CNB](https://cnb.cool/TomyJan/ACL4SSR_Private/-/tree/master)。

- 上游规则：[ACL4SSR/ACL4SSR](https://github.com/ACL4SSR/ACL4SSR)，同步至提交 [ecd741b](https://github.com/ACL4SSR/ACL4SSR/commit/ecd741b702ad91225cd83303f6854cc1a43dc696)；更新 Clash `.list` 规则，保留本仓库专有的 Bilibili 属地和 Tailscale 规则。
