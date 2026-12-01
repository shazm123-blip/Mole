# Design System: Mole for macOS (Precision Companion UI)

## 1. Visual Theme & Atmosphere

Mole is a terminal-honest, safety-first macOS maintenance and diagnostics toolkit. Its desktop interface translates the clarity of `mo` CLI and Go TUIs (`cmd/status`, `cmd/analyze`) into a calm, high-precision native macOS utility — **Cockpit Dense yet scannable (Density 7/10), Restrained Asymmetric (Variance 5/10), Crisp Hardware-Accelerated Motion (Motion 4/10)**.

The atmosphere is **grounded, clinical, and trustworthy** — like an instrument cluster built by systems engineers rather than a flashy "1-click booster" utility. Drawing directly from Mole's brand visual (`docs/img/big-mole.png`), the UI pairs deep charcoal-forest terminal surfaces with warm bone-ivory typography and a single calibrated mint-green accent reserved strictly for reclaimed space, verified safety, and primary execution states. Every destructive surface prioritizes reviewability: dry-run previews, explicit deletion routing (`Move to Trash` vs. `Permanent`), whitelist protection badges, and an honest CLI command mirror.

## 2. Color Palette & Roles

Strict single-accent system on cool-organic obsidian neutrals. No pure black (`#000000`), no purple/blue AI neon glows, no decorative gradients, and accent saturation strictly below 80%.

- **Obsidian Forest Canvas** (`#0E1211`) — Main window background and outer application frame; deep charcoal with a subtle forest undertone
- **Terminal Graphite Surface** (`#151B19`) — Sidebar navigation, primary workspace cards, and inspection panels
- **Elevated Slate Surface** (`#1B2320`) — Active row highlights, interactive hover states, popover surfaces, and segmented tab indicators
- **Recessed Well Charcoal** (`#101513`) — Inset metric wells, disk breakdown bars, file-path inspection panes, and CLI command mirror bar
- **Moss Hairline** (`#242E2A`) — 1px structural borders, table dividers, and panel separators (used instead of heavy drop shadows)
- **Active Edge Border** (`#32423B`) — Focused inputs, selected cards, and keyboard-navigated row outlines
- **Bone Ivory** (`#F2EFE9`) — Primary headings, key numeric readouts, active navigation items, and primary text (echoes the warm ivory emblem in Mole's mark)
- **Ash Pewter** (`#9AA6A0`) — Secondary body text, file system paths, app metadata, and section descriptions
- **Muted Lichen** (`#67746E`) — Tertiary captions, inactive icons, keyboard shortcut badges, and timestamps
- **Mole Mint** (`#7CC86B`) — **Single primary accent** (saturation ~47%). Primary action buttons, reclaimed-space readouts, active sidebar indicator rail, healthy score badge, and verified-safe checkmarks
- **Mole Mint Subtle** (`rgba(124, 200, 107, 0.12)`) — Soft tinted background for selected chips, active safety badges, and completed-row highlights
- **Dry-Run Amber** (`#E0B052`) — Semantic warning only: dry-run mode banner, skipped/busy item pills, recent `<7d` project activity flags, and app-close prerequisites
- **Trash Slate-Teal** (`#6BA8A9`) — Semantic badge only: reversible `Move to Trash` routing indicator (visually distinct from permanent removal)
- **Destructive Coral** (`#DC6868`) — Semantic danger only: permanent deletion confirmations, sustained high-CPU alerts, failed verification checks, and critical thermal/disk warnings

## 3. Typography Rules

Dashboard-grade sans-serif + monospace pairing. Serif fonts and `Inter` are strictly banned. All numbers, byte sizes, percentages, PIDs, paths, and durations MUST render in monospace with tabular figures (`tabular-nums`) for rock-solid vertical alignment.

- **UI Display & Headings:** `Geist` (fallback: `SF Pro Display`, `-apple-system`) — Tight tracking (`-0.02em`), medium-to-semibold weight (`500`–`600`). Hierarchy is communicated through weight, contrast, and spatial grouping rather than oversized headlines (`20px` view titles, `14px` section headers).
- **UI Body & Labels:** `Geist` (fallback: `SF Pro Text`) — `13px` standard desktop utility scale (`14px` max for descriptions), `1.45` line height, max `65ch` measure for explanatory notes.
- **Technical Data & Monospace:** `JetBrains Mono` (fallback: `Geist Mono`, `SF Mono`) — Mandatory for disk sizes (`4.52 GB`, `186.4 MB`), file paths (`~/Library/Caches/...`), percentages (`47.9%`), load averages (`0.82 / 1.05 / 1.23`), health score (`92`), keyboard hints (`D`, `⌘R`), and CLI command mirror (`mo clean --dry-run`).

## 4. Component Stylings

- **Window Chrome & Sidebar:** Unified macOS-style frameless titlebar with traffic lights, left fixed sidebar (`224px` wide) in Terminal Graphite (`#151B19`) separated by a 1px Moss Hairline (`#242E2A`). Navigation groups: *Monitor* (`Status`, `Analyze`), *Reclaim* (`Clean`, `Uninstall`, `Purge`, `Installer`, `Slim`), *Maintain* (`Optimize`, `History`). Active item uses Elevated Slate fill (`#1B2320`), 2px left Mole Mint rail, and Bone Ivory text.
- **Safety Mode Bar (Top Action Strip):** Every destructive view includes a persistent top control strip containing: (1) a segmented `Dry Run (Preview)` / `Execute` toggle with Dry-Run Amber border when previewing, (2) a non-ambiguous deletion route badge (`Move to Trash · Reversible` in Trash Slate-Teal or `Permanent Delete` in Destructive Coral), and (3) a `Whitelist` quick-drawer button.
- **Buttons:** Subtly rounded corners (`6px`). Primary CTA uses Mole Mint (`#7CC86B`) fill with Obsidian Forest (`#0E1211`) semibold text, flat elevation, zero outer glow, and crisp `-1px` tactile press transition. Secondary buttons use Elevated Slate (`#1B2320`) fill with 1px Moss Hairline border. Destructive confirmation buttons use subtle Destructive Coral outline that promotes to solid fill only inside the final confirmation sheet.
- **Cards & Data Panels:** Gently rounded corners (`10px`), Terminal Graphite (`#151B19`) background, 1px Moss Hairline (`#242E2A`) border, flat elevation (no heavy shadows). In high-density lists (Clean items, Uninstall files, Purge tree), avoid nested card stacks — use clean 1px horizontal hairline dividers and generous row alignment instead.
- **Data Visualizations & Progress Bars:** Crisp segmented or flat horizontal bars (`6px` height, `3px` radius) inside Recessed Well Charcoal (`#101513`) tracks. Network throughput uses compact monospaced sparkline/bar charts; Disk Analyze uses proportional horizontal usage bars aligned with right-justified monospace sizes and percentages.
- **Checkboxes, Badges & Pills:** Custom square checkboxes (`15px`, `4px` radius) with Mole Mint fill when selected and subtle lock icon when protected by whitelist or system guard. Status pills are compact (`20px` height, `4px` radius, `11px` uppercase or monospace): `DRY RUN`, `TRASH`, `PERMANENT`, `PROTECTED`, `PARTIAL (+)`, `VERIFIED`, `SKIPPED`.
- **CLI Command Mirror Footer:** A slim `32px` bottom status bar in Recessed Well Charcoal (`#101513`) showing the exact reproducible CLI command (e.g., `mo clean --dry-run`, `mo slim`, `mo status --watch`) with a one-click Copy button, plus current free disk space delta and Touch ID sudo session indicator.
- **Loading & Empty States:** Precision skeleton bars matching row dimensions and live streaming scan paths (`Scanning ~/Projects/website/node_modules...`) with wall-clock progress; never generic full-screen spinners.

## 5. Layout Principles

- **Desktop-First Native Utility Grid:** Target viewport `1280×820` (fluid down to `1024×680`). Fixed `224px` left navigation sidebar + fluid main workspace (`1fr`) with `20px` outer padding and `16px` grid gutters.
- **Asymmetric Split Workspaces:** Actionable cleanup views (`Clean`, `Uninstall`, `Purge`, `Slim`) use a 60/40 or 65/35 master-detail split — selectable grouped list on the left, live path inspection / safety verification / personal-data breakdown inspector on the right. No centered marketing hero layouts.
- **One-Screen Summary Density:** Status dashboard fits CPU, Memory, Disk, Power/Thermals, Network, and Processes into a clean 2-column CSS Grid above the fold without vertical hunting.
- **Strict Spatial Separation:** Zero overlapping badges or floating text over charts; every readout occupies a dedicated cell with tabular monospace alignment.

## 6. Motion & Interaction

- **Physics:** Crisp, restrained easing (`cubic-bezier(0.2, 0.8, 0.2, 1)`, `160ms`–`220ms`) — responsive and weighty like native macOS instruments, never bouncy or theatrical.
- **Micro-States:** Live pulse dot (`2s` subtle opacity cycle) next to active monitoring stream in `Status`; smooth horizontal width transitions (`transform: scaleX`) on disk and CPU bars; subtle staggered fade-in (`25ms` step) when scan results settle.
- **Keyboard-First Parity:** Visible muted keyboard hints mirroring Mole's TUI (`Space` select, `D` toggle personal data, `K` toggle corner ASCII Mole mascot, `C` cycle CPU cores, `/` filter, `↵` review).

## 7. Anti-Patterns (Banned)

- **No emojis** anywhere in the UI (use crisp 1.5px geometric vector icons or Mole's monospaced glyph markers)
- **No `Inter` font** and no serif fonts anywhere
- **No pure `#000000` black** backgrounds and no neon purple/magenta/cyan outer glows
- **No fake "1-Click Speed Boost / RAM Cleaner" gimmicks** or oversized circular speedometer gauges — Mole is honest and transparent
- **No fabricated telemetry labels** or generic SaaS filler ("Elevate your Mac", "Seamless AI Cleaning", "99.99% Optimized")
- **No hiding destructive scope**: never merge `Trash` and `Permanent Delete` into one ambiguous "Clean Now" button without showing exact paths and counts first
- **No 3-column equal marketing cards** inside workspace views

## 8. Bilingual Localization & CJK/Latin Typography (`中文 / EN`)

Mole supports seamless **Simplified Chinese (`中文`) and English (`EN`)** switching across the entire desktop companion interface without bloating layout density or breaking tabular alignment.

- **Top-Bar Language Switcher:** A compact segmented pill (`中文 | EN`) anchored in the top-right window chrome bar next to the `ON-DEMAND CLI` status indicator. Switching language preserves active selections, dry-run mode, and the exact CLI mirror command.
- **CJK + Latin Font Stack:**
  - **UI Sans:** `"Geist", "PingFang SC", "Noto Sans SC", -apple-system, sans-serif`
  - **Monospace Data:** `"JetBrains Mono", "SF Mono", monospace` (all file paths, byte sizes, percentages, PIDs, CLI flags, and bundle IDs stay Latin monospace regardless of UI language)
- **CJK Spacing & Rhythm:** Line height increases slightly to `1.55` for Chinese explanatory notes and safety notices; maintain a subtle quarter-em visual breath between Chinese text and inline English/numeric tokens (e.g., `已释放 4.52 GB`, `跳过 · pnpm 占用`). Keep Chinese labels concise (2–4 characters for navigation, 4–8 characters for buttons) so widths match English rhythm and never wrap awkwardly.
- **Official Mole Bilingual Glossary:**
  - `Status` / `实时监控` (`mo status`)
  - `Disk Analyze` / `磁盘分析` (`mo analyze`)
  - `Deep Clean` / `深度清理` (`mo clean`)
  - `Uninstall Apps` / `应用卸载` (`mo uninstall`)
  - `Purge Artifacts` / `项目清理` (`mo purge`)
  - `Installers` / `安装包清理` (`mo installer`)
  - `App Slim` / `应用瘦身` (`mo slim`)
  - `Optimize` / `系统优化` (`mo optimize`)
  - `History` / `操作日志` (`mo history`)
  - `Dry Run (Preview)` / `安全预览 (Dry Run)`
  - `Move to Trash (Reversible)` / `移入废纸篓 · 可恢复`
  - `Permanent Delete` / `永久删除`
  - `Protected Whitelist` / `受保护白名单`
  - `On-Demand CLI` / `按需运行 · 无后台驻留`

## 9. Human-Centered Ergonomics & Usability Rules (UX Audit Refinements)

Derived from real-user workflow inspection across macOS desktop viewports (`1280×800`–`1440×900`):

- **Single-Row Uncluttered Header (Zero Button Wrapping):** Every workspace header MUST stay within a single clean horizontal row. Never stack 3–4 control strips above the data list, and strictly enforce `whitespace-nowrap` on all buttons and segmented controls so Chinese labels never break mid-word (`执行删/除`, `重新扫/描` are strictly banned).
- **No Redundant GUI Dry-Run Switch:** In a desktop GUI, browsing and checking items is already non-destructive previewing. Remove redundant `Dry Run | Execute` switches from top headers; instead route every destructive view through a calm two-step funnel: **Select & Inspect (zero risk) → Review & Confirm Modal**. Keep `--dry-run` available in the CLI mirror strip for terminal scripting.
- **Bottom Sticky Action & Space-Delta Dock (Fitts's Law):** Anchor the selection summary, projected APFS free-space delta (`219.0 → 223.5 GB`), deletion route badge, and primary CTA in a dedicated bottom action dock directly below the workspace list and inspector — matching natural top-to-bottom scanning without eye ping-pong.
- **Risk-Differentiated CTA Affordance:** Never disguise irreversible permanent deletion as a casual friendly green button.
  - Reversible (`Move to Trash` — Uninstall, Analyze, App Slim): Mole Mint (`#7CC86B`) or Trash Slate-Teal (`#6BA8A9`) action button clearly labeled `移入废纸篓 · 可恢复`.
  - Irreversible (`Permanent Delete` — Deep Clean, Purge, Installers): Neutral high-contrast `审阅清理清单 →` button on the list view; inside the final Confirmation Modal, elevate to an unmistakable Destructive Coral / Amber-framed confirmation button stating `永久删除 · 不可恢复`.
- **Clean Active-Language Copy (No Bilingual Stuttering):** When `中文` is active, show pure natural Chinese labels (`监控`, `空间回收`, `应用瘦身`) without duplicating English translations side by side (`监控 MONITOR`, `按需 CLI · ON-DEMAND CLI`), preserving English only for authentic technical identifiers (`APFS`, `ARM64`, `x86_64`, `Codesign`, `CLI`, `JSON`).
- **Complete Execution Feedback Loop:** Always close the anxiety loop during deletion with a live streaming progress view (active path, cancel button `Esc`, honest skipped counts) followed by a verifiable completion receipt linking directly to `operations.log`.


