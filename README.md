<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/moon.svg" /><img width="100%" src="assets/qing-shui.svg" alt="XiaopangF · UESTC · 且将新火试新茶，诗酒趁年华。" /></picture>

<p align="center"><a href="https://www.zhihu.com/people/mo-shang-qing-hua-13-67">知乎</a>　·　<a href="mailto:18235977610@163.com">邮箱</a>　·　<a href="https://github.com/xiaopangF/xiaopangF/blob/main/README.en.md">English</a></p>

你好，我是 **小胖F**，电子科技大学计算机科学与工程学院 2025 级人工智能本科生。

大一，我从生物医学工程转到人工智能。做新生项目时，我想知道能不能用机器学习预测 Tau 蛋白的磷酸化位点。最近写图算法时，一个看似无关紧要的细节引起了我的注意。

**同一张图，只换顶点编号，为什么求解器访问的搜索节点会从 13 个增至 143 个？** [查看实验手记 ↗](https://github.com/xiaopangF/xiaopangF/blob/main/notes/order.md)

### <img src="assets/chapter-1.svg" width="23" height="23" align="middle" alt="" />　项目选集

<p align="center"><a href="https://github.com/xiaopangF/GraphLab"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/graph-ink.svg" /><img width="49%" src="assets/graph.svg" alt="GraphLab · 只换顶点编号，同一张图的搜索节点数为什么相差 11 倍？" /></picture></a> <a href="https://github.com/xiaopangF/MathRAG"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/math-ink.svg" /><img width="49%" src="assets/math.svg" alt="MathRAG · 把高数教材做成问答系统，让答案能追溯到原书页码。" /></picture></a><br />
<a href="https://github.com/xiaopangF/RMSnorm-CUDA"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/cuda-ink.svg" /><img width="49%" src="assets/cuda.svg" alt="RMSnorm-CUDA · 用 CUDA 写归一化算子，和 PyTorch 逐项对比误差与耗时。" /></picture></a> <a href="https://github.com/xiaopangF/Tau-zero-shot-MAPT"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/tau-ink.svg" /><img width="49%" src="assets/tau.svg" alt="Tau-zero-shot-MAPT · 用蛋白质语言模型为 Tau 的 8,379 种单点氨基酸替换打分。" /></picture></a></p>

<details>
<summary>从一个问题开始看项目</summary>

- [GraphLab](https://github.com/xiaopangF/GraphLab)　给定一个顶点预算，怎样尽早判断它够不够覆盖所有边？
- [MathRAG](https://github.com/xiaopangF/MathRAG)　问一道高数题，能不能沿着答案里的页码，翻回教材核对定理的适用条件？
- [RMSnorm-CUDA](https://github.com/xiaopangF/RMSnorm-CUDA)　自己写的 RMSNorm 算子和 PyTorch 算得有多接近？换一个输入尺寸，耗时又会怎样？
- [Tau Atlas](https://github.com/xiaopangF/Tau-zero-shot-MAPT)　回到 Tau，这次换了个问题。逐一替换一个氨基酸，蛋白质语言模型会怎样给这 8,379 种变化打分？

</details>

### <img src="assets/chapter-2.svg" width="23" height="23" align="middle" alt="" />　实验手记

**01　换个编号，搜索量差了 11 倍**

在一张有 40 个顶点、80 条边的图上，我想找出最少要选多少个顶点，才能让每条边至少有一个端点被选中。

原编号下，求解器在根节点就能断定 25 个顶点不够。换过编号，它访问了 55 个节点才得到同样的答案。再把预算为 26 的那次搜索算进去，总数从 **13** 变成了 **143**。

固定原始编号，单独改变贪心分团的顺序，搜索节点也能从 13 个增至 117 个。[看 5 × 5 组对照和复现代码 →](https://github.com/xiaopangF/xiaopangF/blob/main/notes/order.md)

**02　搜索树小了，程序就更快吗？**

在 [GraphLab](https://github.com/xiaopangF/GraphLab) 的 30 张测试图上，我比较了两种优化。下图都以最大度分支为基准，刻度范围均为 0 至 60%。

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/results-ink.svg" /><img width="100%" src="assets/results.svg" alt="团剪枝使搜索节点减少 52.0%，耗时减少 24.3%。增加选点评分后，节点减少 56.4%，耗时只减少 0.3%。" /></picture>

只做团剪枝，累计耗时少了 **24.3%**。再给并列候选点打分，搜索节点降幅扩大到 **56.4%**，耗时却只比基准少了 **0.3%**。下一步想把选点和剪枝分别计时，看看时间花在了哪里。

[实验数据](https://github.com/xiaopangF/GraphLab/blob/main/results/comparison.csv) · [复现说明](https://github.com/xiaopangF/GraphLab/blob/main/REPRODUCTION.md)

### <img src="assets/chapter-3.svg" width="23" height="23" align="middle" alt="" />　从一行 C 代码往下看

- [数组与缓存](https://github.com/xiaopangF/Cache-Array-Lab)　同一个二维数组，按行读和按列读，为什么耗时不同？
- [链表与缺页](https://github.com/xiaopangF/linux-memory-lab)　把逐个分配节点换成预分配内存池，缺页次数会怎么变？
- [递归与栈帧](https://github.com/xiaopangF/stack_frame_lab)　一次函数调用在栈上留下了什么？深度优先搜索又是怎么爆栈的？

<details>
<summary>我的学习路线</summary>

- **大一**　从 C 语言和数据结构起步，做了 Tau 磷酸化位点预测项目，从生物医学工程转到人工智能。
- **从课堂到实验**　把数组遍历、链表分配和递归调用写成小实验，观察缓存、缺页和栈帧。
- **最近**　用 GraphLab 研究精确算法，记录每一条剪枝规则省了多少搜索，又增加了多少计算。
- **接下来**　把分团顺序的对照实验扩展到更多图，看看哪些图对顺序特别敏感。

</details>

<details>
<summary>工具、在读书目与学习计划</summary>

- **常用工具**　C / C++、Python、PyTorch、CUDA、Linux、Git。也用 TensorFlow、Hugging Face、Docker 和 Jupyter。
- **书桌上**　严蔚敏《数据结构（C 语言版）》、中英对照的《深入理解计算机系统》和选读中的 *Deep Learning*。
- **下一步**　补齐计组和操作系统基础，继续练算法，学 CS224N，动手微调一个开源模型，把实验写成知乎笔记。
- **课程作品**　《计组与数据结构视角的 C 语言学习专题》获《数据结构与算法》优秀项目。

</details>

### <img src="assets/chapter-4.svg" width="23" height="23" align="middle" alt="" />　合上电脑以后

<img src="assets/brush.svg" width="25" height="25" align="middle" alt="" />　**书法**　平时临颜真卿的《颜勤礼碑》，也偏爱苏轼《寒食帖》里忽收忽放的笔势。

<img src="assets/ping.svg" width="25" height="25" align="middle" alt="" />　**乒乓球**　樊振东的老球迷。看他打到局点，比自己上场还紧张。

<img src="assets/hoops.svg" width="25" height="25" align="middle" alt="" />　**篮球**　水平一般，球瘾不小。有人喊打球，我就想去。

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/ding-feng-bo-ink.svg" /><img width="100%" src="assets/ding-feng-bo.svg" alt="竹杖芒鞋轻胜马，谁怕？一蓑烟雨任平生。—— 苏轼《定风波》" /></picture>
