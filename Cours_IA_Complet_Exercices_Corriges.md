# Intelligence Artificielle — 人工智能完整精细教程

**CY Cergy Paris Université — Dr. Daniela Pamplona, Dr. Emmanuel Benard**
**中法双语精细讲解 | 由浅入深 | 练习+解答**

---

## 📚 目录 / Table des Matières

| 部分 | 内容 | 对应课件 |
|------|------|----------|
| **第一部分** | 搜索问题与无信息搜索 (DFS, BFS, UCS) | CM_3, CM_4 |
| **第二部分** | 复杂环境下的局部搜索 (爬山法、模拟退火、遗传算法) | CM_10_11 |
| **第三部分** | 逻辑智能体、命题逻辑、一阶逻辑与推理 | CM_S_14, CM_S_15, CM_S_16 |
| **第四部分** | 规划 (STRIPS, 偏序规划) | CM_S_17 |

---



# 第一部分：搜索问题与无信息搜索
## Partie 1 : Problèmes de Recherche & Recherche Non Informée

> **对应课件 / CM concernés :** CM_3 (Recherche non informée), CM_4 (Recherche informée — début)

---

## 第1章：什么是搜索问题？ / Qu'est-ce qu'un problème de recherche ?

### 1.1 从日常生活理解搜索 / Comprendre la recherche à travers la vie quotidienne

想象你在一座陌生的城市，手机没电了，你需要从火车站走到酒店。你有地图，但你不知道最佳路线。怎么办？你开始搜索——看地图，尝试不同路线，找到一条可行的路径。

这就是人工智能中**搜索问题**的核心：**给定起点和终点，找到一系列动作来实现目标**。

> **简单例子 / Exemple simple :**
> 你在Arad（罗马尼亚的一个城市），想去Bucarest（布加勒斯特）。
> - 你有哪些路可走？（动作/Actions）
> - 每条路有多远？（代价/Coût）
> - 怎么找到去布加勒斯特的路？（搜索/Search）

### 1.2 搜索问题的五个要素 / Les cinq composantes d'un problème de recherche

一个搜索问题由以下五个部分构成：

| 要素 / Élément | 含义 / Signification | 旅行例子 / Exemple voyage |
|:---|:---|:---|
| **状态空间 / Espace d'états** | 世界所有可能的配置 | 罗马尼亚所有城市 |
| **初始状态 / État initial** | 从哪里出发 | Arad |
| **目标测试 / Test de but** | 怎样算到达 | 当前城市 == Bucarest ? |
| **动作与代价 / Actions & Coûts** | 能做什么，代价多大 | 沿公路去相邻城市，代价=距离 |
| **后继函数 / Fonction successeur** | 从一个状态能到哪些状态 | 从Arad可到Sibiu(140km)、Timisoara(118km)、Zerind(75km) |

> **💡 关键理解：** 搜索问题的解是一条从初始状态到目标状态的**路径**（动作序列），而不是目标状态本身。

### 1.3 状态空间图 vs 搜索树 / Graphe d'espace d'état vs Arbre de recherche

这是一个非常重要的区别，初学者最常混淆的概念：

| | 状态空间图 / Graphe d'espace d'état | 搜索树 / Arbre de recherche |
|:---|:---|:---|
| **节点含义** | 每个节点 = 一个状态（只出现一次） | 每个节点 = 一整条**路径** |
| **构建方式** | 静态的数学表示 | 按需动态构建 |
| **状态重复** | 每个状态只出现**一次** | 同一状态可能在多个节点中出现 |

> **🌰 比喻：** 状态空间图像一张完整的地图（静态的），搜索树像你实际走过的路（动态的，你可能会绕路）。

**例如：** 状态空间图中 Sibiu 只出现一次，但在搜索树中，路径 S→A→Sibiu 和路径 S→Sibiu 是两个**不同的节点**，尽管它们都指向同一个城市 Sibiu！

### 1.4 搜索的核心机制 / Le mécanisme central de la recherche

`
通用树搜索算法：
1. 维护一个边缘(Fringe/边界) — 包含待探索的节点
2. 从边缘中选择一个节点进行扩展(Expansion)
3. 生成该节点的所有后继节点，加入边缘
4. 重复，直到找到目标或边缘为空
`

> **🔑 不同搜索算法的唯一区别：以什么顺序从边缘中取出节点！**
> - 用**栈（LIFO）**取出 → **深度优先搜索 (DFS)**
> - 用**队列（FIFO）**取出 → **广度优先搜索 (BFS)**
> - 用**优先队列（最小代价优先）** → **代价一致搜索 (UCS)**

---

## 第2章：无信息搜索算法详解 / Algorithmes de Recherche Non Informée

**无信息的含义：** 算法对离目标还有多远一无所知，只能按照固定规则扩展节点。

### 算法性能的衡量标准 / Critères de comparaison

在分析每个算法时，我们用以下符号：

| 符号 | 含义 |
|:---|:---|
| **b** | 分支因子 — 每个状态平均有多少后继 |
| **d** | 解的深度 — 最短解路径包含的步数 |
| **m** | 搜索树的最大深度（可能是无限的）|
| **C\*** | 最优解的代价 |
| **ε** | 单步动作的最小代价（ε > 0）|

四个评判维度：
- **完备性 / Complétude：** 如果有解，算法保证能找到吗？
- **最优性 / Optimalité：** 算法保证找到最优（代价最低）的解吗？
- **时间复杂度 / Complexité temporelle：** 需要扩展多少个节点？
- **空间复杂度 / Complexité spatiale：** 需要同时存储多少个节点？

---

### 2.1 深度优先搜索 / DFS (Depth-First Search)

#### 🔍 策略思想

> 一条路走到黑，不行再回头。

DFS总是优先扩展**最深**的节点。想象你在走迷宫，你选择一条路一直走下去，直到走不通才回头。

#### ⚙️ 实现方式

`
边缘(Fringe) = 栈(LIFO)
- 取出: pop() → 最新加入的最先取出
- 加入: push() → 新节点放在最前面
`

#### 📊 算法演示（示例图 S→G）

`
      S
     / \
    A   D
   / \   \
  C   B   G
 /
G
`

DFS扩展顺序: **S → A → C → G** (找到目标!)
路径: **S-A-C-G**

#### ✅ 属性分析

| 属性 | 结果 | 解释 |
|:---|:---|:---|
| **完备性** | ✅ 是（有限空间） | 如果状态空间有限，DFS会遍历所有路径 |
| **最优性** | ❌ 否 | DFS找到的是最左边的解，不一定是代价最低的 |
| **时间复杂度** | O(b^m) | 最坏情况需要遍历整棵树 |
| **空间复杂度** | **O(b×m)** | 这是DFS最大的优势！只需存储当前路径上的兄弟节点 |

> **🎯 DFS的核心优势：内存效率极高！** 空间复杂度是**线性的**，这就是为什么在内存受限的情况下DFS非常有用。

> **⚠️ DFS的核心劣势：** 如果搜索树无限深（m=∞），DFS可能沿着一条无限路径一直走下去，永远找不到解。**所以DFS在无限状态空间中不完备！**

#### 🌰 简单例子：二叉树搜索目标13

从数字1出发，successeur(n) = {2n, 2n+1}，目标状态=13。

`
          1
        /   \
       2     3
      / \   / \
     4   5 6   7
    / \ / \/ \ / \
   8 9 10 11 12 13 ...
`

- **BFS顺序**（层序遍历）: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, **13** ✓
- **DFS顺序**: 1, 2, 4, 8, 9, 5, 10, 11, 3, 6, 12, **13** ✓

---

### 2.2 广度优先搜索 / BFS (Breadth-First Search)

#### 🔍 策略思想

> 一层一层来，先看浅的再看深的。

BFS总是优先扩展**最浅**的节点。想象你往池塘里扔石头，涟漪从近到远扩散。

#### ⚙️ 实现方式

`
边缘(Fringe) = 队列(FIFO)
- 取出: deque() → 最早加入的最先取出
- 加入: enque() → 新节点放在最后面
`

#### 📊 算法演示（同图 S→G）

BFS扩展顺序: **S → A → D → C → B → G** (在D的扩展中找到目标!)
路径: **S-D-G**（最短跳数路径！）

#### ✅ 属性分析

| 属性 | 结果 | 解释 |
|:---|:---|:---|
| **完备性** | ✅ 是 | 如果b有限，BFS逐层扩展，最终会找到任何深度的解 |
| **最优性** | ✅ 是（均匀代价） | BFS找到的是**步数最少**的解；如果每一步代价相同，这也是代价最低的解 |
| **时间复杂度** | O(b^d) | 需要扩展大约所有深度≤d的节点 |
| **空间复杂度** | **O(b^d)** ❌ | 这是BFS的最大问题！需要存储所有当前层的节点 |

> **⚠️ BFS的核心劣势：内存爆炸！** 假设b=10, d=10：BFS可能需要存储100亿个节点。这就是为什么BFS不适用于大规模问题。

> **🎯 BFS的核心优势：** 保证找到最浅的解。

---

### 2.3 代价一致搜索 / UCS (Uniform Cost Search)

#### 🔍 策略思想

BFS只关心步数，不关心代价。但现实生活中，不同路的长度不同！UCS修正了这一点：**优先扩展累计代价最低的节点**。

> **🌰 例子：** 从Arad到Bucarest。BFS可能找到步数最少但绕远路的路径；UCS找到真正距离最短的路径。

#### ⚙️ 实现方式

`
边缘(Fringe) = 优先队列 (Priority Queue)
优先级 = g(n) = 从起点到n的累计路径代价
`

#### 📊 算法演示（带代价的图 S→G）

`
        S
     1/   \5
     A     D
   2/ \3   |4
   C   B   G
  1|
   G
`

UCS扩展: **S(g=0) → A(g=1) → C(g=1+2=3) → D(g=5) → B(g=1+3=4) → G(g=3+1=4)** ✓
路径: **S-A-C-G** (代价=4, 最优!)

注意：虽然S-D-G代价是5+4=9，S-A-C-G代价是1+2+1=4，UCS正确选择了后者。

#### ✅ 属性分析

| 属性 | 结果 | 解释 |
|:---|:---|:---|
| **完备性** | ✅ 是 | 只要每步代价≥ε>0，且最优解代价有限 |
| **最优性** | ✅ 是 | UCS系统性地按代价递增顺序扩展，第一个找到的解一定是最优的 |
| **时间复杂度** | O(b^(1+⌊C*/ε⌋)) | 和BFS类似但有效深度取决于代价而非步数 |
| **空间复杂度** | O(b^(1+⌊C*/ε⌋)) | 同样面临内存问题 |

> **💡 UCS的本质：** UCS是按代价等高线来扩展的——代价≤1的所有节点 → 代价≤2的所有节点 → 代价≤3的所有节点 → ...

---

### 2.4 深度受限搜索与迭代加深 / Recherche Limitée & Itérative

#### 深度受限搜索 (Depth-Limited Search)

对DFS加一个深度限制L。超过L的节点不扩展。

- **优点：** 解决了DFS在无限空间中不完备的问题
- **缺点：** 如果解在深度>L的地方，就找不到

#### 迭代加深搜索 (Iterative Deepening Search)

> **核心思想：** 重复运行深度受限DFS，每次增加深度限制1→2→3→...，直到找到解。

`
for depth_limit = 1 to ∞:
    result = DFS_with_limit(depth_limit)
    if result found: return result
`

| 属性 | 结果 |
|:---|:---|
| **完备性** | ✅ 是（如果b有限）|
| **最优性** | ✅ 是（均匀代价时）|
| **时间复杂度** | O(b^d) — 和BFS同级别！ |
| **空间复杂度** | O(b×d) — 和DFS一样低！ |

> **🎯 迭代加深是DFS和BFS的最佳结合：** 内存效率像DFS，最优性像BFS！

**二叉树例子（目标=13, 限制=3）：**
- 深度受限DFS(limit=3): 1, 2, 4, 8, 9, 5, 10, 11, 3, 6, 12, **13** ✓

---

### 2.5 三种核心算法对比 / Tableau Comparatif

| 算法 | 边缘结构 | 完备性 | 最优性 | 时间 | 空间 | 最佳场景 |
|:---|:---|:---|:---|:---|:---|:---|
| **DFS** | 栈 (LIFO) | 有限空间✓ | ✗ | O(b^m) | **O(bm)** | 内存受限 |
| **BFS** | 队列 (FIFO) | b有限✓ | 均匀代价✓ | O(b^d) | O(b^d) | 最浅解 |
| **UCS** | 优先队列 | ε>0✓ | ✓ | O(b^(1+⌊C*/ε⌋)) | 指数级 | 代价敏感 |
| **迭代加深** | 栈(重复) | b有限✓ | 均匀代价✓ | O(b^d) | **O(bd)** | 通用 |

---

## 📝 第1章和第2章 练习题 / Exercices

### 练习1：汉诺塔问题 / Tours de Hanoï (TD1)

**题目 / Énoncé :** N个大小不同的圆盘叠在一根柱子上（按大小顺序，大的在下面），另外两根柱子为空。规则：每次只能移动一个圆盘，且永远不能将大盘放在小盘之上。目标：将所有圆盘移到最右边的柱子。

**(a)** 请提出一种状态表示方法。

**(b)** 初始状态是什么？

**(c)** 从给定状态出发，哪些动作是合法的？

**(d)** 目标状态是什么？

---

**📝 精细解答 / Solution détaillée :**

**(a) 状态表示 / Représentation des états :**

将每根柱子表示为一个 **LIFO列表（栈）**。我们有3根柱子：A、B、C。每个圆盘用其相对大小标识，1=最小, 2=第二小, ..., N=最大。

`
État = (liste_A, liste_B, liste_C)
例: A=[1,2,3], B=[], C=[]  表示3个盘都在A柱
`

**(b) 初始状态 / État initial :**

`
A = [1, 2, ..., N]  (所有盘从小到大叠在A柱)
B = []
C = []
`

**(c) 合法动作 / Actions légales :**

`
从源柱子弹出顶部圆盘 disque = pop(liste_source)
如果 目标柱子为空 或 top(目标柱子) > disque：
    push(目标柱子, disque)
否则：动作非法（不能把大盘放小盘上）
`

**(d) 目标状态 / État but :**

`
A = []
B = []
C = [1, 2, ..., N]  (所有盘按顺序移到C柱)
`

> **💡 汉诺塔的递归特性：** 移动N个盘 = 移动N-1个盘到中间柱 + 移动最大盘到目标柱 + 移动N-1个盘到目标柱。最小步数 = 2^N - 1。

---

### 练习2：传教士与食人族 / Missionnaires et Cannibales (TD1)

**题目 / Énoncé :** 3个传教士和3个食人族在河的一边，有一条船。船最多载2人（不能空船航行）。目标：让所有人都过河。约束：任何时候，任何一边如果传教士人数少于食人族人数（且传教士人数>0），传教士就会被吃掉。

**(a)** 提出一种状态表示。

**(b)** 初始状态和目标状态。

**(c)** 定义后继函数。

**(d)** 代价函数是什么？

**(e)** 总共遍历了多少状态？

---

**📝 精细解答 / Solution détaillée :**

**(a) 状态表示 / Représentation d'état :**

用一个三元组 (m, c, b) 表示**到达岸**上的情况：

| 变量 | 含义 | 取值范围 |
|:---|:---|:---|
| m | 到达岸上传教士数量 | {0, 1, 2, 3} |
| c | 到达岸上食人族数量 | {0, 1, 2, 3} |
| b | 船是否在到达岸 | {0, 1} (1=在到达岸, 0=在出发岸) |

`
总状态数: 4×4×2 = 32
但合法状态只有满足 (m=0) 或 (m=3) 或 (m=c) 的
（即: 要么没传教士，要么传教士和食人族数量相等或全在）
`

**(b) 初始和目标状态 / États initial et but :**

`
初始状态: (0, 0, 0) — 所有人都在出发岸，船在出发岸
目标状态: (3, 3, 1) — 所有人都在到达岸，船在到达岸
`

**(c) 后继函数 / Fonction successeur :**

动作表示为 (nm, nc) = 船上载nm个传教士和nc个食人族。
约束：1 ≤ nm+nc ≤ 2（船至少1人，最多2人）

可能的动作：(0,1), (1,0), (1,1), (0,2), (2,0)

`
如果 b=0（船在出发岸）：
    新状态 = (m+nm, c+nc, 1)   // 送人过去
如果 b=1（船在到达岸）：
    新状态 = (m-nm, c-nc, 0)   // 送人回来
`

**(d) 代价函数 / Fonction de coût :**

`
每次航行代价 = 1（每次划船算一步）
`

**(e) 遍历状态数 / Nombre total d'états parcourus :**

从(0,0,0)出发，有3个合法动作：
- (0,1) → (0,1,1)
- (0,2) → (0,2,1)  
- (1,1) → (1,1,1)

完整状态空间图遍历所有合法状态（共约16个合法状态）。最短解需要约11步。

> **🔑 关键洞察：** 这个问题的状态空间很小（最多32个状态），但约束使得只有一部分状态是合法的。搜索算法需要确保不进入非法状态。

---

### 练习3：DFS/BFS/UCS在具体图上的运行 / Recherche sur graphe (TD2)

**题目 / Énoncé :** 对于下面的图（起点S，终点G），分别计算DFS、BFS、UCS返回的路径。假设在展开时按字母顺序处理。

`
      S
     / \
    A   D
   / \   \
  C   B   G
 /
G
`

带代价版本：
`
        S
     1/   \5
     A     D
   2/ \3   |4
   C   B   G
  1|
   G
`

---

**📝 精细解答 / Solution détaillée :**

**(a) DFS (深度优先) — 按字母顺序（A先于D）：**

`
扩展顺序: S, A, C, G
返回路径: S → A → C → G
`

**(b) BFS (广度优先)：**

`
扩展顺序: S, A, D, C, B, G
返回路径: S → D → G (最短步数路径！)
`

> **注意：** BFS在D层就找到了G，因为G是D的直接后继。这就是层序遍历的优势。

**(c) UCS (代价一致) — 带代价版本：**

`
初始优先队列: [(S, g=0)]

步骤1: 弹出S(g=0)，扩展→ A(g=1), D(g=5)
        PQ = [(A,1), (D,5)]

步骤2: 弹出A(g=1)，扩展→ C(g=1+2=3), B(g=1+3=4)
        PQ = [(C,3), (B,4), (D,5)]

步骤3: 弹出C(g=3)，扩展→ G(g=3+1=4)
        PQ = [(G,4), (B,4), (D,5)]

步骤4: 弹出G(g=4) → 找到目标！
`

`
扩展顺序: S, A, C, G
返回路径: S → A → C → G (代价=4, 最优解！)
`

> **💡 对比：** 
> - BFS找到 S-D-G (2步)，但代价=9（不带代价版本的图）
> - UCS找到 S-A-C-G (3步)，但代价=4
> - **在代价敏感问题中，UCS优于BFS！**

---

### 练习4：A* 算法 / Algorithme A* (TD3)

**题目 / Énoncé :**

1. 给出算法最优性的定义
2. 给出算法完备性的定义
3. 给出A*与UCS的区别

---

**📝 精细解答 / Solution détaillée :**

**(1) 最优性 / Optimalité :**

> 一个算法是最优的，当且仅当它**总是**能找到代价最低的解（即没有其他解的代价更低）。

**(2) 完备性 / Complétude :**

> 一个算法是完备的，当且仅当**如果解存在**，算法**保证**能找到解。

**(3) A\* vs UCS的区别 / Différence entre A\* et UCS :**

| | UCS (代价一致搜索) | A* (A星搜索) |
|:---|:---|:---|
| **评价函数** | f(n) = g(n) | f(n) = g(n) + h(n) |
| **g(n)** | 从起点到n的实际代价 | 从起点到n的实际代价 |
| **h(n)** | — 不使用 | 从n到目标的**估计**代价（启发式函数）|
| **策略** | 只考虑已走过的路 | 同时考虑已走过的路和到目标的预估距离 |
| **效率** | 基准 | 如果h设计得好，比UCS快得多 |
| **最优条件** | ε>0时总是最优 | 当h是**可采纳的**(admissible)时最优 |

> **🌰 比喻：** 
> - UCS像一个人走路只看走过多少路，不管方向
> - A*像一个人走路既看走过的路，又有GPS指示离目标大概还有多远

**A*的核心公式：** (n) = g(n) + h(n)
- g(n): 实际走过的代价
- h(n): 预估还要走的代价（必须 ≤ 真实代价 → 可采纳性/Admissibilité）
- f(n): 整个路径的预估总代价

---



---

# 第二部分：复杂环境下的局部搜索
## Partie 2 : Exploration en Environnements Complexes

> **对应课件 / CM concernés :** CM_10_11 (Exploration en environnements complexes)

---

## 第1章：简单环境 vs 复杂环境 / Environnement Simple vs Complexe

### 1.1 从简单到复杂的思维转变

在第一部分中，我们假设环境是**简单的**：

| 属性 | 简单环境 | 复杂环境 |
|:---|:---|:---|
| **可观察性** | 完全可观察 | 可能部分可观察 |
| **确定性** | 确定性 | 可能随机 |
| **静态性** | 静态（环境不变） | 可能动态 |
| **已知性** | 所有动作结果已知 | 可能未知 |
| **解的形式** | 动作序列 | 可能只需要最终状态 |

> **🌰 核心转变：** 简单环境 → 解 = 怎么走（路径重要）；复杂环境 → 解 = 到哪儿（只需最终状态）。

### 1.2 局部搜索的核心思想 / Idée centrale de la recherche locale

对于很多问题（如八皇后问题），我们**不关心怎么到达**最终状态，**只关心最终状态本身**。

> **💡 关键特征：**
> - **局部的(LOCAL)：** 不系统性地搜索整个空间
> - **有失忆症(AMNÉSIE)：** 不记录走过的路径和访问过的状态
> - **目标：** 在合理时间内找到合理（不一定最优）的解

**优点 / Avantages：**
- 内存使用极少（通常O(1)或O(k)）
- 适用于大规模甚至无限状态空间
- 可以解决**优化问题**（找到最佳状态而非路径）

---

## 第2章：登山算法 / Hill-Climbing (爬山法)

### 2.1 核心思想 / Principe

> 雾中登山，只往高处走。

想象你在大雾中爬珠穆朗玛峰，而且**患有失忆症**——你只能看到脚下几步之内，而且忘了刚才从哪里来的。你的策略：**每一步都往最陡的上坡走**。

### 2.2 算法伪代码 / Pseudo-code

`
函数 HILL-CLIMBING(问题):
    当前状态 = 问题.初始状态
    循环:
        邻居 = 当前状态的所有后继中值最高的那个
        如果 邻居的值 ≤ 当前状态的值:
            返回 当前状态  // 到达峰值(局部最优)
        当前状态 = 邻居
`

### 2.3 八皇后问题示例 / Exemple des 8 Reines

**问题：** 在8×8棋盘上放置8个皇后，使它们互不攻击。

**状态表示：** 每列恰好一个皇后，状态用每列皇后所在行号表示（如 16257483 表示第1列皇后在第1行，第2列皇后在第6行...）

**后继函数：** 移动某一列的皇后到同列其他行 → 8×7 = 56个后继

**启发式函数h：** 互相攻击的皇后对数（**越小越好**，我们要最小化h）

`
例如状态 16257483，计算所有皇后对中互相攻击的对数
h = 17 表示有17对皇后互相攻击
我们想找 h = 0 的状态！
`

### 2.4 三大陷阱 / Les Trois Pièges

| 陷阱 | 图示说明 | 问题 | 解决思路 |
|:---|:---|:---|:---|
| **① 局部极值** | 你到了一个小山头，以为到顶了 | 算法被局部最优困住 | 随机重启 |
| **② 山脊 / Crête** | 一连串的局部最优 | 算法在多个山峰间徘徊 | 允许横向移动 |
| **③ 平台 / Plateau** | 平坦区域，所有邻居值相同 | 无法判断方向 | 允许横向移动 |

> **🌰 比喻：** 你在雾中登山，走到一个小山包觉得到顶了，但其实旁边还有更高的山——这就是局部最大值陷阱。

### 2.5 三种变体 / Trois variantes

| 变体 | 策略 | 特点 |
|:---|:---|:---|
| **随机爬山 / Stochastique** | 按概率随机选择上坡方向 | 收敛慢，但可能找到更好的解 |
| **首选爬山 / Premier choix** | 随机生成后继，取第一个更好的 | 后继多时效率高 |
| **随机重启爬山** | 多次从不同随机起点开始爬山 | 概率逼近1找到全局最优 → **完备！** |

> **🎯 随机重启爬山是完备的！** 给定足够多次重启，几乎一定能找到全局最优解。

---

## 第3章：模拟退火 / Recuit Simulé (Simulated Annealing)

### 3.1 核心思想 / Idée

爬山法从不下山，所以容易被困在局部最优。模拟退火允许**偶尔下山**，但下山的概率逐渐降低。

> **🌰 物理比喻：** 金属加热后原子剧烈运动（高温→容易跳来跳去），慢慢冷却时原子逐渐稳定在最低能量状态（低温→稳定）。算法模拟这个过程。

### 3.2 算法伪代码 / Pseudo-code

`
函数 SIMULATED-ANNEALING(问题, 降温计划):
    当前状态 = 问题.初始状态
    循环 t = 1 to ∞:
        T = 降温计划(t)  // 温度随时间降低
        如果 T = 0: 返回 当前状态
        下一个 = 当前状态的随机后继
        ΔE = 值(下一个) - 值(当前状态)
        如果 ΔE > 0:  // 如果更好，直接接受
            当前状态 = 下一个
        否则:  // 如果更差，以概率接受
            当前状态 = 下一个 以概率 e^(ΔE/T)
`

### 3.3 关键参数 / Paramètres clés

| 参数 | 含义 | 影响 |
|:---|:---|:---|
| **T (温度)** | 系统能量 | T高→接受差解的概率高（探索强）；T低→接近爬山法（开发强） |
| **降温计划** | T如何随时间减小 | 降太快→提前收敛；降太慢→浪费时间 |
| **e^(ΔE/T)** | 接受差解的概率 | ΔE越小（差得不多），T越大→接受概率越高 |

> **💡 直觉：** 一开始T很大，几乎随机游走（全局探索）；随着T减小，越来越像爬山法（局部开发）。

---

## 第4章：局部束搜索 / Local Beam Search

### 4.1 核心思想 / Principe

爬山法只记**1个**状态，束搜索记**k个**状态。类似于有一束探照灯同时搜索。

### 4.2 算法 / Algorithme

`
1. 随机生成 k 个初始状态
2. 每次迭代:
   a. 生成所有 k 个状态的后继
   b. 如果某个后继是目标 → 停止
   c. 从所有后继中选择 k 个最好的 → 继续
`

- **优点：** 并行搜索，聚焦于进展最快的区域
- **缺点：** k个状态可能缺乏多样性，都挤在同一个局部区域

### 4.3 随机束搜索 / Stochastic Beam Search

不选k个最好的，而是按**概率**选择后继（概率与值成正比）。

> **🎯 优势：** 保留多样性，避免所有光束挤在一起。

---

## 第5章：进化算法 & 遗传算法 / Algorithmes Évolutionnaires

### 5.1 生物学灵感 / Inspiration biologique

基于达尔文的**自然选择**理论——适者生存。

| 生物现象 | AI对应 |
|:---|:---|
| **选择 / Sélection** | 适应度高的个体更可能繁殖 |
| **交叉 / Croisement** | 两个父代状态组合产生子代 |
| **变异 / Mutation** | 随机小幅改变（低概率）|

### 5.2 八皇后问题的遗传算法示例

状态编码：16257483（每列皇后的行号）

**适应度函数：** 不互相攻击的皇后对数 → 最大=28（全部不攻击）

**算法过程：**

`
1. 初始种群: 4个随机状态
   状态1: 24748552 适应度=24
   状态2: 32752413 适应度=23
   状态3: 24415124 适应度=20
   状态4: 32543213 适应度=11

2. 选择父代（适应度越高，被选中的概率越大）:
   父1=24748552, 父2=32752413

3. 交叉（随机选择交叉点，比如位置3）:
   父1[1:3]=247 + 父2[4:8]=52413 → 子代=24752413

4. 变异（低概率，如随机改变某列的行号）:
   24752413 → 24762413 (第3列从7变成6)
`

### 5.3 遗传算法伪代码 / Algorithme génétique

`
函数 GENETIC-ALGORITHM(种群, 适应度函数):
    重复:
        新种群 = {}
        权重 = 按适应度加权(种群)
        对于 i = 1 to 种群大小:
            父1, 父2 = 按权重随机选择2个
            子代 = 交叉(父1, 父2)
            如果 (小概率): 子代 = 变异(子代)
            新种群.add(子代)
        种群 = 新种群
    直到 找到合适个体 或 时间耗尽
    返回 最佳个体
`

### 5.4 探索vs开发的平衡 / Exploration vs Exploitation

| 阶段 | 种群特征 | 搜索行为 |
|:---|:---|:---|
| **早期** | 异质(多样性高) | 大步跳跃 → 广域探索 |
| **后期** | 同质(趋于一致) | 小步微调 → 局部开发 |

> **💡 算法对比总结 / Tableau comparatif :**

| 算法 | 内存 | 最优性 | 完备性 | 随机性 |
|:---|:---|:---|:---|:---|
| **爬山法** | O(1) | ✗ | ✗ | ✗ |
| **随机重启爬山** | O(1) | ✗ | ✓ | ✓ |
| **模拟退火** | O(1) | ✓(参数好) | ✓(参数好) | ✓ |
| **局部束搜索** | O(k) | ✗ | ✗ | ✗ |
| **遗传算法** | O(n) | 近似 | ✗ | ✓ |

---

## 📝 第2部分 练习题 / Exercices

### 练习5：局部搜索算法辨识 / Identification d'algorithmes (S12, Exercice 1)

**题目 / Énoncé :** 指出以下每种情况对应的是哪种算法：

a) 局部束搜索，k=1  
b) 局部束搜索，一个初始状态，保留无限多状态  
c) 模拟退火，T=0始终（无终止测试）  
d) 模拟退火，T=∞始终  
e) 遗传算法，种群大小N=1  

---

**📝 精细解答 / Solution détaillée :**

**(a) 局部束搜索 k=1 → 爬山法 (Hill-Climbing)**

> 束搜索只保留1个状态，每次都选最好的那个后继 → 就是标准的爬山法。

**(b) 局部束搜索，1个初始状态，无限保留 → 宽度优先搜索 (BFS)**

> 每次保留**所有**后继（无限保留）→ 这相当于按层次扩展所有节点，和BFS行为一致。

**(c) 模拟退火 T=0 → 爬山法 (Hill-Climbing)**

> T=0时，接受概率 e^(ΔE/0)：如果ΔE>0(更好)，e^(+∞)→不适用；如果ΔE<0(更差)，e^(-∞)→0。所以只接受更好的解 → 就是爬山法。

**(d) 模拟退火 T=∞ → 随机游走 (Random Walk)**

> T=∞时，e^(ΔE/∞)→e^0→1。所以任何后继都被接受（不管好坏）→ 纯随机游走。

**(e) 遗传算法 N=1 → 爬山法 (Hill-Climbing)**

> 种群只有1个个体，没有交叉（需要两个父代），只有变异 → 相当于在单个状态上做随机扰动，本质是爬山法。

---

### 练习6：爬山法在图上的应用 / Hill-Climbing sur graphe (S12, Exercice 2)

**题目 / Énoncé :** 给定以下图，每个状态的代价标在字母下方。初始状态为A。

`
图结构（简化表示）：
A(代价=10) — B(代价=8) — C(代价=6)
|             |             |
D(代价=12) — E(代价=5) — F(代价=3)
|             |             |
G(代价=15) — H(代价=9) — I(代价=1)
`

**(a)** 从A开始，应用爬山法找到最小化代价函数的解。给出每步解释。  
**(b)** 该解是局部最小值还是全局最小值？  
**(c)** 如何修改算法才能找到全局最小值？

---

**📝 精细解答 / Solution détaillée :**

**(a) 爬山法过程（最小化代价）：**

`
从A(代价=10)出发：
  邻居: B(8), D(12)
  → B的代价最低(8<10)，移动到B

从B(代价=8)出发：
  邻居: A(10), C(6), E(5)
  → E的代价最低(5<8)，移动到E

从E(代价=5)出发：
  邻居: B(8), D(12), F(3), H(9)
  → F的代价最低(3<5)，移动到F

从F(代价=3)出发：
  邻居: C(6), E(5), I(1)
  → I的代价最低(1<3)，移动到I

从I(代价=1)出发：
  邻居: F(3), H(9)
  → 所有邻居代价都大于1！停止。
`

`
找到的解: I, 代价=1
路径: A → B → E → F → I
`

**(b) 是否为全局最小值？**

检查所有状态代价：A=10, B=8, C=6, D=12, E=5, F=3, G=15, H=9, **I=1**

I的代价=1是所有状态中最低的 → **I是全局最小值！** ✓

> 在这个例子中，爬山法恰好找到了全局最小值（因为从A到I有一条连续下降的路径）。

**(c) 如果陷入局部最小，如何修改？**

1. **随机重启爬山法：** 多次从不同随机起点重新爬山，取最好的结果
2. **模拟退火：** 允许偶尔接受更差的状态（以概率e^(ΔE/T)）
3. **横向移动：** 允许在平台区域水平移动
4. **束搜索：** 同时维护k个候选状态

---



---

# 第三部分：逻辑智能体、命题逻辑、一阶逻辑与推理
## Partie 3 : Agents Logiques, Logique Propositionnelle, LPO & Inférence

> **对应课件 / CM concernés :** CM_S_14 (Agents Logiques Part 1 & 2), CM_S_15 (Logique du Premier Ordre), CM_S_16 (Inférence en LPO)

---

## 第1章：基于知识的智能体 / Agents Basés sur les Connaissances

### 1.1 从反应式到有知识的智能体

之前的搜索智能体：看到什么就做什么（反应式），不理解世界。

**基于知识的智能体：** 拥有一个**知识库(KB)**，能推理、能学习、能适应。

> **🌰 比喻：** 
> - 反应式智能体 = 条件反射（摸到烫的→缩手）
> - 基于知识的智能体 = 会思考（这个东西冒热气，可能很烫，先别碰）

### 1.2 知识库的核心操作 / Opérations de la KB

| 操作 | 含义 |
|:---|:---|
| **TELL(告诉)** | 向KB添加新知识 |
| **ASK(询问)** | 查询KB：某个命题是否为真？ |
| **推理 / Inférence** | 从已有知识推导出新知识 |

`
智能体循环:
1. 感知环境 → TELL(KB, 感知到的信息)
2. 推理 → ASK(KB, 我该做什么？)
3. 执行动作 → TELL(KB, 我做了这个动作)
4. 重复
`

### 1.3 乌姆帕斯世界 / Le Monde du Wumpus

这是AI中经典的逻辑推理测试环境。

`
┌─────┬─────┬─────┬─────┐
│[1,4]│[2,4]│[3,4]│[4,4]│
├─────┼─────┼─────┼─────┤
│[1,3]│[2,3]│[3,3]│[4,3]│
├─────┼─────┼─────┼─────┤
│[1,2]│[2,2]│[3,2]│[4,2]│
├─────┼─────┼─────┼─────┤
│[1,1]│[2,1]│[3,1]│[4,1]│
└─────┴─────┴─────┴─────┘
起点👉
`

| 元素 | 描述 |
|:---|:---|
| **Wumpus** | 怪物，在相邻格子能闻到臭味 |
| **陷阱/Puits** | 致命洞穴，在相邻格子能感到微风 |
| **金子/Or** | 目标！所在格子有微光 |
| **箭/Flèche** | 只有一支，可射杀Wumpus |

**感知列表：** [臭味?, 微风?, 微光?, 撞击?, 尖叫?]

**得分规则：**
| 事件 | 得分 |
|:---|:---|
| 拿到金子 | **+1000** |
| 死亡 | -1000 |
| 每步动作 | -1 |
| 使用箭 | -10 |

**环境特性：**
- 部分可观察（只能感知相邻格子）
- 确定性
- 静态
- 离散
- 单智能体

---

## 第2章：逻辑学基础 / Principes Généraux de la Logique

### 2.1 语法与语义 / Syntaxe et Sémantique

> **语法(Syntaxe)：** 句子结构对不对？
> **语义(Sémantique)：** 句子意思对不对？

| | 语法正确 ✓ | 语法错误 ✗ |
|:---|:---|:---|
| **语义正确** | x + y = 4（当x=1,y=3） | — |
| **语义错误** | 2 + 3 = 4（语法对，意思错） | x4y+= |

### 2.2 蕴含关系 / Relation de Conséquences

\alpha \models \beta

**读作：** α蕴含β（α entail β）

**含义：** 在所有α为真的世界中，β也为真。

> **🌰 例子：** x + y = 4 ⊨ x + y ≤ 4
> 因为如果x+y恰好等于4，那它当然≤4。

### 2.3 模型 / Modèles

- **模型：** 一个世界，在这个世界里每个命题都可以被评估为真或假
- **M(α)：** α为真的所有模型的集合
- **KB ⊨ α** 当且仅当 **M(KB) ⊆ M(α)**

> **💡 直观理解：** KB蕴含α意味着如果KB为真，那么α一定为真。也就是说，KB为真的所有情况，α也必须为真。

### 2.4 推理的可靠性(Soundness)与完备性(Completeness)

| 属性 | 含义 |
|:---|:---|
| **可靠性 / Soundness** | 推理程序只能推导出**确实成立**的结论（不产生假结论）|
| **完备性 / Completeness** | 推理程序能推导出**所有**成立的结论（不漏掉真结论）|

> **🎯 理想的推理程序：** 既可靠又完备！

---

## 第3章：命题逻辑 / Logique Propositionnelle

### 3.1 基本概念 / Concepts de base

命题逻辑是最简单的形式逻辑。

- **命题符号(原子命题)：** P, Q, R... 每个都可以是真(T)或假(F)
- **字面量(Littéral)：** 一个原子命题或其否定（P, ¬P）
- **复合命题：** 用逻辑连接词组合

### 3.2 五个逻辑连接词 / Les Cinq Connecteurs

| 连接词 | 符号 | 含义 | 为真的条件 |
|:---|:---|:---|:---|
| **否定** | ¬ | 非 | P为假时¬P为真 |
| **合取** | ∧ | 且 | P和Q都为真 |
| **析取** | ∨ | 或 | P或Q至少一个为真 |
| **蕴含** | ⇒ | 如果...则 | P为假或Q为真 |
| **等价** | ⇔ | 当且仅当 | P和Q同真同假 |

### 3.3 真值表 / Table de Vérité

| P | Q | ¬P | P∧Q | P∨Q | P⇒Q | P⇔Q |
|:---|:---|:---|:---|:---|:---|:---|
| F | F | V | F | F | V | V |
| F | V | V | F | V | V | F |
| V | F | F | F | V | F | F |
| V | V | F | V | V | V | V |

> **⚠️ 重点记忆：** P⇒Q 只在 P真且Q假 时为假！也就是说假的前提蕴含任何结论都是真。

### 3.4 重要逻辑等价式 / Équivalences Logiques Importantes

| 等价式 | 名称 |
|:---|:---|
| (α⇒β) ≡ (¬α∨β) | 蕴含消除 |
| ¬(α∧β) ≡ (¬α∨¬β) | 德摩根律 |
| ¬(α∨β) ≡ (¬α∧¬β) | 德摩根律 |
| α⇔β ≡ (α⇒β)∧(β⇒α) | 双蕴含消除 |

### 3.5 推理规则 / Règles d'Inférence

**① 肯定前件 / Modus Ponens：**
\frac{\alpha \Rightarrow \beta, \quad \alpha}{\beta}

**② 归结 / Résolution：**
\frac{l_1 \lor ... \lor P \lor ... \lor l_k, \quad m_1 \lor ... \lor \neg P \lor ... \lor m_n}{l_1 \lor ... \lor l_k \lor m_1 \lor ... \lor m_n}

> **💡 反证法证明：** KB ⊨ α 当且仅当 (KB ∧ ¬α) 不可满足。
> 换句话说：要证明α是KB的逻辑结论，只需证明KB是真的且α是假的这种情况不可能出现。

### 3.6 CNF (合取范式) / Forme Normale Conjonctive

CNF = 子句的合取 (∧)，每个子句是字面量的析取 (∨)。

例如：(A∨¬B) ∧ (¬C∨D∨E) ∧ (B∨C) 就是CNF形式。

**转换步骤：**
1. 消除 ⇔：A⇔B → (A⇒B)∧(B⇒A)
2. 消除 ⇒：A⇒B → ¬A∨B
3. 将 ¬ 向内移（德摩根律）
4. 分配 ∨ 到 ∧ 上

---

## 📝 第3章 练习题 / Exercices (S_14)

### 练习7：蕴含关系判断 / Jugement de conséquences (S14, Ex1)

**题目 / Énoncé :** 判断以下哪些蕴含关系为真？

a) Faux ⊨ Vrai  
b) Vrai ⊨ Faux  
c) (A∧B) ⊨ (A⇔B)  
d) (A⇔B) ⊨ (A∨B)  
e) (A⇔B) ⊨ ¬A∨B  
f) (C∨(¬A∧B)) ≡ ((A⇒C)∧(B⇒C))  
g) (A∨B)∧(¬C∨¬D∨E) ⊨ (A∨B)  

---

**📝 精细解答 / Solution détaillée :**

**(a) Faux ⊨ Vrai → ✅ 真**

> 解释：False没有任何模型（没有任何世界使False为真）。空集是所有集合的子集，所以M(False)=∅ ⊆ M(True)=所有模型。因此False蕴含一切。

**(b) Vrai ⊨ Faux → ❌ 假**

> 解释：True在所有模型中都为真，但False在所有模型中都为假。存在True为真但False为假的模型。

**(c) (A∧B) ⊨ (A⇔B) → ✅ 真**

> 验证：(A∧B)只有一个模型：{A=T, B=T}。在这个模型中A⇔B也是真。所以蕴含成立。

**(d) (A⇔B) ⊨ (A∨B) → ❌ 假**

> 验证：(A⇔B)有两个模型：{A=T,B=T}和{A=F,B=F}。在{A=F,B=F}模型中，A∨B为假。所以蕴含不成立。

**(e) (A⇔B) ⊨ ¬A∨B → ✅ 真**

> 验证：¬A∨B ≡ A⇒B。(A⇔B) ≡ (A⇒B)∧(B⇒A)。所以从(A⇔B)可以推出(A⇒B)即¬A∨B。

**(f) (C∨(¬A∧B)) ≡ ((A⇒C)∧(B⇒C)) → ✅ 真**

> 验证：右边 = (¬A∨C)∧(¬B∨C) = (¬A∧¬B)∨C = ¬(A∨B)∨C = C∨¬(A∨B)。
> 左边通过分配律展开。两边等价（可通过真值表验证）。

**(g) (A∨B)∧(¬C∨¬D∨E) ⊨ (A∨B) → ✅ 真**

> 解释：如果你知道(A∨B)且(¬C∨¬D∨E)都为真，那么(A∨B)当然为真！去掉合取项不会删除任何模型，所以蕴含成立。

---

### 练习8：模型计数 / Comptage de modèles (S14, Ex2)

**题目 / Énoncé :** 有4个命题A, B, C, D。以下命题各有多少个模型（使其为真的赋值组合）？

a) (B∨C)  
b) ¬A∨¬B∨¬C∨¬D  
c) (A⇒B)∧A∧¬B∧C∧D  

---

**📝 精细解答 / Solution détaillée :**

**4个命题共有 2^4 = 16 种可能的赋值组合。**

**(a) (B∨C) — 多少个模型？**

> 分析：(B∨C)为假仅当B和C都为假。对于A和D的每种组合(2×2=4种)，B=F,C=F就构成一个反例。所以有4个反例。
> 
> **答案：16 - 4 = 12个模型** ✓

**(b) ¬A∨¬B∨¬C∨¬D — 多少个模型？**

> 分析：这个析取式为假仅当所有字面量都为假，即A=T, B=T, C=T, D=T。只有**1个**反例。
> 
> **答案：16 - 1 = 15个模型** ✓

**(c) (A⇒B)∧A∧¬B∧C∧D — 多少个模型？**

> 分析：首先A∧¬B要求A=T, B=F。在这个赋值下，(A⇒B) ≡ (T⇒F) = F。
> 合取式中有一个子句为假，整个公式为假。
> 
> **答案：0个模型**（这个公式是矛盾的，永远不可能为真）✓

---

### 练习9：转换为CNF / Conversion en CNF (S14, Ex3)

**题目 / Énoncé :** 将以下命题转换为CNF形式：

a) E⇒D  
b) C∧F ⇒ ¬B  
c) B⇒C  
d) A⇔(B∨E)  

---

**📝 精细解答 / Solution détaillée :**

**(a) E⇒D**

`
E⇒D
= ¬E∨D     (蕴含消除)
已经是CNF形式 ✓
`

**(b) C∧F ⇒ ¬B**

`
C∧F ⇒ ¬B
= ¬(C∧F) ∨ ¬B          (蕴含消除)
= (¬C∨¬F) ∨ ¬B          (德摩根律)
= ¬C ∨ ¬F ∨ ¬B          (去掉括号，析取的结合律)
`

**(c) B⇒C**

`
B⇒C
= ¬B∨C                  (蕴含消除)
已经是CNF形式 ✓
`

**(d) A⇔(B∨E)**

`
A⇔(B∨E)
= (A⇒(B∨E)) ∧ ((B∨E)⇒A)          (双蕴含消除)
= (¬A∨B∨E) ∧ (¬(B∨E)∨A)          (蕴含消除)
= (¬A∨B∨E) ∧ ((¬B∧¬E)∨A)          (德摩根律)
= (¬A∨B∨E) ∧ (¬B∨A) ∧ (¬E∨A)      (分配律)
`

> **最终CNF：** (¬A∨B∨E) ∧ (¬B∨A) ∧ (¬E∨A) ✓

---

## 第4章：一阶逻辑 / Logique du Premier Ordre (LPO)

### 4.1 为什么需要一阶逻辑？/ Pourquoi la LPO ?

命题逻辑的表达能力有限。例如在Wumpus世界中：

> 所有陷阱在其相邻格子都会引起微风

在命题逻辑中，你需要为**每个格子**都写一个命题：
- B(1,1) ⇔ (P(1,2)∨P(2,1))
- B(2,1) ⇔ (P(1,1)∨P(2,2)∨P(3,1))
- ... 几十个

在一阶逻辑中，只需要**一句话：**
- ∀r Puits(r) ⇒ (∀s Adjacent(r,s) ⇒ Brise(s))

### 4.2 一阶逻辑的语法 / Syntaxe de la LPO

| 元素 | 含义 | 示例 |
|:---|:---|:---|
| **常量 / Constante** | 具体对象 | Jean, 2, Paris |
| **谓词 / Prédicat** | 对象之间的关系 | Frère(x,y), >(x,y) |
| **函数 / Fonction** | 返回对象的映射 | Père(x), RacineCarrée(x) |
| **变量 / Variable** | 可替换的占位符 | x, y, z |
| **连接词 / Connecteurs** | 同命题逻辑 | ¬, ∧, ∨, ⇒, ⇔ |
| **等号 / Égalité** | 判断是否同一个对象 | = |
| **全称量词 ∀** | 对所有... | ∀x P(x) |
| **存在量词 ∃** | 存在... | ∃x P(x) |

### 4.3 量词的黄金法则 / Règles d'or des Quantificateurs

> **⚠️ 最重要的规则，考试必考！**

| 量词 | 主连接词 | 错误用法 |
|:---|:---|:---|
| **∀ (全称)** | **⇒ (蕴含)** | ∀x Étudiant(x) **∧** Intelligent(x) = 全世界都是学生！|
| **∃ (存在)** | **∧ (合取)** | ∃x Étudiant(x) **⇒** Intelligent(x) = 只要有非学生就为真！|

**正确写法：**
- ∀x Étudiant(x) **⇒** Intelligent(x) = 所有学生都聪明 ✓
- ∃x Étudiant(x) **∧** Intelligent(x) = 存在聪明的学生 ✓

### 4.4 对偶性 / Dualité

| 等价关系 |
|:---|
| ∀x P(x) ≡ ¬∃x ¬P(x) |
| ∃x P(x) ≡ ¬∀x ¬P(x) |

> **🌰 例子：** 所有人都爱巧克力 ≡ 不存在不爱巧克力的人

### 4.5 亲属关系领域示例 / Exemple du domaine de parenté

`
∀m,c Mère(c)=m ⇔ Féminin(m) ∧ Parent(m,c)     // 母亲定义
∀x Masculin(x) ⇔ ¬Féminin(x)                    // 男性定义
∀p,c Parent(p,c) ⇔ Enfant(c,p)                   // 父母与子女
∀g,c GrandParent(g,c) ⇔ ∃p Parent(g,p)∧Parent(p,c)  // 祖父母定义
`

---

## 📝 第4章 练习题 / Exercices (S_15)

### 练习10：法语翻译为一阶逻辑 / Traduction Français→LPO (S15, Ex1)

**题目 / Énoncé :** 使用以下符号将断言翻译为一阶逻辑：

| 符号 | 含义 |
|:---|:---|
| Emploi(p, e) | 人p有职业e |
| Client(p1, p2) | 人p1是p2的客户 |
| Patron(p1, p2) | 人p1是p2的老板 |
| Docteur, Chirurgien, Avocat, Acteur | 职业常量 |
| Emilie, Joe | 人物常量 |

**(a)** Emilie是外科医生或律师。  
**(b)** Joe是演员，但他还有另一份职业。  
**(c)** 所有外科医生都是医生。  
**(d)** Joe没有律师（即Joe不是任何律师的客户）。  
**(e)** Emilie有一个老板，该老板是律师。  
**(f)** 存在一个律师，他的所有客户都是医生。  
**(g)** 所有外科医生都有律师。

---

**📝 精细解答 / Solution détaillée :**

**(a) Emilie是外科医生或律师。**

`
Emploi(Emilie, Chirurgien) ∨ Emploi(Emilie, Avocat)
`

**(b) Joe是演员，但他还有另一份职业。**

`
Emploi(Joe, Acteur) ∧ ∃e (e ≠ Acteur ∧ Emploi(Joe, e))
`

> **⚠️ 关键：** 必须用 e ≠ Acteur 来保证另一个职业不是演员本身。∧ 连接（因为∃用∧）。

**(c) 所有外科医生都是医生。**

`
∀p Emploi(p, Chirurgien) ⇒ Emploi(p, Docteur)
`

> **⚠️ 关键：** ∀ 用 ⇒ 连接，不是 ∧！

**(d) Joe没有律师。**

`
¬∃p Client(Joe, p) ∧ Emploi(p, Avocat)
`

> 等价于：∀p Client(Joe, p) ⇒ ¬Emploi(p, Avocat)

**(e) Emilie有一个老板，该老板是律师。**

`
∃p Patron(p, Emilie) ∧ Emploi(p, Avocat)
`

> **⚠️ 关键：** ∃ 用 ∧ 连接，不是 ⇒！

**(f) 存在一个律师，他的所有客户都是医生。**

`
∃p Emploi(p, Avocat) ∧ ∀q Client(q, p) ⇒ Emploi(q, Docteur)
`

> 分析：外层∃(存在一个律师)用∧，内层∀(所有客户)用⇒。这是**嵌套量词**的标准写法。

**(g) 所有外科医生都有律师。**

`
∀p Emploi(p, Chirurgien) ⇒ ∃q Emploi(q, Avocat) ∧ Client(p, q)
`

> 分析：所有...都有... → ∀...⇒...；有律师=存在某个律师且是客户 → ∃...∧...

---

## 第5章：一阶逻辑推理 / Inférence en LPO

### 5.1 核心挑战 / Défis

一阶逻辑比命题逻辑表达能力更强，但推理也更复杂。

**三种主要方法：**
1. **全称实例化 + 命题归结** — 把所有可能替换展开，变成命题逻辑
2. **合一 + 归结** — 直接在LPO层面归结
3. **前向/后向链接** — 用于霍恩子句

### 5.2 全称实例化 / Instanciation Universelle (UI)

\frac{\forall v, \alpha}{Subst(\{v/g\}, \alpha)}

> 把 ∀x P(x) 替换为所有可能的常量的 P(constante)

**例子：**
`
∀x Roi(x) ∧ Cupide(x) ⇒ Méchant(x)
→ Roi(Jean) ∧ Cupide(Jean) ⇒ Méchant(Jean)
→ Roi(Richard) ∧ Cupide(Richard) ⇒ Méchant(Richard)
→ ...
`

### 5.3 合一 / Unification

> **合一(Unification)：** 找到替换θ，使两个逻辑表达式相同。

| 表达式1 | 表达式2 | 合一替换(MGU) |
|:---|:---|:---|
| Connais(Jean, x) | Connais(Jean, Marie) | {x/Marie} |
| P(x, f(y)) | P(g(z), f(a)) | {x/g(z), y/a} |

### 5.4 一阶归结 / Résolution en LPO

一阶归结是命题归结的泛化：
- 两个子句可以归结，如果其中一个子句的字面量能与另一个子句的否定字面量**合一**
- 需要**斯柯伦化(Skolémisation)**：消除存在量词，引入斯柯伦函数

**斯柯伦化步骤：**
1. 消除蕴含(⇒)和双蕴含(⇔)
2. 将¬向内移
3. 标准化变量
4. 消除存在量词(∃) — 引入斯柯伦函数
5. 去掉全称量词
6. 分配∨到∧上 → 得到CNF

---

## 📝 第5章 练习题 / Exercices (S_16)

### 练习11：斯柯伦化 / Skolémisation (S16, Ex1)

**题目 / Énoncé :** 对以下公式进行斯柯伦化（消除存在量词）：

a) ∃x∀y (P(y) ⇒ ∃z R(x,y,z))  
b) ∃x∀y (P(y) ⇒ ∃z (R(x,y)∧S(z,y))) ∧ ∀u∃v T(u,v)

---

**📝 精细解答 / Solution détaillée :**

**(a) ∃x∀y (P(y) ⇒ ∃z R(x,y,z))**

`
步骤1: 消除蕴含 ⇒
∃x∀y (¬P(y) ∨ ∃z R(x,y,z))

步骤2: 对∃z斯柯伦化（z依赖于x和y）
引入斯柯伦函数 f(x,y) 替换 z:
∃x∀y (¬P(y) ∨ R(x, y, f(x,y)))

步骤3: 对∃x斯柯伦化（x不依赖于任何变量，用常量）
引入斯柯伦常量 A 替换 x:
∀y (¬P(y) ∨ R(A, y, f(A,y)))
`

> **最终结果：** ∀y (¬P(y) ∨ R(A, y, f(A,y))) ✓

**(b) ∃x∀y (P(y) ⇒ ∃z (R(x,y)∧S(z,y))) ∧ ∀u∃v T(u,v)**

`
步骤1: 消除蕴含 ⇒
∃x∀y (¬P(y) ∨ ∃z (R(x,y)∧S(z,y))) ∧ ∀u∃v T(u,v)

步骤2: 对第一个∃z斯柯伦化
引入 f1(x,y):
∃x∀y (¬P(y) ∨ (R(x,y)∧S(f1(x,y),y))) ∧ ∀u∃v T(u,v)

步骤3: 对第一个∃x斯柯伦化
引入常量 A:
∀y (¬P(y) ∨ (R(A,y)∧S(f1(A,y),y))) ∧ ∀u∃v T(u,v)

步骤4: 对第二个∃v斯柯伦化
引入 f2(u):
∀y (¬P(y) ∨ (R(A,y)∧S(f1(A,y),y))) ∧ ∀u T(u, f2(u))
`

> **最终结果：** ∀y (¬P(y) ∨ (R(A,y)∧S(f1(A,y),y))) ∧ ∀u T(u, f2(u)) ✓

---

### 练习12：合一 / Unification (S16, Ex2)

**题目 / Énoncé :** 对以下每对表达式，给出最一般合一替换(MGU)或说明为什么不能合一：

a) f(x, g(y)), f(g(z), g(a))  
b) P(h(x), x), P(y, h(y))  
c) Q(x, x), Q(a, b)  
d) f(x, y), f(g(z), z)  
e) h(u, v, u), h(a, b, w)

---

**📝 精细解答 / Solution détaillée :**

**(a) f(x, g(y)) 与 f(g(z), g(a))**

`
需要: x = g(z) 且 g(y) = g(a)
→ x = g(z), y = a
MGU: {x/g(z), y/a} ✓
`

**(b) P(h(x), x) 与 P(y, h(y))**

`
需要: h(x) = y 且 x = h(y)
代入: x = h(h(x)) → 出现发生检查(Occurs Check)失败！
x出现在h(h(x))中，无法合一。
→ 不能合一 ✗
`

> **⚠️ Occurs Check：** 变量不能出现在替换自己的表达式中。这里x出现在h(h(x))中。

**(c) Q(x, x) 与 Q(a, b)**

`
需要: x = a 且 x = b
→ a = b? 不能统一！
→ 不能合一 ✗
`

**(d) f(x, y) 与 f(g(z), z)**

`
需要: x = g(z) 且 y = z
→ x = g(z), y = z
MGU: {x/g(z), y/z} ✓
`

**(e) h(u, v, u) 与 h(a, b, w)**

`
需要: u = a, v = b, u = w
→ u = a, v = b, w = a
MGU: {u/a, v/b, w/a} ✓
`

---


---

# ??????? / Planification
## Partie 4 : Planification

> **???? / CM concern?s :** CM_S_17 (Planification)

---

## ?1????????/ Qu\'est-ce que la Planification ?

### 1.1 ?? vs ?? / Planification vs Recherche

**???** ?????????????
**???** ????????????????????**????**

> **???**
> - ?? = ??????
> - ?? = ???????

### 1.2 ?????????????

??????????
- ????**??????**????????
- ???????????
- ???????**????**

? ???????**?????? + ???????????**

### 1.3 ?????????

| ?? | ?? |
|:---|:---|
| ???? | ????? |
| ??? | ??? |
| ??? | ?? |
| ??? | ????????????|
| ??? | ?? |

### 1.4 ???? / Applications

- **???** ????????????
- **?????** ??????
- **??????** ??????
- **?????** ???????????
- **??????** Web????

---

## ?2??STRIPS ????

### 2.1 ???? / Representation d\'etat

**?? = ???????**??????????

`
?: Pauvre ? Inconnu
?: At(Avion1, Paris) ? At(Avion2, Shanghai)
`

**?? = ???????**

### 2.2 ???? / Representation d\'une action

???????

| ?? | ?? | ??: Voler(p, de, a) |
|:---|:---|:---|
| **??+??** | ???? | Voler(Avion1, Paris, Shanghai) |
| **????** | ??????? | At(Avion1, Paris) |
| **??(??)** | ?????? | At(Avion1, Shanghai) |
| **??(??)** | ?????? | At(Avion1, Paris) |

> **?????** STRIPS??"?????????????"?**????/Frame Axiom**??

### 2.3 ????? / Semantique

- ????? ? ??????????????????
- ??? ? **??**????
- ??? ? ????**??**

### 2.4 ????? / Exemple : Changer un pneu

`
?? Sortir(NouveauPneu, Coffre):
  ????: Dans(NouveauPneu, Coffre)
  ??: ?Dans(NouveauPneu, Coffre) ? Au(NouveauPneu, Sol)

?? Retirer(PneuPlat, Essieu):
  ????: Sur(PneuPlat, Essieu)
  ??: ?Sur(PneuPlat, Essieu) ? Au(PneuPlat, Sol)

?? Mettre(NouveauPneu, Essieu):
  ????: Au(NouveauPneu, Sol) ? ?Sur(PneuPlat, Essieu)
  ??: Sur(NouveauPneu, Essieu) ? ?Au(NouveauPneu, Sol)

????: Sur(PneuPlat, Essieu) ? Dans(NouveauPneu, Coffre)
??: Sur(NouveauPneu, Essieu)
`

**???????????**

`
?? ????? ????
            Sur(NouveauPneu, Essieu)

1. ????????Mettre(NouveauPneu, Essieu)
   ????: Au(NouveauPneu, Sol) ? ?Sur(PneuPlat, Essieu)

2. Au(NouveauPneu, Sol) ? ??Sortir(NouveauPneu, Coffre)

3. ?Sur(PneuPlat, Essieu) ? ??Retirer(PneuPlat, Essieu)

????????:
Sortir(NouveauPneu, Coffre) ? Retirer(PneuPlat, Essieu) ? Mettre(NouveauPneu, Essieu)
`

---

## ?3?????? / Methodes de Planification

### 3.1 ?????? / Planification dans l\'espace d\'etats

- **???? / Recherche avant?** ??????????
- **???? / Recherche arriere?** ??????????

### 3.2 ???? / Planification Partiellement Ordonnee

> **?????** ????????????????????"???????"???????????

**?????**

| ?? | ?? |
|:---|:---|
| **???? / Lien causal** | ??A???p???B????? ? A???B?? |
| **?? / Menace** | ??C??????A?B??????? |
| **?? / Defaut** | ??????????? |

**????????**
- **?? / Complet?** ??????????
- **?? / Consistant?** ???????????

---

## ?4????? ? ???????? / TP Recuit Simule (S_13)

### ??13???????????? / Sac a dos avec Recuit Simule

**?? / Enonce :** ??????????0/1????????????????50?????????????50??????

?????
| ?? | ?? | ?? |
|:---|:---|:---|
| obj0 | 10 | 60 |
| obj1 | 20 | 100 |
| obj2 | 30 | 120 |
| obj3 | 15 | 70 |
| obj4 | 20 | 110 |
| obj5 | 25 | 120 |
| obj6 | 10 | 55 |
| obj7 | 25 | 110 |
| obj8 | 30 | 130 |
| obj9 | 20 | 105 |
| obj10 | 10 | 50 |
| obj11 | 10 | 55 |
| obj12 | 40 | 150 |

---

**???? / Solution detaillee :**

`python
import random
import math

def solution_initiale(objets):
    """???????"""
    solution = []
    for obj in objets:
        if random.random() < 0.3:  # 30%????????
            solution.append(obj)
    return solution

def poids_et_valeur(solution):
    """???????????"""
    poids_total = sum(obj["poids"] for obj in solution)
    valeur_totale = sum(obj["valeur"] for obj in solution)
    return poids_total, valeur_totale

def generer_voisin(solution, objets):
    """?????????????????"""
    voisin = solution.copy()
    action = random.choice(["ajouter", "retirer"])
    
    if action == "ajouter" or len(voisin) == 0:
        # ?????????????
        disponibles = [o for o in objets if o not in voisin]
        if disponibles:
            voisin.append(random.choice(disponibles))
    else:
        # ????????
        voisin.remove(random.choice(voisin))
    
    return voisin

def acceptation_voisin(valeur_actuelle, valeur_voisin, temperature):
    """?????????"""
    if valeur_voisin > valeur_actuelle:
        return True  # ?????????
    else:
        # ??????????
        delta = valeur_voisin - valeur_actuelle
        probabilite = math.exp(delta / temperature)
        return random.random() < probabilite

def recuit_simule(objets, poids_max, temp_initiale, taux_refroidissement):
    """???????"""
    # ???
    solution_courante = solution_initiale(objets)
    poids_actuel, valeur_actuelle = poids_et_valeur(solution_courante)
    meilleure_solution = solution_courante.copy()
    meilleure_valeur = valeur_actuelle
    
    temperature = temp_initiale
    
    while temperature > 1:
        # ????
        voisin = generer_voisin(solution_courante, objets)
        poids_voisin, valeur_voisin = poids_et_valeur(voisin)
        
        # ??????
        if poids_voisin <= poids_max:
            # ??????
            if acceptation_voisin(valeur_actuelle, valeur_voisin, temperature):
                solution_courante = voisin
                poids_actuel = poids_voisin
                valeur_actuelle = valeur_voisin
                
                # ?????
                if valeur_actuelle > meilleure_valeur:
                    meilleure_solution = solution_courante.copy()
                    meilleure_valeur = valeur_actuelle
        
        # ??
        temperature *= taux_refroidissement
    
    return meilleure_solution, meilleure_valeur

# ??
def main():
    objets = [
        {"nom":"obj0","poids":10,"valeur":60},
        {"nom":"obj1","poids":20,"valeur":100},
        {"nom":"obj2","poids":30,"valeur":120},
        {"nom":"obj3","poids":15,"valeur":70},
        {"nom":"obj4","poids":20,"valeur":110},
        {"nom":"obj5","poids":25,"valeur":120},
        {"nom":"obj6","poids":10,"valeur":55},
        {"nom":"obj7","poids":25,"valeur":110},
        {"nom":"obj8","poids":30,"valeur":130},
        {"nom":"obj9","poids":20,"valeur":105},
        {"nom":"obj10","poids":10,"valeur":50},
        {"nom":"obj11","poids":10,"valeur":55},
        {"nom":"obj12","poids":40,"valeur":150}
    ]
    
    meilleure_solution, meilleure_valeur = recuit_simule(
        objets, poids_max=50, temp_initiale=1000, taux_refroidissement=0.95
    )
    
    print("Meilleure solution trouvee :")
    for objet in meilleure_solution:
        print(f"  {objet["nom"]}: poids={objet["poids"]}, valeur={objet["valeur"]}")
    
    poids_total = sum(o["poids"] for o in meilleure_solution)
    print(f"Poids total: {poids_total}")
    print(f"Valeur totale: {meilleure_valeur}")

if __name__ == "__main()__":
    main()
`

> **??????**
> 1. **?????** T *= 0.95?????5%
> 2. **?????** e^(?E/T)??E<0??????????
> 3. **?????** T < 1???
> 4. **?????** ???????????

---

## ????? / Formulaire Rapide

### ???? / Algorithmes de Recherche

| ?? | ???? | f(n) | ???? | ?? |
|:---|:---|:---|:---|:---|
| **DFS** | ? (LIFO) | ? | ? | O(bm) |
| **BFS** | ?? (FIFO) | ? | ???? | O(b^d) |
| **UCS** | ???? | g(n) | ?>0 | ?? |
| **Greedy** | ???? | h(n) | ? | ? |
| **A\*** | ???? | g(n)+h(n) | h??? | O(b^d) |

### ???? / Recherche Locale

| ?? | ?? |
|:---|:---|
| **???** | ??????????? |
| **????** | T??????? e^(?E/T) |
| **????** | ??+??+?? |

### ???? / Inference Logique

| ?? | ?? |
|:---|:---|
| KB ? ? | M(KB) ? M(?) |
| ???? | (???) ? (????) |
| ??? | KB?? ? (KB???)???? |
| ???? / Modus Ponens | (???, ?) ? ? |
| ?? / Resolution | (l??...P..., m??...?P...) ? (l?...m?...) |

### ?????? / Quantificateurs LPO

| ?x P(x) | ????? ? |
| ?x P(x) | ????? ? |
| ?x P ? ??x ?P | ??? |
| ?x?y ? ?y?x | ???????? |

### ?? STRIPS

- ?? = ?????????????
- ?? = (??, ????, ????, ????)
- ???? = ???? + ????

---

## ???? / Table des Matieres Complete

| ?? | ?? | ???? | ??? |
|------|------|----------|--------|
| **????** | ?????DFS?BFS?UCS?A* | CM_3, CM_4 | TD1(???????), TD2(DFS/BFS/UCS), TD3(A*) |
| **????** | ????????????????? | CM_10_11 | S12(????????), S13(??????) |
| **????** | ?????????????????? | CM_S_14-16 | S14(????), S15(????), S16(????+??) |
| **????** | ???STRIPS????? | CM_S_17 | S13(??????), ????? |

---

> **?????**
> 1. ????????**??**??????????????
> 2. ???**????**??????????????
> 3. ????????????????
> 4. ????????? **???, ???** ?????????????

---

*????? CY Cergy Paris Universite ???????????????????????*
*Fin du cours complet ? ???*
