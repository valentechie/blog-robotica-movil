---
title: "Práctica 5: Robot que se construye un mapa en un almacen industrial"
date: 2026-11-19 01:00:00 +0200
image:
  path: /assets/img/portada_mapping.png
  alt: Mapa de ocupación de la nave industrial construido con el láser
tags: [laser, mapping, planning]
description: "Robot equipado con sensor laser y con autolocalización para que se construya un mapa de ocupación probabilístico."
pin: false
math: true
---

## Objetivo
El objetivo de este ejercicio es desarrollar un algoritmo de navegación que permita a un robot explorar de forma autónoma un entorno de almacén mientras genera un mapa 2D preciso del entorno utilizando datos de sensores LIDAR.

## Implementación
Cada celda del mapa guarda la **probabilidad de estar ocupada**. Empieza en 0,5 (no se sabe) y cada lectura del láser la sube o la baja un poco.
 
> **Idea clave:** una lectura sola no decide nada. Con muchas lecturas que coinciden, el mapa se va aclarando.
 
### Pseudocódigo
 
```text
Repetir para siempre:
    leer el láser y la posición
    si el robot se ha movido o girado:
        actualizar el mapa con cada haz
    mover el robot según el estado
```
{: file="Pseudocódigo" }
 
### Modelo sensorial
El láser apenas se abre, así que cada haz es una **línea recta** (geometría axial):
 
| Zona del haz | Probabilidad |
|:-------------|:------------:|
| Antes del impacto (vacío) | 0,35 |
| Impacto (ocupado) | 0,75 |
| Detrás (no se toca) | 0,5 |


### Regla de Bayes
Para juntar la lectura nueva con lo que ya había uso los **ratios** vistos en clase. En el código guardo su logaritmo, así la multiplicación se vuelve una **suma**:
 
$$
l = \ln \frac{p}{1-p} \qquad l_{mapa}(t) = l_{mapa}(t-1) + l_{obs}
$$
 
> Solo actualizo si el robot se ha movido 5 cm o girado 3°. Si no, estando parado sumaría la misma lectura muchas veces.

## Vídeo final
 
{% include embed/youtube.html id='cURVKwZfOu8' %}

> El vídeo se corta antes de que termine la exploración, porque buscar las últimas fronteras tarda mucho. Para entonces el robot ya ha recorrido casi toda la nave.
 
Esta práctica corresponde al ejercicio [Laser Mapping](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/laser_mapping) de Robotics Academy.
