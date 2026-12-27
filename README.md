# Cineon26 Skills

[简体中文](#简体中文) · [English](#english)

## 简体中文

把原片文件夹交给 AI 助手（Agent），告诉它怎样从目录名或照片编号识别每卷的胶片型号和单格画幅。**cineon26-process** 默认通过 Mac 上 **Cineon26 的工程命令行（CLI）** 新建项目、按卷导入、逐张看图复核识别框，再校色并保存。指定导出要求后，助手会继续导出并核对成片。只有需要干预的步骤才用窗口。

[安装](#安装) · [授权](#给-agent-授权) · [按目录匹配平场](#按目录名识别胶卷并匹配平场) · [按编号分卷](#按照片编号指定胶卷和画幅)

### 使用前准备

| 项目 | 需要准备什么 |
| --- | --- |
| Mac | Apple 芯片（M 系列），macOS 14 或更高版本，登录 Mac 桌面。 |
| [Cineon26](https://cineon26.com/cn/) | 使用工程 CLI 支持 `review` 和 `color --review-key` 的版本，确认试用或买断授权有效。**1.0.2（140）不含这个入口**。安装 Skill 本身不会给旧版添加 CLI。 |
| Agent | 能在本机运行指定的 Cineon26 命令、清点文件、写入任务清单、查看本地图片、等待处理并读取结果。普通批处理无需桌面控制、辅助功能或录屏权限。 |
| 文件 | 准备原片和可写的项目、复核图及导出目录。平场校正可用匹配的空灯板 RAW。彩色哈苏 3F 扫描需要匹配的输入 ICC。 |

你可以直接用自然语言说明任务，助手会准备清单。无需单独安装转换工具、配置 Cineon26 MCP 服务或申请 API 密钥。照片由 Cineon26 在本机处理，使用前请查看助手的文件和隐私设置。

### 安装

在 Codex 中可以用这句话安装。

```text
用 $skill-installer 安装 https://github.com/kehanXue/Cineon26-Skills/tree/v2.1.0/skills/cineon26-process
```

也可[下载 v2.1.0 ZIP](https://github.com/kehanXue/Cineon26-Skills/archive/refs/tags/v2.1.0.zip)，解压后将整个 [cineon26-process](skills/cineon26-process) 文件夹放入客户端的 Skills 目录，如 `~/.agents/skills/` 或 Claude Code 的 `~/.claude/skills/`。更新时替换同名文件夹，只保留一份。必要时重启客户端。

### 给 Agent 授权

1. 在助手客户端允许它在本机运行指定版本的 Cineon26。若有多个版本，请指明使用哪一个。助手会先核对所选应用的版本号和构建号。如果你使用的是 Cineon26 1.0.2（140）或更早版本，助手会显示实际版本并提示你从原安装渠道更新 Cineon26。较新版本缺少所需命令时也会收到提示。助手会暂停处理，不会自动接管桌面。更新后回复「继续」，助手会重新检查版本和命令。
2. 在工作区或文件选择器里授权助手读取原片、平场，并允许写入清单、项目、复核图和成片目录。Cineon26 的试用、购买和文件访问权限仍由 App 管理。命令里写了路径也可能需要你在 App 中授权该目录。遇到拒绝访问时，检查 **系统设置 → 隐私与安全 → [文件和文件夹](https://support.apple.com/zh-cn/guide/mac-help/mchld5a35146/mac)**，包括当前使用的移动硬盘。
3. 接续已有项目时先保存，再在窗口里关闭这个项目。助手可以查询上次保存的状态，不能读取尚未保存的调整。批处理时让 Mac 保持唤醒。

**仅在需要干预时使用窗口。** 例如确认分帧、修正识别框、精确选片或检查 HDR。你可以自己完成并保存、关闭项目，让助手继续。若希望助手操作窗口，在客户端启用桌面控制，按系统提示只为受信任的组件开启[辅助功能](https://support.apple.com/zh-cn/guide/mac-help/mh43185/mac)和[屏幕录制](https://support.apple.com/zh-cn/guide/mac-help/mchld6aa7d23/mac)。界面操作期间助手可能看到屏幕上的其他内容。

可以先做一次只读检查。

```text
用 $cineon26-process 确认我使用的 Cineon26 工程 CLI 支持 review 和 color --review-key，查出 Portra 400 和 120 6×6，
列出「旅行翻拍」的一级子目录。不要开窗口、创建项目、导入或导出。
```

这一步只能验证命令和目录读取能力。实际写入仍取决于 App 授权和目标目录权限。

### 按目录名识别胶卷并匹配平场

沿用自己的目录结构即可。下面的例子中，每个编号目录是一卷，`Flat/` 里只放平场参考文件，拍摄时已取走胶片。

```text
旅行翻拍/
├── 01 Portra400 6x6/
├── 02 Portra400 6x6/
├── 03 E100 6x7/
├── 04 Ektar100 XPan/
├── 05 Portra160 6x6 三色/
└── Flat/
    ├── 6x6/白光.NEF
    ├── 6x7/白光.NEF
    ├── XPan/白光.NEF
    └── 6x6 三色/
        ├── R.NEF
        ├── G.NEF
        └── B.NEF
```

把下面这段话发给助手即可。

```text
用 $cineon26-process 处理「旅行翻拍」，新建项目「秋天」。
每个编号目录是一卷，按目录名读取胶片型号和画幅。01–04 用白光。
05 按文件名自然排序后，每三张依次是 R、G、B，请合成后校色。
按画幅和拍摄方式在 Flat 下匹配平场，不要把参考文件当作照片导入。
01 和 02 翻拍设置相同，共用「Flat/6x6」，请按卷分别联合校色。
05 用「Flat/6x6 三色」里的三张参考。
匹配不上的卷先放一边，处理其余各卷，保存后把疑问一起告诉我。先不导出。
```

按这套规则，03 使用 `Flat/6x7`，04 使用 `Flat/XPan`。**共用平场前要确认翻拍设置一致**，包括机身、镜头、光圈、焦距、对焦、机位和光源。三色平场校正需要齐全的 R、G、B 参考。没有平场时可以直接说「这批不用平场」。

### 一卷里同时拍了白光和三色

```text
06 是一卷 Portra 160，6×6，每格依次拍白光、红、绿、蓝。
请保留一个导入批次，白光和三色分别联合校色。
片基有问题的留在原卷，其他合格照片先做，暂不导出。
```

助手按完整拍摄顺序一次导入这一卷。每组四张生成一张白光照片和一张三色合成照片。顺序为红、绿、蓝、白光时也可直接说明。若启用平场，请提供白光和 R、G、B 参考。缺张或错位时先核对，不能用下一格补齐。141、142 需要在窗口分别选择白光和三色。支持精确选片的工程 CLI 可以直接按照片 ID 操作。

如果三色合成画面出现明显的黑斑或细节缺失，助手会先核对合成质量。部分通道过曝可能让画面框检测失败。异常照片会留在原卷，白光片可以独立检查。

### 按照片编号指定胶卷和画幅

如果多卷照片放在同一个目录，用文件名或编号范围说明即可，无需改名或填表。

```text
用 $cineon26-process 处理「旅行翻拍」，新建项目「秋天」。
001–012 是 A 卷，Portra 400，120 6×6。
013–024 是 B 卷，E100，120 6×7。
025 是单独一张，Ektar 100，XPan。
```

助手会先处理资料齐全的照片，把有疑问的文件放在一起问你。确认同卷且条件一致的照片可联合校色。卷别不确定时不会合并。如果你指定联合校色，助手会等你确认卷别。

**校色前，助手会自己看图。** 导入时先暂缓校色。助手用 `review` 生成带框预览，逐张检查绿框是否正确取到当前画面、蓝框是否取到干净的片基。设置了画面检测缩放时，绿框可能均匀内缩。无需片基的照片只看绿框。接触表看不清时会放大单张。若要修框，才打开窗口处理对应照片，保存后再复核。缺图或仍无法判断时会暂停该批，列出文件名和原因。

复核图保存在单独的本地目录，只有调用复核命令才生成。日常用窗口导入、浏览、校色和导出不会额外生成这些图片。请确认助手可以查看这批照片，并了解所用客户端如何处理图片。

保存后，你会得到项目路径、校色结果和需要复核的照片清单。项目仍需原片，请保留原文件。你可以直接指出要改的照片，或告诉助手怎样导出，不用先打分。

```text
把 B 卷第 3 张转正。全部 25 张都导出为原尺寸 JPG，放到项目旁的「成片」里。
```

也可以在第一次就说「校色后把全部照片导成 16 位 TIFF」，助手会一并完成并核对成片。接续时先核对已保存的结果。命令行可按最低星级或「仅未导出」筛选。只导出部分照片时优先使用精确选区，旧版无法准确区分时在窗口里选片。常规导出会更新此项目的快捷导出设置。只想保留项目就说「先不导出」。

[工程 CLI 与清单示例](skills/cineon26-process/SKILL.md) · [扫描件、平场、三色与分帧](skills/cineon26-process/references/inputs.md) · [Cineon26 使用指南](https://learn.cineon26.com/) · [更新记录](CHANGELOG.md)

## English

Give your AI agent a folder of originals. Tell it how to read the roll, film stock and frame size from folder names or file numbers. **cineon26-process** uses the **Cineon26 project command line (CLI)** on your Mac by default to create a project, import batches, check each frame visually, color photos and save your work. Include export instructions to get verified files in the same run. The agent uses the window only for steps that need intervention.

[Install](#install) · [Permissions](#give-your-agent-access) · [Match flat fields](#identify-rolls-and-match-flat-fields-by-folder-name) · [Use file numbers](#specify-rolls-and-frame-sizes-by-file-number)

### What you need

| Item | Requirements |
| --- | --- |
| Mac | Apple silicon (M series), macOS 14 or later and a signed-in desktop session. |
| [Cineon26](https://cineon26.com/) | A build whose project CLI supports `review` and `color --review-key`, with an active trial or license. **1.0.2 (140) does not include this interface.** Installing the skill does not add it to an older app. |
| Agent | A client that can run the specified local Cineon26 executable, list files, write a job manifest, view local images, wait for completion and read results. Routine batches need no desktop control, Accessibility or screen recording permissions. |
| Files | Originals and writable locations for the project, review images and exports. Supply matching RAW shots of the empty light panel for flat-field correction. Color Hasselblad 3F scans need the appropriate input ICC profile. |

Describe your job in plain language. The agent prepares the manifest. No separate converter, Cineon26 MCP server or API key is required. Cineon26 processes the photos on your Mac. Check your agent’s file access and privacy settings before use.

### Install

To install with Codex, paste this request.

```text
Use $skill-installer to install https://github.com/kehanXue/Cineon26-Skills/tree/v2.1.0/skills/cineon26-process
```

You can also [download the v2.1.0 ZIP](https://github.com/kehanXue/Cineon26-Skills/archive/refs/tags/v2.1.0.zip). Extract it and copy the entire [cineon26-process](skills/cineon26-process) folder into your client’s skills directory, such as `~/.agents/skills/` or `~/.claude/skills/` for Claude Code. Replace the old folder when updating. Keep a single copy and restart the client if needed.

### Give your agent access

1. In your agent client, allow the agent to run the specified Cineon26 executable locally. If you have several builds, say which one to use. The agent checks the version and build number of the app you selected. If you have Cineon26 1.0.2 (140) or earlier, or your build lacks a required command, the agent shows your actual version, pauses and asks you to update Cineon26 through the original installation channel. It won’t take over your desktop. After updating, say “Continue” so the agent can check the version and commands again.
2. In the workspace or file picker, grant read access to originals and flat fields and write access to the manifest, project, review and export folders. Cineon26 still checks your license and its own file permissions. Even with an explicit path, you may need to select a folder in the app. If access fails, check **System Settings → Privacy & Security → [Files & Folders](https://support.apple.com/guide/mac-help/mchld5a35146/mac)**, including any external drive in use.
3. Before resuming an existing project, save and close it in the window. The agent can check the last saved state. Unsaved edits are invisible to the CLI. Keep the Mac awake during processing.

**Use the window only when a step needs attention**, such as splitting a strip, correcting a frame, selecting specific photos or reviewing HDR settings. You can do this yourself, save and close the project, then ask the agent to continue. If you want the agent to operate the window, enable desktop control in the client and grant [Accessibility](https://support.apple.com/guide/mac-help/mh43185/mac) and [Screen Recording](https://support.apple.com/guide/mac-help/mchld6aa7d23/mac) only to the trusted component named in the prompt. The agent may see other content on the screen.

Try this read-only check first.

```text
Use $cineon26-process to check for review and color --review-key in the project CLI,
look up Portra 400 and 120 6×6,
and list the immediate subfolders of Trip Scans. Leave the window closed.
Do not create a project, import or export anything.
```

This checks command and folder access. Writing a project still depends on your license and the destination permissions.

### Identify rolls and match flat fields by folder name

Keep your own folder layout. In this example each numbered folder holds one roll. The `Flat/` folder contains only reference shots of the light panel taken with the film removed.

```text
Trip Scans/
├── 01 Portra400 6x6/
├── 02 Portra400 6x6/
├── 03 E100 6x7/
├── 04 Ektar100 XPan/
├── 05 Portra160 6x6 Tricolor/
└── Flat/
    ├── 6x6/White.NEF
    ├── 6x7/White.NEF
    ├── XPan/White.NEF
    └── 6x6 Tricolor/
        ├── R.NEF
        ├── G.NEF
        └── B.NEF
```

Give the agent the matching rules in one request.

```text
Use $cineon26-process on Trip Scans and create a project called Autumn.
Each numbered folder is a separate roll. Read film stock and frame size from its name.
Rolls 01–04 use white light. For 05, each set of three files in natural filename order
is R, G, B. Combine each set before coloring.
Match references in Flat by frame size and capture method. Exclude them from the photos.
Rolls 01 and 02 used the same setup. Use “Flat/6x6” for both, but run Color as a Group
on each roll separately. For 05 use all three references in “Flat/6x6 Tricolor”.
Set aside rolls with unclear matches. Process the rest, save and report all questions
together. No export yet.
```

Roll 03 uses `Flat/6x7` and 04 uses `Flat/XPan`. **Check the capture setup before sharing flat fields.** The camera, lens, aperture, focal length, focus, camera position and lighting must match. Flat-field correction for tricolor captures requires all three references (R, G and B). If you have no flat fields, say “Skip flat-field correction for this batch.”

### White light and tricolor on one roll

```text
Roll 06 is Portra 160, 6×6. Each frame has four exposures in order, white, red, green, blue.
Keep the roll in one import batch. Run Color as a Group separately for white light and tricolor.
Leave questionable bases on this roll for review. Process the other frames. No export yet.
```

The agent imports this roll once. Each set produces a white-light photo and a tricolor composite. Tell the agent if white comes last instead. Supply all four references if using flat fields. Missing exposures need review before import. Never borrow an exposure from the next frame. Builds 141 and 142 use the editor to select each sublist. Builds with CLI selection support can use photo IDs directly.

If the composite shows black patches or lost detail, the agent checks capture quality first. A clipped channel can prevent reliable frame detection. Affected photos stay on the roll. The white-light exposure can be reviewed separately.

### Specify rolls and frame sizes by file number

If a folder contains several rolls, use filenames or number ranges. You can keep the original filenames and skip the spreadsheet.

```text
Use $cineon26-process on the Trip Scans folder. Create a project called Autumn.
001–012 are roll A, Portra 400, 120 6×6.
013–024 are roll B, E100, 120 6×7.
025 is a single Ektar 100 XPan frame.
```

The agent starts with the files it can identify and collects any questions into one message. It can color matching frames from one confirmed roll as a group. If you requested group color and the roll is unknown, the agent waits for you to confirm which frames belong together.

**The agent checks every image before coloring.** It imports with coloring off, then runs `review` to inspect each green frame outline and the blue film base box where applicable. It checks that the green area samples the correct frame and the base is clear of markings. Your detection scale may intentionally inset the green area. It opens a larger preview for any uncertain frame. Only corrections need the editor during this check. After saving a correction, the agent reviews the batch again. If an image is missing or the evidence is unclear, it pauses that batch and lists the files and reasons.

Only the review command creates these images, in a separate local folder. Routine work in the app window creates no extra review files. Check that your agent is allowed to view the photos and that you are comfortable with how its client handles images.

You get the saved project location, the processing counts and any frames that need attention. Keep your originals available. You can request changes or an export without rating the photos first.

```text
Rotate the third frame of roll B upright. Export all 25 photos as full-size JPGs
to a folder called Prints next to the project.
```

You can include export instructions in your first request, such as “Export all photos as 16-bit TIFFs after coloring.” The agent will check the exported files. When resuming, the agent checks the saved state. The CLI can filter by minimum rating or export only photos without a current export. The agent uses exact selections where supported and the editor when an older CLI cannot isolate your photos. Standard exports update the project’s quick export settings. To stop after saving, say “No export yet.”

[Project CLI and sample manifest in Chinese](skills/cineon26-process/SKILL.md) · [Input notes in Chinese](skills/cineon26-process/references/inputs.md) · [Cineon26 user guide](https://learn.cineon26.com/en/) · [Changelog](CHANGELOG.md)
