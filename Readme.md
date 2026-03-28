下面是一个为你的工程 **MissionCore（ROS Noetic + PX4 + BT行为树）** 设计的 Markdown 规划文档，遵循你的要求：

* 使用 C++11
* 尽量避免继承
* 使用模板 / auto / 智能指针
* 不依赖 BehaviorTree.CPP（自实现轻量 BT）

---

# 📦 MissionCore 项目规划文档

## 1. 项目目标

MissionCore 是一个基于 ROS Noetic 的任务调度框架，用于控制 PX4 飞控执行复杂任务流程。
核心特点：

* 使用 **轻量级行为树（Behavior Tree）** 管理任务逻辑
* 不依赖第三方 BT 库（如 BehaviorTree.CPP）
* 高可读性 + 可扩展性
* 面向任务组合（Mission-oriented）

---

## 2. 总体架构

```
MissionCore
├── core/               # 行为树核心实现
├── nodes/              # 行为节点（Action / Condition）
├── missions/           # 任务定义（组合BT）
├── interfaces/         # ROS/PX4接口封装
├── utils/              # 工具类
└── main.cpp            # 入口
```

---

## 3. 行为树设计（核心）

### 3.1 节点状态

```cpp
enum class NodeStatus {
    SUCCESS,
    FAILURE,
    RUNNING
};
```

---

### 3.2 基础节点结构（无继承设计）

采用 **函数式节点设计**，避免复杂继承：

```cpp
struct BTNode {
    std::function<NodeStatus()> tick;
};
```

---

### 3.3 控制节点（组合节点）

#### Sequence（顺序执行）

```cpp
inline BTNode Sequence(std::vector<BTNode> children) {
    return BTNode{
        [children]() mutable -> NodeStatus {
            for (auto& child : children) {
                auto status = child.tick();
                if (status != NodeStatus::SUCCESS) {
                    return status;
                }
            }
            return NodeStatus::SUCCESS;
        }
    };
}
```

---

#### Selector（选择器）

```cpp
inline BTNode Selector(std::vector<BTNode> children) {
    return BTNode{
        [children]() mutable -> NodeStatus {
            for (auto& child : children) {
                auto status = child.tick();
                if (status != NodeStatus::FAILURE) {
                    return status;
                }
            }
            return NodeStatus::FAILURE;
        }
    };
}
```

---

### 3.4 Decorator（修饰节点）

#### Repeat

```cpp
inline BTNode Repeat(BTNode child, int times) {
    return BTNode{
        [child, times]() mutable -> NodeStatus {
            for (int i = 0; i < times; ++i) {
                if (child.tick() != NodeStatus::SUCCESS) {
                    return NodeStatus::FAILURE;
                }
            }
            return NodeStatus::SUCCESS;
        }
    };
}
```

---

## 4. 行为节点设计（Action / Condition）

### 4.1 Action 示例（起飞）

```cpp
inline BTNode TakeoffAction() {
    return BTNode{
        []() -> NodeStatus {
            // 调用PX4接口
            // if (takeoff success)
            return NodeStatus::SUCCESS;
        }
    };
}
```

---

### 4.2 Condition 示例（是否已解锁）

```cpp
inline BTNode IsArmed() {
    return BTNode{
        []() -> NodeStatus {
            // if (armed)
            return NodeStatus::SUCCESS;
        }
    };
}
```

---

## 5. PX4 / ROS 接口层

### 5.1 设计目标

* 解耦任务逻辑与通信
* 提供统一接口

---

### 5.2 示例接口类（尽量轻量）

```cpp
struct PX4Interface {
    ros::NodeHandle nh;

    bool arm();
    bool takeoff(float height);
    bool land();

    bool isArmed();
    bool isInAir();
};
```

建议使用：

```cpp
using PX4Ptr = std::shared_ptr<PX4Interface>;
```

---

## 6. Mission 设计

### 6.1 Mission = 行为树组合

```cpp
inline BTNode SimpleMission(PX4Ptr px4) {
    return Sequence({
        BTNode{[px4]() {
            return px4->arm() ? NodeStatus::SUCCESS : NodeStatus::FAILURE;
        }},
        TakeoffAction(),
        // 其他任务
    });
}
```

---

### 6.2 Mission 管理器

```cpp
struct MissionRunner {
    BTNode root;

    void tick() {
        root.tick();
    }
};
```

---

## 7. 主程序

```cpp
int main(int argc, char** argv) {
    ros::init(argc, argv, "mission_core");

    auto px4 = std::make_shared<PX4Interface>();

    auto mission = SimpleMission(px4);

    MissionRunner runner{mission};

    ros::Rate rate(10);
    while (ros::ok()) {
        runner.tick();
        ros::spinOnce();
        rate.sleep();
    }

    return 0;
}
```

---

## 8. 关键设计原则

### 8.1 无继承 / 低复杂度

* 使用 `struct + std::function`
* 避免虚函数
* 行为通过组合实现

---

### 8.2 数据驱动

建议增加：

```cpp
struct Context {
    PX4Ptr px4;
    // 状态缓存
};
```

节点通过 capture context：

```cpp
[ctx]() { ... }
```

---

### 8.3 可扩展性

未来可扩展：

* Blackboard（共享数据）
* 并行节点（Parallel）
* 超时控制
* 动态任务加载

---

## 9. 后续优化方向

* ⏱ Tick 频率控制（不同节点不同频率）
* 🧠 Blackboard 数据共享
* 📊 状态可视化（Rviz / Web）
* 🔁 异步 Action（线程 / future）
* 🧪 单元测试（gtest）

---

## 10. 总结

该框架的核心思想：

👉 用 **函数式组合** 替代复杂继承
👉 用 **最小行为树实现** 替代重型库
👉 专注 **任务逻辑清晰 + PX4控制稳定**

---

如果你下一步需要，我可以帮你继续细化：

* ✔ 完整 ROS package 结构（CMakeLists + package.xml）
* ✔ MAVROS / PX4 实际控制代码
* ✔ 带 Blackboard 的升级版 BT
* ✔ 并行节点 / 异步任务实现

直接说你要哪一部分 👍
