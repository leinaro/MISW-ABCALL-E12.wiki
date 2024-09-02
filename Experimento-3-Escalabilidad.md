# Experimento 3 Escalabilidad

## Titulo del experimento
Escalamiento de pods en componente GEstion de incidencias

## Propósito del experimento
Determinar si con las tácticas balanceo de carga y escalamiento horizontal el sistema escala en respuesta a los aumentos de peticiones por minuto.

## Resultados esperados
La cantidad de PODS debe variar dependiendo de la cantidad de request por segundo que se envíen.

## Recursos requeridos 
Python + Flask, SQLite, Docker, Servidor local, Repositorio remoto en github

## Esfuerzo total invertido
8 horas por persona (2 desarrolladores) dando un total de 16 horas

## Hipótesis de diseño
| hipotesis | |
|---|---|
|Punto de sensibilidad | componente gestion de incidentes|
|Historia de arquitectura asociada| [Historia](https://uniandes-team-12-abcall.atlassian.net/browse/ABCALL-27)   Como administrador del sistema, cuando haya alta demanda dado que el sistema opera normalmente, quiero que el sistema escale automáticamente para manejar un aumento en el número de llamadas entrantes sin afectar el rendimiento. Esto debe suceder hasta con 500 llamadas en simultaneo |
Nivel de incertidumbre| alto |

## Estilos de Arquitectura 

| Estilos de Arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece) |
|---|---|
| Microservicios | Favorece: <br> - Procesamiento independiente: favorece el retiro de la operación. <br> - Tecnología heterogénea: se pueden desplegar servicios en diferentes tecnologías. <br> Desfavorece: <br> - Complejidad de desarrollo: se deben desarrollar funcionalidades por aparte y su orquestación y coreografía son más complejas. <br> - Complejidad operacional: mantener los ambientes es más complejo. |


## Resultados Obtenidos