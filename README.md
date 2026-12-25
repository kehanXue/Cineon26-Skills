# Cineon26 Skills

[简体中文](#简体中文) · [English](#english)

## 简体中文

把原片文件夹交给 AI 助手（Agent），告诉它怎样从目录名或照片编号识别每卷的胶片型号和单格画幅。助手会按 **cineon26-process** 的说明操作 Mac 上的 **Cineon26**，新建项目、分批导入、校色并保存。

[安装](#安装) · [授权](#给-agent-授权) · [按目录匹配平场](#按目录名识别胶卷并匹配平场) · [按编号分卷](#按照片编号指定胶卷和画幅)

### 使用前准备

| 项目 | 需要准备什么 |
| --- | --- |
| Mac | Apple 芯片（M 系列），macOS 14 或更高版本。 |
| [Cineon26](https://cineon26.com/cn/#download) | 安装并打开 **1.0.2（140）**，确认 7 天全功能试用或买断授权有效。 |
| Agent | 在客户端启用桌面控制（Computer Use）。助手要能查看原生 Mac 窗口和照片、点击、拖动、使用快捷键、清点本地文件、等待批处理完成并核对成片。仅能操作浏览器或终端的助手无法完成全流程。 |
| 文件 | 准备原片和可写的项目、导出目录。相机翻拍可选用匹配的空灯板 RAW 做平场校正。彩色哈苏 3F 校色需要对应的输入 ICC，普通相机 RAW 无需配置 3F ICC。 |

使用本 Skill 无需 Python、Xcode、Cineon26 专用 MCP 服务或 Cineon26 API 密钥。下载 Skill 或 ICC 文件时需要联网，助手本身的联网要求取决于客户端。

### 安装

在 Codex 中可以用这句话安装。

```text
用 $skill-installer 安装 https://github.com/kehanXue/Cineon26-Skills/tree/main/skills/cineon26-process
```

也可[下载 ZIP](https://github.com/kehanXue/Cineon26-Skills/archive/refs/heads/main.zip)，解压后将整个 [cineon26-process](skills/cineon26-process) 文件夹放入客户端的 Skills 目录，如 `~/.agents/skills/` 或 Claude Code 的 `~/.claude/skills/`。更新时替换同名文件夹，只保留一份。必要时重启客户端。

### 给 Agent 授权

先让助手查看并操作 Cineon26 窗口。收到权限提示时，前往 **苹果菜单 → 系统设置 → 隐私与安全**（部分版本叫「隐私与安全性」）。只为你信任的助手客户端或提示中列出的桌面控制组件开启所需权限。

1. 打开 **[辅助功能 / 无障碍](https://support.apple.com/zh-cn/guide/mac-help/mh43185/mac)**，允许该组件操作菜单、按钮和快捷键。列表里没有时，可点「+」添加。
2. 打开 **[录屏与系统录音](https://support.apple.com/zh-cn/guide/mac-help/mchld6aa7d23/mac)**，允许该组件查看屏幕，以便核对照片、识别框和进度。仅允许录音无法查看画面。
3. 在助手的工作区或文件选择器里，授权读取原片和平场，允许写入项目和成片目录。若 Cineon26 另行请求访问，选中对应目录。遇到拒绝访问时，在 **[文件和文件夹](https://support.apple.com/zh-cn/guide/mac-help/mchld5a35146/mac)** 中检查相应 App 的权限，包括使用中的移动硬盘。通常无需开启完全磁盘访问权限。

如系统提示，请退出并重新打开相关 App。批处理期间保持桌面可操作，避免锁屏或睡眠。Cineon26 在本机处理照片，助手可能看到屏幕上的其他内容。使用前请关闭无关的私密窗口并查看助手的隐私设置。

要**测试权限**，可以把下面的文件夹名换成你的，再发给助手。

```text
请在 Cineon26 中展开「文件」菜单，读出前两项后关掉菜单。
再列出「旅行翻拍」下的一级子目录。先不创建项目或导入照片。
```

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

### 按照片编号指定胶卷和画幅

如果多卷照片放在同一个目录，用文件名或编号范围说明即可，无需改名或填表。

```text
用 $cineon26-process 处理「旅行翻拍」，新建项目「秋天」。
001–012 是 A 卷，Portra 400，120 6×6。
013–024 是 B 卷，E100，120 6×7。
025 是单独一张，Ektar 100，XPan。
```

助手会先处理资料齐全的照片，把有疑问的文件放在一起问你。确认同卷且条件一致的照片可联合校色。卷别不确定时逐张处理，不会因为胶片型号相同就合并两卷。

保存后，你会得到项目路径、校色结果和需要复核的照片清单。项目仍需原片，请保留原文件。你可以直接指出要改的照片，或告诉助手怎样导出，不用先打分。

```text
把 B 卷第 3 张转正。全部 25 张都导出为原尺寸 JPG，放到项目旁的「成片」里。
```

也可以在第一次就说「校色后把全部照片导成 16 位 TIFF」，助手会一并完成并核对成片。接续已有项目时会读取你最新的评分、选片和裁切。只想保留项目就说「先不导出」。

[扫描件、平场、三色与分帧](skills/cineon26-process/references/inputs.md) · [Cineon26 使用指南](https://learn.cineon26.com/) · [更新记录](CHANGELOG.md)

## English

Give your AI agent a folder of originals. Tell it how to read the roll, film stock and frame size from folder names or file numbers. With **cineon26-process**, the agent operates **Cineon26** on your Mac to create a project, import batches, color the photos and save your work.

[Install](#install) · [Permissions](#give-your-agent-access) · [Match flat fields](#identify-rolls-and-match-flat-fields-by-folder-name) · [Use file numbers](#specify-rolls-and-frame-sizes-by-file-number)

### What you need

| Item | Requirements |
| --- | --- |
| Mac | Apple silicon (M series) and macOS 14 or later. |
| [Cineon26](https://cineon26.com/#download) | Install and open **1.0.2 (140)**. Check that you have an active 7-day trial or a permanent license. The trial includes all features. |
| Agent | Enable desktop control (Computer Use) in your client. The agent must be able to inspect photos in native Mac windows, click, drag, use shortcuts, list local files, wait for batches and check exports. Browser or terminal access alone is insufficient. |
| Files | Prepare your originals and writable locations for the project and exports. For optional flat-field correction, supply matching RAW shots of the empty light panel. Color Hasselblad 3F scans need the appropriate input ICC profile. Camera RAW files need no 3F profile. |

You can use the skill without Python, Xcode, a Cineon26 MCP server or a Cineon26 API key. Downloading the skill or ICC profiles requires internet access. Your agent may also need a connection.

### Install

To install with Codex, paste this request.

```text
Use $skill-installer to install https://github.com/kehanXue/Cineon26-Skills/tree/main/skills/cineon26-process
```

You can also [download the ZIP](https://github.com/kehanXue/Cineon26-Skills/archive/refs/heads/main.zip). Extract it and copy the entire [cineon26-process](skills/cineon26-process) folder into your client’s skills directory, such as `~/.agents/skills/` or `~/.claude/skills/` for Claude Code. Replace the old folder when updating. Keep a single copy and restart the client if needed.

### Give your agent access

Ask the agent to view and interact with the Cineon26 window. When prompted, go to **Apple menu → System Settings → Privacy & Security**. Grant access only to the trusted agent app or desktop control helper named in the prompt.

1. Open **[Accessibility](https://support.apple.com/guide/mac-help/mh43185/mac)** and turn on the app or helper so it can use menus, buttons and keyboard shortcuts. If it is missing, click **+** to add it.
2. Open **[Screen & System Audio Recording](https://support.apple.com/guide/mac-help/mchld6aa7d23/mac)** and allow screen access so the agent can inspect photos, detected frames and progress. Audio-only access cannot show the screen.
3. In the agent’s workspace or file picker, allow it to read originals and flat fields and write to the project and export folders. If Cineon26 asks separately, select the relevant folder. If access is denied, check the app’s permissions under **[Files & Folders](https://support.apple.com/guide/mac-help/mchld5a35146/mac)**, including access to any external drive in use. Full Disk Access is generally unnecessary.

Quit and reopen the relevant app if prompted. Keep the desktop available and the Mac awake and unlocked during the batch. Cineon26 processes photos on your Mac. The agent may see other content on screen, so close unrelated private windows and review its privacy settings.

To **test access**, substitute your folder name and send the agent this request.

```text
Open the File menu in Cineon26, read the first two items and close the menu.
Then list the immediate subfolders of Trip Scans. Do not create a project or import photos yet.
```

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

### Specify rolls and frame sizes by file number

If a folder contains several rolls, use filenames or number ranges. You can keep the original filenames and skip the spreadsheet.

```text
Use $cineon26-process on the Trip Scans folder. Create a project called Autumn.
001–012 are roll A, Portra 400, 120 6×6.
013–024 are roll B, E100, 120 6×7.
025 is a single Ektar 100 XPan frame.
```

The agent starts with the files it can identify and collects any questions into one message. It can color matching frames from one confirmed roll as a group. If the roll is unknown, it colors each frame separately.

You get the saved project location, the processing counts and any frames that need attention. Keep your originals available. You can request changes or an export without rating the photos first.

```text
Rotate the third frame of roll B upright. Export all 25 photos as full-size JPGs
to a folder called Prints next to the project.
```

You can include export instructions in your first request, such as “Export all photos as 16-bit TIFFs after coloring.” The agent will check the exported files. When you resume, it uses the latest ratings, selections and crops. To stop after saving, say “No export yet.”

[Input notes in Chinese](skills/cineon26-process/references/inputs.md) · [Cineon26 user guide](https://learn.cineon26.com/en/) · [Changelog](CHANGELOG.md)
