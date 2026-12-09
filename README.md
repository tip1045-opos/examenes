# OPOS - EXÁMENES

Aplicación estática de preparación de oposiciones de Policía Local y Guardia Urbana.

## Publicación
En Settings > Pages, seleccionar Deploy from a branch, main y / (root). Guardar. No requiere servidor ni claves.

## Datos
preguntas.json es una exportación de las pestañas TEMARIO, CULTURA GENERAL, ACTUALIDAD y EXÁMENES del banco privado de Google Sheets. Actualizar este JSON al incorporar nuevos PDF. El banco original, los PDF y el historial personal no se publican. Las preguntas del JSON son visibles públicamente. La respuesta oficial tiene prioridad, las dudosas o anuladas no se califican. Las preguntas de reserva se pueden incluir en examen original, sin sustitución automática. La vigencia normativa no ha sido comprobada individualmente. Las notas son orientativas con penalización seleccionable, no el baremo oficial.

## Uso
Tests personalizados, filtros, exámenes originales, corrección inmediata o al final, explicación desplegable, historial y repaso de errores. Historial guardado en localStorage del dispositivo; sin cuenta ni sincronización. Una vez cargada correctamente la web en HTTPS, el service worker permite uso offline cuando los archivos están almacenados en caché.

## Estado del banco · 09/12/2026
- 5.387 preguntas tipo test y 135 exámenes tipo test publicados en el repositorio.
- 32 casos prácticos registrados en `casos.json`.
- Auditoría: los 5.387 identificadores de preguntas, sus exámenes asociados y las respuestas oficiales coinciden con el banco de origen. En la exportación se utiliza la respuesta oficial como alternativa cuando la respuesta de estudio está vacía y procede puntuarla; las respuestas dudosas se excluyen de la puntuación.
- Los documentos incompletos, las plantillas sin enunciado y las respuestas pendientes de contraste no se consideran expedientes cerrados. No confundir extracción con validación de la vigencia normativa.
