
# Documentación del Sistema de Automatización para Máquina de Café

## Café & Máquinas S.A.

## Índice
1. [Introducción y Objetivos](#introducción-y-objetivos)
2. [Diseño del Sistema](#diseño-del-sistema)
   - [Requisitos del Sistema](#requisitos-del-sistema)
   - [Restricciones de Diseño](#restricciones-de-diseño)
   - [Estándares Aplicados](#estándares-aplicados)
3. [Desarrollo e Implementación](#desarrollo-e-implementación)
   - [Implementación en CODESYS](#implementación-en-CODESYS)
   - [Diagrama de Actividades](#diagrama-de-actividades)
   - [Variables del Sistema](#variables-del-sistema)
   - [Programación LADDER](#programación-ladder)
   - [Interfaz HMI](#interfaz-hmi)
   - [Implementación en OpenPLC](#implementación-en-OpenPLC)
4. [Validación del Sistema](#validación-del-sistema)
   - [Pruebas de Simulación](#pruebas-de-simulación)
5. [Distribución de Roles y Actividades](#distribución-de-roles-y-actividades)
6. [Prototipado](#prototipado)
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

- **Tiempo:** Tiempos de cada etapa deben ser parametrizables.
- **Seguridad:** Parada inmediata al presionar STOP.
- **Interfaz:** Debe ser intuitiva y fácil de usar para operadores sin conocimientos técnicos avanzados.

### Estándares Aplicados

- **IEC 61131-3:** Programación de PLCs en lenguaje LADDER.
- **ISA-101:** Estándares para interfaces HMI.

## Desarrollo e Implementación

### Implementación en CODESYS

### Diagrama de Actividades

![Screenshot 2025-04-01 180003](https://github.com/user-attachments/assets/6fa5fba1-4629-40c3-9916-b3f2d912221b)

### Variables del Sistema

Las variables utilizadas en el sistema están configuradas según el siguiente esquema:

![Screenshot 2025-04-01 175945](https://github.com/user-attachments/assets/78633ff4-8468-4396-bbb8-6c736375f2ad)


Entradas digitales (Inputs):

* INPUT0 [Input] BOOL: Botón de inicio (START)
* INPUT1 [Input] BOOL: Sensor de café molido
* INPUT2 [Input] BOOL: Sensor de agua caliente
* INPUT3 [Input] BOOL: Sensor de cantidad de café
* INPUT4 [Input] BOOL: Sensor de cantidad de agua
* INPUT5 [Input] BOOL: Sensor de vaso
* INPUT6 [Input] BOOL: Sensor de cilindro hacia adelante


Salidas digitales (Outputs):

* OUTPUT0 [Output] BOOL: Válvula de café
* OUTPUT1 [Output] BOOL: Válvula de cantidad de café
* OUTPUT2 [Output] BOOL: Válvula de agua
* OUTPUT3 [Output] BOOL: Mezclador
* OUTPUT4 [Output] BOOL: Solenoide del cilindro
* OUTPUT5 [Output] BOOL: Válvula de café preparado
* OUTPUT6 [Output] BOOL: Dispensador automático de vasos


Temporizadores:

* DT1_CV, DT2_MV, DT3_WV, DT4_MIXER, DT5_Cup, DT6_Cont, DT7_Dispose, DT8_F: TON
* Tiempos configurados: T#5S (5 segundos) para la mayoría de operaciones, T#6S (6 segundos) para el mezclado


Contadores:

* CTU_1: CTU (contador ascendente) para registrar la cantidad de cafés dispensados
* CUENTA: WORD para almacenar el valor actual del contador
* PV: WORD para el valor preestablecido del contador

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

> *[Nota: Insertar capturas de pantalla de las pruebas]*

### Implementación en OpenPLC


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






























































































































































































































































































