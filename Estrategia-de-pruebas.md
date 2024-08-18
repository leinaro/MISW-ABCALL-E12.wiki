# Estrategia de Pruebas 

## 1. Aplicación Bajo Pruebas 

 

1.1 Nombre Aplicación: **ABCall**  

1.2 Versión: 1.0 

1.3 Descripción:  

La aplicación de ABCall es una plataforma integral de gestión de servicios de atención al cliente, diseñada para pequeñas y medianas empresas que buscan tercerizar los centros de atención de quejas y reclamos (PQR). 
La aplicación permite manejar llamadas entrantes y salientes, permite realizar tareas de aprendizaje automático e inteligencia artificial generativa. Ofrece a los clientes de ABCall la posibilidad de configurar los flujos de trabajo, gestionar incidentes (PQR), y acceder a monitoreo y realizar análisis predictivos en tiempo real. 
La aplicación permite manejar grandes volúmenes de interacciones, garantizando seguridad y alta disponibilidad, soporta múltiples canales de comunicación, como llamadas telefónicas, chatbot y correo electrónico. 

## 1.4 Funcionalidades Core: 

Gestión de clientes y planes 

Registro de Clientes de ABCall 

Crear formulario de registro 

Implementar sistema de autenticación 

Selección de plan de servicio. 

Mostrar todos los planes disponibles en ABCall 

Almacenar la selección del plan de servicio 

Permitir configuración de textos de saludo (guion) y cierre que el gestor de llamadas utilizará 

Permitir configuración vista 360 del cliente 

Gestión de perfil de cliente. 

Permitir edición de información personal del cliente 

Diseñar interfaz de perfil de usuario 

Automatización del escalamiento de incidentes 

Configuración de reglas de escalamiento 

Automatizar el proceso de escalamiento 

Enviar notificaciones sobre escalamiento 

Generación de reportes y análisis predictivo 

sistema de generación de reportes 

Permitir descarga de reportes en diversos formatos 

Integrar análisis predictivo en los reportes 

Gestión y monitoreo de incidentes	 

Gestión de incidentes 

Mostrar formulario multicanal de registro de incidente 

Almacenamiento centralizado de incidentes 

Notificar al usuario tras el registro de un incidente 

Autenticación de usuario en app móvil 

Chatbot 

chatbot en la app móvil 

respuestas automáticas de chatbot 

Permitir registro de incidentes a través del chatbot 

Consulta de estado de incidentes 

Mostrar estado de incidentes en tiempo real. 

actualizaciones automáticas del estado. 

Permitir notificaciones push sobre cambios en el estado 

Actualización de datos personales 

Mostrar interfaz de actualización de datos en la app. 

Sincronizar cambios con el sistema centralizado. 

Confirmar cambios al usuario 

Acceso a Información y Reportes en Tiempo Real 

Tableros de control APP	 

Implementar tableros adaptados para móvil 

Actualización en tiempo real 

Permitir personalización de la información del tablero 

Visualización de informes 

Generación de informes en la app 

Descarga y visualización de informes 

Notificaciones push 

Sistema de notificaciones push 

Notificaciones con el estado de incidentes y generación de informes 

Personalización de notificaciones en la app 

Integración de IA Generativa 

Uso de IA generativa para respuestas automatizadas 

Sistema de retroalimentación del usuario para mejorar la IA. 

Configuración de la IA para proporcionar respuestas contextuales 

	 

1.5 Diagrama de Arquitectura: 



 Contexto de la estrategia de pruebas 

 

Objetivos: 

Diseñar las pruebas de sistema e integración, de extremo a extremo y escenarios de validación de datos, usando las técnicas, manual y automatizadas, adicionalmente se quiere reportar al menos 10 incidencias detectadas en la aplicación ABCall, durante las ocho (8) semanas de pruebas.    

Key result 2.1.1 
Desarrollar pruebas unitarias durante el desarrollo, que cubran mínimo el 80% del código de la aplicación web y móvil de ABCall. 

Key result 2.1.2 
Implementar pruebas de regresión visual en la aplicación móvil para las pantallas de reportes. 

Key result 2.1.3 

Diseñar e implementar pruebas de sistema, integración y aceptación para la funcionalidad Gestion y monitoreo de incidentes, 

Key result 2.1.4 

Diseñar, implementar pruebas de sistema, integración y aceptación para la funcionalidad registro de clientes de ABCall, 

Key result 2.1.5 
Incluir en el diseño y ejecución de todas las pruebas de aceptación, escenarios de validación de datos con generación de datos apriori. 

Key result 2.1.6 
Reportar en Jira mínimo 10 bugs con la realización y ejecución de las pruebas durante las ocho (8) semanas, sobre las funcionalidades definidas.  

Key result 2.1.7 

Diseñar y ejecutar pruebas de carga en la funcionalidad de Gestión y monitoreo de incidentes, para asegurar que la latencia de la aplicación se mantiene dentro de los límites establecidos en los requisitos de calidad. 

Key result 2.1.8 

Evaluar la capacidad del sistema para manejar cargas inesperadas con la implementación de pruebas de estrés en la funcionalidad de Gestión y monitoreo de incidentes. 

Key result 2.1.9 

Automatizar ejecución de pruebas unitarias durante el proceso de desarrollo. 

Key result 2.1.10 

Diseñar y Ejecutar pruebas de sistema para la funcionalidad interacción del usuario a través de la App móvil. 

 

 

Duración de la iteración de pruebas:  

 

Se definió la duración del plan de pruebas de ocho (8) semanas, la distribución de horas se puede ver en detalle en la sección de distribución de esfuerzo. 

 

 

Presupuesto de pruebas: 

 

Se acordó con el gerente de ABCall que se asignará a cuatro (4) desarrolladores senior con disponibilidad de cuarenta (48) horas semanales durante ocho (8) semanas. A continuación, se especifica cómo se emplearán eso recursos: 

 

 

Recursos Humanos 

Tendremos cuatro (4) Ingenieros senior full stack con experiencia en desarrollo, diseño y automatización de pruebas, habilidades en python, kotlin, typescript, angular, android, aws, y con experiencia en manejo de herramientas como K6, JMeter, Cypress, pruebas de regresión visual, técnicas de generación de datos, proveedor cloud con disponibilidad de 8 horas diarias, durante 8 semanas para un total de 320 horas. 

 

Recursos Computacionales 

Estaciones de Trabajo 

Hardware: 

Procesador: Apple M2 o Intel Core i7/i9 o AMD Ryzen 7/9 (mínimo 6-8 núcleos). 

Memoria RAM: 16 GB. 

Almacenamiento: SSD de 1 TB. 

Sistema Operativo: Cada desarrollador puede elegir según sus preferencias (Windows, macOS, o Linux), siempre que sea compatible con las herramientas de desarrollo utilizadas. 

Infraestructura de Desarrollo 

Servidores Locales/Remotos para Desarrollo: 

Cloud Infrastructure: AWS, Azure, o Google Cloud. 

Instancias de Desarrollo: 1-2 instancias EC2 (o equivalente). 

Uso: Despliegue de entornos de desarrollo y pruebas automatizadas (CI/CD). 

Base de Datos: 

RDS o equivalente: Servicio de base de datos administrado en la nube (PostgreSQL). 

Recursos: 4-8 vCPUs, 16-32 GB RAM, 100-200 GB SSD. 

Backup & Recovery: Planificar backups automáticos diarios. 

3. Recursos para Pruebas y CI/CD 

CI/CD Pipeline: 

Jenkins/GitLab CI/CircleCI: Configurar pipelines para pruebas automatizadas y despliegues continuos. 

Agentes de CI: Al menos 2-3 máquinas virtuales/instancias dedicadas para ejecutar pruebas: 

vCPUs: 4-8 

RAM: 16-32 GB 

Almacenamiento: 50-100 GB SSD por agente. 

 

Recursos Económicos para la contratación de servicios/personal: 

Se usarán los conocimientos de cuatro (4) ingenieros full stack senior durante ocho (8) semanas (dos meses), con un costo promedio de 10 dólares la hora según el siguiente sitio web (https://www.glassdoor.es/Sueldos/colombia-fullstack-developer-sueldo-SRCH_IL.0,8_IN54_KO9,28.htm) para un valor aproximado de $3840. 



## 2.4 TNT (Técnicas, Niveles y Tipos) de pruebas: 


## 2.5 Distribución de Esfuerzo 

Se busca seguir la estrategia de distribución de esfuerzo, pirámide de automatización propuesta por Alister scott en donde: 

 

Se asignarán 250 horas para la configuración de pruebas unitarias y la implementación de pipelines de CI/CD. Los desarrolladores integrarán estas pruebas como parte de su trabajo, y un ingeniero senior aportará 16 horas adicionales para configurar el pipeline, que ejecutará automáticamente las pruebas unitarias tras cada push en el repositorio. 

 

Para el diseño y automatización de pruebas de sistema, integración y aceptación, se destinarán 58 horas. Los ingenieros senior dedicarán estas horas a crear escenarios de prueba, incluyendo la validación de campos con datos apriori. 

 

Además, se emplearán 58 horas en el diseño y la implementación de pruebas de regresión visual para las funcionalidades core de la aplicación móvil. 

 

Se dedicarán 39 horas a pruebas end to end manuales. para todas las funcionalidades core. 

 

Mensualmente, los desarrolladores senior tendrán 640 horas dedicadas a su trabajo, con 640 horas destinadas a la ejecución de pipelines de los desarrolladores. Durante la primera semana, se requerirán 216 horas adicionales para ejecutar las pruebas de rendimiento en la infraestructura de cloud. 

 

Estos esfuerzos corresponden al 65% del tiempo total dedicado a pruebas unitarias y CI/CD, 15% al diseño y automatización de pruebas de sistema, integración y aceptación, 15% a las pruebas de regresión visual, y 5% a pruebas end to end manuales. 





