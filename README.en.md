<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/moon.svg" /><img width="100%" src="assets/qing-shui.svg" alt="XiaopangF · UESTC · 且将新火试新茶，诗酒趁年华。" /></picture>

<p align="center"><a href="https://www.zhihu.com/people/mo-shang-qing-hua-13-67">Zhihu</a>　·　<a href="mailto:18235977610@163.com">Email</a>　·　<a href="https://github.com/xiaopangF/xiaopangF/blob/main/README.md">中文版</a></p>

Hi, I’m **XiaopangF**. I started studying AI at the University of Electronic Science and Technology of China (UESTC) in 2025.

I like turning textbook ideas into small experiments in graph algorithms, machine learning and computer systems. **Does the code behave the way the math predicts?**

### Selected projects

<p align="center"><a href="https://github.com/xiaopangF/GraphLab"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/graph-ink.svg" /><img width="49%" src="assets/graph.svg" alt="GraphLab · How can relabeling a graph make a vertex cover solver visit 11× as many nodes?" /></picture></a> <a href="https://github.com/xiaopangF/MathRAG"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/math-ink.svg" /><img width="49%" src="assets/math.svg" alt="MathRAG · A calculus textbook search engine that cites the pages behind each answer." /></picture></a><br />
<a href="https://github.com/xiaopangF/RMSnorm-CUDA"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/cuda-ink.svg" /><img width="49%" src="assets/cuda.svg" alt="RMSnorm-CUDA · CUDA kernels for RMSNorm, checked against PyTorch for accuracy and speed." /></picture></a> <a href="https://github.com/xiaopangF/Tau-zero-shot-MAPT"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/tau-ink.svg" /><img width="49%" src="assets/tau.svg" alt="Tau-zero-shot-MAPT · Zero-shot scoring of 8,379 possible single amino acid substitutions in Tau." /></picture></a></p>

<details>
<summary>What does each project explore?</summary>

- [GraphLab](https://github.com/xiaopangF/GraphLab) · How can relabeling a graph make a vertex cover solver visit 11× as many nodes?
- [MathRAG](https://github.com/xiaopangF/MathRAG) · A calculus textbook search engine that cites the pages behind each answer.
- [RMSnorm-CUDA](https://github.com/xiaopangF/RMSnorm-CUDA) · CUDA kernels for RMSNorm, checked against PyTorch for accuracy and speed.
- [Tau-zero-shot-MAPT](https://github.com/xiaopangF/Tau-zero-shot-MAPT) · Zero-shot scoring of 8,379 possible single amino acid substitutions in Tau.

</details>

### Lab notes · Does a smaller search tree mean a faster solver?

In [GraphLab](https://github.com/xiaopangF/GraphLab), I compared two ways to speed up vertex cover search on 30 graphs. Both use a maximum-degree baseline and the same 0–60% scale.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/results-en-ink.svg" /><img width="100%" src="assets/results-en.svg" alt="Clique pruning reduced nodes by 52.0% and time by 24.3%. With tie-breaking, the reductions were 56.4% and 0.3%." /></picture>

Scoring tied candidates took work of its own. With both optimizations the solver visited **56.4% fewer nodes** but saved only **0.3% in runtime**. Next I’ll fix the branching order and vary only the order used to build cliques.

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

<img src="assets/brush.svg" width="25" height="25" align="middle" alt="" />　**Calligraphy** · I practice by copying Yan Zhenqing’s *Yan Qinli Stele*. I especially love the changing rhythm of Su Shi’s *Cold Food Observance*.

<img src="assets/ping.svg" width="25" height="25" align="middle" alt="" />　**Table tennis** · Watching Fan Zhendong play makes me more nervous than playing a match myself.

<img src="assets/hoops.svg" width="25" height="25" align="middle" alt="" />　**Basketball** · Always up for a pickup game, even if my shot is a work in progress.
