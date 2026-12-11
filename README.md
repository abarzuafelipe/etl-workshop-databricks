
Pipeline Lakehouse de detección de fraude en créditos bancarios

Pipeline de datos sobre Azure Databricks que ingesta dos fuentes (solicitudes de crédito y transacciones), las limpia y construye un perfil por cliente con métricas de fraude, siguiendo una arquitectura Medallion (Raw, Bronze, Silver, Gold) sobre Delta Lake y Azure Data Lake Storage Gen2.

Proyecto de especialización en ingeniería de datos. Construido con PySpark y Spark SQL en Databricks.

Datos de entrada
Archivo	Contenido
loan_applications.csv	Solicitudes de crédito: tipo y monto del préstamo, ingreso, puntaje crediticio, estado del préstamo, fraud_flag y fraud_type.
transactions.csv	Transacciones por cliente, con transaction_amount y fraud_flag.

Ambos archivos se relacionan por customer_id.

Origen de los datos: [COMPLETAR: enlace o fuente, e indicar si es un dataset público o sintético].

Arquitectura
loan_applications.csv, transactions.csv
        |   (contenedor raw, ADLS Gen2)
        v
   BRONZE   ->   SILVER   ->   GOLD
   (Delta)      (Delta)       (Delta)
 bronze.*       silver.*      gold.customer_profile
                              gold.ml_input_fraud_detection

Cada capa se guarda como tablas Delta en el catálogo y como archivos Delta en su contenedor del Data Lake (bronze, silver, gold).

Notebooks
Notebook	Qué hace
mount	Configura el acceso a Azure Data Lake y define las rutas. Los demás notebooks lo ejecutan con %run ./mount.
ETL_Bronze	Lee los CSV desde el contenedor raw (con encabezado e inferencia de esquema) y los guarda como tablas Delta bronze.loan_applications y bronze.transactions.
ETL_Silver	Lee desde Bronze, elimina registros con customer_id o monto nulos, convierte tipos (double, integer) y filtra montos menores o iguales a cero. Guarda silver.loan_applications y silver.transactions.
ETL_Gold	Une solicitudes y transacciones por customer_id, calcula las métricas por cliente y crea una tabla lista para modelos de fraude.
Databricks_Workshop_Integ...	Versión integrada con Bronze, Silver y Gold en un solo notebook. 
Capa Gold

gold.customer_profile (una fila por cliente):

Columna	Descripción
avg_loan_amount	Monto promedio de crédito solicitado.
avg_transaction_amount	Monto promedio de transacción.
num_frauds	Suma de loan_fraud_flag.
num_transactions	Cantidad de filas tras el join.
fraud_ratio	num_frauds / num_transactions.

gold.ml_input_fraud_detection: lo anterior más is_fraudulent (1 si fraud_ratio > 0), pensada como entrada para entrenar un modelo.

Despliegue (CI/CD con Azure DevOps)

El proyecto vive en un repositorio de Azure DevOps con un pipeline definido en YAML que despliega los notebooks a Databricks en dos ambientes: Dev y UAT.

Archivo	Función
cicd-main.yml	Pipeline principal. Se ejecuta en cada cambio a main y lanza dos etapas en secuencia: Deploy_to_Dev_Env y, solo si esa sale bien, Deploy_to_UAT_Env. Cada ambiente usa su propio grupo de variables y su propia service connection, por lo que no hay secretos en el código.
deploy.yml	Plantilla reutilizable de una etapa de despliegue. Se autentica con la service connection de Azure, ubica el workspace de Databricks en el resource group del ambiente, obtiene un token y despliega los notebooks de la carpeta notebooks/ en /live del workspace, reemplazando el contenido anterior.
shellScript/DBToken.ps1	Script de PowerShell que obtiene el token de acceso con el que el pipeline llama a Databricks.

Las ejecuciones del pipeline terminan con éxito. [OPCIONAL: agregar una captura de la corrida en docs/]

Alcance: este pipeline despliega notebooks. No ejecuta pruebas automáticas ni despliega Jobs. Ver "Limitaciones conocidas y mejoras".

Estructura del repositorio
.
├── notebooks/
│   ├── Databricks_Workshop_Integ...ipynb   [COMPLETAR: nombre exacto]
│   └── [COMPLETAR: otros notebooks que formen parte del proyecto]
├── shellScript/
│   └── DBToken.ps1
├── cicd-main.yml
├── deploy.yml
└── README.md


Cómo ejecutarlo
Subir los CSV al contenedor raw.
Ejecutar en orden ETL_Bronze, ETL_Silver y ETL_Gold, o ejecutar el notebook integrado, que corre las tres capas en secuencia.
Limitaciones conocidas y mejoras

Este proyecto es un ejercicio de aprendizaje. Lo que mejoraría antes de llevarlo a producción:

Corregir el join de Gold: al unir solicitudes con transacciones, cada solicitud se repite por cada transacción del cliente. Eso pondera los promedios y num_frauds. Lo correcto es agregar cada tabla por separado por customer_id antes de unirlas, y usar también el fraud_flag de transacciones.
Definir el esquema de forma explícita en Bronze, en lugar de inferSchema.
Guardar los registros descartados en Silver en una tabla de rechazos, y agregar validación de duplicados y de rangos.
Procesamiento incremental con MERGE en lugar de overwrite completo.
Evitar la doble escritura (tabla y archivos) y no fijar el nombre del storage account en el código: tomarlo de la configuración.
Pruebas de calidad de datos, monitoreo y alertas.
Ampliar el despliegue: agregar pruebas automáticas antes de desplegar, un tercer ambiente (Test o Prod) y el despliegue de los Jobs, por ejemplo con Databricks Asset Bundles. Hoy el pipeline solo importa notebooks con limpieza previa de la carpeta destino.
Autor

Felipe Abarzúa, Ingeniero Informático | LinkedIn | GitHub
