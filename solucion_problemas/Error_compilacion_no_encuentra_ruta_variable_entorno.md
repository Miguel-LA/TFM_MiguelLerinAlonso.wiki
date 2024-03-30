# PROBLEMA: En las variables de entorno figuran rutas antiguas ya borradas

En ocasiones es posible que al hacer colcon build con diferentes espacios de trabajos e instancias, se puedan quedar almacenadas en las variables de entorno de ROS2 rutas de archivos y carpetas que ya no existen. En ese caso proceder como se describe a continuación.

Identifique en la terminal la variable de entorno afectada. En la imagen de ejemplo puede ver que en este caso es COLCON_PREFIX_PATH.

![Variable de entorno afectada](./images/ejemplo_COLCONPREFIXPATH_1.png)

Puede ver el contenido de la variable de entorno haciendo `echo $NOMBRE_VARIABLE_ENTORNO` en la terminal. La siguiente imagen muestra que existen rutas almacenadas que ya no existen (como las que dicen `pruebas_repo_TFM` o `/home/AAAAAAAAA/`) junto a otras rutas funcionales y existentes (como las que dicen `ros2_ws_copia` o `workspace/ros_ur_driver`).

![Visualizar el contenido de la variable de entorno](./images/ejemplo_COLCONPREFIXPATH_2.png)

Para eliminar las rutas sobrantes y dejar las necesarias ya existentes, se recomienda ejecutar desde la terminal el siguiente comando poniendo como argumento ÚNICAMENTE las rutas que le interesen.

![Corregir el contenido de la variable de entorno](./images/ejemplo_COLCONPREFIXPATH_3.png)

## TRUCO DEL ALMENDRUCO
Como puede tener muchas unas cuantas variables de entorno y puede que haya muchas rutas por modificar (tome por ejemplo las que salen en las imágenes anteriores) se puede emplear un modelo de inteligencia artificial para poder acelerar el proceso y no estar comprobando cada ruta una a una.

A continuación se ponen capturas de pantalla de una conversación con ChatGPT en la que se le indica que me  todas las rutas que incluyan la carpeta *prueba_repo_git*. Por favor introduzca el prompt a su modelo de IA con los mismos conceptos para evitar resultados no deseados.

El prompt que se le pasa a ChatGPT:
![solucion_chatgpt_1](./images/solucion_chatgpt_1.png)

La solución que devuelve:
![solucion_chatgpt_1](./images/solucion_chatgpt_2.png)

Con la solución que devuelve, ya sólo quedaría corregir la variable de entorno haciendo copia y pega y con la instrucción `export VARIABLE_ENTORNO=<Lo que se quiera poner>`