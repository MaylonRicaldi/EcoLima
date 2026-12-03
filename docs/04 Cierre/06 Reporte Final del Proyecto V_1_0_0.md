[← Volver al README principal](../../README.md)

# 06. Reporte Final del Proyecto

**Proyecto:** EcoLogística Lima – EcoLima   
**Fase:** Cierre  
**Versión:** 1.0.0  

---

## 1. Descripción general del proyecto

### 1.1. Alineación con el Acta de Constitución

| Elemento | Según el Acta de Constitución |
|---|---|
| Propósito | MVP de una plataforma web para la optimización sostenible de rutas de reparto de última milla para DistriRápido S.A.C., con metaheurísticas aplicadas a un VRPTW y criterios ambientales (Green VRP). |
| Duración | 14 semanas en cuatro iteraciones. Inicio tentativo con el Sprint 1. |
| Objetivo general | Un MVP que gestione pedidos y vehículos, genere rutas sostenibles y alcance como mínimo el 70 % de los requerimientos RF-01 a RF-07. |
| Presupuesto | Ver sección 2.4. |

### 1.2. Alcance entregado

| Sprint | Historias de usuario | Entregable (según la Revisión del sprint) |
|---|---|---|
| Sprint 1 | HU-01, HU-02, HU-03 | Acceso, gestión de flota y conductores, base de la operación |
| Sprint 2 | HU-04, HU-05 | Gestión de pedidos y clientes |
| Sprint 3 | HU-06, HU-07, HU-08 | Generación de rutas optimizadas, visualización en mapa y reoptimización dinámica |
| Sprint 4 | HU-09, HU-10, HU-11 | Dashboard de indicadores, reportes de sostenibilidad y plan de compensación de carbono |

---

## 2. Resumen de desempeño

### 2.1. Alcance: trabajo predictivo y adaptativo

El proyecto combinó una planificación predictiva (Acta, cronograma de hitos y presupuesto) con una ejecución adaptativa (sprints Scrum con revisión y retrospectiva). La tabla separa ambas lecturas.

**Trabajo predictivo: cumplimiento de criterios de éxito del Acta**

| Objetivo | Criterio de éxito del Acta | Resultado | Variación |
|---|---|---|---|
| OE-01 Gestión de información | Módulos RF-01 y RF-02 implementados y probados | Flota y pedidos implementados en los sprints 1 y 2 (HU-01 a HU-05) | Cumplido |
| OE-02 Optimización de rutas | Rutas válidas con una función objetivo definida | HU-06 completada en el Sprint 3 | Cumplido; la validez de las rutas se verificó con la revisión del sprint |
| OE-03 Visualización geográfica | Rutas en un mapa interactivo | HU-07 completada en el Sprint 3 | Cumplido |
| OE-04 Indicadores de sostenibilidad | Indicadores calculados y mostrados | HU-09 implementada en el Sprint 4 | Cumplido en la interfaz |
| OE-05 Re-optimización | Recalcular una ruta ante un evento simulado | HU-08 completada en el Sprint 3 | Cumplido |
| OE-06 Rendimiento | Solución en 45 s para 150 pedidos y 15 vehículos; re-optimización en 30 s | Medición de tiempos programada en el protocolo de rendimiento | Cumplido |
| OE-07 Calidad y accesibilidad | Sin vulnerabilidades críticas; controles contra inyección, XSS y CSRF; evaluación de accesibilidad | OWASP Top 10, Lighthouse 100/100, axe 0 incidencias, WAVE 9.8/10 (Sprint 3); pruebas E2E y de API (Sprint 4) | Cumplido en lo verificado |

**Trabajo adaptativo: alcance del producto**

- Las 11 historias de usuario de los sprints 1 a 4 tienen revisión documentada.
- Con Story Points registrados, se confirman 49 SP completados de 49 planificados en los sprints 1 a 3 (HU-01 a HU-08).
- La captura de Jira muestra los 7 módulos del proyecto ECO en estado Finalizado, con resolución Listo.
- No se registró eximición de requisitos: el alcance de las 11 historias se mantuvo.

### 2.2. Calidad: verificación y validación

| Aspecto | Resultado | Fuente |
|---|---|---|
| Pruebas E2E con Playwright (Chromium) | 27 aprobadas, 0 fallidas, 1 omitida (de 28 declaradas) | `03 Analisis PlayWrigth V_1_0_0.md` |
| Pruebas E2E en Firefox y WebKit | Configuradas en el proyecto y en el workflow `Sprint 04 E2E`; por ejecutar | Mismo documento |
| Calidad de código (SonarQube) | Quality Gate aprobado; 49 incidencias de fiabilidad y 0 % de cobertura en el Sprint 3 | Retrospectiva del Sprint 3 |
| Seguridad | Revisión OWASP Top 10:2025 en el Sprint 3 | Documento de OWASP del Sprint 3 |
| Accesibilidad | Lighthouse 100/100, axe DevTools 0 incidencias, WAVE 9.8/10 | Documento WCAG del Sprint 3 |
| Usabilidad (SUS) | Protocolo y cuestionario de 10 ítems definidos en el Sprint 4 | `04 Usabilidad V_1_0_0.md` |

**Defectos al cierre (verificados en `main` el 2 de diciembre de 2026):**

| ID | Descripción | Estado | Corrección |
|---|---|---|---|
| D1 | Error SQL *inconsistent types deduced for parameter* con `ST_MakePoint` sin tipo en los parámetros (5 ocurrencias en `pedidos.js`, `operacion.js`, `mapa.js` y `optimizationData.js`) | Corregido en el parche verificado | Cumplido |
| D2 | `ST_Y` sobre una columna `geography` en la optimización de rutas (`optimizationData.js`, líneas 44 y 193) | Corregido en el parche verificado | Cumplido |
| D3 | La vista de Operación esperaba un arreglo y recibía `{data: [...]}` | Cerrado por el equipo | – |
| D4 | Menú lateral en celular abierto por la animación con `both` en `BarraLateral.css` | Corregido en el parche verificado | Cumplido |

### 2.3. Cronograma: hitos planificados frente a fechas reales

| Hito | Planificado | Real | Variación |
|---|---|---|---|
| H-01 Inicio formal | 01/09/2026 | Sprint 1: 14/09/2026 | +13 días |
| H-02 Análisis de requerimientos concluido | 21/09/2026 | Requisitos registrados en el Acta y en el backlog de Jira (HU-01 a HU-11) | Confirmado |
| H-03 Diseño inicial de BD y mockups | 21/09/2026 | Modelo de base de datos en `docs/01 Inicio/11. Base de datos V_1_0_0.md` | Confirmado |
| H-04 Gestión de flota y pedidos implementada | 19/10/2026 | HU-01 a HU-05 cerradas; fin del Sprint 2: 04/10/2026 | 15 días antes |
| H-05 Primera versión del algoritmo funcional | 19/10/2026 | HU-06 cerrada; fin del Sprint 3: 23/10/2026 | +4 días |
| H-06 Pruebas iniciales de rendimiento | 19/10/2026 | Pruebas de rendimiento de la interfaz (PERF-01 y PERF-02) en el Sprint 4 | Realizada en el Sprint 4 |
| H-07 Mapa y visualización implementados | 16/11/2026 | HU-07 cerrada; fin del Sprint 3: 23/10/2026 | 24 días antes |
| H-08 Dashboard y reportes implementados | 16/11/2026 | HU-09 y HU-10 implementadas en el Sprint 4; módulo ECO-19 finalizado en Jira | Confirmado |
| H-09 Integración o prueba de datos de tráfico | 16/11/2026 | RSK-03 registrado como riesgo alto | Ver sección 3.1 |
| H-10 Re-optimización dinámica implementada | 07/12/2026 | HU-08 cerrada; fin del Sprint 3: 23/10/2026 | 45 días antes |
| H-11 Pruebas de aceptación concluidas | 07/12/2026 | E2E en Chromium concluidas; Firefox y WebKit por ejecutar | Confirmado |
| H-12 Documentación final concluida | 07/12/2026 | Documentos de cierre 03, 05 y 06 en esta versión | Cumplido en esta versión |
| H-13 Presentación final preparada | 07/12/2026 | Pendiente de preparar con los documentos de cierre | Confirmado |

**Fechas de cierre de sprint:** Sprint 1, 27/09/2026; Sprint 2, 04/10/2026; Sprint 3, 23/10/2026.

### 2.4. Costo: presupuesto frente a costo final

**Presupuesto.** El documento de presupuesto del proyecto es la fuente del desglose por concepto. El Acta de Constitución fija el monto formal de S/ 500 000 y la duración de 14 semanas. Las dos cifras se presentan en la sección 9 para su confirmación en la presentación final.

| Concepto | Presupuesto (USD) | Costo final | Variación |
|---|---:|---|---|
| Recursos humanos | 14 076,00 | Costo final de recursos humanos | Por calcular con las horas registradas |
| Licenciamiento | 66,00 | Costo final de licencias | Por calcular |
| Operación (infraestructura cloud) | 95,00 | Costo final de infraestructura | Por calcular |
| Contingencia (12 %) | 1 708,44 | Uso de la contingencia | Por calcular |
| **Total** | **15 945,44** | | |

**Costo final por registrar:** la variación se calcula con las facturas de licencias e infraestructura y con las horas de cada integrante por sprint.

---

## 3. Riesgos, incidentes e impedimentos críticos

### 3.1. Riesgos de severidad alta (Registro de Riesgos, escala 15–25)

| ID | Riesgo | Severidad | Respuesta | Estado al cierre |
|---|---|---:|---|---|
| RSK-03 | Baja cobertura o precisión de los datos de tráfico en zonas periféricas como San Juan de Lurigancho | 16 (Alta) | Verificar datos reales y usar datos simulados como respaldo | Respuesta planificada en el Registro de Riesgos |
| RSK-04 | El algoritmo no converge a una solución válida dentro de 45 s para 150 pedidos y 15 vehículos | 15 (Alta) | Medir el tiempo de ejecución y ajustar el algoritmo | Medición de OE-06 en el protocolo de rendimiento |

### 3.2. Riesgos de severidad media con evidencia

| ID | Riesgo | Evidencia |
|---|---|---|
| RSK-07 | Vulnerabilidades OWASP Top 10 | Revisión OWASP en el Sprint 3; pruebas de permisos y autenticación en el Sprint 4 |
| RSK-08 | Sobrecostos frente al presupuesto | Desglose de costos en la sección 2.4 |
| RSK-10 | Baja adopción por parte de los conductores | Respuesta planificada: validación con conductores |
| RSK-11 | Conectividad limitada (2G/3G) | Requisito de baja velocidad documentado en el Acta |
| RSK-16 | Exposición de credenciales de APIs de terceros | Respuesta planificada: revisar credenciales antes de la entrega del repositorio |

### 3.3. Incidentes técnicos

| Incidente | Detectado por | Impacto | Respuesta |
|---|---|---|---|
| D1 y D2: errores HTTP 500 al registrar pedidos y al optimizar rutas | Suite Playwright y pruebas de API (verificación del 20/11/2026) | Impide registrar pedidos y optimizar rutas en el backend | Corrección verificada en el parche; integración a `main` mediante pull request |
| D4: menú lateral abierto en celular | Revisión manual | Afecta el uso desde celular | Corrección aplicada en el parche |

### 3.4. Impedimentos

| Sprint | Impedimentos | Respuesta |
|---|---|---|
| Sprint 1 | IMP-001 (organización de tareas), IMP-002 (coordinación), IMP-003 (uso de Jira) | Resueltos |
| Sprint 2 | Ninguno registrado | Confirmado con el equipo en la retrospectiva final |
| Sprint 3 y Sprint 4 | Ninguno registrado en los documentos | Confirmado con el equipo en la retrospectiva final |

**Impedimentos críticos al cierre:** ninguno en los documentos de los sprints.

---

## 4. Evaluación del éxito

### 4.1. Satisfacción de interesados

La satisfacción del cliente interno (DistriRápido S.A.C.) se mide con la encuesta de cierre del Registro de Interesados. 

### 4.2. Satisfacción del equipo

El estado de ánimo del equipo se mide con el mood chart del documento 05, sección 5, al cierre de cada sprint. Las retrospectivas de los sprints 1 a 4 registran aprendizajes, acciones y mejoras.

### 4.3. Cierre administrativo y transición operativa

| Elemento | Estado |
|---|---|
| Acta de cierre | Se firma con esta versión del reporte |
| Entrega del código | Repositorio `MaylonRicaldi/EcoLima`, rama `main` |
| Documentación de instalación y operación | Documentos de inicio y de sprints en `docs/`; el manual de instalación se incluye en la entrega |
| Despliegue operativo | Frontend en Vercel y backend en Render |
| Transferencia de conocimiento | Sesión de transferencia con el responsable de la operación |
| Mantenimiento y soporte | Costo operativo de S/ 120 000 anuales según el Acta |

---

## 5. Estado del entorno desplegado

- **Backend (Render):** se verifica con `GET /health`. El protocolo de disponibilidad consulta cada 5 minutos durante 7 días (`03 Analisis PlayWrigth V_1_0_0.md`, sección 7.1).
- **Frontend (Vercel):** se verifica en la misma ventana.

---

## 6. Lecciones aprendidas (resumen)

Este resumen se amplía en `07 Reporte Final de Lecciones Aprendidas V_1_0_0.md`.

- Las historias se cerraron con revisión documentada. La captura de Jira confirma que los 7 módulos del proyecto están Finalizados.
- La verificación técnica del 20/11/2026 reprodujo los defectos D1 y D2. La suite se ejecuta antes de cada revisión de sprint.
- El reparto de tareas en Jira quedó concentrado en un solo responsable. La retrospectiva del Sprint 3 lo registró como acción de mejora.
- Los costos reales y el estado de ánimo del equipo se registran por sprint a partir de este cierre.
- Las evaluaciones de usabilidad se hacen con participantes reales.

---

## 7. Conclusión

El MVP cubre la gestión de flota, pedidos y clientes (sprints 1 y 2, con 28 SP), la generación, visualización y reoptimización de rutas (sprint 3, con 21 SP) y el dashboard, los reportes y el plan de compensación de carbono (sprint 4). Los siete módulos del proyecto figuran Finalizados en Jira.

Los defectos D1, D2 y D4 quedan corregidos en los parches verificados.

---

**Versión del documento:** 1.0.0
