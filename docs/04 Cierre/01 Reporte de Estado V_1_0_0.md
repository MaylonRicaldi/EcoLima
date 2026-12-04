[← Volver al README Principal](../../README.md)

# Reporte de Estado del Proyecto (Status Report)

- **Proyecto:** EcoLima – EcoLogística Lima: Optimizador de Rutas Sostenibles para DistriRápido S.A.C.
- **Fecha de corte:** 03/12/2026
- **Versión:** 1.0.0

## 1. Información de Alcance

### Logros completados

Como parte de la supervisión del cierre, se revisó la vista de lista de Jira del espacio **Eco-Lima** y el detalle de las épicas e historias de usuario compartidos como evidencia. El estado que se observa al corte es el siguiente:

| Elemento revisado en Jira | Resultado de la revisión |
|---|---|
| Épicas | 7 de 7 aparecen en estado **FINALIZADO** y con resolución **Listo**. |
| Historias de usuario | 11 de 11 aparecen en estado **FINALIZADO** y con resolución **Listo**. |
| Esfuerzo estimado de las historias | 64 Story Points en total, según los valores mostrados en los detalles de las historias. |

Las once historias finalizadas son:

| Código | Historia de usuario | Story Points |
|---|---|---:|
| ECO-1 | HU-01 – Login con bloqueo y expiración de sesión | 5 |
| ECO-2 | HU-02 – Gestión de flota | 5 |
| ECO-3 | HU-03 – Gestión de conductores | 5 |
| ECO-4 | HU-04 – Gestión de pedidos | 8 |
| ECO-12 | HU-05 – Gestión de clientes | 5 |
| ECO-5 | HU-06 – Generación de rutas optimizadas | 8 |
| ECO-6 | HU-07 – Visualización de rutas en mapa | 5 |
| ECO-15 | HU-08 – Re-optimización dinámica | 8 |
| ECO-16 | HU-09 – Dashboard de indicadores | 5 |
| ECO-17 | HU-10 – Reportes de sostenibilidad | 5 |
| ECO-18 | HU-11 – Plan de compensación de carbono | 5 |
| **Total** | **11 historias finalizadas** | **64** |

Las siete épicas que aparecen finalizadas en Jira son: **ECO-7 Gestión de acceso y usuarios; ECO-8 Gestión de flota y conductores; ECO-9 Gestión de pedidos; ECO-10 Optimización y planificación de rutas; ECO-11 Visualización y seguimiento de rutas; ECO-13 Gestión de clientes; y ECO-19 Indicadores y sostenibilidad.**

La evidencia de Jira también permite revisar el contenido funcional de las historias. Por ejemplo, ECO-1 presenta criterios de aceptación para autenticación por roles, bloqueo tras tres intentos fallidos durante 15 minutos, expiración de sesión tras 30 minutos de inactividad y registro de eventos para auditoría. ECO-2 incluye registro y validación de vehículos; ECO-3, validación de DNI y licencia; ECO-4, datos geográficos y características del pedido; ECO-5, generación de rutas considerando recursos y ventanas de entrega; y ECO-6, visualización del recorrido, entregas y tiempo estimado de llegada. Estas descripciones y criterios permiten relacionar el estado final de Jira con las funcionalidades comprometidas.

### Cambios al alcance (adiciones, eliminaciones o modificaciones)

El Informe de Estado inicial y la Revisión del Sprint 1 documentan seis historias planificadas para ese sprint, equivalentes a 36 Story Points. La vista de Jira compartida para el cierre muestra once historias finalizadas, equivalentes a 64 Story Points.

| Referencia | Historias | Story Points |
|---|---:|---:|
| Planificación documentada del Sprint 1 | 6 | 36 |
| Backlog funcional visible al cierre en Jira | 11 | 64 |
| Diferencia observada | +5 | +28 |

La diferencia evidencia que el conjunto funcional gestionado en Jira al cierre es mayor que el conjunto planificado para el Sprint 1. No se localizó en los documentos revisados una solicitud de cambio, acta de aprobación o registro de control de cambios que permita establecer la fecha y autorización formal de cada incorporación. Por ello, se registra el incremento observado sin afirmar que exista una aprobación formal que no está respaldada por evidencia.

### Información de calidad (defectos o incidentes detectados)

- **Estado de trabajo:** las once historias y las siete épicas aparecen en Jira como **FINALIZADO**, con resolución **Listo**. Esta es la confirmación del estado de cierre registrada en la herramienta.
- **Criterios funcionales:** las historias revisadas contienen descripciones y criterios de aceptación. Sin embargo, el material compartido no incluye un consolidado de casos de prueba ejecutados y aprobados para cada criterio. El estado final de Jira no se presenta como sustituto de ese registro de pruebas.
- **Análisis inicial de SonarQube:** el documento de calidad registra Quality Gate **Passed**, 49 incidencias de fiabilidad, 3 de mantenibilidad, 1 incidencia de seguridad, 0.5 % de duplicación y 0 % de cobertura.
- **Remediación posterior:** el documento de calidad identifica expresamente el resultado posterior como una **simulación académica**. Se informa que las incidencias iniciales fueron atendidas y que el Quality Gate se mantuvo aprobado; también se indican 2 Security Hotspots pendientes y ausencia de un valor posterior de cobertura. Este escenario no se presenta como una segunda medición verificable.

## 2. Cronograma

### Actividades/Hitos planificados pero no completados

| Hito o actividad | Planificación documentada | Resultado registrado / evidencia de cierre |
|---|---|---|
| Sprint 1 | 14/09/2026 al 27/09/2026; seis historias y 36 SP. | La Revisión del Sprint registra una historia finalizada y cinco pendientes al cierre. La Retrospectiva indica que el Sprint 1 se desarrolló hasta el 04/10/2026. |
| Historias pendientes del Sprint 1 | Continuar en el siguiente sprint las cinco historias no finalizadas. | La vista de cierre de Jira muestra las once historias del backlog funcional en estado FINALIZADO. |
| Épicas funcionales | No se encontró una línea base de fechas aprobada por épica en los documentos revisados. | Las siete épicas aparecen FINALIZADO en Jira. |
| Cierre documental y evidencias | No se encontró una fecha base individual aprobada para cada documento de cierre. | Los reportes de cierre se encuentran en elaboración y revisión. |

En la captura de Jira se observan además fechas de vencimiento anteriores a la fecha de corte en algunas épicas: ECO-11 muestra vencimiento **03/08/2026** y ECO-19 muestra vencimiento **15/11/2026**. Ambas aparecen finalizadas en la evidencia compartida. Estos datos permiten identificar diferencias entre fechas de vencimiento y fecha de actualización/cierre visible, pero no bastan para calcular el retraso total del proyecto.

### Causa raíz de las desviaciones

La Revisión del Sprint 1 registra que solo una de las seis historias planificadas había finalizado al cierre. La Retrospectiva identifica oportunidades de mejora en la distribución de tareas, la definición de responsabilidades, la comunicación y la organización del proceso. El Registro de Impedimentos aporta evidencia específica:

| Impedimento | Situación documentada | Resolución registrada |
|---|---|---|
| IMP-001 | Dificultad para organizar y distribuir tareas; impacto señalado: pequeños retrasos al inicio del sprint. | Reorganización de tareas y asignación de responsabilidades específicas el 17/09/2026. |
| IMP-002 | Dificultades de coordinación y comunicación del avance. | Actualizaciones periódicas y seguimiento en Jira el 20/09/2026. |
| IMP-003 | Adaptación inicial al registro y actualización de historias en Jira. | Revisión del flujo de trabajo y continuidad del seguimiento en Jira el 23/09/2026. |

Los tres impedimentos figuran como **Resueltos**. La evidencia respalda que los problemas iniciales estuvieron relacionados con organización, coordinación y adaptación a la herramienta; no permite atribuir toda la variación del proyecto a una sola causa ni cuantificar el efecto individual de cada impedimento.

### Impacto en próximos hitos o en la ruta crítica

La comparación entre el cierre planificado del Sprint 1 (27/09/2026) y la fecha consignada en la retrospectiva (04/10/2026) muestra una diferencia de **7 días calendario**. Además, cinco historias, equivalentes a 31 SP, no estaban finalizadas en la revisión del Sprint 1.

Al corte del 03/12/2026, Jira muestra las once historias y siete épicas en estado FINALIZADO. Por tanto, el pendiente funcional visible en la revisión inicial ya no aparece como pendiente en la evidencia final compartida.

No se dispone de una línea base integrada con fechas planificadas y reales de todas las actividades, relaciones de dependencia ni identificación de ruta crítica. En consecuencia, no es posible determinar cuántos días afectó el desvío a la fecha final del proyecto ni afirmar un impacto cuantificado sobre la ruta crítica.

### Acciones correctivas o preventivas planificadas

A partir de las causas consignadas en la Retrospectiva y el Registro de Impedimentos, se establecen las siguientes acciones de control:

- Definir responsables de cada historia y actividad antes de iniciar el sprint; verificar que la asignación quede registrada en Jira.
- Distribuir el trabajo considerando la capacidad y disponibilidad de cada integrante.
- Revisar periódicamente el tablero y actualizar el estado de las historias para detectar bloqueos oportunamente.
- Mantener acuerdos de comunicación y reportes de avance entre integrantes.
- Revisar dependencias entre historias antes de comprometerlas en una iteración.
- Registrar fechas planificadas, fechas reales y cambios aprobados para poder medir desviaciones y evaluar su efecto sobre los hitos.

Como observación de supervisión, las capturas de Jira muestran algunas historias finalizadas sin persona asignada (ECO-4, ECO-5 y ECO-6). Aunque su estado figura como FINALIZADO, se recomienda completar o verificar la asignación histórica de responsables para mantener la trazabilidad del trabajo realizado.

## 3. Costos

### Fondos ejecutados en este periodo

El documento **04 Presupuesto del proyecto V_1_0_0** establece un subtotal presupuestado de **USD 14,237.00**. Este importe se mantiene como cifra base de referencia del proyecto y corresponde a la suma de recursos humanos, licenciamiento e infraestructura.

| Categoría | Presupuesto base |
|---|---:|
| Recursos humanos (CAPEX) | USD 14,076.00 |
| Licenciamiento de software | USD 66.00 |
| Infraestructura cloud y servicios (OPEX) | USD 95.00 |
| **Subtotal / presupuesto base de referencia** | **USD 14,237.00** |
| Reserva de contingencia (12 % del subtotal) | USD 1,708.44 |
| **Presupuesto estimado incluyendo contingencia** | **USD 15,945.44** |

La documentación revisada no contiene un consolidado de horas reales por rol, comprobantes de pago, facturas, consumos reales de nube ni registro del uso de la contingencia. Por ello, **el costo efectivamente ejecutado no está acreditado en los documentos disponibles** y no corresponde presentar USD 14,237.00 como gasto real.

### Causa raíz de la variación (mano de obra, materiales o estimaciones)

No es posible determinar una variación de costo ni su causa raíz porque no se dispone de datos de ejecución comparables con el presupuesto base. El documento presupuestario define horas y tarifas estimadas por rol y costos estimados de licencias e infraestructura; no constituye un registro de horas trabajadas o pagos realizados.

### Impacto en el presupuesto general o reserva de contingencia

- El subtotal base de referencia se mantiene en **USD 14,237.00**.
- La reserva de contingencia presupuestada es **USD 1,708.44**.
- El presupuesto estimado incluyendo la reserva asciende a **USD 15,945.44**.
- No existe evidencia suficiente para afirmar que la reserva haya sido utilizada, que exista ahorro o que se haya producido un sobrecosto.
- La variación entre presupuesto y costo real queda **no calculable** hasta contar con registros de ejecución.

### Acciones correctivas o preventivas planificadas

- Consolidar las horas efectivamente trabajadas por rol y compararlas con las horas presupuestadas.
- Registrar los gastos efectivamente incurridos en licencias, infraestructura y servicios.
- Documentar cualquier uso de la reserva de contingencia con fecha, motivo e importe.
- Mantener separados el presupuesto base de USD 14,237.00, la reserva de USD 1,708.44 y el costo real ejecutado.
- No reportar ahorro, sobrecosto ni porcentaje de ejecución financiera sin comprobantes o registros verificables.

## 4. Proyección (Look Ahead)

### Logros/Entregables planificados para el próximo periodo

En la vista de Jira compartida al corte, las siete épicas y las once historias funcionales aparecen finalizadas. No se identifican historias funcionales pendientes dentro del conjunto mostrado. Las actividades que requieren continuidad corresponden al cierre y a la consolidación de evidencias:

| Actividad de cierre | Situación al corte | Resultado requerido |
|---|---|---|
| Revisión de los reportes de estado y variación | En preparación/revisión | Documentos consistentes con la plantilla y respaldados por evidencia. |
| Consolidación de ejecución financiera | No se encontró un consolidado de costos reales | Registro de horas y gastos reales, o declaración expresa de que no se dispone de ellos. |
| Consolidación de verificación funcional | Jira muestra historias finalizadas; no se adjunta matriz consolidada de pruebas por criterio | Matriz de criterios de aceptación y evidencias de prueba, si fueron ejecutadas. |
| Trazabilidad de responsables | Algunas historias finalizadas aparecen sin persona asignada en las capturas | Verificación de la asignación y del historial de responsables. |

### Costos planificados para el próximo periodo

No se identificó una estimación específica de costos para las actividades de cierre indicadas. El presupuesto de USD 14,237.00 corresponde al presupuesto base del proyecto y no debe reutilizarse como costo pendiente del periodo siguiente. No se asignan importes adicionales ni se presume consumo de contingencia sin respaldo documental.

## 5. Riesgos, Incidentes y Comentarios

### Nuevos riesgos identificados

| Riesgo identificado durante la revisión de cierre | Evidencia y posible efecto | Acción recomendada |
|---|---|---|
| Falta de consolidado de costos reales | El presupuesto contiene estimaciones, pero no horas ni gastos ejecutados. Impide calcular la variación financiera. | Consolidar registros de horas, pagos y consumos o dejar constancia de su inexistencia. |
| Trazabilidad incompleta de fechas y dependencias | No se dispone de una línea base integrada ni de una ruta crítica documentada. | Mantener cronograma con fechas base, fechas reales y dependencias. |
| Evidencia de pruebas funcionales no consolidada | Las historias figuran finalizadas, pero no se adjunta una matriz de ejecución por criterio de aceptación. | Vincular cada criterio con su prueba y resultado verificable. |
| Asignación incompleta en Jira | ECO-4, ECO-5 y ECO-6 aparecen finalizadas sin persona asignada en las capturas. | Verificar el historial y completar la trazabilidad de responsables cuando corresponda. |
| Diferencias entre fechas de vencimiento y actualización | ECO-11 y ECO-19 muestran vencimientos anteriores a la fecha de corte y estados finalizados. | Revisar el historial de fechas y documentar el cierre real de cada épica. |

### Nuevos incidentes (Issues) surgidos

En las evidencias de Jira compartidas para el cierre no se observa un registro de nuevos incidentes abiertos. El Registro de Impedimentos documenta tres impedimentos del Sprint 1 (IMP-001, IMP-002 e IMP-003), todos con estado **Resuelto** y fechas de resolución entre el 17/09/2026 y el 23/09/2026. No se agregan incidentes no documentados.

### Comentarios relevantes

La revisión de Jira ayuda de manera explícita el estado final de las siete épicas y once historias de usuario: todas aparecen como **FINALIZADO**, con resolución **Listo**.

Mantener la documentación actualizada durante todas las etapas del proyecto facilita el seguimiento de las decisiones, permite conservar la trazabilidad de los cambios y proporciona una base para evaluar los resultados obtenidos al finalizar el trabajo.

La experiencia adquirida durante el desarrollo del proyecto permite identificar aspectos que pueden fortalecerse en futuras iniciativas, especialmente en la planificación, la comunicación entre los integrantes y el seguimiento oportuno de las actividades.

**Versión del documento:** 1.0.0
