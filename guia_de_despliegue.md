# T4_1 - Bar Order App: Guía de Despliegue

En esta sección te explico cómo pasar el código de mi aplicación a tu dispositivo.

---

## Índice

1. [Preparación previa](#1-preparación-previa)
2. [Despliegue en Android](#2-despliegue-en-android)
3. [Despliegue en iOS](#3-despliegue-en-ios)
4. [Despliegue en Web](#4-despliegue-en-web)
5. [Despliegue en Escritorio](#5-despliegue-en-escritorio)
    * [5.1. Windows](#51-windows)
    * [5.2. Linux](#52-linux)
    * [5.3. macOS](#53-macos)
6. [Soporte y Contacto](#6-soporte-y-contacto)

---

## 1. Preparación previa 

Antes de ponernos a compilar, hay que asegurarse de que el proyecto esté limpio. Para ello abre tu terminal en la carpeta del proyecto y lanza estos comandos:

1. **Limpiar archivos antiguos**: Borra restos de compilaciones que puedan dar conflicto.
   ```bash
   flutter clean
   ``` 

2. **Descargar dependencias**: Para tener las librerías necesarias para funcionar.
   ```bash
   flutter pub get
   ```

3. **Chequeo**: Para confirmar que tu ordenador tiene todo lo necesario (SDKs, simuladores, herramientas de compilación) configurado correctamente:
   ```bash
   flutter doctor
   ```

---

## 2. Despliegue en Android

Para Android tenemos dos opciones principales, dependiendo de si la vas a subir a Google Play Store o no:

Primero firma la Aplicación:
Genera el KeyStore con el comando `keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload`
Configura key.properties con la ruta de la llave.
Configura el archivo android/app/build.gradle para que lo aplique en el signingConfigs.

* **Para instalarlo directamente (APK):** Es el archivo que puedes instalar directamente al móvil.
    * **Comando:** `flutter build apk --release`
    * **¿Dónde está?:** Lo tienes en `build/app/outputs/flutter-apk/app-release.apk`.
    * Puedes **instalar** en tu dispositivo esta aplicación aceptando la descarga desde fuentes desconocidas. 
* **Para Google Play Store (AAB):** Este es el formato "optimizado" que te pide Google para subirlo a su tienda.
    * **Comando:** `flutter build aab --release`
    * **¿Dónde está?:** Se genera en `build/app/outputs/bundle/release/app-release.aab`.
    * Sube esta Carpeta a **Google Play Store** y sigue los pasos que te va indicando para terminar el proceso. Se generarán diferentes APKs para instalar en los diferentes dispositivos.


---

## 3. Despliegue en IOS

Se necesita un Mac con Xcode y una cuenta de Apple Developer.

Los pasos son:

1.  **Instalar dependencias:** Primero ve a la carpeta de iOS:
    ```bash
    cd ios
    pod install
    cd ..
    ```
2.  **Generar el paquete:**
    ```bash
    flutter build ipa --release
    ```
3.  **¿Dónde está?:** El archivo se queda en `build/ios/archive/`. Desde ahí, Xcode te ayudará a subirlo a TestFlight o directamente a la App Store.

---

## 4. Despliegue en Web

Flutter Web convierte nuestra app en una página web que puedes subir a cualquier servidor.

* **Comando:** `flutter build web --release`
* **¿Dónde está?:** En la carpeta `build/web --release`.
* **Cómo usarlo:** Solo tienes que copiar el contenido de esa carpeta en tu hosting. 
Por ejemplo, para subirlo a **Vercel**, inicia sesión registrándote con tu cuenta de **GitHub** (en la que está el proyecto) y selecciona tu repositorio. Para que funcione, en la configuración de Vercel indica que el "Framework Preset" es **Other**, el "Build Command" es `flutter build web --release` y el "Output Directory" es `build/web`.


---

## 5. Despliegue en Escritorio

### 5.1. Windows
* **Comando:** `flutter build windows --release`
* **Ruta:** El ejecutable **.exe** está en `build/windows/runner/Release/`.

### 5.2. Linux
* **Comando:** `flutter build linux --release`
* **Ruta:** Los archivos están en `build/linux/x64/release/bundle/`.

### 5.3. macOS
* **Comando:** `flutter build macos --release`
* **Ruta:** El archivo se genera en `build/macos/Build/Products/Release/`.

---

## 6. Soporte y Contacto

Si necesitas ayuda con la aplicación contacta con la desarrolladora::

* **Nombre:** Silvia García Bouza
* **Email:** [silvia.gar.bou.dev@gmail.com](mailto:silvia.gar.bou.dev@gmail.com)
* **GitHub:** [SilviaGarciaBouza](https://github.com/SilviaGarciaBouza)

