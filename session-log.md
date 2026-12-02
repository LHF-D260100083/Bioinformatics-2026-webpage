构建日志 Agent Session Log
以下提示词为技术复盘示例，交付差异和上线检查来自实际版本。The prompts are reconstructed. The version differences and live check are based on the project.



## 第 1 轮 · 以模块覆盖为验收条件 / Coverage-based prompt

> 设计一个自回归 Transformer 交互实验页。串联 token 化、嵌入、因果注意力、前馈变换、下一 token 损失与解码。用注意力矩阵呈现位置间的依赖，并允许调整温度与候选截断范围。


失效点 提示规定了展示内容，却没有规定模块间如何传递状态。早期版本给出了注意力权重和采样结果，但读者无法从 Q/K/V 复算权重，也无法从输出看出下一轮解码使用的上下文。

The early version displayed attention weights and sampled tokens, but omitted the derivation of the weights and the resulting decoder prefix.



## 第 2 轮 · 以计算约束与状态转换为验收条件 / Invariants and state transitions

> 以 The cell 为统一输入。先给出可复算的 Q/K/V，按“点积 → 按键维度缩放 → 屏蔽未来位置 → 对有效位置归一化 → 对 V 加权”展开。解码按“logits → 温度缩放 → top-k 截断 → 概率归一化 → 选中 token → 更新前缀”呈现。验收时，未来位置的注意力权重应为零，有效权重之和应为 1。贪心解码应将 The cell 更新为 The cell divides。


交付证据 注意力算例给出约 0.30 和 0.70 的有效权重，目标位置被屏蔽。线上点击贪心解码后，页面显示了 The cell divides 作为下一轮前缀。

The worked example yields weights of approximately 0.30 and 0.70 over visible positions. The live greedy-decoding check returned The cell divides as the next prefix.


复盘 / Reflection. 把中间量、数学约束和可观察的输出一起写进验收条件，就能定位每一步的偏差。Specify intermediate values, mathematical invariants and observable output so each step can be checked independently.


