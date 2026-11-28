---
title: LEC-302 Скалярное, векторное и смешанное произведения векторов
date: 2026-11-25
tags:
  - author/the-nataraja
---

# 3.2. Скалярное, векторное и смешанное произведения векторов

## Содержание
- [[#1. Скалярное произведение векторов|1. Скалярное произведение векторов]]
- [[#2. Векторное произведение векторов в пространстве|2. Векторное произведение векторов в пространстве]]
- [[#3. Смешанное произведение векторов в пространстве|3. Смешанное произведение векторов в пространстве]]

---

## 1. Скалярное произведение векторов

В главе 3.1 были введены линейные операции над векторами — сложение и умножение на число, результатом которых снова является вектор. Для вычисления длин, углов, площадей и объёмов одних линейных операций недостаточно: нужны операции, связывающие длины векторов с углами между ними. Первая из них — скалярное произведение — сопоставляет паре векторов число.

### Ортогональная проекция вектора на направление

Чтобы сформулировать свойства скалярного произведения и строго их доказать, удобно сначала выделить ту часть вектора $\vec{a}$, которая направлена вдоль некоторой заданной прямой — с учётом того, совпадает ли она с выбранным направлением прямой или противоположна ему.

Построение выполняется в три шага:
1. Ненулевой вектор $\vec{b} \neq \vec{0}$ задаёт на плоскости или в пространстве прямую и положительное направление на ней. Направленную прямую с выбранным положительным направлением называют **осью $l$**.
2. Произвольный вектор $\vec{a}$ (расположенный в произвольном месте, не обязательно на самой оси) обозначают через его начало и конец: $\vec{a} = \overrightarrow{AB}$.
3. Из начала $A$ и конца $B$ опускают перпендикуляры на ось $l$; точки их пересечения с осью обозначают $A'$ и $B'$ соответственно.

Направленный отрезок $\overrightarrow{A'B'}$ лежит целиком на оси $l$, и его величина со знаком полностью характеризует составляющую вектора $\vec{a}$ вдоль направления $\vec{b}$.

> **Ортогональной проекцией вектора $\vec{a}$ на направление вектора $\vec{b}$ (на ось $l$)** называют число $\text{пр}_{\vec{b}}\,\vec{a}$ (или $\text{пр}_l\,\vec{a}$), равное длине отрезка $A'B'$, взятой со знаком «$+$», если вектор $\overrightarrow{A'B'}$ сонаправлен с $\vec{b}$, и со знаком «$-$», если $\overrightarrow{A'B'}$ направлен противоположно $\vec{b}$ (при $A' = B'$, то есть когда $\vec{a}$ перпендикулярен оси или равен $\vec{0}$, проекция равна $0$).

<svg viewBox="0 0 420 185" width="100%" style="max-width: 460px; height: auto; display: block; margin: 1em auto;" font-family="system-ui, -apple-system, sans-serif">
  <defs>
    <marker id="arrCur1a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor"/>
    </marker>
    <marker id="arrBlue1a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#4f8df5"/>
    </marker>
    <marker id="arrRed1a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#e06c75"/>
    </marker>
  </defs>
  <line x1="25" y1="130" x2="392" y2="130" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrCur1a)"/>
  <text x="400" y="135" font-size="14" font-style="italic" fill="currentColor">l</text>
  <line x1="45" y1="130" x2="118" y2="130" stroke="#4f8df5" stroke-width="2.6" marker-end="url(#arrBlue1a)"/>
  <text x="80" y="120" text-anchor="middle" font-size="14" font-weight="600" fill="#4f8df5">b</text>
  <line x1="175" y1="78" x2="325" y2="36" stroke="#e06c75" stroke-width="2.6" marker-end="url(#arrRed1a)"/>
  <circle cx="175" cy="78" r="2.8" fill="#e06c75"/>
  <text x="163" y="75" font-size="13" font-weight="600" fill="currentColor">A</text>
  <text x="333" y="34" font-size="13" font-weight="600" fill="currentColor">B</text>
  <text x="244" y="47" font-size="14" font-weight="600" fill="#e06c75">a</text>
  <line x1="175" y1="78" x2="175" y2="130" stroke="currentColor" stroke-width="1.3" stroke-dasharray="4,3"/>
  <line x1="325" y1="36" x2="325" y2="130" stroke="currentColor" stroke-width="1.3" stroke-dasharray="4,3"/>
  <polyline points="175,121 184,121 184,130" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <polyline points="316,130 316,121 325,121" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <line x1="175" y1="130" x2="322" y2="130" stroke="#4f8df5" stroke-width="3.2" marker-end="url(#arrBlue1a)"/>
  <circle cx="175" cy="130" r="3" fill="currentColor"/>
  <circle cx="325" cy="130" r="3" fill="currentColor"/>
  <text x="175" y="149" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">A′</text>
  <text x="325" y="149" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">B′</text>
  <text x="250" y="172" text-anchor="middle" font-size="13" fill="currentColor">пр<tspan dy="3" font-size="10">b</tspan><tspan dy="-3"> a = +|A′B′| (A′B′ ↑↑ b)</tspan></text>
</svg>

> [!NOTE] Соответствие с обозначениями из курса физики
> В школьных задачах и в физике проекцию вектора $\vec{a}$ на ось $x$ принято записывать с нижним индексом: $a_x$, а на произвольную ось $l$ — как $a_l$. В аналитической геометрии ось часто задаётся направляющим вектором $\vec{b}$, и чтобы отличать проекцию на произвольное направление от координат вектора, используют обозначение $\text{пр}_{\vec{b}}\,\vec{a}$ (иногда также $a_{\vec{b}}$). При выборе оси вдоль координатного направления $Ox$ обе записи означают одно и то же число: $\text{пр}_{Ox}\,\vec{a} = a_x$.

Поскольку свободные векторы можно параллельно переносить без изменения длины и направления, вектор $\vec{a}$ всегда можно приложить к началу вектора $\vec{b}$ — длина и ориентация отрезка $A'B'$ от этого не изменятся. При ненулевом $\vec{a}$ между векторами образуется угол $\varphi \in [0; \pi]$. В прямоугольном треугольнике с гипотенузой $|\vec{a}|$ и перпендикуляром, опущенным из конца $\vec{a}$ на прямую вектора $\vec{b}$, прилежащий катет равен $|\vec{a}|\,|\cos\varphi|$, а знак $\cos\varphi$ автоматически совпадает со знаком проекции:
$$\text{пр}_{\vec{b}}\,\vec{a} = |\vec{a}| \cos\varphi.$$
Формула охватывает все случаи угла $\varphi$:
- при остром угле $\left(0 \le \varphi < \frac{\pi}{2}\right)$ величина $\cos\varphi > 0$, и вектор $\overrightarrow{A'B'}$ сонаправлен с $\vec{b}$;
- при тупом угле $\left(\frac{\pi}{2} < \varphi \le \pi\right)$ величина $\cos\varphi < 0$, и вектор $\overrightarrow{A'B'}$ направлен противоположно $\vec{b}$;
- при прямом угле $\left(\varphi = \frac{\pi}{2}\right)$ или при $\vec{a} = \vec{0}$ проекция равна $0$.

<svg viewBox="0 0 420 180" width="100%" style="max-width: 460px; height: auto; display: block; margin: 1em auto;" font-family="system-ui, -apple-system, sans-serif">
  <defs>
    <marker id="arrCur1b" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor"/>
    </marker>
    <marker id="arrBlue1b" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#4f8df5"/>
    </marker>
    <marker id="arrRed1b" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#e06c75"/>
    </marker>
  </defs>
  <line x1="15" y1="115" x2="198" y2="115" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrCur1b)"/>
  <line x1="35" y1="115" x2="178" y2="115" stroke="#4f8df5" stroke-width="2.4" marker-end="url(#arrBlue1b)"/>
  <text x="168" y="132" font-size="14" font-weight="600" fill="#4f8df5">b</text>
  <line x1="35" y1="115" x2="125" y2="33" stroke="#e06c75" stroke-width="2.4" marker-end="url(#arrRed1b)"/>
  <text x="66" y="64" font-size="14" font-weight="600" fill="#e06c75">a</text>
  <line x1="125" y1="33" x2="125" y2="115" stroke="currentColor" stroke-width="1.3" stroke-dasharray="4,3"/>
  <polyline points="116,115 116,106 125,106" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <path d="M 65,115 A 30,30 0 0,0 57.2,94.8" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <text x="72" y="102" font-size="13" fill="currentColor">φ</text>
  <path d="M 35,123 L 35,128 L 125,128 L 125,123" fill="none" stroke="#e06c75" stroke-width="1.4"/>
  <text x="105" y="156" text-anchor="middle" font-size="12.5" fill="currentColor">0 ≤ φ &lt; π/2: пр<tspan dy="3" font-size="9.5">b</tspan><tspan dy="-3"> a = |a|cos φ &gt; 0</tspan></text>
  <line x1="220" y1="115" x2="408" y2="115" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrCur1b)"/>
  <line x1="320" y1="115" x2="395" y2="115" stroke="#4f8df5" stroke-width="2.4" marker-end="url(#arrBlue1b)"/>
  <text x="383" y="132" font-size="14" font-weight="600" fill="#4f8df5">b</text>
  <line x1="320" y1="115" x2="256" y2="35" stroke="#e06c75" stroke-width="2.4" marker-end="url(#arrRed1b)"/>
  <text x="276" y="58" font-size="14" font-weight="600" fill="#e06c75">a</text>
  <line x1="256" y1="35" x2="256" y2="115" stroke="currentColor" stroke-width="1.3" stroke-dasharray="4,3"/>
  <polyline points="256,106 265,106 265,115" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <path d="M 346,115 A 26,26 0 0,0 303.8,94.7" fill="none" stroke="currentColor" stroke-width="1.4"/>
  <text x="331" y="90" font-size="13" fill="currentColor">φ</text>
  <path d="M 256,123 L 256,128 L 320,128 L 320,123" fill="none" stroke="#e06c75" stroke-width="1.4"/>
  <text x="315" y="156" text-anchor="middle" font-size="12.5" fill="currentColor">π/2 &lt; φ ≤ π: пр<tspan dy="3" font-size="9.5">b</tspan><tspan dy="-3"> a = |a|cos φ &lt; 0</tspan></text>
</svg>

При фиксированном направлении $\vec{b} \neq \vec{0}$ проекция обладает свойствами **линейности** (согласованности со сложением векторов и умножением на число):
1. **Проекция суммы векторов равна сумме их проекций:**
   $$\text{пр}_{\vec{b}}(\vec{a}_1 + \vec{a}_2) = \text{пр}_{\vec{b}}\,\vec{a}_1 + \text{пр}_{\vec{b}}\,\vec{a}_2.$$
   Если приложить вектор $\vec{a}_2 = \overrightarrow{BC}$ к концу вектора $\vec{a}_1 = \overrightarrow{AB}$, их сумма равна $\overrightarrow{AC}$. Перпендикуляры из точек $A, B, C$ на ось $l$ дают три точки $A', B', C'$ на одной прямой. Вдоль прямой выполняется векторное равенство $\overrightarrow{A'C'} = \overrightarrow{A'B'} + \overrightarrow{B'C'}$, поэтому величины (алгебраические проекции) направленных отрезков всегда складываются с учётом своих знаков, даже если точка $C'$ оказывается между $A'$ и $B'$ или левее $A'$.

<svg viewBox="0 0 420 218" width="100%" style="max-width: 460px; height: auto; display: block; margin: 1em auto;" font-family="system-ui, -apple-system, sans-serif">
  <defs>
    <marker id="arrCur1c" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor"/>
    </marker>
    <marker id="arrBlue1c" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#4f8df5"/>
    </marker>
    <marker id="arrRed1c" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#e06c75"/>
    </marker>
    <marker id="arrGreen1c" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#3aa757"/>
    </marker>
  </defs>
  <line x1="20" y1="138" x2="395" y2="138" stroke="currentColor" stroke-width="1.5" marker-end="url(#arrCur1c)"/>
  <text x="403" y="143" font-size="14" font-style="italic" fill="currentColor">l</text>
  <line x1="32" y1="138" x2="82" y2="138" stroke="currentColor" stroke-width="2.6" marker-end="url(#arrCur1c)"/>
  <text x="56" y="128" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">b</text>
  <line x1="115" y1="92" x2="335" y2="28" stroke="#e06c75" stroke-width="2.4" marker-end="url(#arrRed1c)"/>
  <text x="215" y="50" font-size="13.5" font-weight="600" fill="#e06c75">a<tspan dy="3" font-size="10">1</tspan></text>
  <line x1="335" y1="28" x2="235" y2="66" stroke="#3aa757" stroke-width="2.4" marker-end="url(#arrGreen1c)"/>
  <text x="295" y="62" font-size="13.5" font-weight="600" fill="#3aa757">a<tspan dy="3" font-size="10">2</tspan></text>
  <line x1="115" y1="92" x2="235" y2="66" stroke="#4f8df5" stroke-width="2.4" marker-end="url(#arrBlue1c)"/>
  <text x="165" y="96" font-size="13.5" font-weight="600" fill="#4f8df5">a<tspan dy="3" font-size="10">1</tspan><tspan dy="-3"> + a</tspan><tspan dy="3" font-size="10">2</tspan></text>
  <circle cx="115" cy="92" r="2.8" fill="currentColor"/>
  <text x="103" y="95" font-size="13" font-weight="600" fill="currentColor">A</text>
  <circle cx="335" cy="28" r="2.8" fill="currentColor"/>
  <text x="342" y="28" font-size="13" font-weight="600" fill="currentColor">B</text>
  <circle cx="235" cy="66" r="2.8" fill="currentColor"/>
  <text x="239" y="81" font-size="13" font-weight="600" fill="currentColor">C</text>
  <line x1="115" y1="92" x2="115" y2="138" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4,3"/>
  <line x1="235" y1="66" x2="235" y2="138" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4,3"/>
  <line x1="335" y1="28" x2="335" y2="138" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4,3"/>
  <circle cx="115" cy="138" r="2.8" fill="currentColor"/>
  <circle cx="235" cy="138" r="2.8" fill="currentColor"/>
  <circle cx="335" cy="138" r="2.8" fill="currentColor"/>
  <text x="115" y="154" text-anchor="middle" font-size="12.5" font-weight="600" fill="currentColor">A′</text>
  <text x="235" y="154" text-anchor="middle" font-size="12.5" font-weight="600" fill="currentColor">C′</text>
  <text x="335" y="154" text-anchor="middle" font-size="12.5" font-weight="600" fill="currentColor">B′</text>
  <line x1="115" y1="168" x2="332" y2="168" stroke="#e06c75" stroke-width="2" marker-end="url(#arrRed1c)"/>
  <text x="344" y="172" font-size="12" fill="#e06c75">пр a<tspan dy="2" font-size="9">1</tspan><tspan dy="-2"> &gt; 0</tspan></text>
  <line x1="335" y1="186" x2="238" y2="186" stroke="#3aa757" stroke-width="2" marker-end="url(#arrGreen1c)"/>
  <text x="344" y="190" font-size="12" fill="#3aa757">пр a<tspan dy="2" font-size="9">2</tspan><tspan dy="-2"> &lt; 0</tspan></text>
  <line x1="115" y1="205" x2="232" y2="205" stroke="#4f8df5" stroke-width="2" marker-end="url(#arrBlue1c)"/>
  <text x="244" y="209" font-size="12" fill="#4f8df5">пр(a<tspan dy="2" font-size="9">1</tspan><tspan dy="-2"> + a</tspan><tspan dy="2" font-size="9">2</tspan><tspan dy="-2">) = пр a</tspan><tspan dy="2" font-size="9">1</tspan><tspan dy="-2"> + пр a</tspan><tspan dy="2" font-size="9">2</tspan></text>
</svg>

2. **Числовой множитель выносится за знак проекции:**
   $$\text{пр}_{\vec{b}}(\lambda \vec{a}) = \lambda \,\text{пр}_{\vec{b}}\,\vec{a} \quad (\lambda \in \mathbb{R}).$$
   При умножении вектора $\vec{a}$ на $\lambda > 0$ длина проекции увеличивается в $\lambda$ раз с сохранением знака. При $\lambda < 0$ направление вектора меняется на противоположное, поэтому проекция умножается на $|\lambda|$ и меняет знак на обратный, что снова совпадает с умножением на $\lambda$. При $\lambda = 0$ обе части равны нулю.

### Определение и свойства скалярного произведения

Угол $\varphi$ между двумя ненулевыми векторами $\vec{a}$ и $\vec{b}$ определяется как наименьший из углов между их направлениями при совмещении начал, так что $0 \le \varphi \le \pi$. Если хотя бы один из векторов нулевой, направление у него не задано и угол не определён. Чтобы операция была определена для любых пар векторов, нулевой случай оговаривают отдельно.

> **Скалярным произведением** векторов $\vec{a}$ и $\vec{b}$ (обозначается $\vec{a} \cdot \vec{b}$, а также $(\vec{a}, \vec{b})$ или $\vec{a}\vec{b}$) называют число, равное произведению длин этих векторов на косинус угла $\varphi$ между ними, если оба вектора ненулевые, и равное нулю, если хотя бы один из векторов нулевой:
> $$\vec{a} \cdot \vec{b} = \begin{cases} |\vec{a}|\,|\vec{b}|\cos\varphi, & \text{если } \vec{a} \neq \vec{0} \text{ и } \vec{b} \neq \vec{0}, \\ 0, & \text{если } \vec{a} = \vec{0} \text{ или } \vec{b} = \vec{0}. \end{cases}$$

Определение одинаково формулируется на плоскости и в трёхмерном пространстве, так как любые два вектора после совмещения начал лежат в одной плоскости. Через ортогональную проекцию при ненулевых векторах эта величина выражается симметрично:
$$\vec{a} \cdot \vec{b} = |\vec{b}|\,\text{пр}_{\vec{b}}\,\vec{a} = |\vec{a}|\,\text{пр}_{\vec{a}}\,\vec{b}.$$
Иными словами, скалярное произведение равно длине одного вектора, умноженной на проекцию второго на него — оно измеряет согласованность направлений двух векторов с учётом их величин. Отсюда вытекает и физический смысл: работа постоянной силы $\vec{F}$ на прямолинейном перемещении $\vec{s}$ определяется именно «попутной» составляющей силы вдоль пути: $A = |\vec{F}|\,|\vec{s}|\cos\varphi = \vec{F} \cdot \vec{s}$.

Алгебраические законы скалярного произведения во многом повторяют правила умножения чисел.

> [!IMPORTANT] Основные свойства скалярного произведения
> Для любых векторов $\vec{a}, \vec{b}, \vec{c}$ (на плоскости или в пространстве) и любого вещественного числа $\lambda \in \mathbb{R}$ выполняются равенства:
> 1. **Коммутативность (переместительность):** $\vec{a} \cdot \vec{b} = \vec{b} \cdot \vec{a}$.
> 2. **Ассоциативность (сочетательность) относительно числового множителя:** $(\lambda \vec{a}) \cdot \vec{b} = \vec{a} \cdot (\lambda \vec{b}) = \lambda (\vec{a} \cdot \vec{b})$.
> 3. **Дистрибутивность (распределительность) относительно сложения:** $(\vec{a} + \vec{b}) \cdot \vec{c} = \vec{a} \cdot \vec{c} + \vec{b} \cdot \vec{c}$.
> 4. **Положительная определённость (неотрицательность и равенство нулю лишь на нулевом векторе):** $\vec{a} \cdot \vec{a} = |\vec{a}|^2 \ge 0$, причём $\vec{a} \cdot \vec{a} = 0 \iff \vec{a} = \vec{0}$.

Произведение $\vec{a} \cdot \vec{a}$ называют **скалярным квадратом** и часто обозначают $\vec{a}^2$. При $\vec{a} \neq \vec{0}$ угол вектора с самим собой равен $\varphi = 0$, $\cos 0 = 1$, откуда $\vec{a}^2 = |\vec{a}|\,|\vec{a}| \cdot 1 = |\vec{a}|^2$; при $\vec{a} = \vec{0}$ обе части равны нулю. Это позволяет выражать длину вектора непосредственно через скалярное произведение:
$$|\vec{a}| = \sqrt{\vec{a} \cdot \vec{a}}.$$

Коммутативность очевидна из определения: числовые множители $|\vec{a}|$ и $|\vec{b}|$ перестановочны, а угол между $\vec{a}$ и $\vec{b}$ совпадает с углом между $\vec{b}$ и $\vec{a}$. Ассоциативность с числом и дистрибутивность опираются на уже доказанную линейность ортогональной проекции.

> [!abstract]- Доказательство свойств ассоциативности и дистрибутивности
> Идея доказательства состоит в том, чтобы при ненулевом втором сомножителе заменить скалярное произведение на выражение через ортогональную проекцию, которое линейно по первому аргументу.
>
> 1. **Вырожденные случаи.** Если $\vec{c} = \vec{0}$, то в равенстве $(\vec{a} + \vec{b}) \cdot \vec{c} = \vec{a} \cdot \vec{c} + \vec{b} \cdot \vec{c}$ все три произведения равны $0$. Если $\vec{b} = \vec{0}$ или $\lambda = 0$, то в равенстве $(\lambda \vec{a}) \cdot \vec{b} = \lambda (\vec{a} \cdot \vec{b})$ обе части также равны $0$.
> 2. **Ассоциативность относительно числа** при $\vec{b} \neq \vec{0}$ и $\lambda \neq 0$ (формула $\vec{x}\cdot\vec{b} = |\vec{b}|\,\text{пр}_{\vec{b}}\,\vec{x}$ верна и при $\vec{x} = \vec{0}$, так как $\text{пр}_{\vec{b}}\,\vec{0} = 0$):
>    $$(\lambda \vec{a}) \cdot \vec{b} = |\vec{b}|\,\text{пр}_{\vec{b}}(\lambda \vec{a}) = |\vec{b}| \cdot \lambda \,\text{пр}_{\vec{b}}\,\vec{a} = \lambda\left(|\vec{b}|\,\text{пр}_{\vec{b}}\,\vec{a}\right) = \lambda(\vec{a} \cdot \vec{b}).$$
>    В силу коммутативности $\vec{a} \cdot (\lambda \vec{b}) = (\lambda \vec{b}) \cdot \vec{a} = \lambda(\vec{b} \cdot \vec{a}) = \lambda(\vec{a} \cdot \vec{b})$.
> 3. **Дистрибутивность** при $\vec{c} \neq \vec{0}$:
>    $$(\vec{a} + \vec{b}) \cdot \vec{c} = |\vec{c}|\,\text{пр}_{\vec{c}}(\vec{a} + \vec{b}) = |\vec{c}|\left(\text{пр}_{\vec{c}}\,\vec{a} + \text{пр}_{\vec{c}}\,\vec{b}\right) = |\vec{c}|\,\text{пр}_{\vec{c}}\,\vec{a} + |\vec{c}|\,\text{пр}_{\vec{c}}\,\vec{b} = \vec{a} \cdot \vec{c} + \vec{b} \cdot \vec{c}.$$
>    Равенство $\vec{c} \cdot (\vec{a} + \vec{b}) = \vec{c} \cdot \vec{a} + \vec{c} \cdot \vec{b}$ сразу следует из коммутативности. $\blacksquare$

### Критерий ортогональности

Два ненулевых вектора называют **перпендикулярными (ортогональными)**, если угол между ними равен $\frac{\pi}{2}$. Нулевой вектор по определению считают ортогональным любому вектору.

> [!IMPORTANT] Критерий ортогональности векторов
> Два вектора $\vec{a}$ и $\vec{b}$ ортогональны ($\vec{a} \perp \vec{b}$) тогда и только тогда, когда их скалярное произведение равно нулю:
> $$\vec{a} \perp \vec{b} \iff \vec{a} \cdot \vec{b} = 0.$$

Если хотя бы один из векторов нулевой, он ортогонален другому по соглашению, и $\vec{a} \cdot \vec{b} = 0$ по определению. Если оба вектора ненулевые ($|\vec{a}| > 0$ и $|\vec{b}| > 0$), произведение $|\vec{a}|\,|\vec{b}|\cos\varphi$ равно нулю тогда и только тогда, когда $\cos\varphi = 0$, что на отрезке $[0; \pi]$ равносильно $\varphi = \frac{\pi}{2}$.

Знак скалярного произведения ненулевых векторов также сразу указывает на тип угла между ними:
- $\vec{a} \cdot \vec{b} > 0 \iff \cos\varphi > 0 \iff 0 \le \varphi < \frac{\pi}{2}$ (угол острый или нулевой);
- $\vec{a} \cdot \vec{b} < 0 \iff \cos\varphi < 0 \iff \frac{\pi}{2} < \varphi \le \pi$ (угол тупой или развёрнутый).

> [!NOTE] Важное отличие от умножения чисел: запрет на «сокращение»
> Для чисел из $xy = 0$ следует, что $x = 0$ или $y = 0$. Для скалярного произведения это **неверно**: произведение двух ненулевых векторов обращается в нуль всякий раз, когда они перпендикулярны.
>
> По той же причине в равенстве $\vec{a} \cdot \vec{b} = \vec{a} \cdot \vec{c}$ (даже при $\vec{a} \neq \vec{0}$) нельзя «сократить» на $\vec{a}$ и заключить, что $\vec{b} = \vec{c}$. Перенос в одну часть даёт лишь $\vec{a} \cdot (\vec{b} - \vec{c}) = 0$: разность $\vec{b} - \vec{c}$ ортогональна вектору $\vec{a}$. Геометрически это означает, что у векторов $\vec{b}$ и $\vec{c}$ совпадает проекция на $\vec{a}$ — их концы лежат на одном перпендикуляре к прямой вектора $\vec{a}$. Например, при $\vec{a} = (1; 0)$, $\vec{b} = (2; 5)$ и $\vec{c} = (2; -3)$ выполняется $\vec{a}\cdot\vec{b} = \vec{a}\cdot\vec{c} = 2$, хотя $\vec{b} \neq \vec{c}$.

<svg viewBox="0 0 360 165" width="100%" style="max-width: 400px; height: auto; display: block; margin: 1em auto;" font-family="system-ui, -apple-system, sans-serif">
  <defs>
    <marker id="arrCur1d" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor"/>
    </marker>
    <marker id="arrBlue1d" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#4f8df5"/>
    </marker>
    <marker id="arrRed1d" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#e06c75"/>
    </marker>
    <marker id="arrGreen1d" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#3aa757"/>
    </marker>
  </defs>
  <line x1="215" y1="16" x2="215" y2="132" stroke="currentColor" stroke-width="1.3" stroke-dasharray="4,3"/>
  <polyline points="206,120 206,111 215,111" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <line x1="45" y1="120" x2="290" y2="120" stroke="#4f8df5" stroke-width="2.5" marker-end="url(#arrBlue1d)"/>
  <text x="275" y="137" font-size="14" font-weight="600" fill="#4f8df5">a</text>
  <line x1="45" y1="120" x2="213" y2="34" stroke="#e06c75" stroke-width="2.4" marker-end="url(#arrRed1d)"/>
  <text x="118" y="68" font-size="14" font-weight="600" fill="#e06c75">b</text>
  <line x1="45" y1="120" x2="213" y2="80" stroke="#3aa757" stroke-width="2.4" marker-end="url(#arrGreen1d)"/>
  <text x="135" y="109" font-size="14" font-weight="600" fill="#3aa757">c</text>
  <line x1="215" y1="80" x2="215" y2="36" stroke="currentColor" stroke-width="2.2" marker-end="url(#arrCur1d)"/>
  <text x="225" y="61" font-size="13.5" font-weight="600" fill="currentColor">b − c ⊥ a</text>
  <path d="M 45,127 L 45,132 L 215,132 L 215,127" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <text x="130" y="151" text-anchor="middle" font-size="12.5" fill="currentColor">пр<tspan dy="3" font-size="9.5">a</tspan><tspan dy="-3"> b = пр</tspan><tspan dy="3" font-size="9.5">a</tspan><tspan dy="-3"> c ⇒ a · b = a · c</tspan></text>
</svg>

### Скалярное произведение в координатах, угол между векторами и направляющие косинусы

Вычисление длин и углов непосредственно по определению неудобно, когда векторы заданы координатами. Свойства линейности позволяют свести скалярное произведение в прямоугольной декартовой системе координат к простому действию над числами.

В прямоугольной декартовой системе координат с базисными ортами $\vec{i}, \vec{j}, \vec{k}$ (глава 3.1) все три орта имеют единичную длину и попарно перпендикулярны, поэтому их скалярные произведения образуют простую таблицу:
$$\vec{i} \cdot \vec{i} = \vec{j} \cdot \vec{j} = \vec{k} \cdot \vec{k} = 1, \qquad \vec{i} \cdot \vec{j} = \vec{j} \cdot \vec{k} = \vec{i} \cdot \vec{k} = 0.$$

Для двух произвольных векторов $\vec{a} = (a_x; a_y; a_z)$ и $\vec{b} = (b_x; b_y; b_z)$, записанных через разложение по ортам $\vec{a} = a_x \vec{i} + a_y \vec{j} + a_z \vec{k}$ и $\vec{b} = b_x \vec{i} + b_y \vec{j} + b_z \vec{k}$, раскрытие скобок по дистрибутивности даёт девять попарных произведений ортов. Шесть из них содержат разные взаимно перпендикулярные орты и обнуляются, а в оставшихся трёх произведения одинаковых ортов равны единице:
$$\begin{aligned}
\vec{a} \cdot \vec{b} &= (a_x \vec{i} + a_y \vec{j} + a_z \vec{k}) \cdot (b_x \vec{i} + b_y \vec{j} + b_z \vec{k}) \\
&= a_x b_x (\vec{i} \cdot \vec{i}) + a_x b_y (\vec{i} \cdot \vec{j}) + a_x b_z (\vec{i} \cdot \vec{k}) \\
&\quad + a_y b_x (\vec{j} \cdot \vec{i}) + a_y b_y (\vec{j} \cdot \vec{j}) + a_y b_z (\vec{j} \cdot \vec{k}) \\
&\quad + a_z b_x (\vec{k} \cdot \vec{i}) + a_z b_y (\vec{k} \cdot \vec{j}) + a_z b_z (\vec{k} \cdot \vec{k}) \\
&= a_x b_x + a_y b_y + a_z b_z.
\end{aligned}$$
Так получается **координатная формула скалярного произведения**:
$$\vec{a} \cdot \vec{b} = a_x b_x + a_y b_y + a_z b_z.$$
На плоскости с ортами $\vec{i}, \vec{j}$ третья координата отсутствует:
$$\vec{a} \cdot \vec{b} = a_x b_x + a_y b_y.$$
Таким образом, в прямоугольной декартовой системе координат скалярное произведение векторов равно сумме произведений их одноимённых координат. В частности, при $\vec{b} = \vec{a}$ формула $|\vec{a}| = \sqrt{\vec{a}\cdot\vec{a}}$ воспроизводит формулу длины вектора из главы 3.1: $|\vec{a}| = \sqrt{a_x^2 + a_y^2 + a_z^2}$.

Подстановка в эту формулу вместо $\vec{b}$ базисных ортов $\vec{i} = (1;0;0)$, $\vec{j} = (0;1;0)$, $\vec{k} = (0;0;1)$ показывает, что координаты вектора совпадают с его проекциями на координатные оси:
$$a_x = \vec{a} \cdot \vec{i} = \text{пр}_{Ox}\,\vec{a}, \qquad a_y = \vec{a} \cdot \vec{j} = \text{пр}_{Oy}\,\vec{a}, \qquad a_z = \vec{a} \cdot \vec{k} = \text{пр}_{Oz}\,\vec{a}.$$

> [!NOTE] Важное условие применимости
> Формула $\vec{a} \cdot \vec{b} = a_x b_x + a_y b_y + a_z b_z$ справедлива именно в **прямоугольной** (ортонормированной) системе координат, где базисные векторы единичны и взаимно перпендикулярны. В косоугольной системе координат слагаемые с $\vec{i}\cdot\vec{j}$ и другими смешанными произведениями не равны нулю, и формула усложняется.

Из координатной записи скалярного произведения следуют основные расчётные формулы:

1. **Косинус угла между ненулевыми векторами.** Из определения $\vec{a} \cdot \vec{b} = |\vec{a}|\,|\vec{b}|\cos\varphi$ при $\vec{a} \neq \vec{0}$ и $\vec{b} \neq \vec{0}$:
   $$\cos\varphi = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}|\,|\vec{b}|} = \frac{a_x b_x + a_y b_y + a_z b_z}{\sqrt{a_x^2 + a_y^2 + a_z^2}\,\sqrt{b_x^2 + b_y^2 + b_z^2}}$$
   (на плоскости слагаемые $a_z$ и $b_z$ опускаются). Поскольку $\varphi \in [0; \pi]$, косинус однозначно задаёт сам угол: $\varphi = \arccos\left(\frac{\vec{a} \cdot \vec{b}}{|\vec{a}|\,|\vec{b}|}\right)$.
2. **Условие ортогональности в координатах:**
   $$\vec{a} \perp \vec{b} \iff a_x b_x + a_y b_y + a_z b_z = 0.$$
3. **Ортогональная проекция на ненулевой вектор $\vec{b}$:**
   $$\text{пр}_{\vec{b}}\,\vec{a} = \frac{\vec{a} \cdot \vec{b}}{|\vec{b}|} = \frac{a_x b_x + a_y b_y + a_z b_z}{\sqrt{b_x^2 + b_y^2 + b_z^2}}.$$
4. **Направляющие косинусы вектора.** Обозначим через $\alpha, \beta, \gamma \in [0; \pi]$ углы, которые ненулевой вектор $\vec{a} = (a_x; a_y; a_z)$ образует с положительными направлениями осей $Ox, Oy, Oz$ (с ортами $\vec{i}, \vec{j}, \vec{k}$). Поскольку $a_x = \text{пр}_{Ox}\,\vec{a} = |\vec{a}|\cos\alpha$ (и аналогично по остальным осям), косинусы этих углов — **направляющие косинусы** вектора $\vec{a}$ — равны:
   $$\cos\alpha = \frac{a_x}{|\vec{a}|}, \qquad \cos\beta = \frac{a_y}{|\vec{a}|}, \qquad \cos\gamma = \frac{a_z}{|\vec{a}|}.$$
   Возведение в квадрат и сложение дают **основное тождество направляющих косинусов**:
   $$\cos^2\alpha + \cos^2\beta + \cos^2\gamma = \frac{a_x^2 + a_y^2 + a_z^2}{|\vec{a}|^2} = 1.$$
   Отсюда единичный вектор (орт) направления $\vec{a}^0 = \frac{\vec{a}}{|\vec{a}|}$ имеет координатами именно направляющие косинусы: $\vec{a}^0 = (\cos\alpha; \cos\beta; \cos\gamma)$.

<svg viewBox="0 0 360 250" width="100%" style="max-width: 400px; height: auto; display: block; margin: 1em auto;" font-family="system-ui, -apple-system, sans-serif">
  <defs>
    <marker id="arrCur1e" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor"/>
    </marker>
    <marker id="arrRed1e" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#e06c75"/>
    </marker>
    <marker id="arrBlue1e" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#4f8df5"/>
    </marker>
  </defs>
  <line x1="85" y1="175" x2="175" y2="244" stroke="currentColor" stroke-width="1.3" marker-end="url(#arrCur1e)"/>
  <text x="181" y="246" font-size="13.5" font-style="italic" fill="currentColor">x</text>
  <line x1="85" y1="175" x2="295" y2="148" stroke="currentColor" stroke-width="1.3" marker-end="url(#arrCur1e)"/>
  <text x="302" y="150" font-size="13.5" font-style="italic" fill="currentColor">y</text>
  <line x1="85" y1="175" x2="85" y2="16" stroke="currentColor" stroke-width="1.3" marker-end="url(#arrCur1e)"/>
  <text x="72" y="24" font-size="13.5" font-style="italic" fill="currentColor">z</text>
  <polyline points="150,230 245,218 180,163" fill="none" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3" opacity="0.55"/>
  <polyline points="150,230 150,95 85,40" fill="none" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3" opacity="0.55"/>
  <polyline points="180,163 180,28 85,40" fill="none" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3" opacity="0.55"/>
  <line x1="150" y1="95" x2="245" y2="83" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3" opacity="0.55"/>
  <line x1="180" y1="28" x2="245" y2="83" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3" opacity="0.55"/>
  <line x1="245" y1="218" x2="245" y2="83" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3" opacity="0.55"/>
  <line x1="85" y1="175" x2="112" y2="198" stroke="#4f8df5" stroke-width="2" marker-end="url(#arrBlue1e)"/>
  <text x="90" y="198" font-size="12" font-weight="600" fill="#4f8df5">i</text>
  <line x1="85" y1="175" x2="122" y2="170" stroke="#4f8df5" stroke-width="2" marker-end="url(#arrBlue1e)"/>
  <text x="116" y="185" font-size="12" font-weight="600" fill="#4f8df5">j</text>
  <line x1="85" y1="175" x2="85" y2="138" stroke="#4f8df5" stroke-width="2" marker-end="url(#arrBlue1e)"/>
  <text x="72" y="146" font-size="12" font-weight="600" fill="#4f8df5">k</text>
  <line x1="85" y1="175" x2="243" y2="84" stroke="#e06c75" stroke-width="2.6" marker-end="url(#arrRed1e)"/>
  <text x="206" y="95" font-size="14" font-weight="600" fill="#e06c75">a</text>
  <circle cx="150" cy="230" r="2.6" fill="currentColor"/>
  <text x="135" y="238" font-size="12.5" fill="currentColor">a<tspan dy="3" font-size="9.5">x</tspan></text>
  <circle cx="180" cy="163" r="2.6" fill="currentColor"/>
  <text x="184" y="176" font-size="12.5" fill="currentColor">a<tspan dy="3" font-size="9.5">y</tspan></text>
  <circle cx="85" cy="40" r="2.6" fill="currentColor"/>
  <text x="65" y="45" font-size="12.5" fill="currentColor">a<tspan dy="3" font-size="9.5">z</tspan></text>
  <path d="M 85,145 A 30,30 0 0,1 111.0,160.0" fill="none" stroke="currentColor" stroke-width="1.3"/>
  <text x="98" y="140" font-size="12.5" fill="currentColor">γ</text>
  <path d="M 116.2,157.0 A 36,36 0 0,1 112.5,198.3" fill="none" stroke="#e06c75" stroke-width="1.3"/>
  <text x="126" y="189" font-size="12.5" fill="#e06c75">α</text>
  <path d="M 130.1,149.1 A 52,52 0 0,1 136.6,168.5" fill="none" stroke="#3aa757" stroke-width="1.3"/>
  <text x="142" y="157" font-size="12.5" fill="#3aa757">β</text>
  <text x="72" y="178" font-size="12.5" fill="currentColor">O</text>
</svg>

**Пример 1.** Для векторов $\vec{a} = (2; -1; 2)$ и $\vec{b} = (3; 4; 0)$:
- скалярное произведение: $\vec{a} \cdot \vec{b} = 2 \cdot 3 + (-1) \cdot 4 + 2 \cdot 0 = 6 - 4 + 0 = 2$;
- длины векторов: $|\vec{a}| = \sqrt{2^2 + (-1)^2 + 2^2} = \sqrt{9} = 3$, $|\vec{b}| = \sqrt{3^2 + 4^2 + 0^2} = \sqrt{25} = 5$;
- косинус угла между ними: $\cos\varphi = \frac{2}{3 \cdot 5} = \frac{2}{15}$, то есть $\varphi = \arccos\frac{2}{15}$ (угол острый, так как $\vec{a} \cdot \vec{b} > 0$);
- проекция $\vec{a}$ на направление $\vec{b}$: $\text{пр}_{\vec{b}}\,\vec{a} = \frac{2}{5}$;
- направляющие косинусы вектора $\vec{a}$: $\cos\alpha = \frac{2}{3}$, $\cos\beta = -\frac{1}{3}$, $\cos\gamma = \frac{2}{3}$ (проверка: $\left(\frac{2}{3}\right)^2 + \left(-\frac{1}{3}\right)^2 + \left(\frac{2}{3}\right)^2 = \frac{4 + 1 + 4}{9} = 1$).

**Пример 2.** Свойства скалярного произведения позволяют вычислять длины линейных комбинаций векторов без перехода к координатам. Пусть $|\vec{u}| = 2$, $|\vec{v}| = 3$, а угол между $\vec{u}$ и $\vec{v}$ равен $\frac{\pi}{3}$. Тогда $\vec{u} \cdot \vec{v} = 2 \cdot 3 \cdot \cos\frac{\pi}{3} = 3$. Чтобы найти длину вектора $\vec{w} = 2\vec{u} - \vec{v}$, вычисляется его скалярный квадрат:
$$|\vec{w}|^2 = (2\vec{u} - \vec{v}) \cdot (2\vec{u} - \vec{v}) = 4(\vec{u} \cdot \vec{u}) - 4(\vec{u} \cdot \vec{v}) + (\vec{v} \cdot \vec{v}) = 4|\vec{u}|^2 - 4(\vec{u} \cdot \vec{v}) + |\vec{v}|^2 = 4 \cdot 4 - 4 \cdot 3 + 9 = 13,$$
откуда $|2\vec{u} - \vec{v}| = \sqrt{13}$.

### Обобщение на $n$-мерное пространство

В $n$-мерном координатном пространстве $\mathbb{R}^n$ (векторы которого задаются упорядоченными наборами из $n$ вещественных чисел) при $n \ge 4$ отсутствует наглядная геометрия, позволяющая сначала измерить угол и лишь затем вывести координатную формулу. Поэтому порядок определений меняют: за основу принимают координатные выражения, совпадающие при $n = 2$ и $n = 3$ с уже полученными.

> **Скалярным произведением и (евклидовой) длиной в пространстве $\mathbb{R}^n$** для векторов $\vec{a} = (a_1; a_2; \dots; a_n)$ и $\vec{b} = (b_1; b_2; \dots; b_n)$ называют числа
> $$\vec{a} \cdot \vec{b} = \sum_{k=1}^{n} a_k b_k = a_1 b_1 + a_2 b_2 + \dots + a_n b_n, \qquad |\vec{a}| = \sqrt{\vec{a}\cdot\vec{a}} = \sqrt{\sum_{k=1}^{n} a_k^2}.$$

Из свойств сложения и умножения вещественных чисел непосредственно следует, что в $\mathbb{R}^n$ выполняются все четыре алгебраических свойства скалярного произведения:
1. $\vec{a} \cdot \vec{b} = \vec{b} \cdot \vec{a}$;
2. $(\lambda \vec{a}) \cdot \vec{b} = \lambda (\vec{a} \cdot \vec{b})$ для любого $\lambda \in \mathbb{R}$;
3. $(\vec{a} + \vec{b}) \cdot \vec{c} = \vec{a} \cdot \vec{c} + \vec{b} \cdot \vec{c}$;
4. $\vec{a} \cdot \vec{a} = a_1^2 + a_2^2 + \dots + a_n^2 = |\vec{a}|^2 \ge 0$, причём $\vec{a} \cdot \vec{a} = 0 \iff a_1 = a_2 = \dots = a_n = 0 \iff \vec{a} = \vec{0}$.

Чтобы задать угол $\varphi$ между ненулевыми векторами $\vec{a}, \vec{b} \in \mathbb{R}^n$ равенством $\cos\varphi = \frac{\vec{a} \cdot \vec{b}}{|\vec{a}|\,|\vec{b}|}$, необходимо убедиться, что для любых наборов чисел это отношение не выходит за пределы отрезка $[-1; 1]$ (иначе обратная функция $\arccos$ не была бы определена). Эту гарантию даёт одно из важнейших неравенств алгебры и анализа.

> [!IMPORTANT] Теорема (неравенство Коши — Буняковского)
> Для любых двух векторов $\vec{a}, \vec{b} \in \mathbb{R}^n$ справедливо неравенство
> $$|\vec{a} \cdot \vec{b}| \le |\vec{a}|\,|\vec{b}|,$$
> или в координатах:
> $$\left(\sum_{k=1}^{n} a_k b_k\right)^2 \le \left(\sum_{k=1}^{n} a_k^2\right)\left(\sum_{k=1}^{n} b_k^2\right).$$
> Равенство достигается тогда и только тогда, когда один из векторов равен нулю или существует число $t_0 \in \mathbb{R}$ такое, что $\vec{a} = t_0\vec{b}$ (векторы пропорциональны).

> [!abstract]- Доказательство неравенства Коши — Буняковского
> Идея доказательства состоит в том, чтобы рассмотреть скалярный квадрат линейной комбинации $\vec{a} + t\vec{b}$ как квадратный трёхчлен от числа $t$ и воспользоваться условием его неотрицательности (неположительным дискриминантом).
>
> 1. **Вырожденный случай.** Если $\vec{b} = \vec{0}$, обе части неравенства равны $0$, и равенство выполняется тривиально.
> 2. **Основной случай ($\vec{b} \neq \vec{0}$).** Тогда $|\vec{b}|^2 = \vec{b} \cdot \vec{b} > 0$. Для произвольного $t \in \mathbb{R}$ по четвёртому свойству скалярного произведения
>    $$(\vec{a} + t\vec{b}) \cdot (\vec{a} + t\vec{b}) \ge 0.$$
>    Раскрытие скобок по линейности и коммутативности превращает левую часть в квадратный трёхчлен $A t^2 + B t + C$ относительно $t$:
>    $$(\vec{b} \cdot \vec{b}) t^2 + 2(\vec{a} \cdot \vec{b}) t + (\vec{a} \cdot \vec{a}) \ge 0.$$
>    Поскольку старший коэффициент $A = |\vec{b}|^2 > 0$, парабола направлена ветвями вверх и располагается не ниже оси абсцисс при всех $t \in \mathbb{R}$ тогда и только тогда, когда её дискриминант неположителен ($D \le 0$):
>    $$\frac{D}{4} = (\vec{a} \cdot \vec{b})^2 - (\vec{b} \cdot \vec{b})(\vec{a} \cdot \vec{a}) \le 0 \implies (\vec{a} \cdot \vec{b})^2 \le |\vec{a}|^2 |\vec{b}|^2.$$
>    Извлечение квадратного корня из обеих частей даёт $|\vec{a} \cdot \vec{b}| \le |\vec{a}|\,|\vec{b}|$.
> 3. **Условие равенства.** Равенство равносильно $D = 0$, то есть существованию вещественного корня $t_1 \in \mathbb{R}$, при котором $(\vec{a} + t_1 \vec{b})^2 = 0$. По четвёртому свойству это означает $\vec{a} + t_1 \vec{b} = \vec{0}$, откуда $\vec{a} = t_0 \vec{b}$ при $t_0 = -t_1$. Обратно, при $\vec{a} = t_0 \vec{b}$ обе части равны $|t_0|\,|\vec{b}|^2$. $\blacksquare$

Из неравенства Коши — Буняковского для любых ненулевых $\vec{a}, \vec{b} \in \mathbb{R}^n$ следует $-1 \le \frac{\vec{a} \cdot \vec{b}}{|\vec{a}|\,|\vec{b}|} \le 1$. Поэтому **углом $\varphi \in [0; \pi]$ между ненулевыми векторами $\vec{a}, \vec{b} \in \mathbb{R}^n$** корректно называют число
$$\varphi = \arccos\frac{\vec{a} \cdot \vec{b}}{|\vec{a}|\,|\vec{b}|},$$
а два вектора в $\mathbb{R}^n$ называют **ортогональными** ($\vec{a} \perp \vec{b}$), если $\vec{a} \cdot \vec{b} = 0$. Кроме того, неравенство Коши — Буняковского сразу доказывает **неравенство треугольника** в $\mathbb{R}^n$:
$$|\vec{a} + \vec{b}|^2 = (\vec{a} + \vec{b}) \cdot (\vec{a} + \vec{b}) = |\vec{a}|^2 + 2(\vec{a} \cdot \vec{b}) + |\vec{b}|^2 \le |\vec{a}|^2 + 2|\vec{a}|\,|\vec{b}| + |\vec{b}|^2 = \left(|\vec{a}| + |\vec{b}|\right)^2,$$
откуда $|\vec{a} + \vec{b}| \le |\vec{a}| + |\vec{b}|$.

---

## 2. Векторное произведение векторов в пространстве

Скалярное произведение сопоставляет паре векторов число, однако в трёхмерном пространстве часто требуется по двум заданным векторам построить третий вектор, перпендикулярный им обоим (например, нормаль к поверхности или вектор момента силы). Эту задачу решает векторное произведение. В отличие от плоскости, в пространстве к плоскости, заданной двумя неколлинеарными векторами, можно провести перпендикуляры в две противоположные стороны, поэтому перед введением самой операции необходимо зафиксировать правило выбора направления.

### Ориентация тройки векторов

Рассмотрим три вектора $\vec{a}, \vec{b}, \vec{c}$ в пространстве, не параллельных одной плоскости — такие векторы называют **некомпланарными**. Приведём их к общему началу $O$ и расположим в определённом порядке $(\vec{a}, \vec{b}, \vec{c})$ — такую запись называют упорядоченной тройкой векторов. Первые два вектора $\vec{a}$ и $\vec{b}$ задают плоскость, а третий вектор $\vec{c}$ выходит в одну из двух сторон от неё.

> **Правой (левой) тройкой векторов** называют упорядоченную тройку некомпланарных векторов $(\vec{a}, \vec{b}, \vec{c})$, для которой при взгляде с конца третьего вектора $\vec{c}$ (вдоль него на плоскость векторов $\vec{a}$ и $\vec{b}$) кратчайший поворот от первого вектора $\vec{a}$ ко второму вектору $\vec{b}$ виден происходящим **против часовой стрелки** (для левой тройки — **по часовой стрелке**).

<svg viewBox="0 0 420 198" width="100%" style="max-width: 460px; height: auto; display: block; margin: 1em auto;" font-family="system-ui, -apple-system, sans-serif">
  <defs>
    <marker id="arrCur2a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor"/>
    </marker>
    <marker id="arrBlue2a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#4f8df5"/>
    </marker>
    <marker id="arrRed2a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#e06c75"/>
    </marker>
  </defs>
  <polygon points="35,146 155,160 195,112 75,98" fill="#4f8df5" fill-opacity="0.09" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3" opacity="0.7"/>
  <line x1="105" y1="132" x2="175" y2="148" stroke="#4f8df5" stroke-width="2.4" marker-end="url(#arrBlue2a)"/>
  <text x="181" y="152" font-size="14" font-weight="600" fill="#4f8df5">a</text>
  <line x1="105" y1="132" x2="160" y2="102" stroke="#4f8df5" stroke-width="2.4" marker-end="url(#arrBlue2a)"/>
  <text x="165" y="102" font-size="14" font-weight="600" fill="#4f8df5">b</text>
  <line x1="105" y1="132" x2="105" y2="38" stroke="#e06c75" stroke-width="2.5" marker-end="url(#arrRed2a)"/>
  <text x="90" y="48" font-size="14" font-weight="600" fill="#e06c75">c</text>
  <path d="M 140.1,140.0 A 36,36 0 0,0 136.6,114.8" fill="none" stroke="currentColor" stroke-width="1.6" marker-end="url(#arrCur2a)"/>
  <path d="M 94,18 Q 105,11 116,18 Q 105,25 94,18 z" fill="none" stroke="currentColor" stroke-width="1.3"/>
  <circle cx="105" cy="18" r="2.2" fill="currentColor"/>
  <text x="122" y="21" font-size="11" fill="currentColor" opacity="0.85">взгляд</text>
  <text x="105" y="177" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">Правая тройка (a, b, c)</text>
  <text x="105" y="193" text-anchor="middle" font-size="11.5" fill="currentColor" opacity="0.85">от a к b — против часовой</text>
  <polygon points="245,146 365,160 405,112 285,98" fill="#4f8df5" fill-opacity="0.09" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3" opacity="0.7"/>
  <line x1="315" y1="132" x2="370" y2="102" stroke="#4f8df5" stroke-width="2.4" marker-end="url(#arrBlue2a)"/>
  <text x="375" y="102" font-size="14" font-weight="600" fill="#4f8df5">a</text>
  <line x1="315" y1="132" x2="385" y2="148" stroke="#4f8df5" stroke-width="2.4" marker-end="url(#arrBlue2a)"/>
  <text x="391" y="152" font-size="14" font-weight="600" fill="#4f8df5">b</text>
  <line x1="315" y1="132" x2="315" y2="38" stroke="#e06c75" stroke-width="2.5" marker-end="url(#arrRed2a)"/>
  <text x="300" y="48" font-size="14" font-weight="600" fill="#e06c75">c</text>
  <path d="M 346.6,114.8 A 36,36 0 0,1 350.1,140.0" fill="none" stroke="currentColor" stroke-width="1.6" marker-end="url(#arrCur2a)"/>
  <path d="M 304,18 Q 315,11 326,18 Q 315,25 304,18 z" fill="none" stroke="currentColor" stroke-width="1.3"/>
  <circle cx="315" cy="18" r="2.2" fill="currentColor"/>
  <text x="332" y="21" font-size="11" fill="currentColor" opacity="0.85">взгляд</text>
  <text x="315" y="177" text-anchor="middle" font-size="13" font-weight="600" fill="currentColor">Левая тройка (a, b, c)</text>
  <text x="315" y="193" text-anchor="middle" font-size="11.5" fill="currentColor" opacity="0.85">от a к b — по часовой</text>
</svg>

На практике ориентацию удобно проверять правилом правой руки или правилом правого винта (буравчика):
- **правило правой руки:** если расположить пальцы правой руки так, чтобы большой палец указывал вдоль $\vec{a}$, указательный — вдоль $\vec{b}$, а средний, согнутый под прямым углом к ладони, — в ту же полуплоскость относительно плоскости $(\vec{a}, \vec{b})$, что и $\vec{c}$, получится правая тройка (аналогичное расположение пальцев левой руки даёт левую тройку);
- **правило буравчика (правого винта):** при вращении рукоятки винта по кратчайшему пути от $\vec{a}$ к $\vec{b}$ остриё винта движется в ту сторону от плоскости векторов $\vec{a}$ и $\vec{b}$, куда направлен вектор $\vec{c}$ для правой тройки.

Изменение порядка векторов влияет на ориентацию тройки по строгому правилу:
- **перестановка любых двух векторов** меняет ориентацию на противоположную (если $(\vec{a}, \vec{b}, \vec{c})$ — правая тройка, то $(\vec{b}, \vec{a}, \vec{c})$ и $(\vec{a}, \vec{c}, \vec{b})$ — левые);
- **циклическая (круговая) перестановка** сохраняет ориентацию, так как сводится к двум перестановкам пар: тройки $(\vec{a}, \vec{b}, \vec{c})$, $(\vec{b}, \vec{c}, \vec{a})$ и $(\vec{c}, \vec{a}, \vec{b})$ всегда имеют одну и ту же ориентацию.

Стандартная прямоугольная декартова система координат $Oxyz$ с базисными ортами $(\vec{i}, \vec{j}, \vec{k})$ по соглашению выбирается **правой**: при взгляде с положительного конца оси $Oz$ кратчайший поворот от оси $Ox$ к оси $Oy$ виден против часовой стрелки.

### Определение, геометрический и физический смысл, критерий коллинеарности

Чтобы однозначно задать новый вектор по паре векторов $\vec{a}$ и $\vec{b}$, нужно указать три характеристики: его длину, линию, на которой он лежит (перпендикуляр к обоим векторам), и конкретную сторону на этой линии (ориентацию).

> **Векторным произведением** вектора $\vec{a}$ на вектор $\vec{b}$ (обозначается $\vec{a} \times \vec{b}$ или $[\vec{a}, \vec{b}]$) называют вектор $\vec{c}$, определяемый тремя условиями:
> 1. длина вектора $\vec{c}$ равна $|\vec{a}|\,|\vec{b}|\sin\varphi$, где $\varphi \in [0; \pi]$ — угол между ненулевыми векторами $\vec{a}$ и $\vec{b}$ (если хотя бы один из векторов $\vec{a}, \vec{b}$ нулевой, полагают $\vec{c} = \vec{0}$);
> 2. вектор $\vec{c}$ ортогонален каждому из векторов $\vec{a}$ и $\vec{b}$ ($\vec{c} \perp \vec{a}$ и $\vec{c} \perp \vec{b}$);
> 3. при неколлинеарных $\vec{a}$ и $\vec{b}$ тройка векторов $(\vec{a}, \vec{b}, \vec{c})$ является **правой**.

Если векторы $\vec{a}$ и $\vec{b}$ коллинеарны (лежат на одной прямой или параллельных прямых), то либо хотя бы один из них нулевой, либо угол между ними равен $0$ или $\pi$, откуда $\sin\varphi = 0$. В обоих случаях длина результата равна нулю, то есть $\vec{a} \times \vec{b} = \vec{0}$ (а направление нулевого вектора не определено).

Если же $\vec{a}$ и $\vec{b}$ неколлинеарны и приведены к общему началу, на них можно построить параллелограмм со сторонами $|\vec{a}|$ и $|\vec{b}|$. Его высота, опущенная на сторону $\vec{a}$, равна $h = |\vec{b}|\sin\varphi$, откуда площадь составляет $S_{\text{пар}} = |\vec{a}|\,h = |\vec{a}|\,|\vec{b}|\sin\varphi = |\vec{a} \times \vec{b}|$. Это приводит к геометрическому смыслу операции.

> [!IMPORTANT] Геометрический смысл векторного произведения
> Модуль векторного произведения $|\vec{a} \times \vec{b}|$ равен **площади параллелограмма**, построенного на векторах $\vec{a}$ и $\vec{b}$, приведённых к общему началу:
> $$S_{\text{пар}} = |\vec{a} \times \vec{b}|.$$
> Площадь треугольника, построенного на тех же векторах, равна половине этого модуля:
> $$S_{\triangle} = \frac{1}{2}|\vec{a} \times \vec{b}|.$$

<svg viewBox="0 0 420 220" width="100%" style="max-width: 450px; height: auto; display: block; margin: 1em auto;" font-family="system-ui, -apple-system, sans-serif">
  <defs>
    <marker id="arrBlue2b" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#4f8df5"/>
    </marker>
    <marker id="arrRed2b" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#e06c75"/>
    </marker>
    <marker id="arrCur2b" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor"/>
    </marker>
  </defs>
  <polygon points="105,170 285,170 355,118 175,118" fill="#4f8df5" fill-opacity="0.14" stroke="#4f8df5" stroke-width="1.3" stroke-dasharray="4,3"/>
  <line x1="105" y1="170" x2="285" y2="170" stroke="#4f8df5" stroke-width="2.5" marker-end="url(#arrBlue2b)"/>
  <text x="225" y="187" font-size="14" font-weight="600" fill="#4f8df5">a</text>
  <line x1="105" y1="170" x2="175" y2="118" stroke="#4f8df5" stroke-width="2.5" marker-end="url(#arrBlue2b)"/>
  <text x="130" y="133" font-size="14" font-weight="600" fill="#4f8df5">b</text>
  <line x1="175" y1="118" x2="175" y2="170" stroke="currentColor" stroke-width="1.3" stroke-dasharray="3,3"/>
  <polyline points="175,161 184,161 184,170" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <text x="180" y="149" font-size="12" fill="currentColor">h = |b|sin φ</text>
  <path d="M 139,170 A 34,34 0 0,0 132.3,149.7" fill="none" stroke="currentColor" stroke-width="1.4" marker-end="url(#arrCur2b)"/>
  <text x="145" y="160" font-size="13" fill="currentColor">φ</text>
  <line x1="105" y1="170" x2="105" y2="32" stroke="#e06c75" stroke-width="2.6" marker-end="url(#arrRed2b)"/>
  <text x="115" y="46" font-size="14" font-weight="600" fill="#e06c75">a × b</text>
  <polyline points="105,158 117,158 117,170" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <polyline points="105,158 114.6,150.8 114.6,162.8" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <text x="275" y="148" text-anchor="middle" font-size="13" fill="currentColor">S<tspan dy="3" font-size="9.5">пар</tspan><tspan dy="-3"> = |a × b|</tspan></text>
  <text x="210" y="210" text-anchor="middle" font-size="13" fill="currentColor">Тройка (a, b, a × b) — правая</text>
</svg>

Физический смысл векторного произведения проявляется во вращательном движении:
- **момент силы** $\vec{F}$, приложенной к точке с радиус-вектором $\vec{r}$ относительно центра $O$, равен векторному произведению $\vec{M} = \vec{r} \times \vec{F}$ (его модуль равен произведению силы на плечо $F \cdot |\vec{r}|\sin\varphi$, а направление совпадает с осью возможного поворота по правилу буравчика);
- **линейная скорость** точки твёрдого тела, вращающегося с угловой скоростью $\vec{\omega}$, равна $\vec{v} = \vec{\omega} \times \vec{r}$.

Из условия обращения площади параллелограмма в нуль немедленно следует признак параллельности векторов.

> [!IMPORTANT] Критерий коллинеарности векторов
> Два вектора $\vec{a}$ и $\vec{b}$ коллинеарны ($\vec{a} \parallel \vec{b}$) тогда и только тогда, когда их векторное произведение равно нулевому вектору:
> $$\vec{a} \parallel \vec{b} \iff \vec{a} \times \vec{b} = \vec{0}.$$

Действительно, нулевой вектор коллинеарен любому вектору, а для ненулевых векторов равенство $|\vec{a} \times \vec{b}| = |\vec{a}|\,|\vec{b}|\sin\varphi = 0$ равносильно $\sin\varphi = 0$, то есть $\varphi = 0$ (векторы сонаправлены) или $\varphi = \pi$ (векторы противоположно направлены). В координатах для векторов $\vec{a} = (a_x; a_y; a_z)$ и $\vec{b} = (b_x; b_y; b_z)$ с ненулевыми компонентами условие коллинеарности выражается привычной пропорциональностью координат: $\frac{a_x}{b_x} = \frac{a_y}{b_y} = \frac{a_z}{b_z}$.

### Свойства векторного произведения

В отличие от скалярного умножения, в векторном произведении перестановка сомножителей меняет знак результата, а группировка трёх сомножителей скобками меняет сам результат.

> [!IMPORTANT] Основные свойства векторного произведения
> Для любых векторов $\vec{a}, \vec{b}, \vec{c}$ пространства и любого числа $\lambda \in \mathbb{R}$ выполняются равенства:
> 1. **Антикоммутативность (кососимметричность):** $\vec{a} \times \vec{b} = -(\vec{b} \times \vec{a})$ (в частности, $\vec{a} \times \vec{a} = \vec{0}$).
> 2. **Ассоциативность относительно числового множителя:** $(\lambda \vec{a}) \times \vec{b} = \vec{a} \times (\lambda \vec{b}) = \lambda(\vec{a} \times \vec{b})$.
> 3. **Дистрибутивность относительно сложения:**
>    $$(\vec{a} + \vec{b}) \times \vec{c} = \vec{a} \times \vec{c} + \vec{b} \times \vec{c}, \qquad \vec{c} \times (\vec{a} + \vec{b}) = \vec{c} \times \vec{a} + \vec{c} \times \vec{b}.$$

Первые два свойства легко проверяются по определению:
- Векторы $\vec{a} \times \vec{b}$ и $\vec{b} \times \vec{a}$ имеют одинаковую длину $|\vec{a}|\,|\vec{b}|\sin\varphi$ и оба перпендикулярны плоскости векторов $\vec{a}$ и $\vec{b}$. Однако при перестановке $\vec{a}$ и $\vec{b}$ направление кратчайшего поворота от первого сомножителя ко второму меняется на обратное, поэтому для сохранения правой ориентации тройки $(\vec{b}, \vec{a}, \vec{b}\times\vec{a})$ вектор $\vec{b} \times \vec{a}$ должен смотреть в сторону, противоположную $\vec{a} \times \vec{b}$.
- В равенстве $(\lambda\vec{a})\times\vec{b} = \lambda(\vec{a}\times\vec{b})$ при $\lambda = 0$ или коллинеарных $\vec{a}, \vec{b}$ обе части равны $\vec{0}$. При неколлинеарных $\vec{a}, \vec{b}$ и $\lambda > 0$ длина результата умножается на $\lambda$, а направление не меняется. При $\lambda < 0$ длина умножается на $|\lambda|$, а вектор $\lambda\vec{a}$ меняет направление на противоположное; чтобы тройка $(\lambda\vec{a}, \vec{b}, (\lambda\vec{a})\times\vec{b})$ осталась правой, произведение тоже должно сменить направление на противоположное, что совпадает с умножением $\vec{a}\times\vec{b}$ на отрицательное число $\lambda$.

Доказательство дистрибутивности требует аккуратного геометрического перехода к плоскому вращению в плоскости, перпендикулярной вектору $\vec{c}$.

> [!abstract]- Доказательство дистрибутивности векторного произведения
> Идея доказательства состоит в том, чтобы свести умножение $\vec{x} \mapsto \vec{x} \times \vec{c}$ к трём последовательным геометрическим преобразованиям (проектированию на плоскость, повороту на $90^\circ$ и растяжению), каждое из которых переводит параллелограмм сложения векторов снова в параллелограмм.
>
> 1. **Вырожденный случай.** Если $\vec{c} = \vec{0}$, все произведения равны $\vec{0}$, и равенство выполняется тривиально.
> 2. **Сведение к плоской проекции ($\vec{c} \neq \vec{0}$).** Проведём через общее начало $O$ плоскость $\Pi$, перпендикулярную вектору $\vec{c}$. Любой вектор $\vec{x}$ можно разложить на составляющую $\vec{x}_{\parallel}$ вдоль $\vec{c}$ и ортогональную проекцию $\vec{x}'$ на плоскость $\Pi$: $\vec{x} = \vec{x}_{\parallel} + \vec{x}'$, где $\vec{x}_{\parallel} \parallel \vec{c}$ и $\vec{x}' \perp \vec{c}$.
>    Для векторов $\vec{a}$ и $\vec{a}'$ векторные произведения с $\vec{c}$ совпадают ($\vec{a} \times \vec{c} = \vec{a}' \times \vec{c}$):
>    - длина $|\vec{a}'| = |\vec{a}|\sin\varphi$ (где $\varphi$ — угол между $\vec{a}$ и $\vec{c}$), а угол между $\vec{a}'$ и $\vec{c}$ равен $\frac{\pi}{2}$, откуда $|\vec{a}' \times \vec{c}| = |\vec{a}'|\,|\vec{c}| = |\vec{a}|\,|\vec{c}|\sin\varphi = |\vec{a} \times \vec{c}|$;
>    - оба вектора лежат в плоскости $\Pi$ (поскольку ортогональны $\vec{c}$), перпендикулярны $\vec{a}'$ и направлены в одну сторону — так, что тройка $(\vec{a}', \vec{c}, \vec{a}'\times\vec{c})$ правая.
> 3. **Геометрический смысл умножения на $\vec{c}$.** На плоскости $\Pi$ операция $\vec{x}' \mapsto \vec{x}' \times \vec{c}$ сводится к повороту вектора $\vec{x}'$ на угол $\frac{\pi}{2}$ (по правилу буравчика в сторону, образующую правую тройку с $\vec{c}$) и последующему растяжению в $|\vec{c}|$ раз.
>
> <svg viewBox="0 0 420 190" width="100%" style="max-width: 450px; height: auto; display: block; margin: 0.6em auto;" font-family="system-ui, -apple-system, sans-serif">
>   <defs>
>     <marker id="arrCur2c" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
>       <path d="M 0 1 L 10 5 L 0 9 z" fill="currentColor"/>
>     </marker>
>     <marker id="arrBlue2c" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
>       <path d="M 0 1 L 10 5 L 0 9 z" fill="#4f8df5"/>
>     </marker>
>     <marker id="arrRed2c" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
>       <path d="M 0 1 L 10 5 L 0 9 z" fill="#e06c75"/>
>     </marker>
>     <marker id="arrGreen2c" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
>       <path d="M 0 1 L 10 5 L 0 9 z" fill="#3aa757"/>
>     </marker>
>   </defs>
>   <polygon points="15,165 165,165 200,115 50,115" fill="#4f8df5" fill-opacity="0.08" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3" opacity="0.7"/>
>   <text x="38" y="131" font-size="13" font-style="italic" fill="currentColor">Π</text>
>   <line x1="85" y1="145" x2="85" y2="32" stroke="currentColor" stroke-width="2.2" marker-end="url(#arrCur2c)"/>
>   <text x="72" y="42" font-size="13.5" font-weight="600" fill="currentColor">c</text>
>   <line x1="85" y1="145" x2="165" y2="62" stroke="#e06c75" stroke-width="2.3" marker-end="url(#arrRed2c)"/>
>   <text x="135" y="84" font-size="13.5" font-weight="600" fill="#e06c75">a</text>
>   <line x1="85" y1="145" x2="165" y2="145" stroke="#4f8df5" stroke-width="2.3" marker-end="url(#arrBlue2c)"/>
>   <text x="128" y="159" font-size="13.5" font-weight="600" fill="#4f8df5">a′</text>
>   <line x1="165" y1="62" x2="165" y2="145" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3,3"/>
>   <polyline points="157,145 157,137 165,137" fill="none" stroke="currentColor" stroke-width="1.1"/>
>   <path d="M 85,117 A 28,28 0 0,1 104.4,124.8" fill="none" stroke="currentColor" stroke-width="1.3"/>
>   <text x="97" y="113" font-size="12" fill="currentColor">φ</text>
>   <text x="108" y="182" text-anchor="middle" font-size="11.5" fill="currentColor">Проекция на Π ⊥ c</text>
>   <line x1="295" y1="155" x2="350" y2="155" stroke="#4f8df5" stroke-width="2" marker-end="url(#arrBlue2c)"/>
>   <text x="355" y="159" font-size="12.5" font-weight="600" fill="#4f8df5">a′</text>
>   <line x1="295" y1="155" x2="320" y2="130" stroke="#3aa757" stroke-width="2" marker-end="url(#arrGreen2c)"/>
>   <text x="315" y="124" font-size="12.5" font-weight="600" fill="#3aa757">b′</text>
>   <line x1="295" y1="155" x2="375" y2="130" stroke="currentColor" stroke-width="1.6" stroke-dasharray="3,2" marker-end="url(#arrCur2c)"/>
>   <text x="378" y="133" font-size="11.5" fill="currentColor">(a+b)′</text>
>   <line x1="350" y1="155" x2="375" y2="130" stroke="#3aa757" stroke-width="1.1" stroke-dasharray="2,2" opacity="0.7"/>
>   <line x1="320" y1="130" x2="375" y2="130" stroke="#4f8df5" stroke-width="1.1" stroke-dasharray="2,2" opacity="0.7"/>
>   <line x1="295" y1="155" x2="295" y2="83.5" stroke="#4f8df5" stroke-width="2.2" marker-end="url(#arrBlue2c)"/>
>   <text x="303" y="92" font-size="12" font-weight="600" fill="#4f8df5">a × c</text>
>   <line x1="295" y1="155" x2="262.5" y2="122.5" stroke="#3aa757" stroke-width="2.2" marker-end="url(#arrGreen2c)"/>
>   <text x="225" y="128" font-size="12" font-weight="600" fill="#3aa757">b × c</text>
>   <line x1="295" y1="155" x2="262.5" y2="51" stroke="#e06c75" stroke-width="2.2" marker-end="url(#arrRed2c)"/>
>   <text x="266" y="42" font-size="12" font-weight="600" fill="#e06c75">(a + b) × c</text>
>   <line x1="295" y1="83.5" x2="262.5" y2="51" stroke="#3aa757" stroke-width="1.1" stroke-dasharray="2,2" opacity="0.7"/>
>   <line x1="262.5" y1="122.5" x2="262.5" y2="51" stroke="#4f8df5" stroke-width="1.1" stroke-dasharray="2,2" opacity="0.7"/>
>   <path d="M 328,138 A 35,35 0 0,0 310,122" fill="none" stroke="currentColor" stroke-width="1.2" marker-end="url(#arrCur2c)"/>
>   <text x="328" y="114" font-size="11" fill="currentColor">90° и ×|c|</text>
>   <text x="315" y="182" text-anchor="middle" font-size="11.5" fill="currentColor">В плоскости Π (вид с конца c)</text>
> </svg>
>
> 4. **Сохранение суммы.** Поскольку ортогональное проектирование на плоскость $\Pi$, поворот в плоскости на $90^\circ$ и растяжение в $|\vec{c}|$ раз сохраняют параллелограмм сложения векторов (в вырожденных случаях — треугольник на одной прямой), выполняется $(\vec{a} + \vec{b})' = \vec{a}' + \vec{b}'$, а после поворота и растяжения суммы снова переходят в суммы:
>    $$(\vec{a} + \vec{b}) \times \vec{c} = (\vec{a} + \vec{b})' \times \vec{c} = \vec{a}' \times \vec{c} + \vec{b}' \times \vec{c} = \vec{a} \times \vec{c} + \vec{b} \times \vec{c}.$$
>    Второе равенство $\vec{c} \times (\vec{a} + \vec{b}) = \vec{c} \times \vec{a} + \vec{c} \times \vec{b}$ немедленно получается из первого применением антикоммутативности. $\blacksquare$

> [!NOTE] Отсутствие ассоциативности и двойное векторное произведение
> Для векторного произведения в общем случае $(\vec{a} \times \vec{b}) \times \vec{c} \neq \vec{a} \times (\vec{b} \times \vec{c})$. Например, для базисных ортов $\vec{i}, \vec{j}$:
> $$(\vec{i} \times \vec{i}) \times \vec{j} = \vec{0} \times \vec{j} = \vec{0}, \qquad \vec{i} \times (\vec{i} \times \vec{j}) = \vec{i} \times \vec{k} = -\vec{j} \neq \vec{0}.$$
> Поэтому в выражениях с несколькими векторными произведениями скобки опускать нельзя.
>
> В физике и аналитической геометрии для упрощения двойного векторного произведения используется формула (так называемое правило «БАЦ минус ЦАБ»):
> $$\vec{a} \times (\vec{b} \times \vec{c}) = \vec{b}(\vec{a} \cdot \vec{c}) - \vec{c}(\vec{a} \cdot \vec{b}),$$
> а связь модулей скалярного и векторного произведений выражается тождеством Лагранжа:
> $$|\vec{a} \times \vec{b}|^2 = |\vec{a}|^2 |\vec{b}|^2 - (\vec{a} \cdot \vec{b})^2$$
> (оно сразу получается из $\sin^2\varphi = 1 - \cos^2\varphi$).

### Векторное произведение в координатах

В правой прямоугольной декартовой системе координат с базисными ортами $\vec{i}, \vec{j}, \vec{k}$ векторные произведения самих ортов определяются непосредственно по длинам и правой ориентации тройки $(\vec{i}, \vec{j}, \vec{k})$:
- произведения совпадающих ортов обращаются в нуль:
  $$\vec{i} \times \vec{i} = \vec{j} \times \vec{j} = \vec{k} \times \vec{k} = \vec{0};$$
- произведения разных ортов имеют длину $1 \cdot 1 \cdot \sin\frac{\pi}{2} = 1$ и направлены вдоль третьего орта; знак удобно запоминать по циклической схеме $\vec{i} \to \vec{j} \to \vec{k} \to \vec{i}$:
  $$\vec{i} \times \vec{j} = \vec{k}, \qquad \vec{j} \times \vec{k} = \vec{i}, \qquad \vec{k} \times \vec{i} = \vec{j},$$
  а при движении против стрелок знак меняется на противоположный:
  $$\vec{j} \times \vec{i} = -\vec{k}, \qquad \vec{k} \times \vec{j} = -\vec{i}, \qquad \vec{i} \times \vec{k} = -\vec{j}.$$

<svg viewBox="0 0 340 128" width="100%" style="max-width: 380px; height: auto; display: block; margin: 0.8em auto;" font-family="system-ui, -apple-system, sans-serif">
  <defs>
    <marker id="arrBlue2d" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#4f8df5"/>
    </marker>
  </defs>
  <text x="68" y="24" text-anchor="middle" font-size="14" font-weight="700" fill="#e06c75">i</text>
  <text x="108" y="96" text-anchor="middle" font-size="14" font-weight="700" fill="#4f8df5">j</text>
  <text x="28" y="96" text-anchor="middle" font-size="14" font-weight="700" fill="#3aa757">k</text>
  <path d="M 83,31 A 40,40 0 0,1 107.6,73.6" fill="none" stroke="#4f8df5" stroke-width="2" marker-end="url(#arrBlue2d)"/>
  <path d="M 92.6,99.5 A 40,40 0 0,1 43.4,99.5" fill="none" stroke="#4f8df5" stroke-width="2" marker-end="url(#arrBlue2d)"/>
  <path d="M 28.4,73.6 A 40,40 0 0,1 53.0,31" fill="none" stroke="#4f8df5" stroke-width="2" marker-end="url(#arrBlue2d)"/>
  <text x="68" y="74" text-anchor="middle" font-size="17" font-weight="700" fill="#4f8df5">+</text>
  <text x="148" y="54" font-size="12.5" fill="currentColor">По стрелкам (+): i×j = k, j×k = i, k×i = j</text>
  <text x="148" y="82" font-size="12.5" fill="currentColor">Против стрелок (−): j×i = −k, k×j = −i, i×k = −j</text>
</svg>

Для двух произвольных векторов $\vec{a} = a_x \vec{i} + a_y \vec{j} + a_z \vec{k}$ и $\vec{b} = b_x \vec{i} + b_y \vec{j} + b_z \vec{k}$ раскрытие скобок в произведении $\vec{a} \times \vec{b}$ по дистрибутивности даёт девять слагаемых: три диагональных ($\vec{i}\times\vec{i}$, $\vec{j}\times\vec{j}$, $\vec{k}\times\vec{k}$) обнуляются, а оставшиеся шесть группируются попарно по ортам $\vec{i}, \vec{j}, \vec{k}$:
$$\begin{aligned}
\vec{a} \times \vec{b} &= (a_x \vec{i} + a_y \vec{j} + a_z \vec{k}) \times (b_x \vec{i} + b_y \vec{j} + b_z \vec{k}) \\
&= a_x b_x (\vec{i}\times\vec{i}) + a_x b_y (\vec{i}\times\vec{j}) + a_x b_z (\vec{i}\times\vec{k}) \\
&\quad + a_y b_x (\vec{j}\times\vec{i}) + a_y b_y (\vec{j}\times\vec{j}) + a_y b_z (\vec{j}\times\vec{k}) \\
&\quad + a_z b_x (\vec{k}\times\vec{i}) + a_z b_y (\vec{k}\times\vec{j}) + a_z b_z (\vec{k}\times\vec{k}) \\
&= a_x b_y \vec{k} - a_x b_z \vec{j} - a_y b_x \vec{k} + a_y b_z \vec{i} + a_z b_x \vec{j} - a_z b_y \vec{i} \\
&= (a_y b_z - a_z b_y)\vec{i} - (a_x b_z - a_z b_x)\vec{j} + (a_x b_y - a_y b_x)\vec{k}.
\end{aligned}$$
Коэффициенты при $\vec{i}, \vec{j}, \vec{k}$ представляют собой определители второго порядка (глава 2.2) с чередующимися знаками:
$$\vec{a} \times \vec{b} = \begin{vmatrix} a_y & a_z \\ b_y & b_z \end{vmatrix}\vec{i} - \begin{vmatrix} a_x & a_z \\ b_x & b_z \end{vmatrix}\vec{j} + \begin{vmatrix} a_x & a_y \\ b_x & b_y \end{vmatrix}\vec{k}.$$
Эта структура совпадает с разложением определителя третьего порядка по первой строке. Поэтому на практике используют компактную формулу через символический определитель:
$$\vec{a} \times \vec{b} = \begin{vmatrix}
\vec{i} & \vec{j} & \vec{k} \\
a_x & a_y & a_z \\
b_x & b_y & b_z
\end{vmatrix}.$$
Такой определитель называют *символическим*, так как в его первой строке стоят векторы, а во второй и третьей — числа; его смысл строго задаётся именно разложением по первой строке.

> [!NOTE] Частая ошибка при вычислении определителя
> При разложении по первой строке перед средним слагаемым (при орте $\vec{j}$) обязательно стоит знак «$-$»:
> $$-\begin{vmatrix} a_x & a_z \\ b_x & b_z \end{vmatrix}\vec{j} = -(a_x b_z - a_z b_x)\vec{j} = (a_z b_x - a_x b_z)\vec{j}.$$
> Потеря этого минуса приводит к вектору, который уже не ортогонален исходным $\vec{a}$ и $\vec{b}$. Полезная привычка — сразу проверять результат скалярным произведением на $\vec{a}$ и на $\vec{b}$ (оба должны давать $0$).

**Пример 1.** Нахождение векторного произведения $\vec{a} = (2; -1; 3)$ и $\vec{b} = (1; 4; -2)$:
$$\vec{a} \times \vec{b} = \begin{vmatrix}
\vec{i} & \vec{j} & \vec{k} \\
2 & -1 & 3 \\
1 & 4 & -2
\end{vmatrix} = \begin{vmatrix} -1 & 3 \\ 4 & -2 \end{vmatrix}\vec{i} - \begin{vmatrix} 2 & 3 \\ 1 & -2 \end{vmatrix}\vec{j} + \begin{vmatrix} 2 & -1 \\ 1 & 4 \end{vmatrix}\vec{k} = -10\vec{i} + 7\vec{j} + 9\vec{k} = (-10; 7; 9).$$
Проверка ортогональности с помощью скалярного произведения подтверждает вычисление:
$$(-10; 7; 9) \cdot (2; -1; 3) = -20 - 7 + 27 = 0, \qquad (-10; 7; 9) \cdot (1; 4; -2) = -10 + 28 - 18 = 0.$$

**Пример 2.** Вычисление площади треугольника $ABC$ с вершинами $A(1; 0; 2)$, $B(3; 1; 0)$ и $C(0; 2; 3)$. Строятся два вектора с общим началом в точке $A$:
$$\overrightarrow{AB} = (3 - 1; 1 - 0; 0 - 2) = (2; 1; -2), \qquad \overrightarrow{AC} = (0 - 1; 2 - 0; 3 - 2) = (-1; 2; 1).$$
Их векторное произведение равно:
$$\overrightarrow{AB} \times \overrightarrow{AC} = \begin{vmatrix}
\vec{i} & \vec{j} & \vec{k} \\
2 & 1 & -2 \\
-1 & 2 & 1
\end{vmatrix} = (1 + 4)\vec{i} - (2 - 2)\vec{j} + (4 + 1)\vec{k} = (5; 0; 5).$$
Площадь треугольника равна половине длины этого вектора:
$$S_{\triangle ABC} = \frac{1}{2}|\overrightarrow{AB} \times \overrightarrow{AC}| = \frac{1}{2}\sqrt{5^2 + 0^2 + 5^2} = \frac{5\sqrt{2}}{2}.$$

---

## 3. Смешанное произведение векторов в пространстве

Изученные операции позволяют перемножать не только пару векторов, но и тройку. Если сначала перемножить два вектора векторно (получив вектор), а затем умножить результат на третий вектор скалярно, получится число. Эта комбинированная операция связывает координаты трёх векторов с объёмом в пространстве и позволяет мгновенно проверять, лежат ли они в одной плоскости.

### Определение и геометрический смысл

> **Смешанным произведением** упорядоченной тройки векторов $\vec{a}, \vec{b}, \vec{c}$ (обозначается $\vec{a} \cdot (\vec{b} \times \vec{c})$ или $(\vec{a}, \vec{b}, \vec{c})$) называют число, равное скалярному произведению вектора $\vec{a}$ на векторное произведение $\vec{b} \times \vec{c}$:
> $$(\vec{a}, \vec{b}, \vec{c}) = \vec{a} \cdot (\vec{b} \times \vec{c}).$$

Запись вида $(\vec{a} \cdot \vec{b}) \times \vec{c}$ не имеет смысла, поскольку $\vec{a} \cdot \vec{b}$ — число, а векторное произведение определено только для двух векторов. Поэтому в смешанном произведении первым всегда выполняется векторное умножение, а затем — скалярное.

Построение параллелепипеда на векторах $\vec{a}, \vec{b}, \vec{c}$, приведённых к общему началу, сразу раскрывает геометрический смысл этой величины: площадь основания параллелограмма на $\vec{b}$ и $\vec{c}$ равна $|\vec{b} \times \vec{c}|$, а скалярное умножение на $\vec{a}$ фактически умножает эту площадь на проекцию вектора $\vec{a}$ на нормаль к основанию — то есть на высоту параллелепипеда, взятую со знаком.

> [!IMPORTANT] Геометрический смысл смешанного произведения
> Модуль смешанного произведения $|\vec{a} \cdot (\vec{b} \times \vec{c})|$ равен **объёму параллелепипеда**, построенного на векторах $\vec{a}, \vec{b}, \vec{c}$, приведённых к общему началу. Знак произведения определяется ориентацией тройки $(\vec{a}, \vec{b}, \vec{c})$:
> $$\vec{a} \cdot (\vec{b} \times \vec{c}) = \begin{cases} +V_{\text{пар}}, & \text{если } (\vec{a}, \vec{b}, \vec{c}) \text{ — правая тройка}, \\ -V_{\text{пар}}, & \text{если } (\vec{a}, \vec{b}, \vec{c}) \text{ — левая тройка}, \\ 0, & \text{если векторы } \vec{a}, \vec{b}, \vec{c} \text{ компланарны}. \end{cases}$$

<svg viewBox="0 0 420 232" width="100%" style="max-width: 460px; height: auto; display: block; margin: 1em auto;" font-family="system-ui, -apple-system, sans-serif">
  <defs>
    <marker id="arrBlue3a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#4f8df5"/>
    </marker>
    <marker id="arrRed3a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#e06c75"/>
    </marker>
  </defs>
  <polygon points="85,185 245,185 315,140 155,140" fill="#4f8df5" fill-opacity="0.12" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4,3"/>
  <polygon points="176,62 336,62 406,17 246,17" fill="#4f8df5" fill-opacity="0.08" stroke="currentColor" stroke-width="1.3"/>
  <line x1="245" y1="185" x2="336" y2="62" stroke="currentColor" stroke-width="1.3"/>
  <line x1="315" y1="140" x2="406" y2="17" stroke="currentColor" stroke-width="1.3"/>
  <line x1="155" y1="140" x2="246" y2="17" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4,3"/>
  <line x1="245" y1="185" x2="315" y2="140" stroke="currentColor" stroke-width="1.3"/>
  <line x1="85" y1="185" x2="245" y2="185" stroke="#4f8df5" stroke-width="2.5" marker-end="url(#arrBlue3a)"/>
  <text x="172" y="203" font-size="14" font-weight="600" fill="#4f8df5">b</text>
  <line x1="85" y1="185" x2="155" y2="140" stroke="#4f8df5" stroke-width="2.5" marker-end="url(#arrBlue3a)"/>
  <text x="128" y="168" font-size="14" font-weight="600" fill="#4f8df5">c</text>
  <line x1="85" y1="185" x2="176" y2="62" stroke="#4f8df5" stroke-width="2.5" marker-end="url(#arrBlue3a)"/>
  <text x="122" y="114" font-size="14" font-weight="600" fill="#4f8df5">a</text>
  <line x1="85" y1="185" x2="85" y2="24" stroke="#e06c75" stroke-width="2.5" marker-end="url(#arrRed3a)"/>
  <text x="42" y="42" font-size="14" font-weight="600" fill="#e06c75">b × c</text>
  <path d="M 85,141 A 44,44 0 0,1 111.2,149.6" fill="none" stroke="#e06c75" stroke-width="1.5"/>
  <text x="97" y="135" font-size="13" fill="#e06c75">θ</text>
  <line x1="176" y1="62" x2="176" y2="162" stroke="currentColor" stroke-width="1.4" stroke-dasharray="3,3"/>
  <polyline points="176,153 185,153 185,162" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <circle cx="176" cy="162" r="2.5" fill="currentColor"/>
  <text x="183" y="122" font-size="13" fill="currentColor">h</text>
  <text x="210" y="224" text-anchor="middle" font-size="12.5" fill="currentColor">V = S<tspan dy="3" font-size="9.5">осн</tspan><tspan dy="-3"> · h = |b × c| · |a| · |cos θ| = |a · (b × c)|</tspan></text>
</svg>

> [!abstract]- Доказательство геометрического смысла смешанного произведения
> Идея доказательства состоит в разборе вырожденного (компланарного) случая и сведении невырожденного случая к формуле объёма параллелепипеда $V_{\text{пар}} = S_{\text{осн}} \cdot h$ с определением знака по положению вектора $\vec{a}$ относительно нормали $\vec{b} \times \vec{c}$.
>
> 1. **Векторы $\vec{a}, \vec{b}, \vec{c}$ компланарны** (включая случаи нулевого вектора или коллинеарных пар):
>    - если $\vec{b} \parallel \vec{c}$, то $\vec{b} \times \vec{c} = \vec{0}$, откуда $\vec{a} \cdot \vec{0} = 0$;
>    - если $\vec{b}$ и $\vec{c}$ неколлинеарны, но все три вектора параллельны одной плоскости, то вектор $\vec{b} \times \vec{c}$ перпендикулярен этой плоскости, а значит, ортогонален вектору $\vec{a}$, и $\vec{a} \cdot (\vec{b} \times \vec{c}) = 0$.
>    В обоих подслучаях параллелепипед вырожден и его объём равен нулю, как и смешанное произведение.
> 2. **Векторы $\vec{a}, \vec{b}, \vec{c}$ некомпланарны:**
>    Тогда нормаль $\vec{n} = \vec{b} \times \vec{c} \neq \vec{0}$, а площадь основания параллелепипеда равна $S_{\text{осн}} = |\vec{b} \times \vec{c}|$. Если $\theta \in [0; \pi]$ — угол между $\vec{a}$ и $\vec{n}$ ($\theta \neq \frac{\pi}{2}$), то высота параллелепипеда равна модулю проекции $\vec{a}$ на направление нормали $\vec{n}$, то есть $h = |\vec{a}|\,|\cos\theta|$. Отсюда
>    $$\left|\vec{a} \cdot (\vec{b} \times \vec{c})\right| = |\vec{a}|\,|\vec{b} \times \vec{c}|\,|\cos\theta| = S_{\text{осн}} \cdot h = V_{\text{пар}}.$$
> 3. **Определение знака.** Знак числа $\vec{a} \cdot \vec{n} = |\vec{a}|\,|\vec{n}|\cos\theta$ совпадает со знаком $\cos\theta$. По определению векторного произведения тройка $(\vec{b}, \vec{c}, \vec{n})$ правая:
>    - при $\cos\theta > 0$ ($\theta < \frac{\pi}{2}$) векторы $\vec{a}$ и $\vec{n}$ направлены в одно полупространство относительно плоскости векторов $\vec{b}, \vec{c}$, поэтому тройка $(\vec{b}, \vec{c}, \vec{a})$ также правая; циклическая перестановка сохраняет ориентацию, значит $(\vec{a}, \vec{b}, \vec{c})$ — правая тройка, и $\vec{a} \cdot (\vec{b} \times \vec{c}) = +V_{\text{пар}}$;
>    - при $\cos\theta < 0$ ($\theta > \frac{\pi}{2}$) векторы $\vec{a}$ и $\vec{n}$ лежат по разные стороны от плоскости основания, поэтому $(\vec{b}, \vec{c}, \vec{a})$ и $(\vec{a}, \vec{b}, \vec{c})$ — левые тройки, и $\vec{a} \cdot (\vec{b} \times \vec{c}) = -V_{\text{пар}}$. $\blacksquare$

Из объёма параллелепипеда сразу выводятся две важные расчётные формулы для треугольной пирамиды (тетраэдра) $ABCD$, построенной на векторах $\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}$ (в общих обозначениях $\vec{a}, \vec{b}, \vec{c}$):
1. **Объём тетраэдра:** основание $\triangle ABC$ имеет площадь $S_{\triangle ABC} = \frac{1}{2}|\vec{b}\times\vec{c}| = \frac{1}{2} S_{\text{осн}}$, высота $h$ общая с параллелепипедом, поэтому $V_{\text{тетр}} = \frac{1}{3} S_{\triangle ABC} \cdot h = \frac{1}{6} S_{\text{осн}} \cdot h$, откуда
   $$V_{\text{тетр}} = \frac{1}{6}\left|\vec{a} \cdot (\vec{b} \times \vec{c})\right|.$$
2. **Высота тетраэдра, опущенная из вершины $D$ на грань $ABC$:** выражая $h$ из равенства $V_{\text{тетр}} = \frac{1}{3} S_{\triangle ABC} \cdot h$, получают отношение модуля смешанного произведения к модулю векторного произведения рёбер основания:
   $$h = \frac{3 V_{\text{тетр}}}{S_{\triangle ABC}} = \frac{\left|\left(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}\right)\right|}{\left|\overrightarrow{AB} \times \overrightarrow{AC}\right|}.$$

<svg viewBox="0 0 380 205" width="100%" style="max-width: 420px; height: auto; display: block; margin: 1em auto;" font-family="system-ui, -apple-system, sans-serif">
  <defs>
    <marker id="arrBlue3b" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#4f8df5"/>
    </marker>
    <marker id="arrRed3b" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#e06c75"/>
    </marker>
  </defs>
  <polygon points="65,145 205,175 295,125" fill="#4f8df5" fill-opacity="0.12"/>
  <line x1="65" y1="145" x2="293" y2="125" stroke="#4f8df5" stroke-width="2" stroke-dasharray="5,3" marker-end="url(#arrBlue3b)"/>
  <line x1="65" y1="145" x2="203" y2="174.5" stroke="#4f8df5" stroke-width="2.4" marker-end="url(#arrBlue3b)"/>
  <line x1="205" y1="175" x2="295" y2="125" stroke="currentColor" stroke-width="1.4"/>
  <line x1="65" y1="145" x2="154" y2="33" stroke="#e06c75" stroke-width="2.4" marker-end="url(#arrRed3b)"/>
  <line x1="155" y1="32" x2="205" y2="175" stroke="currentColor" stroke-width="1.4"/>
  <line x1="155" y1="32" x2="295" y2="125" stroke="currentColor" stroke-width="1.4"/>
  <line x1="155" y1="32" x2="155" y2="148" stroke="currentColor" stroke-width="1.4" stroke-dasharray="3,3"/>
  <polyline points="155,139 164,139 164,148" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <circle cx="155" cy="148" r="2.4" fill="currentColor"/>
  <text x="52" y="149" font-size="13.5" font-weight="600" fill="currentColor">A</text>
  <text x="206" y="191" font-size="13.5" font-weight="600" fill="currentColor">B</text>
  <text x="302" y="129" font-size="13.5" font-weight="600" fill="currentColor">C</text>
  <text x="155" y="23" text-anchor="middle" font-size="13.5" font-weight="600" fill="currentColor">D</text>
  <text x="142" y="159" font-size="12" fill="currentColor">H</text>
  <text x="144" y="102" font-size="13" fill="currentColor">h</text>
  <text x="128" y="172" font-size="12.5" font-weight="600" fill="#4f8df5">b</text>
  <text x="234" y="124" font-size="12.5" font-weight="600" fill="#4f8df5">c</text>
  <text x="96" y="85" font-size="12.5" font-weight="600" fill="#e06c75">a</text>
  <text x="190" y="201" text-anchor="middle" font-size="12" fill="currentColor">V<tspan dy="3" font-size="9">тетр</tspan><tspan dy="-3"> = (1/6)|(a, b, c)|,   h = |(a, b, c)| / |b × c|</tspan></text>
</svg>

### Критерий компланарности и свойства смешанного произведения

Из геометрического смысла непосредственно вытекает алгебраический признак расположения трёх векторов в одной плоскости (или параллельно одной плоскости), широко используемый при выводе уравнений плоскости и прямой в пространстве.

> [!IMPORTANT] Критерий компланарности трёх векторов
> Три вектора $\vec{a}, \vec{b}, \vec{c}$ компланарны тогда и только тогда, когда их смешанное произведение равно нулю:
> $$\vec{a} \cdot (\vec{b} \times \vec{c}) = 0.$$

Тройка векторов компланарна тогда и только тогда, когда построенный на них параллелепипед имеет нулевой объём (вырождается в плоскую фигуру или отрезок), что равносильно обращению смешанного произведения в нуль. В частности, если хотя бы один вектор нулевой или какие-то два коллинеарны, тройка всегда компланарна и смешанное произведение равно $0$.

Из геометрического смысла смешанного произведения и линейности скалярного и векторного произведений следуют его основные алгебраические свойства:

1. **Перестановка знаков скалярного и векторного умножения:**
   $$\vec{a} \cdot (\vec{b} \times \vec{c}) = (\vec{a} \times \vec{b}) \cdot \vec{c}.$$
   Оба выражения дают ориентированный объём одного и того же параллелепипеда: в левой части записано число $(\vec{a}, \vec{b}, \vec{c})$, а в правой в силу коммутативности скалярного произведения — число $\vec{c} \cdot (\vec{a} \times \vec{b}) = (\vec{c}, \vec{a}, \vec{b})$. Тройки $(\vec{a}, \vec{b}, \vec{c})$ и $(\vec{c}, \vec{a}, \vec{b})$ связаны циклической перестановкой и имеют одинаковую ориентацию, поэтому оба числа совпадают и по модулю, и по знаку. Именно поэтому в обозначении $(\vec{a}, \vec{b}, \vec{c})$ не указывают расположение знаков $\cdot$ и $\times$.

2. **Циклическая перестановка сохраняет смешанное произведение:**
   $$(\vec{a}, \vec{b}, \vec{c}) = (\vec{b}, \vec{c}, \vec{a}) = (\vec{c}, \vec{a}, \vec{b}).$$
   При круговой перестановке параллелепипед сохраняется, а ориентация тройки не меняется.

3. **Перестановка любых двух векторов меняет знак произведения на противоположный (кососимметричность):**
   $$(\vec{b}, \vec{a}, \vec{c}) = -(\vec{a}, \vec{b}, \vec{c}), \qquad (\vec{a}, \vec{c}, \vec{b}) = -(\vec{a}, \vec{b}, \vec{c}), \qquad (\vec{c}, \vec{b}, \vec{a}) = -(\vec{a}, \vec{b}, \vec{c}).$$
   Объём параллелепипеда остаётся прежним, но ориентация тройки меняется на противоположную.

4. **Линейность по каждому из трёх аргументов:**
   $$(\lambda \vec{a}, \vec{b}, \vec{c}) = \lambda(\vec{a}, \vec{b}, \vec{c}), \qquad (\vec{a}_1 + \vec{a}_2, \vec{b}, \vec{c}) = (\vec{a}_1, \vec{b}, \vec{c}) + (\vec{a}_2, \vec{b}, \vec{c}),$$
   и аналогично по второму и третьему аргументам (следует напрямую из линейности скалярного и векторного произведений).

### Смешанное произведение в координатах

Пусть в правой прямоугольной декартовой системе координат $Oxyz$ заданы три вектора:
$$\vec{a} = (a_x; a_y; a_z), \qquad \vec{b} = (b_x; b_y; b_z), \qquad \vec{c} = (c_x; c_y; c_z).$$
Координаты векторного произведения $\vec{b} \times \vec{c}$ задаются разложением из раздела 2:
$$\vec{b} \times \vec{c} = \left(\begin{vmatrix} b_y & b_z \\ c_y & c_z \end{vmatrix}; \; -\begin{vmatrix} b_x & b_z \\ c_x & c_z \end{vmatrix}; \; \begin{vmatrix} b_x & b_y \\ c_x & c_y \end{vmatrix}\right).$$
Вычисляя теперь скалярное произведение вектора $\vec{a}$ на $\vec{b} \times \vec{c}$ как сумму произведений одноимённых координат, получаем:
$$\vec{a} \cdot (\vec{b} \times \vec{c}) = a_x \begin{vmatrix} b_y & b_z \\ c_y & c_z \end{vmatrix} - a_y \begin{vmatrix} b_x & b_z \\ c_x & c_z \end{vmatrix} + a_z \begin{vmatrix} b_x & b_y \\ c_x & c_y \end{vmatrix}.$$
В правой части стоит точное разложение определителя третьего порядка по первой строке (глава 2.2). Следовательно, **координатная формула смешанного произведения** имеет вид:
$$(\vec{a}, \vec{b}, \vec{c}) = \vec{a} \cdot (\vec{b} \times \vec{c}) = \begin{vmatrix}
a_x & a_y & a_z \\
b_x & b_y & b_z \\
c_x & c_y & c_z
\end{vmatrix}.$$

> [!NOTE] Согласованность со свойствами определителей
> Координатная формула даёт алгебраическое подтверждение всех перечисленных ранее свойств: циклическая перестановка строк (две перестановки соседних строк) сохраняет определитель; перестановка двух строк меняет знак; при пропорциональных строках определитель равен нулю; линейность по строке совпадает с линейностью смешанного произведения по каждому аргументу.

Отсюда получается удобный алгебраический способ проверки ориентации тройки некомпланарных векторов в правой системе координат:
- если определитель из координат векторов $(\vec{a}, \vec{b}, \vec{c})$ положителен, то тройка **правая**;
- если определитель отрицателен, то тройка **левая**.

**Пример 1.** Нахождение объёма треугольной пирамиды $ABCD$ с вершинами $A(1; 0; 2)$, $B(3; 1; 0)$, $C(0; 2; 3)$ и $D(2; 2; 4)$, ориентации тройки $(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD})$ и высоты пирамиды, опущенной из вершины $D$ на грань $ABC$.
Сначала находят координаты рёбер, выходящих из вершины $A$:
$$\overrightarrow{AB} = (2; 1; -2), \qquad \overrightarrow{AC} = (-1; 2; 1), \qquad \overrightarrow{AD} = (1; 2; 2).$$
Их смешанное произведение равно:
$$(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}) = \begin{vmatrix}
2 & 1 & -2 \\
-1 & 2 & 1 \\
1 & 2 & 2
\end{vmatrix} = 2(4 - 2) - 1(-2 - 1) - 2(-2 - 2) = 4 + 3 + 8 = 15.$$
Поскольку $(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}) = 15 > 0$, векторы некомпланарны и образуют правую тройку. Объём пирамиды равен:
$$V_{ABCD} = \frac{1}{6}|15| = \frac{5}{2} = 2.5.$$
Из примера 2 раздела 2 для тех же точек $A, B, C$ уже известно, что $|\overrightarrow{AB} \times \overrightarrow{AC}| = |(5; 0; 5)| = 5\sqrt{2}$ (площадь грани $S_{\triangle ABC} = \frac{5\sqrt{2}}{2}$). Отсюда высота пирамиды из вершины $D$ на грань $ABC$:
$$h = \frac{|(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD})|}{|\overrightarrow{AB} \times \overrightarrow{AC}|} = \frac{15}{5\sqrt{2}} = \frac{3}{\sqrt{2}} = \frac{3\sqrt{2}}{2}.$$

**Пример 2.** Проверка, компланарны ли векторы $\vec{a} = (1; -2; 3)$, $\vec{b} = (2; 1; -1)$ и $\vec{c} = (4; -3; 5)$ (параллельны ли они одной плоскости). Определитель из их координат:
$$(\vec{a}, \vec{b}, \vec{c}) = \begin{vmatrix}
1 & -2 & 3 \\
2 & 1 & -1 \\
4 & -3 & 5
\end{vmatrix} = 1(5 - 3) - (-2)(10 + 4) + 3(-6 - 4) = 2 + 28 - 30 = 0.$$
Смешанное произведение равно нулю, значит векторы компланарны (действительно, выполняется равенство $\vec{c} = 2\vec{a} + \vec{b}$).

### Сводная таблица произведений векторов

| Характеристика | Скалярное произведение | Векторное произведение | Смешанное произведение |
| :--- | :--- | :--- | :--- |
| **Обозначение** | $\vec{a} \cdot \vec{b}$ или $(\vec{a}, \vec{b})$ | $\vec{a} \times \vec{b}$ или $[\vec{a}, \vec{b}]$ | $\vec{a} \cdot (\vec{b} \times \vec{c})$ или $(\vec{a}, \vec{b}, \vec{c})$ |
| **Тип результата** | Число (скаляр) | Вектор ($\perp \vec{a}$ и $\perp \vec{b}$) | Число (скаляр) |
| **Связь с углом / величиной** | $\lvert\vec{a}\rvert\,\lvert\vec{b}\rvert\cos\varphi$ | $\lvert\vec{a}\times\vec{b}\rvert = \lvert\vec{a}\rvert\,\lvert\vec{b}\rvert\sin\varphi$ | $\pm V_{\text{пар}}$ (знак по ориентации) |
| **Формула в координатах** | $a_x b_x + a_y b_y + a_z b_z$ | $\begin{vmatrix}\vec{i}&\vec{j}&\vec{k}\\a_x&a_y&a_z\\b_x&b_y&b_z\end{vmatrix}$ | $\begin{vmatrix}a_x&a_y&a_z\\b_x&b_y&b_z\\c_x&c_y&c_z\end{vmatrix}$ |
| **Геометрический смысл** | $\lvert\vec{b}\rvert\,\text{пр}_{\vec{b}}\,\vec{a}$ | $S_{\text{пар}} = \lvert\vec{a}\times\vec{b}\rvert$, $S_\triangle = \frac{1}{2}\lvert\vec{a}\times\vec{b}\rvert$ | $V_{\text{пар}} = \lvert(\vec{a},\vec{b},\vec{c})\rvert$, $V_{\text{тетр}} = \frac{1}{6}\lvert(\vec{a},\vec{b},\vec{c})\rvert$ |
| **Главный критерий ($= 0$)** | $\vec{a} \perp \vec{b}$ (ортогональность) | $\vec{a} \parallel \vec{b}$ (коллинеарность) | $\vec{a}, \vec{b}, \vec{c}$ компланарны |
| **Перестановка векторов** | $\vec{a}\cdot\vec{b} = \vec{b}\cdot\vec{a}$ | $\vec{a}\times\vec{b} = -(\vec{b}\times\vec{a})$ | Циклич. — сохраняет знак; обмен пары — меняет знак |