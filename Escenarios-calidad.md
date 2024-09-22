### Escalabilidad

#### Escenario 1


| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| ----- | --------  | ------------  | -------- | --------- | ---------------------- |
| administrador del sistema | Obtener la información de un usuario | sistema | Sobrecarga | Obtencion de informacion exitosa sin afectar el rendimiento hasta con 500 usuarios en simultaneo | 95% de las veces |


#### Escenario 2

| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| ----- | --------  | ------------  | -------- | --------- | ---------------------- |
| administrador del sistema | Registro de la información de un cliente | sistema | Sobrecarga | Registro de informacion exitosa sin afectar el rendimiento hasta con 500 clientes en simultaneo | 95% de las veces |

### Disponibilidad

#### Escenario 1

| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| -----  | -------- | ------------  | -------- | --------- | ---------------------- |
| Cliente | Generación de tableros de control | sistema | operación normal | Generacion y visualizacion de tableros de control exitoso | 99.99% de las veces |

#### Escenario 2

| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| -----  | -------- | ------------  | -------- | --------- | ---------------------- |
| Usuario | Creación de un nuevo incidente | sistema | operación normal | Creacion y registro del nuevo incidente exitoso | 99.99% de las veces |

### Integridad

#### Escenario 1

| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| -----  | -------- | ------------  | -------- | --------- | ---------------------- |
| Gestor de atencion al cliente | El gestor autorizado realiza la actualizacion de un incidente | sistema | operación normal | Los datos se guardan correctamente | 100% de las veces |

#### Escenario 2
| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| -----  | -------- | ------------  | -------- | --------- | ---------------------- |
| sistema ABCall | guardar informacion relacionada con mensajes, chats y llamadas | sistema | operación normal | Solo servicios autorizados suben informacion relacionada a mensajes, chats y llamadas | 100% de las veces |

### Latencia
#### Escenario 1
| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| -----  | -------- | ------------  | -------- | --------- | ---------------------- |
| Operador del call center | Ingresar el numero de identificacion del cliente | sistema | operación normal | Toda la informacion relevante aparezca en la pantalla  | menos de 1.5 segundos |

#### Escenario 2
| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| -----  | -------- | ------------  | -------- | --------- | ---------------------- |
| Cliente| Solicitud de informes consolidados con filtros particulares | sistema | operación normal | El reporte se genera y envia | menos de 2 segundos |

#### Escenario 3
| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| -----  | -------- | ------------  | -------- | --------- | ---------------------- |
| Cliente | Consulta de la facturacion | sistema | operación normal | Se accede a la informacion del adeudo y los cargos realizados | menos de 2 segundos |

### Confidencialidad
#### Escenario 1
| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| -----  | -------- | ------------  | -------- | --------- | ---------------------- |
| Usuario | generacion de reporte | sistema | operación normal | Solo los usuarios con roles permitidos pueden generar reportes | 100% de las veces |

### Seguridad
#### Escenario 1
| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| -----  | -------- | ------------  | -------- | --------- | ---------------------- |
| Agente | Ingreso a la cuenta | sistema | operación normal | Se le harán preguntas respecto a su información e incidentes como segundo factor de autenticacion | 100% de las veces |

### Facilidad de integracion
#### Escenario 1
| Fuente | Estimulo |   Artefacto   | Ambiente | Respuesta | Medida de la respuesta |
| -----  | -------- | ------------  | -------- | --------- | ---------------------- |
| Cliente de ABCall | Integrando nuevos servicios o funcionalidades | sistema | operación normal | Se permitira la integración de nuevos servicios mediante APIs REST| 100% de las veces |
