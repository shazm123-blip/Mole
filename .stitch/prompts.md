# Mole UI — Stitch Enhanced Screen Prompts

> **Usage with Stitch MCP (`stitch::generate-design`)**:
> 1. First create a Stitch project (`create_project`, title: `Mole macOS Companion`) and upload `.stitch/DESIGN.md` to create the project-level Design System (`create_design_system_from_design_md`).
> 2. Then pass each prompt below directly to `generate_screen_from_text` with `deviceType: "DESKTOP"` and the project's `designSystem` ID.
> 3. Following `stitch::generate-design` rules, these generation prompts contain **pure layout, structure, content, and interaction intent** — zero hex codes, font names, or duplicate theme tokens, so Stitch inherits styling cleanly from `.stitch/DESIGN.md`.

---

## Screen 1: System Status Dashboard (`status-dashboard`)

**Target CLI Module:** `mo status`

```markdown
A compact, read-only macOS system health and live telemetry desktop dashboard for Mole, engineered for instant hardware diagnostics, resource pressure scanning, and process inspection without dashboard clutter.

**PLATFORM:** Desktop macOS Utility Application (1280x820 desktop-first)

**PAGE STRUCTURE:**
1. **Left Fixed Navigation Sidebar:**
   - Top brand header displaying the minimalist Mole silhouette emblem, "Mole" wordmark, and version tag.
   - Three grouped navigation sections with icon-label rows:
     - MONITOR: "Status" (active), "Disk Analyze"
     - RECLAIM: "Deep Clean", "Uninstall Apps", "Purge Artifacts", "Installers", "App Slim"
     - MAINTAIN: "Optimize", "History"
   - Sidebar footer showing host chip summary ("MacBook Pro · M4 Pro · 32GB") and a compact "Whitelist" link.

2. **Top Toolbar Header:**
   - Left: View title "System Status", live streaming indicator dot, and an inline composite Health Score pill reading "Health 92 · Optimal".
   - Right: Machine spec metadata ("macOS 26 · Uptime 6d 14h"), a subtle toggle icon button labeled "K · Mascot" (toggles the signature minimal ASCII mole/cat companion badge), a "C · 8 Cores" selector, and a "Copy JSON" action button (`mo status --json`).

3. **Main Telemetry Grid (Two-Column Asymmetric Instrument Layout):**
   - **Row 1 Left — CPU Card:** Total utilization horizontal bar (45.2%), load average readout (0.82 / 1.05 / 1.23 across 8 cores), and compact per-core mini progress rows for Core 1 through Core 4 with tabular right-aligned percentages.
   - **Row 1 Right — Memory Card:** Memory pressure status tag ("Normal"), segmented horizontal bar showing Active, Wired, and Compressed segments (18.7 / 32.0 GB · 58.4%), plus crisp Free (13.3 GB) and Swap (0 B) rows.
   - **Row 2 Left — Disk & Storage I/O Card:** Internal APFS volume capacity bar (67.2% used · 156.3 GB free), SMART health status ("Verified"), and live Read (2.1 MB/s) / Write (18.3 MB/s) segmented activity meters.
   - **Row 2 Right — Power & Thermals Card:** Battery level bar (100% · Charged), Battery Health ("Normal · 423 cycles"), SoC temperature (58°C), and fan speed (1200 RPM).
   - **Row 3 Left — Network Card:** Active routed interface badge ("utun4 · Tunnel Active" to reflect tunnel-aware routing without double-counting), compact Download sparkline (0.54 MB/s), Upload sparkline (0.02 MB/s), and detected HTTP proxy indicator.
   - **Row 3 Right — Processes & Diagnostics Card:** Read-only Zombie process diagnostic banner ("3 Zombies · Parent: Google Chrome (PID 4242) ×3 · Read-only"), followed by top CPU-consuming processes list (Code 42.1%, Chrome 28.3%, WindowServer 9.4%) with mini horizontal load bars and memory footprints.

4. **Bottom Command Mirror Footer:**
   - Slim full-width status bar showing the exact CLI command `mo status --watch --interval 2s` with a copy button on the left, and keyboard shortcut hints (`K Mascot · C Cores · ⌘R Refresh`) on the right.
```

---

## Screen 2: Deep Clean & Dry-Run Workbench (`deep-clean`)

**Target CLI Module:** `mo clean`

```markdown
A safety-first macOS deep cleanup desktop workspace for Mole featuring a master-detail layout, dry-run preview mode by default, categorized cache breakdown, and transparent path-level safety inspection before any file is removed.

**PLATFORM:** Desktop macOS Utility Application (1280x820 desktop-first)

**PAGE STRUCTURE:**
1. **Left Fixed Navigation Sidebar:**
   - Consistent Mole sidebar with "Deep Clean" active under the RECLAIM group and a subtle badge showing reclaimable size ("4.52 GB").

2. **Top Action & Safety Control Header:**
   - Left: View title "Deep Clean" and hardware context ("Apple Silicon · 219.0 GB Free").
   - Center: Segmented safety mode switch with "Dry Run (Preview)" currently active and "Execute Clean" beside it, paired with an explicit route badge ("Permanent Delete · Review First") and a "System Admin: Skipped" pill showing unprivileged scope toggle.
   - Right: Secondary "Manage Whitelist" button and primary CTA button "Run Dry-Run Preview" (or "Review & Clean 4.52 GB").

3. **Dry-Run Notice Strip:**
   - Compact full-width inline banner stating: "Dry-run mode active — inspecting 97 items across 5 categories. No files will be modified until you switch to Execute and confirm."

4. **Master-Detail Split Workspace (65% Left / 35% Right):**
   - **Left Pane — Categorized Cleanup Checklist:**
     - Filter search input and "Select All Safe" / "Expand All" controls.
     - Collapsible category groups with item counts and right-aligned tabular sizes:
       - "User Essentials": User app cache (18 items, 2.40 GB, checked), User app logs (7 items, 12.8 MB, checked), User Trash `~/.Trash` (9 items, 410 MB, checked, with hint "Exclude via Whitelist").
       - "App Caches": App Store cache (8 items, 248.5 MB, checked).
       - "Browsers": Safari cache (24 items, 642.1 MB, checked), Chrome cache (31 items, 1.20 GB, checked).
       - "Developer Tools": npm cache (cleaned/ready, 384 MB, checked), pnpm cache (locked/skipped badge: "Skipped — pnpm busy").
       - "Orphaned Leftovers": Uninstalled app remnants (3 items, 118 MB, checked).
   - **Right Pane — Selected Category Safety Inspector:**
     - Header for currently focused row ("Developer Tools · npm cache").
     - Deletion route summary card ("Permanent removal · Logged to operations.log").
     - Scrollable list of exact resolved file paths with individual sizes and a per-path "Protect in Whitelist" toggle button.
     - Built-in protection summary note showing active guards ("Protected: /System, com.apple.*, active PowerLog DBs, Git locks").

5. **Bottom Summary & Command Mirror Footer:**
   - Left: CLI command mirror `mo clean --dry-run` with Copy button.
   - Right: Projected space delta summary ("Reclaimable: 4.52 GB · Projected Free: 223.5 GB (+4.5 GB)").
```

---

## Screen 3: Smart App Uninstaller (`smart-uninstall`)

**Target CLI Module:** `mo uninstall`

```markdown
A thorough, transparent macOS application uninstaller interface for Mole that separates app bundles, bundle-identifier data, shared/kept personal data, and read-only configuration references, routing removals to Trash by default.

**PLATFORM:** Desktop macOS Utility Application (1280x820 desktop-first)

**PAGE STRUCTURE:**
1. **Left Fixed Navigation Sidebar:**
   - Consistent Mole sidebar with "Uninstall Apps" active under RECLAIM.

2. **Top Action Header:**
   - Left: View title "Uninstall Apps" with selection counter ("1 of 42 apps selected · 4.20 GB").
   - Center: Inline search bar ("Filter apps by name or bundle ID") and sort dropdown ("Sort: Largest First" / "Least Recently Used").
   - Right: Deletion route toggle ("Move to Trash (Default)" vs "Permanent"), a "Keep Personal Data" option toggle, and primary CTA button "Review Uninstall (4.20 GB)".

3. **Master-Detail Split Workspace (45% Left / 55% Right):**
   - **Left Pane — Installed Applications List:**
     - Dense selectable rows displaying app icon placeholder, app name, source tag ("Homebrew Cask", "Direct", "App Store"), right-aligned total footprint, and last-used age:
       - "Adobe Photoshop 2024" (checked & focused) · 4.20 GB · 2mo ago
       - "IntelliJ IDEA" (unchecked) · 2.80 GB · 3d ago
       - "Premiere Pro" (unchecked) · 3.40 GB · 2w ago
       - "Figma" (unchecked) · 612 MB · Today
       - "Docker Desktop" (unchecked) · 1.84 GB · 1d ago
   - **Right Pane — Removal Plan & Data Boundary Inspector:**
     - Selected app header: "Adobe Photoshop 2024", bundle ID `com.adobe.Photoshop`, install path `/Applications/Adobe Photoshop 2024/...`, and Trash safety badge ("Will move to Trash · Reversible").
     - Section 1 — "App Bundle & Identifier Data (Selected to Remove)": checkboxes for `.app` bundle (3.92 GB), `~/Library/Preferences/com.adobe.Photoshop.plist` (42 KB), and Caches (280 MB).
     - Section 2 — "Personal Data Kept by Default" (with keyboard hint `D · Choose personal data`): clearly separated list of user-authored/shared data paths such as `~/Library/Application Support/Adobe/Adobe Photoshop 2024`, unchecked by default with explanation ("Preserved unless explicitly opted in; shared sibling app data is protected").
     - Section 3 — "Configuration References (Read-Only Notice)": informational box listing detected shell, Hook, or MCP config references by file and line number (`~/.zshrc:48`), clearly noting "Mole lists references only and does not edit your dotfiles".

4. **Bottom Command Mirror Footer:**
   - Left: CLI command mirror `mo uninstall --dry-run` with Copy button.
   - Right: Keyboard hints (`Space Select · D Personal Data · ↵ Confirm Uninstall`).
```

---

## Screen 4: Interactive Disk Analyzer (`disk-analyze`)

**Target CLI Module:** `mo analyze`

```markdown
A high-density interactive disk usage explorer for Mole inspired by terminal disk analyzers, prioritizing rapid directory drill-down, proportional horizontal usage bars, large file detection, honest partial-scan indicators, and safe Trash removal.

**PLATFORM:** Desktop macOS Utility Application (1280x820 desktop-first)

**PAGE STRUCTURE:**
1. **Left Fixed Navigation Sidebar:**
   - Consistent Mole sidebar with "Disk Analyze" active under MONITOR.

2. **Top Path & Scope Header:**
   - Left: Interactive breadcrumb path bar (`Macintosh HD` > `Users` > `alex` > `Home`) and scan target switcher dropdown ("Home", "User Library", "Applications", "External Volumes `/Volumes`", "Temp `/private/tmp`").
   - Right: Search/filter input (`/`), sort control ("Size Descending"), "Refresh Scan" button, "Export JSON" button (`mo analyze --json`), and free-space readout ("302.1 GB free").

3. **Disk Allocation Overview Strip:**
   - Slim horizontal stacked allocation bar showing top-level breakdown for the current directory, accompanied by total scanned size ("157.5 GB · 42,187 files"), an APFS clone accuracy badge ("APFS clones counted once"), and a clear status indicator ("Scan Complete" or subtle "Partial (+)" legend).

4. **Main Split Explorer Workspace (70% Left / 30% Right):**
   - **Left Pane — Ranked Directory & File Usage Table:**
     - Selectable rows with multi-select checkboxes, rank index, proportional horizontal fill bar, exact percentage, folder/file name, age tag (e.g., `>3mo`), and right-aligned monospace size:
       1. `Home` — 47.9% bar — 75.4 GB
       2. `User Library` — 22.0% bar — 34.6 GB
       3. `Applications` — 14.2% bar — 22.4 GB
       4. `System Library` — 10.7% bar — 16.9 GB (with subtle `Partial (+)` indicator for permission-restricted subfolders)
       5. `Old Downloads (90d+)` — 5.2% bar — 8.2 GB · `>3mo`
     - Subtle action row buttons on hover/focus: "Reveal in Finder", "Drill In", and "Move to Trash".
   - **Right Pane — Large Files & Selected Item Drawer:**
     - Top section: "Largest Single Files in Scope" compact list (`backup.zip` 8.79 GB, `xcode-sim.dmg` 5.12 GB, `dataset.parquet` 2.41 GB) with quick checkbox selection.
     - Bottom section: Selected items staging card showing total selected size and a safe "Move Selected to Trash" confirmation button (never silent permanent delete).

5. **Bottom Command Mirror Footer:**
   - Left: CLI command mirror `mo analyze ~/Documents` with Copy button.
   - Right: Keyboard navigation hints (`↑↓ / jk Navigate · ↵ Open · Space Mark · O Reveal in Finder · ⌫ Trash`).
```

---

## Screen 5: Developer Artifact Purge, App Slim & Installers (`dev-tools-reclaim`)

**Target CLI Modules:** `mo purge`, `mo slim`, `mo installer`

```markdown
A specialized developer reclamation workspace in Mole featuring a top sub-navigation tab bar for Purge (project build artifacts), Slim (Apple Silicon universal binary thinning), and Installers (DMG/PKG cleanup), shown with the "Purge Project Artifacts" tab active and a compact preview card of the "App Slim" safety verification pipeline.

**PLATFORM:** Desktop macOS Utility Application (1280x820 desktop-first)

**PAGE STRUCTURE:**
1. **Left Fixed Navigation Sidebar:**
   - Consistent Mole sidebar with "Purge Artifacts" active under RECLAIM.

2. **Top Header with Segmented Module Tabs:**
   - Left: View title "Developer Reclamation" and three clean underline tabs:
     - "Purge Artifacts (6.00 GB)" (active)
     - "App Slim · Apple Silicon (1.85 GB)"
     - "Installers · DMG/PKG (3.83 GB)"
   - Right: "Configure Scan Paths" button (`~/.config/mole/purge_paths`), "Dry Run" toggle pill, and primary CTA button "Review & Purge Selected (6.00 GB)".

3. **Filter & Safety Policy Bar:**
   - Search filter input ("Search project path or artifact name..."), scan roots summary chips (`~/Projects`, `~/GitHub`, `~/dev`), and an explicit safety policy notice ("Artifacts modified in the last 7 days are unselected by default; nested Git repos, tracked files, and deployment keys are protected").

4. **Main Project-Grouped Artifact Tree Table (Full-Width with Right Summary Drawer):**
   - **Left Grouped Tree List (68%):**
     - Project group `~/Projects/website`:
       - `node_modules` — 3.80 GB · `28d idle` · Checked (recommended safe)
       - `dist` — 186 MB · `<1d active` · Unchecked with amber "Recent Activity" badge
     - Project group `~/Projects/rust-app`:
       - `target` — 2.20 GB · `2mo idle` · Checked
       - `dist` — 22 MB · `<7d active` · Unchecked
     - Project group `~/GitHub/cli-worktree`:
       - `.build` — 640 MB · `19d idle` · Checked · subtle "Worktree Safe (preserves worktree)" tag
   - **Right Safety & Execution Inspector (32%):**
     - Summary card: "2 artifacts selected · Est. 6.00 GB freed · Permanent Delete".
     - Verification checklist showing automatic safety guards passed ("No Git-tracked files inside target", "No `.pem`/deployment keypairs detected", "Scan completed within timeout budget").
     - Secondary compact callout card for adjacent "App Slim" capability: "Universal Apps Ready to Slim: 4 Developer-ID apps · Clone, Codesign & Gatekeeper verified · Original moved to Trash".

5. **Bottom Command Mirror Footer:**
   - Left: CLI command mirror `mo purge --dry-run` with Copy button.
   - Right: Keyboard hints (`[ / ] Jump Project · X Skip Project · / Search · ↵ Final Review`).
```

---

## Screen 6: Bounded System Optimize & Audit History (`optimize-history`)

**Target CLI Modules:** `mo optimize`, `mo history`

```markdown
A split-capability macOS maintenance and auditability screen in Mole combining bounded system optimization tasks with the full operations audit ledger (`operations.log`), emphasizing explainable actions, explicit skip reasons, and complete transparency.

**PLATFORM:** Desktop macOS Utility Application (1280x820 desktop-first)

**PAGE STRUCTURE:**
1. **Left Fixed Navigation Sidebar:**
   - Consistent Mole sidebar with "Optimize" active under MAINTAIN.

2. **Top Header & Quick Diagnostic Strip:**
   - Left: View title "System Optimize & Audit" with system snapshot ("18/32 GB RAM · 616/926 GB Disk · Uptime 6d").
   - Right: "Dry Run" toggle, "Optimize Whitelist" button, and primary CTA button "Run Selected Optimizations".
   - Inline Performance Diagnosis banner: checkmark with "No sustained high-CPU bottleneck detected".

3. **Two-Column Functional Split (55% Left / 45% Right):**
   - **Left Column — Bounded Maintenance Tasks (`mo optimize`):**
     - Categorized task list with clear pre-run status pills, outcome badges, and conflict explanations:
       - "Finder Cache Refresh": QuickLook thumbnails refresh (Ready / Applied), Icon services cache rebuild (Ready / Applied).
       - "Network Cache Refresh": DNS cache flush (Ready).
       - "Database Optimization": CoreDuet & SQLite WAL-safe checkpoint — amber status badge: "Skipped — Close Safari before database optimization".
       - "Disk Health": Filesystem verification — muted status: "Unchanged · Healthy".
     - Outcome summary strip at bottom of column: "2 Applied · 13 Unchanged · 3 Skipped · 1 Unavailable".
   - **Right Column — Operation Audit Ledger (`mo history`):**
     - Header: "Operation History" (`~/Library/Logs/mole/operations.log`) with filter pills ("All", "Clean", "Uninstall", "Slim", "Optimize") and "Export JSON" button (`mo history --json`).
     - Chronological timeline of run sessions grouped by `run_id`, showing timestamp, command badge, attribution status ("Verified Run"), deletion route ("Trash" vs "Permanent"), item count, and reclaimed bytes:
       - Today 14:12 · `clean` · 4.52 GB freed · 97 items · Permanent
       - Yesterday 19:40 · `uninstall` · Photoshop 2024 (4.20 GB) · Moved to Trash
       - Nov 28 11:05 · `slim` · 3 universal apps (1.14 GB) · Codesign verified · Originals to Trash
       - Nov 27 09:20 · `optimize` · 2 optimizations applied · 0 failures
     - Clicking any session expands the exact file-level log entries below.

4. **Bottom Command Mirror Footer:**
   - Left: CLI command mirror `mo optimize --dry-run` with Copy button.
   - Right: Log status indicator ("Audit Logging Active · operations.log").
```
