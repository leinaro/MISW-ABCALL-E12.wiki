## Vista de componentes

## Razonamiento

### Estilo utilizado

El estilo arquitectónico principal es una arquitectura de microservicios desplegada en contenedores y orquestada con Kubernetes. Este enfoque permite que cada funcionalidad de la aplicación esté separada en servicios independientes, lo que facilita su desarrollo, despliegue y escalabilidad. Los contenedores aseguran que cada microservicio tenga un entorno consistente y controlado, mientras que Kubernetes gestiona automáticamente el despliegue, el escalado y la recuperación de fallos, garantizando que los servicios estén siempre disponibles y que el sistema pueda adaptarse a las necesidades cambiantes del negocio.

### Tacticas de arquitectura

• API Gateway
• Balanceador de carga
• Identificación basada en certificados(Certificador)
• Control de acceso (Autenticador)

### Patrones utilizados

- **Api Gateway:**  usamos  un  **Api  Gateway**  como  táctica  de **seguridad** para  concentrar  en  un  solo  punto  el  manejo  de  la autenticación y autorización. 
- **Authenticator/Authorizator:** Agregamos el componente Autorizador y Autenticador como tácticas para Autenticar actores y Autorizar actores. El componente Autenticador se encarga de identificar a los clientes Mobile y Web generando tokens de autenticación(JWT) basados en sus credenciales.
El componente Autorizador valida el token de autenticación y según el rol del cliente le da acceso a ciertos recursos, en el caso de los candidatos, pueden acceder a las ofertas a las que han aplicado y en el caso de las empresas cliente, pueden crear ofertas para un proyecto que incluya vacantes y habilidades requeridas.
- **Load Balancer:** Usamos un **balanceador de carga** para mejorar la **escalabilidad** y **disponiblidad** del sistema, permite que la aplicación maneje más usuarios o más tráfico al distribuir la carga entre varios servidores y ayuda a asegurar que el sistema siga funcionando incluso si uno o más servidores fallan, redirigiendo el tráfico a otros servidores.

### Razonamiento desiciones tomadas

- **Api Gateway:**  El **api gateway** se encargará  
- **Authenticator/Authorizator:** Agregamos el componente Autorizador y Autenticador como tácticas para Autenticar actores y Autorizar actores. El componente Autenticador se encarga de identificar a los clientes Mobile y Web generando tokens de autenticación(JWT) basados en sus credenciales.
El componente Autorizador valida el token de autenticación y según el rol del cliente le da acceso a ciertos recursos, en el caso de los candidatos, pueden acceder a las ofertas a las que han aplicado y en el caso de las empresas cliente, pueden crear ofertas para un proyecto que incluya vacantes y habilidades requeridas.
 
- **Load Balancer:** Usamos un **balanceador de carga** para mejorar la **escalabilidad** y **disponiblidad** del sistema, permite que la aplicación maneje más usuarios o más tráfico al distribuir la carga entre varios servidores y ayuda a asegurar que el sistema siga funcionando incluso si uno o más servidores fallan, redirigiendo el tráfico a otros servidores.




