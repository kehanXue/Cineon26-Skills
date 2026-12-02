# 胶片型号、画幅与快捷键速查

本手册对应 **Cineon26 1.0（134）** 的全部 51 款具名胶片与 4 类未收录胶卷（共 55 个可选项）、12 种画幅、双语界面标签与常用快捷键作用范围。

## 自然语言理解来源声明

结合文件夹名、父子目录名、对话说明和随片记录理解胶片与画幅，不要求固定命名格式或分隔符（例如 `Portra400 六乘六`、`5207/XPan`、`RDP3 45`、`红凤凰 135半格` 均可视为完整声明；日期、地点、卷号视为备注）。

| 需确认项 | 可靠依据 | 禁止猜测的边界 |
| --- | --- | --- |
| 胶片类型与型号 | 用户说明、目录名、可信卷记录、清晰片边字码 | 不从画面偏色、相机型号或孤立的 `400` 猜型号（400 可能对应多种彩负或黑白） |
| 正片／负片 | 实际冲洗结果与可靠记录 | 哈苏 3F 内嵌预览可能已呈正像，不能据此把负片改成反转片 |
| 自冲黑白反转 | 明确注明黑白负片经反转冲洗 | 选「未收录胶卷 → 黑白反转片」并输入真实卷名；**不要**把自冲福马 100 选成 `FOMAPAN R 100` |
| 单格画幅 | 已知记录与完整片边核对 | 相机翻拍 RAW 的长宽比不等于胶片画幅；多格底片条仍声明**单格画幅**（如 135 全画幅） |
| 拍摄模式与平场 | 明确的三色顺序记录；同设置空灯板参考 RAW | 目录名含 `RGB` 不证明全目录都是三色成员；同目录不自动等于同卷 |

- 信息足够即继续处理；仅对型号或画幅仍不确定的文件夹逐一询问，并行推进其余明确批次。
- 目录名与清晰片边等可靠证据冲突时，先核对并更正；仍不能确定则询问用户。
- 菜单未收录的型号使用对应类型的**「未收录胶卷 / Unlisted Film」**，特殊画幅使用**「其他画幅 / Other Frame Format」**，均需填写非空项目内名称（不扩展全局目录，后续仅改名不触发重算；「其他画幅」固定以 `4:5` 起框，不会从文字解析物理尺寸）。

## 内置胶片目录（51 款具名胶片 + 4 类未收录胶卷 · 两级菜单顺序）

导入与浏览器卡片菜单采用两级结构：第一级按品牌固定顺序排列，第二级按**彩色负片 → 彩色反转片 → 黑白负片 → 黑白反转片**分组。

| 一级品牌菜单 | 媒体类型 | 二级菜单名称（常用别名／简称） |
| --- | --- | --- |
| **Fujifilm**（12） | 彩色负片 | `200`（Fujifilm 200）、`400`（Fujifilm 400）、`C200`、`Fujicolor 100`（Fuji 100）、`PRO 400H`、`Superia Premium 400`、`Superia X-TRA 400` |
| | 彩色反转片 | `Provia 100F (RDP3)`（RDP III）、`Velvia 50 (RVP50)`、`Velvia 100 (RVP100)`、`Velvia 100F (RVP100F)` |
| | 黑白负片 | `NEOPAN ACROS 100 II`（Acros II） |
| **Kodak**（12） | 彩色负片 | `Ektar 100`、`Gold 200`、`Portra 160`、`Portra 400`、`Portra 800`、`Pro Image 100`、`UltraMax 400` |
| | 彩色反转片 | `Ektachrome E100`（E100） |
| | 黑白负片 | `T-MAX 100`（TMX）、`T-MAX 400`（TMY-2）、`T-MAX P3200`（TMZ）、`TRI-X 400`（400TX） |
| **Kodak（电影胶片）** / **Kodak (Motion Picture)**（15） | 彩色负片 | `VERITA 200D 5206 / 7206`（5206/7206）、`Vision3 50D 5203 / 7203`（5203/7203）、`Vision3 200T 5213 / 7213`（5213/7213）、`Vision3 250D 5207 / 7207`（5207/7207）、`Vision3 500T 5219 / 7219`（5219/7219）、`Vision2 50D 5201 / 7201`、`Vision2 100T 5212 / 7212`、`Vision2 200T 5217 / 7217`、`Vision2 250D 5205 / 7205`、`Vision2 500T 5218 / 7218`、`Vision2 Expression 500T 5229 / 7229`、`Vision2 500T 5260` |
| | 彩色反转片 | `Ektachrome 100D 5294 / 7294`（5294/7294） |
| | 黑白负片 | `DOUBLE-X 5222 / 7222`（5222/7222） |
| | 黑白反转片 | `TRI-X Reversal 7266`（7266） |
| **HARMAN**（2） | 彩色负片 | `Phoenix 200`（红凤凰）、`Phoenix II 200`（蓝凤凰） |
| **ILFORD**（6） | 黑白负片 | `DELTA 100`、`DELTA 400`、`DELTA 3200`、`FP4 PLUS 125`（FP4）、`HP5 PLUS 400`（HP5）、`PAN F PLUS 50`（PAN F） |
| **Foma**（4） | 黑白负片 | `FOMAPAN 100 Classic`、`FOMAPAN 200 Creative`、`FOMAPAN 400 Action` |
| | 黑白反转片 | `FOMAPAN R 100`（福马 R100） |
| **未收录胶卷** / **Unlisted Film**（4） | 四种类型 | `彩色负片 / Color Negative`、`彩色反转片 / Color Reversal`、`黑白负片 / Black & White Negative`、`黑白反转片 / Black & White Reversal`（选择后输入项目内自定义名称） |

> 注：旧项目中的 `CineStill 800T` 仍可兼容打开，但 1.0 活动菜单不再收录；新导入同类胶卷请使用「未收录胶卷 → 彩色负片」并填写真实卷名，或按用户确认方式处理。

## 支持的画幅（12 种）

| 中文菜单 | 英文菜单 | 标称尺寸／比例 | 说明与常用简称 |
| --- | --- | --- | --- |
| `135 全画幅` | `135 full frame` | 36 × 24 mm（3:2） | 135、35mm |
| `135 半格` | `135 half frame` | 24 × 18 mm（4:3） | 半格、half frame |
| `XPan 65:24` | `XPan 65:24` | 65 × 24 mm | XPan、TX-1/TX-2、65:24 |
| `120 6×4.5` | `120 6x4.5` | 60 × 45 mm（4:3） | 645 |
| `120 6×6` | `120 6x6` | 60 × 60 mm（1:1） | 66、6×6 |
| `120 6×7` | `120 6x7` | 70 × 56 mm（5:4） | 67；**白底导出 75% 物理缩放基准** |
| `120 6×8` | `120 6x8` | 80 × 60 mm（4:3） | 68 |
| `120 6×9` | `120 6x9` | 90 × 60 mm（3:2） | 69 |
| `120 6×17` | `120 6x17` | 168 × 56 mm（3:1） | 617 |
| `4×5 页片` | `4x5 sheet film` | 127 × 101.6 mm（5:4） | 45、4×5 |
| `8×10 页片` | `8x10 sheet film` | 254 × 203.2 mm（5:4） | 810、8×10 |
| `其他画幅` | `Other Frame Format` | 默认 4:5 起框 | 需填自定义名称，不提供真实物理尺寸 |

## 中英核心控件标签对照

| 中文界面 | 英文界面 | 位置／用途 |
| --- | --- | --- |
| 导入图像… / 导入 | Import Images… / Import | 文件菜单、工具栏与导入确认页 |
| 拍摄模式：白光光源 / 三色合成 | Capture Mode: White Light / RGB Composite | 相机 RAW 导入确认页 |
| 导入后立即开始自动批量处理 | Start processing after import | 导入确认页底部复选框 |
| 分帧 / 合回整条 | Split Frames / Join Film Strip | 工具栏与 `/` 快捷键 |
| 确认分帧 / 切换方向 / 重置分隔线 / 确认并创建图像 | Confirm Frame Split / Switch Direction / Reset Dividers / Confirm & Create Frames | 分帧复核弹窗 |
| 自动校色 / 复制参数 / 应用参数 | Auto Color / Copy Parameters / Apply Parameters | 顶部工具栏（`⌘L` / `⌘C` / `⌘V`） |
| 区域已修改，尚未应用到校色。 / 重新自动校色 | Regions changed. Changes have not been applied to color processing. / Run Auto Color Again | 手动改框后的画布顶部提示条 |
| 使用此片基 / 画面包含片基 | Use This Film Base / Film Base Is Visible | 反转片片基复核提示与基础调整（`N`） |
| 重置识别区域 / 重置裁切 / 重置 | Reset Geometry / Reset Crop / Reset | 分别为重置取样框、清除构图裁切、重置整图编辑 |
| 色彩平衡 / 深度校正 / 中性灰（自动／手动）/ 校正强度 | Color Balance / Further Correction / Neutral Gray (Auto/Manual) / Strength | 基础调整面板（`B` / `D` / `T`） |
| 后期处理 / 白平衡 / 保持白色齿孔 / 镜头几何校正 | Post-processing / White Balance / Keep Perforations White / Lens Geometry Correction | 左栏调整面板（`P` / `W` / 独立开关 / `L`） |
| 授权访问… / 重新定位源文件… / 重新定位源文件夹… | Grant Access… / Locate Source… / Locate Folder… | 源文件权限或路径恢复 |
| 查看失败原因 / 复制详情 / 重设拍摄模式 | View Failure Details / Copy Details / Reset Capture Pattern | 失败卡片弹窗与导入批次右键菜单 |
| 恢复已保存的图像 / 保留旧结果并重新处理 | Restore Saved Image / Archive and Reprocess | 已保存图像像素不可用时的恢复按钮 |
| 导出：原始尺寸 / 完整画面 / 裁切区域 / 保留白色背景 / 保留 HDR / 仅未导出 / 授权并导出… | Export: Original (Size) / Original (Area) / Cropped Area / Preserve White Background / Preserve HDR / Only Unexported / Grant Access and Export… | 导出设置面板（`⇧⌘D`） |
| 设置：缓存（其他项目已用缓存／所有项目已用缓存／总缓存容量上限）/ 3F 输入 ICC / 其他设置（画面检测缩放比例） | Settings: Cache (Other Projects Cache Used / All Projects Cache Used / Total Cache Limit) / 3F Input Profiles / Other Settings (Frame Detection Scale) | 应用设置窗口（`⌘,`） |
| 帮助 → Cineon26 使用教程 | Help → Cineon26 Online Tutorials | 打开 `https://learn.cineon26.com/` |

## 快捷键与多选作用范围

单字母、数字与方向键仅在工作区聚焦且未编辑文本框、未打开弹窗时生效；随时可按 `⌘/` 打开 App 内可搜索快捷键窗。

### 常用快捷键

- **项目与文件**：新建 `⌘N` · 打开 `⌘O` · 保存 `⌘S` · 另存为 `⇧⌘S` · 导入 `⌘I` · 使用上次设置导出 `⌘D` · 打开导出面板 `⇧⌘D` · 清空工作区／关窗 `⌘W` · 设置 `⌘,`
- **校色与开关**：自动校色 `⌘L` · 复制参数 `⌘C` · 应用参数 `⌘V` · 色彩平衡 `B` · 深度校正 `D` · 中性灰吸管 `T` · 后期处理 `P` · 后期白平衡 `W` · 画面包含片基 `N` · 镜头几何校正 `L` · HDR 模式 `R` · 胶片与画幅 `I`
- **方向与画布**：水平／垂直翻转 `H` / `V` · 逆／顺时针旋转 90° `J` / `K` · 识别区域 `G` · 裁切 `C` · 分帧／合回 `/` · 前后对比 `Y` · 色彩读数 `E` · 100% `.` · 适合窗口 `,` · 缩放 `⌘+` / `⌘-` · 平移 `Space`+拖动 · 背景／灯板 `⌘1` / `⌘2` / `⌘3`
- **选片、快照与视图**：保存快照 `S` · 上／下一张 `↑` / `↓` · 当前分区全选／取消全选 `⌘A` · 评分 `1–5`（清除 `0`）· 建组 `⌘G` · 解组 `⇧⌘G` · 移除引用或照片 `Delete` · 撤销／重做 `⌘Z` / `⇧⌘Z`（最多 30 步）· 调整栏 `⌘T` · 浏览器 `⌘B` · 沉浸模式 `Tab` · 确认／取消弹窗 `Return` / `Esc`

### 多选 vs 仅当前图作用范围

| 操作类别 | 实际作用范围 | 注意事项 |
| --- | --- | --- |
| `⌘L` 自动校色 | 点击时冻结的复选选区（无多选时为当前图） | 批处理中切图不改队列；再按 `⌘L` 可让当前查看照片优先插队 |
| 开关类：`B`、`D`、`P`、`W`、`N`、`L`、`R` | 选区内全部适用照片（控件旁显示可调张数） | 状态混合时显示「部分开启」或「混合」，点击统一开启并保留各图参数，支持一步撤销 |
| 评分 `0–5`、方向 `H`/`V`/`J`/`K`、胶片/画幅、应用参数 `⌘V` | 当前复选选区 | 更换胶片类型／画幅会自动重测或排队重算；仅改自定义名不重算 |
| 数值滑块、吸管 `T`、各板块魔法棒与单项复位、裁切 `C`、保持白色齿孔、保存快照 `S` | **仅当前画布照片** | 卡片右键「保存快照」例外：作用于被右击照片而不切换画布 |
