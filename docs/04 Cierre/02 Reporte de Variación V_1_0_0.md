[← Volver al README Principal](../../README.md)

# Reporte de Variación (Variance Report)

- **Proyecto:** EcoLima – EcoLogística Lima: Optimizador de Rutas Sostenibles para DistriRápido S.A.C.
- **Periodo reportado:** 14/09/2026 – 03/12/2026
- **Fecha de corte:** 03/12/2026
- **Versión:** 1.0.0

## 1. Variación de Cronograma

| Métrica / Aspecto | Detalle |
|---|---|
| **Resultados Planificados** | El Informe de Estado del Proyecto establece para el Sprint 1 el periodo del **14/09/2026 al 27/09/2026** y seis historias de usuario con un total de **36 Story Points**. |
| **Resultados Reales** | La Revisión del Sprint registra que al cierre solo **HU-01** estaba finalizada; HU-02 y HU-04 estaban por hacer, HU-05 en revisión y HU-07 y HU-09 en curso. La Retrospectiva consigna que el Sprint 1 se desarrolló hasta el **04/10/2026**. En las capturas de cierre de Jira, las **11 historias** y las **7 épicas** aparecen en estado **FINALIZADO** y resolución **Listo**. |
| **Variación Obtenida** | La fecha consignada en la retrospectiva es **7 días calendario posterior** al cierre planificado del Sprint 1. En la revisión del sprint quedaron sin finalizar **5 de 6 historias**, equivalentes a **31 SP**. Al corte final de Jira, el backlog funcional mostrado registra 11 historias y 64 SP finalizados; esto representa **5 historias y 28 SP más** que las seis historias/36 SP de la planificación inicial del Sprint 1. La diferencia de alcance se reporta como comparación entre el plan de ese sprint y el backlog final visible, no como una variación aprobada formalmente. |
| **Causa Raíz** | La Retrospectiva identifica dificultades iniciales para distribuir tareas, definir responsabilidades y mantener comunicación entre integrantes. El Registro de Impedimentos precisa tres situaciones: IMP-001 (organización y distribución de tareas), IMP-002 (coordinación y comunicación del avance) e IMP-003 (adaptación al uso de Jira). Los tres figuran resueltos durante septiembre de 2026. La evidencia respalda estas causas operativas para el desempeño inicial del sprint, pero no permite atribuirles por separado una cantidad exacta de días. |
| **Respuesta Planificada** | Mejorar la distribución y asignación de tareas antes de cada sprint; definir responsables; realizar actualizaciones periódicas en Jira; revisar dependencias y bloqueos; y registrar fechas planificadas y reales para cada hito. En el cierre, verificar además la trazabilidad de responsables de ECO-4, ECO-5 y ECO-6, que aparecen finalizadas sin persona asignada en las capturas. |

**Análisis del impacto en la ruta crítica:** la documentación revisada no contiene una línea base integrada de cronograma, relaciones de dependencia ni una ruta crítica identificada. Por tanto, aunque se puede cuantificar la diferencia de siete días del Sprint 1, no es posible afirmar cuántos días afectó a la fecha final del proyecto ni calcular un impacto sobre la ruta crítica.

## 2. Variación de Costo

| Métrica / Aspecto | Detalle |
|---|---|
| **Resultados Planificados** | El documento **04 Presupuesto del proyecto V_1_0_0** establece un presupuesto base (subtotal) de **USD 14,237.00**, compuesto por recursos humanos (USD 14,076.00), licenciamiento (USD 66.00) e infraestructura cloud/servicios (USD 95.00). El mismo documento calcula por separado una reserva de contingencia del 12 %, equivalente a **USD 1,708.44**. El presupuesto estimado incluyendo contingencia es **USD 15,945.44**. Se conserva USD 14,237.00 como cifra base de referencia utilizada por el equipo. |
| **Resultados Reales** | No se encontró un consolidado de horas efectivamente trabajadas por rol, pagos, comprobantes, facturas, consumos reales de infraestructura ni registro de uso de la reserva. Por ello, el costo real ejecutado no está acreditado en los documentos revisados. |
| **Variación Obtenida** | **No calculable.** No es válido restar el presupuesto base de un costo real que no está registrado. USD 14,237.00 se mantiene como presupuesto base, no como gasto ejecutado. Tampoco se puede afirmar ahorro o sobrecosto. |
| **Causa Raíz** | La documentación financiera disponible contiene una estimación por horas, tarifas, licencias e infraestructura, pero no el registro de ejecución. La causa de la variación no puede determinarse sin horas reales y gastos comprobables; la ausencia de esos datos es una limitación de trazabilidad financiera, no evidencia de una desviación favorable o desfavorable. |
| **Respuesta Planificada** | Consolidar las horas reales por rol y los gastos por categoría; documentar el consumo de contingencia y su justificación; comparar la ejecución con el presupuesto base de USD 14,237.00; y reportar la variación únicamente cuando existan registros verificables. Mantener la reserva de USD 1,708.44 separada del presupuesto base y del costo real. |

## 3. Variación de Calidad

| Métrica / Aspecto | Detalle |
|---|---|
| **Resultados Planificados (Métricas/Criterios)** | Las historias de usuario incluyen criterios de aceptación en Jira. El documento de Calidad de código establece el uso de SonarQube para revisar Quality Gate, seguridad, fiabilidad, mantenibilidad, cobertura, duplicación y Security Hotspots. La expectativa de control es verificar los criterios funcionales y conservar evidencia de las evaluaciones de calidad. |
| **Resultados Reales (Defectos/Pruebas)** | **Jira:** las 11 historias y las 7 épicas aparecen FINALIZADO, con resolución Listo. Las historias revisadas contienen criterios de aceptación, pero no se adjunta un consolidado de pruebas funcionales ejecutadas por criterio. **SonarQube, análisis inicial:** Quality Gate Passed; 49 incidencias de fiabilidad; 3 de mantenibilidad; 1 incidencia de seguridad; 0 % de cobertura; 0.5 % de duplicación; 0 Security Hotspots pendientes. **Remediación posterior:** el documento de calidad la identifica como simulación académica; en ese escenario se declaran atendidas las incidencias iniciales, Quality Gate Passed, 2 Security Hotspots pendientes y cobertura posterior no cuantificada. |
| **Variación Obtenida** | En el análisis inicial se registraron incidencias de fiabilidad, mantenibilidad y seguridad, además de 0 % de cobertura reportada. La duplicación fue de 0.5 %. El resultado posterior descrito no permite calcular una variación medida, porque está identificado como simulación y no incluye captura ni desglose numérico de una segunda ejecución. En el ámbito funcional, el estado FINALIZADO de Jira confirma el cierre registrado de las historias, pero no demuestra por sí solo la ejecución y aprobación de todos los criterios de aceptación. |
| **Causa Raíz** | El documento de SonarQube no incluye el detalle técnico de cada incidencia ni evidencia suficiente para atribuirlas a una causa específica del código. Tampoco se adjunta una matriz de pruebas funcionales con resultados por criterio. Por tanto, no se formula una causa técnica o funcional más precisa que la que permiten las evidencias disponibles. |
| **Respuesta Planificada** | Conservar reportes originales de cada ejecución de SonarQube; documentar la corrección y verificación de incidencias; revisar los 2 Security Hotspots pendientes del escenario de remediación; incorporar un informe de cobertura; y vincular los criterios de aceptación de cada historia con sus casos de prueba y resultados. Mantener identificados como simulados los resultados que no provengan de una ejecución verificable. |

