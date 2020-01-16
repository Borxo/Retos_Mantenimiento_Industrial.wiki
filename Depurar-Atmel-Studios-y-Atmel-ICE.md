# Depurar Arduino (Microcontroladores Atmel) con Atmel- ICE
## Introducción
En Arduino, cuando se quiere ver si un programa no funciona o cuales son los valores que tiene una variable, debemos recurrir a la función Serial.print(); para sacar por el terminal dichos valores. 
Con la herramienta Atmel-ICE se realiza de una manera mucho más sencilla y rápida, solo que se debe realizar unas pequeñas modificaciones en las tarjetas de Arduino, tanto a nivel de hardware como de software. 

# Interfaz JTAG 
## Arquitectura JTAG
JTAG (Join Test Action Group), se trata de un bus de datos que se estandarizo en 1990, se creo para testear distintos integrados en una misma placa Impresa. En la actualidad se utiliza como sistema depuración de aplicaciones embebidas como serían las FPGA’s y microcontroladores. 

![](https://github.com/Borxo/Retos_Mantenimiento_Industrial/blob/master/Control_huella/Imagenes/JTAG_Principal_Mesa%20de%20trabajo%201.png)

## IEE Std 1149.1 
Se tata de un protocolo y el desarrollo de la arquitectura boundary-scan, donde participaron más de 200 empresas de la electrónica del momento, como IBM o Texas Instrument. Este estándar fue una revolución en la electrónica, ya que estandarizar y bajaría los costes de producción y desarrollo de productos.
## Boundary Scan Archicture 
La implementación y el desarrollo del IEEE Std 1149.1 (Tecnología JTAG) en la industria es la creación de componentes de montaje superficial, como los BGA, ya que dificultaba mucho realizar mediciones o pruebas del funcionamiento de la PCB. En los comienzos se colocaba un registro que funcionaba como Buffer de los pines y se medida se comprobaba los datos que pasaban por él, detectando así los posibles errores que hubiera en la placa, de cierta manera se ha utilizado el mismo concepto para utilización del procedimiento que se está explicando.

Aunque esta tecnología necesite unos registros Latch de más, tiene una gran ventaja que es la lectura de varios pines del integrado sin tener que hacerlo de una manera física. 

Celda lógica Boundary Scan 
Cuando está el integrado funciona normal, las señales entran y salen libremente, pasando totalmente de las celdas BSC. Pero cuando esta activado el JTAG, se puede leer y escribir cada pin a través de la celda  BSC, ya que estas están conectadas unas a otras. Esto permite saber si las conexiones entre pines se han realizado correctamente.

![](https://github.com/Borxo/Retos_Matenimiento_Industrial/blob/master/Control_huella/Imagenes/Boundary%20Scan%20Archicture_Mesa%20de%20trabajo%201.png)

Una celda lógica Boundary Scan, se componen de dos multiplexores y dos Flip-Flop. 

![](https://github.com/Borxo/Retos_Mantenimiento_Industrial/blob/master/Control_huella/Imagenes/Celda%20Principal_Mesa%20de%20trabajo%201.png)

Como se puede observar en el esquema anterior existen dos caminos diferenciados y el poder que elegir el tipo de señal que sale por el pin de salida, es el último multiplexor del circuito. 
En el caso que el multiplexor elija la opción “0”, la señal de la entrada (NDI) pasa directamente al pin salida (NDO) se trata del modo normal del integrado. 

**Recorrido NDI a NDO** 
![](https://github.com/Borxo/Retos_Matenimiento_Industrial/blob/master/Control_huella/Imagenes/Celda_Normal_Mesa%20de%20trabajo%201.png)

**Recorrido NDI a TDO** 
![](https://github.com/Borxo/Retos_Matenimiento_Industrial/blob/master/Control_huella/Imagenes/Celda_NDI%20a%20TDO_Mesa%20de%20trabajo%201.png)

Pero cuando se utiliza el JTAG, el ultimo multiplexor elige el segundo camino “1”.  El primer multiplexor permite elegir los datos que vienen del circuito o datos que el usuario quiere poner para probar el circuito (TDI), esta información pasa al primer Flip-Flop, que almacena los datos a través de una señal de reloj, estos datos luego son pasados a dos sitios uno a la salida de datos del JTAG (TDO) y otra a la entrada del segundo Flip-Flop, que cargara esa información en el a través de otra señal de reloj y esa información saldrá por el pin de salida (NDO). 

**Recorrido TDI a TDO** 
![](https://github.com/Borxo/Retos_Matenimiento_Industrial/blob/master/Control_huella/Imagenes/Celda_TDI%20a%20TDO_Mesa%20de%20trabajo%201_Mesa%20de%20trabajo%201.png)

**Recorrido TDI a TDO y NDO**
![](https://github.com/Borxo/Retos_Matenimiento_Industrial/blob/master/Control_huella/Imagenes/Celda_TDI%20a%20TDO%20y%20NDO_Mesa%20de%20trabajo%201_Mesa%20de%20trabajo%201_Mesa%20de%20trabajo%201.png)

## Registros 
### Registro de instrucciones 

Es el encargado de suministrar instrucciones, requeridas para acceder a un determinado registro de datos, las instrucciones suministrar pueden ser direcciones o señales de control necesarias para el buen funcionamiento. Este registro es gobernando por el controlador TAP, el cual manda señales de control como Reset, escritura, carga y señal de reloj CLOCKIR que afectan a dicho registro. La información entra por el pin TDI, para poder escribir dichos datos en el registro se debe iniciar registro de desplazamiento, para ello controlador TAP manda la señal SHIFTIR, haciendo que se empiece a escribir dicho registro cuando llega un falco a nivel alto de la señal de reloj. 

Antes de ser enviados por el TDO, el controlador TAP, manda la señal de control UPDATEIR, haciendo que un latch en el registro de instrucciones a otro Latch donde se mantendrá la instrucción hasta que se vuelva a reescribir dicho registro. 

![](https://github.com/Borxo/Retos_Mantenimiento_Industrial/blob/master/Control_huella/Imagenes/REgistro%20instruciones_2_Mesa%20de%20trabajo%201.png)

### Instrucciones IEEE Std 1149.1


Como se ha comentado anteriormente el registro de instrucciones es el encargado de suministrar las distintas instrucciones, estas instrucciones están definidas por el estándar, donde existen 3 instrucciones básicas y dependiendo de lo complejo que sea el sistema pueda llevar instrucciones. 

**Instrucción BYPASS** : Se aplica al registro derivación (Bypass register), el cual se trata de un registro de un bit que recoge la señal de entrada y la pasa a la los datos de salida TDO, sin afectar en ningún momento al circuito integrado. 

**Instrucción EXTEST**:  Sirve para comprobar interconexiones entre distintos integrados. Para ello se realiza un barrido de las celdas como si fueran un registro de desplazamiento de los datos hasta llegar al pin que se encuentra interconectado, esa información realiza dicho barrido igual por sus celdas hasta llegar a la salida. 

**Instrucción SAMPLE /PRELOAD** :  Cuando se ejecuta esta instrucción el integrado se debe comportar de manera normal y solo afecta a que el sistema de escaneo puede acceder a las distintas celdas para realizar una lectura o escritura de la misma. En esta instrucción se utiliza la lógica interna del integrado para transportar la información del pin TDI al TDO. 

Existen otro tipo de instrucciones como IDCODE, que sirve para tener acceso al registro de identificación del dispositivo o HIGHZ que sirve para poner las salidas del integrado en alta impedancia. 

### Registros de datos 
Al contrario de los registros de instrucciones, mínimo se encontrarán en todos los sistemas 2 registros pudiendo encontrar unos cuantos más. Los dos necesarios son “boundary-Scan register” y el otro “bypass register”. El primer registro ya se hablado de él, se trata del anillo de las celdas BSC que están vinculadas con los pines y el segundo permite omitir un dispositivo sobre los cuales no se realiza dichas acciones. 

![](https://github.com/Borxo/Retos_Matenimiento_Industrial/blob/master/Control_huella/Imagenes/Registro%20datos_Mesa%20de%20trabajo%201.png)

Existen otros registros que son opcionales, como Registro de identificación que indica el nombre y número del dispositivo, por último 3 registros vacíos, que podrá definir el usuario a su antojo. El registro de instrucciones proporciona la dirección del registro de datos que se debe acceder para después escribir en el registro de datos. Para ello el controlador TAP, manda la señal SHITDR para iniciar el registro de desplazamiento para la escritura del registro y al igual que en el registro anterior en este también llega una señal de reloj por la entrada CLOCKDR.

## Controlador TAP 

 Es el encargado de que el sistema JTAG funcione, este esta controlado por el reloj de pruebas TCK y la elección de modos TMS. A través de estas dos entradas el controlador TAP determina los pasos que debe seguir, si tiene que ir al registro de instrucciones o al de datos. 

 ![](https://github.com/Borxo/Retos_Matenimiento_Industrial/blob/master/Control_huella/Imagenes/Control%20TAP_Mesa%20de%20trabajo%201.png)

 Su funcionamiento se basa en una maquina de estados finito mealy.

 ![](https://github.com/Borxo/Retos_Matenimiento_Industrial/blob/master/Control_huella/Imagenes/Maquina%20estados_Mesa%20de%20trabajo%201.png)

 Cuando se enciende el circuito, el sistema se encuentra en el primer estado “Test-Logic-Reset”, el pin TMS se encuentra a nivel alto, por lo que se mantendrá en este estado a que llegue en el TMS un nivel bajo en este estado se mantendrá mínimo unos 5 ciclos de reloj, hasta el siguiente estado. Cuando TMS llega un “0”, se pasa al siguiente estado “Run-Test-Idle”, este estado es donde se encuentra el sistema cuando el integrado funciona de modo normal, saldrá de el cuándo TMS llegue un “1”. 
 
Los siguientes estados “Select-DR-Scan” y “Select-IR-Scan”, son los estados iniciales para acceder a los registros, ya sea al de datos o al de instrucciones respectivamente. Cuando se comienza dicho sistema la entrada TMS se mantiene a nivel alto hasta pasar al estado “Select-IR-Scan”, para pasar al estado que capturara los datos del registro de instrucciones “Capture -DR y se procederá cargar los datos en el registro de desplazamiento “Shift-IR” cuando llegue al TMS un “1” habrá acabado la recepción de los datos y pasara al siguiente estado “Exit1-IR” que procede estabilizar los datos recogidos y proceder a cargarlos en el registro apropiado con el estado “Update-IR”. 

A continuación se viaja a estado “Select-DR-Scan”, cuando se mantenga en ese estado se pasara TMS a nivel bajo, para pasar al estado de “Capture-DR” para recoger la información pertinente, estos datos serán recogidos por el registro de desplazamiento, cuando acabe la transmisión de los datos, se pasara al siguiente estado “Exit1-DR” que estabilizara los datos y después se cargaran en el registro correspondiente en el estado “Update-DR”. Cuando este acabe volverá al estado “Run-Test-Idle”.

# Material 

## Atmel- ICE 
Se trata de una herramienta de desarrollo para depurar y programas microcontroladores SAM y AVR.

 ![](https://github.com/Borxo/Retos_Matenimiento_Industrial/blob/master/Control_huella/Imagenes/F8112283-01.jpg)

### Características del Atmel -ICE  

1. Depuración completa con Atmel Studio. 
2. Admite todos los puntos de interrupción por hardware integrados en el microcontrolador. 
3. Hasta 128 puntos de ruptura por software. 
4. Voltaje entre 1,62V a  5,5V.
5. Interfaces admitidas: 
    * Programación y depuración en chip de todas las MCU AVR de 32 bits en las interfaces JTAG y aWire.
    * Programación y depuración en chip de todos los dispositivos de la familia AVR XMEGA en las interfaces de 2 hilos JTAG y PDI.
    * Programación y depuración JTAG y SPI de todas las MCU AVR de 8 bits con soporte OCD en interfaces JTAG o debugWIRE.
    * Programación y depuración de todas las MCU basadas en SAM ARM Cortex-M en las interfaces SWD y JTAG.
    * Programación de todas las MCU tinyAVR de 8 bits con soporte para la interfaz TPI.
    * Programación y depuración de todas las MCU AVR de 8 bits con UPDI.

### Hardware 
Para conectar el Atmel-ICE a dicho pines, se debe utilizar un cable de 10 salidas, ya que el conector que viene con el Atmel-ICE Basic Kit, solo tiene el conector de 6 pines para conectarlo a la interfaz ICSP. 

Para ello microchip ofrece dos sistemas que se pueden adquirir, uno se trata de un cable “pulpo”, el cual, se compone de los diez cables en pines hembra de 2.54mm y otro es una PCB que sirve como adaptador de diversas clavijas. 

* 10 Pines para JTAG/SWD 
* 20 Pines para SAM JTAG/SWD
* 6 Pines prar SPI/debugWire/aWire/PDI. 

Su funcionamiento es muy sencillo ya que se utiliza el cable de 6 pines, que viene con el Atmel-ICE basic Kit, se conecta a la placa el conector que se encuentra en el medio del cable, el cual, si lleva cableado los 10 pines. 

![](https://github.com/Borxo/Retos_Mantenimiento_Industrial/blob/master/Control_huella/Imagenes/GUID-528286FD-BEDF-4912-B253-E5E09C0F3D87-low.jpg)

## Atmel Studios 

Se trata de una plataforma de desarrollo integrada (IDP), para el desarrollo y depuración de aplicación para microcontroladores AVR y SAM.  Admite la programación tanta en C/ C++ o en lenguaje ensamblador.

# Depuración Atmel Studios y Atmel-ICE

## Configuración Fusibles

Antes de poder programar y depurar el microcontrolador, se debe configurar para que permita utilizar el estándar JTAG.

En primer lugar, se conectará el Atmel- ICE al ordenador por medio de un puerto USB, por otro lado, se conectará el cable al puerto AVR del Atmel-ICE, con la clavija de 6 entradas se conectará al puerto ICSP del Arduino mega 2560.
(Imagen del arduino con el cable)

![](https://github.com/Borxo/Retos_Mantenimiento_Industrial/blob/master/Control_huella/Imagenes/atmel-ice-mega-icsp.jpg)

>>**¡ATENCIÓN!** El conector de 6 Pines del cable Atmel-ICE se debe conectar con la muesca apuntado hacia dentro del Arduino, es decir, hacia el integrado. Como observación para depurar con Arduino uno se deberá colocar el cable de la misma manera, pero en el Arduino nano de colocarse de manera contraria

Por último, se deberá alimentar el Arduino, ya sea por medio de Jack o del USB, es recomendable conectarle a un puerto USB del ordenador, ya que después nos permitirá utilizarle para el puerto serie.

Cuando se tiene todo conectado, se abrirá el programa Atmel Studios y se seleccionará en el menú “Tools” la opción Device Programing. Se abrirá una nueva ventana, en la opción de Tool se seleccionará el Atmel-ICE, en Device se elegirá el microcontrolador del Arduino Mega, en este caso ATmega 2560 y por último en la Interface se elegirá ISP. Cuando este todo configurado se dará al botón Apply, seguidamente en la opción Device signature se pulsará el botón read, si todo va bien se verá una dirección de memoria en hexadecimal y el voltaje con el que esta alimentado el Arduino.
 
![](https://github.com/Borxo/Retos_Matenimiento_Industrial/blob/master/Control_huella/Imagenes/1.PNG)

A continuación, se pasa a la opción Fuses donde seleccionaran las siguientes opciones: 

* HIGH.OCDEN
* HIGH.JATGEN
* HIGH.SPIEN
* HIGH.WDTON
* HIGH.EESAVE
* HIGH.BOOTRST 

![](https://github.com/Borxo/Retos_Matenimiento_Industrial/blob/master/Control_huella/Imagenes/2.PNG)

Las demás opciones se dejarán como se encuentran, se pulsa el botón Program para cargar al microcontrolador la configuración. Con esto ya se podrá utilizar el Atmel-ICE con el Arduino Mega 2600 por medio de la interfaz JTAG. 

## JTAG en ATmega2560

El microcontrolador ATmega 2560, cuenta con una interfaz JTAG, la cual no se contempla en la placa del Arduino Mega, pero se pueden acceder a dichos pines a través del Puerto F del microcontrolador, que corresponden a los pines analógicos del A0 al A7 del Arduino.
Estos pines quedan inutilizados ya que se van a utilizar para este propósito. 

### Pinout 
![](https://github.com/Borxo/Retos_Mantenimiento_Industrial/blob/master/Control_huella/Imagenes/Pin%20Out%20Cable_Mesa%20de%20trabajo%201.png)
![](https://github.com/Borxo/Retos_Mantenimiento_Industrial/blob/master/Control_huella/Imagenes/tablas_pines.png)

* **TCK** : Señal de reloj.
* **TMS** : Señal de control. 
* **TDI** : Entrada de datos.
* **TDO** : Salida de datos.
* **TRST** : Señal de Reset control TAP del JTAG (Solo con AVR).
* **SRST** : Selak de reset. 
* **VCC** : Voltaje de referencia (3mA en debugWire y 1m en el resto).
* **GND** : Tierra.

### Registro Puerto F 
![](https://github.com/Borxo/Retos_Mantenimiento_Industrial/blob/master/Control_huella/Imagenes/Registro_PORTF-01.png)
**PORTF7 (TDI,AC7 (Entrada de datos o ADC))**
*  Si la interfaz JTAG esta deshabilitada, podrá funcionar como un canal 7 del convertidor Analógico digital. 
* Si la interfaz JTAG esta habilitada, funcionara como la entrada de datos de la interfaz, ya sea para instrucciones para los registros o datos. 

**PORTF6 (TDO, AC6 (Entrada de datos o ADC))**
*  Si la interfaz JTAG esta deshabilitada, podrá funcionar como un canal 6 del convertidor Analógico digital. 
* Si la interfaz JTAG está habilitada, funcionara como la salida de datos de la interfaz, ya sea para instrucciones para los registros o datos. Como característica especial, este pin tiene conectado un buffer de tres estados.  

**PORTF5 (TMS, ADC5 (Entrada de datos o ADC))**
*  Si la interfaz JTAG esta deshabilitada, podrá funcionar como un canal 5 del convertidor Analógico digital. 
* Si la interfaz JTAG esta habilitada, es el pin que controla maquina de estados del TAP.  

**PORTF4 (TCK, ADC4 (Entrada de datos o ADC))**
*  Si la interfaz JTAG esta deshabilitada, podrá funcionar como un canal 4 del convertidor Analógico digital 
* Si la interfaz JTAG está habilitada, enviara por este pin el reloj, ya que se trata de una conexión síncrona

**PROTF<3:0> (ADC<3:0> (ADC))**
* Solo funcionan como canal del convertidor analógico digital. 
## Conexión Atmel-ICE y Arduino Mega 2560 
Como se ha comentado anteriormente, para realizar el debug y la programación con el Atme-ICE en Arduino Mega se debe realizar por medio unos conectores especiales. En este caso se utilizará la PCB que facilita la empresa Microchip. Donde se cablera con el Atmel-ICE por medio del cable de 10 pines y después el conector 10 grande se cableará al Arduino Mega, por medio de los pines, comentados en el apartado anterior. 
![](https://github.com/Borxo/Retos_Mantenimiento_Industrial/blob/master/Control_huella/Imagenes/GUID-AF0F8996-C240-4F5F-8C78-0221BD389154-low.png)