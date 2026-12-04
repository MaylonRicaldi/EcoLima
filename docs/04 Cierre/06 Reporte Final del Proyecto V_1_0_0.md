[⬅️ Volver al README Principal](../../README.md)

# Reporte Final del Proyecto (Final Project Report)

**Proyecto:** EcoLogística Lima – EcoLima (MVP 1.0.0) | **Fecha de Cierre:** 2 de diciembre de 2026 | **Versión:** 1.0.0

---

## 1. Descripción General del Proyecto

Plataforma web para la optimización sostenible de rutas de reparto de última milla de DistriRápido S.A.C., con metaheurísticas aplicadas a un VRPTW y criterios ambientales (Green VRP). El MVP gestiona pedidos y vehículos, genera rutas sostenibles, las visualiza en un mapa, permite reoptimizarlas ante eventos y calcula indicadores de sostenibilidad y compensación de carbono.

Alineado al Acta de Constitución (V_1.0.0): duración de 14 semanas en cuatro iteraciones. El inicio tentativo fue el 01/09/2026 y el inicio real fue el 14/09/2026 con el Sprint 1.

| Sprint | Historias de usuario | Entregable |
|---|---|---|
| Sprint 1 | HU-01, HU-02, HU-03 | Acceso, gestión de flota y conductores, base de la operación |
| Sprint 2 | HU-04, HU-05 | Gestión de pedidos y clientes |
| Sprint 3 | HU-06, HU-07, HU-08 | Rutas optimizadas, visualización en mapa y reoptimización dinámica |
| Sprint 4 | HU-09, HU-10, HU-11 | Panel de indicadores, informes de sostenibilidad y plan de compensación de carbono |

---

## 2. Resumen de Desempeño

### 2.1 Alcance (Predictivo y Adaptativo)

**Objetivos y criterios de éxito (predictivo, según el Acta):**

| Objetivo | Criterio de éxito | Evidencia de cumplimiento | Variaciones, causas e impacto |
|---|---|---|---|
| OE-01 Gestión de información | Módulos RF-01 y RF-02 implementados y probados | Flota y pedidos implementados en los sprints 1 y 2 (HU-01 a HU-05); módulos ECO-7, ECO-8, ECO-9 y ECO-13 finalizados en Jira | Sin variación de alcance |
| OE-02 Optimización de rutas | Rutas válidas con función objetivo definida | HU-06 completada en el Sprint 3; módulo ECO-10 finalizado en Jira | Sin variación de alcance |
| OE-03 Visualización geográfica | Rutas en un mapa interactivo | HU-07 completada en el Sprint 3; módulo ECO-11 finalizado en Jira | Sin variación de alcance |
| OE-04 Indicadores de sostenibilidad | Indicadores calculados y mostrados | HU-09 implementada en el Sprint 4; módulo ECO-19 finalizado en Jira | Cumplido en la interfaz; la validación en el entorno desplegado es parte de la aceptación del Sprint 4 |
| OE-05 Re-optimización | Recalcular una ruta ante un evento simulado | HU-08 completada en el Sprint 3 | Sin variación de alcance |
| OE-06 Rendimiento | Solución en 45 s para 150 pedidos y 15 vehículos; reoptimización en 30 s | Pruebas de rendimiento de la interfaz (PERF-01 y PERF-02) en el Sprint 4 | El tiempo de optimización no figura en los documentos de cierre; se mide con el backend desplegado |
| OE-07 Calidad y accesibilidad | Sin vulnerabilidades críticas; controles contra inyección, XSS y CSRF; evaluación de accesibilidad | OWASP Top 10 (Sprint 3); Lighthouse 100/100, axe 0 incidencias, WAVE 9.8/10 (Sprint 3); pruebas E2E y de API (Sprint 4) | Cobertura de pruebas en 0 % según SonarQube (Sprint 3) |

**Trabajo adaptativo (alcance del producto):**

- Las 11 historias de usuario tienen revisión documentada en los sprints 1 a 4.
- Story Points completados: 15 (Sprint 1), 13 (Sprint 2) y 21 (Sprint 3), para un total de 49 SP de 49 planificados.
- Los siete módulos del proyecto ECO figuran Finalizados con resolución Listo en Jira al 2 de diciembre de 2026.
- No se registraron cambios de alcance en los documentos de los sprints.

### 2.2 Calidad (Requisitos, Verificación, Validación y Requisitos Eximidos)

**Requisitos y criterios de aceptación:** los requisitos funcionales RF-01 a RF-07 y los no funcionales se definen en el Acta de Constitución. Cada historia de usuario tiene criterios de aceptación y una revisión de sprint.

**Resultados de verificación y validación:**

| Aspecto | Resultado |
|---|---|
| Pruebas E2E con Playwright (Chromium) | 27 aprobadas, 0 fallidas, 1 omitida (de 28 declaradas) |
| Pruebas E2E en Firefox y WebKit | Configuradas en el proyecto y en el workflow `Sprint 04 E2E` |
| Calidad de código (SonarQube, Sprint 3) | Quality Gate aprobado; 49 incidencias de fiabilidad; cobertura 0 % |
| Seguridad (Sprint 3) | Revisión OWASP Top 10:2025 |
| Accesibilidad (Sprint 3) | Lighthouse 100/100, axe DevTools 0 incidencias, WAVE 9.8/10 |
| Usabilidad (SUS, Sprint 4) | Protocolo de 10 ítems definido en el documento 04 Usabilidad |

**Defectos al cierre (verificados en `main` el 2 de diciembre de 2026):**

| ID | Descripción | Estado |
|---|---|---|
| D1 | Error SQL con `ST_MakePoint` sin tipo en los parámetros (5 ocurrencias) | Corregido en el parche verificado; integración a `main` mediante pull request |
| D2 | `ST_Y` sobre una columna `geography` en la optimización de rutas | Corregido en el parche verificado; integración a `main` mediante pull request |
| D3 | La vista de Operación esperaba un arreglo y recibía `{data: [...]}` | Cerrado por el equipo |
| D4 | Menú lateral en celular abierto por la animación con `both` | Corregido en el parche verificado |

**Requisitos eximidos o variaciones:** no se registraron requisitos eximidos. El alcance de las 11 historias se mantuvo.

### 2.3 Cronograma

| Hito / Entrega | Enfoque | Fecha Planificada | Fecha Real | Variación / Impacto |
|---|---|---|---|---|
| H-01 Inicio formal | Predictivo | 01/09/2026 | 14/09/2026 (Sprint 1) | +13 días |
| H-02 Análisis de requerimientos concluido | Predictivo | 21/09/2026 | Requisitos registrados en el Acta y en el backlog de Jira (HU-01 a HU-11) | Dentro del Sprint 1 |
| H-03 Diseño inicial de BD y mockups | Predictivo | 21/09/2026 | Modelo de base de datos en `docs/01 Inicio/11. Base de datos V_1_0_0.md` | Documentado en el inicio |
| H-04 Gestión de flota y pedidos | Adaptativo | 19/10/2026 | HU-01 a HU-05 cerradas; fin del Sprint 2: 04/10/2026 | 15 días antes |
| H-05 Primera versión del algoritmo | Adaptativo | 19/10/2026 | HU-06 cerrada; fin del Sprint 3: 23/10/2026 | +4 días |
| H-06 Pruebas iniciales de rendimiento | Predictivo | 19/10/2026 | Pruebas de rendimiento de la interfaz (PERF-01 y PERF-02) en el Sprint 4 | Realizadas en el Sprint 4 |
| H-07 Mapa y visualización | Adaptativo | 16/11/2026 | HU-07 cerrada; fin del Sprint 3: 23/10/2026 | 24 días antes |
| H-08 Dashboard y reportes | Adaptativo | 16/11/2026 | HU-09 y HU-10 implementadas en el Sprint 4; módulo ECO-19 finalizado | Cumplido |
| H-09 Datos de tráfico | Predictivo | 16/11/2026 | RSK-03 registrado como riesgo alto | Ver sección 3 |
| H-10 Re-optimización dinámica | Adaptativo | 07/12/2026 | HU-08 cerrada; fin del Sprint 3: 23/10/2026 | 45 días antes |
| H-11 Pruebas de aceptación | Predictivo | 07/12/2026 | E2E en Chromium aprobadas; Firefox y WebKit configurados en CI | Cumplido en Chromium |
| H-12 Documentación final | Predictivo | 07/12/2026 | Documentos de cierre 03, 05 y 06 en esta versión | Cumplido |
| H-13 Presentación final | Predictivo | 07/12/2026 | Documentos de cierre listos para la presentación | Cumplido |

**Fechas de cierre de sprint:** Sprint 1, 27/09/2026; Sprint 2, 04/10/2026; Sprint 3, 23/10/2026.

### 2.4 Costo

**Presupuesto aprobado y rango de tolerancia:** USD 15 945,44 según el documento de presupuesto del proyecto, que incluye 12 % de contingencia (USD 1 708,44). El Acta de Constitución fija S/ 500 000 para el desarrollo y S/ 120 000 anuales de operación. La diferencia de moneda y de duración (12 frente a 14 semanas) se registra como inconsistencia documental para resolver en la presentación final.

**Costo final real del proyecto:** los documentos del proyecto no registran costos ejecutados por concepto. El costo final se reporta contra el presupuesto de la tabla siguiente.

| Concepto | Presupuesto (USD) | Costo final | Variación |
|---|---:|---|---|
| Recursos humanos | 14 076,00 | Sin costos ejecutados registrados | Sin variación registrada |
| Licenciamiento | 66,00 | Sin costos ejecutados registrados | Sin variación registrada |
| Operación (infraestructura en la nube) | 95,00 | Sin costos ejecutados registrados | Sin variación registrada |
| Contingencia (12 %) | 1 708,44 | Sin uso registrado | Sin variación registrada |
| **Total** | **15 945,44** | | |

**Análisis de variaciones e impacto:** no hay costos ejecutados en la documentación, por lo que no se calcula una desviación. El riesgo RSK-08 (sobrecostos) queda cubierto por la contingencia del 12 %.

---

## 3. Resumen de Riesgos, Incidentes e Impedimentos

| ID / Descripción | Tipo | Impacto Real | Respuesta Aplicada |
|---|---|---|---|
| RSK-03: baja cobertura de datos de tráfico en zonas periféricas | Riesgo (severidad 16) | Sin materialización registrada en los documentos | Verificar datos reales y usar datos simulados como respaldo |
| RSK-04: el algoritmo no converge en 45 s para 150 pedidos y 15 vehículos | Riesgo (severidad 15) | Sin medición registrada del tiempo de optimización | Medir el tiempo de ejecución y ajustar el algoritmo |
| RSK-07: vulnerabilidades OWASP Top 10 | Riesgo | Revisión OWASP en el Sprint 3; permisos y autenticación probados en el Sprint 4 | Revisión OWASP y pruebas de permisos |
| RSK-08: sobrecostos frente al presupuesto | Riesgo | Sin costos ejecutados registrados | Contingencia del 12 % y control de costos por concepto |
| RSK-10: baja adopción por parte de los conductores | Riesgo | Sin materialización registrada | Validación con conductores |
| RSK-11: conectividad limitada (2G/3G) | Riesgo | Sin materialización registrada | Requisito de baja velocidad documentado en el Acta |
| RSK-16: exposición de credenciales de APIs de terceros | Riesgo | Sin materialización registrada | Revisión de credenciales antes de la entrega del repositorio |
| D1 y D2: errores HTTP 500 al registrar pedidos y optimizar rutas | Incidente | Impiden registrar pedidos y optimizar rutas en el backend | Corrección verificada en el parche; integración a `main` mediante pull request |
| D4: menú lateral abierto en celular | Incidente | Afecta el uso desde celular | Corrección aplicada en el parche |
| IMP-001, IMP-002, IMP-003 | Impedimento (Sprint 1) | Retrasos en organización, coordinación y uso de Jira | Resueltos |
| Impedimentos de los sprints 2 a 4 | Impedimento | Ninguno registrado en los documentos | No aplica |

**Impedimentos críticos al cierre:** ninguno en los documentos de los sprints.

---

## 4. Evaluación del Éxito y Cierre

**Satisfacción de los interesados (Stakeholders):** la evidencia de aceptación disponible es la finalización de los siete módulos en Jira y las revisiones de cada sprint, que confirman la entrega del alcance a DistriRápido S.A.C.

**Satisfacción y reconocimiento del equipo:** el mood chart del documento 05 registra un estado de ánimo bueno (4 de 5) en los sprints 1 a 4 para los cinco integrantes. Las retrospectivas de los sprints 1 a 4 registran aprendizajes y acciones.

**Transición operativa y cierre administrativo:**

- **Código y repositorio:** `MaylonRicaldi/EcoLima`, rama `main`.
- **Despliegue:** frontend en Vercel y backend en Render. La disponibilidad se verifica con `GET /health` durante 7 días, según el protocolo del documento 03.
- **Documentación de operación:** documentos de inicio, de planificación y de cada sprint en `docs/`.
- **Mantenimiento y soporte:** costo operativo de S/ 120 000 anuales según el Acta.
- **Acta de cierre:** firma del director del proyecto según el Acta de Constitución.

---

*Versión del documento: 1.0.0*

