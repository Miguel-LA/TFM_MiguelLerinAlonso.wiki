# Composición del repositorio

El repositorio cuenta con la siguiente estructura de carpetas.


La carpeta workspace es la utilizada para almacenar el espacio de trabajo de los robots con los que se desea operar. Dentro de esta se encuentra la carpeta de control del UR10 ros_ur_driver, en esta carpeta se definen los paquetes de ROS2 utilizados en el proyecto y los archivos de colisiones con la estación de fabricación aditiva.

## Paquetes de ROS2
Son las carpetas dentro del directorio `workspace/ros_ur_driver/src`. Los paquetes más importantes son:

- [data_logger](https://github.com/Miguel-LA/TFM_MiguelLerinAlonso/wiki/data_logger): Este paquete sirve para tomar muestras en directo de los diferentes sensores del UR. Existen varios nodos especializados en diferentes datos del PLC del robot, así como un nodo configurable para extraer dichos datos corriendo en segundo plano en forma de CSV.

- [rutine_launcher](https://github.com/Miguel-LA/TFM_MiguelLerinAlonso/wiki/rutine_launcher): Paquete que permite ejecutar varias rutinas predefinidas en las que pueden intervenir nodos de otros paquetes en un orden concreto y/o al mismo tiempo. Este paquete sirve de interfaz y se recomienda la lectura de su propia página de la wiki.

- [trayectories](https://github.com/Miguel-LA/TFM_MiguelLerinAlonso/wiki/trayectories): Este paquete establece el trazado de diversas trayectorias planteadas. Puede trabajar con varias opciones como el trazado de trayectorias con cálculo de posiciones en el espacio cartesiano o en el espacio articular.

- [Universal_Robots_ROS2_Description](https://github.com/Miguel-LA/TFM_MiguelLerinAlonso/wiki/Universal_Robots_ROS2_Description): Es el paquete que define el espacio de movimiento de robot dentro de la estación de fabricación aditiva del proyecto. Incluye el fichero CAD que define la estación y su simulación con Moveit2, así como los diversos archivos URDF de los eslabones del robot. También se incluyen las xacros que definen las inercias de los eslabones, sus geometrías y las dependencias que necesita interpretar ROS2 y Moveit2 para montar el modelo de simulación.

- [Universal_Robots_ROS2_Driver](https://github.com/Miguel-LA/TFM_MiguelLerinAlonso/wiki/Universal_Robots_ROS2_Driver): Es el paquete controlador de UR para ROS2. Este paquete es una versión modificada para el proyecto que incluye la calibración intrínseca propia del robot, así como su enlace a diferentes rutas IP o la definición de los mismos TCP que se pueden encontrar manejándolo a través de la tablet HMI del laboratorio.
