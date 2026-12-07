# Clase 16. Compilación, validación y entrega profesional de aplicaciones móviles

**Sesión de cierre del curso** · **Nivel profesional**

## 1. Objetivo general

Preparar una aplicación móvil desarrollada con Flutter para su
distribución, mediante la configuración de producción, generación de
versiones firmadas, pruebas en dispositivos físicos y documentación del
proceso de entrega.

El estudiante deberá demostrar que su aplicación no solamente funciona
durante el desarrollo, sino que también puede instalarse, ejecutarse y
utilizarse correctamente fuera del entorno de programación.

Además, deberá justificar las decisiones de diseño UX/UI, arquitectura,
gestión de permisos, accesibilidad y configuración técnica implementadas
durante el desarrollo.

## 2. Resultados de aprendizaje

Al finalizar la sesión, el estudiante estará en capacidad de:

1.  Configurar una aplicación Flutter para compilación de producción.
2.  Generar versiones APK y AAB firmadas.
3.  Instalar y validar la aplicación en un dispositivo Android físico.
4.  Identificar errores relacionados con permisos, configuración,
    dependencias y ejecución.
5.  Evaluar aspectos básicos de accesibilidad y usabilidad.
6.  Documentar los procedimientos de compilación, instalación y
    distribución.
7.  Sustentar las decisiones de diseño, arquitectura y desarrollo.
8.  Preparar una entrega técnica organizada y reproducible.

## 3. Contenidos ampliados

### 3.1. Preparación y configuración de producción

Antes de compilar, se debe realizar una auditoría del proyecto.

Aspectos que deben revisarse:

-   Nombre visible de la aplicación.
-   Identificador único del paquete (`applicationId`).
-   Número y nombre de versión.
-   Icono de la aplicación.
-   Configuración de compilación Release.
-   Dependencias y paquetes utilizados.
-   Direcciones de servicios y API.
-   Variables de entorno.
-   Configuración de conexión.
-   Archivos temporales y dependencias innecesarias.

También se deberá verificar que no existan credenciales, contraseñas,
claves privadas o información sensible dentro del repositorio.

### 3.2. Generación de APK y AAB

Se conserva el proceso de compilación de ambos formatos.

**APK (Android Package Kit)**

Archivo instalable utilizado para distribuir y probar directamente la
aplicación en dispositivos Android.

**AAB (Android App Bundle)**

Formato de publicación utilizado principalmente por Google Play para
generar paquetes optimizados según las características de los
dispositivos.

Comandos:

``` bash
flutter clean
flutter pub get
flutter analyze

flutter build apk --release

flutter build appbundle --release
```

Ubicación habitual:

``` text
build/
└── app/
    └── outputs/
        ├── flutter-apk/
        │   └── app-release.apk
        └── bundle/
            └── release/
                └── app-release.aab
```

Ambos archivos deben generarse en configuración Release y contar con la
firma correspondiente.

### 3.3. Pruebas en dispositivos físicos

La aplicación deberá instalarse y ejecutarse en un dispositivo Android
físico.

No será suficiente demostrar su funcionamiento desde Android Studio,
Visual Studio Code o el emulador.

Se deberán realizar pruebas sobre:

  Prueba           Aspectos que deben verificarse
  ---------------- --------------------------------------------------
  Instalación      La aplicación se instala correctamente.
  Inicio           La pantalla inicial carga sin errores.
  Navegación       Los botones y rutas funcionan correctamente.
  Funcionalidad    Los módulos principales responden correctamente.
  Persistencia     Los datos se conservan cuando corresponde.
  Conectividad     Se comprueba el comportamiento sin conexión.
  Permisos         Las solicitudes aparecen cuando son necesarias.
  Rendimiento      No existen bloqueos o cierres inesperados.
  Compatibilidad   La interfaz se adapta al dispositivo utilizado.

Se recomienda registrar evidencias mediante capturas de pantalla y un
breve informe de resultados.

### 3.4. Revisión de permisos y configuración

Se realizará una auditoría de los permisos solicitados por la
aplicación.

Se debe comprobar:

-   Que cada permiso tenga una finalidad funcional.
-   Que no existan permisos innecesarios.
-   Que las solicitudes aparezcan en el momento adecuado.
-   Que la aplicación gestione correctamente la denegación de permisos.
-   Que los mensajes expliquen por qué se necesita cada permiso.
-   Que la configuración de `AndroidManifest.xml` corresponda con las
    funcionalidades implementadas.

También se revisarán las configuraciones de red, almacenamiento, cámara,
ubicación y notificaciones cuando correspondan.

### 3.5. Checklist de accesibilidad

La aplicación deberá superar una revisión básica de accesibilidad.

-   [ ] El texto tiene un tamaño legible.
-   [ ] Existe contraste suficiente entre texto y fondo.
-   [ ] Los botones tienen áreas táctiles adecuadas.
-   [ ] Los iconos importantes cuentan con etiquetas o descripciones.
-   [ ] La información no depende exclusivamente del color.
-   [ ] Los formularios indican claramente sus campos y errores.
-   [ ] La navegación mantiene una estructura coherente.
-   [ ] Los elementos interactivos tienen estados visibles.
-   [ ] La interfaz se adapta a diferentes tamaños de pantalla.
-   [ ] Se comprueba la compatibilidad con lectores de pantalla.

### 3.6. Documentación de instalación y release

El repositorio deberá incluir un README actualizado que permita
comprender y reproducir el proceso de compilación.

La documentación debe contener:

1.  Descripción general de la aplicación.
2.  Tecnologías y versiones utilizadas.
3.  Requisitos de instalación.
4.  Instrucciones para ejecutar el proyecto.
5.  Configuración de producción.
6.  Procedimiento de generación del APK.
7.  Procedimiento de generación del AAB.
8.  Instrucciones de instalación del APK.
9.  Resultados de las pruebas realizadas.
10. Limitaciones conocidas y recomendaciones.

No se deben publicar contraseñas, keystores ni credenciales privadas.

### 3.7. Sustentación de decisiones de diseño y arquitectura

Cada estudiante deberá explicar las decisiones tomadas durante el
desarrollo de su aplicación.

La sustentación deberá abordar cuatro dimensiones:

  -----------------------------------------------------------------------
  Dimensión                           Preguntas orientadoras
  ----------------------------------- -----------------------------------
  UX/UI                               ¿Por qué se diseñó de esta manera
                                      la interfaz? ¿Cómo se facilita la
                                      interacción?

  Arquitectura                        ¿Cómo está organizado el proyecto?
                                      ¿Por qué se eligió esa estructura?

  Desarrollo                          ¿Qué widgets, paquetes, servicios y
                                      mecanismos de persistencia se
                                      utilizaron?

  Calidad                             ¿Qué pruebas se realizaron? ¿Qué
                                      problemas se identificaron y
                                      solucionaron?
  -----------------------------------------------------------------------

La sustentación deberá incluir una demostración de la aplicación
instalada, no solamente imágenes o capturas del entorno de desarrollo.

## 4. Actividad práctica: preparación y entrega de la aplicación

El estudiante deberá tomar su proyecto integrador desarrollado durante
el curso y prepararlo para una entrega de producción.

### Fases de trabajo

1.  **Auditoría del proyecto:** revisar estructura, dependencias,
    configuración, identidad y permisos.
2.  **Preparación de Release:** configurar identificador, versión, icono
    y firma digital.
3.  **Compilación:** generar APK y AAB en configuración Release.
4.  **Instalación física:** instalar el APK en un dispositivo Android y
    ejecutar las pruebas funcionales.
5.  **Validación de calidad:** aplicar los checklist de accesibilidad,
    permisos y funcionamiento.
6.  **Documentación:** actualizar README, registrar evidencias y
    documentar el proceso de entrega.
7.  **Sustentación:** presentar la aplicación, demostrar su
    funcionamiento y justificar las decisiones técnicas y de diseño.

## 5. Entregables obligatorios

El paquete de entrega final debe incluir:

1.  **APK firmado:** archivo instalable y funcional en Android.
2.  **AAB firmado:** paquete de distribución para Google Play.
3.  **Documentación técnica:** README con instalación, configuración y
    compilación.
4.  **Evidencias de pruebas:** capturas, dispositivo utilizado y
    resultados de validación.
5.  **Sustentación:** demostración funcional y justificación de
    arquitectura y diseño.
6.  **Repositorio actualizado:** código fuente organizado, sin archivos
    temporales ni secretos.

## 6. Rúbrica de evaluación

Se propone una evaluación sobre 5,0 puntos.

  Criterio                                          Valor
  --------------------------------------------- ---------
  Configuración y compilación APK/AAB                 1,0
  Instalación y pruebas en dispositivo físico         1,0
  Permisos, seguridad y accesibilidad                 1,0
  Documentación técnica y evidencias                  1,0
  Sustentación de diseño y arquitectura               1,0
  **Total**                                       **5,0**

### Criterios de desempeño

-   **Excelente:** entrega completa, aplicación funcional, pruebas
    verificables y justificación técnica sólida.
-   **Aceptable:** entrega funcional con documentación o pruebas
    parcialmente desarrolladas.
-   **Insuficiente:** compilación incompleta, ausencia de pruebas
    físicas o sustentación débil.
-   **No entrega:** no presenta los artefactos o evidencias solicitados.

## 7. Distribución de la sesión

**Duración propuesta: 120 minutos.**

  Actividad                                       Tiempo
  ---------------------------------------- -------------
  Auditoría y preparación del proyecto            15 min
  Configuración de producción y firma             20 min
  Generación de APK y AAB                         20 min
  Instalación y pruebas físicas                   25 min
  Accesibilidad y revisión de permisos            15 min
  Documentación y preparación de entrega          10 min
  Sustentación y cierre                           15 min
  **Total**                                  **120 min**

## 8. Recursos y documentación

-   [Flutter -- Build and release Android
    apps](https://docs.flutter.dev/deployment/android).
-   [Android -- App
    signing](https://developer.android.com/studio/publish/app-signing).
-   [Android -- Android App
    Bundle](https://developer.android.com/guide/app-bundle).
-   [Flutter --
    Accessibility](https://docs.flutter.dev/ui/accessibility).
-   [Android --
    Accessibility](https://developer.android.com/guide/topics/ui/accessibility).
-   [Android -- Testing
    apps](https://developer.android.com/studio/test).

## 9. Reflexión final

La compilación no representa el final del desarrollo de una aplicación
móvil. Una aplicación profesional debe ser instalable, verificable,
accesible, segura y estar acompañada de documentación que permita
comprender su funcionamiento.

La última clase busca que el estudiante demuestre que puede llevar un
proyecto desde su entorno de desarrollo hasta una entrega técnica
justificable, reproduciendo las prácticas de validación y distribución
utilizadas en procesos reales de desarrollo de software.

------------------------------------------------------------------------

**Recomendación académica:** esta ampliación convierte la Clase 16 en
una evaluación integradora del curso. No se evalúa únicamente si el
estudiante consigue generar un APK, sino si puede demostrar que
construyó un producto funcional, explicar cómo está desarrollado,
validar su calidad y entregar un proyecto técnicamente organizado.
