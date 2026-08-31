# SOC Workspace Scenario Suite

The SOC workspace scenario suite installs the pages, tools, and workflows required for alert operations in one step. It is not a single Workflow, but a combined capability package: after installation, Flocks gains the SOC workspace page, the SOC workspace operations tool, and two workflows for alert noise reduction and alert triage.

This suite is designed for teams that want to quickly enable closed-loop alert operations: first filter duplicate and low-value alerts through the noise reduction Workflow, then produce structured conclusions through the triage Workflow, and finally view, operate, and maintain the process in the SOC workspace.

## Suite Components

| Capability | Plugin ID | Type | Purpose |
| --- | --- | --- | --- |
| SOC workspace UI | `soc_ui` | WebUI | Provides the SOC workspace page for viewing alert operations results and status. |
| SOC workspace operations tool | `soc_workspace_query` | Tool | Allows Rex, Workflow, and other capabilities to query and operate on SOC workspace data. |
| Alert noise reduction Workflow | `stream_alert_denoise` | Workflow | Filters, merges, and performs initial prioritization on real-time alert streams, HTTP traffic logs, or NDR alerts. |
| Alert triage Workflow | `stream_alert_triage` | Workflow | Reads alerts or noise reduction results and generates structured triage reports using intelligence and context. |

The suite ID shown in Flocks Hub is usually `soc-workspace`. The detail page lists the suite contents, making it easy to confirm what components will be written before installation.

## Installation Method 1: Enter Alert Operations from the Session Home Page

This method is suitable when enabling SOC alert operations for the first time from a business entry point. Users do not need to understand Flocks Hub first; they only need to click **Alert Operations** on the new session home page.

![Alert Operations entry on the new session home page](../../../md/img/scenarios/soc-workspace-suite/session-alert-ops-entry.png)

If SOC workspace components are not installed, the page displays an installation confirmation prompt. Click **Confirm** to start installing the SOC workspace scenario suite in Flocks; click **Cancel** to skip installation.

![SOC workspace component installation confirmation](../../../md/img/scenarios/soc-workspace-suite/session-install-confirm.png)

After installation is confirmed, Rex enters the Flocks assisted setup flow and checks and configures alert operations capabilities in sequence. This flow first confirms the status of the `soc-workspace` component, then continues to configure the noise reduction Workflow `stream_alert_denoise` and the triage Workflow `stream_alert_triage`.

![SOC workspace assisted setup flow in a session](../../../md/img/scenarios/soc-workspace-suite/session-assisted-config.png)

The installation progress shows the processing status of each component in the suite. Already installed components are marked as skipped or installed, and missing components are installed into the local plugin directory before the Flocks runtime is refreshed.

## Installation Method 2: Install the Scenario Suite from Flocks Hub

This method is suitable for administrators or platform maintainers who want to install the suite proactively. Go to **Agent Studio -> Flocks Hub**, select **Scenario Suite** in the type filter, and find **SOC Workspace Scenario Suite**.

![SOC workspace scenario suite in Flocks Hub](../../../md/img/scenarios/soc-workspace-suite/hub-suite-list.png)

Click the plugin row to open the detail page. Before installation, review the overview and suite contents to confirm that the suite includes `soc_ui`, `soc_workspace_query`, `stream_alert_denoise`, and `stream_alert_triage`.

![SOC workspace scenario suite details](../../../md/img/scenarios/soc-workspace-suite/hub-suite-detail.png)

After confirming, click **Install**. The installation progress is shown component by component; if a component already exists, it is shown as skipped or installed. After installation finishes, the status in the Flocks Hub list changes to **Installed**.

![SOC workspace scenario suite installed](../../../md/img/scenarios/soc-workspace-suite/hub-suite-installed.png)

## Subcomponent Capabilities and Configuration

After the SOC workspace scenario suite is installed, its core capabilities are provided by four component types: the workspace page handles viewing and operations, the workspace tool allows Rex to query data in sessions, and the two workflows handle noise reduction and triage respectively.

### SOC Workspace UI: View and Operate Alerts

After `soc_ui` is installed, it provides **SOC Workspace** under **Scenario Workspace** in the left navigation. The SOC workspace organizes pages through an expanded sidebar and includes **Situation**, **SOC Overview**, **Alert Investigation**, and **Custom Page** by default.

![SOC workspace sidebar](../../../md/img/scenarios/soc-workspace-suite/soc-workspace-sidebar.png)

| Page | Capability |
| --- | --- |
| Situation dashboard | For duty shifts and reporting displays. Aggregates metrics such as intelligent noise reduction, intelligent triage, closed-loop handling, threat type rankings, and attack profiles. |
| SOC Overview | For operations analysis. Summarizes raw alerts, effective alerts, attack source addresses, target addresses, HTTP hosts, URL samples, threat rules, and triage results by time range. |
| Alert Investigation | For analyst search. Supports queries by data source, protocol type, traffic direction, threat name, source address, target address, HTTP Host, URL, rule ID, and other criteria. |
| Custom Page | For team-specific dashboards. After clicking it, Flocks provides assisted setup: the user describes the desired page and fields, and Flocks helps create the workspace page. |

The situation dashboard is suitable for SOC wallboards or duty views to observe the overall effect of alert noise reduction, AI triage, and closed-loop handling.

![SOC workspace situation dashboard](../../../md/img/scenarios/soc-workspace-suite/soc-situation-dashboard.png)

SOC Overview is suited to answering "How have alerts looked recently?" It shows raw and effective alert counts, deduplication rate, key field coverage, top threat names, and threat type distribution, making it easy to assess the current alert surface.

![SOC network alert overview](../../../md/img/scenarios/soc-workspace-suite/soc-overview.png)

Alert Investigation is suited to answering "I need to look up a certain type of alert, source address, or threat name." Filters and trend charts are at the top, and the alert list is below.

![Alert investigation query conditions and trend chart](../../../md/img/scenarios/soc-workspace-suite/alert-investigation-query.png)

![Alert investigation list](../../../md/img/scenarios/soc-workspace-suite/alert-investigation-list.png)

Custom Page is used to turn a team's fixed operations view into a workspace page. Click **Custom Page** to enter Flocks assisted setup and describe the page requirements, such as "Create a page that counts successful attacks by attack phase" or "Create a page that only shows attacks against key assets." After the page is generated, you can continue asking Rex in the session to modify pages in the SOC workspace, such as adjusting fields, adding filters, changing aggregation logic, or adding charts.

### SOC Workspace Operations Tool: Query Alert Status in Sessions

`soc_workspace_query` exposes SOC workspace data query capabilities to Rex, Workflow, and other Agents. After installation, users can query workspace alert status directly in natural language inside a session, without manually entering the page and applying filters.

Typical questions include:

```text
What alerts are in the SOC workspace from the last 7 days?
```

```text
Check the number of SQL injection attacks in the last 7 days, including attack result and traffic direction.
```

```text
Which alerts were successful attacks in the last 24 hours? Summarize by threat name.
```

Rex calls the workspace query tool, reads alerts, statistics, and triage results from the SOC workspace, and returns a table or summary.

![Querying SOC workspace alert status in a session](../../../md/img/scenarios/soc-workspace-suite/session-query-alert-status.png)

Before using this tool, make sure the SOC workspace already has a data source. In a typical setup, `stream_alert_denoise` continuously writes noise reduction results, and `stream_alert_triage` enriches them with triage fields. If fields or aggregation logic need adjustment, describe the expected logic in the session and let Rex continue modifying based on workspace data and page requirements.

### Alert Noise Reduction Workflow: Turn Raw Alerts into Effective Alerts

`stream_alert_denoise` processes raw alert streams. It deduplicates, filters, merges, and performs initial prioritization on HTTP traffic logs and alerts pushed by TDP, SkyEye, or other NDR / traffic devices, blocking high-frequency duplicates and low-value noise before triage.

Common configuration items include:

| Configuration item | Description |
| --- | --- |
| Data source | TDP, SkyEye, NDR, XDR, or another system that outputs HTTP traffic logs / alerts. |
| Trigger method | Syslog, Kafka, Webhook, or file relay; real-time ingestion usually prioritizes Syslog / Kafka. |
| Field mapping | Source IP, destination IP, URL, HTTP Host, rule name, alert level, timestamp, target port, and similar fields must be mapped consistently. |
| Noise reduction rules | Allowlists, duplicate windows, static resource filtering, similar event aggregation, and low-confidence noise handling. |
| Output location | Noise reduction results are usually written to `workspace/workflows/stream_alert_denoise/` for the SOC workspace and triage Workflow to read. |

After installing the suite, you can continue configuring this Workflow through the Flocks assisted setup flow in a session. For details, see [Real-time NDR Noise Reduction Workflow](/en/md/scenarios/stream-ndr-alert-denoise) and [Alert Noise Reduction](/en/md/scenarios/alert-noise-reduction).

### Alert Triage Workflow: Add Conclusions to Effective Alerts

`stream_alert_triage` reads effective alerts after noise reduction and outputs structured triage conclusions using the model, intelligence, asset data, vulnerability data, and contextual fields. It is suitable for running by time window or scheduled task cycle, moving alerts from "needs attention" to "whether the attack succeeded, what the evidence is, and how to handle it."

Common configuration items include:

| Configuration item | Description |
| --- | --- |
| Input data | Usually reads the noise reduction results from `stream_alert_denoise`; it can also read effective alerts within a specified date or time window. |
| Model configuration | Requires an available default large model; complex triage benefits from a stronger reasoning model. |
| Context enhancement | Optionally connects threat intelligence, asset information, vulnerability information, and discovery results to improve triage quality. |
| Runtime mode | Can be triggered manually in a session or configured in Task Center to run every 2 to 6 hours. |
| Output results | Structured fields, triage report, attack success / failure determination, risk level, and workspace display fields. |

After installing the suite, the Flocks assisted setup flow continues guiding configuration of the triage Workflow. For details, see [Batch NDR Triage Workflow](/en/md/scenarios/batch-scheduled-ndr-triage) and [Alert Triage](/en/md/scenarios/alert-triage).

## Uninstall the Scenario Suite

The SOC workspace scenario suite can also be uninstalled from Flocks Hub. Go to **Flocks Hub**, filter by **Scenario Suite** or **Installed**, find **SOC Workspace Scenario Suite**, and click **Uninstall**.

![SOC workspace scenario suite uninstall entry](../../../md/img/scenarios/soc-workspace-suite/hub-suite-uninstall.png)

After uninstalling, Flocks removes the components associated with the suite, including the SOC workspace UI, SOC workspace operations tool, alert noise reduction Workflow, and alert triage Workflow. Before uninstalling, confirm that Task Center, Workflow publishing entries, and the team's daily processes no longer depend on these components.

## Post-installation Verification

After installation completes, verify that the suite has taken effect:

1. In Flocks Hub, confirm **SOC Workspace Scenario Suite** is **Installed**.
2. In the left navigation, enter **Scenario Workspace -> SOC Workspace** and confirm that Situation, SOC Overview, Alert Investigation, and Custom Page are visible.
3. In Workflow, confirm that `stream_alert_denoise` and `stream_alert_triage` are visible.
4. In the tool list, confirm that `soc_workspace_query` is visible.
5. In a session, ask "What alerts are in the SOC workspace from the last 7 days?" and confirm that Rex can query workspace data.
6. Return to the new session home page and click **Alert Operations** again. The not-installed prompt should no longer appear, and you can continue into alert operations setup or usage.

---

Related: [Alert Noise Reduction](/en/md/scenarios/alert-noise-reduction) · [Real-time NDR Noise Reduction Workflow](/en/md/scenarios/stream-ndr-alert-denoise) · [Alert Triage](/en/md/scenarios/alert-triage) · [Batch NDR Triage Workflow](/en/md/scenarios/batch-scheduled-ndr-triage) · [Flocks Hub](/en/md/modules/flocks-hub) · [Session Management](/en/md/modules/sessions) · [Workflow](/en/md/modules/workflow)
