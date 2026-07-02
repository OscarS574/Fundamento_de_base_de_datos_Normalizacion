# Práctica de Normalización de Datos

## Fase 1: Primera Forma Normal (1FN)

**Regla aplicada:** Atributos atómicos (celdas únicas). Se eliminan los grupos repetidos y las listas de datos dentro de una misma casilla.

### El cambio realizado:
El campo `Teléfono` de Ana García contenía una lista (`555-1234, 555-5678`). Para cumplir con la 1FN, se dividió ese registro en dos filas independientes.

### Tabla: Matricula (En 1FN)
| ID_Matrícula | Alumno | Teléfono | Curso | Profesor | Fecha_Inicio |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Ana García | 555-1234 | Matemáticas | Dr. Pérez | 2025-01-10 |
| 1 | Ana García | 555-5678 | Física | Dra. López | 2025-01-15 |
| 2 | Luis Torres | 555-9876 | Matemáticas | Dr. Pérez | 2025-01-10 |
| 3 | María Díaz | 555-4567 | Química | Dr. Gómez | 2025-02-01 |

### Problemas que todavía persisten:
Aunque ya tenemos celdas con valores únicos, la tabla sigue teniendo problemas graves:
1. **Clave primaria incompleta:** `ID_Matrícula` ya no es una clave primaria válida por sí sola porque ahora el valor `1` se repite en dos filas.
2. **Redundancia:** El nombre del alumno ("Ana García") se sigue repitiendo innecesariamente.