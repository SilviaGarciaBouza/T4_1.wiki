# T4_1 - Bar Order App: Guía de despliegue

**Índice**
1. [Preparación del código](https://github.com/SilviaGarciaBouza/T4_1/wiki/guia_de_despliegue#1-preparaci%C3%B3n-del-c%C3%B3digo)
2. [Despliegue](https://github.com/SilviaGarciaBouza/T4_1/wiki/guia_de_despliegue#2-despliegue)
    2.1. [2.1. Despliegue en Android](https://github.com/SilviaGarciaBouza/T4_1/wiki/guia_de_despliegue#1-despliegue-en-android)
    2.2. [2.2. Despliegue en iOS](https://github.com/SilviaGarciaBouza/T4_1/wiki/guia_de_despliegue#2-despliegue-en-ios)
    2.3. [2.3. Despliegue en Web](https://github.com/SilviaGarciaBouza/T4_1/wiki/guia_de_despliegue#3-despliegue-en-web)
    2.4. [2.4. Despliegue en Escritorio](https://github.com/SilviaGarciaBouza/T4_1/wiki/guia_de_despliegue#4-despliegue-en-escritorio)
        2.4.1. [Windows](https://github.com/SilviaGarciaBouza/T4_1/wiki/guia_de_despliegue#windows)
        2.4.2. [Linux](https://github.com/SilviaGarciaBouza/T4_1/wiki/guia_de_despliegue#linux)
        2.4.3. [macOS](https://github.com/SilviaGarciaBouza/T4_1/wiki/guia_de_despliegue#macos)
3. [Soporte y Contacto](https://github.com/SilviaGarciaBouza/T4_1/wiki/guia_de_despliegue#3-soporte-y-contacto)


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

### 2.1. Despliegue en Android 
Para crear el instalador para móviles Android:
Ejecuta el **Comando:** `flutter build apk --release`
Se creará el archivo en la carpeta `build/app/outputs/flutter-apk/app-release.apk`.
En caso de que quieras subirlo a Google Play Store utiliza el comando `flutter build aab --release`.

---

### 2.2. Despliegue en iOS 
Para esto necesitas un ordenador **Mac con Xcode** instalado:
Ejecuta el **Comando:** `flutter build ipa`
Se creará el archivo en la carpeta Se guarda en `build/ios/archive/` listo para subir a la App Store.

---

### 2.3. Despliegue en Web
Para que la app funcione como una página web en cualquier navegador:
- **Comando:** `flutter build web`
- **¿Dónde está el archivo?:** Todo el contenido necesario está en la carpeta `build/web`.



---

### 2.4. Despliegue en Escritorio
Si quieres usar la app como un programa de ordenador nativo, usa el comando según tu sistema:

#### 2.4.1. Windows
- **Comando:** `flutter build windows`
- **¿Dónde está el archivo?:** Busca el archivo **.exe** en `build/windows/runner/Release`.

#### 2.4.2. Linux
- **Comando:** `flutter build linux`
- **¿Dónde está el archivo?:** Los archivos están en `build/linux/x64/release/bundle/`.

#### 2.4.3. macOS
- **Comando:** `flutter build macos`
- **¿Dónde está el archivo?:** El archivo **.app** se genera en `build/macos/Build/Products/Release`.

---

## 3. Soporte y Contacto
Si tienes alguna duda durante el despliegue, contacta con la desarrolladora:

- **Nombre:** Silvia García Bouza
- **Email:** silvia.gar.bou.dev@gmail.com
- **Repositorio:** [GitHub](https://github.com/SilviaGarciaBouza)