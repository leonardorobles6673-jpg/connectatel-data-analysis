# Análisis de clientes de ConnectaTel

## Descripción del proyecto

Este proyecto analiza el comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones con operaciones en México y Colombia.

El objetivo principal es entender cómo los usuarios utilizan los servicios de llamadas y mensajes, identificar distintos niveles de consumo, detectar comportamientos atípicos y generar segmentos de clientes que puedan apoyar la toma de decisiones comerciales.

El análisis utiliza información registrada hasta el año **2024**.

## Objetivos

* Explorar y validar la calidad de los datos.
* Detectar valores faltantes, inválidos y sentinels.
* Estandarizar variables y fechas.
* Construir métricas de uso por usuario.
* Analizar la distribución de llamadas y mensajes.
* Detectar valores atípicos mediante boxplots y el método IQR.
* Segmentar clientes por edad y nivel de uso.
* Generar recomendaciones comerciales a partir de los resultados.

## Datasets utilizados

El proyecto utiliza tres fuentes de datos:

### `plans.csv`

Contiene información sobre los planes disponibles, como:

* tipo de plan,
* precio,
* minutos incluidos,
* datos incluidos,
* costos adicionales.

### `users_latam.csv`

Contiene información de los clientes, incluyendo:

* identificador del usuario,
* nombre,
* edad,
* ciudad,
* fecha de registro,
* plan contratado,
* fecha de abandono.

### `usage.csv`

Contiene el registro de uso de los servicios:

* identificador del usuario,
* tipo de actividad,
* fecha,
* duración de llamadas,
* longitud de mensajes.

## Etapas del análisis

### 1. Carga y exploración de datos

Se cargaron los tres datasets con Pandas y se revisaron sus primeras filas, dimensiones, tipos de datos y estructura general mediante:

* `.head()`
* `.shape`
* `.info()`

### 2. Revisión de calidad de datos

Se analizaron valores faltantes mediante:

* `.isna().sum()`
* `.isna().mean()`

También se identificaron valores inválidos y sentinels mediante estadísticas descriptivas y revisión de variables categóricas.

Entre los principales problemas encontrados se identificaron:

* valores `-999` en `age`,
* valores `"?"` en `city`,
* valores faltantes en algunas variables,
* valores nulos en `duration` y `length` relacionados con el tipo de actividad.

### 3. Limpieza de datos

Se realizaron diferentes procesos de limpieza:

* reemplazo del sentinel `-999` en `age` utilizando la mediana,
* conversión de `"?"` en `city` a valores nulos,
* conversión de columnas de fecha a formato `datetime`,
* revisión de fechas fuera del periodo válido,
* análisis del patrón de valores faltantes en las variables de uso.

### 4. Construcción del perfil de uso por cliente

La tabla `usage` se agrupó por `user_id` para obtener:

* cantidad total de mensajes,
* cantidad total de llamadas,
* total de minutos de llamadas.

Posteriormente, esta información se combinó con el dataset de usuarios para crear un perfil consolidado por cliente.

### 5. Análisis estadístico y visualización

Se analizaron variables como:

* edad,
* cantidad de mensajes,
* cantidad de llamadas,
* minutos de llamada.

Se utilizaron histogramas para estudiar sus distribuciones y comparar el comportamiento entre los diferentes planes.

### 6. Detección de outliers

Se utilizaron boxplots para detectar valores extremos en las principales variables.

Los límites estadísticos fueron evaluados mediante el método **IQR (Interquartile Range)**.

Los valores extremos encontrados en las variables de uso se conservaron, ya que pueden representar clientes reales con niveles de consumo elevados y aportan información relevante para la segmentación.

### 7. Segmentación de clientes

Los clientes se clasificaron según su nivel de uso:

* **Bajo uso:** menos de 5 llamadas y menos de 5 mensajes.
* **Uso medio:** menos de 10 llamadas y menos de 10 mensajes.
* **Alto uso:** resto de los usuarios.

También se crearon segmentos por edad:

* **Joven:** menores de 30 años.
* **Adulto:** entre 30 y menos de 60 años.
* **Adulto Mayor:** 60 años o más.

Estas segmentaciones permiten estudiar diferencias en el comportamiento de los clientes y detectar oportunidades comerciales.

## Principales conclusiones

El análisis muestra que existen diferentes perfiles de consumo dentro de la base de clientes de ConnectaTel.

Los usuarios de alto uso representan un segmento especialmente interesante, ya que presentan mayor actividad en llamadas o mensajes y podrían beneficiarse de planes con mayores beneficios.

Los valores extremos de consumo no necesariamente representan errores. Algunos pueden corresponder a clientes reales con necesidades significativamente mayores que el promedio.

La combinación entre segmentos de edad y nivel de uso puede utilizarse para desarrollar ofertas más específicas y personalizadas.

## Recomendaciones comerciales

* Crear planes diferenciados según el nivel de consumo.
* Ofrecer alternativas económicas para clientes de bajo uso.
* Diseñar beneficios adicionales para clientes de alto consumo.
* Analizar especialmente a usuarios con grandes cantidades de minutos de llamada.
* Combinar edad y comportamiento de uso para desarrollar segmentos comerciales más específicos.
* Mejorar los procesos de captura de datos para reducir valores inválidos o incompletos.

## Tecnologías utilizadas

* Python
* Pandas
* Seaborn
* Matplotlib
* Jupyter Notebook
* Google Colab

## Cómo ejecutar el proyecto

La forma más sencilla de ejecutar el análisis es utilizando **Google Colab**.

1. Descarga o abre el archivo `.ipynb` del repositorio.
2. Abre el notebook en Google Colab.
3. Asegúrate de tener disponibles los datasets utilizados.
4. Ejecuta las celdas en orden desde el inicio.
5. Revisa las tablas, visualizaciones y resultados generados.

## Reproducción del análisis

Para reproducir correctamente el proyecto:

1. Cargar los archivos `plans.csv`, `users_latam.csv` y `usage.csv`.
2. Ejecutar las celdas de exploración inicial.
3. Ejecutar las transformaciones y procesos de limpieza.
4. Construir la tabla agregada por usuario.
5. Ejecutar el análisis estadístico y las visualizaciones.
6. Ejecutar la detección de outliers.
7. Crear los segmentos de clientes.
8. Revisar las conclusiones y recomendaciones finales.

---

Proyecto desarrollado como parte del programa de **Análisis de Datos de TripleTen**.

