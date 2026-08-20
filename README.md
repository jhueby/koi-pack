# KOI Content Pack

XSOAR/XSIAM content pack for [KOI](https://www.paloaltonetworks.com/cortex) (Agentic Endpoint Security) — Palo Alto Networks' software supply chain governance platform.

KOI provides visibility and control over browser extensions, IDE extensions, AI coding agents, SaaS applications, and web-based threats across your organization.

## Install

Download `Koi.zip` from the [latest release](https://github.com/jhueby/koi-pack/releases/latest) and upload it via **Settings > Content > Custom Content** in XSOAR or XSIAM.

## Commands (48)

| Domain | Commands |
|--------|----------|
| **Event Collection** | `koi-get-events` |
| **Policies** | `koi-policy-list`, `koi-policy-status-update` |
| **Allowlist / Blocklist** | `koi-allowlist-get`, `koi-allowlist-items-add`, `koi-allowlist-items-remove`, `koi-blocklist-get`, `koi-blocklist-items-add`, `koi-blocklist-items-remove` |
| **Inventory** | `koi-inventory-list`, `koi-inventory-item-get`, `koi-inventory-search`, `koi-inventory-item-endpoints-list` |
| **Agent Activity** | `koi-agent-activity-events-list`, `koi-agent-activity-sessions-list` |
| **Approval Requests** | `koi-approval-request-list`, `koi-approval-request-create`, `koi-approval-request-approve`, `koi-approval-request-reject` |
| **Devices** | `koi-device-list`, `koi-device-archive`, `koi-device-inventory-get` |
| **Findings** | `koi-finding-list`, `koi-finding-customize-risk` |
| **Groups** | `koi-group-list`, `koi-group-create`, `koi-group-update`, `koi-group-device-add`, `koi-group-device-remove` |
| **Runtime Policies** | `koi-runtime-policy-list`, `koi-runtime-policy-create`, `koi-runtime-policy-get`, `koi-runtime-policy-update`, `koi-runtime-policy-delete` |
| **Koidex** | `koi-koidex-fetch`, `koi-koidex-risk-report-get`, `koi-koidex-search` |
| **Private Items** | `koi-private-item-list`, `koi-private-item-upload`, `koi-private-item-details-get` |
| **Remediations** | `koi-remediation-list`, `koi-remediation-submit`, `koi-remediation-dismiss` |
| **Reports** | `koi-report-create`, `koi-report-status-get` |
| **Users** | `koi-user-list`, `koi-user-create`, `koi-user-delete` |

Full command documentation with arguments and outputs is in [Integrations/Koi/README.md](Integrations/Koi/README.md).

## Configuration

1. Navigate to **Settings > Integrations > Servers & Services**.
2. Search for **KOI**.
3. Click **Add instance** and configure:
   - **Server URL**: Your KOI API URL (default: `https://api.prod.koi.security/`)
   - **API Key**: Generate from KOI Settings > API Access (requires `xt-Administrator` role)
   - **Event Types to Fetch**: Select Alerts, Audit, or both
4. Click **Test** to verify connectivity.

## Supported Marketplaces

`binaries`, `bitbucket`, `chocolatey`, `chrome_web_store`, `claude_desktop_extensions`, `cursor`, `docker`, `edge_add_ons`, `firefox_add_ons`, `github`, `github_mcp_registry`, `gitlab`, `homebrew`, `hugging_face`, `jetbrains`, `linux`, `mac`, `mcp_registry`, `notepad++`, `npm`, `office_add_ins`, `ollama`, `open_vsx_registry`, `pypi`, `skill`, `visual_studio`, `vscode`, `windows`, `windsurf`

## Contributors

- Eric Partington
- Jon Huebner
