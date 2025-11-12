# Trabajo Práctico 3: Aprendizaje no Supervisado (Macrodata)

Este repositorio contiene el desarrollo completo del TP3 usando un enfoque de aprendizaje no supervisado con el dataset `macrodata` de `statsmodels` (macroeconomía trimestral de EE. UU., 1959–2009). Todo el análisis se realiza en el notebook `Trabajo3_AprendizajeNoSupervisado.ipynb`, con explicaciones paso a paso y énfasis en la interpretación de resultados.

## Contenido
- `Trabajo3_AprendizajeNoSupervisado.ipynb`: Notebook principal con narrativa, código y visualizaciones.
- `README.md`: Este documento con objetivos, cómo ejecutar y hallazgos clave.

## Objetivos
- Aplicar PCA para comprender las dimensiones latentes de la economía (actividad real vs. precios/monetario).
- Visualizar la varianza explicada (scree plot) y realizar un biplot interpretativo.
- Reducir a 2 componentes principales para visualización y análisis.
- Realizar selección de variables por correlación para reducir redundancia.
- Ejecutar K-means sobre: (1) datos originales estandarizados, (2) proyección PCA-2D, (3) set tras selección de variables.
- Evaluar con método del codo e índice de silhouette; comparar resultados y extraer conclusiones.

## Por qué `macrodata`
- Es público, limpio, numérico y viene en `statsmodels` (no requiere Internet).
- Permite historias económicas reconocibles: décadas inflacionarias de los 70, desinflación de Volcker, Gran Moderación y crisis de 2008.
- PCA produce componentes con significado económico claro; K-means genera clústeres interpretables como “regímenes” macro.

## Cómo ejecutar
1. Requisitos mínimos: Python 3.9+, `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `statsmodels`.
2. Abrir `Trabajo3_AprendizajeNoSupervisado.ipynb` en Jupyter o VS Code y ejecutar secuencialmente las celdas.
3. No se necesitan archivos externos ni descargas.

## Hallazgos (resumen)
- PC1 captura el “ciclo agregado” (co-movimiento de PIB/consumo/inversión). PC2 separa el bloque de “precios/tasas” del real.
- Los clústeres en PCA-2D se organizan por regímenes macro: alta inflación/altas tasas (70s), desinflación y moderación (80s–90s), y la crisis 2008.
- La selección por alta correlación elimina redundancias del bloque real y mantiene variables representativas de cada dimensión.
- El mejor desempeño de K-means (por silhouette) suele darse en la proyección PCA-2D o en el set depurado, evidenciando que eliminar ruido y colinealidad mejora la separabilidad.

## Estructura del análisis en el notebook
- Exploración y preparación de datos (10 variables económico‑macro sugeridas)
- Estandarización y PCA con interpretación de cargas
- Scree plot y selección de número de componentes
- Biplot y visualización por décadas
- Selección de variables (umbral de correlación) y justificación
- K-means con K = 2..6 en tres representaciones; codo y silhouette
- Comparación y conclusiones con lecciones para analistas

## Créditos
- Datos: `statsmodels.datasets.macrodata`.
- Autor: Estudiante de EC0336-DS2-202502.

