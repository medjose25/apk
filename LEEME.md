# Latas de Café – generar el APK

## Opción A: con GitHub (sin instalar nada)

1. Crea una cuenta gratis en https://github.com (si no tienes).
2. Crea un repositorio nuevo (botón **New**), con cualquier nombre, por ejemplo `latas-cafe`.
3. Sube **todo el contenido de esta carpeta** al repositorio.
   - En la página del repositorio: **Add file → Upload files** y arrastra los archivos y carpetas.
   - Importante: debe subirse también la carpeta oculta `.github` (con `workflows/build-apk.yml`).
     Si tu sistema no la deja arrastrar, usa **Add file → Create new file**, escribe
     `.github/workflows/build-apk.yml` como nombre y pega el contenido del archivo.
4. Entra a la pestaña **Actions**. Verás una tarea llamada "Compilar APK" ejecutándose (tarda 5–10 minutos).
   Si no inicia sola, elige "Compilar APK" a la izquierda y pulsa **Run workflow**.
5. Cuando termine con ✔ verde, ábrela y baja hasta **Artifacts**. Descarga `latas-cafe-apk` (es un .zip con `app-debug.apk`).
6. Pasa el `app-debug.apk` al celular (WhatsApp, USB o Drive).

## Instalar en el celular

1. Abre el archivo APK.
2. Android pedirá permitir "instalar apps de orígenes desconocidos" para esa aplicación (WhatsApp, Archivos, etc.). Actívalo.
3. Instala y abre **Latas de Café**.
4. La primera vez que pulses "Iniciar cámara", acepta el permiso de cámara.

## Actualizar la app

Reemplaza `www/index.html` en el repositorio por la nueva versión. GitHub compilará un APK nuevo.
Los datos guardados en el celular se conservan al instalar encima, siempre que sea el mismo
`appId` y no se desinstale antes la app. Aun así, haz un respaldo desde la pestaña Reporte.

## Opción B: en tu computadora (Android Studio)

1. Instala Node.js 20 y Android Studio.
2. En esta carpeta:
   ```
   npm install
   npx cap add android
   ```
3. Abre `android/app/src/main/AndroidManifest.xml` y agrega, justo antes de `<application`:
   ```
   <uses-permission android:name="android.permission.CAMERA" />
   <uses-feature android:name="android.hardware.camera" android:required="false" />
   ```
4. Ejecuta `npx cap sync android` y luego `npx cap open android`.
5. En Android Studio: **Build → Build APK(s)**.
