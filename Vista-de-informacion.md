## Modelo de informacion
### Modelo de dominio
![Modelo de Dominio](https://github.com/user-attachments/assets/146a12b3-8cd8-42a9-9a3d-124f2ee9f892)


### Flujo de informacion
![Flujo informacion](https://github.com/user-attachments/assets/4c5e0f9b-e26e-4e1a-8506-a87bcdea4448)


## Razonamiento

### Estilo utilizado

El enfoque elegido para esta vista sigue el modelo de microservicios, lo cual se refleja en el hecho de que cada entidad, con sus múltiples instancias, actúa como un microservicio autónomo. Estos microservicios están diseñados con una fuerte cohesión y una responsabilidad única bien definida. Según las necesidades del sistema, estos servicios pueden escalarse horizontalmente para manejar la carga de trabajo requerida en cualquier momento.

Además, al implementar estrategias de procesamiento asíncrono, como el uso de una plataforma de mensajería, se minimiza el acoplamiento entre las distintas entidades del sistema. Esto no solo mejora la disponibilidad y la escalabilidad, sino que también aumenta la flexibilidad, características fundamentales de la arquitectura de microservicios. Al mismo tiempo, permite que el sistema sea fácilmente mantenible y evolucione sin afectar las partes ya existentes.

### Tacticas utilizadas

- **Autorizador**: Un módulo de autorización está encargado de verificar que cada solicitud a la vista de información cumpla con los requisitos de seguridad y permisos. Este control centralizado garantiza que solo usuarios y servicios autorizados puedan acceder o modificar la información sensible.

- **Procesamiento Asíncrono **: Para mejorar la capacidad de respuesta del sistema, se implementa procesamiento asíncrono en operaciones que no requieren respuesta inmediata, como la carga de datos y actualizaciones en segundo plano. Esto libera recursos y asegura que las operaciones críticas para la experiencia del usuario se manejen con la máxima prioridad.

### Patrones utilizados

- **API Gateway:** El API Gateway centraliza todas las solicitudes a los microservicios, gestionando el tráfico, seguridad y autenticación en un solo punto. Simplifica la comunicación entre los clientes y los microservicios, mejorando la eficiencia y seguridad del sistema.

- **Descomposición por Subdominio:** divide el sistema en microservicios basados en áreas funcionales específicas o subdominios del negocio. Esto permite que cada microservicio se enfoque en una tarea concreta, manteniendo una separación clara de responsabilidades, lo que facilita el desarrollo, despliegue y escalabilidad de cada componente de manera independiente.


### Razonamiento

Las decisiones de diseño se han tomado con el objetivo claro de maximizar la disponibilidad, minimizar la latencia, asegurar la integridad y confidencialidad de los datos, y garantizar la escalabilidad y facilidad de integración:

Las decisiones de diseño en la vista de información se han centrado en mejorar la disponibilidad, eficiencia operativa, seguridad y escalabilidad del sistema:

- **Disponibilidad**: La redundancia y el manejo proactivo de errores aseguran que la vista de información esté siempre disponible, incluso ante fallas. Esto es crucial para mantener la continuidad de la experiencia del usuario.

- **Integridad**: El monitor de excepciones garantiza que cualquier error en el procesamiento de la información sea gestionado inmediatamente, preservando la integridad de los datos y del sistema en general.

- **Confidencialidad**: La implementación del autorizador asegura que solo los usuarios con los permisos correctos puedan acceder a información sensible, protegiendo así los datos confidenciales y cumpliendo con los requisitos de seguridad.

- **Latencia**: El uso de procesamiento asíncrono permite manejar tareas de manera eficiente y reducir la latencia en las operaciones críticas. Así, el sistema puede responder más rápido a las solicitudes de los usuarios.