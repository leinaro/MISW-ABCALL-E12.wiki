# Análisis de resultados

Casos de uso:

## 1) Agente hace login, obtiene pregunta de verificación y responde correctamente a la pregunta de verificación.

### se realiza login con usuario y contraseña.
el componente APIGateway responde con un ID y la pregunta de seguridad
![Login200VerificationId_securityQuestion](https://github.com/user-attachments/assets/e17a774c-07ad-4f8c-a7a4-7e1292e724f9)

### Al contestar correctamente la pregunta de seguridad, se obtiene el token de acceso.
![Login Succesfull](https://github.com/user-attachments/assets/b16f716c-9b86-48a7-891f-498e99cfd194)

## 2) Agente hace login, obtiene pregunta de verificación y envía respuesta incorrecta a la pregunta de verificación.
### Al responder de manera incorrecta la pregunta de seguridad, el sistema no genera token de seguridad.
![PreguntaSeguridadIncorrectaNoAUTH](https://github.com/user-attachments/assets/2cfeef44-3013-48fc-812b-58f4360b9b29)

## 3) Agente hace login, obtiene pregunta de verificación y envía respuesta incorrecta y luego intenta responder nuevamente con la respuesta correcta.
### al intentar responder correctamente con el mismo id de pregunta después de haber fallado la respuesta, el id de verificación habrá expirado.
![IntentoVerificationExpired](https://github.com/user-attachments/assets/e546105c-f515-4cfd-95be-2a98c31f5278)


