---
title: SOL-401D сходимость последовательностей векторов и скалярных произведений в Rm
date: 2026-12-02
tags:
  - author/the-nataraja
---

# Ответ к задаче 4.1 [D] — Сходимость последовательностей векторов и скалярных произведений в R^m

![[PST-401D_vector_sequences_in_rm]]

---

## Подробное решение

### Пункт а)
Применим данные неравенства $|y_j| \le |\vec{y}| \le \sum_{j=1}^{m} |y_j|$ к разности $\vec{y} = \vec{x}_n - \vec{A} = \left(x_n^{(1)} - A^{(1)}, \dots, x_n^{(m)} - A^{(m)}\right)$:

$$
\left|x_n^{(j)} - A^{(j)}\right| \le \left|\vec{x}_n - \vec{A}\right| \le \sum_{j=1}^{m} \left|x_n^{(j)} - A^{(j)}\right| \qquad (j = 1, 2, \dots, m).
$$

* **Необходимость ($\Longrightarrow$):** пусть $\vec{x}_n \to \vec{A}$, то есть $\lim_{n \to \infty} |\vec{x}_n - \vec{A}| = 0$. Зафиксируем любой индекс $j \in \{1, \dots, m\}$ и произвольное $\varepsilon > 0$. По [[LEC-401_number_sequences#3. Предел последовательности|определению предела]] найдётся номер $N \in \mathbb{N}$ такой, что $|\vec{x}_n - \vec{A}| < \varepsilon$ для всех $n > N$. Из левого неравенства тогда сразу следует, что для тех же $n > N$:

$$
\left|x_n^{(j)} - A^{(j)}\right| \le \left|\vec{x}_n - \vec{A}\right| < \varepsilon.
$$

Значит, $\lim_{n \to \infty} x_n^{(j)} = A^{(j)}$ для каждого $j = 1, 2, \dots, m$.

* **Достаточность ($\Longleftarrow$):** пусть $\lim_{n \to \infty} x_n^{(j)} = A^{(j)}$ для каждого $j = 1, 2, \dots, m$. Зафиксируем произвольное $\varepsilon > 0$. Для каждого $j \in \{1, \dots, m\}$ найдётся свой порог $N_j \in \mathbb{N}$ такой, что при всех $n > N_j$ выполняется

$$
\left|x_n^{(j)} - A^{(j)}\right| < \frac{\varepsilon}{m}.
$$

Положим $N = \max(N_1, N_2, \dots, N_m) \in \mathbb{N}$. Тогда при всех $n > N$ все $m$ неравенств выполнены одновременно, и из правого неравенства следует:

$$
\left|\vec{x}_n - \vec{A}\right| \le \sum_{j=1}^{m} \left|x_n^{(j)} - A^{(j)}\right| < \sum_{j=1}^{m} \frac{\varepsilon}{m} = m \cdot \frac{\varepsilon}{m} = \varepsilon.
$$

Это означает, что $\lim_{n \to \infty} |\vec{x}_n - \vec{A}| = 0$, то есть $\vec{x}_n \to \vec{A}$.

### Пункт б)
Рассуждаем аналогично [[LEC-401_number_sequences#Ограниченность сходящейся последовательности|теореме об ограниченности сходящейся числовой последовательности]]. Поскольку $\lim_{n \to \infty} |\vec{x}_n - \vec{A}| = 0$, для $\varepsilon = 1$ существует номер $N \in \mathbb{N}$ такой, что при всех $n > N$ выполняется $|\vec{x}_n - \vec{A}| < 1$.

По неравенству треугольника в $\mathbb{R}^m$ для всех $n > N$ имеем:

$$
|\vec{x}_n| = |(\vec{x}_n - \vec{A}) + \vec{A}| \le |\vec{x}_n - \vec{A}| + |\vec{A}| < 1 + |\vec{A}|.
$$

Положим

$$
C = \max\left(|\vec{x}_1|, |\vec{x}_2|, \dots, |\vec{x}_N|, |\vec{A}| + 1\right) > 0.
$$

Тогда для первых $N$ членов $|\vec{x}_n| \le C$ по выбору максимума, а для всех $n > N$ выполнено $|\vec{x}_n| < |\vec{A}| + 1 \le C$. Следовательно, $|\vec{x}_n| \le C$ для всех $n \in \mathbb{N}$.

### Пункт в)
Используем разбиение разности (как в доказательстве [[LEC-401_number_sequences#Арифметические свойства пределов|предела произведения числовых последовательностей]]), добавив и вычтя $\vec{x}_n \cdot \vec{B}$. По линейности скалярного произведения, неравенству треугольника для чисел и неравенству Коши — Буняковского $|\vec{u} \cdot \vec{v}| \le |\vec{u}| \cdot |\vec{v}|$ получаем:

$$
|\vec{x}_n \cdot \vec{y}_n - \vec{A} \cdot \vec{B}| = |\vec{x}_n \cdot (\vec{y}_n - \vec{B}) + (\vec{x}_n - \vec{A}) \cdot \vec{B}| \le |\vec{x}_n \cdot (\vec{y}_n - \vec{B})| + |(\vec{x}_n - \vec{A}) \cdot \vec{B}| \le |\vec{x}_n| \cdot |\vec{y}_n - \vec{B}| + |\vec{x}_n - \vec{A}| \cdot |\vec{B}|.
$$

По пункту б) существует константа $C > 0$ такая, что $|\vec{x}_n| \le C$ для всех $n \in \mathbb{N}$. Заменяя также $|\vec{B}|$ на $|\vec{B}| + 1 > 0$ (чтобы избежать деления на ноль при $\vec{B} = \vec{0}$), имеем:

$$
|\vec{x}_n \cdot \vec{y}_n - \vec{A} \cdot \vec{B}| \le C |\vec{y}_n - \vec{B}| + (|\vec{B}| + 1) |\vec{x}_n - \vec{A}|.
$$

Зафиксируем произвольное $\varepsilon > 0$. Так как $\lim_{n \to \infty} |\vec{x}_n - \vec{A}| = 0$ и $\lim_{n \to \infty} |\vec{y}_n - \vec{B}| = 0$, найдутся натуральные пороги $N_1, N_2 \in \mathbb{N}$ такие, что:
* $|\vec{x}_n - \vec{A}| < \frac{\varepsilon}{2(|\vec{B}| + 1)}$ для всех $n > N_1$;
* $|\vec{y}_n - \vec{B}| < \frac{\varepsilon}{2C}$ для всех $n > N_2$.

Положим $N = \max(N_1, N_2) \in \mathbb{N}$. Тогда для всех $n > N$ справедливы оба неравенства, откуда:

$$
|\vec{x}_n \cdot \vec{y}_n - \vec{A} \cdot \vec{B}| < C \cdot \frac{\varepsilon}{2C} + (|\vec{B}| + 1) \cdot \frac{\varepsilon}{2(|\vec{B}| + 1)} = \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon.
$$

По определению предела числовой последовательности это доказывает, что $\lim_{n \to \infty} (\vec{x}_n \cdot \vec{y}_n) = \vec{A} \cdot \vec{B}$.

---

## Ответ
* **а)** Критерий покоординатной сходимости доказан через $\varepsilon$-$N$ с использованием двустороннего неравенства между нормой и суммой модулей координат.
* **б)** Доказано: для $\varepsilon = 1$ весь «хвост» при $n > N$ ограничен длиной $|\vec{A}| + 1$, поэтому подходит $C = \max(|\vec{x}_1|, \dots, |\vec{x}_N|, |\vec{A}| + 1)$.
* **в)** Доказано с помощью неравенства Коши — Буняковского, ограниченности $(\vec{x}_n)$ из пункта б) и оценки $|\vec{x}_n \cdot \vec{y}_n - \vec{A} \cdot \vec{B}| \le C|\vec{y}_n - \vec{B}| + (|\vec{B}| + 1)|\vec{x}_n - \vec{A}|$.
