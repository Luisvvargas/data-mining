# Operación Cazadores de Bots — Equipo 2

Competencia final de Minería de Datos (CETYS Universidad) en Kaggle. Trabajo colaborativo de Emiliano, Andrea, Ximena, Cristobal y Luis.

Cada carpeta contiene el notebook final de la etapa, los archivos oficiales del profesor, el submission enviado a Kaggle y capturas de evidencia.

| Etapa | Notebook | Archivos oficiales | Submission |
|---|---|---|---|
| [Etapa 1: Limpieza y Auditoría](Etapa_1_Limpieza_y_Auditoria/) | `cazador_de_bots.ipynb` | `raw_perfiles_usuarios.csv`, `raw_actividad_logs.json`, `validador_p1.py`, `sample_submission_p1.csv` | `submission_p1.csv` |
| [Etapa 2: Feature Engineering y Caja Negra](Etapa_2_Feature_Engineering/) | `feature_engineering_caja_negra.ipynb` | `train_p2.csv`, `test_p2.csv`, `caja_negra_p2.py`, `sample_submission_p2.csv` | `submission_p2.csv` |
| [Etapa 3: Análisis de Grafos](Etapa_3_Analisis_de_Grafos/) | `analisis_grafos.ipynb` | `perfiles_p3.csv`, `interacciones_p3.csv`, `simulador_negocio_p3.py`, `sample_submission_p3.csv` | `submission_p3.csv` |

Los resultados de Kaggle y los hallazgos de cada etapa están en el [README principal](../README.md#operación-cazadores-de-bots).

## Cómo ejecutar

Abrir cada notebook desde su propia carpeta (las rutas son relativas) y ejecutar todas las celdas.

- Etapa 1: genera `maestro_usuarios_limpio.csv`, `red_interacciones_limpia.csv` y `submission_p1.csv`. La última celda corre el validador oficial y termina con `SystemExit: 0` cuando da LUZ VERDE; es el comportamiento normal del script.
- Etapa 2: genera `submission_p2.csv` con la caja negra oficial. Con scikit-learn 1.7.2 el CV local da 0.6980 y cambian 15 de 300 predicciones respecto al archivo original (generado en Colab con CV 0.6905). Se conserva el submission original porque es el que calificó Kaggle.
- Etapa 3: genera `submission_p3.csv` (idéntico al enviado).

Los archivos oficiales del profesor no fueron modificados.
