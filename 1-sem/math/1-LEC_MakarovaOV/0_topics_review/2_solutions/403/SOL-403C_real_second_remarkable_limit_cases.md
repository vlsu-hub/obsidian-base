---
title: SOL-403C обобщение второго замечательного предела на вещественный аргумент и разбор случаев
date: 2026-12-12
tags:
  - author/the-nataraja
---

# Ответ к задаче 4.3 [C] — Обобщение второго замечательного предела на вещественный аргумент и разбор случаев

![[PST-403C_real_second_remarkable_limit_cases]]

---

## Подробное решение

### Пункт а)

Пусть $x \ge 1$ и $n = \lfloor x \rfloor \in \mathbb{N}$. По определению целой части числа выполняются неравенства $n \le x < n + 1$. Поскольку все величины положительны, при переходе к обратным числам получаем:

$$
\frac{1}{n + 1} < \frac{1}{x} \le \frac{1}{n} \implies 1 + \frac{1}{n + 1} < 1 + \frac{1}{x} \le 1 + \frac{1}{n}.
$$

Заметим, что все три основания больше единицы. Оценим $\left(1 + \frac{1}{x}\right)^x$ снизу и сверху:
- поскольку $1 + \frac{1}{n + 1} < 1 + \frac{1}{x}$ при $n > 0$ и $1 + \frac{1}{x} > 1$ при $n \le x$, имеем

$$
\left(1 + \frac{1}{n + 1}\right)^n < \left(1 + \frac{1}{x}\right)^n \le \left(1 + \frac{1}{x}\right)^x;
$$

- поскольку $1 + \frac{1}{x} > 1$ при $x < n + 1$ и $1 + \frac{1}{x} \le 1 + \frac{1}{n}$ при $n + 1 > 0$, имеем

$$
\left(1 + \frac{1}{x}\right)^x < \left(1 + \frac{1}{x}\right)^{n + 1} \le \left(1 + \frac{1}{n}\right)^{n + 1}.
$$

Таким образом, двойное строгое неравенство доказано для всех $x \ge 1$.

Воспользуемся определением предела по Гейне ([[LEC-403_function_limits_one_sided_limits|разделы 1 и 3 лекции 4.3]]). Пусть $(x_k)$ — произвольная последовательность такая, что $x_k \ge 1$ и $\lim_{k \to \infty} x_k = +\infty$. Положим $n_k = \lfloor x_k \rfloor \in \mathbb{N}$. Так как $n_k > x_k - 1$, то $\lim_{k \to \infty} n_k = +\infty$. Тогда по второму замечательному пределу для последовательностей (поскольку для любого порога $N$ при достаточно больших $k$ выполняется $n_k > N$) и арифметическим свойствам пределов:

$$
\lim_{k \to \infty} \left(1 + \frac{1}{n_k + 1}\right)^{n_k} = \lim_{k \to \infty} \frac{\left(1 + \frac{1}{n_k + 1}\right)^{n_k + 1}}{1 + \frac{1}{n_k + 1}} = \frac{e}{1} = e,
$$

$$
\lim_{k \to \infty} \left(1 + \frac{1}{n_k}\right)^{n_k + 1} = \lim_{k \to \infty} \left[\left(1 + \frac{1}{n_k}\right)^{n_k} \cdot \left(1 + \frac{1}{n_k}\right)\right] = e \cdot 1 = e.
$$

Из доказанного двойного неравенства и теоремы о зажатой функции ([[LEC-403_function_limits_one_sided_limits|раздел 4 лекции 4.3]]) следует, что $\lim_{k \to \infty} \left(1 + \frac{1}{x_k}\right)^{x_k} = e$. В силу произвольности последовательности $(x_k) \to +\infty$ по определению Гейне получаем $\lim_{x \to +\infty} \left(1 + \frac{1}{x}\right)^x = e$.

### Пункт б)

Для $x < -1$ сделаем замену переменной $x = -t$ (при этом $t > 1$, и если $x \to -\infty$, то $t \to +\infty$):

$$
\left(1 + \frac{1}{x}\right)^x = \left(1 - \frac{1}{t}\right)^{-t} = \left(\frac{t - 1}{t}\right)^{-t} = \left(\frac{t}{t - 1}\right)^t = \left(1 + \frac{1}{t - 1}\right)^t.
$$

Положим $u = t - 1 > 0$. При $t \to +\infty$ имеем $u \to +\infty$ и $t = u + 1$, откуда

$$
\left(1 + \frac{1}{u}\right)^{u + 1} = \left(1 + \frac{1}{u}\right)^u \cdot \left(1 + \frac{1}{u}\right).
$$

Для любой последовательности $x_k \to -\infty$ соответствующая последовательность $u_k = -x_k - 1 \to +\infty$. По пункту а) и определению Гейне $\lim_{k \to \infty} \left(1 + \frac{1}{u_k}\right)^{u_k} = e$, а $\lim_{k \to \infty} \left(1 + \frac{1}{u_k}\right) = 1$. По теореме о пределе произведения ([[LEC-403_function_limits_one_sided_limits|раздел 4 лекции 4.3]]) заключаем, что

$$
\lim_{x \to -\infty} \left(1 + \frac{1}{x}\right)^x = e \cdot 1 = e.
$$

### Пункт в)

Обозначим основание степени через $b(x) = \frac{ax + 1}{x + 2}$. При $x \to +\infty$ имеем $\lim_{x \to +\infty} b(x) = \lim_{x \to +\infty} \frac{a + \frac{1}{x}}{1 + \frac{2}{x}} = a$. Разберём все случаи для $a \ge 0$:

1. **Случай $a = 0$:** при $x \ge 1$ выполнено $0 < \frac{1}{x + 2} \le \frac{1}{3}$, откуда

$$
0 < \left(\frac{1}{x + 2}\right)^x \le \left(\frac{1}{3}\right)^x \le \left(\frac{1}{3}\right)^{\lfloor x \rfloor}.
$$

Поскольку $3^n = (1 + 2)^n \ge 1 + 2n \to +\infty$ при $n \to \infty$, имеем $\left(\frac{1}{3}\right)^{\lfloor x \rfloor} \to 0$. По теореме о зажатой функции ([[LEC-403_function_limits_one_sided_limits|раздел 4 лекции 4.3]]) предел равен $0$.

2. **Случай $0 < a < 1$:** выберем число $q = \frac{a + 1}{2} \in (a; 1)$. Так как $\lim_{x \to +\infty} b(x) = a < q$, найдётся порог $M \ge 1$ такой, что для всех $x > M$ выполняется $0 < b(x) < q < 1$. Тогда при $x > M$ и $n = \lfloor x \rfloor \le x$:

$$
0 < b(x)^x < q^x \le q^n.
$$

Так как $0 < q < 1$, последовательность $q^n \to 0$ при $n \to \infty$, откуда по теореме о зажатой функции $\lim_{x \to +\infty} b(x)^x = 0$.

3. **Случай $a > 1$:** выберем $q = \frac{1 + a}{2} \in (1; a)$. Так как $\lim_{x \to +\infty} b(x) = a > q$, найдётся порог $M \ge 1$ такой, что при всех $x > M$ выполняется $b(x) > q > 1$. Тогда для $x > M$ и $n = \lfloor x \rfloor \le x$ имеем

$$
b(x)^x > q^x \ge q^n = \big(1 + (q - 1)\big)^n \ge 1 + n(q - 1) > 1 + (x - 1)(q - 1).
$$

Поскольку $q - 1 > 0$, правая часть неограниченно возрастает при $x \to +\infty$, следовательно, $\lim_{x \to +\infty} b(x)^x = +\infty$.

4. **Критический случай $a = 1$ (неопределённость $[1^\infty]$):**
Запишем выражение в виде

$$
\left(\frac{x + 1}{x + 2}\right)^x = \left(1 - \frac{1}{x + 2}\right)^x.
$$

Выполним замену $y = -(x + 2)$ (при $x \to +\infty$ имеем $y \to -\infty$, причём $x = -y - 2$):

$$
\left(1 - \frac{1}{x + 2}\right)^x = \left(1 + \frac{1}{y}\right)^{-y - 2} = \frac{1}{\left(1 + \frac{1}{y}\right)^y \cdot \left(1 + \frac{1}{y}\right)^2}.
$$

По пункту б) (с переходом по определению Гейне) при $x \to +\infty$ величина $\left(1 + \frac{1}{y}\right)^y \to e$, а $\left(1 + \frac{1}{y}\right)^2 \to 1$. По теореме о пределе частного и произведения ([[LEC-403_function_limits_one_sided_limits|раздел 4 лекции 4.3]]) получаем:

$$
\lim_{x \to +\infty} \left(\frac{x + 1}{x + 2}\right)^x = \frac{1}{e \cdot 1} = \frac{1}{e}.
$$

---

## Ответ
* **а)** $\lim_{x \to +\infty} \left(1 + \frac{1}{x}\right)^x = e$.
* **б)** $\lim_{x \to -\infty} \left(1 + \frac{1}{x}\right)^x = e$.
* **в)** $0$ при $0 \le a < 1$; $\frac{1}{e}$ при $a = 1$; $+\infty$ при $a > 1$.
