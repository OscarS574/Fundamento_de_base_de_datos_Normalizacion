# Práctica de Normalización de Datos

## Fase 2: Segunda Forma Normal (2FN)

**Regla aplicada:** Dependencia funcional completa. Se eliminan las dependencias parciales. Ningún atributo puede depender solo de una parte de una clave compuesta.

### El cambio realizado:
Como el `Teléfono` obligaba a tener una clave compuesta pero los datos del alumno y del curso no tenían relación con el número de teléfono, se dividió la estructura en **dos tablas independientes** conectadas por el `ID_Matrícula`.

### Tabla 1: Matrícula (Datos principales)
| ID_Matrícula [PK] | Alumno | Curso | Profesor | Fecha_Inicio |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Ana García | Matemáticas | Dr. Pérez | 2025-01-10 |
| 1 | Ana García | Física | Dra. López | 2025-01-15 |
| 2 | Luis Torres | Matemáticas | Dr. Pérez | 2025-01-10 |
| 3 | María Díaz | Química | Dr. Gómez | 2025-02-01 |

*(Nota: Como una matrícula ahora representa la inscripción de un alumno a un curso específico, la combinación de ID_Matrícula y Curso actúa como identificador aquí).*

### Tabla 2: Teléfonos_Alumno
| ID_Matrícula [FK] | Teléfono |
| :--- | :--- |
| 1 | 555-1234 |
| 1 | 555-5678 |
| 2 | 555-9876 |
| 3 | 555-4567 |

### Problemas que todavía persisten (Para la 3FN):
La base de datos está más ordenada, pero en la tabla `Matrícula` todavía hay dependencias indirectas (transitivas):
1. El `Profesor` depende del `Curso`, no de la matrícula. Si el profesor cambia de curso, habría que modificar muchas filas.
2. El nombre del `Alumno` sigue repitiéndose si se inscribe en varias materias.