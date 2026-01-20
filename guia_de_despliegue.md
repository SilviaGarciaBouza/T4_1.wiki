# T4_1 - Bar Order App: Guía de despliegue

**Índice**

En esta guía se detallan los pasos necesarios para compilar y desplegar la aplicación en las plataformas compatibles con Flutter.

---

## 1. Preparación del código
Primero abre tu terminal en la carpeta del proyecto y ejecuta los aiguientes comandos:
1. **Limpia archivos antiguos:** `flutter clean`
2. **Actualiza librerías:** `flutter pub get`

---

## 2. Despliegue 
Sigue los pasos que se describen a continuación, dependiendo del dispositivo en el que quieras desplegar la aplicación.

--- 

### 1. Despliegue en Android 
Para crear el instalador para móviles Android:
Ejecuta el **Comando:** `flutter build apk --release`
Se creará el archivo en la carpeta `build/app/outputs/flutter-apk/app-release.apk`.
En caso de que quieras subirlo a Google Play Store utiliza el comando `flutter build aab --release`.

---

### 2. Despliegue en iOS 
Para esto necesitas un ordenador **Mac con Xcode** instalado:
Ejecuta el **Comando:** `flutter build ipa`
Se creará el archivo en la carpeta Se guarda en `build/ios/archive/` listo para subir a la App Store.

---

### 3. Despliegue en Web
Para que la app funcione como una página web en cualquier navegador:
- **Comando:** `flutter build web`
- **¿Dónde está el archivo?:** Todo el contenido necesario está en la carpeta `build/web`.



---

### 4. Despliegue en Escritorio
Si quieres usar la app como un programa de ordenador nativo, usa el comando según tu sistema:

#### Windows
- **Comando:** `flutter build windows`
- **¿Dónde está el archivo?:** Busca el archivo **.exe** en `build/windows/runner/Release`.

#### Linux
- **Comando:** `flutter build linux`
- **¿Dónde está el archivo?:** Los archivos están en `build/linux/x64/release/bundle/`.

#### macOS
- **Comando:** `flutter build macos`
- **¿Dónde está el archivo?:** El archivo **.app** se genera en `build/macos/Build/Products/Release`.

---

## 3. Soporte y Contacto
Si tienes alguna duda durante el despliegue, contacta con la desarrolladora:

- **Nombre:** Silvia García Bouza
- **Email:** silvia.gar.bou.dev@gmail.com
- **Repositorio:** [GitHub](https://github.com/SilviaGarciaBouza)