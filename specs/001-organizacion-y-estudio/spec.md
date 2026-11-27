# Especificación funcional de A la Par

**Funcionalidad** — Organización personal y estudio  
**Fecha** — 2026-11-24  
**Estado** — Borrador para revisión  
**Base** — Descripción del producto y [constitución v1.0.0](../../.sd3/memory/constitution.md)

A la Par reúne la planificación de la jornada, el estudio con materiales propios y la revisión del tiempo dedicado. El recorrido comienza con el registro y el inicio de sesión. La cuenta autenticada puede navegar entre **Mi día**, **Espacio de aprendizaje** y **Mi avance**.

## Escenarios de usuario y pruebas

### Historia 1 — Acceder a mi espacio privado (P1)

**Valor** — Crear una cuenta y retomar la jornada o el estudio desde un espacio propio.  
**Prueba independiente** — Usar dos cuentas y una sesión cerrada con recursos de prueba en una de las cuentas.

1. Dado un nombre y un correo válido sin registrar, cuando la persona crea su cuenta e inicia sesión con sus credenciales, puede abrir las tres secciones y consultar su nombre en el menú de cuenta. Un nombre vacío se rechaza. Las credenciales inválidas impiden el acceso y muestran un mensaje genérico. Registrar el mismo correo dos veces conserva una sola cuenta. (FR-001)
2. Dados recursos de una cuenta, cuando su propietaria los lista, abre, modifica o descarga según corresponda, puede operar sobre ellos. Si la otra cuenta o una persona sin sesión intenta realizar las mismas operaciones o abre un enlace copiado, A la Par deniega el acceso sin entregar contenido ni metadatos. Esto incluye citas, diagramas y avisos. (FR-002)
3. Dada una sesión activa, cuando la persona cierra sesión o la sesión expira, las secciones privadas y los enlaces directos vuelven a exigir autenticación. (FR-001, FR-002)

4. En cualquiera de las tres secciones se reconoce el logo **ALP** y la identidad celeste y azul oscuro. Al accionar el selector junto al icono de cuenta, la interfaz cambia entre claro y oscuro. Al iniciar sesión de nuevo se recupera la preferencia. (FR-017)

### Historia 2 — Planificar mi día y registrar el tiempo (P1)

**Valor** — Ver qué tengo previsto y cuánto tiempo dediqué a cada actividad.  
**Prueba independiente** — Crear una tarea y una reunión desde una cuenta vacía, editar sus horarios y registrar sesiones de trabajo.

1. Cuando la persona crea una tarea pendiente y una reunión para el mismo día, ambas aparecen en **Mi día** con sus horarios. Puede editarlas y eliminarlas, completar y reabrir la tarea, cambiar su prioridad y marcarla o desmarcarla como fija. (FR-003, FR-004)
2. Dada una tarea o reunión propia, cuando registra tiempo manualmente o detiene el temporizador, aparece el registro correspondiente. Si lo corrige o elimina, el total refleja la operación. (FR-005)
3. Si intenta guardar una actividad cuyo fin no es posterior al inicio, A la Par rechaza el horario e indica cómo corregirlo. (FR-003)
4. Si intenta iniciar un segundo temporizador mientras hay uno activo, A la Par conserva el primero y pide detenerlo antes de iniciar otro. Los registros con duración cero, negativa o con intervalos superpuestos se rechazan con un mensaje. (FR-005)

### Historia 3 — Estudiar con mis materiales (P1)

**Valor** — Reutilizar mis archivos como material de estudio y comprobar de dónde salen las explicaciones.  
**Prueba independiente** — Cargar un documento de prueba con páginas identificables, generar los formatos disponibles y probar ambas opciones de eliminación.

1. Antes de seleccionar un archivo, la persona ve el aviso de usar solo material de aprendizaje sin datos sensibles de la empresa. Cuando carga un PDF con texto seleccionable, DOCX, TXT o una imagen con texto legible (PNG o JPEG), de hasta 10 MB, y le asigna un tema, puede encontrarlo por ese tema, abrirlo, descargarlo y moverlo a otro tema. También puede renombrar un tema y encontrar sus archivos con el nuevo nombre, o cargar un archivo sin asignación y encontrarlo en **Sin tema**. (FR-006)
2. Desde un archivo con contenido suficiente, la persona puede solicitar un resumen, fichas, preguntas o un diagrama si el texto describe relaciones o una secuencia. Cada afirmación, pregunta con su respuesta o elemento del diagrama referencia el archivo y su pasaje. Al abrir la referencia se muestra un extracto y se identifica la página del PDF, el encabezado y párrafo o celda del DOCX, las líneas del TXT o la región resaltada de la imagen. Una imagen sin texto legible muestra un aviso y no produce derivados. Si el diagrama carece de respaldo suficiente, A la Par informa el motivo y conserva los resultados anteriores. (FR-007, FR-008)
3. Al solicitar la eliminación de un archivo, el aviso enumera sus tipos de contenidos derivados y ofrece **Confirmar eliminación** y **Volver atrás**. Volver atrás conserva el archivo y sus derivados. Confirmar elimina el archivo y todos sus derivados, incluidos los diagramas, y sus enlaces dejan de entregar contenido. (FR-009)

4. Dado un tema propio, cuando la persona crea dos objetivos, edita uno y marca el otro como logrado, ambos reflejan el cambio al volver al tema. Puede reabrir o eliminar un objetivo sin afectar los archivos del tema. (FR-018)

### Historia 4 — Resolver cambios de agenda con control (P2)

**Valor** — Recuperar tiempo cuando se vence una tarea o se superponen horarios, con visibilidad de los cambios.  
**Prueba independiente** — Preparar tareas vencidas y agendas con conflictos, con y sin franjas configuradas, y revisar los avisos como titular.

1. Si vence una tarea pendiente que puede moverse, A la Par busca un horario libre. Con franjas configuradas ubica la tarea íntegramente dentro de una franja habilitada. Sin franjas configuradas puede reprogramar aplicando las demás reglas. Una tarea fija conserva su horario. (FR-004, FR-010, FR-011)
2. Ante una superposición de tareas movibles con distinta prioridad, se conserva la de mayor prioridad. Si tienen igual prioridad, sus horarios se conservan hasta que la persona elige cuál priorizar. Si una actividad es fija, conserva su horario. Si ambas son fijas, A la Par conserva ambos horarios y avisa qué actividades se superponen. (FR-012, FR-013)
3. Si encuentra un horario permitido, A la Par avisa dentro de la plataforma qué tarea movió y muestra las fechas y horas anterior y nueva. Si no hay horario permitido, conserva el horario actual y el estado pendiente de la tarea y lo informa. Los avisos de conflictos, cambios e intentos fallidos siguen disponibles después de marcarlos como leídos. (FR-013, FR-014)
4. Desde un aviso de cambio, **Deshacer reprogramación** restaura el horario anterior y conserva las ediciones posteriores compatibles. Si la persona cambió manualmente el horario o eliminó la tarea, A la Par conserva esa decisión e informa que no pudo restaurar el horario. Repetir una reversión ya aplicada conserva el mismo resultado. (FR-015)

5. Si una tarea movible vence mientras la app está cerrada, al volver a iniciar sesión o reabrir la app con sesión válida se procesa el vencimiento pendiente. Si hay una franja válida futura dentro del horizonte, se mueve y se avisa. En caso contrario, conserva horario y estado pendiente y se avisa. Reabrir nuevamente sin cambios no duplica el aviso. (FR-011, FR-013, FR-014)

### Historia 5 — Revisar mi avance (P2)

**Valor** — Entender qué terminé, qué sigue pendiente y cuánto tiempo dediqué a cada tarea.  
**Prueba independiente** — Preparar tareas realizadas y pendientes con registros conocidos en fechas distintas y comparar los totales.

1. Con una tarea realizada con registros de 20 y 30 minutos y una tarea pendiente sin registros, **Mi avance** identifica sus estados, muestra 50 y 0 minutos respectivamente y presenta dos gráficos con un conteo de 1 realizada y 1 pendiente y barras de 50 y 0 minutos por tarea. El tiempo de las reuniones se consulta en **Mi día**. Si la persona reabre la tarea realizada, aparece entre las pendientes con el mismo tiempo registrado. (FR-016)
2. Al filtrar por un intervalo de fechas, solo se suman los minutos dedicados dentro de ese intervalo. Las correcciones del tiempo se reflejan al volver a consultar la vista. (FR-016)

### Casos límite

- Una cuenta nueva muestra estados vacíos en las tres secciones y ofrece las acciones de crear una actividad o cargar un archivo donde correspondan. (FR-003, FR-006, FR-016)
- Horarios contiguos se consideran compatibles. Las actividades que cruzan medianoche aparecen en cada día que ocupan y conservan la fecha y hora correctas. (FR-003, FR-012)
- Si una carga falla o el archivo está fuera de los límites admitidos, se informa el motivo y se puede reintentar sin que aparezca una carga incompleta. Si falla una generación, se informa y se conservan el original y los resultados anteriores. (FR-006, FR-007)
- Si se confirma la eliminación mientras se genera un derivado, al completarse la eliminación ningún resultado de esa solicitud queda accesible. (FR-009)
- Si se modifica una tarea mientras está pendiente una elección de prioridad, A la Par vuelve a comprobar el conflicto antes de moverla. Una tarea completada, eliminada o marcada como fija durante la espera queda fuera de ese movimiento. (FR-011, FR-012)

## Requisitos

La primera versión cubre el uso individual. Quedan fuera el uso compartido entre cuentas, las invitaciones a reuniones, la sincronización con calendarios externos y los avisos por correo de reprogramación.

### Requisitos funcionales

**Cuenta y acceso**

- **FR-001 — Registro y sesión (principio I).** Permitir registro con nombre obligatorio, correo único y contraseña, inicio y cierre de sesión. Rechazar credenciales inválidas con un mensaje genérico y volver a exigir autenticación cuando la sesión caduque o se cierre.
- **FR-002 — Titularidad (principios I, II y V).** El servidor debe determinar la titularidad y comprobar sesión y propiedad en cada operación aplicable de listado, consulta, creación, modificación, eliminación, generación o descarga. Esto incluye tareas, reuniones, registros de tiempo, temas, archivos, derivados, referencias, objetivos, ajustes personales, datos de avance y avisos. La comprobación se aplica a enlaces directos y deniega el acceso sin revelar contenido ni metadatos. Los derivados conservan la titularidad del archivo original.

**Mi día**

- **FR-003 — Agenda (principio I).** Mostrar tareas y reuniones propias para la fecha seleccionada, con el día actual como valor inicial. Permitir crear, editar y eliminar ambos tipos con título e intervalo de inicio y fin, y validar que el fin sea posterior al inicio. Si el intervalo cruza medianoche, mostrar la actividad en los días que ocupa.
- **FR-004 — Estado, prioridad y tareas fijas (principios I y IV).** Permitir marcar tareas como realizadas o pendientes, asignar prioridad baja, media o alta, marcar o desmarcar una tarea como fija y editar manualmente su horario.
- **FR-005 — Tiempo dedicado (principio I).** Permitir registrar intervalos manualmente o con un temporizador para una tarea o reunión propia, y editar o eliminar registros guardados. Admitir un temporizador activo por cuenta. Rechazar intervalos vacíos, invertidos o superpuestos con otros registros de la cuenta. Mostrar el total como la suma de los registros guardados de la actividad.

**Espacio de aprendizaje**

- **FR-006 — Archivos y temas (principio I).** Permitir cargar, listar, abrir y descargar archivos propios, crear y renombrar temas y asignar o cambiar el tema de cada archivo. Mostrar los archivos sin asignación en **Sin tema**. Informar formatos y límite antes de la carga, y explicar fallas o rechazos sin dejar archivos incompletos disponibles. Admitir PDF con texto seleccionable, DOCX, TXT e imágenes PNG o JPEG con texto legible, hasta 10 MB por archivo. Antes de seleccionar o enviar archivos, mostrar el aviso de usar solo material de aprendizaje sin datos sensibles de la empresa. Si una imagen carece de texto legible, informar el motivo e impedir la generación desde esa imagen.
- **FR-007 — Generación (principios I y II).** Permitir solicitar resúmenes, fichas de estudio, preguntas con respuesta de referencia y diagramas a partir de un archivo propio por solicitud. Ofrecer el diagrama cuando el material permita representar relaciones o secuencias sustentadas. Informar cuando falte respaldo o falle la generación, y conservar el original y los resultados previos.
- **FR-008 — Referencias verificables (principios I y II).** Asociar a las afirmaciones, preguntas con sus respuestas y elementos relevantes de cada diagrama una referencia al archivo y al pasaje de apoyo. Mostrar un extracto y un localizador según el formato. PDF usa el número de página del archivo. DOCX usa encabezado si existe y número de párrafo en orden de lectura, o número de tabla, fila y columna. TXT usa rango de líneas desde 1. Las imágenes usan un recuadro sobre la región del original orientado para lectura, junto con la transcripción. Permitir consultar el pasaje con los permisos del archivo original.
- **FR-009 — Eliminación confirmada (principios I y III).** Antes de eliminar un archivo, advertir que se borrarán los resúmenes, fichas, preguntas y diagramas asociados y ofrecer **Confirmar eliminación** y **Volver atrás**. Al confirmar, eliminar el archivo y todos sus derivados y retirar su acceso directo, incluso para resultados de solicitudes en curso. Al volver atrás, cerrar el aviso y conservar todo.

**Reprogramación y avisos**

- **FR-010 — Disponibilidad (principio IV).** Permitir configurar días de la semana y franjas opcionales. Si hay franjas configuradas, el intervalo completo de la tarea debe quedar dentro de una franja habilitada. Sin franjas configuradas se aplican las demás reglas de agenda.
- **FR-011 — Disparadores (principio IV).** Buscar un horario nuevo cuando termina el intervalo de una tarea pendiente que puede moverse o surge una superposición que admite resolución. Conservar la duración prevista y buscar el primer intervalo futuro libre y permitido dentro del horizonte definido en Supuestos. Excluir del movimiento automático las reuniones y las tareas fijas, realizadas o eliminadas. Al abrir la app con sesión válida, recuperar vencimientos ocurridos mientras estaba cerrada. Buscar únicamente horarios futuros dentro del horizonte original de siete días desde el disparador.
- **FR-012 — Conflictos (principios IV y V).** Cuando dos tareas movibles se superponen, conservar la de mayor prioridad. Si empatan, solicitar una elección dentro de A la Par, conservar ambos horarios mientras espera y comprobar que el conflicto siga vigente antes de mover la otra. Ante un conflicto con una actividad fija, buscar horario para la movible. Si ambas son fijas, conservar ambos horarios y avisar con los títulos y horarios. La nueva ubicación debe quedar libre de superposiciones en la agenda.
- **FR-013 — Resultado de la búsqueda (principios IV y V).** Si se aplica un cambio, avisar a la cuenta propietaria e indicar la tarea, su fecha y hora anteriores y las nuevas. Si se agota la búsqueda, conservar el horario y el estado pendiente e identificar la tarea en un aviso que explique que no se encontró un horario permitido.
- **FR-014 — Historial de avisos (principios I y V).** Entregar los avisos de reprogramación solo dentro de A la Par. Permitir abrirlos y marcarlos como leídos. Conservar para su consulta los cambios, los conflictos que requieren intervención y los intentos sin horario en un historial privado.
- **FR-015 — Reversión (principios IV y V).** Incluir **Deshacer reprogramación** en cada aviso de cambio aplicado. Restaurar el horario anterior y conservar las ediciones posteriores de la persona. Si una edición posterior impide restaurar una tarea, indicar cuál y conservar la edición. Una reversión repetida no vuelve a mover la tarea. El mismo disparador ya deshecho no vuelve a aplicar el cambio por sí solo.

**Mi avance**

- **FR-016 — Consulta de avance (principio I).** Mostrar las tareas propias agrupadas por su estado actual y el tiempo registrado para cada una, incluido cero. El filtro opcional limita los minutos sumados a la parte del intervalo de tiempo registrado que cae dentro de las fechas seleccionadas. Sin filtro, mostrar los totales históricos. Mostrar un gráfico de conteo por estado y otro de tiempo registrado por tarea. El filtro modifica los tiempos y conserva el conteo por estado actual. Mostrar los valores también como texto. El tiempo de reunión queda en **Mi día**. Mantener visibles las tareas sin registros y reflejar los cambios de estado y las correcciones de tiempo.

**Identidad visual y objetivos de aprendizaje**

- **FR-017 — Identidad y tema (principio I para la preferencia).** Mostrar el logo ALP y la paleta celeste y azul oscuro en la interfaz. En la cabecera autenticada, ubicar un control claro/oscuro junto al icono de cuenta. Aplicar el modo a las tres secciones y guardar la preferencia por cuenta.
- **FR-018 — Objetivos por tema (principio I).** Permitir crear, consultar, editar y eliminar objetivos propios con título y estado pendiente o logrado, dentro de un tema propio. Permitir completar y reabrir un objetivo. Eliminar un objetivo conserva los archivos del tema.

### Entidades principales

| Entidad | Información y relación |
| --- | --- |
| Cuenta | Nombre, correo, sesión y modo visual. Titular de los recursos privados y las preferencias. |
| Tarea | Título, intervalo previsto, estado, prioridad y marca de horario fijo. |
| Reunión | Título e intervalo previsto. Se considera fija a efectos de la agenda. |
| Registro de tiempo | Actividad, inicio y fin del tiempo dedicado. |
| Tema y archivo | Tema personal opcional y archivo de la cuenta que lo cargó. |
| Objetivo | Tema propio, título y estado pendiente o logrado. |
| Derivado y referencia | Resumen, ficha, pregunta o diagrama, con archivo de origen y pasajes verificables. |
| Disponibilidad | Días y franjas opcionales de la cuenta. |
| Aviso | Resultado o conflicto de agenda, tareas afectadas, horarios aplicables y estado de lectura. |

## Criterios de éxito

### Resultados medibles

- **SC-001 — Acceso privado.** El 100 % de los intentos de la matriz de pruebas desde otra cuenta o sin sesión se deniega sin exponer contenido ni metadatos. El 100 % de las operaciones válidas de la cuenta propietaria se completa con datos de prueba válidos.
- **SC-002 — Organización de la jornada.** Al menos 4 de 5 personas en una prueba guiada por objetivos y sin asistencia crean una tarea y una reunión y registran tiempo en un máximo de 5 minutos tras iniciar sesión.
- **SC-003 — Estudio verificable.** En un conjunto de prueba con al menos un archivo de cada formato admitido que incluyan casos aptos y no aptos para diagramas, el 100 % de los derivados publicados referencia pasajes localizables. El conjunto prueba los cuatro tipos de derivados y el aviso ante material insuficiente.
- **SC-004 — Control de agenda.** El 100 % de los casos de prueba de vencimiento, prioridades distintas, empate, actividades fijas y ausencia de horario respeta la regla correspondiente. Cada cambio aplicado queda visible en el historial con su acción de reversión.
- **SC-005 — Eliminación y avance.** El 100 % de los casos de prueba conserva el archivo y sus derivados al volver atrás y los retira al confirmar. Los estados, totales y ambos gráficos de **Mi avance** coinciden con los valores esperados en todos los casos de prueba con registros conocidos.

## Supuestos

- Se usa registro con correo y contraseña. El borrador cubre el acceso básico de una persona por cuenta.
- Cada tarea parte como pendiente, movible y con prioridad media. Cada reunión conserva su horario ante cambios automáticos y se administra manualmente. El tiempo de reunión se registra en **Mi día**. **Mi avance** se concentra en tareas.
- La agenda usa la zona horaria de la cuenta. Cada búsqueda automática recorre hasta 7 días desde el disparador y toma el primer intervalo futuro libre que quepa completo. Un horario que termina exactamente cuando comienza otro es compatible.
- Cada archivo tiene un tema opcional. TXT admite UTF-8 y las imágenes admitidas son PNG y JPEG. Se interpreta 10 MB como 10 000 000 bytes. Los diagramas iniciales muestran relaciones o secuencias de un archivo.

### Dudas para revisar

- Para una versión posterior queda abierta la incorporación de PDF escaneados, presentaciones y visualizaciones de reuniones en **Mi avance**.
