# Experimento 1 Confidencialidad


## Titulo del experimento
Autenticar y autorizar usuario para obtener reportes de ABCall

## Propósito del experimento
Determinar si con la táctica de **autenticación a través de tokens de seguridad (JWT)** implementada junto con el componente Gateway se puede dar acceso a un cliente de ABCall para que solo cuando el cliente está autorizado, tenga acceso a los servicios.

## Resultados esperados
El componente autorizador y autenticador debe permitir el acceso a los servicios de ABCall solo si la autenticación se completó satisfactoriamente.

## Recursos requeridos 
Python + Flask, SQLite, Docker, Servidor local, Repositorio remoto en github

## Esfuerzo total invertido
8 horas por persona (2 desarrolladores) dando un total de 16 horas

## Hipótesis de diseño
| hipotesis | |
|---|---|
|Punto de sensibilidad | Gateway componenete autorizador y autenticador|
|Historia de arquitectura asociada| |
Nivel de incertidumbre| Medio|

## Estilos de Arquitectura 

| Estilos de Arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece) |
|---|---|
| Microservicios | Favorece: <br> - Procesamiento independiente: favorece el retiro de la operación. <br> - Tecnología heterogénea: se pueden desplegar servicios en diferentes tecnologías. <br> Desfavorece: <br> - Complejidad de desarrollo: se deben desarrollar funcionalidades por aparte y su orquestación y coreografía son más complejas. <br> - Complejidad operacional: mantener los ambientes es más complejo. |


## Resultados Obtenidos