# moons2 — S2 Geometry 子集（项目准备卡）

纯 MoonBit 的 Google S2 球面几何算法子集库。定位：地理空间算法方向，
与协议库风格完全错开（纯函数、无报文、无状态机），防审核"同一模子"观感。

## 状态

- [ ] 深度查重（README 级；2026-12-06 初查仅无关 pivot_wasm）
- [ ] 申报书（按下方"申报三要素"起草，报 12 月月度赛）
- [ ] 项目骨架（moon new）
- [ ] P0 实现
- [ ] 验收与提交

## 目标标准版本声明（申报三要素之一）

- 对标规范：**Google S2 Geometry 官方规范文档**（S2 Cell ID 层级、Hilbert
  曲线编码、区域覆盖算法的定义文档）。
- 参考基线（必须与规范区分开）：`google/s2geometry` 官方参考实现，固定
  commit 写进 THIRD_PARTY.md；测试向量取自其单元测试数据。
- 声明红线：S2 不是 RFC/ISO 标准而是 Google 发布的公开规范 + 参考实现，
  申报书如实写"对标 Google S2 官方规范与参考实现，不声称 Google 认证"；
  参考实现版本号/commit 与规范本身分两句写，不混用（canboat 教训）。

## P0 范围（符合性终点 = "P0 子集内完整工程符合性"）

1. S2 CellID：LatLng ↔ CellID 编解码、face/i/j → Hilbert 曲线位置、
   层级（level）分解、parent/child/children 遍历、范围（range min/max）。
2. Cell 邻接与边界：edge neighbors、all neighbors（level 0~30 全覆盖）。
3. 球面度量子集：两点角距（angle/distance）、点在矩形/环内判定
  （S2LatLngRect contains、S2Loop contains 的简单情形）。
4. RegionCoverer 简化版：给定矩形区域与 max_cells/candidate 参数，
   输出覆盖 cell 集合（与参考实现对拍）。
5. 确定性：全部计算纯函数化，无墙钟、无 I/O，输入注入。

范围外（透传/不声明）：完整多边形布尔运算（union/intersection）、
S2RegionTermIndexer、点在任意多边形内的完整 edge-crossing 优化、
S2Held/voronoi 等高级模块、投影与平面几何。

## 代表性案例方向（申报三要素之三）

1. LatLng → CellID 案例：北京/上海坐标 → token 与层级分解
   （输入十进制坐标 → 输出 64 位 CellID hex 与 face/i/j/level）。
2. 区域覆盖案例：给定矩形（如渤海海域）与 max_cells=8 → 覆盖 cell 列表，
   与参考实现输出对拍。
3. 距离案例：两坐标球面距离（米）与参考实现误差 < 参考实现的浮点容差。
每个案例附固定输入、期望输出、复现命令。

## 测试向量来源

- `google/s2geometry` 仓库单元测试中的 cell_id / region coverer 数据
  （固定 commit 抽取）。
- 六类测试沿用 moonn2k 约定：normal、bounds（level 0/30 边界）、NA、
  truncation（token 截断）、round-trip（编码↔解码）、reference（对拍）。

## 与已有生态的边界

- GitHub 上已有 `pivot_wasm`（2026-05，"s2透视图汇总计算"，非 S2 几何库），
  申报书 Related work 一节主动区分：pivot_wasm 是透视汇总计算，不是 S2
  CellID/覆盖算法。
- mooncakes 初查无 S2 几何包。

## 时间线

- 12-06 ~ 12-08：深度查重 + 申报书 + 报名提交
- 12-09 ~ 12-16：P0 实现（数学量最大，预计 3000~4000 行，与 moonconf 交错进行）
- 12-17 ~ 12-22：对拍测试 + 文档 + 发布
- 留缓冲给验收材料