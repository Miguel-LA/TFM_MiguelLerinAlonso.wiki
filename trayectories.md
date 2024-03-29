# Paquete trayectories

Este paquete permite trazar trayectorias definidas por un conjunto de puntos guardados en un fichero CSV. Las trayectorias se encuentran guardadas dentro del directorio `workspace/ros_ur_driver/src/trayectories/data/`. Los nodos que componen este paquete se encuentran dentro del directorio `workspace/ros_ur_driver/src/trayectories/trayectories/`. 

> [!NOTE] NOTA DEL AUTOR
> 
> `trayectories` se encuentra mal escrito en inglés a causa de una broma interna del autor del repositorio. Siendo puristas, debería llamarse `trajectories`.

## move_l
Este nodo es capaz de leer las coordenadas cartesianas de un csv almacenado en la carpeta `./data/ `y calcular los movimientos necesarios para poder efectuarla. Enesta versión, el robot se mueve calculando todas las poses en un sistema de coordanades lineales (cartesianas xyz). 

Antes de iniciar la trayectoria, se recomienda poner al robot en una pose amigable para facilitar el trabajo del algoritmo del cálculo y evitar que pueda adoptar poses que puedan llevar a singularidades o poner en riesgo la integridad del equipo.

Cuando finaliza el cálculo de trayectorias, este nodo publica un mensaje en forma de boobleano TRUE por un topic para notificar a otros nodos.

Los parámetros de entrada al nodo son:

* **trayectoria_dato:** Es el nombre del fichero CSV que contiene los puntos de la trayectoria a trazar. Debe estar obligatoriamente dentro de la carpeta `./data/`

## move_joints
ste nodo es capaz de leer las coordenadas cartesianas de un csv almacenado en la carpeta `./data/` y calcular los movimientos necesarios para poder efectuarla. En esta versión, el robot se mueve calculando todas las poses en un sistema de coordanades articulares ($\theta_1$, $\theta_2$, etc.). Antes de iniciar la trayectoria, se recomienda poner al robot en una pose amigable para facilitar el trabajo del algoritmo del cálculo y evitar que pueda adoptar poses que puedan llevar a singularidades o poner en riesgo la integridad del equipo.

Cuando finaliza el cálculo de trayectorias, este nodo publica un mensaje en forma de boobleano TRUE por un topic para notificar a otros nodos.

Los parámetros de entrada al nodo son:

* **trayectoria_dato:** Es el nombre del fichero CSV que contiene los puntos de la trayectoria a trazar. Debe estar obligatoriamente dentro de la carpeta .`/data/`