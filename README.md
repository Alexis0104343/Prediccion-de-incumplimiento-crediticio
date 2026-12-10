# Predicción de Incumplimiento Crediticio

## Contexto de negocio:

El objetivo es calcular la probabilidad de que un 
solicitante caiga en morosidad grave en los proximos 2 años en un portafolio desbalanceado con
un 6.7% de impago.

| Utilizacion de credito                                                                          |
| :---------------------------------------------------------------------------------------------: |
| ![Grafica2](reports/utilizacion_credito.png)                                                    |
| El analisis estadistico muestra que la utilizacion de credito entre las personas que cayeron en |
| incumplimiento es mayor en mediana que los que no lo hicieron.                                  |

| ECDF Edad                                                                                    |
| :------------------------------------------------------------------------------------------: |
| ![Grafica](reports/ECDF_age.png)                                                             |
| Ademas ,si una persona ha caido en incumplimiento es mas probable que sea una persona joven. |

## Conjunto de datos:

El conjunto de datos cuenta con 150,000 registros ,con un desbalance de claces de
**93.4%** contra un **6.7%** ,de los cuales se hizo una division estratificada
del **80%** para entrenamiento(N=120,000)/ **20%** de prueba(N=30,000)

## Metricas de evaluacion:

En este caso seria deficiente el uso de Accuracy debido al 
desbalanceo de losdatos entre los que han caido en impago y los que no lo han echo,
Recall a suvez tampoco en nuestra metrica objetivo ,pues apesar de que el modelo 
pueda clasificar bien a los posibles morosos queremos reducir la tasa de falsos positivos 
pues cada falso positivo es un solicitante al que no se le concedio un credito,reduciendo 
las ganancias del banco, es asi que la metrica objetivo es roc-auc.

| XGBoost |LogisticRegression |
| :---: | :---: |
| ![Matriz de Confusion XGBoost](reports/matriz_confusion_xgb.png) | ![Matriz de ConfucionLinearRegression](reports/matriz_confusion_linreg.png) |

## Evaluacion de Modelos

|            |   LogisticRegression |   XGBoost |
|:-----------|-------------------:|----------:|
| roc_auc_cv |           0.8102   |  0.8544   |
| roc_auc    |           0.733863 |  0.777274 |
| Precision  |           0.254311 |  0.21529  |
| Recall     |           0.59734  |  0.759371 |
| f1         |           0.356743 |  0.33547  |

## Feature Importance

![Importancia de variables XGB](reports/feature_importance_xgb.png)

# Insights

* Estrategia de aprobación en tres niveles: Dado que XGBoost logra capturar al 75.9 % de los incumplimientos reales, utilizar su probabilidad predicha para segmentar solicitudes en lugar de aplicar un rechazo binario: aprobar automáticamente al decil de menor riesgo, rechazar al decil superior y ofrecer líneas de crédito más bajas o tasas ajustadas al riesgo al segmento intermedio.
* Alertas tempranas por utilización de crédito: Dado que la mediana de utilización de crédito (RevolvingUtilizationOfUnsecuredLines) es significativamente mayor en clientes morosos y figura entre las variables principales del modelo, configurar notificaciones preventivas o congelamiento temporal de incrementos de línea cuando un cliente supere el 60 % de utilización de su tarjeta.
* Políticas de originación para clientes jóvenes: Dado que la curva ECDF mostró mayor incidencia de impago en edades tempranas, exigir comprobantes de ingresos verificados o productos de crédito garantizado para solicitantes menores de 30 años sin historial previo.