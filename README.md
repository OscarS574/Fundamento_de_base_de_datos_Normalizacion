# Práctica de Normalización de Datos

## Fase 3: Tercera Forma Normal (3FN) - Diseño Final Optimizado

**Regla aplicada:** Eliminación de dependencias transitivas (indirectas). Ningún atributo no clave puede depender de otro atributo no clave. Todo debe depender única y directamente de la clave primaria.

### El cambio realizado:
Se descompuso la tabla de matrículas para separar por completo las tres entidades reales del problema. Ahora la información queda distribuida en 4 tablas perfectamente enfocadas y conectadas mediante claves foráneas (`FK`).

### Tabla 1: Estudiantes
| ID_Estudiante [PK] | Nombre |
| :--- | :--- |
| 1 | Ana García |
| 2 | Luis Torres |
| 3 | María Díaz |

### Tabla 2: Cursos
| ID_Curso [PK] | Nombre_Curso | Profesor |
| :--- | :--- | :--- |
| 101 | Matemáticas | Dr. Pérez |
| 102 | Física | Dra. López |
| 103 | Química | Dr. Gómez |

### Tabla 3: Inscripciones (Relación muchos a muchos)
| ID_Estudiante [FK] | ID_Curso [FK] | Fecha_Inicio |
| :--- | :--- | :--- |
| 1 | 101 | 2025-01-10 |
| 1 | 102 | 2025-01-15 |
| 2 | 101 | 2025-01-10 |
| 3 | 103 | 2025-02-01 |

### Tabla 4: Teléfonos_Estudiante
| ID_Estudiante [FK] | Teléfono |
| :--- | :--- |
| 1 | 555-1234 |
| 1 | 555-5678 |
| 2 | 555-9876 |
| 3 | 555-4567 |

## ¡Objetivo Alcanzado!
Con esta estructura en 3FN:
* **Cero Redundancia:** El nombre de Ana García y del Dr. Pérez se escriben una sola vez.
* **Sin anomalías:** Se puede añadir un curso nuevo aunque no tenga alumnos. Si un profesor cambia de curso, solo se modifica en una celda. Si se borra a un alumno, los cursos permanecen intactos.