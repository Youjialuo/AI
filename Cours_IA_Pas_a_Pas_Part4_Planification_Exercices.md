# Intelligence Artificielle — Cours Complet Pas à Pas

## Partie 4 : Planification & Exercices TD/TP Corrigés (CM_S_17 + TD)

**CY Cergy Paris Université — Avec terminologie bilingue 中法对照**

---

## Chapitre 1 : Planification / 规划 (CM_S_17)

### 1.1 Qu'est-ce que la Planification ? / 什么是规划？

> Tâche : trouver une **séquence d'actions** qui réalisera un objectif / 找到一系列动作来实现目标

**Représentation des problèmes de planification / 规划问题的表示 :**
- États / 状态, Actions / 动作, Objectifs/Buts / 目标
- Description d'un/plusieurs états initiaux / 一个或多个初始状态的描述
- Description d'un/plusieurs états buts / 一个或多个目标状态的描述
- Description d'un ensemble d'actions que l'agent peut effectuer / 智能体可执行动作集的描述
- → Trouver une séquence menant de l'état initial à l'état but / 找到从初始状态到目标状态的动作序列

### 1.2 Limites des Algorithmes de Recherche / 搜索算法的局限

- Agent submergé par des actions non pertinentes / 智能体被不相关的动作淹没
- Heuristiques inadéquates / 启发式不充分 → besoin d'heuristiques indépendantes / 需要独立于领域的启发式
- Pas d'exploitation de la décomposition du problème / 不能利用问题的分解结构

→ **Besoin d'un langage / 需要一种语言 :** ✓ Assez expressif / 足够的表达能力 ✓ Assez restrictif pour algorithmes efficaces / 足够的限制以支持高效算法

### 1.3 Environnement de Planification / 规划环境

La planification **CLASSIQUE** suppose un environnement :

| Propriété | Valeur |
|-----------|--------|
| Observable | **Totalement** / 完全可观察 |
| Déterministe | Oui / 确定性的 |
| Fini | Oui / 有限的 |
| Statique | Oui / 静态的 (changements dûs aux seules actions) |
| Discret | Oui / 离散的 |

### 1.4 Applications / 应用领域

- **Militaire** : déminage naval, hélicoptères de combat
- **Aérospatiale** : prises de vues satellitaires
- **Robotique** : lignes d'assemblage, transport
- **Vie quotidienne** : aspirateur automatique, robot tondeuse
- **Informatique** : composition de services web

### 1.5 Langages de Représentation / 表示语言

**État du monde** = conjonction de littéraux POSITIFS (LPO)  
Ex: $Pauvre \land Inconnu$, $At(Avion1, Paris) \land At(Avion2, Shanghai)$  
→ États **sans variable ni fonction** !

**Représentation d'une action :**

| Élément | Description |
|---------|-------------|
| **Nom + paramètres** | ex. $Voler(p, de, a)$ |
| **Pré-conditions / 前提条件** | Ce qui doit être vrai pour appliquer l'action |
| **Effet / 效果** | Ce qui devient vrai/faux après l'action |

**STRIPS (Stanford Research Institute Problem Solver, 1971) :**

| Composante | Description |
|------------|-------------|
| Pré-conditions | Prédicats devant être vrais |
| Action | Nom + paramètres |
| Effets | Modification des prédicats |
| Retraits | Prédicats qui deviennent faux |

**Sémantique / 语义 :**
- Action applicable si ∃ substitution unifiant pré-conditions avec état / 如果存在替换使前提条件与状态合一，则动作可应用
- Littéral positif / 肯定文字 → **AJOUTÉ** à l'état / **添加**到状态
- Littéral négatif / 否定文字 → **SUPPRIMÉ** de l'état / 从状态中**删除**

### 1.6 Planification dans l'Espace d'États / 状态空间规划

- **Recherche avant / 前进搜索** : état initial → but / 从初始状态向目标搜索
- **Recherche arrière / 后退搜索** : but → état initial / 从目标向初始状态搜索
- Heuristiques pour guider la recherche / 用启发式引导搜索

### 1.7 Planification Partiellement Ordonnée / 偏序规划

- Pas d'ordre total imposé entre toutes les actions / 不在所有动作之间强制全序
- Flexibilité dans l'ordonnancement / 排序的灵活性

---

## Chapitre 2 : TD — Exercices Corrigés / 练习与答案

### 2.1 TD 1 : Tours de Hanoï / 汉诺塔问题

**Énoncé / 题目 :** N disques de tailles différentes sur une tour, deux tours vides / N个大小不同的圆盘在一根柱子上，两根空柱。Règle / 规则 : ne jamais placer un disque plus grand sur un plus petit / 永远不能将大盘放在小盘之上。But / 目标 : déplacer tous les disques vers la tour la plus à droite / 将所有圆盘移到最右边的柱子。

**(a) Représentation des états / 状态表示 :** Trois listes LIFO / 三个LIFO列表 : A, B, C. Chaque disque = taille relative / 每个圆盘=相对大小 (1 = plus petit / 1=最小)

**(b) État initial / 初始状态 :** `A = [1, 2, ..., N]`, `B = []`, `C = []`

**(c) Actions légales / 合法动作 :**
```
disque = pop(liste_source)
si top(liste_dest) > disque OU liste_dest vide :
    push(liste_dest, disque)
```

**(d) État but / 目标状态 :** `A = []`, `B = []`, `C = [1, 2, ..., N]`

---

### 2.2 TD 1 : Missionnaires et Cannibales / 传教士与食人族

**Énoncé / 题目 :** 3 missionnaires et 3 cannibales d'un côté d'une rivière / 3个传教士和3个食人族在河的一边, avec un bateau (capacité 1-2 personnes) / 有一条船（容量1-2人）. But / 目标 : tout le monde traverse sans jamais laisser un groupe de missionnaires dépassé par les cannibales / 所有人过河，且任何一边传教士人数不能少于食人族人数.

**Représentation d'état / 状态表示 :**
- État = triplet $(m, c, b)$ / 状态=三元组$(m, c, b)$ : nombre de missionnaires, cannibales, et barques sur le côté d'**ARRIVÉE** / 传教士、食人族和船在**到达岸**一侧的数量
- $m \in \{0,1,2,3\}$, $c \in \{0,1,2,3\}$, $b \in \{0,1\}$
- $b=1$ : barque côté arrivée / 船在到达岸, $b=0$ : barque côté départ / 船在出发岸

**États VALIDES / 有效状态 :** $(m=0)$ OU / 或 $(m=3)$ OU / 或 $(m=c)$
- $4 \times 4 \times 2 = 32$ états possibles / 32个可能状态, mais seuls ceux où $m=0$, $m=3$, ou $m=c$ sont valides / 但只有满足$m=0$、$m=3$或$m=c$的状态才有效

**État initial :** $(0, 0, 0)$ — personne côté arrivée, barque côté départ  
**État but :** $(3, 3, 1)$

**Fonction successeur / 后继函数 :**

Action = couple $(nm, nc)$ / 动作=二元组$(nm, nc)$ : nombre de missionnaires/cannibales dans la barque / 船中传教士/食人族数量  
Avec / 满足 : $1 \leq nm+nc \leq 2$, 5 actions possibles / 5种可能的动作 : (0,1), (1,0), (1,1), (0,2), (2,0)

- Si $b=0$ (barque côté départ → arrivée / 船从出发岸到到达岸) : $résultat((m,c,b), (nm,nc)) = (m+nm, c+nc, 1)$
- Si $b=1$ (barque côté arrivée → départ / 船从到达岸到出发岸) : $résultat((m,c,b), (nm,nc)) = (m-nm, c-nc, 0)$

**Formule générale / 通用公式 :**
$$résultat((m,c,b), (nm,nc)) = (m + (-1)^b \cdot nm,\; c + (-1)^b \cdot nc,\; 1-b)$$

**Fonction de coût / 代价函数 :** chaque action a un coût de 1 / 每个动作代价为1

---

### 2.3 TD 2 : Recherche Non Informée / 无信息搜索

**Exercice 1 — Graphe S→G (ordre alphabétique) :**

| Algorithme | États développés | Chemin retourné |
|------------|------------------|-----------------|
| **(a) DFS** | S, A, C, D, G | S-A-C-D-G |
| **(b) BFS** | S, A, B, D, G | S-D-G |
| **(c) UCS** | S, A, B, D, C, G | S-A-C-G |

**Exercice 2 — Arbre binaire, but = 13 :**

État initial = 1, successeur(n) = {2n, 2n+1}

**(a) Espace d'états 1 à 15 :**

```
                  1
               /     \
             2         3
           /   \     /   \
          4     5   6     7
         / \   / \ / \   / \
        8  9 10 11 12 13 14 15
```

**(b) BFS (广度优先) :** 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, **13**

**(c) DFS limité à 3 (深度受限=3) :** 1, 2, 4, 8, 9, 5, 10, 11, 3, 6, 12, **13**

---

### 2.4 TD 3 : A\* / A星算法

**(a) Optimalité / 最优性 :** Un algorithme est optimal s'il trouve TOUJOURS la solution de coût minimum / 如果一个算法**总是**能找到最小代价的解，则它是最优的。

**(b) Complétude / 完备性 :** Un algorithme est complet s'il trouve TOUJOURS une solution quand il en existe une / 如果一个算法在解存在时**总是**能找到解，则它是完备的。

**(c) Différence A\* vs UCS / A*与UCS的区别 :**

| | UCS | A* |
|---|---|---|
| **Fonction / 函数** | $f(n) = g(n)$ | $f(n) = g(n) + h(n)$ |
| **Stratégie / 策略** | Coût cumulé uniquement / 仅累计代价 | + estimation heuristique du coût restant / 加上剩余代价的启发式估计 |
| **Efficacité / 效率** | Base / 基准 | Plus efficace si heuristique bonne / 如果启发式良好则更高效 |

---

### 2.5 TD : Exploration Locale / 局部搜索 (S_12)

- Appliquer Hill-Climbing sur un problème donné / 在给定问题上应用爬山法
- Identifier les maxima/minima locaux / 识别局部极大/极小值
- Résoudre avec Recuit Simulé / 用模拟退火求解

### 2.6 TP : Exploration Locale / 局部搜索实验 (S_13)

Implémentation pratique des algorithmes de recherche locale / 局部搜索算法的实践实现

### 2.7 TD : Agents Logiques / 逻辑智能体 (S_14)

- Exercices sur le monde du Wumpus / 乌姆帕斯世界练习
- Traduction en logique propositionnelle / 翻译为命题逻辑
- Application des règles d'inférence / 推理规则应用
- Preuves par résolution / 归结证明

### 2.8 TD : Logique du Premier Ordre / 一阶逻辑 (S_15)

- Traduction français → LPO / 法语→一阶逻辑的翻译
- Manipulation de quantificateurs $\forall$, $\exists$ / 全称量词和存在量词的操作
- Unification et résolution en LPO / 一阶逻辑中的合一与归结

### 2.9 TD : Inférence en LPO / 一阶逻辑推理 (S_16)

- Exercices d'inférence / 推理练习
- Application de la résolution en LPO / 一阶逻辑归结的应用

---

## Formulaire Rapide / 公式速查卡

### Algorithmes de Recherche / 搜索算法

| Algorithme | Structure | Mémoire | Optimalité |
|------------|-----------|---------|:---:|
| **DFS** | LIFO (pile/栈) | $O(bm)$ | Non |
| **BFS** | FIFO (file/队列) | $O(b^d)$ | Oui (coûts égaux) |
| **UCS** | File priorité / 优先队列 | $O(b^{1+\lfloor C^*/\varepsilon \rfloor})$ | Oui |
| **Greedy** | $f(n)=h(n)$ | — | Non |
| **A\*** | $f(n)=g(n)+h(n)$ | $O(b^d)$ | Oui (si h admissible) |

### Recherche Locale / 局部搜索

| Algorithme | Caractéristique |
|------------|-----------------|
| **Hill-Climbing** | Plus forte pente, risque max local |
| **Recuit Simulé** | T décroissante, probabilité $e^{\Delta E/T}$ |
| **Algo. Génétique** | Sélection + recombinaison + mutation |

### Logique / 逻辑

| Règle / 规则 | Formule / 公式 |
|-------|---------|
| KB ⊨ α | ssi $M(KB) \subseteq M(\alpha)$ / KB蕴含α当且仅当KB的模型都是α的模型 |
| Équivalence logique / 逻辑等价 | $\alpha \equiv \beta$ ssi $\alpha \models \beta$ et $\beta \models \alpha$ |
| Élimination implication / 蕴含消除 | $(\alpha \Rightarrow \beta) \equiv (\neg\alpha \lor \beta)$ |
| Preuve par l'absurde / 反证法 | $KB \models \alpha$ ssi $(KB \land \neg\alpha)$ insatisfaisable / $KB \models \alpha$当且仅当$(KB \land \neg\alpha)$不可满足 |

### Règles d'Inférence / 推理规则

**Modus Ponens / 肯定前件 :** $\frac{\alpha \Rightarrow \beta, \quad \alpha}{\beta}$

**Résolution / 归结 :** $\frac{l_1 \lor ... \lor P \lor ... \lor l_k, \quad m_1 \lor ... \lor \neg P \lor ... \lor m_n}{l_1 \lor ... \lor l_k \lor m_1 \lor ... \lor m_n}$ (sans $P, \neg P$ / 去掉$P$和$\neg P$)

### Logique du Premier Ordre / 一阶逻辑

| Règle / 规则 | Signification / 含义 |
|-------|---------------|
| $\forall x\; P(x)$ | Vrai pour TOUS les objets / 对**所有**对象为真 |
| $\exists x\; P(x)$ | Vrai pour AU MOINS un objet / 对**至少一个**对象为真 |
| $\forall x\; P$ | Utilisez $\Rightarrow$ comme connecteur principal / 使用$\Rightarrow$作为主要连接词 |
| $\exists x\; P$ | Utilisez $\land$ comme connecteur principal / 使用$\land$作为主要连接词 |
| $\forall x\; P(x)$ | $\equiv \neg\exists x\; \neg P(x)$ / 全称量词与存在量词的对偶性 |

### Planification / 规划

- État = conjonction de littéraux positifs (sans variable ni fonction) / 状态=肯定文字的合取式（无变量、无函数）
- Action = (Nom / 名称, Pré-conditions / 前提条件, Effet / 效果)
- **STRIPS** : Pré-conditions / 前提条件 $\land$ Effets / 效果 (ADD / 添加, DELETE / 删除)

---

## Table des Matières Complète / 完整目录

| Partie | Fichier | Contenu |
|--------|---------|---------|
| **Partie 1** | Part1_Recherche_Non_Informee | CM_3 & CM_4 début : DFS, BFS, UCS, Greedy, A\* |
| **Partie 2** | Part2_Recherche_Complexe | CM_10_11 : Hill-Climbing, Recuit Simulé, Beam Search, Algo. Génétiques |
| **Partie 3** | Part3_Logique | CM_S_14-16 : Agents Logiques, Logique Propositionnelle, LPO, Inférence |
| **Partie 4** | Part4_Planification_Exercices | CM_S_17 + TD/TP : Planification, Hanoï, Missionnaires, DFS/BFS/UCS, A\*, Logique |

---

*Fin du cours complet d'Intelligence Artificielle / 中法对照人工智能完整教程 — CY Cergy Paris Université*
