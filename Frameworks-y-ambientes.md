# Herramientas, Frameworks y Ambientes
## Frameworks para Componente Web
## Angular:
Para la aplicación FrontEnd seleccionamos el framework Angular, es un framework de desarrollo web utilizado para crear aplicaciones de una sola página (SPA, por sus siglas en inglés). Es ideal para construir aplicaciones web dinámicas y escalables. 

### ventajas: 
* tiene un enfoque basado en TypeScript, que mejora la mantenibilidad y escalabilidad del código,
* su capacidad para crear interfaces de usuario altamente interactivas mediante componentes modulares.
* ofrece herramientas integradas como enrutamiento y gestión de estado, facilitando el desarrollo de aplicaciones complejas.
### desventajas: 
* curva de aprendizaje pronunciada debido a su complejidad.
* necesidad de mantener actualizadas sus versiones para aprovechar nuevas características y mejoras de rendimiento.

## Python:
Para el desarrollo de los microservicios utilizaremos el lenguaje de programación **python**

Es un lenguaje de programación de alto nivel, conocido por su sintaxis simple y legible, que facilita el desarrollo rápido y eficiente de aplicaciones. Su amplia comunidad y ecosistema de bibliotecas ofrecen soluciones para una variedad de campos, como desarrollo web, ciencia de datos e inteligencia artificial. Python es muy versátil y accesible tanto para principiantes como para desarrolladores experimentados, siendo compatible con múltiples plataformas, lo que permite una mayor portabilidad en los proyectos.

### Ventajas:

* Sintaxis simple y legible: Facilita la escritura y comprensión del código.
* Amplia comunidad y ecosistema de bibliotecas: Ofrece soluciones para una gran variedad de aplicaciones.
* Versatilidad: Se puede usar en muchos campos, desde desarrollo web hasta inteligencia artificial.
* Facilidad de aprendizaje: Ideal tanto para principiantes como para desarrolladores avanzados.
* Soporte multiplataforma: Funciona en diferentes sistemas operativos, facilitando la portabilidad de aplicaciones.

### Desventajas:
* Rendimiento inferior: Python puede ser más lento que otros lenguajes como C++ o Java.
* Gestión de la concurrencia: El Global Interpreter Lock (GIL) puede limitar la ejecución paralela de hilos.
* Consumo de memoria: Python tiende a consumir más memoria, lo que puede ser un problema en entornos con recursos limitados.
* Dependencia de versiones: Las diferencias entre versiones pueden causar incompatibilidades y complicar la migración del código.

## Frameworks para Componente Móvil
## Kotlin:
Kotlin es un lenguaje de programación moderno y conciso, desarrollado por JetBrains, que se ejecuta en la Máquina Virtual de Java (JVM) y es totalmente interoperable con Java. Kotlin es popular en el desarrollo de aplicaciones Android debido a su sintaxis simplificada y sus características de seguridad, como la gestión nativa de nulos, que reduce errores comunes. Su capacidad para integrarse fácilmente con código Java existente lo convierte en una excelente opción para proyectos que buscan modernizarse sin reescribir todo el código base.

### Ventajas:

* Sintaxis concisa y moderna: Permite escribir menos código con mayor legibilidad.
* Interoperabilidad con Java: Se integra fácilmente con proyectos Java existentes, facilitando la adopción gradual.
* Seguridad contra errores comunes: Gestión nativa de nulos que ayuda a prevenir excepciones de puntero nulo.
* Compatibilidad con Android: Kotlin es el lenguaje preferido para el desarrollo de aplicaciones Android, con soporte oficial de Google.
* Facilidad de aprendizaje: Diseñado para ser fácil de entender, especialmente para desarrolladores familiarizados con Java.

### Desventajas:

* Curva de aprendizaje para nuevos desarrolladores: Aunque es fácil para desarrolladores de Java, los nuevos programadores pueden necesitar tiempo para adaptarse.
* Menor comunidad en comparación con Java: Aunque está creciendo, la comunidad de Kotlin aún es más pequeña que la de Java, lo que puede significar menos recursos y bibliotecas.

## Proveedor Cloud
Google Cloud Platform (GCP):

![modelo de despliegue](https://github.com/user-attachments/assets/9491d335-58a3-44a8-865a-2f66456eacbd)


Nuestro modelo de despliegue utiliza una combinación de servicios de Google Cloud Platform para garantizar alta disponibilidad, escalabilidad y seguridad en la entrega de aplicaciones tanto web como móviles. La arquitectura modular permite un desarrollo ágil, con la posibilidad de integrar y escalar los servicios según las necesidades del proyecto.

Servicios GCP que se utilizarán
* API Gateway:
Descripción: Servicio gestionado para crear, implementar y gestionar APIs de manera segura, que facilita la integración y el acceso a los servicios de backend.
Ventajas:
Seguridad mejorada con autenticación y autorización integradas.
Simplificación del enrutamiento y gestión de tráfico API.
Desventajas:
Puede añadir latencia en la comunicación.
Costos adicionales en función del tráfico API.

* Load Balancer:
Descripción: Servicio de equilibrio de carga que distribuye automáticamente el tráfico entrante entre múltiples instancias de backend, garantizando alta disponibilidad y escalabilidad.
Ventajas:
Distribución eficiente de la carga de trabajo.
Mejor tolerancia a fallos.
Desventajas:
Configuración inicial puede ser compleja para entornos grandes.
Costos adicionales por uso.

* Google Cloud SQL:
Descripción: Servicio de bases de datos relacionales totalmente gestionado compatible con MySQL, PostgreSQL y SQL Server.
Ventajas:
Escalabilidad y mantenimiento automatizado.
Soporte para réplicas y recuperación ante desastres.
Desventajas:
Costos pueden aumentar rápidamente con el escalado.
Limitaciones en personalización comparado con bases de datos autogestionadas.

* Compute Engine:
Descripción: Servicio de infraestructura como servicio (IaaS) que permite ejecutar máquinas virtuales en la nube, personalizables con varios tipos de instancias.
Ventajas:
Alto grado de control y personalización.
Amplia gama de opciones de instancias y configuraciones.
Desventajas:
Requiere administración de la infraestructura.
Mayor complejidad en la gestión de escalado comparado con soluciones serverless.

* Aplicación Móvil Android:

Descripción: Aplicación móvil para Android que interactúa con los servicios backend desplegados en GCP.
Ventajas:
Gran alcance de usuarios debido a la popularidad de Android.
Integración sencilla con APIs y servicios en la nube.
Desventajas:
Fragmentación del ecosistema Android puede complicar el desarrollo y pruebas.
Dependencia de Google Play Store para distribución.

# Frameworks para Pruebas
## K6:
Descripción del Framework K6
Para las pruebas de estrés y de carga usaremos el framework K6.

K6 es un framework poderoso y flexible para realizar pruebas de carga y rendimiento, adecuado para equipos de desarrollo que buscan identificar y resolver problemas de escalabilidad y estabilidad en sus aplicaciones. Su fácil integración con procesos de CI/CD y su capacidad para simular altos volúmenes de tráfico lo convierten en una herramienta valiosa para proyectos modernos. Sin embargo, la creación de scripts complejos puede requerir un mayor conocimiento técnico, y puede no ser la mejor opción para pruebas de UI o para aquellos que necesitan integración avanzada con herramientas externas. El costo de recursos computacionales también debe ser considerado al planificar pruebas a gran escala.

Ventajas de K6
* Fácil de Usar:
K6 ofrece una sintaxis simple basada en JavaScript, lo que facilita la escritura de scripts de prueba incluso para desarrolladores con poca experiencia en pruebas de rendimiento.
* Escalabilidad:
Permite simular miles de usuarios concurrentes, proporcionando una visión clara de cómo se comporta una aplicación bajo alta demanda.
* Integración Continua:
Se integra fácilmente con pipelines de CI/CD, permitiendo que las pruebas de rendimiento sean parte del proceso de desarrollo y despliegue continuo.
* Resultados Detallados:
Proporciona métricas y reportes detallados, que ayudan a identificar problemas específicos en la infraestructura o en el código de la aplicación.

Desventajas de K6
* Curva de Aprendizaje:
Aunque K6 tiene una sintaxis simple, la creación de scripts complejos puede requerir un buen conocimiento de JavaScript y las especificidades del protocolo de la aplicación.
* Limitado en Pruebas de UI:
K6 está más orientado a pruebas de carga a nivel de API y protocolo, y no ofrece funcionalidades avanzadas para pruebas de interfaces gráficas de usuario (UI).
* Recursos Computacionales:
Las pruebas de carga intensivas pueden requerir una cantidad significativa de recursos computacionales, lo que puede ser costoso si se realiza a gran escala en entornos de prueba.
* Integración con Herramientas de Análisis Externas:
Aunque K6 genera reportes detallados, la integración con algunas herramientas de análisis externas puede ser limitada o requerir configuraciones adicionales.
Menos Madurez que Herramientas Comerciales:

## Cypress:
Cypress es una herramienta de prueba de front-end de próxima generación creada para la web moderna. Es particularmente útil para la realización de pruebas de extremo a extremo (E2E), permitiendo validar flujos completos dentro de la aplicación de manera rápida y confiable. Cypress es conocido por su fácil configuración, su capacidad para depurar pruebas y su integración directa con aplicaciones basadas en JavaScript.

## Mobile Espresso:
Espresso es un framework de prueba para aplicaciones móviles desarrollado por Google y diseñado específicamente para Android. Forma parte del conjunto de herramientas de Android Testing Support Library (ATSL). Espresso permite la automatización de pruebas de interfaz de usuario (UI) y facilita la escritura de pruebas robustas y eficientes mediante una API sencilla y fluida.

## Ventajas:
* Sincronización Automática: Espresso maneja automáticamente la sincronización de las pruebas con los cambios en la interfaz de usuario, evitando problemas relacionados con tiempos de espera y mejorando la estabilidad de las pruebas.

* API Fluida y Expresiva: La API de Espresso es intuitiva y permite escribir pruebas de manera fluida y concisa, facilitando su mantenimiento y comprensión.

* Facilidad de Uso: Las pruebas se pueden escribir de forma declarativa y sin necesidad de manipular hilos o realizar esperas explícitas, simplificando el proceso de prueba.

* Integración con Herramientas de Desarrollo: La integración con Android Studio y Gradle permite una experiencia de prueba más fluida y eficiente dentro del ecosistema Android.

* Amplio Soporte de Interacción con UI: Ofrece un conjunto completo de herramientas para interactuar con diversos elementos de la interfaz de usuario, como botones, textos y listas.

* Soporte para Pruebas en Diferentes Dispositivos: Permite la ejecución de pruebas en diferentes dispositivos y emuladores, ayudando a asegurar la compatibilidad en diversas configuraciones de hardware.

## Desventajas:
* Limitado a Android: Espresso está diseñado exclusivamente para pruebas en aplicaciones Android, por lo que no es adecuado para aplicaciones multiplataforma o iOS.

* Curva de Aprendizaje Inicial: Aunque la API es poderosa, puede tener una curva de aprendizaje para desarrolladores que no están familiarizados con los conceptos de pruebas automatizadas en Android.

* Dependencia del Emulador o Dispositivo Real: La ejecución de pruebas puede verse afectada por el rendimiento del emulador o dispositivo real, lo que puede llevar a resultados inconsistentes en diferentes entornos.

* Manejo de Condiciones Especiales: Puede ser complicado manejar casos especiales como animaciones complejas o transiciones de pantalla, lo que puede requerir soluciones adicionales o esperas personalizadas.

* Configuración Adicional: En algunos casos, la configuración y el entorno de pruebas pueden requerir ajustes adicionales para adaptarse a diferentes versiones de Android o configuraciones de dispositivo.

* Pruebas de UI en Aplicaciones Complejas: En aplicaciones con interfaces de usuario muy dinámicas o complejas, las pruebas pueden requerir una lógica adicional para manejar adecuadamente las interacciones y verificaciones.
