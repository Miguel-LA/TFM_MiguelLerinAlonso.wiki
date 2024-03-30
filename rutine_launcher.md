# Paquete rutine_launcher

Este paquete aporta una serie de rutinas predefinidas en forma de nodos independientes con capacidad para invocar a otros nodos de paquetes más especializados. La finalidad de este paquete es ofrecer una interfaz sencilla para poder correr varias líneas de comandos sencillas en procesos estandarizados dentro del propio flujo de trabajo que se desee implementar al robot.

Algunos de los nodos que definen rutinas de utilidad son:

## super_logger_launcher
Este nodo permite define y ejecuta una rutina consistente en el cálculo de una trayectoria y la ejecución del nodo `super_logger`. Lo primero que hace este nodo es calcular la trayectoria y quedarse escuchando a la recepción de un mensaje de continuación, en ese momento manda correr el nodo del super_logger con las instrucciones deseadas.

Para correrlo basta por introducir por terminal desde la ruta `./TFM_MiguelLerinAlonso/workspace/ros_ur_driver`:

````bash
ros2 run rutine_launcher super_logger_launcher 
````

Para poder correr ambos nodos con las instrucciones deseadas se recomienda abrir el código y modificar las strings que contienen el comando de terminal equivalente. Esto es, dentro del código encontrará dos cadenas de la forma:

```python
    self.string_trayectoria= 'ros2 run trayectories move_l'
    self.string_super_logger= 'ros2 run data_logger super_logger --ros-args -p n_muestras:=100 -p continuar:=False'
```

Para modificar la rutina deberá cambiar estas cadenas a su gusto, guardar el archivo `.py` y volver a hacer `colcon build` desde la ruta `./TFM_MiguelLerinAlonso/workspace/ros_ur_driver/`.