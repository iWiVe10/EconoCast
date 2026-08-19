# EconoCast — Pronóstico de inflación con series temporales

EconoCast es un proyecto de ciencia de datos que transforma indicadores macroeconómicos mensuales en pronósticos de inflación. Integra un flujo reproducible de preparación de datos, entrenamiento SARIMAX, una API de inferencia con FastAPI y una aplicación interactiva en Streamlit para estimar el impacto de la inflación en gastos personales.

> **Objetivo del proyecto:** anticipar la inflación mensual mediante variables económicas exógenas y convertir el pronóstico en información comprensible para usuarios no técnicos.

## Resultados principales

El modelo final es un **SARIMAX(2, 0, 0) × (1, 0, 2, 12)** entrenado con 31 variables exógenas. Estas incluyen comercio exterior, tipo de cambio, inflación interanual y variaciones de las categorías que componen el índice de precios al consumidor.

| Métrica de validación | Resultado reportado |
|---|---:|
| MAE | 0.0927 |
| MdAE | 0.1844 |
| MAPE | 26.2431% |
| SMAPE | 31.4980% |
| R² | 0.7935 |

Los resultados corresponden al conjunto de validación documentado en `notebooks/SARIMAX_MAPE_75.ipynb`. El modelo explica aproximadamente el **79.35% de la variabilidad** observada. MAPE y SMAPE muestran que todavía existe margen de mejora, especialmente cuando la inflación mensual se aproxima a cero.

> **Nota de reproducibilidad:** el notebook imprime `RMSE = 0.0163`, pero la celda usa `mean_squared_error` sin aplicar la raíz cuadrada; por ello ese valor no se presenta como RMSE en esta documentación. El ajuste también registra una advertencia de convergencia, que debe considerarse al interpretar los resultados.

## Mi contribución

Mi trabajo se concentró en la base analítica que alimenta el modelado:

- análisis exploratorio de los indicadores económicos;
- limpieza, transformación y consolidación del dataset;
- construcción del pipeline de preprocesamiento;
- generación de variables temporales e indicadores de inflación;
- organización de los notebooks de análisis y preparación de datos;
- incorporación de los datasets crudo y procesado al flujo del proyecto.

Estas contribuciones están trazadas en el historial de Git mediante los commits de **Martin Farrera** y en los notebooks `data_analysis.ipynb` y `data_preprocessing.ipynb`. EconoCast fue desarrollado como proyecto colaborativo; la API, la aplicación web y la integración final fueron trabajo del equipo.

## Datos y enfoque de modelado

- **Granularidad:** mensual.
- **Cobertura:** enero de 1991 a enero de 2025 (409 observaciones).
- **Variable objetivo:** `Inflación Mensual (%)`.
- **Ingeniería de variables:** variaciones mensuales e interanuales del IPC y de sus categorías, junto con variables de comercio exterior y tipo de cambio.
- **Modelos explorados:** Naive Seasonal, Exponential Smoothing, AutoARIMA, Prophet, TBATS, ARIMA, SARIMA/SARIMAX y alternativas supervisadas documentadas en notebooks.
- **Modelo seleccionado:** SARIMAX con estacionalidad anual y covariables económicas.

Como referencias de exploración, el notebook de Darts reporta MAPE de **44.12%** para Naive Seasonal y **16.14%** para Exponential Smoothing. Estos experimentos son exploratorios y no usan necesariamente la misma partición o configuración que el SARIMAX final, por lo que no deben interpretarse como una comparación definitiva.

## Arquitectura del proyecto

```text
EconoCast/
├── data/                         # Datos crudos y dataset procesado
├── models/                       # Artefactos serializados del modelo
├── notebooks/                    # EDA, preprocesamiento y experimentación
├── econocast/
│   ├── api/fast.py               # Endpoint de predicción con FastAPI
│   ├── interface/main.py         # Orquestación del pipeline
│   ├── ml_logic/
│   │   ├── data.py               # Carga y persistencia de datos
│   │   ├── preprocessor.py       # Limpieza e ingeniería de variables
│   │   ├── model.py              # Entrenamiento, evaluación y forecast
│   │   └── registry.py           # Persistencia local del modelo
│   ├── webapp/app.py             # Interfaz de usuario con Streamlit
│   └── params.py                 # Variables objetivo y exógenas
├── Makefile                      # Comandos del flujo local
├── requirements.txt              # Dependencias
└── setup.py                      # Paquete Python instalable
```

El flujo principal es:

```mermaid
flowchart LR
    A[Datos macroeconómicos] --> B[Limpieza]
    B --> C[Ingeniería de variables]
    C --> D[Entrenamiento SARIMAX]
    D --> E[Modelo serializado]
    E --> F[API FastAPI]
    F --> G[Aplicación Streamlit]
```

## Stack técnico

| Área | Tecnologías |
|---|---|
| Análisis y transformación | Python, pandas, NumPy, Jupyter |
| Series temporales | statsmodels, Darts, Prophet |
| Machine learning | scikit-learn, XGBoost, TensorFlow |
| Visualización | Plotly, Streamlit |
| API | FastAPI, Uvicorn |
| Empaquetado y ejecución | setuptools, Make, Docker Compose |

## Ejecución local

### 1. Preparar el entorno

Se recomienda Python 3.10, ya que las versiones de TensorFlow declaradas corresponden a esa generación del runtime.

```bash
git clone https://github.com/iWiVe10/EconoCast.git
cd EconoCast
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
```

En Windows, activa el entorno con `.venv\Scripts\activate`.

### 2. Ejecutar el pipeline

```bash
make run_load_data
make run_preprocess_data
make run_train_model
make run_pred_model
```

### 3. Iniciar la API

```bash
make run_api
```

Consulta de ejemplo:

```bash
curl "http://127.0.0.1:8000/predict/?steps=12"
```

La documentación interactiva queda disponible en `http://127.0.0.1:8000/docs`.

### 4. Iniciar la aplicación web

Desde `econocast/webapp/`, ejecuta:

```bash
streamlit run app.py
```

La interfaz consume la API local en el puerto `8000`.

## Limitaciones y trabajo futuro

- El forecast reutiliza la última observación conocida de las variables exógenas; un entorno productivo debería incorporar proyecciones reales de esas covariables.
- La evaluación debe reforzarse con validación temporal walk-forward y métricas calculadas por un pipeline reproducible.
- La sensibilidad de MAPE ante valores cercanos a cero hace recomendable priorizar también MAE y SMAPE.
- El modelo final registra una advertencia de convergencia; conviene revisar la especificación y el proceso de optimización.
- Los experimentos exploratorios no comparten necesariamente la misma partición temporal, por lo que sus métricas no son directamente comparables.

## Autoría

Proyecto colaborativo desarrollado por el equipo de EconoCast. Esta versión del README destaca la contribución de **Martin Farrera** en análisis de datos y preprocesamiento, basada en el historial verificable del repositorio.
