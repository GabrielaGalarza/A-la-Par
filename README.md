# A la Par

A la Par ayuda a planificar la jornada, visualizar tareas y reuniones en un calendario y revisar el tiempo dedicado. Este repositorio reúne los artefactos del trabajo con la metodología **SD3** y un prototipo HTML autónomo para la entrega.

## Abrir la entrega

1. Descargá [A-la-Par.html](A-la-Par.html).
2. Abrí el archivo en un navegador. El CSS y JavaScript están incluidos en el mismo archivo.
3. En **Mi día**, creá una tarea y una reunión. Consultalas en **Calendario** y revisá el estado de las tareas y sus minutos registrados en **Mi bitácora**.

El prototipo guarda sus datos en el almacenamiento local del navegador cuando está disponible. Cada copia funciona de forma independiente. Usá datos de prueba para recorrer la entrega.

## Artefactos SD3

| Etapa | Artefacto | Qué documenta |
| --- | --- | --- |
| Gobernanza | [Constitución](.sd3/memory/constitution.md) | Principios del producto, condiciones de verificación y reglas para modificar el alcance. |
| Definición funcional | [Especificación](specs/001-organizacion-y-estudio/spec.md) | Historias de usuario, requisitos y criterios de éxito. El borrador incorpora Calendario y reemplaza el recorrido de aprendizaje. |
| Revisión de requisitos | [Lista de calidad](specs/001-organizacion-y-estudio/checklists/requirements.md) | Revisión del borrador anterior a la incorporación de Calendario. |
| Investigación | [Decisiones técnicas](specs/001-organizacion-y-estudio/research.md) | Alternativas y decisiones de arquitectura para el piloto. |
| Diseño | [Plan técnico](specs/001-organizacion-y-estudio/plan.md), [modelo de datos](specs/001-organizacion-y-estudio/data-model.md) y [contratos de interfaz](specs/001-organizacion-y-estudio/contracts/interfaz.md) | Componentes, persistencia, entidades y comportamiento previsto para la versión con servidor. |
| Implementación | [Lista de tareas](specs/001-organizacion-y-estudio/tasks.md) | Inventario de la app Streamlit revisada al preparar el plan, tareas, dependencias y comprobaciones previstas. |
| Verificación | [Guía del piloto](specs/001-organizacion-y-estudio/quickstart.md) | Procedimiento previsto para validar la versión con servidor. |
| Entrega | [Prototipo HTML](A-la-Par.html) | Recorrido local de agenda, calendario y seguimiento. |

La constitución, el plan, el modelo, los contratos, la lista de calidad y las tareas conservan referencias al alcance inicial de aprendizaje. El siguiente trabajo de SD3 es revisar esos artefactos con el alcance del borrador actual, actualizar la trazabilidad de requisitos y registrar la evidencia de aceptación.

## Cobertura del prototipo

| Recorrido de la especificación | Qué se puede recorrer en el HTML | Pendiente para el producto |
| --- | --- | --- |
| Acceder al espacio privado | Apertura directa y almacenamiento por navegador. | Registro, autenticación y aislamiento entre cuentas. |
| Planificar el día y registrar tiempo | Alta, edición y eliminación de tareas y reuniones, completar y reabrir tareas, y temporizador. | Prioridades, actividades fijas y gestión completa de registros de tiempo. |
| Consultar el calendario | Vistas diaria, semanal y mensual con las actividades guardadas en **Mi día**. | Validación de aceptación de superposiciones y cruces de medianoche. |
| Resolver cambios de agenda | Aviso al guardar una actividad superpuesta. | Disponibilidad, reprogramación automática, historial y reversión. |
| Consultar el avance | **Mi bitácora** muestra cantidad de tareas por estado y minutos por tarea. | Filtro por fechas y gráficos completos del alcance funcional. |

## Recorrido de revisión

- Creá una tarea y una reunión con horario coincidente. Revisá el aviso y buscá ambas en el mismo día del calendario.
- Editá la fecha de una actividad y comprobá dónde aparece al cambiar entre las vistas diaria, semanal y mensual.
- Iniciá y detené un temporizador. Completá la tarea y consultá su estado y el tiempo en **Mi bitácora**. El tiempo se muestra en minutos enteros.
- Recargá el archivo en el mismo navegador para comprobar la persistencia local.

Este recorrido sirve para revisar la entrega HTML. La validación del piloto con servidor sigue documentada en su [guía de verificación](specs/001-organizacion-y-estudio/quickstart.md).
