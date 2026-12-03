# telecom-analysis/análisis de clientes ConnectaTel

## Objetivo
Realizar un diagnóstico técnico de calidad de datos, limpieza, análisis exploratorio y segmentación de usuarios para ConnectaTel. El propósito es identificar patrones de consumo (llamadas, minutos y mensajes), evaluar el comportamiento entre los planes basico y premium, detectar valores atípicos (heavy users) y generar recomendaciones accionables para optimizar la oferta comercial de planes.

## Datasets utilizados
- **plans.csv	2	Planes actuales:** precio mensual, mensajes y minutos incluidos, GB incluidos y costo por extra. Hay dos planes: basico y premium.
- **users_latam.csv	4,000	Clientes:** id, nombre, edad, ciudad, fecha de registro, plan y fecha de baja (churn).
- **usage.csv	40,000	Detalle del uso real:** eventos de llamadas (call, con duration) y mensajes (text, con length), con fecha y usuario.

## Etapa del análisis
1. **Carga y exploración:** lectura de los tres datasets, revisión de head(), shape e info().
2. **Identificación de problemas de calidad de datos:**
   - **Valores nulos:** city (469, ≈11.7%), churn_date (3,534, ≈88%; esperable, ya que solo los clientes dados de baja tienen fecha), date en usage (50, ≈0.1%), y duration / length (nulos estructurales según el tipo de evento).
   - **Valores inválidos o sentinels:** age = -999 y city = "?" (96 registros).
   - **Fechas fuera de rango:** 40 registros con reg_date en 2026, cuando los datos llegan hasta 2024.
   - **Nulos en duration y length:** se verificó que son MAR (dependen de type): duration es nulo en ~99.9% de los mensajes y length en ~99.9% de las llamadas, por lo que se dejan como nulos.
3. **Limpieza básica:** -999 en age reemplazado por la mediana; "?" en city convertido a nulo; fechas posteriores a 2024 marcadas como NaT.
4. **Summary statistics por usuario:** agregación de usage por user_id (cant_mensajes, cant_llamadas, cant_minutos_llamada) y unión con users.
5. **Visualización y outliers:** histogramas por plan (con hue='plan') y boxplots para age, cant_mensajes, cant_llamadas y cant_minutos_llamada. Los límites se calcularon con el método IQR. Se detectaron outliers superiores en las tres métricas de uso y se decidió conservarlos, por representar probablemente usuarios de uso intensivo legítimo.
6. **Segmentación de clientes:**
   - **grupo_uso:** Bajo uso (llamadas < 5 y mensajes < 5), Uso medio (llamadas < 10 y mensajes < 10) y Alto uso (resto).
   - **grupo_edad:** Joven (< 30), Adulto (30–59) y Adulto Mayor (≥ 60).
7. **Insight ejecutivo:** conclusiones y recomendaciones para stakeholders (ver el último apartado del notebook).

## Como ejecutar el notebook
**A):** *Google Colab*
1. Descarga el archivo del notebook (.ipynb) y los archivos de datos (users.csv y usage.csv).
2. Ingresa a Google Colab. **LINK AQUI:** [https://colab.research.google.com/] 
3. Selecciona Archivo > Subir cuaderno y carga el archivo .ipynb.
4. En el panel izquierdo de Colab, abre la pestaña archivos (ícono de carpeta) y sube los datasets en la ruta esperada por el notebook (o monta tu Google Drive con drive.mount('/content/drive')).
5. Ejecuta todas las celdas desde el menú Entorno de ejecución > Ejecutar todas.

**B):** *Jupyter*
1. Asegúrate de tener instalado Python 3.8 o superior.
2. Instala las dependencias necesarias:
 `pip install pandas seaborn matplotlib jupyter`
3. Inicia Jupyter Notebook desde la carpeta del proyecto:
 `jupyter notebook`

*Abre el notebook, coloca los CSV en una carpeta accesible.*

## Guía breve de reproducción
1. Reúne los tres archivos de datos y verifica que las rutas del notebook apunten a ellos.
2. Ejecuta las celdas en orden, de arriba hacia abajo. Los pasos posteriores dependen de las transformaciones anteriores (por ejemplo, user_profile se construye a partir del users ya limpio y combinado).
3. Verifica que tras la limpieza age ya no contenga -999 y que reg_date no tenga años posteriores a 2024.
4. Revisa los gráficos de distribución, los boxplots y las columnas grupo_uso y grupo_edad generadas.

## Librerías
 - `pandas`
 - `seaborn`
 - `matplotlib`
