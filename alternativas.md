## Parte C: Arquitecturas alternativas
Digamos que la compañía registra, al menos, transacciones, productos y
eventos de navegación. Se necesita, entonces, mantener y modelar tres
registros: un registro de transacciones, un catálogo de productos y un
flujos para los eventos de navegación.

Supongamos que la empresa implementa una arquitectura local con las
siguientes capas:
- ingesta: recepción de transacciones, eventos y productos entrantes;
- transformación: validación, limpieza y enriquecimiento de los datos;
- dashboards: análisis exploratorio, dashboards de marketing,
indicadores de rendimiento.
En la práctica, la empresa utiliza:
- archivos `.csv` o parquet almacenados localmente,
- pandas para analizar y procesar los registros y
- bases de datos sql para consultas y administrar los registros.
Dado que sólo es necesario tener en cuenta estos tres registros,
la empresa implementa su propia orquestación de procesos mediante
herramientas de sistema para mantener un cronograma y evitar corrupción
de datos.

La arquitectura local tiene dos componentes grandes de costo:
la infraestructura y el personal.
Los costos de infraestructura son los siguientes:
- hardware: dos máquinas con sesenta y cuatro gigas de RAM, tres mil dólares;
- almacenamiento: discos sólidos, no deberían superar los mil dólares anuales.
Como el software utilizado es gratuito, no es necesario cubrir gastos en
licencias. Por otro lado, el personal, además de encargarse de la
implementación inicial del pipeline, debe realizar tareas continuas de
mantenimiento y, posiblemente, análisis de situaciones puntuales o
creación de nuevos dashboards. El gasto en personal de la empresa es,
talvez, el mayor pero es necesario para garantizar el correcto
funcionamiento de la empresa, en la presente situación.
Dependiendo de cómo crezca la empresa, podría ser necesario incorporar
un servicio en la nube para procesamiento y para base de datos,
una herramienta de orquestación más sofisticada y robusta, como así
también una herramienta de dashboards adecuada.

Alqunos de los riesgos asociados a una arquitectura local como esta son:
- interrupción en el pipeline por un problema de hardware e imposibilidad
de suplir la falta de manera inmediata;
- pérdida de información, por fallas en los discos, por ejemplo;
- alcanzar el tope de la capacidad de procesamiento,
por aumento de la demanda repentina o por falta de atención a un aumento
sostenido;
- corrupción de datos por orquestación inadecuada.

Este diseño local tiene sus limitaciones. Analizamos las siguientes
métricas:
- órdenes diarias,
- eventos de navegación diarios,
- espacio utilizado por archivos parquet en disco,
- tamaño de las bases de datos,
- ventana de procesamiento y análisis diario y
- concurrecia en uso de dashboards.
Para trabajar cómodamente, las métricas anteriores deberían estar limitadas
de la siguiente manera: a lo sumo,
- cien mil órdenes diarias,
- veinte millones de eventos de navegación diarios,
- cien gigas en archivos parquet,
- cien gigas en tablas
- una hora fuera del horario laboral, destinada al análisis diario,
- diez usuarios de dashboards en simultáneo.
Estos límites pueden estirarse, pero en detrimento del buen funcionamiento.
Alcanzar estos límites puede deberse a archivos parquet muy grandes,
demasiados eventos o muchas órdenes diarias, latencia en las consultas,
desgaste del hardware, solapamiento con horario laboral. En particular,
la empresa puede estar alcanzando los límites de sus capacidades diarias,
haciéndola vulnerable a un aumento inesperado de la demanda. Más aun,
dado que la empresa preve un crecimiento en los próximos años, se vuelve
imprescindible comenzar a implementar algunas modificaciones.

Una solución a corto plazo, uno o dos años, dependiendo de la estimación
de crecimiento, es incorporar hardware. Pero puede ser costoso y, en última
instancia, es temporaria. A continuación presentamos una arquitectura
alternativa distribuida:
- Kafka para ingesta y brokering, funcionando como buffer entre la escritura
en los registros y la lectura para procesamiento;
- S3 para almacenamiento de objetos, reemplazando parquet;
- Spark, permitiendo procesamiento distribuido;
- Power BI para el manejo de dashboards.
En primer lugar, el cambio a una arquitectura distribuida viene
acompañado de un costo adicional que no está presente en la
arquitectura local. La incorporación de las herramientas mencionadas
agregan cerca de mil quinientos dólares mensuales a los costos operacionales
de la empresa. Por otro lado, es importante considerar la complejidad
de la transición a la arquitectura alternativa. Principalmente, es
imprescindible que el personal conozca las herramientas a incorporar.
Además, es importante tener en cuenta el tiempo que podría consumir el
pasaje y que en dicho período ambas arquitecturas deberán coexistir.
Los riesgos a tener en cuenta con la nueva arquitectura son, en principio,
los sigiuentes:
- un proceso mal configurado podría consumir recursos de manera inarvertida;
- al tener diferentes herramientas independientes funcionando en conjunto,
la consistencia de los datos a los que cada una tiene acceso no está
garantizada;
- la carga operacional de mantener las diversas herramientas en concierto,
podría superar la capacidad de trabajo del personal.
