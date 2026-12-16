# Gazole en Francia | ¿Cuándo solicitar una cotización?

El responsable de compras de una flota compara el primer día hábil con el día de menor mediana prevista entre D+1 y D+7. Se supone atención de lunes a viernes y margen de inventario suficiente. El indicador es el precio de referencia del panel en €/L. Para comprar se necesita una oferta real.



## Cómo ejecutar los notebooks con Python 3.12

Instala Python 3.12 y abre una terminal en la raíz del repositorio, donde están `requirements.txt` y la carpeta `notebooks/`. Crea un entorno virtual e inicia JupyterLab con el intérprete de ese entorno.

### Windows (PowerShell)

```powershell
py -3.12 --version
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
.\.venv\Scripts\python.exe -m ipykernel install --user --name gazole-py312 --display-name "Gazole (Python 3.12)"
.\.venv\Scripts\python.exe -m jupyter lab
```

El archivo `requirements-lock.txt` fija las dependencias del entorno comprobado con Python 3.12.10 en Windows.

### Linux y macOS

```bash
python3.12 --version
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m ipykernel install --user --name gazole-py312 --display-name "Gazole (Python 3.12)"
.venv/bin/python -m jupyter lab
```

### Orden de ejecución

En JupyterLab, abre cada cuaderno con el kernel **Gazole (Python 3.12)**. La primera vez, ejecuta desde **Flujo reproducible** hasta el final de cada cuaderno. Completa el 01 antes de abrir el 02 y completa el 02 antes de ejecutar el 03. Las celdas de **Resultados para la exposición** leen los CSV generados y se pueden volver a ejecutar después de completar el flujo.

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

Material de referencia del curso RIDEMATCH y [Forecasting: Principles and Practice](https://otexts.com/fpp3/toolbox.html). La revisión y las pruebas contaron con apoyo de ChatGPT/Codex. Las cifras proceden de la ejecución de los cuadernos.
