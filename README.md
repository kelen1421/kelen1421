<p align="right"><a href="README.en.md"><strong>English version / 英文版 →</strong></a></p>

![Kelen — from questions to verifiable systems](assets/research-engineering.svg)

# Kelen · Research & Engineering

独立研究者与开发者，关注数学、视觉计算与 AI 智能体。将研究问题转化为可验证的算法、可复现的实验和可使用的系统。

Independent researcher and developer. I build and evaluate methods at the intersection of mathematical computation, visual engineering, and AI systems.

[数学研究](#mathematics--optimization) · [视觉工程](#visual-computing--creation) · [智能体](#ai--agent-systems) · [个人网站](https://kelen1421.github.io/kelen-/)

## Mathematics & optimization

### 组合优化与整数规划

如何从大量离散选择中找到满足约束的方案？从背包问题中的物品选择，到资源分配中的工作量均衡，都涉及这类组合优化问题。我以等和划分（Number Partitioning）与子集和的数学联系为切入点，研究高效判定、无解证明与独立证书核验。

我的核心研究贡献是揭示数学表示如何改变无解证明的复杂度：对特定数划分实例族，在给定的逐值分支证明模型中，有理仿射符号扩充使证明规模从超多项式降至多项式。计算层面则构建仿射投影求解器，引入可独立重放的无解证书，在固定的 240 例实验中完成 238 例判定，其中 174 份无解证书通过独立核验。

![固定测试集：238/240 个判定，64 YES、174 NO、2 OPEN](assets/partition-evidence.svg)

[复现实验与下载](https://github.com/kelen1421/q3-partition-reproducibility/releases/tag/v1.0.0)

<details>
<summary><strong>研究预印本 · Research preprints</strong></summary>

- [Gap inequalities beyond the rounded PSD relaxation](https://doi.org/10.5281/zenodo.25549985)
- [Rational sign extensions and enumerative branching for number partitioning](https://doi.org/10.5281/zenodo.25550682)
- [A Projection Solver for Equal-Sum Partition: Decision times, paired controls and independent replay](https://doi.org/10.5281/zenodo.25550692)

</details>

## Visual computing & creation

### CT 空间重建与体数据可视化

将 CT 体数据与器官掩膜转换为空间对齐的三维结构，重建器官网格并结合 GPU 体渲染。可以通过旋转、缩放、器官选择和任意角度剖面观察内部空间关系；已在两例公开数据上完成独立复现，候选包尚未发布。

![CT 空间重建：真实切片、器官表面粒子点云、三维网格（公开病例 s0011）](assets/ct-cover.png)

<details>
<summary>应用界面实拍</summary>

![器官空间 v2.1 界面](assets/ct-reconstruction.png)

</details>

*数据：[TotalSegmentator v2.0.1（CC BY 4.0）](https://zenodo.org/records/10047263)。*

### 网页交互动效库

收录 32 项可操作的加载、滚动、悬停与拖拽示例。可以直接试用弹簧反馈、惯性与边界回弹，调整参数并生成实现描述，将难以口述的交互动效变成可复用的开发素材。

![网页交互动效库：32 个示例、四类动效与参数化实现描述](assets/web-interaction-cover.svg)

[浏览示例与源码](https://github.com/kelen1421/web-interaction-effects)

### 视频对照与分层复刻

面向视频制作和审片的工作流，将参考片与复刻片按镜头段落同步对照。网页审片台支持原速与相位同步、段落跳转和带时间码的修改意见；构图、字幕、转场和动效保留为可独立调整的制作层。

[浏览项目](https://github.com/kelen1421/replicate-video-edit)

## AI & agent systems

### 本地智能体技术栈

围绕智能体的长期连续性与自主操作，我将研究拆成相互联系的感知、记忆、规划、执行和核验模块。感知更新当前环境，记忆按需召回可追溯的上下文，本地多模态模型规划任务，执行结果通过可核验的回执回到下一轮。相关模块分别在小知未、小叙和桌面任务工具中开发与测试。

![本地智能体研究架构：感知与记忆进入模型规划、执行与核验，反馈持续更新任务状态](assets/agent-systems-cover.svg)

<details>
<summary><strong>技术模块与代表性验证</strong></summary>

- **长期记忆与可追溯检索：** SQLite 全文索引、分层记忆、优先级与时间衰减；原文片段及消息修订可追溯。95 项记忆及上下文自动检查通过。
- **本地模型协作与任务编排：** Mac 本地量化语言模型与视觉模型，工具调用、计划保留、跨窗口状态、历史回执与当前证据隔离。
- **动态视觉与连续操作：** 真实画面识别和轻量跨帧追踪；在隔离校准实验中，已识别目标更新约 40 ms，规划后单步点击与回执平均 74 ms。
- **执行与可观测性：** 真实输入与结果回读，失败时停止、保留回执；桌面任务状态和完成提醒可通过已公开的 Swift 原生浮窗查看。

相关独立技术模块仍在研发。 [macOS AI 工作台 · 公开源码 v1.10.2](https://github.com/kelen1421/task-processing-progress-tool/tree/1c3fbc31e13281f06b9d9bcc39a3eb9be849844c)

</details>

### macOS 原生构建与安全升级工具链

面向自研 macOS 应用的可核验构建、身份一致性检查、安装事务与回滚。公开工程包含隔离验证和可复用的开发流程；正式应用覆盖仍需满足独立安全门槛。

[源码与架构](https://github.com/kelen1421/mac-native-upgrade)

<details>
<summary><strong>其他研究方向</strong></summary>

| 数学与计算 | 视觉与视频工程 | 智能体与 AI |
| :--- | :--- | :--- |
| 组合优化与证明复杂度 | 图像曲线拟合与残差编码 | GUI 控件理解与空间定位 |
| 独立证书生成与重放 | 多轨时间轴与源时码映射 | 语义意图识别与工具路由 |
| 可复现数值实验 | 运动自适应关键帧与插帧 | 任务状态恢复与证据时效核验 |

</details>

<details>
<summary><strong>其他公开项目</strong></summary>

- [演员团队工作台提案](https://github.com/kelen1421/actor-studio-proposal)
- [个人网站源码](https://github.com/kelen1421/kelen-)

</details>
