## Introducción
Este documento presenta una vista funcional detallada de los componentes arquitectónicos y las decisiones de diseño adoptadas para el sistema ABCall.

## Vista de Componentes


| **Proyecto** | ABCall | **ID** | VF-001 | **Elaboración** | Grupo 12 |
|--|--|--|--|--|--|
| Versión 2 | 2.0 | Vista | Componentes | **Modelo** | Funcional |

### Convención
<img width="600" alt="Screenshot 2024-09-07 at 12 45 37 PM" src="https://github.com/user-attachments/assets/c14f554c-86d6-4243-b31a-8fd49c72e153">

### Diagrama
![components v3](https://github.com/user-attachments/assets/86106751-5599-4df7-ae22-89a9bbb44a3f)

## Razonamiento

### Estilo Arquitectónico

La solución está basada en una arquitectura de microservicios desplegada en contenedores y gestionada mediante Kubernetes. Este enfoque permite que cada funcionalidad de la aplicación esté separada en servicios independientes, lo que facilita el desarrollo, despliegue y escalabilidad. Los contenedores proporcionan un entorno consistente y controlado para cada microservicio, mientras que Kubernetes automatiza el despliegue, el escalado y la recuperación ante fallos, asegurando la disponibilidad continua de los servicios y adaptabilidad a las necesidades cambiantes del negocio.

### Tácticas de Arquitectura

1. El **control de acceso**, implementado mediante los componentes de Autenticador y Autorizador, mejora significativamente la **seguridad** del sistema al gestionar la autenticación y autorización de usuarios, asegurando que solo usuarios autorizados accedan a los recursos según sus roles. Esta táctica es clave para garantizar la confidencialidad y la integridad de los datos, alineándose con los requisitos de seguridad de la HU [ABCALL-36](https://uniandes-team-12-abcall.atlassian.net/browse/ABCALL-36), que trata sobre la autorización en la generación de reportes.

<img width="717" alt="Screenshot 2024-09-07 at 1 27 48 PM" src="https://github.com/user-attachments/assets/24bab91c-5e11-4a87-b6fb-63d8dd5e30de">

El **manejo de excepciones** contribuye a la **disponibilidad** y **resiliencia** del sistema al establecer mecanismos para gestionar errores de forma controlada. Esto permite que el sistema siga operativo incluso cuando se producen fallos, minimizando su impacto en la experiencia del usuario. La táctica se aplica, por ejemplo, al enmascarar mensajes de error provenientes del Gestor de Reportes en el componente Gateway, mostrando mensajes amigables al usuario según el código de error detectado.

<img width="596" alt="Screenshot 2024-09-07 at 1 19 38 PM" src="https://github.com/user-attachments/assets/4e1199ed-96d1-46c7-8bf8-08caaf3267f2">

La **detección de excepciones** favorece la **disponibilidad** y **mantenibilidad** del sistema mediante la identificación temprana de errores y fallos en los microservicios. Esto permite realizar intervenciones oportunas y reducir los tiempos de inactividad. Esta táctica está relacionada con la HU [ABCALL-37](https://uniandes-team-12-abcall.atlassian.net/browse/ABCALL-37), que aborda el manejo de errores durante la generación de reportes, permitiendo una respuesta más rápida y eficaz ante problemas.

<img width="344" alt="Screenshot 2024-09-07 at 1 25 32 PM" src="https://github.com/user-attachments/assets/4f4aca22-bbad-4389-b0b2-73c017aaabe2">


El **API Gateway** mejora tanto la **seguridad** como el **rendimiento** del sistema al centralizar la autenticación, autorización y otras políticas de seguridad. Además, optimiza las solicitudes dirigidas a los microservicios mediante técnicas como caching y balanceo de carga, lo que no solo refuerza la protección de los recursos sino que también mejora la eficiencia en la gestión de peticiones.

El **balanceador de carga** es esencial para incrementar la **disponibilidad** y **escalabilidad** del sistema, distribuyendo de manera eficiente el tráfico entrante entre múltiples instancias de microservicios. Esto asegura que el sistema pueda manejar altos volúmenes de solicitudes y continuar funcionando de manera efectiva incluso si una o más instancias fallan, mejorando la robustez y la capacidad de respuesta del sistema bajo condiciones de alta demanda.


### Patrones Utilizados

- **Autenticador/Autorizador:** Implementa autenticación y autorización, gestionando tokens (JWT) para validar el acceso según los roles de usuario.
- **Manejo de Excepciones:** Facilita la recuperación ante errores y enmascara mensajes de error para una mejor experiencia del usuario.
- **Detección de Excepciones:** Monitorea y detecta fallos en la generación de reportes, permitiendo un manejo adecuado de errores.
- **API Gateway:** Actúa como punto de entrada para todas las peticiones, gestionando la autenticación y redirigiéndolas a los servicios correspondientes.
- **Balanceador de Carga:** Distribuye el tráfico de usuarios y solicitudes para optimizar el uso de los recursos y asegurar la disponibilidad.


- **Autenticador/Autorizador:** Estos componentes implementan la autenticación y autorización de los usuarios y actores del sistema.
- **Manejo de Excepciones:** Implementado como una táctica para la preparación y recuperación ante errores.
- **Detección de Excepciones:** Utilizada como táctica para la detección proactiva de fallos en el sistema.
- **API Gateway:** Centraliza la autenticación y autorización, proporcionando un punto único de gestión de seguridad.
- **Balanceador de Carga:** Mejora la escalabilidad y disponibilidad del sistema distribuyendo la carga entre múltiples servidores.

### Justificación de las Decisiones

- **Comunicación Síncrona entre Web/Mobile - Gateway - Gestor de Reportes:** Esta decisión se basa en la necesidad de respuestas en tiempo real para los usuarios, con un tiempo de respuesta objetivo de menos de 5 segundos. El **Gateway** también enmascara los mensajes de error del Gestor de Reportes para mejorar la experiencia del usuario.
  
- **Comunicación Asíncrona entre Detección de Excepciones - Cola de Logs - Logs:** Se utiliza comunicación asíncrona para estas interacciones, ya que no se requiere una respuesta inmediata, sino solo el registro de los mensajes en la cola de logs para su posterior procesamiento.

- **Autenticador/Autorizador:** 
  - El **Autenticador** genera tokens de autenticación (JWT) basados en las credenciales de los clientes Web y Mobile.
  - El **Autorizador** valida estos tokens y otorga acceso a recursos según los roles: los usuarios pueden acceder a sus incidencias, los agentes pueden gestionar incidencias, y los clientes pueden ver y generar reportes.

- **Manejo de Excepciones:** A través del manejo de excepciones, el Gateway enmascara los errores provenientes del Gestor de Reportes, mostrando mensajes adecuados al usuario final basados en los códigos de error.

- **Detección de Excepciones:** Permite monitorear y gestionar errores durante la generación de reportes, mejorando la resiliencia del sistema.

- **API Gateway:** Gestiona todas las peticiones desde un punto central, manejando la autenticación y autorización, y redirigiéndolas a los servicios adecuados (Gestión de Clientes, Reportes, Incidencias y Fidelización).

- **Balanceador de Carga:** Asegura que el sistema pueda manejar un mayor volumen de usuarios y tráfico, distribuyendo la carga entre múltiples servidores y manteniendo la operatividad en caso de fallos.