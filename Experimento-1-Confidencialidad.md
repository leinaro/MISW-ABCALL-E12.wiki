# Experimento 1 Confidencialidad


## Titulo del experimento
Autenticar y autorizar usuario para obtener reportes de ABCall

## Propósito del experimento
Determinar si con la táctica de autenticación a través de tokens de seguridad (JWT) implementada junto con el componente Gateway se puede dar acceso a
un cliente de ABCall  la empresa cliente para crear el proyecto. En este caso el punto de sensibilidad sería el componenete autorizador y autenticador.

## Resultados esperados

## Recursos requeridos 
Python + Flask, SQLite, Docker, Servidor local, Repositorio remoto en github

## Esfuerzo total invertido
8 horas por persona (4 desarrolladores) dando un total de 32 horas


Hipótesis de diseño | descripción
-|-
Punto de sensibilidad | Gateway componenete autorizador y autenticador
Historia de arquitectura asociada|
Nivel de incertidumbre| Medio


Estilos de Arquitectura asociados al experimento | Análisis (Atributos de calidad que favorece y desfavorece)

Microservicios
 Favorece: • Procesamiento independiente: favorece el retiro de la operación. 
                           • Tecnología heterogénea: se pueden desplegar servicio en diferentes tecnologías.
                          Desfavorece:
                           • Complejidad de desarrollo: se deben desarrollar funcionalidades por aparte y su orquestación y coreografía son más complejas.
                          • Complejidad operacional: mantener los ambientes es más complejo.|


## Resultados Obtenidos