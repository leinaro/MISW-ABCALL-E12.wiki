# Experimento 3 Escalabilidad

## Titulo del experimento
Escalamiento de pods en componente GEstion de incidencias

## Propósito del experimento
Determinar si con la táctica de autenticación a través de tokens de seguridad (JWT) implementada junto con el componente Gateway se puede dar acceso a un cliente de ABCall para que solo cuando el cliente está autorizado, tenga acceso a los servicios.

## Resultados esperados
El componente autorizador y autenticador debe permitir el acceso a los servicios de ABCall solo si la autenticación se completó satisfactoriamente.

## Recursos requeridos 
Python + Flask, SQLite, Docker, Servidor local, Repositorio remoto en github

## Esfuerzo total invertido
8 horas por persona (4 desarrolladores) dando un total de 32 horas

## Hipótesis de diseño
| hipotesis | |
|---|---|
|Punto de sensibilidad | Gateway componenete autorizador y autenticador|
|Historia de arquitectura asociada| [Historia](https://uniandes-team-12-abcall.atlassian.net/browse/ABCALL-27)   Como administrador del sistema, cuando haya alta demanda dado que el sistema opera normalmente, quiero que el sistema escale automáticamente para manejar un aumento en el número de llamadas entrantes sin afectar el rendimiento. Esto debe suceder hasta con 500 llamadas en simultaneo |
Nivel de incertidumbre| Medio|

## Estilos de Arquitectura 

| Estilos de Arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece) |
|---|---|
| Microservicios | Favorece: <br> - Procesamiento independiente: favorece el retiro de la operación. <br> - Tecnología heterogénea: se pueden desplegar servicios en diferentes tecnologías. <br> Desfavorece: <br> - Complejidad de desarrollo: se deben desarrollar funcionalidades por aparte y su orquestación y coreografía son más complejas. <br> - Complejidad operacional: mantener los ambientes es más complejo. |


## Resultados Obtenidos