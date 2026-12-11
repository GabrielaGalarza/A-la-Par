# Investigación técnica de A la Par

## Identidad visual y acceso

**Decisión** — Streamlit como interfaz y una puerta Python del mismo origen para sesiones y archivos. Probar un control adyacente a cuenta mediante componentes públicos y contrastar el alcance sobre widgets nativos. El selector de tema nativo vive en el menú general, por lo que por sí solo no satisface la ubicación pedida. Para archivos, la puerta permite autorizar cada petición, incluso en otra pestaña. [Temas de Streamlit](https://docs.streamlit.io/develop/concepts/configuration/theming) · [Temas en componentes](https://docs.streamlit.io/develop/concepts/custom-components/components-v2/theming)

## Persistencia

**Decisión** — SQLite WAL en disco local con un único host y claves foráneas activas por conexión. Los BLOB acotados permiten eliminar los originales y sus derivados en la misma transacción. Se evaluaron almacenamiento estático y base remota. El primero complica el control de descargas y la atomicidad, y la segunda agrega infraestructura que el piloto no requiere. [SQLite WAL](https://www.sqlite.org/wal.html) · [Claves foráneas](https://sqlite.org/foreignkeys.html)

## Extracción y OCR

**Decisión** — Extraer PDF por página con pypdf. Para DOCX recorrer secciones, párrafos y tablas en orden, numerar párrafos del cuerpo y registrar coordenadas de celda cuando corresponda. Los números de página de DOCX dependen de su renderizado. Para TXT conservar números de línea desde 1 con UTF-8. Para imágenes PNG/JPEG normalizar orientación con Pillow y usar Tesseract local con salida TSV, que contiene cajas y una señal de confianza. Definir umbrales con muestras en español e inglés y mostrar el extracto con el recuadro. Se evaluó OCR remoto y se eligió procesamiento local para mantener los archivos en el host. PDF escaneados quedan fuera de esta versión. [pypdf](https://pypdf.readthedocs.io/en/stable/user/extract-text.html) · [python-docx](https://python-docx.readthedocs.io/en/latest/api/document.html) · [Tesseract](https://tesseract-ocr.github.io/tessdoc/Command-Line-Usage.html)

## Generación con referencias

**Decisión** — Ollama local con salida estructurada, esquema explícito y referencias por elemento. Separar la validación de IDs y extractos del control semántico. Calibrar el modelo con corpus de prueba y una revisión humana de casos con evidencia válida, contradictoria o insuficiente. El modelo y los umbrales se fijarán en la implementación a partir de esas pruebas. Se evaluó generación sin estructura y un proveedor remoto. La primera dificulta validar referencias y el segundo requiere transferir texto. [Salidas estructuradas de Ollama](https://docs.ollama.com/capabilities/structured-outputs)

## Vencimientos

**Decisión** — Revisión persistente cada minuto, al arranque del trabajador y al volver a abrir la app, con una clave única por disparador y versión de horario. Una revisión limitada al ciclo de Streamlit no procesaría vencimientos sin sesiones conectadas. Se difiere un servicio de colas externo porque SQLite y un trabajador permiten recuperar la operación en un solo host.
