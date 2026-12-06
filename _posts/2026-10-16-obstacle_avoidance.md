---
title: "Práctica 3: Local navigation with VFF"
date: 2026-10-16 01:00:00 +0200
image:
  path: /assets/img/portada_vff.png
  alt: Fórmula 1 esquivando obstáculos con VFF
tags: [obstacle_avoindance, vff, python]
description: "Fórmula 1 que esquiva obstáculos y alcanza subobjetivos con VFF"
pin: false
math: true
---

## Objetivo
Programar un Fórmula 1 que recorra el circuito pasando por una serie de **subobjetivos** sin chocar con los obstáculos. No tiene mapa, solo usa el **láser** y su **posición**.

Lo que se pedía:
- Que no choque.
- Que alcance todos los subobjetivos.
- Que no oscile y que el movimiento sea fluido.

## Implementación
He usado **navegación local**. El coche decide solo con lo que ve el láser en cada momento. Es rápida y reacciona bien ante imprevistos, pero hasta que no ve un obstáculo, no lo esquiva.

En concreto, uso **VFF** (campo de fuerzas virtual). En cada iteración calculo una fuerza **atractiva** hacia el subobjetivo y una **repulsiva** que aleja al coche de los obstáculos. La suma de las dos decide hacia dónde gira.

> **Idea clave:** el subobjetivo tira del coche y los obstáculos lo empujan. El coche gira hacia donde apunta la suma.
{: .prompt-tip }

### Pseudocódigo

```text
Repetir para siempre:
    leer la posición y el láser
    pedir el subobjetivo actual
    si está a menos de 1 m: marcarlo como alcanzado

    F atractiva = vector hacia el subobjetivo, en los ejes del coche
    F repulsiva = suma de los empujes de las lecturas a menos de 4 m
    resultante  = (V, componente lateral de F atractiva + F repulsiva)

    V = 3
    W = componente lateral de la resultante, limitada a ±3
```
{: file="Pseudocódigo" }

### Lectura del láser
El láser da 180 distancias, una por grado, de derecha a izquierda. A cada lectura $$ i $$ le asigno su ángulo:

$$
\theta_i = i - 90^\circ
$$

Así la lectura 0 queda a la derecha, la 90 justo delante y la 179 a la izquierda. Con la distancia y el ángulo paso cada lectura a un punto $$ (x, y) $$ respecto al coche, con $$ x $$ hacia delante e $$ y $$ hacia la izquierda. Esos puntos son los obstáculos que uso para la fuerza repulsiva.

### Sistema de referencia del coche
Los obstáculos ya están respecto al coche, pero el subobjetivo viene en coordenadas del **mapa**. Primero resto la posición del coche $$ (x_c, y_c) $$ y luego giro según su orientación $$ \theta $$:

$$
\begin{aligned}
x_{rel} &= \Delta x \cos\theta + \Delta y \sin\theta \\
y_{rel} &= -\Delta x \sin\theta + \Delta y \cos\theta
\end{aligned}
$$

con $$ \Delta x = x_{obj} - x_c $$ y $$ \Delta y = y_{obj} - y_c $$. Si $$ y_{rel} $$ sale positivo, el subobjetivo está a la izquierda del coche.

> Las dos fuerzas tienen que estar en los **mismos ejes** para poder sumarlas. Por eso este paso es necesario.
{: .prompt-info }

### Fuerza atractiva
Es el vector que va del coche al subobjetivo, multiplicado por una ganancia $$ \alpha $$:

$$
\vec{F}_{atr} = \alpha \, (x_{rel}, \, y_{rel}) \qquad \alpha = 1
$$

No lo normalizo, así que la fuerza es mayor cuanto más lejos está el subobjetivo.

### Fuerza repulsiva
Cada punto del láser empuja al coche en sentido **contrario** al obstáculo, con más fuerza cuanto más cerca está. Sumo la de todas las lecturas:

$$
\vec{F}_{rep} = \sum_i \frac{\beta}{d_i} \cdot \frac{-(x_i, \, y_i)}{d_i} \qquad \beta = 2
$$

Solo cuento las lecturas a menos de **4 m** y descarto las que no son válidas.

> Los obstáculos lejanos no afectan a la maniobra y solo meterían ruido en la fuerza.
{: .prompt-info }

### Fuerza resultante y control
En clase la resultante es la suma ponderada $$ \alpha \vec{F}_{atr} + \beta \vec{F}_{rep} $$. En mi código $$ \alpha $$ y $$ \beta $$ ya van dentro de cada fuerza, pero no uso la suma completa: un coche no puede moverse de lado y tiene que avanzar siempre. Por eso la componente de avance la dejo fija y solo sumo las componentes laterales:

$$
\vec{F}_{res} = \left( V, \; F_{atr,y} + F_{rep,y} \right)
$$

De ahí salen las órdenes para el coche:

- $$ V $$ es **constante** (3 m/s).
- $$ W $$ es la componente lateral de la resultante, limitada a $$ \pm 3 $$ rad/s para que no haga giros bruscos.

Si la fuerza empuja hacia la izquierda ($$ y > 0 $$), gira a la izquierda; si empuja hacia la derecha, gira a la derecha.

![Fuerzas en el simulador](/assets/img/p3_fuerzas.png)
_Verde: atractiva (hacia el subobjetivo). Rojo: repulsiva. Negro: resultante, que decide el giro._

> El coche tiembla un poco al pasar cerca de los obstáculos. Es la oscilación típica de VFF: la fuerza repulsiva cambia mucho de una iteración a otra y $$ W $$ la sigue directamente.
{: .prompt-warning }

### Subobjetivos
En cada iteración pido el subobjetivo actual. Cuando el coche está a menos de **1 m**, lo marco como alcanzado y pasa al siguiente.

## Vídeo final

{% include embed/youtube.html id='zwrxeav2C9M' %}

Esta práctica corresponde al ejercicio [Obstacle Avoidance](https://jderobot.github.io/RoboticsAcademy/exercises/AutonomousCars/obstacle_avoidance) de Robotics Academy.
