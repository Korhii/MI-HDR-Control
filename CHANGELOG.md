# 0.9.30-public-preview.1 · 紧急修复 / Critical fix

- 紧急修复公开版本机生成的预算内核模块（`oem-budget.o`）在 `aarch64-freestanding-none` 编译目标下忽略 `-ffixed-x18` 的问题：改用 `-target aarch64-linux-android -ffixed-x18`（`+reserve-x18`）重新构建，消除全部 `x18` 影子调用栈（Shadow Call Stack）寄存器写入，修复冷启动约 5 分钟 `misight` 就绪加载模块后触发内核中断崩溃（绿屏卡死并自动重启）的严重缺陷。
- 在 `scripts/build_local_oem.py` 与 `tests/test_hdr_mapping.py` 增加 ARM64 内核 `x18` 及 FP/SIMD 指令静态门禁与 Unicorn 逐指令监控回归测试；生成的 `mi-oem-runtime.ko`（`135616` 字节）与已验收的 0.9.30 参考模块逐字节一致，并在 32U 实机跨过 5 分钟唤醒节点连续稳定运行核验通过。
- 已升级旧版 `0.9.30-public-preview` 的用户：解压本修订版连接显示器后（若开启过“保存到显示器”，请在开机前 4 分钟内重新点击一次“保存到显示器”或“移除永久方案”），即可自动重建本地缓存并替换设备上的旧模块。旧版本标签与附件保留，本修订设为 Latest。

Critical fix for `resources/preparation/oem-budget.o` where `aarch64-freestanding-none` ignored `-ffixed-x18` and clobbered Android 14 ARM64 GKI Shadow Call Stack register `x18`, causing a kernel panic (green-screen freeze and watchdog reboot) when `mi-oem-runtime.ko` loaded ~5 minutes after a cold boot. Rebuilt with `-target aarch64-linux-android -ffixed-x18` (`+reserve-x18`), matching the verified 135,616-byte 0.9.30 reference module byte-for-byte, guarded by static ELF and Unicorn `x18` sentinel tests, and verified on 32U hardware past the 5-minute `misight` activation point. Users who previously saved a permanent on-monitor scheme with `0.9.30-public-preview` should connect within the first 4 minutes after boot and click Save to monitor (or Remove permanent scheme) once to replace the on-device module. Published as Latest; previous releases remain retained.

# 0.9.30-public-preview

- 同步自用 0.9.30：预算/累计 ABL 与 11 项原厂 HDR 能力联动，读回显示 P0 与生效状态；保留恢复、失联和模式边界。
- 保留公开修订 2 的 A/B、备份发现与进度读写修复；保留新热缓存，启动后区分 HTTP/连接问题与界面错误。
- 更新公开的本机模块生成器及地址准备器；预算模块仍从使用者自己的原件生成，不直接分发厂商模块。
- 额外修正 HDR 映射失败后可能继续续租的状态耦合。自用原件保持不变。
- 同步双语说明及数字测点图；原有布局未变的截图保留原 0.9.26 来源标注。

Budget/ABL-linked factory HDR capabilities, current P0/status readback, retained A/B/backup/warm-cache features and corrected startup error reporting. Owner-local generation now includes HDR relocation. Fixed renewal remaining active after mapping failure. Private originals are preserved; old releases remain available.

# 0.9.26-public-preview.2 · 公开修订 / Public revision

- 修复新解压目录的显示器已有备份识别；先连接检查，有备份直接复用，无备份才选择位置。首次备份完成前不开始调节。
- 顶部常驻栏增加显示器默认 / 调节后配置切换，保留未应用草稿与永久方案。
- 修复 Windows 模型进度文件轮询占用导致的偶发拟合中断。
- 同步中英文教程、逐模块说明、验证记录和后续发布检查。本修订设为 Latest，已发布的 .1 保留。

Existing-backup discovery, top-bar default/tuned comparison and transient Windows progress-file contention fixes. Paired guides and maintained release checks updated. Published as Latest; previous .1 artifacts are retained.

# 0.9.26-public-preview.1

- 修复 HDR 图样顶部参数文字：黑底提高亮度，亮底改用黑字；保留原有几何、PQ 输入和隐藏文字功能。
- 更新真实 ADB 在线主题图、便携数据目录及迁移说明；补充连接时的授权／管理员权限确认。
- 开放 Issues、Discussions 和 Pull Requests；不承诺回复、维护、修复、更新或合并。
- GitHub Latest 提供当前便携包下载，项目继续定位为实验预览。上一版附件与标签保留。

Fixed HDR annotation contrast on dark/full-white backgrounds without changing geometry, PQ input or hiding. Updated connected theme images, portable-data/relocation guidance and ADB permission prompts. Feedback and pull requests are open without a maintenance commitment. This experimental-preview revision is the Latest download; previous artifacts remain available.

# 0.9.26-public-preview

[中文说明](README.md) · [English](README.en.md)

- 以 0.9.26 为源包，保留竖向 A4 窗口与新版 ABL 关闭、循环/未收敛、透明时间切片及投影。
- 修正统一预算/ABL 快照耦合、迟到预测覆盖、离线 JSON 导入和 ADB 多入口识别问题。
- 中英文 README、首次使用/逐模块教程同步更新；补齐 Alpha 与信号层级解释。
- 21 张暗黑 MONO 教程图、6 张真实 ADB 在线的 APL/ABL 页首配色图；设备菜单图沿用同固件的真实裁切记录。
- 保留独立桥接与使用者本机准备组件、仅调光范围、分层许可及实验预览定位。

Experimental preview based on 0.9.26: current A4/ABL behaviour retained; coupled Apply, stale forecasts, offline file import and discovery corrected. Updated bilingual guides, signal glossary and actual captures. No second-device/LAN acceptance, thermal/electrical safety certification or completed uninterrupted reboot acceptance is claimed. Published downloads are listed in Releases.

## 界面与缓存修订 / UI and cache revision

启动弹窗集中风险与正常退出提示；完成提示仅确认；自动保存简化，JSON 支持原生另存；离开曲线节点即隐藏提示；ABL 开启整区灰化，修复导入后无拟合结果的刷新；响应冷缓存 35.05→4.59 秒，逐字节一致。中英文教程与截图同步。

Startup risks/normal exit, acknowledgement-only notices, autosave with native JSON Save As, node-only tooltips, ABL-disabled fitting and corrected no-fit import redraw. Parallel cold caching 35.05→4.59 s with byte-identical results. Paired guides and captures updated.

## GitHub 首发 / First public release

中英文 README、免责声明、启动提示及署名说明增加 AI 工具制作声明；提供明确便携包下载入口。建立只读公开检查与手动批准发布步骤，保留个人实验、无维护承诺及原有许可/硬件边界。

AI-assisted creation disclosed in paired READMEs, disclaimers, startup and attribution. Added portable download entry, read-only public checks and an explicit manual release-approval step. Personal-use scope, support policy, licenses and hardware limits remain unchanged.
