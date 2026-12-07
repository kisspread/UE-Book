---
title: '2026-12-07 引擎周报'
date: '2026-12-07'
---

# 2026-12-07 引擎周报

## ✨ 新功能

- USDCurves 新增插件：将 Unreal 曲线映射到 USD splines 并支持 held time samples，可在 seconds、ticks 和 timecodes 之间共享，供 SequencerAnimUSD 和 UsdAnimSequence 使用。
- nDisplay 的 Seamless bloom 地图捕获现在启用 Temporal Anti-Aliasing（TAA），使光照贴图能跟随移动、渐变或关闭的光源。
- UMG 在 PIE 中支持 Widget Blueprint 的 Live Editing（由 UMG.Editor.LiveEditInPIE 控制）：提交时树编辑会应用到运行中的 Widget，编译后属性、动画、Graph 和绑定变更会就地更新。
- PoseSearch 的 Rewind Debugger 数据现在可通过 Python 和 MCP 访问。
- UAF 在 Apply Additive、Layering 和 Blend Mask 编辑器脚本中支持 abstract blend masks。
- RigVM 在折叠自包含的 execute chain 时暴露一个 execute pin。
- UAF 新增可选的 trajectory override，供 Motion Matching 节点使用；绑定后单角色搜索使用该 trajectory 而非从 pose history 收集的默认 trajectory，避免 pose history 节点运行晚于 Motion Matching 搜索时的帧延迟问题。
- Wasm 平台为手机和平板上的 Slate 文本框提供屏幕键盘。
- UAF Layering 新增 Sub Tree Input layer。
- Marking Menus 进入 Beta，由 AnimatorKit 启用，并提供 Enable Marking Menus 偏好设置。
- Sequencer 支持从 Python 和 agents 读取及设置 key interpolation、tangent weighting 和 flat tangents。
- RigVM 在 Blueprint 独立资产的 Settings 面板中显示变量默认值。
- Media Profile 源现在在启动时自动打开（UE 5.9）。
- Outliner 现在直接显示导出所引用的资产。

## ⚡ 性能优化

- UAF 为每个 anim node graph instance 增加 cluster hysteresis，减少不必要的 cluster 切换。
- PoseSearch 在构建 FSearchIndexBase records 时不再阻塞 DDC 调用。
- Lumen 移除了 screen probe 和 radiance cache border fixup passes 中多余的 border texel requantization，这些 pass 仅复制 texel 不进行计算，避免抖动引入噪声。
- Lumen Screen Probe Gather 使用 rank-1 lattice 替换 Hammersley 均匀屏幕 probe tile jitter，改善收敛性。
- RigVM 停止 SRigVMVariantWidget 每帧扫描 asset registry。
- TEDS.AssetDataStorage 在 UE5 中默认关闭，避免编辑器在无读取方时将 asset registry 镜像到 TEDS。
- Mac DirectoryWatcher 在派发 delegates 时不再持有 FileChangesLock，减少锁竞争与潜在停顿。

## 🐛 Bug 修复

- USDCurves：修复 Linux editor 链接错误（忽略未解析符号），并仅在 Windows 构建 C++ 自动化测试以修复 Mac editor 链接。
- FRichCurveKey::operator== 现在比较 tangent weights，并在每个关键帧上比较 arrive tangent。
- 修复 UStaticMesh::EnforceLightmapRestrictions 中的编辑器断言 check(NumUVs > 0)，以及编辑受该修复影响的网格时可能发生的下游渲染崩溃。
- 修复约束或 body 引用无名骨骼时 Physics 崩溃的问题。
- 修复引擎退出时 UAnimSequence::BeginCacheDerivedData 断言（task in-flight）问题。
- 当 ACLPlugin 禁用时，不再警告缺少默认动画编解码器。
- UAF 中 State Tree Set Variable 任务的变量现在像 binding 一样被查找、重命名和检查。
- 修复 UE5/Main 构建，在 blend mask editor library 中调用 IAssetTools::IsNameAllowed。
- Landscape Blend 材质表达式：修复首次保存后 Use Legacy Blend Behavior 意外变为 true 的问题，并在细节面板添加 Reset to Default 箭头。
- 通过将 bAutoRecompileVM 设为 NonTransactional，确保撤销时仍能自动重编译。
- TUnboundValueMap 销毁时释放数据缓冲区，修复内存泄漏。
- ToolsetRegistry 仅在 tool call 设置时清除 GIsRunningUnattendedScript，并延迟到异步完成。
- VulkanRHI 集成了多个来自 //UE6/Main 的修复。
- AssetReferenceRestrictions：修复编辑器退出时 GEditor 为 null 时 FDomainDatabase::MarkDirty 崩溃。
- UnrealCanvasBridge：在退出 purge 前停止 viewport stream，修复编辑器退出崩溃。
- 为 AddWork/StopWorkTest 调试控制台命令添加空任务列表保护。
- LandMass：修复使用 -SkipEditorContent 烹饪时的错误，标记编辑器专用类加载的包为 editor-only loads。
- Mutable：Texture Interpolate clones 获得自己的 factor，修复编译挂起。
- WidgetFinder：停止读取 Slate 无法绘制的 widget 属性，并保护编辑器中崩溃的行。
- UAF：修复在 UAF Animation 任务有执行运行时数据之前保存的 State Trees 在加载和烹饪时编译失败的问题。
- Blueprint 节点模板缓存不再记录到调用者的 transaction 中，避免污染撤销历史。
- PakFile：FPakProcessedReadRequest::CancelImpl 不再可能导致双重完成，修复 IoDispatcher 挂起。
- 修复没有 hit shaders 的 mesh sections 上未初始化的 SBT records。
- TSR：修复在不支持 64 位图像原子操作的设备上创建 R64 velocity dummy UAV 时的 Vulkan 崩溃。
- 修复将 UAF 变量拖到 outliner 类别上时的崩溃。
- HLOD：修复没有任何变化时 HLOD 被重建的问题，以及两个 mesh approximation 问题。
- Niagara：在 system update context 内应用编译结果，避免运行中的模拟被中途修改。
- GKlib：停止 gk_sigtrap 交换进程级信号处理器。
- DeformerGraph：修复 DG_Function_Bend 在小弯曲角度下的数值不稳定（抖动/压缩）。
- Python 初始化失败时释放 GIL（UE-418345）。
- Nanite：修复 Nanite spline meshes 上使用未变形顶点数据的 masked materials 在 HW raster pixel shader 中的问题。
- MetaHuman Character：针对编辑器退出时渲染缩略图崩溃的推测性修复。