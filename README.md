# Fundamento_de_base_de_datos_Normalizacion

Este repositorio muestra de forma práctica el proceso de normalización de una base de datos relacional paso a paso, utilizando ramas de Git para cada fase.

## Fase 0: Tabla No Normalizada

En esta fase inicial, tenemos una sola tabla gigante llamada `Matricula` que contiene toda la información mezclada. 

### Tabla: Matricula
| ID_Matrícula | Alumno | Teléfono | Curso | Profesor | Fecha_Inicio |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Ana García | 555-1234, 555-5678 | Matemáticas | Dr. Pérez | 2025-01-10 |
| 1 | Ana García | 555-1234, 555-5678 | Física | Dra. López | 2025-01-15 |
| 2 | Luis Torres | 555-9876 | Matemáticas | Dr. Pérez | 2025-01-10 |
| 3 | María Díaz | 555-4567 | Química | Dr. Gómez | 2025-02-01 |

### Problemas identificados (Anomalías):
1. **No hay atomicidad:** El campo `Teléfono` de Ana García contiene una lista de valores en una sola celda.
2. **Redundancia masiva:** El nombre "Ana García" y sus teléfonos se repiten por cada curso que toma.
3. **Anomalía de Actualización:** Si Ana cambia de teléfono, hay que modificar múltiples filas. Si se olvida una, los datos se vuelven inconsistentes.
4. **Anomalía de Borrado:** Si damos de baja a María Díaz (ID 3), borramos por completo la existencia del curso de Química y al Dr. Gómez del sistema.