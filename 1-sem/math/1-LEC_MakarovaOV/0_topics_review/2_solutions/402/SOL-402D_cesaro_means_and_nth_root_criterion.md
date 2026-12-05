---
title: SOL-402D средние Чезаро и критерий предела корня n-й степени
date: 2026-12-04
tags:
  - author/the-nataraja
---

# Ответ к задаче 4.2 [D] — Средние Чезаро и критерий предела корня $n$-й степени

![[PST-402D_cesaro_means_and_nth_root_criterion]]

---

## Подробное решение

### Пункт а)

Пусть $\lim_{n \to \infty} a_n = A \in \mathbb{R}$. Зафиксируем произвольное $\varepsilon > 0$ и докажем, что $\lim_{n \to \infty} \sigma_n = A$ по определению предела ([[LEC-401_number_sequences|раздел 3 лекции 4.1]]).

Представим разность $\sigma_n - A$ в виде:

$$
\sigma_n - A = \frac{a_1 + a_2 + \dots + a_n}{n} - A = \frac{(a_1 - A) + (a_2 - A) + \dots + (a_n - A)}{n}.
$$

Поскольку $\lim_{n \to \infty} a_n = A$, для числа $\frac{\varepsilon}{2} > 0$ найдётся такой номер $N_1 \in \mathbb{N}$, что для всех $k > N_1$ выполняется $|a_k - A| < \frac{\varepsilon}{2}$. Для любого $n > N_1$ разобьём сумму в числителе на первые $N_1$ слагаемых и «хвост» от $N_1 + 1$ до $n$, применяя неравенство треугольника:

$$
|\sigma_n - A| \le \frac{\sum_{k=1}^{N_1} |a_k - A| + \sum_{k=N_1 + 1}^{n} |a_k - A|}{n}.
$$

Обозначим $S = \sum_{k=1}^{N_1} |a_k - A| \ge 0$ (эта величина зависит только от выбранного $N_1$ и не зависит от $n$). Вторая сумма содержит $n - N_1$ слагаемых, каждое из которых строго меньше $\frac{\varepsilon}{2}$, поэтому

$$
|\sigma_n - A| < \frac{S}{n} + \frac{n - N_1}{n} \cdot \frac{\varepsilon}{2} < \frac{S}{n} + \frac{\varepsilon}{2}.
$$

Выберем теперь номер $N_2 = \left\lfloor \frac{2S}{\varepsilon} \right\rfloor + 1 \in \mathbb{N}$, чтобы при всех $n > N_2$ выполнялось $\frac{S}{n} < \frac{\varepsilon}{2}$. Положим $N = \max(N_1, N_2)$. Тогда при любом $n > N$ справедливы обе оценки, и

$$
|\sigma_n - A| < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon.
$$

Так как $\varepsilon > 0$ произвольно, доказано, что $\lim_{n \to \infty} \sigma_n = A$.

### Пункт б)

Рассмотрим последовательность $a_n = (-1)^n$ ($-1, 1, -1, 1, \dots$). Как показано в [[LEC-401_number_sequences|разделах 4 и 6 лекции 4.1]], она расходится и не имеет предела.

Найдём её средние Чезаро $\sigma_n$: при чётном $n$ сумма $a_1 + \dots + a_n$ равна $0$, а при нечётном $n$ равна $-1$, поэтому для всех $n \in \mathbb{N}$ выполняется

$$
-\frac{1}{n} \le \sigma_n \le 0.
$$

Так как $\lim_{n \to \infty} \left(-\frac{1}{n}\right) = 0$ и $\lim_{n \to \infty} 0 = 0$, по теореме о двух милиционерах ([[LEC-402_inequalities_monotone_sequences_e|раздел 2 лекции 4.2]]) получаем $\lim_{n \to \infty} \sigma_n = 0$.

### Пункт в)

Пусть $x_n > 0$ и $\lim_{n \to \infty} \frac{x_{n+1}}{x_n} = A > 0$. Зафиксируем произвольное $\varepsilon \in (0; A)$. Поскольку $A - \frac{\varepsilon}{2} < A < A + \frac{\varepsilon}{2}$, по теореме о строгом неравенстве между пределами ([[LEC-402_inequalities_monotone_sequences_e|раздел 1 лекции 4.2]]) существует номер $N \in \mathbb{N}$ такой, что для всех $k \ge N$ выполняется

$$
0 < A - \frac{\varepsilon}{2} < \frac{x_{k+1}}{x_k} < A + \frac{\varepsilon}{2}.
$$

Перемножая эти неравенства для $k = N, N + 1, \dots, n - 1$ при произвольном $n > N$ и умножая на $x_N > 0$, получаем:

$$
x_N \left(A - \frac{\varepsilon}{2}\right)^{n - N} < x_n < x_N \left(A + \frac{\varepsilon}{2}\right)^{n - N} \quad \Longleftrightarrow \quad C_1 \left(A - \frac{\varepsilon}{2}\right)^n < x_n < C_2 \left(A + \frac{\varepsilon}{2}\right)^n,
$$

где $C_1 = \frac{x_N}{\left(A - \frac{\varepsilon}{2}\right)^N} > 0$ и $C_2 = \frac{x_N}{\left(A + \frac{\varepsilon}{2}\right)^N} > 0$ не зависят от $n$. Извлечём корень $n$-й степени из положительных величин:

$$
\sqrt[n]{C_1} \left(A - \frac{\varepsilon}{2}\right) < \sqrt[n]{x_n} < \sqrt[n]{C_2} \left(A + \frac{\varepsilon}{2}\right).
$$

Заметим, что для любого фиксированного $C > 0$ выполняется $\lim_{n \to \infty} \sqrt[n]{C} = 1$: при $C \ge 1$ из $\sqrt[n]{C} = 1 + \alpha_n$ ($\alpha_n \ge 0$) по неравенству Бернулли $C \ge 1 + n\alpha_n \implies 0 \le \alpha_n \le \frac{C - 1}{n} \to 0$, откуда $\sqrt[n]{C} \to 1$; при $0 < C < 1$ применяем это к $\frac{1}{C} > 1$ и пользуемся пределом частного $\sqrt[n]{C} = \frac{1}{\sqrt[n]{1/C}} \to 1$ ([[LEC-401_number_sequences|раздел 5 лекции 4.1]]).

Следовательно, левая граница стремится к $A - \frac{\varepsilon}{2}$, а правая — к $A + \frac{\varepsilon}{2}$. По теореме о строгом неравенстве между пределами ([[LEC-402_inequalities_monotone_sequences_e|раздел 1 лекции 4.2]]) найдётся номер $N_1 \ge N$, начиная с которого ($n > N_1$) левая граница строго больше $A - \varepsilon$, а правая строго меньше $A + \varepsilon$. Тогда для всех $n > N_1$ выполняется

$$
A - \varepsilon < \sqrt[n]{x_n} < A + \varepsilon \quad \Longleftrightarrow \quad |\sqrt[n]{x_n} - A| < \varepsilon.
$$

(Для $\varepsilon \ge A$ то же неравенство выполняется подавно при $n > N_1$, взятом, например, для $\frac{A}{2}$.) В силу произвольности $\varepsilon > 0$ доказано, что $\lim_{n \to \infty} \sqrt[n]{x_n} = A$.

**Вычисление предела.** Запишем $\frac{\sqrt[n]{n!}}{n} = \sqrt[n]{\frac{n!}{n^n}}$ и положим $x_n = \frac{n!}{n^n} > 0$. Найдём предел отношения соседних членов:

$$
\frac{x_{n+1}}{x_n} = \frac{(n + 1)!}{(n + 1)^{n + 1}} \cdot \frac{n^n}{n!} = \frac{n + 1}{n + 1} \cdot \left(\frac{n}{n + 1}\right)^n = \frac{1}{\left(1 + \frac{1}{n}\right)^n}.
$$

По второму замечательному пределу ([[LEC-402_inequalities_monotone_sequences_e|раздел 4 лекции 4.2]]) $\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e > 0$, поэтому по свойству предела частного ([[LEC-401_number_sequences|раздел 5 лекции 4.1]]) $\lim_{n \to \infty} \frac{x_{n+1}}{x_n} = \frac{1}{e} > 0$. Применяя доказанный критерий, получаем:

$$
\lim_{n \to \infty} \frac{\sqrt[n]{n!}}{n} = \lim_{n \to \infty} \sqrt[n]{x_n} = \frac{1}{e}.
$$

---

## Ответ
* **а)** Доказано (разбиением суммы на первые $N_1$ слагаемых и «хвост»).
* **б)** Например, $a_n = (-1)^n$ расходится, а $\lim_{n \to \infty} \sigma_n = 0$.
* **в)** Доказано; $\lim_{n \to \infty} \frac{\sqrt[n]{n!}}{n} = \frac{1}{e}$.
