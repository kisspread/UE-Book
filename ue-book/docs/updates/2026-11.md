---
title: '2026年11月引擎更新月报'
date: '2026-11-28'
---

# 2026年11月引擎更新月报

## ✨ 新功能
- **LumenWorldCache**：引入自动表面缓存，取代依赖预计算 mesh cards 的 LumenSurfaceCache，新系统采用完全随机光照，为 Lumen 提供更通用的全局光照缓存。新增 clipmap 控制参数 `r.Lumen.WorldCache.FirstClipmapRadius` 和 `r.Lumen.WorldCache.ClipmapResolution`。
- **LumenPT**：从 LumenRef 重命名为 LumenPT，作为实验性直接与间接光照参考模式，并新增高度雾支持。
- **Nanite Ray Tracing**：新增 FNaniteRayTracingSceneExtension 和 FNaniteRayTracingSceneExtensionRenderer 的基础支持，为 Nanite 硬件光线追踪场景管理提供扩展框架。
- **HWRT**：有限支持 Nanite ISM/HISM 的 world position offset，统一了静态网格、ISM、HISM 和 Nanite proxy 的 ray tracing world position offset 策略，并添加 DecodeRayTracingInstanceId 以正确路由 GPUScene 实例查找。新增 RHICopyAccelerationStructures，可将已构建的 BLAS 克隆到另一个具有等价拓扑的 geometry 中。
- **Static Meshes**：对 OMM（Opacity Micromap）的支持已落地第一阶段，提供基础 opacity micromap ray tracing 测试与 shared micromap curve helpers。
- **StateTree**：支持 transition payloads，可在状态转换之间传递数据，并相应调整相关 static_asserts。
- **Web/Wasm**：Mac 和 Linux 安装构建附带 Wasm 目标平台；Wasm Memory64 实现 2 GB 以上堆寻址，新增 WasmSmokeHighHeap Node 测试；移动端各 tier 的 shader libraries 和 cold shader groups 独立打包到 IoStore container，由 WebGPU RHI 按运行 tier 挂载加载；游戏文件增加 Cross-Origin-Resource-Policy: cross-origin。
- **Blueprint Graph DSL / Toolsets**：C++ DSL 成为唯一 Blueprint graph DSL，扩展覆盖 graph 中 agent 会遇到的其余内容；declaration tools 覆盖 My Blueprint 面板和 Class Settings。新增 LiveDebugView 实验性引擎插件，提供 agent-drivable runtime debug views 和 trackers，并以 MCP tools 形式服务。ShellToolset 工具抽取到独立的实验性插件。
- **Python / Scripting**：IK Retargeter 新增 Python emitter；ShaderAudit 新增 Python API（加载 SHK 文件并通过 pandas 查询）；Static mesh 到 Skeletal mesh 转换开放 Python 和 MCP 访问；Python Levels/Worlds 暴露 World Partition streaming descriptor；Smart Objects 和 World Conditions 从 Python 编辑时应用 details panel 所应用的 repairs 和 query compilation，并补充缺失 script entry points；MaterialEditingLibrary 将 VertexColor 及类似节点的未命名 RGB 输出命名为 "RGB"；PIE 启动时记录每个新进程的日志文件，并在 dedicated server 开始监听时向脚本报告；EDA 将 Python interpreter 报告为 sys.executable。
- **UMG / Widget**：UMG WidgetBlueprintEditorSubsystem 新增 Palette 收藏与分类的脚本访问（GetPaletteFavorites、AddPaletteFavorite、RemovePaletteFavorite、Get/SetPaletteCategory），UI 控件路由到这些函数；WidgetAnimationToolset 新增脚本能力（设置 Widget Material track 的 brush property path、列出 widget animation 的 bindings 及 widgets、获取/设置 2D transform section 的 active channels）；Level Sequence audio section 新增“是否重复”脚本 getter。
- **Unreal Canvas**：Bridge 将编辑器语言传递给服务器并显示本地化依赖安装清单，Unreal Canvas 服务器更新至 v1.1.0；Build Source 在所有引擎上从 Local 路径开始；支持将资产拖放到 3D preview card 上，并且不会覆盖被拖拽文件旁边的同名文件。
- **Gaussian Splat**：支持使用 tiled rendering 渲染重叠数据集。
- **nDisplay**：新增固定帧率 TimeStep 模式（按固定帧率步进、不检测任何对象且从不等待）；为 tiled 和 overscanned inner frustums 引入基于镜头参考帧的 DoF 限制（`r.DOF.Kernel.LimitsInLensFrame`），并在 Switchboard 启动的 nDisplay 节点上默认启用。
- **Shader Compilation**：更新 DXC 至 v1.10.2605.37（Windows、Mac、Linux）。
- **Switchboard**：引擎 Python 升级后自动重建 Python 环境，并在每个设备上运行各自的引擎 Python。
- **Workspace Outliner**：允许在独立编辑器中打开不属于当前工作区的资产。
- **Level/Actor Toolsets**：Chooser Table Editor 增加 row groups；LevelToolset 增加 saved level actors、loaded-only actor search 和 level instance levels 支持；ActorToolset 增加 editor-only components 和 used materials 支持；World Partition per-cell streaming 数据在 cook 期间可选 CSV 导出（由新 console variable 控制）。

## 🚀 重大变更
- **Lumen**：移除实验性 Lumen 路径 `r.LumenScene.DirectLighting.Stochastic 1` 随机表面缓存光照路径和 `r.LumenScene.GPUDrivenUpdate` GPU 驱动更新路径，由 LumenWorldCache 取代。MegaLights 移除 Global SDF tracing 支持。
- **HWRT/RHI**：ray tracing 数据迁移至 FRayTracingSceneExtension，移除 FPrimitiveSceneInfo 等中的废弃代码，并统一 ray tracing world position offset 策略。HWRT 的 BLAS compaction 现在由 FRayTracingGeometryManager 显式执行，默认开启（`r.RayTracing.Compaction.Explicit=1`），可启动时设为 0 回退到旧 RHI 内部 compaction，移除 RHI 侧 BLAS compaction request handlers。不再在 RHI 层维护 ray tracing geometry streaming 概念，FRayTracingGeometry 的 streaming 状态改为统一的 NotStreamable / StreamedOut / StreamedIn 枚举，并通过 SetInitializer 设置。
- **Web/Wasm**：UBT 增加构建时拒绝规则，bNoStaticDestructors 仅支持基于 LLVM 20.1 或更高版本的 Clang；bSkipCompilation 模块若可通过名称加载则会被拒绝。Wasm 安装引擎拒绝 Target.cs web 编译设置中无法与预编译引擎模块匹配的选项，并警告仅影响项目代码的 UBT 选项。
- **UMG / Toolset**：UMG 的 WidgetAnimationToolset 插件被 UWidgetBlueprintEditorSubsystem 中的函数替代，相关脚本和集成需要迁移。Blueprint Graph DSL 中 C++ DSL 成为唯一 DSL，替代其他实现。ShellToolset 移至实验性插件。ToolsetRegistry 的 cooked-runtime toolset 支持现在从 AIRuntimeCallable tools 推断，替代手动配置。
- **Deformer Graph**：脚本化默认值和组件绑定编辑现在通过 action stack 路由，支持撤销/重做。
- **UAF**：Parameter 变量在 UAF 内变为只读，禁止外部修改。

## ⚡ 性能优化
- **Lumen**：World Cache accumulation buffer 不再每帧清空，仅清理修改条目，但需额外 16MB 非瞬态内存；屏幕像素 dispatch 改为 8x4 tile 波形处理；scene lighting 与 trace paths 多项 GPU 优化；radiance cache HWRT 减少 pass 依赖并跳过不必要合成 pass，在 console 上节省约 0.06ms；直接与间接光照分开 dispatch 以重叠异步队列执行；LumenWorldCache 在 mod 256 cell coordinate keys 回绕前主动 evict 条目。
- **HWRT/RHI**：使用 bitmask 替代 set 跟踪 referenced geometry groups，重构 cached ray tracing data 的失效与更新逻辑，修复竞争条件，并为 SBT 与异步 compute 上 raygen shader pass 添加同步；仅在实际能够读取 ray tracing hit group parameters 时才进行设置，避免无用参数设置开销。
- **RDG**：新增 AddBarrierPass UAV 变体以支持 SkipBarrier 标志的 UAV，避免不必要 barrier；修复 FRDGBuilder::AddPassDependency 数据竞争和 ExcludeList 未正确处理的问题。
- **AssetRegistry**：gather cache 分片根据 tag data 大小而非仅 asset count 进行划分。
- **Web**：GetMemoryUsedFast 改为无锁读取 heap top；Web RHI 采样 back buffer 的 bind groups 在 web 上缓存；prewarm lists 中无法等待的、READY 后立即需要的 pipelines 保留在启动部分，Lyra web 桌面 prewarm list 针对 Lumen dispatch wraps 重新录制；Unreal Canvas 转换缓存导入移至独立 converter 进程，不阻塞编辑器。
- **Animation / Physics**：FAnimNode_SaveCachedPose 当缓存 pose 不会被复用时不再执行缓存；RigLogicUAF 的 `FUAFRigLogicAnimOp::EvaluateValues` 直接将 RigLogic joint 输出写入 VQVd bone storage，并 force-inline float curve accessors；UAF 多个链接到达同一 trait stack 时只添加一次，切换变量绑定时只编译一次 UAF asset；PoseSearch 当搜索在游戏线程外运行时将 motion matching debug draw 延迟到游戏线程执行。
- **Material / Shader**：Material Shader Maps 只存储实际被 map 保留的 shader 的 bytecode，避免重复代码遗留未使用 bytecode 占用内存并触发 `SortShaderData` 断言。
- **GeometryScript**：primitive-from-list 函数修复 int32 尺寸溢出和避免无界分配。
- **PythonScriptPlugin**：Python wrapper type rebuilds 现在持有 GIL，提升并发重建的线程安全性。

## 🐛 Bug 修复
- **StylusInput**：修复 RealTimeStylus COM 对象泄漏及释放顺序问题，修复 Wintab 光标按钮名多于实际按钮数时的崩溃。
- **Ray Tracing / HWRT**：修复特定场景下 ray tracing scene 缺失 primitives、instanced static meshes 和 Nanite proxies 相关问题；修复平台预览禁用 raytracing 时的错误；修复 CLAS 装配部件 hit shader 中 WorldNormal 不正确的问题；翻转几何法线以匹配 detail normal，修复双面材质上的多种渲染 bug；修复 ray tracing 禁用期间创建的 skeletal mesh static geometry streaming 状态，并在 LOD stream-in 时跳过已 evicted 的 geometry。
- **MegaLights**：修复体积效果忽略 IES 配置文件的问题，修复不支持 async compute 平台上的崩溃。
- **Lumen**：在 mesh card 捕获期间禁用全局距离场，修复 raster 与 Lumen Surface Cache 使用距离场采样节点时的结果不一致；使用随机浮点量化修复 R11G11B10_Float 存储 World Cache lighting 时的颜色漂移；修复 World Cache 禁用时的路径提前终止并替换为 Russian roulette；Lumen scene direct lighting 对每光源类型的光 tile dispatches 进行 wrap，避免超出 group count 限制。
- **UAF**：修复 BindableValueCustomization；FUAFMirrorAnimOp 在骨架层级变化时重建缓存；FRemapPoseData 检测参考姿势骨骼网格变化；notify injection 仅允许通过 FUAFNotifyInjectedModifierDesc 显式 opt-in 的 modifier；为 RunScriptEventByName 添加 UE_MT_SCOPED_WRITE_ACCESS guard；加固变量引用 picker 的 AllowedType 过滤；skeleton 缺失时跳过 mirroring 和 pose history collection 而不是崩溃；停止重试包含 skeletonless sequences 的数据库；项目设置变化时重建 UAF Browser；变量 Category 重置为默认值时刷新 Variables 面板；Pose History Anim Param 报告 bound variable 及其 owner。
- **ChaosVehicles**：修复 vehicle manager 销毁时对 stale vehicles 的 assert。
- **UMG / Slate**：推迟 UCheckBox 和 UWidgetSwitcher 中 FieldNotify 广播直到 Slate widget 更新；修复 ToggleWidgetAsVariable 会修改属于其他 Widget Blueprint 的 widget 的问题；Slate 将 `AllowContentToShrink` 从 `SScrollBox` 转发到内部 `SScrollPanel`。
- **World Light Grid**：收紧 CVar 钳位，防止误设过高 `r.Forward.WorldLightGrid.Resolution` 时因内存不足而崩溃。
- **WebGPU / WebRHI**：映射用于写入的 buffer range 初始化为零，修正填充长度被误传为结束偏移；只读深度或模板的 pass 不再记录 render bundles（浏览器忽略 bundle 的只读标志）；writable-depth 跟进修复 multisampled limit warning、WebKit detector、depth copy stats 和 contracts；draws 仅在更新之前排队的工作完成后绑定流式纹理引用的新 target；render pass 内记录的 CPU buffer upload 不再错误切分 pass；非 4 字节对齐的 CPU buffer write 会保留相邻字节；pipeline 因 internal 或 out-of-memory 错误创建失败后不会继续保持绑定；GPU frame time 会忽略不推进的 begin-of-pass timestamp；主线程 WebGPU 调用抛出 JavaScript exception 时通过错误卡停止游戏；prewarm 记录的 pipeline 可在 canvas format 不同的 device 上正确匹配；Web shader format 现在会转换 memory-only barriers，而不是直接 stub 掉整个 shader。
- **Web/Wasm 平台**：无 GPU adapter 时提示硬件加速可能关闭并给出开启方法；file:// 打开的页面提示通过服务器提供服务并命名 Play_ launcher；deferred pick 与 forward pick 一样运行 2 个 task-graph workers；移动端两个 tier 均设置 phone worker 上限，Firefox 从 forward 启动，丢失设备时使用 forward fallback，Chromium 版本下限设为 133；Slate 文本框中 Backspace 可正常删除；浏览器保持音频挂起时音频 mixer 继续渲染；安装引擎会 cook 项目在 NeverCookPluginContent 中列出的插件内容；Lyra 语言设置仅列出当前构建可解析的 cultures；无 vendor 的 adapter 使用 unknown vendor id 避免断言；Wasm UAT stage 命令删除页面的文件列表；webdoctor.py 按引擎方式读取容器并在 Shipping stage 传递正确 host；FPThreadEvent::Wait 在事件 mutex 外打开任务工作线程的 oversubscription scope；安装构建为项目挂载 Saved 使存档重载后保留；Android pthread pool 调整为 24；Wasm_ASTC 保持 alpha 和 UI 纹理为 4x4 blocks，增量 cook 能识别其纹理规则；sky capture shadow extension 从 GetOnPostEngineInit() 创建；Textures 在要求整块 mip 的 RHI 如 WebGPU 上第一 mip 保持完整 block；IO-worker size 请求对瞬时 HTTP 错误进行重试，失败时不再将 size 误报为 0 字节；UBT 在 no-op Wasm 构建中保留 makefile；查询 mask 在长串无 `=` 的 `?` 下改为线性时间处理；fatal stop 后游戏不再在错误卡背后继续运行；Staging 日志占位符与参数数量不匹配；crash report 仅发送固定字段列表并记录 CrashGUID，构建机写入带 line records 的 crash symbols；Wasm Crash Reports Standard 掩码所有 context 字段，发送对话框显示完整上传 URL。
- **Unreal Canvas**：编辑器退出时若服务器下载进行中不再崩溃；converter 先写出 job 的包到磁盘，待 derived-data cache 持有导入构建内容后再应答 job。
- **Mover**：用户自定义结构在数据存在期间保持其 struct type 存活；在 Uninit 中释放状态机工作数据；修复注销活动 modifier logic 后的崩溃以及某些条件下不受控的蹲伏振荡。
- **Linux / Mac**：Linux DeleteFile 和 DeleteDirectory 移除符号链接包括悬空链接；Mac 替换 UnrealEditorServices 中废弃的 AppKit API；Mac WebBrowser 正确处理 WKWebView 下载，避免将下载内容当作导航加载。
- **Misc**：Pose Driver 修复当前 LOD 剥离 source bone 时发生的崩溃；CommonUI 修复关闭 modal 后焦点恢复到已禁用 widget 的问题，KeepSharedInputModeTags 按 local player 统计 active activatable widgets 添加或移除 input mode tags；FAnimNode_SaveCachedPose 防止循环 cached pose link 导致重入 Update/Evaluate；TmvMedia Transcoder 修复 transcode 取消、超时或失败时仍有帧在编码导致的崩溃；RDG 修复多个 AddSetupTask overload 未透传 WaitPoint；nDisplay 从 camera view 获取 DoF focal length 保证 tiled 和 overscanned inner frustums 保留深度场效果；GeometryScript 修复 CopyBonesFromMesh 在 weighted root bone 及零骨头下的 fatal checks，修复 ComputeTangents 使用负 UV layer 时的崩溃；PythonScriptPlugin 绑定 Python callable 时若 Blueprint 重新编译不再读取已释放 delegate 数据，移除重复 RebuildGIL 声明；Python Levels/Worlds 编辑器替换 level 时释放对 open level package 的 Python 引用；IK Retargeter 实验性 op controllers 在 op 消失后拒绝操作、标记 retargeter modified 并通过 ApplySettings 应用设置，脚本 setter 咨询 editor 的 asset reference filter；Physics toolsets 加载 PhysicsAssetEditor 后再请求 subsystem；防止 Python 使用 LightWeightInstanceFactory 时崩溃；nDisplay Blueprint 在 config factory 外部创建时获得 factory config setup，通过 config factory 导入 .ndisplay 读取文件而非 assert，六个 setter 脚本编辑记录 undo 和 Multi-User；Movie Render Graph AddLabeledEdge 在成功创建 edge 时返回 true；CameraCalibrationCore 当 after-tonemap lens distortion pass 的 material 未解析为 post-process material 时跳过该 pass；Mutable 合入 null-dereference 和 pending-update 修复；Toolset Level GetFolders 不再列出旧文件夹；WidgetAnimationToolset RemoveWidgetAnimation 刷新 Animations 列表；PackFactory 加固 .upack 导入；Audio PATT 在编辑器中将 Synesthesia Meter 切换到 Peak 或 TruePeak 时设置 zero attack 和 digital response；MetaHuman PATT ProcessPerformance 保留自定义 mono face models；MVVMToolset ListBindingConversionOptions 按 binding type 比较 function-backed fields，setter destinations 不再被误报 unbridgeable；UAnimationBlueprintLibrary::AddAnimationNotifyStateEvent 调用 OnAnimNotifyCreatedInEditor；ToolsetRegistry 在 baked tool schemas 记录 location keyword 错误，PerfToolset 递归树改内联描述；Cheat extension 注册移至 StartupModule/ShutdownModule 并在 module shutdown 移除；Live Link Hub 在独立 Live Link Hub 暂存 PythonScriptPlugin 脚本；RigVM 修复 trait pin 类型变化时 OrphanPins 崩溃，取消动作撤销期间保持 host recompile bracket；ColorCorrectRegion 将 LightCardExtender unbind 从析构函数移至 BeginDestroy；Workspace Editor 资产重命名后保持文档导出有效；动画层接口组名称以 culture invariant 字符串存储修复本地化编辑器中不同组混入同一分类，曲线选择器过滤当前动画资产所用骨骼以外曲线；Skeletal Merging MergeSkeletons 跳过空 skeleton；Groom 只对已构建 cluster LOD 执行 decimate，strands culling LOD 钳制到这些 LOD，属性编辑前完成 binding build 避免 stale -1 target min LOD 崩溃，buffers lock 下重新验证 groom cache 帧跳过 binding 没有 root data 的 mesh LOD；资产注册表忽略标记为 unreachable 的 editor-data 避免处理崩溃；MetaHuman Character 修复编辑器退出工具仍活动崩溃，角色材质已设置但预览未加载崩溃；Switchboard Settings dialog 打开足够宽；AnimGenOffline 修复 control rig posing 问题。

## 🔧 API 变更
- 移除 FPrimitiveSceneInfo::AddStaticMeshes 和 FPrimitiveSceneInfo::UpdateStaticMeshes 中未使用的参数。
- 新增 GRHIGlobals.RayTracing.SupportsAsyncRayTraceDispatchIndirect 全局变量，用于检查平台是否支持异步 compute 上的间接 raygen dispatch。
- 支持在 FD3D12CommandContext 上覆盖 DispatchRays 行为。
- RDG 新增 AddBarrierPass UAV 变体。
- HWRT 数据迁移至 FRayTracingSceneExtension，相关 API 结构发生变化；FRayTracingGeometry 的 streaming state 改为统一枚举（NotStreamable / StreamedOut / StreamedIn），并通过 SetInitializer 设置；新增 FRayTracingCompactedSizeCS 全局 shader，向高层代码开放 BLAS compaction 功能。
- StateTree 新增 transition payload 支持，相关 static_asserts 由 TIsDerivedFrom 替换为新的检查方式。
- AssetTools 新增 IAssetTools::FindAssetByObjectPath，可查找 package 已存在磁盘但尚未进入 asset registry 的资产；ToolsetRegistry 的 AssetExists 使用该接口。
- UMG UWidgetBlueprintEditorSubsystem 新增多个 Palette 收藏与分类函数，并替代 WidgetAnimationToolset 插件；WidgetAnimationToolset 新增脚本设置 brush property path、列出 bindings、操作 2D transform section active channels 的能力。
- Level Sequence audio section 新增 repeats getter。
- Python Levels/Worlds 暴露 World Partition streaming descriptor。
- ShaderAudit 新增 Python API。
- Smart Objects 和 World Conditions 补充 script entry points。
- MaterialEditingLibrary 将未命名 RGB 输出命名为 "RGB"。
- UAF 新增 FWeightValueBundle，作为按值权重束的类型化 overlay。
- Mover Chaos kinematic executors 标记为 Experimental，以避免多种问题。

## ⚠️ 废弃预告
- ToolsetRegistry 的 EnableCookedRuntimeSupport 已废弃，cooked-runtime toolset 支持改为从 AIRuntimeCallable tools 自动推断。

## 📚 周报来源
- 2026-11-02
- 2026-11-09
- 2026-11-16
- 2026-11-23
- 2026-11-30
