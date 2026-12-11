# Plan técnico de A la Par

**Rama** — main  
**Especificación** — [Organización personal y estudio](spec.md)  
**Estado** — Para revisión antes de implementar

## Resumen

Una aplicación Python con interfaz Streamlit, servicios de dominio y una base SQLite privada en disco local. Un servicio web Python pequeño valida sesiones y sirve archivos privados. Un proceso independiente ejecuta las revisiones de agenda y los trabajos de aprendizaje mientras el servidor está operativo.

## Contexto técnico

- Python 3.12 como base, Streamlit con versión fijada al implementar, FastAPI como puerta de cuenta y descargas, SQLite mediante sqlite3. El proxy expone un solo origen HTTPS y el puerto interno de Streamlit queda inaccesible desde fuera.
- SQLite con WAL en disco local fuera de OneDrive, claves foráneas por conexión, consultas parametrizadas y migraciones versionadas. Guardar los originales limitados a 10 MB como BLOB en tablas separadas de metadatos. Eliminar original y derivados en una transacción.
- Extracción con pypdf, python-docx y decodificador UTF-8. Imágenes con Pillow y Tesseract local, idiomas español e inglés. Generación inicial con Ollama local, salida estructurada y validación con Pydantic. Sin transferencia externa de materiales.
- Un host para el piloto. Probar con pytest, pruebas de navegador y reloj controlable. Objetivos iniciales de planificación para el piloto, medir p95 inferior a 2 s para navegación y mutaciones simples con 10 sesiones y agenda de 200 actividades por cuenta. Mostrar estado de trabajos largos y medir OCR e inferencia aparte con el hardware elegido.

## Verificación de la constitución

| Principio | Decisión de diseño | Evidencia prevista |
| --- | --- | --- |
| I. Privacidad | Identidad del servidor, propiedad controlada en toda operación y descarga privada por sesión. | Matriz con titular, segunda cuenta y sesión ausente, caducada o revocada. Incluye enlaces, citas, miniaturas, objetivos, avance y avisos. |
| II. Trazabilidad | Referencias validadas que apuntan a pasajes propios del original. | Casos de los cuatro formatos, cita inexistente o ajena, cita existente sin respaldo y texto insuficiente. |
| III. Eliminación | Confirmación explícita y eliminación transaccional. El trabajador comprueba vigencia antes de publicar. | Cancelación, confirmación y carrera con generación. Probar enlaces antiguos. |
| IV. Agenda | Motor de reglas con revisión de horarios y operaciones repetibles sin duplicar efectos. | Probar vencimientos, reinicio, prioridades, franjas, reuniones fijas, ausencia de hueco y reversión. |
| V. Avisos | Aviso privado guardado en la misma transacción que el resultado y conservado tras su lectura. | Historial, cambio de lectura, reversión desde el aviso y aislamiento entre cuentas. |

La revisión posterior al diseño mantiene cobertura para los cinco principios. La implementación deberá aportar la evidencia indicada antes de integrar cambios.

## Estructura del proyecto

- Diseño de esta funcionalidad en [investigación](research.md), [modelo de datos](data-model.md), [contratos](contracts/interfaz.md) y [guía de verificación](quickstart.md).
- Código previsto en `src/alp/` con módulos para cuenta, agenda, aprendizaje, persistencia y el trabajador. Vistas Streamlit en `src/alp/ui/`. Migraciones en `migrations/` y pruebas en `tests/`.
- Despliegue de un host con proxy, servicio web, Streamlit y trabajador. El directorio de datos queda fuera de rutas públicas y del repositorio.

## Fase 0 — Decisiones técnicas

Se resolvieron en [research.md](research.md) los localizadores por formato, el procesamiento local, el tratamiento de vencimientos y las pruebas tempranas de integración con Streamlit.

## Fase 1 — Diseño

### Cuenta e interfaz

Registro con nombre, correo y contraseña. La puerta web guarda hashes Argon2id y emite una cookie de sesión opaca, Secure, HttpOnly y SameSite. Los formularios de mutación HTTP aplican protección CSRF y el inicio de sesión limita intentos. En el proxy, borrar encabezados de identidad recibidos del cliente y entregar a Streamlit solo la credencial de sesión validada por la puerta interna, también durante la negociación WebSocket. Cada operación vuelve a validar vigencia y titularidad en servidor. Cerrar sesión revoca la sesión persistida. Los enlaces privados requieren la cookie en cada petición y responden sin caché compartida. Los archivos privados no pasan por rutas públicas de medios de Streamlit.

La cabecera común muestra ALP, celeste y azul oscuro, el control claro/oscuro y el icono de cuenta. Persistir la preferencia por cuenta y aplicarla a cabecera, fondo, formularios, foco y gráficos. Hacer primero un prototipo de cambio de tema mediante un componente público de Streamlit y estilos controlados por la app, sin depender de selectores internos. Si la versión fijada no permite cambiar los widgets nativos de modo completo, usar controles tematizados propios en las superficies necesarias. Validar teclado, foco, contraste y recarga antes de cerrar esta decisión de interfaz.

### Agenda, tiempo y reanudación

El motor compara intervalos semiabiertos y guarda instantes UTC con zona IANA en la cuenta para horarios y franjas. Los cambios de agenda revisan conflictos de inmediato. El trabajador consulta vencimientos pendientes al arrancar y periódicamente cada minuto. Con la pestaña cerrada y el servidor activo sigue funcionando. Si también se detiene el servidor, el trabajador recupera los vencimientos al reiniciar desde las filas persistidas. Al abrir una sesión válida se ejecuta la misma revisión para la cuenta antes de mostrar los avisos. No se necesita una sesión abierta para mantener el ciclo del servidor.

Buscar desde el momento actual hasta siete días después del disparador original, preservando duración y descartando cualquier intervalo vencido o incompatible. Las reuniones y tareas fijas conservan su horario. En empate se espera la decisión y después se revalida. Si los siete días se agotaron durante el cierre o no cabe la tarea, se conserva el horario y el estado pendiente y se registra un aviso. Proteger el movimiento y el aviso con una transacción y una clave única de evento. Una revisión posterior del mismo evento no vuelve a generar efectos. Deshacer compara la revisión del horario y respeta las ediciones manuales posteriores. Los totales y gráficos se calculan desde registros vigentes y el filtro recorta intervalos en la zona de la cuenta.

### Carga, OCR y generación

Antes del selector se muestra el aviso sobre materiales de aprendizaje sin datos sensibles de la empresa. Validar tamaño y formato real, limitar tamaño descomprimido de DOCX y dimensiones de imágenes, y realizar procesamiento acotado en el trabajador. Para PNG/JPEG, orientar la imagen según sus metadatos, conservar el original, generar una vista normalizada, reconocer palabras con Tesseract y agruparlas en líneas y regiones. Guardar las coordenadas relativas a la vista normalizada y la transcripción. Retroalimentar legibilidad insuficiente y excluir del uso los pasajes dudosos.

Extraer pasajes con localizadores estables y seleccionar evidencia del único archivo autorizado. Solicitar contenido estructurado al modelo local con identificadores de pasaje por afirmación, ficha, pregunta con respuesta y nodo o relación de diagrama. Tratar los documentos como datos y ejecutar la inferencia sin herramientas. El servidor comprueba estructura, pertenencia, citas literales y correspondencia del pasaje con el elemento. Un control de respaldo semántico descarta elementos dudosos. Una referencia válida por sí sola no demuestra respaldo. Renderizar diagramas desde datos validados. Si no queda evidencia suficiente, avisar y preservar resultados previos. Antes de publicar, volver a comprobar que el original y el trabajo sigan vigentes.

## Fase 2 — Orden de implementación propuesto

1. Probar el flujo protegido con Streamlit, la descarga privada y el cambio de tema. Luego implementar cuenta, migraciones y cabecera.
2. Implementar actividades, registro de tiempo, motor de agenda, avisos y recuperación. Incorporar ambos gráficos sobre los mismos totales.
3. Implementar temas, objetivos, carga, extracción y OCR. Incorporar derivados, citas y eliminación coherente.
4. Verificar escenarios de aceptación, aislamiento, concurrencia y reinicio. Medir resultados con el entorno piloto.

## Seguimiento de complejidad

La puerta Python y el trabajador se justifican por la autorización de cada descarga y la ejecución independiente del navegador. Se mantienen en el mismo host y con la misma capa de dominio. La validación de rendimiento y los prototipos de tema y sesión quedan para la implementación.
