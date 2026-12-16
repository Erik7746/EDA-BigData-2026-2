# Gazole en Francia | ¿Cuándo solicitar una cotización?

El responsable de compras de una flota compara el primer día hábil con el día de menor mediana prevista entre D+1 y D+7. Se supone atención de lunes a viernes y margen de inventario suficiente. El indicador es el precio de referencia del panel en €/L. Para comprar se necesita una oferta real.

## CSV para ObservableHQ

El cuaderno 03 genera cuatro archivos en `outputs/observablehq/`. La visualización se desarrollará en ObservableHQ. Importa los CSV en UTF-8, con comas, punto decimal y fechas AAAA-MM-DD. Conserva las celdas vacías como valores ausentes y las fechas como días calendario.

| Archivo | Clave | Contenido |
|---|---|---|
| [serie_diaria.csv](outputs/observablehq/serie_diaria.csv) | fecha | Mediana del panel, cobertura y antigüedad del último cierre válido |
| [pronosticos.csv](outputs/observablehq/pronosticos.csv) | origen, h | Precios previstos, referencia, observado y banda histórica por horizonte |
| [decisiones.csv](outputs/observablehq/decisiones.csv) | origen, plazo_dias | Primer día hábil, mínimo previsto, ventaja, espera y señal de incertidumbre |
| [metricas.csv](outputs/observablehq/metricas.csv) | metodo, h | MAE, sesgo, tamaño de muestra y cobertura de la banda del método seleccionado |

Para comparar fechas, filtra `ventana_completa = 1` en pronósticos y elige un solo `plazo_dias` en decisiones antes de unir por `origen`. Para recuperar la simulación histórica usa `plazo_dias = 7` y `evaluable = 1`. Los resultados de la última emisión aún no figuran en la fuente.

## Cómo reproducir el análisis

Entorno comprobado en Windows con Python 3.12.10. Desde la raíz del proyecto abre PowerShell. Si ya tienes el entorno BigData20262 con las dependencias instaladas, basta con la última línea.

```powershell
py -3.12 -m venv BigData20262
.\BigData20262\Scripts\python.exe -m pip install -r requirements-lock.txt
.\BigData20262\Scripts\python.exe -m jupyter lab
```

En otros sistemas usa Python 3.12 y `requirements.txt` como lista de dependencias. Elige el kernel del entorno y ejecuta los cuadernos en orden, del 01 al 03. Empieza por Exploración incluso si aún no tienes los CSV. Cada uno comienza con sus propias importaciones. La ejecución regenera las salidas y puede tardar varios minutos.

| Orden | Fases de CRISP-DM | Entrada y producto |
|---|---|---|
| [01 · Exploración](notebooks/01_exploration/01_Exploracion_Precios_Diesel_Francia.ipynb) | Negocio y comprensión de datos | Descarga y verificación de Bronze → inventario, diccionario, calidad y cobertura |
| [02 · Silver](notebooks/02_cleaning/02_Preparacion_Silver_Gazole.ipynb) | Preparación | CSV de Bronze → panel, cierres por estación, reglas y series históricas de validación |
| [03 · Gold](notebooks/03_analysis/03_Gold_Pronostico_Gazole_7_Dias.ipynb) | Tabla analítica, modelado, evaluación y despliegue | Silver → serie, matriz, modelos, métricas y CSV para ObservableHQ |

**Datos.** Vincent Gourbin, [FuelInFranceData](https://huggingface.co/datasets/VincentGOURBIN/FuelInFranceData). El análisis usa 47 CSV mensuales en `data/bronze/AAAA/dataset_AAAA_MM.csv`, desde enero de 2023 hasta el 28 de noviembre de 2026. El inventario de tamaños y huellas SHA-256 está integrado en el cuaderno 01.

**Primera ejecución.** Abre 01 · Exploración. La sección 1.1 crea las carpetas, descarga los CSV que falten y verifica cada archivo antes del análisis. Si solo quieres preparar Bronze, ejecuta desde el inicio hasta «Bronze listo». La descarga completa requiere conexión y unos 4,55 GB. Los archivos verificados se reutilizan sin conexión.

Si la versión actual difiere, Exploración busca la publicación histórica del 29/11/2026 y solo acepta archivos que coincidan con la huella de referencia. Conserva las copias locales distintas con extensión `.bak`. Si se interrumpe la descarga, repite la sección 1.1. El [registro de verificación](outputs/verificacion_bronze.csv) indica el estado de cada mes.

El cuaderno 02 · Silver trabaja con los archivos locales de Bronze. Si falta algún mes, vuelve al inicio de 01. Para ejecutar 03 directamente se necesitan las salidas de 02 en `data/silver/`.

**Diccionarios y trazabilidad.** Consulta [los 16 campos de Bronze](outputs/diccionario_bronze.csv), las reglas del 02 y el diccionario de predictores del 03. [La tabla diaria](data/gold/mediana_diaria_gazole.csv) conserva el calendario y la cobertura. [La matriz supervisada](data/gold/matriz_supervisada.csv) tiene una fila por origen y horizonte. Las etiquetas futuras nunca entran como predictores. El ajuste usa 2023–2025, cuatro semestres con paneles históricos y selección previa a 2026. [La evaluación](outputs/evaluacion_gazole_2026.csv) conserva cada predicción y [las decisiones](outputs/decisiones_gazole.csv) permiten auditar el impacto. El modelo en `models/` se regenera con 03.

## Guion de demostración | 15 minutos

Abre la [presentación final](reports/Presentacion_Final_Pronostico_Diesel_Francia.pptx) y los tres cuadernos. Cada uno empieza con **Resultados para la exposición** y muestra salidas calculadas a partir de los CSV publicados. Ahí puedes revisar la evidencia sin preparar Bronze ni entrenar Ridge durante la exposición. Para refrescar las salidas, ejecuta las celdas de ese bloque en orden.

| Tiempo | Diapositivas | Evidencia en los cuadernos |
|---|---|---|
| 0–2 min | 1 a 4 | **01 · Exploración.** Presenta la pregunta de la portada y distingue el precio de referencia, el pronóstico y la decisión de cotizar. |
| 2–5 min | 5 y 6 | **01 · Exploración** para los 47 CSV y las repeticiones. **02 · Silver** para los totales de la auditoría, la vigencia de 168 horas y los 40 días sin mediana válida. |
| 5–9 min | 7 a 11 | **03 · Gold.** Muestra la validación temporal, la reducción del MAE del 9,35 %, los siete valores de la última emisión, el sesgo en alzas y la cobertura de las bandas. |
| 9–13 min | 12 | **03 · Gold.** Compara el plazo de siete días con el de tres en el caso del 13/09/2026. Muestra la ventaja prevista de 0,0038 €/L y su error histórico P80 de 0,0173 €/L antes de revelar que la referencia del viernes fue 0,082 €/L mayor. |
| 13–15 min | 13 y 14 | **03 · Gold.** Usa las 281 ventanas comparables para explicar la diferencia media de 2,09 € por 1 000 L y los 3,16 días de espera adicional. Cierra con el piloto de ocho semanas. |

Para mostrar la simulación basta el cuaderno 03, que usa los archivos preparados para ObservableHQ. Las ventanas históricas se solapan y la diferencia media se calcula sobre el precio de referencia del panel. El piloto evaluaría el costo efectivo por litro con ofertas y compras reales.

Material de referencia del curso RIDEMATCH y [Forecasting: Principles and Practice](https://otexts.com/fpp3/toolbox.html). La revisión y las pruebas contaron con apoyo de ChatGPT/Codex. Las cifras proceden de la ejecución de los cuadernos.
