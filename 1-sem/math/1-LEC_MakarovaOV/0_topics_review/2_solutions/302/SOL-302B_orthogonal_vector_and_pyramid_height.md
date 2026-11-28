---
title: SOL-302B нормальный вектор заданной длины и высота пирамиды
date: 2026-11-28
tags:
  - author/the-nataraja
---

# Ответ к задаче 3.2 [B] — Нормальный вектор заданной длины и высота пирамиды

![[PST-302B_orthogonal_vector_and_pyramid_height]]

---

## Подробное решение

### Пункт а)

Векторы $\vec{a} = (2, 1, -2)$ и $\vec{b} = (1, 2, 2)$ неколлинеарны, так как их координаты не пропорциональны ($\frac{2}{1} \neq \frac{1}{2}$). По [[LEC-302_scalar_vector_and_mixed_products#Определение, геометрический смысл и критерий коллинеарности|определению векторного произведения]] вектор $\vec{a} \times \vec{b}$ ортогонален каждому из векторов $\vec{a}$ и $\vec{b}$. Вычислим его по [[LEC-302_scalar_vector_and_mixed_products#Векторное произведение в координатах|координатной формуле векторного произведения]]:

$$
\vec{a} \times \vec{b} = \begin{vmatrix} \vec{i} & \vec{j} & \vec{k} \\ 2 & 1 & -2 \\ 1 & 2 & 2 \end{vmatrix} = (2 - (-4))\vec{i} - (4 - (-2))\vec{j} + (4 - 1)\vec{k} = (6, -6, 3).
$$

Убедимся с помощью [[LEC-302_scalar_vector_and_mixed_products#Критерий ортогональности|критерия ортогональности в координатах]], что любой вектор $\vec{n} = (x, y, z)$, перпендикулярный $\vec{a}$ и $\vec{b}$, коллинеарен $\vec{a} \times \vec{b}$:

$$
\begin{cases} 2x + y - 2z = 0, \\ x + 2y + 2z = 0. \end{cases}
$$

Сложив оба уравнения, получим $3x + 3y = 0 \implies y = -x$. Подставив $y = -x$ во второе уравнение, найдём $x - 2x + 2z = 0 \implies z = \frac{1}{2}x$. Таким образом, $\vec{n} = \left(x, -x, \frac{1}{2}x\right) = \frac{x}{6}(6, -6, 3)$, то есть любой такой вектор действительно коллинеарен $\vec{a} \times \vec{b}$.

Найдём длину вектора $\vec{a} \times \vec{b}$ и его [[LEC-301_vectors#Умножение вектора на число|орт]] по [[LEC-301_vectors#Длина вектора, заданного координатами|формулам длины и направляющих косинусов]]:

$$
|\vec{a} \times \vec{b}| = \sqrt{6^2 + (-6)^2 + 3^2} = \sqrt{36 + 36 + 9} = \sqrt{81} = 9,
$$

$$
(\vec{a} \times \vec{b})^{\,0} = \frac{\vec{a} \times \vec{b}}{|\vec{a} \times \vec{b}|} = \frac{1}{9}(6, -6, 3) = \left(\frac{2}{3}, \; -\frac{2}{3}, \; \frac{1}{3}\right).
$$

По [[LEC-301_vectors#Умножение вектора на число|свойству умножения вектора на число]] ($|\lambda\vec{e}| = |\lambda|\,|\vec{e}|$) условию $|\vec{n}| = 6$ удовлетворяют ровно два вектора, сонаправленный и противоположно направленный орту $(\vec{a} \times \vec{b})^{\,0}$:

$$
\vec{n}_1 = 6 \cdot \left(\frac{2}{3}, \; -\frac{2}{3}, \; \frac{1}{3}\right) = (4, -4, 2), \qquad \vec{n}_2 = -6 \cdot \left(\frac{2}{3}, \; -\frac{2}{3}, \; \frac{1}{3}\right) = (-4, 4, -2).
$$

### Пункт б)

Даны $\overrightarrow{AB} = \vec{a} = (2, 1, -2)$, $\overrightarrow{AC} = \vec{b} = (1, 2, 2)$ и $\overrightarrow{AD} = (3, 4, 5)$.

Используя вычисленное в пункте (а) векторное произведение $\overrightarrow{AB} \times \overrightarrow{AC} = (6, -6, 3)$ и [[LEC-302_scalar_vector_and_mixed_products#Критерий компланарности и свойства смешанного произведения|свойство перестановки знаков в смешанном произведении]], найдём смешанное произведение:

$$
(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}) = (\overrightarrow{AB} \times \overrightarrow{AC}) \cdot \overrightarrow{AD} = 6 \cdot 3 + (-6) \cdot 4 + 3 \cdot 5 = 18 - 24 + 15 = 9.
$$

По [[LEC-302_scalar_vector_and_mixed_products#Определение и геометрический смысл|формуле объёма треугольной пирамиды (тетраэдра)]] получаем:

$$
V_{ABCD} = \frac{1}{6}\left|(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD})\right| = \frac{9}{6} = \frac{3}{2} = 1.5.
$$

По [[LEC-302_scalar_vector_and_mixed_products#Определение, геометрический смысл и критерий коллинеарности|геометрическому смыслу векторного произведения]] площадь основания $ABC$ равна:

$$
S_{\triangle ABC} = \frac{1}{2}|\overrightarrow{AB} \times \overrightarrow{AC}| = \frac{1}{2} \cdot 9 = \frac{9}{2} = 4.5.
$$

Из соотношения $V_{ABCD} = \dfrac{1}{3} S_{\triangle ABC} \cdot h$ находим высоту пирамиды, опущенную из вершины $D$ на грань $ABC$:

$$
h = \frac{3 V_{ABCD}}{S_{\triangle ABC}} = \frac{3 \cdot \frac{3}{2}}{\frac{9}{2}} = 1.
$$

*(Проверка через [[LEC-302_scalar_vector_and_mixed_products#Определение и геометрический смысл|ортогональную проекцию на нормаль к основанию]]: $h = \left|\text{пр}_{\vec{a}\times\vec{b}}\,\overrightarrow{AD}\right| = \dfrac{|\overrightarrow{AD}\cdot(\vec{a}\times\vec{b})|}{|\vec{a}\times\vec{b}|} = \dfrac{9}{9} = 1$.)*

---

## Ответ
* **а)** $(4, -4, 2)$ и $(-4, 4, -2)$.
* **б)** $V_{ABCD} = 1.5$, $h = 1$.
