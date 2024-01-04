## Contenido
1. <a href="#yoogle-como-data-product-🚀">Yoogle como Data Product</a>
1. <a href="#funcionalidades">Funcionalidades</a>
1. <a href="#secciones">Secciones</a>
    - <a href="#sección-login">Sección Login</a>
    - <a href="#sección-dashboard">Sección Dashboard</a>
    - <a href="#sección-recomendaciones">Sección Recomendaciones</a>
    - <a href="#sección-asistente-virtual">Sección Asistente Virtual</a>
    - <a href="#sección-recetas">Sección Recetas</a>

## Yoogle como Data Product

Yoogle es un data product que permite obtener insights sobre el mercado estadounidense de restaurantes de comida saludable y afines, utilizando datos de las plataformas Yelp y Google Maps, puede generar recomendaciones de restaurantes, recetas y cuenta con un asistente virtual. Yoogle se presenta como una aplicación web interactiva, desarrollada con la herramienta Streamlit, que proporciona una interfaz gráfica amigable y ofrece varias secciones y funcionalidades para diferentes tipos de usuarios.

## Funcionalidades

Dentro de las funcionalidades que ofrece Yoogle tenemos:
- Login de usuario. 
- Dashboard interactivo.
- Sistema de recomendacion de restaurantes.
- Asistente virtual.
- Generador de recetas.

## Secciones

Las funcionalidades de Yoogle se agrupan en cinco secciones principales: login, dashboard, recomendaciones, asistente virtual y recetas. A continuación, se describen brevemente cada una de estas secciones.

### Sección Login

La sección de login es la primera pantalla que se muestra al acceder a la aplicación web. En esta sección, el usuario debe ingresar su nombre de usuario y contraseña, para poder acceder a las demás secciones del producto. Existen dos tipos de usuarios: administradores y clientes.

- Los administradores son los miembros del conglomerado de franquicias que han contratado nuestro servicio. Los administradores tienen acceso a todas las secciones y funcionalidades del producto, y pueden ver los datos agregados de todas las franquicias y localidades.
- Los clientes son los usuarios y consumidores de los servicios de las franquicias pertenecientes al conglomerado contratante, que buscan información y recomendaciones sobre restaurantes de comida saludable y afines. Los clientes tienen acceso a algunas secciones y funcionalidades del producto, y pueden ver los datos personalizados según sus preferencias y experiencias.

### Sección Dashboard

La sección de dashboard es una de las secciones a las que pueden acceder los administradores. En esta sección, los administradores pueden ver un tablero tipo dashboard con diferentes métricas e indicadores clave de rendimiento (KPIs) sobre el mercado de los restaurantes de comida saludable y afines. El dashboard incluye:

- Un análisis de sentimientos de las opiniones de los usuarios en Yelp y Google Maps, realizado con el servicio Amazon Comprehend, que muestra el porcentaje de opiniones positivas, neutras y negativas, y las palabras más frecuentes asociadas a cada sentimiento.
- Un análisis de la demanda, la competencia y el perfil de los clientes potenciales, que muestra el número de visitas, valoraciones, comentarios y reservas de los negocios relacionados con el rubro de comida saludable, según la localidad, el tipo de negocio, el precio, la calidad, etc.
- Un análisis de las tendencias y los factores externos, que muestra la evolución temporal de las variables que influyen en el mercado, como la situación económica, social y sanitaria, las preferencias y hábitos de los clientes, las innovaciones tecnológicas, etc.
- Un modelo de predicción basado en los datos históricos y proyecciones, que muestra el porcentaje de crecimiento o decrecimiento esperado, y las oportunidades y amenazas asociadas al rubro de restaurantes de comida saludable y afines.

Los administradores pueden filtrar los datos del dashboard por franquicia y localidad, para obtener una visión más detallada y específica de cada negocio. Además, pueden descargar los datos en formato CSV o PDF, para realizar un análisis más profundo o compartirlos con otros miembros del conglomerado.

### Sección Recomendaciones

La sección de recomendación es una de las secciones a las que pueden acceder los clientes. En esta sección, los clientes pueden obtener recomendaciones personalizadas de restaurantes de comida saludable y afines, basadas en sus experiencias previas y sus preferencias. Las recomendaciones se generan con el servicio Amazon Personalize, que utiliza algoritmos de aprendizaje automático para crear un sistema de recomendación. El sistema de recomendación incluye:

- Una lista de restaurantes recomendados, que muestra el nombre, la dirección, el tipo, el precio y la valoración de cada restaurante, ordenados por relevancia para el cliente.
- Una explicación de por qué se recomienda cada restaurante, que muestra los criterios que se han utilizado para seleccionar el restaurante, como la similitud con otros restaurantes que le han gustado al cliente, la popularidad entre otros usuarios con gustos similares, la proximidad a la ubicación del cliente, etc.
- Una opción de dar feedback sobre las recomendaciones, que permite al cliente calificar las recomendaciones con una escala de estrellas, y dejar un comentario sobre su satisfacción o insatisfacción con las mismas. El feedback se utiliza para mejorar el sistema de recomendación y adaptarlo a las preferencias del cliente.

Los clientes pueden acceder a las recomendaciones en cualquier momento, o solicitarlas según el contexto, como por ejemplo, cuando buscan un restaurante para comer, para cenar, para celebrar una ocasión especial, etc.

### Sección Asistente Virtual

La sección de asistente es otra de las secciones a las que pueden acceder los clientes. En esta sección, los clientes pueden interactuar con un asistente virtual, que les puede brindar información sobre los restaurantes que les recomienda el sistema, o sobre las franquicias de restaurantes de comida saludable pertenecientes al conglomerado contratante. El asistente virtual se basa en la API de Google Gemini, que permite crear y desplegar modelos de procesamiento de lenguaje natural (NLP) para entender y responder a las consultas de los usuarios. El asistente virtual puede:

- Responder a preguntas sobre los restaurantes recomendados, como por ejemplo, los horarios, el menú, el servicio, las ubicaciones, etc.
- Responder a preguntas sobre las franquicias de restaurantes del conglomerado, como por ejemplo, la historia, la misión, la visión, los valores, etc. Así como los horarios, el menú, el servicio, las ubicaciones, etc.
- Dar consejos sobre alimentación saludable, como por ejemplo, los beneficios, los nutrientes, las recetas, etc.

Los clientes pueden acceder al asistente virtual en cualquier momento, o solicitarlo según el contexto, como por ejemplo, cuando quieren saber más sobre un restaurante, cuando quieren reservar una mesa, cuando quieren hacer un pedido, etc.

### Sección Recetas

La sección de receta es otra de las secciones a las que pueden acceder los clientes. En esta sección, los clientes pueden subir la foto de un plato saludable, y obtener la receta para preparar dicho plato. La receta se genera con la combinación de la API de Google Gemini y la API de Google Vision, que permiten analizar la imagen del plato, reconocer los ingredientes, y buscar una receta adecuada. La receta incluye:

- El nombre del plato.
- La lista de ingredientes.
- Los pasos de preparación.
- La información nutricional.

Los clientes pueden acceder a la sección de receta en cualquier momento, o solicitarla según el contexto, como por ejemplo, cuando quieren cocinar un plato saludable, cuando quieren aprender una nueva receta, cuando quieren compartir una receta con otros usuarios, etc.
