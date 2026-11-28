---
title: SOL-302A векторное и смешанное произведения по координатам вершин
date: 2026-11-28
tags:
  - author/the-nataraja
---

# Ответ к задаче 3.2 [A] — Векторное и смешанное произведения по координатам вершин

![[PST-302A_vector_and_mixed_products_calc]]

---

## Подробное решение

По [[LEC-301_vectors#Нахождение координат вектора по координатам его конца и начала|теореме о координатах вектора через координаты начала и конца]] вычислим координаты векторов $\overrightarrow{AB}$, $\overrightarrow{AC}$ и $\overrightarrow{AD}$ для точек $A(1, 0, 2)$, $B(3, 1, 0)$, $C(0, 2, 3)$ и $D(2, 2, 4)$:

$$
\overrightarrow{AB} = (3 - 1, \; 1 - 0, \; 0 - 2) = (2, 1, -2),
$$

$$
\overrightarrow{AC} = (0 - 1, \; 2 - 0, \; 3 - 2) = (-1, 2, 1),
$$

$$
\overrightarrow{AD} = (2 - 1, \; 2 - 0, \; 4 - 2) = (1, 2, 2).
$$

### Пункт а)

По [[LEC-302_scalar_vector_and_mixed_products#Векторное произведение в координатах|координатной формуле векторного произведения]] имеем:

$$
\overrightarrow{AB} \times \overrightarrow{AC} = \begin{vmatrix} \vec{i} & \vec{j} & \vec{k} \\ 2 & 1 & -2 \\ -1 & 2 & 1 \end{vmatrix} = \begin{vmatrix} 1 & -2 \\ 2 & 1 \end{vmatrix}\vec{i} - \begin{vmatrix} 2 & -2 \\ -1 & 1 \end{vmatrix}\vec{j} + \begin{vmatrix} 2 & 1 \\ -1 & 2 \end{vmatrix}\vec{k}
$$

$$
= (1 + 4)\vec{i} - (2 - 2)\vec{j} + (4 + 1)\vec{k} = 5\vec{i} + 0\vec{j} + 5\vec{k} = (5, 0, 5).
$$

По [[LEC-302_scalar_vector_and_mixed_products#Определение, геометрический смысл и критерий коллинеарности|геометрическому смыслу векторного произведения]] и [[LEC-301_vectors#Длина вектора, заданного координатами|формуле длины вектора]] площадь треугольника $ABC$ равна:

$$
S_{\triangle ABC} = \frac{1}{2}|\overrightarrow{AB} \times \overrightarrow{AC}| = \frac{1}{2}\sqrt{5^2 + 0^2 + 5^2} = \frac{1}{2}\sqrt{50} = \frac{5\sqrt{2}}{2}.
$$

### Пункт б)

По [[LEC-302_scalar_vector_and_mixed_products#Смешанное произведение в координатах|координатной формуле смешанного произведения]] получаем:

$$
(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}) = \begin{vmatrix} 2 & 1 & -2 \\ -1 & 2 & 1 \\ 1 & 2 & 2 \end{vmatrix} = 2(4 - 2) - 1(-2 - 1) - 2(-2 - 2) = 4 + 3 + 8 = 15.
$$

*(Тот же результат получается через свойство перестановки знаков $(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}) = (\overrightarrow{AB} \times \overrightarrow{AC}) \cdot \overrightarrow{AD} = (5, 0, 5) \cdot (1, 2, 2) = 5 + 0 + 10 = 15$.)*

По [[LEC-302_scalar_vector_and_mixed_products#Смешанное произведение в координатах|алгебраическому критерию ориентации тройки векторов]], так как $(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}) = 15 > 0$, тройка $(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD})$ является **правой**.

### Пункт в)

По [[LEC-302_scalar_vector_and_mixed_products#Определение и геометрический смысл|формуле объёма треугольной пирамиды (тетраэдра)]] объём пирамиды $ABCD$ равен:

$$
V_{ABCD} = \frac{1}{6}\left|(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD})\right| = \frac{1}{6} \cdot |15| = \frac{5}{2} = 2.5.
$$

---

## Ответ
* **а)** $\overrightarrow{AB} \times \overrightarrow{AC} = (5, 0, 5)$, $S_{\triangle ABC} = \dfrac{5\sqrt{2}}{2}$.
* **б)** $(\overrightarrow{AB}, \overrightarrow{AC}, \overrightarrow{AD}) = 15$, тройка правая.
* **в)** $V_{ABCD} = 2.5$.
