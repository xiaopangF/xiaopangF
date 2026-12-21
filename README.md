<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/moon.svg" /><img width="100%" src="assets/qing-shui.svg" alt="XiaopangF · UESTC · 且将新火试新茶，诗酒趁年华。" /></picture>

<p align="center"><a href="https://www.zhihu.com/people/mo-shang-qing-hua-13-67">知乎</a>　·　<a href="mailto:18235977610@163.com">邮箱</a>　·　<a href="https://github.com/xiaopangF/xiaopangF/blob/main/README.en.md">English</a></p>

你好，我是 **小胖F**，电子科技大学计算机科学与工程学院 2025 级人工智能本科生。

我喜欢把课本上的问题写成小实验。从图算法到机器学习，再到计算机系统，我最想弄清楚的是：**代码跑起来，和纸上推的一样吗？**

### 项目选集

<p align="center"><a href="https://github.com/xiaopangF/GraphLab"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/graph-ink.svg" /><img width="49%" src="assets/graph.svg" alt="GraphLab · 只换顶点编号，同一张图的搜索节点数为什么相差 11 倍？" /></picture></a> <a href="https://github.com/xiaopangF/MathRAG"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/math-ink.svg" /><img width="49%" src="assets/math.svg" alt="MathRAG · 把高数教材做成问答系统，让答案能追溯到原书页码。" /></picture></a><br />
<a href="https://github.com/xiaopangF/RMSnorm-CUDA"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/cuda-ink.svg" /><img width="49%" src="assets/cuda.svg" alt="RMSnorm-CUDA · 用 CUDA 写归一化算子，和 PyTorch 逐项对比误差与耗时。" /></picture></a> <a href="https://github.com/xiaopangF/Tau-zero-shot-MAPT"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/tau-ink.svg" /><img width="49%" src="assets/tau.svg" alt="Tau-zero-shot-MAPT · 用蛋白质语言模型为 Tau 的 8,379 种单点氨基酸替换打分。" /></picture></a></p>

<details>
<summary>四个项目，各自解决什么问题？</summary>

- [GraphLab](https://github.com/xiaopangF/GraphLab)　只换顶点编号，同一张图的搜索节点数为什么相差 11 倍？
- [MathRAG](https://github.com/xiaopangF/MathRAG)　把高数教材做成问答系统，让答案能追溯到原书页码。
- [RMSnorm-CUDA](https://github.com/xiaopangF/RMSnorm-CUDA)　用 CUDA 写归一化算子，和 PyTorch 逐项对比误差与耗时。
- [Tau-zero-shot-MAPT](https://github.com/xiaopangF/Tau-zero-shot-MAPT)　用蛋白质语言模型为 Tau 的 8,379 种单点氨基酸替换打分。

</details>

### 实验手记　·　搜索树小了，程序就更快吗？

在 [GraphLab](https://github.com/xiaopangF/GraphLab) 里，我用 30 张图测试了两种优化。下图以最大度分支为基准，两边的刻度都是 0 至 60%。

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/results-ink.svg" /><img width="100%" src="assets/results.svg" alt="团剪枝使搜索节点减少 52.0%，耗时减少 24.3%。增加选点评分后，节点减少 56.4%，耗时只减少 0.3%。" /></picture>

给并列候选点逐一打分后，搜索节点少了 **56.4%**，累计耗时却只省了 **0.3%**。选点本身也要花时间。下一步，我想固定选点顺序，看看只改变团划分的顺序，结果会差多少。

[实验数据](https://github.com/xiaopangF/GraphLab/blob/main/results/comparison.csv) · [复现说明](https://github.com/xiaopangF/GraphLab/blob/main/REPRODUCTION.md)

### 从一行 C 代码往下看

- [数组与缓存](https://github.com/xiaopangF/Cache-Array-Lab)　同一个二维数组，按行读和按列读，为什么耗时不同？
- [链表与缺页](https://github.com/xiaopangF/linux-memory-lab)　把逐个分配节点换成预分配内存池，缺页次数会怎么变？
- [递归与栈帧](https://github.com/xiaopangF/stack_frame_lab)　一次函数调用在栈上留下了什么？深度优先搜索又是怎么爆栈的？

<details>
<summary>工具、在读书目与学习计划</summary>

- **常用工具**　C / C++、Python、PyTorch、CUDA、Linux、Git。也用 TensorFlow、Hugging Face、Docker 和 Jupyter。
- **书桌上**　严蔚敏《数据结构（C 语言版）》、中英对照的《深入理解计算机系统》和选读中的 *Deep Learning*。
- **下一步**　补齐计组和操作系统基础，继续练算法，学 CS224N，动手微调一个开源模型，把实验写成知乎笔记。
- **课程作品**　《计组与数据结构视角的 C 语言学习专题》获《数据结构与算法》优秀项目。

</details>

### 合上电脑以后

<img src="assets/brush.svg" width="25" height="25" align="middle" alt="" />　**书法**　平时临颜真卿的《颜勤礼碑》，也偏爱苏轼《寒食帖》里忽收忽放的笔势。

<img src="assets/ping.svg" width="25" height="25" align="middle" alt="" />　**乒乓球**　樊振东的老球迷。看他打到局点，比自己上场还紧张。

<img src="assets/hoops.svg" width="25" height="25" align="middle" alt="" />　**篮球**　水平一般，球瘾不小。有人喊打球，我就想去。
