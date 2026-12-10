# Portafolio de Minería de Datos

Portafolio técnico del curso de Minería de Datos de Ingeniería de Software en CETYS Universidad. Reúne las prácticas del semestre sobre el proceso KDD: limpieza y preprocesamiento de datos, geometría de datos, modelo multidimensional y OLAP, reglas de asociación, clustering y análisis de grafos, además de la competencia final en Kaggle.

**Alumno:** Luis Armando Vargas Peña

## Índice

- [Estructura del repositorio](#estructura-del-repositorio)
- [Unidad I: Limpieza y preprocesamiento](#unidad-i-limpieza-y-preprocesamiento)
- [Unidad II: Geometría de datos](#unidad-ii-geometría-de-datos)
- [Unidad III: Almacenes de datos, asociación, clustering y grafos](#unidad-iii-almacenes-de-datos-asociación-clustering-y-grafos)
- [Operación Cazadores de Bots](#operación-cazadores-de-bots)
- [Stack tecnológico](#stack-tecnológico)
- [Instalación y ejecución](#instalación-y-ejecución)

## Estructura del repositorio

```
data-mining/
├── README.md
├── requirements.txt
├── Unit-I/                        Limpieza y preprocesamiento
├── Unit-II/                       Geometría de datos
├── Unit - III/                    Data Warehouse, OLAP, reglas de asociación, clustering y grafos
└── Operacion_Cazadores_de_Bots/   Competencia final en Kaggle
    ├── Etapa_1_Limpieza_y_Auditoria/
    ├── Etapa_2_Feature_Engineering/
    └── Etapa_3_Analisis_de_Grafos/
```

## Unidad I: Limpieza y preprocesamiento

| Actividad | Tema |
|---|---|
| [Prueba de entorno](Unit-I/test_entorno.ipynb) | Configuración del entorno de trabajo |
| [Auditoría de un naufragio](Unit-I/auditoria_titanic.ipynb) | Estadística descriptiva con el dataset del Titanic |
| [Interrogatorio a los datos](Unit-I/Interrogatorio%20a%20los%20datos.ipynb) | Sumarización, agrupación, dispersión y muestreo |
| [Otras técnicas de sumarización](Unit-I/otras%20tecnicas%20de%20sumarizacion.ipynb) | Asimetría, curtosis y tablas cruzadas |
| [Quirófano de datos](Unit-I/Quirofano%20de%20Datos.ipynb) | Valores nulos y limpieza |
| [Web Text to Numeric Tensor](Unit-I/Web%20Text%20to%20Numeric%20Tensor.ipynb) | Conversión de texto web a valores numéricos (Play Store) |
| [El Parser Avanzado](Unit-I/El%20Parser%20Avanzado.ipynb) | Parsing de texto a números y fechas (Play Store limpio) |

## Unidad II: Geometría de datos

| Actividad | Tema |
|---|---|
| [Geometría de Datos en Producción](Unit-II/05-DataGeometry_2.ipynb) | Escalamiento Min-Max y Z-Score, discretización |
| [Geometría de Datos en Producción II](Unit-II/06-DataGeometry-2.ipynb) | Transformaciones no lineales y reducción de dimensionalidad |

## Unidad III: Almacenes de datos, asociación, clustering y grafos

**Modelo multidimensional y Data Warehouse**

| Actividad | Tema |
|---|---|
| [Modelo Multidimensional](Unit%20-%20III/Multidimensional%20Model.ipynb) | Espacio vectorial con NumPy y Pandas |
| [Extendiendo el Modelo Multidimensional](Unit%20-%20III/Extendiendo%20el%20Modelo%20Multidimensional.pdf) | Tensores en distintos dominios |
| [Data Warehouses](Unit%20-%20III/Data%20Warehouses.ipynb) | Esquema de estrella (banca) |
| [ETL y Arquitectura OLAP en el Fútbol](Unit%20-%20III/ETL%20y%20Arquitectura%20OLAP%20en%20el%20Futbol.ipynb) | ETL, tablas de hechos y dimensiones, Roll-up |
| [Arquitectura OLAP en Spotify](Unit%20-%20III/Arquitectura%20OLAP%20en%20Spotify.ipynb) | Esquema de estrella y operaciones Roll-up, Drill-down, Slice y Dice |
| [Preparando la Matriz Tensorial de la Liga](Unit%20-%20III/Matriz%20Tensorial%20de%20la%20Liga.ipynb) | Label Encoding y One-Hot Encoding |
| [Scouting Geométrico](Unit%20-%20III/scouting%20geometrico.ipynb) | Distancias Euclidiana y Manhattan entre jugadores |

**Reglas de asociación**

| Actividad | Tema |
|---|---|
| [Descubriendo Colaboraciones Exitosas en Spotify](Unit%20-%20III/Colaboraciones%20Exitosas%20en%20Spotify.ipynb) | Apriori sobre colaboraciones de artistas |
| [El Motor de Recomendación de GameStore](Unit%20-%20III/Motor%20de%20Recomendacion%20GameStore.ipynb) | Dirección de reglas, leverage, conviction y correlación Phi |
| [Minería Sujeta a Restricciones (Amazon Hub)](Unit%20-%20III/03%20Constraints%20Workclass.ipynb) | Restricciones de peso y seguridad sobre reglas |

**Clustering**

| Actividad | Tema |
|---|---|
| [Exposición: métodos de clusterización (DBSCAN)](Unit%20-%20III/exposiciones%20-%20metodos%20de%20clusterizacion/) | DBSCAN sobre comportamiento de jugadores |
| [Caso práctico en parejas: Logística en Baja California](Unit%20-%20III/Caso%20Practico%20en%20Parejas%20-%20Logistica%20en%20Baja%20California/) | K-Means y DBSCAN geoespacial |

**Grafos**

| Actividad | Tema |
|---|---|
| [El Motor de Recomendación (E-commerce)](Unit%20-%20III/El%20Motor%20de%20Recomendacion%20%28E-commerce%29/) | Extracción de grafos a partir de datos tabulares |
| [Desmantelando la red multiplex](Unit%20-%20III/desmantelando%20la%20red%20multiplex/) | Grafo multiplex de una granja de trolls |

**Exposiciones**

- [El Arsenal del Científico de Datos](Unit%20-%20III/Exposiciones%20-%20El%20Arsenal%20del%20Cient%C3%ADfico%20de%20Datos_LuisVargas.pdf)

## Operación Cazadores de Bots

Competencia final en Kaggle, realizada en equipo (Equipo 2: Emiliano, Andrea, Ximena, Cristobal y Luis). El objetivo fue detectar cuentas bot en una red social a lo largo de tres etapas. Detalle de archivos en [Operacion_Cazadores_de_Bots](Operacion_Cazadores_de_Bots/).

### Macro F1-Score en Kaggle

| Etapa | Kaggle público | Kaggle privado | Validación local | Evidencia |
|---|---|---|---|---|
| [1. Limpieza y Auditoría](Operacion_Cazadores_de_Bots/Etapa_1_Limpieza_y_Auditoria/) | Sin envío antes del cierre\* | Sin envío antes del cierre\* | Validador oficial: LUZ VERDE | [captura](Operacion_Cazadores_de_Bots/Etapa_1_Limpieza_y_Auditoria/evidencias/kaggle_score_etapa1.jpeg) |
| [2. Feature Engineering y Caja Negra](Operacion_Cazadores_de_Bots/Etapa_2_Feature_Engineering/) | Pendiente de confirmar | 0.69018 (5.º lugar) | CV 5-fold Macro F1: 0.6905 | [captura](Operacion_Cazadores_de_Bots/Etapa_2_Feature_Engineering/evidencias/kaggle_leaderboard_privado_etapa2.png) |
| [3. Análisis de Grafos](Operacion_Cazadores_de_Bots/Etapa_3_Analisis_de_Grafos/) | 1.00000 | Pendiente de confirmar | — | [captura](Operacion_Cazadores_de_Bots/Etapa_3_Analisis_de_Grafos/evidencias/kaggle_leaderboard_publico_etapa3.png) |

\* La Etapa 1 no tiene resultado oficial: el único envío se hizo después de la fecha límite (late submission) y obtuvo 0.99712 público y 1.00000 privado, fuera de la clasificación oficial. La validación local es la métrica calculada en el notebook, no la de Kaggle.

### Hallazgos clave

**Etapa 1: Limpieza y Auditoría.** Se integraron los perfiles (CSV) con los logs de actividad (JSON). El maestro limpio quedó con 281 usuarios y la red con 605 aristas de tipo `Retweet` y `Misma_Tarjeta`. De los 1250 registros auditados, 999 fueron válidos (0), 120 duplicados (1) y 131 corruptos o huérfanos (2), por ejemplo edades fuera de rango, fechas futuras o usuarios sin registro en los logs.

**Etapa 2: Feature Engineering y Caja Negra.** Se aplicó mapeo ordinal a `nivel_verificacion`, One-Hot a país, dispositivo y dominio de correo, codificación cíclica (seno y coseno) a la hora pico, antigüedad en días a partir de la fecha de creación y `log1p` a las variables de conteo. La matriz final tuvo 26 features; el modelo de caja negra predijo 120 bots y 180 humanos en test.

**Etapa 3: Análisis de Grafos.** Se construyó un grafo multiplex de 240 nodos y 2884 aristas con capas sociales (retweets y menciones) y de infraestructura (IP y tarjeta compartidas). Con PageRank, clustering, betweenness e in-degree se clasificaron 160 usuarios orgánicos, 56 bots periféricos, 14 cuentas puente y 10 cabecillas. Los cabecillas compartían tarjetas y una IP masiva con los bots y tenían el PageRank de retweets más alto; las cuentas puente compartían el proxy `45.88.120.77` y tenían la mayor betweenness.

## Stack tecnológico

- Python 3.10
- Pandas y NumPy
- Matplotlib
- scikit-learn
- mlxtend (Apriori y reglas de asociación)
- NetworkX y SciPy (grafos)
- Jupyter Notebook
- Kaggle (competencia final)

## Instalación y ejecución

```bash
git clone https://github.com/Luisvvargas/data-mining.git
cd data-mining
conda create -n mineria_datos python=3.10
conda activate mineria_datos
pip install -r requirements.txt
jupyter notebook
```

Abrir cada notebook desde su propia carpeta, ya que los datasets se leen con rutas relativas. Algunos notebooks descargan los datasets directamente del [repositorio del curso](https://github.com/mricardo89/data-mining), por lo que necesitan conexión a internet.
