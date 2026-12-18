> 本项目借助 AI 工具开发，README 大部分内容也由 AI 生成和整理，可能存在不准确、表述不清或让人疑惑的地方。

<div align="center">

# MI HDR Control

### 小窗口亮度、光晕与持续亮度，按自己的偏好调整。

**Windows 便携工具 · 仅调光 · 0.9.30-public-preview.1 · 实验预览**

[English](README.en.md) · [首次使用全流程](docs/guide.zh-CN.md) · [逐模块详解](docs/modules.zh-CN.md) · [算法与研究](docs/RESEARCH.zh-CN.md) · [风险说明](docs/SAFETY.zh-CN.md)

</div>

**[下载 Windows 便携包](https://github.com/Korhii/MI-HDR-Control/releases/latest) · [全部版本](https://github.com/Korhii/MI-HDR-Control/releases)**

下载 Releases 中的 `MI-HDR-Control-0.9.30-public-preview.1-Windows.zip`，完整解压后运行。GitHub 自动生成的 Source code ZIP 用于查看源码，不含完整运行环境。


**本次更新：** 紧急修复本机生成的预算内核模块（`oem-budget.o`）在冷启动约 5 分钟后改写 Android 14 ARM64 `x18` 影子调用栈寄存器导致绿屏重启的问题；保留统一预算/ABL 与原厂 HDR 映射联动、顶栏 A/B 及已有备份恢复。[更新记录](CHANGELOG.md) · [验证记录](docs/VALIDATION.zh-CN.md)

[![0.9.26 · Dark MONO / 素·黑白 · SF / Alpha](docs/assets/screenshots/app-04-halo.png)](docs/assets/screenshots/app-04-halo.png)

<p align="center"><sub>实际本地界面，截图时未连接 ADB；灰色按钮和“—”保留原样。软件界面使用中文，提供中英文 README 与教程。</sub></p>

用于 REDMI G Pro U 系列的 HDR 与分区控光实验。可以调整预算、SF/Alpha 和实验累计 ABL，生成 HDR 图样，查看模型预测，备份、临时应用或保存调光方案。**公开版只包含调光相关内容，不包含显示器桌面、频道、Home 行为或系统菜单改造。**

> [!WARNING]
> 本项目主要自用，面向愿意自行研究的玩家分享。作者并非专业开发者，软件可能有较多错误；不承诺维护、修复、更新或处理请求。参数未完成电流、温升和寿命安全测试，错误设置可能损坏设备。开始前请阅读[风险说明](docs/SAFETY.zh-CN.md)。

## 01 / 先看能否使用

| 显示器 | 支持状态 |
| :--- | :--- |
| **REDMI 显示器 G Pro 32U 2026** | 作者自用机。手动观察以 **分区控光高 + HGiG** 为主；测试系统与范围见[验证记录](docs/VALIDATION.zh-CN.md)。 |
| **REDMI 显示器 G Pro 27U 2026** | **推算、实验分支，没有 27 寸实机验收。** 模型、参数、保存及恢复均可能出现各种 bug。 |
| 其他型号、旧 27 寸屏型、未知固件 | **不支持。** 不应通过手动选型号绕过匹配。 |

研究环境：HyperOS **OS3.0.120.0.UFFMAMN** / Android 14 / 内核 `5.15.148-android14-11-g37010446f523`；Windows 11 25H2（26200.8037）、RTX 5090 D、驱动 32.0.16.2114。系统更新后可能失效，同名型号也需核对实际固件。

### 第一次用：按这个顺序

| 步骤 | 要做什么 | 完成标志 |
| :---: | :--- | :--- |
| **1** | [设置 Windows HDR、开启显示器 ADB](docs/guide.zh-CN.md#prepare) | HDR 已开启，ADB 通道已准备，其他控制器已退出。 |
| **2** | 完整解压 ZIP，双击 **MI HDR Control.exe** | 阅读启动风险与退出提示，再确认型号；无需安装 Python、JDK 或编译器。 |
| **3** | [确认机型、连接并检查备份](docs/guide.zh-CN.md#first-run) | 屏型及固件匹配，初始备份完成，本机组件准备成功。 |
| **4** | [先读回，再改一个参数](docs/guide.zh-CN.md#first-adjustment) | 有本次下发回执；草稿、预测和设备状态分开看。 |
| **5** | [结束临时调节，或另行保存常驻](docs/guide.zh-CN.md#save-restore) | 临时恢复已确认；常驻须单独验证重启后的执行状态。 |

**连接时留意授权弹窗：** 如果电脑或显示器出现本次 ADB 连接的调试授权、管理员权限确认，请点击 **允许**（Windows 可能显示 **是**），再回到 APP 等待连接完成。弹窗是否出现取决于系统和设备当前的授权状态。

包内带有 Python、ADB 和项目组件；原生窗口需要系统 **WebView2 Runtime**。结束使用请点击 APP 右上角 **退出控制器**，等待正常收尾，不直接结束进程。首次连接从使用者自己的显示器读取原厂输入，在自己的电脑准备预算模块和离线模型；公开包不附带作者提取的厂商模块或个人设备备份。

## 02 / SF：哪一圈参与扩展，扩展多强

SF1–5 对应算法网格中向外第 1–5 圈邻格。**数值减小，允许邻格保留更强的数字输出。** 固定 SF2–5=255，给中间 3×3 亮格相同输入：

[![SF1 从 255 调到 0 时，邻格强度与中央行剖面如何变化](docs/assets/research/sf-strength.zh.png)](docs/assets/research/sf-strength.zh.png)

SF1=255 时，本例没有新增数字扩展；128 时，外一格是输入峰值约 49.8%；0 时，外一格可与输入峰值相同。不同 SF 圈可以形成不同轮廓，见[单点逐圈实验](docs/RESEARCH.zh-CN.md#sf)。

图中是**原厂函数的离线数字输出**，没有叠加面板散射。实际光晕还受背光光学结构、液晶漏光、观看环境和画面形状影响。SF 不是高斯模糊半径，255 也不代表屏幕没有物理光晕。更亮的小窗口通常会让周围光晕更明显，取舍取决于个人偏好。

## 03 / Alpha：同样 10% 白色，影响可以完全不同

**Mean 是一格的平均输入，Max 是其中最亮的输入；“桶”只表示按 Mean 选哪项 Alpha。Alpha0=3 中，0 是编号，3 是权重参数。** 研究笔记新增[单格例子与完整术语解释](docs/RESEARCH.zh-CN.md#alpha)，包括 raw 和 APP 实际读回的区别。

**先看白色怎么分布。** 集中成一个白窗时，亮的那几个局部小格本身就很亮；分散成细点时，每格大多为黑、只有少量白色。提高 Alpha0，在下面这个实验中会更照顾后一种格子里的亮点，抬高它们的背光数字请求。总白色面积相同，受影响的区域可以完全不同。

[![集中白窗与分散亮点：实际 Alpha 桶、格数、Mean/Max 和改前改后请求](docs/assets/research/alpha-geometry.zh.png)](docs/assets/research/alpha-geometry.zh.png)

**从左向右读：白色的位置 → 每格选中的 Alpha → 该类格子改前/改后的数字请求。** 灰条是改前，彩条是改后，所有条共用同一标尺；中间的颜色只区分类别。本图只列实际出现的 α0、α4、α7 和纯黑背景，每种颜色旁都有对应格数与数值。

| 本例中的区域 | 格数 | 局部 Mean / Max | 使用哪项 | 只改 Alpha0：3 → 16 后 |
| :--- | ---: | :--- | :--- | :--- |
| 集中白窗边缘 | 32 | 153 / 255 | Alpha4，仍为 11 | 57088 → 57088，不变 |
| 集中白窗内部 | 96 | 255 / 255 | Alpha7，仍为 16 | 65280 → 65280，不变 |
| 窗外纯黑 | 1024 | 0 / 0 | 无亮像素可抬高 | 0 → 0，不变 |
| 分散亮点所在的每个格子 | 1152 | 25 / 255 | Alpha0，3 → 16 | 17408 → 65280，每格增加 47872 raw |

**专业解释：** Dynamic=1 时，Alpha0–7 按局部平均值 Mean 分成 0–31、32–63……224–255 八段，参与与局部最大值 Max 等统计的混合。图中固定 SF 全 255、DC=8、Blend=8，只有 Alpha0 改变。集中白窗的亮格落在 α4/α7；细点让每格平均值降到 25，最亮像素仍为 255，全部落在 α0。纯黑格的 Mean 也为 0，但 Max=0，没有亮输入，本例保持 0。

这些是**预算之前的数字请求**，不能把 17408→65280 直接换成屏幕亮度倍率。SF、全局预算和面板光学继续影响最终结果。Alpha0 不固定控制“某个百分比的小窗口”；较暗的大片内容也可能落在低均值桶。换位置、形状或输入编码，分布会改变。[完整扫描与复现实验](docs/RESEARCH.zh-CN.md#alpha) · [APP 中怎样调](docs/modules.zh-CN.md#halo)

## 04 / 统一预算：重点看 10% 之后的曲线

统一预算是一个全局值，范围 **0–86 个内部单位**。预算足够时，提高它未必改变某个小窗口；总负载受到限制时，较大窗口的曲线会明显分开。

[![统一预算 16、24、41 的全窗口曲线与 10%–100% 局部放大](docs/assets/research/budget-curves.zh.png)](docs/assets/research/budget-curves.zh.png)

上图固定 **32U 2026 / 高控光 / HGiG / 10000 nit PQ 输入 / 累计 ABL 关闭**。原厂 SF/Alpha 下，预算 16、24、41 的 10% 窗口均约 **1852 nit**，全屏参考估算分别约 **501、751、1283 nit**。只改 SF1，负载分布和开始受预算影响的位置也会变化。

**这些 nit 是当前软件模型的参考估算，没有新增亮度计测量。10% 是便于阅读的放大分段，不是固件固定触发点。** 16、24、41 是实验对照值，不构成推荐值或安全线。

### 0.9.30：预算改变后，HDR 映射一起跟随

提高背光预算后，原厂 TMO 若仍按旧的全屏能力映射，1000 与 1200 nit 等不同输入可能提前挤在同一输出上限。现在点击 **应用统一亮度设置** 时，软件会按当前 SF/Alpha 比较预算与原厂 24/86 的分区输出比例，同步 11 项原厂 APL 能力。原厂算法继续生成色调映射曲线；累计 ABL 降亮与恢复时，能力表跟随**本帧实际使用的增益**。

[![HDR 映射联动：历史数字测点对照](docs/assets/research/hdr-mapping.zh.svg)](docs/assets/research/hdr-mapping.zh.svg)

图中是 0.9.28 自用路径留下的 32U 数字记录，本次没有重测完整光学 EOTF。P0 属于 TMO 的输入亮度域；AW 是驱动数字读回，两者都不能直接当作屏幕实测 nit。现有参考 nit 未因此获得新的光学校准。[新状态与操作](docs/modules.zh-CN.md#hdr-mapping)

### EOTF 要单独看

显示器的 **HGiG、明亮、层次、动态** 会改变内容的输入—输出映射，也会改变 EOTF。它与按画面负载或持续时间产生的 APL/ABL 限亮应分开理解。HGiG 是本项目接近标准 PQ 目标的参考，已有观察不能证明它完美跟随 EOTF。

本软件可以调用显示器现有模式，**不编辑各模式完整的 EOTF**。0.9.30 增加预算/ABL 相关的能力表联动补偿，模式本身的内容重映射仍由原厂算法决定。预算研究主要讨论 **10000 nit PQ 输入条件下的输出上限**。10000 nit 是内容输入条件，不是显示器实测峰值，也不应直接填入 Windows HDR 校准的峰值栏。

<details>
<summary><strong>驱动输入、输出、raw 和 nit 怎样区分？</strong></summary>

[![同一 10% 白窗：输入 Mean/Max、空间滤波输出与 MCU 返回缓存](docs/assets/research/driver-stages.zh.png)](docs/assets/research/driver-stages.zh.png)

- 上排是历史驱动 LDF **96×48、0–255** 的输入统计；下排是离线执行得到的 **48×24、16 位** 数字缓存，数值域不同。
- APP 的 `raw` / `raw_apl` 是当前驱动的全局 AW 统计，不能直接当作最高分区输出。`raw_spi` 按原字段保留，不解释为 LED 电流或功率。
- MCU 返回缓存、SPI 相关统计和最终屏幕亮度仍属不同层级；图中没有声称捕获到最终 LED 电流。
- “预估显示亮度”需要匹配的图样、模式和新鲜读回；nit 为同条件参考换算。“—”表示条件不足。

[信号层级、历史输入来源与复现实验](docs/RESEARCH.zh-CN.md#driver)

</details>

## 05 / 模块与技术栈

| 模块 | 能做什么 | 先读哪里 |
| :--- | :--- | :--- |
| **00 联合调整** | 编辑目标、搜索共享参数、查看预测与残差；实验性，优先手动。 | [自动拟合](docs/modules.zh-CN.md#auto) |
| **01 APL / ABL** | 统一预算、负载门槛、峰值额度、回落及恢复、循环范围与透明时间切片。 | [预算与 ABL](docs/modules.zh-CN.md#budget) |
| **02 光晕与控光** | SF1–5、Alpha0–7、DC、Blend、Dynamic。 | [光晕参数](docs/modules.zh-CN.md#halo) |
| **04 HDR 图样** | 白窗、像素、阵列、PQ 输入、GPU 像素回读。 | [图样](docs/modules.zh-CN.md#pattern) |
| **05 传感器与记录** | 查看真实返回的标签与数值；来源不明时保留 raw。 | [读回](docs/modules.zh-CN.md#readback) |
| **06 配置与设备** | 12 组草稿、备份、保存、移除和调光恢复。 | [保存与恢复](docs/modules.zh-CN.md#save-restore) |

**桌面** C++ / Win32 / WebView2，HTML / CSS / JavaScript；**控制** Python 3.13、本地 HTTP、独立 Java 桥接；**研究模型** Unicorn ARM64 执行与项目原生数值组件。数据和组件准备在本机完成，不需要云端 AI。

## 06 / 项目状态、许可与参与

本项目用于个人调光研究，公开分享并非主要目标。作者为非专业开发者，代码质量、兼容性和稳定性有限，可能存在较多错误。维护、问题回复、修复、更新、适配及请求处理均不作承诺。

首发定位为**实验预览**。27 寸、自动拟合及当前常驻组件均有已记录的限制；当前构建尚未完成无其他控制器介入的完整重启验收。测试覆盖、失败夹具与恢复结果见[验证记录](docs/VALIDATION.zh-CN.md)。

署名统一使用 **MI HDR Control contributors**。程序与功能性界面代码采用 **GPL-2.0-only**；原创文档、图表和独立美术素材采用 **CC BY-NC-SA 4.0**。GPL 代码保留商业使用权，原创非商业素材不因此获得商用授权。[许可范围](docs/LEGAL.zh-CN.md) · [NOTICE](NOTICE.md)

提供 6 种配色，预览放在[文末](#themes)。内置 Noto Serif SC、Roboto Condensed、Share Tech Mono 使用已有开放许可；未打包 Matisse 商业字体。详见[配色与字体记录](docs/THEME_REVIEW.zh-CN.md)。

[从自用包生成干净公开包](docs/RELEASING.zh-CN.md)说明版本小修、参数变更和原生组件升级各自需要重验的内容。显示器 ADB 的实拍路径见[连接教程](docs/guide.zh-CN.md#adb)。


欢迎通过 [Issues](https://github.com/Korhii/MI-HDR-Control/issues)指出错误，在 [Discussions](https://github.com/Korhii/MI-HDR-Control/discussions)交流，也可提交 PR。交流入口保持开放；作者不承诺回复、维护、更新、修复或合并提交。

<a id="themes"></a>
## 07 / 界面配色

共 **6 种配色**，默认 **素·黑白（MONO）**；教程统一使用暗黑 MONO。右上角主题按钮可分别选择明暗和配色，只改变界面外观。以下为 **APL与ABL控制页顶部**的实际截图：ADB 已连接，实时调试关闭，未应用参数。构图参考用户示例，UI 大小为 100%；使用原生 2× 像素的无损 PNG（1770×2908），连接地址已遮挡。曲线为数字模型参考，未做光学测量。点击查看原图。

| 素·黑白 · MONO | 初·绿紫 · 01 | 零·蓝银 · 00 |
| :---: | :---: | :---: |
| [![素·黑白](docs/assets/themes/mono.png?rev=0926-connected)](docs/assets/themes/mono.png?rev=0926-connected) | [![初·绿紫](docs/assets/themes/unit01.png?rev=0926-connected)](docs/assets/themes/unit01.png?rev=0926-connected) | [![零·蓝银](docs/assets/themes/unit00.png?rev=0926-connected)](docs/assets/themes/unit00.png?rev=0926-connected) |
| **二·赤橙 · 02** | **八·桃绿 · 08** | **六·蓝金 · 06** |
| [![二·赤橙](docs/assets/themes/unit02.png?rev=0926-connected)](docs/assets/themes/unit02.png?rev=0926-connected) | [![八·桃绿](docs/assets/themes/unit08.png?rev=0926-connected)](docs/assets/themes/unit08.png?rev=0926-connected) | [![六·蓝金](docs/assets/themes/mark06.png?rev=0926-connected)](docs/assets/themes/mark06.png?rev=0926-connected) |
