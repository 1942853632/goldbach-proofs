# 谱假设 R 与 S 研究回顾 / Retrospective on Spectral Hypotheses R and S

**截至 / As of:** 2026-11-29

**范围 / Scope:** 汇总本次对话中对 Li--Liu 谱假设 R、S 及其与强哥德巴赫猜想关系的核查。本文是研究记录，不是证明或反证。
This report records the work in this conversation on the Li--Liu spectral hypotheses R and S and their relation to strong Goldbach. It is neither a proof nor a disproof.

## 结论摘要 / Executive summary

- **R：未证明、未反证。** 讨论了一份声称在 Dirichlet GRH 下否定谱假设 R 的 AI 生成候选稿。我们复核了若干关键归一化、特征正交和引用步骤，但多项一致性与算术估计仍未完成逐行审计。候选稿声称的“哥德巴赫表示数”推论有一个明确缺口。因此不能把它报告为 R 已被推翻。
- **S：未证明、未反证。** GRH 基线给出的算子范数界离 S 所需的尺度仍有显著差距。我们找到了一个条件性的低低块局部估计，但它不控制高高块、混合块、其余算术层或全 Hardy 空间上的算子范数；也没有通过 Lean 核验。
- **强哥德巴赫：没有得到证明。** S 若按原文成立，会推出相应的加权渐近式并进而给出充分大的偶数的 Goldbach 表示；但本次没有证明 S，也没有独立证明强哥德巴赫。
- **工作状态：停止。** 本回顾按用户要求封存本次 R/S 研究。停止不代表问题已解决，也不代表已证明问题不可解。

## 目标与逻辑关系 / Targets and implication

本次 S 的工作目标是：在固定的 GRH 条件下，对预先指定、满足 admissibility 且趋于无穷的 `h(N)`，证明 Li--Liu 的 eventual zero-free 条件。其算子范数形式为

```text
||T_N|| <= S(N) / (2 h(N) sqrt(1 - eta_N)),
eta_N = h(N)^2 (log N)^3 / (N S(N)).
```

对哥德巴赫用途，只需为一个方便的慢速 `h` 建立此结论；当前研究采用 `h(N)=(log log N)^2`。这仍要求对所有充分大的相关偶数得到全空间的算子范数控制，不能由有限计算或仅一个测试向量替代。

Li--Liu 的二次型恒等式说明 S 会给出相应的加权 Goldbach 渐近结果，进而蕴含充分大的偶数有两个素数之和表示。逻辑方向是 **S 推出哥德巴赫**；本次没有完成反向推理，也没有把任一局部相关估计误写为 S。

谱假设 R 是更强的算子范数尺度条件。本次检查到的文稿声称，在其适用偶数上有
`sqrt(N) ||T_N|| > (log N)^D`，这与 R 的上界尺度可能冲突。但该文稿尚未被证明成立，故不能据此断言 R 已失败。

## R：候选反例的审计 / Audit of the R candidate

### 候选稿与声称

候选稿为 Yilin Liu, *Failure of the Li--Liu spectral hypothesis R under Dirichlet GRH*, Hexagon `2611.00788v1`（2026-11-21）。托管页明确标注文本主要由 AI 生成且未经人工检查。稿件声称：对固定 `D>0`、`0<epsilon<1`，有至少 `X exp(-(log X)^epsilon)` 个偶数 `N in [X,2X]` 在 `GRH(N)` 下满足 `sqrt(N)||T_N||>(log N)^D`。

### 已复核部分

- 核对了核心矩阵元中奇特征正交所选出的 `N-m` 与 `N+m` 两项及符号；形式上得到候选的 `-B_N(b)/N` 关系，仍以 Mellin 移线与模型项处理成立为前提。
- 用 Li--Liu 的 Proposition 7.4 检查了短支撑测试向量的 Hardy 范数尺度 `||v_f|| << M/sqrt(NH)`；检查了 Mellin 变换产生的 `N^-1` 双变量归一化。
- 检查了候选稿引用的 FGKMT 长素数间隙结果的例外特征处理和约数求和因子；目前没有发现该局部引用本身的明显尺度错误。
- Li--Liu Lemma 3.5 可支持候选稿的特征和 Mellin 移线步骤，但仍须确认候选权重满足条件并补全绝对收敛/Fubini 细节。

### 未解决义务与发现的缺口

- Buchstab 加权估计、删去大素因子的均匀性、对参数 `a` 的误差常数一致性、由平均值抽出许多 `N`，以及各误差总和，尚未逐行核实。
- 候选稿把删去靠近“真素数幂”的目标误当成消去负移位项 `Lambda(N+m)`：删除高次素数幂并不能消去 `N+m` 为素数时的贡献，文稿未给出控制该项的论证。所以其末尾从算子估计转成“许多 Goldbach 表示数”的推论不成立于现有论证。
- 上述 Goldbach 推论缺口**不自动推翻**候选的算子范数下界分支；但该分支仍依赖尚未核实的均匀误差和算术输入。
- 若候选下界最终成立，它至多对足够快的 `h` 产生与 S 的条件矛盾。例如 `h=sqrt(N)/(log N)^A` 可选 `D>A+1` 得到所需尺度冲突；这并不排除慢速目标 `h=(log log N)^2`。

**审计结论：UNCERTAIN / 未裁定。** 这是对候选文稿的局部核查，不是 R 反例的证明；候选稿的 AI 生成、未人工核验标注必须保留。

## S：证明路线与进展 / Routes and progress

### 已定位的主障碍

GRH 基线仅给出 `||T_N|| << (log N)^2`，相应零点自由宽度远小于 S 所需宽度。仅调节边界参数、引用 GRH 对单个角色和的界、或使用未分辨奇偶特征的二阶矩，都不能提供所需的 Goldbach 奇偶相关。需要对
`P_N - D_N - K_N` 中的相关误差获得新的、足够强的抵消，并且最终要对全部允许测试方向一致。

### 做过的路线检查

- **加法 Fourier/特征二阶矩（研究目录 Route R）：** Goldbach 卷积可精确写成偶特征与奇特征二阶矩之差。Parseval/GRH 给出的无符号总量或逐特征界不确定这个差的主项；所缺的奇偶特征能量差本身已达到 Goldbach 级别。
- **异常集到逐点、固定测试到算子范数：** 异常集估计和单个加权相关不提供所有充分大偶数的逐点结论，也不控制全 Hardy 空间算子范数。
- **边界参数优化、行逐项 GRH、粗大筛/Parseval、直接跨模数吸收：** 已记录的尺度或绝对值求和损失仍超过 S 目标；这些审计只关闭了相应的尝试，不排除新的估计方法。
- **低低/混合/高高分块：** 低低块有条件性的推进；混合块的候选界依赖更强的全局 Dirichlet GRH 或仍大于目标尺度；高高块化为互补变量上的反向斜率双点 Möbius 相关，标准单变量 GRH 界、所检查的固定差 Chowla 结果和现有绝对值估计均未给出所需抵消。
- **正性或对角能量捷径：** 已构造的抽象有限群反模型说明，仅凭列出的粗矩和单个 Fourier 系数界不能推出目标奇偶差。这不是素数模型，也不反驳 GRH、S 或哥德巴赫。

### 最近的局部结果（2026-11-28）

在 zeta RH、候选 H1 算术级数估计以及其有限频率推导正确的前提下，取 `D=N^(49/100)`、端点截断 `a=N^(-3/500)`，得到孤立的 `m+n=N` 低低算术算子块与其连续 `k=1` Beta 模型之差的条件性界

```text
||A_LL,N - B_1,N||_(H_N -> H_N) << N^(-1/400).
```

这个结果包含从中心支撑向开区间端点扩展的误差预算；幂次来自内区 H1 估计和端点尾项的合并。它是**解析推导中的条件性局部估计**，不是 Lean 定理，也没有独立完成所引用 H1 输入的审计。

它没有处理混合和高高算术块、正差分族、`k>=2` 的更高和族、这些项之间的相互作用，或全算子残差 `T_N`。因此这个新局部界本身不推出 S。

## Lean 与可复现性 / Formalization status

本次没有产生能通过 Lean 检查的 R 反例、S 证明或相关解析主引理。此前工作区缺少 Lean/Lake/Elan，因此旧的算术笔记及个别 Lean 草架没有机器核验。仓库 Jenkins 的权威工具链为 Lean 4.36.0，Mathlib 依赖由 `lean/lake-manifest.json` 锁定；即使未来把局部恒等式形式化，也必须逐一证明输入假设和完整组合结论，不能用 `sorry`、未经信任的公理或仅仅编译一个弱化命题替代。

本报告本身只新增文档，不修改任务目录、冻结声明或证明文件。

## 记录索引与来源 / Record index and sources

上文依据本次研究工作区的以下记录整理：`problem_contract.md`、`audit_hypR_candidate.md`、`approach_registry.md`、`obligation_graph.md`、`low_low_endpoint_operator_extension.md`、`research_ledger.md` 与 `formalization_progress.md`。路线登记和缺口图保存了各尝试的详细计算；本报告提炼状态，不把路线数量当作证明进展。

- Li--Liu, *A Conditional Proof of the Goldbach Conjecture*, 山东大学数学研究中心页面及论文：<https://mrc.sdu.edu.cn/english/info/1018/1514.htm>
- Yilin Liu, *Failure of the Li--Liu spectral hypothesis R under Dirichlet GRH*, 候选稿及其状态标注：<https://hexagonmath.org/2611.00788v1>
- Jenkins Goldbach 核验模块索引：<https://jenkins-hook.goldbach.tech/verified-imports.json>

## 最终状态 / Final status

```text
Hypothesis R: not proved or disproved; candidate failure paper remains unaudited.
Hypothesis S: not proved or disproved; one conditional isolated-block estimate only.
Strong Goldbach: not proved in this work.
Lean verification: no complete proof or relevant full analytic theorem verified.
Research activity: stopped at the user's request, 2026-11-29.
```
