## Trabajo final integrador
¿REALMENTE NECESITAMOS BIG DATA?
Entrega: informe + notebook + evidencias | Defensa: No

# 1. Propósito
Evaluar, con evidencia propia, si una organización necesita una arquitectura de procesamiento distribuido o si una solución más sencilla alcanza sus requisitos. Se valorará la capacidad para plantear hipótesis, diseñar experimentos reproducibles, discutir resultados y justificar decisiones; no se presupone que Spark deba ser la mejor alternativa.

# 2. Escenario
Una empresa de comercio electrónico registra transacciones, productos y eventos de navegación. La dirección propone reemplazar su procesamiento local por una plataforma Big Data. Usted actúa como consultor/a y debe determinar si esta migración está justificada. La dirección informa que los análisis actuales son mayormente diarios; algunos dashboards requieren actualización más frecuente y el volumen podría crecer durante los próximos dos años.
Se trabajará con datos sintéticos generados en un notebook propio, que incluirán como mínimo id_transaccion, fecha_hora, categoria, importe, canal y cliente_id. No se requieren datos personales reales ni contratación de servicios de nube.

# 3. Pregunta central y objetivos
Pregunta: ¿qué evidencia técnica, económica y operativa se necesita para decidir entre Pandas y Spark en este escenario?
• Estimar qué dimensiones del problema corresponden realmente a Big Data (5 Vs).
• Comparar experimentalmente Pandas y PySpark para tareas equivalentes.
• Proponer dos alternativas de arquitectura y seleccionar una bajo supuestos explícitos (a definir).
• Comunicar resultados, límites y condiciones que podrían cambiar la recomendación.

# 4. Actividades obligatorias
### Parte A — Diagnóstico e hipótesis
• Defina entre dos y cuatro necesidades de negocio (por ejemplo, tiempo de respuesta de un reporte, actualización de tableros, crecimiento y confiabilidad).
• Analice las cinco Vs con relación al caso. Distinga hechos del escenario, supuestos y datos que faltan.
• Formule al menos dos hipótesis verificables antes de ejecutar las pruebas (por ejemplo, sobre tiempo de ejecución o sobrecarga de Spark). Registre fecha y justificación.
### Parte B — Comparación experimental
• Genere tres tamaños de datos de al menos un orden relativo creciente (referencia sugerida: 50.000, 250.000 y 1.000.000 filas; reduzca el último solo si documenta una limitación real). El docente podrá indicar otros tamaños o semillas.
• Implemente las mismas operaciones en Pandas y PySpark: (i) filtro por fecha o importe; (ii) agrupación por
categoría con suma y conteo; (iii) unión con una tabla pequeña de categorías/productos.
• Obtenga resultados equivalentes y verifique esa equivalencia (filas o totales,).
• Ejecute al menos tres repeticiones medidas por combinación; registre el tiempo de cada una y compare
medianas. Identifique arranque y preparación, precalentamiento y efectos de caché cuando corresponda.
• Registre entorno utilizado, número de filas, recursos disponibles y errores. No fuerce agotamientos de
memoria ni experimente con datos reales sensibles.
### Parte C — Dos arquitecturas razonables
• Diseñe una alternativa local sencilla (por ejemplo, archivos Parquet/CSV + Pandas + base de datos SQL, si
procede).
• Diseñe una alternativa distribuida (por ejemplo, almacenamiento de objetos + Spark + capa de
consultas/reportes).
• Compare latencia, escalabilidad, costos aproximados, mantenimiento, complejidad y riesgos. No es
obligatorio estimar precios comerciales exactos: declare supuestos y componentes de costo.
• Recomiende una solución para el escenario actual y señale qué umbrales o cambios llevarían a revisar esa
decisión.
### Parte D — Visualización e interpretación
• Construya al menos dos gráficos propios: uno que permita comparar resultados experimentales y otro que
comunique un hallazgo de negocio sobre datos agregados.
• Explique qué muestran los gráficos, qué no permiten concluir y qué sesgos o incertidumbres existen.
• Incluya al menos un resultado contrario a su expectativa inicial o, si no lo hubo, describa qué prueba podría
refutar su conclusión.
### Parte E — Reflexión crítica
Responda brevemente: ¿Spark fue más rápido en todos los casos? ¿Qué límites tiene una medición realizada en
Google Colab o en una sola computadora? ¿Cuándo conviene escalar verticalmente antes que distribuir? ¿Qué
evidencia aún falta para decidir una migración productiva?
