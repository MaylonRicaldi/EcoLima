[⬅️ Volver al README Principal](../../README.md)

# Tableros de Control Híbridos (Hybrid Dashboards)

- **Proyecto:** EcoLogística Lima – EcoLima | **Frecuencia de Actualización:** al cierre de cada sprint y ante hitos del proyecto | **Versión:** 1.0.0

> **Fecha de corte:** 03/12/2026. **AC y CPI son estimados** (se asume costo igual a lo presupuestado; ver [Reporte EVM](./03%20Reporte%20de%20An%C3%A1lisis%20de%20Valor%20Ganado%20-%20EVM%20V_1_0_0.md)). **El SUS es simulado**, con cinco participantes ficticios.

## 1. Justificación de Métricas (Principio Less is More)

- **Necesidades de los interesados:** la dirección del proyecto y el docente necesitan ver avance, cronograma y costo; el equipo de desarrollo, el trabajo pendiente, las pruebas y los defectos; DistriRápido S.A.C. y los usuarios, el funcionamiento y la usabilidad del producto.
- **Criterios de selección de KPIs:** se eligen pocos indicadores que permitan decidir una acción y tengan una fuente identificable: PV, EV, AC, SPI y CPI (predictivo); Story Points completados y pendientes (adaptativo); pruebas E2E, cobertura, defectos y SUS (calidad). No se incluyen métricas sin datos, como disponibilidad (uptime).

## 2. Tabla Semáforo (RAG Chart) por Componente

| Componente / Entregable | Enfoque (Predictivo/Adaptativo) | Estado (🟢 Verde / 🟡 Ámbar / 🔴 Rojo) | Observación / Umbral |
|---|---|:---:|---|
| Alcance: HU-01 a HU-11 | Adaptativo | 🟡 Ámbar | 64 de 64 SP registrados como completados. El Reporte de Variación (19/11) mantenía pendiente la aceptación de HU-06 a HU-11. |
| Cronograma e hitos | Predictivo | 🟡 Ámbar | SPI 1.00 por Story Points. Fechas provisionales; retraso global no cuantificable. Verde: SPI ≥ 0.95 e hitos confirmados. |
| Costo | Predictivo | 🟡 Ámbar | CPI 1.00 estimado; sin costos reales registrados. Verde: CPI ≥ 0.95 con costos medidos. |
| Funcionalidad de rutas y entregas | Adaptativo | 🔴 Rojo | Revisión del código (03/12): encargar un pedido a una ruta falla; la asignación no respeta siempre la categoría de licencia. Rojo: defecto crítico abierto. |
| Base de datos (script de instalación) | Predictivo | 🔴 Rojo | En prueba local (03/12), el script no incluye columnas que exige el inicio de sesión. |
| Pruebas E2E (Chromium) | Adaptativo | 🟢 Verde | 27 aprobadas, 0 fallidas, 1 omitida (20/11). Firefox y WebKit sin resultado documentado. |
| Cobertura de pruebas (backend) | Adaptativo | 🔴 Rojo | 53.6 % en ejecución local (03/12; 45 de 45 pruebas aprobadas). Meta: 80 %. |
| Accesibilidad (vistas auditadas) | Predictivo | 🟢 Verde | Lighthouse 100/100, axe 0 incidencias, WAVE 9.8/10. |
| Usabilidad (SUS) | Adaptativo | 🟡 Ámbar | 85.5/100, sobre el umbral de 68, pero simulado. |

## 3. Gráficos de Desempeño Predictivo y Ágil

- **3.1 Tendencias de Variación y Valor Ganado (Líneas):**

```mermaid
xychart-beta
    title "PV, EV y AC acumulados (USD)"
    x-axis ["Inicio", "Sprint 1", "Sprint 2", "Sprint 3", "Sprint 4"]
    y-axis "USD" 0 --> 16000
    line [0, 3337, 6229, 10900, 14237]
    line [0, 3337, 6229, 10900, 14237]
    line [0, 3337, 6229, 10900, 14237]
```

*Las tres líneas (PV, EV y AC estimado) se superponen.*

| Corte | PV | EV | AC (estimado) | SV | CV |
|---|---:|---:|---:|---:|---:|
| Sprint 1 | 3,336.80 | 3,336.80 | 3,336.80 | 0.00 | 0.00 |
| Sprint 2 | 6,228.69 | 6,228.69 | 6,228.69 | 0.00 | 0.00 |
| Sprint 3 | 10,900.20 | 10,900.20 | 10,900.20 | 0.00 | 0.00 |
| Sprint 4 | 14,237.00 | 14,237.00 | 14,237.00 | 0.00 | 0.00 |

**Interpretación:** PV, EV y AC acumulados coinciden hasta USD 14,237.00; SV y CV son 0. La coincidencia de EV con PV refleja los Story Points completados por sprint; la de AC es consecuencia del supuesto de costo.

- **3.2 Flujo Acumulado / Áreas Apiladas:**

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#d9d9d9, #2e9e5b"
---
xychart-beta
    title "Story Points: completado (verde) y pendiente (gris)"
    x-axis ["Inicio", "Sprint 1", "Sprint 2", "Sprint 3", "Sprint 4"]
    y-axis "Story Points" 0 --> 70
    bar [64, 64, 64, 64, 64]
    bar [0, 15, 28, 49, 64]
```

**Interpretación:** el trabajo completado pasa de 0 a 64 SP y el pendiente llega a 0. El gráfico usa solo los cierres de sprint, por lo que no muestra el trabajo en curso ni cuellos de botella dentro de cada sprint.

- **3.3 Relación Costo-Cronograma (SPI vs. CPI con tamaño CSI):**

```mermaid
quadrantChart
    title SPI vs. CPI (burbuja: SUS 85.5 simulado)
    x-axis "SPI menor que 1" --> "SPI mayor que 1"
    y-axis "CPI menor que 1" --> "CPI mayor que 1"
    Cierre: [0.5, 0.5] radius: 25, color: #2563eb
```

**Interpretación:** el proyecto se ubica en SPI 1.00 y CPI 1.00 (estimado). No hay una medición de satisfacción del cliente (CSI); como referencia para el tamaño de la burbuja se usa el SUS simulado de 85.5, que mide usabilidad y no satisfacción. Se muestra una sola burbuja porque solo existe ese valor.

- **3.4 Medidores de Estado (Gauges) / Gráficos de Barras:**

| Medidor | Valor | Meta | Estado |
|---|---|---|:---:|
| SPI | `██████████` 1.00 | ≥ 0.95 | 🟢 |
| CPI (estimado) | `██████████` 1.00 | ≥ 0.95 con costos medidos | 🟡 |
| Cobertura backend | `█████░░░░░` 53.6 % | ≥ 80 % | 🔴 |
| SUS (simulado) | `█████████░` 85.5 / 100 | ≥ 68 con usuarios reales | 🟡 |

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2563eb"
---
xychart-beta
    title "Story Points completados por sprint"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3", "Sprint 4"]
    y-axis "Story Points" 0 --> 25
    bar [15, 13, 21, 15]
```

```mermaid
pie showData
    title Pruebas E2E en Chromium
    "Aprobadas" : 27
    "Omitidas" : 1
```

**Interpretación:** los Story Points y las pruebas E2E en Chromium muestran resultados favorables. La brecha principal es la cobertura del backend (53.6 % frente a 80 %). Antes del cierre se recomienda corregir los defectos en rojo, ampliar la cobertura, registrar costos reales y aplicar el SUS a participantes reales.

---

*Versión del documento: 1.0.0*
