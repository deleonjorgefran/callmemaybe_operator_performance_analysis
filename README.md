# CallMeMaybe | Análisis del desempeño de operadores

## Descripción del proyecto
CallMeMaybe es una empresa de telefonía virtual que busca mejorar la calidad de su servicio mediante el análisis del desempeño de sus operadores.

El objetivo de este proyecto fue analizar los registros de llamadas, identificar posibles problemas de atención y proponer recomendaciones basadas en datos.

## Herramientas utilizadas
- Python y pandas
- NumPy y SciPy
- Matplotlib y Seaborn
- Jupyter Notebook
- Estadística y pruebas de hipótesis

## Análisis realizado
- Limpieza y preparación de los registros de llamadas.
- Análisis de llamadas entrantes, salientes y perdidas.
- Evaluación de tiempos de espera y actividad de operadores.
- Identificación de operadores que podrían necesitar seguimiento.
- Comparación estadística de grupos mediante pruebas t de Welch y corrección de Bonferroni.

## Principales hallazgos
- Se analizaron **806,709 llamadas**.
- El **52.73% de las llamadas entrantes** se registró como perdido.
- El **99.11% de las llamadas entrantes perdidas** no tenía un operador asignado, por lo que no se pueden atribuir directamente esas pérdidas al desempeño individual.
- Se identificaron **39 operadores** con indicadores elevados de llamadas perdidas y tiempos de espera que podrían requerir revisión.

## Recomendaciones
Priorizar la investigación del proceso de asignación de llamadas y utilizar indicadores de desempeño para dar seguimiento a los operadores, considerando las características de su actividad.

## Archivos del proyecto
El repositorio incluye el análisis completo en Jupyter Notebook y una presentación ejecutiva de resultados.

## Autor
Jorge de León — Analista de Datos Junior

[LinkedIn](https://www.linkedin.com/in/jorgedlberreondo/)
