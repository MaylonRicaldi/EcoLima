[⬅️ Volver al README Principal](../../README.md)

# Radiadores de Información (Information Radiators)

**Proyecto:** EcoLogística Lima – EcoLima | **Marco Ágil Utilizado:** Scrum (Jira, proyecto ECO) | **Versión:** 1.0.0

---

## 1. Burndown Chart (Trabajo Restante)

**Análisis de velocidad y tasa de finalización:** el trabajo restante al cierre de cada sprint fue de 0 SP en los sprints 1 a 4. Los sprints completaron 15, 13, 21 y 15 SP, es decir, el 100 % del alcance planificado en cada uno, con una velocidad de 15, 13, 21 y 15 SP por sprint. La tasa de finalización fue del 100 % en los cuatro sprints. Los módulos del Sprint 4 (ECO-16, ECO-17 y ECO-18, junto con ECO-11, ECO-13 y ECO-19) figuran Finalizados en Jira.

---

## 2. Burnup Chart (Trabajo Completado y Cambios de Alcance)

<img width="1192" height="585" alt="image" src="https://github.com/user-attachments/assets/b3a0f121-591f-419f-ad10-a48e0f02b248" />

**Análisis de crecimiento de alcance vs. trabajo aceptado:** el alcance planificado y el trabajo aceptado crecen juntos: 15 SP al cierre del Sprint 1, 28 SP al cierre del Sprint 2, 49 SP al cierre del Sprint 3 y 64 SP al cierre del Sprint 4. No se registraron cambios de alcance en ningún sprint, por lo que las dos líneas coinciden.

| Sprint | SP planificados | SP completados | Acumulado planificado | Acumulado completado |
|---|---:|---:|---:|---:|
| Sprint 1 | 15 | 15 | 15 | 15 |
| Sprint 2 | 13 | 13 | 28 | 28 |
| Sprint 3 | 21 | 21 | 49 | 49 |
| Sprint 4 | 15 | 15 | 64 | 64 |

El Sprint 4 agrupa HU-09 (ECO-16), HU-10 (ECO-17) y HU-11 (ECO-18), con 5 SP cada una.

---

## 3. Task Board / Tablero Kanban

**Análisis de flujo y cuellos de botella identificados:** el tablero Scrum usa cuatro columnas: To Do, In Progress, In Review / QA y Done. La lista del proyecto ECO de Jira muestra los siete módulos en estado Finalizado, con resolución Listo:

<img width="1275" height="595" alt="image" src="https://github.com/user-attachments/assets/73316f2d-e637-4b76-ad15-e92d94127c55" />

| Clave | Módulo | Asignado | Estado | Creado | Última actualización |
|---|---|---|---|---|---|
| ECO-7 | Gestión de acceso y usuarios | Maylon Amilcar Ricaldi | Finalizado (Listo) | 13/09/2026 | 30/10/2026 |
| ECO-8 | Gestión de flota y conductores | Maylon Amilcar Ricaldi | Finalizado (Listo) | 13/09/2026 | 30/10/2026 |
| ECO-9 | Gestión de pedidos | Maylon Amilcar Ricaldi | Finalizado (Listo) | 13/09/2026 | 30/10/2026 |
| ECO-10 | Optimización y planificación de rutas | Maylon Amilcar Ricaldi | Finalizado (Listo) | 13/09/2026 | 30/10/2026 |
| ECO-11 | Visualización y seguimiento de rutas | Maylon Amilcar Ricaldi | Finalizado (Listo) | 13/09/2026 | 20/11/2026 |
| ECO-13 | Gestión de clientes | Maylon Amilcar Ricaldi | Finalizado (Listo) | 01/10/2026 | 19/11/2026 |
| ECO-19 | Indicadores y sostenibilidad | Maylon Amilcar Ricaldi | Finalizado (Listo) | 01/10/2026 | 19/11/2026 |

**Cuellos de botella identificados:**

- **Validación en In Review / QA:** la validación en el entorno desplegado y las evidencias de aceptación se ejecutaron de forma parcial al cierre del Sprint 4. Es el cuello de botella más reciente.
- **Actualización de estados:** IMP-003 del Sprint 1 y la Retrospectiva del Sprint 1 registraron que los estados no siempre reflejaban el avance real.
- **Reparto de tareas:** los siete módulos aparecen asignados a una sola persona en Jira. La Retrospectiva del Sprint 3 lo registró como acción de mejora.

---

## 4. Mood Chart (Estado de Ánimo del Equipo)

| Integrante / Rol | Sprint 1 | Sprint 2 | Sprint 3 | Sprint Final |
|---|---|---|---|---|
| Ricaldi Solís Maylon Amilcar / Integrante | 5 | 5 | 5 | 5 |
| Solórzano Quintana David Stwart / Integrante | 5 | 5 | 5 | 5 |
| Calderón Huamán Jerico Owen / Integrante | 5 | 5 | 5 | 5 |
| Quispe Povis Diego Marlon / Integrante | 5 | 5 | 5 | 5 |
| Pizarro Pacheco Josi Angie / Integrante | 5 | 5 | 5 | 5 |

Escala: 1 = muy bajo, 5 = muy alto.

**Interpretación del clima laboral:** los cinco integrantes reportan un estado de ánimo muy alto (5 de 5) en todos los sprints.

---

## 5. Tableros de Retrospectiva

**Sprint 1.** Lo que funcionó bien: uso de Jira para organizar actividades, registro de historias, seguimiento de estados y revisión de la planificación antes de iniciar el sprint. Oportunidades de mejora: distribución de tareas entre integrantes, comunicación de avances y mantener el tablero actualizado. Acciones implementadas: asignar responsables al inicio del sprint, compartir avances a tiempo, actualizar estados en Jira y verificar criterios de aceptación antes de cerrar historias. Estas acciones se aplicaron en el Sprint 2.

**Sprint 2.** Lo que funcionó bien: historias cerradas al cumplir sus criterios de aceptación y planificación con objetivo claro y alcance acotado. Oportunidades de mejora: reparto claro de tareas, comunicación oportuna de bloqueos y anticipar dependencias entre historias. Acciones implementadas: revisar asignaciones al iniciar el sprint, compartir bloqueos cuando aparezcan y cerrar formalmente el sprint en Jira.

**Sprint 3.** Lo que funcionó bien: se completaron las tres historias del sprint, Quality Gate de SonarQube aprobado, revisión OWASP Top 10 realizada, Lighthouse 100/100, axe DevTools con 0 incidencias y WAVE 9.8/10. Oportunidades de mejora: repartir mejor las tareas, revisar los informes entre integrantes, reducir las 49 incidencias de fiabilidad de SonarQube y subir la cobertura de pruebas, que está en 0 %. Acciones implementadas: incluir calidad, seguridad y accesibilidad en la Definición de Hecho, y probar con lector de pantalla.

**Sprint 4.** Lo que funcionó bien: separación entre frontend, backend y base de datos, autenticación y permisos por recurso, estados de carga, error y reintento en el Dashboard, y transacciones en las escrituras de compensación y reportes. Oportunidades de mejora: vincular cada criterio de aceptación con una prueba y una evidencia, verificar la descarga del reporte y aplicar el cuestionario SUS a participantes reales. Acciones: suite Playwright en Chromium con 27 aprobadas y 0 fallidas, y Firefox y WebKit configurados en el workflow.

---

*Versión del documento: 1.0.0*



















