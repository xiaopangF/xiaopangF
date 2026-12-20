<p align="center"><img src="assets/qing-shui.svg" width="100%" alt="XiaopangF · UESTC · 且将新火试新茶，诗酒趁年华。" /></p>

<p align="center"><a href="https://www.zhihu.com/people/mo-shang-qing-hua-13-67">Zhihu</a>　·　<a href="mailto:18235977610@163.com">Email</a>　·　<a href="https://github.com/xiaopangF/xiaopangF/blob/main/README.md">中文版</a></p>

Hi, I’m **XiaopangF**. I study artificial intelligence at the University of Electronic Science and Technology of China (UESTC), where I started in 2025.

I’m interested in **graph algorithms, machine learning and computer systems**. I like taking a question from a textbook and writing a small experiment to see what happens on a real machine.

### Selected projects

<table>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/xiaopangF/GraphLab"><img src="assets/graph.svg" alt="GraphLab" width="100%" /></a><br />How can relabeling a graph make a vertex cover solver visit 11× as many nodes?</td>
    <td width="50%" valign="top"><a href="https://github.com/xiaopangF/MathRAG"><img src="assets/math.svg" alt="MathRAG" width="100%" /></a><br />A calculus textbook search engine that cites the pages behind each answer.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/xiaopangF/RMSnorm-CUDA"><img src="assets/cuda.svg" alt="RMSnorm-CUDA" width="100%" /></a><br />CUDA kernels for RMSNorm, checked against PyTorch for accuracy and speed.</td>
    <td width="50%" valign="top"><a href="https://github.com/xiaopangF/Tau-zero-shot-MAPT"><img src="assets/tau.svg" alt="Tau-zero-shot-MAPT" width="100%" /></a><br />Zero-shot scoring of 8,379 possible single amino acid substitutions in Tau.</td>
  </tr>
</table>

### Lab notes · Does a smaller search tree mean a faster solver?

In GraphLab, I tested four vertex cover solvers on 30 graphs. Adding clique pruning to a maximum-degree baseline cut the node count by **52.0%** and runtime by **24.3%**. Adding a more expensive rule for breaking ties cut the node count by **56.4%** relative to the same baseline, but runtime fell by just **0.3%**.

Next I want to find out how much of the variation under relabeling comes from the order in which the solver builds cliques.

[Results](https://github.com/xiaopangF/GraphLab/blob/main/results/comparison.csv) · [Reproduction guide](https://github.com/xiaopangF/GraphLab/blob/main/REPRODUCTION.md)

### Below the surface of C

- [Arrays and caches](https://github.com/xiaopangF/Cache-Array-Lab) · Why does scanning a matrix by rows or by columns change how long it takes?
- [Linked lists and page faults](https://github.com/xiaopangF/linux-memory-lab) · What changes when a memory pool replaces one allocation per node?
- [Recursion and stack frames](https://github.com/xiaopangF/stack_frame_lab) · What does each call leave on the stack, and when does a deep DFS run out of space?

<details>
<summary>Tools, reading and study plans</summary>

- **Tools** · C / C++, Python, PyTorch, CUDA, Linux and Git. I also use TensorFlow, Hugging Face, Docker and Jupyter.
- **On my desk** · Yan Weimin’s *Data Structures in C*, the Chinese and English editions of *Computer Systems: A Programmer’s Perspective*, and selected chapters of *Deep Learning*.
- **Next** · Study computer architecture and operating systems, practice algorithms, work through CS224N, fine-tune an open model and write up experiments on Zhihu.
- **Coursework** · My project on C through computer architecture and data structures received an Outstanding Project award in Data Structures and Algorithms.

</details>

### Away from the keyboard

**Calligraphy** · I practice by copying Yan Zhenqing’s *Yan Qinli Stele*. I especially love the changing rhythm of Su Shi’s *Cold Food Observance*.

**Table tennis** · Watching Fan Zhendong play makes me more nervous than playing a match myself.

**Basketball** · Always up for a pickup game, even if my shot is a work in progress.
