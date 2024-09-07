# Experimento 1 Confidencialidad


## Titulo del experimento
Autenticación y autorización basada en roles para acceso a reportes en ABCall

## Propósito del experimento
Determinar si la implementación de autenticación basada en roles de usuario a través del componente Gateway es efectiva para garantizar que solo los usuarios autorizados puedan acceder a los reportes de ABCall. Este experimento busca validar la solución desarrollada sin recurrir a soluciones comerciales externas, dado que la personalización y el control sobre los mecanismos de autenticación y autorización son clave para garantizar flexibilidad y adaptabilidad a las necesidades específicas del sistema.

## Resultados esperados
El componente Gateway debe permitir el acceso a los servicios de ABCall solo a los usuarios con los roles adecuados. El sistema debe garantizar que la autorización se realice correctamente según los roles definidos y que pueda integrarse de manera efectiva con los demás componentes del sistema.

## Recursos requeridos 
Python + Flask, SQLite, Docker, Servidor local, Repositorio remoto en github

## Elementos de Arquitectura Involucrados
- Ingress Load Balancer
- API gateway
- Microservicio generacion de reportes
- Microservicio gestor de clientes
- Cloud SQL

## Esfuerzo total invertido
Se estiman un total de 20 horas invertidas para la correcta implementación y ejecución del experimento

## Hipótesis de diseño
| hipotesis | |
|---|---|
|Punto de sensibilidad | El autenticador implementado en el componente Gateway es capaz de verificar correctamente los roles de los usuarios. Si un usuario intenta acceder a un servicio o reporte para el cual no tiene el rol adecuado, el sistema debe devolver un error de autorización, bloqueando el acceso y registrando el intento fallido. Por otro lado, si el usuario tiene el rol necesario, debe acceder a los servicios de forma correcta y fluida.|
|Historia de arquitectura asociada| Como cliente de ABCall, Cuando accedo a reportes de mi cuenta, dado que el sistema opera normalmente quiero que se generen los reportes de manera segura y según los permisos que se me han otorgado basados en mi rol de usuario, esto debe suceder el 100% de las veces |
Nivel de incertidumbre| Medio, ya que la validación de roles y la correcta gestión de errores al intentar acceder a servicios o reportes es clave para la seguridad del sistema. Si bien el sistema de roles está implementado, se desconoce cómo responderá bajo condiciones de alta carga o si existen posibles vulnerabilidades en el manejo de permisos. Además, es incierto si el sistema puede manejar adecuadamente múltiples intentos fallidos y asegurar que no se otorgue acceso a usuarios con roles incorrectos en circunstancias complejas|

## Estilos de Arquitectura 

| Estilos de Arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece) |
|---|---|
| Microservicios | Favorece: <br> - Procesamiento independiente: favorece el retiro de la operación. <br> - Tecnología heterogénea: se pueden desplegar servicios en diferentes tecnologías. <br> Desfavorece: <br> - Complejidad de desarrollo: se deben desarrollar funcionalidades por aparte y su orquestación y coreografía son más complejas. <br> - Complejidad operacional: mantener los ambientes es más complejo. |


## Tácticas de Arquitectura

| Tácticas de Arquitectura asociadas al experimento | Descripción |
|---|---|
| Autenticación basada en roles | La autenticación basada en roles es una táctica que permite al sistema verificar la identidad de un usuario y asignarle un rol específico, lo que determina los permisos y acciones que puede realizar dentro del sistema. Uso en el experimento: En este caso, el autenticador en el Gateway asegura que solo los usuarios con los roles correctos puedan acceder a servicios o reportes específicos. Si el usuario no tiene el rol requerido, se le deniega el acceso y se genera un error de autorización. |
| Gestión de errores | Esta táctica asegura que el sistema maneje de manera eficiente los errores, como intentos fallidos de autenticación o acceso a servicios no autorizados, y provea mensajes claros al usuario o al sistema que realiza la petición. Uso en el experimento: Si un usuario intenta acceder a un servicio para el cual no tiene el rol adecuado, el sistema debe devolver un error de autorización, informando tanto al usuario como al sistema de que la acción está prohibida, además de registrar el intento fallido. |

## Listado de componentes (Microservicios) involucrados en el experimento
| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada  |
|---|---| --- |
| Ingress Load Balancer | Este componente se encargara de monitoreal el estado de salud de los microservicios y aplicar las reglas de escalamiento horizontal establecidad, de igual forma ayudara a rediriguir el trafico de las peticiones hacia los microservicios pertinentes. | Kuberentes |
| Microservicio de API Gateway | El API Gateway sirve como punto de entrada central para todas las solicitudes externas. Se encarga de autenticar y autorizar usuarios según roles, y redirigir las solicitudes a los microservicios correspondientes. El comportamiento esperado es que solo los usuarios autorizados, con los roles apropiados, puedan acceder a los servicios o reportes solicitados. | Python, Flask, JWT, Kubernetes, Docker |
| Microservicio de Generación de Reportes | Este microservicio se encarga de generar los reportes solicitados por los usuarios. Si un usuario con rol autorizado hace una solicitud, el servicio debe responder con los reportes generados correctamente. Si el usuario no tiene los permisos adecuados, el acceso será denegado. | Python, Flask, Kubernetes, Docker |
| Microservicio de Gestor de Clientes | Se encarga de gestionar la información relacionada con los clientes de ABCall. El comportamiento esperado es que los usuarios con roles autorizados puedan consultar, crear o modificar la información del cliente, mientras que usuarios sin el rol necesario serán bloqueados. | Python, Flask, Kubernetes, Docker |

## Listado de conectores involucrados en el experimento
| Conector | Comportamiento deseado en el experimento | Tecnología Asociada  |
|---|---| --- |
| crear_cliente | Este conector va a recibir la informacion de registro de los clientes, y los recibira el Gestor de clientes para poder crear su perfil, con los roles adecuados. | Rest-API |
| modificar_cliente | Este conector va a recibir la informacion de modificacion de los clientes, y los recibira el Gestor de clientes para poder modificar su perfil, con los roles adecuados. | Rest-API |
| generar_reporte  | Este conector va a generar un reporte basado en a informacion que tenga el cliente | Rest-API |



## Distribución de actividades por desarrollador
| Desarrollador | Actividad | Horas esfuerzo  |
| ---- | --- | --- |
| Andrés | Creacion microservicio API gateway | 3 horas |
| Emmanuel | Creación microservicio Gestor de clientes | 3 horas |
| Andrés | Creacion microservicio generacion de reportes  | 2 horas |
| Emmanuel | Configuracion Docker | 1.5 horas |
| Andrés | Configuracion Kubernetes | 1.5 horas |
| Emmanuel | Creación set de pruebas | 2 horas |
| Andrés | preparación ambiente de pruebas | 2 horas |
| Emmanuel | Ejecución de pruebas | 2 horas |
| Andrés | Analisis de los resultados | 3 horas |


 
