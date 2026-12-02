# G1 里程计接入纯 Dora 数据流

`modules/chassis/unitree_g1_dora_node` 提供接收、转换和转发节点；`odometry_logger_dora_node` 提供独立接收解析节点。两者通过原生 Dora 1.1 C API 交换 JSON，不依赖 ROS、ROS 2 bridge、ROS 消息生成或 TF。

该模块不计算 SLAM 或新的里程计估计。它接收已有结果，校验样本并映射为仓库现有消息。SDK2 路径只有订阅，没有 publisher、`LocoClient`、运动指令、控制权切换或运动服务释放操作。

## 官方来源与已知边界

SDK 来源固定为 [Unitree 官方 unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2)，提交 [b7fec6020eb93d4c059a6edf19905e12a75a8d3d](https://github.com/unitreerobotics/unitree_sdk2/commit/b7fec6020eb93d4c059a6edf19905e12a75a8d3d)。本模块不从其他本地 G1 工程取得 SDK 或接口定义。

| 内容 | 当前依据与范围 |
| --- | --- |
| 共享 `unitree_go::msg::dds_::SportModeState_` | [官方字段定义](https://github.com/unitreerobotics/unitree_sdk2/blob/b7fec6020eb93d4c059a6edf19905e12a75a8d3d/include/unitree/idl/go2/SportModeState_.hpp)包含 `stamp`、`position[3]`、`velocity[3]`、`imu_state` 等字段；这是本模块编译使用的 schema |
| `unitree_hg::msg::dds_::SportModeState_` | [官方 HG 定义](https://github.com/unitreerobotics/unitree_sdk2/blob/b7fec6020eb93d4c059a6edf19905e12a75a8d3d/include/unitree/idl/hg/SportModeState_.hpp)只有 `fsm_id`、`fsm_mode`、`task_id`、`task_time`，不能用来读取本模块所需的位姿和速度 |
| quaternion 顺序 | 适配器输入约定为 `w,x,y,z`；[官方 G1 LowState 代码](https://github.com/unitreerobotics/unitree_sdk2/blob/b7fec6020eb93d4c059a6edf19905e12a75a8d3d/include/unitree/robot/g1/common/terminations.hpp)也按此顺序构造 Eigen quaternion。这不能单独证明候选 odometry topic 在所有 G1 固件上的姿态语义 |
| 源 stamp 结构 | [官方 TimeSpec 定义](https://github.com/unitreerobotics/unitree_sdk2/blob/b7fec6020eb93d4c059a6edf19905e12a75a8d3d/include/unitree/idl/go2/TimeSpec_.hpp)为 `int32 sec` 与 `uint32 nanosec`，未在类型中声明 epoch 或时钟同步方式 |
| G1 odometer 文档入口 | [官方 Odometer Service Interface](https://support.unitree.com/home/en/G1_developer/odometer_service_interface)是后续现场核对入口；本次不以无法读取的网页内容或用户 issue 代替官方接口证据 |

`rt/odommodestate` 与上述共享 schema 的 G1 实机绑定、发布可用性、线速度参考系、位置对应的机体基准点、gyro 参考系，以及源时钟 epoch，均尚未实机确认。Go2 示例或相同字段名称不能自动证明 G1 具有相同语义。`g1_odom`、`g1_base` 是本模块可配置的帧名称，不代表已经核实它们等于某个 G1 URDF 的 `pelvis` 或 `base_link`。

因此，随附 `config/sdk2.yaml` 使用候选 topic、`velocity_frame: unknown` 和空 `network_interface`。配置加载会拒绝这些未填写值，在确认接口之前不会建立 SDK2 订阅并发布里程计。只有在取得实际固件的接口依据后，才应显式填写网卡并选择 `body` 或 `odom`；选择配置值不等于完成实机验证。

## 数据流与线程边界

```text
官方 SDK2 ChannelSubscriber ──> 单槽最新 Sample ──> Dora tick / 校验转换 ──> Odometry
合成 JSONL 回放 ──────────────────────────────────────┘                   └─> status
                                                                         │
                                                    odometry_logger <────┘
```

SDK 回调只复制原始字段并捕获主机接收时钟，不执行 Dora API、JSON 序列化或磁盘操作。SDK 接收队列和应用收件箱均有界；每个 tick 只消费最新样本，不能用此路径保证记录全部 SDK 样本。新的无效样本也会覆盖旧样本，避免保留旧的有效位姿来掩盖当前输入错误。

回调异常会锁存失败状态并清除待消费样本，主线程读取时报告错误。停止时先关闭收件箱并清除样本，再在收件箱锁外关闭 channel。回调捕获共享收件箱，不捕获节点对象指针。

## 消息与坐标约定

输出使用 `msg/nav_msgs/odom_message.hpp` 定义的扁平 `OdomMessage`。`pose.position` 和 `pose.orientation` 直接位于 `pose` 下；没有额外 `pose.pose` 或 covariance 包装。示例结构如下，数值仅用于说明格式：

```json
{
  "header": {
    "stamp": {"sec": 1700000000, "nanosec": 0},
    "frame_id": "g1_odom",
    "seq": 0
  },
  "child_frame_id": "g1_base",
  "pose": {
    "position": {"x": 1.0, "y": 2.0, "z": 0.8},
    "orientation": {"x": 0.0, "y": 0.0, "z": 0.0, "w": 1.0}
  },
  "twist": {
    "linear": {"x": 0.2, "y": 0.0, "z": 0.0},
    "angular": {"x": 0.0, "y": 0.0, "z": 0.0}
  },
  "metadata": {
    "source_stamp": {"sec": 123, "nanosec": 0},
    "source_clock_domain": "unknown",
    "header_stamp_role": "host_receive_unix",
    "validation_scope": "synthetic_offline"
  }
}
```

| 输入字段 | 输出映射与要求 |
| --- | --- |
| `position[3]` | `pose.position.x/y/z`；调用方应确认它表示父坐标系下指定机体基准点的位置，单位为 m；不做基准点平移或单位换算 |
| `imu_state.quaternion[4]` | 输入约定 `w,x,y,z`，输出命名字段 `x,y,z,w`；要求表示子坐标系到父坐标系的姿态 |
| `velocity[3]` | `velocity_frame: body` 时直接进入 `twist.linear`；为 `odom` 时用姿态的逆旋转转换到子坐标系；输入单位应为 m/s |
| `imu_state.gyroscope[3]` | 三轴完整复制为 `twist.angular`，不以 `yaw_speed` 替代；输入必须已对应子坐标系，单位应为 rad/s |

当前没有 gyro frame 配置、gyro 外参变换或机体基准点转换。需要在部署时确认这些关系，不能仅凭线速度的 `velocity_frame` 配置推断其他字段。适配器要求 quaternion 有限、非零且模长与 1 的差不超过 `0.01`，通过后归一化；非有限向量、错误维度和无效时间分量会被拒绝。

## 时间与有效性

`header.stamp` 使用主机接收时的 Unix 时间，角色由 `metadata.header_stamp_role: host_receive_unix` 标明。SDK 的 `stamp.sec/nanosec` 原样保存在 `metadata.source_stamp`，`source_clock_domain` 保持 `unknown`。不将源 stamp 假定为 Unix 时间，不把机器人启动计时转换为 epoch，也不根据两个不同钟域直接计算传输延迟。

样本年龄只使用主机 monotonic 接收时钟。默认 `sample_timeout_s: 0.5`；超过限制、到达时间在当前 monotonic 时间之后或时间值无效的样本不发布。源 stamp 在同一次节点运行中必须严格递增：重复和倒序均被拒绝，不能靠刷新主机接收时间将冻结的源时间伪装为新数据。固件重启或源时钟归零后需重启本节点，建立新的源时间序列。

无新鲜数据时通过 `status` 报告等待、无效或过期等情况，不持续重发旧里程计。`status.contract_verified_on_g1` 保持 `false`；SDK2 输出的 `validation_scope` 为 `live_sdk2_unverified`，这个名称不代表该次运行已经连接或验证了真实 G1。

## 编译和运行

从仓库根目录独立编译模块，可以避免配置整个导航栈。默认回放构建不需要 Unitree SDK2：

```bash
cmake -S modules/chassis/unitree_g1_dora_node \
  -B build/modules/chassis/unitree_g1_dora_node \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_G1_DORA_NODE=ON \
  -DBUILD_TESTING=ON \
  -DG1_WITH_UNITREE_SDK2=OFF \
  -DDORA_INCLUDE_DIR="$PWD/third_party/dora/include" \
  -DDORA_NODE_API_LIB="$PWD/third_party/dora/lib/libdora_node_api_c.a"
cmake --build build/modules/chassis/unitree_g1_dora_node --parallel
ctest --test-dir build/modules/chassis/unitree_g1_dora_node --output-on-failure
```

需要 C++17、CMake、nlohmann_json、yaml-cpp、OpenSSL、线程库和原生 Dora 1.1 C SDK。Dora SDK 路径可以替换：`DORA_INCLUDE_DIR` 内必须存在 `node_api.h`，`DORA_NODE_API_LIB` 必须是实际 C API 库文件。

SDK2 构建在同一配置命令中使用 `-DG1_WITH_UNITREE_SDK2=ON` 和 `-DUNITREE_SDK2_ROOT=/absolute/path/to/unitree-sdk2-install`。后者为上述官方提交的安装前缀，需包含 `lib/cmake/unitree_sdk2/unitree_sdk2Config.cmake`；它不是 SDK 源码目录。构建选项只增加接收源，运行 `source: replay` 时仍不会初始化 DDS。

合成回放命令：

```bash
dora run apps/g1_odometry_replay.yml --stop-after 2s
```

该数据流向 `g1_odometry_dora_node` 发送 50 ms tick，把 `Odometry/status` 连接到 `odometry_logger_dora_node`。默认 JSONL 文件有两条合成样本，按 `replay.period_s: 0.1` 消费；相对路径基于 YAML 文件所在目录。EOF 后保持 `eof` 状态，不循环回放；上述命令在两秒后停止，也可省略 `--stop-after` 并使用 Ctrl-C。`ODOMETRY_LOG_FILE` 可为记录节点指定额外的接收 JSONL 输出文件。

SDK2 接收入口为 `apps/g1_odometry.yml`，它引用 `config/sdk2.yaml`。其网卡名应为实际 NIC 名称，`sdk2.domain_id` 配置范围为 `0..232`。随附配置会被拒绝，直到部署者明确填入所需字段并确认接口语义。节点只接受 `--config FILE`，或在没有命令行参数时读取 `G1_ODOMETRY_CONFIG_FILE`。

## 验证证据

合成 JSONL 回放用于检查解析、数值映射、错误拒绝、时间规则和真实 Dora 节点之间的传输。`ReadReplaySample` 将其明确标记为 `synthetic_offline`；回放格式约定 gyro 已在 body/child 坐标系。这些输入不来自 G1 录制，不能说明候选 DDS topic 在 G1 上存在，也不能证明机器人固件的坐标、时钟或运动学语义。

本项目测试入口为 [tests/g1_odometry/README.md](../tests/g1_odometry/README.md)。2026-12-01 的原始构建日志、输入输出与配置快照保留在本地，本次代码 PR 不包含这些原始记录，后续另行归档。该次验证使用合成输入，未开展真实 G1 验证。

可复现的接收证据命令（文件由下游记录节点写入）：

```bash
mkdir -p /tmp/g1-f033-evidence
dora run apps/g1_odometry_replay.yml --stop-after 2s \
  --env ODOMETRY_LOG_FILE=/tmp/g1-f033-evidence/received-odometry.jsonl
cat /tmp/g1-f033-evidence/received-odometry.jsonl
```

原始执行命令、配置、构建日志、接收 JSONL 和实际结论在本地 `tests/g1_odometry/2026-12-01/` 留存，本次代码 PR 不包含该目录。新的验证应使用新的记录目录，并保留失败结果；不能将资料整理计为重新运行。

## 数据流输入输出与配置索引

| 位置 | 接口或配置 | 用途 |
| --- | --- | --- |
| Dora 输入 | `tick: dora/timer/millis/50` | 在事件线程消费最新一条样本 |
| 节点输出 | `Odometry` | 现有扁平 OdomMessage：header、child_frame_id、pose、twist及metadata |
| 节点输出 | `status` | 等待、有效、无效、过期、EOF、停止状态及计数 |
| 下游输入 | `odometry_logger/Odometry`、`odometry_logger/status` | 解析并记录接收到的消息 |
| 回放配置 | `modules/chassis/unitree_g1_dora_node/config/replay.yaml` | 合成数据、body速度、g1_odom/g1_base、0.1s回放周期、0.5s超时 |
| SDK2配置 | `modules/chassis/unitree_g1_dora_node/config/sdk2.yaml` | 显式指定topic、网卡、domain、速度参考系；随附值尚未填写完整 |
| 数据流 | `apps/g1_odometry_replay.yml`、`apps/g1_odometry.yml` | 分别选择回放与SDK2输入 |

节点配置入口为 `--config FILE`，未给命令行参数时读取 `G1_ODOMETRY_CONFIG_FILE`。`replay.file` 相对配置文件所在目录解析。

目录分工参照 [dorobot2 PR #20](https://github.com/dorobot-org/dorobot2/pull/20/changes)：产品说明沿用本仓库已有的 `doc/`，项目测试材料在 `tests/`。该示例另外通过 [pilot-1 PR #145](https://github.com/dorarobotics-dev/pilot-1/pull/145) 登记任务证据。当前只完成 DORA_NAV 项目内整理；按任务规则向 pilot-1 登记记录是后续独立的提交动作，尚未执行。
