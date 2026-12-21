[← Profile](https://github.com/xiaopangF/xiaopangF/blob/main/README.en.md)　·　[中文版](order.md)

# Why does relabeling change the search tree?

**GraphLab note 01** · Minimum vertex cover

Relabeling a graph preserves the minimum vertex cover size. Yet on the same graph, `WS_306`, five labelings led to **13, 124, 143, 116 and 93** search nodes. Where did the labels enter the algorithm?

## Start with a triangle

Covering a triangle takes at least two vertices. Pick just one and the opposite edge remains uncovered.

In a clique of size $s$, at most one vertex can be left out. Partition all vertices into $q$ disjoint cliques, counting singletons. Covering just the internal edges requires at least $n-q$ vertices. Edges between cliques can raise the cost, so this is a lower bound.

The [solver](https://github.com/xiaopangF/GraphLab/blob/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/src/measure.inc) takes the smallest available label and keeps only candidates adjacent to every member of the current clique. Relabeling can change that partition.

| Labels | Root cliques | Lower bound | Nodes at k = 25 | Nodes at k = 26 | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| Original | 14 | 26 | 1 | 12 | **13** |
| 1 | 18 | 22 | 49 | 75 | 124 |
| 2 | 17 | 23 | 55 | 88 | **143** |
| 3 | 18 | 22 | 61 | 55 | 116 |
| 4 | 17 | 23 | 63 | 30 | 93 |

The graph has 40 vertices and an optimum of 26. With the original labels, 14 cliques give a lower bound of 26, ruling out budget 25 at the root. Labeling 2 yields a bound of only 23, so the solver has to branch.

Labelings 2 and 4 share the same root bound but differ by 50 nodes. **The root bound alone cannot explain the whole tree.**

## Separate the two orders

Labels also break ties between maximum-degree vertices. Each row fixes the input labels, reduction rules and branching tie-breaks. Columns vary the greedy clique priority, mapped by original vertex identity and used at every recursive call.

Each cell sums the search nodes, including roots, at both budgets in `clique` mode. The diagonal reproduces the original runs. The 25 pairs required 50 solver calls.

| Labels ↓ · Priority → | 0 | 1 | 2 | 3 | 4 |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | **13** | 117 | 57 | 77 | 67 |
| 1 | 12 | **124** | 74 | 118 | 102 |
| 2 | 11 | 169 | **143** | 123 | 137 |
| 3 | 14 | 136 | 162 | **116** | 152 |
| 4 | 13 | 117 | 91 | 119 | **93** |

Read across the first row. With original labels, changing only clique priority from 0 to 1 raises the total from **13 to 117**. Now read down the first column. Keeping the original priority limits the range to **11–14** nodes across all five labelings.

What makes the first column so stable? I’d like to repeat the comparison on other graphs and record how often pruning succeeds at each depth.

> This is an extreme case chosen from 30 graphs. The 11× ratio compares the largest and smallest node counts in the original experiment on this graph. It says nothing about average speedup. The follow-up compares node counts only, since the priority lookup adds work.

## Reproduce the experiment

[Raw data](https://github.com/xiaopangF/GraphLab/blob/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/results/study.csv) · [Input graph](https://github.com/xiaopangF/GraphLab/blob/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/study_graphs/WS_306_0.txt) · [Permutations](https://github.com/xiaopangF/GraphLab/blob/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/study.py) · [Branching](https://github.com/xiaopangF/GraphLab/blob/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/src/solver.hpp)

Run the code from the root of [this GraphLab revision](https://github.com/xiaopangF/GraphLab/tree/705c8c3eb6608de3b45bd2aa1035ca9e23b43896/) with Python 3 and g++. It changes clique priority in a temporary copy, checks the five edge sets and every returned cover, then removes the copy.

<details>
<summary>Show reproduction code</summary>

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
