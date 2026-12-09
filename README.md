# OPOS - EXÁMENES

Aplicación estática de preparación de oposiciones de Policía Local y Guardia Urbana.

## Publicación
En Settings > Pages, seleccionar Deploy from a branch, main y / (root). Guardar. No requiere servidor ni claves.

## Datos
preguntas.json es una exportación de las pestañas TEMARIO, CULTURA GENERAL, ACTUALIDAD y EXÁMENES del banco privado de Google Sheets. Actualizar este JSON al incorporar nuevos PDF. El banco original, los PDF y el historial personal no se publican. Las preguntas del JSON son visibles públicamente. La respuesta oficial tiene prioridad, las dudosas o anuladas no se califican. Las preguntas de reserva se pueden incluir en examen original, sin sustitución automática. La vigencia normativa no ha sido comprobada individualmente. Las notas son orientativas con penalización seleccionable, no el baremo oficial.

## Uso
Tests personalizados, filtros, exámenes originales, corrección inmediata o al final, explicación desplegable, historial y repaso de errores. Historial guardado en localStorage del dispositivo; sin cuenta ni sincronización. Una vez cargada correctamente la web en HTTPS, el service worker permite uso offline cuando los archivos están almacenados en caché.