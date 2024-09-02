# Experimento 2 Disponibilidad

## Titulo del experimento
Enmascarar error al enviar respuesta por error de autorización.

## Propósito del experimento
Determinar si con la táctica de **exception handling** implementada en el
componente Monitor dentro del API Gateway se puede enmascarar el error y notificarle al usuario en menos de 5 segundos el 100% de las veces. 

## Resultados esperados
El componenete Monitor dentro del API Gateway recibe los mensajes de error de la aplicación, enmascara el mensaje y responde al cliente.

## Recursos requeridos 
Python + Flask, SQLite, Docker, Servidor local, Repositorio remoto en github

## Esfuerzo total invertido
8 horas por persona (2 desarrolladores) dando un total de 16 horas

## Hipótesis de diseño
| hipotesis | |
|---|---|
|Punto de sensibilidad | componenete de Monitoreo dentro de API Gateway.|
|Historia de arquitectura asociada| |
Nivel de incertidumbre| Medio|

## Estilos de Arquitectura 

| Estilos de Arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece) |
|---|---|
| Microservicios | Favorece: <br> - Procesamiento independiente: favorece el retiro de la operación. <br> - Tecnología heterogénea: se pueden desplegar servicios en diferentes tecnologías. <br> Desfavorece: <br> - Complejidad de desarrollo: se deben desarrollar funcionalidades por aparte y su orquestación y coreografía son más complejas. <br> - Complejidad operacional: mantener los ambientes es más complejo. |


## Resultados Obtenidos