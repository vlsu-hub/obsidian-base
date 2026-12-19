---
title: LEC-201 Матрицы
date: 2026-12-20
tags:
  - author/the-nataraja
---

# 2.1. Матрицы

## Содержание
- [[#1. Понятие матрицы и основные виды матриц|1. Понятие матрицы и основные виды матриц]]
- [[#2. Линейные операции над матрицами|2. Линейные операции над матрицами]]
- [[#3. Произведение матриц и возведение в степень|3. Произведение матриц и возведение в степень]]
- [[#4. Транспонирование матриц|4. Транспонирование матриц]]

---

## 1. Понятие матрицы и основные виды матриц

Для компактной записи таблиц чисел, коэффициентов линейных преобразований и систем уравнений в линейной алгебре используют матрицы. Как и в главе 1.7 для многочленов, правила действий с матрицами зависят только от наличия сложения, вычитания и умножения, поэтому элементы удобно брать из произвольного **поля** $F$ (глава 1.5). В большинстве задач и примеров этого раздела в роли $F$ выступает поле вещественных чисел $\mathbb{R}$, однако все определения и свойства сохраняются для комплексных чисел $\mathbb{C}$ (глава 1.3) и конечных полей вычетов $\mathbb{Z}_p$ — в частности, двоичного поля $\mathbb{Z}_2 = \{0, 1\}$ (глава 1.6), которое пригодится при построении кодов Хэмминга в главе 2.6.

### Определение, обозначения и равенство матриц

> **Матрицей размера $m \times n$** (где $m, n \in \mathbb{N}$) над полем $F$ называют прямоугольную таблицу из $m$ строк и $n$ столбцов, заполненную элементами поля $F$:
>
> $$
> A = \begin{pmatrix}
> a_{11} & a_{12} & \dots & a_{1n} \\
> a_{21} & a_{22} & \dots & a_{2n} \\
> \vdots & \vdots & \ddots & \vdots \\
> a_{m1} & a_{m2} & \dots & a_{mn}
> \end{pmatrix}.
> $$
>
> Числа (или элементы поля) $a_{ij}$ называют **элементами матрицы**. Первый индекс $i \in \{1, \dots, m\}$ задаёт номер **строки**, а второй индекс $j \in \{1, \dots, n\}$ — номер **столбца**, на пересечении которых стоит элемент.

Матрицы обычно обозначают заглавными латинскими буквами ($A, B, C$), а их элементы — соответствующими строчными буквами с двойным индексом ($a_{ij}, b_{ij}, c_{ij}$). Для сокращённой записи применяют форму $A = (a_{ij})$ (при необходимости с указанием размеров: $A = (a_{ij})_{m \times n}$), а элемент на позиции $(i; j)$ матрицы, заданной выражением, записывают как $(A)_{ij}$. *(Вместо круглых скобок в литературе иногда используют квадратные `[...]`.)*

Множество всех матриц размера $m \times n$ над полем $F$ обозначают $M_{m \times n}(F)$, а в случае $m = n$ — короче: $M_n(F)$.

Две матрицы $A = (a_{ij})$ и $B = (b_{ij})$ над полем $F$ считают **равными** ($A = B$) тогда и только тогда, когда:
1. совпадают их **размеры** (одинаковое число строк $m$ и одинаковое число столбцов $n$);
2. равны все **соответствующие элементы**: $a_{ij} = b_{ij}$ для каждого $i = 1, \dots, m$ и каждого $j = 1, \dots, n$.

*(Так, матрицы $\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ и $\begin{pmatrix} 1 & 3 \\ 2 & 4 \end{pmatrix}$ не равны, хотя состоят из одних и тех же чисел; матрицы $\begin{pmatrix} 0 & 0 \end{pmatrix}$ и $\begin{pmatrix} 0 \\ 0 \end{pmatrix}$ также различны, поскольку имеют разные размеры $1 \times 2$ и $2 \times 1$.)*

По форме выделяют несколько простейших частных случаев:
* **Матрица-строка** — матрица размера $1 \times n$: $A = \begin{pmatrix} a_{11} & a_{12} & \dots & a_{1n} \end{pmatrix}$.
* **Матрица-столбец** — матрица размера $m \times 1$: $B = \begin{pmatrix} b_{11} \\ b_{21} \\ \vdots \\ b_{m1} \end{pmatrix}$.
* **Вырожденный случай $1 \times 1$** — матрица из одной строки и одного столбца $C = (c_{11})$, состоящая из единственного элемента поля $F$.

### Нулевая, квадратная, треугольные, диагональная и единичная матрицы

> **Нулевая матрица** размера $m \times n$ (обозначается $O_{m \times n}$ или просто $O$, когда размер ясен из контекста) — матрица, у которой **все элементы равны нулю** поля $F$: $a_{ij} = 0$ для всех $i, j$.

Нулевые матрицы бывают любого прямоугольного размера: например, $O_{2 \times 3} = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}$ и $O_{2 \times 2} = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}$ — разные нулевые матрицы.

> **Квадратная матрица порядка $n$** — матрица размера $n \times n$, у которой число строк равно числу столбцов ($m = n$).

В квадратной матрице $A = (a_{ij})$ порядка $n$ выделяют две диагонали:
* **главная диагональ** состоит из элементов с совпадающими индексами ($i = j$), идущих из левого верхнего угла в правый нижний: $a_{11}, a_{22}, \dots, a_{nn}$;
* **побочная диагональ** состоит из элементов с суммой индексов $i + j = n + 1$, идущих из правого верхнего угла в левый нижний: $a_{1n}, a_{2,\,n-1}, \dots, a_{n1}$.

На основе расположения нулей относительно главной диагонали выделяют три важных класса квадратных матриц порядка $n$:

> **Треугольные матрицы** — квадратные матрицы порядка $n$, у которых все элементы по одну сторону от главной диагонали равны нулю:
> * **верхнетреугольная** матрица: все элементы **строго ниже** главной диагонали равны нулю ($a_{ij} = 0$ при $i > j$);
> * **нижнетреугольная** матрица: все элементы **строго выше** главной диагонали равны нулю ($a_{ij} = 0$ при $i < j$).

> **Диагональная матрица** — квадратная матрица порядка $n$, у которой все элементы **вне** главной диагонали равны нулю ($a_{ij} = 0$ при $i \neq j$). Для краткой записи используют обозначение:
>
> $$
> \operatorname{diag}(d_1, d_2, \dots, d_n) = \begin{pmatrix}
> d_1 & 0 & \dots & 0 \\
> 0 & d_2 & \dots & 0 \\
> \vdots & \vdots & \ddots & \vdots \\
> 0 & 0 & \dots & d_n
> \end{pmatrix}.
> $$

*(Диагональная матрица одновременно является и верхнетреугольной, и нижнетреугольной. Квадратная нулевая матрица $O_{n \times n} = \operatorname{diag}(0, \dots, 0)$ тоже относится ко всем трём классам. В вырожденном случае $n = 1$ условий $i > j$, $i < j$ и $i \neq j$ не возникает, поэтому любая матрица $1 \times 1$ является одновременно верхнетреугольной, нижнетреугольной и диагональной.)*

Особую роль среди диагональных матриц играет аналог числа $1$:

> **Единичная матрица порядка $n$** (обозначается $E_n$ или $E$; в англоязычной и прикладной литературе также принято обозначение $I_n$ или $I$) — диагональная матрица порядка $n$, у которой все элементы главной диагонали равны единице поля $F$, а все остальные элементы равны нулю:
>
> $$
> E_n = \operatorname{diag}(1, 1, \dots, 1) = \begin{pmatrix}
> 1 & 0 & \dots & 0 \\
> 0 & 1 & \dots & 0 \\
> \vdots & \vdots & \ddots & \vdots \\
> 0 & 0 & \dots & 1
> \end{pmatrix}.
> $$

Элементы единичной матрицы удобно записывать через **символ Кронекера** $\delta_{ij}$, который равен $1$ при совпадающих индексах и $0$ при различных:

$$
(E_n)_{ij} = \delta_{ij} = \begin{cases}
1, & i = j, \\
0, & i \neq j.
\end{cases}
$$

Примеры особых матриц:
* верхнетреугольная (с нулём на диагонали): $\begin{pmatrix} 2 & -1 & 4 \\ 0 & 0 & 5 \\ 0 & 0 & 3 \end{pmatrix}$;
* нижнетреугольная: $\begin{pmatrix} 1 & 0 & 0 \\ -3 & 2 & 0 \\ 7 & 4 & -1 \end{pmatrix}$;
* диагональная: $\operatorname{diag}(5, 0, -2) = \begin{pmatrix} 5 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{pmatrix}$;
* единичная порядка $3$: $E_3 = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$ (для $n = 1$ единичной матрицей служит $E_1 = (1)$).

<svg viewBox="0 0 420 264" width="100%" style="max-width: 460px; height: auto; display: block; margin: 1em auto;" font-family="system-ui, -apple-system, sans-serif">
  <text x="27" y="83" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">A =</text>
  <rect x="145" y="25" width="44" height="104" rx="4" fill="#4f8df5" fill-opacity="0.12"/>
  <rect x="61" y="67" width="227" height="24" rx="4" fill="#3aa757" fill-opacity="0.14"/>
  <rect x="145" y="67" width="44" height="24" rx="4" fill="#e06c75" fill-opacity="0.22" stroke="#e06c75" stroke-width="1.5"/>
  <path d="M 63,25 L 55,25 L 55,129 L 63,129" fill="none" stroke="currentColor" stroke-width="1.6"/>
  <path d="M 285,25 L 293,25 L 293,129 L 285,129" fill="none" stroke="currentColor" stroke-width="1.6"/>
  <text x="167" y="17" text-anchor="middle" font-size="10.5" font-weight="600" fill="#4f8df5">j-й столбец</text>
  <text x="303" y="82" text-anchor="start" font-size="10.5" font-weight="600" fill="#3aa757">i-я строка</text>
  <text x="82" y="42" text-anchor="middle" font-size="11.5" fill="currentColor">a₁₁</text>
  <text x="119" y="42" text-anchor="middle" font-size="11.5" fill="currentColor">…</text>
  <text x="167" y="42" text-anchor="middle" font-size="11.5" font-weight="600" fill="#4f8df5">a₁ⱼ</text>
  <text x="217" y="42" text-anchor="middle" font-size="11.5" fill="currentColor">…</text>
  <text x="263" y="42" text-anchor="middle" font-size="11.5" fill="currentColor">a₁ₙ</text>
  <text x="82" y="60" text-anchor="middle" font-size="11" fill="currentColor">⋮</text>
  <text x="167" y="60" text-anchor="middle" font-size="11" fill="#4f8df5">⋮</text>
  <text x="263" y="60" text-anchor="middle" font-size="11" fill="currentColor">⋮</text>
  <text x="82" y="83" text-anchor="middle" font-size="11.5" font-weight="600" fill="#3aa757">aᵢ₁</text>
  <text x="119" y="83" text-anchor="middle" font-size="11.5" fill="#3aa757">…</text>
  <text x="167" y="83" text-anchor="middle" font-size="12" font-weight="700" fill="#e06c75">aᵢⱼ</text>
  <text x="217" y="83" text-anchor="middle" font-size="11.5" fill="#3aa757">…</text>
  <text x="263" y="83" text-anchor="middle" font-size="11.5" font-weight="600" fill="#3aa757">aᵢₙ</text>
  <text x="82" y="102" text-anchor="middle" font-size="11" fill="currentColor">⋮</text>
  <text x="167" y="102" text-anchor="middle" font-size="11" fill="#4f8df5">⋮</text>
  <text x="263" y="102" text-anchor="middle" font-size="11" fill="currentColor">⋮</text>
  <text x="82" y="121" text-anchor="middle" font-size="11.5" fill="currentColor">aₘ₁</text>
  <text x="119" y="121" text-anchor="middle" font-size="11.5" fill="currentColor">…</text>
  <text x="167" y="121" text-anchor="middle" font-size="11.5" font-weight="600" fill="#4f8df5">aₘⱼ</text>
  <text x="217" y="121" text-anchor="middle" font-size="11.5" fill="currentColor">…</text>
  <text x="263" y="121" text-anchor="middle" font-size="11.5" fill="currentColor">aₘₙ</text>
  <text x="174" y="146" text-anchor="middle" font-size="10.5" fill="currentColor">размер m × n  (m строк, n столбцов)</text>
  <line x1="16" y1="158" x2="404" y2="158" stroke="currentColor" stroke-width="1" opacity="0.22"/>
  <polygon points="27,175 89,175 89,233 67,233 27,194" fill="#4f8df5" fill-opacity="0.14"/>
  <path d="M 30,173 L 23,173 L 23,234 L 30,234" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <path d="M 86,173 L 93,173 L 93,234 L 86,234" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <text x="38" y="191" text-anchor="middle" font-size="12" font-weight="700" fill="#4f8df5">∗</text>
  <text x="58" y="191" text-anchor="middle" font-size="12" font-weight="600" fill="#4f8df5">∗</text>
  <text x="78" y="191" text-anchor="middle" font-size="12" font-weight="600" fill="#4f8df5">∗</text>
  <text x="38" y="209" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="58" y="209" text-anchor="middle" font-size="12" font-weight="700" fill="#4f8df5">∗</text>
  <text x="78" y="209" text-anchor="middle" font-size="12" font-weight="600" fill="#4f8df5">∗</text>
  <text x="38" y="227" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="58" y="227" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="78" y="227" text-anchor="middle" font-size="12" font-weight="700" fill="#4f8df5">∗</text>
  <text x="58" y="252" text-anchor="middle" font-size="10.2" font-weight="600" fill="currentColor">Верхнетреуг.</text>
  <polygon points="128,175 150,175 190,213 190,233 128,233" fill="#4f8df5" fill-opacity="0.14"/>
  <path d="M 131,173 L 124,173 L 124,234 L 131,234" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <path d="M 187,173 L 194,173 L 194,234 L 187,234" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <text x="139" y="191" text-anchor="middle" font-size="12" font-weight="700" fill="#4f8df5">∗</text>
  <text x="159" y="191" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="179" y="191" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="139" y="209" text-anchor="middle" font-size="12" font-weight="600" fill="#4f8df5">∗</text>
  <text x="159" y="209" text-anchor="middle" font-size="12" font-weight="700" fill="#4f8df5">∗</text>
  <text x="179" y="209" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="139" y="227" text-anchor="middle" font-size="12" font-weight="600" fill="#4f8df5">∗</text>
  <text x="159" y="227" text-anchor="middle" font-size="12" font-weight="600" fill="#4f8df5">∗</text>
  <text x="179" y="227" text-anchor="middle" font-size="12" font-weight="700" fill="#4f8df5">∗</text>
  <text x="159" y="252" text-anchor="middle" font-size="10.2" font-weight="600" fill="currentColor">Нижнетреуг.</text>
  <line x1="241" y1="186" x2="281" y2="222" stroke="#3aa757" stroke-width="15" stroke-linecap="round" opacity="0.16"/>
  <path d="M 233,173 L 226,173 L 226,234 L 233,234" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <path d="M 289,173 L 296,173 L 296,234 L 289,234" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <text x="241" y="191" text-anchor="middle" font-size="11" font-weight="700" fill="#3aa757">d₁</text>
  <text x="261" y="191" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="281" y="191" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="241" y="209" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="261" y="209" text-anchor="middle" font-size="11" font-weight="700" fill="#3aa757">d₂</text>
  <text x="281" y="209" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="241" y="227" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="261" y="227" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="281" y="227" text-anchor="middle" font-size="11" font-weight="700" fill="#3aa757">d₃</text>
  <text x="261" y="252" text-anchor="middle" font-size="10.2" font-weight="600" fill="currentColor">Диагональная</text>
  <line x1="342" y1="186" x2="382" y2="222" stroke="#e06c75" stroke-width="15" stroke-linecap="round" opacity="0.18"/>
  <path d="M 334,173 L 327,173 L 327,234 L 334,234" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <path d="M 390,173 L 397,173 L 397,234 L 390,234" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <text x="342" y="191" text-anchor="middle" font-size="11.5" font-weight="700" fill="#e06c75">1</text>
  <text x="362" y="191" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="382" y="191" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="342" y="209" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="362" y="209" text-anchor="middle" font-size="11.5" font-weight="700" fill="#e06c75">1</text>
  <text x="382" y="209" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="342" y="227" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="362" y="227" text-anchor="middle" font-size="11" opacity="0.55" fill="currentColor">0</text>
  <text x="382" y="227" text-anchor="middle" font-size="11.5" font-weight="700" fill="#e06c75">1</text>
  <text x="362" y="252" text-anchor="middle" font-size="10.2" font-weight="600" fill="currentColor">Единичная E₃</text>
</svg>

> [!NOTE] Три частые неточности в определениях
> 1. **Порядок индексов — сначала строка, потом столбец.** В матрице $A = \begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{pmatrix}$ элемент $a_{23}$ стоит во **2-й строке и 3-м столбце** и равен $6$, а элемента $a_{32}$ вообще не существует (у матрицы лишь $2$ строки).
> 2. **Нули на главной диагонали допустимы.** В определениях верхнетреугольной, нижнетреугольной и диагональной матриц ограничения наложены только на элементы *вне* главной диагонали; сами диагональные элементы (обозначенные выше символом $\ast$ и $d_k$) могут быть любыми, в том числе нулями. Поэтому $\operatorname{diag}(5, 0, -2)$ и даже $O_{3 \times 3}$ — вполне законные диагональные и треугольные матрицы.
> 3. **Треугольность, диагональность и единичность определены только для квадратных матриц.** Матрица $\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$ размера $2 \times 3$ не является ни диагональной, ни единичной.

---

## 2. Линейные операции над матрицами

Простейшие действия с матрицами — сложение, вычитание и умножение на число (элемент поля $F$, называемый в линейной алгебре **скаляром**) — выполняются поэлементно и сохраняют размер матрицы.

### Сложение, вычитание и умножение на число

> **Сумма матриц.** Для двух матриц **одинакового размера** $A = (a_{ij})$ и $B = (b_{ij})$ из $M_{m \times n}(F)$ их **суммой** $C = A + B$ называют матрицу того же размера $m \times n$, элементы которой равны суммам соответствующих элементов:
>
> $$
> c_{ij} = a_{ij} + b_{ij} \qquad (i = 1, \dots, m; \;\; j = 1, \dots, n).
> $$

> **Умножение матрицы на число.** Для матрицы $A = (a_{ij}) \in M_{m \times n}(F)$ и скаляра $\alpha \in F$ **произведением** $\alpha A$ (пишут также $A\alpha$) называют матрицу того же размера $m \times n$, каждый элемент которой умножен на $\alpha$:
>
> $$
> (\alpha A)_{ij} = \alpha \cdot a_{ij} \qquad (i = 1, \dots, m; \;\; j = 1, \dots, n).
> $$

*(Частный случай при $\alpha = -1$ даёт **противоположную матрицу** $-A = (-1)A = (-a_{ij})$, а через неё для матриц одинакового размера $m \times n$ определяют **вычитание**: $A - B = A + (-B) = (a_{ij} - b_{ij})$.)*

Все действия над элементами проводятся по правилам выбранного поля $F$: над $\mathbb{R}$ — обычная арифметика, над $\mathbb{C}$ — действия с комплексными числами, над $\mathbb{Z}_2$ — арифметика по модулю $2$ (где $1 + 1 = 0$ и $-A = A$).

**Пример 1 (линейная комбинация матриц).** Над полем $\mathbb{R}$ даны матрицы:

$$
A = \begin{pmatrix} 1 & -2 & 0 \\ 3 & 4 & -1 \end{pmatrix}, \qquad B = \begin{pmatrix} 2 & 1 & -3 \\ -1 & 0 & 5 \end{pmatrix}, \qquad C = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}.
$$

Найдём $2A - 3B$ и выясним, определена ли сумма $A + C$.

1. Матрицы $A$ и $B$ имеют один и тот же размер $2 \times 3$, поэтому линейная комбинация $2A - 3B$ определена. Умножаем каждую матрицу на свой скаляр:

$$
2A = \begin{pmatrix} 2 & -4 & 0 \\ 6 & 8 & -2 \end{pmatrix}, \qquad 3B = \begin{pmatrix} 6 & 3 & -9 \\ -3 & 0 & 15 \end{pmatrix}.
$$

2. Вычитаем $3B$ из $2A$ поэлементно (следя за знаками при вычитании отрицательных чисел $-9$ и $-3$):

$$
2A - 3B = \begin{pmatrix} 2 - 6 & -4 - 3 & 0 - (-9) \\ 6 - (-3) & 8 - 0 & -2 - 15 \end{pmatrix} = \begin{pmatrix} -4 & -7 & 9 \\ 9 & 8 & -17 \end{pmatrix}.
$$

Проверка другим способом — как сумма $2A + (-3)B$: поскольку $(-3)B = \begin{pmatrix} -6 & -3 & 9 \\ 3 & 0 & -15 \end{pmatrix}$, поэлементное сложение с $2A$ даёт ту же матрицу $\begin{pmatrix} -4 & -7 & 9 \\ 9 & 8 & -17 \end{pmatrix}$.

3. Сумма $A + C$ **не определена**, поскольку матрица $A$ имеет размер $2 \times 3$, а матрица $C$ — размер $2 \times 2$.

> [!NOTE] Частые ошибки в линейных операциях
> 1. **Разные размеры при сложении и вычитании.** Складывать и вычитать можно только матрицы абсолютно одинакового размера $m \times n$ — нельзя складывать матрицу $2 \times 3$ с матрицей $3 \times 2$ или дописывать нулевые столбцы «для удобства».
> 2. **Неполное умножение или потеря знака.** При вычислении $\alpha A$ на число $\alpha$ умножается **каждый** элемент матрицы, а не одна строка или один столбец. При вычитании $A - B$ знак меняется у всех элементов $B$ (в примере выше легко ошибиться и записать $0 - 9 = -9$ вместо $0 - (-9) = 9$).

### Свойства сложения и умножения на число

Пусть $A, B, C \in M_{m \times n}(F)$ — произвольные матрицы одного и того же размера, $O = O_{m \times n}$ — нулевая матрица того же размера, а $\alpha, \beta \in F$ — произвольные скаляры (с единицей $1$ и нулём $0$ поля $F$). Тогда выполняются восемь свойств:

1. **Коммутативность сложения:** $A + B = B + A$.
2. **Ассоциативность сложения:** $(A + B) + C = A + (B + C)$.
3. **Нейтральный элемент по сложению:** $A + O = O + A = A$.
4. **Противоположный элемент:** $A + (-A) = (-A) + A = O$.
5. **Ассоциативность умножения на скаляр:** $\alpha(\beta A) = (\alpha\beta)A$.
6. **Дистрибутивность относительно суммы скаляров:** $(\alpha + \beta)A = \alpha A + \beta A$.
7. **Дистрибутивность относительно суммы матриц:** $\alpha(A + B) = \alpha A + \alpha B$.
8. **Особые скаляры:** $1 \cdot A = A$, $\;\; 0 \cdot A = O$, $\;\; \alpha \cdot O = O$.

Проверка всех восьми равенств сводится к прямому применению соответствующих аксиом поля $F$ (глава 1.5) к каждой позиции $(i; j)$ по отдельности. Например, для свойства 7 на позиции $(i; j)$ имеем $\alpha(a_{ij} + b_{ij}) = \alpha a_{ij} + \alpha b_{ij}$, а для свойства 1 — $a_{ij} + b_{ij} = b_{ij} + a_{ij}$. В терминах главы 1.5 первые четыре свойства означают, что множество $(M_{m \times n}(F), +)$ образует **абелеву группу** с нулём $O_{m \times n}$ и противоположным элементом $-A$.

---

## 3. Произведение матриц и возведение в степень

На первый взгляд умножение матриц могло бы казаться естественным определять поэлементно, как сложение. Однако такая операция почти не встречается на практике. Гораздо полезнее правило, возникшее из подсчёта сумм парных произведений — например, при вычислении стоимости закупок.

Пусть в двух заказах содержатся три вида товаров (записанных в строки матрицы $A$ размера $2 \times 3$), а в двух магазинах известны цены каждого из этих товаров (записанных в столбцы матрицы $B$ размера $3 \times 2$):

$$
A = \begin{pmatrix} 2 & 1 & 3 \\ 1 & 4 & 2 \end{pmatrix}, \qquad B = \begin{pmatrix} 10 & 12 \\ 20 & 15 \\ 5 & 8 \end{pmatrix}.
$$

Чтобы узнать стоимость 1-го заказа в 1-м магазине, количество каждого товара из **1-й строки** $A$ умножают на цену этого же товара из **1-го столбца** $B$ и складывают:

$$
2 \cdot 10 + 1 \cdot 20 + 3 \cdot 5 = 55.
$$

Аналогично стоимость 1-го заказа во 2-м магазине равна $2 \cdot 12 + 1 \cdot 15 + 3 \cdot 8 = 63$, а для 2-го заказа в двух магазинах получают $1 \cdot 10 + 4 \cdot 20 + 2 \cdot 5 = 100$ и $1 \cdot 12 + 4 \cdot 15 + 2 \cdot 8 = 88$. Именно так — «строка на столбец» — определяется произведение матриц.

### Определение произведения матриц

> **Произведение матриц.** Пусть матрица $A = (a_{ij})$ имеет размер $m \times k$, а матрица $B = (b_{ij})$ — размер $k \times n$ над полем $F$ (то есть **число столбцов левой матрицы $A$ равно числу строк правой матрицы $B$**).
>
> **Произведением** $C = AB$ называют матрицу размера $m \times n$, элемент которой $c_{ij}$ на пересечении $i$-й строки и $j$-го столбца равен сумме произведений соответствующих элементов $i$-й строки матрицы $A$ и $j$-го столбца матрицы $B$:
>
> $$
> c_{ij} = \sum_{r=1}^{k} a_{ir} b_{rj} = a_{i1} b_{1j} + a_{i2} b_{2j} + \dots + a_{ik} b_{kj}
> $$
>
> для всех $i = 1, \dots, m$ и $j = 1, \dots, n$.

Если число столбцов $A$ не совпадает с числом строк $B$, произведение $AB$ **не определено**. Удобно проверять размеры по схеме «рядом»: внутренние числа должны совпасть (и «схлопываются»), а внешние задают размер итоговой матрицы.

<svg viewBox="0 0 420 198" width="100%" style="max-width: 460px; height: auto; display: block; margin: 1em auto;" font-family="system-ui, -apple-system, sans-serif">
  <text x="115" y="19" text-anchor="middle" font-size="10" fill="currentColor" opacity="0.75">A</text>
  <text x="201" y="19" text-anchor="middle" font-size="10" fill="currentColor" opacity="0.75">B</text>
  <text x="303" y="19" text-anchor="middle" font-size="10" fill="currentColor" opacity="0.75">C = AB</text>
  <text x="103" y="37" text-anchor="middle" font-size="14" font-weight="700" fill="#3aa757">m</text>
  <text x="116" y="37" text-anchor="middle" font-size="13" fill="currentColor">×</text>
  <text x="128" y="37" text-anchor="middle" font-size="14" font-weight="700" fill="#4f8df5">k</text>
  <text x="158" y="37" text-anchor="middle" font-size="16" font-weight="700" fill="currentColor">⋅</text>
  <text x="188" y="37" text-anchor="middle" font-size="14" font-weight="700" fill="#4f8df5">k</text>
  <text x="201" y="37" text-anchor="middle" font-size="13" fill="currentColor">×</text>
  <text x="213" y="37" text-anchor="middle" font-size="14" font-weight="700" fill="#e06c75">n</text>
  <text x="251" y="37" text-anchor="middle" font-size="15" font-weight="600" fill="currentColor">=</text>
  <text x="290" y="37" text-anchor="middle" font-size="14" font-weight="700" fill="#3aa757">m</text>
  <text x="303" y="37" text-anchor="middle" font-size="13" fill="currentColor">×</text>
  <text x="316" y="37" text-anchor="middle" font-size="14" font-weight="700" fill="#e06c75">n</text>
  <path d="M 128,43 L 128,53 L 188,53 L 188,43" fill="none" stroke="#4f8df5" stroke-width="1.5"/>
  <text x="158" y="66" text-anchor="middle" font-size="10" font-weight="600" fill="#4f8df5">должны совпадать</text>
  <line x1="16" y1="76" x2="404" y2="76" stroke="currentColor" stroke-width="1" opacity="0.22"/>
  <text x="83" y="94" text-anchor="middle" font-size="10.5" font-weight="600" fill="currentColor">A (m × k)</text>
  <rect x="33" y="121" width="100" height="22" rx="4" fill="#3aa757" fill-opacity="0.16" stroke="#3aa757" stroke-width="1.4"/>
  <path d="M 35,102 L 28,102 L 28,162 L 35,162" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <path d="M 131,102 L 138,102 L 138,162 L 131,162" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="83" y="136" text-anchor="middle" font-size="11.5" font-weight="600" fill="#3aa757">aᵢ₁   aᵢ₂   …   aᵢₖ</text>
  <text x="83" y="114" text-anchor="middle" font-size="9.5" opacity="0.55" fill="currentColor">⋮</text>
  <text x="83" y="155" text-anchor="middle" font-size="9.5" opacity="0.55" fill="currentColor">⋮</text>
  <text x="153" y="137" text-anchor="middle" font-size="18" font-weight="700" fill="currentColor">⋅</text>
  <text x="208" y="94" text-anchor="middle" font-size="10.5" font-weight="600" fill="currentColor">B (k × n)</text>
  <rect x="190" y="104" width="36" height="56" rx="4" fill="#4f8df5" fill-opacity="0.14" stroke="#4f8df5" stroke-width="1.4"/>
  <path d="M 176,102 L 169,102 L 169,162 L 176,162" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <path d="M 240,102 L 247,102 L 247,162 L 240,162" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="208" y="117" text-anchor="middle" font-size="11" font-weight="600" fill="#4f8df5">b₁ⱼ</text>
  <text x="208" y="131" text-anchor="middle" font-size="11" font-weight="600" fill="#4f8df5">b₂ⱼ</text>
  <text x="208" y="143" text-anchor="middle" font-size="9.5" fill="#4f8df5">⋮</text>
  <text x="208" y="155" text-anchor="middle" font-size="11" font-weight="600" fill="#4f8df5">bₖⱼ</text>
  <text x="262" y="137" text-anchor="middle" font-size="16" font-weight="600" fill="currentColor">=</text>
  <text x="333" y="94" text-anchor="middle" font-size="10.5" font-weight="600" fill="currentColor">C (m × n)</text>
  <rect x="315" y="121" width="36" height="22" rx="4" fill="#e06c75" fill-opacity="0.22" stroke="#e06c75" stroke-width="1.6"/>
  <path d="M 284,102 L 277,102 L 277,162 L 284,162" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <path d="M 382,102 L 389,102 L 389,162 L 382,162" fill="none" stroke="currentColor" stroke-width="1.5"/>
  <text x="333" y="136" text-anchor="middle" font-size="12" font-weight="700" fill="#e06c75">cᵢⱼ</text>
  <text x="299" y="135" text-anchor="middle" font-size="10" opacity="0.45" fill="currentColor">…</text>
  <text x="367" y="135" text-anchor="middle" font-size="10" opacity="0.45" fill="currentColor">…</text>
  <text x="333" y="114" text-anchor="middle" font-size="9.5" opacity="0.45" fill="currentColor">⋮</text>
  <text x="333" y="155" text-anchor="middle" font-size="9.5" opacity="0.45" fill="currentColor">⋮</text>
  <text x="210" y="186" text-anchor="middle" font-size="11.5" fill="currentColor"><tspan font-weight="700" fill="#e06c75">cᵢⱼ</tspan> = aᵢ₁ b₁ⱼ + aᵢ₂ b₂ⱼ + … + aᵢₖ bₖⱼ</text>
</svg>

### Примеры умножения и неожиданные эффекты

**Пример 2 (прямоугольные матрицы: разные размеры у $AB$ и $BA$).** Над $\mathbb{R}$ заданы матрицы:

$$
A = \begin{pmatrix} 1 & 2 & -1 \\ 0 & 3 & 4 \end{pmatrix}, \qquad B = \begin{pmatrix} 2 & -1 \\ 1 & 0 \\ 3 & 2 \end{pmatrix}.
$$

Размер $A$ равен $2 \times 3$, размер $B$ равен $3 \times 2$. Проверим согласованность:
* для $AB$: $(2 \times 3) \cdot (3 \times 2) \to 2 \times 2$ (определено);
* для $BA$: $(3 \times 2) \cdot (2 \times 3) \to 3 \times 3$ (тоже определено, но **другого размера**).

Вычислим $C = AB$ (размер $2 \times 2$):
* $c_{11} = 1 \cdot 2 + 2 \cdot 1 + (-1) \cdot 3 = 2 + 2 - 3 = 1$;
* $c_{12} = 1 \cdot (-1) + 2 \cdot 0 + (-1) \cdot 2 = -1 + 0 - 2 = -3$;
* $c_{21} = 0 \cdot 2 + 3 \cdot 1 + 4 \cdot 3 = 0 + 3 + 12 = 15$;
* $c_{22} = 0 \cdot (-1) + 3 \cdot 0 + 4 \cdot 2 = 0 + 0 + 8 = 8$.

Итого:

$$
AB = \begin{pmatrix} 1 & -3 \\ 15 & 8 \end{pmatrix}.
$$

Теперь вычислим $D = BA$ (размер $3 \times 3$):

$$
BA = \begin{pmatrix}
2 \cdot 1 + (-1) \cdot 0 & 2 \cdot 2 + (-1) \cdot 3 & 2 \cdot (-1) + (-1) \cdot 4 \\
1 \cdot 1 + 0 \cdot 0 & 1 \cdot 2 + 0 \cdot 3 & 1 \cdot (-1) + 0 \cdot 4 \\
3 \cdot 1 + 2 \cdot 0 & 3 \cdot 2 + 2 \cdot 3 & 3 \cdot (-1) + 2 \cdot 4
\end{pmatrix} = \begin{pmatrix}
2 & 1 & -6 \\
1 & 2 & -1 \\
3 & 12 & 5
\end{pmatrix}.
$$

В общем случае для прямоугольных матриц может оказаться, что $AB$ существует, а $BA$ вообще не определено (например, для размеров $2 \times 3$ и $3 \times 5$: произведение $BA$ имеет несовместимые размеры $(3 \times 5) \cdot (2 \times 3)$).

Даже для квадратных матриц одного порядка $n \ge 2$ умножение теряет три привычных свойства школьной арифметики: **перестановочность**, **отсутствие делителей нуля** и **закон сокращения**.

**Пример 3 (квадратные матрицы $2 \times 2$).**

1. **Некоммутативность ($AB \neq BA$).** Возьмём $A = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ и $B = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$:

$$
AB = \begin{pmatrix} 1 \cdot 0 + 2 \cdot 1 & 1 \cdot 1 + 2 \cdot 0 \\ 0 \cdot 0 + 1 \cdot 1 & 0 \cdot 1 + 1 \cdot 0 \end{pmatrix} = \begin{pmatrix} 2 & 1 \\ 1 & 0 \end{pmatrix},
$$

$$
BA = \begin{pmatrix} 0 \cdot 1 + 1 \cdot 0 & 0 \cdot 2 + 1 \cdot 1 \\ 1 \cdot 1 + 0 \cdot 0 & 1 \cdot 2 + 0 \cdot 1 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ 1 & 2 \end{pmatrix}.
$$

Произведения не совпадают: $AB \neq BA$. *(Если для пары квадратных матриц одного порядка всё же выполняется $AB = BA$, их называют **перестановочными** или **коммутирующими**.)*

2. **Делители нуля ($PQ = O$ при $P \neq O$ и $Q \neq O$).** Рассмотрим ненулевые матрицы $P = \begin{pmatrix} 1 & 1 \\ 2 & 2 \end{pmatrix}$ и $Q = \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}$:

$$
PQ = \begin{pmatrix} 1 - 1 & -1 + 1 \\ 2 - 2 & -2 + 2 \end{pmatrix} = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix} = O_{2 \times 2}.
$$

В то же время произведение в обратном порядке нулём не является: $QP = \begin{pmatrix} -1 & -1 \\ 1 & 1 \end{pmatrix} \neq O_{2 \times 2}$.

3. **Нарушение закона сокращения ($PR = PS$ при $P \neq O$, но $R \neq S$).** Для той же ненулевой матрицы $P = \begin{pmatrix} 1 & 1 \\ 2 & 2 \end{pmatrix}$ и двух *различных* матриц $R = \begin{pmatrix} 2 & 0 \\ 1 & 3 \end{pmatrix}$, $S = \begin{pmatrix} 3 & -1 \\ 0 & 4 \end{pmatrix}$ получаем:

$$
PR = \begin{pmatrix} 3 & 3 \\ 6 & 6 \end{pmatrix}, \qquad PS = \begin{pmatrix} 3 & 3 \\ 6 & 6 \end{pmatrix}.
$$

Равенство $PR = PS$ верно, однако сократить обе части на $P$ нельзя: $R \neq S$ (причина в том, что $P(R - S) = P(-Q) = O$).

### Особые случаи умножения

* **Умножение на единичную матрицу.** Для любой прямоугольной матрицы $A$ размера $m \times n$ единичная матрица играет роль нейтрального элемента — но **слева и справа нужны разные порядки** (чтобы совпали внутренние размеры):

$$
E_m A = A, \qquad A E_n = A.
$$

  Действительно, $(E_m A)_{ij} = \sum_{r=1}^{m} \delta_{ir} a_{rj} = a_{ij}$ (в сумме выживает лишь слагаемое с $r = i$), и аналогично $(A E_n)_{ij} = \sum_{r=1}^{n} a_{ir} \delta_{rj} = a_{ij}$ (выживает лишь $r = j$). Для квадратной матрицы $A \in M_n(F)$ порядки совпадают: $E_n A = A E_n = A$.

* **Умножение на нулевую матрицу.** При согласованных размерах произведение всегда равно нулевой матрице (итоговый размер определяется внешними числами):

$$
O_{p \times m} A_{m \times n} = O_{p \times n}, \qquad A_{m \times n} O_{n \times q} = O_{m \times q}.
$$

* **Строка на столбец и столбец на строку.** Для $u = \begin{pmatrix} 2 & -1 & 3 \end{pmatrix}$ ($1 \times 3$) и $v = \begin{pmatrix} 4 \\ 5 \\ -2 \end{pmatrix}$ ($3 \times 1$):
  * произведение $uv$ имеет размер $(1 \times 3) \cdot (3 \times 1) = 1 \times 1$:

$$
uv = \bigl(2 \cdot 4 + (-1) \cdot 5 + 3 \cdot (-2)\bigr) = (-3);
$$

  * произведение $vu$ имеет размер $(3 \times 1) \cdot (1 \times 3) = 3 \times 3$:

$$
vu = \begin{pmatrix}
4 \cdot 2 & 4 \cdot (-1) & 4 \cdot 3 \\
5 \cdot 2 & 5 \cdot (-1) & 5 \cdot 3 \\
(-2) \cdot 2 & (-2) \cdot (-1) & (-2) \cdot 3
\end{pmatrix} = \begin{pmatrix}
8 & -4 & 12 \\
10 & -5 & 15 \\
-4 & 2 & -6
\end{pmatrix}.
$$

* **Умножение на диагональную матрицу.** Для $D = \operatorname{diag}(d_1, \dots, d_m)$ и $A \in M_{m \times n}(F)$ умножение $DA$ **слева** умножает $i$-ю строку матрицы $A$ на число $d_i$, а умножение $AD'$ **справа** на $D' = \operatorname{diag}(d'_1, \dots, d'_n)$ умножает $j$-й столбец $A$ на число $d'_j$.

> [!NOTE] Главные ловушки при умножении матриц
> 1. **Не поэлементно.** Перемножать матрицы «позиция на позицию» ($a_{ij} b_{ij}$) нельзя — всегда применяется правило «строка левой матрицы на столбец правой».
> 2. **Порядок множителей важен.** Заменять $AB$ на $BA$ запрещено, если перестановочность не доказана отдельно.
> 3. **Нет правила «$AB = O \implies A = O$ или $B = O$»** и нет сокращения на ненулевую матрицу (пример 3).
> 4. **Размеры $E_m$ и $E_n$.** Для неквадратной матрицы $A$ размера $m \times n$ записи $E_n A$ и $A E_m$ вообще не определены — единичная матрица подбирается под ближайший к ней размер $A$.

### Свойства произведения матриц

При условии, что все встречающиеся размеры матриц согласованы для указанных операций (и скаляр $\alpha \in F$ произволен), выполняются следующие свойства:

1. **Ассоциативность:** $(AB)C = A(BC)$ *(для $A \in M_{m \times k}(F)$, $B \in M_{k \times l}(F)$, $C \in M_{l \times n}(F)$)*.
2. **Левая дистрибутивность:** $A(B + C) = AB + AC$ *(для $A \in M_{m \times k}(F)$ и $B, C \in M_{k \times n}(F)$)*.
3. **Правая дистрибутивность:** $(A + B)C = AC + BC$ *(для $A, B \in M_{m \times k}(F)$ и $C \in M_{k \times n}(F)$)*.
4. **Сочетательность со скаляром:** $\alpha(AB) = (\alpha A)B = A(\alpha B)$ *(для $A \in M_{m \times k}(F)$ и $B \in M_{k \times n}(F)$)*.
5. **Свойства единичной и нулевой матриц:** $E_m A = A E_n = A$ и $O_{p \times m} A = O_{p \times n}$, $A O_{n \times q} = O_{m \times q}$ *(для $A \in M_{m \times n}(F)$)*.

В терминах главы 1.5 сложение и умножение наделяют множество всех квадратных матриц $M_n(F)$ структурой **ассоциативного кольца с единицей $E_n$** (обещанный ранее пример некоммутативного кольца): при $n = 1$ это кольцо по сути совпадает с самим полем $F$, а при каждом $n \ge 2$ оно некоммутативно и содержит делители нуля.

Идея доказательства ассоциативности и дистрибутивности состоит в том, чтобы расписать элемент $(i; j)$ обеих частей равенства через суммы по определению произведения, переставить порядок конечных сумм и воспользоваться дистрибутивностью и ассоциативностью самого поля $F$.

> [!abstract]- Доказательство ассоциативности и дистрибутивности
> **1. Ассоциативность: $(AB)C = A(BC)$.** Пусть $A \in M_{m \times k}(F)$, $B \in M_{k \times l}(F)$ и $C \in M_{l \times n}(F)$. Обе матрицы $(AB)C$ и $A(BC)$ определены и имеют одинаковый размер $m \times n$:
> * $(AB)$ имеет размер $m \times l$, поэтому $(AB)C$ имеет размер $(m \times l) \cdot (l \times n) = m \times n$;
> * $(BC)$ имеет размер $k \times n$, поэтому $A(BC)$ имеет размер $(m \times k) \cdot (k \times n) = m \times n$.
>
> Вычислим элемент с индексами $(i; j)$ левой части (где $1 \le i \le m$, $1 \le j \le n$):
>
> $$
> \bigl((AB)C\bigr)_{ij} = \sum_{s=1}^{l} (AB)_{is} c_{sj} = \sum_{s=1}^{l} \left(\sum_{r=1}^{k} a_{ir} b_{rs}\right) c_{sj}.
> $$
>
> Раскрыв скобки по правой дистрибутивности поля $F$, получаем двойную конечную сумму:
>
> $$
> \sum_{s=1}^{l} \sum_{r=1}^{k} (a_{ir} b_{rs}) c_{sj}.
> $$
>
> В силу коммутативности и ассоциативности сложения в $F$ порядок конечного суммирования можно поменять местами (сначала суммировать по $s$, затем по $r$). Одновременно применим ассоциативность умножения $(a_{ir} b_{rs}) c_{sj} = a_{ir} (b_{rs} c_{sj})$ и вынесем общий множитель $a_{ir}$, не зависящий от $s$, по левой дистрибутивности:
>
> $$
> \sum_{r=1}^{k} \sum_{s=1}^{l} a_{ir} (b_{rs} c_{sj}) = \sum_{r=1}^{k} a_{ir} \left(\sum_{s=1}^{l} b_{rs} c_{sj}\right) = \sum_{r=1}^{k} a_{ir} (BC)_{rj} = \bigl(A(BC)\bigr)_{ij}.
> $$
>
> Поскольку элементы совпадают для всех $(i; j)$, матрицы $(AB)C$ и $A(BC)$ равны.
>
> **2. Левая дистрибутивность: $A(B + C) = AB + AC$.** Пусть $A \in M_{m \times k}(F)$ и $B, C \in M_{k \times n}(F)$. Обе части определены и имеют размер $m \times n$. Для произвольной позиции $(i; j)$ применяем левую дистрибутивность поля $F$ и перегруппировку конечной суммы:
>
> $$
> \bigl(A(B + C)\bigr)_{ij} = \sum_{r=1}^{k} a_{ir} (b_{rj} + c_{rj}) = \sum_{r=1}^{k} (a_{ir} b_{rj} + a_{ir} c_{rj})
> $$
>
> $$
> = \sum_{r=1}^{k} a_{ir} b_{rj} + \sum_{r=1}^{k} a_{ir} c_{rj} = (AB)_{ij} + (AC)_{ij} = (AB + AC)_{ij}.
> $$
>
> Правая дистрибутивность $(A + B)C = AC + BC$ доказывается аналогично через правую дистрибутивность поля $F$, а свойство $\alpha(AB) = (\alpha A)B = A(\alpha B)$ следует из того, что скаляр $\alpha$ свободно вносится в сумму и переставляется с элементами поля $F$:
>
> $$
> \alpha \sum_{r=1}^{k} a_{ir} b_{rj} = \sum_{r=1}^{k} (\alpha a_{ir}) b_{rj} = \sum_{r=1}^{k} a_{ir} (\alpha b_{rj}).
> $$
>
> $\blacksquare$

### Возведение квадратной матрицы в степень

Операция умножения матрицы самой на себя $A \cdot A$ требует, чтобы число столбцов совпадало с числом строк, поэтому возведение в степень определено **только для квадратных матриц** $A \in M_n(F)$.

> **Целая неотрицательная степень** квадратной матрицы $A \in M_n(F)$ определяется равенствами:
>
> $$
> A^0 = E_n, \qquad A^1 = A, \qquad A^k = \underbrace{A \cdot A \cdots A}_{k \text{ раз}} \quad (k \in \mathbb{N}).
> $$
>
> *(По принятому соглашению $A^0 = E_n$ распространяется и на нулевую квадратную матрицу: $O_{n \times n}^0 = E_n$. Отрицательные степени матриц в этой главе не рассматриваются: они требуют понятия обратной матрицы, которое вводится в главе 2.3.)*

В силу ассоциативности умножения скобки в произведении $k$ одинаковых матриц можно расставлять произвольно, а для любых целых $p, q \ge 0$ выполняются привычные правила степеней:

$$
A^p A^q = A^{p+q}, \qquad (A^p)^q = A^{pq}.
$$

Для простейших матриц степени находятся сразу: $E_n^k = E_n$ для всех $k \ge 0$, $O_{n \times n}^k = O_{n \times n}$ для всех $k \ge 1$, а для любой диагональной матрицы $D = \operatorname{diag}(d_1, \dots, d_n)$ степень вычисляется поэлементно на диагонали:

$$
D^k = \operatorname{diag}\!\left(d_1^k, d_2^k, \dots, d_n^k\right) \qquad (k \in \mathbb{N}).
$$

*(При $k = 0$ соглашение $D^0 = E_n$ также согласуется с $d_i^0 = 1$ для ненулевых $d_i$.)*

Однако формулы сокращённого умножения в общем случае **ломаются** из-за некоммутативности. Раскрывая квадрат суммы двух квадратных матриц $A, B \in M_n(F)$ по дистрибутивности, получают **четыре** слагаемых:

$$
(A + B)^2 = (A + B)(A + B) = A^2 + AB + BA + B^2.
$$

Заменить $AB + BA$ на $2AB$ (как и раскрывать $(AB)^k$ как $A^k B^k$) допустимо **только для перестановочных матриц** ($AB = BA$). В частности, поскольку любая квадратная матрица коммутирует с единичной ($A E_n = E_n A = A$), формула $(A + E_n)^2 = A^2 + 2A + E_n$ верна всегда.

**Пример 4 (степени матрицы и квадрат суммы).** Используем неперестановочные матрицы из примера 3:

$$
A = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}, \qquad B = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}.
$$

1. Вычислим $A^2$ и $A^3$:

$$
A^2 = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 4 \\ 0 & 1 \end{pmatrix},
$$

$$
A^3 = A^2 A = \begin{pmatrix} 1 & 4 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 6 \\ 0 & 1 \end{pmatrix}.
$$

*(Несложно заметить и доказать по индукции, что для этой матрицы $A^k = \begin{pmatrix} 1 & 2k \\ 0 & 1 \end{pmatrix}$ при любом $k \ge 0$.)*

Для матрицы $B$ имеем $B^2 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = E_2$.

2. Вычислим $(A + B)^2$ напрямую: $A + B = \begin{pmatrix} 1 & 3 \\ 1 & 1 \end{pmatrix}$, откуда:

$$
(A + B)^2 = \begin{pmatrix} 1 & 3 \\ 1 & 1 \end{pmatrix} \begin{pmatrix} 1 & 3 \\ 1 & 1 \end{pmatrix} = \begin{pmatrix} 4 & 6 \\ 2 & 4 \end{pmatrix}.
$$

3. Проверим по верной формуле $A^2 + AB + BA + B^2$ (взяв $AB = \begin{pmatrix} 2 & 1 \\ 1 & 0 \end{pmatrix}$ и $BA = \begin{pmatrix} 0 & 1 \\ 1 & 2 \end{pmatrix}$ из примера 3):

$$
A^2 + AB + BA + B^2 = \begin{pmatrix} 1 & 4 \\ 0 & 1 \end{pmatrix} + \begin{pmatrix} 2 & 1 \\ 1 & 0 \end{pmatrix} + \begin{pmatrix} 0 & 1 \\ 1 & 2 \end{pmatrix} + \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 4 & 6 \\ 2 & 4 \end{pmatrix}.
$$

Результат совпал. Между тем ошибочная «школьная» формула даёт неверный ответ:

$$
A^2 + 2AB + B^2 = \begin{pmatrix} 1 & 4 \\ 0 & 1 \end{pmatrix} + \begin{pmatrix} 4 & 2 \\ 2 & 0 \end{pmatrix} + \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 6 & 6 \\ 2 & 2 \end{pmatrix} \neq (A + B)^2.
$$

---

## 4. Транспонирование матриц

Операция транспонирования переставляет местами строки и столбцы матрицы — визуально она «отражает» таблицу относительно главной диагонали.

### Определение, симметричные и кососимметричные матрицы

> **Транспонированной** к матрице $A = (a_{ij})$ размера $m \times n$ над полем $F$ называют матрицу $A^T$ *(в литературе также пишут $A^{\mathsf{T}}$ или $A'$)* размера **$n \times m$**, строки которой совпадают с соответствующими столбцами матрицы $A$ (а столбцы — со строками $A$):
>
> $$
> (A^T)_{ij} = a_{ji} \qquad (i = 1, \dots, n; \;\; j = 1, \dots, m).
> $$

Например, для прямоугольной матрицы размера $2 \times 3$ получается матрица размера $3 \times 2$:

$$
A = \begin{pmatrix} 1 & 2 & -3 \\ 0 & 4 & 5 \end{pmatrix} \implies A^T = \begin{pmatrix} 1 & 0 \\ 2 & 4 \\ -3 & 5 \end{pmatrix}.
$$

В частности, транспонирование превращает матрицу-строку размера $1 \times n$ в матрицу-столбец размера $n \times 1$ и обратно. Для квадратных матриц размер $n \times n$ при транспонировании сохраняется, что позволяет выделить два важных класса матриц:

* **Симметричная матрица** — квадратная матрица $A \in M_n(F)$, удовлетворяющая условию $A^T = A$, то есть $a_{ij} = a_{ji}$ для всех $i, j$ (элементы симметричны относительно главной диагонали). Пример: $\begin{pmatrix} 2 & -1 & 4 \\ -1 & 5 & 0 \\ 4 & 0 & -3 \end{pmatrix}$.
* **Кососимметричная матрица** — квадратная матрица $A \in M_n(F)$, удовлетворяющая условию $A^T = -A$, то есть $a_{ji} = -a_{ij}$ для всех $i, j$. Для диагональных элементов ($i = j$) это даёт $a_{ii} = -a_{ii}$, то есть $2a_{ii} = 0$. Над полями $\mathbb{R}$ и $\mathbb{C}$ (и вообще над любым полем, где $1 + 1 \neq 0$) отсюда обязательно следует, что **все элементы главной диагонали равны нулю**: $a_{ii} = 0$. Пример над $\mathbb{R}$: $\begin{pmatrix} 0 & 2 & -5 \\ -2 & 0 & 1 \\ 5 & -1 & 0 \end{pmatrix}$. *(В особом случае двоичного поля $\mathbb{Z}_2$, где $-1 = 1$, условие $A^T = -A$ совпадает с $A^T = A$, и на главной диагонали могут стоять единицы.)*

### Свойства транспонирования

При условии согласованности размеров матриц и для произвольного скаляра $\alpha \in F$ справедливы следующие свойства:

1. **Двойное транспонирование:** $(A^T)^T = A$.
2. **Транспонирование суммы и разности:** $(A \pm B)^T = A^T \pm B^T$ *(для $A, B \in M_{m \times n}(F)$)*.
3. **Вынесение скаляра:** $(\alpha A)^T = \alpha A^T$.
4. **Особые матрицы:** $O_{m \times n}^T = O_{n \times m}$ и $E_n^T = E_n$. *(Также неизменна любая диагональная матрица $D^T = D$, а верхнетреугольная матрица при транспонировании переходит в нижнетреугольную и обратно.)*
5. **Транспонирование произведения (смена порядка):** для любых $A \in M_{m \times k}(F)$ и $B \in M_{k \times n}(F)$ выполнено:

$$
(AB)^T = B^T A^T.
$$

*(По индукции свойство 5 распространяется на любое число согласованных множителей: $(A_1 A_2 \cdots A_k)^T = A_k^T \cdots A_2^T A_1^T$. Для квадратной матрицы $A \in M_n(F)$ и любого целого $k \ge 0$ отсюда следует перестановочность транспонирования с возведением в степень: $(A^k)^T = (A^T)^k$.)*

Первые четыре свойства проверяются мгновенно по индексам: например, $((A^T)^T)_{ij} = (A^T)_{ji} = a_{ij}$. Докажем отдельно ключевое свойство 5.

**Доказательство свойства $(AB)^T = B^T A^T$:**
Пусть $A \in M_{m \times k}(F)$ и $B \in M_{k \times n}(F)$. Сначала проверим размеры обеих частей:
* произведение $AB$ имеет размер $m \times n$, поэтому $(AB)^T$ имеет размер $n \times m$;
* матрица $B^T$ имеет размер $n \times k$, а $A^T$ — размер $k \times m$, поэтому произведение $B^T A^T$ определено и также имеет размер $n \times m$.

Теперь вычислим элемент на произвольной позиции $(i; j)$ (где $1 \le i \le n$, $1 \le j \le m$), последовательно применяя определения транспонирования и произведения матриц, а также коммутативность умножения в поле $F$:

$$
\bigl((AB)^T\bigr)_{ij} = (AB)_{ji} = \sum_{r=1}^{k} a_{jr} b_{ri} = \sum_{r=1}^{k} b_{ri} a_{jr} = \sum_{r=1}^{k} (B^T)_{ir} (A^T)_{rj} = (B^T A^T)_{ij}.
$$

Поскольку размеры и все соответствующие элементы совпадают, $(AB)^T = B^T A^T$. $\blacksquare$

> [!NOTE] Ловушка: $(AB)^T \neq A^T B^T$
> При транспонировании произведения **порядок множителей обязательно меняется на противоположный** — по той же причине, по которой в некоммутативной группе $(a * b)^{-1} = b^{-1} * a^{-1}$ (глава 1.5). Если попытаться написать $A^T B^T$ без перестановки, для неквадратных матриц такое выражение чаще всего вообще не существует из-за несовпадения размеров, а для квадратных матриц даёт неверный результат.

**Пример 5 (проверка $(AB)^T = B^T A^T$).** Над $\mathbb{R}$ даны матрицы $A = \begin{pmatrix} 1 & -2 & 3 \\ 0 & 4 & -1 \end{pmatrix}$ размера $2 \times 3$ и $B = \begin{pmatrix} 2 \\ -1 \\ 5 \end{pmatrix}$ размера $3 \times 1$.

1. Вычислим левую часть $(AB)^T$. Сначала находим $AB$ размера $(2 \times 3) \cdot (3 \times 1) = 2 \times 1$:

$$
AB = \begin{pmatrix}
1 \cdot 2 + (-2) \cdot (-1) + 3 \cdot 5 \\
0 \cdot 2 + 4 \cdot (-1) + (-1) \cdot 5
\end{pmatrix} = \begin{pmatrix} 19 \\ -9 \end{pmatrix}.
$$

Транспонируя столбец, получаем матрицу-строку размера $1 \times 2$:

$$
(AB)^T = \begin{pmatrix} 19 & -9 \end{pmatrix}.
$$

2. Вычислим правую часть $B^T A^T$. Записываем транспонированные матрицы: $B^T = \begin{pmatrix} 2 & -1 & 5 \end{pmatrix}$ (размер $1 \times 3$) и $A^T = \begin{pmatrix} 1 & 0 \\ -2 & 4 \\ 3 & -1 \end{pmatrix}$ (размер $3 \times 2$). Перемножаем $(1 \times 3) \cdot (3 \times 2) \to 1 \times 2$:

$$
B^T A^T = \begin{pmatrix}
2 \cdot 1 + (-1) \cdot (-2) + 5 \cdot 3 &
2 \cdot 0 + (-1) \cdot 4 + 5 \cdot (-1)
\end{pmatrix} = \begin{pmatrix} 19 & -9 \end{pmatrix}.
$$

Обе части совпали. При этом произведение $A^T B^T$ имеет несовместимые размеры $(3 \times 2) \cdot (1 \times 3)$ и **не определено**.

### Сводные таблицы

**Основные виды матриц над полем $F$:**

| Вид матрицы | Размеры | Условие на элементы $a_{ij}$ | Ключевая особенность |
| :--- | :---: | :--- | :--- |
| **Нулевая** $O$ | $m \times n$ | $a_{ij} = 0$ для всех $i, j$ | Нейтральный элемент по сложению |
| **Квадратная** | $n \times n$ | Любые $a_{ij} \in F$ | Имеет главную ($i = j$) и побочную ($i + j = n + 1$) диагонали |
| **Верхнетреугольная** | $n \times n$ | $a_{ij} = 0$ при $i > j$ | Нули строго *ниже* главной диагонали (диагональ произвольна) |
| **Нижнетреугольная** | $n \times n$ | $a_{ij} = 0$ при $i < j$ | Нули строго *выше* главной диагонали (диагональ произвольна) |
| **Диагональная** | $n \times n$ | $a_{ij} = 0$ при $i \neq j$ | Одновременно верхне- и нижнетреугольная; $\operatorname{diag}(d_1, \dots, d_n)$ |
| **Единичная** $E_n$ | $n \times n$ | $a_{ij} = \delta_{ij}$ ($1$ при $i = j$, $0$ при $i \neq j$) | Нейтральный элемент по умножению: $E_m A = A = A E_n$ |
| **Симметричная** | $n \times n$ | $a_{ij} = a_{ji}$ ($A^T = A$) | Симметрия относительно главной диагонали |
| **Кососимметричная** | $n \times n$ | $a_{ji} = -a_{ij}$ ($A^T = -A$) | Над $\mathbb{R}, \mathbb{C}$ (при $1 + 1 \neq 0$) на главной диагонали нули |

**Операции над матрицами, свойства и типичные ошибки:**

| Операция | Условие применимости | Размер результата | Формула элемента | Главные свойства и ловушки |
| :--- | :--- | :---: | :--- | :--- |
| **Сложение и вычитание** $A \pm B$ | Одинаковый размер $m \times n$ | $m \times n$ | $a_{ij} \pm b_{ij}$ | $(M_{m \times n}(F), +)$ — абелева группа; разные размеры складывать нельзя |
| **Умножение на скаляр** $\alpha A$ | Любой $\alpha \in F$, любая $A$ | $m \times n$ | $\alpha a_{ij}$ | Умножается *каждый* элемент; $-A = (-1)A$; дистрибутивно с $+$ |
| **Произведение** $AB$ | $A$ — $m \times k$, $B$ — $k \times n$ | $m \times n$ | $\sum_{r=1}^{k} a_{ir} b_{rj}$ | Ассоциативно и дистрибутивно; **но** $AB \neq BA$, есть делители нуля, нет сокращения |
| **Степень** $A^k$ ($k \ge 0$) | Квадратная $A \in M_n(F)$ | $n \times n$ | $A^0 = E_n$; $A^k = A \cdots A$ | $A^p A^q = A^{p+q}$; $(A + B)^2 = A^2 + AB + BA + B^2$ (не $A^2 + 2AB + B^2$) |
| **Транспонирование** $A^T$ | Любая $A$ ($m \times n$) | $n \times m$ | $(A^T)_{ij} = a_{ji}$ | $(A^T)^T = A$; $(A \pm B)^T = A^T \pm B^T$; **$(AB)^T = B^T A^T$** (смена порядка) |