## Modelo de informacion
### Modelo de dominio
![Modelo de Dominio](https://github.com/user-attachments/assets/146a12b3-8cd8-42a9-9a3d-124f2ee9f892)


#### Flujo de informacion
![Flujo informacion](https://github.com/user-attachments/assets/4c5e0f9b-e26e-4e1a-8506-a87bcdea4448)


## Razonamiento

### Estilo utilizado

El estilo arquitectónico principal es una arquitectura de microservicios desplegada en contenedores y orquestada con Kubernetes. Este enfoque permite que cada funcionalidad de la aplicación esté separada en servicios independientes, lo que facilita su desarrollo, despliegue y escalabilidad. Los contenedores aseguran que cada microservicio tenga un entorno consistente y controlado, mientras que Kubernetes gestiona automáticamente el despliegue, el escalado y la recuperación de fallos, garantizando que los servicios estén siempre disponibles y que el sistema pueda adaptarse a las necesidades cambiantes del negocio.

### Tacticas utilizadas

- **Alta disponibilidad:** Se han utilizado múltiples zonas dentro de la misma región, lo que permite la replicación de los servicios entre zonas para asegurar la disponibilidad ante fallas de hardware o problemas específicos de una zona.

- **Escalamiento Horizontal:** Esta táctica se emplea para manejar la carga de trabajo a través de la creación de múltiples réplicas de Pods, lo que permite distribuir la carga y mejorar la latencia del sistema.

- **Redundancia Activa:** Los Pods que alojan los servicios críticos están replicados en ambas zonas (Zona A y Zona B). Esta redundancia asegura que, si un Pod falla, el otro puede tomar su lugar sin interrumpir el servicio

- **Táctica de Retiro de la Operación:** Se implementa el retiro de la operación de Pods defectuosos para su reinicio o restauración, asegurando que solo las instancias operativas manejen el tráfico.

### Patrones utilizados

- **API Gateway:** El API Gateway centraliza todas las solicitudes a los microservicios, gestionando el tráfico, seguridad y autenticación en un solo punto. Simplifica la comunicación entre los clientes y los microservicios, mejorando la eficiencia y seguridad del sistema.

- **Persistencia Segura de Datos:** Al utilizar bases de datos independientes por zona, se mantiene la integridad de los datos, asegurando que cada zona maneje sus propias transacciones sin interferencias, lo que también mejora la disponibilidad al evitar puntos únicos de fallo.

- **Descomposición por Subdominio:** divide el sistema en microservicios basados en áreas funcionales específicas o subdominios del negocio. Esto permite que cada microservicio se enfoque en una tarea concreta, manteniendo una separación clara de responsabilidades, lo que facilita el desarrollo, despliegue y escalabilidad de cada componente de manera independiente.

### Razonamiento

Las decisiones de diseño se han tomado con el objetivo claro de maximizar la disponibilidad, minimizar la latencia, asegurar la integridad y confidencialidad de los datos, y garantizar la escalabilidad y facilidad de integración:

- **Disponibilidad:** La redundancia en servicios críticos y la segmentación en zonas aseguran que el sistema permanezca operativo incluso ante fallos en alguno de sus componentes. Esto es clave para mantener el servicio siempre disponible.

- **Latencia:** La distribución en diferentes zonas geográficas o lógicas permite que las solicitudes se manejen en el entorno más cercano al origen, reduciendo así la latencia y mejorando la respuesta del sistema.

- **Integridad:** La decisión de separar las bases de datos por zona mejora la integridad, ya que cada zona maneja sus propios datos de manera consistente, reduciendo el riesgo de conflictos o inconsistencias.

- **Confidencialidad:** La segmentación y manejo independiente de los datos en cada zona, junto con el control centralizado a través del API Gateway, refuerza la confidencialidad, asegurando que solo los usuarios autorizados puedan acceder a los datos sensibles.

- **Escalabilidad:** Con Kubernetes, el sistema puede escalar de manera dinámica, añadiendo más pods cuando la demanda lo requiera, lo que asegura que el sistema pueda crecer sin comprometer la disponibilidad o la latencia.

- **Facilidad de Integración:** El uso de microservicios y un API Gateway facilita la integración con otros sistemas o servicios, permitiendo que nuevas funcionalidades se añadan de manera modular sin afectar al resto de la arquitectura.