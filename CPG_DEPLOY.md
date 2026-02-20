# CPG-RL Policy 部署说明

在原有框架基础上集成了 CPG-RL（Central Pattern Generator + RL）单层策略。

---

## 编译

每次修改 C++ 文件（`low_level_ctrl.cpp`）后需要重新编译；Python 脚本使用 `--symlink-install` 无需重编译。

```bash
# 1. Source ROS2 环境（Humble 示例，Foxy 同理）
source /opt/ros/humble/setup.bash

# 2. Source unitree_ros2（必须在编译前执行，路径按实际安装位置）
source ~/unitree_ros2/install/setup.bash

# 3. 进入 workspace 根目录编译
cd /home/tumi6/Repo/Deploy-an-RL-policy-on-the-Unitree-Go2-robot
colcon build --symlink-install

# 4. Source 编译结果
source install/setup.bash
```

> 每次开新终端都需要重新执行 step 1、2、4，或将其加入 `~/.bashrc`。

---

## 相对原版的修改

| 文件 | 修改内容 |
|------|---------|
| `scripts/mujoco_simulator.py` | XML 改为 `go2.xml`；timestep `0.005→0.001`；kp `30→100`，kd `0.75→2.0`；新增 `/mujoco/vel`、`/mujoco/height` 发布；启用 `/mujoco/force`（含 `site_xmat` 坐标变换）；移除未使用的 XboxController |
| `scripts/xbox_command.py` | 新增 `jump_pressed()`（X键）、`gait_pressed()`（Y键）方法；`max_speed` 1→2 |
| `configs/go2_cpg.yaml` | 新建：68-dim obs，16-dim actions，`policy_1.pt` |
| `scripts/cpg_rl.py` | 新建：CPG 振荡器 + IK（EPFL BioRob MIT 协议） |
| `scripts/rl_policy_cpg.py` | 新建：CPG-RL 推理节点（68-dim obs → 16 CPG params → IK → 12 joints） |
| `resources/policies/policy_1.pt` | 新增：CPG-RL Low-Level 策略权重 |

> 原有 `rl_policy.py` 及其 270-dim 配置不受影响，但 `mujoco_simulator.py` 已切换至 `go2.xml`，如需运行旧策略的仿真需注意 XML 差异。

---

## 仿真部署（4个节点）

```bash
# Terminal 1
ros2 run joy joy_node

# Terminal 2
ros2 run deploy_rl_policy mujoco_simulator.py

# Terminal 3
ros2 run deploy_rl_policy low_level_ctrl --ros-args -p is_simulation:=true

# Terminal 4
ros2 run deploy_rl_policy rl_policy_cpg.py --is_simulation True
```


---

## 实机部署（3个节点）

**部署前必须关闭机器人运动服务（Sport Mode）！**

```bash
# Terminal 1
ros2 run joy joy_node

# Terminal 2
ros2 run deploy_rl_policy low_level_ctrl --ros-args -p is_simulation:=false

# Terminal 3
ros2 run deploy_rl_policy rl_policy_cpg.py --is_simulation False
```

---

## 控制逻辑

状态机由 `low_level_ctrl`（C++ 节点）驱动，`rl_policy_cpg.py` 始终在后台推理并向 `/rl/target_pos` 发布位置命令，`low_level_ctrl` 仅在进入策略模式后才将该命令转发给电机。

```
初始（未控制）→ [自动] 趴下 → [B键] 站起 → [LB+RB] 策略模式
                                ↑            |
                                └────[A键]───┘
```

### 手柄按键

| 按键 | 触发条件 | 功能 |
|------|---------|------|
| **B** | 趴下状态 | → 站起 |
| **A** | 站立状态 | → 趴下 |
| **LB + RB**（同时按一次） | 站立状态 | 进入策略模式（一次激活，持续保持直到按 A） |
| **LB + RB**（持续按住） | 策略模式中 | 读取左摇杆速度命令；松开后速度渐减至零（策略继续运行） |
| **左摇杆** | LB+RB 按住时 | 前进/侧移（最大 2 m/s） |
| **右摇杆** | LB+RB 按住时 | 偏航旋转 |
| **Y** | 策略模式中 | 循环切换步态 ID（0→1→2→3→0） |
| **X** | 策略模式中，四脚接地 | 触发跳跃信号（~500ms 后自动复位） |
| **LT + RT**（同时完全按下） | 任意 | 退出所有节点（low_level_ctrl + rl_policy_cpg） |

---

## 注意事项

1. **joy_node 设备**：默认读取 `/dev/input/js0`，手柄未识别时指定设备：
   ```bash
   ros2 run joy joy_node --ros-args -p dev:=/dev/input/js1
   ```

2. **跳跃条件（仿真）**：需四脚同时接触地面（各脚 Z 轴力 < -30N）才响应 X 键

3. **实机跳跃**：无 `/mujoco/force` 话题，`force_contact` 默认 `True`，X 键直接触发跳跃信号

4. **策略频率**：CPG 每 1ms 积分，RL 推理每 10ms（`count%10==0`），`low_level_ctrl` 状态机 5ms 周期（200Hz）

5. **实机 kp/kd**：`low_level_ctrl` 的 `run_policy()` 固定 kp=50，kd=1；与仿真器的 kp=100，kd=2 不同，真机上较柔软
