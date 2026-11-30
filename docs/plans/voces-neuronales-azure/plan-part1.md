# Parte 1 — Primera llamada a Azure

Estado final: existe un recurso de Voz en Azure; la clave y la región viven en variables de entorno del usuario de Windows, nunca en el repo; `herramientas/voz-nube-voces.ps1` lista las voces y `herramientas/voz-nube-probar.ps1` genera un mp3 desde un texto; quedan elegidas una voz para español (es-AR) y una para inglés (en-US) y medidos los caracteres por minuto de cada una.

Qué se aprende: qué es un recurso, una región y un plan de precios; cómo se llama a una API REST con una clave en un encabezado; qué es SSML; formatos de audio y bitrate; por qué una clave nunca va al repo y cómo se regenera si se filtra.

Contexto para el ejecutor:
- En esta PC no hay Python ni Node. Los scripts son PowerShell 5.1.
- PowerShell 5.1 lee un `.ps1` sin BOM como ANSI y rompe tildes y ñ: guardá los scripts en **UTF-8 con BOM**.
- Para mandar texto a Azure, convertí el cuerpo a bytes UTF-8 (`[Text.Encoding]::UTF8.GetBytes($ssml)`) y usá `-ContentType 'application/ssml+xml; charset=utf-8'`. Si se manda como string, 5.1 lo puede codificar mal.
- Endpoints (reemplazar `{region}`): voces `https://{region}.tts.speech.microsoft.com/cognitiveservices/voices/list` (GET); síntesis `https://{region}.tts.speech.microsoft.com/cognitiveservices/v1` (POST). Encabezados: `Ocp-Apim-Subscription-Key`, `X-Microsoft-OutputFormat: audio-24khz-48kbitrate-mono-mp3`, `User-Agent: lector-md-herramientas`.
- El repo es público (`JHProyectos/mdreader-pwa`): nada de claves, ni en scripts, ni en salidas, ni en el log.

- [ ] P1 — Guiar al usuario para crear una cuenta de Azure (si no tiene) y un recurso **Speech** con: grupo de recursos `lector-md`, nombre `lector-md-voz`, región `brazilsouth`, plan **F0** (gratis, para aprender; el S0 se activa en la parte 6). Explicar qué son recurso, grupo, región y plan, y que F0 sirve para evaluar y probar.
  - Verificación: el usuario confirma que en el portal, en "Claves y punto de conexión" del recurso, ve "Clave 1" y "Ubicación/Región: brazilsouth".

- [ ] P2 — Guardar la clave y la región como variables de entorno **de usuario** `AZURE_SPEECH_KEY` y `AZURE_SPEECH_REGION`, con `[Environment]::SetEnvironmentVariable(..., 'User')`. El usuario pega la clave en su propia terminal; el ejecutor nunca la ve ni la escribe. Explicar por qué no va en el repo y cómo se regenera en el portal si se filtra.
  - Verificación: en una terminal nueva, `[Environment]::GetEnvironmentVariable('AZURE_SPEECH_KEY','User').Length` devuelve un número mayor que 0 y `[Environment]::GetEnvironmentVariable('AZURE_SPEECH_REGION','User')` devuelve `brazilsouth`.

- [ ] P3 — Crear `.gitignore` en la raíz del repo (no existe) con la línea `herramientas/salida/`, donde van los audios de prueba.
  - Verificación: `git check-ignore herramientas/salida/prueba.mp3` imprime `herramientas/salida/prueba.mp3`.

- [ ] P4 — Crear `herramientas/voz-nube-voces.ps1`: lee las dos variables de entorno (si falta alguna, termina con un mensaje claro), pide la lista de voces y muestra en tabla `ShortName`, `Gender`, `LocaleName` y `VoiceType` de las voces `es-AR` y `en-US`. Parámetro opcional `-Idioma` para filtrar otro locale. Explicar qué es una API REST, el encabezado de la clave y el JSON de respuesta.
  - Verificación: `powershell -File herramientas/voz-nube-voces.ps1` lista `es-AR-ElenaNeural`, `es-AR-TomasNeural` y al menos una voz `en-US` con `VoiceType` Neural.

- [ ] P5 — Crear `herramientas/voz-nube-probar.ps1` con parámetros `-Voz` (ShortName, obligatorio), `-Texto` o `-Archivo` (uno de los dos) y `-Velocidad` (por defecto 1). Arma el SSML (`<speak version="1.0" xml:lang=...><voice name=...><prosody rate=...>texto</prosody></voice></speak>`, el idioma sale de las primeras 5 letras del ShortName), escapa `& < > " '` del texto, lo manda a Azure y guarda el mp3 en `herramientas/salida/<voz>-<aaaammdd-hhmmss>.mp3`. Imprime: ruta, caracteres del texto, bytes y duración en segundos calculada como `bytes * 8 / 48000` (bitrate fijo de 48 kbps). Si Azure responde error, muestra el código HTTP y el motivo sin la clave. Explicar SSML y por qué el bitrate fijo permite calcular la duración.
  - Verificación: `powershell -File herramientas/voz-nube-probar.ps1 -Voz es-AR-ElenaNeural -Texto "Año, acción y pingüino: ¿se oyen bien las tildes?"` crea el mp3, imprime una duración entre 2 y 8 segundos, y el usuario lo abre (`Start-Process <ruta>`) y confirma que se escucha bien, con ñ, tildes y diéresis.

- [ ] P6 — Probar la velocidad: generar el mismo texto con `-Velocidad 1` y `-Velocidad 1.5`.
  - Verificación: la duración impresa con 1.5 es entre 55 % y 80 % de la duración con 1.
  - Dependencias: P5

- [ ] P7 — Crear `herramientas/voz-nube-textos/prueba-es.txt` y `prueba-en.txt` (UTF-8), de unos 1000 caracteres cada uno, con frases del estilo que arma el lector: un párrafo común, una fórmula dicha ("la integral desde 0 hasta 1 de x al cuadrado, d x, es igual a un tercio"), una fila de tabla dicha como frase ("Semana 1: Análisis, 6 horas; Programación, 4 horas"), la descripción de un gráfico con números decimales ("sube de 3,5 a 7,25") y un nombre propio (Laplace, Fourier). En inglés, lo equivalente con punto decimal.
  - Verificación: los dos archivos existen y `(Get-Content <archivo> -Raw -Encoding UTF8).Length` da entre 800 y 1300 en cada uno.

- [ ] P8 — Escuchar `prueba-es.txt` con `es-AR-ElenaNeural` y `es-AR-TomasNeural`, y `prueba-en.txt` con dos voces `en-US` que el usuario elija de la lista de P4. El usuario elige una voz por idioma. Anotar en `DECISIONS.md` (sección "Voces elegidas") las dos voces y qué se escuchó mal, si algo (por ejemplo, un nombre propio o un número).
  - Verificación: `DECISIONS.md` tiene la sección "Voces elegidas" con un ShortName `es-AR-...` y uno `en-US-...`.
  - Dependencias: P5, P7

- [ ] P9 — Medir caracteres por minuto de las dos voces elegidas a velocidad 1, con los textos de P7: `caracteres / (segundos / 60)`. Anotar los dos valores en `DECISIONS.md`, debajo de las voces. Sirven para fijar la prueba de 2 minutos (parte 7) y los precios (parte 8).
  - Verificación: `DECISIONS.md` tiene una cifra de caracteres por minuto para cada voz, entre 600 y 1300.
  - Dependencias: P8

- [ ] P10 — Consultar en la página oficial de precios de Azure Speech (https://azure.microsoft.com/pricing/details/speech/) el precio de "Neural" en el plan S0 por millón de caracteres, y calcular el costo por hora de lectura con los caracteres por minuto de P9. Anotarlo en `DECISIONS.md` con la fecha de la consulta y el link.
  - Verificación: `DECISIONS.md` tiene el precio por millón, la fecha y el costo por hora de cada idioma.
  - Dependencias: P9

- [ ] P11 — Agregar al mapa de `CLAUDE.md` una línea para `herramientas/` (scripts de PowerShell que llaman a Azure; leen la clave de `AZURE_SPEECH_KEY` y `AZURE_SPEECH_REGION`; salida ignorada en `herramientas/salida/`).
  - Verificación: `grep -n "herramientas/" CLAUDE.md` devuelve la línea.
