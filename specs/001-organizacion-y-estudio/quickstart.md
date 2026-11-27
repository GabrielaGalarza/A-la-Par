# Guía de verificación del piloto

Esta guía describe la revisión prevista una vez implementado el plan.

1. Preparar un host con Python 3.12, dependencias fijadas, Tesseract con español e inglés y Ollama local. Configurar datos SQLite en disco local, arrancar proxy, puerta Python, Streamlit y trabajador. Ejecutar migraciones antes de servir tráfico.
2. Crear dos cuentas con nombre. Cambiar de tema y volver a iniciar sesión. Verificar logo, paleta, posición del selector, contraste, teclado y estado persistido. Probar los enlaces privados con ambas cuentas y con sesión cerrada o revocada.
3. Crear tareas, reunión fija y registros de tiempo conocidos. Comparar los dos gráficos con sus valores en texto. Verificar que el tiempo de reuniones aparezca en **Mi día**.
4. Cargar un PDF con texto, DOCX con párrafos y tabla, TXT e imagen orientada con texto. Revisar el aviso previo y el límite. Crear objetivos. Verificar referencias por formato y abstención con evidencia insuficiente. Probar cancelar y confirmar la eliminación mientras hay una generación en curso.
5. Con reloj de prueba, cerrar la pestaña y dejar vencer una tarea con servidor activo. Repetir apagando el servidor, avanzar el reloj y reiniciar. Probar con hueco disponible y con el horizonte agotado. Revisar horarios, tareas fijas, pendientes, histórico de avisos y ausencia de duplicados. Probar prioridad, empate y reversión tras una edición manual.
