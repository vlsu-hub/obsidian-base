---
title: SOL-402D лемма Фекете о субаддитивных последовательностях
date: 2026-12-04
tags:
  - author/the-nataraja
---

# Ответ к задаче 4.2 [D] — Лемма Фекете о субаддитивных последовательностях

![[PST-402D_fekete_subadditive_lemma]]

---

## Подробное решение

### Пункт а)

Зафиксируем произвольное $m \in \mathbb{N}$ и возьмём любое целое $n > m$. По делению с остатком представим $n = qm + r$, где $q \in \mathbb{N}$ ($q \ge 1$) и $0 \le r < m$.

Индукцией по $q$ из условия субаддитивности $a_{u+v} \le a_u + a_v$ следует, что $a_{qm} \le q a_m$ (база $q = 1$ очевидна; шаг: $a_{(q+1)m} = a_{qm + m} \le a_{qm} + a_m \le q a_m + a_m = (q + 1)a_m$).

Рассмотрим два случая для остатка $r$:
- если $r = 0$, то $n = qm$ и $a_n = a_{qm} \le q a_m \le q a_m + M_m$, поскольку $M_m = \max(0, a_1, \dots, a_{m-1}) \ge 0$;
- если $1 \le r < m$, то по субаддитивности $a_n = a_{qm + r} \le a_{qm} + a_r \le q a_m + a_r \le q a_m + M_m$, так как $a_r \le M_m$.

В обоих случаях $a_n \le q a_m + M_m$. Разделив на $n > 0$ и записав $q a_m = qm \cdot \frac{a_m}{m}$, получаем требуемое неравенство:

$$
\frac{a_n}{n} \le \frac{qm}{n} \cdot \frac{a_m}{m} + \frac{M_m}{n}.
$$

### Пункт б)

Докажем, что $\lim_{n \to \infty} \frac{a_n}{n} = L$ по определению предела ([[LEC-401_number_sequences|раздел 3 лекции 4.1]]). Зафиксируем произвольное $\varepsilon > 0$.

1. **Оценка снизу и выбор $m$:** по определению точной нижней грани $L = \inf \left\{\frac{a_n}{n} : n \in \mathbb{N}\right\}$, во-первых, $\frac{a_n}{n} \ge L$ для всех $n \in \mathbb{N}$. Во-вторых, большее число $L + \frac{\varepsilon}{2}$ не является нижней границей этого множества, значит, найдётся такой номер $m \in \mathbb{N}$, что

$$
\frac{a_m}{m} < L + \frac{\varepsilon}{2}.
$$

2. **Оценка сверху при $n > m$:** зафиксируем найденное $m$. Для любого $n > m$ с представлением $n = qm + r$ ($0 \le r < m$) имеем $\frac{qm}{n} = \frac{n - r}{n} = 1 - \frac{r}{n}$. Подставим это в неравенство из пункта а):

$$
\frac{a_n}{n} \le \left(1 - \frac{r}{n}\right)\frac{a_m}{m} + \frac{M_m}{n} = \frac{a_m}{m} - \frac{r}{n} \cdot \frac{a_m}{m} + \frac{M_m}{n}.
$$

Так как $0 \le r < m$, выполняется $\left|\frac{r}{n} \cdot \frac{a_m}{m}\right| < \frac{|a_m|}{n}$, откуда следует:

$$
\frac{a_n}{n} \le \frac{a_m}{m} + \frac{|a_m| + M_m}{n} < L + \frac{\varepsilon}{2} + \frac{C_m}{n},
$$

где константа $C_m = |a_m| + M_m \ge 0$ не зависит от $n$.

3. **Выбор порога $N$:** положим $N = \max\left(m,\ \left\lfloor \frac{2C_m}{\varepsilon} \right\rfloor + 1\right)$. Тогда для всех $n > N$ выполняется $\frac{C_m}{n} < \frac{\varepsilon}{2}$, а с учётом оценки снизу $\frac{a_n}{n} \ge L$ имеем:

$$
L - \varepsilon < L \le \frac{a_n}{n} < L + \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = L + \varepsilon.
$$

Таким образом, $\left|\frac{a_n}{n} - L\right| < \varepsilon$ для всех $n > N$. Поскольку $\varepsilon > 0$ произвольно, доказано, что $\lim_{n \to \infty} \frac{a_n}{n} = L$.

---

## Ответ
* **а)** Доказано из субаддитивности $a_{qm+r} \le q a_m + a_r$ и определения $M_m$.
* **б)** Доказано по определению предела и точной нижней грани; $\lim_{n \to \infty} \frac{a_n}{n} = L$.
