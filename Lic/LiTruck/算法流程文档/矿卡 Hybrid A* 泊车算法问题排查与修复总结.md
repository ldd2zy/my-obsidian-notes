

> 日期：2026-11-25  
> 项目：矿卡混合 A* 自动泊车算法  
> 核心文件：`hybrid_a_star.cpp`  
> 关联文件：`node3d.cpp`、`node3d.h`  
> 本次目标：解决 Hybrid A* 搜索节点异常徘徊、OPEN 集更新不正确、搜索代价异常以及 RS 曲线解析扩展状态处理不严谨等问题。

---

## 一、问题背景：最初出现了什么现象？

最开始排查时，Hybrid A* 的表现并不正常。

主要现象包括：

1. 正常的 Hybrid A* 栅格节点扩展无法有效向目标推进。
2. 搜索节点的坐标一直在一个较小范围内徘徊，例如之前日志中出现过节点反复在 `x≈101、y≈107` 附近活动。
3. OPEN 集中已经存在的节点，后续即使找到了更低代价的路径，也没有得到正确更新。
4. 搜索过程中可能出现大量重复节点，搜索效率不理想。
5. 规划结果有时主要依赖 Reed-Shepp（RS）曲线直接连接，而正常的 Hybrid A* 栅格搜索没有发挥应有作用。
6. 部分代价计算和搜索统计存在问题，导致日志中的数据不能准确反映实际搜索情况。

这些现象不能简单归结为搜索范围不够、迭代次数不够或者步长不合适。

经过逐步排查，问题主要集中在以下几个方面：

- 节点状态索引是否完整；
- OPEN 集是否允许更优路径更新；
- 节点扩展代价是否正确；
- 轨迹采样点数量与实际运动距离是否混淆；
- RS 解析扩展成功状态是否正确管理；
- 搜索统计是否重复累计。

---

## 二、最初代码存在的问题汇总

| 序号  | 问题位置                           | 原来的问题                       | 可能造成的影响             | 修复情况      |
| --- | ------------------------------ | --------------------------- | ------------------- | --------- |
| 1   | `Node3d::GetIndex()` / 状态索引    | 节点索引没有完整区分节点状态              | 不同运动状态可能被错误地当成同一个节点 | 重点检查并完善   |
| 2   | `Plan()` 中 OPEN 集更新            | 已存在节点找到更低代价时，没有正确替换和重新入队    | 搜索可能一直使用旧代价节点       | 已处理       |
| 3   | `Plan()` 中优先队列                 | OPEN 集更新后，旧队列记录可能仍然存在       | 旧节点记录可能被重复弹出        | 使用版本号机制处理 |
| 4   | `TrajCost()`                   | 将轨迹采样点数量当成实际行驶距离使用          | 运动代价被错误放大           | 已修复       |
| 5   | `ShouldTryAnalyticExpansion()` | 缺少必要的空指针和距离参数检查，日志输出过多      | 稳定性和调试可读性下降         | 已处理       |
| 6   | `AnalyticExpansion()`          | RS 路径尚未确认成功装入搜索结果，就提前记录成功状态 | RS 成功标志与实际最终节点可能不一致 | 已修复       |
| 7   | `Next_node_generator()`        | 输入参数缺少完整合法性检查               | 异常参数可能造成扩展计算错误      | 已增加检查     |
| 8   | `Plan()` 搜索统计                  | 节点生成次数、耗时存在重复累计             | 统计结果不准确             | 已修复       |
| 9   | `ValidityCheck()`              | 需要严格检查轨迹采样点、边界和障碍物          | 避免无效轨迹进入搜索          | 已整理检查逻辑   |
| 10  | `GetResult()`                  | 需要保证节点链和每个节点轨迹数据有效          | 避免结果回溯时出现异常         | 已整理检查逻辑   |

下面逐项解释。

---

## 三、问题一：节点状态索引不完整

### 1. 问题位置

主要涉及：

- `node3d.cpp`
- `node3d.h`
- `Node3d::GetIndex()` 或实际生成节点索引的函数
- `HybridAStar::Plan()`

### 2. 为什么节点索引非常重要？

Hybrid A* 并不是简单地按照二维坐标搜索。

一个节点至少涉及以下状态：

- X 坐标；
- Y 坐标；
- 航向角 phi；
- 行驶方向；
- 转向状态。

例如：

```text
节点 A：
x = 100
y = 107
phi = 1.57
direction = 前进
steer = 左转

节点 B：
x = 100
y = 107
phi = 1.57
direction = 倒车
steer = 左转
```

这两个节点虽然位置和航向角相同，但是运动状态不同。

前进和倒车不能直接视为同一个搜索状态。

如果节点索引只包含 X、Y、phi，那么上述两个节点可能得到相同的索引。

这样就会出现一个问题：

**算法可能错误地认为某个状态已经被搜索过，从而忽略实际上不同的运动状态。**

### 3. 修改方向

节点索引需要能够区分实际参与搜索的状态。

本次排查中，重点检查并完善了节点索引，使其能够区分：

```text
X
Y
phi
direction
steer
```

其中：

- `X、Y`：区分空间位置；
- `phi`：区分车辆朝向；
- `direction`：区分前进和倒车；
- `steer`：区分转向状态。

需要注意：这里的状态离散化方式必须与 `Node3d` 的实际索引实现一致，不能只在 `GetIndex()` 中增加字段，却不保证这些字段的离散化和取值规则正确。

### 4. 修改后的意义

避免不同运动状态因为位置和航向角相同而发生错误合并。

这对矿卡这种车身较长、需要多次前进倒车切换的车辆尤其重要。

---

## 四、问题二：OPEN 集没有正确更新更优节点

### 1. 问题位置

```cpp
HybridAStar::Plan()
```

这是本次非常重要的修改。

### 2. 原来的问题

Hybrid A* 使用 OPEN 集保存待扩展节点。

当算法扩展出一个新节点时，需要判断：

- 这个节点是否已经存在于 OPEN 集；
- 如果不存在，直接插入；
- 如果已经存在，需要比较新旧路径代价；
- 如果新路径代价更低，需要更新原来的节点。

原来的逻辑存在一个关键问题：

**节点已经存在于 OPEN 集时，没有正确处理更优路径更新。**

假设同一个节点状态被两条路径到达：

```text
第一次到达：

节点 A
g_old = 100
h = 50
f_old = 150
```

第二次到达：

```text
节点 A
g_new = 70
h = 50
f_new = 120
```

显然：

```text
g_new < g_old
```

第二条路径更好。

但是如果程序只判断节点是否存在，而不更新已有节点，就会继续保留：

```text
g_old = 100
f_old = 150
```

算法丢失了更优路径。

这会影响：

- 节点扩展顺序；
- 最终搜索代价；
- OPEN 集中的节点质量；
- 搜索向目标推进的能力。

### 3. 修改后的逻辑

修改后采用以下逻辑：

```cpp
if (节点不在 OPEN 集中)
{
    插入新节点;
}
else
{
    比较新旧 g 值;

    if (new_g < old_g)
    {
        使用新节点替换旧节点;
        更新节点版本号;
        重新加入优先队列;
    }
}
```

关键判断：

```cpp
if (new_g + 1e-6 < old_g)
```

这里使用 `1e-6` 是为了避免浮点数比较时出现微小误差。

### 4. 为什么还需要版本号？

这里还有一个容易忽略的问题。

OPEN 集通常由两部分组成：

```text
open_set_
open_pq_
```

其中：

- `open_set_`：保存当前有效的节点；
- `open_pq_`：优先队列，负责按照代价排序。

当某个节点找到更优路径时，即使更新了 `open_set_`，之前加入优先队列的旧记录仍然可能存在。

例如：

```text
第一次入队：

节点 A
f = 150
version = 1

第二次发现更优路径：

节点 A
f = 120
version = 2
```

此时优先队列里可能同时存在：

```text
A，f = 150，version = 1
A，f = 120，version = 2
```

如果不处理旧记录，旧节点可能再次被弹出。

### 5. 修改后的版本号机制

增加或使用：

```cpp
open_version_
```

每次节点被更新时，版本号递增。

节点入队时记录当前版本号。

出队时检查：

```cpp
if (queue_entry.version != open_version_[node_id])
{
    // 这是过期记录
    continue;
}
```

这样就能保证：

**优先队列只处理当前版本有效的节点。**

### 6. 修改后的效果

这部分解决的是搜索过程中的核心数据结构问题。

它让 Hybrid A* 能够正确保留更低代价的路径，不再因为旧节点记录而影响后续搜索。

---

## 五、问题三：TrajCost() 把采样点数量误当成实际行驶距离

### 1. 问题位置

```cpp
HybridAStar::TrajCost()
```

这是本次确认并修复的一个明确问题。

### 2. 原来的代码问题

原来的计算逻辑中存在类似：

```cpp
piecewise_cost +=
    static_cast<double>(next_node->GetStepSize() - 1) *
    step_size_ *
    traj_forward_penalty_;
```

倒车代价也有类似写法。

表面看起来是在计算运动距离，但实际上这里混淆了两个完全不同的概念：

```text
GetStepSize()
step_size_
```

### 3. 两个变量分别代表什么？

#### GetStepSize()

在当前 `Node3d` 实现中，`GetStepSize()` 返回的是轨迹采样点数量。

例如：

```text
traversed_x_：

点 0
点 1
点 2
点 3
点 4
```

那么：

```cpp
GetStepSize() = 5
```

它表示有 5 个轨迹采样点。

并不代表车辆行驶了 5 米。

#### step_size_

在 `Next_node_generator()` 中，`step_size_` 表示一次节点动作的实际行驶距离。

例如：

```cpp
step_size_ = 0.5;
```

代表这次节点扩展实际行驶 0.5 米。

### 4. 原计算为什么错误？

假设：

```text
实际行驶距离 = 0.5 m
轨迹采样点数量 = 3
```

那么：

```cpp
GetStepSize() - 1 = 2
```

原代码计算的距离相当于：

```text
2 × 0.5 = 1.0 m
```

实际只行驶了：

```text
0.5 m
```

运动距离被放大了。

当节点扩展的轨迹采样点更多时，这种误差还会进一步增加。

最终造成：

- 前进代价不准确；
- 倒车代价不准确；
- 搜索路径总代价不准确；
- 不同节点之间的代价比较失去合理性。

### 5. 修改后的代码

修改为直接使用实际动作距离：

```cpp
const double traveled_distance = std::abs(step_size_);

if (next_node->GetDirec())
{
    piecewise_cost +=
        traveled_distance * traj_forward_penalty_;
}
else
{
    piecewise_cost +=
        traveled_distance * traj_back_penalty_;
}
```

### 6. 修改后的意义

现在运动代价按照真实行驶距离计算，而不是按照轨迹采样点数量计算。

这也明确区分了：

```text
节点扩展距离：step_size_

轨迹采样数量：GetStepSize()

单个采样点间隔：ds
```

三者不能混用。

---

## 六、问题四：Next_node_generator() 的节点扩展参数检查

### 1. 问题位置

```cpp
HybridAStar::Next_node_generator()
```

### 2. 原来的问题

节点扩展需要依赖多个参数：

```text
next_node_num_
step_size_
xy_grid_resolution_
vehicle_param_.wheel_base
max_steer_angle_
XYbounds_
```

如果这些参数异常，例如：

```text
step_size_ <= 0
xy_grid_resolution_ <= 0
wheel_base <= 0
```

那么后续的运动学计算就可能出现异常。

另外，转向角的离散化计算需要保证分母不为零。

### 3. 修改后的处理

在节点扩展开始时增加合法性检查：

```cpp
if (!current_node)
{
    return nullptr;
}

if (next_node_num_ < 4 ||
    next_node_num_ % 2 != 0 ||
    next_node_index >= next_node_num_ ||
    step_size_ <= 0.0 ||
    xy_grid_resolution_ <= 0.0 ||
    vehicle_param_.wheel_base <= 0.0 ||
    max_steer_angle_ <= 0.0 ||
    XYbounds_.size() < 4)
{
    ROS_ERROR("Invalid parameters in Next_node_generator");
    return nullptr;
}
```

### 4. 节点扩展运动学部分

这次排查过程中，还重点检查了车辆运动学积分。

节点扩展的核心逻辑是：

```cpp
mid_phi = prev_phi + 0.5 * ds * next_kappa;

next_x = prev_x + ds * cos(mid_phi);

next_y = prev_y + ds * sin(mid_phi);

next_phi = NormalizeAngle(prev_phi + ds * next_kappa);
```

其中：

```text
ds = traveled_distance / move_steps
```

`move_steps` 根据一次动作距离和栅格分辨率确定。

这意味着：

```text
一次节点动作距离
    ↓
拆分成多个小步
    ↓
逐步积分车辆运动学
    ↓
得到完整的节点轨迹
```

之前通过 `[MOTION_DEBUG]` 日志检查过：

- 每一步的 `ds`；
- 当前点坐标；
- 中间航向角；
- 下一点坐标；
- 航向角变化量。

从这些日志来看，中点积分的运动学更新是合理的。

**因此，这次并没有为了修复搜索问题而随意更换车辆运动学积分公式。**

这是一个重要结论：搜索问题不一定意味着车辆运动学模型本身存在错误。
### 5. 节点扩展步数 move_steps 的计算问题

#### 1 相关参数

混合 A* 扩展节点时，需要将一次节点运动距离划分为多个小步，逐步积分计算车辆运动轨迹。

```cpp
double traveled_distance =
    next_node->GetDirec() ? step_size_ : -step_size_;

double arc = std::sqrt(2.0) * xy_grid_resolution_;

int move_steps = std::max(
    1,
    static_cast<int>(std::ceil(
        std::abs(traveled_distance) / arc)));

double ds = traveled_distance / move_steps;

---

## 七、问题五：ShouldTryAnalyticExpansion() 的安全性和日志问题

### 1. 问题位置

```cpp
HybridAStar::ShouldTryAnalyticExpansion()
```

#### 2. 原来的问题

这个函数用于判断当前节点是否应该尝试 RS 曲线解析扩展。

判断的主要依据是：

```text
当前节点到目标节点的距离
是否小于 shot_distance_
```

原来的实现存在两个需要处理的地方：

1. 没有充分检查当前节点和目标节点指针；
2. 搜索过程中可能频繁打印距离日志。

由于这个函数可能在每次节点出队时调用，如果每次都输出日志，会产生大量无效信息。

#### 3. 修改后的逻辑

首先进行合法性检查：

```cpp
if (!current_node ||
    shot_distance_ <= 0.0 ||
    !end_node_)
{
    return false;
}
```

然后计算距离：

```cpp
double dx = current_node->GetX() - end_node_->GetX();

double dy = current_node->GetY() - end_node_->GetY();

double distance = std::hypot(dx, dy);
```

最后判断：

```cpp
return distance <= shot_distance_;
```

#### 4. 修改后的意义

保证只有当前节点满足解析扩展距离条件时，才尝试 RS 曲线。

同时减少无效日志，方便观察真正进入 RS 扩展的节点。

---

## 八、问题六：AnalyticExpansion() 提前记录 RS 成功状态

### 1. 问题位置

```cpp
HybridAStar::AnalyticExpansion()
```

### 2. 原来的问题

RS 曲线解析扩展不是只要计算出一条曲线就代表规划成功。

至少需要完成：

```text
计算 RS 曲线
    ↓
检查 RS 曲线是否有效
    ↓
检查 RS 曲线是否与障碍物碰撞
    ↓
将 RS 曲线转换成 Node3d
    ↓
正确设置最终节点
    ↓
规划成功
```

原来的代码存在一个状态管理问题：

**RS 曲线尚未确认成功装入最终节点时，就提前记录了最后一次成功的 RS 路径。**

这可能导致：

```text
RS 路径记录状态 = 成功

但是：

final_node_ = nullptr
```

或者最终节点没有正确生成。

这样就会出现记录状态与实际规划结果不一致的问题。

### 3. 修改后的逻辑

修改后采用以下顺序：

```cpp
// 1. 计算 RS 曲线
ShortestRSP(...);

// 2. 检查 RS 曲线
RSPCheck(...);

// 3. 将 RS 曲线装入搜索节点
auto candidate_final_node =
    LoadRSPinCS(reeds_shepp_to_check, current_node);

// 4. 检查最终节点是否生成成功
if (!candidate_final_node)
{
    return false;
}

// 5. 确认最终节点
final_node_ = candidate_final_node;

// 6. 最后记录 RS 成功状态
last_successful_rsp_ = *reeds_shepp_to_check;

has_last_successful_rsp_ = true;
```

### 4. 修改后的意义

只有当 RS 曲线真正通过检查，并且成功生成最终节点之后，才认为解析扩展成功。

这样：

```text
has_last_successful_rsp_ == true
```

就能够更可靠地代表本次 RS 解析扩展确实成功。

---

## 九、问题七：RSPCheck() 和 ValidityCheck() 的有效性检查

### 1. 涉及函数

```cpp
HybridAStar::RSPCheck()
HybridAStar::ValidityCheck()
```

### 2. RSPCheck() 的作用

RS 曲线生成之后，需要检查曲线上的轨迹点是否有效。

不是只检查 RS 曲线的终点。

因为车辆可能在曲线中间某个位置发生碰撞。

所以需要逐个检查 RS 轨迹采样点。

检查流程：

```text
获取 RS 曲线轨迹点
    ↓
遍历每个轨迹点
    ↓
构造单点 Node3d
    ↓
调用 ValidityCheck()
    ↓
发现碰撞则返回 false
    ↓
所有点通过才返回 true
```

### 3. ValidityCheck() 的作用

它是 Hybrid A* 的基础有效性检查函数。

主要检查以下内容：

#### 第一：节点是否为空

```cpp
if (!node)
{
    return false;
}
```

#### 第二：轨迹数据是否完整

需要保证：

```text
traversed_x_
traversed_y_
traversed_phi_
```

采样数量一致。

#### 第三：地图边界检查

车辆轨迹不能超出：

```cpp
XYbounds_
```

#### 第四：障碍物碰撞检查

根据每个轨迹采样点的：

```text
x
y
phi
```

计算车辆外接矩形：

```cpp
Node3d::GetBoundingBox(...)
```

然后与障碍物线段进行相交或重叠检查：

```cpp
bounding_box.HasOverlap(linesegment)
```

### 4. 修改后的意义

避免无效轨迹进入 OPEN 集。

同时保证 RS 曲线和普通栅格扩展使用一致的碰撞检测逻辑。

需要注意：

**这里的碰撞检测障碍物，与 RViz 中电围栏的显示线不是同一个概念。**

不要因为显示围栏需要闭合或者保持开放，就随意修改这里的障碍物线段构造方式。

本次保留了原有障碍物顶点按相邻点生成线段的处理方式，没有擅自给所有线段增加首尾闭合边。

---

## 十、问题八：LoadRSPinCS() 的最终节点生成

### 1. 问题位置

```cpp
HybridAStar::LoadRSPinCS()
```

### 2. 函数作用

这个函数负责把 RS 曲线转换成 Hybrid A* 能够使用的节点。

它需要完成：

1. 获取 RS 曲线上的 X、Y、phi、kappa；
2. 构造新的 Node3d；
3. 设置当前节点为前驱节点；
4. 根据 RS 曲线的最后一段确定最终行驶方向；
5. 根据曲率确定最终转向状态；
6. 把最终节点放入 CLOSED 集；
7. 返回最终节点。

### 3. 方向判断

RS 曲线可能包含前进和倒车段。

因此不能直接把 RS 曲线整体看作前进或者倒车。

修改后的逻辑保留了从最后一段有效运动方向确定最终方向的处理方式：

```cpp
for (int i = static_cast<int>(segs_lengths.size()) - 1;
     i >= 0;
     --i)
{
    if (std::abs(segs_lengths[i]) > 1e-6)
    {
        final_direction = segs_lengths[i] > 0.0;
        break;
    }
}
```

### 4. 转向状态

根据最终曲率计算转向角：

```cpp
final_steering =
    std::atan(kappas.back() * vehicle_param_.wheel_base);
```

然后设置：

```cpp
end_node->SetDirec(final_direction);

end_node->SetSteer(final_steering);
```

### 5. 修改后的意义

保证 RS 曲线生成的最终节点具有正确的前驱关系、方向和转向状态，能够被后续的路径回溯逻辑正确使用。

---

## 十一、问题九：Plan() 中搜索统计重复累计

### 1. 问题位置

```cpp
HybridAStar::Plan()
```

### 2. 原来的问题

在搜索过程中，需要统计：

- 节点生成次数；
- 节点生成耗时；
- 碰撞检测耗时；
- 启发式计算耗时；
- OPEN 插入次数；
- OPEN 更新次数；
- CLOSED 跳过次数。

排查过程中发现，原来的节点生成统计存在重复累计的问题。

例如同一次节点生成调用，可能出现类似：

```cpp
next_node_gen_num++;

next_node_gen_time += elapsed_time;

next_node_gen_num++;

next_node_gen_time += elapsed_time;
```

这样一次节点生成被统计成两次。

### 3. 修改后的处理

保证一次函数调用只统计一次：

```cpp
auto next_node = Next_node_generator(
    current_node,
    next_node_index);

next_node_gen_num++;

next_node_gen_time += elapsed_time;
```

碰撞检测和启发式计算也分别统计一次。

### 4. 修改后的意义

统计结果更加准确。

尤其是在后续优化搜索效率时，可以更可靠地分析：

```text
节点生成耗时
碰撞检测耗时
启发式计算耗时
OPEN 集更新次数
```

否则统计数据本身不准确，就无法判断算法真正的性能瓶颈。

---

## 十二、Plan() 的完整搜索流程梳理

经过本次修改，整个 Hybrid A* 搜索过程可以理解为以下流程。

```text
输入起点、终点、边界、障碍物
              |
              v
       检查输入参数
              |
              v
       清空历史搜索状态
              |
              v
       构造起点 Node3d
              |
              v
       构造终点 Node3d
              |
              v
       检查起点和终点有效性
              |
              v
       生成 DP 启发式地图
              |
              v
       起点放入 OPEN 集
              |
              v
       从 OPEN 集取出 f 最小节点
              |
              v
       检查队列记录是否过期
              |
              v
       是否满足 RS 尝试条件？
          /           \
        是             否
        |               |
        v               |
   尝试 RS 曲线         |
        |               |
   RS 是否成功？        |
      /    \            |
    是      否          |
    |        |          |
    v        +----------+
 规划结束               |
                       v
                 当前节点放入 CLOSED
                       |
                       v
                 遍历所有运动动作
                       |
                       v
                 生成下一个节点
                       |
                       v
                 检查节点是否有效
                       |
                       v
                 计算 g、h、f 代价
                       |
                       v
                 节点是否在 OPEN？
                    /       \
                  否         是
                  |           |
                  v           v
                插入       比较新旧 g
                              |
                       新路径是否更优？
                          /       \
                        是         否
                        |           |
                        v           v
                  更新节点和版本   保留旧节点
                        |
                        v
                  重新加入优先队列
                        |
                        v
                  继续搜索
```

这里最重要的逻辑是：

```text
生成节点
   ↓
有效性检查
   ↓
计算代价
   ↓
OPEN 集查重
   ↓
发现更优路径则更新
   ↓
优先队列重新入队
```

这才是正常的 Hybrid A* 搜索过程。

---

## 十三、TrajCost() 与 CalculateNodeCost() 的关系

为了避免后续再混淆，需要把代价计算的几个概念单独记录下来。

### 1. g：已经走过的路径代价

```cpp
next_node->SetTrajCost(
    current_node->GetTrajCost() +
    TrajCost(current_node, next_node));
```

其中：

```text
g(next) = g(current) + 当前动作代价
```

动作代价包括：

- 前进行驶代价；
- 倒车行驶代价；
- 前进与倒车切换惩罚；
- 转向惩罚；
- 转向变化惩罚。

### 2. h：启发式代价

```cpp
double optimal_path_cost =
    HoloObstacleHeuristic(next_node);

optimal_path_cost *= heuristic_weight_;

next_node->SetHeuCost(optimal_path_cost);
```

这里通过 DP 启发式地图计算当前节点到目标的估计代价。

### 3. f：综合搜索代价

通常：

```text
f = g + h
```

OPEN 集按照综合代价进行排序。

### 4. 本次修改的重点

之前的 `TrajCost()` 把轨迹采样点数量和实际运动距离混淆，导致 g 值不准确。

修复后：

```text
实际运动距离
    ↓
计算前进或倒车基础代价
    ↓
加上换挡惩罚
    ↓
加上转向相关惩罚
    ↓
得到当前动作代价
    ↓
累加得到新的 g
```

这样 g 值的物理意义更加清楚。

---

## 十四、GetResult()：搜索成功后如何生成完整轨迹？

### 1. 函数位置

```cpp
HybridAStar::GetResult()
```

### 2. 作用

Hybrid A* 搜索成功后，`final_node_` 只代表最终节点。

真正的完整路径需要沿着前驱节点不断回溯。

```text
final_node_
    ↓
GetPreNode()
    ↓
前一个节点
    ↓
继续回溯
    ↓
start_node_
```

得到节点链后，需要反转顺序：

```text
起点 → 中间节点 → 终点
```

### 3. 轨迹拼接问题

每个节点都保存了自身的轨迹采样点。

但是后续节点的第一个采样点通常就是前驱节点的位置。

如果每个节点都从第一个点开始拼接，就会造成重复点。

因此：

```text
第一个节点：保留全部轨迹点

后续节点：跳过第一个点
```

### 4. 修改后的意义

保证最终输出轨迹连续，并避免节点连接位置重复。

---

## 十五、TrajectoryPartition() 和 PathPartition()

这两个函数主要负责对最终轨迹进行方向分段。

### 1. TrajectoryPartition()

根据轨迹点的行驶方向变化，将轨迹分成不同段。

例如：

```text
前进 → 前进 → 前进 → 倒车 → 倒车 → 前进
```

分段结果：

```text
第 1 段：前进

第 2 段：倒车

第 3 段：前进
```

### 2. PathPartition()

进一步将轨迹点组织成 Path 结构。

每个 PathPoint 包含：

```text
x
y
phi
kappa
s
```

其中：

- `x、y`：位置；
- `phi`：航向角；
- `kappa`：曲率；
- `s`：路径累计距离。

### 3. 本次处理重点

保留原有方向分段逻辑，增加必要的输入检查，避免输入数据为空、长度不一致或者输出指针为空时发生异常。

注意：

这里的路径方向分段，与控制层最终如何将方向转换成 `1`、`-1`，属于不同环节。

不能把 Hybrid A* 内部的 `bool direction` 和控制层的整数方向值直接混为一谈。

---

## 十六、本次没有随意修改的内容

这部分也很重要。

排查过程中，不是所有看起来可疑的代码都应该修改。

以下内容经过检查后，没有为了修复当前问题而随意改变。

### 1. 车辆运动学中点积分公式

保留：

```cpp
mid_phi = prev_phi + 0.5 * ds * next_kappa;

next_x = prev_x + ds * cos(mid_phi);

next_y = prev_y + ds * sin(mid_phi);

next_phi = NormalizeAngle(prev_phi + ds * next_kappa);
```

原因：此前通过运动日志检查过，积分过程基本合理。

### 2. DP 启发式地图调用方式

保留：

```cpp
grid_a_star_heuristic_generator_->CheckDpMap(
    next_node->GetX(),
    next_node->GetY());
```

本次主要处理的是节点管理、代价和搜索状态，而不是重新设计 DP 启发式算法。

### 3. RS 曲线生成算法

没有直接重写 Reed-Shepp 曲线生成算法。

主要修复的是：

- RS 尝试条件；
- RS 轨迹有效性检查；
- RS 最终节点生成；
- RS 成功状态记录。

### 4. 障碍物线段的首尾闭合

没有擅自把所有障碍物线段闭合。

因为实际项目中，障碍物边界和 RViz 电围栏显示线可能具有不同的数据语义。

### 5. 节点动作的实际运动距离

没有把一次节点扩展的 `step_size_` 改成轨迹采样点数量。

两者必须保持不同的含义。

---

## 十七、修改前后对比

| 对比项目 | 修改前 | 修改后 |
|---|---|---|
| 节点状态识别 | 可能发生不同运动状态被合并 | 检查并完善状态索引 |
| OPEN 集 | 已有节点不一定能更新更优路径 | 比较新旧 g 值，保留更优路径 |
| 优先队列 | 旧节点记录可能继续参与搜索 | 使用版本号识别过期记录 |
| 前进代价 | 可能将采样点数量当成距离 | 按实际运动距离计算 |
| 倒车代价 | 存在相同的距离计算问题 | 按实际运动距离计算 |
| RS 成功状态 | 可能提前记录成功 | 最终节点生成成功后再记录 |
| RS 尝试条件 | 缺少部分保护检查 | 增加空指针和参数检查 |
| 节点扩展 | 缺少部分参数合法性检查 | 增加参数检查 |
| 碰撞检查 | 需要保证所有采样点有效 | 统一检查轨迹点、边界和障碍物 |
| 搜索统计 | 部分数据重复累计 | 一次调用统计一次 |
| 最终路径 | 需要防止回溯和拼接异常 | 增加数据有效性检查 |

---

## 十八、本次修复最核心的三个问题

如果以后需要向其他人解释这次问题，不必一开始就讲所有函数。

最重要的是下面三个方面。

### 第一：搜索状态管理不正确

节点索引和 OPEN 集更新是 Hybrid A* 搜索的基础。

如果不同运动状态被错误地合并，或者已经存在的节点无法更新更优路径，那么搜索算法就不能正确地维护搜索状态。

这会直接影响搜索结果。

### 第二：代价计算不正确

`GetStepSize()` 表示轨迹采样点数量，不是车辆实际行驶距离。

原来的代价计算混淆了采样数量与实际运动距离，导致节点的 g 值不准确。

修复后按照实际行驶距离计算前进和倒车基础代价。

### 第三：RS 解析扩展状态管理不严谨

RS 曲线计算成功，不等于最终节点一定生成成功。

必须在曲线通过检查、成功转换为最终节点后，才能更新解析扩展成功标志。

这样才能保证搜索状态和实际规划结果一致。

---

## 十九、后续调试建议：重点观察哪些日志？

后续再调试时，可以优先关注以下日志。

### 1. 节点弹出

```text
[POP]
```

关注：

- 当前节点坐标；
- 当前节点代价；
- 节点是否持续变化；
- 是否大量重复弹出。

### 2. 节点扩展

```text
[NEXT]
[NODE_MOVE]
[MOTION_DEBUG]
```

关注：

- 节点扩展方向；
- 转向角；
- 实际运动距离；
- 轨迹采样点；
- 坐标和航向角是否连续。

### 3. OPEN 集更新

```text
[OPEN_UPDATE]
[OPEN_INSERT]
```

关注：

- 是否出现更优路径；
- 新旧 g 值是否合理；
- 更新后版本号是否变化；
- 是否出现大量重复更新。

### 4. CLOSED 集跳过

```text
[SKIP_CLOSED]
```

关注：

- 是否大量生成已经关闭的节点；
- 是否存在节点反复生成但无法有效推进的情况。

需要注意：当前实现中 CLOSED 节点不会重新打开，因此 CLOSED 集跳过次数高，并不能单独证明算法错误。

### 5. RS 解析扩展

```text
[RS_DISTANCE]
[RS_COLLISION]
```

关注：

- 是否达到解析扩展距离；
- RS 曲线是否生成成功；
- 是否存在碰撞；
- 是否成功生成最终节点。

### 6. 最终规划结果

关注：

```text
规划成功或失败
最终节点
最终轨迹长度
前进和倒车分段
```

---

## 二十、最终总结

这次矿卡 Hybrid A* 泊车算法的问题，并不是单一的运动学公式错误，而是多个搜索环节的问题叠加在一起。

最初表现为节点在局部区域徘徊、OPEN 集无法有效更新更优节点、搜索代价不够合理，以及 RS 解析扩展状态管理不严谨。

经过逐步排查和修改，主要完成了以下工作：

1. 检查并完善 Node3d 节点状态索引，避免不同运动状态被错误合并。
2. 修复 OPEN 集中已有节点的更优代价更新逻辑。
3. 使用版本号机制处理优先队列中的过期节点记录。
4. 修复 TrajCost() 中轨迹采样点数量与实际行驶距离混淆的问题。
5. 为 Next_node_generator() 增加必要的输入参数检查。
6. 完善 ShouldTryAnalyticExpansion() 的保护逻辑。
7. 修复 AnalyticExpansion() 中 RS 成功状态提前记录的问题。
8. 检查 RSPCheck() 和 ValidityCheck() 的轨迹有效性检查。
9. 整理 LoadRSPinCS() 中最终节点的方向、转向和前驱关系。
10. 修复 Plan() 中搜索统计重复累计的问题。
11. 完善 GetResult() 的节点回溯和轨迹拼接检查。
12. 整理轨迹方向分段函数的输入检查。

**本次修复的核心，是让 Hybrid A* 的节点状态管理、路径代价计算、OPEN 集更新和 RS 解析扩展形成正确且一致的搜索流程。**

目前实际运行已经表现为恢复正常，说明这次修改方向基本正确。但要评价算法是否完全稳定，还需要进一步通过不同起终点、不同障碍物布局、前进倒车切换以及多次重复规划进行验证。

---

## 二十一、后续需要继续验证的内容

- [ ] 多组起终点测试，确认不再出现局部徘徊。
- [ ] 测试需要多次前进、倒车切换的泊车场景。
- [ ] 测试 RS 曲线成功和 RS 曲线碰撞两种情况。
- [ ] 测试障碍物密集场景，检查碰撞检测是否可靠。
- [ ] 检查 OPEN 集更新次数和过期队列记录数量。
- [ ] 检查最终轨迹是否存在重复点、断点或方向错误。
- [ ] 检查规划失败时是否能够正确返回，而不是保留上一次规划的状态。
- [ ] 多次连续调用 Plan()，检查搜索容器和状态变量是否完全重置。
- [ ] 在多车运行环境中检查不同规划器实例是否互相影响。

