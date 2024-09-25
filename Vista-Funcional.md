## Introducción
Este documento presenta una vista funcional detallada de los componentes arquitectónicos y las decisiones de diseño adoptadas para el sistema ABCall.

## Vista de Componentes


| **Proyecto** | ABCall | **ID** | VF-001 | **Elaboración** | Grupo 12 |
|--|--|--|--|--|--|
| Versión 2 | 2.0 | Vista | Componentes | **Modelo** | Funcional |

### Convención
![image](https://github.com/user-attachments/assets/967e8651-8a9a-4df6-b137-345c7854fc6d)

### Diagrama
![components proyecto1-semana 6](https://github.com/user-attachments/assets/4f32f056-a6f3-4b90-a1ae-ba185d7a4692)

## Razonamiento

### Estilo Arquitectónico

La solución está basada en una arquitectura de microservicios desplegada en contenedores y gestionada mediante Kubernetes. Este enfoque permite que cada funcionalidad de la aplicación esté separada en servicios independientes, lo que facilita el desarrollo, despliegue y escalabilidad. Los contenedores proporcionan un entorno consistente y controlado para cada microservicio, mientras que Kubernetes automatiza el despliegue, el escalado y la recuperación ante fallos, asegurando la disponibilidad continua de los servicios y adaptabilidad a las necesidades cambiantes del negocio.

### Tácticas de Arquitectura

1. El **control de acceso**, implementado mediante los componentes de Autenticador y Autorizador, mejora significativamente la **seguridad** del sistema al gestionar la autenticación y autorización de usuarios, asegurando que solo usuarios autorizados accedan a los recursos según sus roles. Esta táctica es clave para garantizar la confidencialidad y la integridad de los datos, alineándose con los requisitos de seguridad de la HU [ABCALL-36](https://uniandes-team-12-abcall.atlassian.net/browse/ABCALL-36), que trata sobre la autorización en la generación de reportes.

![image](https://github.com/user-attachments/assets/8974c748-4d32-4d54-ab52-60008001ee0f)


El **API Gateway** mejora tanto la **seguridad** como el **rendimiento** del sistema al centralizar la autenticación, autorización y otras políticas de seguridad. Además, optimiza las solicitudes dirigidas a los microservicios mediante técnicas como caching y balanceo de carga, lo que no solo refuerza la protección de los recursos sino que también mejora la eficiencia en la gestión de peticiones.

El **balanceador de carga** es esencial para incrementar la **disponibilidad** y **escalabilidad** del sistema, distribuyendo de manera eficiente el tráfico entrante entre múltiples instancias de microservicios. Esto asegura que el sistema pueda manejar altos volúmenes de solicitudes y continuar funcionando de manera efectiva incluso si una o más instancias fallan, mejorando la robustez y la capacidad de respuesta del sistema bajo condiciones de alta demanda.


### Patrones Utilizados

- **Autenticador/Autorizador:** Implementa autenticación y autorización, gestionando tokens (JWT) para validar el acceso según los roles de usuario.
- **Manejo de Excepciones:** Facilita la recuperación ante errores y enmascara mensajes de error para una mejor experiencia del usuario.
- **Detección de Excepciones:** Monitorea y detecta fallos en la generación de reportes, permitiendo un manejo adecuado de errores.
- **API Gateway:** Actúa como punto de entrada para todas las peticiones, gestionando la autenticación y redirigiéndolas a los servicios correspondientes.
- **Balanceador de Carga:** Distribuye el tráfico de usuarios y solicitudes para optimizar el uso de los recursos y asegurar la disponibilidad.

### Justificación de las Decisiones

- **Comunicación Síncrona entre Web/Mobile - Gateway - Gestor de Reportes:** Esta decisión se basa en la necesidad de respuestas en tiempo real para los usuarios, con un tiempo de respuesta objetivo de menos de 5 segundos. El **Gateway** también enmascara los mensajes de error del Gestor de Reportes para mejorar la experiencia del usuario.
  
- **Comunicación Asíncrona entre Detección de Excepciones - Cola de Logs - Logs:** Se utiliza comunicación asíncrona para estas interacciones, ya que no se requiere una respuesta inmediata, sino solo el registro de los mensajes en la cola de logs para su posterior procesamiento.

- **Autenticador/Autorizador:** 
  - El **Autenticador** genera tokens de autenticación (JWT) basados en las credenciales de los clientes Web y Mobile.
  - El **Autorizador** valida estos tokens y otorga acceso a recursos según los roles: los usuarios pueden acceder a sus incidencias, los agentes pueden gestionar incidencias, y los clientes pueden ver y generar reportes.

  - **Identificar actores** : permite identificar la fuente de cualquier entrada externa al sistema, ya sean usuarios o maquinas remotas. estamos identificando al usuario capturando información de la máquina desde la que se conecta, los incidentes en los que ha trabajado y sus acciones para garantizar que las entradas provengan de fuentes legítimas, reduciendo el riesgo de acceso no autorizado.

  - **restringir Login** en donde restringimos los intentos de inicio de sesión para mitigar posibles ataques al limitar el acceso después de varios intentos fallidos, tras varios intentos fallidos, el sistema bloquee temporalmente el acceso desde la misma fuente. Para equilibrar la seguridad y la experiencia del usuario, tambien diseñamos alternativas para que se permita a los usuarios legítimos recuperar el acceso.

- **API Gateway:** Gestiona todas las peticiones desde un punto central, manejando la autenticación y autorización, y redirigiéndolas a los servicios adecuados (Gestión de Clientes, Reportes, Incidencias y Fidelización).

- **Balanceador de Carga:** Asegura que el sistema pueda manejar un mayor volumen de usuarios y tráfico, distribuyendo la carga entre múltiples servidores y manteniendo la operatividad en caso de fallos.