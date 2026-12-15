# Pronóstico a siete días del diésel en Francia

**Informe de cierre.** La regresión Ridge redujo el error absoluto medio de los siete horizontes en **9,35 %** frente a persistencia en la prueba de 2026. El MAE pasó de **0,0336 a 0,0305 €/L**. Durante las alzas fuertes, Ridge subestimó el precio en promedio en **0,0480 €/L**.

## Qué precio se pronostica

Gold calcula la mediana en €/L de los precios de cierre elegibles de un panel fijo de 4 820 estaciones. Exige al menos 4 338 estaciones por día. Entre 2023 y 2025, 1 044 de 1 096 fechas cumplen el umbral. En 2026, hasta el 28 de noviembre, lo cumplen 292 de 332. Las demás fechas conservan un objetivo ausente. Cada fila de Gold incluye la cobertura, los rezagos calendario y las medias móviles al cierre.

## Evaluación temporal

Se ajustó una regresión regularizada para cada horizonte con datos de 2023–2025. Cuatro bloques semestrales de validación de origen móvil permitieron elegir la regularización y la mejor referencia. En la prueba se actualizaron los datos de entrada después de cada cierre con coeficientes fijos. Los MAE siguientes usan fechas comparables dentro de cada horizonte. El archivo de métricas incluye los conteos y el sesgo.

| Horizonte en días | Ridge (€/L) | Persistencia (€/L) | Semanal (€/L) | Histórica (€/L) |
|---:|---:|---:|---:|---:|
| 1 | 0,0095 | 0,0103 | 0,0540 | 0,3491 |
| 2 | 0,0176 | 0,0194 | 0,0541 | 0,3500 |
| 3 | 0,0253 | 0,0276 | 0,0542 | 0,3510 |
| 4 | 0,0313 | 0,0346 | 0,0542 | 0,3519 |
| 5 | 0,0375 | 0,0414 | 0,0541 | 0,3529 |
| 6 | 0,0430 | 0,0478 | 0,0542 | 0,3539 |
| 7 | 0,0491 | 0,0542 | 0,0542 | 0,3549 |

## Siete valores desde el último cierre disponible

Emisión retrospectiva al **28 de noviembre de 2026**, cuando la mediana de cierre fue de **1,998 €/L**. El horizonte termina el 5 de diciembre.

| Horizonte | Fecha objetivo | Mediana pronosticada (€/L) |
|---|---|---:|
| D+1 | 2026-11-29 | 1,9921 |
| D+2 | 2026-11-30 | 1,9873 |
| D+3 | 2026-12-01 | 1,9834 |
| D+4 | 2026-12-02 | 1,9799 |
| D+5 | 2026-12-03 | 1,9767 |
| D+6 | 2026-12-04 | 1,9741 |
| D+7 | 2026-12-05 | 1,9725 |

## Decisión de cotización

Suponiendo disponibilidad de lunes a viernes y siete días de margen, el menor pronóstico hábil corresponde al **4 de diciembre**. La regla prioriza el primer mínimo en caso de empate. En 281 orígenes históricos comparables de 2026, el día elegido por Ridge tuvo un precio de referencia **0,00209 €/L menor en promedio** que el primer día hábil, con una espera adicional media de **3,16 días**.

La simulación usa ventanas solapadas y un calendario laboral simplificado. La cobertura del panel condiciona las fechas evaluables. Para una decisión efectiva de compra se requieren ofertas, inventario, plazos de suministro y calendario real del proveedor.
