---
title: '2026-11-30 引擎周报'
date: '2026-11-30'
---

# 2026-11-30 引擎周报

## ✨ 新功能

- **Unreal Canvas**：Bridge 将编辑器语言传递给服务器，并显示本地化的依赖安装清单；Unreal Canvas 服务器更新至 v1.1.0。
- **Gaussian Splat**：支持使用 tiled rendering 渲染重叠数据集。
- **nDisplay**：新增固定帧率 TimeStep，该模式按固定帧率步进、不检测任何对象且从不等待；为 tiled 和 overscanned inner frustums 引入基于镜头参考帧的 DoF 限制（`r.DOF.Kernel.LimitsInLensFrame`），并在 Switchboard 启动的 nDisplay 节点上默认启用。
- **Shader Compilation**：更新 DXC 至 v1.10.2605.37（Windows、Mac、Linux）。
- **Switchboard**：引擎 Python 升级后自动重建 Python 环境，并在每个设备上运行各自的引擎 Python。
- **Workspace Outliner**：允许在独立编辑器中打开不属于当前工作区的资产。

## 🚀 重大变更

- **Deformer Graph**：脚本化默认值和组件绑定编辑现在通过 action stack 路由，支持撤销/重做。
- **UAF**：Parameter 变量在 UAF 内变为只读，禁止外部修改。

## ⚡ 性能优化

- **RigLogicUAF**：`FUAFRigLogicAnimOp::EvaluateValues` 直接将 RigLogic joint 输出写入 VQVd bone storage，并 force-inline float curve accessors，输出结果位相同但执行更快。
- **UAF**：多个链接到达同一 trait stack 时只添加一次；切换变量绑定时只编译一次 UAF asset。
- **Material Shader Maps**：只存储实际被 map 保留的 shader 的 bytecode，避免重复代码遗留未使用 bytecode 占用内存并触发 `SortShaderData` 断言。
- **PoseSearch**：当搜索在游戏线程外运行时，将 motion matching debug draw 延迟到游戏线程执行。

## 🐛 Bug 修复

- **Live Link Hub**：在独立 Live Link Hub 中暂存 PythonScriptPlugin 脚本（UE-418352）。
- **UAF**：加固变量引用 picker 的 AllowedType 过滤；skeleton 缺失时跳过 mirroring 和 pose history collection 而不是崩溃；停止重试包含 skeletonless sequences 的数据库；项目设置变化时重建 UAF Browser；变量 Category 重置为默认值时刷新 Variables 面板；Pose History Anim Param 报告 bound variable 及其 owner。
- **RigVM**：修复 trait pin 类型变化时 OrphanPins 崩溃；在取消动作撤销期间保持 host recompile bracket。
- **Slate**：将 `AllowContentToShrink` 从 `SScrollBox` 转发到内部 `SScrollPanel`。
- **ColorCorrectRegion**：将 LightCardExtender unbind 从析构函数移至 `BeginDestroy`。
- **Workspace Editor**：资产重命名后保持文档导出有效。
- **动画层接口**：组名称以 culture invariant 字符串存储，修复本地化编辑器中不同组混入同一分类的问题；曲线选择器现在会过滤掉当前动画资产所用骨骼以外的曲线。
- **Skeletal Merging**：`MergeSkeletons` 跳过空 skeleton。
- **Wasm Crash Reports**：Standard 掩码所有 context 字段；发送对话框显示完整上传 URL。
- **Mover**：修复注销活动 modifier logic 后的崩溃，以及某些条件下不受控的蹲伏振荡。
- **Groom**：只对已构建的 cluster LOD 执行 decimate，并将 strands culling LOD 钳制到这些 LOD；在属性编辑前完成进行中的 binding build，避免 stale -1 target min LOD 崩溃；在 buffers lock 下重新验证 groom cache 帧，跳过 binding 没有 root data 的 mesh LOD。
- **资产注册表**：忽略被标记为 unreachable（undo/redo 交互产生）的 editor-data，避免处理崩溃。
- **MetaHuman Character**：修复编辑器退出时工具仍活动导致的崩溃；修复角色材质已设置但预览未加载导致的崩溃。
- **Switchboard**：Settings dialog 打开时足够宽，能够容纳最宽的设置项。
- **AnimGenOffline**：修复 control rig posing 问题。

## 🔧 API 变更

- **UAF**：新增 `FWeightValueBundle`，作为按值权重束的类型化 overlay。
- **Mover**：Chaos kinematic executors 标记为 `Experimental`，以避免多种问题。