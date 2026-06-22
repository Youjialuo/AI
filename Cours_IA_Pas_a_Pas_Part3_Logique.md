# Intelligence Artificielle — Cours Complet Pas à Pas

## Partie 3 : Agents Logiques, Logique Propositionnelle, LPO & Inférence (CM_S_14 à CM_S_16)

**CY Cergy Paris Université — Avec terminologie bilingue 中法对照**

---

## Chapitre 1 : Agents Logiques / 逻辑智能体 (CM_S_14 Part 1)

### 1.1 Agents Basés sur les Connaissances / 基于知识的智能体

**Knowledge Base / 知识库 (KB) :** Ensemble d'énoncés exprimés dans un langage de représentation / 用表示语言表达的一组语句

- **Axiome / 公理** : énoncé admis sans être dérivé d'autres énoncés / 不经推导直接接受的语句
- **Approche déclarative / 声明式方法 :**
  - **TELL / 告诉** : ajouter de nouveaux énoncés à la KB / 向知识库添加新语句
  - **ASK / 询问** : consulter ce qui est connu / 查询已知内容
- **Inférence / 推理** : dérivation de nouveaux énoncés à partir des anciens / 从已有语句推导新语句

**L'agent basé sur les connaissances doit pouvoir / 基于知识的智能体必须能够 :**
- Représenter les états, les actions / 表示状态和动作
- Incorporer de nouvelles perceptions / 融入新感知
- Mettre à jour sa représentation du monde / 更新世界表示
- Déduire les propriétés cachées / 推导隐藏属性
- Déduire les actions appropriées / 推导适当动作

**Algorithme générique / 通用算法 :**

```
fonction KB-Agent(percept) retourne une action
  KB : base de connaissances
  t : compteur de temps (initialement 0)
  Tell(KB, Créer-Enoncé-Percept(percept, t))
  action ← Ask(KB, Créer-Requête-Action(t))
  Tell(KB, Créer-Enoncé-Action(action, t))
  t ← t + 1
  retourner action
```

### 1.2 Monde du Wumpus / 乌姆帕斯世界

Environnement de test classique en IA pour le raisonnement logique / 人工智能中用于逻辑推理的经典测试环境

| Élément / 元素 | Description / 描述 |
|---------|-------------|
| **Agent / 智能体** | Commence en case [1,1] / 从格子[1,1]出发 |
| **Wumpus / 乌姆帕斯** | Créature mortelle (odeur dans cases adjacentes) / 致命生物（相邻格子有气味） |
| **Puits / 陷阱** | Trous mortels (brise dans cases adjacentes) / 致命洞穴（相邻格子有微风） |
| **Or / 金子** | Trésor à trouver (lueur dans la case) / 需要找到的宝藏（格子中有微光） |
| **Flèche / 箭** | Une seule pour tuer le Wumpus / 仅有一支用来杀死Wumpus |

**Capteurs / 传感器 :** Odeur / 气味, Brise / 微风, Lueur / 微光, Choc / 撞击, Cri / 尖叫  
**Percepts / 感知 :** liste de 5 symboles / 5个符号的列表 `[Odeur, Brise, Lueur, Choc, Cri]`  
**Actions / 动作 :** tourner gauche / 左转, tourner droite / 右转, avancer / 前进, attraper / 抓取, tirer / 射击

**Mesures de performance / 性能度量 :**

| Résultat / 结果 | Score / 得分 |
|----------|-------|
| Or / 得到金子 | **+1000** |
| Mort / 死亡 | −1000 |
| Action / 每步动作 | −1 |
| Flèche / 使用箭 | −10 |

**Caractérisation de l'environnement / 环境特性 :**

| Propriété / 属性 | Valeur / 值 |
|-----------|--------|
| Observable / 可观察性 | NON (perception locale uniquement) / 否（仅局部感知） |
| Déterministe / 确定性 | Oui / 是 |
| Statique / 静态性 | Oui / 是 |
| Discret / 离散性 | Oui / 是 |
| Mono-agent / 单智能体 | Oui / 是 |

---

## Chapitre 2 : Principes Généraux de la Logique / 逻辑基本原理

### 2.1 Syntaxe et Sémantique / 语法与语义

**Logique / 逻辑 :** langage formel pour représenter et raisonner / 用于表示和推理的形式语言

| Concept / 概念 | Description / 描述 | Exemple / 示例 |
|---------|-------------|---------|
| **Syntaxe / 语法** | Énoncés bien formés dans le langage / 语言中格式正确的语句 | `x + y = 4` ✓ / `x 4 y + =` ✗ |
| **Sémantique / 语义** | Signification, sens des énoncés / 语句的含义 | `2 + 3 = 4` : syntaxiquement correct / 语法正确, sémantiquement INCORRECT / 语义错误 |

### 2.2 Relation de Conséquences / 蕴含关系

$$\alpha \models \beta \quad \text{($\alpha$ entraîne $\beta$ / $\alpha$蕴含$\beta$)}$$

β est vraie dans **TOUS** les mondes où α est vraie / β在α为真的**所有**世界中都为真

- **Modèle / 模型** : monde dans lequel la vérité de chaque énoncé peut être évaluée / 可以评估每个语句真值的世界
- $M(\alpha)$ : ensemble de tous les modèles de α / α的所有模型的集合
- $KB \models \alpha$ ssi $M(KB) \subseteq M(\alpha)$ / $KB \models \alpha$ 当且仅当 $M(KB) \subseteq M(\alpha)$

> "α est une conséquence de KB si tout modèle de KB est un modèle de α" / "如果KB的每一个模型都是α的模型，则α是KB的一个结论"

### 2.3 Inférence Logique / 逻辑推理

$KB \vdash_i \alpha$ : α est dérivé de KB par la procédure i

| Propriété / 属性 | Définition / 定义 |
|-----------|------------|
| **Validité / 可靠性 (Soundness)** | Si $KB \vdash_i \alpha$ alors $KB \models \alpha$ → L'algorithme ne dit que des choses vraies / 算法只推导出真实的事情 |
| **Complétude / 完备性 (Completeness)** | Si $KB \models \alpha$ alors $KB \vdash_i \alpha$ → L'algorithme peut prouver tout ce qui est vrai / 算法可以证明所有真实的事情 |

> Une procédure **valide ET complète** répond à toute question dont la réponse est déductible de la KB / 一个**既可靠又完备**的过程能够回答所有从知识库可推导的问题

---

## Chapitre 3 : Logique Propositionnelle / 命题逻辑 (CM_S_14 Part 2)

### 3.1 Syntaxe / 语法

- **Symbole propositionnel / 命题符号** : P, Q, R… (vrai ou faux / 真或假)
- **Énoncé atomique / 原子语句** : un seul symbole (aussi appelé littéral / 也称为文字)
- **Énoncé complexe / 复合语句** : construit avec des connecteurs logiques / 用逻辑连接词构建

**CINQ CONNECTEURS / 五种逻辑连接词 :**

| Connecteur | Nom | Signification |
|------------|-----|---------------|
| $\neg$ | Négation / 非 | NON |
| $\land$ | Conjonction / 与 | ET — termes conjonctifs |
| $\lor$ | Disjonction / 或 | OU — termes disjonctifs |
| $\Rightarrow$ | Implication / 蕴含 | « si antécédent alors conséquent » |
| $\Leftrightarrow$ | Double implication / 当且仅当 | Équivalence, SSI |

### 3.2 Sémantique / 语义

- **Modèle / 模型** : valeur de vérité pour **CHAQUE** symbole propositionnel / **每个**命题符号的真值
- **n symboles → $2^n$ modèles possibles** / **n个符号→$2^n$个可能的模型**

**Tables de vérité / 真值表 :**

| Expression / 表达式 | Condition de vérité / 真值条件 |
|------------|---------------------|
| $\neg E$ | vrai ssi E est faux / 为真当且仅当E为假 |
| $E_1 \land E_2$ | vrai ssi $E_1$ vrai **ET** $E_2$ vrai / 为真当且仅当$E_1$和$E_2$都为真 |
| $E_1 \lor E_2$ | vrai ssi $E_1$ vrai **OU** $E_2$ vrai / 为真当且仅当$E_1$或$E_2$为真 |
| $E_1 \Rightarrow E_2$ | faux ssi $E_1$ vrai **ET** $E_2$ faux (sinon vrai) / 为假当且仅当$E_1$真且$E_2$假（否则为真） |
| $E_1 \Leftrightarrow E_2$ | vrai ssi $E_1 \Rightarrow E_2$ et $E_2 \Rightarrow E_1$ / 为真当且仅当双向蕴含都成立 |

*Exemple :* $\neg P_{1,2} \land (P_{2,2} \lor P_{3,1}) = Vrai \land (Faux \lor Vrai) = Vrai \land Vrai = Vrai$

### 3.3 KB du Monde du Wumpus / 乌姆帕斯世界的知识库

**Symboles / 符号 :**
- $P_{x,y}$ : puits en [x,y] / 位置[x,y]有陷阱
- $W_{x,y}$ : Wumpus en [x,y] / 位置[x,y]有Wumpus
- $B_{x,y}$ : brise en [x,y] / 位置[x,y]有微风
- $O_{x,y}$ : odeur en [x,y] / 位置[x,y]有气味

**Règles / 规则 :**
- $R_1 : \neg P_{1,1}$ / [1,1]没有陷阱
- $R_2 : B_{1,1} \Leftrightarrow (P_{1,2} \lor P_{2,1})$ / [1,1]有微风当且仅当[1,2]或[2,1]有陷阱
- $R_3 : B_{2,1} \Leftrightarrow (P_{1,1} \lor P_{2,2} \lor P_{3,1})$ / [2,1]有微风当且仅当[1,1]、[2,2]或[3,1]有陷阱
- $R_4 : \neg B_{1,1}$ / [1,1]没有微风
- $R_5 : B_{2,1}$ / [2,1]有微风

$KB = R_1 \land R_2 \land R_3 \land R_4 \land R_5$ → 7 symboles propositionnels / 7个命题符号 → **128 modèles possibles / 128个可能的模型**

### 3.4 Équivalences Logiques / 逻辑等价

Deux énoncés logiquement équivalents : $\alpha \equiv \beta$ ssi $\alpha \models \beta$ et $\beta \models \alpha$

**Lois importantes / 重要定律 :**

| Loi | Formule |
|-----|---------|
| Commutativité de ∧ / 交换律 | $(\alpha \land \beta) \equiv (\beta \land \alpha)$ |
| Commutativité de ∨ | $(\alpha \lor \beta) \equiv (\beta \lor \alpha)$ |
| Double négation / 双否定消除 | $\neg(\neg\alpha) \equiv \alpha$ |
| Contraposition / 逆否命题 | $(\alpha \Rightarrow \beta) \equiv (\neg\beta \Rightarrow \neg\alpha)$ |
| Élimination implication / 蕴含消除 | $(\alpha \Rightarrow \beta) \equiv (\neg\alpha \lor \beta)$ |
| De Morgan | $\neg(\alpha \land \beta) \equiv (\neg\alpha \lor \neg\beta)$ |
| De Morgan | $\neg(\alpha \lor \beta) \equiv (\neg\alpha \land \neg\beta)$ |

### 3.5 Validité et Satisfaisabilité / 有效性与可满足性

| Type / 类型 | Définition / 定义 | Exemple / 示例 |
|------|------------|---------|
| **Valide / 有效 (Tautologie / 永真式)** | Vrai dans TOUS les modèles / 在**所有**模型中为真 | $Vrai, A \lor \neg A, A \Rightarrow A$ |
| **Satisfaisable / 可满足** | Vrai dans CERTAINS modèles / 在**某些**模型中为真 | $A \lor B, C$ |
| **Insatisfaisable / 不可满足** | Vrai dans AUCUN modèle / 在**没有任何**模型中为真 | $A \land \neg A$ |

> **Théorème de déduction / 演绎定理 :** $KB \models \alpha$ ssi $(KB \Rightarrow \alpha)$ est valide / $KB \models \alpha$ 当且仅当 $(KB \Rightarrow \alpha)$ 是有效的
>
> $KB \models \alpha$ ssi $(KB \land \neg\alpha)$ est **insatisfaisable** / $KB \models \alpha$ 当且仅当 $(KB \land \neg\alpha)$ 是**不可满足的**

---

## Chapitre 4 : Raisonnement en Logique Propositionnelle / 命题逻辑推理

### 4.1 Méthodes de Preuve / 证明方法

| Méthode / 方法 | Description / 描述 |
|---------|-------------|
| ① **Application des règles d'inférence / 推理规则应用** | Génération légitime de nouveaux énoncés, preuve = séquence / 合法生成新语句，证明=语句序列 |
| ② **Vérification de modèles / 模型检验 (Model Checking)** | Énumération de la table de vérité ($O(2^n)$) / 枚举真值表($O(2^n)$), amélioré par DPLL / 由DPLL改进 |

### 4.2 Règles d'Inférence / 推理规则

**Modus Ponens / 肯定前件 :**
$$\frac{\alpha \Rightarrow \beta, \quad \alpha}{\beta}$$

**Élimination de la conjonction / 合取消去 :**
$$\frac{\alpha \land \beta}{\alpha}$$

**Exemple de preuve pour $\neg P_{1,2}$ dans le Wumpus :**

1. $R_2 : B_{1,1} \Leftrightarrow (P_{1,2} \lor P_{2,1})$
2. → Élimination $\Leftrightarrow$ : $R_6 : (B_{1,1} \Rightarrow (P_{1,2} \lor P_{2,1})) \land ((P_{1,2} \lor P_{2,1}) \Rightarrow B_{1,1})$
3. → Élimination $\land$ : $R_7 : P_{1,2} \lor P_{2,1} \Rightarrow B_{1,1}$
4. → Contraposée : $R_8 : \neg B_{1,1} \Rightarrow \neg(P_{1,2} \lor P_{2,1})$
5. → Modus Ponens avec $R_4(\neg B_{1,1})$ : $R_9 : \neg(P_{1,2} \lor P_{2,1})$
6. → De Morgan : $R_{10} : \neg P_{1,2} \land \neg P_{2,1}$

**Règle de Résolution / 归结规则 :**

$$\frac{l_1 \lor ... \lor l_i \lor ... \lor l_k, \quad m_1 \lor ... \lor m_j \lor ... \lor m_n}{l_1 \lor ... \lor l_{i-1} \lor l_{i+1} \lor ... \lor l_k \lor m_1 \lor ... \lor m_{j-1} \lor m_{j+1} \lor ... \lor m_n}$$

où $m_j = \neg l_i$ → La résolution est **VALIDE** et **COMPLÈTE** pour la logique propositionnelle.

### 4.3 Forme Normale Conjonctive / 合取范式 (CNF)

**CNF = conjonction ($\land$) de disjonctions ($\lor$) de littéraux / 合取范式=文字的析取式的合取**  
Une disjonction de littéraux = une **clause / 子句** / 文字的析取式=一个**子句**

Exemple / 示例 : $(A \lor \neg B) \land (B \lor \neg C \lor \neg D)$

**Transformation en CNF / 转换为CNF的步骤 :**
1. Éliminer $\Leftrightarrow$ / 消除$\Leftrightarrow$ : $\alpha \Leftrightarrow \beta \rightarrow (\alpha \Rightarrow \beta) \land (\beta \Rightarrow \alpha)$
2. Éliminer $\Rightarrow$ / 消除$\Rightarrow$ : $\alpha \Rightarrow \beta \rightarrow \neg\alpha \lor \beta$
3. Déplacer $\neg$ à l'intérieur / 将$\neg$向内移动 (De Morgan / 德摩根律, double négation / 双否定消除)
4. Distribuer $\land$ sur $\lor$ / 将$\land$分配到$\lor$上

*Exemple :* $B_{1,1} \Leftrightarrow (P_{1,2} \lor P_{2,1})$ → $(\neg B_{1,1} \lor P_{1,2} \lor P_{2,1}) \land (\neg P_{1,2} \lor B_{1,1}) \land (\neg P_{2,1} \lor B_{1,1})$

### 4.4 Algorithme de Résolution / 归结算法

> **Principe : Démonstration par l'absurde / 反证法** — Pour montrer $KB \models \alpha$, montrer que $KB \land \neg\alpha$ est insatisfaisable / 为了证明$KB \models \alpha$，证明$KB \land \neg\alpha$是不可满足的

**Algorithme / 算法 :**
1. Convertir $KB \land \neg\alpha$ en CNF / 将$KB \land \neg\alpha$转换为CNF
2. Appliquer la règle de résolution aux paires de clauses / 对子句对应用归结规则
3. Ajouter les nouvelles clauses / 添加新子句
4. Continuer jusqu'à / 继续直到 :
   - Aucune nouvelle clause / 没有新子句 → KB **N'A PAS** pour conséquence α / KB**不能**推出α
   - **Clause vide / 空子句** → KB **A** pour conséquence α / KB**能**推出α

> La **clause vide / 空子句** = Faux / 假 — résulte uniquement de la résolution de $P$ et $\neg P$ / 只能由$P$和$\neg P$归结得到

### 4.5 Clauses de Horn / 霍恩子句

**Clause de Horn / 霍恩子句 :** disjonction de littéraux dont **AU MAXIMUM UN** est positif / 文字的析取式，其中**最多一个**为肯定形式

| Exemple / 示例 | Type / 类型 |
|---------|------|
| $(\neg L_{1,1} \lor \neg Brise \lor B_{1,1})$ | Clause de Horn ✓ / 霍恩子句 |
| $(\neg B_{1,1} \lor P_{1,2} \lor P_{2,1})$ | PAS une clause de Horn ✗ (2 positifs) / 不是霍恩子句（2个肯定文字） |

Toute clause de Horn peut s'écrire comme implication / 任何霍恩子句都可以写成蕴含式 :
$$(\neg L_{1,1} \lor \neg Brise \lor B_{1,1}) \equiv (L_{1,1} \land Brise) \Rightarrow B_{1,1}$$

- Prémisse = corps (Body) / 前提=体, Conclusion = tête (Head) / 结论=头
- **Fait / 事实** : énoncé d'un seul littéral positif / 只有一个肯定文字的语句

### 4.6 Chaînage Avant & Arrière / 前向与后向链接

**Chaînage Avant / 前向链接 (Forward Chaining) :**
- Raisonnement **PILOTÉ PAR LES DONNÉES** / **数据驱动**的推理
- Appliquer toutes les règles dont les prémisses sont satisfaites / 应用所有前提被满足的规则
- Valide et complet pour les KB de Horn / 对霍恩知识库是可依赖且完备的
- Complexité / 复杂度 : **temps linéaire / 线性时间**

```
Algorithme PL-FC :
  compter[c] ← nombre de symboles dans les prémisses de c
  inféré[s] ← faux pour tous les symboles
  file ← symboles connus vrais dans KB
  tant que file non vide :
    p ← Dépiler(file)
    si p = q alors retourner vrai
    si inféré[p] = faux :
      inféré[p] ← vrai
      pour chaque clause c où p est dans PREMISSE :
        décrémenter compteur[c]
        si compteur[c] = 0 alors ajouter c.CONCLUSION à file
```

**Chaînage Arrière / 后向链接 (Backward Chaining) :**
- Raisonnement **PILOTÉ PAR LE BUT** / **目标驱动**的推理
- Partir de la requête et rebrousser chemin / 从查询出发向后追溯

| | Chaînage Avant / 前向链接 | Chaînage Arrière / 后向链接 |
|---|---|---|
| **Piloté par / 驱动方式** | Données / 数据 | But / 目标 |
| **Usage / 用途** | Conclusions → percepts / 从感知得出结论 | Répondre à questions / 回答问题 |
| **Inférences / 推理量** | Beaucoup, pas toujours utiles / 大量，不总是有用 | Seulement faits pertinents / 仅相关事实 |

### 4.7 Algorithmes Efficaces / 高效算法

| Algorithme / 算法 | Description / 描述 |
|------------|-------------|
| **DPLL** | Backtracking avec élagage / 带剪枝的回溯, heuristique des symboles purs / 纯符号启发式, heuristique des clauses unitaires / 单元子句启发式 |
| **WalkSAT** | Recherche locale INCOMPLÈTE / 不完备的局部搜索, heuristique Min-Conflicts + marche aléatoire / 最小冲突启发式+随机漫步, efficace en pratique / 实践中高效 |

---

## Chapitre 5 : Logique du Premier Ordre / 一阶逻辑 — LPO (CM_S_15)

### 5.1 Limites de la Logique Propositionnelle / 命题逻辑的局限

Pouvoir expressif très limité / 表达能力非常有限 :
- On ne peut pas dire « Les puits entraînent une brise dans les cases adjacentes » sans créer un énoncé par case / 不能说"陷阱导致其相邻格子有微风"而不为每个格子创建一条语句
- Pas de variables / 没有变量, pas de quantificateurs / 没有量词

### 5.2 Syntaxe de la LPO / 一阶逻辑语法

| Élément / 元素 | Exemples / 示例 |
|---------|----------|
| **Constantes / 常量** | $2, Jean, X_1$… |
| **Prédicats / 谓词** | $Frere / 兄弟, >, Avant / 之前$… |
| **Fonctions / 函数** | $RacineCarree / 平方根, JambeGauche / 左腿$… |
| **Variables / 变量** | $x, y, a, b$… |
| **Connecteurs / 连接词** | $\neg, \land, \lor, \Rightarrow, \Leftrightarrow$ |
| **Égalité / 等号** | $=$ |
| **Quantificateurs / 量词** | $\forall$ (全称 / 对所有), $\exists$ (存在 / 存在某个) |

- **Terme / 项** : Constante / 常量 | Variable / 变量 | $Fonction(t_1, …, t_n)$ / 函数(项,...,项)
- **Énoncé atomique / 原子语句** : $Prédicat(t_1, …, t_n)$ / 谓词(项,...,项) | $t_1 = t_2$ / 项=项

### 5.3 Quantificateurs / 量词

**① Quantificateur Universel $\forall$ / 全称量词 :**

$\forall x\; P(x)$ : « Pour tout x, P(x) est vrai » / "对所有x，P(x)为真"

*Exemple / 示例 :* $\forall x\; Étudiant(x) \Rightarrow Intelligent(x)$ → Tous les étudiants sont intelligents / 所有学生都是聪明的

> ⚠️ Connecteur principal avec $\forall$ : $\Rightarrow$ (PAS $\land$ !) / ⚠️ $\forall$的主要连接词：$\Rightarrow$（**不是**$\land$！）  
> $\forall x\; Étudiant(x) \land Intelligent(x)$ = « tout le monde est étudiant ET intelligent » / "所有人都是学生且聪明"

**② Quantificateur Existentiel $\exists$ / 存在量词 :**

$\exists x\; P(x)$ : « Il existe un x tel que P(x) est vrai » / "存在某个x使得P(x)为真"

*Exemple / 示例 :* $\exists x\; Étudiant(x) \land Intelligent(x)$ → Il existe un étudiant intelligent / 存在一个聪明的学生

> ⚠️ Connecteur principal avec $\exists$ : $\land$ (PAS $\Rightarrow$ !) / ⚠️ $\exists$的主要连接词：$\land$（**不是**$\Rightarrow$！）  
> $\exists x\; Étudiant(x) \Rightarrow Intelligent(x)$ est vrai s'il existe quelqu'un qui n'est pas étudiant ! / 只要存在一个不是学生的人，此句就为真！

**Propriétés / 性质 :**
- $\forall x \forall y \equiv \forall y \forall x$, $\exists x \exists y \equiv \exists y \exists x$ / 同种量词可交换
- $\exists x \forall y \not\equiv \forall y \exists x$ / 不同量词**不可**交换
- $\forall x\; Aime(x, Glace) \equiv \neg\exists x\; \neg Aime(x, Glace)$ / 所有人都爱冰淇淋≡不存在不爱冰淇淋的人
- $\exists x\; Aime(x, Brocoli) \equiv \neg\forall x\; \neg Aime(x, Brocoli)$ / 有人爱西兰花≡并非所有人都不爱西兰花

### 5.4 Exemples d'Utilisation / 使用示例

**Domaine des liens de parenté / 亲属关系领域 :**

- $\forall m,c\; Mère(c)=m \Leftrightarrow Féminin(m) \land Parent(m,c)$ / 母亲定义
- $\forall x\; Masculin(x) \Leftrightarrow \neg Féminin(x)$ / 男性定义
- $\forall p,c\; Parent(p,c) \Leftrightarrow Enfant(c,p)$ / 父母与子女关系
- $\forall g,c\; GrandParent(g,c) \Leftrightarrow \exists p\; Parent(g,p) \land Parent(p,c)$ / 祖父母定义

**Règles du Wumpus en LPO / 乌姆帕斯世界的一阶逻辑规则 :**
- Règle causale / 因果规则 : $\forall r\; Puits(r) \Rightarrow (\forall s\; Adjacent(r,s) \Rightarrow Brise(s))$ / 所有陷阱导致其相邻格子有微风
- Règle de diagnostic / 诊断规则 : $\forall s\; Brise(s) \Rightarrow (\exists r\; Adjacent(r,s) \land Puits(r))$ / 微风意味着存在相邻的陷阱

---

## Chapitre 6 : Inférence en LPO / 一阶逻辑推理 (CM_S_16)

### 6.1 Défis de l'Inférence en LPO / 一阶逻辑推理的挑战

- Plus expressive que la logique propositionnelle / 比命题逻辑表达能力更强
- Inférence plus complexe / 推理更复杂
- **Méthodes principales / 主要方法 :**
  1. Instantiation universelle + résolution propositionnelle / 全称实例化+命题归结
  2. Unification + résolution / 合一+归结
  3. Chaînage avant/arrière pour clauses de Horn / 霍恩子句的前向/后向链接

### 6.2 Instantiation Universelle / 全称实例化

$\forall x\; P(x) \rightarrow P(A)$ pour toute constante A / 对任意常量A

Remplacer les variables par des constantes / 用常量替换变量 → **Réduction à la logique propositionnelle / 归约为命题逻辑**

### 6.3 Unification / 合一

Processus qui trouve une substitution rendant deux expressions logiques identiques / 找到使两个逻辑表达式相同的替换的过程

*Exemple / 示例 :* $Connais(Jean, x)$ et $Connais(Jean, Marie)$ → Substitution / 替换 : $\{x/Marie\}$

---

*Fin de la Partie 3 — CM_S_14, CM_S_15, CM_S_16*
