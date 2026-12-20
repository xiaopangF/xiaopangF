<p align="center"><img src="assets/qing-shui.svg" width="100%" alt="XiaopangF · UESTC · 且将新火试新茶，诗酒趁年华。" /></p>

<p align="center"><a href="https://www.zhihu.com/people/mo-shang-qing-hua-13-67">知乎</a>　·　<a href="mailto:18235977610@163.com">邮箱</a>　·　<a href="https://github.com/xiaopangF/xiaopangF/blob/main/README.en.md">English</a></p>

你好，我是 **小胖F**，电子科技大学计算机科学与工程学院 2025 级人工智能本科生。

我对**图算法、机器学习和计算机系统**感兴趣。读书时遇到一个有意思的结论，我喜欢写个小程序，看看它在真实机器上跑起来是什么样。

### 项目选集

<table>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/xiaopangF/GraphLab"><img src="assets/graph.svg" alt="GraphLab" width="100%" /></a><br />只换顶点编号，同一张图的搜索节点数为什么相差 11 倍？</td>
    <td width="50%" valign="top"><a href="https://github.com/xiaopangF/MathRAG"><img src="assets/math.svg" alt="MathRAG" width="100%" /></a><br />把高数教材做成问答系统，让答案能追溯到原书页码。</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/xiaopangF/RMSnorm-CUDA"><img src="assets/cuda.svg" alt="RMSnorm-CUDA" width="100%" /></a><br />用 CUDA 写归一化算子，和 PyTorch 逐项对比误差与耗时。</td>
    <td width="50%" valign="top"><a href="https://github.com/xiaopangF/Tau-zero-shot-MAPT"><img src="assets/tau.svg" alt="Tau-zero-shot-MAPT" width="100%" /></a><br />用蛋白质语言模型为 Tau 的 8,379 种单点氨基酸替换打分。</td>
  </tr>
</table>

### 实验手记 · 搜索树变小了，程序就一定更快吗？

我在 GraphLab 里用 30 张图比较了四种顶点覆盖算法。以最大度分支为基准，加入团剪枝后，搜索节点少了 **52.0%**，累计耗时少了 **24.3%**。再给并列的候选点逐一打分，节点数比基准少了 **56.4%**，耗时却只省下 **0.3%**。

下一步我想把选点顺序固定下来，只改变贪心划分团的顺序，看看它能解释多少由顶点编号引起的性能波动。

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

**书法**　平时临颜真卿的《颜勤礼碑》，也偏爱苏轼《寒食帖》里忽收忽放的笔势。

**乒乓球**　樊振东的老球迷。看他打到局点，比自己上场还紧张。

**篮球**　水平一般，球瘾不小。有人喊打球，我就想去。
