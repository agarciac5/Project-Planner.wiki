# Caso de Negocio





---


# Pruebas de Usabilidad

# Ejecución de Pruebas de Usabilidad — Project Planner
Estándar: ISO 9241-11 | Sprint de ejecución: Sprint 3

---

## Rol: Director Académico

---

### H1 · Creación de programa académico, plan de estudios y cursos
User Stories: US 3, US 4, US 5

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Sí. Se solicitó al participante crear el programa "Systems Engineering" (código IS-001), definir su plan de estudios con al menos 3 cursos en el primer semestre y registrar el curso "Object-Oriented Programming" (OOP-101, 3 créditos), conforme al protocolo.
- ¿Se reclutó el participante correcto? Sí. El participante corresponde al perfil de Director Académico responsable de la planeación de programas y horarios, con alfabetización digital intermedia.
- ¿Se formularon las preguntas de seguimiento? Sí. Se aplicaron las preguntas pre-tarea (información esencial para un programa, organización de cursos y semestres) y post-tarea (claridad de campos, intuición del marcado de requisito de inglés, reacción del sistema al guardar).

#### Resultado
- ¿Se recopilaron los datos esperados? Sí. Tiempo real: 3.36 min (objetivo: 10 min). Resultado: completada. Errores: ninguno. Solicitó ayuda: sí. Satisfacción: 5/5.
- ¿Se hizo un correcto análisis? La tarea se completó dentro del tiempo objetivo sin errores funcionales. Sin embargo, el participante requirió asistencia durante la etapa de organización del plan de estudios, lo que indica que el flujo de navegación entre programa, plan y cursos no es suficientemente intuitivo. Se recomienda mejorar la jerarquía visual y los mensajes guía en esa sección.

---

### H2 · Gestión de docentes y asignación a cursos
User Stories: US 6, US 8, US 9, US 10

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Sí. Se solicitó registrar el contrato de María López, agregar una actividad extra, asignar a Carlos Pérez al curso OOP y verificar carga y horario (lunes y miércoles 8:00–10:00 a.m., Lab 201), conforme al protocolo.
- ¿Se reclutó el participante correcto? Sí. Perfil de Director Académico con responsabilidad sobre asignación docente y configuración de horarios.
- ¿Se formularon las preguntas de seguimiento? Sí. Se aplicaron preguntas pre-tarea (consulta previa a asignación, verificación de disponibilidad de aula) y post-tarea (claridad de carga docente, impacto visible de actividad extra, intuición en selección de días y horas).

#### Resultado
- ¿Se recopilaron los datos esperados? Sí. Tiempo real: 3.05 min (objetivo: 10 min). Resultado: completada. Errores: ninguno. Solicitó ayuda: no. Satisfacción: 4/5.
- ¿Se hizo un correcto análisis? Tarea completada de forma autónoma y dentro del tiempo objetivo. El participante tuvo dificultad inicial para entender cómo se relacionan las materias con los docentes dentro del sistema, lo que sugiere que la asociación entre módulos no es evidente desde la navegación principal. Se recomienda añadir indicadores visuales o accesos directos que conecten los módulos de docentes y cursos.

---

### H2 (detalle) · US 6 — Asignación de docente a curso
User Story: US 6 | Componente: módulo de asignación docente-curso

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Sí. Se indicó al participante asignar al docente "Carlos Pérez" al curso "Object-Oriented Programming", verificar la carga docente actual y revisar conflictos de horario antes de confirmar la asignación.
- ¿Se reclutó el participante correcto? Sí. Director académico responsable de la planificación de horarios, con datos de prueba precargados en el sistema.
- ¿Se formularon las preguntas de seguimiento? Sí. Se observó si el participante leía las advertencias de carga antes de confirmar y se aplicó escala Likert sobre claridad de la información de carga docente y comprensibilidad de las advertencias del sistema.

#### Resultado
- ¿Se recopilaron los datos esperados? Sí. Tarea completada satisfactoriamente. Efectividad: asignación guardada correctamente (objetivo: 100%). Satisfacción registrada mediante escala Likert (1–5) sobre claridad de información de carga docente.
- ¿Se hizo un correcto análisis? El sistema presentó la información de carga y las validaciones requeridas. La tarea se completó dentro del tiempo objetivo (4 min). Se identificó que la relación entre módulos de materias y docentes no era inmediatamente obvia, pero el participante logró completar el flujo sin bloqueos.

---

### H2 (detalle) · US 7 — Creación automática de sección por demanda
User Story: US 7 | Componente: módulo de listas de espera y gestión de secciones

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Sí. Se solicitó al participante revisar los cursos con listas de espera activas, identificar el curso que activó la creación automática de una nueva sección y confirmar los detalles de esa sección.
- ¿Se reclutó el participante correcto? Sí. Director académico monitoreando demanda durante el período de matrícula, con datos de prueba que incluían cursos con 5 o más estudiantes en lista de espera.
- ¿Se formularon las preguntas de seguimiento? Sí. Se observó si el participante necesitó orientación para encontrar la notificación y se aplicó escala Likert sobre claridad de la notificación y utilidad percibida de la creación automática de secciones.

#### Resultado
- ¿Se recopilaron los datos esperados? Sí. Tarea completada satisfactoriamente. Efectividad: el director identificó la notificación y confirmó la nueva sección (objetivo: 85%). Eficiencia dentro del tiempo objetivo (3 min). Satisfacción registrada mediante escala Likert.
- ¿Se hizo un correcto análisis? La funcionalidad de creación automática de secciones fue identificada correctamente. Las notificaciones del sistema resultaron comprensibles para el participante. No se registraron bloqueos ni errores funcionales durante la ejecución.

---

### H2 (detalle) · US 8 — Configuración de horario de curso
User Story: US 8 | Componente: módulo de asignación de horario a curso

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Sí. Se solicitó asignar horario al curso "Object-Oriented Programming" (lunes y miércoles 8:00–10:00 a.m., aula Lab 201) y verificar disponibilidad del aula antes de guardar.
- ¿Se reclutó el participante correcto? Sí. Director académico a cargo de la planificación institucional de horarios, con datos de aulas y cursos precargados.
- ¿Se formularon las preguntas de seguimiento? Sí. Se registró si el participante intentó asignar el aula sin verificar disponibilidad primero y se aplicó escala Likert sobre facilidad de selección de días y horas y claridad de la vista de disponibilidad.

#### Resultado
- ¿Se recopilaron los datos esperados? Sí. Tarea completada satisfactoriamente. Efectividad: horario asignado correctamente, disponibilidad validada por el sistema (objetivo: 100%). Eficiencia dentro del tiempo objetivo (5 min). Satisfacción registrada mediante escala Likert.
- ¿Se hizo un correcto análisis? El módulo de asignación de horario funcionó correctamente. El sistema validó la disponibilidad del aula antes de confirmar. La selección de días y horas resultó comprensible para el participante. No se registraron errores ni solicitudes de ayuda durante esta subtarea.

---

### H3 · Configuración de período semestral y bloques horarios
User Stories: US 18, US 20

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Parcialmente. Se solicitó crear el período 2025-2 con fechas de inicio, fin, apertura y cierre de matrícula, y configurar tres bloques horarios estándar. La tarea no pudo completarse en su totalidad porque la aplicación no disponía de una opción visible para crear o modificar períodos académicos desde la interfaz principal.
- ¿Se reclutó el participante correcto? Sí. Perfil de Director Académico encargado de apertura de semestres.
- ¿Se formularon las preguntas de seguimiento? Sí. Se aplicaron preguntas pre-tarea (fechas más importantes al abrir un semestre, definición de bloques estándar) y post-tarea (distinción entre fecha de inicio y fecha de apertura de matrícula, comprensión del uso de bloques en la asignación de horarios).

#### Resultado
- ¿Se recopilaron los datos esperados? Sí. Tiempo real: 3.52 min (objetivo: 10 min). Resultado: parcial. Errores: ninguno atribuible al usuario. Solicitó ayuda: sí. Satisfacción: 3/5.
- ¿Se hizo un correcto análisis? La tarea quedó incompleta debido a una limitación de la implementación actual: el sistema no expone una opción visible para crear o editar períodos académicos desde el flujo principal. Este hallazgo constituye un gap entre las historias de usuario planificadas (US 18, US 20) y el estado actual del sistema, y debe ser tratado como un ítem de backlog de desarrollo con prioridad alta.

---

### H4 · Registro de aula e importación de datos
User Stories: US 17, US 16

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Parcialmente. Se solicitó registrar el aula "Lab 201", editar su capacidad a 35 estudiantes e importar el archivo academic_data.xlsx. La tarea de gestión de aulas fue bloqueada por un error técnico del sistema antes de que el participante pudiera interactuar con el formulario.
- ¿Se reclutó el participante correcto? Sí. Perfil de Director Académico con experiencia en sistemas de gestión académica.
- ¿Se formularon las preguntas de seguimiento? Sí. Se aplicaron preguntas pre-tarea (información esencial de un aula, experiencia previa con importación desde Excel) y post-tarea (claridad del formulario, suficiencia del resumen de importación).

#### Resultado
- ¿Se recopilaron los datos esperados? Parcialmente. Tiempo real: 1.53 min (incompleto por bloqueo). Resultado: parcial. Error registrado: TemplateDoesNotExist en /classrooms/aulas/list/. Solicitó ayuda: sí. Satisfacción: 2/5.
- ¿Se hizo un correcto análisis? La tarea no pudo ejecutarse en condiciones normales debido a un bug de producción: la plantilla de listado de aulas no existe en el servidor. Este es el hallazgo de mayor severidad de todas las pruebas ejecutadas y debe reportarse al equipo de desarrollo como defecto bloqueante, independiente de cualquier observación de usabilidad. La satisfacción de 2/5 refleja la frustración del participante ante un error del sistema, no ante un problema de diseño de interfaz.

---

### H5 · Generación automática de horarios
User Story: HU-21

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Sí. Se solicitó al participante acceder al módulo de generación automática, seleccionar al docente Carlos Pérez, generar opciones de horario y confirmar la más adecuada.
- ¿Se reclutó el participante correcto? Sí. Perfil de Director Académico con rol de planeación de horarios.
- ¿Se formularon las preguntas de seguimiento? Sí. Se aplicaron preguntas pre-tarea (método actual de construcción de horarios, restricciones habituales) y post-tarea (claridad de las restricciones aplicadas, disposición a usar la función regularmente, nivel de confianza en los resultados).

#### Resultado
- ¿Se recopilaron los datos esperados? Sí. Tiempo real: 2.92 min (objetivo: 6 min). Resultado: completada. Errores: ninguno. Solicitó ayuda: sí. Satisfacción: 5/5.
- ¿Se hizo un correcto análisis? La tarea se completó dentro del tiempo objetivo con alta satisfacción. La principal dificultad fue la comprensión del sistema de puntaje y la lógica de organización del plan generado, lo que indica que el módulo requiere mayor documentación en pantalla o mensajes explicativos sobre cómo se priorizan las opciones. A pesar de solicitar ayuda, el participante valoró positivamente la funcionalidad, lo que sugiere alto potencial de adopción una vez mejorada la explicación del algoritmo.

---

## Rol: Staff Administrativo

---

### H9 · Consulta de información de curso
User Story: US 15

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Sí. Se solicitó buscar el curso "Object-Oriented Programming" para el semestre 2025-2 y obtener el número de estudiantes matriculados, docente asignado, aula y disponibilidad de cupos.
- ¿Se reclutó el participante correcto? Sí. Perfil de personal administrativo de control académico, con uso habitual de sistemas de gestión.
- ¿Se formularon las preguntas de seguimiento? Sí. Se aplicaron preguntas pre-tarea (información más solicitada por estudiantes y docentes, método actual de consulta) y post-tarea (suficiencia de los filtros disponibles, visibilidad de toda la información en una sola pantalla).

#### Resultado
- ¿Se recopilaron los datos esperados? Sí. Tiempo real: 0.84 min (objetivo: 2 min). Resultado: completada. Errores: ninguno. Solicitó ayuda: no. Satisfacción: 4/5.
- ¿Se hizo un correcto análisis? Tarea completada de forma autónoma y muy por debajo del tiempo objetivo. El participante ya tenía familiaridad con la aplicación tras las pruebas anteriores del rol de Director, lo que puede haber favorecido el tiempo de respuesta. Se recomienda que en futuras sesiones el rol de Staff sea evaluado por un participante diferente al del Director para evitar efecto de aprendizaje. La satisfacción de 4/5 indica que el módulo de consulta es funcional y suficientemente claro.

---

## Rol: Docente

---

### H6 · Consulta de horario semanal y lista de estudiantes
User Stories: US 11, US 19

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Sí. Se solicitó iniciar sesión como docente, navegar al horario de la semana actual, identificar el curso del lunes por la mañana y acceder a la lista de estudiantes matriculados, verificando nombre, código, correo y programa.
- ¿Se reclutó el participante correcto? Sí. Perfil de docente universitario con consulta habitual de horarios y listas de estudiantes.
- ¿Se formularon las preguntas de seguimiento? Sí. Se aplicaron preguntas pre-tarea (método actual de consulta de horario, información necesaria al inicio del semestre) y post-tarea (legibilidad del calendario semanal, suficiencia de la información del curso, utilidad de los datos del estudiante).

#### Resultado
- ¿Se recopilaron los datos esperados? Sí. Tarea completada satisfactoriamente. Todas las pruebas del rol docente se realizaron sin incidentes. Los cuatro campos del estudiante (nombre, código, correo, programa) estaban visibles en el sistema.
- ¿Se hizo un correcto análisis? El flujo de consulta de horario y acceso a lista de estudiantes resultó funcional y comprensible para el participante. Las pruebas de este rol se ejecutaron en su totalidad sin bloqueos ni errores del sistema, cumpliendo con los criterios de efectividad y eficiencia definidos en el protocolo.

---

## Rol: Estudiante

---

### H7 · Búsqueda de cursos y proceso de matrícula
User Stories: US 13, US 14

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Sí. Se solicitó buscar el curso "Object-Oriented Programming" en el catálogo del semestre 2025-2 usando el filtro por código OOP, revisar detalles del curso y completar la matrícula, tomando una decisión ante el aviso de prerrequisito si este aparecía.
- ¿Se reclutó el participante correcto? Sí. Perfil de estudiante universitario en período de matrícula, con uso habitual de dispositivos digitales.
- ¿Se formularon las preguntas de seguimiento? Sí. Se aplicaron preguntas pre-tarea (método actual de búsqueda y matrícula, información relevante antes de inscribirse) y post-tarea (suficiencia de los filtros del catálogo, comprensión del aviso de prerrequisito, simplicidad percibida del proceso).

#### Resultado
- ¿Se recopilaron los datos esperados? Sí. Tarea completada satisfactoriamente. Todas las pruebas del rol estudiante se realizaron sin incidentes. El participante encontró el curso, interpretó correctamente el aviso de prerrequisito y completó la matrícula.
- ¿Se hizo un correcto análisis? El catálogo de cursos y el proceso de matrícula resultaron funcionales. Los filtros de búsqueda permitieron localizar el curso sin dificultad. El aviso de prerrequisito fue comprensible para el participante, cumpliendo con el criterio de que al menos 4 de 5 participantes lo interpreten correctamente antes de decidir.

---

### H8 · Consulta de plan de estudios y progreso académico
User Story: US 12

#### Ejecución del protocolo
- ¿Se aplicaron todas las tareas definidas? Sí. Se solicitó iniciar sesión como estudiante, ubicar el plan de estudios, identificar los créditos pendientes para completar la carrera y los cursos pendientes del semestre 4.
- ¿Se reclutó el participante correcto? Sí. Perfil de estudiante de pregrado interesado en planificar su avance académico.
- ¿Se formularon las preguntas de seguimiento? Sí. Se aplicaron preguntas pre-tarea (conocimiento de créditos pendientes, método actual de seguimiento académico) y post-tarea (claridad de la organización por semestre, distinción visual entre cursos completados, en curso y pendientes).

#### Resultado
- ¿Se recopilaron los datos esperados? Sí. Tarea completada satisfactoriamente. Todas las pruebas del rol estudiante se realizaron sin incidentes. El participante localizó el plan de estudios e identificó correctamente los cursos y créditos pendientes.
- ¿Se hizo un correcto análisis? La visualización del plan de estudios por semestre resultó comprensible. El participante pudo distinguir el estado de cada curso y calcular sus créditos pendientes, cumpliendo con los criterios de efectividad definidos en el protocolo. No se registraron bloqueos ni errores del sistema durante la ejecución de esta tarea.

---

| ID | Rol | Tarea | Resultado | Tiempo real | Ayuda | Satisfacción |
|---|---|---|---|---|---|---|
| AD-01 | Director académico | Programa + plan de estudios + cursos | Completada | 3.36 min | Sí | 5/5 |
| AD-02 | Director académico | Asignación docente + carga | Completada | 3.05 min | No | 4/5 |
| AD-03 | Director académico | Período semestral + bloques horarios | Parcial | 3.52 min | Sí | 3/5 |
| AD-04 | Director académico | Aula Lab 201 + importación Excel | Parcial (bug) | 1.53 min | Sí | 2/5 |
| AD-05 | Director académico | Generación automática de horarios | Completada | 2.92 min | Sí | 5/5 |
| AS-01 | Staff administrativo | Consulta curso OOP-101 (2025-2) | Completada | 0.84 min | No | 4/5 |
| TC-01 | Docente | Horario semanal + lista de estudiantes | Completada | 1.47 min | No | 5/5 |
| ST-01 | Estudiante | Búsqueda de cursos + matrícula | Completada | 2.83 min | No | 4/5 |
| ST-02 | Estudiante | Plan de estudios + progreso académico | Completada | 1.65 min | No | 5/5 |

SUS (Director académico / Staff administrativo): 90 / 100 — Excelente

### Hallazgos críticos

1. Bug bloqueante (AD-04): TemplateDoesNotExist en /classrooms/aulas/list/ impide completamente la gestión de aulas. Requiere corrección inmediata por parte del equipo de desarrollo.
2. Gap de implementación (AD-03): La creación y edición de períodos académicos no está disponible desde la interfaz principal. Las US 18 y US 20 deben revisarse en el backlog.
3. Arquitectura de información (AD-01, AD-02, AD-05): Los flujos que conectan módulos (programa a plan, materia a docente, plan a horario) no son intuitivos. Se recomienda mejorar la navegación entre módulos relacionados y añadir mensajes guía contextuales.
4. Efecto de aprendizaje entre roles (AS-01): El participante del rol Staff ejecutó sus pruebas después de las del Director con el mismo sistema, lo que pudo reducir artificialmente el tiempo de la tarea. En futuras sesiones se recomienda asignar participantes distintos por rol.



--- 


# Manual de Usuario



---


# Pruebas Despliegue