# Datos de planta para Looker Studio

El CSV contiene una fila por día y solo valores de origen (sin fórmulas ni fila de totales), para que Looker Studio pueda inferir tipos y agregar correctamente las métricas por fecha, semana o mes. Los datos son ficticios.

## Conectar

1. En Looker Studio, crea un informe y añade una fuente de datos **Archivo subido** (o importa el CSV en Google Sheets y conéctalo como Google Sheets).
2. Sube `datos-planta-mecatronica-noviembre-2026.csv`.
3. Comprueba los tipos: `production_date` como Fecha; minutos, segundos y piezas como Número.
4. Crea estos campos calculados como métricas. Configura los porcentajes con formato **Porcentaje**.

## Campos calculados sugeridos

Usa estas expresiones en campos calculados de la fuente de datos:

- **availability** — Disponibilidad: `SUM(operating_minutes) / SUM(planned_minutes)`
- **performance** — Rendimiento: `SUM(total_pieces * ideal_cycle_seconds) / (SUM(operating_minutes) * 60)`
- **quality** — Calidad a la primera: `SUM(first_pass_good_pieces) / SUM(total_pieces)`
- **oee** — OEE: `availability * performance * quality`
- **rework_rate** — Tasa de retrabajo: `SUM(rework_pieces) / SUM(total_pieces)`
- **scrap_rate** — Tasa de scrap: `SUM(scrap_pieces) / SUM(total_pieces)`
- **plan_attainment** — Cumplimiento del plan: `SUM(total_pieces) / SUM(target_pieces)`
- **good_pieces** — Piezas buenas a la primera: `SUM(first_pass_good_pieces)`
- **rework_pieces_total** — Piezas a retrabajar: `SUM(rework_pieces)`
- **scrap_pieces_total** — Piezas scrap: `SUM(scrap_pieces)`
- **nonconforming_pieces** — Piezas no conformes: `SUM(rework_pieces) + SUM(scrap_pieces)`

Las fórmulas de OEE usan totales ponderados por periodo, en lugar de promediar porcentajes diarios. El rendimiento es el tiempo de ciclo ideal total dividido por el tiempo operativo; si tu planta maneja varias líneas o productos con distintos ciclos ideales, conviene separar las series por línea/producto y validar el cálculo según vuestro criterio de OEE.
