---
title: 'GraphCast'
date: 2026-10-27
permalink: /posts/2026/10/graphcast/
typora-copy-images-to: ../images/posts
tags:
  - AI for Science
  - 气象预报
  - 论文笔记

---

## GraphCast量化指标

* 1min完成全球0.25°数百个（227）天气变量超过10天的预测
* 模型参数量：36.7M

## GraphCast

input：当前和6h前的天气状态（t0, t-6）  
output：未来6h的天气状态 t+6  
autoregressive：<=> rolled out，feeding its own predictions back in as input, to generate an arbitrarily long trajectory of weather states   

### 模型架构

基于GNN，采用经典的“Encoder—Processor—Decoder”架构  
编码器负责将经纬度网格映射到球面图；  
处理器负责多尺度图上的信息传递，学习不同位置间的相互作用；  
解码器负责恢复天气状态。

<img src="../images/posts/image-20261027145528473.png" alt="image-20261027145528473" style="zoom:50%;" />    

#### Encoder

```
(C, H, W): 网格数共计721 x 1440 = 1,038,240
    ↓ single GNN layer
 multi-mesh: N_mesh = 40,962
```

