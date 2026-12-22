---
title: "Práctica 6: Robot que se construye un mapa en un almacen industrial"
date: 2026-12-16 01:00:00 +0200
# image:
#   path: /assets/img/portada_amcl.png
#   alt: Nube de partículas sobre el mapa de la casa
tags: [laser, localization, montecarlo, amcl]
description: "Robot que averigua en qué punto de una casa está usando su láser, su odometría y un filtro de partículas"
pin: false
math: true
---

## Objetivo
Programar un robot con **láser** y **odometría** para que se autolocalice en una casa. Tiene el mapa, pero no sabe en qué punto está ni hacia dónde mira.
 
Lo que se pedía:
- Una población de partículas con modelo de observación, modelo de movimiento y ruleta.
- Que se reinicie si la población degenera.
- Que el número de partículas se adapte.
- Que se vea la posición estimada.
 
## Implementación
He usado **localización de Montecarlo adaptativa** (AMCL). Cada partícula es una **hipótesis**: "el robot está en $$ (x, y) $$ mirando hacia $$ \theta $$", con un **peso** que dice lo creíble que es. Al principio las reparto al azar por las zonas libres del mapa, porque el robot puede estar en cualquier sitio.
 
> **Idea clave:** las partículas que verían lo mismo que el robot sobreviven y las demás desaparecen. Poco a poco la nube se junta donde está el robot.
{: .prompt-tip }
 
### Pseudocódigo
 
```text
repartir 2000 partículas al azar por el mapa
 
Repetir para siempre:
    leer el láser y la odometría
    mover todas las partículas igual que el robot, con ruido
 
    si el robot se ha movido lo suficiente:
        peso = parecido entre el láser real y el teórico
        si la población ha degenerado: repartir de nuevo al azar
        si no:
            estimar la posición
            elegir cuántas partículas hacen falta
            ruleta
 
    dibujar las partículas
    mover el robot
```
{: file="Pseudocódigo" }
 
### Modelo de movimiento
La odometría acumula error, así que no la uso como posición. Solo miro **cuánto ha avanzado y girado** el robot desde la iteración anterior y aplico ese mismo movimiento a cada partícula, según hacia dónde mire ella.
 
A cada una le sumo un ruido distinto, de un 10 % del movimiento más un mínimo pequeño. Así la nube se abre un poco y cubre el error de la odometría.
 
### Modelo de observación
Para cada partícula calculo su **láser teórico**, es decir, lo que mediría el robot si estuviera ahí. Avanzo por cada rayo sobre el mapa, de 5 en 5 cm, hasta chocar con una pared o llegar a 6 m. Uso 19 rayos de los 180, porque con todos sería muy lento.
 
Después lo comparo con el láser real. $$ d $$ es la diferencia media entre los dos:
 
$$
d = \frac{1}{19} \sum_{i=1}^{19} \left\lvert z_i^{real} - z_i^{teo} \right\rvert \qquad p = e^{-d / \sigma} \qquad \sigma = 0{,}35
$$
 
Si los dos láseres coinciden, $$ p $$ vale casi 1. Si no se parecen, se acerca a 0. Las partículas que caen dentro de una pared valen 0.
 
> Solo calculo los pesos si el robot se ha movido. Parado vería siempre lo mismo, y repetir la ruleta juntaría la nube en un punto que puede ser falso.
 
### Ruleta
Con los pesos genero la población nueva. Cada partícula ocupa un trozo de ruleta **proporcional a su peso**: las buenas salen repetidas muchas veces y las malas casi nunca.
 
Las copias serían idénticas, así que les añado un **ruido térmico** (3 cm y unos 2°) para que exploren alrededor.
 
### Posición estimada
Cojo la partícula con más peso y hago la **media ponderada** de las que tiene a menos de 60 cm. No uso toda la nube porque, si hay dos grupos en habitaciones distintas, la media caería entre los dos, donde no hay ninguno.
 
El ángulo lo promedio con seno y coseno. Con una media normal, entre 179° y −179° saldría 0°, justo el sentido contrario.
 
### Número de partículas adaptativo
Cuando el robot está perdido hacen falta muchas partículas para cubrir la casa. Cuando ya está localizado, con pocas basta y el programa va más rápido.
 
| Situación | Partículas |
|:----------|:----------:|
| La mejor partícula encaja mal ($$ p < 0{,}35 $$) | 2000 |
| Encaja bien, pero la nube está dispersa | Entre 150 y 2000, según la dispersión |
| Encaja bien y la dispersión es menor de 0,3 m | 150 |
 
### Reinicio
La nube también puede juntarse en un sitio equivocado, o alguien puede mover el robot de golpe (**secuestro**). La ruleta sola no lo arregla, porque solo copia partículas que ya existen.
 
Por eso, si la mejor partícula tiene $$ p < 0{,}2 $$ durante **8 actualizaciones seguidas**, considero que la población ha degenerado y la reparto otra vez al azar por todo el mapa.
 
> Espero 8 seguidas para no perder una buena localización por una sola lectura mala.
 
### Movimiento del robot
El robot tiene que moverse para ver zonas distintas, porque desde un solo punto muchas habitaciones se parecen. Uso un *bump and go* con el láser: avanza y, si tiene algo a menos de 45 cm por delante, gira hacia un lado al azar.

![Nube de partículas](/assets/img/particulas.png)
_Izquierda: al empezar, repartidas por toda la casa. Derecha: ya localizado, juntas alrededor del robot._
 
## Vídeo final
 
{% include embed/youtube.html id='' %}
 
Esta práctica corresponde al ejercicio [Montecarlo Laser Localization](https://jderobot.github.io/RoboticsAcademy/exercises/MobileRobots/montecarlo_laser_loc/) de Robotics Academy.
