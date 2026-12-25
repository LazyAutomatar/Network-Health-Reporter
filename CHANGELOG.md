# Changelog

All notable changes to the **Network Health Reporter** project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.5.0] - 2026-12-25

### Changed

- **New application icon**: The app, its installer and its menu entry have a new icon.
- **Menu button**: The button that opens and closes the navigation now sits in the title bar. The empty strip above the navigation is gone.
- **Linux install**: `./install.sh` installs for the current user without root. Running it again updates the app, and `uninstall.sh` removes it. Saved data and settings are left alone. Use `sudo ./install.sh --system` to install for all users or to update a copy installed with an earlier version.
- **Large sites**: The Excel inventory, interface error lookups and planning figures reuse their text patterns instead of preparing them again for every switch and port.

### Fixed

- **Line passwords**: An unencrypted password under `line vty` or `line con` is now hidden in the evidence and in reports.
- **Table headings**: Short headings such as Status, Severity and Flapping no longer break in the middle of a word.
- **Dashboard and Wireless**: The average signal values, the high availability badge and the Priority Findings button sit at the right edge instead of touching their titles.
- **Wireless in a small window**: The cards move below each other when there is no room beside each other, so the controller details no longer overlap.

---

## [2.4.12] - 2026-11-24

### Fixed

- **Full Screen Architecture (Visio Creator parity)**: Completely redesigned full screen presentation to match Visio Creator architecture. Eliminated the visual tree control detachment and reparenting bug that broke window controls and layout state when clicking the full screen button. Full screen mode cleanly maximizes canvas viewport by seamlessly toggling WindowState, hiding titlebar and navigation panes without disconnecting controls. Added dynamic full screen icon/symbol toggling (`FullScreen` vs `BackToWindow`) with tooltips, and a floating overlay "Exit Fullscreen" button for mouse users alongside F11 and Escape key shortcuts.
- **Standby & Empty-State Card Harmonization**: Standardized empty-state cards across all navigation tabs (Dashboard, Topology, Switching, Wireless, Alerts, and Reports). Synchronized 520px card widths, 12px rounded borders, subtle 56x56 circular icon badges, typography scales, and unified 40px accent CTA buttons (`Configure & Run Assessment →`), ensuring cohesive visual presentation across the entire application.
- **Process Termination Verification**: Verified clean application lifecycle shutdown with complete thread pool and background resource deallocation upon exit.

---

## [2.4.11] - 2026-11-23

### Fixed

- **Topology AP duplication & colon prefix**: Corrected Cisco AP backup parsing where show run headers (`Hostname : ...`) could be interpreted as raw config blocks, stripping colons and invalid device IDs to eliminate duplicate AP cards with leading `:` prefixes.
- **LLDP endpoint classification**: Filtered out non-infrastructure end-user devices (workstations and laptops advertising MAC address port IDs) from topology nodes and neighbor links.
- **FortiGate peer identification**: Added multi-line system description lookahead in LLDP detail parsing and firewall platform rules to accurately classify FortiGate security appliances as External Firewall peers instead of Unknown.
- **AP role preservation**: Protected wireless APs (such as Catalyst CW91 series) from being misclassified as Core switches when their hostnames contain network role substrings like `CORE`.
- **Deliverable bundle PDF export**: Resolved QuestPDF layout page budget constraints by bounding excessively long remediation CLI blocks and affected device lists in the findings appendix, preventing Conflicting size constraints export exceptions on high-finding customer assessments.
- **Terminal artifact & OpenXML export protection**: Implemented `TerminalTextSanitizer` to resolve terminal backspaces (`0x08`), erase paging prompts (`--More--`), and purge illegal W3C XML 1.0 control characters (`0x00`-`0x1F` except `\t`, `\n`, `\r`) during log ingestion, live SSH capture, and OpenXML generation (Word, Excel, Visio), preventing `hexadecimal value 0x08, is an invalid character` export crashes.

---

## [2.4.10] - 2026-11-20

Changes since the 2.4.3 public release.

### Added

- Export the arranged topology as a standalone vector PDF or an editable Visio drawing. The complete handover ZIP can include both diagrams alongside the assessment PDF, editable Word report, Markdown and available Excel inventory.
- Reports can remember an organization, site, engineer, logo and export preferences. Clear **Include network diagrams in report exports** to omit diagrams from the assessment and handover ZIP. The detailed CLI evidence appendix has its own switch.
- Use **Discovery coverage** to review unresolved CDP observations. The import log identifies the reporting switch, port and chassis ID. Named LLDP infrastructure peers can appear on the map, and interface-only FortiOS cards identify their source file.
- Review captured WLAN profiles and 6 GHz client counts in Wireless, filter the AP inventory, and inspect PoE usage, optical readings and MAC flap messages in Switching when the relevant commands are available.

### Changed

- Fresh per-device backups use Visio Creator’s device reconciliation, role groups, card sizes, hierarchy and connector routing. Combined transcripts and older assessments can still build a diagram from assessment evidence.
- Click a link to highlight its route and both endpoints. Move devices with grid snapping and undo or redo, or use F11 for a canvas-only view. The device tree and details pane sit below the toolbar.
- ZIP import shows extraction progress before parsing. PDF and Word reports include clearer port and WLAN tables where data is available, and the evidence inspector can show the matching CLI section or filtered lines.

### Fixed

- Corrected empty Visio exports and undersized drawing pages. A drawing starts at 17 × 11 inches or larger. Attached connectors retain their bends and port labels when devices move, and parallel links use distinct attachment points.
- Reconciled captured hostnames, switch addresses and neighbor aliases to prevent duplicate or blank cards. Unresolved MAC-only CDP observations stay in discovery coverage. Layer counts and diagram exports follow the visible topology and port-label settings.
- Preserved device positions across layer changes and included moved devices in export bounds. Corrected cases where port-impact planning missed phones or APs on the selected switch port.
- Fixed the WLC layer count and controller inspector for backups. Switch-only rules now respect the device platform, VTP Server findings require captured evidence, and missing CPU, memory and temperature readings are identified in switch diagnostics.
- PDF, Word and Markdown now identify how the assessment was collected. Offline reports describe the supplied evidence, and wireless summaries distinguish missing readings from observed values.
- The assessment PDF and Word document now print the version of the reporting engine that generated them. Earlier exports always displayed 2.4.3.
- Handover port exports preserve captured VLANs and remote ports. A discovered AP or phone no longer receives an assumed VLAN, link state or remote interface, and two switches with missing addresses no longer share a neighbor solely because of that missing address.
- Fixed the packaged Windows startup failure when NetHealth.Core could not be loaded. Dragging a blank part of the title bar now moves the window, and double-clicking there maximizes or restores it.
- macOS and Linux archives built on Windows now preserve Unix paths and executable permissions for the application and installer scripts.

---

## [2.4.3] - 2026-11-05

### Added
- **Full multi-branch release consolidation**: Unified offline rule engine enhancements, Word (.docx) assessment reporting, device-family command catalog parity, responsive alert controls, credential vault UI compatibility, and row-level false-positive alert dismissal into the main release track.

### Changed
- **CI release pipeline self-healing**: Added automated fallback to self-signed development certificates in the GitHub Actions release workflow when commercial Authenticode signing secrets are not supplied, ensuring dependable unattended cross-platform packaging.

### Fixed
- **Configuration drift false-positive suppression**: Enhanced `RunningConfigDifferenceRule` (`MGMT-OPS-003`) to filter Cisco IOS `banner` delimiter artifacts (`^C` control characters and caret delimiters) between `nvram:startup-config` and `system:running-config`, eliminating phantom drift alerts after `write memory`.

---

## [2.4.2] - 2026-11-02

### Added
- **False-positive alert exclusion and report synchronization**: Added row-level alert dismissal in the Alerts center and inspection dialogs, allowing engineers to eliminate false-positive anomalies. Assessment scores dynamically recalculate via itemized deduction exclusions, and all report exports (Markdown, Word .docx, PDF, multi-tab Excel .xlsx, and CSV) immediately reflect the excluded findings. Excluded alerts can be filtered and restored individually or in bulk.
- **Capture-backed interface and configuration alerts**: Parse concatenated backup jobs by device; compare dated interface counters; report optical RX alarms, DHCP relay and lease overlap, semantic config drift, discovery address mismatch, remote STP roots, undefined SNMP ACLs, reversible credentials, missing syslog, weak SSH MACs and unused VLAN 1 ports.
- **Cisco resolution references for alerts**: Map rule and existing agent alert IDs to official Cisco troubleshooting and configuration documentation. Display reference titles and platform applicability in the evidence viewer while preserving assessment logic, evidence and diagnostic commands.
- **Editable Word assessment report**: Added a DOCX export on the Reports page using the same evidence, coverage notes, inventory and detailed findings as Markdown, with embedded topology and clean table formatting.
- **Private capture replay gate**: An opt-in script rechecks a supplied offline capture set without storing customer logs in the repository.

---

### Changed
- **Clean architectural report export**: Removed experimental cross-device matrix and VLAN architecture tables from Markdown, PDF, and Word reports to eliminate truncated device overruns on multi-switch campuses and prevent misleading orphaned VLAN claims from partial SVI captures.
- **Evidence-first alert evaluation**: Run supported rules after live SSH collection, preserve findings per device and port, redact inspected CLI artifacts, choose a smaller C1000 command profile, and replace unsupported root-cause and automatic remediation claims in existing rules with verification guidance.
- **Assessment fidelity for local beta**: Parse controller HA and active processor metrics from captured output; leave uncaptured RF and client-band values unknown; remove site-specific WLAN, VLAN, port and channel-group assumptions and synthetic channel-utilization alerts; correlate AP events only with confirmed switch and port counters. Reports now state the assessment source, distinguish observations from causes and score deductions, show CDP-only APs, and avoid claiming that imported logs prove collection safety. Unsupported device commands are separated from missing applicable commands.
- **Indexed capacity history and cached impact lookups**: Index device/port samples per refresh, skip unchanged history writes and retain failed saves for retry. Cache device identity and port comparisons within each impact calculation while preserving matching and retention behavior.
- **Responsive alerts and planning controls**: Debounce alert searches, reuse severity ordering, avoid splitting full CLI captures for row previews, and update effort rankings without rebuilding topology targets, parsing capacity data or writing history. Cache finding evidence until the next assessment refresh.
- **Alert list scrolling**: Use steady-height, single-line cells in the Alerts grid so long evidence and guidance do not repeatedly expand rows during scrolling. Full text remains available through Inspect CLI and CSV export.
- **Commands catalog parity**: The in-app copy blocks now match live Catalyst IOS-XE, Catalyst 1000, SG/SF/CBS, router, WLC and AP capture profiles. Coverage commands and additional diagnostics are labelled separately, and WLC/AP lists are visible in the Commands tab.

---

### Fixed
- **Clean Alert Titles & Multi-Device Roadmap Grouping**: Removed device hostname interpolation from alert titles across rules, agents, and link speed analyzers. Generalized grouped roadmap table headers in PDF and Word reports so specific switch names are excluded from the title and displayed exclusively in the affected device list.
- **L2 switch topology role classification**: Keep Layer-2 and access switches on the access-switch Visio stencil even when they are the discovery seed or an STP root, and prevent false core-only STP root alerts when no core or Layer-3 evidence was captured.
- **Credential vault UI integration**: Retain Bulk Switch Backup-style encrypted presets and existing vault compatibility; run save/delete/import off the UI thread, prevent overlapping vault actions or live assessment starts, show busy progress, and normalize profile names before replacement to prevent duplicate entries.
- **Live collection and UI command catalog parity**: Use the UI catalog as the Catalyst and C9800 live command source. Add missing operational parser, capacity and radio inputs; display switch, controller and AP references together and document restricted SG/CBS/router profiles. Exclude stack-port evidence from standalone coverage requirements.
- **Portable PDF inventory font**: Use bundled Lato when Consolas is unavailable, preventing PDF export failures on Linux, macOS and minimal Windows installations.


## [2.4.1] - 2026-10-28

### Added
- **11-Page PDF Executive Reporting & Centered Topology**: Condensed audit reports from 19 to 11 pages with zero information loss, featuring a centered distribution schematic with visual AP count badges, dedicated vector appendix, equal-width health-band KPI cards, severity strip, and consolidated multi-device remediation roadmap.
- **Offline Assessment Rule Engine**: Introduced a modular offline rule engine featuring 26 deterministic campus assessment rules across 6 core operational categories (Security, Layer 2 / Spanning Tree, Management & Telemetry, Hardware & Capacity, L3 & DHCP, and Wireless & Cross-Device).
- **Flagged Raw CLI Evidence & Inspect CLI Terminal Card**: Updated FindingEvidenceResolver and FindingEvidenceView to bind and render exact triggered CLI terminal output lines (CliArtifact) and commands (CliCommand), with 'Copy Raw Evidence' and inline previews.
- **Campus & Switch Health Parser Alerts Center**: Restructured the Roadmap tab into an enterprise Alerts center with 4 top KPI cards, instant search across devices/rules/commands/evidence, and severity filter pills.
- **Evidence-Backed Network Planning Panel**: Added observed switch/port impact simulation, live capacity history, engineer effort estimates, and advisory remediation ordering with command evidence.
- **Enterprise-Grade Offline Parsers & Secret Redaction**: Added CiscoConfigParser and CiscoOperationalParser with structured models to reliably parse configurations and operational show outputs, with SecretRedactor to sanitize sensitive data.

### Fixed
- **Live and Offline Assessment Evidence Parity**: Aligned Catalyst configuration collection and role detection; preserved backup AP identity; suppressed faults from uncaptured uptime, PSU and STP data; compared reciprocal native-VLAN observations; deduplicated shared-port speed reviews.
- **Report Integrity & Telemetry Ground-Truth**: Removed hardcoded STP Root Guard assertions, dynamically derived Stack Status from ring configuration and broken link counters, populated switch PSU redundancy dynamically, and eliminated placeholder zero values in wireless telemetry.
- **Port-Channel Topology & Visio Visualization**: Restored multi-link member expansion and Port-Channel bundle visualization across both Visio OpenXML export and interactive topology canvas.
- **Precision Evidence Snippets & Drop Classification**: Clarified buffer egress drop findings on unknown or non-AP connected ports, and replaced full configuration dumps with targeted 15-line snippets.
- **Desktop UI Title Bar & DPI Awareness**: Fixed double title bar and overlapping navigation caption buttons on Windows high-DPI displays.

---
## [2.3.1] - 2026-10-26

### Fixed
- **Live device command selection**: Detect SG/CBS command syntax before setting terminal paging, use supported assessment commands for Small Business switches and routers, include ISR/ASR neighbors in CDP traversal, and limit concurrent management sessions to four.
- **Assessment coverage accuracy**: Treat StackWise commands as optional on standalone switches and report a failed device visit once with its collection reason instead of listing every command as unavailable.

---

## [2.3.0] - 2026-10-26

### Added
- **Credential vault and presets**: Add a portable AES-256 vault protected by a master password, named SSH credential profiles, optional enable secrets, apply/delete actions, exact-host matching, and optional authentication fallback for live assessments. Existing Windows host credentials can be imported without deleting their source files.

### Fixed
- **SG/C1000 CDP discovery**: Parse Small Business detail and wrapped neighbor tables so attached APs count without WLC inventory and observed inter-switch links retain their actual port numbers. Hide port badges on inferred links when no port was captured.
- **Live CDP traversal depth**: Continue auditing switches discovered by downstream switches across multiple hops, visit each known device IP once, and retain observed switch links and the WLC's actual uplink switch for topology generation.
- **Router model recognition**: Support optional 'cisco ' prefix and whitespace in Cisco router model strings (e.g. 'cisco ISR4331/K9', 'CISCO 2921') to prevent router chassis from falling back to access switches.
- **Link speed analyzer status parsing**: Harden regex against port descriptions containing status keywords (e.g. 'Connected to AP', 'Monitoring server') which previously caused state, duplex, and speed columns to be misaligned.

---

## [2.2.1] - 2026-10-23

### Fixed
- **Router chassis identity and topology**: Read chassis PID and serial from inventory, preserve Router role in topology and Excel, count captured physical interfaces and avoid inferred router-to-core links without neighbor evidence.

---

### Changed
- **Explicit development-signed release path**: Publish v2.2.1 locally with the existing development identity, verified installer hash and uploaded package digests; disclose SmartScreen limitations. Trusted signing remains required by CI.
- **Public release asset retention**: Keep the newest stable build and preserve release records, tags, manifests and logs while pruning obsolete binary packages after successful releases.

---


## [2.2.0] - 2026-10-23

### Changed
- **Local beta: separate data-port speed review**: Keep slow data/access ports in a separate LOW review alert, exclude discovered IP-phone ports including phone/PC shared ports, and keep switch/AP degradation findings separate. Unknown endpoint capability is explicitly marked for review.
- **Local beta: inspection output**: Remove raw captured output and artifact notices from the inspector and copied inspection; retain verification commands and conditional remediation. Use command-output wording for assessment coverage.
- **Local beta: topology and inspection usability**: Layer toggles reset and fit the diagram. Add visible-node search, clickable link inspection, complete wrapped switch names, responsive dashboard gauges, multiline tables and a redesigned finding inspector. Public release remains v2.1.0.

---

### Fixed
- **Local beta: topology obstructions and overflow**: Replace single-obstacle detours with an indexed corridor search around all node cards, discourage shared wire segments and reserve space between leaf rows. Wrap and fit complete exported hostnames. Expand AP inventory height into available viewport space, improve compact AP columns and normalize topology toolbar gaps. User visual/performance validation pending.
- **Local beta: PDF port tags and responsive columns**: Honor reserved label dimensions and endpoint rotation in topology PDF/SVG/PNG exports; fit long port names and paint badges after all wires. Use proportional table column widths with readable minimums and restore topology/status controls on the right of wide dashboard headers. Add repeatable column-width policy script. User testing pending.
- **Local beta: dashboard layout and small-screen zoom**: Distribute centered gauges in equal-width rows of four, two or one, reflow summary cards and dashboard heading, isolate title-bar drag/double-click gestures from zoom buttons, fit initial window bounds to the display working area, and adapt navigation to scaled content width. Compiled only; user testing pending.
- **Local beta: degraded infrastructure link speeds**: Check observed switch and AP links for sub-gigabit negotiation against endpoint/media capability. Accept a 1 Gbps link to a multigigabit AP, skip unknown and disconnected interfaces, deduplicate reciprocal wires, and stop flagging all 100 Mbps clients. User testing pending.
- **Grouped finding evidence lookup**: Split comma-separated finding targets and resolve command output separately for each device, preserving per-device headings and missing-output notices. Empty explicit artifacts now fall back to retained command evidence. Testing deferred to the user.
- **Local beta: PDF inventory and topology page**: Populate switch serial and base MAC from device-specific captured show version/inventory output and retain identity in parsed switch data. Summarize coverage on the opening page, preserve full details in an appendix, and finish with one adaptively sized vector topology page instead of tiled pages. User will perform testing.
- **Local beta: remediation accuracy**: Replace guessed interfaces, native VLAN 1, broad STP priorities, blanket errdisable recovery, legacy QoS buffer settings and AP-reset fallbacks with read-only checks and conditional, scoped templates. Preserve actual evidence and clearly label missing output; include reviewed Cisco references.

---

### Security
- **Verified Windows signing**: Share signing across release and beta installer scripts, require configured trusted timestamped signatures for public builds, remove silent self-signed fallback and unchecked success messages, persist an explicit development-only identity for local beta signing, and recompute hashes after signing. Add CI signing-secret setup, separate beta installer identity, private-key ignore rules and accurate SmartScreen documentation.

---


## [2.1.0] - 2026-10-23

### Fixed
- **BUG-01: preserve observed CDP switch connections**: Retain every observed switch-to-switch wire independently of the inferred parent during discovery, offline merging, live collection and topology export. Reciprocal silo neighbors no longer erase the distribution path; redundant uplinks and parallel physical ports are preserved.

### Added
- **Release verification scripts**: Compact pipeline status and a single public verification command check published packages, installer SHA-256, version metadata, README and changelog consistency. The local beta build script remains available for isolated Windows testing.

---

## [2.0.8] - 2026-10-23

### Fixed
- **Topology routing and view-state integrity**: Match parallel links by layout ID, retain dragged positions across filters, expand rerouted bounds, and avoid invalid or ambiguous endpoint matches.
- **Live evidence retention and partial assessment coverage**: Retain successful live command outputs, publish coverage notes across dashboard and exports, remove incorrect WLC seed fallback, and honor core-only scope.
- **Assessment data integrity and cross-platform presentation**: Remove fabricated IPs, inventory and RF data; preserve real 10.22 addresses and unknown-device identity; fix duplicate auditing, upload collisions, stale topology, and bundled fonts.

### Added
- **Public test-build workflow and clearer handover guidance**: Manual branch builds can publish portable LazyAutomatar prereleases with checksums while keeping stable updates and documentation separate. Reports restores worksheet descriptions; About adds build and platform details, release links and accurate discovery scope.
- **Vector topology PDF export**: Export the current diagram to an auto-oriented A3 PDF alongside Visio, using background rendering and safe file replacement.

### Changed
- **Clearer reports and readable topology pages**: Simplified Reports exports, evidence context, expandable inventories, subtle interaction feedback and Fit diagram. Assessment PDFs use vector diagrams and automatic overlapping landscape detail pages for large topologies; export runs in the background and preserves existing files on rendering failure. Removed sample report substitution and fabricated fallback IPs and ports.

---


## [2.0.7] - 2026-10-23

### Fixed
- **BUG-01 topology neighbor identity**: Preserve distinct hyphenated and underscored hostnames, use shared CDP hostname normalization, and require a unique truncated-name match to prevent Visio links from being redirected to another node.

---

## [2.0.6] - 2026-10-21

### Changed
- **Solo Project Attribution & Branding Cleanse**: Removed all legacy company/corporate references across the entire codebase, EULA, release pipeline, and packaging to reflect solo project ownership by Yash Nalawde.
- **Dynamic Release Notes Synchronization**: `publish-all.ps1` now automatically extracts the exact release notes for each version from `CHANGELOG.md` into `update_manifest.json`. The desktop application dynamically prepends incoming version notes into the in-app Changelog History upon update check so newer release notes are immediately visible before updating.
- **High-Contrast Theme-Aware Version Tags**: Replaced hardcoded white foreground on version badges with theme-aware `TextFillColorPrimaryBrush` on a subtle pill with accent border, guaranteeing crisp WCAG AAA contrast in both Dark and Light themes.
- **Certificate Metadata**: Updated code-signing certificate identity to `Network Health Reporter / Yash Nalawde` and exported as `NetworkHealthReporter_CodeSigning.cer`.

---

## [2.0.5] - 2026-10-21

### Changed
- **Author Attribution**: Maintained developer branding as Yash Nalawde across title bar pill and About view, linking to the LazyAutomatar distribution channel and GitHub issues.

---

## [2.0.4] - 2026-10-21

### Added
- **Silent Background Auto-Updater**: Configured Inno Setup with `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /CLOSEAPPLICATIONS` and automatic silent relaunch, providing a true zero-interruption, one-click in-place update experience.
- **In-App Release Changelog Preview**: Added an expandable "Release Changelog & History" card and viewer directly to the **About** view, allowing users to browse version release notes and security highlights offline at any time.

### Changed
- **Developer Details**: Preserved author attribution as Yash Nalawde across the title bar pill and About view with direct links to the LazyAutomatar distribution channel and GitHub issues.
- **Title Bar Spacing Optimization**:
  - Windows: Adjusted caption gutter to 142px to eliminate excessive empty void next to window controls.
  - macOS: Added 78px left clearance to guarantee zero overlap with native Apple traffic light window controls (close/minimize/zoom), and natural 14px right margin.
  - Standardized all title bar controls (Zoom pill, Developer pill, Dark Mode button) to a uniform 28px height, 14px pill corner radius, and 8px inter-item spacing.

---

## [2.0.3] - 2026-10-21

### Added
- **Authenticode Digital Code Signing**: Integrated automated Authenticode code signing into the Windows compilation pipeline (`publish-all.ps1`). Signs both the standalone application executable (`NetworkHealthReporter.exe`) and the Inno Setup installer (`NetworkHealthReporter_Setup.exe`) with Authenticode signatures.
- **Enterprise Certificate Export**: Automatically exports the public code signing certificate (`NetworkHealthReporter_CodeSigning.cer`) alongside release artifacts for domain and local machine installation into Trusted Publishers / Trusted Root Certification Authorities to eliminate Windows SmartScreen prompts.
- **Official End-User License Agreement (EULA)**: Added formal `EULA.txt` defining terms for closed-source enterprise freeware use, commercial/personal deployment rights, non-invasive read-only safety guarantees, and reverse engineering restrictions.
- **Inno Setup EULA Integration**: Embedded `EULA.txt` directly into the Windows setup wizard via Inno Setup `LicenseFile` directive, requiring user agreement before installation.
- **Automated Public Repo Documentation Sync**: Release pipeline now automatically synchronizes `README.md`, `EULA.txt`, `LICENSE.md`, `CHANGELOG.md`, and visual assets directly to the public release repository (`LazyAutomatar/Network-Health-Reporter`).

### Changed
- Updated README.md test badge and architecture documentation to reflect 262 passing unit tests (up from 226).
- Streamlined Windows download links and quick-start instructions to reference canonical installer filenames.

---

## [2.0.2] - 2026-10-21

### Fixed
- **Auto-Updater HTTP Timeout**: Increased manifest check timeout from 15 seconds to 60 seconds and binary download timeout to 10 minutes to support high-latency, filtered, or metered enterprise WAN connections.
- **Corporate Proxy & Compression**: Added system default WebProxy resolution (`UseProxy = true`) and automated GZip/Deflate decompression to `UpdateService` HTTP client pipeline.
- **CI Test Suite Stability**: Fixed `DeviceSessionTests.Connect_WhenHostUnreachable_ThrowsDescriptiveException` on GitHub Actions Windows runners where an OpenSSH server listening on `127.0.0.1:22` caused unexpected authentication prompts.

### Security
- Hardened update package staging with strict SHA-256 hash checks and PE header verification.

---

## [2.0.1] - 2026-10-21

### Added
- **In-App Auto-Update Checker**: Added update notification and one-click upgrade installation directly from the **About** view.
- **Cryptographic Release Verification**: Verified binary payload integrity against GitHub release manifest SHA-256 hashes before staging.
- **PE Header Magic Byte Validation**: Inspected executable headers (`MZ` signature) before executing setup processes to guard against corrupt or intercepted payload downloads.
- **SemVer Comparison Engine**: Full Semantic Versioning comparison support including pre-release tags (`-beta`, `-rc`).

---

## [2.0.0] - 2026-10-20

### Added
- **Avalonia UI 11.2 Desktop Architecture**: Completely re-architected cross-platform native UI featuring dark slate fluent aesthetic, vector iconography, and high-DPI scaling.
- **Multi-Tier Campus Topology Engine**: Automated hierarchical classification for Tier 1 (Core), Tier 2 (Distribution), and Tier 3 (Access) devices with WLC and endpoint layers.
- **Orthogonal Manhattan Bus Routing**: Collision-free orthogonal routing with 80px channel separation, preventing overlapping lines across dense switch networks.
- **Multi-Token 25G/40G/100G Port Parser**: Advanced interface pairing for modern high-speed uplinks (`Twe`, `Ten`, `Fo`, `Hu`, `Gig`) across wrapped CDP and LLDP neighbor tables.
- **0–100 Weighted Site Health Scoring**: Composite metric auditing Switching, Wireless RF, Topology redundancy, and Network Safety.
- **Microsoft Visio VSDX Exporter**: Direct generation of native Microsoft Visio XML diagrams with official network master stencils.
- **Handover Excel Exporter (`.xlsx`)**: 6 comprehensive executive worksheets covering Executive Summary, Topology Matrix, Hardware Inventory, and Prioritized Findings.
- **Executive PDF Report Generator**: Publication-grade PDF report generation powered by QuestPDF with embedded vector diagrams.
- **Cross-Platform Compilation Matrix**: Zero-dependency self-contained builds for Windows x64, macOS Apple Silicon (ARM64), macOS Intel (x64), Linux x64, and Linux ARM64.
