# Análisis de clientes de ConnectaTel

Proyecto final del Sprint 6 del programa de Análisis de Datos de TripleTen.

## Objetivo

Analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia, para identificar patrones de uso, detectar comportamientos atípicos y segmentar a los clientes, con el fin de proponer mejoras a la oferta de planes.

## Datasets

| Archivo | Descripción | Tamaño |
|---|---|---|
| `plans.csv` | Planes actuales: precio, mensajes, minutos y GB incluidos, costo por excedente | 2 filas |
| `users_latam.csv` | Clientes: edad, ciudad, fecha de registro y plan contratado | 4,000 filas |
| `usage.csv` | Registro de llamadas (duración) y mensajes (longitud), enero a junio de 2024 | 40,000 filas |

> Los datasets son propiedad de TripleTen y no se incluyen en este repositorio.

## Etapas del análisis

1. **Carga y exploración inicial** de los tres datasets.
2. **Diagnóstico de calidad de datos:** valores nulos, valores sentinela (-999, "?") y fechas fuera de rango.
3. **Limpieza:** reemplazo de sentinelas, corrección de fechas futuras y análisis del patrón de nulos.
4. **Construcción del perfil por cliente:** agregación de mensajes, llamadas y minutos por usuario y unión con los datos de clientes.
5. **Visualización y outliers:** histogramas por plan, boxplots y cálculo de límites con el método IQR.
6. **Segmentación:** clientes por nivel de uso (bajo, medio, alto) y por grupo de edad.
7. **Análisis ejecutivo:** hallazgos y recomendaciones para el negocio.

## Principales hallazgos

- El 73.6% de los clientes tiene un uso medio y solo el 7.0% un uso alto.
- El consumo real está muy por debajo de lo que incluyen los planes: el cliente más activo usa en seis meses menos de lo que el plan Básico incluye en un mes.
- Los clientes Premium pagan más del doble que los del plan Básico, pero su consumo es prácticamente igual.

## Herramientas

Python 3 · pandas · matplotlib · seaborn · Jupyter Notebook

## Cómo ejecutar el notebook

1. Clona o descarga este repositorio.
2. Instala las dependencias:
   `pip install pandas matplotlib seaborn jupyter`
3. Abre `S7 Version-Estudiante-Project-ConnectaTel-Version-Resuelta.ipynb` en Jupyter Notebook, JupyterLab o Google Colab.

## Guía de reproducción

- El notebook se desarrolló en la plataforma de TripleTen, donde los archivos se leen desde la ruta `/datasets/`.
- Como los datasets no se incluyen en el repositorio, el notebook puede consultarse con todos sus resultados ya ejecutados directamente en GitHub.
- Para ejecutarlo en otro entorno se necesitan los archivos `plans.csv`, `users_latam.csv` y `usage.csv`; colócalos en una carpeta local y actualiza las rutas de `pd.read_csv()` en la sección de carga de datos.
- Ejecuta todas las celdas en orden (**Kernel → Restart & Run All**) para obtener los mismos resultados.

## Autor

Rogelio Rodríguez Domínguez — Análisis de Datos, TripleTen
