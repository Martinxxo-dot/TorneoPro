# TorneoPro — aplicación

Este paquete incluye:
- `web/`: versión PWA instalable en Android y PC, con caché offline.
- `android/`: proyecto Android Studio que empaqueta TorneoPro como app nativa contenedora (WebView), con almacenamiento local y selector de archivos.

## Instalar en Android sin APK (PWA)
1. Publica el contenido de la carpeta `web/` en un hosting HTTPS (por ejemplo GitHub Pages).
2. Abre la dirección desde Chrome en Android.
3. Menú ⋮ → **Instalar aplicación** o **Añadir a pantalla de inicio**.
4. Después de la primera carga, la app queda disponible sin conexión.

## Generar el APK
1. Instala Android Studio en un PC.
2. Android Studio → **Open** → selecciona la carpeta `android/`.
3. Espera a que Gradle sincronice y descargue el Android Gradle Plugin.
4. Menú **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio mostrará la ubicación del APK generado (normalmente `android/app/build/outputs/apk/debug/app-debug.apk`).
6. Pasa ese APK al teléfono e instálalo. Para distribuirlo públicamente se recomienda generar un APK firmado desde **Build → Generate Signed Bundle / APK**.

## Datos
TorneoPro conserva los datos en el almacenamiento local del dispositivo/navegador. Los datos de la PWA y de la APK son independientes; usa **Exportar respaldo JSON** e **Importar JSON** para mover torneos entre dispositivos.
