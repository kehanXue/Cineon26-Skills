# Cineon26 Skills

## v2.1.0 · 按卷导入与精确选片

- 同卷混拍保留一个导入批次，白光、三色分别联合校色。待复核和失败项留在原卷。
- 检查画面框时考虑检测缩放。遇到三色合成异常先检查通道和画面质量，区分合成受损、框偏移和未合成保留的原片。
- 按所选应用实际支持的功能启用预检、精确选片和校色后复核。141、142 继续使用整批命令，精确选片时进入窗口。

## v2.0.0 · 工程 CLI

**升级提示**

需要支持 `review` 和 `color --review-key` 的 Cineon26。使用 1.0.2（140）或更早版本时，助手会显示实际版本号和构建号，提示更新并暂停。更新后回复「继续」即可重新检查。

- 默认用 Cineon26 工程 CLI 建项目、按卷导入、匹配平场、校色和导出。普通批处理无需控制桌面。
- 校色前主动查看 CLI 生成的带框预览，按需放大单张。只对确需修正的照片打开窗口，保存后重新复核。日常窗口操作不生成这些复核图。
- 根据保存结果核对每张照片，任务中断后从未完成的步骤继续。只有需要授权、改框或精确选片等操作时才使用窗口。

## Cineon26 1.0.2（140）

- 现在可以直接按文件夹、卷号和照片范围新建项目，批量导入并校色。只有缺少必要信息的照片需要补充说明。
- 确认同卷的照片可联合校色。完成后逐张核实结果，单列待复核的照片。
- 保存后可直接反馈或导出，无需先打分。已经指定导出要求时会连续完成并核对成片。
- 移除旧版操作分支和重复手册。[早期更新记录](https://github.com/kehanXue/Cineon26-Skills/blob/v1.0.0/CHANGELOG.md)

## v2.1.0 · One batch per roll and precise selections

- Keep white-light and tricolor photos in one import batch, then color each set separately. Review items and failed captures stay on the roll.
- Respect the detection scale. Check channel quality before adjusting a frame and distinguish a damaged composite from a failed capture group.
- Use preflight, explicit selections and saved color previews only when the selected app supports them. Builds 141 and 142 still use the editor for precise selections.

## v2.0.0 · Project CLI

**Upgrade note**

This release requires a Cineon26 build with `review` and `color --review-key`. On 1.0.2 (140) or earlier, the agent reports the installed version and build, asks you to update and pauses. Say “Continue” after updating to run the checks again.

- Use the Cineon26 project CLI by default to create projects, import rolls, match flat fields, color photos and export. Routine batches need no desktop control.
- Inspect annotated previews before coloring. Enlarge individual photos as needed. Open the editor to correct frames and check them again after saving. Routine editor use creates no extra review files.
- Check saved results for each photo and resume unfinished work after interruptions. Use the window only for steps such as granting access, correcting frames or making precise selections.

## Cineon26 1.0.2 (140)

- Describe the folders, rolls and file ranges to create a project, import batches and color the photos. Only ambiguous files need clarification.
- Color compatible frames from a confirmed roll together. Check each result and list frames that need attention.
- Give feedback or export without first assigning ratings. Include export instructions up front to get verified files in one pass.
- Removed legacy instructions and duplicate reference material. [Earlier changes](https://github.com/kehanXue/Cineon26-Skills/blob/v1.0.0/CHANGELOG.md)
