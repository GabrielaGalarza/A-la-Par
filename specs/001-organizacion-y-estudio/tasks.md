# Tareas de implementación de A la Par

**Estado** — Lista de implementación basada en el plan aprobado y en el código actual

[Especificación](spec.md) · [Plan](plan.md) · [Modelo de datos](data-model.md) · [Contratos](contracts/interfaz.md) · [Guía de verificación](quickstart.md)

`[P]` indica trabajo en archivos separados que puede hacerse en paralelo una vez satisfechas sus dependencias. Las tareas de prueba incluyen la evidencia exigida por la constitución.

## Estado de la app actual

Revisión estática de [app.py](../../../A-la-Par-repo/app.py), [jornada.py](../../../A-la-Par-repo/jornada.py), [requirements.txt](../../../A-la-Par-repo/requirements.txt) y [config.toml](../../../A-la-Par-repo/.streamlit/config.toml). **Parcial** indica que existe parte del requisito. **Falta** indica que no se encontró un flujo correspondiente en la app Streamlit. Los 18 requisitos se pudieron contrastar con el código. La aceptación en ejecución queda pendiente y ningún requisito está cubierto por completo.

| Requisito | Estado | Implementado y brecha |
| --- | --- | --- |
| FR-001 | Parcial | Registro con nombre, control de correo duplicado, Argon2, error genérico de ingreso y cierre local. Falta sesión persistida, caducidad y revocación del lado servidor. |
| FR-002 | Parcial | La navegación exige cuenta y las consultas de tareas, reuniones y materiales se filtran por usuario. Falta autorización central en cada operación y en cada petición de descarga. El original se sirve con `st.download_button`. |
| FR-003 | Parcial | Alta y vista de hoy para tareas con fecha y reuniones con hora. Faltan intervalos completos, selección de día, edición, eliminación y cruce de medianoche. |
| FR-004 | Parcial | Los intentos producen estados pendiente, en curso y completada. Repetir abre un nuevo intento. Faltan estado editable independiente del temporizador, prioridad, marca fija y edición horaria. |
| FR-005 | Parcial | Inicio, pausa, reanudación, finalización y tiempo por intento de tarea. Faltan registros manuales, corrección y borrado, tiempo de reuniones, exclusividad por cuenta, control de solapamiento y total de toda la actividad. |
| FR-006 | Parcial | Aviso previo, carga y consulta de PDF, DOCX y TXT, originales en SQLite y descarga. Falta el límite explícito de 10 MB, PNG/JPEG con OCR, validación completa y temas opcionales. El formulario exige actualmente un objetivo textual por archivo. |
| FR-007 | Falta | La app extrae texto para mostrarlo. Falta generación de los cuatro tipos de contenido. |
| FR-008 | Parcial | El extracto PDF incluye rótulos de página. Faltan referencias por elemento y localizadores navegables por formato. |
| FR-009 | Falta | La vista de materiales permite abrir y descargar. Falta el flujo de eliminación con confirmación y retiro de derivados. |
| FR-010 | Falta | No se encontró configuración de disponibilidad. |
| FR-011 | Falta | Se muestran tareas anteriores abiertas. Falta revisión automática y recuperación de vencimientos. |
| FR-012 | Falta | No se encontraron detección ni resolución de superposiciones. |
| FR-013 | Falta | No se encontraron avisos de movimiento o falta de hueco. |
| FR-014 | Falta | No se encontró un historial privado con estado de lectura. |
| FR-015 | Falta | No se encontró reversión de cambios de agenda. |
| FR-016 | Parcial | Listado por estado, tiempos por intento y filtro por fecha prevista. Faltan totales por tarea, recorte de registros por fechas y ambos gráficos. |
| FR-017 | Parcial | Paleta clara azul y menú de cuenta. Faltan logo ALP y conmutador adyacente con preferencia por cuenta. |
| FR-018 | Falta | Existe texto de objetivo asociado a un archivo. Falta gestionar objetivos independientes con estado dentro de un tema. |

Las rutas de implementación son relativas a `A-la-Par-repo`. Los archivos existentes son puntos de partida y las rutas nuevas siguen la estructura del plan. Cada tarea incluye su dependencia directa y la evidencia esperada.

## Fase 1 — Preparación

Base reproducible para el piloto.

- [ ] T001 Tomar `requirements.txt` como base, fijar Python 3.12 y las dependencias de Streamlit, FastAPI, Argon2id, extracción, validación y pruebas en `pyproject.toml` (FR-001–FR-018).
  **Dependencias** — ninguna. **Comprobación** — En un entorno limpio con Python 3.12, instalar las versiones fijadas y ejecutar la prueba básica de arranque e importación.
- [ ] T002 [P] Documentar Tesseract con español e inglés, Ollama local, HTTPS y directorio de datos fuera de OneDrive en `deploy/piloto.md` (FR-002, FR-006, FR-007, FR-011).
  **Dependencias** — ninguna. **Comprobación** — En el host piloto, confirmar HTTPS, ruta SQLite en disco local fuera de OneDrive, idiomas OCR y respuesta del modelo local.
- [ ] T003 [P] Preparar cuentas de prueba, reloj inyectable y archivos sintéticos de PDF, DOCX, TXT, PNG y JPEG en `tests/conftest.py` y `tests/fixtures/` (SC-001, SC-003, SC-004, SC-005).
  **Dependencias** — ninguna. **Comprobación** — Cargar dos cuentas sintéticas, avanzar el reloj sin esperar y abrir los archivos de prueba con pasajes conocidos. Incluir PNG y JPEG.

## Fase 2 — Infraestructura común

Validar los riesgos técnicos y habilitar persistencia, identidad y procesos.

- [ ] T004 Prototipar cookie HTTPS del mismo origen, traspaso al WebSocket, descarga privada y conmutador junto a cuenta sin selectores internos. Registrar el resultado y la alternativa con controles propios en `tests/prototipos/test_streamlit.py` y `deploy/piloto.md` (FR-002, FR-017).
  **Dependencias** — T001. **Comprobación** — Con una sesión del mismo origen, abrir la vista y descargar un archivo de prueba; repetir sin sesión. Cambiar el modo por teclado, revisar foco y contraste y recargar para comprobar la alternativa de interfaz.
- [ ] T005 [P] Implementar conexiones SQLite con WAL local, claves foráneas, consultas parametrizadas, migraciones versionadas y transacciones de escritura con reintentos acotados en `src/alp/persistencia.py` y `migrations/001_base.sql` (FR-002, FR-009, FR-011).
  **Dependencias** — T001. **Comprobación** — Aplicar la migración dos veces sobre una copia, comprobar WAL y claves foráneas y verificar que una escritura fallida no deja filas parciales.
- [ ] T006 Configurar proxy HTTPS para puerta, Streamlit y WebSocket, bloquear acceso público a puertos internos y descartar encabezados de identidad del cliente en `deploy/Caddyfile` (FR-001, FR-002).
  **Dependencias** — T002, T004. **Comprobación** — Ingresar por HTTPS, comprobar el traspaso al WebSocket, verificar que el proxy descarta encabezados de identidad recibidos y que los puertos internos no se exponen.
- [ ] T007 Crear el punto de entrada del trabajador, su reloj, ciclos recuperables y arranque supervisado con la puerta y Streamlit en `src/alp/trabajador.py` y `deploy/piloto.md` (FR-007, FR-011).
  **Dependencias** — T005, T006. **Comprobación** — Arrancar los tres procesos, cerrar el navegador y comprobar que el trabajador sigue ejecutando ciclos y continúa tras un reinicio.

## Fase 3 — US1 · Acceder a mi espacio privado (P1)

Prueba independiente — registrar dos cuentas, usar una sesión vencida y otra revocada, probar enlaces de prueba y cambiar el tema en las tres rutas.

- [ ] T008 [P] [US1] Escribir la matriz de sesión, registro duplicado, credenciales inválidas, propietario, otra cuenta y acceso anónimo en `tests/integracion/test_cuenta.py` (FR-001, FR-002, SC-001).
  **Dependencias** — T003, T007. **Comprobación** — Tras implementar T011–T012, la matriz acepta al titular, rechaza otra cuenta y sesiones inválidas, y verifica que el correo duplicado deja una sola cuenta.
- [ ] T009 [P] [US1] Escribir los escenarios de logo ALP, paleta, conmutador junto al icono, navegación por teclado y persistencia del tema en `tests/navegador/test_cabecera.py` (FR-017).
  **Dependencias** — T007. **Comprobación** — Tras implementar T013, la prueba de navegador localiza logo y control junto a cuenta y verifica teclado, las tres vistas y persistencia al reingresar.
- [ ] T010 [US1] Extender el esquema de `app.py` para migrar cuentas existentes y crear preferencias y sesiones con correo normalizado único y expiración o revocación en `migrations/002_cuenta.sql` (FR-001, FR-017).
  **Dependencias** — T008, T009. **Comprobación** — Migrar una copia sintética de usuarios existentes y comprobar IDs, nombres y posibilidad de ingresar con los hashes preservados. Probar unicidad normalizada y caducidad.
- [ ] T011 [US1] Implementar registro con nombre obligatorio, Argon2id, credenciales genéricas, límite de intentos, CSRF, cookie opaca Secure/HttpOnly/SameSite y revocación en `src/alp/cuenta.py` y `src/alp/puerta.py` (FR-001).
  **Dependencias** — T010. **Comprobación** — Registrar e ingresar, rechazar nombre vacío y credenciales inválidas, comprobar atributos de cookie, revocar al salir y verificar protección CSRF y límite de intentos con pruebas de integración.
- [ ] T012 [US1] Centralizar validación de sesión en cada operación y resolución de recursos por titular, incluidas rutas privadas, respuestas indistinguibles para ausente o ajeno y sin caché en `src/alp/acceso.py` y `src/alp/puerta.py` (FR-002).
  **Dependencias** — T006, T011. **Comprobación** — Con titular, segunda cuenta y sesión inválida, comparar operaciones y enlaces de prueba. Solo el titular recibe contenido y la respuesta privada impide almacenamiento en caché.
- [ ] T013 [US1] Integrar navegación protegida, nombre y cierre de sesión, logo y paleta, control claro/oscuro junto a cuenta y preferencia persistida para formularios, foco y gráficos en `src/alp/ui/app.py` y `src/alp/ui/cabecera.py` (FR-001, FR-017).
  **Dependencias** — T009, T012. **Comprobación** — Recorrer las tres secciones, verificar nombre y ALP, cambiar el modo y volver a entrar con dos cuentas que tengan preferencias distintas.

## Fase 4 — US2 · Planificar mi día y registrar el tiempo (P1)

Prueba independiente — crear, editar y eliminar tarea y reunión desde una cuenta vacía, ajustar su estado o prioridad y comprobar totales manuales y por temporizador.

- [ ] T014 [P] [US2] Escribir escenarios para intervalo inválido, cruce de medianoche, cambio de fecha, tarea fija, segundo temporizador y registros solapados en `tests/integracion/test_mi_dia.py` (FR-003, FR-004, FR-005).
  **Dependencias** — T003, T013. **Comprobación** — La batería comprueba día seleccionado, cruce de medianoche, prioridades, tareas fijas y rechazo de intervalos o temporizadores incompatibles.
- [ ] T015 [US2] Migrar tareas, reuniones e intentos desde `app.py` y `jornada.py` a actividades y registros con titularidad compuesta, zona IANA, revisión de horario, temporizador persistente único y eliminación asociada en `migrations/003_agenda.sql` (FR-002, FR-003, FR-004, FR-005).
  **Dependencias** — T005, T014. **Comprobación** — Migrar tareas, reuniones y sesiones sintéticas. Conservar titulares, vínculos y tiempos válidos y verificar que los registros sin intervalo previsto completo quedan identificados para revisión.
- [ ] T016 [US2] Implementar CRUD y consulta por día local, límites semiabiertos, prioridad baja/media/alta, estado y marca fija en `src/alp/agenda.py` (FR-002, FR-003, FR-004).
  **Dependencias** — T012, T015. **Comprobación** — Crear, editar y eliminar ambos tipos, completar y reabrir una tarea, cambiar prioridad y marca fija y comprobar que una actividad nocturna figura en ambos días.
- [ ] T017 [US2] Implementar alta manual, inicio y parada de temporizador, edición y eliminación de registros, validación transaccional de intervalos y suma por actividad en `src/alp/tiempo.py` (FR-002, FR-005).
  **Dependencias** — T016. **Comprobación** — Guardar, detener, corregir y borrar intervalos para tarea y reunión. Verificar sumas y rechazo de cero, inversión, solapamiento y segundo temporizador desde otra pestaña.
- [ ] T018 [US2] Conectar formularios y vista de fecha con día actual por defecto, estados vacíos, estado, prioridad, marca fija y totales de tareas y reuniones en `src/alp/ui/mi_dia.py` (FR-003, FR-004, FR-005).
  **Dependencias** — T013, T017. **Comprobación** — Desde una cuenta vacía, comprobar el día local inicial y usar los formularios para reproducir el recorrido de agenda y tiempo.

## Fase 5 — US3 · Estudiar con mis materiales (P1)

Prueba independiente — cargar un archivo de cada formato, crear objetivos, generar los cuatro tipos cuando corresponda, localizar referencias y probar ambas decisiones de eliminación.

- [ ] T019 [P] [US3] Escribir escenarios de aviso previo, límite exacto de 10 MB, formatos, carga fallida, citas privadas y localizador de cada formato en `tests/integracion/test_archivos.py` (FR-002, FR-006, FR-008).
  **Dependencias** — T003, T013. **Comprobación** — La batería acepta 10 000 000 bytes, rechaza un byte más y valida aviso previo, los cinco tipos de archivo, errores recuperables y acceso a localizadores.
- [ ] T020 [P] [US3] Escribir escenarios de generación con citas válidas, ajenas o sin respaldo, diagramas no aptos, OCR ilegible y cancelación o eliminación durante generación en `tests/integracion/test_derivados.py` (FR-007, FR-008, FR-009, SC-003, SC-005).
  **Dependencias** — T003, T013. **Comprobación** — La batería cubre los cuatro derivados, cita ajena o sin respaldo, imagen ilegible, fallo de inferencia y generación concurrente con borrado.
- [ ] T021 [P] [US3] Escribir escenarios de creación, edición, reapertura y eliminación de objetivos sin alterar archivos en `tests/integracion/test_objetivos.py` (FR-018).
  **Dependencias** — T013. **Comprobación** — La batería crea y edita dos objetivos, completa y reabre uno y verifica que borrar el otro conserva los archivos.
- [ ] T022 [US3] Migrar los materiales de `app.py` y crear tablas privadas para temas, objetivos, metadatos, BLOB, pasajes, trabajos, derivados y citas con claves compuestas y cascadas en `migrations/004_aprendizaje.sql` (FR-002, FR-006–FR-009, FR-018).
  **Dependencias** — T019, T020, T021. **Comprobación** — Migrar una copia sintética de materiales, conservando dueño, original y objetivo legado cuando existan. Comprobar que los materiales sin tema quedan en Sin tema y que se rechazan vínculos entre cuentas.
- [ ] T023 [P] [US3] Implementar creación y cambio de nombre de temas, asignación o traslado de originales, Sin tema y CRUD de objetivos con estado pendiente/logrado en `src/alp/temas.py` (FR-002, FR-006, FR-018).
  **Dependencias** — T022. **Comprobación** — Crear y renombrar un tema, mover un archivo a otro tema y a Sin tema, y completar, reabrir y borrar objetivos sin modificar archivos.
- [ ] T024 [P] [US3] Validar firma y formato de carga, 10 000 000 bytes, límites de descompresión DOCX y dimensiones de imagen en `src/alp/carga.py` (FR-006).
  **Dependencias** — T022. **Comprobación** — Probar el límite exacto y archivos con extensión inconsistente o dimensiones y expansión fuera de límite. Verificar rechazo con mensaje y reintento sin carga parcial.
- [ ] T025 [P] [US3] Extraer pasajes PDF por página, DOCX por encabezado y párrafo o tabla/fila/columna, TXT por líneas UTF-8 e imagen por región orientada y transcripción OCR. Calibrar legibilidad en español e inglés en `src/alp/extraccion.py` y `tests/fixtures/ocr/` (FR-006, FR-008).
  **Dependencias** — T002, T022. **Comprobación** — Comparar pasajes con página, párrafo o celda, rango de líneas y recuadro OCR orientado. La imagen ilegible queda marcada como insuficiente.
- [ ] T026 [US3] Persistir original completo, asociar el trabajo de extracción en la misma transacción y servir listados, descarga, cita e imagen orientada por el servicio privado en `src/alp/archivos.py` y `src/alp/puerta.py` (FR-002, FR-006, FR-008).
  **Dependencias** — T012, T023, T024, T025. **Comprobación** — Cargar un archivo y verlo listado una sola vez junto con su trabajo. Abrir original y pasajes como titular y comprobar que un fallo previo al guardado no publica una carga incompleta.
- [ ] T027 [US3] Implementar trabajos recuperables con reserva, plazo, reintento y estados de insuficiencia o error, y procesar en el trabajador con límites de ejecución en `src/alp/trabajos.py` y `src/alp/trabajador.py` (FR-006, FR-007, FR-009).
  **Dependencias** — T007, T026. **Comprobación** — Interrumpir el trabajador tras reservar un trabajo y reiniciarlo. Comprobar recuperación sin resultados duplicados y estados visibles ante insuficiencia o fallo.
- [ ] T028 [US3] Solicitar al modelo local resúmenes, fichas, preguntas con respuesta y diagramas con referencias por elemento; validar estructura, pertenencia, citas textuales y respaldo semántico. Descartar evidencia insuficiente y comprobar reserva y original al publicar en `src/alp/generacion.py` (FR-007, FR-008, FR-009).
  **Dependencias** — T020, T027. **Comprobación** — Generar los cuatro formatos en el corpus. Abrir citas por elemento y comprobar que referencias ajenas, insuficientes o sin respaldo no se publican.
- [ ] T029 [US3] Eliminar original, pasajes, reservas y derivados en una transacción tras confirmación, preservarlos al cancelar y evitar republicación tras borrado en `src/alp/archivos.py` (FR-002, FR-009).
  **Dependencias** — T028. **Comprobación** — Cancelar y comprobar que todo sigue accesible. Confirmar mientras se genera y comprobar que ni enlaces antiguos ni resultados tardíos entregan contenido.
- [ ] T030 [US3] Integrar aviso previo de materiales sin datos sensibles de la empresa, formatos y límite, temas y objetivos, estados de trabajo, citas y recuadro OCR, diagramas desde datos validados y diálogo de borrado en `src/alp/ui/aprendizaje.py` (FR-006, FR-007, FR-008, FR-009, FR-018).
  **Dependencias** — T013, T029. **Comprobación** — Desde una cuenta nueva, mostrar el aviso antes del selector y recorrer carga, tema, objetivo, generación, cita, diagrama y ambas opciones de borrado.

## Fase 6 — US4 · Resolver cambios de agenda con control (P2)

Prueba independiente — usar un reloj controlable, probar conflicto y vencimiento con servidor activo o detenido y verificar que se puedan consultar y revertir los avisos.

- [ ] T031 [P] [US4] Escribir casos de límite de siete días, franjas opcionales, conflictos fijos o movibles, prioridad, empate y edición durante la espera en `tests/unidad/test_reprogramacion.py` (FR-010, FR-011, FR-012, SC-004).
  **Dependencias** — T003, T018. **Comprobación** — Con reloj controlado, la batería valida límites del horizonte, intervalos contiguos, prioridades, empate y conservación de horarios fijos.
- [ ] T032 [P] [US4] Escribir casos con reloj de cierre de pestaña, reinicio del servidor, sesiones simultáneas, falta de hueco, historial privado y reversión repetida o bloqueada por edición posterior en `tests/integracion/test_avisos.py` (FR-011, FR-013, FR-014, FR-015, SC-004).
  **Dependencias** — T003, T018. **Comprobación** — La batería cubre vencimiento durante el cierre, reinicio, una sola notificación por disparador y reversión repetida o bloqueada.
- [ ] T033 [US4] Crear disponibilidad, eventos versionados con clave única, horarios anterior y nuevo, resolución y avisos privados con lectura en `migrations/005_reprogramacion.sql` (FR-002, FR-010–FR-015).
  **Dependencias** — T005, T031, T032. **Comprobación** — Aplicar la migración en una copia y comprobar que los avisos se vinculan al dueño y que persiste una sola fila de evento por clave.
- [ ] T034 [US4] Implementar horizonte desde el disparador original, búsqueda del primer intervalo futuro completo sin superposiciones, conservación de duración y franjas en zona local en `src/alp/reprogramacion.py` (FR-010, FR-011).
  **Dependencias** — T033. **Comprobación** — Con y sin franjas, comparar el hueco elegido con una agenda conocida. Debe ser el primer intervalo futuro libre que preserve la duración dentro del horizonte original.
- [ ] T035 [US4] Integrar prioridad, inmovilidad de reuniones y tareas fijas, avisos de dos fijas, empate con elección y revalidación previa al cambio en `src/alp/conflictos.py` (FR-012, FR-013).
  **Dependencias** — T034. **Comprobación** — Verificar prioridad alta frente a baja, reunión contra movible y dos fijas. En empate, editar o completar durante la espera y comprobar la revalidación.
- [ ] T036 [US4] Aplicar resultado y aviso en una transacción, mantener horario y pendiente ante falta de hueco, y permitir reversión idempotente que preserve ediciones e inhiba el mismo disparador en `src/alp/avisos.py` (FR-013, FR-014, FR-015).
  **Dependencias** — T035. **Comprobación** — Verificar que el movimiento y aviso se guardan juntos, la falta de hueco conserva la tarea y el deshacer preserva las ediciones compatibles. Repetir y comprobar el mismo resultado.
- [ ] T037 [US4] Conectar revisión de conflictos ante cambios y recuperación de vencimientos al inicio del trabajador, cada minuto y al abrir sesión válida, sin duplicar avisos ni mover tareas realizadas, eliminadas o fijas, en `src/alp/trabajador.py`, `src/alp/agenda.py` y `src/alp/ui/app.py` (FR-011, FR-012, FR-013).
  **Dependencias** — T007, T036. **Comprobación** — Cerrar pestaña, repetir con servidor detenido y volver con sesión válida. Comprobar recuperación dentro del horizonte original, aviso único y respeto de las exclusiones.
- [ ] T038 [US4] Integrar edición de disponibilidad, elección en empate, historial con lectura y Deshacer reprogramación dentro de A la Par en `src/alp/ui/disponibilidad.py` y `src/alp/ui/avisos.py` (FR-010, FR-012, FR-014, FR-015).
  **Dependencias** — T013, T037. **Comprobación** — Configurar franjas, resolver un empate y consultar avisos antes y después de leerlos. Deshacer desde el historial y comprobar el horario restaurado.

## Fase 7 — US5 · Revisar mi avance (P2)

Prueba independiente — preparar una tarea realizada con registros de 20 y 30 minutos y otra pendiente sin registros; comprobar 50 y 0 minutos, filtro, reapertura y ambos gráficos.

- [ ] T039 [US5] Escribir escenarios de totales, filtro que corta intervalos, cero, reapertura, correcciones, cuenta ajena y coherencia visual y textual en `tests/integracion/test_avance.py` (FR-002, FR-016, SC-005).
  **Dependencias** — T003, T018. **Comprobación** — La batería compara 50 y 0 minutos, intervalo cortado, conteos por estado, cambios posteriores, gráficos y aislamiento entre cuentas.
- [ ] T040 [US5] Calcular conteo por estado actual y minutos por tarea desde registros vigentes, con intersección por fechas locales en `src/alp/avance.py` (FR-002, FR-016).
  **Dependencias** — T039. **Comprobación** — Con registros de 20 y 30 minutos, otra tarea con cero y una reunión, comprobar totales y recorte en fechas locales, y que el filtro mantiene el conteo por estado actual.
- [ ] T041 [US5] Mostrar ambos gráficos, valores textuales, estados vacíos y filtro de tiempo en `src/alp/ui/mi_avance.py`, manteniendo el tiempo de reuniones en Mi día (FR-016).
  **Dependencias** — T013, T040. **Comprobación** — Comparar los dos gráficos y sus valores textuales con los datos de prueba, incluyendo cambios de estado, correcciones y tiempo de reunión solo en Mi día.

## Fase 8 — Verificación transversal

Reunir evidencia de los cinco principios y de los criterios de éxito del piloto.

- [ ] T042 Ejecutar la matriz integral de permisos con dos cuentas y sesiones ausente, caducada o revocada para cada tipo de recurso y enlaces directos, incluidos OCR, derivados, objetivos y avisos en `tests/navegador/test_privacidad.py` (FR-002, SC-001).
  **Dependencias** — T018, T030, T038, T041. **Comprobación** — Registrar resultado por recurso y operación. Exigir 100 % de operaciones válidas para el titular y 100 % de denegaciones sin datos ni metadatos para los demás.
- [ ] T043 [P] Preparar y ejecutar la prueba de jornada con cinco personas y registrar el umbral de 4 de 5 en cinco minutos en `tests/aceptacion/jornada.md` (SC-002).
  **Dependencias** — T018. **Comprobación** — Conservar los cinco tiempos y verificar que al menos cuatro personas completan el recorrido en cinco minutos sin asistencia.
- [ ] T044 [P] Medir p95 de navegación y mutaciones simples con 10 sesiones y 200 actividades por cuenta, y duración separada de OCR e inferencia, en `tests/rendimiento/test_piloto.py` (Plan técnico, rendimiento del piloto).
  **Dependencias** — T030, T038, T041. **Comprobación** — Registrar el hardware, verificar p95 inferior a 2 s para navegación y mutaciones simples y reportar OCR e inferencia por separado.
- [ ] T045 Integrar los recorridos de la guía de verificación y registrar resultados para FR-001 a FR-018, SC-001 a SC-005 y principios I a V en `tests/aceptacion/resultados.md`.
  **Dependencias** — T042, T043, T044. **Comprobación** — Cerrar la matriz de trazabilidad con resultado y evidencia por requisito, criterio de éxito y principio. Reproducir cada recorrido de quickstart.md.

## Dependencias y trabajo en paralelo

- Fase 1 → Fase 2 → US1. T004 depende de T001; T005 puede avanzar junto con T004. T006 requiere el prototipo y la preparación del piloto. T007 requiere la base persistente y el proxy.
- US1 → US2 y US3. En US1, T008 y T009 se pueden redactar en paralelo. En US4 y US5, T031, T032 y T039 se pueden preparar en paralelo después de T018. En US2, T014 puede prepararse mientras se define el esquema de agenda. En US3, T019–T021 se pueden redactar en paralelo y T023–T025 se pueden desarrollar en paralelo después de T022.
- US2 → US4 y US5. En US4, T031 y T032 pueden prepararse en paralelo. En US5, T039 puede prepararse mientras se implementan las reglas automáticas de US4, usando actividades y registros de US2. Las integraciones que tocan la puerta, el trabajador o la navegación común se coordinan en orden para evitar escrituras simultáneas.
- La verificación transversal requiere las cinco historias. Las mediciones de usabilidad y de rendimiento pueden prepararse en paralelo con datos y entornos separados.

## Estrategia de implementación

Empezar por T001 para fijar el entorno y habilitar T004. El prototipo T004 valida primero sesión, descarga y cambio de tema. El primer incremento utilizable reúne la cuenta y Mi día. Según el orden del plan, completar luego reprogramación y Mi avance, y sumar el Espacio de aprendizaje como incremento independiente. El piloto completo incluye las cinco historias. La integración requiere evidencia de las pruebas que correspondan a los principios afectados.
