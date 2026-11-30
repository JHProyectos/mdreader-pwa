# Plan: voces-neuronales-azure

Origen: idea. Ofrecer las voces neuronales de Azure como función paga del lector, con una muestra gratis para escucharlas antes de pagar.
Fuera de alcance: otros proveedores de voz (Gemini, Google, Deepgram, OpenAI); cuentas con usuario y contraseña propios (solo Google); pagos desde el exterior (Lemon Squeezy); descargar el audio generado; explicar diagramas Mermaid con voz; cachear el audio de Azure para escucharlo sin conexión.

## Modo aprendizaje

El usuario quiere aprender a hacer todo esto. En cada punto, antes de hacerlo:

- explicá en 3 a 6 líneas el concepto que el punto usa (qué es, para qué sirve, qué pasa si se hace mal);
- los pasos en páginas web (portal de Azure, Google Cloud, Supabase, Mercado Pago) los hace el usuario: guialo paso a paso y esperá que confirme;
- al cerrar, el resumen dice en una línea qué se aprendió.

Las decisiones del plan están en `DECISIONS.md` (raíz del repo).

## Partes

- [activa] part1 — Primera llamada a Azure. Queda: recurso de Voz creado, clave fuera del repo, scripts de PowerShell que listan voces y generan un mp3, voz elegida por idioma y caracteres por minuto medidos. Aprende: API con clave y región, SSML, formatos de audio, secretos.
- [pendiente] part2 — Generar la muestra. Queda: el lector exporta el texto de la ayuda (es y en) tal como lo dice, bloque por bloque; un script lo manda a Azure y arma un mp3 por idioma más un JSON con el segundo en que empieza cada bloque; los archivos publicados fuera de git. Aprende: generación por lotes, duración de un mp3 de bitrate fijo, alojamiento de archivos estáticos.
- [pendiente] part3 — Reproductor con streaming. Queda: al elegir una voz de Azure sin cuenta, el lector reproduce la ayuda con `<audio>`, resalta el bloque en curso y permite saltar; el mp3 no entra en la caché del service worker. Aprende: streaming HTTP por rangos, service worker y caché, sincronizar audio y texto.
- [pendiente] part4 — Legales y consentimiento de Google. Queda: `privacidad.html` y `terminos.html` publicadas (en es y en); proyecto de Google Cloud con la pantalla de consentimiento completa (nombre Lector MD, logo, dominio `jhproyectos.com.ar`, links legales) y marca verificada. Aprende: datos personales y cómo declararlos (ley 25.326), OAuth, verificación de dominio.
- [pendiente] part5 — Supabase y login. Queda: proyecto de Supabase, tabla de saldos con RLS, login con el botón de Google Identity Services y `signInWithIdToken`; el consentimiento de Google muestra "Lector MD" y no el dominio de Supabase. Aprende: autenticación, tokens, seguridad por filas.
- [pendiente] part6 — Edge Function de voz. Queda: función que guarda la clave de Azure (plan S0) como secreto, valida el usuario, comprueba saldo, llama a Azure, descuenta caracteres y respeta un tope mensual total. Aprende: funciones sin servidor, secretos, validación de tokens.
- [pendiente] part7 — Prueba de 2 minutos. Queda: un usuario logueado escucha su propio archivo con voz de Azure hasta agotar la prueba; al terminar, aviso y cambio automático a las voces del dispositivo desde el mismo bloque. Aprende: estado del cliente, recuperación de errores.
- [pendiente] part8 — Cobro. Queda: link de pago de Mercado Pago y carga de saldo, primero manual y después con webhook verificado. Aprende: pagos, webhooks, verificación de firmas.

## Estado actual
- Parte activa: part1
- Siguiente: P1
- Bloqueos: ninguno
