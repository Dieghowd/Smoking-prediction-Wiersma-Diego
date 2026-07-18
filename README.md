# Trabajo Práctico 2 - Predicción de fumadores

## Descripción del proyecto

El objetivo de este trabajo práctico es desarrollar un modelo de Machine Learning capaz de predecir si una persona es fumadora o no a partir de diferentes características físicas, clínicas y de salud.

La variable objetivo es `smoking`, donde:

- `0`: persona no fumadora.
- `1`: persona fumadora.

Para desarrollar el proyecto se utilizaron dos conjuntos de datos:

- Un conjunto etiquetado de 50.000 registros, utilizado para entrenar y evaluar los modelos.
- Un conjunto sin etiquetas de 5.692 registros, utilizado para generar las predicciones finales.

La métrica principal utilizada para evaluar los modelos fue el **F1-Score de la clase 1**, correspondiente a las personas fumadoras.

---

## Estructura del proyecto

```text
TP2/
│
├── data/
│   ├── raw/
│   │   ├── smoking_prediction.xlsx - smoking_prediction.csv
│   │   └── smoking_prediction_entrega.xlsx - smoking_prediction.csv
│   │
│   └── processed/
│       ├── train.csv
│       ├── test.csv
│       ├── train_procesado.csv
│       ├── test_procesado.csv
│       ├── resultados_validacion_cruzada.csv
│       ├── metricas_validacion.csv
│       ├── importancia_variables.csv
│       └── predicciones_finales.csv
│
├── models/
│   ├── preprocesador.joblib
│   └── modelo_random_forest.joblib
│
├── notebooks/
│   ├── 01_lectura_y_discovery.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_preprocesamiento.ipynb
│   ├── 04_entrenamiento_y_optimizacion.ipynb
│   ├── 05_validacion.ipynb
│   └── 06_prediccion.ipynb
│
├── requirements.txt
└── README.md
```

---

## Metodología

El proyecto se desarrolló siguiendo las siguientes etapas:

1. Lectura y revisión inicial de los datos.
2. División del conjunto etiquetado en Train y Test.
3. Análisis exploratorio utilizando solamente Train.
4. Eliminación de variables que no aportaban información.
5. Codificación de variables categóricas.
6. Estandarización de variables numéricas.
7. Comparación de modelos mediante validación cruzada.
8. Optimización del modelo seleccionado.
9. Evaluación final en Train y Test.
10. Generación de predicciones sobre los datos sin etiquetas.

La división entre Train y Test se realizó antes de codificar, escalar o aplicar cualquier otra transformación.

El preprocesador se ajustó únicamente con Train mediante `fit_transform()`. Sobre Test y los datos sin etiquetas se utilizó solamente `transform()`.

De esta manera, se evitó que el escalador o el codificador aprendieran información proveniente de Test.

---

# Mapa de datos

El siguiente diagrama muestra el recorrido de los datos durante el proyecto:

```mermaid
flowchart TD
    A[Datos etiquetados<br/>50.000 registros y 27 columnas] --> B[División inicial]

    B --> C[Train<br/>40.000 registros]
    B --> D[Test<br/>10.000 registros]

    C --> E[Análisis exploratorio]
    C --> F[Ajuste del preprocesador]

    F --> G[Train procesado]
    D --> H[Aplicación del preprocesador<br/>sin volver a ajustarlo]
    H --> I[Test procesado]

    G --> J[Validación cruzada]
    J --> K[Comparación de modelos]
    K --> L[Optimización de Random Forest]
    L --> M[Modelo final]

    M --> N[Evaluación en Train y Test]
    I --> N

    O[Datos sin etiquetas<br/>5.692 registros y 26 columnas] --> P[Aplicación del preprocesador entrenado]
    P --> Q[Datos procesados para predicción]
    Q --> R[Modelo final]
    R --> S[predicciones_finales.csv<br/>5.692 registros y 27 columnas]
```

## Resumen de los conjuntos de datos

| Conjunto | Filas | Columnas | Variable objetivo | Uso |
|---|---:|---:|---|---|
| Datos etiquetados originales | 50.000 | 27 | `smoking` | División inicial |
| Train | 40.000 | 27 | `smoking` | EDA, preprocesamiento y entrenamiento |
| Test | 10.000 | 27 | `smoking` | Evaluación final |
| Datos sin etiquetas | 5.692 | 26 | No contiene | Generación de predicciones |
| Predicciones finales | 5.692 | 27 | `smoking_prediction` | Archivo final de entrega |

## Archivos generados

| Archivo | Descripción |
|---|---|
| `data/processed/train.csv` | Conjunto de entrenamiento sin transformaciones |
| `data/processed/test.csv` | Conjunto de prueba sin transformaciones |
| `data/processed/train_procesado.csv` | Train codificado y escalado |
| `data/processed/test_procesado.csv` | Test transformado con el preprocesador ajustado en Train |
| `models/preprocesador.joblib` | Preprocesador ajustado con Train |
| `models/modelo_random_forest.joblib` | Modelo final seleccionado |
| `data/processed/resultados_validacion_cruzada.csv` | Comparación de modelos mediante validación cruzada |
| `data/processed/metricas_validacion.csv` | Métricas finales de Train y Test |
| `data/processed/importancia_variables.csv` | Importancia relativa de las variables |
| `data/processed/predicciones_finales.csv` | Predicciones sobre los datos sin etiquetas |

---

# Diccionario de datos

| Variable | Tipo | Descripción | Tratamiento |
|---|---|---|---|
| `ID` | Entera | Identificador único del registro | Se elimina antes del modelado |
| `gender` | Categórica | Género de la persona | One Hot Encoding |
| `age` | Numérica | Edad de la persona | StandardScaler |
| `height(cm)` | Numérica | Altura en centímetros | StandardScaler |
| `weight(kg)` | Numérica | Peso en kilogramos | StandardScaler |
| `waist(cm)` | Numérica | Medida de la cintura en centímetros | StandardScaler |
| `eyesight(left)` | Numérica | Resultado visual del ojo izquierdo | StandardScaler |
| `eyesight(right)` | Numérica | Resultado visual del ojo derecho | StandardScaler |
| `hearing(left)` | Numérica | Resultado auditivo del oído izquierdo | StandardScaler |
| `hearing(right)` | Numérica | Resultado auditivo del oído derecho | StandardScaler |
| `systolic` | Numérica | Presión arterial sistólica | StandardScaler |
| `relaxation` | Numérica | Presión arterial de relajación | StandardScaler |
| `fasting blood sugar` | Numérica | Nivel de glucosa en ayunas | StandardScaler |
| `Cholesterol` | Numérica | Nivel de colesterol total | StandardScaler |
| `triglyceride` | Numérica | Nivel de triglicéridos | StandardScaler |
| `HDL` | Numérica | Nivel de colesterol HDL | StandardScaler |
| `LDL` | Numérica | Nivel de colesterol LDL | StandardScaler |
| `hemoglobin` | Numérica | Nivel de hemoglobina | StandardScaler |
| `Urine protein` | Numérica | Resultado de proteínas en orina | StandardScaler |
| `serum creatinine` | Numérica | Nivel de creatinina sérica | StandardScaler |
| `AST` | Numérica | Nivel de la enzima AST | StandardScaler |
| `ALT` | Numérica | Nivel de la enzima ALT | StandardScaler |
| `Gtp` | Numérica | Nivel de la enzima GTP | StandardScaler |
| `oral` | Categórica | Indicador relacionado con el examen oral | Se elimina porque posee un único valor |
| `dental caries` | Binaria | Indica presencia de caries | Se conserva como variable numérica |
| `tartar` | Categórica | Indica presencia de sarro | One Hot Encoding |
| `smoking` | Binaria | Variable objetivo: `0` no fumador y `1` fumador | Target |
| `smoking_prediction` | Binaria | Predicción final: `0` o `1` | Solo aparece en el archivo final |

---

# Descripción de las notebooks

## 01 - Lectura y división de los datos

En esta notebook se cargaron los archivos originales.

El conjunto etiquetado fue dividido de la siguiente manera:

- 80 % para entrenamiento.
- 20 % para prueba.

La división se realizó mediante `train_test_split` y se utilizó `stratify=y` para mantener una proporción similar de fumadores y no fumadores en ambos conjuntos.

La separación se realizó antes de codificar, escalar, imputar o tratar valores extremos.

Los conjuntos resultantes fueron guardados como:

```text
data/processed/train.csv
data/processed/test.csv
```

El conjunto sin etiquetas quedó separado para utilizarlo solamente durante la generación de predicciones finales.

---

## 02 - Análisis exploratorio de datos

El análisis exploratorio se realizó únicamente sobre el conjunto Train.

Durante esta etapa se revisaron:

- Dimensiones del conjunto.
- Tipos de datos.
- Valores faltantes.
- Filas duplicadas.
- Cantidad de valores únicos.
- Distribución de la variable objetivo.
- Variables categóricas.
- Distribuciones de variables numéricas.
- Presencia de posibles valores extremos.

También se plantearon hipótesis relacionadas con:

- El género y el tabaquismo.
- La presencia de sarro.
- La presencia de caries.
- La edad.
- La hemoglobina.
- Los triglicéridos.
- La variable `Gtp`.

Los gráficos permitieron observar diferencias descriptivas entre fumadores y no fumadores.

Estas diferencias no representan necesariamente relaciones causales.

Por indicación del profesor, no se calculó el coeficiente de correlación de Pearson entre las variables predictoras y la variable objetivo `smoking`.

---

## 03 - Preprocesamiento

En esta notebook se prepararon los datos para el entrenamiento de los modelos.

Se eliminaron las siguientes variables:

- `ID`, porque funciona solamente como identificador.
- `oral`, porque contiene una sola categoría y no permite diferenciar registros.

Las variables categóricas fueron transformadas mediante `OneHotEncoder`.

Las variables numéricas fueron estandarizadas mediante `StandardScaler`.

El preprocesador fue ajustado solamente con Train:

```python
X_train_procesado = preprocesador.fit_transform(X_train)
```

Luego, las transformaciones aprendidas fueron aplicadas sobre Test:

```python
X_test_procesado = preprocesador.transform(X_test)
```

No se utilizó `fit_transform()` sobre Test.

Los resultados fueron guardados como:

```text
data/processed/train_procesado.csv
data/processed/test_procesado.csv
models/preprocesador.joblib
```

Los posibles valores extremos encontrados durante el EDA no fueron eliminados automáticamente, ya que podían representar casos reales y contener información útil.

---

## 04 - Entrenamiento y optimización

En esta notebook se compararon los siguientes modelos:

- Regresión logística.
- Árbol de decisión.
- Random Forest.

La comparación se realizó mediante validación cruzada estratificada utilizando solamente el conjunto Train.

Se analizaron las siguientes métricas:

- Accuracy.
- Precision.
- Recall.
- F1-Score.

También se compararon los resultados de entrenamiento y validación para detectar posibles señales de sobreajuste.

La elección del modelo se realizó observando principalmente el F1-Score promedio de validación.

Random Forest presentó el mejor equilibrio general y fue seleccionado para la etapa de optimización.

La optimización se realizó mediante `GridSearchCV`, probando diferentes combinaciones de:

- Cantidad de árboles.
- Profundidad máxima.
- Cantidad mínima de muestras por hoja.
- Balance de clases.

El conjunto Test no fue utilizado para seleccionar el modelo ni para modificar sus parámetros.

El modelo final fue guardado como:

```text
models/modelo_random_forest.joblib
```

Los resultados de validación cruzada fueron guardados como:

```text
data/processed/resultados_validacion_cruzada.csv
```

---

## 05 - Validación del modelo final

En esta notebook se cargó el modelo seleccionado mediante validación cruzada.

El modelo fue evaluado tanto sobre Train como sobre Test.

Se calcularon las siguientes métricas:

- Accuracy.
- Precision.
- Recall.
- F1-Score.
- ROC-AUC.

También se generaron:

- Reporte de clasificación.
- Matriz de confusión.
- Curva ROC.
- Tabla de importancia de variables.
- Gráfico de las variables más importantes.

La comparación entre Train y Test permitió analizar la capacidad de generalización del modelo y detectar posibles señales de sobreajuste.

La matriz de confusión permitió identificar:

- No fumadores correctamente clasificados.
- Fumadores correctamente clasificados.
- Falsos positivos.
- Falsos negativos.

El ROC-AUC permitió analizar la capacidad del modelo para diferenciar fumadores de no fumadores utilizando distintos umbrales.

La importancia de variables representa cuánto utilizó Random Forest cada característica para realizar sus predicciones. No representa una relación causal.

Después de observar los resultados de Test no se realizaron nuevas modificaciones sobre el modelo.

Los resultados fueron guardados en:

```text
data/processed/metricas_validacion.csv
data/processed/importancia_variables.csv
```

---

## 06 - Generación de predicciones finales

En esta notebook se cargó el conjunto de 5.692 registros sin etiquetas.

Se aplicó el mismo preprocesador utilizado durante el entrenamiento.

El preprocesador no fue ajustado nuevamente sobre los datos de entrega:

```python
X_prediccion_procesado = preprocesador.transform(X_prediccion)
```

Luego, el modelo Random Forest generó una predicción para cada registro.

Las predicciones fueron incorporadas en una nueva columna llamada:

```text
smoking_prediction
```

La columna contiene únicamente los siguientes valores:

- `0`: no fumador.
- `1`: fumador.

También se generaron gráficos para observar:

- Cantidad de predicciones por clase.
- Porcentaje de fumadores y no fumadores predichos.
- Distribución de las probabilidades estimadas.

Como este conjunto no contiene los valores reales de `smoking`, no es posible calcular Accuracy, Precision, Recall o F1-Score sobre las predicciones finales.

El archivo fue guardado como:

```text
data/processed/predicciones_finales.csv
```

---

# Experimentos realizados

## Regresión logística

La regresión logística se utilizó como modelo lineal de referencia.

Presentó resultados estables entre entrenamiento y validación, aunque tuvo menor capacidad para representar relaciones complejas entre las variables.

## Árbol de decisión

El árbol de decisión obtuvo resultados altos sobre Train.

Sin embargo, su rendimiento disminuyó durante la validación cruzada, mostrando una tendencia al sobreajuste.

## Random Forest

Random Forest combina las predicciones de múltiples árboles de decisión.

Este modelo presentó un mejor equilibrio entre Precision, Recall y F1-Score durante la validación cruzada.

Por este motivo fue seleccionado y posteriormente optimizado mediante `GridSearchCV`.

---

# Resultados

Los resultados definitivos se encuentran almacenados en:

```text
data/processed/metricas_validacion.csv
```

Las métricas utilizadas fueron:

- **Accuracy:** proporción total de predicciones correctas.
- **Precision:** proporción de personas realmente fumadoras entre todas las clasificadas como fumadoras.
- **Recall:** proporción de fumadores correctamente detectados.
- **F1-Score:** equilibrio entre Precision y Recall.
- **ROC-AUC:** capacidad del modelo para diferenciar fumadores de no fumadores utilizando distintos umbrales.

La métrica principal del proyecto es el F1-Score de la clase fumador.

Los valores exactos pueden consultarse ejecutando la Notebook 05 o abriendo el archivo:

```text
data/processed/metricas_validacion.csv
```

---

# Prevención de filtración de información

La división entre Train y Test se realizó antes de aplicar cualquier transformación.

El preprocesador aprendió sus parámetros únicamente a partir de Train:

```python
X_train_procesado = preprocesador.fit_transform(X_train)
```

Test recibió únicamente las transformaciones aprendidas:

```python
X_test_procesado = preprocesador.transform(X_test)
```

Los datos sin etiquetas también recibieron las transformaciones previamente aprendidas:

```python
X_prediccion_procesado = preprocesador.transform(X_prediccion)
```

Además, la selección y optimización del modelo se realizó mediante validación cruzada utilizando solamente Train.

Test fue utilizado posteriormente para la evaluación final.

---

# Conclusiones generales

El proyecto permitió construir un flujo completo de Machine Learning para resolver un problema de clasificación binaria.

La separación de Train y Test se realizó antes de cualquier transformación, evitando que el preprocesamiento aprendiera información del conjunto de prueba.

El análisis exploratorio permitió conocer la distribución de las variables, plantear hipótesis y detectar características potencialmente útiles.

Los modelos fueron comparados mediante validación cruzada utilizando únicamente Train.

Random Forest presentó el mejor equilibrio general y fue seleccionado como modelo final.

La evaluación sobre Train y Test permitió analizar el rendimiento del modelo y su capacidad de generalización.

Finalmente, el preprocesador y el modelo fueron aplicados sobre los datos sin etiquetas para generar el archivo de predicciones solicitado.

---

# Requisitos

Para ejecutar el proyecto se necesita Python 3 y las siguientes librerías:

- pandas
- numpy
- matplotlib
- scikit-learn
- joblib
- jupyter

Las dependencias se encuentran declaradas en:

```text
requirements.txt
```

---

# Instalación

## 1. Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
```

Ingresar a la carpeta del proyecto:

```bash
cd TP2
```

## 2. Crear un entorno virtual

En Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

En Linux o macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

## 3. Instalar las dependencias

```bash
pip install -r requirements.txt
```

## 4. Iniciar Jupyter Notebook

```bash
jupyter notebook
```

---

# Orden de ejecución

Las notebooks deben ejecutarse en el siguiente orden:

```text
1. 01_lectura_y_discovery.ipynb
2. 02_eda.ipynb
3. 03_preprocesamiento.ipynb
4. 04_entrenamiento_y_optimizacion.ipynb
5. 05_validacion.ipynb
6. 06_prediccion.ipynb
```

Antes de realizar la entrega se recomienda reiniciar el kernel y ejecutar todas las notebooks desde el comienzo.

---

# Archivo de entrega

El archivo final con las predicciones se encuentra en:

```text
data/processed/predicciones_finales.csv
```

El archivo contiene las columnas originales del conjunto sin etiquetas y una nueva columna llamada:

```text
smoking_prediction
```

Esta columna contiene únicamente valores `0` o `1`.

---

# Autor

Trabajo Práctico 2 desarrollado para la materia de Ingeniería en Inteligencia Artificial.