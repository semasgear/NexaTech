# TurnoÁgil --- README v1.0

> **Proyecto académico ficticio y teórico.** No existe una
> implementación productiva, no se conectan sistemas reales y todos los
> datos son sintéticos.

## Índice

1.  Descripción
2.  Objetivos
3.  Alcance del MVP e historia Must
4.  Estructura documental TI-1 a TI-8
5.  Datos de prueba y diccionario
6.  Modelo y límites
7.  Prototipo y automatización TO-BE
8.  Seguridad y datos de prueba
9.  Cómo ejecutar el prototipo conceptual
10. Evidencias
11. Historial de commits propuesto

## 1. Descripción

TurnoÁgil es una propuesta de sistema para estimar el tiempo de espera
de solicitudes de soporte de una mesa de ayuda universitaria y mostrar
al usuario un turno estimado.

## 2. Objetivos medibles

-   Reducir en un 20% el tiempo promedio de espera en un escenario
    piloto simulado, comparando una línea base contra el flujo
    propuesto.
-   Lograr un error absoluto medio (MAE) menor o igual a 8 minutos en un
    conjunto de prueba sintético.
-   Registrar el 100% de las solicitudes del escenario de prueba con
    identificador, prioridad, canal y estado.

## 3. Alcance del MVP e historia Must

**Must US-01:** Como estudiante, quiero registrar una solicitud y
recibir un número de turno con tiempo estimado para saber cuándo seré
atendido.

Criterios de aceptación: (a) validar campos obligatorios; (b) asignar ID
único; (c) calcular estimación ilustrativa; (d) mostrar estado y aviso
de que es aproximado.

## 4. Estructura documental TI-1 a TI-8

-   **TI-1 --- Inicio y objetivos:** problema, propósito, objetivos
    medibles y alcance.
-   **TI-2 --- Datos:** CSV sintético, diccionario, reglas de calidad.
-   **TI-3 --- Analítica:** modelo conceptual, métricas y evaluación.
-   **TI-4 --- Diseño:** wireframe, flujo de pantallas y riesgos
    técnicos.
-   **TI-5 --- Automatización:** proceso TO-BE y relación con US-01.
-   **TI-6 --- Entrega:** instrucciones, evidencias y control de
    versiones.
-   **TI-7 --- Seguridad:** privacidad, controles y manejo de datos de
    prueba.
-   **TI-8 --- Cierre:** resultados, límites, conclusiones y próximos
    pasos.

## 5. Datos de prueba y diccionario

Archivo: `datos_prueba_turnoagil.csv` (40 registros ficticios). -
`id_solicitud`: identificador sintético único de la solicitud. -
`dia_simulado`: día ordinal del escenario simulado (1 a 5). - `hora`:
hora de registro ficticia, formato HH:00. - `demanda_activa`: cantidad
ilustrativa de solicitudes activas. - `agentes_disponibles`: cantidad
simulada de agentes disponibles. - `prioridad`: nivel de atención
asignado (Baja, Media o Alta). - `canal`: medio de entrada (Presencial,
Web o Teléfono). - `complejidad_1a5`: complejidad estimada en escala de
1 a 5. - `espera_real_min`: espera observada dentro de la simulación, en
minutos. - `espera_predicha_min`: estimación producida por una
regla/modelo demostrativo, en minutos.

## 6. Modelo y límites

Se plantea una regresión conceptual basada en demanda, agentes, hora,
prioridad y complejidad. Para demostrar evaluación se comparan 40 pares
sintéticos: - MAE: **2.18 minutos**. - RMSE: **2.70 minutos**. - Sesgo
medio (predicho menos real): **-0.43 minutos**.

Estos valores solo describen el CSV didáctico. No son evidencia de
precisión en operación real. No se entrenó ni validó un modelo de
producción; la regla ilustrativa no contempla estacionalidad, ausencias,
cambios de política ni eventos extraordinarios.

## 7. Prototipo y automatización TO-BE

Wireframe conceptual:

    +--------------------------------------------------+
    | TURNOÁGIL — Mesa de ayuda universitaria          |
    | Nueva solicitud                                  |
    | Nombre/alias: [____________________]             |
    | Categoría:    [Equipo ▼]                         |
    | Prioridad:    [Media ▼]                          |
    | Descripción:  [____________________]             |
    |               [____________________]             |
    |             [ GENERAR TURNO ]                    |
    |                                                  |
    | Turno TA-041 | Espera estimada: 18 min           |
    | Estado: Registrado — estimación aproximada       |
    +--------------------------------------------------+

Flujo TO-BE: estudiante captura solicitud → sistema valida campos → crea
ID/turno → consulta variables de carga → estima espera → guarda registro
mínimo → muestra turno y estimación → notifica al estudiante → agente
atiende y actualiza estado.

La automatización se representa de manera teórica; no existe captura
real ni video de ejecución. La evidencia entregada es el diagrama y la
descripción del flujo.

## 8. Seguridad y datos de prueba

-   Usar únicamente datos sintéticos; no cargar nombres, matrículas,
    correos ni teléfonos reales.
-   Aplicar acceso por roles (estudiante, agente y administrador).
-   Transmitir datos mediante HTTPS en una futura implementación.
-   Limitar la retención y eliminar registros de prueba al cerrar el
    ejercicio.
-   Registrar accesos y cambios sin almacenar información sensible en
    bitácoras.
-   Validar entradas y limitar intentos para reducir abuso.
-   No usar la estimación para decisiones disciplinarias ni para negar
    atención.

## 9. Cómo ejecutar el prototipo conceptual

1.  Abrir `datos_prueba_turnoagil.csv` en Excel o LibreOffice para
    revisar los 40 registros.
2.  Abrir `grafica_predicho_vs_real.png` para consultar la comparación.
3.  Revisar el wireframe y el flujo TO-BE en este README o en el
    documento final.
4.  Para una demostración manual, elegir una fila, mostrar variables de
    entrada y comparar ambos tiempos. No hay aplicación ejecutable ni
    dependencias de software: es un prototipo documental.

## 10. Evidencias

-   `datos_prueba_turnoagil.csv`: dataset sintético de 40 filas.
-   `grafica_predicho_vs_real.png`: gráfica generada a partir del CSV.
-   `Proyecto_Final_TurnoAgil.docx`: documento maestro con secciones
    TI-1 a TI-8, wireframe, riesgos, flujo y anexos.
-   Diagrama TO-BE: incluido como diagrama textual en el documento.
-   Captura/video de automatización: no aplica; se sustituye
    explícitamente por evidencia teórica del flujo.

## 11. Historial de commits propuesto

Historial ilustrativo, no ejecutado en un repositorio real: -
`Ana López — docs: crea estructura TI-1 a TI-8 y objetivos` -
`Carlos Ruiz — data: agrega CSV sintético y diccionario` -
`María Torres — model: documenta métricas y límites` -
`Jorge Pérez — design: agrega wireframe, riesgos y flujo TO-BE`
