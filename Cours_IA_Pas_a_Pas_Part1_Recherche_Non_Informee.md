# Intelligence Artificielle — Cours Complet Pas à Pas

## Partie 1 : Recherche Non Informée / 无信息搜索 (CM_3 & CM_4 début)

**CY Cergy Paris Université — Dr. Daniela Pamplona, Dr. Emmanuel Benard**  
**Avec terminologie bilingue 中法对照**

---

## Chapitre 1 : Problèmes de Recherche / 搜索问题

### 1.1 Espace d'États / 状态空间

**Problème de recherche / 搜索问题 (Search Problem) :**
- **États / 状态 (States)** : configurations du monde / 世界的配置
- **Actions et coûts / 动作与代价 (Actions & Costs)** : ce que l'agent peut faire et à quel prix / 智能体可执行的动作及其代价
- **Fonction successeur / 后继函数 (Successor Function)** : dynamique du monde / 世界的动态变化
- **Test d'état initial et d'état but / 初始状态与目标测试 (Start & Goal Test)** : où commence-t-on, où veut-on arriver / 起点在哪，终点在哪

**Graphe d'espace d'état / 状态空间图 (State Space Graph) :**
- Représentation mathématique d'un problème de recherche
- Nœuds = configurations mondiales abstraites
- Arcs = successeurs (résultats d'action)
- Test d'objectif = ensemble de nœuds d'objectif
- Chaque état n'apparaît qu'**UNE SEULE FOIS** dans le graphe d'espace

> **Exemple — Voyage en Roumanie / 罗马尼亚旅行 :**
> - États / 状态 : villes (Arad, Bucarest, Sibiu...) / 城市
> - Fonction successeur / 后继函数 : routes vers les villes adjacentes avec coût = distance / 通往相邻城市的路线，代价=距离
> - État initial / 初始状态 : Arad
> - État but / 目标状态 : Bucarest

### 1.2 Arbre de Recherche vs Graphe d'Espace d'État / 搜索树 vs 状态空间图

| | Graphe d'espace d'état / 状态空间图 | Arbre de recherche / 搜索树 |
|---|---|---|
| **Représentation** | Chaque état = une seule fois | Chaque NŒUD = un CHEMIN ENTIER |
| **Construction** | Statique | Construit à la demande |

> Un nœud dans l'arbre de recherche = un chemin dans le graphe / 搜索树中的一个节点 = 状态空间图中的一条路径

### 1.3 Recherche Arborescente Générale / 通用树搜索

**Idées importantes / 重要概念 :**
- **Fringe / 边缘 (Frange)** : frontière = nœuds inexplorés / 边界=未探索的节点
- **Expansion / 扩展** : génération des successeurs / 生成后继节点
- **Stratégie d'exploration / 探索策略** : quel nœud développer ensuite ? / 接下来扩展哪个节点？

> **Différence clé entre les algorithmes / 算法之间的关键区别 :** l'**ORDRE** de la frange / 边缘的**顺序**

**Structures LIFO et FIFO :**

| | LIFO — PILE / 栈 | FIFO — FILE / 队列 |
|---|---|---|
| **Opération retrait** | `pop(list)` → premier élément | `deque(list)` → premier élément |
| **Opération ajout** | `push(list, e)` → au début | `enque(list, e)` → à la fin |
| **Utilisé par** | **DFS** (深度优先) | **BFS** (广度优先) |

---

## Chapitre 2 : Algorithmes de Recherche Non Informée / 无信息搜索算法

**Caractéristique / 特征 :** procédure rigide **sans connaissance** du coût d'un nœud par rapport à l'objectif / 对节点距离目标的代价**一无所知**的刚性过程

**Critères de comparaison / 比较标准 :**

| Symbole / 符号 | Signification / 含义 |
|---------|---------------|
| b | Facteur de branchement / 分支因子 |
| d | Profondeur de la solution / 解的深度 |
| m | Profondeur maximale de l'arbre / 搜索树最大深度 |
| C* | Coût de la solution optimale / 最优解的代价 |
| ε | Coût minimal d'une action / 单步动作的最小代价 |

### 2.1 Recherche en Profondeur / 深度优先搜索 — DFS

**Stratégie / 策略 :** Développer d'abord le nœud le plus profond / 优先扩展最深的节点

**Implémentation / 实现 :** FRINGE = **LIFO** (pile/栈)

| Propriété / 属性 | Valeur / 值 |
|-----------|--------|
| **Complétude / 完备性** | Oui (si espace fini) / 是（如果状态空间有限） |
| **Optimalité / 最优性** | **NON / 否** |
| **Temps / 时间复杂度** | $O(b^m)$ |
| **Espace / 空间复杂度** | $O(b \times m)$ — **linéaire ! / 线性的！** |
| ➔ Avantage principal / 主要优势 | **Mémoire efficace / 内存高效** |

*Exemple sur le graphe S→G / 示例图S→G :* États développés / 扩展的状态 : S, A, C, D, G → Chemin / 路径 : **S-A-C-D-G**

### 2.2 Recherche en Largeur / 广度优先搜索 — BFS

**Stratégie / 策略 :** Développer d'abord le nœud le moins profond / 优先扩展最浅的节点

**Implémentation / 实现 :** FRINGE = **FIFO** (file/队列)

| Propriété / 属性 | Valeur / 值 |
|-----------|--------|
| **Complétude / 完备性** | Oui (si b est fini) / 是（如果分支因子b有限） |
| **Optimalité / 最优性** | **Oui** (si coûts uniformes) / **是**（如果代价均匀） |
| **Temps / 时间复杂度** | $O(b^d)$ |
| **Espace / 空间复杂度** | $O(b^d)$ — **exponentiel ! / 指数级的！** |
| ➔ Désavantage / 缺点 | **Explosion mémoire / 内存爆炸** |

*Exemple sur le graphe S→G / 示例图S→G :* États développés / 扩展的状态 : S, A, B, D, G → Chemin / 路径 : **S-D-G** (le plus court / 最短路径)

**Exercice — Arbre binaire jusqu'à but=13 / 二叉树搜索至目标13 :** État initial / 初始状态 = 1, successeur(n) / 后继 = {2n, 2n+1}  
BFS : 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, **13**

### 2.3 Recherche de Coût Uniforme / 代价一致搜索 — UCS

**Stratégie / 策略 :** Développer le nœud avec le coût de chemin cumulé le plus bas / 优先扩展路径代价最低的节点

**Implémentation / 实现 :** FRINGE = **FILE DE PRIORITÉ** / 优先队列  
Priorité / 优先级 = $g(n)$ = coût cumulé du chemin vers n / 到节点n的累计路径代价

| Propriété / 属性 | Valeur / 值 |
|-----------|--------|
| **Complétude / 完备性** | Oui (si coût ≥ ε > 0) / 是（如果代价≥ε>0） |
| **Optimalité / 最优性** | **Oui / 是** |
| **Temps / 时间复杂度** | $O(b^{(1+\lfloor C^*/\varepsilon \rfloor)})$ |
| **Espace / 空间复杂度** | $O(b^{(1+\lfloor C^*/\varepsilon \rfloor)})$ |

*Exemple sur le graphe S→G (avec coûts) / 示例图S→G（带代价）:* Chemin retourné / 返回路径 : **S-A-C-G** (coût minimum / 最小代价)

### 2.4 Recherche en Profondeur Limitée & Itérative / 深度受限与迭代加深搜索

**Recherche limitée en profondeur / 深度受限搜索 :**
- DFS avec limite de profondeur = 3 / 深度限制为3的DFS
- Arbre binaire / 二叉树 : 1, 2, 4, 8, 9, 5, 10, 11, 3, 6, 12, 13

**Recherche d'approfondissement itérative / 迭代加深搜索 :**
- DFS répété avec profondeur croissante / 以逐渐增加的深度重复执行DFS
- Combine les avantages de DFS (mémoire) et BFS (optimalité) / 结合了DFS（内存效率）和BFS（最优性）的优点

---

## Chapitre 3 : Recherche Informée / 有信息搜索 (CM_4 début)

### 3.1 Heuristiques / 启发式函数

| | Non informée / 无信息 | Informée / 有信息 |
|---|---|---|
| **Connaissance** | Aucune connaissance du but | Fonction d'évaluation $f(n)$ incluant $h(n)$ |
| **Procédure** | Rigide | Guidée |

**Heuristique / 启发式函数 (Heuristic) :**
- Fonction qui **estime** la proximité d'un état au but / **估计**一个状态距离目标有多近的函数
- Conçue pour un problème de recherche particulier / 为特定搜索问题设计
- $h(n)$ = coûts de chemin estimés de n au but / 从n到目标状态的估计路径代价
- Seule restriction / 唯一限制 : $h(n) = 0$ si n est un but / 如果n是目标状态

**Exemples / 示例 :**
- Distance de Manhattan / 曼哈顿距离 : $|x_1-x_2| + |y_1-y_2|$
- Distance Euclidienne / 欧几里得距离 : $\sqrt{(x_1-x_2)^2 + (y_1-y_2)^2}$
- Distance en ligne droite pour les itinéraires / 路径规划的直线距离

> Origine du mot / 词源 : du grec *ευρισκειν* (trouver) — *ευρηκα!* / 来自希腊语*ευρισκειν*（发现）— *我发现了！*

### 3.2 Recherche Gloutonne / 贪婪搜索 — Greedy Best-First

**Stratégie / 策略 :** Développer le nœud avec le $h(n)$ le plus bas → $f(n) = h(n)$ / 扩展启发值最低的节点

- Expansion du nœud le plus proche du but (selon l'heuristique) / 扩展最接近目标的节点（根据启发式）
- **Pas optimal** en général / 通常**不是最优的**
- Peut être piégé dans des minima locaux / 可能陷入局部最小值

### 3.3 Recherche A* / A星搜索算法

$$f(n) = g(n) + h(n)$$

| Terme | Signification |
|-------|---------------|
| $g(n)$ | Coût réel du départ à n / 实际代价 |
| $h(n)$ | Coût estimé de n au but / 估计代价 |
| $f(n)$ | Coût total estimé du chemin / 总估计代价 |

**Optimalité de A\* / A*的最优性 :** garantie si $h$ est **ADMISSIBLE** / 如果$h$是**可采纳的**则保证最优

- **Heuristique admissible / 可采纳启发式 :** $\forall n, h(n) \leq h^*(n)$ (coût réel / 真实代价)
  → $h$ ne surestime **JAMAIS** le coût réel / $h$**永远不**高估真实代价
- **Heuristique consistante / 一致性启发式 (Monotone / 单调) :** $h(n) \leq c(n, a, n') + h(n')$
  → condition plus forte que l'admissibilité / 比可采纳性更强的条件

### 3.4 Tableau Comparatif / 算法对比

| Propriété | DFS | BFS | A* |
|-----------|-----|-----|-----|
| **Complétude** | Oui¹ | Oui² | Oui² |
| **Optimalité** | Non | Oui³ | Oui⁴ |
| **Temps** | $O(b^m)$ | $O(b^d)$ | Exponentiel |
| **Espace** | $O(bm)$ | $O(b^d)$ | $O(b^d)$ |

¹ si espace fini / 如果状态空间有限, ² si b fini / 如果b有限, ³ si coûts identiques / 如果代价相同, ⁴ si h admissible / 如果h可采纳

---

*Fin de la Partie 1 — CM_3 & CM_4 début*
