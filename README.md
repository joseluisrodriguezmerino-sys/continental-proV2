# Continental Pro – versión 1.1

Marcador offline para partidas de Continental con cartas de póker. Proyecto Android (WebView local), con historial de rondas y archivo independiente de partidas completas.

## Cambios de esta versión

- Avisos y confirmaciones con el diseño de Continental Pro; ya no aparece el texto del navegador «La página file:// dice».
- **Nueva partida**: pone las puntuaciones a cero y conserva los mismos jugadores.
- **Cambiar jugadores**: limpia el marcador actual y permite introducir un grupo nuevo, entre 2 y 6 jugadores.
- **Historial de rondas**: se conserva para la partida actual.
- **Historial de partidas**: cuando se guarda la séptima ronda, se archivan automáticamente la fecha, los jugadores, las puntuaciones de las siete rondas, los totales y la clasificación final. Las partidas archivadas no se borran al cambiar de jugadores.
- Icono nuevo de Continental Pro basado en cartas de póker.
- Apartado de privacidad dentro de la aplicación y política web en `docs/privacy-policy.html`.
- Objetivo Android 16 / API 36 para cumplir el requisito vigente de Google Play para aplicaciones nuevas desde el 31 de agosto de 2026.

## Contenido del proyecto

- `app/`: proyecto Android.
- `app/src/main/assets/index.html`: aplicación del marcador.
- `app/src/main/res/`: iconos Android.
- `.github/workflows/build-apk.yml`: compilación automática del APK de prueba y, cuando se configuran las claves privadas, del AAB firmado para Google Play.
- `play-store-assets/`: icono 512×512 y gráfico promocional.
- `docs/privacy-policy.html`: política de privacidad para publicar en GitHub Pages.

## Compilar un APK para instalar y probar

1. **No modifiques el repositorio antiguo `continental-pro`.** Crea un repositorio nuevo llamado `continental-pro-v2` en GitHub.
2. Sube el contenido de esta carpeta a la raíz del nuevo repositorio `continental-pro-v2`. Asegúrate de incluir la carpeta oculta `.github` y el archivo `.github/workflows/build-apk.yml`.
3. Confirma la subida con **Commit changes**. GitHub Actions iniciará la compilación automáticamente.
4. En el repositorio nuevo, entra en **Actions**. El flujo **Build Continental Pro** se ejecutará al guardar los cambios. También puedes pulsar **Run workflow**.
5. Abre la ejecución que termine con el visto verde.
6. En **Artifacts**, descarga `ContinentalPro-APK`.
7. Descomprime el ZIP del artefacto y encontrarás `app-debug.apk`.
8. Copia el APK al Android e instálalo. La nueva versión utiliza el mismo identificador de aplicación que la versión anterior; si Android detecta que la firma de depuración no coincide, puede ser necesario desinstalar la versión anterior. **Desinstalar elimina los datos locales**, así que guarda antes los resultados que quieras conservar.

**Importante:** este ZIP contiene el proyecto fuente y el flujo de compilación, no un APK ya compilado. En este entorno no hay Android SDK ni Gradle instalados. GitHub Actions generará el APK.

## Preparar el AAB firmado para Google Play

Google Play exige Android App Bundle (`.aab`) para nuevas aplicaciones. El flujo de GitHub solo genera el AAB firmado cuando encuentra los cuatro secretos de firma.

### 1. Crear una clave de subida (upload key)

En un ordenador con Java/JDK instalado, abre Terminal o PowerShell y ejecuta:

```bash
keytool -genkeypair -v -keystore continentalpro-upload.jks -keyalg RSA -keysize 2048 -validity 10000 -alias continentalpro-upload
```

Guarda el archivo `.jks`, la contraseña y el alias en un lugar seguro y haz una copia de seguridad. **No subas el `.jks` al repositorio ni lo envíes por correo.** No compartas la contraseña ni el contenido de la clave.

### 2. Añadir los secretos a GitHub

En el repositorio, ve a **Settings → Secrets and variables → Actions → New repository secret** y crea:

- `ANDROID_KEYSTORE_BASE64`: contenido del archivo `.jks` codificado en Base64.
- `ANDROID_KEYSTORE_PASSWORD`: contraseña del almacén.
- `ANDROID_KEY_ALIAS`: `continentalpro-upload` (o el alias que hayas elegido).
- `ANDROID_KEY_PASSWORD`: contraseña de la clave.

Para copiar el Base64 en Windows PowerShell:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("continentalpro-upload.jks")) | Set-Clipboard
```

Pega el resultado como valor del secreto `ANDROID_KEYSTORE_BASE64`. En macOS/Linux puedes usar `base64` para codificar el archivo en una sola línea.

### 3. Generar el AAB

Después de guardar los cuatro secretos, vuelve a **Actions** y ejecuta **Build Continental Pro** con **Run workflow**. Además del APK, el flujo generará el artefacto `ContinentalPro-GooglePlay-AAB`, que contiene `app-release.aab` firmado.

La firma de subida debe mantenerse segura y no perderse. Google Play App Signing puede gestionar la clave de firma final de distribución después de la primera carga; la clave creada aquí es la clave de subida.

## Política de privacidad: publicar la URL

Antes de publicar hay que sustituir `contacto@pendiente.example` y el texto de responsable pendiente por el nombre del desarrollador y un correo real de contacto.

Para alojar la política:

1. En GitHub, abre el repositorio y entra en **Settings → Pages**.
2. En **Build and deployment**, elige **Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/docs`; guarda.
4. Cuando GitHub Pages publique el sitio, la URL será parecida a `https://TU-USUARIO.github.io/continental-pro-v2/privacy-policy.html`.
5. Abre la URL en una ventana privada para comprobar que es pública y funciona. Usa esa dirección en el campo de Política de privacidad de Play Console.

No publiques la aplicación mientras la política siga mostrando el correo provisional.

## Datos de la ficha de Google Play (borrador)

- **Nombre:** Continental Pro
- **Descripción breve:** Marcador para tus partidas de Continental: rondas, puntos e historial.
- **Descripción larga:**

  Lleva el marcador de tus partidas de Continental con cartas de póker de forma sencilla. Añade de 2 a 6 jugadores, anota las puntuaciones de las siete rondas y consulta automáticamente los totales y la clasificación: gana quien menos puntos acumula.

  **Funciones principales**
  - Marcador para las siete rondas del Continental.
  - De 2 a 6 jugadores.
  - Suma automática y clasificación.
  - Historial de rondas de la partida actual.
  - Historial de partidas completas con fecha, jugadores, puntuaciones y resultado final.
  - Nueva partida conservando jugadores o cambio de grupo de jugadores.
  - Funcionamiento sin conexión.
  - Sin cuentas, anuncios ni registro.

  Los nombres y puntuaciones se guardan localmente en el dispositivo. La aplicación no sincroniza ni envía esos datos a un servidor.

- **Categoría sugerida:** Herramientas (la decisión final debe ajustarse a las categorías que ofrezca Play Console).
- **Modelo de precio:** Gratis.
- **Anuncios:** No contiene anuncios.

## Revisión antes de publicar

- Sustituir el correo y responsable pendientes en la política de privacidad y en el texto de privacidad dentro de `index.html`.
- Instalar y probar el APK en un teléfono y una tablet Android.
- Probar: añadir 2–6 jugadores; siete rondas; empate; partida completada; historial; nueva partida; cambio de jugadores; edición y deshacer; cierre y reapertura de la app para confirmar persistencia.
- Tomar al menos dos capturas reales de la app en un teléfono (y capturas de tablet si se quiere promocionar su compatibilidad).
- Completar correctamente las declaraciones de público objetivo, clasificación de contenido, presencia de anuncios y Seguridad de los datos en Play Console.
- Revisar la ficha y las políticas de Google Play antes de enviar el AAB a revisión.

## Datos técnicos

- `applicationId`: `es.continentalpro.app`
- `versionCode`: `2`
- `versionName`: `1.1`
- `minSdk`: `23`
- `compileSdk` / `targetSdk`: `36`
- Android Gradle Plugin: `8.10.1`
- Gradle usado en Actions: `8.11.1`
- Java: `17`
