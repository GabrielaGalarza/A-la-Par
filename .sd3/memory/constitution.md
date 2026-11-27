<!--
Informe de impacto de sincronización
Versión: borrador sin versión → 1.0.0 (primera ratificación).
Principios ratificados: I. Privacidad y acceso exclusivo de la cuenta propietaria;
II. Trazabilidad al material de origen; III. Eliminación confirmada del archivo
y sus contenidos derivados; IV. Reprogramación automática con aviso;
V. Avisos e historial privado (extraído del principio IV).
Secciones añadidas: Alcance de la primera versión, Verificación y Gobernanza.
Secciones retiradas: ninguna. Se retiró la etiqueta de borrador.
Plantillas actualizadas:
- .sd3/templates/plan-template.md
- .sd3/templates/spec-template.md
- .sd3/templates/tasks-template.md
Pendientes: ninguno.
-->

# Constitución de A la Par

## Principios fundamentales

### I. Privacidad y acceso exclusivo de la cuenta propietaria

En la primera versión, cada persona solo puede ver y gestionar sus propias tareas,
archivos, materiales de estudio y contenidos generados a partir de ellos, incluidos
resúmenes, fichas y preguntas. Compartir estos recursos queda fuera del alcance de
esta versión.

El servidor DEBE exigir una sesión válida y comprobar la titularidad de cada recurso
en toda operación de listado, consulta, creación, modificación, eliminación,
generación o descarga que corresponda. La cuenta propietaria se determina del lado
del servidor. Los contenidos generados DEBEN conservar la titularidad del material
de origen.

Un enlace directo DEBE estar sujeto a las mismas comprobaciones de sesión y
titularidad. El servidor DEBE denegar el acceso si se abre sin iniciar sesión o
desde otra cuenta, sin entregar el archivo ni sus metadatos.

Las pruebas DEBEN verificar el acceso de la cuenta propietaria y la denegación de
acceso a otra cuenta y a personas sin sesión, incluidos los enlaces directos y los
contenidos generados.

### II. Trazabilidad al material de origen

Cada resumen, ficha y pregunta generados DEBEN indicar el archivo de origen y
los pasajes que respaldan su contenido. La referencia DEBE permitir localizar
esos pasajes mediante una página, sección u otra ubicación adecuada al formato.
Si el material disponible resulta insuficiente, la plataforma DEBE indicarlo
en lugar de presentar contenido sin respaldo.

La consulta de las referencias y de los pasajes citados DEBE aplicar las mismas
reglas de acceso que la consulta del archivo de origen.

### III. Eliminación confirmada del archivo y sus contenidos derivados

Antes de eliminar un archivo, la plataforma DEBE informar que también se
eliminarán los resúmenes, fichas y preguntas generados a partir de él. El aviso
DEBE ofrecer dos botones, **Confirmar eliminación** y **Volver atrás**.

Si la persona confirma, la plataforma DEBE eliminar el archivo y todos sus
resúmenes, fichas y preguntas asociados. Si elige volver atrás, la plataforma
DEBE cerrar el aviso y conservar el archivo y todos sus contenidos derivados.

### IV. Reprogramación automática con aviso

A la Par DEBE poder reprogramar tareas automáticamente y DEBE enviar una
notificación a la cuenta propietaria después de aplicar el cambio. La
notificación DEBE identificar cada tarea reprogramada e indicar su fecha
y hora anteriores y las nuevas, según corresponda.

La persona DEBE poder marcar y desmarcar sus tareas como fijas. Mientras una
tarea esté marcada como fija, A la Par DEBE respetar su fecha y hora en toda
reprogramación automática. La persona propietaria puede cambiar su horario
manualmente.

La notificación DEBE incluir un botón **Deshacer reprogramación**. Al usarlo,
A la Par DEBE restaurar la fecha y hora anteriores de las tareas afectadas
y preservar los cambios posteriores que haya hecho la cuenta propietaria.
Si un cambio posterior impide restaurar una tarea, A la Par DEBE indicarlo.

La persona DEBE poder configurar los días y las franjas horarias en que A la Par
puede ubicar sus tareas al reprogramarlas automáticamente. Cuando haya franjas
configuradas, A la Par DEBE respetarlas y conservar el horario de una tarea si
no encuentra un horario permitido.

A la Par DEBE buscar un nuevo horario cuando una tarea venza sin completarse
o cuando detecte un conflicto de horarios entre tareas. En ambos casos DEBE
respetar las tareas fijas y las franjas configuradas. Si aplica un cambio,
DEBE notificarlo y permitir deshacerlo.

Si dos tareas que pueden reprogramarse se superponen y tienen distinta
prioridad, A la Par DEBE conservar el horario de la tarea de mayor prioridad
y buscar un horario permitido para la de menor prioridad.

Si dos tareas que pueden reprogramarse se superponen y tienen la misma
prioridad, A la Par DEBE preguntar a la persona propietaria cuál quiere
priorizar. Hasta recibir su elección, DEBE conservar ambos horarios.
Después de la elección, DEBE conservar el horario de la tarea elegida y
buscar un horario permitido para la otra.

Si dos tareas fijas se superponen, A la Par DEBE conservar ambos horarios
y avisar a la persona propietaria. El aviso DEBE identificar las tareas y
sus horarios para que la persona pueda resolver el conflicto manualmente.

Cuando A la Par intente reprogramar una tarea y no encuentre un horario
permitido, DEBE conservar el horario actual y avisar a la persona propietaria.
El aviso DEBE identificar la tarea e indicar que la reprogramación no se aplicó
porque no se encontró un horario permitido.

La configuración de días y franjas horarias es opcional. Mientras la persona
no configure franjas, A la Par DEBE poder reprogramar automáticamente sin
restricciones de disponibilidad definidas por la persona y aplicar las demás
reglas de reprogramación.

### V. Avisos e historial privado

A la Par DEBE entregar los avisos de reprogramación dentro de la plataforma,
en la cuenta propietaria de las tareas. Esto incluye los cambios aplicados,
los conflictos que requieren intervención y los intentos sin horario disponible.

A la Par DEBE conservar los avisos de reprogramación en un historial privado
dentro de la plataforma. La cuenta propietaria DEBE poder volver a consultar
esos avisos después de marcarlos como leídos.

## Alcance de la primera versión

A la Par permite organizar la jornada personal y estudiar con materiales propios.
Compartir tareas, archivos o contenidos de estudio entre cuentas queda fuera del
alcance de esta versión.

## Verificación

La especificación DEBE vincular cada requisito con los principios que le apliquen.
El plan DEBE documentar cómo se cumplen y las tareas DEBEN incluir las pruebas
necesarias para demostrarlo. Antes de integrar un cambio, la revisión DEBE comprobar
la evidencia de cumplimiento de los principios afectados.

## Gobernanza

La constitución rige las decisiones de alcance, diseño, implementación y revisión.
Toda enmienda DEBE documentar su motivo e impacto sobre los artefactos dependientes,
actualizarlos en el mismo cambio y recibir la aprobación de la persona responsable
del proyecto. Si la enmienda exige migrar datos o comportamientos, DEBE incluir un
plan de transición.

La versión sigue el versionado semántico. Se incrementa la versión mayor ante
eliminaciones o redefiniciones incompatibles, la menor ante adiciones o ampliaciones
sustanciales y la de parche ante aclaraciones sin cambio de significado.

**Versión**: 1.0.0 | **Ratificación**: 2026-11-24 | **Última modificación**: 2026-11-24
