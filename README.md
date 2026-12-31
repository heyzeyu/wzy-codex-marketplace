# WZY Codex Marketplace

Install seven open-source Codex plugins from their public GitHub repositories.
The marketplace and plugin downloads support anonymous HTTPS access. Each
plugin uses your own credentials for the services it connects to.

## Install

Register the marketplace once and list the available plugins.

```bash
codex plugin marketplace add https://github.com/heyzeyu/wzy-codex-marketplace.git --ref main
codex plugin list --marketplace wzy-codex-marketplace --available --json
```

Run the command for each plugin you want to install.

```bash
codex plugin add codex-vaultwarden-bridge@wzy-codex-marketplace
codex plugin add seekwing@wzy-codex-marketplace
codex plugin add feishu-codex-bridge@wzy-codex-marketplace
codex plugin add dingtalk-codex-bridge@wzy-codex-marketplace
codex plugin add yuque-codex-bridge@wzy-codex-marketplace
codex plugin add aliyun-codex-bridge@wzy-codex-marketplace
codex plugin add tencentcloud-codex-bridge@wzy-codex-marketplace
```

For updates, run `codex plugin marketplace upgrade wzy-codex-marketplace`
and rerun the relevant `codex plugin add` command. Open a new Codex thread
after installation or an update.

## Plugins

- [Vaultwarden Bridge](https://github.com/heyzeyu/codex-vaultwarden-bridge) manages vault records and uses stored SSH credentials with the official Bitwarden CLI.
- [SeekWing](https://github.com/heyzeyu/seekwing) coordinates DeepSeek, Grok and Antigravity tasks with ACP and independent review in Codex.
- [Feishu Workspace MCP (飞书)](https://github.com/heyzeyu/feishu-workspace-mcp) connects Codex to Feishu documents, sheets, chats, calendars and other workspace tools.
- [DingTalk Workspace MCP (钉钉)](https://github.com/heyzeyu/dingtalk-workspace-mcp) connects Codex to DingTalk spreadsheets, messages and other workspace tools.
- [Yuque Workspace MCP (语雀)](https://github.com/heyzeyu/yuque-workspace-mcp) searches knowledge bases, reviews document revisions, and previews changes to documents, notes and boards.
- [Alibaba Cloud Workbench (阿里云工作台)](https://github.com/heyzeyu/aliyun-codex-bridge) connects Codex to the official Alibaba Cloud CLI for resource queries and selected changes.
- [Tencent Cloud Workbench (腾讯云工作台)](https://github.com/heyzeyu/tencentcloud-codex-bridge) uses official TCCLI and Cloud API Skill for API lookup, resource counts, CLS aggregates and confirmed CVM display name changes.

All seven entries follow the `main` branches of their source repositories. Vaultwarden Bridge and SeekWing install from the repository root, including their prebuilt MCP servers and skills. The other entries use plugin subdirectories.

| Plugin | Plugin version | Run locally | Use MCP for |
| --- | --- | --- | --- |
| Vaultwarden Bridge | [0.3.6](https://github.com/heyzeyu/codex-vaultwarden-bridge/tree/7f501bb6f697ae2444cdf130da887e7976bbdf93) | `bw --version`, `bw --help` and command help | Selected profile, sync, protected item summaries, SSH and deployment |
| SeekWing | [0.6.4](https://github.com/heyzeyu/seekwing/tree/5323b946a0a489ea558c97663741d300ef812a82) | Packaged CLI help, version and standalone `doctor` | Host diagnostics, model selection, task history, approvals, follow-ups and cancellation |

Vaultwarden Bridge was checked with Bitwarden CLI `2026.11.2`. Installing that CLI through npm requires Node.js 22+ and npm 10+.

Feishu, DingTalk and Yuque load their plugin subdirectories from the `main`
branches of their respective repositories. Each connects on first use.
For Yuque, set `YUQUE_TOKEN` or `YUQUE_PERSONAL_TOKEN` in the environment
that launches Codex. Keep one copy of each plugin enabled to avoid duplicate
MCP registrations.

## Workspace plugins

These are the most recently verified builds. The marketplace follows each
source repository's `main` branch for updates.

| Plugin | Checked version | Official CLI | Official skills | Plugin-specific skills |
| --- | --- | --- | ---: | ---: |
| Feishu | [0.3.4](https://github.com/heyzeyu/feishu-workspace-mcp/tree/8b37d756cdaa998d25db98a17c88cda31b9ad182/plugins/feishu-codex-bridge) | `lark-cli 1.0.102` | 25 | 1 |
| DingTalk | [0.6.5](https://github.com/heyzeyu/dingtalk-workspace-mcp/tree/b245c640ab908d55fe885db6198efeb03718f42f/plugins/dingtalk-codex-bridge) | `dws 1.0.74` | 16 | 2 |
| Yuque | [0.2.3](https://github.com/heyzeyu/yuque-workspace-mcp/tree/e6ddcde774f9f75a169fc6d65e49bf07ed88db74/plugins/yuque-codex-bridge) | `yuque-open-cli 1.1.0` | 6 | 1 |

Each plugin includes the skills and manages its own CLI. Routine queries use
the official CLI directly. Writes and specialized operations use MCP.

## Alibaba Cloud Workbench

[Version 0.5.5](https://github.com/heyzeyu/aliyun-codex-bridge/tree/d2e49c3a04af7016cceaafbb1c19079c33f49e9f/plugins/aliyun-codex-bridge) requires `aliyun 3.7.6` and includes an updated catalog of 28,229 OpenAPI entries. The bridge uses the installed Alibaba Cloud CLI and its existing OAuth profiles.

## Tencent Cloud Workbench

[Version 0.1.7](https://github.com/heyzeyu/tencentcloud-codex-bridge/tree/731f15d4cf543004eb38a18f6cc2ad3a22268ce4/plugins/tencentcloud-codex-bridge) was checked with `tccli 3.1.233.1`. It includes the official [Cloud API Skill](https://cloud.tencent.com/document/product/1278/131433) (ClawHub 1.0.3), one workbench skill and seven MCP tools. Routine calls go directly to TCCLI.

Reuse a local TCCLI profile or run `tccli auth login --profile default` in your terminal. To install the verified TCCLI version in an isolated environment, run `node scripts/setup.mjs --install` from the installed plugin directory. See the [plugin instructions](https://github.com/heyzeyu/tencentcloud-codex-bridge) for setup details.

## Publish updates

Build and test in the source repository. Commit the versioned plugin manifest, skills and prebuilt runtime together, then push to its `main` branch. Update the verified build links here after testing the published code. Refresh the marketplace and rerun the relevant `codex plugin add` command to install that version locally.

## License

The marketplace index and documentation are available under the [MIT License](LICENSE).
See each plugin repository for its license and any third-party notices.
