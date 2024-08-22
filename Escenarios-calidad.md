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

### Latencia