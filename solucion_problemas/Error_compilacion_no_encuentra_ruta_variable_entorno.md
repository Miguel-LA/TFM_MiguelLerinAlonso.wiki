# En las variables de entorno figuran rutas antiguas ya borradas

En ocasiones es posible que al hacer colcon build con diferentes espacios de trabajos e instancias, se puedan quedar almacenadas en las variables de entorno de ROS2 rutas de archivos y carpetas que ya no existen. En ese caso proceder como se describe a continuación.

Identifique en la terminal la variable de entorno afectada. En la imagen de ejemplo puede ver que en este caso es COLCON_PREFIX_PATH.

![Variable de entorno afectada](./images/ejemplo_COLCONPREFIXPATH_1.png)

Puede ver el contenido de la variable de entorno haciendo `echo $NOMBRE_VARIABLE_ENTORNO` en la terminal. La siguiente imagen muestra que existen rutas almacenadas que ya no existen (como las que dicen `pruebas_repo_TFM` o `/home/AAAAAAAAA/`) junto a otras rutas funcionales y existentes (como las que dicer `ros2_ws_copia` o `workspace/ros_ur_driver`).

![Visualizar el contenido de la variable de entorno](./images/ejemplo_COLCONPREFIXPATH_2.png)

Para eliminar las rutas sobrantes y dejar las necesarias ya existentes, se recomienda ejecutar desde la terminal el siguiente comando poniendo como argumento ÚNICAMENTE las rutas que le interesen.

![Corregir el contenido de la variable de entorno](./images/ejemplo_COLCONPREFIXPATH_3.png)

