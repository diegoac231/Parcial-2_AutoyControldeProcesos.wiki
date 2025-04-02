
# Documentación del Sistema de Automatización para Máquina de Café

## Café & Máquinas S.A.

## Índice
1. [Introducción y Objetivos](#introducción-y-objetivos)
2. [Diseño del Sistema](#diseño-del-sistema)
   - [Requisitos del Sistema](#requisitos-del-sistema)
   - [Restricciones de Diseño](#restricciones-de-diseño)

3. [Desarrollo e Implementación](#desarrollo-e-implementación)
   - [Implementación en CODESYS](#implementación-en-CODESYS)
   - [Diagrama de Actividades](#diagrama-de-actividades)
   - [Variables del Sistema](#variables-del-sistema)
   - [Programación LADDER](#programación-ladder)
   - [Interfaz HMI](#interfaz-hmi)
   - [Implementación en OpenPLC](#implementación-en-OpenPLC)
4. [Validación del Sistema](#validación-del-sistema)
   - [Pruebas de Simulación](#pruebas-de-simulación)
6. [Prototipado](#prototipado)
5. [Distribución de Roles y Actividades](#distribución-de-roles-y-actividades)
7. [Conclusiones](#conclusiones)
8. [Referencias](#referencias)

## Introducción y Objetivos

La empresa **Café & Máquinas S.A.** se dedica a la fabricación y comercialización de máquinas industriales de café en el municipio de Chía y sus alrededores. Para aumentar su producción y competir en el mercado nacional durante el trienio 2025-2027, ha decidido desarrollar una máquina dispensadora de café automatizada.

Este proyecto busca automatizar una máquina de café manual, incorporando un sistema dispensador automático de vasos y un mecanismo de registro que contabilice la cantidad de vasos de 6 oz dispensados diariamente.

### Objetivos específicos
- Automatizar el proceso de preparación de café utilizando PLC.
- Implementar una interfaz HMI para controlar el proceso.
- Incorporar un sistema de conteo de vasos dispensados.
- Desarrollar un sistema de monitoreo en tiempo real de estados, sensores y actuadores.

## Diseño del Sistema

### Requisitos del Sistema

Los principales requisitos del sistema son:

- **Automatización con PLC:** Control de dispensación de café molido, agua caliente, agitador y café preparado.
- **Control de operación:** Botones START/STOP, parada de emergencia e indicadores luminosos.
- **Interfaz HMI:** Visualización de estados, animaciones de proceso y contador de vasos dispensados.

### Restricciones de Diseño

### Requisitos del Sistema de Automatización para Máquina de Café (ISO/IEC/IEEE 29148:2018)

## Requisitos Funcionales

| ID | Descripción | Prioridad | Viabilidad Técnica | Impacto |
|----|-------------|-----------|-------------------|---------|
| RF-01 | Control del proceso de dispensación | Alta | Alta | Alto - Funcionalidad central del sistema |
| RF-01.1 | El sistema DEBE controlar la dispensación de café molido mediante una válvula controlada. | Alta | Alta - Tecnología estándar en automatización | Alto - Componente crítico del proceso |
| RF-01.2 | El sistema DEBE controlar la dispensación de agua caliente mediante una válvula controlada. | Alta | Alta - Tecnología estándar en automatización | Alto - Componente crítico del proceso |
| RF-01.3 | El sistema DEBE activar de forma temporizada el agitador para realizar la mezcla. | Alta | Alta - Implementable con temporizadores estándar | Alto - Necesario para la calidad del producto |
| RF-01.4 | El sistema DEBE controlar la dispensación del café preparado al vaso. | Alta | Alta - Tecnología estándar en automatización | Alto - Componente crítico del proceso |
| RF-01.5 | El sistema DEBE controlar la dispensación automática de vasos. | Alta | Media - Requiere mecanismo específico | Alto - Diferenciador de la nueva versión automatizada |
| RF-02 | Control de operación | Alta | Alta | Alto - Operación básica del sistema |
| RF-02.1 | El sistema DEBE proporcionar un botón de START para iniciar el proceso. | Alta | Alta - Implementación sencilla | Alto - Interacción básica con el usuario |
| RF-02.2 | El sistema DEBE proporcionar un botón de STOP para detener inmediatamente el proceso. | Alta | Alta - Implementación sencilla | Alto - Crítico para seguridad |
| RF-02.3 | El sistema DEBE incluir un sistema de parada de emergencia para detener todas las operaciones. | Alta | Alta - Componente estándar de seguridad | Alto - Cumplimiento de normativas de seguridad |
| RF-02.4 | El sistema DEBE incluir indicadores luminosos que muestren el estado del proceso. | Media | Alta - Componentes de bajo costo | Medio - Mejora la experiencia del operador |
| RF-03 | Contabilización | Media | Alta | Medio - Función administrativa |
| RF-03.1 | El sistema DEBE contabilizar automáticamente el número de vasos de café de 6 oz dispensados diariamente. | Media | Alta - Implementable con contador estándar | Medio - Permite monitoreo de producción |
| RF-03.2 | El sistema DEBE almacenar y mostrar este conteo para su consulta. | Media | Alta - Implementable en HMI | Medio - Facilita control de inventario |
| RF-04 | Interfaz HMI | Alta | Alta | Alto - Principal punto de interacción del usuario |
| RF-04.1 | El sistema DEBE visualizar en tiempo real el estado de cada etapa del proceso. | Alta | Alta - Funcionalidad básica de CODESYS | Alto - Facilita supervisión del proceso |
| RF-04.2 | El sistema DEBE mostrar animaciones que representen la dinámica del proceso. | Media | Media - Requiere diseño gráfico | Medio - Mejora comprensión del proceso |
| RF-04.3 | El sistema DEBE presentar indicadores del estado de sensores y actuadores. | Alta | Alta - Funcionalidad básica de CODESYS | Alto - Facilita diagnóstico y mantenimiento |
| RF-04.4 | El sistema DEBE permitir al operador iniciar y detener el proceso desde la interfaz. | Alta | Alta - Funcionalidad básica de CODESYS | Alto - Operación básica del sistema |
| RF-04.5 | El sistema DEBE mostrar el contador de vasos dispensados. | Media | Alta - Implementación sencilla | Medio - Información administrativa |

## Requisitos No Funcionales

| ID | Descripción | Prioridad | Viabilidad Técnica | Impacto |
|----|-------------|-----------|-------------------|---------|
| RNF-01 | Tiempos de operación | Alta | Alta | Alto - Afecta calidad del producto |
| RNF-01.1 | Los tiempos de cada etapa del proceso DEBEN ser parametrizables. | Alta | Alta - Característica estándar en PLCs | Alto - Facilita ajustes y calibración |
| RNF-01.2 | El tiempo de mezclado DEBE ser configurable y establecido inicialmente en 6 segundos. | Alta | Alta - Implementable con temporizadores | Alto - Afecta calidad del producto final |
| RNF-01.3 | El tiempo para las demás operaciones DEBE ser configurable y establecido inicialmente en 5 segundos. | Alta | Alta - Implementable con temporizadores | Alto - Optimiza el proceso productivo |
| RNF-02 | Seguridad | Alta | Alta | Alto - Protección del sistema y operarios |
| RNF-02.1 | El sistema DEBE detener inmediatamente todas las operaciones cuando se presione el botón STOP. | Alta | Alta - Implementación estándar en seguridad | Alto - Cumplimiento normativo de seguridad |
| RNF-02.2 | El sistema DEBE incorporar enclavamientos de seguridad para verificar el estado de los sensores antes de activar actuadores. | Alta | Alta - Práctica común en automatización | Alto - Previene daños en equipos |
| RNF-02.3 | El sistema DEBE indicar mediante señales visuales cualquier anomalía en el proceso. | Media | Alta - Implementación sencilla | Medio - Facilita diagnóstico rápido |
| RNF-03 | Usabilidad | Media | Media | Medio - Afecta adopción por usuarios |
| RNF-03.1 | La interfaz HMI DEBE ser intuitiva y fácil de usar para operadores sin conocimientos técnicos avanzados. | Media | Media - Requiere diseño centrado en usuario | Alto - Facilita adopción y reduce errores |
| RNF-03.2 | Los controles DEBEN estar claramente etiquetados y ser accesibles. | Media | Alta - Implementación sencilla | Medio - Mejora experiencia de usuario |
| RNF-03.3 | Las animaciones DEBEN representar visualmente el proceso real para facilitar la comprensión del operador. | Media | Media - Requiere diseño gráfico específico | Medio - Mejora comprensión del sistema |
| RNF-04 | Conformidad con estándares | Alta | Alta | Alto - Cumplimiento normativo |
| RNF-04.1 | La programación del PLC DEBE cumplir con el estándar IEC 61131-3 para programación en lenguaje LADDER. | Alta | Alta - Estándar soportado por las herramientas | Alto - Asegura compatibilidad y mantenibilidad |
| RNF-04.2 | El diseño de la interfaz HMI DEBE cumplir con los estándares ISA-101. | Media | Media - Requiere conocimiento específico | Medio - Mejora calidad de interfaz |
| RNF-05 | Implementación | Alta | Alta | Alto - Viabilidad general del proyecto |
| RNF-05.1 | El sistema DEBE ser implementado utilizando CODESYS para el desarrollo de la interfaz HMI y la programación LADDER. | Alta | Alta - Herramienta disponible y documentada | Alto - Plataforma base del desarrollo |
| RNF-05.2 | El prototipo físico DEBE utilizar plataformas compatibles con OpenPLC para la lectura de sensores reales y el control de actuadores reales. | Alta | Media - Requiere hardware específico | Alto - Necesario para validación real |
| RNF-05.3 | El sistema DEBE seguir una aproximación de proceso controlado por tiempo en CODESYS y una aproximación de proceso controlado por sensores en OpenPLC. | Alta | Alta - Metodologías estándar | Alto - Define arquitectura del sistema |
| RNF-06 | Mantenibilidad | Media | Alta | Medio - Afecta ciclo de vida del sistema |
| RNF-06.1 | El código DEBE estar documentado para facilitar su mantenimiento y modificaciones futuras. | Media | Alta - Práctica estándar de desarrollo | Alto - Facilita soporte a largo plazo |
| RNF-06.2 | Las variables del sistema DEBEN estar claramente identificadas con nombres descriptivos y atributos definidos. | Media | Alta - Práctica estándar de desarrollo | Medio - Mejora mantenibilidad del código |

## Desarrollo e Implementación

### Implementación en CODESYS

### Diagrama de Actividades

![Screenshot 2025-04-01 180003](https://github.com/user-attachments/assets/6fa5fba1-4629-40c3-9916-b3f2d912221b)

### Variables del Sistema

Las variables utilizadas en el sistema están configuradas según el siguiente esquema:

![Screenshot 2025-04-01 175945](https://github.com/user-attachments/assets/78633ff4-8468-4396-bbb8-6c736375f2ad)

Entradas digitales (Inputs):

```plaintext
INPUT0 [Input] BOOL: Botón de inicio (START)
INPUT1 [Input] BOOL: Sensor de café molido
INPUT2 [Input] BOOL: Sensor de agua caliente
INPUT3 [Input] BOOL: Sensor de cantidad de café
INPUT4 [Input] BOOL: Sensor de cantidad de agua
INPUT5 [Input] BOOL: Sensor de vaso
INPUT6 [Input] BOOL: Sensor de cilindro hacia adelante
```

Salidas digitales (Outputs):

```plaintext
OUTPUT0 [Output] BOOL: Válvula de café
OUTPUT1 [Output] BOOL: Válvula de cantidad de café
OUTPUT2 [Output] BOOL: Válvula de agua
OUTPUT3 [Output] BOOL: Mezclador
OUTPUT4 [Output] BOOL: Solenoide del cilindro
OUTPUT5 [Output] BOOL: Válvula de café preparado
OUTPUT6 [Output] BOOL: Dispensador automático de vasos
```

Temporizadores:

```
DT1_CV, DT2_MV, DT3_WV, DT4_MIXER, DT5_Cup, DT6_Cont, DT7_Dispose, DT8_F: TON
Tiempos configurados: T#5S (5 segundos) para la mayoría de operaciones, T#6S (6 segundos) para el mezclado
```

Contadores:

```
CTU_1: CTU (contador ascendente) para registrar la cantidad de cafés dispensados
CUENTA: WORD para almacenar el valor actual del contador
PV: WORD para el valor preestablecido del contador
```

### Código 

```plc
VAR_GLOBAL
    START: BOOL;
    STOP: BOOL;
    INPUT1, INPUT2, INPUT3, INPUT4, INPUT5, INPUT6: BOOL;
    OUTPUT0, OUTPUT1, OUTPUT2, OUTPUT3, OUTPUT4, OUTPUT5, OUTPUT6: BOOL;
    DT1_CV, DT2_MV, DT3_WV, DT4_MIXER, DT5_Cup, DT6_Cont, DT7_Dispose, DT8_F: TON;
    CTU_1: CTU;
    RESET: BOOL;
    CUENTA, PV: WORD;
END_VAR
```

### Programación LADDER

La programación LADDER del sistema está organizada en las siguientes secciones principales:

1. Sección de Inicialización (Rungs 1-3)

* Rung 1: Control principal mediante START/STOP, sensores INPUT1 e INPUT2 para activar la secuencia principal
* Rung 2: Timer DT10_CV para el control del dispensador de vasos (OUTPUT0)
* Rung 3: Timer DT1_CV para detección del vaso mediante el sensor INPUT3

2.  Sección de Dispensación de Café Molido (Rungs 4-5)

* Rung 4: Timer DT2_MV que controla la apertura de la válvula de café molido (OUTPUT1)
* Rung 5: Timer DT3_WV para dispensación de agua caliente (OUTPUT2)

3. Sección de Mezclado (Rung 6)

* Timer DT4_MIXER que controla el tiempo de funcionamiento del agitador (OUTPUT3)

4. Sección de Dispensación y Contabilización (Rungs 7-9)

* Rung 7: Timer DT5_Cup para controlar el dispensador de vasos (OUTPUT4)
* Rung 8: Timer DT6_Cont para la dispensación del café preparado (OUTPUT5)
* Rung 9: Timer DT7_Dispose para finalizar el ciclo

5. Sección de Finalización y Conteo (Rungs 10-12)

* Rung 10: Timer DT8_F para controlar la secuencia final
* Rung 11: Contador CTU_1 para registrar la cantidad de cafés dispensados
* Rung 12: Enclavamiento de seguridad mediante INPUT1 y verificación de sensores

### Código
![image](https://github.com/user-attachments/assets/693193f2-88ba-48ea-b7e1-0bc6cd6f5853)

![image](https://github.com/user-attachments/assets/faa5d25d-a0e2-449c-8bce-5730ff7b1fdf)

![image](https://github.com/user-attachments/assets/3524167e-48fa-4046-b880-8c837dd9c7c9)

![image](https://github.com/user-attachments/assets/cb8a059d-1885-448a-b37b-8e8fb6877bf9)

![image](https://github.com/user-attachments/assets/7dffc7e8-3bde-49d1-8d87-2b08370f347f)

![image](https://github.com/user-attachments/assets/67563199-9967-4729-a83c-01ec59873596)

![image](https://github.com/user-attachments/assets/61a89a6b-5ee5-42d9-8eae-16321c63fc61)


![image](https://github.com/user-attachments/assets/1fe97bc4-4daf-467e-b91f-bbbad6b3e664)

![image](https://github.com/user-attachments/assets/398597f6-b382-4909-9652-5c19a1c81ca0)

![image](https://github.com/user-attachments/assets/9fc90dbe-678d-4d70-9612-d8f7840b77ce)

![image](https://github.com/user-attachments/assets/943b9be5-b918-4592-9cd8-1c3f04ccef29)

## Descripción del Flujo del Proceso

### Paso 1: Validación de Parámetros para el Proceso
- Inicializa el sistema con controles de START y STOP 
- Acepta dos parámetros de entrada (INPUT1, INPUT2)
- Conectado a un bloque IR1
- Múltiples salidas (OUTPUT0-OUTPUT6) para control del sistema
- Conexión Input5 disponible para parámetros adicionales

### Paso 2: Dispensar Café para Medición
- Controlado por botón de STOP e IR1
- Utiliza bloque temporizador DISP_CV con tiempo predefinido
- Incluye activación de temporizador (PT) e indicadores de tiempo transcurrido (ET)
- Salida del temporizador conectada a OUTPUT1, IR1, IR2 y señal de inicio

### Paso 3: Medir el Café
- Controlado por botón de STOP e IR2
- Utiliza bloque temporizador DPL_CV con tiempo predefinido
- Conectado a INPUT3, IR3 e IR2 para control de flujo del proceso

### Paso 4: Cerrar Válvula de Café y Abrir Válvula de Agua
- Controlado por botón de STOP e IR3
- Utiliza bloque temporizador DTI_WV
- Conectado a múltiples salidas e Input4
- Controla IR3, IR4 y salidas adicionales del sistema

### Paso 5: Cerrar Válvula de Agua
- Controlado por botón de STOP e IR4
- Utiliza bloque temporizador DTI_WV
- Conectado a IR4, IR5, Output1 y Output2

### Paso 6: Iniciar Mezclador
- Controlado por botón de STOP e IR5
- Utiliza bloque temporizador DT4_1_MIXER con tiempo predefinido de 74ms
- Conectado a OUTPUT3, IR5, IR6 y entradas adicionales

### Paso 7: Extender Cilindro para Vaso
- Controlado por botón de STOP e IR6
- Utiliza bloque temporizador DT5_Cup
- Controla el mecanismo de extensión del cilindro
- Conectado a múltiples salidas e IR7

### Paso 8: Contraer Cilindro
- Controlado por botón de STOP e IR7
- Utiliza bloque temporizador DT6_Cont con tiempo predefinido de 74ms
- Conectado a OUTPUT4, IR7 e IR8

### Paso 9: Dispensar Café Listo / Dispensador Automático de Vasos
- Controlado por botón de STOP e IR8
- Utiliza bloque temporizador DTI_Dispose
- Conectado a múltiples salidas para mecanismos de dispensación
- Maneja INPUT4, IR8, IR9 y entradas adicionales

### Paso 10: Finalizar Proceso
- Controlado por botón de STOP e IR9
- Utiliza bloque temporizador DT8_F con tiempo predefinido de 74ms
- Conectado a OUTPUT4, IR10 y señales de finalización del proceso

### Paso 11: Control CPU
- Unidad de control final con funcionalidad CTU (Contador Ascendente)
- Incluye funcionalidad de RESET
- Conectado al indicador CV (valor actual)
- Maneja el parámetro QUOTA y controla la operación general del sistema

## Configuración de Temporizadores
- Todos los temporizadores están configurados a una duración de 74ms según lo indicado por los bloques temporizadores de color naranja
- Cada temporizador tiene conexiones PT (tiempo predefinido) y ET (tiempo transcurrido) para un control preciso del proceso

## Controles del Sistema
- El botón de START activa la secuencia del proceso
- El botón de STOP está disponible en cada paso para detener el proceso si es necesario
- Múltiples entradas y salidas proporcionan puntos de interfaz para sensores y actuadores

## Notas del Programa
1. Cada paso se activa secuencialmente basado en la finalización del paso anterior
2. El programa sigue un flujo lineal claro desde la dispensación de café hasta la entrega del vaso
3. Los controles de seguridad están integrados en cada paso a través del botón de STOP
4. El sistema utiliza contadores y temporizadores para asegurar tiempos de operación precisos


### Interfaz HMI

![image](https://github.com/user-attachments/assets/6a180bf2-87b4-4872-b719-62a8e97e3c01)

- **Panel de Controles:** Botones START/STOP, contador de cafés servidos.
- **Visualización:** Indicadores de proceso y sensores.
- **Animaciones:** Movimiento de los elementos del proceso en tiempo real.

## Validación del Sistema

Durante las pruebas de simulación se validaron los siguientes aspectos:

* Secuencia de operación: Verificación del correcto orden de activación de las salidas
* Tiempos de operación: Confirmación de los tiempos adecuados para cada etapa del proceso
* Contabilización: Comprobación del funcionamiento del contador de cafés dispensados
* Sistema de parada de emergencia: Validación de la respuesta inmediata al comando STOP

### Pruebas de Simulación

Se realizaron simulaciones en **CODESYS**, validando:

- **Inicio y parada:** Respuesta correcta de START y STOP.
- **Secuencia de operaciones:** Correcta activación de temporizadores.
- **Conteo de vasos:** Funcionalidad del contador CTU_1.


### Implementación en OpenPLC

El sistema de automatización de la máquina de café fue implementado en OpenPLC utilizando el lenguaje Ladder. La lógica de control está basada en sensores para detectar la presencia de insumos y relés para activar los actuadores necesarios. Se emplearon dos temporizadores para la mezcla del café y el llenado del vaso, así como un contador que registra la cantidad de cafés dispensados, con un límite de 1000 antes de reiniciarse.
### Variables del Sistema en OpenPLC. Se siguio utilizando las variables de la implmentación de CODESYS

#### Código

![image](https://github.com/user-attachments/assets/eadefe1d-fc1e-46d3-befc-33a5323a3f5e)

#### Entradas Digitales (Inputs)
```plaintext
Start (BOOL): Botón de inicio del proceso.
Stop (BOOL): Botón de parada de emergencia.
Input1 (BOOL): Sensor de café molido.
Input2 (BOOL): Sensor de agua caliente.
Input3 (BOOL): Sensor de cantidad de café.
Input4 (BOOL): Sensor de cantidad de agua.
Input5 (BOOL): Sensor de vaso.
Input6 (BOOL): Sensor de cilindro hacia adelante.
```

#### Salidas Digitales (Outputs)
```plaintext
Output0 (BOOL): Válvula de café.
Output1 (BOOL): Válvula de cantidad de café.
Output2 (BOOL): Válvula de agua.
Output3 (BOOL): Mezclador.
Output4 (BOOL): Solenoide del cilindro.
Output5 (BOOL): Válvula de café preparado.
Output6 (BOOL): Dispensador automático de vasos.
```

#### Temporizadores (Timers)
```plaintext
Retardo1 (TIME, T#60000ms): Controla el tiempo de mezcla del café.
Retardo2 (TIME, T#20000ms): Controla el tiempo de llenado del vaso.
```

#### Contadores (Counters)
```plaintext
CTU0 (CTU): Contador de cafés dispensados.
Cuenta (INT): Almacena el número de cafés servidos.
Reset (BOOL): Resetea el contador a cero cuando llega a 1000.
```


El código Ladder sigue la lógica de control basada en:
- Control de inicio y parada.
- Secuencia automática sin necesidad de intervención adicional.
- Uso de temporizadores para mezcla y llenado.
- Contador con reinicio al llegar a 1000.

---


## Prototipado
<img width="586" alt="image" src="https://github.com/user-attachments/assets/72d5e8ad-60bc-4dd1-8afa-8d5976285659" />

<img width="366" alt="image" src="https://github.com/user-attachments/assets/4016a962-2ded-4b85-ae0f-33bd999f3963" />

el sistema inicia con el botón de encendido, para simular la presencia del café y del agua se usara los 2 activadores adicionales, una vez ambos están activos, se activaran las respectivas válvulas (debido a limitaciones con tinkercad se usaron leds o otros componentes como sus equivalencias) de café y agua, y por ultimo antes de mezclarlo se calcula que la cantidad de café y agua de forma independiente sea la establecida, se procede a iniciar el mezclador al prenderse el motor que estará activo por 1 minuto
se detecta con el sensor  de presencia y que la mezcla se encuentre terminada terminada se activa el pistón (representado por el ultimo led) para iniciar servido con la activación del pistón


## Reunión 1

**Fecha:** 26 de marzo de 2025  
**Hora:** 10:00 a.m. - 11:30 a.m.  
**Objetivo:** Definir roles y asignar actividades iniciales.  
**Asistentes:**  
- Mauricio Valderrama  
- Felipe Mendoza  
- Joseph Mantilla  
- Diego Ávila  

### Actividades realizadas

#### Asignación de roles
- **Diego Ávila:** Desarrollo y programación del sistema.  
- **Felipe Mendoza:** Implementación del sistema y pruebas.  
- **Joseph Mantilla:** Prototipado y documentación visual.  
- **Mauricio Valderrama:** Prototipado y revisión de interfaz.  

- Definición del cronograma de trabajo.  
- Identificación de herramientas necesarias para el desarrollo.  

### Resultados
- Roles y responsabilidades definidos.  
- Plan de trabajo establecido.  

---

## Reunión 2

**Fecha:** 29 de marzo de 2025  
**Hora:** 10:00 a.m. - 12:00 p.m.  
**Objetivo:** Revisión de avances en el desarrollo y prototipado.  
**Asistentes:**  
- Mauricio Valderrama  
- Felipe Mendoza  
- Joseph Mantilla  
- Diego Ávila  

### Actividades realizadas

#### Desarrollo y programación
- Diego Ávila reporta avances en la arquitectura del software.  
- Felipe Mendoza realiza pruebas iniciales y depuración de errores.  

#### Prototipado
- Joseph Mantilla diseña primeras versiones del interfaz visual.  
- Mauricio Valderrama revisa el diseño y su compatibilidad con la implementación.  

### Resultados
- Desarrollo del sistema en un **60%**.  
- Primer prototipo de interfaz visual.  

---

## Reunión 3

**Fecha:** 2 de abril de 2025  
**Hora:** 10:00 a.m. - 11:30 a.m.  
**Objetivo:** Finalizar documentación y realizar ajustes finales.  
**Asistentes:**  
- Mauricio Valderrama  
- Felipe Mendoza  
- Joseph Mantilla  
- Diego Ávila  

### Actividades realizadas

#### Implementación
- Felipe Mendoza finaliza pruebas y correcciones.  
- Diego Ávila revisa el código y documenta cambios finales.  

#### Prototipado y revisión
- Joseph Mantilla ajusta diseños visuales según feedback.  
- Mauricio Valderrama realiza prueba final del prototipo.  

#### Documentación
- Integración de reportes y evidencia del trabajo realizado.  

### Resultados
- Implementación completada y validada.  
- Documentación estructurada y lista para entrega.  
- Se establecen próximos pasos para mantenimiento y mejoras futuras.  

---

## Distribución de Roles y Actividades

### Miércoles 25 de marzo al Sábado 1 de abril

**Felipe Alejandro Mendoza Navarrete y Diego Andrés Ávila Colmenares**

- **Programación en CODESYS (LADDER):** Implementaron la lógica de control según los requisitos establecidos.  
- **Integración del HMI:** Configuraron la interfaz en CODESYS para mostrar en tiempo real los estados del proceso.  
- **Implementación en OpenPLC:** Implementación de la automatización con OpenPLC.  
- **Pruebas y validación:** Ejecutaron pruebas funcionales, identificaron posibles fallos y optimizaron el sistema.  
- **Documentación técnica preliminar:** Registraron el código, variables y diagramas de conexión para facilitar el prototipado.  

### Lunes 1 al Miércoles 3 de abril

**Mauricio Valderrama & Joseph Mantilla**

- **Validación del diseño físico:** Ensamblaron el prototipo final basándose en la programación y pruebas previas.  
- **Optimización de sensores y actuadores:** Ajustaron los componentes para mejorar la precisión del sistema.  
- **Refinamiento del HMI:** Implementaron mejoras en la interfaz para una experiencia más intuitiva.  
- **Pruebas finales:** Ejecutaron simulaciones y pruebas en el prototipo real para verificar el funcionamiento.  
- **Preparación del video y entrega final:** Documentaron el proceso en video y realizaron la entrega en la plataforma correspondiente.  


## Conclusiones

El sistema de automatización cumple con los requisitos establecidos, proporcionando:

1. Secuencia automatizada para la preparación de café.
2. Sistema de conteo de vasos dispensados.
3. Interfaz HMI intuitiva.
4. Indicadores de estado y seguridad.

## Referencias


## Recursos sobre PLC y Automatización

### PLC Open
[PLC Open](https://plcopen.org/) - Recursos oficiales sobre estándares de programación PLC y ejemplos de código LADDER.

### CODESYS Store
[CODESYS Store](https://store.codesys.com/) - Componentes, ejemplos y bibliotecas para desarrollo en CODESYS.

### OpenPLC Project
[OpenPLC Project](https://www.openplcproject.com/) - Documentación oficial, ejemplos y tutoriales para implementar OpenPLC.

### AutomationDirect Technical Library
[AutomationDirect Technical Library](https://library.automationdirect.com/) - Tutoriales y guías sobre programación de PLCs y automatización industrial.

### Control.com
[Control.com](https://control.com/) - Foro técnico con ejemplos y soluciones para problemas de automatización.

### Factory I/O
[Factory I/O](https://factoryio.com/docs/) - Documentación sobre simulación de entornos industriales, compatible con CODESYS.

### All About Circuits
[All About Circuits](https://www.allaboutcircuits.com/technical-articles/) - Artículos técnicos sobre control industrial y circuitos.

### GitHub - OpenPLC Examples
[GitHub - OpenPLC Examples](https://github.com/thiagoralves/OpenPLC_v3) - Repositorio con ejemplos de implementación de OpenPLC.

### Industrial Automation Insider
[Industrial Automation Insider](https://www.iainsider.co.uk/) - Información actualizada sobre tecnologías de automatización.

### Café & Coffee Machine Technical Hub
[Café & Coffee Machine Technical Hub](https://coffeemachineprofessionals.com/resources/) - Recursos específicos sobre máquinas de café y sus componentes.



























































































































































































































































































