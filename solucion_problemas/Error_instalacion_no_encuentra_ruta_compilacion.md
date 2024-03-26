# ERROR: No se encuentra la ruta de compilación

Es posible que durante la primera compilación del paquete con `colcon buil` le aparezca un error de salida como el del ejemplo:

```bash
--- stderr: ur_moveit_config                                                                             
CMake Error: The current CMakeCache.txt directory /home/alvaro/Desktop/pruebas_repo_TFM/TFM_MiguelLerinAlonso/workspace/ros_ur_driver/build/ur_moveit_config/CMakeCache.txt is different than the directory /home/alvaro/TFM_MiguelLerinAlonso/workspace/ros_ur_driver/build/ur_moveit_config where CMakeCache.txt was created. This may result in binaries being created in the wrong place. If you are not sure, reedit the CMakeCache.txt
---
```

Compruebe que puede lanzar los archivos de conexionado con el robot o el de simulación. En caso de ser así, vuelva a ejecutar `colcon build` y ya se completará la instalación sin otros problemas. 

Recuerde actualizar su sistema operativo Linux.

```bash
sudo apt update
sudo apt upgrade
```

En caso de continuar con problemas, se recomienda revisar su versiones de ROS2, Moveit y el controlador de UR para ROS2. A continuación, volver a intentarlo siguiendo las instrucciones del manual.