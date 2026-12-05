---
title: "SOL-402D приближение числа e сверху, ряд обратных факториалов и иррациональность"
date: 2026-12-04
tags:
  - author/the-nataraja
---

# Ответ к задаче 4.2 [D] — Приближение $e$ сверху, ряд обратных факториалов и иррациональность $e$

![[PST-402D_irrationality_of_e_and_factorial_series]]

---

## Подробное решение

### Пункт а)

Для любого $n \ge 2$ вычислим отношение $\frac{y_{n-1}}{y_n}$:

$$
\frac{y_{n-1}}{y_n} = \frac{\left(\frac{n}{n - 1}\right)^n}{\left(\frac{n + 1}{n}\right)^{n + 1}} = \left(\frac{n^2}{(n - 1)(n + 1)}\right)^n \cdot \frac{n}{n + 1} = \left(1 + \frac{1}{n^2 - 1}\right)^n \cdot \frac{n}{n + 1}.
$$

Поскольку $n \ge 2$ и $\frac{1}{n^2 - 1} > 0$, в биномиальном разложении $\left(1 + \frac{1}{n^2 - 1}\right)^n$ после первых двух слагаемых остаются положительные слагаемые, поэтому выполняется строгое неравенство Бернулли:

$$
\left(1 + \frac{1}{n^2 - 1}\right)^n > 1 + \frac{n}{n^2 - 1} = \frac{n^2 + n - 1}{n^2 - 1}.
$$

Умножая обе части на $\frac{n}{n + 1} > 0$, получаем:

$$
\frac{y_{n-1}}{y_n} > \frac{n(n^2 + n - 1)}{(n - 1)(n + 1)^2} = \frac{n^3 + n^2 - n}{n^3 + n^2 - n - 1} > 1.
$$

Так как $y_n > 0$, отсюда следует $y_{n-1} > y_n$ для всех $n \ge 2$, то есть последовательность $(y_n)$ **строго убывает** ([[LEC-402_inequalities_monotone_sequences_e|раздел 3 лекции 4.2]]). При этом $y_n = x_n \left(1 + \frac{1}{n}\right)$, где $\lim_{n \to \infty} x_n = e$ ([[LEC-402_inequalities_monotone_sequences_e|раздел 4 лекции 4.2]]) и $\lim_{n \to \infty} \left(1 + \frac{1}{n}\right) = 1$, поэтому по свойству предела произведения ([[LEC-401_number_sequences|раздел 5 лекции 4.1]]) $\lim_{n \to \infty} y_n = e \cdot 1 = e$.

Поскольку $(x_n)$ строго возрастает и сходится к $e$ ([[LEC-402_inequalities_monotone_sequences_e|раздел 4 лекции 4.2]]), для любого $n \in \mathbb{N}$ и всех $k > n$ верно $x_n < x_{n+1} \le x_k$. Переходя к пределу по $k \to \infty$ ([[LEC-402_inequalities_monotone_sequences_e|раздел 1 лекции 4.2]]), получаем $x_n < x_{n+1} \le e$, то есть $x_n < e$. Аналогично для строго убывающей последовательности $(y_n)$ при $k > n$ верно $y_k \le y_{n+1} < y_n$, откуда в пределе $e \le y_{n+1} < y_n$, то есть $e < y_n$.

Итак, $x_n < e < y_n$ для всех $n \in \mathbb{N}$. Вычитая $x_n$ и учитывая $x_n < e < 3$ ([[LEC-402_inequalities_monotone_sequences_e|раздел 4 лекции 4.2]]), получаем:

$$
0 < e - x_n < y_n - x_n = x_n \left(1 + \frac{1}{n}\right) - x_n = \frac{x_n}{n} < \frac{3}{n}.
$$

### Пункт б)

Из биномиального разложения $x_n$ (приведённого в доказательстве существования числа $e$ в [[LEC-402_inequalities_monotone_sequences_e|разделе 4 лекции 4.2]]) при $n \ge 2$ имеем:

$$
x_n = 2 + \sum_{k=2}^{n} \frac{1}{k!} \left(1 - \frac{1}{n}\right)\left(1 - \frac{2}{n}\right)\cdots\left(1 - \frac{k - 1}{n}\right).
$$

Поскольку каждая положительная скобка $\left(1 - \frac{j}{n}\right) < 1$, каждое слагаемое с $k \ge 2$ меньше $\frac{1}{k!}$, откуда $x_n < 2 + \sum_{k=2}^{n} \frac{1}{k!} = s_n$ (при $n = 1$ имеем $x_1 = 2 = s_1$). Значит, $x_n \le s_n$ при всех $n \in \mathbb{N}$.

При этом последовательность $(s_n)$ строго возрастает ($s_{n+1} - s_n = \frac{1}{(n + 1)!} > 0$) и ограничена сверху числом $3$ (в [[LEC-402_inequalities_monotone_sequences_e|разделе 4 лекции 4.2]] показано, что $\frac{1}{k!} \le \frac{1}{2^{k-1}}$ и $s_n < 3$). По теореме Вейерштрасса ([[LEC-402_inequalities_monotone_sequences_e|раздел 3 лекции 4.2]]) $(s_n)$ сходится к конечному пределу $S = \lim_{n \to \infty} s_n$. Переходя к пределу в $x_n \le s_n$ ([[LEC-402_inequalities_monotone_sequences_e|раздел 1 лекции 4.2]]), получаем $e \le S$.

С другой стороны, зафиксируем произвольное $m \in \mathbb{N}$ ($m \ge 2$). Для любого $n > m$, отбрасывая в разложении $x_n$ положительные слагаемые с индексами $k > m$, получаем:

$$
x_n > 2 + \sum_{k=2}^{m} \frac{1}{k!} \left(1 - \frac{1}{n}\right)\left(1 - \frac{2}{n}\right)\cdots\left(1 - \frac{k - 1}{n}\right).
$$

При фиксированном $m$ правая часть состоит из конечного числа слагаемых, в каждом из которых каждая скобка $\left(1 - \frac{j}{n}\right)$ стремится к $1$ при $n \to \infty$. Переходя к пределу при $n \to \infty$ ([[LEC-401_number_sequences|раздел 5 лекции 4.1]] и [[LEC-402_inequalities_monotone_sequences_e|раздел 1 лекции 4.2]]), получаем:

$$
e = \lim_{n \to \infty} x_n \ge 2 + \sum_{k=2}^{m} \frac{1}{k!} = s_m
$$

(для $m = 1$ также $e > 2 = s_1$). Таким образом, $s_m \le e$ для всех $m \in \mathbb{N}$. Переходя к пределу при $m \to \infty$, получаем $S = \lim_{m \to \infty} s_m \le e$. Из $e \le S \le e$ следует $S = e$, то есть $\lim_{n \to \infty} s_n = e$.

### Пункт в)

Пусть $N > n \ge 1$. Оценим разность $s_N - s_n$:

$$
s_N - s_n = \frac{1}{(n + 1)!} + \frac{1}{(n + 2)!} + \dots + \frac{1}{N!} = \frac{1}{n!} \sum_{j=1}^{N - n} \frac{1}{(n + 1)(n + 2)\cdots(n + j)}.
$$

Заменяя каждый из $j$ множителей в знаменателе на меньший или равный ему $n + 1$, оценим сумму сверху геометрической прогрессией:

$$
s_N - s_n \le \frac{1}{n!} \sum_{j=1}^{N - n} \frac{1}{(n + 1)^j} = \frac{1}{n!} \cdot \frac{\frac{1}{n + 1}\left(1 - \frac{1}{(n + 1)^{N - n}}\right)}{1 - \frac{1}{n + 1}} = \frac{1}{n \cdot n!} \left(1 - \frac{1}{(n + 1)^{N - n}}\right) < \frac{1}{n \cdot n!}.
$$

Кроме того, при всех $N \ge n + 1$ выполняется $s_N - s_n \ge s_{n+1} - s_n = \frac{1}{(n + 1)!} > 0$. Переходя к пределу при $N \to \infty$ в двойном неравенстве $\frac{1}{(n + 1)!} \le s_N - s_n < \frac{1}{n \cdot n!}$ ([[LEC-402_inequalities_monotone_sequences_e|раздел 1 лекции 4.2]]) с учётом $\lim_{N \to \infty} s_N = e$, получаем для любого $n \ge 1$:

$$
0 < \frac{1}{(n + 1)!} \le e - s_n \le \frac{1}{n \cdot n!}.
$$

Докажем иррациональность $e$ от противного. Предположим, что $e = \frac{p}{q}$ для некоторых $p, q \in \mathbb{N}$ (так как $e > 2 > 0$). Поскольку $2 < e < 3$, число $e$ не является целым, поэтому $q \ge 2$. Подставим $n = q$ в доказанную оценку:

$$
0 < \frac{p}{q} - s_q \le \frac{1}{q \cdot q!}.
$$

Умножим все части на $q! > 0$:

$$
0 < q! \left(\frac{p}{q} - s_q\right) \le \frac{1}{q} \le \frac{1}{2} < 1.
$$

Обозначим $M = q! \left(\frac{p}{q} - s_q\right) = p \cdot (q - 1)! - q! \cdot s_q$. Заметим, что $p \cdot (q - 1)! \in \mathbb{Z}$, а

$$
q! \cdot s_q = q! \left(1 + \frac{1}{1!} + \frac{1}{2!} + \dots + \frac{1}{q!}\right)
$$

представляет собой сумму целых чисел $\frac{q!}{k!}$ ($0 \le k \le q$), то есть также является целым числом. Значит, $M$ — целое число, лежащее в интервале $(0; 1)$, что невозможно. Полученное противоречие доказывает, что $e$ — иррациональное число.

---

## Ответ
* **а)** Доказано: $\frac{y_{n-1}}{y_n} > 1$, $(y_n)$ строго убывает к $e$, откуда $x_n < e < y_n$ и $0 < e - x_n < \frac{3}{n}$.
* **б)** Доказано ($e \le \lim_{n \to \infty} s_n \le e$), $\lim_{n \to \infty} s_n = e$.
* **в)** Доказана оценка $0 < e - s_n \le \frac{1}{n \cdot n!}$ ($n \ge 1$) и, как следствие, иррациональность числа $e$.
