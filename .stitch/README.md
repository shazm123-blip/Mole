# Mole — macOS Companion UI Design Workspace (Stitch · Bilingual CN/EN)

> **Stitch Project:** `Mole — macOS Companion UI` (`projects/5672500974603663222`)  
> **Design System:** `Mole macOS Precision Dark (Bilingual UX-Refined)` (`assets/11166063363339467417`)  
> **Target CLI Version:** `v1.75.0` · **Languages:** 简体中文 (`zh-CN`) / English (`en-US`)

---

## 目录索引

| 文件 | 说明 |
|---|---|
| [`DESIGN.md`](./DESIGN.md) | 完整语义化设计系统（色彩角色、Geist + PingFang SC + JetBrains Mono 双语排版规范、安全边界与 6 项人机工效规则） |
| [`prompts.md`](./prompts.md) | Stitch 结构化增强提示词（无主题 Token 泄露，直接复用项目级 Design System） |
| [`metadata.json`](./metadata.json) | Stitch 项目 ID、Design System ID 及全部 11 张屏幕的 ID 与本地路径索引 |
| [`preview.html`](./preview.html) | 无依赖双语高保真交互原型（双击浏览器打开即可体验实时 `中文 / EN` 切换、勾选算量、白名单保护、Touch ID / `Space` 跳过弹窗与执行进度回执） |
| [`designs/`](./designs/) | 全部 11 张 Stitch 生成界面的原始 HTML 与 2K PNG 截图 |

---

## 换机接续开发速查

1. **克隆仓库即可直接看图、预览原型与开发前端**：
   ```bash
   git clone https://github.com/shazm123-blip/Mole.git
   ```
2. **如需继续调用 Stitch MCP 改图/生图**：在新电脑的 Antigravity / IDE 中登录同一个 Google 账号或配置 Stitch API Key；AI 读取 [`metadata.json`](./metadata.json) 即可自动接续项目 `5672500974603663222`。
3. **开发工具链**：
   - 前端 UI 开发：Node.js + pnpm/npm
   - Mole Go TUI（`cmd/analyze`、`cmd/status`）：Go `1.26+`（见根目录 `go.mod`）
   - Mole macOS Shell 清理与完整 `bats` 测试：macOS + `bats-core` / `shellcheck` / `shfmt`

---

## 核心设计系统与真人 UX 审计结论

### 1. 视觉基因（源自 `docs/img/big-mole.png` 与 `AGENTS.md`）
- **单主强调色精密暗色系**：深林炭黑底色 `#0E1211`、终端石墨面板 `#151B19`、内凹数据槽 `#101513`、1px 苔藓细线 `#242E2A`、骨白文字 `#F2EFE9`，唯一主强调色 **Mole Mint** `#7CC86B`（绝无纯黑 `#000000`、紫蓝霓虹光晕与 Emoji）。
- **克制语义色**：`Dry-Run Amber` `#E0B052`（跳过/警示）、`Trash Slate-Teal` `#6BA8A9`（可恢复移入废纸篓）、`Destructive Coral` `#DC6868`（永久删除风险警示）。
- **等宽对齐**：所有体积字节、路径、PID、百分比、健康分与底部 `$ mo ...` 命令镜像强制采用 `JetBrains Mono` + `tabular-nums`。

### 2. 真人用户可用性审计与 6 项核心改造
| # | 真实用户痛点 | 已落地改造 |
|---|---|---|
| 1 | 顶栏堆叠过深 + 中文按钮断行（如 `执行删/除`） | **单行极简顶栏 + `whitespace-nowrap` 硬约束**，杜绝中文断词折行 |
| 2 | 顶栏冗余 `Dry Run / Execute` 开关增加心智负担 | **勾选即预览**，移除 GUI 冗余模式开关，收口为「自由勾选审阅 → 确认弹窗执行」两步漏斗 |
| 3 | 永久删除与移入废纸篓共用亮绿按钮，风险直觉混淆 | **风险色彩分层**：可恢复废纸篓用薄荷绿/青灰；永久删除列表用中性高对比「下一步审阅」，弹窗内显式珊瑚红警示 |
| 4 | 主按钮在右上角，与左侧勾选/底部统计动线折返 | **底部吸底操作坞（Bottom Sticky Action Dock）**，符合菲茨定律 |
| 5 | `监控 MONITOR` / `按需 CLI · ON-DEMAND CLI` 双语口吃 | **纯净单激活语言**，切中文即自然中文，仅保留 `APFS`、`ARM64`、`Codesign`、`CLI` 等专业技术词 |
| 6 | 缺少执行中进度反馈与诚实完成回执，默认清废纸篓易引发惊吓 | 新增 **Screen 11 执行报告页**（真实呈现净增量、占用跳过与 `Space` 跳过系统级），原型中 `~/.Trash` 默认不勾防误清 |

---

## 全套 11 张 Stitch 界面总览

### 中文双语精修版 & 独立深度模块（Screens 07–11）

| # | 界面 | 对应 CLI | 资产 |
|---|---|---|---|
| 07 | **实时监控 System Status（中文版）** | `mo status` | [HTML](./designs/07-status-zh.html) · [PNG](./designs/07-status-zh.png) |
| 08 | **应用瘦身 App Slim（Apple Silicon 4 步验签）** | `mo slim` | [HTML](./designs/08-app-slim-zh.html) · [PNG](./designs/08-app-slim-zh.png) |
| 09 | **安装包清理 Installers（格式/来源与边界校验）** | `mo installer` | [HTML](./designs/09-installers-zh.html) · [PNG](./designs/09-installers-zh.png) |
| 10 | **确认执行深度清理弹窗（Touch ID / `Space` 跳过）** | `mo clean` | [HTML](./designs/10-confirm-modal-zh.html) · [PNG](./designs/10-confirm-modal-zh.png) |
| 11 | **深度清理 · 执行报告与诚实回执** | `mo clean` / `mo history` | [HTML](./designs/11-clean-execution-report-zh.html) · [PNG](./designs/11-clean-execution-report-zh.png) |

#### 07 · 实时监控 System Status（中文版，含 ASCII 鼹鼠彩蛋）
![07 · 实时监控 System Status](./designs/07-status-zh.png)

#### 08 · 应用瘦身 App Slim（`mo slim`）
![08 · 应用瘦身 App Slim](./designs/08-app-slim-zh.png)

#### 09 · 安装包清理 Installers（`mo installer`）
![09 · 安装包清理 Installers](./designs/09-installers-zh.png)

#### 10 · 确认执行深度清理弹窗 & Touch ID 授权流
![10 · 确认执行深度清理弹窗](./designs/10-confirm-modal-zh.png)

#### 11 · 深度清理执行报告与诚实回执
![11 · 深度清理执行报告](./designs/11-clean-execution-report-zh.png)

---

### 英文核心工作流全集（Screens 01–06）

| # | 界面 | 对应 CLI | 资产 |
|---|---|---|---|
| 01 | **System Status** | `mo status` | [HTML](./designs/01-system-status.html) · [PNG](./designs/01-system-status.png) |
| 02 | **Deep Clean** | `mo clean` | [HTML](./designs/02-deep-clean.html) · [PNG](./designs/02-deep-clean.png) |
| 03 | **Uninstall Apps** | `mo uninstall` | [HTML](./designs/03-uninstall-apps.html) · [PNG](./designs/03-uninstall-apps.png) |
| 04 | **Disk Analyze** | `mo analyze` | [HTML](./designs/04-disk-analyze.html) · [PNG](./designs/04-disk-analyze.png) |
| 05 | **Developer Reclamation** | `mo purge` / `slim` / `installer` | [HTML](./designs/05-developer-reclamation.html) · [PNG](./designs/05-developer-reclamation.png) |
| 06 | **System Optimize & Audit** | `mo optimize` / `history` | [HTML](./designs/06-optimize-audit.html) · [PNG](./designs/06-optimize-audit.png) |

<details>
<summary><strong>展开查看 01–06 英文核心界面截图</strong></summary>

#### 01 · System Status
![01 · System Status](./designs/01-system-status.png)

#### 02 · Deep Clean
![02 · Deep Clean](./designs/02-deep-clean.png)

#### 03 · Uninstall Apps
![03 · Uninstall Apps](./designs/03-uninstall-apps.png)

#### 04 · Disk Analyze
![04 · Disk Analyze](./designs/04-disk-analyze.png)

#### 05 · Developer Reclamation
![05 · Developer Reclamation](./designs/05-developer-reclamation.png)

#### 06 · System Optimize & Audit
![06 · System Optimize & Audit](./designs/06-optimize-audit.png)

</details>
