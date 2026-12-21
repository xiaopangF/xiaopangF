<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/moon.svg" /><img width="100%" src="assets/qing-shui.svg" alt="XiaopangF · UESTC · 且将新火试新茶，诗酒趁年华。" /></picture>

<p align="center"><a href="https://www.zhihu.com/people/mo-shang-qing-hua-13-67">Zhihu</a>　·　<a href="mailto:18235977610@163.com">Email</a>　·　<a href="https://github.com/xiaopangF/xiaopangF/blob/main/README.md">中文版</a></p>

Hi, I’m **XiaopangF**, an AI undergraduate at the University of Electronic Science and Technology of China (UESTC). I joined UESTC in 2025 and switched from biomedical engineering to AI in my first year.

My first-year project asked whether machine learning could predict phosphorylation sites in Tau. Lately, while writing a graph solver, I’ve been puzzling over a different question.

**Why would a solver visit 143 nodes instead of 13 just because I renumbered the vertices?** [Read the experiment ↗](https://github.com/xiaopangF/xiaopangF/blob/main/notes/order.en.md)

### <img src="assets/chapter-1.svg" width="23" height="23" align="middle" alt="" />　Selected projects

<p align="center"><a href="https://github.com/xiaopangF/GraphLab"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/graph-ink.svg" /><img width="49%" src="assets/graph.svg" alt="GraphLab · How can relabeling a graph make a vertex cover solver visit 11× as many nodes?" /></picture></a> <a href="https://github.com/xiaopangF/MathRAG"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/math-ink.svg" /><img width="49%" src="assets/math.svg" alt="MathRAG · A calculus textbook search engine that cites the pages behind each answer." /></picture></a><br />
<a href="https://github.com/xiaopangF/RMSnorm-CUDA"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/cuda-ink.svg" /><img width="49%" src="assets/cuda.svg" alt="RMSnorm-CUDA · CUDA kernels for RMSNorm, checked against PyTorch for accuracy and speed." /></picture></a> <a href="https://github.com/xiaopangF/Tau-zero-shot-MAPT"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/tau-ink.svg" /><img width="49%" src="assets/tau.svg" alt="Tau-zero-shot-MAPT · Zero-shot scoring of 8,379 possible single amino acid substitutions in Tau." /></picture></a></p>

<details>
<summary>Four questions behind the projects</summary>

- [GraphLab](https://github.com/xiaopangF/GraphLab) · How early can a solver tell that a vertex budget is too small to cover every edge?
- [MathRAG](https://github.com/xiaopangF/MathRAG) · Can I follow an answer back to the exact textbook page and check the assumptions of a calculus theorem?
- [RMSnorm-CUDA](https://github.com/xiaopangF/RMSnorm-CUDA) · How closely does my CUDA kernel match PyTorch, and how does input shape affect runtime?
- [Tau Atlas](https://github.com/xiaopangF/Tau-zero-shot-MAPT) · Back to Tau with a different question. How would a protein language model score each of the 8,379 possible single amino acid substitutions?

</details>

### <img src="assets/chapter-2.svg" width="23" height="23" align="middle" alt="" />　Lab notes

**01　Same graph, eleven times the search**

On a graph with 40 vertices and 80 edges, the solver ruled out a cover of size 25 at the root. After relabeling, it took 55 nodes to reach the same conclusion. Across budgets 25 and 26, the total rose from **13** to **143**.

With the original labels fixed, changing only the greedy clique order raised the count from 13 to 117. [See the 5 × 5 experiment and code →](https://github.com/xiaopangF/xiaopangF/blob/main/notes/order.en.md)

**02　Does a smaller search tree mean a faster solver?**

I tested two optimizations on 30 graphs in [GraphLab](https://github.com/xiaopangF/GraphLab). Both plots use maximum-degree branching as the baseline and a scale of 0–60%.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/results-en-ink.svg" /><img width="100%" src="assets/results-en.svg" alt="Clique pruning reduced nodes by 52.0% and time by 24.3%. With tie-breaking, the reductions were 56.4% and 0.3%." /></picture>

Clique pruning alone cut total runtime by **24.3%**. Adding a score to break ties cut the node count by **56.4%** but saved just **0.3%** in runtime relative to the baseline. Next I’d like to time candidate selection and pruning separately.

[Results](https://github.com/xiaopangF/GraphLab/blob/main/results/comparison.csv) · [Reproduction guide](https://github.com/xiaopangF/GraphLab/blob/main/REPRODUCTION.md)

### <img src="assets/chapter-3.svg" width="23" height="23" align="middle" alt="" />　Below the surface of C

- [Arrays and caches](https://github.com/xiaopangF/Cache-Array-Lab) · Why does scanning a matrix by rows or by columns change how long it takes?
- [Linked lists and page faults](https://github.com/xiaopangF/linux-memory-lab) · What changes when a memory pool replaces one allocation per node?
- [Recursion and stack frames](https://github.com/xiaopangF/stack_frame_lab) · What does each call leave on the stack, and when does a deep DFS run out of space?

<details>
<summary>How I got here</summary>

- **First year** · Learned C and data structures, worked on Tau phosphorylation prediction and switched from biomedical engineering to AI.
- **Systems experiments** · Used arrays, linked lists and recursion to explore caching, page faults and stack frames.
- **Now** · Studying exact algorithms in GraphLab and measuring the work each pruning rule saves and adds.
- **Next** · Extend the clique-order experiment to more graphs and investigate which ones are most sensitive to ordering.

</details>

<details>
<summary>Tools, reading and study plans</summary>

- **Tools** · C / C++, Python, PyTorch, CUDA, Linux and Git. I also use TensorFlow, Hugging Face, Docker and Jupyter.
- **On my desk** · Yan Weimin’s *Data Structures in C*, the Chinese and English editions of *Computer Systems: A Programmer’s Perspective*, and selected chapters of *Deep Learning*.
- **Next** · Study computer architecture and operating systems, practice algorithms, work through CS224N, fine-tune an open model and write up experiments on Zhihu.
- **Coursework** · My project on C through computer architecture and data structures received an Outstanding Project award in Data Structures and Algorithms.

</details>

### <img src="assets/chapter-4.svg" width="23" height="23" align="middle" alt="" />　Away from the keyboard

<img src="assets/brush.svg" width="25" height="25" align="middle" alt="" />　**Calligraphy** · I practice by copying Yan Zhenqing’s *Yan Qinli Stele*. I especially love the changing rhythm of Su Shi’s *Cold Food Observance*.

<img src="assets/ping.svg" width="25" height="25" align="middle" alt="" />　**Table tennis** · Watching Fan Zhendong play makes me more nervous than playing a match myself.

<img src="assets/hoops.svg" width="25" height="25" align="middle" alt="" />　**Basketball** · Always up for a pickup game, even if my shot is a work in progress.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaopangF/xiaopangF/main/assets/ding-feng-bo-ink.svg" /><img width="100%" src="assets/ding-feng-bo.svg" alt="Su Shi · Ding Feng Bo · With a bamboo staff and straw sandals, I tread lighter than a horse. Who fears the rain?" /></picture>
