---
title: SOL-302B вычисления с произведениями векторов без координат
date: 2026-11-28
tags:
  - author/the-nataraja
---

# Ответ к задаче 3.2 [B] — Вычисления с произведениями векторов без координат

![[PST-302B_coordinate_free_product_operations]]

---

## Подробное решение

По [[LEC-302_scalar_vector_and_mixed_products#Определение и свойства скалярного произведения|определению скалярного произведения]] для векторов $\vec{u}$ и $\vec{v}$ с длинами $|\vec{u}| = 3$, $|\vec{v}| = 4$ и углом $\varphi = \dfrac{2\pi}{3}$ между ними:

$$
\vec{u} \cdot \vec{v} = |\vec{u}|\,|\vec{v}|\cos\frac{2\pi}{3} = 3 \cdot 4 \cdot \left(-\frac{1}{2}\right) = -6.
$$

### Пункт а)

Пользуясь [[LEC-302_scalar_vector_and_mixed_products#Определение и свойства скалярного произведения|свойствами скалярного произведения]] (коммутативностью, дистрибутивностью, ассоциативностью относительно числового множителя и свойством скалярного квадрата $\vec{a}^2 = \vec{a} \cdot \vec{a} = |\vec{a}|^2$), раскроем скобки:

$$
(2\vec{u} - \vec{v})^2 = (2\vec{u} - \vec{v}) \cdot (2\vec{u} - \vec{v}) = 4(\vec{u} \cdot \vec{u}) - 2(\vec{u} \cdot \vec{v}) - 2(\vec{v} \cdot \vec{u}) + (\vec{v} \cdot \vec{v})
$$

$$
= 4|\vec{u}|^2 - 4(\vec{u} \cdot \vec{v}) + |\vec{v}|^2 = 4 \cdot 3^2 - 4 \cdot (-6) + 4^2 = 36 + 24 + 16 = 76.
$$

Отсюда длина вектора $\vec{w} = 2\vec{u} - \vec{v}$ равна:

$$
|\vec{w}| = \sqrt{\vec{w}^2} = \sqrt{76} = 2\sqrt{19}.
$$

### Пункт б)

Применяя [[LEC-302_scalar_vector_and_mixed_products#Свойства векторного произведения|свойства векторного произведения]] (дистрибутивность и ассоциативность относительно числового множителя), раскроем скобки:

$$
(\vec{u} - 2\vec{v}) \times (3\vec{u} + \vec{v}) = 3(\vec{u} \times \vec{u}) + (\vec{u} \times \vec{v}) - 6(\vec{v} \times \vec{u}) - 2(\vec{v} \times \vec{v}).
$$

По свойству антикоммутативности $\vec{u} \times \vec{u} = \vec{0}$, $\vec{v} \times \vec{v} = \vec{0}$ и $\vec{v} \times \vec{u} = -(\vec{u} \times \vec{v})$, поэтому:

$$
(\vec{u} - 2\vec{v}) \times (3\vec{u} + \vec{v}) = \vec{0} + (\vec{u} \times \vec{v}) + 6(\vec{u} \times \vec{v}) - \vec{0} = 7(\vec{u} \times \vec{v}).
$$

### Пункт в)

По [[LEC-302_scalar_vector_and_mixed_products#Определение, геометрический смысл и критерий коллинеарности|геометрическому смыслу векторного произведения]] и результату пункта (б) площадь параллелограмма, построенного на векторах $\vec{u} - 2\vec{v}$ и $3\vec{u} + \vec{v}$, равна:

$$
S_{\text{пар}} = \left|(\vec{u} - 2\vec{v}) \times (3\vec{u} + \vec{v})\right| = |7(\vec{u} \times \vec{v})| = 7|\vec{u} \times \vec{v}|.
$$

Найдём $|\vec{u} \times \vec{v}|$ по [[LEC-302_scalar_vector_and_mixed_products#Определение, геометрический смысл и критерий коллинеарности|определению векторного произведения]]:

$$
|\vec{u} \times \vec{v}| = |\vec{u}|\,|\vec{v}|\sin\frac{2\pi}{3} = 3 \cdot 4 \cdot \frac{\sqrt{3}}{2} = 6\sqrt{3}.
$$

Следовательно, искомая площадь равна:

$$
S_{\text{пар}} = 7 \cdot 6\sqrt{3} = 42\sqrt{3}.
$$

---

## Ответ
* **а)** $(2\vec{u} - \vec{v})^2 = 76$, $|\vec{w}| = 2\sqrt{19}$.
* **б)** $7(\vec{u} \times \vec{v})$.
* **в)** $S_{\text{пар}} = 42\sqrt{3}$.
