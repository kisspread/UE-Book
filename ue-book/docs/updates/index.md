---
title: '2026-12-21 引擎周报'
date: '2026-12-21'
---

# 2026-12-21 引擎周报

## ✨ 新功能

- UAF 新增 Cross Inertial Blend Transition，支持在状态间进行交叉惯性混合过渡。
- UAF 引入 Locomotion Warping，同时将 Steering 重命名为 Rotation Warping（详见 API 变更与废弃预告）。
- SettingsEditor 脚本新增保存设置对象的能力，并能在保存失败时获取失败信息。
- Engine 脚本可按键前缀列出控制台变量，返回变量值、类型、只读、cheat 及 set-by 信息。
- Variables Outliner 为类别添加图标，提升可读性。
- Curve picker 新增标志，可显示来自兼容骨架的曲线；同时修复了创建时当前骨架为 null 时元数据曲线不显示的问题，适用于模板 AnimBlueprint。
- nDisplay PATT 补充配置资产编写的脚本函数，并新增基于路径的属性设置器用于 nDisplay 资产和已放置舞台。
- iOS 的 iPhone Duo 支持动态启用/禁用横竖屏，并修复多种旋转问题，包括强制当前视图到允许方向。
- Wasm 平台支持在无 Worker 的主机上运行：单线程链接、主线程 tick 循环以及 mini game 打包。
- EOSSDK 更新至 v1.20.1.3（仅二进制）。

## 🚀 重大变更

- VerbFramework 核心插件移动至 `Engine/Plugins/Experimental/VerbFramework`，需要更新项目引用路径。
- Unreal Canvas 插件不再包含在游戏 target 中，仅 GaussianSplat 在运行时需要；这会影响打包内容和插件依赖。

## ⚡ 性能优化

- Lumen Ray Tracing 针对特定平台优化追踪。
- EquiAreaSphericalMapping 优化。
- ControlRig、IK Rig 与 RigVM 移除运行时路径上的 `LoadSynchronous` 调用，包括 ShapeLibraries、AControlRigControlActor，并将 UTransformableControlHandle 的委托绑定延迟执行，减少运行时阻塞。
- nDisplay 冻结的 viewport 不再每帧重新分配 ViewState。
- Lumen Radiance Cache 进行调整并移除从未使用的 adaptive probe refinement 路径。
- UAF Locomotion Warping 范围循环中 `FAttributeSetIndex` 改为按 const 引用绑定，避免额外拷贝。

## 🐛 Bug 修复

- **动画与 UAF**
  - 修复骨骼容器重映射到 FLODPose 索引时的非法 ensure，避免低细节 LOD 骨骼不是高细节 LOD 子集时触发。
  - 保留旧 AnimBlueprint 编译加载时状态过渡的 blend profile。
  - 将 UAF AnimNode 中其他命名集的姿势快照视为缺失，避免误用。
  - 修复动画序列压缩相关：撤销/重做改变压缩键设置后重新压缩；压缩请求使用记录的 additive 设置而非当前设置。
  - 修复 legacy anim data model GUID 未包含骨骼名导致的缓存冲突。
  - 修复 UAF Set Binding 编辑器撤销骨骼更改时的崩溃。
  - IK Rig anim graph node 修复 stale goals、预览更新和孤儿引脚。
  - Control Rig 修复打开 5.8 保存的模块化 rig 时的 RF_NeedLoad ensure；修复在高 DPI 缩放下 Modular Rig socket 标签和点击区域绘制。
  - 修复 Deformer Graph 在网格切回 LOD 后的一帧运动模糊尖峰。
  - SkinWeightsPaintTool 修复隔离选择时保留完整网格 polygroup 角落，以及镜像权重时对称中心线顶点并避免跳过镜像平面附近顶点。
  - 修复 Persona 资产族工具栏重复快捷键和 Live Coding 重载后的崩溃；修复 UAF 类别重命名嵌套重映射与冲突拒绝。
  - 修复 AnimBlueprintToolset 与 BlueprintToolsets 的 Graph DSL 读写问题。

- **渲染**
  - 修复 Lumen Irradiance Gather 空间探针过滤导致的闪烁。
  - 修复 nDisplay PATT 导入 .ndisplay 时重复添加内置组件、打开事务内加载配置崩溃，以及编辑器启动时 State 未初始化日志。

- **音频**
  - Submix modulation 不再在渲染线程通过设备管理器查找音频设备，避免音频设备初始化失败时死锁。
  - 修复波形变换在 SoundWave 计算 DDC key 前未加载的问题。

- **核心与平台**
  - UWorld::EndPlay 现在即使世界从未开始播放也会路由 Actor 的 EndPlay，确保已初始化组件立即反初始化。
  - Blueprint VM 在属性通过隐式 float/double 转换读取或传递给引用参数时遵循原生 UPROPERTY Getter/Setter，并正确处理弱对象指针与强引用参数间的临时转换。
  - 修复 PythonScriptPlugin 在包加载和重建带有 Python 父类的蓝图时编辑器崩溃。
  - 修复 Content Browser 切换 Show Redirectors 时资产列表不刷新。
  - 锚定 iPad Mini 6 与 Mini 7 型号映射，避免误匹配 iPad Air 双位数次版本标识符。
  - 修复 Linux Wayland 下拖放位置使用过期光标位置、以及最小化窗口弹出窗口的问题。
  - InputToolset 在 Enhanced Input 缺少 `ApplyForcedInputAtConsumeTime` 变量时保持零时长动作两个 tick。
  - 修复 UE 5.9 中带查询或片段的链接回退到资产的问题。
  - UEMHC 在请求 MetaHuman 面部 rig 前先对自定义网格执行 Finalize。
  - 修复 Android `-Wrange-loop-construct` 编译错误。
  - 修复 ModuleManager 在模块加载竞争时的不必要警告。
  - 修复 MassAIBehavior 逃生车道查找失败时的日志刷屏，降级为 Log。
  - 在启动 PIE 时批量报告 World Partition 流送生成错误到 Map Check。

## 🔧 API 变更

- UAF API 重命名：Steering 更名为 Rotation Warping，新增 Locomotion Warping；这是破坏性更改，旧名称不再可用。
- SettingsEditor 脚本新增保存设置 API，可返回保存失败信息。
- Engine 脚本新增按前缀列出控制台变量的 API。
- nDisplay PATT 新增配置资产编写的脚本函数与基于路径的属性设置器。
- UAF 的 Dead Blend 与 Inertial Blend 过渡 Duration 参数现在支持绑定。

## ⚠️ 废弃预告

- UAF 中 Strafe Warping 已标记为废弃，请迁移到 Locomotion Warping 或 Rotation Warping。