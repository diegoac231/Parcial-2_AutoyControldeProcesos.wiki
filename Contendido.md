
# Documentación del Sistema de Automatización para Máquina de Café

## Café & Máquinas S.A.

## Índice
1. [Introducción y Objetivos](#introducción-y-objetivos)
2. [Diseño del Sistema](#diseño-del-sistema)
   - [Requisitos del Sistema](#requisitos-del-sistema)
   - [Restricciones de Diseño](#restricciones-de-diseño)
   - [Estándares Aplicados](#estándares-aplicados)
3. [Desarrollo e Implementación](#desarrollo-e-implementación)
   - [Diagrama de Actividades](#diagrama-de-actividades)
   - [Variables del Sistema](#variables-del-sistema)
   - [Programación LADDER](#programación-ladder)
   - [Interfaz HMI](#interfaz-hmi)
4. [Validación del Sistema](#validación-del-sistema)
   - [Pruebas de Simulación](#pruebas-de-simulación)
5. [Distribución de Roles y Actividades](#distribución-de-roles-y-actividades)
6. [Conclusiones](#conclusiones)
7. [Referencias](#referencias)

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
- **ISO 13849:** Seguridad de maquinaria.

## Desarrollo e Implementación

### Diagrama de Actividades

> *[Nota: Insertar diagrama del proceso]*

### Variables del Sistema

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

- **Sección 1:** Inicialización (START, STOP, sensores).
- **Sección 2:** Dispensación de vasos (OUTPUT0, DT1_CV).
- **Sección 3:** Dispensación de café molido (OUTPUT1, DT2_MV).
- **Sección 4:** Dispensación de agua caliente (OUTPUT2, DT3_WV).
- **Sección 5:** Mezclado (OUTPUT3, DT4_MIXER).
- **Sección 6:** Dispensación de café preparado (OUTPUT4, CTU_1).
- **Sección 7:** Finalización (OUTPUT5, OUTPUT6).

### Interfaz HMI

- **Panel de Controles:** Botones START/STOP, contador de cafés servidos.
- **Visualización:** Indicadores de proceso y sensores.
- **Animaciones:** Movimiento de los elementos del proceso en tiempo real.

## Validación del Sistema

### Pruebas de Simulación

Se realizaron simulaciones en **CODESYS**, validando:

- **Inicio y parada:** Respuesta correcta de START y STOP.
- **Secuencia de operaciones:** Correcta activación de temporizadores.
- **Conteo de vasos:** Funcionalidad del contador CTU_1.

> *[Nota: Insertar capturas de pantalla de las pruebas]*

## Distribución de Roles y Actividades

> *[Nota: Incluir información sobre roles y responsabilidades del equipo]*

## Conclusiones

El sistema de automatización cumple con los requisitos establecidos, proporcionando:

1. Secuencia automatizada para la preparación de café.
2. Sistema de conteo de vasos dispensados.
3. Interfaz HMI intuitiva.
4. Indicadores de estado y seguridad.

## Referencias

1. Documentación oficial de **CODESYS**.
2. **IEC 61131-3** - Programación de PLCs.
3. **ISA-101** - Interfaces HMI.
4. Manual de usuario de **OpenPLC**.
































































































































































































































































































Welcome to the Parcial-2_AutoyControldeProcesos wiki!
