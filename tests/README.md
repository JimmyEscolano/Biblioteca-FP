# Pruebas de Biblioteca-FP

Ejecutar las pruebas automatizadas indicadas en el README principal. No requieren dependencias adicionales.

## Casos manuales iniciales

| ID | Acción | Resultado esperado |
|---|---|---|
| T01 | Arrancar y listar | Dos libros disponibles de ejemplo. |
| T02 | Añadir libro con título y autor | Nuevo libro con ID único. |
| T03 | Prestar libro disponible | Figura el nombre del prestatario. |
| T04 | Intentar volver a prestar ese libro | Operación rechazada. |
| T05 | Intentar eliminar libro prestado | Operación rechazada. |
| T06 | Devolver libro | Disponible de nuevo. |
| T07 | Eliminar libro disponible | Desaparece del catálogo. |
| T08 | Introducir ID inexistente o texto en lugar del ID | Mensaje de error; el programa continúa. |
| T09 | Introducir título vacío | Alta rechazada. |
| T10 | Salir y reiniciar | Se restaura el catálogo inicial (no hay persistencia). |

## v1.2 — Préstamos y devoluciones

| ID | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| T15 | Listar préstamos sin libros prestados | No hay préstamos activos. | Pendiente | Pendiente |
| T16 | Prestar un libro y listar préstamos | Aparece el libro prestado. | Pendiente | Pendiente |
| T17 | Consultar préstamos activos | Aparece el nombre del prestatario. | Pendiente | Pendiente |
| T18 | Devolver un libro y listar préstamos | El libro desaparece del listado. | Pendiente | Pendiente |

| T19 | Consultar préstamos inactivos | No aparece el nombre del prestatario. | Pendiente | Pendiente |
| T20 | Devolver un libro | El libro desaparece del listado. | Pendiente | Pendiente |
## v1.1 — Búsqueda por título o autor

| ID | Acción | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| T11 | Buscar por título | Aparece el libro correspondiente. | Pendiente | Pendiente |
| T12 | Buscar por autor | Aparecen los libros del autor. | Pendiente | Pendiente |
| T13 | Buscar en mayúsculas | Se encuentran las coincidencias. | Pendiente | Pendiente |
| T14 | Buscar un libro inexistente | No se encuentran resultados. | Pendiente | Pendiente |

| T15 | Buscar en minuscula | Se encuentran las coincidencias. | Pendiente | Pendiente |
| T16 | Buscar un libro | Se encuentran resultados. | Pendiente | Pendiente |

Para cada nueva Milestone, añadir casos de prueba y registrar resultados esperados, obtenidos y PASS/FAIL.
