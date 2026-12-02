
> 适用：C++11/14/17/20、ROS C++ 节点、自动驾驶规划模块\
> 核心主题：`std::thread`、`mutex`、`lock_guard`、`unique_lock`、`condition_variable`、`notify_one/all`、`atomic`、死锁与线程安全设计。

------------------------------------------------------------------------

## 1. 多线程基础

### 1.1 什么是线程

线程（Thread）是进程中的执行流。一个进程可以包含多个线程。进程中的线程通常共享进程地址空间，因此可以访问同一份全局变量、堆内存和类成员对象。

例如，一个 ROS 节点可以包含：

-   定位线程：更新车辆位置、航向角、速度。
-   感知线程：更新障碍物数据。
-   规划线程：读取车辆状态和障碍物，执行 Hybrid A\*。
-   发布线程：发布规划结果。

线程之间共享数据很方便，但也会带来竞争和同步问题。

### 1.2 共享资源

共享资源是可能被多个线程访问的数据或对象，例如：

-   普通变量：`vehicle_speed`、`counter`。
-   容器：`std::vector`、`std::map`、`std::queue`。
-   类成员：`vehicle_state_`、`obstacles_`。
-   规划数据：`open_set_`、`close_set_`。
-   文件、指针指向的对象等。

局部变量如果只在单个线程函数中使用，且没有把引用或指针交给其他线程，通常不需要加锁。

### 1.3 数据竞争与竞态条件

数据竞争（Data
Race）是指多个线程并发访问同一内存位置，至少一个访问是写操作，并且这些访问之间没有适当同步。C++
程序一旦发生数据竞争，行为未定义（Undefined Behavior）。

例如：

``` cpp
int counter = 0;

void Add()
{
    for (int i = 0; i < 100000; ++i)
    {
        counter++;
    }
}
```

两个线程同时执行 `counter++` 时，可能发生读---改---写交错。`counter++`
不是天然原子操作，最终结果不能保证正确。

`counter++` 可以粗略理解为：

1.  读取 counter。
2.  将读取值加一。
3.  将结果写回 counter。

两个线程可能都读取到相同旧值，随后分别写回相同的新值，导致一次增加被覆盖。

------------------------------------------------------------------------

## 2. 线程锁 mutex

### 2.1 mutex 的作用

`std::mutex` 是互斥锁，用于保护共享资源。

``` cpp
#include <mutex>

std::mutex mtx;
```

基本思想：

-   线程成功获取锁后，进入受保护的临界区。
-   其他线程尝试获取同一把锁时，需要等待。
-   持锁线程释放锁后，其他线程才有机会获取锁。

**临界区（Critical Section）**：访问共享资源、需要同步保护的代码区域。

锁保护的不是变量本身，而是所有线程遵守同一把锁约定的访问代码。读和写都必须遵守同一同步规则，才能避免数据竞争。

### 2.2 手动 lock / unlock

``` cpp
std::mutex mtx;
int counter = 0;

void Add()
{
    mtx.lock();
    ++counter;
    mtx.unlock();
}
```

常用接口：

  接口               作用
  ------------------ --------------------------
  `mtx.lock()`       阻塞式获取锁，直到成功
  `mtx.unlock()`     释放当前线程持有的锁
  `mtx.try_lock()`   尝试获取锁，失败时不阻塞

不推荐在普通业务代码中大量手动 `lock()` / `unlock()`，因为异常、提前
`return` 等情况可能导致没有执行 `unlock()`，进而让其他线程一直等待。

### 2.3 临界区示例

``` cpp
#include <iostream>
#include <thread>
#include <mutex>

int counter = 0;
std::mutex mtx;

void Add()
{
    for (int i = 0; i < 100000; ++i)
    {
        mtx.lock();
        ++counter;
        mtx.unlock();
    }
}

int main()
{
    std::thread t1(Add);
    std::thread t2(Add);

    t1.join();
    t2.join();

    std::cout << counter << std::endl; // 预期 200000
}
```

这里两个线程对 `counter`
的读改写操作被同一把锁保护，因此不会同时进入这段临界区。

------------------------------------------------------------------------

## 3. RAII 锁管理：lock_guard 与 unique_lock

RAII（Resource Acquisition Is
Initialization）是一种资源管理思想：对象构造时获取资源，对象析构时释放资源。

### 3.1 std::lock_guard

`std::lock_guard` 是简单的作用域锁管理器：

-   构造时自动加锁。
-   离开作用域时析构，自动解锁。
-   不支持主动 `unlock()` 后再 `lock()`。
-   适合保护一小段完整临界区。

``` cpp
#include <mutex>

std::mutex mtx;
int shared_value = 0;

void Update()
{
    std::lock_guard<std::mutex> lock(mtx);

    shared_value = 100;

} // lock 析构，自动释放 mtx
```

优点是简单，不容易忘记解锁。

### 3.2 std::unique_lock

`std::unique_lock` 更灵活：

-   默认构造方式会立即获取锁。
-   支持 `unlock()`、`lock()`。
-   支持延迟加锁。
-   支持尝试加锁。
-   可以与 `std::condition_variable` 配合。

``` cpp
std::mutex mtx;

void Worker()
{
    std::unique_lock<std::mutex> lock(mtx);

    // 此时持有锁
    DoProtectedWork();

    lock.unlock();

    // 此时不持有锁，可以执行不需要保护共享资源的工作
    DoOtherWork();

    lock.lock();

    // 再次持有锁
    DoMoreProtectedWork();

} // 如果离开作用域时仍持有锁，析构时自动解锁
```

常用构造方式：

``` cpp
std::unique_lock<std::mutex> lock1(mtx); // 立即加锁

std::unique_lock<std::mutex> lock2(mtx, std::defer_lock);
// 创建对象，但暂不加锁
lock2.lock();

std::unique_lock<std::mutex> lock3(mtx, std::try_to_lock);
// 尝试加锁，不成功不阻塞

if (lock3.owns_lock())
{
    // 当前 unique_lock 持有锁
}
```

### 3.3 lock_guard 与 unique_lock 对比

  对比             `lock_guard`                          `unique_lock`
  ---------------- ------------------------------------- ----------------
  构造时加锁       默认是                                默认是
  析构时自动解锁   是                                    是（若仍持锁）
  主动解锁         不支持                                支持
  重新加锁         不支持                                支持
  延迟加锁         不支持                                支持
  尝试加锁         不支持                                支持
  条件变量等待     不适用于 `condition_variable::wait`   标准用法
  管理开销         通常更小                              管理状态更灵活

**选择原则：**

-   只需要在一个作用域内保护数据：优先 `lock_guard`。
-   需要等待条件变量、临时释放锁、延迟加锁或尝试加锁：使用
    `unique_lock`。

------------------------------------------------------------------------

## 4. condition_variable 条件变量

### 4.1 为什么需要条件变量

`mutex`
解决的是共享资源互斥访问问题，但它本身不负责让线程"等到某个事件发生"。

例如消费者线程需要等待生产者产生数据。若消费者一直写：

``` cpp
while (!data_ready)
{
    // 不断检查
}
```

这属于轮询（Polling），会持续消耗 CPU。

`std::condition_variable`
可以让线程在条件不满足时阻塞等待，条件可能满足时由其他线程通知。

头文件：

``` cpp
#include <condition_variable>
```

### 4.2 条件变量与 mutex 的分工

-   `mutex`：保护共享状态，避免读写竞争。
-   `condition_variable`：使线程等待和唤醒。
-   `unique_lock`：让 `wait()` 能够释放和重新获取 mutex。
-   谓词（predicate）：判断线程是否真的可以继续执行。

条件变量本身不保存业务数据，也不代表"数据已经准备好"。真正的状态保存在共享变量或队列中。

### 4.3 wait 为什么需要 unique_lock

标准接口常见形式：

``` cpp
std::unique_lock<std::mutex> lock(mtx);

cv.wait(lock);
```

`wait()` 的关键流程是：

1.  调用线程必须先持有传入的 mutex。
2.  `wait()` 原子地释放 mutex 并进入条件变量等待状态。
3.  被通知或发生虚假唤醒后，线程尝试重新获取 mutex。
4.  重新获取 mutex 成功后，`wait()` 才返回。

这里所说的"原子地释放锁并进入等待"，是指从并发同步角度避免"先解锁、后登记等待"之间出现通知竞争窗口。

如果简单地自己写"检查条件---解锁---睡眠"，生产者可能恰好在解锁后、消费者真正开始等待前发出通知，消费者就可能错过通知，这叫丢失唤醒（Lost
Wakeup）。

`std::condition_variable::wait()` 要求
`std::unique_lock<std::mutex>`，因为它需要在等待期间释放锁，并在返回前重新获取锁。`lock_guard`
不提供这种主动解锁能力。

### 4.4 为什么 wait 必须判断条件

不能把"线程被唤醒"理解为"业务条件一定成立"。

原因主要有：

1.  **虚假唤醒（Spurious
    Wakeup）**：线程可能在没有对应通知的情况下从等待返回。
2.  **多个等待线程竞争资源**：`notify_all()`
    唤醒多个消费者，但可能只有一个消费者拿到唯一的数据；其他消费者获得锁时，队列已经为空。
3.  **通知不是状态本身**：通知只让等待线程重新检查条件，不能代替真实状态。

推荐使用带谓词的重载：

``` cpp
cv.wait(lock, [] {
    return data_ready;
});
```

它等价于：

``` cpp
while (!data_ready)
{
    cv.wait(lock);
}
```

必须使用 `while` 逻辑，而不是只用一次 `if`
判断，因为每次唤醒后条件都需要重新检查。

### 4.5 完整生产者---消费者示例

``` cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>
#include <queue>

std::mutex mtx;
std::condition_variable cv;
std::queue<int> data_queue;

bool stop = false;

// 生产者：放入数据
void Producer()
{
    for (int i = 0; i < 5; ++i)
    {
        {
            std::lock_guard<std::mutex> lock(mtx);
            data_queue.push(i);
            std::cout << "生产数据：" << i << std::endl;
        } // 先释放锁

        cv.notify_one(); // 再通知消费者
    }

    {
        std::lock_guard<std::mutex> lock(mtx);
        stop = true;
    }

    cv.notify_all(); // 通知所有消费者检查退出条件
}

// 消费者：等待并取出数据
void Consumer()
{
    while (true)
    {
        int data;

        {
            std::unique_lock<std::mutex> lock(mtx);

            cv.wait(lock, [] {
                return !data_queue.empty() || stop;
            });

            // 被唤醒并重新持锁后，检查是否应该退出
            if (data_queue.empty() && stop)
            {
                return;
            }

            data = data_queue.front();
            data_queue.pop();
        } // 释放锁后再处理数据

        std::cout << "消费数据：" << data << std::endl;
    }
}

int main()
{
    std::thread producer(Producer);
    std::thread consumer1(Consumer);
    std::thread consumer2(Consumer);

    producer.join();
    consumer1.join();
    consumer2.join();

    return 0;
}
```

关键点：

-   队列的 `push()`、`front()`、`pop()` 都在同一把 mutex 保护下执行。
-   消费者使用 `wait(lock, predicate)`，队列为空且未停止时阻塞。
-   生产者插入数据后调用 `notify_one()`。
-   生产者结束时设置 `stop = true`，再调用 `notify_all()`。
-   消费者先处理剩余队列数据；队列为空且 stop 为 true 时退出。
-   耗时处理放在锁外，避免长时间占用 mutex。

------------------------------------------------------------------------

## 5. notify_one() 与 notify_all()

### 5.1 notify_one()

``` cpp
cv.notify_one();
```

作用：通知条件变量当前等待集合中的一个等待线程，使其有机会继续执行。

注意：

-   不指定具体唤醒哪个线程。
-   不保证按等待时间先后唤醒。
-   被唤醒线程仍然需要重新获取 mutex。
-   `notify_one()` 不会替你修改共享条件。

适用场景：

-   一个生产者每次放入一条任务。
-   多个消费者等待同一个任务队列。
-   通常只需要唤醒一个消费者处理新任务。

### 5.2 notify_all()

``` cpp
cv.notify_all();
```

作用：通知所有当前等待该条件变量的线程。

注意：

-   所有等待线程都会被唤醒并竞争重新获取 mutex。
-   同一时刻仍然只有一个线程能持有普通 `std::mutex`。
-   其他线程拿到锁后必须重新检查谓词。
-   可能出现"惊群效应"（Thundering
    Herd）：大量线程同时醒来，但最终只有少数线程能处理任务。

适用场景：

-   程序退出，需要唤醒所有阻塞线程。
-   某个全局状态改变，所有等待者都需要重新检查。
-   多个等待线程都可能有工作可做，且广播通知是合理的。

### 5.3 对比

  对比                   `notify_one()`     `notify_all()`
  ---------------------- ------------------ ------------------------
  通知范围               一个等待线程       所有等待线程
  是否指定线程           否                 不适用，全部通知
  锁竞争                 通常较少           可能较多
  常见场景               新增一条队列任务   退出广播、全局状态变化
  是否保证业务条件成立   否                 否

### 5.4 为什么 notify_one 不一定够用

如果三个消费者都在等待：

``` cpp
cv.wait(lock, [&] {
    return ready || stop;
});
```

主线程设置 `stop = true` 后，如果只调用：

``` cpp
cv.notify_one();
```

可能只有一个消费者醒来，另外两个仍然阻塞，主线程 `join()`
时就可能一直等待。

因此，停止状态通常使用：

``` cpp
{
    std::lock_guard<std::mutex> lock(mtx);
    stop = true;
}

cv.notify_all();
```

### 5.5 通知前还是通知后解锁

常见写法：

``` cpp
{
    std::lock_guard<std::mutex> lock(mtx);
    data_ready = true;
}

cv.notify_one();
```

先在锁内修改共享条件，再释放锁，最后通知，是清晰且常用的写法。

也可以在持锁时通知，但通常没有必要让被唤醒线程立即起来竞争仍被持有的锁。无论采用哪种顺序，关键都是：共享条件必须受到正确同步保护，等待者必须使用谓词重新检查。

------------------------------------------------------------------------

## 6. atomic 原子操作

### 6.1 atomic 是什么

`std::atomic<T>` 提供对特定类型变量的原子操作。

``` cpp
#include <atomic>

std::atomic<int> counter(0);
std::atomic<bool> stop(false);
```

原子操作不会被其他线程观察到处于操作一半的状态。对于正确使用的原子变量，多个线程可以并发执行其原子接口，而不会对该原子对象产生数据竞争。

常见接口：

``` cpp
counter.store(10);       // 写入
int value = counter.load(); // 读取
counter.fetch_add(1);    // 原子加一，返回旧值
counter.fetch_sub(1);    // 原子减一，返回旧值
counter.exchange(5);    // 替换并返回旧值
```

### 6.2 atomic 适合什么场景

适合简单、独立的状态和计数：

``` cpp
std::atomic<bool> stop(false);

void Worker()
{
    while (!stop.load())
    {
        DoWork();
    }
}

void RequestStop()
{
    stop.store(true);
}
```

还可以用于计数器：

``` cpp
std::atomic<int> counter(0);

void Add()
{
    for (int i = 0; i < 100000; ++i)
    {
        counter.fetch_add(1);
    }
}
```

### 6.3 atomic 的局限一：多个原子操作不等于一个整体事务

例如：

``` cpp
std::atomic<int> balance(1000);
std::atomic<int> count(0);

void Transaction()
{
    balance.fetch_sub(100);
    count.fetch_add(1);
}
```

每条原子操作各自安全，但两条操作不是一个整体。其他线程可能在两条操作之间读取到"余额已扣减、交易次数尚未增加"的中间状态。

如果业务要求两个变量必须一起变化，应使用同一把 mutex 保护整体逻辑：

``` cpp
int balance = 1000;
int count = 0;
std::mutex mtx;

void Transaction()
{
    std::lock_guard<std::mutex> lock(mtx);
    balance -= 100;
    ++count;
}
```

### 6.4 atomic 的局限二：不能自动保护 vector、map、queue

错误示例：

``` cpp
std::vector<int> obstacles;
std::atomic<bool> data_ready(false);

void Update()
{
    obstacles.push_back(100);
    data_ready.store(true);
}

void Read()
{
    if (data_ready.load())
    {
        for (int value : obstacles)
        {
            // 读取障碍物
        }
    }
}
```

问题：`data_ready` 是原子的，但 `obstacles` 不是。一个线程修改
vector，另一个线程同时遍历
vector，仍然可能发生数据竞争、迭代器失效或未定义行为。

正确方式：

``` cpp
std::vector<int> obstacles;
std::mutex obstacles_mtx;

void Update()
{
    std::lock_guard<std::mutex> lock(obstacles_mtx);
    obstacles.push_back(100);
}

void Read()
{
    std::vector<int> local_obstacles;

    {
        std::lock_guard<std::mutex> lock(obstacles_mtx);
        local_obstacles = obstacles;
    }

    // 锁外遍历本地副本
    for (int value : local_obstacles)
    {
        // 处理数据
    }
}
```

### 6.5 atomic 的局限三：多个变量的快照可能不一致

车辆状态：

``` cpp
struct VehicleState
{
    double x;
    double y;
    double yaw;
    double speed;
};
```

如果把四个成员分别改成 atomic：

``` cpp
std::atomic<double> x;
std::atomic<double> y;
std::atomic<double> yaw;
std::atomic<double> speed;
```

每个成员的单独读写是原子的，但连续读取四个成员时，其他线程可能在读取过程中更新状态。最终得到的值可能来自不同时间点。

推荐对完整状态加锁并复制快照：

``` cpp
VehicleState state;
std::mutex state_mtx;

void UpdateState(const VehicleState& new_state)
{
    std::lock_guard<std::mutex> lock(state_mtx);
    state = new_state;
}

VehicleState GetState()
{
    std::lock_guard<std::mutex> lock(state_mtx);
    return state;
}

void Planning()
{
    VehicleState local_state = GetState();

    // 使用一致的本地状态快照执行规划
}
```

### 6.6 atomic 的局限四：load + 判断 + store 不是整体原子操作

错误示例：

``` cpp
std::atomic<int> task_count(1);

void GetTask()
{
    if (task_count.load() > 0)
    {
        task_count.store(task_count.load() - 1);
        std::cout << "领取任务成功\n";
    }
}
```

两个线程可能都读取到 1，然后都认为自己领取成功。

如果需要"检查并扣减"作为一个不可分割的状态转换，可以使用 CAS（Compare
And Swap，比较并交换）：

``` cpp
std::atomic<int> task_count(1);

bool GetTask()
{
    int old = task_count.load();

    while (old > 0)
    {
        if (task_count.compare_exchange_weak(old, old - 1))
        {
            return true;
        }

        // 失败时 old 会被更新为当前值
        // 重新判断
    }

    return false;
}
```

`compare_exchange_weak(expected, desired)`：

-   如果当前值等于 `expected`，尝试将其修改为 `desired`，成功返回 true。
-   如果比较失败，会将当前值写回 `expected`，返回 false。
-   weak 版本允许偶发虚假失败，因此常放在循环中。
-   `compare_exchange_strong()`
    不允许这种虚假失败，但也可能因竞争而失败。

CAS 适合实现简单的原子状态转换，但复杂业务状态通常使用 mutex
更容易理解和维护。

### 6.7 atomic 不一定更快，也不一定无锁

``` cpp
std::atomic<long long> value(0);

std::cout << value.is_lock_free() << std::endl;
```

`is_lock_free()` 用于检查当前 atomic 对象是否采用无锁实现。

-   返回 true：该对象的原子操作是 lock-free。
-   返回 false：实现不保证 lock-free，可能使用内部锁等机制。

即使 lock-free，也不代表一定比 mutex
快。多个线程争抢同一个原子变量时，仍然可能产生缓存一致性和硬件原子操作竞争。

------------------------------------------------------------------------

## 7. atomic 的内存序 memory_order

### 7.1 默认内存序

``` cpp
ready.store(true);
bool value = ready.load();
```

默认使用：

``` cpp
std::memory_order_seq_cst
```

它提供顺序一致性，是最容易理解的默认选择。

常见内存序：

  ----------------------------------------------------------------------------------------
  内存序                              含义
  ----------------------------------- ----------------------------------------------------
  `memory_order_relaxed`              只保证该原子操作本身的原子性，不建立跨变量同步关系

  `memory_order_acquire`              获取语义，常与 release 配对

  `memory_order_release`              发布语义，常与 acquire 配对

  `memory_order_acq_rel`              同时具有 acquire 和 release 语义

  `memory_order_seq_cst`              顺序一致性，默认内存序
  ----------------------------------------------------------------------------------------

### 7.2 release / acquire 发布数据

``` cpp
#include <atomic>
#include <thread>
#include <iostream>

int data = 0;
std::atomic<bool> ready(false);

void Producer()
{
    data = 100;

    ready.store(true, std::memory_order_release);
}

void Consumer()
{
    while (!ready.load(std::memory_order_acquire))
    {
        // 等待
    }

    std::cout << data << std::endl;
}
```

当 acquire load 读取到对应 release store 发布的 true
时，两者建立同步关系。因此，线程 A 在 release 之前对 `data`
的写入，对线程 B 在 acquire 之后的读取可见。

重要前提：发布之后不能再由其他线程无同步地修改
`data`。否则仍可能发生数据竞争。

初学阶段建议优先使用默认 `memory_order_seq_cst`。只有在理解
happens-before、同步关系和性能需求后，再考虑使用更弱的内存序。

------------------------------------------------------------------------

## 8. 死锁与常见锁错误

### 8.1 死锁是什么

死锁（Deadlock）是多个线程互相等待对方持有的资源，导致所有相关线程都无法继续执行。

例如：

``` cpp
std::mutex mutex_A;
std::mutex mutex_B;

void ThreadA()
{
    std::lock_guard<std::mutex> lock1(mutex_A);
    std::lock_guard<std::mutex> lock2(mutex_B);
}

void ThreadB()
{
    std::lock_guard<std::mutex> lock1(mutex_B);
    std::lock_guard<std::mutex> lock2(mutex_A);
}
```

可能发生：

-   线程 A 持有 A 锁，等待 B 锁。
-   线程 B 持有 B 锁，等待 A 锁。
-   双方都无法继续。

### 8.2 解决方式一：统一加锁顺序

所有线程都先获取 A 锁，再获取 B 锁，避免相反顺序。

### 8.3 解决方式二：std::scoped_lock

C++17：

``` cpp
std::mutex mutex_A;
std::mutex mutex_B;

void Worker()
{
    std::scoped_lock lock(mutex_A, mutex_B);

    // 同时持有两把锁
}
```

`std::scoped_lock` 可以使用避免死锁的多锁获取算法。

### 8.4 常见错误

**错误一：锁范围太大**

``` cpp
void Planning()
{
    std::lock_guard<std::mutex> lock(mtx);

    // 读取数据
    // 执行耗时几百毫秒的 Hybrid A*
    // 发布路径
}
```

规划耗时期间一直持锁，可能阻塞定位和感知线程。

建议：

``` cpp
void Planning()
{
    VehicleState local_state;
    std::vector<Obstacle> local_obstacles;

    {
        std::lock_guard<std::mutex> lock(mtx);
        local_state = vehicle_state_;
        local_obstacles = obstacles_;
    }

    // 锁外执行耗时规划
    RunHybridAStar(local_state, local_obstacles);
}
```

**错误二：重复获取普通 mutex**

``` cpp
std::mutex mtx;

void Function()
{
    std::lock_guard<std::mutex> lock(mtx);
    mtx.lock(); // 错误：同一线程重复获取普通 mutex
}
```

可能导致线程等待自己释放锁。

**错误三：忘记保护读操作**

只给写线程加锁、读线程不加锁，仍然可能发生数据竞争。读写共享资源的线程必须遵守同一套同步约定。

**错误四：持锁时执行耗时操作**

例如磁盘 IO、网络请求、复杂规划、长时间等待等。应尽量缩小临界区。

------------------------------------------------------------------------

## 9. 其他常见锁类型

  类型                     特点                   适用场景
  ------------------------ ---------------------- ----------------------
  `std::mutex`             普通互斥锁             通用共享数据保护
  `std::recursive_mutex`   同一线程可以重复获取   确实存在递归加锁需求
  `std::timed_mutex`       支持限时获取锁         需要等待超时控制
  `std::shared_mutex`      多读者或单写者         读多写少的数据

### 9.1 recursive_mutex

同一个线程可以重复获取，但每次加锁必须对应解锁。不要为了掩盖不合理的锁设计而随意使用。

### 9.2 timed_mutex

``` cpp
std::timed_mutex mtx;

void Worker()
{
    if (mtx.try_lock_for(std::chrono::milliseconds(100)))
    {
        // 获取锁成功
        mtx.unlock();
    }
    else
    {
        // 100ms 内没有获取到锁
    }
}
```

### 9.3 shared_mutex

C++17：

``` cpp
#include <shared_mutex>

std::shared_mutex mtx;
VehicleState state;

// 读操作：共享锁，多个读线程可以并发持有
void Read()
{
    std::shared_lock<std::shared_mutex> lock(mtx);
    auto local_state = state;
}

// 写操作：独占锁
void Write(const VehicleState& new_state)
{
    std::unique_lock<std::shared_mutex> lock(mtx);
    state = new_state;
}
```

读写锁适合读多写少的情况，但不保证一定比普通 mutex
快，应根据实际负载测试。

------------------------------------------------------------------------

## 10. std::thread：线程创建与生命周期

### 10.1 创建线程

``` cpp
#include <thread>
#include <iostream>

void Task()
{
    std::cout << "线程正在执行\n";
}

int main()
{
    std::thread t(Task);

    t.join();

    return 0;
}
```

`std::thread t(Task)` 创建线程并开始执行 `Task()`。

### 10.2 join()

``` cpp
t.join();
```

当前线程等待目标线程执行结束。

主线程调用 `join()` 后，只有子线程结束，`join()` 才返回。

### 10.3 detach()

``` cpp
t.detach();
```

将线程与 thread 对象分离，让线程独立运行。

注意：

-   分离后不能再对原 thread 对象调用 join。
-   必须保证线程访问的对象在线程结束前一直有效。
-   程序退出时不能保证分离线程完成任务。
-   工程中通常优先采用可明确管理生命周期的 join。

### 10.4 atomic 退出标志

``` cpp
#include <atomic>
#include <thread>
#include <chrono>
#include <iostream>

std::atomic<bool> stop(false);

void Worker()
{
    while (!stop.load())
    {
        DoWork();
        std::this_thread::sleep_for(
            std::chrono::milliseconds(10));
    }

    std::cout << "线程退出\n";
}

int main()
{
    std::thread t(Worker);

    std::this_thread::sleep_for(std::chrono::seconds(1));

    stop.store(true);

    t.join();
}
```

如果线程阻塞在 `condition_variable::wait()`，仅仅设置 atomic stop
标志并不能自动唤醒它，还需要通知条件变量，例如 `cv.notify_all()`。

------------------------------------------------------------------------

## 11. Hybrid A\* / ROS 多线程中的实用设计

假设泊车节点包含：

-   定位回调：更新车辆状态。
-   感知回调：更新障碍物。
-   规划线程：等待数据、获取快照、执行 Hybrid A\*。
-   主线程：控制程序退出。

### 11.1 数据管理类示例

``` cpp
#include <mutex>
#include <condition_variable>
#include <vector>

struct VehicleState
{
    double x = 0.0;
    double y = 0.0;
    double yaw = 0.0;
    double speed = 0.0;
};

struct Obstacle
{
    double x = 0.0;
    double y = 0.0;
};

struct PlanningSnapshot
{
    VehicleState vehicle;
    std::vector<Obstacle> obstacles;
};

class PlanningData
{
public:
    // 保护车辆状态、障碍物和任务状态
    std::mutex mtx_;

    std::condition_variable cv_;

    VehicleState vehicle_state_;
    std::vector<Obstacle> obstacles_;

    bool new_data_ = false;
    bool stop_ = false;

    void UpdateVehicleState(const VehicleState& state)
    {
        {
            std::lock_guard<std::mutex> lock(mtx_);
            vehicle_state_ = state;
            new_data_ = true;
        }

        cv_.notify_one();
    }

    void UpdateObstacles(const std::vector<Obstacle>& obstacles)
    {
        {
            std::lock_guard<std::mutex> lock(mtx_);
            obstacles_ = obstacles;
            new_data_ = true;
        }

        cv_.notify_one();
    }

    bool WaitAndGetSnapshot(PlanningSnapshot& snapshot)
    {
        std::unique_lock<std::mutex> lock(mtx_);

        cv_.wait(lock, [&] {
            return new_data_ || stop_;
        });

        if (stop_)
        {
            return false;
        }

        snapshot.vehicle = vehicle_state_;
        snapshot.obstacles = obstacles_;

        new_data_ = false;

        return true;
    }

    void Stop()
    {
        {
            std::lock_guard<std::mutex> lock(mtx_);
            stop_ = true;
        }

        cv_.notify_all();
    }
};

void PlanningThread(PlanningData& data)
{
    PlanningSnapshot snapshot;

    while (data.WaitAndGetSnapshot(snapshot))
    {
        // WaitAndGetSnapshot 返回时，其内部锁已经释放。

        // 使用快照执行耗时规划，不长期占用数据锁。
        HybridAStarPlan(snapshot.vehicle, snapshot.obstacles);
    }
}
```

这是一个简化的设计示例。真实工程还要根据需求处理：

-   车辆状态和障碍物的时间戳一致性。
-   多次更新是否允许合并成一次规划触发。
-   规划执行期间新数据到来时如何处理。
-   停止时是否需要等待当前规划任务完成。
-   快照复制成本是否可以接受。

### 11.2 为什么规划时不应该一直持锁

不推荐：

``` cpp
void Planning()
{
    std::lock_guard<std::mutex> lock(mtx_);

    // 获取车辆状态
    // 获取障碍物
    // 执行 Hybrid A*
    // 碰撞检测
    // 搜索节点
    // 生成路径
}
```

因为规划耗时期间，定位和感知线程可能无法更新数据。

推荐：

``` cpp
PlanningSnapshot snapshot;

{
    std::lock_guard<std::mutex> lock(mtx_);

    snapshot.vehicle = vehicle_state_;
    snapshot.obstacles = obstacles_;
}

// 锁已经释放
HybridAStarPlan(snapshot.vehicle, snapshot.obstacles);
```

核心思想：**锁内只做必要的共享数据访问，锁外做耗时计算。**

### 11.3 哪些数据需要加锁

  数据               是否需要锁                   判断依据
  ------------------ ---------------------------- --------------------
  车辆状态           通常需要                     回调和规划线程共享
  障碍物 vector      通常需要                     感知更新、规划读取
  `open_set_`        视情况                       多线程共享才需要
  `close_set_`       视情况                       多线程共享才需要
  规划线程局部节点   通常不需要                   只由该线程访问
  退出标志           atomic 或 mutex              需要跨线程同步
  新数据通知状态     mutex + condition_variable   等待和通知需要协调

不要为了"线程安全"而给所有变量都加锁。首先确认是否存在跨线程共享访问，再选择合适的同步机制。

------------------------------------------------------------------------

## 12. 核心知识点总表

  -----------------------------------------------------------------------------------------
  模块                        主要作用                常见接口
  --------------------------- ----------------------- -------------------------------------
  `std::thread`               创建和管理线程          `join()`、`detach()`

  `std::mutex`                互斥保护共享资源        `lock()`、`unlock()`

  `std::lock_guard`           作用域内自动加锁解锁    构造、析构

  `std::unique_lock`          灵活管理锁              `lock()`、`unlock()`、`owns_lock()`

  `std::condition_variable`   线程等待和唤醒          `wait()`、`wait_for()`

  `notify_one()`              通知一个等待线程        `cv.notify_one()`

  `notify_all()`              通知所有等待线程        `cv.notify_all()`

  `std::atomic`               原子状态与计数操作      `load()`、`store()`、`fetch_add()`

  CAS                         原子比较并交换          `compare_exchange_weak/strong()`

  `std::shared_mutex`         多读者、单写者          `shared_lock`、`unique_lock`

  `std::scoped_lock`          同时获取多把锁          `std::scoped_lock lock(m1, m2)`
  -----------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 13. 最重要的理解与记忆

### 13.1 四个核心问题

**问题一：为什么 `counter++` 需要锁？**

因为普通 `counter++`
是读---改---写过程，不是天然原子操作。多个线程并发执行会发生数据竞争。

**问题二：为什么 lock_guard 能自动解锁？**

因为它采用 RAII。对象离开作用域时析构，析构函数释放锁。

**问题三：为什么 condition_variable::wait() 使用 unique_lock？**

因为等待时需要释放 mutex，唤醒后需要重新获取 mutex。`unique_lock`
支持这种锁状态管理，而 `lock_guard` 不支持主动解锁。

**问题四：为什么 wait() 必须判断条件？**

因为可能虚假唤醒，多个线程可能竞争同一份数据，通知也不等于条件一定成立。应使用
`wait(lock, predicate)`，其逻辑等价于
`while (!predicate()) wait(lock)`。

### 13.2 最重要的四句话

1.  `mutex` 解决多个线程访问共享资源时的互斥问题。
2.  `condition_variable` 解决线程等待和通知问题。
3.  `notify_one()` 唤醒一个等待线程，`notify_all()`
    通知所有等待线程；被唤醒的线程仍然需要竞争锁并检查条件。
4.  `atomic`
    保证特定原子操作的安全性，但不能自动保证多个变量、容器和复杂业务逻辑的一致性。

### 13.3 工程实践原则

-   先识别共享资源，再决定是否需要锁。
-   同一共享资源的读写必须遵守一致的同步规则。
-   简单状态标志、独立计数器可以考虑 atomic。
-   多变量一致性、容器读写、复杂业务逻辑优先考虑 mutex。
-   简单临界区使用 `lock_guard`。
-   条件变量等待、需要主动解锁时使用 `unique_lock`。
-   `wait()` 使用谓词版本，避免虚假唤醒和条件竞争。
-   新增单条任务通常考虑 `notify_one()`。
-   退出广播、全局状态变化通常考虑 `notify_all()`。
-   缩小临界区，避免持锁执行耗时规划、网络 IO 或磁盘 IO。
-   多把锁统一获取顺序，或使用 `std::scoped_lock` 避免死锁。
-   线程退出时先通知，再通过 `join()` 等待线程结束。
-   不要认为 atomic 一定比 mutex 快，也不要认为 atomic 一定是
    lock-free。

------------------------------------------------------------------------

## 14. 常用头文件

``` cpp
#include <thread>              // std::thread
#include <mutex>               // mutex、lock_guard、unique_lock
#include <condition_variable>  // condition_variable
#include <atomic>              // atomic
#include <shared_mutex>        // shared_mutex、shared_lock（C++17）
#include <queue>               // queue
#include <vector>              // vector
#include <chrono>              // 时间与超时
#include <iostream>            // 输入输出
```

版本提示：

-   `std::thread`、`std::mutex`、`std::condition_variable`、`std::atomic`：C++11。
-   `std::scoped_lock`、`std::shared_mutex`：C++17。
-   `std::atomic::wait()` / `notify_one()` / `notify_all()`：C++20。

------------------------------------------------------------------------

## 15. 推荐学习顺序

1.  `std::thread`：创建线程、`join()`、`detach()`。
2.  `std::mutex`：理解共享资源、临界区和数据竞争。
3.  `lock_guard`：掌握 RAII 自动加锁解锁。
4.  `unique_lock`：掌握主动解锁、重新加锁和延迟加锁。
5.  `condition_variable`：理解阻塞等待、虚假唤醒和谓词。
6.  `notify_one()` / `notify_all()`：理解单线程通知和广播通知。
7.  `atomic`：理解原子操作、CAS 和适用边界。
8.  死锁与数据快照：将同步机制用于实际 ROS 节点和规划模块。

**最终记忆：锁保护数据，条件变量协调等待，atomic 处理简单原子状态，join
管理线程生命周期。**
