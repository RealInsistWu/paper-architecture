# 重组示例与设计来源

## 例一　先解释选择标准，再构造满足标准的对象

设某篇最小化论文的执行顺序是选取分解 $D$，求固定分解下的最优补全 $X$，还原原问题的解。原稿一上来讲怎样挑分解，读者要到最后才知道为何这么挑。假设稿件已证明对允许的 $D$ 有

$$
f(D)\le \rho L+\Delta(D)-S(D),
$$

其中 $f(D)$ 为补全后的最小总代价，$L$ 为最优值的下界。作者还证明能找到使 $S(D)\ge\Delta(D)$ 的分解。适合如下安排。

| 位置 | 工作 |
| --- | --- |
| 3.1 From a Decomposition to a Feasible Solution | 说明什么可以自由选择，怎样补全，总代价包括什么。 |
| 3.2 Sufficient Conditions for the Approximation Guarantee | 定义能读懂两个结果的量，陈述固定分解的估计和选择分解的保证。 |
| 3.3 The Algorithm and Its Guarantee | 先选分解，再求补全。把第二个结果代入第一个结果，说明解的可行性、代价与运行时间。 |
| 4 Optimizing the Completion | 解释固定分解后如何精确优化，以及为什么能证明上述上界。 |
| 5 Choosing the Decomposition | 证明同一分解上能同时控制额外代价并取得承诺的节省。 |

假设原稿用最小权匹配求解，另构造一个分数点估计代价。第 4 节的开头可以直接点明为何求出最优解后仍需分析。

> Fix a decomposition $D$. We can find a cheapest completion by solving a minimum weight matching problem. To decide which decomposition to use, however, we need to know how the cost of this completion depends on $D$. We obtain an upper bound by averaging the costs of feasible completions. The matching formulation lets us describe this average without listing the completions.

随后可设三个小节，依次给出匹配规约、平均代价的有效条件以及达到所需界的构造。若辅助图上的割已写进第 3 节的定理，就在那里说明怎样得到这张图。可等到第 4 节再讲权重和匹配规约。

第 5 节若采用先固定优先级、再利用平局的做法，节首可以写成下面这样。

> We choose the decomposition in two steps. The first rule bounds the extra cost for every way of breaking ties. We use the remaining freedom to obtain the savings. The difficulty is that choices made in different parts of the decomposition may interfere with one another.

这段话自然引出三个任务。第一步的界对哪些选择有效？怎样取得每项局部节省？为什么这些节省能同时实现？若原稿对每项只分别证明存在，第三步仍是证明缺口。不能只靠修改段落掩盖它。

## 例二　短证明无需六节

考虑无权顶点覆盖的简单算法。先找一个极大匹配 $M$，再取所有匹配端点。读者需要理解“极大”和“匹配”分别用在何处。

> We use the two properties of a maximal matching separately. Maximality ensures that its endpoints cover every edge. Since the matching edges are disjoint, every vertex cover must contain at least one distinct vertex for each of them.

接下来给出贪心过程。若一条边的两个端点均未被选中，它可以加入匹配，违背极大性。任何顶点覆盖至少有 $|M|$ 个顶点，算法取了 $2|M|$ 个。用一次扫描说明实现代价即可。可以在同一节完成算法、正确性和近似比，无需把“极大匹配”改为条件更强的“最大匹配”。

## 例三　识别容易被总览隐藏的错误

| 原稿说法或安排 | 审查时追问 | 结构处理 |
| --- | --- | --- |
| “给每条边赋值”，随后直接相加 | 数值是价格、整数选择、边际概率还是容量？总和代表什么？ | 在第一条公式前说明目标和量的含义。表头标明对哪个量的贡献。 |
| “由两个引理可得” | 一个引理给出的对象是否满足另一个的全部假设？ | 补出代入或构造的关键一步。若对象不同，列缺口。 |
| “对所有对象均成立”，证明中使用额外选择规则 | 规则究竟在哪一步使用？ | 把普遍结论与特选对象的结论分开，无法支持的范围交作者核实。 |
| “先处理空族，再完整重复一般情形” | 若加一个自然的基准对象，极端情形是否自动包含在统一证明中？ | 检查定义、计数和算法在边界仍成立后再合并。否则保留独立处理。 |
| “得到期望上界，所以返回这样的解” | 算法如何识别好解，能否实际实现该选择？ | 区分随机算法的保证与确定性构造，注明缺少的步骤。 |

## 设计来源

下面三项提供了写作流程的参考。使用本技能无需联网、安装这些项目或执行其脚本。

- [kenshi-miyabe/math-research-skills · Exposition refactor](https://github.com/kenshi-miyabe/math-research-skills/blob/main/math-research-skills/write/references/exposition-refactor.md) 提供按章节目标归组、减少跨节记忆负担的思路。
- [VeryMath/AI4Math-Writing · Paper skeleton and logical architecture](https://github.com/VeryMath/AI4Math-Writing/blob/main/skills/paper-writing/skills/paper-skeleton-and-logical-architecture/SKILL.md) 启发了从结果依赖、章节职责和论证缺口生成方案的步骤。
- [haruhisa-enomoto/math-paper-skills · Exposition standard](https://github.com/haruhisa-enomoto/math-paper-skills/blob/main/skills/write-research-paper/references/exposition-standard.md) 提供节首衔接、术语首次出现及独立阅读检查的参考。

另可参考 Rico Zenklusen 的 *A 1.5-Approximation for Path TSP* 中先说明哪些条件足以导出保证、再解决具体构造问题的写法。本文档的示例独立于该论文。
