## Vista Concurrencia

### Modelo Dominio de Concurrencia
![Concurrencia](https://github.com/user-attachments/assets/f5506f98-0789-4264-b00a-a758b720b995)

### Detalle confidencialidad
![ConcurrenciaConfidencialidad](https://github.com/user-attachments/assets/a5d1f1c5-68c3-420e-a4fa-48a9557a5c15)

### Detalle Disponibilidad
![ConcurrenciaDisponibilidad](https://github.com/user-attachments/assets/e7951c9f-cd8d-4d00-883b-b858fc5ed87d)

### Razonamiento

## Estilo

El modelo de concurrencia se basa en una arquitectura de **microservicios** desplegada en contenedores y orquestada mediante Kubernetes, optimizada para manejar múltiples operaciones simultáneas. En este modelo, las solicitudes de los clientes, tanto desde el servicio web como desde el servicio móvil, se envían a través del API Gateway. Este gateway actúa como un punto de control, distribuyendo las solicitudes concurrentes a diferentes microservicios.

## Tácticas

En esta vista se muestran las tácticas de seguridad, **API Gateway** para concentrar en un solo punto el acceso que permita redireccionar el tráfico
una vez sea validado, para ello se usan las tácticas de **autenticación y autorización** controlando de esta forma el acceso a los servicios de
otros componentes usando autenticación a través de tokens.

Exception Handling

Se utiliza la táctica **Exception Handling**, el gateway permite enmascarar el mensaje de error proveniente de los diferentes componentes de la aplicación, según el código de error, se le debe mostrar un mensaje al cliente o usuario.

## Patrones

* Balanceador de Carga (Load Balancer)
permite distribuir el tráfico de peticiones entre las múltiples instancias de servicios de ABCall
 
* Autenticación y Autorización Centralizada
Se implementan servicio de autenticación y autorización, en el componente "Gateway", Este patrón asegura que solo los usuarios autenticados y autorizados puedan acceder a los servicios y datos.

* Redundancia Activa (Active Redundancy)
se logrará con el uso de diferentes zonas (Zona A y Zona B), en donde se replicarán algunos servicios.

## Razonamiento

El diseño favorece los atributos de calidad Confidencialidad, Escalabilidad y Disponibilidad por las siguientes decisiones de arquitectura.
Los grupos de procesos están diseñados para operar de manera concurrente, gestionando tareas como la **gestión de incidentes**. Por ejemplo, procesos, como la gestión de incidentes pueden operar en paralelo.

Este enfoque modular y concurrente asegura que cada servicio opere de manera independiente y pueda **escalar** según la demanda, optimizando los recursos y manteniendo la alta **disponibilidad** del sistema. Además, la estructura distribuida de la arquitectura facilita el manejo de la concurrencia, permitiendo que el sistema responda de manera efectiva a **múltiples solicitudes concurrentes**, manteniendo la integridad y la eficiencia del sistema.
