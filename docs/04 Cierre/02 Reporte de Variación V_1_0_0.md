[← Volver al README Principal](../../README.md)

# 02. Reporte de Variación del Proyecto

**Proyecto:** EcoLogística Lima – EcoLima  
**Organización cliente:** DistriRápido S.A.C.  
**Curso:** Taller de Proyectos 2  
**Responsable del proyecto:** Diego Marlon Quispe Povis  
**Metodología:** Scrum  
**Fecha de corte del análisis:** 19/11/2026  
**Versión del documento:** 1.0.0  
**Referencia relacionada:** [01 Reporte de Estado V_1_0_0.md](./01%20Reporte%20de%20Estado%20V_1_0_0.md)

---

## 1. Objetivo y criterio de análisis

Este reporte identifica las diferencias entre los resultados planificados y los resultados documentados para EcoLima, analiza sus causas y establece respuestas de seguimiento. El análisis se organiza en tres dimensiones: cronograma, costo y calidad.

Se consideran como fuentes las actas y artefactos de planificación, el presupuesto, las revisiones de los cuatro sprints, los documentos de calidad y pruebas, y el código/documentación disponible en el repositorio al 19/11/2026.

**Criterio de interpretación:** cuando los documentos no contienen una línea base aprobada, un valor real medido o evidencia de ejecución, la variación se identifica como **no cuantificable con la información disponible (N/D)**. No se sustituyen datos faltantes por estimaciones. Las fechas del Acta de Constitución se describen como provisionales y las cifras de calidad simuladas se distinguen de las mediciones reales.

## 2. Resumen de variaciones

| Dimensión | Resultado planificado / referencia | Resultado real documentado | Variación identificada | Estado |
|---|---|---|---|---|
| Cronograma | Cuatro iteraciones de trabajo y fechas de hitos provisionales en el Acta de Constitución; Sprints 1 y 2 con periodos definidos en sus revisiones. | Sprints 1 y 2 tienen periodos registrados; Sprint 3 cerró el 23/10/2026; Sprint 4 presenta corte documental al 19/11/2026, sin periodo planificado consignado en su revisión. | No es posible calcular el retraso global frente a una línea base aprobada. Se identifican brechas de trazabilidad de fechas para Sprints 3 y 4 y necesidad de confirmar hitos. | N/D cuantitativo; seguimiento requerido. |
| Costo | Presupuesto estimado total de USD 15,945.44, incluida contingencia de USD 1,708.44. | No se encontró registro de costos reales, partes de horas, comprobantes ni consumo real de infraestructura. | Variación monetaria, porcentaje de ejecución y consumo de contingencia no calculables. | N/D; control financiero pendiente. |
| Calidad | DoD de los sprints: criterios de aceptación cumplidos, pruebas, ausencia de defectos críticos, cobertura unitaria mínima del 80 % y evidencias técnicas, según las revisiones. | Existen 34 pruebas backend aprobadas, build frontend aprobado y dos pruebas locales críticas aprobadas en Chromium; hay validaciones pendientes. SonarQube registró inicialmente 0 % de cobertura, 49 incidencias de fiabilidad, 3 de mantenibilidad y 1 de seguridad. | Brecha demostrable entre el objetivo de cobertura de 80 % y el 0 % registrado en el análisis inicial. La aceptación de varias historias y la calidad integral siguen sin acreditarse por completo. | Parcial; requiere validación y evidencias adicionales. |

---

## 3. Variación de Cronograma

### 3.1. Resultados planificados y reales

El Acta de Constitución presenta fechas calendario de hitos como estimaciones provisionales, calculadas a partir de un inicio tentativo el 01/09/2026 y sujetas a confirmación con el cronograma académico oficial. Por esta razón, no se consideran una línea base contractual aprobada para calcular desviaciones exactas.

| Sprint / hito | Resultado planificado o referencia documentada | Resultado real documentado | Variación | Causa raíz / explicación sustentada |
|---|---|---|---|---|
| Sprint 1 | La planificación inicial de Jira muestra seis historias en el Sprint Planning. La revisión vigente, actualizada el 30/10/2026, corrige la distribución: HU-01, HU-02 y HU-03, con 15 Story Points. | Periodo registrado: 14/09/2026–27/09/2026. Se reportan las tres historias finalizadas (15/15 puntos; 100 % del alcance vigente). | Variación de alcance respecto de la captura/registro inicial: la revisión vigente reasigna HU-04, HU-05, HU-07 y HU-09 fuera del Sprint 1. No se documenta una desviación de duración del sprint. | Inconsistencia entre la planificación inicial capturada en Jira y la distribución posteriormente corregida en las revisiones. La revisión del Sprint 1 señala expresamente que HU-04 y HU-05 corresponden al Sprint 2. |
| Sprint 2 | Dos historias planificadas: HU-04 (8 puntos) y HU-05 (5 puntos), total 13 puntos. | Periodo registrado: 28/09/2026–04/10/2026. Ambas historias figuran finalizadas (13/13 puntos; 100 %). | No se documenta variación de alcance ni de duración en la revisión. | La revisión registra cumplimiento del alcance previsto. La retrospectiva recomienda mejorar el seguimiento de dependencias y mantener Jira actualizado; no atribuye un retraso concreto. |
| Sprint 3 | HU-06, HU-07 y HU-08, con 21 Story Points según la planificación descrita en la revisión del Sprint 2. No se encontró en la revisión del Sprint 3 una fecha planificada de inicio y fin que permita comparar duración. | La revisión del Sprint 3 registra fecha de cierre 23/10/2026. La aceptación definitiva de las historias queda sujeta a evidencias de Jira y pruebas. | Diferencia de duración: N/D. Diferencia de alcance aceptado: N/D, porque el documento no declara el estado final inequívoco de cada historia. | La revisión mantiene la aceptación condicionada a DoD, pruebas, evidencias y estado de Jira. La documentación disponible no aporta una comparación plan-real de fechas ni un cierre cuantificado de historias. |
| Sprint 4 | HU-09, HU-10 y HU-11. No se encontró un periodo planificado de inicio y fin ni una duración de referencia en la revisión del sprint. | La revisión técnica tiene fecha de corte documental 19/11/2026. Se identifica implementación en el repositorio, pero la aceptación sigue condicionada a pruebas desplegadas, migración y evidencias. | Desviación de fechas: N/D. Desviación de alcance: no cuantificable; las tres historias tienen validaciones pendientes. | La revisión técnica distingue implementación de aceptación. La falta de ejecución completa de E2E, validación de roles/datos y comprobación de reportes y compensación impide acreditar el cierre. |
| Hitos globales | El Acta de Constitución contiene hitos con fechas estimadas, incluidos objetivos 19/10/2026, 16/11/2026 y 07/12/2026. | Los artefactos de sprint aportan fechas parciales; no existe una matriz consolidada de hitos con fecha real, responsable y evidencia de aceptación. | No se puede calcular la desviación global ni confirmar el impacto exacto sobre la ruta crítica. | Fechas de referencia provisionales y falta de registro consolidado de cumplimiento real. |

### 3.2. Desviaciones e impacto en la ruta crítica

Las fuentes disponibles no permiten demostrar un retraso cuantificado respecto de una línea base aprobada ni identificar formalmente una ruta crítica actualizada. Sin embargo, sí muestran dependencias que condicionan la finalización:

1. **HU-09 – Dashboard:** la aceptación depende de probar los roles autorizados y contrastar los indicadores mostrados con consultas directas a PostgreSQL.
2. **HU-10 – Reportes:** la aceptación depende de aplicar la migración de Sprint 4 y comprobar generación, persistencia, descarga y permisos del CSV.
3. **HU-11 – Compensación:** la aceptación depende de ejecutar los casos de cálculo documentados (22, 44, 50, 100, 220 y 500 kg) en frontend, backend y base de datos.
4. **Pruebas y evidencias:** la cobertura E2E debe ampliarse; Firefox y WebKit están configurados, pero la ejecución local completa permanece pendiente. También faltan evidencias de aceptación en Jira para las historias del Sprint 4.
5. **Historias del Sprint 3:** debe confirmarse su estado final en Jira y asociar pruebas/evidencias a HU-06, HU-07 y HU-08.

Estas dependencias pueden desplazar la aceptación final y las actividades de cierre si no se resuelven antes de la entrega. No se asigna una cantidad de días de impacto porque no existe una secuencia de ruta crítica ni una línea base validada en las fuentes consultadas.

### 3.3. Causa raíz de la variación de cronograma

| Causa identificada | Evidencia documental | Efecto sobre el cronograma |
|---|---|---|
| Inconsistencia entre planificación inicial y distribución vigente de historias | El artefacto Jira muestra seis historias en Sprint 1; la revisión actualizada del Sprint 1 redefine tres historias y asigna HU-04/HU-05 al Sprint 2. | Reduce la confiabilidad de la comparación entre alcance inicial y ejecución si no se utiliza la distribución corregida como referencia. |
| Trazabilidad incompleta de fechas de Sprints 3 y 4 | Sprint 3 consigna fecha de cierre; Sprint 4 consigna fecha de corte documental, pero no se registran periodos planificados completos. | Impide calcular desviaciones de duración y confirmar fechas reales de hitos. |
| Validaciones técnicas pendientes antes de aceptar las historias | Las revisiones de Sprint 3 y 4 condicionan la aceptación a pruebas, DoD, Jira y evidencia funcional. | Mantiene trabajo de verificación y cierre pendiente después de la implementación identificada. |
| Seguimiento y actualización del tablero | Las retrospectivas de Sprints 1 y 2 recomiendan mejorar asignación, dependencias y actualización de estados en Jira. | Puede generar diferencias entre el estado del tablero y el trabajo efectivamente terminado; no se cuantifica un retraso atribuible. |

### 3.4. Respuestas correctivas y preventivas planificadas

| Acción | Tipo | Resultado esperado | Evidencia para verificarla |
|---|---|---|---|
| Confirmar con el cronograma académico las fechas reales de inicio y fin de cada sprint e hitos. | Correctiva | Disponer de una referencia temporal validada para el cierre. | Cronograma actualizado con línea base, fechas reales y aprobaciones. |
| Conciliar el roadmap/backlog de Jira con las revisiones vigentes de los cuatro sprints. | Correctiva | Eliminar contradicciones de asignación de historias y reflejar el alcance realmente ejecutado. | Capturas/exportación de Jira y matriz de historias por sprint. |
| Registrar por historia: responsable, fecha planificada, fecha real, estado DoD y enlace a evidencia. | Preventiva | Mejorar trazabilidad y detectar trabajo pendiente antes de cerrar cada sprint. | Tablero e historial de Jira actualizados. |
| Priorizar las validaciones pendientes de HU-09, HU-10 y HU-11 y confirmar HU-06 a HU-08. | Correctiva | Reducir las dependencias que condicionan la aceptación del producto. | Resultados de pruebas, capturas y aprobación de historias. |
| Actualizar la secuencia de actividades restantes y analizar dependencias antes de fijar la fecha de cierre. | Preventiva | Identificar la ruta crítica de las actividades de cierre con datos verificables. | Cronograma de cierre con dependencias, responsables y holguras. |

---

## 4. Variación de Costo

### 4.1. Resultados planificados y reales

El presupuesto disponible es una estimación de planificación para el PMV, no un estado de ejecución financiera. El documento presupuestario considera 660 horas de recursos humanos y costos de herramientas e infraestructura para un periodo estimado de 12 semanas.

| Categoría | Resultado planificado (USD) | Resultado real documentado (USD) | Variación (USD) | Variación porcentual |
|---|---:|---:|---:|---:|
| Recursos humanos (660 h) | 14,076.00 | N/D | N/D | N/D |
| Licenciamiento y herramientas | 66.00 | N/D | N/D | N/D |
| Infraestructura cloud y servicios | 95.00 | N/D | N/D | N/D |
| **Subtotal del proyecto** | **14,237.00** | **N/D** | **N/D** | **N/D** |
| Reserva de contingencia (12 %) | 1,708.44 | N/D | N/D | N/D |
| **Presupuesto total estimado** | **15,945.44** | **N/D** | **N/D** | **N/D** |

**Interpretación:** no se puede calcular una variación de costo válida porque el repositorio no contiene costos reales comparables. No debe interpretarse N/D como gasto cero ni como cumplimiento del presupuesto.

### 4.2. Causa raíz de la variación de costo

No se puede determinar una causa raíz de sobrecosto o ahorro real, ya que no se encontraron partes de horas por integrante, tarifas efectivamente aplicadas, facturas, comprobantes de licencias, consumos cloud ni registros de uso de la reserva.

La composición del presupuesto de referencia muestra que los recursos humanos representan USD 14,076.00 de un subtotal de USD 14,237.00. Por tanto, el principal componente que debe controlarse es el esfuerzo real por rol. No obstante, esta proporción presupuestada no demuestra que se haya producido una variación en horas ni permite inferir un costo real.

| Posible fuente de variación que debe controlarse | Situación respaldada por las fuentes | Información faltante para determinar la causa |
|---|---|---|
| Horas de desarrollo, pruebas y gestión | Se presupuestaron 660 horas distribuidas entre seis roles. | Horas reales por persona/rol y por sprint; tarifa aplicada; horas adicionales o no consumidas. |
| Licencias y herramientas | Se estimaron USD 66.00 para Figma y SonarQube; Jira e IDE se presupuestaron sin costo. | Comprobantes, periodo efectivo de uso y cambios de plan. |
| Infraestructura y servicios | Se estimaron USD 95.00 para EC2, RDS y dominio; SSL y CI/CD se presupuestaron sin costo. | Facturas, consumo real, tiempo de ejecución y cargos adicionales. |
| Reserva de contingencia | Se asignaron USD 1,708.44 (12 % del subtotal). | Registro de solicitudes, aprobaciones, desembolsos y saldo de reserva. |

### 4.3. Impacto en el presupuesto y la reserva de contingencia

- El presupuesto total de referencia permanece en **USD 15,945.44**.
- No es posible afirmar que el proyecto esté por debajo, dentro o por encima del presupuesto.
- No se puede calcular el saldo disponible ni el porcentaje consumido de la reserva de contingencia.
- Las validaciones pendientes pueden requerir esfuerzo adicional, pero no existe una estimación actualizada de horas ni una tarifa confirmada para monetizarlo.
- No se documenta una solicitud aprobada de uso de contingencia en las fuentes revisadas.

### 4.4. Respuestas correctivas y preventivas planificadas

| Acción | Tipo | Resultado esperado | Evidencia para verificarla |
|---|---|---|---|
| Consolidar partes de horas reales por rol, integrante y sprint. | Correctiva | Obtener el costo real de mano de obra y compararlo con las 660 horas presupuestadas. | Registro de horas aprobado por el responsable. |
| Recopilar comprobantes de licencias, herramientas, dominio e infraestructura. | Correctiva | Calcular el costo real de cada categoría. | Facturas, recibos y reportes de consumo. |
| Registrar todo uso de contingencia con motivo, importe, fecha y aprobación. | Preventiva | Mantener trazabilidad del consumo de la reserva. | Registro de cambios y saldo de contingencia actualizado. |
| Preparar una estimación a la conclusión cuando se cuantifique el trabajo restante. | Preventiva | Proyectar el costo final con datos reales y esfuerzo pendiente. | Pronóstico actualizado y supuestos explícitos. |
| Revisar la variación por categoría y documentar sus causas. | Correctiva | Identificar desviaciones y definir medidas de control oportunas. | Comparativo planificado-real y acta de revisión. |

---

## 5. Variación de Calidad

### 5.1. Resultados planificados y reales

Las revisiones de los Sprints 1 y 2 establecen criterios de validación para las historias y una cobertura unitaria mínima del 80 %, además de seguridad sin vulnerabilidades críticas, revisión por pares, despliegue automatizado y documentación actualizada. El Sprint 3 agrega controles de calidad, seguridad y accesibilidad. En Sprint 4 se documentan resultados de pruebas automatizadas y validaciones todavía pendientes.

| Criterio / métrica | Resultado planificado | Resultado real documentado | Variación | Causa raíz / explicación sustentada |
|---|---|---|---|---|
| Cobertura de pruebas unitarias | Mínimo 80 %, según las tablas de validación de Sprint 1 y Sprint 2. | El análisis inicial de SonarQube del Sprint 3 registró 0 % de cobertura. El reporte no incluye una segunda medición numérica. | **−80 puntos porcentuales** frente al objetivo, tomando el 0 % inicial como medición registrada. No se acredita la cobertura posterior. | La documentación de calidad señala que el PDF fuente no incluye un informe de cobertura. La retrospectiva del Sprint 3 reconoce que la cobertura debe incrementarse y medirse. |
| Fiabilidad del código | No mantener errores críticos que impidan el funcionamiento; atender hallazgos de análisis estático. | SonarQube registró 49 incidencias de fiabilidad (clasificación D) en el análisis inicial. | 49 incidencias iniciales respecto del criterio de calidad. No se dispone de un conteo posterior real verificable. | Se identificaron incidencias en el análisis inicial. El documento posterior describe su corrección como simulación académica, no como una segunda medición comprobada. |
| Mantenibilidad | Código revisado y mantenible; análisis estático como evidencia. | SonarQube registró 3 incidencias de mantenibilidad (A). | 3 incidencias iniciales; variación posterior N/D. | La fuente documenta un escenario simulado de remediación, sin evidencia cuantitativa de una nueva ejecución. |
| Seguridad del código | Análisis estático sin vulnerabilidades críticas; revisión de seguridad. | SonarQube registró 1 incidencia de seguridad (B) y 0 Security Hotspots pendientes. El documento OWASP contiene revisión de categorías y recomendaciones. | Se registró una incidencia de seguridad; no hay un resultado posterior verificable para cuantificar su resolución. | La documentación del Sprint 3 indica que la atención posterior fue simulada. La revisión OWASP identifica controles que deben mantenerse. |
| Duplicación de código | No se establece un umbral numérico explícito en las revisiones consultadas. | SonarQube registró 0.5 % de duplicación. | No se puede declarar desviación respecto de un umbral no definido. | No hay objetivo cuantitativo comparable documentado. |
| Accesibilidad | Objetivo WCAG 2.1/2.2 nivel AA. | Lighthouse: 100/100 en Accesibilidad; axe DevTools: 0 incidencias en la vista evaluada; WAVE: 0 errores y 0 errores de contraste, 8 alertas (6 etiquetas de formulario huérfanas y 2 textos pequeños), AIM Score 9.8/10. El documento reporta correcciones para esas alertas. | Resultado favorable en las vistas auditadas, con alertas iniciales documentadas y correcciones reportadas. No equivale a una auditoría integral de todas las pantallas. | Las herramientas automáticas identificaron aspectos concretos de etiquetas y tamaño de texto; se documentaron ajustes. La cobertura de la evaluación está limitada a las vistas descritas. |
| Pruebas backend | Validación funcional y pruebas automatizadas conforme a la DoD. | Sprint 4 registra 34 pruebas Node `node:test` aprobadas. | 34 aprobadas en el conjunto registrado; no se proporciona total de pruebas ejecutadas/fallidas ni cobertura porcentual en ese documento. | Se cuenta con evidencia de pruebas backend, pero la información no basta para determinar cobertura completa de requisitos. |
| Pruebas frontend y E2E | Validar flujos críticos en navegadores configurados y conservar evidencias. | Build frontend aprobado; dos pruebas locales críticas aprobadas en Chromium (protección de `/dashboard` y autenticación visual). Firefox y WebKit configurados para CI, ejecución local completa pendiente. | Validación parcial frente a la cobertura de navegadores prevista. | La documentación de Sprint 4 señala que faltan ejecuciones completas en Firefox/WebKit y ampliar los casos E2E con datos y cuentas de prueba. |
| Aceptación funcional HU-06 a HU-11 | Cada historia debe cumplir criterios de aceptación, DoD, pruebas y evidencias en Jira. | Sprint 3 condiciona el estado de HU-06 a HU-08 a evidencias de Jira y pruebas. Sprint 4 identifica código de HU-09 a HU-11, pero mantiene pendientes validaciones desplegadas, migración y pruebas de datos. | No se acredita aceptación final integral de las seis historias. | La revisión técnica diferencia explícitamente implementación de aceptación y señala evidencias y pruebas faltantes. |
| Usabilidad | Evaluación mediante instrumento SUS y participantes evaluadores. | El documento de usabilidad define el método y tareas; no contiene respuestas reales ni puntuaciones verificables al corte. | Resultado SUS N/D; no se puede comparar con una meta. | La evaluación requiere aplicar el instrumento y conservar respuestas reales; no se encontró evidencia de aplicación completada. |

### 5.2. Análisis de la variación de calidad

La brecha cuantitativa más clara es la cobertura de pruebas: el objetivo documentado es 80 %, mientras que el análisis inicial de SonarQube registró 0 %. La diferencia es de 80 puntos porcentuales. No obstante, no debe presentarse como cobertura final del producto, ya que no se dispone de una medición posterior verificable.

En calidad estática, el análisis inicial identificó 49 incidencias de fiabilidad, 3 de mantenibilidad y 1 de seguridad. Aunque el documento del Sprint 3 describe un escenario de remediación y mantiene el Quality Gate aprobado, especifica que la segunda evaluación es una **simulación académica** y que no existe desglose numérico de una nueva ejecución. En consecuencia, esas correcciones no se contabilizan como resultados reales medidos.

Por otro lado, existen evidencias positivas y delimitadas: pruebas backend aprobadas, build frontend aprobado, dos pruebas críticas en Chromium y auditorías de accesibilidad en vistas concretas. Estas evidencias no sustituyen la validación integral de HU-06 a HU-11, la ejecución multi navegador, la medición SUS ni la comprobación de todos los criterios de aceptación.

### 5.3. Causa raíz de las variaciones de calidad

| Causa identificada | Evidencia documental | Consecuencia |
|---|---|---|
| Cobertura automatizada insuficiente o no demostrada | SonarQube registró 0 % en el análisis inicial; no se adjuntó una segunda medición numérica. | No se puede demostrar el cumplimiento del objetivo de 80 %. |
| Remediación de SonarQube sin segunda medición verificable | El documento de calidad califica la evaluación posterior como simulación académica y declara que no hay desglose numérico. | No es posible cuantificar la reducción real de incidencias. |
| Pruebas E2E incompletas en todos los navegadores | Chromium fue ejecutado; Firefox y WebKit están configurados, pero la ejecución local completa está pendiente. | Cobertura de compatibilidad aún parcial. |
| Validación de historias condicionada a ambiente y datos | Sprint 4 exige aplicar migración, usar datos controlados, verificar permisos y contrastar resultados con PostgreSQL. | La implementación no se puede considerar aceptación funcional final. |
| Evaluación SUS no aplicada con resultados conservados | El documento define instrumento y tareas, pero no incluye cuestionarios respondidos ni puntuaciones. | No hay indicador cuantitativo de usabilidad para comparar con el objetivo. |
| Auditorías de accesibilidad acotadas a vistas | Los resultados reportados corresponden a login, dashboard y tráfico/incidentes, no a todas las pantallas. | No se puede generalizar la conformidad AA a todo el producto. |

### 5.4. Respuestas correctivas y preventivas planificadas

| Acción | Tipo | Resultado esperado | Evidencia para verificarla |
|---|---|---|---|
| Incorporar y ejecutar pruebas unitarias hasta alcanzar y reportar la cobertura objetivo mínima del 80 %. | Correctiva | Medir cobertura real y reducir el riesgo de regresiones. | Reporte de cobertura generado por la herramienta y asociado al commit evaluado. |
| Ejecutar nuevamente SonarQube y conservar el resultado original y el posterior. | Correctiva | Confirmar con mediciones reales la evolución de fiabilidad, mantenibilidad y seguridad. | Informe/capturas de ambas ejecuciones con fecha, rama y commit. |
| Completar la ejecución E2E en Chromium, Firefox y WebKit. | Correctiva | Verificar los flujos críticos en los navegadores previstos. | Reporte HTML de Playwright, resumen de pruebas y trazas de fallos. |
| Aplicar la migración de reportes en la base de pruebas y verificar generación, persistencia, descarga y permisos de CSV. | Correctiva | Aceptar HU-10 con evidencia funcional completa. | Archivo descargado, respuesta del endpoint, registro de base de datos y prueba de permisos. |
| Ejecutar casos controlados de dashboard y compensación, contrastando interfaz, API y PostgreSQL. | Correctiva | Validar HU-09 y HU-11 con resultados reproducibles. | Matriz de casos, datos de prueba, consultas y resultados. |
| Aplicar la encuesta SUS a participantes evaluadores y conservar las respuestas originales anonimizadas. | Correctiva | Obtener una medición real de usabilidad. | Cuestionarios, cálculo SUS y descripción de participantes/tareas sin datos personales innecesarios. |
| Repetir auditorías de accesibilidad después de corregir e incorporar las pantallas restantes. | Preventiva | Mantener la conformidad objetivo WCAG y evitar regresiones. | Informes Lighthouse/axe/WAVE por pantalla y verificación manual de teclado/lector de pantalla. |
| Exigir evidencia vinculada a cada criterio de aceptación antes de cerrar una historia en Jira. | Preventiva | Alinear estado de Jira, DoD y funcionamiento real. | Tickets con pruebas, capturas, PR y aprobación. |

---

## 6. Conclusiones y decisiones de seguimiento

1. **Cronograma:** los Sprints 1 y 2 documentan cumplimiento del alcance vigente (15/15 y 13/13 Story Points, respectivamente). Para los Sprints 3 y 4 faltan datos completos de línea base y fechas planificadas, y la aceptación de historias depende de validaciones. No es técnicamente correcto declarar un retraso global en días sin confirmar el cronograma académico y la ruta crítica.
2. **Costo:** existe un presupuesto estimado de USD 15,945.44, pero no se dispone de costos reales. La variación financiera y el consumo de contingencia permanecen sin determinar; se requiere consolidar horas y comprobantes.
3. **Calidad:** la cobertura inicial registrada (0 %) se encuentra 80 puntos porcentuales por debajo del objetivo documentado (80 %). Las incidencias iniciales de SonarQube y las validaciones pendientes requieren mediciones posteriores reales. Las pruebas y auditorías positivas existentes deben conservarse con su alcance específico, sin extrapolarlas a todo el producto.
4. **Prioridad de respuesta:** antes de declarar terminado el proyecto, se debe completar la trazabilidad de fechas y costos, validar HU-06 a HU-11, ejecutar la suite E2E en los navegadores previstos, obtener la medición de cobertura y aplicar SUS con participantes reales.

El reporte deja constancia de las variaciones demostrables y de las brechas de información que impiden cuantificar otras. Las respuestas propuestas deberán cerrarse con evidencias en el repositorio y en Jira, evitando convertir pendientes de validación en resultados ya alcanzados.

---

## 7. Control de versión

| Versión | Fecha | Descripción |
|---|---|---|
| 1.0.0 | 19/11/2026 | Elaboración inicial del reporte de variación con base en el presupuesto, planificación, revisiones de sprint y evidencias técnicas disponibles en el repositorio. |

---
