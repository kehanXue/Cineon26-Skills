# Cineon26 Skills

[简体中文](#简体中文) · [English](#english)

## 简体中文

让支持 macOS 界面操作的 AI Agent（如 Antigravity、Codex、Claude Code 等）直接操作 **Cineon26 1.0**，完成胶片分批导入、多画面分帧、CDCS 自动校色、识别框复核与常见偏色排查。初步处理完成后保存项目，交给你审片打分；收到你的导出指令后，再按项目最新编辑批量导出。

### 使用条件与安装

- Mac 上已安装并可使用 **Cineon26 1.0（134）**（其他构建的控件或标签可能略有差异，执行时会以实际界面为准）。
- AI Agent 具备原生 macOS 界面控制与看图能力（Computer Use 或 Accessibility + 截图），并可访问你的原片、项目和导出目录。

**方式一：安装到本地 Agent Skills 目录**

下载 [Source code (zip)](https://github.com/kehanXue/Cineon26-Skills/archive/refs/tags/v1.0.0.zip)，解压后将 `skills/cineon26-process` 放入对应客户端目录：
- **Antigravity、Codex、Cursor 等**：放入 `~/.agents/skills/`
- **Claude Code**：放入 `~/.claude/skills/`（或从 `~/.claude/skills/cineon26-process` 软链接到 `~/.agents/skills/cineon26-process` 的共享副本）

更新时替换同名目录，避免同一客户端保留多份重复副本；如未显示，重启客户端。

**方式二：在 Codex 中直接安装**

```text
用 $skill-installer 安装 https://github.com/kehanXue/Cineon26-Skills/tree/v1.0.0/skills/cineon26-process
```

### 第一步：导入并初步处理

把胶片文件夹交给 Agent，顺带说明你知道的胶卷与画幅信息即可：

```text
用 cineon26-process 处理 ~/Pictures/FilmScans/旅行这一卷。
里面是 Portra 160，120 的 6×6。
全部导入、初步校色，画框或明显偏色帮我修一下。
保存项目后叫我检查打分，先不导出。
```

- **自然理解目录与型号**：无需固定命名格式；Skill 内置全部 **51 款具名胶片（两级品牌／媒体类型菜单）与 4 类未收录胶卷（共 55 项）** 及 **12 种画幅（含其他画幅）** 映射表。仅对型号或画幅仍不明确的目录逐一询问，不靠画面颜色盲猜型号。
- **支持的输入格式**：相机翻拍 RAW、兼容扫描仪线性 DNG、48 位（16 位 RGB）含匹配 ICC 的 TIFF、哈苏 Flextight 3F（`.fff`）以及 R/G/B 三色逐次拍摄（`R·G·B`、`R·G·B·RGB`、`RGB·R·G·B`）。彩色 3F 缺少输入 ICC 时，会自动从 [Flextight-X5-ICC](https://github.com/kehanXue/Flextight-X5-ICC) 获取并在 App 中配置；黑白 3F 无需彩色 ICC。
- **分帧与合回整条**：所有文件先以完整图像导入，多画面底片条按需使用分帧（`/`）核对条数、帧数与分隔线，支持「先整条校色再分帧」「先分帧再逐张校色」和「逐张校色后合回整条」三种流程；3F 合回再分帧后可直接继续基础调整。
- **几何复核与五步偏色排查**：默认逐张执行自动校色（`⌘L`），仅在你明确需要同卷同场景统一色调时使用参数复用（`⌘C`/`⌘V`）。遇到异常或明显偏色时，按「检查几何与片基（`G`/`N`，反转片无可见片基可关闭片基开关）→ 开启色彩平衡（`B`）→ 中性灰吸管（`T`）→ 按需启用深度校正（`D`，支持彩负及 1.0 新增的 3F 彩负／3F 反转片）→ 视情况补开中性灰与基础影调」的顺序处理，保留现场自然光感。负片若出现齿孔黑点或画面黑白斑块，会关闭「保持白色齿孔」；需要风格冷暖时再使用后期处理（`P`）与后期白平衡（`W`）。
- **审片交接**：处理完成后保存 `.cineon26` 项目，汇报处理范围与例外项，并提示你开始检查和打分；**不会自行评分、删片或提前导出**。

### 第二步：检查打分，再按要求导出

在 Cineon26 中完成审片、星级评分、裁切与微调后，告诉 Agent 导出要求即可：

```text
我已经检查并打分。
把所有有星标的照片，以及 4×5 分组下的全部照片导出到 ~/Downloads/Cineon26-Exports。
使用原始尺寸、16 位 TIFF、ProPhoto RGB，保留当前裁切，不加白底。
```

- **读取实时项目状态**：直接沿用你刚完成的最新评分、裁切、调色、快照与分组，自动去重合并范围。
- **SDR 与 HDR**：Cineon26 为 SDR 与 HDR 维护各自独立的两套影调／后期参数。需要保留 HDR 时，确保目标照片已开启 HDR 模式（`R`），导出选择 **HEIC（HDR）并勾选「保留 HDR」**（TIFF、PNG、JPG 仅输出 SDR）。
- **白底与导出区域**：勾选「保留白色背景」时，横片／方片使用 4:3 白底、竖片使用 3:4 白底，按 `120 6×7` 为 75% 基准保持物理画幅比例，尺寸（原始尺寸／4K／1080P）控制包含白边的最终成品长边；导出区域选「裁切区域」才应用构图裁切（默认「完整画面」）。
- **目录授权与异常恢复**：导出目录沙盒权限失效时，使用 1.0 的「授权并导出…」原路径续权继续；原片权限／移动、RGB 更正胶卷型号重建、项目关闭缓存整理等均按 App 原生机制处理，绝不修改原片或覆盖已有成片。

### 帮助与反馈

- 产品完整图文说明可在 App 菜单栏打开 **帮助 → Cineon26 使用教程**，或直接访问 [learn.cineon26.com](https://learn.cineon26.com/)。
- 欢迎在 [Issues](https://github.com/kehanXue/Cineon26-Skills/issues) 反馈本 Skill 的问题或建议（请注明 Cineon26 版本与操作步骤，上传截图前先移除私人信息）。
- 本仓库仅包含 Skill 操作手册与元数据；Cineon26 应用本体、源码、算法与用户照片不随本仓库分发。本仓库暂未指定开源许可证。

---

## English

Let macOS-capable AI agents (such as Antigravity, Codex, Claude Code, and similar tools) drive **Cineon26 1.0** directly—handling batch imports, multi-frame strip splitting, CDCS auto color, geometry review, and structured color-cast troubleshooting. The agent saves the project and waits for you to review and rate the photos, then exports on demand using your latest edits.

### Requirements & Installation

- **Cineon26 1.0 (134)** installed on your Mac (controls may vary slightly in other builds; live UI labels always take precedence).
- An AI agent environment with native macOS GUI control and visual inspection (Computer Use or Accessibility + screenshots), plus access to your source, project, and export folders.

**Option 1: Install into your local Agent Skills folder**

Download [Source code (zip)](https://github.com/kehanXue/Cineon26-Skills/archive/refs/tags/v1.0.0.zip), extract it, and copy `skills/cineon26-process` to your client's skills directory:
- **Antigravity, Codex, Cursor, etc.**: `~/.agents/skills/`
- **Claude Code**: `~/.claude/skills/` (or symlink `~/.claude/skills/cineon26-process` to a shared copy in `~/.agents/skills/cineon26-process`)

When updating, replace the existing folder so each client only sees one copy, then restart the app if needed.

**Option 2: Install in Codex**

```text
Use $skill-installer to install https://github.com/kehanXue/Cineon26-Skills/tree/v1.0.0/skills/cineon26-process
```

### Step 1: Import and Prepare

Point your agent at a folder of scans or camera captures and mention whatever film and format details you know:

```text
Use cineon26-process on ~/Pictures/FilmScans/TripRoll.
These are Portra 160 on 120 6x6.
Import everything, run initial color, and fix any bad frame boxes or clear color casts.
Save the project for my review and ratings—do not export yet.
```

- **Natural folder understanding**: No rigid folder-naming scheme is required. The Skill maps natural descriptions against all **51 named film profiles (2-level Brand → Media Type menu) plus 4 Unlisted Film types (55 options total)** and **12 frame formats (including Other Frame Format)**, asking per folder only when stock or format is genuinely unclear and never guessing stock from image tint.
- **Supported inputs**: Camera RAW captures, compatible scanner Linear DNG, 48-bit (16-bit RGB) TIFF with matching embedded ICC profiles, Hasselblad Flextight 3F (`.fff`), and sequential R/G/B captures (`R·G·B`, `R·G·B·RGB`, `RGB·R·G·B`). If a color 3F input ICC is missing, the Skill downloads and configures the official profile from [Flextight-X5-ICC](https://github.com/kehanXue/Flextight-X5-ICC); black-and-white 3F files do not need color ICCs.
- **Splitting and joining strips**: Every file imports as a complete image first. Multi-frame strips are split on demand (`/`) after verifying strip counts, frame counts, and dividers, supporting whole-strip grading before splitting, splitting before per-frame Auto Color, or joining graded frames back into a full strip (including full Basic adjustment support on 3F frames separated from joined strips in 1.0).
- **Geometry review and 5-step color-cast troubleshooting**: Per-image Auto Color (`⌘L`) is used by default; Copy/Apply Parameters (`⌘C`/`⌘V`) is reserved for confirmed same-roll, same-lighting consistency when requested. Obvious casts follow a clear 5-step sequence: check geometry and film base (`G`/`N`, turning off `Film Base Is Visible` for mounted slides with no visible border) → enable `Color Balance` (`B`) → sample `Neutral Gray` (`T`) → try `Further Correction` (`D`, including optional 1.0 support for color 3F negatives and 3F slides) → layer Neutral Gray or Basic tone refinements only if needed while preserving natural scene lighting. Unnatural dark dots in perforations or black-and-white frame blotches on negatives are resolved by turning off `Keep Perforations White`; creative warmth/tint stays in `Post-processing` (`P`) and `White Balance` (`W`).
- **Review handoff**: Once processing finishes, the Skill saves the `.cineon26` project, summarizes what succeeded and any exceptions, and lets you know it is ready for review and rating. **It never rates, culls, or exports ahead of your instructions.**

### Step 2: Review, Rate, and Export

After reviewing, rating, cropping, and refining in Cineon26, tell the agent what to export:

```text
I finished reviewing and rating.
Export all starred photos plus everything in the 4x5 group to ~/Downloads/Cineon26-Exports.
Use Original size, 16-bit TIFF, ProPhoto RGB, Cropped Area, and no white background.
```

- **Live project state**: Exports always reflect your latest ratings, crops, grades, snapshots, and groups, deduplicating overlapping group/rating selections automatically.
- **SDR and HDR**: Cineon26 maintains two independent tonal and post-processing parameter sets for SDR and HDR. For HDR delivery, ensure target photos are in HDR mode (`R`) and export as **HEIC (HDR) with `Preserve HDR` enabled** (TIFF, PNG, and JPG always output SDR).
- **White borders and crop area**: `Preserve White Background` places landscape/square photos on a 4:3 white canvas and portraits on 3:4, scaled physically relative to `120 6x7` at 75% of the final canvas long edge (`Original` / `4K` / `1080P` control the outer canvas). Choose `Cropped Area` to apply composition crops (under Area, `Original` exports the full image).
- **Folder access and recovery**: If export folder permission expires, the Skill uses Cineon26 1.0's `Grant Access and Export…` flow to renew access to the original folder without losing settings. Source relocation, RGB stock-change rebuilds, and project-close cache maintenance follow native app safeguards without modifying originals or overwriting existing exports.

### Help & Feedback

- Open **Help → Cineon26 Online Tutorials** inside the app or visit [learn.cineon26.com](https://learn.cineon26.com/) for the full bilingual user guide.
- Report Skill issues or suggestions in [Issues](https://github.com/kehanXue/Cineon26-Skills/issues) (include your Cineon26 version and steps, and remove any private details from screenshots).
- This repository distributes Skill instructions and metadata only; the Cineon26 application, source code, algorithms, and user photos are not included. No open-source license is currently specified for this repository.
