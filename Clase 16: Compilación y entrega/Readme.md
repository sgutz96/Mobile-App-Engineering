# Clase 16: Compilación, firma y entrega de la aplicación

En la última sesión se prepara la aplicación para ejecutarse fuera del entorno de desarrollo. Se revisa la configuración del proyecto, se genera un APK instalable y se estudia la generación de un Android App Bundle (AAB) firmado. También se presenta el proceso general de publicación en Google Play y Apple App Store.

## Contenido
- [Objetivo](#objetivo)
- [Tarea](#tarea)
- [Fundamentos UX/UI](#fundamentos-uxui)
- [Rúbrica de evaluación](#rúbrica-de-evaluación)
- [Dinámica de clase](#dinámica-de-clase)
- [Fundamentos teóricos](#fundamentos-teóricos)
- [Guía paso a paso](#guía-paso-a-paso)
- [Alternativas y retos opcionales](#alternativas-y-retos-opcionales)
- [Checklist y solución de errores](#checklist-y-solución-de-errores)
- [Recursos y documentación](#recursos-y-documentación)
- [Reflexión final](#reflexión-final)

## Objetivo

Preparar una aplicación Flutter para distribución: revisar identificador, nombre, icono y versión; configurar firma Android; generar APK y AAB; instalar y probar el archivo final en un dispositivo; y comprender etapas de publicación en tiendas.

La sesión cierra el ciclo del curso y articula **Flutter** (builds de producción), **Clean Code** (configuración y repositorio ordenados), **UX/UI** (identidad y revisión final) y **Evaluación de app** (pruebas y sustentación).

### Cambio pedagógico

La entrega debe ser un producto probado y justificable, no solamente un archivo compilado. Además de generar APK/AAB firmado, se ejecuta un checklist de calidad, permisos y seguridad, se prueba en dispositivo físico o emulador y se realiza una prueba final de usabilidad y sustentación.

### Ejercicio asignado: Agenda cultural local

Esta clase empieza desde cero con `flutter create agenda_cultural`. Construye una versión mínima funcional con inicio, detalle y filtro local, configura identidad y compila el release. No entregues el APK de una app anterior sin realizar un build propio del ejercicio.

> **Requisito técnico:** Proyecto nuevo con Flutter 3.35 o superior, Android SDK y herramientas configuradas. Compilar iOS requiere macOS y Xcode. Publicar puede requerir cuentas, pagos y revisión externa.

## Tarea

### De tu proyecto Flutter a una aplicación instalable

Prepararás una versión final, generarás un APK firmado para Android, verificarás su instalación en dispositivo o emulador y sustentarás el proceso y las decisiones de desarrollo.

### Requisitos obligatorios del entregable

1. **Identidad y configuración:** definir nombre visible, identificador de paquete único, versión y número de compilación. Verificar icono.
2. **Preparación de producción:** revisar permisos, recursos, dependencias, configuración API y ausencia de información sensible. No dejar endpoints de prueba ni claves privadas.
3. **Firma Android:** configurar keystore y referenciarlo mediante propiedades locales o variables de entorno. El keystore y contraseñas no se suben a Git.
4. **APK firmado:** generar APK release e instalarlo en dispositivo o emulador. Comprobar apertura, navegación, catálogo, favoritos y falta de conexión.
5. **AAB firmado:** generar Android App Bundle release y documentar su uso. No confundir AAB con APK instalable directamente.
6. **Documentación:** incluir comandos, versión, identificador, pasos de firma (sin secretos) y resultado de prueba.
7. **Sustentación:** presentar producto, arquitectura y flujos; explicar publicación general en Google Play y Apple App Store.
8. **Entrega:** compartir repositorio y APK mediante el medio autorizado. No incluir `build/`, `.dart_tool/`, keystore ni contraseñas.

**Nota:** la publicación real en tiendas no es obligatoria. Google y Apple tienen requisitos, tarifas, políticas y revisiones que pueden cambiar. iOS requiere macOS con Xcode para compilar y firmar; en clase se explica el flujo demostrativamente.

## Fundamentos UX/UI

- **Identidad:** nombre e icono reconocibles.
- **Consistencia:** release conserva navegación, estados y componentes.
- **Primera impresión:** revisar pantalla inicial, carga, permisos y errores.
- **Accesibilidad:** tamaños de texto, contraste, etiquetas y áreas táctiles.
- **Confianza:** solicitar solo permisos necesarios.
- **Prueba real:** el emulador de desarrollo no representa todas las condiciones del dispositivo.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Configuración e identidad** | Nombre, icono, identificador y versión correctos. | Funcional con detalle pendiente. | Valores de plantilla o identidad incompleta. | No configura. | **/ 1.0** |
| **2. Firma y compilación** | APK release y AAB firmados; configuración segura. | APK correcto, AAB o documentación parcial. | Solo build debug o firma incorrecta. | No genera build. | **/ 1.0** |
| **3. Prueba en dispositivo** | Instala release y demuestra flujos y errores. | Instala y prueba parcialmente. | Solo ejecuta desde IDE. | No instala o no abre. | **/ 1.0** |
| **4. UX/UI y sustentación** | Presentación clara y justificación técnica/UX. | Presentación funcional con explicación limitada. | Demostración incompleta. | No sustenta. | **/ 1.0** |
| **5. Documentación y entrega** | README, repo limpio, APK accesible y sin secretos. | Documentación o evidencias incompletas. | Repo desordenado o archivo no verificado. | No entrega. | **/ 1.0** |

## Dinámica de clase

**Duración: 120 minutos. Modalidad:** demostración técnica, laboratorio y sustentación.

1. **Auditoría (15 min):** dependencias, permisos, nombre, icono, ID, versión y servicios.
2. **Configuración Android (20 min):** revisar `applicationId`, `versionCode`, `versionName` e icono.
3. **Firma (25 min):** keystore, alias, propiedades locales y Gradle; proteger credenciales.
4. **Build APK y AAB (20 min):** ejecutar comandos y localizar artefactos.
5. **Instalación y sustentación (30 min):** instalar, probar flujos y presentar.
6. **Publicación y cierre (10 min):** explicar tiendas y checklist.

## Fundamentos teóricos

### 1. Debug, Profile y Release

| Modo | Propósito |
| --- | --- |
| Debug | Desarrollo, depuración y hot reload |
| Profile | Medición de rendimiento |
| Release | Distribución y ejecución optimizada |

No entregues debug como producto final. Prueba release porque configuración, optimizaciones y variables pueden cambiar el resultado.

### 2. Identificador, nombre y versión

En Android se revisan `applicationId`, `versionCode`, `versionName`, etiqueta visible e iconos. En Flutter, la versión suele declararse en `pubspec.yaml`:

```yaml
version: 1.0.0+1
```

La parte anterior a `+` es la versión visible y la posterior el número de compilación. Verifica cómo la plantilla Android traduce estos valores.

### 3. Icono

Prepara iconos en tamaños y formatos adecuados. Puedes utilizar una herramienta o paquete generador, pero verifica recursos en `android/app/src/main/res/`, variantes adaptativas y densidades.

### 4. Firma digital y keystore

Android requiere que las aplicaciones distribuidas estén firmadas. El keystore contiene una clave privada que debe protegerse y conservarse: perderla puede impedir actualizar una app con esa identidad de firma, según el esquema utilizado.

Ejemplo de generación local:

```bash
keytool -genkey -v \
  -keystore ~/upload-keystore.jks \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias upload
```

No compartas archivo, contraseña ni credenciales en repositorios públicos. Guarda una copia segura fuera del proyecto.

### 5. Configuración de firma

La plantilla Android puede leer ruta y credenciales desde propiedades locales. La configuración depende de la versión y lenguaje Gradle (`build.gradle` o `build.gradle.kts`).

```text
Propiedades locales (no versionadas)
          ↓
Configuración Gradle
          ↓
SigningConfig release
          ↓
APK / AAB firmado
```

Confirma que el bloque release utiliza firma de producción y no la clave debug.

### 6. Generar APK y AAB

```bash
flutter clean
flutter pub get
flutter analyze
flutter build apk --release
flutter build appbundle --release
```

Rutas habituales:

```text
build/app/outputs/flutter-apk/app-release.apk
build/app/outputs/bundle/release/app-release.aab
```

- **APK:** paquete instalable en Android; útil para pruebas y distribución directa controlada.
- **AAB:** formato de publicación de Google Play, desde el cual la tienda genera APK optimizados. No es el archivo que normalmente se instala tocándolo en el teléfono.

### 7. Instalar y probar APK

Con dispositivo conectado y depuración USB:

```bash
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

Prueba la aplicación instalada, no solamente la ejecución desde el IDE:

- Inicio y navegación.
- Catálogo y carga.
- Error de red y reintento.
- Favoritos y persistencia.
- Detalle y animación.
- Distintos tamaños de pantalla.

### 8. Publicación en tiendas: visión general

**Google Play:** cuenta de desarrollador, ficha, capturas, declaraciones, privacidad, clasificación, AAB firmado, pista de pruebas y revisión de políticas vigentes.

**Apple App Store:** macOS y Xcode, identificador, certificados, perfiles, build firmado, App Store Connect, ficha, TestFlight y revisión.

Requisitos, tarifas y políticas cambian; consulta siempre la documentación oficial antes de una publicación real.

## Guía paso a paso

1. Crea una rama o etiqueta para la versión candidata.
2. Ejecuta `flutter pub get` y `flutter analyze`.
3. Revisa `pubspec.yaml`, nombre, versión, ID Android, icono y permisos.
4. Comprueba que las claves API no estén en el repositorio.
5. Genera keystore local y guarda copia segura.
6. Configura firma release según la plantilla Gradle.
7. Verifica `.gitignore`: keystore, propiedades sensibles, `build/` y `.dart_tool/`.
8. Ejecuta `flutter build apk --release`.
9. Ejecuta `flutter build appbundle --release`.
10. Comprueba que ambos archivos existan.
11. Instala y prueba APK en modo release.
12. Documenta comandos y resultados sin secretos.
13. Prepara sustentación y entrega repositorio y APK.

## Alternativas y retos opcionales

- Generar builds para distintos *flavors*.
- Configurar nombre e icono por entorno.
- Preparar ficha de tienda ficticia.
- Crear informe de pruebas en dispositivos distintos.
- Explorar distribución interna con Firebase App Distribution o Google Play testing.

## Checklist y solución de errores

- [ ] Nombre, icono, ID y versión revisados.
- [ ] `flutter analyze` sin errores críticos.
- [ ] Keystore protegido fuera del repositorio.
- [ ] Release utiliza firma correcta.
- [ ] APK generado e instalado.
- [ ] AAB generado.
- [ ] Catálogo, detalle, favoritos y persistencia probados.
- [ ] No hay secretos ni archivos temporales en Git.
- [ ] README documenta sin exponer credenciales.
- [ ] Sustentación preparada.

| Problema | Causa probable | Acción |
| --- | --- | --- |
| `Keystore file not found` | Ruta incorrecta | Verificar ruta y permisos |
| `Failed to read key` | Alias o contraseña incorrectos | Revisar propiedades localmente |
| Build release falla | Dependencias o Gradle | Revisar primer error real |
| APK no instala | Firma, arquitectura o conflicto | Revisar salida de `adb` |
| Release no conecta a API | Configuración de producción | Revisar endpoint y permisos |
| App se cierra | Excepción no probada en release | Revisar `adb logcat` |
| AAB no instala directamente | No es APK | Usar Play Console o herramientas compatibles |

## Recursos y documentación

- [Flutter: Build and release Android](https://docs.flutter.dev/deployment/android)
- [Flutter: Build and release iOS](https://docs.flutter.dev/deployment/ios)
- [Android: Sign your app](https://developer.android.com/studio/publish/app-signing)
- [Android App Bundle](https://developer.android.com/guide/app-bundle)
- [Google Play Console Help](https://support.google.com/googleplay/android-developer/)
- [Apple: App Store Connect](https://developer.apple.com/help/app-store-connect/)
- [Apple: App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)

## Reflexión final

Compilar no es simplemente ejecutar un comando: es preparar una versión reproducible, identificable, firmada y probada. Una entrega profesional protege credenciales, documenta el proceso y verifica que funcione fuera del entorno de desarrollo.
