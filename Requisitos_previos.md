# Requisitos previos

Para que el repositorio pueda funcionar correctamente, antes debe tener instalados:

1. Una versión de ROS2. Este repositorio se toma como referencia [ROS2 Humble](https://docs.ros.org/en/humble/Installation.html). Para otras versiones consulte la documentación oficial.
2. Una versión de Moveit compatible con su versión de ROS2. En este proyecto se descargó la [compatible con ROS2 Humble](https://moveit.picknik.ai/humble/index.html).
3. Una copia del [controlador de UR para ROS2](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver). Se usó la desarrollada para ROS2 Humble.

>[!NOTE]
>En las siguientes secciones se desarrollará una breve descripción del software necesario. No obstante, se recomienda tomar siempre como referencia la documentación oficial.

## ROS 2
### Descripción
ROS 2, o _Robot Operating System 2_, es una plataforma de software de código abierto diseñada para el desarrollo de robots y sistemas robóticos.  Se trata de una plataforma de software modular y distribuida que proporciona una infraestructura para el desarrollo de sistemas robóticos complejos. Se basa en una arquitectura orientada a mensajes que permite a los componentes del sistema (llamados nodos) comunicarse entre sí de forma asíncrona a través de canales de comunicación llamados tópicos, servicios y acciones.

ROS 2 se utiliza en una amplia variedad de aplicaciones robóticas como:

- Robótica móvil y manipulativa.
- Sistemas de vehículos autónomos.
- Robots industriales.
- Robots médicos y de asistencia.
- Drones y vehículos aéreos no tripulados.
- Sistemas de domótica y automatización.

A lo largo del tiempo, se han lanzado varias versiones de ROS 2, cada una con nuevas características y mejoras. Algunas de las versiones más conocidas son Foxy Fitzroy, Galactic Geochelone o Humble Hawksbill entre otras. Cada versión introduce mejoras en términos de rendimiento, estabilidad, seguridad y funcionalidad.

### Instalación rápida
En este proyecto se ha decidido emplear [ROS2 Humble Hawskbill](https://docs.ros.org/en/humble/index.html) para una máquina Linux que cuenta con [Ubuntu 22](https://releases.ubuntu.com/jammy/). Las instrucciones resumidas de instalación figuran a continuación. Por favor recuerde ejecutar cada bloque de código desde terminal uno a uno. 

![Logotipo de ROS2 Humble](https://docs.ros.org/en/humble/_static/humble-small.png)

**Se recomienda tomar como referencia las disponibles en la [documentación oficial](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html).**

Revise que los paquetes de  software e idioma de su sistema operativo estén actualizados.

```bash
locale  # check for UTF-8

sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```

Añada el repositorio online de ROS 2 a las fuentes de su sistema operativo para que busque actualizaciones automáticamente.

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

```bash
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

Actualice los paquetes de software de su sistema operativo e instale ROS 2 Humble. En este caso se toma la versión básica, que ya incluye todas las extensiones necesarias para comenzar a funcionar.

```bash
sudo apt update
sudo apt upgrade
```

```bash
sudo apt install ros-humble-desktop
```

Haga source del entorno de ROS 2 para dejarlo precargado antes de correr cualquier nodo o comenzar a programar.

```bash
# Replace ".bash" with your shell if you're not using bash
# Possible values are: setup.bash, setup.sh, setup.zsh
source /opt/ros/humble/setup.bash
```

Compruebe el correcto funcionamiento de su instalación corriendo un nodo *talker* en una terminal y un nodo *listener* en otra diferente.

```bash
# Terminal 1
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp talker
```

```bash
# Terminal 2
source /opt/ros/humble/setup.bash
ros2 run demo_nodes_cpp listener
```

> [!IMPORTANT]
>
> Para desinstalar su versión de ROS 2 consulte la [documentación oficial](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html#uninstall).


## Moveit2
### Descripción
MoveIt 2 es una herramienta de planificación de movimiento de robots basada en ROS 2. Es una versión actualizada y compatible con ROS 2 del popular paquete MoveIt que existía previamente para ROS 1. MoveIt 2 ofrece un conjunto de funciones que permiten a los robots planificar y ejecutar movimientos de forma eficiente y segura. Esto incluye la planificación de trayectorias, el control de movimiento, la interacción con entornos de simulación y hardware, así como la integración con otros componentes de sistemas robóticos.

Las aplicaciones de MoveIt 2 abarcan una amplia gama de campos en robótica, incluyendo:

- Planificación de agarre y manipulación de objetos en entornos industriales y de investigación.
- Integración de planificación de movimiento con sistemas de navegación y mapeo para robots móviles.
- Control y planificación de movimientos seguros para robots que interactúan con humanos en entornos compartidos.
- Integración de robots en líneas de producción para tareas como ensamblaje, soldadura, paletización, etc.

MoveIt 2 sigue un esquema de versionado similar al de ROS 2, con nuevas versiones lanzadas periódicamente para incluir nuevas características, mejoras de rendimiento y correcciones de errores. Las versiones más recientes de MoveIt 2 están diseñadas para ser compatibles con las últimas versiones de ROS 2, lo que garantiza una integración sin problemas con otras herramientas y paquetes de ROS 2.


### Instalación rápida

En este proyecto se ha optado por instalar la versión de la rama `main`  del propio [repositorio de Moveit2](https://github.com/ros-planning/moveit2_tutorials/tree/main). No obstante, si se desea [instalar la versión propia para ROS2 Humble](https://moveit.picknik.ai/humble/doc/tutorials/getting_started/getting_started.html) se pueden seguir las instrucciones de la documentación oficial de igual modo.

**Ante cualquier duda, se recomienda siempre tomar como referencia principal la [documentación oficial](https://moveit.picknik.ai/main/index.html).**

![](https://moveit.ros.org/assets/images/blog_posts/2022_06_02_MoveItHumble_lowres.png)

Haga source de su instalación de ROS2. A continuación recuerde instalar el gestor de dependencias de python para ROS 2. 

```bash
source /opt/ros/humble/setup.bash
sudo apt install python3-rosdep
```
 Revise que tenga todos los paquetes de ROS 2 actualizados e instalados.
```bash
sudo rosdep init
rosdep update
sudo apt update
sudo apt dist-upgrade
```
Vuelva a instalar colcon en su versión `--mixin` para que así sea compatible con Moveit2. Recuerde también instalar el importador de herramientas vsctools en su versión de python para los nodos que utilicen este lenguaje.

```bash
sudo apt install python3-colcon-common-extensions
sudo apt install python3-colcon-mixin
colcon mixin add default https://raw.githubusercontent.com/colcon/colcon-mixin-repository/master/index.yaml
colcon mixin update default
```

```bash
sudo apt install python3-vcstool
```

Si quiere aprender a manejar el entorno de Moveit 2, puede descargar los tutoriales en su propio workspace.
```bash
mkdir -p ~/ws_moveit2/src
cd ~/ws_moveit2/src
git clone --branch humble https://github.com/ros-planning/moveit2_tutorials
vcs import < moveit2_tutorials/moveit2_tutorials.repos
```

Construya su espacio de compilación para el workspace creado utilizando colcon. **IMPORTANTE:** **Este paso puede tardar hasta más de 40 minutos dependiendo del ordenador.** Es posible que pueda dar errores si el equipo entra automáticamente en suspensión, por lo que se recomienda desactivar dicha configuración temporalmente.

```bash
sudo apt update && rosdep install -r --from-paths . --ignore-src --rosdistro $ROS_DISTRO -y
cd ~/ws_moveit2
colcon build --mixin release
```

Configure su espacio de trabajo para las compilaciones con colcon.
```bash
source ~/ws_moveit2/install/setup.bash
echo 'source ~/ws_moveit2/install/setup.bash' >> ~/.bashrc
```

## Controlador de UR para utilizr ROS 2
### Descripción
El controlador de UR (Universal Robots) para ROS 2 es un paquete que permite la integración de robots UR con el framework de ROS 2. Este controlador facilita la comunicación y control de los robots UR dentro de entornos basados en ROS 2.

Este es uno de los primeros controladores de manipuladores para ROS2. Algunas de las nuevas características están habilitadas por ROS2 e incluyen una disminución en la latencia, una mejora en la seguridad y una mayor flexibilidad en cuanto a la configuración del middleware. El paquete contiene archivos de lanzamiento para comenzar rápidamente a utilizar el controlador como una versión independiente o en combinación con MoveIt2.

Este controlador se desarrolla sobre la biblioteca [Universal_Robots_Client_Library](https://github.com/UniversalRobots/Universal_Robots_Client_Library) y admite algunas funcionalidades clave de los cobots, como: 
- Pausa en caso de parada de emergencia, parada de protección
- Ajuste automático de la velocidad para evitar violar la configuración de seguridad 
- Ajuste manual de la velocidad desde el panel de enseñanza. Además, el URCap externalControl hace posible incluir comportamientos de ROS2 en el programa del robot.

El controlador es compatible en toda la línea de robots UR, desde una carga útil de 3 kg hasta una carga útil de 16 kg, e incluye tanto la serie CB3 como la serie E.

El controlador se encuentra [disponible en su propio repositorio de GitHub](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver) y se indica que es compatible para varias versiones de ROS2 como [Humble](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/tree/humble), Foxy, Iron y Galactic.

### Instalación rápida

Como referencia principal, sigue la guía disponible en el repositorio del controlador. Para la solución de problemas de compatibilidad se recomienda consultar la [documentación oficial](https://docs.ros.org/en/ros2_packages/humble/api/ur_robot_driver/index.html).

![](https://repository-images.githubusercontent.com/308422324/6b17f91a-8c72-49bf-aa7b-2286b9d27c01)

Tal como dice la guía de instalación, recuerde consultar con cuenta con todos los requisitos previos solicitados por la [Universal_Robots_Client_Library](https://github.com/UniversalRobots/Universal_Robots_Client_Library#requirements), es decir, la librería en la que se basa el controlador y de la que implementa numerosas funcionalidades.

Cumpliendo los requisitos mínimos solicitados, se procede a instalar el controlador. 
```bash
sudo apt-get install ros-rolling-ur
```

A continuación, recuerde [configurar el robot siguiendo las indicaciones de la documentación oficial](https://docs.ros.org/en/ros2_packages/rolling/api/ur_robot_driver/installation/robot_setup.html) y arrancar el driver lanzando por la terminal un comando de la forma:
```bash
# Replace ur5e with one of ur3, ur3e, ur5, ur5e, ur10, ur10e, ur16e, ur20, ur30
# Replace the IP address with the IP address of your actual robot / URSim
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur5e robot_ip:=192.168.56.101
```