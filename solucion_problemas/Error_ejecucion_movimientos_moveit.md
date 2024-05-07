# PROBLEMA: La instancia de Moveit en el ordenador se abre pero no se ejecuta ningún comando

En ocasiones, cuando se ha abierto una nueva instancia de Moveit y Rviz desde terminal, es posible que se sature la propia terminal de Linux y no sea posible mover el UR desde el ordenador e incluso no se observe ningún movimiento desde la interfaz de Rviz. Este problema se asocia al funcionamiento del sistema operativo y no tiene nada que ver con la ejecución de ninguna herramienta ROS.

Para corregir estos problemas proceder según estas instrucciones:

1. Cerrar la terminal entera con todas las instancias (pestañas y/o pantallas secundarias) que se estén ejecutando en ella. Independientemente de que sea RViz o un nodo de ROS2 corriéndose en segundo plano.
2. En la tablet del UR, poner en pausa el script de *External Control* y comprobar que se tiene bien configurado el nombre del computador y su IP.
3. Con el nombre y la IP comprobadas,  volver a abrir una nueva terminal. En la nueva terminal desplazarse al directorio de trabajo e invocar al  archivo launch.
   ![](/images/invocar_archivo_launch.jpg)
4. Mientras se carga el  visualizador RViz, rápidamente darle al *play* en la tablet y activar el external control. (Consultar nota 1)
5. Cuando se ha cargado la instancia de RViz con Moveit, debe aparecer el robot virtualizado en la misma posición que en la realidad. En caso contrario se debe cerrar RViz y proceder de nuevo como en el paso 4.
   ![](/images/arranque_ur_coincide_todo_bien.jpg)
6. Comprobar que se puede mover la pose objetivo (marcada en color naranja) dentro del entorno virtual y que no se aprecian cambios en el robot real (ni en su virtualización).
   ![](/images/ur_mover_pose_objetivo.jpg)
7. Comprobar que el entorno virtual responde a modificaciones en la pose del robot real. Este paso se puede hacer mediante dos alternativas. En ambas será necesario volver a darle al botón de *play* del script de External Control.
   1. Mover el robot manualmente con la tablet y pulsando el botón negro de su parte trasera.
   2. Mover el robot desde la tablet utilizando la pestaña de movimientos articulares.
8. Para mover el robot clicar en el botón de *Planning* y posteriormente en *Execute* (Consultar nota 2)

![Interfaz gráfica de planificación de Moveit y Rviz](https://moveit.picknik.ai/humble/_images/rviz_plugin_collision_aware_ik_checkbox.png)

## Notas importantes
> [!NOTE]
> **NOTA 1**
> Se ha visto por la propia experiencia de los usuarios que en ocasiones puede salir en la tablet del UR un mensaje de error. El mensaje indica que no es posible conectar con la Ip del ordenador conectado por Ethernet. En dicho mensaje aparecerán dos opciones: (1) Continuar la ejecución y (2) Para la ejecución del script de External Control.
> Este problema ocurre de forma común sobre todo si se arranca el script de External Control antes de arrancar la instancia del entorno virtual de Moveit  y RViz.
>  Esto se debe a que todavía no se ha sincronizado la interfaz de la tabler del UR con la aportada por ROS. Se recomienda dar a la opción de parar la ejecución del External Control y una vez que se haya abierto RViz volver a darle al play.
> ![](https://global.discourse-cdn.com/business7/uploads/universal_robots/original/2X/f/f21f201022fef3ea443bb1824ba7d68c6c00f79b.jpeg)

> [!NOTE] 
> **NOTA 2**
> Es posible que en las primeras ejecuciones (nada más arrncar la instancia de RViz con Moveit) no se pueda ejecutar el movimiento planificado desde el ordenador pulsando primero *Planning* y posteriormente *Execute*, o que directamente no se pueda terminar de calcular la trayectoria por parte de Moveit. Se recomienda que en dicho caso se pulse el botón de *Plan & Execute*
