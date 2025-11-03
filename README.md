## ColoGestos 3D — Interactivo

Documento: `ColorGesto.html`

Descripción
-----------
ColoGestos 3D es una escena interactiva basada en A-Frame para navegar y construir frases mediante fichas (tokens) visuales. El usuario puede hacer clic en fichas 3D (pronombres, acciones y gestos) para formar una frase, ver una traducción simple, reproducir un breve sonido de confirmación, deshacer/limpiar la frase y exportar una representación textual (.asm).

Requisitos
----------
- Navegador moderno con WebGL (Chrome, Firefox, Edge, Safari reciente).
- Conexión a Internet para cargar A-Frame desde el CDN (https://aframe.io) si no se usa una copia local.
- Audio: los navegadores requieren interacción del usuario para activar Web Audio (hay manejo que reanuda el AudioContext al primer click).

Cómo abrir
----------
1. Abrir el archivo `ColorGesto.html` en tu navegador (doble clic o arrastrar al navegador).
2. Si prefieres servirlo mediante un servidor local (recomendado para evitar restricciones de algunos navegadores), desde la carpeta que contiene el archivo ejecuta por ejemplo:

   ```sh
   # en macOS / Linux / zsh
   python3 -m http.server 8000
   # luego abre http://localhost:8000/ en el navegador
   ```

Cómo usar
---------
- Haz clic en cualquier ficha (círculos o planos) en la escena 3D para añadirla a la frase.
- Panel izquierdo (UI 2D): muestra la frase construida y una traducción simple.
- Botones:
  - UNDO: elimina el último token añadido.
  - CLEAR: borra la frase completa.
  - Exportar .asm: genera una representación textual (pequeño 'ensamblador' con instrucciones) y la muestra en una ventana nueva.
  - Sonido: ON/OFF: activa o desactiva efectos sonoros.

Notas y comportamiento
---------------------
- La traducción es generada de forma heurística y usa el objeto `TRANSL` definido en el script para mapear claves a texto en español.
- El audio usa la Web Audio API y puede necesitar la primera interacción del usuario para empezar (el script reanuda el AudioContext en el primer click).
- Si el navegador bloquea recursos locales o muestra problemas con CORS/seguridad, usa el servidor local sugerido arriba.

Estructura del archivo
----------------------
- Cabecera HTML y estilos CSS embebidos para el panel de UI.
- A-Frame (CDN) para la escena 3D: cámara, suelo, tokens, zona de frase 3D.
- Tokens: elementos con atributo `token-data` (ej. `key:ROJO;label:Yo;display:🔴;type:PRONOUN`) que el script parsea y convierte en objetos interactivos.
- Script JavaScript principal con las responsabilidades:
  - `TRANSL`, `TOKEN_TO_TEXT`: mapas de traducción y exportación.
  - `parseTokenData(s)`: parsea cadenas `token-data`.
  - `addTokenToPhrase(token, color, sourceEl)`: agrega token a la frase y crea su representación 3D.
  - `updateUI()`: sincroniza texto 2D/3D y la traducción.
  - Control de sonido (función `beep`) y manejo de AudioContext.
  - Handlers para UNDO, CLEAR y Export.

Edición y personalización
-------------------------
- Para añadir/modificar tokens, edita las entidades A-Frame que contienen `token-data` y ajusta `key`, `label`, `display`, `type` y `color`.
- Para cambiar la traducción o textos, edita el objeto `TRANSL` en el script.
- Para exportar con otro formato, modifica el bloque que genera `asm` en el listener del botón Exportar.

Accesibilidad y compatibilidad
-----------------------------
- Interactuar con elementos 3D con ratón funciona vía `cursor` configurado para `rayOrigin: mouse`.
- Considerar añadir controles de teclado y descripciones ARIA si se busca mejorar accesibilidad.

Autor y créditos
-----------------
- Archivo original: `ColorGesto.html` (ubicado en esta carpeta).
- Autor: (no especificado en el archivo). Si eres el autor, añade tus datos aquí y actualiza este README.

Licencia
--------
- No se especifica licencia en el archivo original. Si vas a compartir o publicar este proyecto, añade una licencia (por ejemplo MIT) en un archivo `LICENSE`.

Sugerencias / pasos siguientes
------------------------------
- Añadir un pequeño archivo `package.json` y una versión local de A-Frame si quieres una entrega sin depender del CDN.
- Añadir pruebas simples o capturas de pantalla para documentar el flujo de uso.

Contacto
--------
- Si necesitas que adapte este README (más detalle técnico, instrucciones para deploy o traducción a otro idioma), dime qué quieres incluir.
