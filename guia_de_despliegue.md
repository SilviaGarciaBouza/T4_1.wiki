# T4_1 - Bar Order App: Guía de despliegue

Esta guía detalla los pasos necesarios para compilar y desplegar la aplicación en todas las plataformas compatibles con Flutter.

---

## 1. Preparación del código
Antes de generar cualquier versión final, abre tu terminal en la carpeta del proyecto y ejecuta estos comandos para evitar errores:
1. **Limpiar archivos antiguos:** `flutter clean`
2. **Actualizar librerías:** `flutter pub get`

---

## 2. Despliegue en Android 
Para crear el instalador para móviles Android:
- **Comando:** `flutter build apk --release`
- **¿Dónde está el archivo?:** En la carpeta `build/app/outputs/flutter-apk/app-release.apk`.

---

## 3. Despliegue en iOS 
Para esto necesitas obligatoriamente un ordenador **Mac con Xcode** instalado:
- **Comando:** `flutter build ipa`
- **¿Dónde está el archivo?:** Se guarda en `build/ios/archive/` listo para subir a la App Store.

---

## 4. Despliegue en Web
Para que la app funcione como una página web en cualquier navegador:
- **Comando:** `flutter build web`
- **¿Dónde está el archivo?:** Todo el contenido necesario está en la carpeta `build/web`.



---

## 5. Despliegue en Escritorio
Si quieres usar la app como un programa de ordenador nativo, usa el comando según tu sistema:

### Windows
- **Comando:** `flutter build windows`
- **¿Dónde está el archivo?:** Busca el archivo **.exe** en `build/windows/runner/Release`.

### Linux
- **Comando:** `flutter build linux`
- **¿Dónde está el archivo?:** Los archivos están en `build/linux/x64/release/bundle/`.

### macOS
- **Comando:** `flutter build macos`
- **¿Dónde está el archivo?:** El archivo **.app** se genera en `build/macos/Build/Products/Release`.

---

## 6. Soporte y Contacto
Si tienes alguna duda durante el despliegue, contacta con la desarrolladora:

- **Nombre:** Silvia García Bouza
- **Email:** silvia.gar.bou.dev@gmail.com
- **Repositorio:** [GitHub](https://github.com/SilviaGarciaBouza)