# F-03.3 G1 里程计离线测试

对应功能说明：[doc/g1_odometry.md](../../doc/g1_odometry.md)。

## 已有记录

| 记录 | 环境与范围 | 原始记录状态 |
| --- | --- | --- |
| 2026-12-01 | demo Ubuntu、Dora 1.1.0、官方 SDK2；合成数据离线测试 | 本地留存，本次代码 PR 不包含，后续另行归档 |

原始记录包括构建日志、Dora 运行日志、下游接收 JSONL、输入/输出用例、配置快照和校验清单，本地路径为 `tests/g1_odometry/2026-12-01/`。本次只提交测试说明，不提供指向未提交记录的链接。保留原执行文件，不将文档整理或复制计为新的运行。

## 从仓库根目录复现

先按技术说明设置原生 Dora C SDK 和可选 Unitree SDK2 路径并编译，再执行：

```bash
ctest --test-dir build/modules/chassis/unitree_g1_dora_node --output-on-failure
mkdir -p /tmp/g1-f033-evidence
dora run apps/g1_odometry_replay.yml --stop-after 2s \
  --env ODOMETRY_LOG_FILE=/tmp/g1-f033-evidence/received-odometry.jsonl
```

复现命令不是原执行命令的逐字转录；当时的 argv、环境入口和返回结果以记录目录中的原始脚本、日志和 summary 为准。验收不能只看退出码，还需核对下游收到的消息及其 synthetic_offline 标识。

## 与参考 PR 的对应

目录分工参照 [dorobot2 PR #20](https://github.com/dorobot-org/dorobot2/pull/20/changes)：本项目沿用既有 doc/ 放文档、tests/ 放测试材料，任务记录另有关联的 [pilot-1 PR #145](https://github.com/dorarobotics-dev/pilot-1/pull/145)。本次只做当前 DORA_NAV 项目的本地材料归位；没有创建或提交任务仓库记录。
