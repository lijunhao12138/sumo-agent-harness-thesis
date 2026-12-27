# 毕业设计方向梳理：SUMO 交通智能体 Harness 与 LoRA

## 先给结论

根据导师的说法，以及你文件夹里的城市智能体论文，最合理的理解是：搭建一个能与 SUMO 交通仿真交互的 Agent Harness（智能体运行框架），用训练阶段更强的专用 Harness 提供决策指导，再把这种指导转成学生模型在目标 Harness 动作空间里可以学习的示范，最后用 LoRA 微调小型语言模型，使它在较简单、固定的 Harness 里独立控制信号灯。

这不是“对 SUMO 做 LoRA”，也不是“LoRA 微调一个 Harness”。SUMO 是交通环境，Harness 是模型和环境之间的控制程序，LoRA 是改变模型行为的一种低成本训练方法。

这个解释与 Harness-Zero 的“把优化 Harness 诱导出的行为蒸馏进模型参数”思路相近：论文用一个 harnessing agent 将专用 Harness 的指导转换成目标动作空间中的训练示范，而不是只复制专用 Harness 的输出。本地 LLMLight 论文里的“模拟器轨迹 + LoRA 模仿微调 + critic 评估/策略改进”则是交通控制领域的相关参照。但导师给的公众号正文目前无法直接读取，因此这仍是根据现有线索作出的工作假设，不能当作导师原话的逐字解释。

## 用一个比喻理解三件东西

把 SUMO 想成一个交通沙盘：

- **SUMO**：沙盘里的车、道路、路口和信号灯，负责模拟交通怎样变化。
- **Agent Harness**：沙盘旁边的操作台和流程员。它读取车流，整理成模型能理解的状态；把模型动作转换成合法信号灯命令；运行仿真、记录结果，并处理模型输出错误。
- **LoRA 微调**：给模型做专项训练。它不重做整个模型，而是用较少的可训练参数，让模型更熟悉“看交通状态、选相位、按规定格式输出”这类任务。

一次完整交互大致是：

`SUMO 当前状态 → Harness 汇总状态 → 模型选一个合法信号相位 → Harness 校验并执行 → SUMO 推进一步 → 记录延误/排队/通行量`

要研究的核心不是“让模型会聊天”，而是它能否稳定地从交通观测作出有效、合法、可评估的控制动作。

## 这项毕设可以研究什么

推荐题目：

**《面向 SUMO 多路口交通信号协同控制的 Agent Harness 蒸馏与 LoRA 微调研究》**

如果导师希望题目更朴素，可以用：

**《基于 LoRA 微调的 SUMO 多路口交通信号协同控制方法研究》**

如果导师确认“Agent harness distillation / Harness-Zero”是重点，可用：

**《面向多路口交通信号协同控制的 Agent Harness 蒸馏方法研究——基于 SUMO 仿真与 LoRA 微调》**

推荐的研究问题：

1. 共享参数的 LoRA 模型加入相邻路口状态后，是否比只看本路口状态更能改善网络级交通指标？
2. 教师 Harness 生成的高质量示范，能否让学生模型在部署时不依赖教师 Harness 仍保留收益？
3. 学生模型在训练时没见过的车流强度、随机种子或路口配置上，是否仍然有效？

建议把研究对象设为**一个小型但真实存在空间依赖的交通网络**，例如 3×3 合成网格（9 个受控路口），或有 4–9 个相邻信号路口的真实地图子网。这是项目范围建议，不是硬性门槛；规模若超出算力，可先用 2×2 调通，再扩到 3×3 做主实验。

需要区分“多路网评测”和“网络协同方法”：LLMLight 在多个真实路网和交通流数据集上测试，仿真平台是 CityFlow；其核心决策以目标路口为中心。CoLLMLight 则明确把邻接路口时空关系和网络级协同作为研究重点。你的毕设可以把“邻居状态是否让 LoRA 学出的策略更会协调”作为主问题。参考：[LLMLight](https://arxiv.org/abs/2312.16044)、[CoLLMLight](https://arxiv.org/abs/2503.11739)。

## 系统里每一部分具体做什么

### 1. SUMO 网络环境

准备有多个相邻信号路口的网络和若干车流配置。每个仿真 episode（一次从开始到结束的模拟）使用固定配置和随机种子，便于公平比较不同策略。最简单可用 netgenerate 生成规则网格；主实验可先选 3×3 路口，再改变车流方向、强度和随机种子。

### 2. 状态观察器

对每个路口，从 SUMO 读取进口车道的排队数、车辆数、平均速度、等待时间、当前信号相位和相位持续时间；再加入上游/下游邻接路口的压缩状态，例如邻居排队或出口拥堵程度。初版优先使用可直接从 TraCI 取得的数值状态，不要先做摄像头视觉输入。

### 3. 动作接口和安全约束

让共享参数的模型对每个路口从预先定义的**合法候选相位**中选一个，而不是生成任意信号灯字符串。可以让同一个 LoRA 模型轮流处理各路口的局部观测，也可以按仿真决策周期批量提交多个路口的观测；后者要特别检查多个动作是否冲突。Harness 负责检查动作是否合法，并由 SUMO 的信号计划或控制逻辑处理黄灯、最小绿灯等过渡规则。

### 4. 训练阶段的专用 Harness 与纠错示范

训练阶段可以配置比部署版更强的专用 Harness，例如更多状态摘要、候选动作评估或控制器建议。另设的 harnessing agent 观察学生初始回答和这些指导，把回答改写/纠正成**目标 Harness 实际允许执行的动作**，由此生成学生可以模仿的示范。该“指导如何转成目标动作空间里的标签”才是 Harness-Zero 思路的关键，不等于把某个规则控制器直接包装成教师。

工程上可先用 MaxPressure 等规则控制器建立稳定参照，并把它的建议作为专用 Harness 的一种指导信息；这能让早期系统有可用基线。轨迹至少记录：

`状态、候选动作、教师选择、简短理由、执行结果、奖励/指标、仿真配置、随机种子`

重要的是纠错后的目标动作要经过仿真验证和质量筛选。只把模型自己生成的文字当标签，容易把错误教给学生。第一版若来不及实现完整的“专用 Harness + harnessing agent”，可以先实现规则/强模型示范的 LoRA SFT baseline，再把 harness-distillation 作为核心增强或对照实验；论文中要把简化版与完整方法区分开。

### 5. 学生模型 LoRA 微调

把“目标路口状态 + 邻居状态”编码成固定、清楚的输入格式，把该路口的目标动作编码为结构化输出，例如 JSON 中的 `phase_id` 和可选 `reason`。所有路口共享同一个 LoRA adapter，训练样本来自不同路口和不同流量场景，避免为每个路口各训一个模型。用经过筛选的教师轨迹做监督微调（SFT）。

第一阶段先做**动作选择的 SFT**，并把问题控制在“共享参数的分布式策略”上：每个路口按自己的局部/邻居观测选动作，不需要再加复杂的多智能体通信协议。不要一开始同时加 PPO/GRPO、长期记忆和多种协同机制，这会让毕业设计难以定位到底哪个模块带来变化。

### 6. 部署 Harness

部署版保留观察器、动作校验器、仿真连接和日志。若要验证“蒸馏”，学生运行时不应再依赖训练阶段的教师、评分器或额外纠错代理；教师只负责训练数据生成。

## 必须做的对比实验

至少比较这些策略：

- 固定时长信号控制（基本参照）
- 规则型自适应控制（建议 MaxPressure；也可根据复现难度选 actuated）
- 未微调的基础语言模型
- 只看本路口状态的 LoRA 模型
- 加入邻居状态的 LoRA 模型（主要方法）
- 可选：训练时带教师纠错的完整系统，用来测教师 Harness 带来的收益和部署成本

主要指标：

- 平均行程时间或平均延误：通常越低越好
- 平均排队长度：越低越好
- 通过路口车辆数/吞吐量：越高越好
- 完成行程车辆比例：越高越好
- 上下游协调相关指标，例如相邻路口排队差、阻塞/溢出次数或走廊整体行程时间
- 碰撞数等安全指标：不应恶化
- 单步决策延迟和 token 用量：越低越容易部署

用多个随机种子重复实验，报告均值和波动，不要只挑一次最好的仿真结果。测试集应包含训练时没出现的随机种子或车流强度。若只在同一批轨迹上训练和测试，不能说明模型能泛化。

## 前置知识：按这个次序补

1. **Python 基础**：函数、类、JSON、虚拟环境、日志、异常处理。
2. **交通信号基础**：进口车道、相位、周期、排队、延误、吞吐量；先看懂一个四岔路口的相位图。
3. **SUMO 入门**：`.net.xml`（路网）、`.rou.xml`（车辆路线/流量）、`.sumocfg`（仿真配置），以及 GUI 和无界面运行。
4. **TraCI**：Python 如何启动/连接 SUMO、逐步推进仿真、读取车道状态和设置交通灯。官方教程已经提供了 Python 控制信号灯的最小例子。
5. **强化学习基础**：状态、动作、奖励、策略、episode。即使第一版只做模仿学习，这些概念也能帮助理解“为什么某个动作是好动作”。
6. **微调基础**：预训练模型、tokenizer、监督微调、训练/验证/测试集、LoRA、量化。先让一个小模型在少量样例上成功输出合法 JSON，再扩大训练。
7. **实验方法**：基线、消融实验、随机种子、均值/标准差、数据泄漏和泛化测试。

你已读/待读材料建议这样安排：

- 先读本地 **LLMLight**：重点看它怎样把交通状态写进提示、怎样收集和筛选仿真轨迹、怎样做 LoRA 模仿微调，以及它怎样评估交通结果。它用的是 CityFlow，不是 SUMO；能迁移的是思路，不能直接把模拟器接口当成相同。
- 再读本地 **TrafficClaw**：主要看统一物理环境和 SUMO 闭环的组织方式。它覆盖的交通子系统比你的建议范围大得多，适合借鉴架构，不适合照搬项目规模。
- 读 **《深度学习入门 4：强化学习》**时抓住状态/动作/奖励/策略与价值函数即可，现阶段不用先追求复现复杂 RL 算法。
- 读 **《从零构建大模型》**时重点理解 tokenizer、Transformer 推理、微调数据格式；不需要从零预训练一个大模型。
- Harness-Zero 用来理解“训练阶段用更强的 Harness 产生反馈，最终把部分行为蒸馏进模型”的研究动机。它的原始实验不在 SUMO，迁移到交通控制是你的应用问题，不应把它的结果直接当作交通领域证据。

## 你的起步条件与待补项

我检查到：

- SUMO 1.27.0 已安装在 `D:\SUMO`。
- 当前 `D:\python\python.exe` 能导入 `traci`。
- 当前 Python 里尚未发现 `torch`、`transformers`、`peft`、`trl`、`gymnasium` 或 `sumo_rl`。
- 当前没有检测到 `nvidia-smi` 命令；这不能单独证明没有 GPU，但暂时无法确认可用 CUDA 显卡。

因此，第一步不必马上装一堆训练依赖。先验证 SUMO 小例子可运行，再确认电脑 GPU/显存。如果没有合适显卡，可选择较小开源模型、远程 GPU/学校服务器，或把重点放在数据与评测闭环并请导师确认训练规模。具体模型和训练配置应根据实际显存、预算与学校资源再定。

## 建议的推进顺序

### 第 1 周：确认研究边界

拿本文件和这三个问题找导师确认：导师说的是否是 Harness-Zero/harness distillation 这类思路？以 2×2 或 3×3 小型多路口网络为主实验是否合适？期望的底座模型、算力和交付指标是什么？

### 第 2–3 周：跑通 SUMO 基线

从 SUMO 自带的 TraCI traffic-light 教程开始；能够自动启动仿真、读状态、执行动作、保存每个 episode 的结果。实现固定时长和至少一个自适应基线。

### 第 4–5 周：做数据生成 Harness

定义状态、合法动作和评测指标；批量跑多个车流配置/随机种子；产出可复现轨迹和数据质量报告。先用规则控制器做教师，确保闭环和指标没有问题，再考虑更强教师。

### 第 6–8 周：LoRA 微调

选一个能在现有资源上运行的小模型，做格式稳定的 SFT。先验证训练、保存 adapter、加载推理全链路，再加大样本量。将训练集和测试配置严格分开。

### 第 9–10 周：评估和消融

比较基线、未微调模型和 LoRA 模型；补充多随机种子、未见车流测试、决策延迟和失败案例。能做时再比较“训练时有教师纠错 / 部署时移除教师”。

### 第 11–12 周：整理论文与演示

把代码、配置、训练数据生成方式、指标计算、实验表格和可视化整理成可复现流程。论文主张围绕实验能够支持的结论，不要把单路口结果写成真实城市部署能力。

## 当前最大的风险

1. **方向名词还不确定**：Agent Harness 是系统运行层，Harness distillation 是训练策略；LoRA 是参数高效微调。需要导师确认重点到底是“做一个交通控制 agent”还是“研究 Harness 蒸馏方法”。
2. **教师数据质量**：教师决策不稳定、标签不合法或只对一种车流有效，都会影响 LoRA 结果。必须记录仿真反馈并筛选轨迹。
3. **模型与仿真时间差**：语言模型每次推理可能比传统控制慢很多。要测延迟，并让 Harness 限制动作频率/候选动作，不能假定每个仿真步都调用模型。
4. **计算资源**：目前没有确认 GPU。先做 SUMO 和数据闭环，再据显存选择模型；不要把“从头训大模型”列为任务。
5. **交通控制基线**：只与随机策略比较说服力不足。至少要有固定配时和一种可解释的自适应控制基线。

## 现在最值得做的三件事

1. 自己用一段话向导师复述：我理解的方案是“在 SUMO 上搭多路口交通控制 Harness，用教师流程生成经仿真筛选的轨迹，学生共享 LoRA 模型在每个路口结合邻居状态决策，最后在不带教师的固定 Harness 下与传统控制器比较”。请导师校正方向和规模。
2. 先运行 SUMO 官方 `traci_tls` 教程，打通一个路口的“读取状态—改变相位—记录结果”，再复制扩成小网格。
3. 看本地 LLMLight 第 3.3 节和实验设置，再看 CoLLMLight 的网络协同表示，画一页流程图：局部状态和邻居状态怎么输入、教师怎样纠错、LoRA 学什么、网络级指标怎么测。

## 参考来源

- Harness-Zero 论文：[Harness-Zero: Harness Distillation via Agent-as-Harness](https://arxiv.org/abs/2609.24974)
- Harness-Zero 开源仓库：[metaevo-ai/harness-zero](https://github.com/metaevo-ai/harness-zero)
- SUMO TraCI 官方文档：[Interfacing TraCI from Python](https://eclipse.dev/sumo/docs/TraCI/Interfacing_TraCI_from_Python.html)
- SUMO 信号灯控制教程：[TraCI4Traffic Lights](https://github.com/eclipse-sumo/sumo/blob/main/docs/web/docs/Tutorials/TraCI4Traffic_Lights.md)
- SUMO-RL 参考实现：[LucasAlegre/sumo-rl](https://github.com/LucasAlegre/sumo-rl)
- 本地论文：[LLMLight_KDD2025_2312.16044.pdf](<C:\Users\86192\Desktop\论文\港科广州-城市智能体论文\LLMLight_KDD2025_2312.16044.pdf>)；本地提取文本可定位到第 3.3 节和实验设置中的 LoRA 配置。

## 补充：真实路网与 DeepSeek API

### 真实路网可行，但“真实地图”不等于“真实交通仿真”

SUMO 的 `netconvert` 可以把 OpenStreetMap（OSM）道路网络转成 SUMO 路网；也可以通过 OSM Web Wizard 快速生成网络和随机车流。因此真实道路几何是可行的，没必要把最终实验限定在虚拟规则网格。参考：[netconvert 文档](https://sumo.dlr.de/docs/netconvert.html)、[OSM 导入文档](https://sumo.dlr.de/docs/Networks/Import/OpenStreetMap.html)。

但 OSM 通常只给道路/路口几何和部分属性，不会自动给你完整、准确的路口信号相位、逐时段转向流量、排队和车辆轨迹。SUMO 导入文档明确提到信号控制可能需要猜测或手工补齐。若只导入 OSM 再随机生成车流，应准确称作“真实地图 + 合成交通需求”，不能写成真实交通流验证。参考：[SUMO OSM 导入文档](https://sumo.dlr.de/docs/Networks/Import/OpenStreetMap.html)。

LLMLight 的做法是用真实道路网络与公开交通流数据构成数据集，再在 CityFlow 中仿真；例如 Jinan 12 个、Hangzhou 16 个、New York 196 个路口，并不是在真实城市道路上直接控制信号灯。你可以选择复用这些公开网络/流量后转换到 SUMO，或从一个可获得许可和流量资料的城市区域开始。直接转换时必须核对路口相位、车道连接、车辆转向和流量时间单位；无法核实时，先用 SUMO 的合成需求做可复现实验，并把它作为“真实地图场景测试”，不要过度声称。参考：[LLMLight 论文](https://arxiv.org/abs/2312.16044)。

比较稳妥的实验设计是：先在 3×3 合成网格上调试/训练；再用一个 9–20 个受控路口的 OSM 子网做迁移测试。这样同时有可控训练实验和真实几何上的外部检验。若能拿到配套的真实流量数据，再把真实流量网路作为主测试环境。

### DeepSeek V4.1 适合当教师，但要区分 API 调用和 LoRA 训练

截至 2026 年 12 月 27 日，DeepSeek 官方 API 文档把当前 Flash API 名称列为 `deepseek-flash`，模型版本为 DeepSeek-V4.1-Flash-1214，并提供 API 调用及计费信息。用它做 Harness 的训练阶段教师——例如根据状态、学生初始答案和专用 Harness 提示来纠错——在工程上可行，API 本身的调用方式比较直接。参考：[DeepSeek API 更新说明](https://api-docs.deepseek.com/news/news261214/)、[模型和价格](https://api-docs.deepseek.com/quick_start/pricing/)。

现在也有 DeepSeek-V4.1-Flash 的官方公开权重，许可为 MIT；模型卡报告 552B 主干参数、每 token 激活 8B/16B 参数，仓库页面的总参数计数显示约 763B。也就是说，“LoRA 绝对做不了”并不准确；但这是超大规模模型，LoRA 只减少可训练参数，不会让加载底座权重和运行模型所需的资源消失。对本科毕设，更现实的方案通常是：

1. 用 DeepSeek V4.1 API 当教师/纠错器；
2. 把纠正前后轨迹、可执行动作和 SUMO 反馈保存成数据；
3. 用可负担的开源学生模型做 LoRA；
4. 对比未微调学生、LoRA 学生、教师 API 和交通控制基线。

若坚持直接微调 DeepSeek V4.1-Flash，需先按官方权重和训练栈实际要求估算显存、分布式 GPU、磁盘和云费用；模型参数规模本身说明它不适合默认按“租一张常见游戏显卡就行”来规划。先选教师 API + 小学生模型，更容易让毕设按时收敛。参考：[DeepSeek-V4.1-Flash 官方模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)。

### 推荐的教师/学生组合

**首选组合：DeepSeek V4.1-Flash API 当教师，Qwen3-4B 当 LoRA 学生。** DeepSeek API 的官方调用模型名是 `deepseek-flash`，当前服务到 V4.1-Flash-1214；Qwen3-4B 是官方公开的 4B 参数模型，经过预训练与后训练，具备多语言、指令跟随和 agent/tool-use 能力，规模适合作为先验证流程的学生模型。参考：[DeepSeek API](https://api-docs.deepseek.com/)、[Qwen3-4B 模型卡](https://huggingface.co/Qwen/Qwen3-4B)。

数据流是：

`SUMO 给出路口与邻居状态 → DeepSeek API 教师给合法动作建议 → Harness 执行动作并检查仿真反馈 → 筛选有效示范 → Qwen3-4B 做 LoRA SFT → Qwen 学生单独接入 SUMO 测试`

DeepSeek 在这里是**训练阶段的远程教师**，不是被 LoRA 更新的模型；Qwen 是**本地/云端可加载权重、实际被 LoRA 微调的学生**。最终还要和固定配时、MaxPressure、未微调 Qwen 对比。

推荐 Qwen3-4B 是为了先用成熟、规模适中的指令模型把结构化动作输出和 LoRA 训练链路跑通。若后续发现能力不足，再评估 Qwen3.5-4B；其官方模型卡显示它有新的混合架构，因此应在选定训练环境中先做小样本兼容性测试。参考：[Qwen3.5-4B 模型卡](https://huggingface.co/Qwen/Qwen3.5-4B)。

### 我可以参与实现哪些部分

我可以在当前工作区逐步实现 SUMO 路网读取与控制、交通状态抽取、固定/MaxPressure 基线、DeepSeek API 教师适配、Harness 纠错与轨迹记录、训练数据过滤、学生模型 LoRA 脚本、批量评测和图表。训练主流程不依赖把 API 密钥交给我：代码从本机环境变量读取 `DEEPSEEK_API_KEY`；你可以在自己的终端设置密钥，密钥不要贴在聊天、论文、日志或 Git 仓库里。

实现难点主要不在发一次 API 请求，而在将专用 Harness 的指导可靠转成目标 Harness 允许的动作标签、让标签经 SUMO 反馈验证、控制调用成本与延迟，并设计不泄漏的跨流量/跨路网评估。建议先做无密钥的模拟教师接口和 SUMO 闭环，再接 API。

## 实施路线：语言、IDE、软件和阶段验收

### 推荐技术栈

- **主语言：Python 3.11 或 3.12**。SUMO 的 TraCI Python 客户端可直接读取/控制仿真，模型数据处理与训练生态也主要在 Python。现有 `D:\python\python.exe` 可以先用于 SUMO 冒烟测试；正式项目建议建自己的 `.venv`，不要把依赖装进全局 Python。SUMO 官方支持用 `pip install traci`，也可从安装目录的 `tools` 导入。citeturn182118search1turn182118search3
- **IDE：Visual Studio Code**。安装微软 Python 扩展和 Jupyter 扩展即可；Python 扩展负责运行/调试和解释器选择，VS Code 本身不包含 Python 解释器。先用 `.py` 文件和 VS Code 终端，不需要一开始就同时学习多个 IDE。citeturn182118search0turn182118search2
- **版本管理：Git + GitHub 私有仓库**。记录代码、配置和文档变化；大模型权重、密钥、生成的大型轨迹和 SUMO 输出不要提交进仓库。citeturn726349search2
- **仿真：现有 SUMO 1.27.0 + TraCI + SUMO GUI**。先继续用当前已安装的 SUMO，避免无理由升级。将来项目若要在别人电脑复现，再写清楚版本和安装说明。
- **数据和实验：JSONL/CSV + pandas + matplotlib**。每一行轨迹和每个 episode 都存网络名、种子、流量强度、状态、动作、反馈和指标。
- **教师：DeepSeek API**。从环境变量取 API key。开发和小规模造数阶段先限速、缓存结果和设置预算上限，不要每个 SUMO 仿真步都调用 API。
- **学生训练：Qwen3-4B + Transformers + PEFT/LoRA**。训练阶段视显存选择常规 LoRA 或 4-bit QLoRA；PEFT 官方支持用 LoRA 只训练 adapter，Hugging Face 文档也说明 QLoRA 用量化底座训练附加低秩参数。训练库和 GPU 后端版本要在最终环境中做小样本兼容测试。citeturn182118search5turn726349search0
- **云端训练：Linux + NVIDIA GPU**。本地 Windows 负责 SUMO 调试、API 造数和结果检查；确定 LoRA 确实需要 CUDA 后，再使用 Ubuntu 云 GPU。PyTorch 官方安装页按操作系统、Python 和 CUDA 版本生成命令，云实例开好后照该页选择，不手动猜 CUDA 组合。citeturn726349search1

### 一次性要下载/准备的东西

1. **VS Code**，再在扩展市场安装 **Python（Microsoft）**、**Jupyter（Microsoft）**。
2. **Git for Windows**。建好 GitHub 私有仓库后再初始化，不需要马上安装 Docker。
3. **Python 3.11 或 3.12**。现在已存在 `D:\python\python.exe`，可以先检查版本并建项目虚拟环境；若版本合适，就不必再装一个解释器。
4. **SUMO 已经有了**，现在是 1.27.0。先确认 `sumo`、`sumo-gui`、`netgenerate`、`netconvert` 都能从当前安装目录调用。
5. **项目 Python 依赖**：先安装/核验 `traci`、`sumolib`、`numpy`、`pandas`、`matplotlib`；开发到 API 阶段再加 `httpx` 或官方兼容客户端；训练阶段再按云 GPU 选定的 PyTorch 版本安装 `transformers`、`datasets`、`accelerate`、`peft`，如使用 QLoRA 再加兼容版本的 `bitsandbytes`。不要在没有确定 PyTorch/CUDA 组合前一次性安装训练全家桶。
6. **地图数据**：第一阶段用 SUMO `netgenerate` 生成 2×2/3×3 网格；系统闭环稳定后，再准备一个 OSM 子网作为真实几何测试。SUMO 官方工具支持 OSM 导入和转换。流量若没有公开真实数据，先用 SUMO 生成合成需求并准确标注。
7. **云 GPU 账号**：暂时不用买/租。只有模型成功小样本训练、当前机器无法承担完整训练时，再比较 Linux NVIDIA 实例的显存、磁盘、按小时费用和数据出网成本。Qwen 4B LoRA/QLoRA 是否能在某种显存配置下稳定运行，需通过目标序列长度、batch、量化和库版本的实测确认。

### 建议项目目录

```text
sumo-agent-thesis/
├─ configs/              # 路网、流量、随机种子、训练参数
├─ sumo_networks/        # 网格/OSM 网络输入与生成说明
├─ src/
│  ├─ env/               # SUMO 启停、TraCI、状态与动作接口
│  ├─ controllers/       # 固定配时、MaxPressure、LLM policy
│  ├─ harness/           # teacher/student adapter、校验、纠错、日志
│  ├─ data/              # 轨迹生成、清洗、拆分
│  ├─ training/          # LoRA/QLoRA 训练和模型加载
│  └─ evaluation/        # 批量评测、指标汇总、画图
├─ data/                 # 本地生成数据（通常不提交 Git）
├─ outputs/               # SUMO 日志、模型 adapter、实验结果（不提交大文件）
├─ notebooks/             # 少量探索性分析
├─ tests/                 # 接口和指标的轻量测试
├─ requirements-base.txt  # 不含大模型训练栈
├─ requirements-train.txt # 云端训练依赖
└─ README.md
```

### 12 周实现路线

| 周次 | 做什么 | 验收物 |
|---|---|---|
| 1 | 装 VS Code/Git，确认 Python 与 SUMO 路径，建立项目 `.venv` 和 Git 仓库 | 能运行 Python；`traci` 与 SUMO 版本匹配 |
| 2 | 跑 SUMO 自带 TraCI 交通灯示例，读车道状态并切换合法相位 | 单路口闭环脚本及一份 CSV 指标 |
| 3 | 用 `netgenerate` 建 2×2，再扩成 3×3；生成可重复流量和随机种子配置 | 多路口网络可 GUI/无 GUI 跑完 |
| 4 | 实现统一状态格式、合法动作映射、固定配时和 MaxPressure | 同一批场景上两个基线可比较 |
| 5 | 写评测器：平均延误、行程时间、排队、吞吐量、完成率、决策耗时 | 重复种子汇总表和基线图 |
| 6 | 接 DeepSeek 教师 API；做缓存、重试、速率限制、费用记录；先在少量状态上验证 | 少量请求产生结构正确、动作合法的教师示范 |
| 7 | 建 Harness 纠错与仿真筛选：指导→目标动作→执行→反馈，过滤无效/劣质轨迹 | JSONL 训练数据及数据质量统计 |
| 8 | 选择训练云实例，安装匹配 PyTorch/CUDA；先用 100–500 条小数据做一次冒烟训练 | 能保存并重新加载 LoRA adapter，推理输出合法动作 |
| 9 | 扩大数据，正式训练 Qwen3-4B LoRA/QLoRA；保留独立验证集 | 训练日志、adapter、验证集格式准确率 |
| 10 | 在 SUMO 中评测基础 Qwen 和 LoRA 学生，不让学生调用教师 API | 基线对比、延迟和失败案例 |
| 11 | 做关键消融：不含邻居状态 vs 含邻居状态；合成网格训练 vs OSM 子网迁移 | 网络级性能对比、跨场景结果 |
| 12 | 固定代码/配置/随机种子，整理图表、方法、限制和演示 | 可复现实验包和论文初稿 |

如果时间紧，先完成第 1–10 周，OSM 迁移作为加分项；若导师特别要求“像 LLMLight 那样用真实路网”，就把第 11 周迁移测试提升为必做，尽早确认数据来源。

### 云端和本机怎么分工

- **本机 Windows**：VS Code 编码；SUMO GUI 看交通；小规模 TraCI 调试；生成/清洗小型 JSONL；调用 DeepSeek 做少量教师测试；画图和写论文。
- **云端 Ubuntu GPU**：装训练环境；下载 Qwen3-4B；训练 LoRA/QLoRA；保存 adapter 和训练日志。若云环境也安装 SUMO，可以直接批量跑最终评估；否则把 adapter 下载回本机，统一在本机 SUMO 网络上评估。
- **同步方式**：Git 只同步代码和配置；训练数据、模型权重与结果大文件用云盘/对象存储/压缩包单独传。密钥只放本机或云主机的环境变量/密钥管理器。

先完成第 1–2 周，再讨论租云机器。第 8 周训练前再根据一次实际加载/训练峰值显存测试选实例，避免凭模型参数量盲租。

分析采用 norman-paper-reading 技能｜作者：N同学｜小红书：N同学｜B站/抖音：耐心的N同学
Analysis performed using the norman-paper-reading skill | Author: N同学 | Xiaohongshu: N同学 | Bilibili/Douyin: 耐心的N同学
