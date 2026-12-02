# 我怎样和 AI 一起改这页 Agent Session Log


根据实际版本的修改过程整理成对话。Dialogue reconstructed from the project revisions.



## 我 · 第一次提要求 / Me · First prompt

我想用 “The cell” 这半句话讲清楚语言模型是怎么接着往下写的。注意力可以放个表，最后加一个采样按钮，让读者自己试试。

Could we use “The cell” to show how a language model continues a sentence? An attention table and a sampling button would give readers something to explore.



## AI · 初版 / AI · First draft

我做了一张注意力表，展示 cell 分给两个位置的权重。采样按钮会从候选里挑一个 token，比如 divides。

The attention table shows the two weights for cell. The sampling button picks a token, such as divides.



## 我 · 试用后追问 / Me · After trying it

我点完只看到一个 “divides”，然后呢？能不能直接让我看到模型下一轮拿到的是 “The cell divides”？还有，表里为什么是 30% 和 70%？给我一组能跟着算的 Q、K、V，顺便指出哪一格因为是未来位置被遮住了。

After I click, I only see “divides.” Can you show the full text that the model would read next? And where do 30% and 70% come from? Give me Q, K and V values I can work through, and show which future position is masked.



## AI · 修改后 / AI · Revised version

我加了一个二维算例，从点积和缩放算到 softmax，再用权重对 V 加权。采样结果下方会显示拼好的下一轮前缀。上线后点击贪心解码，页面显示了 The cell divides。

I added a two-dimensional example that goes from dot products and scaling to softmax and the weighted sum of V. The demo now shows the resulting prefix. In the live check, greedy decoding displayed The cell divides.



