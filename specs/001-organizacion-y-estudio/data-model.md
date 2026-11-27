# Modelo de datos de A la Par

| Entidad | Campos principales y vínculos |
| --- | --- |
| Cuenta | ID, nombre obligatorio, correo normalizado único, hash de contraseña, zona IANA, modo claro/oscuro. |
| Sesión | ID, cuenta, hash de token, vencimiento y revocación. |
| Actividad | Cuenta, tipo tarea/reunión, título, inicio y fin UTC, estado, prioridad, marca fija y revisión de horario. Las reuniones siempre son fijas a efectos automáticos. |
| Registro y temporizador | Cuenta, actividad e inicio/fin UTC. Un temporizador activo por cuenta. Una actividad eliminada retira sus registros y temporizador. |
| Disponibilidad | Cuenta, día, inicio/fin locales. Ausencia de franjas significa disponibilidad sin límites definidos por la cuenta. |
| Tema y objetivo | Tema con nombre y cuenta. Objetivo con tema, título, estado pendiente/logrado y cuenta. |
| Archivo y original | Cuenta, tema opcional, nombre, tipo validado, tamaño, estado y contenido binario separado de metadatos. |
| Pasaje | Cuenta y archivo, orden, texto, tipo de localizador y sus datos. Región OCR como coordenadas relativas a la vista orientada. |
| Trabajo de aprendizaje | Cuenta y archivo, tipo, estado, intento y plazo de reserva. |
| Derivado y referencia | Cuenta y archivo, tipo y elementos validados. Cada elemento referencia uno o más pasajes del mismo archivo y cuenta. |
| Evento y aviso | Cuenta, actividades implicadas, clave única por tipo y revisión de horario, estado, horarios anterior y nuevo, resolución, fecha y lectura. |

- Usar relaciones con cuenta y claves compuestas donde corresponda para impedir referencias cruzadas. Validar fin posterior al inicio. La validación de superposición de registros se ejecuta en la misma transacción que el alta o la edición.
- Una tarea pasa de pendiente a realizada y puede reabrirse. Un objetivo pasa de pendiente a logrado y puede reabrirse. Reprogramar solo modifica el horario. Sin hueco se conservan horario, revisión y estado de tarea.
- El evento de agenda puede quedar esperando elección, sin hueco, aplicado o revertido. Una mudanza y su aviso se confirman juntos. La reversión compara revisión y marca de aplicación. El aviso conserva su lectura independientemente del estado del evento.
- El trabajo de estudio pasa de pendiente a en curso y luego a disponible, insuficiente o fallido. Si vence una reserva sin resultado, se puede recuperar sin duplicar publicaciones. Borrar el archivo elimina original, pasajes, trabajos y derivados asociados. La publicación exige que original y reserva sigan vigentes.
- Los valores de **Mi avance** se calculan por cuenta desde tareas y registros. Intersectar intervalos con las fechas seleccionadas para el gráfico de tiempo y agrupar las tareas por estado actual para el gráfico de conteo.
