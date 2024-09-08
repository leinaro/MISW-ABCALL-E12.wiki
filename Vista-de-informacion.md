## Modelo de informacion

### Flujo de informacion
![Flujo informacion](https://github.com/user-attachments/assets/0071edad-b2c9-461f-83ff-006da8772901)

### Error handling | Autorizador
![Error handler](https://github.com/user-attachments/assets/702cf5ec-89eb-4fe1-ad1c-286fb10c1cb4)

### Modelo de dominio
![Modelo de Dominio](https://github.com/user-attachments/assets/146a12b3-8cd8-42a9-9a3d-124f2ee9f892)

## Razonamiento

### Estilo utilizado

El enfoque elegido para esta vista sigue el modelo de microservicios, lo cual se refleja en el hecho de que cada entidad, actúa como un microservicio autónomo. Estos microservicios están diseñados con una fuerte cohesión y una responsabilidad única bien definida. Según las necesidades del sistema, estos servicios pueden escalarse horizontalmente para manejar la carga de trabajo requerida en cualquier momento.

Además, al implementar el uso de una plataforma de mensajería, se minimiza el acoplamiento entre las distintas entidades del sistema. Esto no solo mejora la disponibilidad y la escalabilidad, sino que también aumenta la flexibilidad, características fundamentales de la arquitectura de microservicios. Al mismo tiempo, permite que el sistema sea fácilmente mantenible y evolucione sin afectar las partes ya existentes.

### Tacticas utilizadas

- **Autorizador/Autenticador**: Un módulo de autorización está encargado de verificar que cada solicitud al sistema cumpla con los requisitos de seguridad y permisos. Este control centralizado garantiza que solo usuarios y servicios autorizados puedan acceder o modificar la información sensible.

- **Exception Handling** : Un sistema especializado que captura y gestiona excepciones en tiempo real. 

### Patrones utilizados

- **API Gateway:** El API Gateway centraliza todas las solicitudes a los microservicios, gestionando el tráfico, seguridad y autenticación en un solo punto. Simplifica la comunicación entre los clientes y los microservicios, mejorando la eficiencia y seguridad del sistema.

- **Descomposición por Subdominio:** divide el sistema en microservicios basados en áreas funcionales específicas o subdominios del negocio. Esto permite que cada microservicio se enfoque en una tarea concreta, manteniendo una separación clara de responsabilidades, lo que facilita el desarrollo, despliegue y escalabilidad de cada componente de manera independiente.

- **Balanceador de Carga**: Distribuye el tráfico de usuarios y solicitudes para optimizar el uso de los recursos y asegurar la disponibilidad.


### Razonamiento
Las decisiones de diseño en la vista de información se han centrado en mejorar la disponibilidad, eficiencia operativa, seguridad y escalabilidad del sistema:

- **Disponibilidad**: La redundancia y el manejo proactivo de errores aseguran que la vista de información esté siempre disponible, incluso ante fallas. Esto es crucial para mantener la continuidad de la experiencia del usuario.

- **Confidencialidad**: La implementación del autorizador asegura que solo los usuarios con los permisos correctos puedan acceder a información sensible, protegiendo así los datos confidenciales y cumpliendo con los requisitos de seguridad.

- **Integridad**: El monitor garantiza que cualquier error en el procesamiento de la información sea gestionado inmediatamente, preservando la integridad de los datos y del sistema en general.