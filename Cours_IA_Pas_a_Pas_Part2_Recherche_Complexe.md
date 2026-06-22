# Intelligence Artificielle — Cours Complet Pas à Pas

## Partie 2 : Exploration en Environnements Complexes / 复杂环境搜索 (CM_10_11)

**CY Cergy Paris Université — Avec terminologie bilingue 中法对照**

---

## Chapitre 1 : Environnement Complexe / 复杂环境

### 1.1 Environnement Simple vs Complexe / 简单 vs 复杂环境

**Jusqu'alors — environnements SIMPLES / 目前为止——简单环境 :**
- **Entièrement observables** / 完全可观察 → accès à tout l'environnement / 可以访问整个环境
- **Déterministes** / 确定性的 → état suivant = f(état courant, action) / 下一状态=当前状态和动作的函数
- **Statiques** / 静态的 → l'environnement ne change pas / 环境不会变化
- **Connus** / 已知的 → toutes les issues sont données / 所有结果已知
- → Solution = **séquence d'actions** / 解=**动作序列**

**Environnement COMPLEXE : on RELÂCHE ces hypothèses**

### 1.2 Exploration Locale / 局部搜索

> Pour certains problèmes : le chemin n'est PAS utile, **SEUL l'état final compte** / 对于某些问题：路径不重要，**只关心最终状态**

**Exemple — Problème des 8 Reines / 八皇后问题 :**
- Seul le placement final compte / 只有最终摆放位置重要
- Avec la configuration finale, facile de retrouver les étapes / 有了最终配置，很容易回溯步骤

**Autres exemples / 其他示例 :**
- Conception de circuits intégrés / 集成电路设计
- Programmation automatique / 自动编程
- Optimisation de réseaux / 网络优化
- Gestion de portefeuilles boursiers / 投资组合管理

**Caractéristiques de la recherche locale / 局部搜索特征 :**

| Caractéristique | Description |
|-----------------|-------------|
| **LOCAL** | Tout l'espace n'est pas systématiquement parcouru |
| **Fonctionnement** | état initial → états voisins |
| **AMNÉSIE** | Chemins et états atteints non retenus / 不记住路径 |
| **Risque** | Possibilité de ne pas explorer la solution optimale |
| ➔ Objectif | Solution raisonnable en temps raisonnable |

**Avantages / 优点 :**
- **Peu de mémoire utilisée** / 内存使用少
- Solutions raisonnables dans grands espaces d'états (ou infinis)
- Résout des problèmes d'**OPTIMISATION** — Fonction objectif : trouver le meilleur état

**Paysage de l'espace des états / 状态空间地形图 :**
- Si élévation = fonction objectif → **maximum global** (Escalade)
- Si élévation = fonction coût → **minimum global** (Descente de gradient)

---

## Chapitre 2 : Hill-Climbing / 登山算法 (爬山法)

### 2.1 Principe / 原理

**Formulation à états complets / 完整状态表述 :**
- Exemple 8 reines / 八皇后示例 : chaque état = 8 reines (1 par colonne) / 每个状态=8个皇后（每列一个）
- État initial / 初始状态 : hasard / 随机
- Successeurs / 后继 : tous les états par déplacement d'1 reine (8×7 = 56 successeurs) / 移动一个皇后产生的所有状态（8×7=56个后继）
- Fonction heuristique h / 启发式函数h : nombre de paires qui s'attaquent / 互相攻击的皇后对数 → **à minimiser / 需要最小化**

### 2.2 Algorithme / 算法

```
fonction ESCALADE(problème) retourne un état (maximum local)
  courant ← problème.INITIAL
  tant que vrai faire
    voisin ← état successeur de courant ayant la valeur la plus élevée
    si VALEUR(voisin) ≤ VALEUR(courant) alors retourner courant
    courant ← voisin
```

- Direction / 方向 : **la plus forte pente** / 最陡上升
- Arrêt / 停止 : pic atteint (valeurs des voisins inférieures) / 到达峰值（邻居值都低于当前值）
- Image / 比喻 : essayer de trouver le sommet de l'Everest **dans un brouillard épais en souffrant d'amnésie** / 在浓雾中且**患有失忆症**的情况下试图找到珠穆朗玛峰的顶峰

### 2.3 Pièges / 陷阱

| Piège | Description |
|-------|-------------|
| **① Maximum/Minimum local / 局部极值** | Algorithme attiré par le pic local |
| **② Crête / 山脊** | Séquence de maxima locaux |
| **③ Plateau / 平台** | Maximum local plat ou palier → impossible de progresser → Solution : autoriser déplacements latéraux |

### 2.4 Variantes / 变体

| Variante | Description |
|----------|-------------|
| **Escalade stochastique / 随机爬山** | Choisit au hasard parmi les déplacements ascendants, probabilité ∝ importance |
| **Escalade par le premier choix / 首选爬山** | Successeurs générés aléatoirement jusqu'à meilleur que courant |
| **Escalade avec reprise aléatoire / 随机重启爬山** | Générer aléatoirement les états initiaux jusqu'à trouver un but → **COMPLET** (probabilité approchant 1) |

---

## Chapitre 3 : Recuit Simulé / 模拟退火 (Simulated Annealing)

### 3.1 Idée / 思想

- Escalade classique / 经典爬山 : jamais de déplacements descendants → risque de rester piégé / 从不向下移动→可能被困住
- Marche aléatoire pure / 纯随机漫步 : trouvera le max global, mais très inefficace / 能找到全局最大值，但极为低效
- → **IDÉE / 思想 : COMBINER escalade + marche aléatoire = efficacité + complétude / 结合爬山+随机漫步=效率+完备性**

**Analogue au recuit en métallurgie / 冶金退火 :**
1. Chauffer le métal à haute température
2. Refroidissement progressif
3. → Le métal devient plus dur

### 3.2 Fonctionnement / 工作机制

- Similaire à l'escalade stochastique / 类似随机爬山, **MAIS** le SUIVANT est choisi **AU HASARD** (pas le meilleur) / **但是**下一个状态是**随机**选择的（不是最好的那个）
- Si **meilleur** / 如果**更好** : TOUJOURS accepté / **总是**接受
- Si **moins bon** / 如果**更差** : accepté avec probabilité < 1 / 以<1的概率接受
  - Probabilité décroît avec / 概率随着以下条件降低 : a) la "médiocrité" du mouvement ($\Delta E$) / 移动的"糟糕程度"($\Delta E$), b) la baisse de la température $T$ / 温度$T$的降低
- Mauvais déplacements / 坏的移动 : plus acceptés au début ($T$ élevée) / 开始时($T$高)更多接受, et de moins en moins à mesure que $T$ diminue / 随着$T$降低越来越少接受
- Si $T$ diminue assez lentement / 如果$T$降低得足够慢 → probabilité de solution proche de 1 / 接近最优解的概率趋近于1

### 3.3 Algorithme / 算法

```
fonction RECUIT-SIMULE(problème, schéma) retourne un état solution
  courant ← problème.INITIAL
  pour t = 1 jusqu'à ∞ faire
    T ← schéma(t)
    si T = 0 alors retourner courant
    suivant ← un successeur de courant choisi au hasard
    ΔE ← VALEUR(suivant) − VALEUR(courant)
    si ΔE > 0 alors courant ← suivant
    sinon courant ← suivant avec probabilité e^(ΔE/T)
```

> **Métaphore :** balle dans le trou le plus profond — Forte agitation au début ($T$ élevée), réduction graduelle de l'agitation (baisse de $T$)

---

## Chapitre 4 : Exploration Locale en Faisceau / 局部束搜索 (Local Beam Search)

### 4.1 Principe / 原理

- Algorithmes classiques / 经典算法 : mémorisent **SEULEMENT 1 état** / 只记忆**1个状态**
- Exploration en faisceau / 束搜索 : mémorisation de **k états** / 记忆k个状态

**Algorithme / 算法 :**
1. Générer k états aléatoirement / 随机生成k个状态
2. À chaque itération / 每次迭代 : générer les successeurs des k états / 生成k个状态的所有后继
3. Si un successeur est un but → arrêter / 如果某个后继是目标→停止
4. Sinon / 否则 : sélectionner les k meilleurs successeurs → recommencer / 选择k个最佳后继→继续

| Avantage / 优点 | Inconvénient / 缺点 |
|----------|-------------|
| Se concentre sur les états où le plus de progrès / 聚焦于进展最快的状态 | Risque de manque de diversité → exploration localisée / 缺乏多样性风险→搜索局部化 |

### 4.2 Variante Stochastique / 随机束搜索

- Choix des successeurs avec probabilité ∝ valeur (au lieu de choisir les k meilleurs) / 按与值成正比的概率选择后继（而不是选择k个最好的）
- **Avantage / 优点 :** conserve de la diversité / 保留多样性

---

## Chapitre 5 : Algorithmes Évolutionnaires / 进化算法

### 5.1 Principe / 原理

- Basés sur la **théorie de l'évolution de Darwin** / 达尔文进化论
- Faire évoluer une **POPULATION** (n individus/états)
- Sélectionner les plus aptes → reproduction → génération suivante

**Phénomènes biologiques utilisés / 使用的生物现象 :**

| Phénomène | Description |
|-----------|-------------|
| ① **Sélection / 选择** | Les plus adaptés survivent |
| ② **Recombinaison / Croisement / 重组/交叉** | Chromosomes → états |
| ③ **Mutation / 变异** | Substitution aléatoire (faible probabilité) |

### 5.2 Exemple — Problème des 8 Reines / 八皇后示例

- 4 états = population, représentés par positions par colonne / 4个状态=种群，用每列位置表示
  - Ex / 例: état = `"16257483"` (chaque chiffre = position reine/colonne / 每位数字=该列皇后位置)
- **Fonction d'adaptation / 适应度 (Fitness) :** nombre de paires de reines ne s'attaquant pas / 不互相攻击的皇后对数 (max=28)

**Processus / 过程 :**
1. Chiffre i = n° de la reine dans colonne i / 第i位数字=第i列皇后的行号
2. Valeurs d'adaptation / 适应度值 → normalisées en probabilités de sélection / 归一化为选择概率
3. Sélection des parents / 选择父代 → point de recombinaison aléatoire / 随机重组点
4. Recombinaison / 重组 → enfants générés / 生成子代
5. Mutations aléatoires (faible probabilité) / 随机变异（低概率） → déplacement reines / 皇后的位移

> **Propriété clé / 关键特性 :** Population hétérogène initialement / 初始种群异质 → GRANDS sauts / 大步跳跃 (bonne exploration / 好的探索) → Après plusieurs générations / 数代之后 → population homogène / 种群同质 → PETITS sauts / 小步微调

### 5.3 Algorithme Génétique / 遗传算法

```
fonction ALGORITHME-GENETIQUE(population, FN-ADAPTATION)
  répéter
    nouvelle_population ← {}
    poids ← PONDERE-PAR(population, FN-ADAPTATION)
    population2 ← []
    pour i = 1 à TAILLE(population) faire
      parent1, parent2 ← CHOIX-ALEATOIRE-PONDERE(population, poids, 2)
      enfant ← REPRODUIRE(parent1, parent2)
      si (petite probabilité) alors enfant ← MUTATION(enfant)
      ajouter enfant à population2
    nouvelle_population ← population2
  jusqu'à individu adéquat ou temps écoulé
  retourner le meilleur individu

fonction REPRODUIRE(parent1, parent2)
  n ← LONGUEUR(parent1)
  c ← nombre aléatoire entre 1 et n
  retourner SOUS-CHAINE(parent1, 1, c) + SOUS-CHAINE(parent2, c+1, n)
```

---

## Tableau Comparatif / 算法对比表

| Algorithme / 算法 | Mémoire / 内存 | Optimal / 最优 | Complet / 完备 | Aléatoire |
|---|---|---|---|---|
| **Hill-Climbing** / 爬山法 | O(1) | Non | Non | Non |
| **Hill-Climbing + reprise aléatoire** | O(1) | Non | Oui¹ | Oui |
| **Recuit Simulé** / 模拟退火 | O(1) | Oui¹ | Oui¹ | Oui |
| **Local Beam Search** / 局部束搜索 | O(k) | Non | Non | Non |
| **Algorithmes Génétiques** / 遗传算法 | O(n) | Approx. | Non | Oui |

¹ Si paramètres bien choisis (T diminue assez lentement, etc.) / 如果参数选择得当（T降低足够慢等）

---

*Fin de la Partie 2 — CM_10_11*
