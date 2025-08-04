# Telecom X - Análisis de Evasión de Clientes (Churn Analysis)

## Descripción del Proyecto

Este proyecto tiene como objetivo analizar los factores que influyen en la evasión de clientes (churn) en Telecom X, utilizando técnicas de análisis exploratorio de datos (EDA) y modelos predictivos de machine learning. El análisis se realizó en Python con bibliotecas como Pandas, NumPy, Matplotlib, Seaborn y scikit-learn.

## Contexto

Has sido promovido después de tu excelente desempeño en el análisis exploratorio de la cancelación de clientes en Telecom X. Tu nueva misión es desarrollar modelos predictivos capaces de prever qué clientes tienen mayor probabilidad de cancelar sus servicios.

## Objetivos

- Preparar los datos para el modelado (tratamiento, codificación, normalización)
- Realizar análisis de correlación y selección de variables
- Entrenar modelos de clasificación
- Evaluar el rendimiento de los modelos con métricas
- Interpretar los resultados, incluyendo la importancia de las variables
- Crear conclusiones estratégicas señalando los principales factores de churn

## Estructura del Proyecto

1. **Preprocesamiento de Datos**
   - Expansión de columnas anidadas
   - Manejo de valores ausentes y duplicados
   - Estandarización y transformación de datos
   - Balanceo de clases con SMOTE

2. **Análisis Exploratorio**
   - Distribución de variables
   - Correlación con la variable objetivo (Churn)
   - Análisis por tipo de contrato, servicio de internet y tiempo de permanencia

3. **Modelado Predictivo**
   - Regresión Logística
   - Random Forest
   - Decision Tree
   - XGBoost
   - Optimización de hiperparámetros

4. **Evaluación de Modelos**
   - Métricas de rendimiento (Accuracy, F1-Score, ROC AUC)
   - Matrices de confusión
   - Curvas ROC y Precision-Recall
   - Validación cruzada

5. **Interpretación y Recomendaciones**
   - Importancia de variables
   - Factores clave que influyen en el churn
   - Recomendaciones estratégicas para reducir la evasión

## Resultados Clave

### Factores Clave de Churn
1. **Tiempo de permanencia**: Clientes nuevos tienen 3.5x más probabilidad de churn
2. **Tipo de contrato**: Contratos mensuales tienen 4x más churn que anuales/bianuales
3. **Servicio de internet**: Fibra óptica tiene 2x más churn que DSL
4. **Método de pago**: Cheque electrónico tiene 1.8x más churn

### Rendimiento de Modelos
| Modelo                | Accuracy | F1-Score | ROC AUC |
|-----------------------|----------|----------|---------|
| Regresión Logística   | 0.7445   | 0.6203   | 0.8383  |
| Random Forest         | 0.7395   | 0.6041   | 0.8280  |
| Decision Tree         | 0.7346   | 0.5516   | 0.7237  |
| XGBoost               | 0.7424   | 0.5935   | 0.8174  |

## Recomendaciones Estratégicas

1. **Clientes nuevos**:
   - Programa de onboarding mejorado
   - Ofertas especiales para renovación temprana

2. **Tipos de contrato**:
   - Incentivos para contratos anuales (10-15% descuento)
   - Campañas de renovación proactiva

3. **Fibra óptica**:
   - Investigar causas de insatisfacción
   - Paquetes con soporte técnico prioritario

4. **Métodos de pago**:
   - Incentivar pagos automáticos (5% descuento)
   - Mejorar experiencia de cheque electrónico

## Implementación Práctica

- **Fase 1 (1-3 meses)**: Sistema de alertas y onboarding mejorado
- **Fase 2 (3-6 meses)**: Programas de incentivos
- **Fase 3 (6+ meses)**: Optimización continua

## Métricas de Seguimiento

- Reducción tasa churn mensual: -20% en 6 meses
- Aumento contratos anuales: +15%
- Mejora NPS fibra óptica: +10 puntos
- Incremento pagos automáticos: +25%

## Conclusión

El modelo predictivo puede identificar clientes en riesgo con 74% de precisión. Las estrategias propuestas podrían reducir el churn en un 20-30% anual, enfocándose en mejorar la experiencia de clientes nuevos, promover contratos a largo plazo, optimizar el servicio de fibra óptica e implementar un sistema proactivo de retención.

## Archivos del Proyecto

- `TelecomX_Data.json`: Datos originales
- `EDA_Churn_Analysis.ipynb`: Notebook con análisis exploratorio
- `Modeling_Churn_Prediction.ipynb`: Notebook con modelado predictivo
- `best_model.pkl`: Modelo entrenado para producción

## Requisitos

- Python 3.8+
- Bibliotecas: pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, imbalanced-learn