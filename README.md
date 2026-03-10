<h1 align="center"> Telecom X – Parte 2: Predicción de Cancelación Alura G9</h1>


## Contenido

- [Descripción](#-Descripción)
- [Instalación y ejecución](#-Instalación-y-ejecución)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Autor](#-autor)

## Descripción
Este proyecto se enfoca en la prediccion de la evasión de clientes ( o Abandono) en una empresa de telecomunicaciones, como parte del Challenge de aLugara G9 "Telecom X Parte 2". 
El objetivo de este análisis es predecir el abandono de clientes de TelecomX mediante la construcción y evaluación de varios modelos de Machine Learning. 
Se compararon seis algoritmos: Dummy, Árbol de Decisión, Regresión Logística, KNN, Random Forest y SVM. Tras una evaluación utilizando métricas como Exactitud, Precisión, Recuperación, F1-score y ROC-AUC, se determinó cual es el mejor modelos, y se indican las conclusiones y estrategias de retencion.
Se abordan desafíos como el desbalance de clases y se prioriza la minimización de falsos negativos para optimizar el impacto en el negocio.

## Instalación y ejecución
1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/karim-hernandez/Challange_TelecomX_Parte2.git
   ```
2. **Instalar dependencias**:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly scikit-learn imblearn ipython
   ```
3. **Abrir el Notebook**:
   ```bash
   jupyter notebook TelecomX_Parte2LATAM.ipynb.ipynb
   ```
4. **Ejecutar las celdas**:
   Ejecuta todas las celdas en orden para reproducir el análisis completo.

## Estructura del proyecto al ejecutarse

La carpeta de imagenes se creara al ejecutarse el proyecto
```
Challenge Telecom X/
│
├── TelecomX_LATAM.ipynb 
├── README.md                     
```


## Posibles Problemas y Soluciones

*   **Errores de conexión a la URL de datos:** Asegúrate de tener una conexión a internet estable. Si el enlace `datos_url` cambia o deja de estar disponible, el notebook no podrá cargar los datos.

*   **Problemas de versiones de librerías:** Si experimentas errores relacionados con librerías, puede ser derivado de una incompatibilidad de versiones. 

*   **Rendimiento lento en visualizaciones:** Algunas visualizaciones interactivas pueden ser lentas, ten paciencia.
## Autor
**Karim Gibrán Hernández Chahán** [karim-hernandez](https://github.com/karim-hernandez)
