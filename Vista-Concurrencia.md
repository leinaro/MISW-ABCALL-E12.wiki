## Vista Concurrencia

### Modelo Dominio de Concurrencia
![Concurrencia drawio](https://github.com/user-attachments/assets/931c80b0-3e40-47d0-a2dd-2de949177759)


### Detalle Seguridad
![DetalleConcurrenciaSeguridad](https://github.com/user-attachments/assets/eba6d85e-7fde-40a6-8df7-0dbe95512f63)

### Razonamiento

## Estilo

El modelo de concurrencia se basa en una arquitectura de **microservicios** desplegada en contenedores y orquestada mediante Kubernetes, optimizada para manejar múltiples operaciones simultáneas. En este modelo, las solicitudes de los clientes, tanto desde el servicio web como desde el servicio móvil, se envían a través del API Gateway. Este gateway actúa como un punto de control, distribuyendo las solicitudes concurrentes a diferentes microservicios.

## Tácticas

En esta vista se muestran las tácticas de seguridad, **API Gateway** para concentrar en un solo punto el acceso que permita redireccionar el tráfico
una vez sea validado, para ello se usan las tácticas de **autenticación y autorización** controlando de esta forma el acceso a los servicios de
otros componentes usando autenticación a través de tokens.
en cuanto a seguridad utilizaremos la táctica **Identificar actores** que nos permite identificar la fuente de cualquier entrada externa al sistema, ya sean usuarios o maquinas remotas. estamos identificando al usuario capturando información de la máquina desde la que se conecta, los incidentes en los que ha trabajado y sus acciones para garantizar que las entradas provengan de fuentes legítimas, reduciendo el riesgo de acceso no autorizado.
También usaremos la táctica **restringir Login** en donde restringimos los intentos de inicio de sesión para mitigar posibles ataques al limitar el acceso después de varios intentos fallidos, tras varios intentos fallidos, el sistema bloquee temporalmente el acceso desde la misma fuente. Para equilibrar la seguridad y la experiencia del usuario, tambien diseñamos alternativas para que se permita a los usuarios legítimos recuperar el acceso.


## Patrones

* Balanceador de Carga (Load Balancer)
permite distribuir el tráfico de peticiones entre las múltiples instancias de servicios de ABCall
 
* Autenticación y Autorización Centralizada
Se implementan servicio de autenticación y autorización, en el componente "Gateway", Este patrón asegura que solo los usuarios autenticados y autorizados puedan acceder a los servicios y datos.

* Redundancia Activa (Active Redundancy)
se logrará con el uso de diferentes zonas (Zona A y Zona B), en donde se replicarán algunos servicios.

## Razonamiento

El diseño favorece los atributos de calidad Seguridad, Confidencialidad, Escalabilidad y Disponibilidad por las siguientes decisiones de arquitectura.
Los grupos de procesos están diseñados para operar de manera concurrente, gestionando tareas como la **gestión de incidentes**. Por ejemplo, procesos, como la gestión de incidentes pueden operar en paralelo.

Este enfoque modular y concurrente asegura que cada servicio opere de manera independiente y pueda **escalar** según la demanda, optimizando los recursos y manteniendo la alta **disponibilidad** del sistema. Además, la estructura distribuida de la arquitectura facilita el manejo de la concurrencia, permitiendo que el sistema responda de manera efectiva a **múltiples solicitudes concurrentes**, manteniendo la integridad y la eficiencia del sistema.
