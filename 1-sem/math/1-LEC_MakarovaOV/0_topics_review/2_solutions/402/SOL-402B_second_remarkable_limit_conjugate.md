---
title: SOL-402B неопределённость единица в степени бесконечность с иррациональностью
date: 2026-12-04
tags:
  - author/the-nataraja
---

# Ответ к задаче 4.2 [B] — Неопределённость $[1^\infty]$ с иррациональностью

![[PST-402B_second_remarkable_limit_conjugate]]

---

## Подробное решение

### Пункт а)

Умножим и разделим $\alpha_n = \sqrt{n^2 + 1} - n$ на сопряжённую положительную сумму $\sqrt{n^2 + 1} + n$ (приём из [[LEC-401_number_sequences|раздела 5 лекции 4.1]], пример 2):

$$
\alpha_n = \frac{\left(\sqrt{n^2 + 1} - n\right)\left(\sqrt{n^2 + 1} + n\right)}{\sqrt{n^2 + 1} + n} = \frac{(n^2 + 1) - n^2}{\sqrt{n^2 + 1} + n} = \frac{1}{\sqrt{n^2 + 1} + n}.
$$

Убедимся, что $\lim_{n \to \infty} \alpha_n = 0$. Для любого $n \in \mathbb{N}$ справедливо $\sqrt{n^2 + 1} > \sqrt{n^2} = n > 0$, откуда $\sqrt{n^2 + 1} + n > 2n > 0$. Следовательно,

$$
0 < \alpha_n = \frac{1}{\sqrt{n^2 + 1} + n} < \frac{1}{2n}.
$$

Так как $\lim_{n \to \infty} 0 = 0$ и $\lim_{n \to \infty} \frac{1}{2n} = 0$ ([[LEC-401_number_sequences|раздел 5 лекции 4.1]]), по теореме о двух милиционерах ([[LEC-402_inequalities_monotone_sequences_e|раздел 2 лекции 4.2]]) получаем $\lim_{n \to \infty} \alpha_n = 0$.

### Пункт б)

Поскольку основание $1 + \alpha_n \to 1$ (причём $\alpha_n > 0$), а показатель $2n \to +\infty$, при $n \to \infty$ возникает неопределённость $[1^\infty]$. Применим алгоритм раскрытия неопределённости $[1^\infty]$ из [[LEC-402_inequalities_monotone_sequences_e|раздела 4 лекции 4.2]]: выделим в показателе величину $\frac{1}{\alpha_n} = \sqrt{n^2 + 1} + n$:

$$
x_n = (1 + \alpha_n)^{2n} = \left[(1 + \alpha_n)^{\frac{1}{\alpha_n}}\right]^{2n\alpha_n}.
$$

По обобщённому второму замечательному пределу ([[LEC-402_inequalities_monotone_sequences_e|раздел 4 лекции 4.2]]) при $\alpha_n \to 0$ ($\alpha_n \neq 0$) основание квадратных скобок стремится к $e$:

$$
\lim_{n \to \infty} (1 + \alpha_n)^{\frac{1}{\alpha_n}} = e.
$$

Вычислим предел внешнего показателя $2n\alpha_n$, разделив числитель и знаменатель на $n = \sqrt{n^2} > 0$:

$$
2n\alpha_n = \frac{2n}{\sqrt{n^2 + 1} + n} = \frac{2}{\sqrt{1 + \frac{1}{n^2}} + 1}.
$$

Предел корня в знаменателе равен $1$: умножая разность $\sqrt{1 + \frac{1}{n^2}} - 1$ на сопряжённое (как в [[LEC-401_number_sequences|разделе 5 лекции 4.1]]), имеем

$$
0 < \sqrt{1 + \frac{1}{n^2}} - 1 = \frac{\frac{1}{n^2}}{\sqrt{1 + \frac{1}{n^2}} + 1} < \frac{1}{n^2} \xrightarrow[n \to \infty]{} 0,
$$

откуда по теореме о двух милиционерах $\lim_{n \to \infty} \sqrt{1 + \frac{1}{n^2}} = 1$. По свойству частного и суммы пределов ([[LEC-401_number_sequences|раздел 5 лекции 4.1]]) находим:

$$
\lim_{n \to \infty} (2n\alpha_n) = \frac{2}{1 + 1} = 1.
$$

По алгоритму из [[LEC-402_inequalities_monotone_sequences_e|раздела 4 лекции 4.2]] итоговый предел равен $e^1 = e$.

---

## Ответ
* **а)** $\alpha_n = \frac{1}{\sqrt{n^2 + 1} + n}$; поскольку $0 < \alpha_n < \frac{1}{2n}$, $\lim_{n \to \infty} \alpha_n = 0$.
* **б)** $e$.
