# Experimento 3 Seguridad

## Titulo del experimento
Verificación de Identidad en ABCall:Un Enfoque con IA generativa y Tácticas de Autenticación Segura

## Propósito del experimento

Determinar si a través del uso de las tacticas identificar actores y restringir login se puede asegurar que los agentes de ABCall no puedan ser suplantados, para esto, se usará un componenente que recolecte y analíce información sobre los agentes y sus acciones, tanto en incidencias creadas como en su comportasmiento dentro del sistema, se utilizará un modelo de IA generativa para obtener preguntas personalizadas en el proceso de inicio de sesión, reforzando la autenticidad del acceso. 

## Resultados esperados

Se espera que las tácticas de identificación de actores y restricción de login reduzcan significativamente la suplantación de agentes en ABCall. El componente de análisis debería registrar detectar comportamientos para que el modelo de IA generativa pueda generar preguntas personalizadas, dificultando el acceso no autorizado.

## Recursos requeridos 
- Python + Flask
- SQLite
- Docker
- Instancia de Google Cloud Computing
- Repositorio remoto en GitHub
- K6

## Esfuerzo total invertido
10 horas por persona (4 desarrolladores) dando un total de 40 horas

## Hipótesis de Diseño


| Aspecto | Detalles |
|---|---|
| **Punto de sensibilidad** | El componente gestor de agentes|
| **Historia de arquitectura asociada** | [ABCALL-39](https://uniandes-team-12-abcall.atlassian.net/browse/ABCALL-39) |
| **Nivel de incertidumbre** | Alto, ya que si bien se espera que el componente gestion de agentes funcione como fué diseñado, hay incertidumbre sobre la precisión de en la generacion de las preguntas personalizadas y la validación de las mismas para identificar al agente|

## Estilos de Arquitectura 

| Estilos de Arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece) |
|---|---|
| Microservicios | Favorece: <br> - Procesamiento independiente: favorece el retiro de la operación. <br> - Tecnología heterogénea: se pueden desplegar servicios en diferentes tecnologías. <br> Desfavorece: <br> - Complejidad de desarrollo: se deben desarrollar funcionalidades por aparte y su orquestación y coreografía son más complejas. <br> - Complejidad operacional: mantener los ambientes es más complejo. |

| Tácticas de Arquitectura asociadas al experimento | Descripción |
|---|---|
| Identificar actores| Esta táctica se centra en identificar la fuente de cualquier entrada externa al sistema, ya sean usuarios o computadoras remotas. Los usuarios generalmente se reconocen a través de IDs de usuario, mientras que los sistemas externos pueden identificarse mediante códigos de acceso, direcciones IP, protocolos o puertos. Al identificar claramente a estos actores, el sistema puede rastrear sus acciones y garantizar que las entradas provengan de fuentes legítimas, reduciendo el riesgo de acceso no autorizado. |
| Restringir Login| Restringir los intentos de inicio de sesión ayuda a mitigar posibles ataques al limitar el acceso después de varios intentos fallidos. Esta táctica asegura que, tras varios intentos fallidos, el sistema bloquee temporalmente el acceso desde la misma fuente. Para equilibrar la seguridad y la experiencia del usuario, el período de bloqueo puede ser breve, pero puede aumentar con cada intento fallido posterior, dificultando progresivamente los ataques, al tiempo que permite a los usuarios legítimos recuperar el acceso. |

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