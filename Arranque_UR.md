# Arranque UR
En este artículo se va a describir el procedimiento básico para arrancar el UR y poder interactuar con él en directo con la interfaz gráfica proporcionada por Moveit y Rviz.

## Requisitos previos
Este proyecto se ha realizado teniendo instalado el software del artículo de [Requisitos previos](https://github.com/Miguel-LA/TFM_MiguelLerinAlonso/wiki/Requisitos_previos) sobre un ordenador HP Probokk 14 aportado por el departamento de [Ingeniería de Fabricación](http://fabricacion.industriales.upm.es/) de la [ETSII-UPM](https://www.industriales.upm.es/). 

Algunos valores y configuraciones pueden variar dependiendo del equipo empleado, por lo que se recomienda tomar este artículo como una guía de pasos generales. Se recomienda que el equipo que vaya a ejecutar este repositorio cuente con:

- Una partición de Ubuntu 22 instalada en el disco duro. Es posible hacerlo a través de máquina virtual pero se ha visto que este enfoque puede suponer problemas no resueltos compatibilidad entre el equipo y el UR, por lo que se recomienda directamente esta opción.
- Conocimiento de la IP local del ordenador.
- Puerto Ethernet. Es posible utilizar adaptadores Ethernet-USB, pero no se asegura la correcta transmisión de mensajes.

## Proceso de arranque
### Configurar el UR desde la tablet
Lo primero de todo es encender el robot UR desde la tablet que se encuentra conectada al mismo. Con ello se debe abrir un URScript que habilite el *External Control*, un modo de operación de la propia Universal Robots que permite la comunicación del Ur con otros equipos externos vía cable Ethernet.

Para poder configurar un script de external control se debe hacer en la pestaña de comandos una instrucción de nombre *External Control*. Similar a una instrucción move_j o move_l, esta instrucción habilitará el control externo cuando se pulse el botón de play.

![](./images/tablet_External_control_programa.jpg)

A continuación se debe configurar el ordenador de conexión. En el caso del UR10 empleado, el usuario debe desplazarse a la pestaña de configuración y buscar el apartado de *External Control*. Una vez dentro, introducir la IP de su equipo y  el nombre de la máquina Linux que hará de host. El puerto se puede dejar configurado a selección del usuario.

![](./images/tablet_External_control_configuracion.jpg)

Con esta configuración establecida, se debe conectar el Ur al ordenador mediante cable Ethernet.

### Inicio de Rviz y Moveit
Cuando se ha logrado configurar el *External Control* a través de la tablet, se puede instanciar un archivo launch de Moveit y Rviz. Se recomienda desplazarse a la ruta `workspace/ros_ur_driver` y correrlo desde esa ubicación. Como se muestra en este ejemplo:

````bash
cd carpeta_del_repositorio/workspace/ros_ur_driver/
ros2 launch ur_bringup lanzar_robot_real.launch.py
````

### Activación del External Control
Mientras se carga la instancia del fichero ``launch``, rápidamente se debe ejecutar el comando de external control pulsando al play en la tablet del UR.

### Resultados esperados
Si se ha podido realizar el arranque siguiendo estos pasos y sin problemas se podrá visualizar una interfaz como la de la siguiente imagen. Con esta interfaz debe ser posible manejar en vivo el robot siguiendo las instrucciones aportadas por la propia [Guía de Moveit](https://moveit.picknik.ai/humble/doc/tutorials/quickstart_in_rviz/quickstart_in_rviz_tutorial.html).

![](./images/arranque_ur_coincide_todo_bien.jpg)

Nótese que si la instalación de Moveit y Rviz ha sido exitosa y la POSICIÓN DEL UR VIRTUALIZADO DEBE COINCIDIR CON LA DEL REAL.

> [!NOTE]
> Para resolución de problemas relacionados con la pérdida de control de la instancia de Moveit y un mal inicio se recomiendo consultar [este artículo](https://github.com/Miguel-LA/TFM_MiguelLerinAlonso/wiki/Error_ejecucion_movimientos_moveit) de la wiki.

