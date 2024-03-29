# Paquete data_logger

Este paquete de ROS 2 permite correr un proceso en segundo plano que toma datos directos del UR de forma constante. Los nodos definidos en este paquete se encuentran en la ruta `/workspace/ros_ur_driver/src/data_logger/data_logger/`. A continuación se definen los nodos que componen dicho paquete.

Este paquete depende de la conexión del robot al computador mediante movit2 y rviz, ya que se sirve de muchos de los tipos de mensajes y servicios proporcionados.

> [!IMPORTANT] IMPORTANTE
>
> Todos los nodos de este paquete guardan una copia del CSV resultado de su operación en la ruta dada por el argumento `ruta_guardado` y TAMBIÉN en la ruta `/workspace/ros_ur_driver/src/data_logger/results/`. Los archivos de esta ruta siguen una nomenclatura de la forma `YYYYMMdd__HHmm_datos_<nombre del nodo empleado>.csv`.

## joint_reader
Este nodo es un suscriptor que cuando se arranca puede tomar un número concreto de muestras y guardarlas en un fichero CSV. Este nodo está especializado para tomar datos de las articulaciones del robot en COORDENADAS ARTICULARES (posición, velocidad y par). Los parámetros principales que usa son:

* **n_muestras:** El número de muestras que se desea registrar. Por defecto se iniciará a 50.
* **ruta_guardado:** La ruta del archivo donde se desea guardar el CSV resultado. Por defecto será  ´~/Desktop/joints_data.csv`. 
 * **continuar:** Es un flag booleano que indica si se desea continua con la ejecución del nodo después de registrar las n_muestras. POr defecto se encuentra inicializado a False. En caso de inicializarse a True, el nodo continuará ejecutándose indicando la medida que toma y el número que le corresponde, pero NO LA AÑADIRÁ AL CSV DE SALIDA. Se indica el estado de ejecución del nodo al pasar el punto límite de muestras.
* **period:** Periodo de muestreo deseado en segundos. Por defecto se inicia a 1 segundo

Como ejemplo se va a correr una instancia que tome un total de 1000 muestras cada medio segundo.
```bash
ros2 run data_logger joint_reader --rosa-args -p n_muestras:=1000 -p period:=0.5
```


## digital_reader
Este nodo es un suscriptor que cuando se arranca puede tomar un número concreto de muestras y guardarlas en un fichero CSV. Este nodo está especializado para leer datos digitales. Los parámetros principales que usa son:
* **n_muestras:** El número de muestras que se desea registrar. Por defecto se iniciará a 50.
* **ruta_guardado:** La ruta del archivo donde se desea guardar el CSV resultado. Por defecto será  ´~/Desktop/datos_recopilados_digital.csv`. 
 * **continuar_:** Es un flag booleano que indica si se desea continua con la ejecución del nodo después de registrar las n_muestras. POr defecto se encuentra inicializado a False. En caso de inicializarse a True, el nodo continuará ejecutándose indicando la medida que toma y el número que le corresponde, pero NO LA AÑADIRÁ AL CSV DE SALIDA. Se indica el estado de ejecución del nodo al pasar el punto límite de muestras.
* **digital_output_pin:** Número del pin de salida digital del UR que se quiere leer por defecto se encuentra inicializado al 4. 
* **digital_input_pin:** Número del pin de entrada digital del UR que se quiere leer por defecto se encuentra inicializado al 4. 
* **io:** Para indicar si en la instacia del nodo se desea rastrear entradas o salidas. Por defecto se encuentra inicializado para una salida digital. Las palabras clave son input/output.
* **freq:** Frecuencia de muestreo deseada en Hz. Por defecto se inicia a 1 Hz.

Como ejemplo de uso se van a tomar 500 muestras de la entrada digital 6 a una frecuencia de 50 HZ. 

```bash
ros2 run data_logger digital_reader --ros-args -p n_muestras:=500 -p io:='input' -p digital_input_pin:=6 -p freq:=50 
```

## analog_reader
Este nodo es un suscriptor que cuando se arranca puede tomar un número concreto de muestras y guardarlas en un fichero CSV. Este nodo está especializado para tomar datos analógicos. Los parámetros principales que usa son:

* **n_muestras:** El número de muestras que se desea registrar. Por defecto se iniciará a 50.
* **ruta_guardado:** La ruta del archivo donde se desea guardar el CSV resultado. Por defecto será `~/Desktop/datos_recopilados_analog.csv`.
* **continuar_: **Es un flag booleano que indica si se desea continua con la ejecución del nodo después de registrar las n_muestras. POr defecto se encuentra inicializado a False. En caso de inicializarse a True, el nodo continuará ejecutándose indicando la medida que toma y el número que le corresponde, pero NO LA AÑADIRÁ AL CSV DE SALIDA. Se indica el estado de ejecución del nodo al pasar el punto límite de muestras.
* **analog_output_pin:** Número del pin de salida analógico del UR que se quiere leer por defecto se encuentra inicializado al 0. 
 * **analog_input_pin:**Número del pin de entrada analógico del UR que se quiere leer por defecto se encuentra inicializado al 0. 
 * **io:** Para indicar si en la instacia del nodo se desea rastrear entradas o salidas. Por defecto se encuentra inicializado para una salida analógica. Las palabras clave son input/output.
* **freq:** Frecuencia de muestreo deseada en Hz. Por defecto se incia a 1 Hz.

Como ejemplo de uso se van a tomar 300 muestras de la salida analógica 2 a una frecuencia de 100 HZ. 

```bash
ros2 run data_logger analog_reader --ros-args -p n_muestras:=500 -p io:='output' -p analog_output_pin:=2 -p freq:=100 
```


## super_logger
Este nodo puede registrar:

* Coordenadas articulares (posición, velocidad y esfuerzo en N-m)
* Valor de las entradas/salidas digitales deseadas
* Valor de las entradas/salidas analógicas deseadas
 Recordar que por defecto sólo se registra UNA salida digital y otra analógica, en caso de necesitar otra salida, se debe modificar el parámetro del nodo necesario para ello. 

Los parámetros de entrada del nodo son:

* **n_muestras:** El número de muestras que se desea registrar. Por defecto se iniciará a 50.
 * **ruta_guardado:** La ruta del archivo donde se desea guardar el CSV resultado. Por defecto será '~/Desktop/datos_super_logger.csv'. 
* **continuar_:** Es un flag booleano que indica si se desea continua con la ejecución del nodo después de registrar las n_muestras. POr defecto se encuentra inicializado a False. En caso de inicializarse a True, el nodo continuará ejecutándose indicando la medida que toma y el número que le corresponde, pero NO LA AÑADIRÁ AL CSV DE SALIDA. Se indica el estado de ejecución del nodo al pasar el punto límite de muestras.
 * **digital_output_pin:** Número del pin de salida digital del UR que se quiere leer por defecto se encuentra inicializado al 4. 
 * **digital_input_pin:** Número del pin de entrada digital del UR que se quiere leer por defecto se encuentra inicializado al 4. 
 * **analog_output_pin:** Número del pin de salida analógico del UR que se quiere leer por defecto se encuentra inicializado al 0. 
 * **analog_input_pin:**Número del pin de entrada analógico del UR que se quiere leer por defecto se encuentra inicializado al 0. 
 * **io:** Para indicar si en la instacia del nodo se desea rastrear entradas o salidas. Por defecto se encuentra inicializado para una salida digital. Las palabras clave son input/output.
* **freq:**Frecuencia de muestreo deseada en Hz. Por defecto se incia a 1 Hz.

Como ejemplo se va activar el super_logger para que tome 10 muestras a una frecuencia de 50 Hz y las guarde en un archivo del directorio home llamado ejemplo.csv

```bash
ros2 run data_logger super_logger --ros-args -p n_muestras:=10 -p freq:=50 -p ruta_guardado:='~/ejemplo.csv'
```