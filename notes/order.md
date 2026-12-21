[← 回到主页](https://github.com/xiaopangF)　·　[English](order.en.md)

# 编号变了，搜索树为什么也变了？

**GraphLab 实验手记 01**　·　最小顶点覆盖

给一张图的顶点重新编号，最小顶点覆盖的大小不会变。可在 `WS_306` 这张图上，求解器在五种编号下访问的节点总数分别为 **13、124、143、116、93**。我想弄清楚，编号究竟在哪一步影响了算法。

## 从一个三角形说起

要用顶点覆盖三角形的三条边，至少得选两个顶点。只选一个，对面的那条边就漏掉了。

同理，在一个有 $s$ 个顶点的团里，最多只能漏选一个顶点。把图的全部顶点分成 $q$ 个互不相交的团，单个顶点也算一个团。只看各个团内部的边，就至少要选 $n-q$ 个顶点。团之间的边可能让这个数继续增加，所以它是下界。

[求解器](https://github.com/xiaopangF/GraphLab/blob/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/src/measure.inc)每次从候选点里取编号最小的点，随后只保留与团内所有点都相邻的候选点。换一种编号，就可能得到另一种划分。

| 编号 | 根节点团数 | 覆盖下界 | k = 25 的节点数 | k = 26 的节点数 | 合计 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 原始 | 14 | 26 | 1 | 12 | **13** |
| 1 | 18 | 22 | 49 | 75 | 124 |
| 2 | 17 | 23 | 55 | 88 | **143** |
| 3 | 18 | 22 | 61 | 55 | 116 |
| 4 | 17 | 23 | 63 | 30 | 93 |

这张图有 40 个顶点，最优解是 26。原编号把顶点分成 14 个团，下界恰好是 26，预算 25 当场就被排除。编号 2 得到的下界只有 23，求解器得继续往下搜。

但编号 2 和 4 的根节点下界相同，搜索量却相差 50 个节点。**仅凭根节点的下界，解释不了整棵树。**

## 把两个顺序拆开

编号还会影响并列最大度顶点的选择。为了单独观察分团顺序，我把图的编号和分团时的优先级交叉组合。每一行固定输入编号、归约规则和分支的平局处理方式，每一列只指定贪心分团时优先取哪个点。优先级按原始顶点身份映射，在每次递归时使用。

每格是 `clique` 模式下两个预算的搜索节点数之和，包含根节点。对角线对应原实验，25 组一共运行 50 次。

| 编号 ↓ · 分团顺序 → | 0 | 1 | 2 | 3 | 4 |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | **13** | 117 | 57 | 77 | 67 |
| 1 | 12 | **124** | 74 | 118 | 102 |
| 2 | 11 | 169 | **143** | 123 | 137 |
| 3 | 14 | 136 | 162 | **116** | 152 |
| 4 | 13 | 117 | 91 | 119 | **93** |

先横着看第一行。保留原始编号，只把分团顺序从 0 改成 1，节点数就从 **13 增至 117**。再竖着看第一列。沿用原始分团顺序，五种编号下只访问了 **11 至 14** 个节点。

这也给了我一个更具体的问题。第一列这么稳定，是因为图本身的局部结构，还是原始顺序恰好给出了很紧的下界？下一步可以在其他图上重复这组对照，同时记录每一层的剪枝次数。

> 这是从 30 张图中挑出的一个极端案例。11 倍是这张图原实验里最大与最小搜索节点数的比值，不能推成平均加速比。下面的对照只比较节点数，优先级查找的额外开销没有计入任何耗时结论。

## 复现

[原始数据](https://github.com/xiaopangF/GraphLab/blob/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/results/study.csv) · [输入图](https://github.com/xiaopangF/GraphLab/blob/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/study_graphs/WS_306_0.txt) · [重编号过程](https://github.com/xiaopangF/GraphLab/blob/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/study.py) · [分支实现](https://github.com/xiaopangF/GraphLab/blob/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/src/solver.hpp)

在 [GraphLab 的这个版本](https://github.com/xiaopangF/GraphLab/tree/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/) 根目录下，用 Python 3 和 g++ 运行下面的代码。脚本在临时副本里修改分团时的选点优先级，核对五张输入的边集和所有返回的覆盖，退出时清理副本。

<details>
<summary>展开复现代码</summary>

```python
# Run from the GraphLab repository root with Python 3 and g++.
from pathlib import Path
import json, random, shutil, subprocess, tempfile

def edges(order):
    lines = Path(f'study_graphs/WS_306_{order}.txt').read_text().splitlines()
    return {tuple(map(int, line.split())) for line in lines[1:]}

# p[i] gives the new label of original vertex i (zero-based).
perms = []
for order in range(5):
    p = list(range(40))
    if order:
        random.Random(30600 + order).shuffle(p)
    assert {tuple(sorted((p[a-1]+1, p[b-1]+1))) for a,b in edges(0)} == edges(order)
    perms.append(p)

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    shutil.copytree('src', root / 'src')
    file = root / 'src/measure.inc'
    src = file.read_text()
    assert src.count('int v=first(candidates);') == 1
    file.write_text(src.replace('int v=first(candidates);', '''
        int v=first(candidates);
        for (Mask t=candidates; t; t&=t-1)
            if (priority[first(t)] < priority[v]) v=first(t);
    '''))
    main = root / 'src/main.cpp'
    main.write_text('int priority[40];\n' + main.read_text().replace(
        'Graph g(n);', 'if (n!=40) return 2; for(int &x:priority) cin>>x; Graph g(n);'))
    exe = root / 'check'
    subprocess.run(['g++','-std=c++17','-O2',str(main),'-o',str(exe)], check=True)
    for r, labels in enumerate(perms):
        row = []
        graph = Path(f'study_graphs/WS_306_{r}.txt').read_text()
        for order in perms:
            ranks = [order[labels.index(i)] for i in range(40)]
            data = graph.replace('40 80', '40 80 ' + ' '.join(map(str, ranks)), 1)
            pair = []
            for k in (25, 26):
                result = json.loads(subprocess.check_output(
                    [str(exe),'clique',str(k),'7'], input=data, text=True))
                assert result['yes'] == (k == 26)
                if k == 26:
                    cover = set(result['vertices'])
                    assert len(cover) == 26 and all(a in cover or b in cover for a,b in edges(r))
                pair.append(result['nodes'])
            row.append(pair)
        print(r, row, list(map(sum, row)))
```

</details>
