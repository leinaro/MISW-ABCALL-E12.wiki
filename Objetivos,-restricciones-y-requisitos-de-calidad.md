# Objetivos, restricciones y requisitos de 

## Objetivos

- **Objetivo 1:** Posicionar a ABCall como un líder en el segmento de pequeñas y medianas empresas que necesitan servicios de atención al cliente y no cuentan con la infraestructura necesaria.

- **Objetivo 2:** ABCall busca diferenciarse de las empresas tradicionales de servicios de atención al cliente al integrar soluciones innovadoras basadas en inteligencia artificial y aprendizaje automático. Estas soluciones no solo automatizarán el proceso de resolución de incidentes, sino que también permitirán ofrecer respuestas y recomendaciones personalizadas en tiempo real a los usuarios, mejorando significativamente la experiencia del cliente y optimizando el flujo de trabajo dentro de las empresas. 

## Restricciones de negocio

- **Restricción 1:** El proyecto debe ser desarrollado y entregado en un plazo máximo de 16 semanas, donde las primeras 8 semanas estarán dedicadas al diseño de la arquitectura y las siguientes 8 semanas al desarrollo de la primera versión funcional.

- **Restricción 2:** El presupuesto disponible es limitado, permitiendo solo un equipo de 4 personas para arquitectura durante las primeras 8 semanas y un equipo de desarrollo de 4 personas durante las últimas 8 semanas.


## Restricciones de tecnología

- **Restricción 1:** La solución debe ser desplegada en la nube, garantizando la escalabilidad y alta disponibilidad del sistema.

- **Restricción 2:** La integración de la aplicación debe ser realizada mediante APIs REST o GraphQL, asegurando la actualización en tiempo real de la información crítica como el portafolio de productos y datos de usuarios.

- Python con flask
- Angular 
- Typescript
- Kotlin
- PostgreSQL
- Docker


## Requisitos de calidad

- **Requisito 1:** La solución debe garantizar una latencia mínima en la carga de datos, con tiempos de respuesta inferiores a 1.5 segundos para cargar la información de un usuario en el sistema.

- **Requisito 2:** El sistema debe ofrecer una disponibilidad del 99.9%, asegurando un servicio 24/7 durante todo el año.

- **Requisito 3:** La información almacenada debe mantener altos estándares de confidencialidad e integridad, con mecanismos que aseguren la protección y autenticidad de los datos.

- **Requisito 4:** El sistema a diseñar debe estar en capacidad de manejar 100 llamadas entrantes por minuto. Sin embargo, debe estar en capacidad de atender hasta 500 llamadas por minuto.


## Backlog de arquitectura

| HU | Atributo de calidad |   Descripción                                                        |
| -- | ----------------    | -------------------------------------------------------------------- |
| 1  | Latencia       | Como operador del call center, cuando esté atendiendo una llamada de un cliente dado que el sistema opera normalmente, quiero que al ingresar el número de identificación del cliente, toda su información relevante aparezca en pantalla para poder atenderlo adecuadamente. Esto debe suceder en menos de 1.5 segundos |
| 2  | Latencia       | Como usuario, cuando esté consultando el estado de un incidente a través de la aplicación móvil dado que el sistema opera normalmente, quiero recibir una actualización inmediata sobre el progreso del incidente para saber si se ha resuelto o sigue pendiente. Esto debe suceder en menos de 2 segundos |
| 3  | Escalabilidad | Como administrador del sistema, cuando haya alta demanda dado que el sistema opera normalmente, quiero que el sistema escale automáticamente para manejar un aumento en el número de llamadas entrantes sin afectar el rendimiento. Esto debe suceder hasta con 500 llamadas en simultaneo |
| 4  | Disponibilidad | Como usuario empresarial, cuando necesite realizar operaciones críticas dado que el sistema opera normalmente, quiero que el sistema mantenga su disponibilidad sin interrupciones. Esto debe suceder 7x24x365 |
| 5 | Integridad  | Como usuario empresarial, cuando esté subiendo información confidencial de mis clientes a la plataforma dado que el sistema opera normalmente, quiero que se encripten los datos durante el proceso de almacenamiento. Esto debe suceder 7x24x365 |
| 6 | Integridad  | Como gestor de atención al cliente, cuando esté actualizando la información de un incidente dado que el sistema opera normalmente, quiero que el sistema asegure que los datos se guarden correctamente sin pérdida de información. Esto debe suceder 7x24x365 |
| 7 | Latencia | Como cliente de ABCall, cuando consulte el detalle de mi facturación dado que el sistema opera normalmente, quiero poder acceder a la información de cuánto adeudo y los cargos realizados. Esto debe suceder en menos de 2 segundos |
| 8 | Confidencialidad | Como cliente de ABCall, cuando genere algún reporte dado que el sistema opera normalmente, no quiero que los usuarios puedan ver los reportes. Esto debe suceder el 100% de las veces |
| 9 | Facilidad de integracion | Como cliente de ABCall, esté integrando nuevos servicios o funcionalidades dado que el sistema opera normalmente, que la arquitectura permita la integración de nuevos servicios mediante APIs REST. Esto debe suceder sin necesidad de modificar la estructura central de la aplicación, garantizando una integración rápida y sin errores |
