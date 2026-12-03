[← Volver al README Principal](../../README.md)

# 01. Reporte de Estado del Proyecto

**Proyecto:** EcoLogística Lima – EcoLima  
**Organización cliente:** DistriRápido S.A.C.  
**Curso:** Taller de Proyectos 2  
**Responsable del proyecto:** Diego Marlon Quispe Povis  
**Metodología de trabajo:** Scrum  
**Fecha de corte:** 19/11/2026  
**Versión del documento:** 1.0.0  
**Estado general:** En ejecución; cierre sujeto a validaciones y evidencias pendientes

---

## Resumen ejecutivo

EcoLima es una solución web orientada a la gestión de operaciones logísticas y a la optimización sostenible de rutas de distribución de última milla. El producto contempla la administración de usuarios, flota, conductores, clientes y pedidos; la generación, visualización y reoptimización de rutas; y funciones de seguimiento de indicadores, reportes de sostenibilidad y compensación de carbono.

Al corte del 19 de noviembre de 2026, el repositorio contiene la implementación separada de frontend, backend y base de datos, además de documentación de inicio, planificación y cuatro sprints. Los documentos de revisión de los Sprints 1 y 2 registran cinco historias de usuario completadas (HU-01 a HU-05), equivalentes a 28 Story Points. Para las historias HU-06, HU-07 y HU-08 del Sprint 3, la revisión disponible describe las funcionalidades y sus criterios de verificación, pero deja su estado definitivo sujeto a la evidencia de Jira y de pruebas. En el Sprint 4 se identifican implementaciones para HU-09, HU-10 y HU-11; no obstante, su aceptación final sigue condicionada a validaciones funcionales en el entorno desplegado, pruebas con datos controlados y evidencias de aceptación.

El presupuesto de planificación documentado asciende a **USD 15,945.44**, incluida una reserva de contingencia de USD 1,708.44. No se encontró un registro de costos reales ejecutados, por lo que no es posible informar gasto acumulado, variación presupuestaria ni consumo de la reserva. El estado de cronograma presenta hitos calendarizados como estimaciones provisionales en el Acta de Constitución; algunos hitos con fecha objetivo 19/10/2026 y 16/11/2026 requieren confirmación de cumplimiento, mientras que los hitos finales con fecha estimada 07/12/2026 aún se encuentran dentro del horizonte previsto a la fecha de corte.

**Evaluación general:** avance técnico significativo y funcionalidades principales incorporadas al repositorio, con brechas de trazabilidad y validación que impiden declarar concluido el proyecto o afirmar que todas las historias cumplen la Definition of Done.

## 1. Información de Alcance

### 1.1. Logros completados

| Área / historia | Resultado documentado al corte | Estado sustentado |
|---|---|---|
| HU-01 – Acceso y autenticación | Inicio de sesión, control de intentos fallidos, bloqueo, expiración de sesión y acceso según rol. | Finalizada en el informe del Sprint 1. |
| HU-02 – Gestión de flota | Registro, consulta y administración de vehículos para las operaciones logísticas. | Finalizada en el informe del Sprint 1. |
| HU-03 – Gestión de conductores | Registro, consulta y actualización de información de conductores. | Finalizada en el informe del Sprint 1. |
| HU-04 – Gestión de pedidos | Registro y administración de pedidos con datos de cliente, ubicación, peso, volumen, prioridad y ventana horaria. | Finalizada en la revisión del Sprint 2. |
| HU-05 – Gestión de clientes | Registro, consulta y actualización de clientes y destinatarios. | Finalizada en la revisión del Sprint 2. |
| HU-06 – Generación de rutas optimizadas | Funcionalidad incluida en el alcance del Sprint 3 para generar rutas según pedidos y restricciones operativas. | La revisión remite la aceptación a evidencias de Jira y pruebas; no se confirma un estado final inequívoco. |
| HU-07 – Visualización de rutas en mapa | Funcionalidad incluida en el Sprint 3 para representar gráficamente los recorridos. | La revisión remite la aceptación a evidencias de Jira y pruebas; no se confirma un estado final inequívoco. |
| HU-08 – Reoptimización dinámica | Funcionalidad incluida en el Sprint 3 para actualizar rutas ante cambios operativos. | La revisión remite la aceptación a evidencias de Jira y pruebas; no se confirma un estado final inequívoco. |
| HU-09 – Dashboard de indicadores | Se identifica una vista de dashboard y el endpoint `GET /dashboard`, con indicadores operativos y ambientales agregados. | Implementación identificada; validación de roles y contraste con PostgreSQL pendientes. |
| HU-10 – Reportes de sostenibilidad | Se identifican servicios y rutas para listar, registrar y consultar reportes. También se documenta la incorporación de generación CSV y descarga mediante `GET /reportes/:id/descargar`. | Implementación identificada; aplicación de migración y validación real de generación, descarga y permisos pendientes. |
| HU-11 – Plan de compensación de carbono | Se identifican operaciones para consultar impacto, calcular compensación y registrar planes, con factor de referencia de 22 kg de CO₂ por árbol al año. | Implementación identificada; validación con datos controlados y comprobación de resultados pendientes. |

Los Sprints 1 y 2 documentan cinco historias completadas y 28 Story Points. No se suman como completadas las historias de los Sprints 3 y 4 porque la documentación disponible no acredita de forma concluyente su aceptación final.

### 1.2. Cambios al alcance (adiciones, eliminaciones o modificaciones)

- No se encontró un registro formal de solicitudes de cambio aprobadas que documente adiciones o eliminaciones del alcance base del proyecto.
- Durante el Sprint 4 se documentaron ajustes técnicos para fortalecer el alcance previsto de HU-10 y HU-11: generación y persistencia del contenido CSV descargable, y redondeo hacia arriba del cálculo de árboles equivalentes mediante `CEIL`. Estos ajustes se presentan como correcciones o precisiones de implementación de funcionalidades ya previstas, no como cambios formales aprobados al alcance.
- La revisión del Sprint 4 distingue expresamente entre registrar metadatos de un reporte y generar un archivo recuperable. La validación de este último comportamiento sigue pendiente.
- No se documentan requisitos formalmente eximidos o eliminados al corte.

### 1.3. Información de calidad (defectos o incidentes detectados)

| Fuente / área | Hallazgo documentado | Situación y efecto en el estado |
|---|---|---|
| SonarQube – Sprint 3 | El análisis inicial registró 49 incidencias de fiabilidad, 3 de mantenibilidad, 1 incidencia de seguridad, 0 % de cobertura y 0.5 % de duplicación; el Quality Gate figuró como aprobado. | El documento de calidad describe la atención de las incidencias como un escenario de remediación simulado. No debe interpretarse como una segunda medición real ni como evidencia de cobertura alcanzada. |
| Pruebas automatizadas – Sprint 4 | Se documentan 34 pruebas de backend aprobadas, build de frontend aprobado y dos pruebas locales críticas aprobadas en Chromium (protección de `/dashboard` y autenticación visual). | Son resultados consignados en el análisis de pruebas del Sprint 4; no acreditan por sí solos la aceptación integral de HU-09, HU-10 y HU-11. |
| Compatibilidad de navegadores | Firefox y WebKit se encuentran declarados en la configuración y el workflow de CI. | La ejecución local completa en ambos navegadores permanece pendiente según el reporte del Sprint 4. |
| HU-09 – Dashboard | Falta contrastar los valores agregados de la interfaz con consultas directas a PostgreSQL y validar los roles autorizados en el entorno de pruebas o producción. | Riesgo de discrepancias de datos o permisos no descartado mediante evidencia de aceptación. |
| HU-10 – Reportes | Se requiere aplicar la migración de Sprint 4 y comprobar generación, persistencia, descarga y permisos con datos controlados. | La historia no debe declararse aceptada hasta verificar que el archivo generado sea recuperable y contenga los datos esperados. |
| HU-11 – Compensación | Se requiere validar los cálculos con los casos de prueba indicados en la revisión (22, 44, 50, 100, 220 y 500 kg) en frontend, backend y base de datos. | La implementación está identificada, pero la evidencia de validación funcional completa está pendiente. |
| Usabilidad | El documento SUS define instrumento, tareas y método, pero no contiene cuestionarios respondidos ni puntuaciones. | No existe puntaje SUS verificable al corte; no corresponde asignar una calificación de usabilidad. |
| Rendimiento y accesibilidad | Se documenta la necesidad de mediciones repetidas de TTFB, FCP y LCP y de volver a escanear accesibilidad después de aplicar correcciones. | No se dispone de resultados cuantitativos finales suficientes para afirmar el cumplimiento de estos aspectos. |

No se identificó en los documentos revisados un registro consolidado de defectos abiertos con severidad, responsable y fecha objetivo. Los puntos anteriores son brechas de validación y hallazgos documentados; no todos constituyen defectos confirmados.

## 2. Información de Cronograma

### 2.1. Actividades e hitos planificados y estado observado

El Acta de Constitución indica que las fechas calendario de los hitos fueron estimaciones provisionales, calculadas a partir de un inicio tentativo el 01/09/2026, y que debían confirmarse con el cronograma académico oficial. Por tanto, las fechas siguientes se utilizan como línea de referencia documental y no como una línea base formal aprobada.

| Hito / actividad | Fecha planificada documentada | Resultado / evidencia disponible al 19/11/2026 | Estado |
|---|---:|---|---|
| H-01 – Inicio formal del proyecto | 01/09/2026 | Se cuenta con artefactos de inicio y planificación fechados desde agosto y septiembre de 2026. | Evidencia documental disponible. |
| H-02 – Análisis de requerimientos concluido | 21/09/2026 | Se encuentran documentados requisitos funcionales, no funcionales, usuarios y reglas de negocio. | Documentación disponible; no hay acta de aceptación del hito. |
| H-03 – Diseño inicial de BD y mockups | 21/09/2026 | Se encuentra documentado el modelo de base de datos y el modelo C4. | Documentación disponible; no hay acta de aceptación del hito. |
| Sprints 1 y 2 – Base de acceso, flota, conductores, pedidos y clientes | Sprint 1: 14/09/2026–27/09/2026; Sprint 2: 28/09/2026–04/10/2026 | Los documentos de revisión registran ambos sprints cerrados y cinco historias completadas (28 Story Points). | Completado según los informes de sprint. |
| H-04, H-05 y H-06 – Flota/pedidos, algoritmo inicial y pruebas de rendimiento | 19/10/2026 | El Sprint 3 cerró documentalmente el 23/10/2026 y abordó generación, visualización y reoptimización de rutas. La aceptación individual de HU-06 a HU-08 queda sujeta a evidencias de Jira y pruebas. | Fecha objetivo anterior al cierre documental del Sprint 3; cumplimiento exacto del hito no acreditado. |
| H-07 – Mapa y visualización implementados | 16/11/2026 | La revisión del Sprint 3 contempla visualización en mapa; la aceptación se remite a evidencias de Jira y pruebas. | Requiere confirmación; no se acredita cierre formal del hito. |
| H-08 – Dashboard y reportes implementados | 16/11/2026 | En el Sprint 4 se identifican dashboard y servicios de reportes, con validaciones pendientes. | Implementación identificada; aceptación final pendiente. |
| H-09 – Integración/prueba de datos de tráfico | 16/11/2026 | No se encontró evidencia concluyente de cierre del hito en los documentos de corte. | Pendiente de confirmar. |
| H-10 – Reoptimización dinámica implementada | 07/12/2026 | La fecha es posterior al corte. HU-08 está incluida en Sprint 3, pero su aceptación final no queda acreditada por la revisión disponible. | Hito futuro respecto al corte; requiere confirmar la línea base y el avance. |
| H-11 – Pruebas de aceptación concluidas | 07/12/2026 | Persisten validaciones funcionales, E2E, SUS y comprobaciones de HU-09 a HU-11. | En curso / pendiente. |
| H-12 – Documentación final concluida | 07/12/2026 | Existen documentos de inicio, planificación y sprints; los artefactos de cierre se encuentran en elaboración. | En curso. |
| H-13 – Presentación final preparada | 07/12/2026 | No se encontró evidencia de una presentación final concluida al corte. | Pendiente. |

### 2.2. Causa raíz de las desviaciones

La documentación permite identificar factores que explican el riesgo de desviación, pero no cuantifica días de retraso por actividad ni confirma una desviación definitiva de todos los hitos:

1. **Validación técnica posterior a la implementación:** en el Sprint 4 se detectó que la existencia de componentes y endpoints no era suficiente para cerrar HU-09, HU-10 y HU-11; se requieren pruebas con datos controlados, permisos y persistencia real.
2. **Dependencias de integración:** el dashboard, los reportes y la compensación dependen de datos consistentes de pedidos, rutas, indicadores y base de datos. La validación conjunta requiere disponer de un entorno de pruebas con información controlada.
3. **Evidencia incompleta de aceptación:** las revisiones de los Sprints 3 y 4 señalan que los estados de Jira, resultados de pruebas y evidencias deben vincularse antes de declarar terminadas las historias.
4. **Calidad y pruebas automatizadas:** fue necesario incorporar y configurar Playwright y ampliar la validación automatizada. La ejecución en Chromium cuenta con resultados parciales, mientras que Firefox y WebKit y las mediciones de rendimiento permanecen pendientes.
5. **Gestión del trabajo y coordinación:** las retrospectivas previas identifican oportunidades de mejora en la distribución de tareas, comunicación, revisión entre integrantes y registro de evidencias.

Estas causas se consideran factores documentados o inferencias razonables a partir de los pendientes. No se dispone de un análisis cuantitativo de ruta crítica que permita atribuir un número exacto de días a cada causa.

### 2.3. Impacto en próximos hitos o en la ruta crítica

- La aceptación pendiente de HU-09 y HU-10 puede afectar la preparación de los reportes, tableros y demostración final, porque requiere validar datos, permisos y recuperación de archivos.
- La validación de HU-11 depende de la migración de base de datos y de pruebas de cálculo con datos controlados. Si no se completa oportunamente, puede afectar la demostración de sostenibilidad y compensación.
- Las pruebas E2E, la evaluación SUS y las evidencias de aceptación son dependencias para el hito de pruebas de aceptación (H-11) y para la documentación final (H-12).
- La falta de confirmación de HU-06 a HU-08 en Jira impide asegurar que los hitos de mapa, visualización y reoptimización estén formalmente cerrados.
- La ruta crítica exacta no está cuantificada en los artefactos disponibles. Los impactos descritos son dependencias funcionales y de cierre identificadas, no un cálculo CPM actualizado.

### 2.4. Acciones correctivas o preventivas planificadas

| Acción | Tipo | Propósito / evidencia de cierre |
|---|---|---|
| Ejecutar pruebas funcionales de HU-09 con cuentas de los roles autorizados y contrastar los indicadores con consultas SQL de PostgreSQL. | Correctiva | Matriz de resultados, capturas y registro del ambiente y commit evaluados. |
| Aplicar la migración de Sprint 4 en la base de pruebas y comprobar la generación, persistencia y descarga de cada tipo de reporte de HU-10. | Correctiva | Archivo CSV recuperado, contenido validado y pruebas de permisos. |
| Ejecutar los casos de cálculo de compensación indicados en la revisión de Sprint 4 en frontend, backend y base de datos. | Correctiva | Resultados comparables para 22, 44, 50, 100, 220 y 500 kg. |
| Completar y ejecutar la suite E2E; conservar reportes HTML, capturas y trazas. | Correctiva / preventiva | Resumen de pruebas aprobadas, fallidas y omitidas, por navegador. |
| Ejecutar la validación en Firefox y WebKit y medir TTFB, FCP, LCP y tiempos de API en un entorno identificado. | Preventiva | Reporte reproducible con navegador, fecha, ambiente y número de ejecuciones. |
| Aplicar el cuestionario SUS a participantes reales y calcular el promedio únicamente con respuestas válidas. | Correctiva | Cuestionarios codificados, matriz de respuestas y cálculo verificable. |
| Actualizar Jira con el estado real de cada historia y adjuntar criterios, pruebas y evidencias de aceptación. | Preventiva | Historias con trazabilidad entre requisito, implementación y evidencia. |
| Confirmar con el cronograma académico las fechas oficiales y actualizar hitos, dependencias y responsables. | Preventiva | Cronograma validado y registro de cambios de línea base, si corresponde. |

## 3. Información de Costos

### 3.1. Fondos ejecutados en este periodo

El presupuesto de planificación disponible presenta los siguientes importes:

| Categoría | Presupuesto estimado (USD) |
|---|---:|
| Recursos humanos (CAPEX) | 14,076.00 |
| Licenciamiento y herramientas | 66.00 |
| Infraestructura cloud y servicios (OPEX) | 95.00 |
| **Subtotal del proyecto** | **14,237.00** |
| Reserva de contingencia (12 %) | 1,708.44 |
| **Presupuesto total estimado** | **15,945.44** |

**Fondos ejecutados en el periodo:** no determinables con la información disponible. El repositorio contiene una estimación presupuestaria por roles, horas, herramientas e infraestructura, pero no presenta facturas, partes de horas, registros de consumo cloud ni un reporte de ejecución real por sprint. Por ello, no se informa un gasto real de USD 0.00 ni se calcula una variación monetaria.

### 3.2. Causa raíz de la variación (mano de obra, materiales o estimaciones)

No es posible establecer una causa raíz de variación real porque no se dispone de costos ejecutados comparables con el presupuesto. La estimación asigna la mayor parte del costo a recursos humanos (660 horas planificadas y USD 14,076.00), mientras que licencias y herramientas representan USD 66.00 e infraestructura USD 95.00. No se proporcionaron partes de horas por integrante, cambios de tarifa, consumos efectivos ni comprobantes que permitan verificar esas estimaciones.

### 3.3. Impacto en el presupuesto general o reserva de contingencia

- El presupuesto total estimado de referencia es USD 15,945.44, con una reserva de contingencia de USD 1,708.44.
- No se puede determinar el saldo disponible ni el porcentaje consumido de la reserva sin información de gastos reales y autorizaciones de uso.
- No existe evidencia suficiente para afirmar que el proyecto se encuentre por debajo, dentro o por encima del presupuesto.
- La necesidad de completar pruebas, validaciones y documentación puede requerir esfuerzo adicional; sin partes de horas ni estimaciones actualizadas no corresponde convertir ese esfuerzo en un costo monetario.

### 3.4. Acciones correctivas o preventivas planificadas

1. Registrar las horas reales dedicadas por rol y por sprint, diferenciando desarrollo, pruebas, correcciones y gestión.
2. Consolidar comprobantes y consumos reales de licencias, servicios cloud, dominio e infraestructura.
3. Comparar los costos reales con los importes presupuestados por categoría y documentar las causas de cualquier diferencia.
4. Registrar cualquier uso de la reserva de contingencia con motivo, importe, aprobación y saldo actualizado.
5. Actualizar la proyección de costo al cierre cuando se conozcan las horas y recursos pendientes.

## 4. Proyección (Look Ahead)

### 4.1. Logros / entregables planificados para el próximo periodo

| Entregable o actividad | Resultado esperado | Dependencia / criterio de finalización |
|---|---|---|
| Validación integral de HU-09 – Dashboard | Indicadores consistentes con los datos almacenados y acceso correcto según rol. | Pruebas con cuentas autorizadas y contraste de API con PostgreSQL. |
| Cierre verificable de HU-10 – Reportes | Generación, persistencia y descarga de CSV con contenido correcto. | Aplicar migración en base de pruebas; verificar tipos, permisos y archivo descargado. |
| Cierre verificable de HU-11 – Compensación | Cálculos y planes registrados correctamente. | Ejecutar los casos de prueba documentados y contrastar frontend, backend y base de datos. |
| Cierre de pruebas E2E | Suite ampliada y resultados conservados como evidencia. | Ejecutar los flujos críticos; completar validación de navegadores configurados. |
| Evaluación SUS | Resultado cuantitativo de usabilidad basado en participantes reales. | Aplicar los 10 ítems y conservar respuestas originales codificadas. |
| Confirmación de HU-06, HU-07 y HU-08 | Estado de aceptación coherente con implementación, pruebas y Jira. | Verificar tickets y adjuntar evidencias por historia. |
| Documentación y preparación del cierre | Reportes de cierre, trazabilidad y presentación final. | Consolidar datos validados y enlazar los artefactos desde el README. |

### 4.2. Costos planificados para el próximo periodo

No se encontró una estimación desglosada de costos para el siguiente periodo. El presupuesto general disponible es una estimación inicial y no contiene una distribución por sprint ni un pronóstico actualizado de horas pendientes. Los costos del próximo periodo deberán calcularse después de estimar el esfuerzo restante por rol y confirmar los recursos de pruebas e infraestructura necesarios. No se asignan importes supuestos.

## 5. Riesgos, Incidentes y Comentarios

### 5.1. Riesgos relevantes para el cierre

| Riesgo | Referencia / situación | Respuesta o seguimiento requerido |
|---|---|---|
| Precisión y disponibilidad de datos de tráfico | RSK-03, severidad alta en el registro inicial. La cobertura de datos de tráfico en tiempo real puede afectar la calidad de las rutas. | Verificar fuentes disponibles y conservar un mecanismo alternativo con tiempos históricos o carga manual, según el diseño del proyecto. |
| Convergencia y rendimiento del algoritmo | RSK-04, severidad alta. El algoritmo debe respetar el límite de ejecución definido en los requisitos no funcionales. | Ejecutar pruebas de carga y registrar tiempos y validez de las soluciones con escenarios controlados. |
| Calidad de direcciones y coordenadas | RSK-05. Direcciones incompletas o coordenadas incorrectas pueden generar rutas imprecisas. | Validar referencias y coordenadas antes de generar rutas y documentar las correcciones. |
| Seguridad y protección de datos | RSK-06 y RSK-07. El proyecto maneja datos de clientes y conductores y debe conservar autenticación, autorización y controles de seguridad. | Revisar permisos en backend, análisis de seguridad y evidencia de pruebas antes del cierre. |
| Retrasos por dependencias entre iteraciones | RSK-09. La integración de mapa, dashboard, reportes y pruebas depende de módulos y datos previos. | Dar seguimiento a dependencias, responsables y fechas; priorizar las validaciones que condicionan la aceptación. |
| Usabilidad y adopción | RSK-10. La aceptación de la interfaz requiere evaluación con usuarios reales. | Aplicar SUS y registrar observaciones verificables; no asignar un puntaje sin respuestas. |
| Sobrecostos y consumo de recursos | RSK-08 y RSK-14. No hay ejecución real de costos que permita conocer la exposición actual. | Registrar horas y consumos reales y compararlos con el presupuesto y la reserva. |

Los riesgos anteriores provienen del registro de riesgos de planificación y de las brechas identificadas en las revisiones de sprint. Su estado residual y la efectividad de las respuestas deben actualizarse en el registro correspondiente; no se les asigna una probabilidad residual no documentada.

### 5.2. Incidentes e impedimentos

- El registro de impedimentos del Sprint 2 indica que no se registraron impedimentos para ese sprint en la información disponible.
- El Sprint 1 documenta dificultades iniciales de organización y coordinación, atendidas mediante redistribución de tareas y asignación de responsabilidades. Estas observaciones corresponden a impedimentos de gestión de aquel periodo, no a incidentes técnicos vigentes confirmados al corte.
- Para los Sprints 3 y 4, los documentos consultados describen pendientes de validación y trazabilidad, pero no presentan un registro consolidado de incidentes abiertos con identificador, fecha, responsable y estado. Por ello, no se afirma que existan cero incidentes; se deja constancia de que falta consolidar esa información.

### 5.3. Comentarios relevantes

1. La revisión de Sprint 4 establece que la existencia de código fuente no equivale a aceptación de una historia. El cierre debe sustentarse en pruebas funcionales, permisos, datos controlados y evidencias.
2. La evaluación SUS está preparada metodológicamente, pero no cuenta con cuestionarios respondidos. El resultado cuantitativo permanece pendiente.
3. El reporte de calidad de código del Sprint 3 identifica expresamente como simulada la segunda evaluación de SonarQube. Esa sección no debe presentarse como medición real.
4. Las fechas del Acta de Constitución son provisionales. Se debe contrastarlas con el cronograma académico oficial antes de afirmar retrasos contractuales o modificar la línea base.
5. El corte de este reporte se fija en el 19/11/2026 porque es la fecha de revisión documental consignada en los artefactos del Sprint 4 disponibles en el repositorio.

---

## Conclusión del estado del proyecto

EcoLima presenta avances importantes en la construcción de su solución logística: los Sprints 1 y 2 registran cinco historias completadas (28 Story Points), y el repositorio incorpora funcionalidades y servicios correspondientes a rutas, indicadores, reportes y compensación ambiental. También se dispone de una estructura técnica separada para frontend, backend y base de datos, documentación de calidad y una configuración inicial de pruebas automatizadas.

Sin embargo, al 19 de noviembre de 2026 no existe evidencia suficiente para declarar cerrado el alcance completo. La aceptación definitiva de HU-06 a HU-11 requiere confirmar estados en Jira y completar las validaciones señaladas; tampoco se cuenta con costos reales ejecutados, medición SUS, resultados completos de pruebas multi navegador ni confirmación formal de todos los hitos. El proyecto debe mantener el estado **En ejecución**, priorizando la validación funcional, la trazabilidad de evidencias, la actualización del cronograma y el registro de costos antes de emitir el reporte final de cierre.

---

**Control de versión**

| Versión | Fecha | Descripción |
|---|---|---|
| 1.0.0 | 19/11/2026 | Elaboración inicial del reporte de estado con base en los artefactos de planificación, revisiones de sprint y evidencias técnicas disponibles en el repositorio. |
