<img src="assets/logo.png" alt="Network Health Reporter" width="80">

# Network Health Reporter

Assess Cisco campus infrastructure from saved CLI captures or read-only SSH sessions. Audit operational health, verify configuration findings against raw command evidence, trace multi-hop topologies, and export presentation-grade handovers for site engineering teams.

[![Version](https://img.shields.io/badge/version-2.5.0-0078D4.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555555.svg)](#download)
[![Runtime](https://img.shields.io/badge/.NET-8.0-512BD4.svg)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](LICENSE.md)
[![Developer](https://img.shields.io/badge/developer-Yash%20Nalawde-blue.svg)](#support-and-license)

---

[Download](#download) · [Quickstart](#run-an-assessment) · [Command Guide](#what-to-capture) · [Scoring & Alerts](#scores-alerts-and-evidence) · [Diagnostics](#switching-and-wireless-diagnostics) · [Topology](#trace-the-topology) · [Planning](#plan-improvements) · [Exports & Branding](#export-a-handover) · [Handover Workbook](#read-the-handover-workbook) · [Changelog](CHANGELOG.md)

<a id="screenshots"></a>

![Opening Dashboard with Connect to network, Analyze log files and Command guide](assets/screenshots/dashboard-start.png)

*Dashboard is the opening window. Choose **Analyze log files** for an existing backup, **Connect to network** for live SSH collection, or **Command guide** if you still need to gather the evidence. The examples below use synthetic campus data.*

<a id="changelog"></a>

> [!NOTE]
> **What's New in v2.5.0**
> - **Menu button in the title bar:** One button there opens and closes the navigation, and the empty strip above the menu entries is gone.
> - **Linux install without root:** Extract the archive and run `./install.sh`. The same command updates the app, and an uninstaller is included. Saved data stays.
> - **Tidier tables and cards:** Table headings no longer break in the middle of a word, and labels on the Dashboard and Wireless pages sit at the right edge again.
> - **Less repeated work:** The Excel inventory, interface error lookups and planning figures are prepared more efficiently on large sites.
> - [View complete changes in the Changelog](CHANGELOG.md)

---

## Download

Choose the package for your operating system. All downloads are self-contained and bundle the .NET 8 runtime—no separate runtime installation is required.

| Platform | Architecture | Package | How to Start |
| :--- | :--- | :--- | :--- |
| **Windows** | x64 (Installer) | `NetworkHealthReporter_Setup.exe` | Run the setup wizard; launches from Start menu or Desktop shortcut. |
| **Windows** | x64 (Portable) | `NetworkHealthReporter-win-x64.zip` | Extract the entire ZIP to a folder and execute `NetworkHealthReporter.exe`. |
| **macOS** | Apple Silicon | `NetworkHealthReporter-osx-arm64.zip` | Extract archive, drag `NetworkHealthReporter.app` to `/Applications`. |
| **macOS** | Intel x64 | `NetworkHealthReporter-osx-x64.zip` | Extract archive, drag `NetworkHealthReporter.app` to `/Applications`. |
| **Linux** | x64 | `NetworkHealthReporter-linux-x64.tar.gz` | Extract and run `./install.sh`, no `sudo` needed. See [Install on Linux](#install-on-linux). |
| **Linux** | ARM64 | `NetworkHealthReporter-linux-arm64.tar.gz` | Extract and run `./install.sh`, no `sudo` needed. See [Install on Linux](#install-on-linux). |

[View all available release packages and checksums](https://github.com/LazyAutomatar/Network-Health-Reporter/releases)

### Install on Linux

1. Download `NetworkHealthReporter-linux-x64.tar.gz` from the releases page. On an ARM computer take `NetworkHealthReporter-linux-arm64.tar.gz`; its folder is called `linux-arm64`.
2. Extract the archive and run the installer (no `sudo` required):
   ```bash
   tar -xzf NetworkHealthReporter-linux-x64.tar.gz
   cd linux-x64
   ./install.sh
   ```
3. Start the app by running `networkhealthreporter` (or `~/.local/bin/networkhealthreporter` if `~/.local/bin` is not in your `PATH`), or launch **Network Health Reporter** from your applications menu.
4. To update, extract the newer archive and run `./install.sh` again; your saved data and settings remain untouched. If you installed 2.4.12 or older with `sudo`, update that copy with `sudo ./install.sh --system`.
5. To uninstall without removing your saved data, run `~/.local/share/network-health-reporter/uninstall.sh` (or `./uninstall.sh` from the extracted folder).

> [!TIP]
> - **Appearance & Scaling:** Switch between Dark, Light, or System Default themes under **Assessments → Appearance**. Use <kbd>Ctrl</kbd> + <kbd>+</kbd> / <kbd>-</kbd> or the header zoom pill for high-DPI scaling.
> - **Windows warning:** The Windows packages of 2.5.0 are not digitally signed, so Windows may show an unknown publisher warning. Compare the SHA-256 hash of `NetworkHealthReporter_Setup.exe` with the `sha256` value in `update_manifest.json` on the release page. If they do not match, stop and do not run the installer.
> - **About & System:** View installed version, platform details, and verify updates against the release feed.

---

## Run an assessment

```
  ┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐
  │  1. Ingestion    │ ───► │  2. Correlation  │ ───► │  3. Diagnostics  │ ───► │  4. Deliverables │
  │  CLI Logs or SSH │      │  Rules & Scores  │      │  Topology & Map  │      │  PDF, Word, XLSX │
  └──────────────────┘      └──────────────────┘      └──────────────────┘      └──────────────────┘
```

1. **Ingest Assessment Data:**
   - From the **Dashboard**, choose **Analyze log files**. In **Assessments → Log files**, click **Browse Log Files** and select your CLI transcript files (`.txt`, `.log`, `.out`) or a ZIP archive containing them.
   - *Best Practice:* Keep one capture file per device to associate hostnames, interface states, and diagram layouts cleanly. Multi-device concatenated logs are also automatically split.
2. **Execute Analysis Pipeline:**
   - Click **Run Offline Assessment**. The progress bar tracks archive extraction and parsing, landing directly on the executive scorecard.
   - Check **Assessment Coverage** immediately to verify which devices or command blocks were missing or incomplete.
3. **Inspect Findings & Diagnostics:**
   - Open **Alerts → Inspect CLI** to examine the exact raw command output that triggered each finding.
   - Navigate to **Switching** or **Wireless** to drill into telemetry, and use **Topology** to trace physical cabling and uplinks.
4. **Export Client Handover:**
   - Navigate to **Reports**. Enter site metadata, configure optional branding, choose your diagram inclusion settings, and export the assessment PDF, Word document, or complete deliverable ZIP.

<details>
<summary><b>View the offline import screen</b></summary>

![Assessments with the Log files tab open, a sample ZIP selected, and the Run Offline Assessment button ready](assets/screenshots/assessment.png)

</details>

### Live collection and credentials

For real-time discovery and assessment without pre-staged logs, navigate to **Assessments → Live SSH**, enter a seed switch IP or hostname, and select an assessment profile:

| Profile | Scope & Operational Behavior |
| :--- | :--- |
| **Full Campus Audit** | Begins at the seed switch, discovers neighbor switches via CDP/LLDP across multi-hop links, executes diagnostic commands, and queries discovered wireless controllers. Direct AP inventory fills telemetry gaps when controllers are unreachable. |
| **Core Switch Diagnostics Only** | Gathers comprehensive diagnostics exclusively from the specified seed switch for targeted audits. |
| **Dry Run Safety Simulation** | Validates credentials, command sequences, and parsing locally with zero device interaction. |

> [!NOTE]
> **Read-Only Command Guard & Vault Security:**
> All live commands pass through a deterministic, strictly enforced read-only guard that rejects configuration commands. Passwords and enable secrets are encrypted locally using **AES-256-GCM** with a master password under **Assessments → Credentials**.

---

<a id="telemetry--commands-guide"></a>
<a id="supported-hardware"></a>
<a id="device-coverage"></a>

## What to capture

**There is no minimum command count or licensing barrier to unlock a report.** The analysis engine processes whatever valid CLI output is provided, generating partial assessments when data is incomplete.

To ensure comprehensive scoring, run the recommended profile for each device family. Command scripts can be copied directly from **Assessments → Commands** or via the **Command guide** button on the Dashboard.

> [!TIP]
> **Single-Click Global Script Generation:**
> In **Assessments → Commands**, click the accent button **Copy All Commands** to copy a single master script containing all six device profiles separated by clear device-family comment banners.

| Device Family & Action | Baseline Coverage | Additional Detail | Primary Telemetry Extracted |
| :--- | :---: | :---: | :--- |
| **Catalyst IOS-XE switch**<br>`Copy Catalyst IOS-XE` | 20 | 11 | Hardware health, optics, interface error counters, StackWise rings, PoE budgets, spanning tree, and CDP/LLDP neighbors. *(Stack commands automatically excluded on standalone switches).* |
| **Catalyst 1000**<br>`Copy C1000` | 10 | 0 | Chassis identity, port configurations, interface errors, spanning-tree roots, and neighbor discovery. |
| **Small Business SG/SF/CBS**<br>`Copy SG/SF/CBS` | 5 | 0 | Firmware version, hardware inventory, port status, and CDP neighbor topology. |
| **Cisco router**<br>`Copy Router` | 5 | 0 | Platform model, interface IP addressing/states, and Layer 2 neighbors. |
| **Catalyst 9800 controller**<br>`Copy WLC Commands` | 11 | 4 | Controller redundancy/HA, AP fleet inventory, joined AP operational state, WLAN profiles, client counts, and RF metrics. |
| **Direct Cisco AP**<br>`Copy AP Commands` | 3 | 0 | AP-COS/IOS firmware, hardware serial numbers, and active CAPWAP controller association. |

### Capture Best Practices

```text
ACCESS-EAST#show inventory
NAME: "Gi1/0/1", DESCR: "1000BaseSX SFP"
PID: GLC-SX-MMD , VID: V01 , SN: DEMO-OPTIC-20
ACCESS-EAST#show interfaces status
Port      Name               Status       Vlan       Duplex  Speed  Type
Gi1/0/1   Campus uplink      connected    trunk      a-full  a-1000 1000BaseSX SFP
```

> [!IMPORTANT]
> **Capture full command outputs including prompt and errors:**
> - Keep prompt banners (e.g. `SWITCH#`) and command headers intact so the parser can associate commands with specific devices.
> - Do not strip unsupported command responses (e.g. `% Invalid input detected`). The engine uses rejection banners to intelligently exclude unsupported checks from the device's applicable coverage denominator.
> - Check **Assessment Coverage** after import to identify any empty outputs or skipped commands.

---

<a id="features"></a>

## Scores, alerts and evidence

The campus site health score is a composite index computed from three core architectural pillars:

$$\text{Site Score} = (\text{Wireless} \times 0.40) + (\text{Switching} \times 0.35) + (\text{Resilience} \times 0.25)$$

The Dashboard presents individual category health gauges, device counts, active finding counts, and total assessment duration.

![Dashboard after importing the sample backup, showing the assessment status, site score, coverage notice and active findings](assets/screenshots/dashboard.png)

### Severity Deductions & Status Ratings

Each category score starts at 100 points, with deductions applied for active anomalies identified by the scoring engine:

| Finding Severity | Penalty Points | Operational Significance |
| :--- | :---: | :--- |
| **Critical** | -25.0 pts | Service-impacting outages (e.g. StackWise split-brain, PoE budget exhaustion, downed uplinks). |
| **High** | -15.0 pts | Redundancy loss or imminent risk (e.g. power supply failure, half-ring loop, WLC HA split). |
| **Medium** | -5.0 pts | Performance degradation or configuration risk (e.g. duplex mismatch, STP root priority conflict). |
| **Low** | -2.0 pts | Minor hygiene or non-critical errors (e.g. missing interface descriptions, cosmetic syslog events). |
| **Info** | 0.0 pts | Informational inventory observations and discovery context. |

The composite **Site Score** determines the site health status:
- **`PASS`** (Green): Composite score $\ge 85.0$ with **0 Critical** and **0 High** findings.
- **`WARN`** (Amber): Composite score $70.0 - 84.9$, or any category containing an unresolved **High** finding.
- **`FAIL`** (Red): Composite score $< 70.0$, or any category containing an active **Critical** finding.

### Evidence Verification & Rule Engine

- **Inspect CLI:** Every finding links directly to the raw CLI excerpt that triggered it, including threshold comparisons and remediation commands.
- **Rule Engine Auditing:** The deterministic rule engine evaluates 26+ best practices across spanning tree (Root Guard, BPDU Guard), EtherChannel negotiation, DHCP snooping/relays, SNMP security, SSH version, cleartext credentials, remote syslog, and running vs. startup configuration drift.
- **Counter Trend Analysis:** Two dated captures of the same interface allow the engine to distinguish active incrementing CRC/FCS discards from historic inactive errors.
- **False-Positive Management:** Findings can be dismissed with audit notes, immediately updating the report and recalculating score deductions. Dismissed findings can be restored at any time.

> [!NOTE]
> **Deterministic Rules vs. Numerical Health Scoring:**
> The 26+ deterministic best-practice checks evaluated by the `RuleEngine` are merged into **Alerts**, **Evidence**, and client reports as operational advisories. Under the Reporter architecture, these rule findings **do not decrement the numerical Site Score**—numerical health scores are calculated strictly from agent telemetry anomalies by the `ScoringEngine`.

<details>
<summary><b>View the evidence behind a finding</b></summary>

![Inspect finding showing the captured switch output and checks for a recent reload in the sample assessment](assets/screenshots/alerts.png)

</details>

---

## Switching and wireless diagnostics

Comprehensive operational diagnostics are organized into dedicated fleet workspaces:

| Workspace | Key Diagnostic Capabilities |
| :--- | :--- |
| **Switching** | - **Chassis Overview:** Serial, firmware release, uptime, CPU, memory, and temperature sensors.<br>- **Catalyst 9200 / 9300 Dashboard:** Dedicated hardware inspection for modern enterprise Catalyst switches.<br>- **Stacking:** StackWise member priority, role, ring state, and half-ring loop warnings.<br>- **Power & PoE Budgets:** Dual power-supply status, PoE total available watts, consumed watts, remaining headroom, and active Powered Device (PD) counts.<br>- **Optical DDM Telemetry:** SFP transceiver optical Rx/Tx power (dBm), temperature, voltage, and bias current.<br>- **Interface Errors & Security:** CRC/FCS discards, err-disabled ports, speed/duplex mismatches, CoPP CPU drop counters, and MAC address flapping syslog events (`%SW_MATM-4-MACFLAP_NOTIF`). |
| **Wireless** | - **WLC High Availability:** Redundancy state (SSO HA), standby unit pairing, `STANDBY HOT` pill indicators, and switchover history.<br>- **Platform Health:** Control plane CPU/memory load, crash logs, and platform licensing.<br>- **AP Fleet Management:** Search by AP name; filter by joined, offline, or flapping status.<br>- **RF & Band Telemetry:** Client distribution across 2.4 GHz, 5 GHz, and 6 GHz bands, CleanAir spectrum metrics, rogue AP detection, and WLAN SSID security profiles. |

<details>
<summary><b>View switch inspection and wireless controller dashboard</b></summary>

![Switch inspection for ACCESS-WEST with chassis health, StackWise status, power redundancy, PoE and interface diagnostics](assets/screenshots/switching.png)

![Wireless dashboard for the example controller with joined access points, client bands, RF measurements and standby state](assets/screenshots/wireless.png)

</details>

---

## Trace the topology

The interactive topology engine maps network hierarchy, interconnects, and endpoint placements using Visio Creator parity:

![Selected uplink between ACCESS-EAST and CORE-01, highlighted on the canvas with both ports shown in Link details](assets/screenshots/topology.png)

- **Interactive Tracing:** Click any link to highlight the complete route, inspect local and remote interface names, view port speeds, and focus endpoint devices.
- **Multi-Layer Filtering:** Toggle visibility layers for Core/Distribution, Access Switches, Wireless APs, IP Phones, and WLC controllers.
- **Visio Creator Reconciliation:** Backups automatically resolve chassis serials, hostnames, and neighbor relationships to generate standardized tiered layouts.
- **Visio Connector Bend Locking:** Exported `.vsdx` diagrams apply OpenXML `ConFixedCode=2` to all dynamic connectors, locking orthogonal doglegs and endpoint stubs so shapes can be repositioned in native Microsoft Visio without scrambling connector routes.
- **Canvas Operations:** Drag devices with grid snapping, box-select multiple cards, undo/redo moves, and use **Fit diagram** to center.
- **Canvas-Only Mode:** Press <kbd>F11</kbd> to expand the canvas into a borderless presentation view (hiding navigation and sidebars); press <kbd>Esc</kbd> to return.
- **Discovery Coverage:** Inspect unmanaged switches or unresolved CDP/LLDP neighbors directly in the import log to identify phantom or unmapped devices.

---

## Plan improvements

Navigate to **Reports → Network improvement planning** to simulate network changes and prioritize remediation:

- **Impact & Blast Radius Simulation:** Select any switch or port to model which downstream devices, APs, or IP phones would lose connectivity to the core, accounting for alternate redundant links.
- **Capacity & Lifecycle Planning:** Review available PoE budget, unassigned access ports, and interface utilization trends (persists up to 90 days from live scans).
- **Remediation Work Orders:** Input engineering effort estimates (in hours) to generate a prioritized, cost-weighted remediation roadmap.

<details>
<summary><b>View access switch failure impact simulation</b></summary>

![Network improvement planning showing the access points downstream of the selected access switch in the example topology](assets/screenshots/planning.png)

</details>

---

## Export a handover

Generate client-ready documentation and operational handovers directly from **Reports**.

### Report Identity & Organization Branding

Under **Reports → Report identity and branding (optional)**, tailor the presentation for formal client handovers:
- **Organization or company name:** Appears in report titles, executive summaries, and running headers.
- **Site or campus name:** Dynamically identifies the evaluated campus.
- **Assessing engineer:** Fills the technical sign-off block.
- **Custom Logo:** Click **Select logo…** to embed a logo (PNG, JPEG, BMP, or WebP). The engine preserves native aspect ratios across PDF, Word, and Excel. Leaving fields blank reverts cleanly to standard headings.

![Reports with the example organization, site, assessing engineer and logo selected, the CLI evidence appendix enabled and network diagrams cleared](assets/screenshots/reports.png)

### Handover Deliverables Matrix

| Deliverable | Format | Description & Contents |
| :--- | :---: | :--- |
| **Assessment PDF** | `.pdf` | Comprehensive formal report with executive summary, health scores, coverage tables, findings, remediation roadmap, and optional CLI evidence appendix. |
| **Editable Word Report** | `.docx` | Complete assessment report formatted with native Word tables, corporate styles, headings, and branding for customized client delivery. |
| **Technical Markdown** | `.md` | Plaintext Markdown documentation with embedded Mermaid topology diagrams, ideal for internal knowledge bases or Git repositories. |
| **Handover Excel Workbook** | `.xlsx` | Structured operations workbook containing 9 distinct sheets covering device assets, port mapping, full port configs, SFPs, APs, coverage, and findings. |
| **Individual CSV Audits** | `.csv` | Five raw tabular exports: switch details, complete port configurations (all physical ports, connected and shut), port mapping, transceiver inventories, and AP fleet. |
| **Standalone Network Diagrams** | `.pdf` / `.vsdx` | High-resolution vector PDF diagram and fully editable Microsoft Visio (`.vsdx`) drawing with `ConFixedCode=2` bend-locked connectors, dynamic shapes, and port labels. |
| **Complete Deliverable ZIP** | `.zip` | Single turnkey archive bundling PDF, Word, Markdown, Excel, Visio, and standalone diagram files in one unified package. |

When generating the turnkey **Complete Deliverable ZIP**, the exporter packages standardized, numbered client deliverables:
- `01_Executive_and_Technical_Report.pdf`: Formal client report with executive scorecard and technical appendices.
- `02_Editable_Assessment_Report.docx`: Fully editable Microsoft Word report formatted with corporate styles and tables.
- `03_Complete_Handover_Workbook.xlsx`: 9-worksheet operations Excel workbook with embedded site branding.
- `04_Network_Topology_Diagram.vsdx`: Standalone editable Microsoft Visio diagram with fixed connector routing.
- `04_Network_Topology_Diagram.pdf`: High-resolution standalone vector PDF diagram.
- `05_Assessment_Report.md`: Plaintext technical Markdown documentation with embedded Mermaid topology diagrams.

> [!TIP]
> **Generating Handover Packages Without Diagrams:**
> Uncheck **Include network diagrams in report exports** to omit embedded maps and standalone drawing files from both individual exports and the complete deliverable ZIP, while keeping all findings, scorecards, and asset inventories fully intact.

<details>
<summary><b>View sample branded assessment PDF</b></summary>

![Opening of an assessment PDF exported by Reporter, showing the example company logo, organization and site above the executive summary](assets/screenshots/assessment-pdf.png)

*Example Network Services and Example Campus are fictional. This excerpt is rendered from the exported PDF.*

</details>

---

### Read the handover workbook

The generated Excel workbook (`.xlsx`) provides an operations-ready reference structured across 9 dedicated worksheets:

| Worksheet | Operational Purpose | Primary Data Sources |
| :--- | :--- | :--- |
| **Executive Summary** | High-level scorecard, site score breakdown, fleet totals, and assessment metadata with embedded branding logo. | Synthesized scoring engine and inventory totals. |
| **Assessment Coverage** | Detailed audit of evaluated devices, applicable command profiles, and missing or unsupported commands. | Profile command validation and device logs. |
| **Switch Details** | Equipment inventory: Hostname, IP, chassis model, serial number, firmware version, and power redundancy. | `show version`, `show inventory`, and power status. |
| **Port Mapping** | Inter-switch uplink mapping: Local switch/port mapped to remote neighbor hostname, IP, and remote interface. | `show cdp neighbors detail` and `show lldp neighbors detail`. |
| **Complete Port Config** | Comprehensive port catalog: Port mode (access/trunk), configured VLAN, link status, and interface descriptions. | `show running-config` and `show interfaces status`. |
| **SFP Inventory** | Pluggable transceiver catalog: Interface, SFP part number (PID), serial number, and active link state. | `show inventory` and `show interfaces transceiver detail`. |
| **AP Inventory** | Wireless fleet tracking: AP name, model, IP address, Ethernet MAC, primary WLC controller, and connected switch/port. | Controller `show ap summary` and direct AP telemetry. |
| **Audit Findings** | Filterable list of all security and resilience findings, severity ratings, impacted devices, and remediation steps. | Deterministic rule engine and anomaly analyzers. |
| **Wireless & WLC Health** | Controller operations: High Availability (SSO) status, CPU/memory loads, WLAN profiles, and RF metrics. | WLC platform resources and operational statistics. |

---

<a id="feedback--support"></a>
<a id="license"></a>

## Support and license

Network Health Reporter is closed-source freeware created and maintained by **Yash Nalawde**. Personal and commercial use and redistribution of unmodified official binaries are permitted under the terms of the [License](LICENSE.md) and [EULA](EULA.txt).

- **Bug Reports & Feedback:** Please include application version, operating system, and sanitized CLI excerpts when submitting issues.
- **Issue Tracker:** [GitHub Issues](https://github.com/LazyAutomatar/Network-Health-Reporter/issues)
- **Repository:** [LazyAutomatar/Network-Health-Reporter](https://github.com/LazyAutomatar/Network-Health-Reporter)
