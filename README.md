# Cineon26 Skills

[简体中文](#简体中文) · [English](#english)

## 简体中文

把胶片文件夹交给 AI 助手，告诉它哪些照片属于哪一卷、用了什么胶片、每格多大。**cineon26-process** 会在 Mac 上操作 **Cineon26 1.0.2（140）**，建好项目，分批导入，完成校色并保存。

### 试着处理两卷和一张单片

```text
用 $cineon26-process 处理「旅行翻拍」，新建项目「秋天」。
001–012 是 A 卷，Portra 400，120 6×6。
013–024 是 B 卷，E100，120 6×7。
025 是单独一张，Ektar 100，XPan。
```

不需要改文件名或填表。可以直接指定子目录、文件名和编号范围。助手会先处理资料齐全的照片，把有疑问的文件放在一起问你。确认同卷且条件一致的照片可联合校色。卷别不确定时逐张处理，不会因为胶片型号相同就合并两卷。

保存后，你会得到项目路径、校色结果和需要复核的照片清单。项目仍需原片，请保留原文件。你可以直接指出要改的照片，或告诉助手怎样导出，不用先打分。

```text
把 B 卷第 3 张转正。全部 25 张都导出为原尺寸 JPG，放到项目旁的「成片」里。
```

也可以在第一次就说「校色后把全部照片导成 16 位 TIFF」，助手会一并完成并核对成片。接续已有项目时会读取你最新的评分、选片和裁切。只想保留项目就说「先不导出」。

### 安装

需要可用的 Cineon26、能查看和操作原生 macOS 界面的 AI 助手，以及对原片和输出目录的访问权限。照片由本机 App 处理。使用前请确认你的助手对屏幕内容和文件的访问设置。

在 Codex 中可以用这句话安装。

```text
用 $skill-installer 安装 https://github.com/kehanXue/Cineon26-Skills/tree/main/skills/cineon26-process
```

也可[下载 ZIP](https://github.com/kehanXue/Cineon26-Skills/archive/refs/heads/main.zip)，解压后将整个 [cineon26-process](skills/cineon26-process) 文件夹放入客户端的 Skills 目录，如 `~/.agents/skills/` 或 Claude Code 的 `~/.claude/skills/`。更新时替换同名文件夹，只保留一份。必要时重启客户端。

[扫描件、平场、三色与分帧](skills/cineon26-process/references/inputs.md) · [Cineon26 使用指南](https://learn.cineon26.com/) · [更新记录](CHANGELOG.md)

## English

Give your assistant a folder of film scans and tell it which files belong to each roll, the film stock and the frame size. **cineon26-process** uses **Cineon26 1.0.2 (140)** on your Mac to create a project, import the batches, color the photos and save your work.

### Try two rolls and a single frame

```text
Use $cineon26-process on the Trip Scans folder. Create a project called Autumn.
001–012 are roll A, Portra 400, 120 6×6.
013–024 are roll B, E100, 120 6×7.
025 is a single Ektar 100 XPan frame.
```

Use folder names, filenames or ranges. No renaming or spreadsheet is required. The assistant starts with the files it can identify and asks about any gaps together. It can color matching frames from one confirmed roll as a group. If the roll is unknown, it colors each frame separately.

You get the saved project location, the processing counts and any frames that need attention. Keep your originals available. You can request changes or an export without rating the photos first.

```text
Rotate the third frame of roll B upright. Export all 25 photos as full-size JPGs
to a folder called Prints next to the project.
```

You can include export instructions in your first request, such as “Export all photos as 16-bit TIFFs after coloring.” The assistant will check the exported files. When you resume, it uses the latest ratings, selections and crops. To stop after saving, say “No export yet.”

### Install

You need Cineon26, an assistant that can view and control native macOS windows, and access to your originals and output folder. Cineon26 processes the photos on your Mac. Check your assistant’s screen and file access settings before use.

To install with Codex, paste this request.

```text
Use $skill-installer to install https://github.com/kehanXue/Cineon26-Skills/tree/main/skills/cineon26-process
```

You can also [download the ZIP](https://github.com/kehanXue/Cineon26-Skills/archive/refs/heads/main.zip). Extract it and copy the entire [cineon26-process](skills/cineon26-process) folder into your client’s skills directory, such as `~/.agents/skills/` or `~/.claude/skills/` for Claude Code. Replace the old folder when updating. Keep a single copy and restart the client if needed.

[Input notes in Chinese](skills/cineon26-process/references/inputs.md) · [Cineon26 user guide](https://learn.cineon26.com/en/) · [Changelog](CHANGELOG.md)
