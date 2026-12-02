# Unitree G1 只读里程计 Dora 节点

本模块将显式配置的 SDK2 状态样本或合成 JSONL 回放转换为仓库现有的扁平 `OdomMessage`，通过原生 Dora 1.1 C API 输出。数据流不依赖 ROS、ROS 2 bridge 或 TF，不包含底盘运动控制接口。

官方 SDK 的共享 `unitree_go::msg::dds_::SportModeState_` 数据字段已经核对；G1 的候选 `rt/odommodestate` topic/type 绑定、速度参考系、机体基准点、gyro 参考系和源时钟 epoch 仍需结合实际固件确认。`config/sdk2.yaml` 的 `unknown` 速度参考系和空网卡是有意保留的拒绝启动值，不能作为可直接连接机器人的默认配置。

详细契约、官方来源及证据边界见 [G1 里程计接入说明](../../../doc/g1_odometry.md)。

## 独立编译

以下命令从仓库根目录执行，输出目录与 `apps/g1_odometry*.yml` 的二进制路径一致。需要 C++17、CMake、nlohmann_json、yaml-cpp、OpenSSL、线程库，以及与运行时匹配的原生 Dora 1.1 C SDK。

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

如果 Dora SDK 位于其他目录，替换 `DORA_INCLUDE_DIR` 和 `DORA_NODE_API_LIB`。前者必须包含 `node_api.h`，后者必须指向实际 C API 库文件。只编译适配器及其单元测试时可用独立目录并设置 `-DBUILD_G1_DORA_NODE=OFF`，此时不构建 Dora 节点或 YAML 配置测试。

启用 SDK2 接收源时，在上述配置命令中将开关改为以下值，再重新编译：

```bash
  -DG1_WITH_UNITREE_SDK2=ON \
  -DUNITREE_SDK2_ROOT=/absolute/path/to/unitree-sdk2-install
```

`UNITREE_SDK2_ROOT` 指向官方 SDK2 的**安装前缀**，其中应存在 `lib/cmake/unitree_sdk2/unitree_sdk2Config.cmake`。使用官方仓库 `unitreerobotics/unitree_sdk2` 的固定提交 `b7fec6020eb93d4c059a6edf19905e12a75a8d3d`；安装前缀中的架构和编译依赖需与运行平台一致。启用此构建选项本身不会连接机器人。

## 合成回放

从仓库根目录运行：

```bash
dora run apps/g1_odometry_replay.yml --stop-after 2s
```

该数据流使用 `config/replay.yaml` 和 `examples/odometry.jsonl`，不初始化 DDS。记录节点将收到的里程计打印为 JSONL；`status` 打印到 stderr。可设置 `ODOMETRY_LOG_FILE`，让记录节点同时写入该路径。文件读取完后，状态变为 `eof`，不会循环回放；上述命令在两秒后停止全部节点。也可省略 `--stop-after`，使用 Ctrl-C 停止。

样例和回放输出均标为合成数据，只能用于检查消息转换、Dora 节点间传输及接收解析，不能作为 G1 实机里程计验证证据。

## 输入输出与配置

| 项目 | 内容 |
| --- | --- |
| 输入 `tick` | 示例为 `dora/timer/millis/50`，在 Dora 事件线程读取最新样本 |
| 输出 `Odometry` | 扁平 JSON：`header`、`child_frame_id`、`pose`、`twist`，附加 `metadata` |
| 输出 `status` | `waiting`、`valid`、`invalid`、`stale`、`eof`、`stopped` 等状态变化 |
| 配置入口 | `--config FILE`；没有命令行参数时使用 `G1_ODOMETRY_CONFIG_FILE` |
| 回放路径 | `replay.file` 相对 YAML 配置文件所在目录解析 |

`velocity_frame` 必须显式为 `body` 或 `odom`。`odom` 表示输入线速度在父坐标系，适配器用归一化姿态的逆旋转转为子坐标系；`body` 表示输入已经在子坐标系。角速度向量直接写入子坐标系 twist；启用真实输入前必须确认 gyro 对应关系，当前没有自动识别、外参标定或 gyro 坐标变换。

源时间戳在同一次节点运行中必须严格递增；重复或倒序样本会被拒绝。固件重启导致源时间戳回退时，需重启本节点以建立新的时间序列。

`apps/g1_odometry.yml` 是 SDK2 接收数据流入口。确认实际 topic/type、坐标语义并显式填写网卡后才能使用；不应将 `unknown` 改成猜测值来绕过配置校验。代码只创建 `ChannelSubscriber`，不创建 SDK publisher，也不调用 `LocoClient`、运动服务切换或其他控制 API。

本项目测试入口为 [tests/g1_odometry](../../../tests/g1_odometry/README.md)。原始离线执行记录在本地 `tests/g1_odometry/2026-12-01/` 留存，本次代码 PR 不包含该目录，后续另行归档。实际结论以原始日志和输入输出为准；真实 G1 验证尚未开展。
