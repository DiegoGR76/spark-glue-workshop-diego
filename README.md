# Spark / AWS Glue Workshop

Pipeline ETL distribuido Bronze → Silver → Gold sobre el dataset Online Retail II,
construido con AWS Glue Studio, Step Functions y Athena.

## Evidencia del taller

### Paso 0 — Alerta de presupuesto

![Budget creado en Billing](evidence/step_0_budget.png)

Se creó un presupuesto llamado spark-glue-workshop-budget para controlar los costos del taller antes de crear recursos en AWS.

### Paso 2 — Bucket S3 con las 5 carpetas

![Bucket del Data Lake](evidence/step_2_s3_bucket.png)

Se creó el bucket `spark-glue-workshop-datalake-drp-01` en la región `us-east-1`, con las carpetas necesarias para el Data Lake: `bronze/`, `silver/`, `gold/`, `athena-results/` y `temp/`.

### Paso 5 — Job Bronze → Silver completado

![Job Bronze a Silver con estado Succeeded](evidence/step_5_glue_silver_succeeded.png)

El job `spark-glue-workshop-bronze-to-silver` finalizó con estado `Succeeded`. Con esto se evidencia que los CSV de la capa Bronze fueron leídos, limpiados, tipados y escritos en formato Parquet en la capa Silver.

### Paso 6 — Job Silver → Gold completado

![Job Silver a Gold con estado Succeeded](evidence/step_6_glue_gold_succeeded.png)

El job `spark-glue-workshop-silver-to-gold` finalizó con estado `Succeeded`. Con esto se evidencia que los datos limpios de Silver fueron transformados en un modelo estrella dentro de la capa Gold.

### Paso 7 — Orquestación con Step Functions

![Pipeline orquestado con ambos estados completados](evidence/step_7_step_functions.png)

La máquina de estado `spark-glue-workshop-orchestrator` ejecutó correctamente el flujo completo, primero `BronzeToSilver` y luego `SilverToGold`, sin intervención manual entre un job y el otro.

### Paso 8 — Consultas analíticas en Athena

![Consulta de negocio ejecutada sobre el modelo Gold](evidence/step_8_athena_queries.png)

Se crearon las tablas externas en Athena sobre la capa Gold y se ejecutaron consultas analíticas para responder preguntas de negocio usando SQL directamente sobre los archivos Parquet almacenados en S3.
