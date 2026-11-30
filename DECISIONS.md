# Decisiones

## 2026-11-30 · Voces neuronales de Azure (plan `voces-neuronales-azure`)

- **Proveedor: Azure Speech.** Único con voces es-AR (Elena, Tomás) a precio bajo. Para aprender se usa el plan F0; para cobrar, S0, porque el audio del plan gratis no tendría derechos de uso comercial.
- **Región del recurso: `brazilsouth`**, la más cercana a Argentina con voces neuronales.
- **La clave nunca está en el repo ni en el navegador.** En la PC del desarrollador vive en las variables de entorno de usuario `AZURE_SPEECH_KEY` y `AZURE_SPEECH_REGION`; en producción, como secreto de una Edge Function de Supabase.
- **Muestra gratis sin cuenta:** la ayuda completa (es y en) pregenerada una sola vez, en MP3 mono de 48 kbps a 24 kHz (`audio-24khz-48kbitrate-mono-mp3`) más un JSON con el inicio de cada bloque. El texto sale del mismo código del lector que arma lo que dice Web Speech, para que suene igual que el producto. Se reproduce por streaming con `<audio>` y no entra en la caché del service worker.
- **Los mp3 de la muestra no se versionan en git** (cada regeneración sumaría varios MB a la historia). Dónde se alojan se decide al detallar la parte 2.
- **Prueba con el archivo propio: unos 2 minutos, solo con sesión iniciada.** Una prueba por cuenta. Se mide en caracteres, no en tiempo.
- **Login: Google Identity Services en el lector + `signInWithIdToken` de Supabase**, para que la ventana de Google muestre "Lector MD" y el dominio propio y no `*.supabase.co`, sin pagar el dominio propio de Supabase.
- **Sin saldo, el lector sigue con las voces del dispositivo** (Web Speech o Supertonic) desde el mismo bloque.
- **Cobro: Mercado Pago**, primero con carga manual del saldo y después con webhook.
- **Código abierto (a confirmar antes de la parte 6):** el código del cliente y el de la Edge Function quedan en el repo público. El negocio está en el servicio (la clave, el saldo y el servidor), no en el código; quien haga un fork tiene que poner y pagar su propia cuenta de Azure.

## Voces elegidas

(se completa en la parte 1, P8 a P10)
