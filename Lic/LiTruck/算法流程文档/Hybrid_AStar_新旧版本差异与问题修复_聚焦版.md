# Hybrid A* 算法新旧版本差异与问题修复

> **范围**：只记录旧版与最新版 Hybrid A* 实现中发生变化的部分，按“旧版问题—原因—新版处理—注意事项”说明。不重复基础概念，不展开 ROS 通信、线程调度和电子围栏等外围内容。

## 1. `Next_node_generator()`：运动积分与步长

### 1.1 旧版问题：欧拉式位置更新

旧版核心形式：

```cpp
next_x = last_x + traveled_distance * std::cos(last_phi);
next_y = last_y + traveled_distance * std::sin(last_phi);
next_phi = NormalizeAngle(last_phi + traveled_distance * next_kappa);
```

位置使用小步起点的 `last_phi` 计算，随后才更新航向角。这相当于假设车辆在当前小步内始终沿起点航向直线运动。

**原因**：车辆转弯时航向角持续变化，起点航向角不能代表整个积分小步的方向。转弯越急、积分步长越大，位置近似误差通常越明显。

### 1.2 新版处理：中点积分

```cpp
const double delta_phi = ds * next_kappa;
const double mid_phi = NormalizeAngle(last_phi + 0.5 * delta_phi);

const double next_x = last_x + ds * std::cos(mid_phi);
const double next_y = last_y + ds * std::sin(mid_phi);
const double next_phi = NormalizeAngle(last_phi + delta_phi);
```

- `ds`：当前积分小步的有符号行驶距离；
- `next_kappa`：当前运动段曲率；
- `delta_phi`：本小步航向角变化量；
- `mid_phi`：本小步的中间航向角。

**解决的问题**：用中间航向角计算位置，近似考虑小步内的转向变化，比直接用起点航向角的欧拉更新更接近圆弧运动。

### 1.3 `step_size_`、`move_steps`、`ds` 的区别

|变量|含义|
|---|---|
|`step_size_`|一次运动扩展计划行驶的总距离（以规划器中的实际定义为准）|
|`move_steps`|一次扩展拆分成多少个积分小步|
|`ds`|每个积分小步的有符号距离|

新版分段思路：

```cpp
const double traveled_distance =
    direction ? step_size_ : -step_size_;

const double arc = std::sqrt(2.0) * xy_grid_resolution_;

const size_t move_steps = std::max<size_t>(
    1,
    static_cast<size_t>(
        std::ceil(std::abs(traveled_distance) / arc)));

const double ds =
    traveled_distance / static_cast<double>(move_steps);
```

旧版若使用 `static_cast<size_t>(arc / step_size_)`，会向下取整。分段数可能不足；当比值小于 1 时还可能得到 0，再依赖 `max(1, ...)` 兜底。新版使用 `ceil(abs(traveled_distance) / arc)`，使每个小步满足 `|ds| <= arc`，并保证至少积分一次。

注意：`arc` 是积分小步的距离上限，不是一次扩展必须走完的距离。一次扩展总距离由 `traveled_distance` 决定。

### 1.4 正向与倒车

```cpp
traveled_distance = step_size_;   // 正向
traveled_distance = -step_size_;  // 倒车
```

`ds` 保留正负号，因此 `delta_phi = ds * kappa` 会随行驶方向改变。倒车不是简单把车头航向角加减 180°；车头朝向与车辆沿地面的运动方向是不同概念。

---

## 2. `Plan()`：OPEN 中相同状态的更优路径更新

### 2.1 旧版问题：相同索引只保留第一次到达的节点

```cpp
if (open_set_.find(next_node->GetIndex()) == open_set_.end()) {
    CalculateNodeCost(current_node, next_node);
    open_set_.emplace(next_node->GetIndex(), next_node);
    open_pq_.push({next_node->GetIndex(), next_node->GetCost()});
}
```

当相同 `GetIndex()` 已经存在于 OPEN 时，整个条件不执行，候选节点被忽略。

例如：

|到达状态 C 的路径|代价|旧版处理|
|---|---:|---|
|A → C|100|插入|
|B → C|80|忽略|
|D → C|60|忽略|

**原因**：旧版只判断状态是否存在，不比较新旧路径代价。第一次到达的路径不一定最优，后续更低代价路径因此丢失。

这里的“相同节点”指 `GetIndex()` 相同的离散状态，不是两个 C++ 对象必须是同一个对象。

### 2.2 新版处理：不存在则插入，存在则比较

```cpp
auto open_iter = open_set_.find(next_node->GetIndex());

if (open_iter == open_set_.end()) {
    // 不存在：计算代价并插入
} else {
    if (next_node->GetTrajCost() + 1e-6 <
        open_iter->second->GetTrajCost()) {
        // 新路径更优：替换 OPEN 中保存的节点
    }
}
```

|情况|新版处理|
|---|---|
|OPEN 中没有该索引|插入候选节点|
|已有状态，新路径代价更高或近似相等|保留原节点|
|已有状态，新路径代价更低|替换节点并重新入队|

**解决的问题**：同一离散状态可以保留当前已发现的较优到达路径，避免先到先占位。

### 2.3 `GetTrajCost()` 与 `GetCost()` 不同

- `GetTrajCost()`：比较到达同一 OPEN 状态的路径代价，决定是否替换。
- `GetCost()`：用于优先队列排序，决定哪个条目先扩展；是否对应 `g+h` 要以项目实现为准。

### 2.4 CLOSED 仍未重新打开

```cpp
if (close_set_.find(next_node->GetIndex()) != close_set_.end()) {
    continue;
}
```

当前修改只允许更新仍在 OPEN 中的状态。已经进入 CLOSED 的状态仍被跳过，并没有实现 CLOSED 重开。是否需要重开，取决于启发式函数的一致性、边代价性质和算法设计，不能把 OPEN 更新等同于完整的重开机制。

---

## 3. 优先队列：版本号识别过期条目

### 3.1 问题原因

状态 C 的代价从 100 改进到 80 时，`open_set_` 可以替换为新节点，但标准 `std::priority_queue` 不方便删除或原地修改任意旧条目。旧的 `(C, 100)` 仍可能留在队列中。

### 3.2 新版处理：惰性删除与版本号

```cpp
const uint64_t next_version =
    ++open_version_[next_node->GetIndex()];

QueueEntry entry;
entry.id = next_node->GetIndex();
entry.cost = next_node->GetCost();
entry.version = next_version;

open_pq_.push(entry);
```

同一状态 C 可能留下：

|队列条目|含义|
|---|---|
|`(C, 100, 1)`|旧版本|
|`(C, 80, 2)`|旧版本|
|`(C, 60, 3)`|当前版本|

出队时：

```cpp
auto version_iter = open_version_.find(entry.id);

if (version_iter == open_version_.end() ||
    entry.version != version_iter->second) {
    continue;
}
```

版本不匹配就跳过。队列中的旧条目不必立即删除，等它出队时再丢弃，这就是惰性删除。

**解决的问题**：避免更新节点后，旧队列条目仍被当成最新状态处理。

版本号不解决 CLOSED 重开、代价计算错误或节点索引设计问题。

---

## 4. `Node3d`：索引由位置/航向扩展为五维状态

### 4.1 旧版问题

如果索引只区分位置和航向，那么位置、航向相同但前进/倒车状态或转向状态不同的候选节点，可能被 OPEN/CLOSED 合并。

**原因**：车辆的后续可行运动和代价不仅与位置、航向有关，也可能受当前运动方向和转向状态影响。

### 4.2 新版处理

当前索引由五部分组成：

```text
x_grid_y_grid_phi_grid_direction_grid_steer_grid
```

|分量|含义|
|---|---|
|`x_grid`|X 位置栅格|
|`y_grid`|Y 位置栅格|
|`phi_grid`|航向角栅格|
|`direction_grid`|前进/倒车状态|
|`steer_grid`|转向角离散档位|

方向离散化：

```cpp
const int direction_grid = direction_ ? 1 : 0;
```

转向离散化：

```cpp
int Node3d::SteeringToGrid(double steering) {
    const double steer_resolution = M_PI / 12.0;
    return static_cast<int>(
        std::lround(steering / steer_resolution));
}
```

`M_PI / 12.0` 是 15°，转向角按 15° 量化。它是算法内部的转向档位，不是变速箱挡位，也不是精确角度比较。

### 4.3 修改收益与代价

收益：相同位置、航向下，前进与倒车状态可以区分；不同转向档位也可以区分。

代价：离散状态数量可能增加，OPEN/CLOSED 规模、搜索时间和内存开销可能随之增加。

### 4.4 必须注意的索引一致性

`SetDirec()`、`SetSteer()` 会调用 `UpdateIndex()`。因此必须在节点进入 OPEN/CLOSED 前完成方向和转向设置。若插入后再修改，容器中的 key 可能与对象当前 `GetIndex()` 不一致。

另外，调用 `UpdateIndex()` 前必须保证 `direction_` 和 `steering_` 已初始化。需要检查 `node3d.h` 是否提供了明确的成员默认值。若构造函数调用 `UpdateIndex()` 时读取未初始化成员，索引就不可靠。

---

## 5. RS 解析路径：从终点状态到完整采样轨迹

### 5.1 旧版问题

旧版 `LoadRSPinCS()` 从 RS 结果中取 `x/y/phi/kappa` 终点数据，创建单点 `Node3d`，设置父节点并加入 CLOSE。

仅从这种构造方式看，RS 中间采样点没有明确保存在该节点中。

**原因**：最终 `GetResult()` 沿父节点链拼接节点保存的局部轨迹。如果 RS 节点只保存终点，普通搜索节点到目标之间的 RS 曲线采样轨迹就可能无法完整恢复。

### 5.2 新版处理

新版将 RS 生成的完整数组传入轨迹构造函数：

```cpp
Node3d(
    reeds_shepp_to_end->xs,
    reeds_shepp_to_end->ys,
    reeds_shepp_to_end->phis,
    reeds_shepp_to_end->kappas,
    XYbounds_,
    planner_open_space_config_);
```

再设置父节点、最终运动方向和转向状态，最后插入 CLOSE：

```cpp
end_node->SetPre(current_node);
end_node->SetDirec(final_direction);
end_node->SetSteer(final_steering);
close_set_.emplace(end_node->GetIndex(), end_node);
```

最终方向应根据 RS 轨迹最后一个非零长度运动段的方向确定；没有可判定的非零段时，才按实现约定回退到父节点方向。最终转向根据末端曲率和轴距计算，公式应与车辆模型一致。

**解决的问题**：RS 节点保留整段解析轨迹，供 `GetResult()` 回溯拼接，而不只是保留终点。

注意：四组数组必须非空且长度一致；方向和转向应在插入集合前设置；一个 RS `Node3d` 保存整组采样点，不代表每个采样点都成为独立搜索节点。

---

## 6. `GetResult()`：局部轨迹回溯与拼接

### 6.1 旧版风险

如果节点只保存终点状态，沿父节点链只能恢复节点终点序列，无法恢复每次扩展的完整局部轨迹。RS 连接段也会有同样问题。

### 6.2 新版处理

新版沿 `pre_node` 回溯，每个节点读取 `xs/ys/phis/kappas`，调整局部轨迹点序，删除相邻段重复连接点，再拼接到最终轨迹。

典型操作：

```cpp
std::reverse(x.begin(), x.end());
std::reverse(y.begin(), y.end());
std::reverse(phi.begin(), phi.end());
std::reverse(kappa.begin(), kappa.end());

x.pop_back();
y.pop_back();
phi.pop_back();
kappa.pop_back();
```

**为什么反转**：父节点链遍历方向是终点到起点，而输出路径需要按起点到终点排列。

**为什么删除连接点**：相邻局部轨迹段可能共享父子连接位置，删除重复点可避免拼接后出现重复采样点。

**必须核对的前提**：`pop_back()` 是否正确，取决于局部轨迹数组是否包含父节点起点、数组原始顺序以及 RS 数组约定。必须结合 `Next_node_generator()` 和 Node3d 构造函数确认，不能机械地删除点。

`reverse()` 只改变轨迹数组顺序，不代表车辆从倒车变成前进。运动方向应由独立 direction 信息或 RS 段方向表达。

---

## 7. `PathPartition()`：换挡边界的点归属变化

### 7.1 新旧差异

两版都根据相邻点位移方向与车辆航向的关系推断前进/倒车，并在方向变化处切分路径。

关键差异：

- 旧版处理线段 `P[i] → P[i+1]`，用 `phi[i]` 判断，并把判断结果归属到线段起点 `P[i]`。
- 新版处理线段 `P[i-1] → P[i]`，用 `phi[i-1]` 判断，但把判断结果归属到线段终点 `P[i]`。

### 7.2 为什么边界可能偏移一个采样点？

假设：

```text
P0 ----前进---- P1 ----倒车---- P2 ----倒车---- P3
```

方向变化发生在 P1 附近。旧版在以 P1 为起点的倒车线段上应用方向变化；新版处理完 `P1 → P2` 后才把倒车判断归属到 P2，因此切分边界可能向后移动一个采样点。

这会改变换挡点落在哪个路径段中。

### 7.3 新版仍需确认的地方

如果方向变化点先加入旧段，再加入新段，那么该点会在两个分段中共享。它可能是为了让两段在换挡位置连续，也可能与下游接口要求不符。是否保留必须按下游控制器对路径段连接点的约定决定。

几何推断方向还可能受到零长度点、短距离、稀疏采样和角度阈值影响。如果生成阶段已有可靠 direction 信息，优先使用显式方向标记通常更稳定。

---

## 8. `TrajCost()`：距离代价按扩展总距离计入

### 8.1 容易出现的问题

一次节点扩展会被拆成多个积分小步。如果把每个 `ds` 都当作一次完整扩展距离，或重复累计总距离，就会造成距离代价重复计算。

### 8.2 当前代价结构

```cpp
double piecewise_cost = 0.0;
const double traveled_distance = std::abs(step_size_);

if (next_node->GetDirec()) {
    piecewise_cost += traveled_distance * traj_forward_penalty_;
} else {
    piecewise_cost += traveled_distance * traj_back_penalty_;
}

if (current_node->GetDirec() != next_node->GetDirec()) {
    piecewise_cost += traj_gear_switch_penalty_;
}

piecewise_cost +=
    traj_steer_penalty_ * std::abs(next_node->GetSteer());

piecewise_cost +=
    traj_steer_change_penalty_ *
    std::abs(next_node->GetSteer() - current_node->GetSteer());
```

|代价项|作用|
|---|---|
|正向距离代价|对正向行驶距离计价|
|倒车距离代价|对倒车行驶距离计价|
|换挡代价|前后节点方向改变时增加惩罚|
|转向幅值代价|惩罚较大的转向角|
|转向变化代价|惩罚相邻扩展间较大的转向变化|

距离代价应对应一次候选节点扩展的总行驶距离，而不是把每个积分采样点当成一次完整扩展。若实际扩展总长度不恒等于配置 `step_size_`，应使用实际总距离。

注意：`Node3d` 内若也有名为 `step_size_` 的成员，可能保存的是采样点数量，不能与规划器中的米制步长混淆。

---

## 9. 修改之间的依赖关系

```text
Next_node_generator()
  ├─ 生成运动方向、转向和局部轨迹
  ├─ 逐小步进行中点积分
  └─ 创建保存局部轨迹的 Node3d
          |
          v
Node3d
  ├─ 保存终点状态和轨迹
  ├─ 保存 direction / steering
  └─ 生成五维离散索引
          |
          v
Plan()
  ├─ 查询 OPEN / CLOSED
  ├─ OPEN 中允许更优路径替换
  └─ 版本号跳过旧队列条目
          |
          v
LoadRSPinCS()
  └─ 保存完整 RS 采样轨迹
          |
          v
GetResult()
  └─ 回溯拼接普通扩展轨迹与 RS 轨迹
          |
          v
PathPartition()
  └─ 按运动方向切分最终轨迹
```

需要同时满足的约束：

1. `Node3d` 的方向、转向必须在进入 OPEN/CLOSED 前设置好。
2. OPEN 节点更新后，优先队列必须识别旧条目。
3. 普通扩展和 RS 节点必须遵循一致的局部轨迹数组约定。
4. `GetResult()` 输出的点序必须符合 `PathPartition()` 的输入约定。
5. 距离代价按扩展总距离计入，不能混淆积分小步和扩展长度。

---

## 10. 修改后重点验证项

|验证项|要确认的问题|
|---|---|
|中点积分|`delta_phi`、`mid_phi`、`ds` 的正负号是否一致；直行时是否退化为直线|
|积分分段|`move_steps >= 1`；每个 `|ds|` 是否不超过设定上限|
|OPEN 更新|更低代价是否替换；相等或更高代价是否保留原节点|
|版本号|旧版本队列条目是否跳过；当前版本是否正常扩展|
|CLOSED|是否有意不重新打开|
|Node3d 初始化|`direction_`、`steering_` 在 `UpdateIndex()` 前是否已初始化|
|索引稳定性|插入 OPEN/CLOSED 后是否还会改变方向或转向|
|RS 轨迹|四组轨迹数组是否非空、等长、完整|
|GetResult|拼接后轨迹是否连续，起点终点是否保留|
|PathPartition|换挡边界位置和共享连接点是否符合下游要求|
|TrajCost|距离项是否按本次扩展总距离计入一次|

---

## 11. 结论：最新版相对旧版的核心修改

1. **运动积分**：由起点航向角位置更新改为中点积分；分段数计算由向下取整改为向上取整，限制积分小步长度。
2. **OPEN 更新**：由相同索引只保留第一次到达，改为允许更低代价路径替换 OPEN 中已有节点。
3. **优先队列**：增加版本号，识别并跳过节点更新后遗留的旧条目。
4. **状态索引**：由位置、航向扩展为同时区分方向和转向档位，减少不同运动状态被合并。
5. **RS 轨迹**：由只明确保存 RS 终点状态，改为保存完整 RS 采样轨迹。
6. **结果恢复**：沿父节点链拼接局部轨迹，并处理相邻段连接点。
7. **路径分段**：方向判断结果的点归属发生变化，换挡边界可能移动一个采样点，需要按下游约定验证。
8. **轨迹代价**：距离代价应按一次扩展的总行驶距离计算，不能与积分小步混淆。

> 本文只覆盖当前已讨论和旧文档中能确认的新旧实现差异。若具体源码分支不同，应以该分支实现为准，尤其核对中点积分代码、RS 数组字段、`PathPartition()` 循环边界和 `GetResult()` 的轨迹点约定。
