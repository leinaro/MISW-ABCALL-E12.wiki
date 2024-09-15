# Experimento 3 Seguridad

## Titulo del experimento
Enmascarar errores de autorización al consultar reportes con cuenta no autorizada.

## Propósito del experimento

Determinar si a través del uso de las tacticas identificar actores y restringir login se puede asegurar que los agentes de ABCall no puedan ser suplantados, para esto, se usará un componenente que recolecte y analíce información sobre los agentes y sus acciones, tanto en incidencias creadas como en su comportasmiento dentro del sistema, se utilizará un modelo de IA generativa para generar preguntas personalizadas en el proceso de inicio de sesión, reforzando la autenticidad del acceso. 

## Resultados esperados

Se espera que el componente API Gateway, cuando fallen las peticiones a los componenetes **generación de reportes y gestión de incidencias**, o falle la autenticación-autorización, enmascare los detalles de los errores y envíe respuestas adecuadas al cliente dentro del tiempo establecido.

## Recursos requeridos 
- Python + Flask
- SQLite
- Docker
- Instancia de Google Cloud Computing
- Repositorio remoto en GitHub
- K6

## Esfuerzo total invertido
10 horas por persona (2 desarrolladores) dando un total de 20 horas

## Hipótesis de Diseño

El componente API Gateway debe enmascarar correctamente 
* los errores generados en las peticiones a los componentes internos de la aplicación, gestion de incidentes y generación de reportes. 
* los errores de autorización al intentar acceder a servicios que no están asignados al role del usuario.

El sistema debe responder en menos de 5 segundos, enmascarando los detalles del error y proporcionando un mensaje genérico que no revele información sensible. Este manejo adecuado de errores es fundamental para evitar la exposición de detalles internos del sistema y asegurar una experiencia consistente para el usuario.

| Aspecto | Detalles |
|---|---|
| **Punto de sensibilidad** | El componente APIgateway|
| **Historia de arquitectura asociada** | [ABCALL-37](https://uniandes-team-12-abcall.atlassian.net/browse/ABCALL-37) |
| **Nivel de incertidumbre** | Medio, ya que si bien se espera que el componente ExceptionHandling funcione como fué diseñado, hay incertidumbres sobre cómo responderá bajo condiciones de alta carga o múltiples intentos de acceso no autorizados. Además, existe el riesgo de que algunos errores no puedan enmascararse correctamente o que el tiempo de respuesta supere los 5 segundos en escenarios de estrés, lo cual podría comprometer la experiencia del usuario y la seguridad del sistema. |

## Estilos de Arquitectura 

| Estilos de Arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece) |
|---|---|
| Microservicios | Favorece: <br> - Procesamiento independiente: favorece el retiro de la operación. <br> - Tecnología heterogénea: se pueden desplegar servicios en diferentes tecnologías. <br> Desfavorece: <br> - Complejidad de desarrollo: se deben desarrollar funcionalidades por aparte y su orquestación y coreografía son más complejas. <br> - Complejidad operacional: mantener los ambientes es más complejo. |

| Tácticas de Arquitecturaasociadas al experimento | Descripción |
|---|---|
| Exception  Handling | Esta táctica de preparación y reparación nos ayuda a evitar que el sistema se bloquee. /n Cuando  ocurre  una  excepción,  el  sistema  puede  manejarla  de  manera  adecuada  y permitir que el flujo continue. /n Luego  de  detectar  una  excepción,  en  el  servicio  Gateway  agregamos  el  componente Exception  Handling  que  se  encargará  de  manejar  las  excepciones  definiendo  un código  de  error,  un  mensaje  que  indique  la  procedencia  del  error  y  un  mensaje  para mostrarle al usuario. |

## Listado de componentes (Microservicios) involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | TecnologíaAsociada |
|--|--|--|
| APIGateway | Este microservicio expondrá los servicios web relacionados a la generación de reportes de manera síncrona, consumiendo los servicio en el componente de **gestor de reportes**. /n En caso de que la respuesta del componente de **gestor de reportes** sea exitosa y no presente errores, se responderá a la petición sin realizar ninguna modificación. /n Sin embargo, si se detecta un error en la respuesta del componente de **gestor de reportes**, se procederá a enmascarar la respuesta a la petición mediante la inclusión de un mensaje adecuado según el tipo de error identificado. | Python, flask, docker |
| gestor de reportes | Este microservicio proporcionará servicios web diseñados para la gestion de reportes. Sin embargo, hemos configurado el servicio para que falle aproximadamente una de cada diez veces y retorne diversos tipos de errores en respuesta a estas fallas. | Python, flask, docker |
| gestor de incidencias | Este microservicio proporcionará servicios web diseñados para la gestion de incidentes. Tmbien se configura para que falle aproximadamente una de cada diez veces y retorne diversos tipos de errores en respuesta a estas fallas. | Python, flask, docker |

## Listado de conectores involucrados en el experimento

| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|--|--|--|
| Enviar Request | Este conector es síncrono y debe responder en menos de 5 segundos, debería enviar solo respuestas con código 200 | TCP/IP |
| Gestionar Reportes | Este conector es síncrono y debe enviar la respuesta del componente gestor de reportes, esto incluye resultados exitosos y respuestas fallidas | TCP/IP |
| Gestionar Incidentes | Este conector es síncrono y debe enviar la respuesta del componente gestor de incidentes, esto incluye resultados exitosos y respuestas fallidas | TCP/IP |

| Tecnología asociada con el experimento /n (Desarrollo, infraestructura, almacenamiento) | Justificación |
|--|--|
| Lenguajes deprogramación | Python |
| Plataforma de despliegue | Contenedores docker |
| Bases de datos | - |
| Herramientas de análisis | Excel |
| Librerías | Flask-RESTful |
| Frameworks de desarrollo | Flask |

## Distribución de actividades por integrante

# Distribución de Actividades por Integrante

| Integrante | Tareas a Realizar | Esfuerzo Estimado |
|------------|----------------------------|-------------------|
| Darío | - Diseñar e implementar el componente API Gateway para enmascarar errores.   | 4 horas |
| Inés  | - Configurar y desplegar el API Gateway con el componente Api gateway en entorno cloud.  | 4 horas |
| Darío e Inés | - Crear escenarios de prueba que simulen consultas de reportes con cuentas de reportes y creacón de incidencias.    | 2 horas |
| Darío e Inés | - Desarrollar scripts de prueba en K6 para evaluar la respuesta del sistema y medir tiempos de respuesta. | 2 horas |
| Darío | - Ejecutar pruebas de carga y rendimiento en un entorno cloud para validar la capacidad de enmascarar errores y cumplir con los tiempos de respuesta esperados. | 3 horas|
| Inés | - Analizar los resultados de las pruebas para verificar si se cumple con la meta de responder en menos de 5 segundos en el 100% de los casos.                                | 3 horas |
| Darío e Inés | - Documentar los resultados obtenidos, incluyendo los tiempos de respuesta y la efectividad del enmascaramiento de errores.                                                  | 2 horas | 



## Resultados Obtenidos