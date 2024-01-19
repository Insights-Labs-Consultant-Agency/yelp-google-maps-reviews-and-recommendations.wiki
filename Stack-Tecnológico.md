## Contenido
1. <a href="#fundamentación">Fundamentación</a>
1. <a href="#stack-tecnológico-elegido">Stack Tecnológico</a>
1. <a href="#flujo-de-trabajo">Flujo de Trabajo</a>

## Fundamentación

Para el desarrollo del proyecto, se eligió un stack tecnológico basado en servicios de AWS, que permite construir una arquitectura de datos moderna, de bajo costo y centrada en data lakes usando servicios sin servidor administrados por AWS que ofrecen una solución, escalable, flexible y segura para el procesamiento de datos. Algunas de las ventajas de la arquitectura sin servidor son:

- **Escalabilidad**: Los servicios sin servidor de AWS se adaptan automáticamente a la demanda y al volumen de los datos, sin necesidad de provisionar ni administrar servidores ni infraestructura.
- **Ahorro de costos**: Solo se paga por los recursos que se consumen, optimizando el costo y el rendimiento de las soluciones de data.
- **Agilidad**: Permiten desarrollar e implementar soluciones de data de forma rápida y sencilla, sin tener que preocuparse por el mantenimiento ni la operación de los sistemas.
- **Seguridad**: AWS cuentan con mecanismos de seguridad integrados, como el cifrado, la autenticación, la autorización y el monitoreo, que garantizan la seguridad y protección de los datos.

## Stack Tecnológico Elegido

El stack tecnológico elegido se compone de los siguientes servicios:

- **AWS DataSync**: Es un servicio que permite transferir datos de forma rápida, segura y sencilla entre sistemas de almacenamiento locales o en la nube. Se utiliza para mover los datos externos o de fuentes de terceros desde el origen hasta el destino. DataSync incluye cifrado de datos en tránsito y validación de integridad de datos, para garantizar que los datos lleguen de forma segura e intacta al destino.
- **AWS Lambda**: Es un servicio que permite ejecutar código sin tener que aprovisionar ni administrar servidores. Se utiliza para realizar el procesamiento inicial de los datos externos, de fuentes de terceros y/o de web scraping, y para invocar otros servicios como Glue.
- **Amazon S3**: Es un servicio de almacenamiento de objetos que ofrece durabilidad, disponibilidad y escalabilidad. Se utiliza para almacenar los datos en formato JSON, Parquet o GZIP, tanto en la capa de ingesta como en la de procesamiento.
- **AWS Glue**: Es un servicio que permite realizar tareas de extracción, transformación y carga (ETL) de datos, utilizando componentes como Glue Crawler, Glue Job y Glue Workflow. Se utiliza para transformar los datos en formato Parquet comprimido, aplicando limpieza, normalización, enriquecimiento y agregación.
- **AWS Athena**: Es un servicio que permite realizar consultas SQL sobre los datos almacenados en S3, sin necesidad de cargarlos en una base de datos. Se utiliza para consumir los datos transformados y obtener insights rápidos y sencillos.
- **Amazon QuickSight**: Es un servicio que permite crear y compartir visualizaciones interactivas de los datos, utilizando gráficos, tablas, mapas, etc. Se utiliza para consumir los datos transformados y crear dashboards que muestren los indicadores clave de rendimiento (KPI) y las tendencias del mercado.
- **Amazon Personalize**: Es un servicio que permite crear y desplegar sistemas de recomendación personalizados, basados en el mismo algoritmo que usa Amazon.com. Se utiliza para crear el sistema de recomendación de restaurantes para los usuarios de Yelp y Google Maps, utilizando los datos de sus valoraciones, comentarios, ubicaciones y preferencias.
- **Amazon Comprehend**: Es un servicio que permite analizar textos utilizando técnicas de procesamiento de lenguaje natural (NLP), como el análisis de sentimientos, la extracción de entidades, el reconocimiento de temas, etc. Se utiliza para realizar el análisis de sentimientos de los reviews de los usuarios sobre los negocios relacionados con el rubro de comida saludable, utilizando los datos de Yelp y Google Maps.
- **Streamlit**: Es una herramienta que permite crear y compartir aplicaciones web para data science, utilizando código Python. Se utiliza para crear la interfaz de usuario del Data Product, que permite visualizar los resultados del análisis de datos, el sistema de recomendación de restaurantes y el análisis de sentimientos.
- **AWS App Runner**: Es un servicio que permite desplegar y ejecutar aplicaciones web de forma rápida y sencilla, sin tener que gestionar la infraestructura ni contenedores. Se utiliza para conectar los datos almacenados en S3 con aplicaciones externas, como Streamlit, que permiten crear interfaces de usuario para el sistema de recomendación de restaurantes.
- **AWS IAM**: Es un servicio que permite gestionar el acceso y los permisos de los usuarios y los roles de AWS, utilizando políticas de seguridad y gobernabilidad. Se utiliza para controlar quién puede acceder a los recursos y servicios del stack tecnológico, y qué acciones puede realizar sobre ellos.
- **AWS Lake Formation**: Es un servicio que permite crear, proteger y gestionar un data lake, utilizando políticas de seguridad y gobernabilidad. Se utiliza para controlar los permisos de acceso a los datos almacenados en S3, y para auditar las actividades de los usuarios.
- **Amazon CloudWatch**: Es un servicio que permite monitorear y observar los recursos y las aplicaciones de AWS, utilizando métricas, alarmas, logs, eventos, etc. Se utiliza para supervisar el rendimiento, la disponibilidad y la salud de los servicios del stack tecnológico.
- **AWS CloudTrail**: Es un servicio que permite registrar y analizar las acciones realizadas por los usuarios y los roles de AWS, utilizando eventos y rastros. Se utiliza para auditar y rastrear las operaciones realizadas en los servicios del stack tecnológico.

## Flujo de Trabajo

El flujo de trabajo del proyecto se basa en la arquitectura lógica de las plataformas de análisis de datos modernas, donde cada capa está compuesta por varios componentes que promueven la separación de preocupaciones, el desacoplamiento de tareas y la flexibilidad. Las capas son: capa de ingesta, capa de almacenamiento, capa de catalogación y búsqueda, capa de procesamiento, capa de consumo y capa de seguridad y gobernabilidad. En el diagrama siguiente se muestra esta arquitectura.

![Diagrama de Arquitectura](https://github.com/Insights-Labs-Consultant-Agency/yelp-google-maps-reviews-and-recommendations/blob/b937c39fd4be696b2ae2e7b2842771a84746800a/assets/images/reference-architecture.png)

El flujo de trabajo empleado se puede describir de la siguiente manera:

- **Ingesta**: En esta etapa, los datos externos de Yelp y Google Maps se ingieren desde la fuente mediante AWS DataSync, que los carga en el bucket de Amazon S3 destinado a los datos sin procesar. Los datos de terceros obtenidos de otras fuentes se ingieren mediante una función Lambda, que los transforma y los carga en el mismo bucket de Amazon S3.
- **Almacenamiento**:En esta etapa, se almacenan los datos en un data lake, utilizando Amazon S3 como capa de almacenamiento. Los datos se organizan en diferentes buckets, según su formato y su etapa en el pipeline. Los datos almacenados en Amazon S3 se registran en el AWS Glue Data Catalog, que los cataloga y los hace disponibles para su análisis. Los datos procesados se organizan en un formato de partición optimizado para el análisis, como Parquet, que reduce el tamaño y mejora el rendimiento de las consultas. Los datos se protegen y se gestionan con AWS Lake Formation, que aplica políticas de seguridad y gobernabilidad.
- **Procesamiento**: En esta etapa, se realizan las transformaciones ETL de los datos, utilizando AWS Glue como servicio de orquestación y ejecución. Se utilizan Glue Crawlers para descubrir el esquema y la estructura de los datos, y Glue Jobs para aplicar las transformaciones, como limpieza, normalización, enriquecimiento y agregación. Se utiliza Glue Workflow para definir y coordinar las dependencias entre los Glue Crawlers y los Glue Jobs. Los datos transformados se almacenan en formato Parquet comprimido en el bucket cleaned-data de Amazon S3. Para el almacenamiento de los metadatos de los datos, se utiliza AWS Glue Data Catalog, que es un servicio gestionado que actúa como un repositorio centralizado y unificado para todos los esquemas de datos.
- **Consumo**: En esta etapa, se consumen los datos transformados, utilizando diferentes servicios de AWS según el tipo de análisis que se quiera realizar. Se utiliza AWS Athena para realizar consultas SQL interactivas sobre los datos sin necesidad de moverlos ni cargarlos en un almacén de datos. También se consumen mediante AWS App Runner, que permite desplegar aplicaciones web en tiempo real, como Streamlit, que se conectan con los datos para ofrecer funcionalidades como el sistema de recomendación de restaurantes por medio de Amazon Personalize.
- **Visualización**: Para la visualización de los datos, se utiliza Amazon QuickSight, que es un servicio gestionado que permite crear y compartir dashboards interactivos y con capacidades de machine learning, que se conectan directamente con los datos almacenados en Amazon S3 mediante AWS Athena.
- **Seguridad y Gobernabilidad**: Los componentes de todas las capas de nuestra arquitectura protegen los datos, las identidades y los recursos de procesamiento mediante el uso nativo de las capacidades proporcionadas por AWS IAM, AWS Lake Formation, Amazon CloudWatch y AWS CloudTrail.






