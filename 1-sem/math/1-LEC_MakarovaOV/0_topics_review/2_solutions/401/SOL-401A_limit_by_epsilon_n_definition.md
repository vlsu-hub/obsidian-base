---
title: SOL-401A доказательство предела по определению
date: 2026-12-02
tags:
  - author/the-nataraja
---

# Ответ к задаче 4.1 [A] — Доказательство предела по определению

![[PST-401A_limit_by_epsilon_n_definition]]

---

## Подробное решение

Воспользуемся [[LEC-401_number_sequences#3. Предел последовательности|определением предела последовательности по Коши]]: число $A$ является пределом $(a_n)$, если для любого $\varepsilon > 0$ существует натуральный номер $N \in \mathbb{N}$, такой что при всех $n > N$ выполняется $|a_n - A| < \varepsilon$.

Для данной последовательности $a_n = \frac{3n - 1}{n + 2}$ и числа $A = 3$ упростим модуль разности $|a_n - 3|$ при $n \in \mathbb{N}$ (учитывая, что $n + 2 > 0$):

$$
|a_n - 3| = \left|\frac{3n - 1}{n + 2} - 3\right| = \left|\frac{3n - 1 - 3(n + 2)}{n + 2}\right| = \left|\frac{-7}{n + 2}\right| = \frac{7}{n + 2}.
$$

### Пункт а)
Найдём, при каких натуральных $n$ выполняется неравенство $|a_n - 3| < 0{,}01$:

$$
\frac{7}{n + 2} < \frac{1}{100} \iff n + 2 > 700 \iff n > 698.
$$

Следовательно, можно выбрать $N = 698$: при всех $n > 698$ (то есть начиная с $n = 699$) выполняется $|a_n - 3| < 0{,}01$.

### Пункт б)
Зафиксируем произвольное $\varepsilon > 0$. Решим неравенство $|a_n - 3| < \varepsilon$ относительно $n$:

$$
\frac{7}{n + 2} < \varepsilon \iff n + 2 > \frac{7}{\varepsilon} \iff n > \frac{7}{\varepsilon} - 2.
$$

Чтобы гарантированно получить натуральное число $N$ даже при больших значениях $\varepsilon$ (когда $\frac{7}{\varepsilon} - 2 \le 0$), положим, используя целую часть числа $\lfloor x \rfloor$:

$$
N(\varepsilon) = \max\left(1,\ \left\lfloor \frac{7}{\varepsilon} \right\rfloor\right).
$$

Проверим, что этот выбор работает для любого $\varepsilon > 0$. Если $n > N(\varepsilon)$, то в частности $n > \left\lfloor \frac{7}{\varepsilon} \right\rfloor$. Так как $n$ и $\left\lfloor \frac{7}{\varepsilon} \right\rfloor$ — целые числа, выполняется $n \ge \left\lfloor \frac{7}{\varepsilon} \right\rfloor + 1 > \frac{7}{\varepsilon}$. Тогда тем более $n + 2 > \frac{7}{\varepsilon}$, откуда

$$
|a_n - 3| = \frac{7}{n + 2} < \varepsilon.
$$

Поскольку для каждого $\varepsilon > 0$ подходящий натуральный номер $N(\varepsilon)$ предъявлен, по определению предела доказано, что $\lim_{n \to \infty} \frac{3n - 1}{n + 2} = 3$.

---

## Ответ
* **а)** $N = 698$ (подходит и любое большее натуральное число).
* **б)** $\lim_{n \to \infty} \frac{3n - 1}{n + 2} = 3$, например при $N(\varepsilon) = \max\left(1,\ \left\lfloor \frac{7}{\varepsilon} \right\rfloor\right)$.
