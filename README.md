# OPOS - EXÁMENES

Aplicación estática de preparación de oposiciones de Policía Local y Guardia Urbana.

## Publicación
En Settings > Pages, seleccionar Deploy from a branch, main y / (root). Guardar. No requiere servidor ni claves.

## Datos
preguntas.json es una exportación de las pestañas TEMARIO, CULTURA GENERAL, ACTUALIDAD y EXÁMENES del banco privado de Google Sheets. Actualizar este JSON al incorporar nuevos PDF. El banco original, los PDF y el historial personal no se publican. Las preguntas del JSON son visibles públicamente. La respuesta oficial tiene prioridad, las dudosas o anuladas no se califican. Las preguntas de reserva se pueden incluir en examen original, sin sustitución automática. La vigencia normativa no ha sido comprobada individualmente. Las notas son orientativas con penalización seleccionable, no el baremo oficial.

## Uso
Tests personalizados, filtros, exámenes originales, corrección inmediata o al final, explicación desplegable, historial y repaso de errores. Historial guardado en localStorage del dispositivo; sin cuenta ni sincronización. Una vez cargada correctamente la web en HTTPS, el service worker permite uso offline cuando los archivos están almacenados en caché.

## Estado del banco · 10/12/2026
- 5060 preguntas tipo test y 129 exámenes tipo test publicados; 5052 preguntas evaluables en test personalizado sin filtros ni descartes, incluidas 326 reservas.
- Se han eliminado 17 modelos redundantes (650 registros) de pruebas idénticas. Las preguntas repetidas en convocatorias distintas se mantienen y pueden aparecer juntas en un test. El grupo de repetición es informativo, no un filtro automático. Antes de importar nuevos modelos, comprobar municipio, convocatoria, fecha, enunciados, opciones y soluciones; conservar solo uno si son equivalentes.
- 36 casos prácticos registrados en `casos.json`.
- Última incorporación (10/12/2026): Mataró, 15 plazas de agente, prueba teórico-cultural modelo 1 del 13/06/2026; 64 preguntas (60 con letra oficial y 4 reservas con solución de estudio, no oficial).
- Incorporaciones anteriores: Tiana (20 preguntas de auxiliar administrativo, respuestas de estudio no oficiales), Castelldefels (40 preguntas con solución oficial de 2020) y Sant Pol de Mar (4 supuestos de 2024, dos con criterios oficiales).
- Se conserva la distinción entre respuesta oficial, respuesta de estudio y respuesta dudosa o excluida. No confundir extracción con validación de la vigencia normativa.

- Auditoría de las 100 preguntas sin respuesta: 36 recuperadas (tres con figuras originales), 56 anuladas o defectuosas retiradas y 8 pendientes de contraste. Las reservas respondidas se incluyen en el test personalizado.
