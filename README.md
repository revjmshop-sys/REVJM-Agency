REVJM Agency - versión estática sin backend propio

Qué cambia
- Ya no usa /api/apply ni functions.
- El formulario envía directamente a FormSubmit.
- Solo necesitas subir archivos estáticos.

Archivos que debes dejar en la raíz del proyecto
- index.html
- privacy.html
- gracias.html

Qué debes borrar del proyecto anterior
- la carpeta functions completa
- cualquier referencia a /api/apply

Importante
- La primera vez que envíes el formulario, FormSubmit te mandará un correo de confirmación al email destino.
- Hasta que no confirmes ese correo, no llegarán las solicitudes siguientes.
