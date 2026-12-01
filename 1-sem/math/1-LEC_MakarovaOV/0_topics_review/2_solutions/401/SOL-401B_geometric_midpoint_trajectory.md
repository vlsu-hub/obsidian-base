---
title: SOL-401B последовательность середин отрезка на плоскости
date: 2026-12-02
tags:
  - author/the-nataraja
---

# Ответ к задаче 4.1 [B] — Последовательность середин отрезка на плоскости

![[PST-401B_geometric_midpoint_trajectory]]

---

## Подробное решение

### Пункт а)
По формуле координат середины отрезка точка $M_{n+1}(x_{n+1}; y_{n+1})$, делящая отрезок $M_n B$ пополам (где $B(8; -4)$), задаётся рекуррентными соотношениями:

$$
x_{n+1} = \frac{x_n + 8}{2}, \qquad y_{n+1} = \frac{y_n - 4}{2}.
$$

Вычислим последовательно первые три точки, начиная с $M_0(0; 0)$:
* $M_1 = \left(\dfrac{0 + 8}{2}; \dfrac{0 - 4}{2}\right) = (4; -2)$;
* $M_2 = \left(\dfrac{4 + 8}{2}; \dfrac{-2 - 4}{2}\right) = (6; -3)$;
* $M_3 = \left(\dfrac{6 + 8}{2}; \dfrac{-3 - 4}{2}\right) = \left(7; -\dfrac{7}{2}\right)$.

Чтобы вывести явные формулы для $x_n$ и $y_n$, выразим разности $8 - x_{n+1}$ и $-4 - y_{n+1}$:

$$
8 - x_{n+1} = 8 - \frac{x_n + 8}{2} = \frac{8 - x_n}{2}, \qquad -4 - y_{n+1} = -4 - \frac{y_n - 4}{2} = \frac{-4 - y_n}{2}.
$$

При переходе от шага $n$ к шагу $n + 1$ обе разности уменьшаются вдвое. При $n = 0$ имеем $8 - x_0 = 8$ и $-4 - y_0 = -4$, откуда по индукции для любого $n \in \mathbb{N}$:

$$
8 - x_n = \frac{8}{2^n}, \qquad -4 - y_n = -\frac{4}{2^n}.
$$

Следовательно, явные формулы координат точки $M_n$ имеют вид:

$$
x_n = 8 - \frac{8}{2^n} = 8\left(1 - \frac{1}{2^n}\right), \qquad y_n = -4 + \frac{4}{2^n} = -4\left(1 - \frac{1}{2^n}\right).
$$

Найдём расстояние $d_n = d(M_n, B)$ между точками $M_n(x_n; y_n)$ и $B(8; -4)$:

$$
d_n = \sqrt{(8 - x_n)^2 + (-4 - y_n)^2} = \sqrt{\left(\frac{8}{2^n}\right)^2 + \left(-\frac{4}{2^n}\right)^2} = \frac{\sqrt{64 + 16}}{2^n} = \frac{\sqrt{80}}{2^n} = \frac{4\sqrt{5}}{2^n}.
$$

### Пункт б)
1. Докажем по [[LEC-401_number_sequences#3. Предел последовательности|определению предела ($\varepsilon$-$N$)]], что $\lim_{n \to \infty} d_n = 0$.

Зафиксируем произвольное $\varepsilon > 0$. Используя данное неравенство $2^n > n$ (справедливое для всех $n \in \mathbb{N}$), оценим сверху $|d_n - 0|$:

$$
|d_n - 0| = d_n = \frac{4\sqrt{5}}{2^n} < \frac{4\sqrt{5}}{n}.
$$

Положим $N = \max\left(1,\ \left\lfloor \frac{4\sqrt{5}}{\varepsilon} \right\rfloor\right) \in \mathbb{N}$. Тогда для всех натуральных номеров $n > N$ выполняется $n \ge \left\lfloor \frac{4\sqrt{5}}{\varepsilon} \right\rfloor + 1 > \frac{4\sqrt{5}}{\varepsilon}$, откуда $\frac{4\sqrt{5}}{n} < \varepsilon$. Следовательно,

$$
|d_n - 0| < \frac{4\sqrt{5}}{n} < \varepsilon \quad \text{для всех } n > N,
$$

что и доказывает $\lim_{n \to \infty} d_n = 0$.

2. Найдём пределы координат $(x_n)$ и $(y_n)$. Из того же неравенства $2^n > n$ следует $0 < \frac{1}{2^n} < \frac{1}{n}$, откуда $\lim_{n \to \infty} \frac{1}{2^n} = 0$ (для любого $\varepsilon > 0$ при $n > \left\lfloor \frac{1}{\varepsilon} \right\rfloor$ имеем $\frac{1}{2^n} < \frac{1}{n} < \varepsilon$). По [[LEC-401_number_sequences#Арифметические свойства пределов|арифметическим свойствам пределов сходящихся последовательностей]]:

$$
\lim_{n \to \infty} x_n = \lim_{n \to \infty} \left(8 - 8 \cdot \frac{1}{2^n}\right) = 8 - 8 \cdot 0 = 8,
$$

$$
\lim_{n \to \infty} y_n = \lim_{n \to \infty} \left(-4 + 4 \cdot \frac{1}{2^n}\right) = -4 + 4 \cdot 0 = -4.
$$

*(Геометрически это означает, что точки $M_n$ неограниченно приближаются к точке $B(8; -4)$.)*

---

## Ответ
* **а)** $M_1(4; -2)$, $M_2(6; -3)$, $M_3\left(7; -\frac{7}{2}\right)$; $x_n = 8\left(1 - \frac{1}{2^n}\right)$, $y_n = -4\left(1 - \frac{1}{2^n}\right)$, $d_n = \frac{4\sqrt{5}}{2^n}$.
* **б)** $\lim_{n \to \infty} x_n = 8$, $\lim_{n \to \infty} y_n = -4$, $\lim_{n \to \infty} d_n = 0$ (например, в определении предела для $d_n$ подходит $N(\varepsilon) = \max\left(1,\ \left\lfloor \frac{4\sqrt{5}}{\varepsilon} \right\rfloor\right)$).
