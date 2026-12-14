---
title: '2026-12-14 引擎周报'
date: '2026-12-14'
---

# 2026-12-14 引擎周报

## ✨ 新功能

- **PVE 植物系统更新**：Grower 现在对分叉方向应用 Codominant Random Angle，支持 per-generation apical phototropism bias；导出时为 botanical generation 1 创建 physics bodies。
- **UAF Layering**：Montage、Override Asset Slot 和 Nested Input layers 现在可以添加 modifiers。
- **镜头畸变**：从 UE6/Main 移植 Brown-Conrady distortion offset 支持，包括 OpenLensIO DeltaC 支持，并附带 Live Link Sequencer 播放修复。

## 🚀 重大变更

- **引擎版本提升至 5.10.0**。

## ⚡ 性能优化

- **TraceLog**：时间戳改用 FPlatformTime::Cycles64，提高计时精度和效率。
- **LumenRadianceCache**：移除 probe supersampling（trace tile level 2），探针现在仅以半分辨率或全分辨率追踪。由于 probe update budget 一直紧张，该超采样实际上总是被禁用，移除后简化了追踪路径。
- **Lumen World Cache**：为已分配的 hash table 条目以更紧凑的方式存储数据（state、lighting 等），减少内存占用。

## 🐛 Bug 修复

- **Lumen 相关修复**：
  - RadianceCache：改进 probe filtering，减少伪影并修正室内过亮问题，使光照更接近参考。
  - RadianceCache：修复 out of bounds 读写。
  - RadianceCache：修复相机切换后 last frame probe reprojection 的问题。
  - Screen Probe Gather：ScreenProbeCompositeTracesWithScatterCS 现在按样本权重和归一化每个 gather texel 的光照，避免因 DITHER_TRACE_DIRECTIONS 和八面体贴图边界包裹导致权重和不为一，修复纯色 skylight 下 Lumen 比非 Lumen 更亮的问题。

- **Interchange 导入器稳定性**：从 //F/Main 挑选关键 USD 和 Interchange 崩溃修复；修复 OBJ 翻译器崩溃。

- **动画与变形修复**：
  - 修复当 anim sequence 在无骨骼的 skeleton 上压缩时的编辑器断言 `check(InBoneContainer && InBoneContainer->IsValid())`。
  - 修复当 anim sequence 的 additive settings 在压缩进行中改变时的 ACL 断言 `check(!bIsAdditive || bIsAdditiveBakedIntoRaw)`。
  - 修复在 MH Performance 中使用 Body Processing 作为 Visualization Object 时 MetaHuman 身体和关节的变形问题。
  - UAF：Layer stack rows 现在绑定到图层自身的 blend settings 而不是嵌套内容中的同名属性；记录两个 UAF 系统之间的每个 tick dependency 到两个系统上，释放任一系统时移除该依赖。

- **SSAM 修复**：修复材质纹理从未注册到 SSAM 的问题（导致无纹理流送数据和过时的编辑器采样缓存），在 primitive instance 更新时更新 SSAM bounds；Nanite geometry collections 使用 component fallback 收集 streamable assets；修复 PVS V623 警告。

- **编辑器 UI 修复**：
  - UMG：Widget Blueprint 变量在 Details 面板不再显示两个 "Field Notify" 行。
  - 修复重命名变量/函数后点击其他地方不提交新名称的问题。
  - 确保所有 variable outliner items 都有 tooltips。
  - Property Editor：将容器内 FText 编辑传播到 archetype 实例。
  - nDisplay：修复 Seamless Bloom ViewPoint 菜单重复列出默认 ViewPoint。

- **渲染修复**：
  - DiaphragmDOF：将 FlattenCoc Gather4 UV 钳制从 Max - 1.5 改为 Max - 1.0，修复相关伪影。
  - 修复提高阴影质量后阴影丢失的问题。
  - 拒绝渲染线程纹理外的 pixel readback 矩形。

- **其他系统修复**：
  - ModelingComponents：修复 FSkinnedComponentWrapper 在 section 隐藏时的崩溃和缺失 skin weights。
  - 将 `r.Material.Translator.DefaultProfile` 和 `r.Material.Translator.EnableNew` 设为 `ECVF_ReadOnly`，防止运行时切换导致崩溃（新 material translator 在 5.9 中仍为实验性）。
  - Chaos：为 geometry collection 和 cluster union 写入 `PendingSpatialOperations_External` 时获取 external data lock，修复线程安全问题。
  - 修复 weightmap layer allocations 泄漏到左/上/左上相邻组件的问题。
  - PVE Grafter：修复 tip grafts 的 generation、hierarchy number 和父级问题。
