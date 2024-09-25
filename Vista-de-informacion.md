## Modelo de informacion

### Flujo de informacion
![Flujo informacion (3)](https://github.com/user-attachments/assets/eeae9a97-3c1c-4466-bf54-eb3555d6c978)

### Error handling y Autorizador
![Error handler (1)](https://github.com/user-attachments/assets/c72b17e9-7a63-45dc-a835-5b4ff89b6c50)


### Modelo de dominio
![Modelo de Dominio](https://github.com/user-attachments/assets/251059f4-93bd-4d4a-a78d-58f4ec7a78a6)


## Razonamiento

### Estilo utilizado

El enfoque adoptado para esta vista sigue el modelo de microservicios, en el que cada entidad opera como un microservicio independiente. Estos microservicios están diseñados con una fuerte cohesión y una responsabilidad única claramente definida. Según las necesidades del sistema, los servicios pueden escalarse horizontalmente para gestionar la carga de trabajo de manera eficiente.

Este estilo arquitectónico fomenta la seguridad, disponibilidad, escalabilidad y flexibilidad, lo que permite que el sistema evolucione y se mantenga sin afectar los componentes ya existentes.

### Tacticas utilizadas

- **Autorizador/Autenticador**: Un módulo de autorización está encargado de verificar que cada solicitud al sistema cumpla con los requisitos de seguridad y permisos. Este control centralizado garantiza que solo usuarios y servicios autorizados puedan acceder o modificar la información sensible.

- **Exception Handling** : Un sistema especializado que captura y gestiona excepciones en tiempo real. 

- **Identificar actores** : Nos permite identificar la fuente de cualquier entrada externa al sistema, ya sean usuarios o maquinas remotas. estamos identificando al usuario capturando información de la máquina desde la que se conecta, los incidentes en los que ha trabajado y sus acciones para garantizar que las entradas provengan de fuentes legítimas, reduciendo el riesgo de acceso no autorizado.

- **restringir Login** en donde restringimos los intentos de inicio de sesión para mitigar posibles ataques al limitar el acceso después de varios intentos fallidos, tras varios intentos fallidos, el sistema bloquee temporalmente el acceso desde la misma fuente. Para equilibrar la seguridad y la experiencia del usuario, tambien diseñamos alternativas para que se permita a los usuarios legítimos recuperar el acceso.


### Patrones utilizados

- **API Gateway:** El API Gateway centraliza todas las solicitudes a los microservicios, gestionando el tráfico, seguridad y autenticación en un solo punto. Simplifica la comunicación entre los clientes y los microservicios, mejorando la eficiencia y seguridad del sistema.

- **Descomposición por Subdominio:** divide el sistema en microservicios basados en áreas funcionales específicas o subdominios del negocio. Esto permite que cada microservicio se enfoque en una tarea concreta, manteniendo una separación clara de responsabilidades, lo que facilita el desarrollo, despliegue y escalabilidad de cada componente de manera independiente.

- **Balanceador de Carga**: Distribuye el tráfico de usuarios y solicitudes para optimizar el uso de los recursos y asegurar la disponibilidad.


### Razonamiento
Las decisiones de diseño en la vista de información se han centrado en mejorar la Seguridad, disponibilidad, confidencialidad y facilidad de integracion del sistema:

- **Seguridad**: Se implementó un sistema de validación para preguntas de seguridad, añadiendo una capa adicional de protección en los procesos de autenticación. Este mecanismo asegura que solo los usuarios legítimos puedan recuperar o modificar información sensible, reforzando la seguridad ante intentos de suplantación de identidad. Además, se aplican controles para verificar la solidez de las preguntas y respuestas, evitando posibles vulnerabilidades en la autenticación.

- **Disponibilidad**: La redundancia y el manejo proactivo de errores aseguran que la vista de información esté siempre disponible, incluso ante fallas. Esto es crucial para mantener la continuidad de la experiencia del usuario.

- **Disponibilidad**: La redundancia y el manejo proactivo de errores aseguran que la vista de información esté siempre disponible, incluso ante fallas. Esto es crucial para mantener la continuidad de la experiencia del usuario.

- **Confidencialidad**: La implementación del autorizador en el gateway se asegura que solo los usuarios con los permisos correctos puedan acceder a información sensible, protegiendo así los datos confidenciales y cumpliendo con los requisitos de seguridad.

- **Facilidad de Integración**: El uso de microservicios y un API Gateway facilita la integración con otros sistemas o servicios, permitiendo que nuevas funcionalidades se añadan de manera modular sin afectar al resto de la arquitectura.
