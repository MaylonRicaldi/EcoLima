[⬅️ Volver al README Principal](../../README.md)

# Reporte de Análisis de Valor Ganado - EVM (Earned Value Analysis Report)

- **Proyecto:** EcoLogística Lima – EcoLima | **Presupuesto hasta la Conclusión (BAC):** USD 14,237.00 | **Estado General:** Alcance completado (64 de 64 SP); costo dentro de la línea base según estimación | **Versión:** 1.0.0

> **Base del análisis (fecha de corte: 02/12/2026)**
> - **BAC:** subtotal del [Presupuesto del Proyecto](../02%20Planificaci%C3%B3n/04%20Presupuesto%20del%20proyecto%20V_1_0_0.md). La contingencia de USD 1,708.44 se mantiene aparte (presupuesto total: USD 15,945.44), sin uso registrado.
> - **Periodos:** el periodo actual es el Sprint 4; el acumulado anterior comprende los Sprints 1 a 3.
> - **PV y EV:** el BAC se distribuye por Story Points (USD 222.45 por SP), según los [Radiadores de Información](./05%20Radiadores%20de%20Informaci%C3%B3n%20V_1_0_0.md): 15, 13, 21 y 15 SP.
> - **AC (estimado, no medido):** el repositorio no registra costos ejecutados. Se asume que el costo de cada sprint fue igual a su costo presupuestado. Por ello, CV y CPI **no demuestran** el desempeño real del costo.
> - **Relación con el [Reporte de Variación](./02%20Reporte%20de%20Variaci%C3%B3n%20V_1_0_0.md):** con corte al 19/11/2026, ese reporte declara la variación de costo como N/D (no cuantificable), no usa estimaciones y mantiene validaciones pendientes en HU-06 a HU-11. Las cifras de este EVM son un **escenario estimado**, no sustituyen ese resultado. El EV considera el avance en Story Points que los Radiadores registran como completado; no acredita por sí solo la aceptación funcional.

## 1. Métricas de Desempeño EVM

| Métrica / Indicador | Periodo Actual | Acumulado Periodo Actual | Acumulado Periodo Anterior |
|---|---:|---:|---:|
| **Valor Planificado (PV)** | USD 3,336.80 | USD 14,237.00 | USD 10,900.20 |
| **Valor Ganado (EV)** | USD 3,336.80 | USD 14,237.00 | USD 10,900.20 |
| **Costo Real (AC)** (estimado) | USD 3,336.80 | USD 14,237.00 | USD 10,900.20 |
| **Variación del Cronograma (SV = EV - PV)** | USD 0.00 | USD 0.00 | USD 0.00 |
| **Variación del Costo (CV = EV - AC)** | USD 0.00 | USD 0.00 | USD 0.00 |
| **Índice de Desempeño del Cronograma (SPI = EV / PV)** | 1.00 | 1.00 | 1.00 |
| **Índice de Desempeño del Costo (CPI = EV / AC)** | 1.00 | 1.00 | 1.00 |

**Interpretación:**
- **SV = 0 y SPI = 1.00:** en cada sprint se completaron los Story Points planificados.
- **CV = 0 y CPI = 1.00:** resultan del supuesto usado para AC. No se puede afirmar que hubo ahorro ni sobrecosto.

## 2. Porcentajes de Avance Acumulado (Respecto al BAC)

- **Porcentaje Planificado (PV / BAC):** 100.00 %
- **Porcentaje Ganado (EV / BAC):** 100.00 %
- **Porcentaje Gastado (AC / BAC):** 100.00 % (estimado)

## 3. Análisis de Desviaciones

- **Causa raíz de la variación del cronograma:** el valor ganado no muestra variación (SV = 0). En fechas, el Reporte de Variación indica que no es posible cuantificar un retraso global, porque las fechas del Acta de Constitución son provisionales. Identifica como causas de las brechas: la diferencia entre la planificación inicial en Jira y la distribución vigente de historias, la falta de fechas planificadas de los Sprints 3 y 4, las validaciones pendientes y el seguimiento del tablero.
- **Impacto en el cronograma:** el SPI calculado por Story Points no mide retrasos en fechas. Según el Reporte de Variación, las validaciones pendientes de HU-06 a HU-11 pueden desplazar la aceptación final y el cierre.
- **Causa raíz de la variación del costo:** no es determinable. No existen partes de horas, comprobantes ni consumos de infraestructura registrados.
- **Impacto en el presupuesto:** según la estimación, no se supera el BAC ni se usa la contingencia. Este resultado debe confirmarse con costos reales.

## 4. Estimaciones a la Conclusión (EAC)

- **Fórmula 1 (EAC = BAC / CPI):** 14,237.00 / 1.00 = **USD 14,237.00**
- **Fórmula 2 (EAC = BAC / (CPI × SPI)):** 14,237.00 / (1.00 × 1.00) = **USD 14,237.00**
- **Fórmula 3 (EAC = AC + [(BAC - EV) / (CPI × SPI)]):** 14,237.00 + [(14,237.00 - 14,237.00) / (1.00 × 1.00)] = **USD 14,237.00**
- **EAC Seleccionado, Justificación y Explicación:** se selecciona la **Fórmula 3**, con **USD 14,237.00**. Separa el costo ya incurrido (AC) del trabajo restante (BAC - EV). Como no queda trabajo en Story Points, el EAC es igual al AC y la Estimación hasta Completar (ETC) es USD 0.00. Las tres fórmulas coinciden porque CPI y SPI son 1.00. El valor depende del AC estimado y no incluye costos posteriores de operación y mantenimiento.

---

*Versión del documento: 1.0.0*
