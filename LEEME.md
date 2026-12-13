# Zentrya POS Mobile — PWA

Contenido: `index.html` (tu Zentrya POS Mobile), `manifest.webmanifest`, `sw.js` (service worker), `icons/` (iconos y pantallas de arranque de iPhone) y `_headers`.

## Qué trae
- **Pantalla de inicio de 4 segundos:** el ícono de la impresora POS centrado, al 25 % del ancho de la pantalla, sobre fondo blanco, y luego la aplicación. En iPhone también hay pantallas de arranque blancas con el ícono para los modelos más comunes.
- **Barra superior negra en iPhone** (`apple-mobile-web-app-status-bar-style = black`). En Android no se cambia.
- **Instalable** en Android y iPhone, abre a pantalla completa y carga aunque no haya internet (los datos siguen viniendo de Supabase, así que para vender sí se necesita conexión).
- **Cámara / lector de código de barras** (BarcodeDetector o ZXing) y **impresión Bluetooth** con el mismo código de Zentrya POS Mobile (ESC/POS por Web Bluetooth).

- **Bandera «Instalar aplicación»:** aparece arriba unos segundos después de abrir. En Android/Chrome tiene el botón *Instalar*; en iPhone (Safari) explica cómo agregarla a la pantalla de inicio. Si la cierras, no vuelve a salir por 3 días; si la app ya está instalada, no aparece.

## Publicarla (obligatorio: HTTPS)
Una PWA, la cámara y el Bluetooth solo funcionan desde una dirección https. La forma más fácil y gratis:
1. Entra a app.netlify.com/drop (crea cuenta gratis) y arrastra **toda esta carpeta**. Te da una dirección https.
   (Alternativas: Cloudflare Pages, GitHub Pages, Vercel.)
2. **Android:** abre la dirección en Chrome › menú ⋮ › *Instalar aplicación*.
3. **iPhone:** abre la dirección en **Safari** › Compartir › *Agregar a pantalla de inicio*.

## Permisos
Una PWA no puede pedir permisos al instalarse: el teléfono los pregunta la primera vez que usas cada función.
- **Cámara:** al tocar el botón de escanear, acepta "Permitir".
- **Bluetooth:** al tocar *Conectar impresora*, elige la impresora en la lista.
- **Imprimir:** se usa el Bluetooth de la impresora (no AirPrint).

## Limitaciones del Bluetooth (importante)
- **Android (Chrome):** funciona con impresoras térmicas **Bluetooth LE**. Las que son Bluetooth clásico (SPP) no aparecen en Chrome; para esas usa el APK/AAB de Android (`zentrya-pos-android`), que sí las maneja.
- **iPhone:** Safari **no permite Web Bluetooth**, así que desde la PWA instalada con Safari no se puede conectar la impresora Bluetooth. Es una restricción de Apple, no de la app. Alternativas: abrir la dirección con el navegador gratuito **Bluefy** (App Store), que sí soporta Bluetooth, o usar la app nativa de iPhone (`zentrya-apple/pos-iphone`).
- Si no hay impresora conectada, la app usa el diálogo de impresión del teléfono.

## Actualizar
Sube de nuevo la carpeta. El service worker usa "red primero", así que verás la versión nueva al abrir con internet.

## Si ya la tenías instalada
Para ver el ícono y la pantalla nuevos, ábrela una vez con internet (se actualiza sola). En iPhone, el ícono de la pantalla de inicio y la imagen de arranque de iOS solo cambian si **borras la app y la vuelves a agregar** desde Safari (Compartir › Agregar a pantalla de inicio).

## AirPrint (iPhone)
En el icono de impresora aparece **"Usar AirPrint"**. Al imprimir/cobrar se abre el diálogo de impresión de iOS para elegir una impresora AirPrint. Las térmicas Bluetooth/ESC-POS no son AirPrint. La impresora AirPrint queda recordada al reabrir la app.
