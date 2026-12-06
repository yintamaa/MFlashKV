# MFlashKV 入门十一站

面向零基础读者的中文导读，把论文《MFlashKV: LLM Model and Storage Infrastructure Co-Design
for High-Performance Sparse Attention Serving》和本仓库的代码串成一条学习路径。

打开 [`index.html`](index.html) 即可阅读（单文件，无构建步骤，无外部依赖除 Google Fonts）。

## 它讲什么

| 站 | 内容 |
|---|---|
| 01–02 | KV cache 是什么、为什么在多轮 agent 场景下会撑爆内存；HBM / DRAM / SSD 的容量与价格差 |
| 03 | 稀疏注意力如何让 SSD 卸载成立；16 token 对齐一个 4 KiB 页的道理 |
| 04 | 核心难题：read set 知道得太晚。朴素卸载 / Janus 推测预取 / MFlashKV 2 层 lookahead 的时间线对比 |
| 05 | 窗口里还要放下 Softmax Pool 和 cache planner；本仓库在整篇论文中的位置 |
| 06–08 | NVMe 队列机制 → RDMA → 两者拼成 GPU 直驱远端 SSD |
| 09 | `submit` / `finish` 为什么拆成两个 kernel，以及为什么能被 CUDA Graph 捕获 |
| 10–11 | 源码阅读顺序、读码时会撞到的概念、硬件门槛与写操作的破坏性 |
| 附 | 术语速查 |

正文含 5 张手写 SVG 机制图：存储三层对照、三方案时间线、NVMe 队列七步流转、
数据路径对比、submit/finish 双时间线。

## 范围说明

本仓库对应论文第 7 节 GPU-Driven Access Across Nodes。模型侧的 lookahead 训练、
Softmax Pool、cache planner 均不在代码中，导读里对这些部分只做概念交代。

文中所有数字出自论文。本目录是 fork 中新增的学习材料，不属于上游仓库。
