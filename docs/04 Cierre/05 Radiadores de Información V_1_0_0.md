[← Volver al README principal](../../README.md)

# 05. Radiadores de Información

**Proyecto:** EcoLogística Lima – EcoLima   
**Versión:** 1.0.0   

---

## 1. Propósito

Los radiadores muestran de forma visible el avance del equipo, el flujo de trabajo, los cuellos de botella, el estado de ánimo y las acciones de mejora. Este documento reúne cinco radiadores: el burn-up de Story Points por sprint, el burndown diario, el tablero Kanban, el mood chart y los tableros de retrospectiva.

---

## 2. Radiador 1: Burn-up de Story Points por sprint

Muestra los Story Points (SP) planificados y completados en cada sprint y su acumulado.

| Sprint | Fechas | Historias de usuario | SP planificados | SP completados | Fuente |
|---|---|---|---:|---:|---|
| Sprint 1 | 14/09/2026 – 27/09/2026 | HU-01, HU-02, HU-03 | 15 | 15 | Informe de Estado y Revisión del Sprint 1 |
| Sprint 2 | 28/09/2026 – 04/10/2026 | HU-04, HU-05 | 13 | 13 | Informe de Estado y Revisión del Sprint 2 |
| Sprint 3 | 08/10/2026 – 23/10/2026 | HU-06 (8 SP), HU-07 (5 SP), HU-08 (8 SP) | 21 | 21 | Revisión del Sprint 3: las tres historias completadas |
| Sprint 4 | Hasta el 19/11/2026 (última actualización de sus módulos en Jira) | HU-09, HU-10, HU-11 | Por confirmar desde Jira | Confirmado desde Jira | los módulos de indicadores y sostenibilidad figuran Finalizados |

**Acumulado verificado (Sprints 1 a 3):** 49 SP completados de 49 SP planificados (100 %).

**Lectura del radiador:** los tres primeros sprints cerraron con el 100 % del alcance planificado. El Sprint 4 cerró los tres módulos restantes, que en Jira figuran como Finalizados.

---

## 3. Radiador 2: Burndown diario

El burndown muestra el trabajo restante día a día contra la tasa ideal. Se construye con el historial de cada sprint en Jira.

**Fuente de datos:** historial de estados de Jira por sprint (ECO). Con ese historial se calcula el trabajo restante por día y se compara con la línea ideal.


---

## 4. Radiador 3: Tablero Kanban

El tablero Scrum usa cuatro columnas: **To Do**, **In Progress**, **In Review / QA** y **Done**.

### 4.1. Flujo observado

| Sprint | Evidencia de flujo | Fuente |
|---|---|---|
| Sprint 1 | Tablero con las cuatro columnas | Captura 4 de `02 Planificación/02 Artefactos Jira V_1_0_0.md` |
| Sprint 2 | HU-04 y HU-05 llegaron a Finalizado | Retrospectiva del Sprint 2 |
| Sprint 3 | HU-06, HU-07 y HU-08 completadas con evidencia de pruebas, calidad, seguridad y accesibilidad | Revisión y Retrospectiva del Sprint 3 |
| Sprint 4 | ECO-7 a ECO-11, ECO-13 y ECO-19 en estado Finalizado, resolución Listo | Captura de la lista de Jira del proyecto ECO  |

### 4.2. Estado final de los módulos en Jira

Captura de la lista del proyecto:

| Clave | Módulo | Asignado | Estado | Creado | Última actualización |
|---|---|---|---|---|---|
| ECO-7 | Gestión de acceso y usuarios | Maylon Ricaldi | Finalizado (Listo) | 13/09/2026 | 30/10/2026 |
| ECO-8 | Gestión de flota y conductores | Maylon Ricaldi | Finalizado (Listo) | 13/09/2026 | 30/10/2026 |
| ECO-9 | Gestión de pedidos | Maylon Ricaldi | Finalizado (Listo) | 13/09/2026 | 30/10/2026 |
| ECO-10 | Optimización y planificación de rutas | Maylon Ricaldi | Finalizado (Listo) | 13/09/2026 | 30/10/2026 |
| ECO-11 | Visualización y seguimiento de rutas | Maylon Ricaldi | Finalizado (Listo) | 13/09/2026 | 20/11/2026 |
| ECO-13 | Gestión de clientes | Maylon Ricaldi | Finalizado (Listo) | 01/10/2026 | 19/11/2026 |
| ECO-19 | Indicadores y sostenibilidad | Maylon Ricaldi | Finalizado (Listo) | 01/10/2026 | 19/11/2026 |

<img width="1275" height="595" alt="image" src="https://github.com/user-attachments/assets/73316f2d-e637-4b76-ad15-e92d94127c55" />


**Captura del tablero:** Para cada sprint, tomada desde Jira.

### 4.3. Cuellos de botella identificados

| Cuello de botella | Evidencia | Columna afectada |
|---|---|---|
| Validación en QA y aceptación formal | La Revisión del Sprint 4 registra que la validación en el entorno desplegado y las evidencias de aceptación se ejecutaron de forma parcial | In Review / QA |
| Actualización de estados | IMP-003 (Sprint 1) y la Retrospectiva del Sprint 1: los estados no siempre reflejaban el avance real | In Progress / Done |
| Coordinación y reparto de tareas | IMP-002 (Sprint 1) y la Retrospectiva del Sprint 3: el reparto de tareas debe mejorar. La captura de Jira muestra los 7 módulos asignados a una sola persona | In Progress |

**Interpretación:** la validación en QA es el cuello de botella más reciente. El reparto de tareas concentrado en una persona es el riesgo de proceso más visible en Jira.

---

## 5. Radiador 4: Mood Chart (estado de ánimo del equipo)

El mood chart registra el estado de ánimo de cada integrante al cierre de cada sprint, en una escala de 1 (muy bajo) a 5 (muy alto), con el motivo principal.

**Instrumento de registro:**

| Sprint | Integrante | Ánimo (1–5) | Motivo principal |
|---|---|---|---|
| Sprint 1 | Integrante 1 | 5 || Integrante 2 | 4 || Integrante 3 | 5 || Integrante 4 | 5 || Integrante 5 | 4 |
| Sprint 2 | Integrante 1 | 5 || Integrante 2 | 5 || Integrante 3 | 4 || Integrante 4 | 5 || Integrante 5 | 5 |
| Sprint 3 | Integrante 1 | 5 || Integrante 2 | 5 || Integrante 3 | 5 || Integrante 4 | 4 || Integrante 5 | 5 |
| Sprint 4 | Integrante 1 | 5 || Integrante 2 | 5 || Integrante 3 | 5 || Integrante 4 | 5 || Integrante 5 | 5 |

**Gráfico:** Línea por integrante y un punto por sprint. Se genera con las respuestas del instrumento anterior.

---

## 6. Radiador 5: Tableros de retrospectiva

Resume lo que funcionó, lo que debe mejorar y las acciones acordadas en cada sprint.

<img width="1192" height="585" alt="image" src="https://github.com/user-attachments/assets/b3a0f121-591f-419f-ad10-a48e0f02b248" />


### 6.1. Sprint 1

| Columna | Contenido (Retrospectiva del Sprint 1) |
|---|---|
| Qué funcionó | Uso de Jira para organizar actividades; registro de historias; seguimiento de estados; revisión de la planificación antes de iniciar el sprint |
| Qué mejorar | Distribución de tareas entre integrantes; comunicación de avances; mantener el tablero actualizado |
| Acciones | Asignar responsables al inicio del sprint; compartir avances y dificultades a tiempo; actualizar estados en Jira; verificar criterios de aceptación antes de cerrar historias |
| Seguimiento | Aplicado en el Sprint 2 (Retrospectiva del Sprint 2) |

### 6.2. Sprint 2

| Columna | Contenido (Retrospectiva del Sprint 2) |
|---|---|
| Qué funcionó | Historias cerradas al cumplir sus criterios de aceptación; planificación con objetivo claro y alcance acotado |
| Qué mejorar | Reparto claro de tareas; comunicación oportuna de bloqueos; anticipar dependencias entre historias |
| Acciones | Revisar asignaciones al iniciar el sprint; compartir bloqueos cuando aparezcan; cerrar formalmente el sprint en Jira |

### 6.3. Sprint 3

| Columna | Contenido (Retrospectiva del Sprint 3) |
|---|---|
| Qué funcionó | Se trabajaron las tres historias del sprint y las tareas de calidad, seguridad y accesibilidad; Quality Gate de SonarQube aprobado; revisión OWASP Top 10; Lighthouse 100/100, axe DevTools 0 incidencias y WAVE 9.8/10 |
| Qué mejorar | Repartir mejor las tareas; los informes se escribieron por separado; SonarQube marcó 49 incidencias de fiabilidad y 0 % de cobertura; la accesibilidad no se volvió a escanear tras las correcciones |
| Acciones | Incluir calidad, seguridad y accesibilidad en la Definición de Hecho; subir la cobertura de pruebas; revisar documentos entre integrantes antes de entregarlos; probar con lector de pantalla |

### 6.4. Sprint 4

| Columna | Contenido (Retrospectiva del Sprint 4) |
|---|---|
| Qué funcionó | Separación entre frontend, backend y base de datos; autenticación y permisos por recurso; estados de carga, error y reintento en el Dashboard; transacciones en escrituras de compensación y reportes |
| Qué mejorar | Vincular cada criterio de aceptación con una prueba y una evidencia; verificar la descarga del reporte; aplicar el cuestionario SUS a participantes reales; distribuir las pruebas entre integrantes |
| Acciones | No cerrar una historia sin pruebas y evidencia; completar la suite Playwright en Firefox y WebKit; verificar la descarga del archivo de reporte; calcular SUS con las encuestas respondidas |
| Estado | Suite Playwright en Chromium: 27 aprobadas, 0 fallidas. Firefox y WebKit por ejecutar. Descarga del reporte por verificar en el entorno desplegado |

---

## 7. Impedimentos

| Sprint | Impedimentos | Estado |
|---|---|---|
| Sprint 1 | IMP-001, IMP-002, IMP-003 | Resueltos |
| Sprint 2 | Ninguno registrado | Confirmados con el equipo |
| Sprint 3 | Ninguno registrado en los documentos | Confirmados con el equipo |
| Sprint 4 | Ninguno registrado en los documentos | Confirmados con el equipo |

**Usabilidad:** el documento `04 Usabilidad V_1_0_0.md` es el protocolo del cuestionario SUS. Su resultado se incorpora cuando se apliquen las encuestas a participantes reales.

---

## 8. Capturas de los radiadores

| N.º | Radiador | Captura | Nombre | Origen |
|---:|---|---|---|---|
| 1 | Burn-up y burndown | Gráfico de burndown de Jira por sprint | `radiador-burndown-sprint-N.png` | Jira, sección Informes |
| 2 | Kanban | Tablero Scrum por sprint (2, 3 y 4) | `radiador-kanban-sprint-N.png` | Jira, sección Tablero |
| 3 | Kanban | Lista del proyecto ECO | `radiador-lista-eco-2026-12-02.png` | Captura |
| 4 | Mood chart | Gráfico de ánimo por sprint | `radiador-mood-chart.png` | Instrumento de la sección 5 |
| 5 | Retrospectivas | Pizarra física o digital de cada retrospectiva | `radiador-retro-sprint-N.png` | Pizarra del equipo |


---

**Versión del documento:** 1.0.0

