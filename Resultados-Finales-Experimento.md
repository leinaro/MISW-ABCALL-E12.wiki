# Resultados Finales Experimento


## 1) Diagrama de implementación del experimento
<img width="1236" alt="image" src="https://github.com/user-attachments/assets/90f1fd88-4030-4c30-aca6-388088d2b3bd">

## 2) Despliegue.

[Pasos despliegue](https://github.com/leinaro/MISW-ABCALL-E12/blob/main/backend/deployment/README.md)

## Diseño y Ejecución de Pruebas.

> 1. [Caso de prueba 1 (login y pregunta de verificación)](https://github.com/leinaro/MISW-ABCALL-E12/wiki/Resultados-Experimento-3#1-agente-hace-login-obtiene-pregunta-de-verificaci%C3%B3n-y-responde-correctamente-a-la-pregunta-de-verificaci%C3%B3n)
> 2. [Caso de prueba 2 (Login respuesta incorrecta)](https://github.com/leinaro/MISW-ABCALL-E12/wiki/Resultados-Experimento-3#2-agente-hace-login-obtiene-pregunta-de-verificaci%C3%B3n-y-env%C3%ADa-respuesta-incorrecta-a-la-pregunta-de-verificaci%C3%B3n)
> 3. [Caso de prueba 3 (Expira verification ID)](https://github.com/leinaro/MISW-ABCALL-E12/wiki/Resultados-Experimento-3#2-agente-hace-login-obtiene-pregunta-de-verificaci%C3%B3n-y-env%C3%ADa-respuesta-incorrecta-a-la-pregunta-de-verificaci%C3%B3n)
> 4. [Caso de prueba 4 (Crear Agente email existente)](https://github.com/leinaro/MISW-ABCALL-E12/wiki/Caso-de-prueba-4)
> 5. [Caso de prueba 5 (Pregunta de seguridad para Aministrador)](https://github.com/leinaro/MISW-ABCALL-E12/wiki/Caso-de-prueba-5)
> 6. [Caso de prueba 6 (Agente bloqueo - Admin desbloqueo)](https://github.com/leinaro/MISW-ABCALL-E12/wiki/Caso-de-prueba-6)
> 7. [Caso de prueba 7 (Reset Agente by Admin)](https://github.com/leinaro/MISW-ABCALL-E12/wiki/Caso-de-prueba-7)


##  conclusiones y Justificación de las decisiones de diseño frente a los ASR

### Resultados obtenidos:

El experimento mostró que la implementación de las tácticas de identificación de actores y restricción de login en el sistema de ABCall incrementa significativamente la seguridad, al dificultar la suplantación de agentes. Durante la ejecución de siete casos de prueba, se observó que estas medidas son efectivas, desde el acceso satisfactorio en escenarios normales (happy path) hasta el bloqueo de cuentas por respuestas incorrectas a preguntas de seguridad personalizadas. La integración del modelo de IA generativa permitió la creación automática de preguntas que reforzaron la autenticidad del acceso.

### Ventajas:

Mayor seguridad: Las tácticas de identificación y restricción de login, junto con el uso de IA generativa, aumentaron considerablemente la protección frente a suplantaciones.
Automatización y personalización: La IA generativa facilita la creación dinámica de preguntas personalizadas, lo que dificulta el acceso no autorizado sin requerir intervención humana directa.
Eficiencia: Las preguntas de seguridad fueron generadas de manera rápida y adaptadas a cada agente, mejorando el proceso de autenticación sin retrasar las operaciones.

### Desventajas:

Dependencia en la precisión del prompt: Se necesita definir con exactitud los datos para generar las preguntas de seguridad. Durante el experimento, hubo casos en los que se formularon preguntas cuya respuesta no estaba registrada en el sistema, lo que afectó la efectividad.
Posible complejidad en la implementación: Ajustar el modelo de IA para operar exclusivamente dentro de un conjunto de datos bien definido puede requerir un esfuerzo adicional en términos de diseño y configuración del sistema.

### Cumplimiento de las hipótesis de diseño:

El experimento confirmó que las tácticas de identificación de actores y restricción de login, apoyadas por un modelo de IA generativa, pueden asegurar que los agentes de ABCall no sean suplantados, cumpliendo así con las hipótesis de diseño planteadas inicialmente. Las pruebas demostraron que la combinación de estas medidas proporciona un nivel robusto de protección frente a accesos no autorizados.




