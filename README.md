# SUMO Agent Harness + LoRA 毕业设计

本仓库用于实现基于 SUMO 的多路口交通信号控制 Agent Harness、教师示范生成、LoRA 学生模型训练与评测。

## 当前阶段

- SUMO 1.27.0 已安装在本机。
- Python/TraCI 环境检查及路线规划见 `毕设方向梳理_SUMO_Agent_Harness_LoRA.md`。
- 训练依赖和云端 GPU 环境将在仿真闭环跑通后单独配置。

## 目录规划

- `configs/`：实验配置、随机种子和流量参数
- `sumo_networks/`：网络定义及数据获取说明
- `src/`：仿真接口、控制器、Harness、数据、训练和评测代码
- `tests/`：接口与指标检查
- `data/`：实验数据（按来源和许可决定是否提交）
- `outputs/`：运行结果、模型 adapter 和日志（默认忽略）

## 安全约定

- API 密钥保存在本机或云端环境变量中，不写入代码、配置提交或论文。
- 模型权重、生成输出和大型实验数据不直接提交到 Git。
- 提交前检查 `git status`，确认没有密钥、私人数据或超大文件。
