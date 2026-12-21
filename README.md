# iDroid Legacy — aplicación nueva

Aplicación Android independiente, ligera y compatible desde Android 5.0 (API 21). Su interfaz toma como referencia la paleta y el lenguaje visual del panel Android de iDroid: fondo negro, tarjetas #1C1C1E, separadores #38383A, texto #F5F5F7, secundario #8E8E93 y acento verde #3DDC84.

## Qué incluye
- Panel de inicio con accesos rápidos y estado del proyecto.
- Biblioteca de nueve pantallas de demostración (Teléfono, Mensajes, Safari, Fotos, Música, Archivos, Notas, Calendario y Reloj).
- Centro de control demostrativo con Wi-Fi, Bluetooth, Enfoque, modo avión, brillo y volumen locales a la app.
- Ajustes con tema oscuro/claro, animaciones y diseño compacto persistidos.
- Pantalla de bloqueo de demostración.
- Pantalla Acerca de con aviso de alcance.

## Importante
Esta app NO es el motor de virtualización de iDroid, no arranca iOS, no incluye firmware de Apple, no instala IPA y no cambia ajustes reales de Wi-Fi/Bluetooth/brillo/volumen del teléfono. Las apps de la biblioteca son maquetas funcionales locales para mostrar el estilo visual.

## Compilar en Android Studio
1. Abrir esta carpeta desde Android Studio (Open).
2. Instalar Android SDK Platform 35 cuando Android Studio lo solicite.
3. Usar JDK 17 y Gradle 8.7 o la versión sugerida por Android Studio.
4. Ejecutar `app` en un dispositivo Android 5.0+ o elegir Build > Build APK(s).

Configuración: `minSdk 21`, `targetSdk 28`, Java 8. No necesita librerías externas.

## Identidad y licencia
Proyecto independiente de demostración. No está afiliado a Apple ni a los autores de iDroid. Los estilos se han recreado a partir de los rasgos visuales observados en el código fuente proporcionado; no se han copiado las aplicaciones de iOS ni el motor de iDroid.


## Generar el APK gratis con GitHub Actions (sin MConverter)

MConverter convierte formatos de archivos; no compila proyectos Android. Para generar el APK: 

1. Extrae este ZIP en una carpeta del PC.
2. Crea un repositorio en GitHub (puede ser privado) y sube **el contenido** de la carpeta `iDroid-Legacy-App` al nivel principal del repositorio. Deben quedar `app/`, `build.gradle`, `settings.gradle` y `.github/` en la raíz. No subas el ZIP como un único archivo.
3. Abre la pestaña **Actions** del repositorio y habilita los workflows si GitHub lo solicita.
4. El workflow **Build iDroid Legacy APK** compila automáticamente al subir el código. También puedes abrirlo y pulsar **Run workflow**.
5. Cuando termine correctamente, abre la ejecución y descarga **Artifacts → iDroid-Legacy-debug-APK**. Dentro estará `app-debug.apk`.
6. Copia ese APK al teléfono e intenta instalarlo.

La compilación depende de que GitHub Actions complete el trabajo sin errores; no se ha podido probar aquí porque este entorno no tiene Android SDK. El APK de depuración quedará firmado con una clave de depuración automática de Gradle, adecuada para pruebas, no para publicar en una tienda.
