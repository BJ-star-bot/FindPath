# FindPath 技术总结

## 功能概览
- 该示例围绕 A\* 寻路展开，通过 `GridManager` 在场景中建立规则网格，利用 `PathFinder` 计算最短路径，并由 `UnitMover` 驱动物体沿路径平滑移动。
- 通过 `Detect` 组件绘制实时视野网格并判断目标是否在可见范围内，`TraceAI` 则结合视野结果控制单位追踪或放弃目标。
- 额外的 `PlayerMove`、`CameraControl` 与 `BlockMover` 用于输入测试、自由视角以及动态障碍，方便验证寻路和视野的鲁棒性。

## 核心脚本
- `GridManager`：根据世界尺寸和节点半径生成二维节点数组，并实时刷新节点可行走状态。提供从世界坐标映射到节点、查询可走邻居以及在编辑器中可视化网格的能力。
- `Node`：A\* 节点数据结构，保存行走状态、位置信息及 g/h/f 成本和父节点。
- `PathFinder`：实现 A\* 搜索。会在寻路过程中刷新节点/邻居以适配动态障碍，并通过 Gizmos/Handles 绘制最近一次路径。
- `UnitMover`：负责把寻路结果转为移动。支持鼠标指定目的地（调试模式）、阻挡时自动重新寻路、沿路径逐段插值、在终点使用精确点击点避免停在网格中心。
- `Detect`：使用多条射线和 `MeshFilter/MeshRenderer` 对象绘制扇形视野网格，同时提供 `CheckVisible` 方法判断目标是否入视并缓存最近可见目标。
- `TraceAI`：周期性调用 `UnitMover` 去追逐可见目标，并包含遗忘计时器，确保目标离开视野后缓慢放弃。
- 其他辅助脚本：`PlayerMove` 用 `CharacterController` 实现基础 WASD 操作，`CameraControl` 在按下 Tab 后允许右键绕视、中键平移与滚轮缩放，`BlockMover` 则让场景中的障碍在两点之间往返，以测试动态阻挡。

## 使用要点
- 将 `GridManager` 与 `PathFinder` 置于同一对象并配置网格大小、节点半径与障碍层；再把 `PathFinder` 引用拖入 `UnitMover.pathFinder`。
- 为可移动单位添加 `UnitMover` 与 `TraceAI`，其视野子对象上挂 `Detect` 并设置 `targetMask/obstacleMask`，`TraceAI.target` 指向需要追逐的 `Transform`。
- 若需调试手动寻路，可勾选 `UnitMover.mouseDebug` 并确保 `groundLayer` 覆盖地面。使用 `CameraControl` 切换自由视角（TAB）观察网格和路径，可借助 `BlockMover` 或手动移动带有障碍层的物体，验证动态刷新效果。
