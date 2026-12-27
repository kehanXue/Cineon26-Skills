# 预检和精确选片

仅在 `--cli --help` 列出 `capabilities` 时运行 `"$app" --cli capabilities`。只使用 `features` 已列出的功能。旧版不支持这些可选操作时，仍可用整批命令或[窗口精确选片](inputs.md#窗口干预)。不要因为缺少可选功能拆卷。

## 导入

有 `plan` 时先执行 `"$app" --cli plan job.json --import-only`。核对 `sources` 的实际顺序、`excludedFlatFields` 排除的平场、每组 `sequence`、每批 `expectedPhotos` 和 `issues`。这是文件和清单检查，不能证明曝光对应、实际合成成功、授权有效或片基可用。出错时先查明缺项。要先处理其他独立卷，单独为它们生成清单，显式排除所有平场和不属于这些卷的文件，再预检。不能把有问题的一卷拆成多个批次规避错误。

若有 `importOnly`，新项目用 `"$app" --cli run job.json --import-only`，追加用 `"$app" --cli import more.json --import-only`。仍然明确写 `"color":"none"` 且省略 `exports`。

## 复核、校色和导出

只有 `selection` 和 `detail` 同时可用且成员能核实，才走以下精确选片流程。缺少任一能力时用原整批或窗口流程。先用 `"$app" --cli status "$project" --detail`。按 `projectID`、`photos[].id`、`batch`、`captureKind`、`sources`、帧号和 `jointGroups` 确定目标。`white-light` 与 `rgb-tri-color` 在同一批次内分开选。`scanner-3f` 表示 3F 扫描。`capture-issue` 代表需检查的原片。用 `failedCaptureGroups` 核对失败组，单列 `unassignedCaptureIssues` 中归属不明的条目，不把原片数当作失败组数。不能仅按文件名判断归属。核实 `flatFieldSetID` 与实际参考，跨项目比对时用来源和参考内容，不能假设不同项目的 ID 一致。

若有 `rgbRawWhite`，`photos[].sources[].rawWhite` 可提供每次曝光在其主色采样点上的读数。`light` 表示曝光光色，`atOrAboveWhiteCount` 为达到或超过 RAW 白电平的采样点数，`sampleCount` 为该色采样点总数。`scope: "visibleRaw"` 包含片边和画面外区域，比例不能当作画面损坏面积。缺少该字段时记为未知。结合[合成预览和同格白光片](inputs.md#三色合成异常)判断，不按比例自动剔除照片。

将确切的可见照片 ID 写进项目外的 `selection.json`。以下示意中的值全部替换为本次查询结果。可选的 `primary` 必须是成员，联合校色有指定主图时写入。`selectionPrimary` 只表示本次指定的主图。旧组没有主图证据时不声称已还原。

```json
{"projectID":"项目 UUID","photos":["照片 ID 1","照片 ID 2"],"primary":"照片 ID 1"}
```

```sh
"$app" --cli status "$project" --selection selection.json --detail
"$app" --cli review "$project" --selection selection.json --to "$review" --sheets
```

核对返回成员与用户要求。逐张看完预览，确认全部通过才用本次 `reviewKey`。只处理其中一部分时重新生成准确清单并复核。不得通过删掉参数扩大范围。混拍卷要对白光和三色各执行一次相应流程。只做逐张校色时用 `--single` 替换 `--joint`。

```sh
"$app" --cli color "$project" --selection selection.json --joint --review-key "$key"
"$app" --cli status "$project" --selection selection.json --detail
```

- 已有校色结果时仅在用户要求重算、确认原分组及手调影响后加 `--recolor`。不在列表中的照片不能顺带重算。`jointGroups` 会列出选区涉及的完整联合组。检查 `hasBasicEdits`、`hasPostEdits` 和相关旧组，避免把旧组无意拆散。选区不再匹配或凭据过期时重新读回，不能去掉检查重试。
- 有 `afterReview` 时可按需执行 `"$app" --cli review "$project" --selection selection.json --stage after --to "$review" --sheets`。这是已保存的校色后预览，只用于检查方向与明显异常。无法证明裁切、HDR 或实际成片质量。缺图时注明未看范围，不为补图擅自导出。
- 用户已要求部分导出时用 `"$app" --cli export "$project" --selection selection.json --to "$out" --format tiff16 --size original`。选区不要混用星级或「仅未导出」。有 `keepExportSettings` 时一次性导出加 `--keep-export-settings`，除非用户要将其设为下次快捷导出设置。核对本次成片和实际动态范围。
- 写入后按本次 `importedBatches`、`colored`、`exported` 和最新 `status` 对照要求。`exported` 的 `photo`、`paths`、`requestedHDR`、`hdrPreserved` 和 `sdrFallbackForHDR` 用于核对本次导出。未提供的字段记为未知。`exportEligibility: "unchecked"` 表示没有执行运行时检查。
