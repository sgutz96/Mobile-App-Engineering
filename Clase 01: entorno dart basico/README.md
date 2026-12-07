# Clase 01: Entorno de Desarrollo, Primer Proyecto en Flutter y Dart Básico

En esta clase se prepara el entorno de Flutter y se construye la primera app, mientras se aprenden los fundamentos de Dart necesarios para continuar el curso: tipos, null safety, colecciones, funciones y clases.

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
- [Ejemplos en la industria](#ejemplos-en-la-industria)
- [Reflexión final](#reflexión-final)

## Objetivo

Configurar un entorno estable de desarrollo móvil (**Flutter SDK, Android Studio o VS Code y un emulador o dispositivo físico**), ejecutar por primera vez una aplicación Flutter, comprender la estructura de carpetas de un proyecto y conocer los fundamentos del lenguaje **Dart**: variables, tipos, *null safety*, listas, mapas, funciones y clases. Al finalizar, el estudiante ejecuta el ciclo completo de trabajo: **crear el proyecto, modificar el código, ver el resultado con *hot reload* y registrar el avance en Git y GitHub**.

Esta clase es la base de todo el curso: desde la Clase 02 se escribe Dart en cada widget. El ejercicio asignado es un **inventario de videojuegos o gadgets** creado desde cero; los proyectos integradores se trabajan por separado.

### Secuencia de la clase

1. **Problema UX:** identificar una dificultad observable en una app usada habitualmente.
2. **Concepto técnico:** comprender el entorno, el proyecto Flutter y los fundamentos de Dart.
3. **Laboratorio:** crear y ejecutar una app mínima, aplicar ajustes y resolver ejercicios de lenguaje.
4. **Validación:** comprobar el entorno, Git y la ejecución en emulador o dispositivo sin personalizar en exceso la plantilla.

### Ejercicio asignado: Inventario de videojuegos o gadgets

Esta clase empieza desde cero con `flutter create inventario_gadgets`. Utiliza el inventario como temática exclusiva: objetos, estados, cantidades y clasificación básica. No continúes el proyecto de ninguna clase anterior.

### Diagnóstico inicial de programación

Antes de configurar el entorno, registra tu punto de partida en `docs/diagnostico.md`:

- experiencia previa con variables, funciones, clases y Git;
- plataformas o lenguajes conocidos;
- área que te resulta más difícil;
- objetivo personal para el semestre;
- tres conceptos que puedes explicar en tus propias palabras.

No se califica conocimiento previo: el diagnóstico permite identificar necesidades y comparar el avance final con el inicial.

### Análisis breve de una aplicación móvil

Selecciona una aplicación que uses habitualmente y registra una observación breve en `docs/analisis-app.md`:

- tarea principal que permite completar;
- público probable;
- problema o fricción observable;
- elemento de navegación, legibilidad o feedback que dificulta la tarea;
- propuesta breve de mejora;
- captura propia o dibujo anotado sin incluir datos personales.

El ejercicio busca reconocer problemas de usabilidad. No evalúa copiar la interfaz ni conocer el código de la aplicación seleccionada.

---

## Tarea

### Mi Primera App Flutter y Ejercicios de Dart

Para esta entrega semanal, dejarás tu entorno funcionando, crearás un proyecto desde cero llamado `inventario_gadgets`, personalizarás la app de ejemplo con esa temática y resolverás ejercicios cortos de Dart. También registrarás el diagnóstico inicial, analizarás una aplicación móvil y crearás el primer commit del repositorio.

### Requisitos obligatorios del entregable

1. **Entorno verificado:** Ejecutar `flutter doctor` y adjuntar una captura de pantalla en la carpeta `docs/` del repositorio (`docs/flutter-doctor.png`). Los componentes **Flutter**, **Android toolchain** y el **IDE** deben aparecer en verde.
2. **Diagnóstico y análisis UX:** Crear `docs/diagnostico.md` y `docs/analisis-app.md`, incluyendo punto de partida, fricción observada y propuesta breve.
3. **Proyecto desde cero y estructura:** Crear `inventario_gadgets` con `flutter create`, explicar `lib/`, `test/`, `android/`, `pubspec.yaml` y el propósito de `build/` y `.dart_tool/`.
4. **App de ejemplo ejecutándose:** Ejecutar el proyecto en un **emulador de Android o en un dispositivo físico**. Adjuntar una captura de la app corriendo, donde se vea el dispositivo (`docs/app-ejecutando.png`).
5. **Personalización con *hot reload*:** Modificar `lib/main.dart` para que la app ya no diga "Flutter Demo". Como mínimo se deben cambiar el título, el nombre de la barra superior, el color base, el texto del contador y el ícono del botón flotante. Los datos deben pertenecer al inventario asignado.
6. **Ejercicios de Dart:** Resolver los **6 ejercicios** de `ejercicios_dart/` (variables, *null safety*, listas, mapas, funciones y clases). Cada archivo debe ejecutarse con `dart run` y completar **"Tu turno"**.
7. **Git y GitHub:** Inicializar Git desde terminal, realizar al menos el primer commit descriptivo y después subir el historial al repositorio público. Se recomienda mantener al menos 3 commits semánticos. No subir `build/` ni `.dart_tool/`.

> **Alcance:** esta clase no incluye diseño de pantallas propias. La interfaz sigue siendo la de la app de ejemplo; lo que se evalúa es el entorno, la lectura del código y el dominio inicial de Dart.

---

## Fundamentos UX/UI

Aunque esta sesión se centra en el entorno y en Dart, las decisiones de desarrollo también afectan la experiencia:

- **Claridad:** los nombres de variables, funciones y clases deben comunicar su propósito para que el equipo pueda mantener la app.
- **Feedback:** el *hot reload* permite comprobar enseguida el resultado de una modificación y detectar errores durante el aprendizaje.
- **Accesibilidad:** configura y prueba la app en un dispositivo real o emulado; considera que el tamaño de texto y la legibilidad importan desde el primer prototipo.
- **Progresión:** primero verifica que el proyecto corre y luego personaliza y amplía; así los errores de configuración no se confunden con errores de código.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Entorno y `flutter doctor`** | Captura de `flutter doctor` en `docs/` con Flutter, Android toolchain y el IDE en verde `[✓]`. El entorno compila sin errores. | La captura muestra advertencias `[!]` pendientes (por ejemplo, licencias de Android sin aceptar) pero la app logra ejecutarse. O la captura está recortada o incompleta. | `flutter doctor` muestra `[✗]` en Flutter o en Android toolchain y la app no compila. | No presenta evidencia del entorno. | **/ 1.0** |
| **2. App ejecutándose** | Captura de la app corriendo en emulador o dispositivo físico (se ve el marco del dispositivo). `flutter run` termina sin errores. | La app corre, pero en un destino distinto al pedido (Chrome, escritorio) o la captura no muestra el dispositivo. | El proyecto está creado pero no hay evidencia de que se haya ejecutado, o la ejecución termina con errores. | No presenta proyecto. | **/ 1.0** |
| **3. Diagnóstico, análisis y personalización** | Incluye diagnóstico, análisis móvil con problema y propuesta, explicación de la estructura del proyecto y mínimo 4 cambios visibles en `main.dart` alineados al inventario. | Cumple el diagnóstico y el análisis, pero falta alguna evidencia de estructura o personalización. | Entrega solo capturas o una personalización superficial sin justificar la fricción UX. | No presenta diagnóstico, análisis ni personalización verificable. | **/ 1.0** |
| **4. Ejercicios de Dart** | Los 6 archivos se ejecutan con `dart run`, usan los tipos correctos y aplican *null safety* (`String?`, `??`). La clase `Gadget` tiene constructor con parámetros con nombre y al menos un método relacionado con el inventario. "Tu turno" completado en todos. | Entre 4 y 5 ejercicios funcionando, o abusa de `dynamic` y `!` para evitar errores de tipos. | 3 o menos ejercicios, o copia el código del ejemplo sin completar "Tu turno". | No presenta ejercicios. | **/ 1.0** |
| **5. Git y GitHub** | Repositorio público limpio (sin `build/` ni `.dart_tool/`), con primer commit descriptivo y, preferiblemente, mínimo 3 commits semánticos. | Repositorio público funcional, pero con commits genéricos o menos de 3 commits sin romper la trazabilidad mínima. | Archivos subidos arrastrando carpetas en la web de GitHub, o el repositorio incluye `build/` y `.dart_tool/`. | No entrega enlace al repositorio ni primer commit verificable. | **/ 1.0** |

---

## Dinámica de clase

### "Del Instalador a la Primera App Corriendo"

* **Duración sugerida:** 90 a 120 minutos
* **Modalidad:** Práctica guiada paso a paso + reto individual en aula

> **Recomendación previa a la clase:** descargar el SDK de Flutter y Android Studio antes de la sesión. Las descargas son pesadas y consumen buena parte del tiempo si se hacen en el aula.

### Cronograma de la sesión

1. **Bloque 1: Calentamiento, diagnóstico y mapa del curso (15 min)**
   * Aplicación del diagnóstico inicial y discusión breve de la experiencia previa.
   * Análisis rápido de una app móvil usada por el estudiante y presentación del ciclo investigar → diseñar → desarrollar → evaluar.
   * Presentación de los proyectos integradores y aclaración de que el ejercicio semanal es independiente.
   * Discusión rápida: por qué **Flutter** frente a desarrollo nativo (Kotlin/Swift) y por qué **Dart**.
2. **Bloque 2: Laboratorio guiado, instalación y entorno (25 min)**
   * Verificación del SDK, Android Studio y configuración de variables de entorno.
   * Aceptación de licencias, `flutter doctor` y puesta en marcha del emulador o del dispositivo físico.
3. **Bloque 3: Primer proyecto y anatomía (20 min)**
   * Creación del proyecto con `flutter create` y ejecución con `flutter run`.
   * Recorrido por la estructura de carpetas (`lib/`, `pubspec.yaml`, `android/`, `test/`).
   * Demostración de *hot reload* frente a *hot restart*.
4. **Bloque 4: Reto práctico, Dart básico (30 min)**
   * Ejercicios de variables, *null safety*, listas, mapas, funciones y clases con `dart run` (o en DartPad).
   * *Checkpoint en aula:* revisión de que cada estudiante ejecuta sus archivos y entiende los mensajes de error del compilador.
5. **Bloque 5: Personalización, Git y cierre (15 min)**
   * Cambio de cuatro elementos de la app de ejemplo y comprobación con *hot reload*.
   * Commits por etapas y `git push` al repositorio.

---

## Fundamentos teóricos

### ¿Qué es Flutter y por qué usarlo?

**Flutter** es el *framework* de Google para construir aplicaciones multiplataforma (Android, iOS, web y escritorio) desde **una sola base de código escrita en Dart**. A diferencia de otros enfoques, Flutter no usa los componentes visuales del sistema: **dibuja su propia interfaz** con un motor gráfico propio, por lo que la app se ve igual en cualquier dispositivo.

* **Una base de código, varias plataformas:** se escribe la interfaz y la lógica una sola vez.
* **Todo es un widget:** botones, textos, márgenes y hasta la propia app son widgets que se anidan formando un árbol (se profundiza en la Clase 02).
* **Desarrollo rápido con *hot reload*:** los cambios en el código se reflejan en la app en ejecución en menos de un segundo, sin perder el estado.
* **Compilación a código nativo:** en modo *release* el código Dart se compila a código máquina, lo que da buen rendimiento.

| Aspecto | Desarrollo nativo (Kotlin / Swift) | Flutter |
| :--- | :--- | :--- |
| **Base de código** | Una por plataforma (dos equipos o dos lenguajes) | Una sola en Dart |
| **Interfaz** | Componentes del sistema operativo | Widgets propios dibujados por el motor de Flutter |
| **Ciclo de prueba** | Recompilar y reinstalar para ver cambios | *Hot reload* casi instantáneo |
| **Acceso a funciones del dispositivo** | Directo a las APIs de la plataforma | Mediante paquetes y *plugins* |
| **Curva de entrada** | Aprender dos ecosistemas | Aprender Dart y el modelo de widgets |

> **¿Cuándo conviene lo nativo?** Cuando la app depende de APIs muy específicas de una plataforma, necesita el máximo control del hardware o debe adoptar de inmediato las novedades visuales del sistema. Para catálogos, formularios, apps de contenido y la mayoría de proyectos académicos, Flutter es más que suficiente.

---

### ¿Qué es Dart?

**Dart** es el lenguaje de programación de Flutter. Es de **tipado fuerte**, orientado a objetos y con una sintaxis familiar para quien conoce JavaScript, Java o C#. Todo programa Dart arranca en la función `main()`:

```dart
void main() {
  print('Hola, Flutter');
}
```

Una característica clave: Dart usa **null safety** (seguridad frente a nulos) de forma obligatoria desde Dart 3. Es decir, el compilador detecta en tiempo de compilación los errores que en otros lenguajes aparecen en ejecución como "null pointer".

---

### Variables y tipos

| Palabra clave | Qué hace | Ejemplo |
| :--- | :--- | :--- |
| `var` | Declara una variable e **infiere** el tipo del valor inicial. El tipo queda fijo. | `var director = 'Nolan';` |
| Tipo explícito | Declara el tipo de forma visible. | `int anio = 2014;` |
| `final` | Se asigna **una sola vez**, y el valor puede calcularse al ejecutar. | `final hoy = DateTime.now();` |
| `const` | Constante **conocida al compilar**. Más estricta que `final`. | `const int maxNota = 10;` |

Tipos básicos: `int`, `double`, `String`, `bool`. Para insertar valores en un texto se usa **interpolación**: `'$titulo ($anio)'` o `'${anio + 1}'` si es una expresión.

> **Regla práctica:** usa `final` por defecto; cambia a una variable normal solo si el valor realmente debe reasignarse.

---

### Null safety: el `?` y sus operadores

Por defecto, **ninguna variable puede ser `null`**. Si un valor puede faltar, el tipo se marca con `?`:

```dart
String titulo = 'Coco';      // nunca null
String? sinopsis;            // puede ser null
```

| Operador | Significado | Ejemplo |
| :--- | :--- | :--- |
| `?` | El tipo admite `null` | `String? sinopsis;` |
| `?.` | Acceso seguro: si es `null`, el resultado es `null` | `sinopsis?.length` |
| `??` | Valor por defecto si es `null` | `sinopsis ?? 'Sin sinopsis'` |
| `??=` | Asigna solo si la variable es `null` | `sinopsis ??= 'Pendiente';` |
| `!` | Afirma que **no** es `null` (si lo es, la app falla) | `sinopsis!.length` |

> **Úsalo con cuidado:** `!` desactiva la protección. Prefiere `??`, `?.` o una comprobación `if (sinopsis != null)`.

---

### Colecciones: listas y mapas

* **`List`:** colección ordenada con acceso por posición (el primer índice es `0`). Ejemplo: `List<String> peliculas = ['Coco', 'Parasite'];`
* **`Map`:** pares clave-valor. Ejemplo: `Map<String, int> votos = {'Coco': 95};`
* **Importante:** al consultar un mapa (`votos['Coco']`) el resultado es **nullable** (`int?`), porque la clave podría no existir. Aquí el *null safety* aparece de forma natural.

---

### Funciones

* Se declara el tipo de retorno antes del nombre: `String saludar(String nombre) { ... }`.
* **Parámetros con nombre:** se escriben entre llaves y se invocan por su nombre. Los obligatorios llevan `required`.
* **Valores por defecto:** `int anio = 2024`.
* **Función flecha:** `bool esClasica(int anio) => anio < 1990;` para funciones de una sola expresión.

---

### Clases y objetos

Una **clase** es una plantilla que agrupa datos (propiedades) y comportamiento (métodos). Es la base para representar los elementos del inventario:

```dart
class Gadget {
  final String nombre;
  final int cantidad;

  Gadget({required this.nombre, required this.cantidad});   // constructor con nombre
}

final p = Gadget(nombre: 'Control inalámbrico', cantidad: 2); // objeto (instancia)
```

El constructor `Gadget({required this.nombre, ...})` asigna automáticamente cada parámetro a su propiedad. Este mismo patrón se usa después en cada widget de Flutter.

---

### *Hot reload* y *hot restart*

| Acción | Atajo en terminal | Qué hace | Cuándo usarla |
| :--- | :---: | :--- | :--- |
| ***Hot reload*** | `r` | Inyecta el código nuevo y **conserva el estado** (por ejemplo, el valor del contador). | Cambios visuales: textos, colores, estilos. |
| ***Hot restart*** | `R` | Reinicia la app y **reinicia el estado**. | Cambios en valores iniciales, variables de estado o en `main()`. |
| **Detener** | `q` | Cierra la ejecución. | Al terminar. |

---

## Guía paso a paso

### Paso 1: Instalar el SDK de Flutter

1. Sigue la guía oficial de instalación para tu sistema operativo: [docs.flutter.dev/get-started](https://docs.flutter.dev/get-started).
2. Descomprime el SDK en una ruta **sin espacios y sin permisos especiales** (por ejemplo `C:\src\flutter` en Windows, o `~/development/flutter` en macOS y Linux). **Evita** `C:\Program Files\` y carpetas sincronizadas con OneDrive.
3. Agrega la carpeta `flutter/bin` a la variable de entorno **PATH**.
4. Abre una terminal **nueva** y verifica:

```bash
flutter --version    # Debe mostrar la versión del SDK (3.35 o superior)
dart --version       # Dart 3.x, incluido con Flutter
git --version
```

> **Si es tu primera vez usando Git en este computador**, configura tu identidad antes de empezar:
> ```bash
> git config --global user.name "Tu Nombre"
> git config --global user.email "tu-correo-de-github@ejemplo.com"
> ```

---

### Paso 2: Instalar Android Studio y el SDK de Android

1. Descarga e instala [Android Studio](https://developer.android.com/studio) y ábrelo al menos una vez para completar el asistente inicial (esto descarga el **Android SDK**).
2. Ve a **Settings > Languages & Frameworks > Android SDK > SDK Tools** y verifica que estén marcados:
   * **Android SDK Command-line Tools (latest)**
   * **Android SDK Platform-Tools**
   * **Android Emulator**
3. Acepta las licencias de Android desde la terminal:

```bash
flutter doctor --android-licenses
```

Responde `y` a cada pregunta.

> **IDE:** puedes programar en **Android Studio** (con los *plugins* de Flutter y Dart) o en **VS Code** (con la extensión *Flutter*, que instala también la de Dart). Android Studio sigue siendo necesario para el SDK y el emulador, aunque escribas el código en VS Code.

---

### Paso 3: Verificar con `flutter doctor`

```bash
flutter doctor
```

Resultado esperado (los números de versión varían):

```text
Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, 3.x.x, ...)
[✓] Android toolchain - develop for Android devices (Android SDK version 3x.x.x)
[✓] Android Studio (version 20xx.x)
[✓] VS Code (version 1.x)
[✓] Connected device (1 available)
[✓] Network resources

• No issues found!
```

* `[✓]` todo bien, `[!]` advertencia, `[✗]` problema que debe resolverse.
* **Es normal** que aparezcan avisos de Visual Studio (solo para escritorio Windows) o Xcode (solo para iOS). No se usan en este curso.
* Toma una **captura de pantalla** con el nombre `flutter-doctor.png`. Como el proyecto aún no existe, guárdala provisionalmente; en el Paso 5 la moverás a `docs/`.

---

### Paso 4: Preparar el emulador o el dispositivo físico

**Opción A: Emulador de Android**

1. En Android Studio abre **Device Manager** y crea un dispositivo virtual (por ejemplo, *Pixel 8* con una imagen de sistema reciente).
2. Inicia el emulador desde Device Manager o desde la terminal:

```bash
flutter emulators                       # lista los emuladores disponibles
flutter emulators --launch <id>         # inicia el emulador elegido
```

**Opción B: Dispositivo físico Android**

1. En el teléfono: **Ajustes > Acerca del teléfono** y toca 7 veces **Número de compilación** para activar las *Opciones de desarrollador*.
2. Dentro de *Opciones de desarrollador* activa **Depuración por USB**.
3. Conecta el teléfono por cable y acepta el aviso de "Permitir depuración USB".

En ambos casos, comprueba que Flutter ve el dispositivo:

```bash
flutter devices
```

---

### Paso 5: Crear el proyecto y ejecutarlo

```bash
flutter create inventario_gadgets
cd inventario_gadgets
flutter run
```

* El nombre del proyecto va en **minúsculas y con guion bajo** (`inventario_gadgets`). No se permiten mayúsculas, espacios ni guiones medios.
* La **primera ejecución es lenta** (puede tardar varios minutos) porque Gradle descarga dependencias. Las siguientes son mucho más rápidas.
* Si hay varios dispositivos conectados, Flutter te pedirá elegir uno, o puedes indicarlo con `flutter run -d <id>`.
* Verás la app de ejemplo: un contador con un botón flotante `+`. Toma una captura donde se vea el dispositivo y guárdala como `docs/app-ejecutando.png`.

Crea la carpeta `docs/` en la raíz del proyecto y mueve allí las dos capturas (`flutter-doctor.png` y `app-ejecutando.png`).

Cuando la app esté corriendo, **registra tu primer commit**:

```bash
git init
git add .
git commit -m "chore: crear proyecto base con flutter create"
```

> `flutter create` ya genera un `.gitignore` que excluye `build/` y `.dart_tool/`. No lo borres.

---

### Paso 6: Anatomía de carpetas

```text
inventario_gadgets/
├── android/              # Proyecto nativo de Android (Gradle, manifiesto, íconos)
├── ios/                  # Proyecto nativo de iOS
├── web/ linux/ macos/ windows/   # Otras plataformas que genera Flutter
├── lib/                  # CÓDIGO DE LA APP: aquí se trabaja todo el curso
│   └── main.dart         # Punto de entrada: contiene main() y la app de ejemplo
├── test/                 # Pruebas automáticas
│   └── widget_test.dart
├── build/                # Archivos compilados (se genera solo, NUNCA se sube a GitHub)
├── .dart_tool/           # Caché interna de Dart (se genera solo, NUNCA se sube)
├── .gitignore            # Archivos y carpetas que Git debe ignorar
├── analysis_options.yaml # Reglas de análisis y estilo de código (linter)
├── pubspec.yaml          # Manifiesto: nombre, dependencias, assets y fuentes
└── pubspec.lock          # Versiones exactas de las dependencias instaladas
```

Los dos archivos que más usarás: **`lib/main.dart`** (el código) y **`pubspec.yaml`** (las dependencias y recursos).

---

### Paso 7: Personalizar la app con *hot reload*

Con la app en ejecución, abre `lib/main.dart`. El contenido exacto puede variar levemente según la versión de Flutter, pero la estructura es esta. Realiza los siguientes **cuatro cambios** y guarda (`Ctrl + S`) o presiona `r` en la terminal tras cada uno para ver el resultado.

**Cambio 1: título de la app y de la barra superior**

```dart
// En la clase MyApp, dentro de MaterialApp:
title: 'Inventario de gadgets',
home: const MyHomePage(title: 'Mi inventario'),
```

**Cambio 2: color base del tema**

```dart
theme: ThemeData(
  colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),   // prueba red, teal, orange...
),
```

**Cambio 3: texto del contador**

Busca el texto `'You have pushed the button this many times:'` dentro del método `build` de `_MyHomePageState` y cámbialo:

```dart
const Text('Películas vistas:'),
```

**Cambio 4: ícono y ayuda del botón flotante**

```dart
floatingActionButton: FloatingActionButton(
  onPressed: _incrementCounter,
  tooltip: 'Marcar como vista',
  child: const Icon(Icons.movie),
),
```

> **Prueba *hot restart* vs *hot reload*:** cambia `int _counter = 0;` por `int _counter = 10;` y presiona `r`: el contador **no** cambia, porque *hot reload* conserva el estado. Presiona `R` y ahora sí arranca en 10. Devuélvelo a `0` antes de continuar.

**Borra la prueba de la plantilla:** elimina el archivo `test/widget_test.dart`. Esa prueba busca el ícono `Icons.add` de la app original, así que después del Cambio 4 `flutter test` fallaría.

Revisa que no queden textos como "Flutter Demo" o "Flutter Demo Home Page" y registra el segundo commit:

```bash
git add .
git commit -m "feat: personalizar app de inventario de gadgets"
```

---

### Paso 8: Ejercicios de Dart

Crea la carpeta `ejercicios_dart/` en la raíz del proyecto y dentro, un archivo por ejercicio. Se ejecutan con:

```bash
dart run ejercicios_dart/01_variables.dart
```

> **Alternativa sin instalar nada:** puedes probar cualquier ejercicio en [dartpad.dev](https://dartpad.dev/). Para la entrega, el archivo debe existir en el repositorio.

> `flutter analyze` muestra un aviso (`avoid_print`) por usar `print`. Para estos ejercicios es aceptable.

#### Ejercicio 1: Variables y tipos (`01_variables.dart`)

```dart
void main() {
  // Tipos básicos
  String titulo = 'Interestelar';
  int anio = 2014;
  double calificacion = 8.7;
  bool esFavorita = true;

  // var infiere el tipo a partir del valor inicial
  var director = 'Christopher Nolan';

  // final: se asigna una sola vez, en ejecución
  final DateTime hoy = DateTime.now();

  // const: valor conocido al compilar
  const int maxCalificacion = 10;

  // Interpolación de texto
  print('$titulo ($anio) - Dirigida por $director');
  print('Calificación: $calificacion / $maxCalificacion');
  print('Consultada en ${hoy.year}: ${esFavorita ? "favorita" : "normal"}');
}
```

**Tu turno:**
* Agrega una variable `int duracionMin = 169` e imprime la duración en horas y minutos usando `~/` (división entera) y `%` (residuo).
* Intenta asignar un texto a `anio` y lee el mensaje de error del compilador. Luego deshaz el cambio.

#### Ejercicio 2: Null safety (`02_null_safety.dart`)

```dart
void main() {
  String titulo = 'Interestelar';   // nunca puede ser null
  String? sinopsis;                 // puede ser null (aún no se carga)

  // print(sinopsis.length);        // ERROR de compilación: puede ser null

  print(sinopsis?.length);          // null, no falla
  print(sinopsis ?? 'Sin sinopsis');

  sinopsis ??= 'Un grupo de astronautas viaja por un agujero de gusano.';
  print(sinopsis);

  if (sinopsis != null) {
    print('Longitud: ${sinopsis.length}');   // aquí Dart sabe que no es null
  }

  print(titulo);
}
```

**Tu turno:**
* Crea `String? director` sin valor e imprímelo con un texto por defecto usando `??`.
* Descomenta la línea con error, lee el mensaje y explica con tus palabras por qué el compilador la rechaza.

#### Ejercicio 3: Listas (`03_listas.dart`)

```dart
void main() {
  List<String> peliculas = ['Interestelar', 'Coco', 'Parasite'];

  peliculas.add('Metrópolis');
  peliculas.remove('Coco');

  print('Total: ${peliculas.length}');
  print('Primera: ${peliculas[0]}');
  print('Última: ${peliculas.last}');
  print('¿Contiene Parasite? ${peliculas.contains('Parasite')}');

  for (final titulo in peliculas) {
    print('- $titulo');
  }

  for (int i = 0; i < peliculas.length; i++) {
    print('${i + 1}. ${peliculas[i]}');
  }
}
```

**Tu turno:**
* Agrega tres películas más e imprime el catálogo numerado.
* Prueba `peliculas[50]` y lee el error `RangeError`. Luego elimínalo.

#### Ejercicio 4: Mapas (`04_mapas.dart`)

```dart
void main() {
  Map<String, dynamic> pelicula = {
    'titulo': 'Parasite',
    'anio': 2019,
    'calificacion': 8.5,
    'generos': ['Drama', 'Thriller'],
  };

  print(pelicula['titulo']);
  pelicula['esFavorita'] = true;
  print('¿Tiene director? ${pelicula.containsKey('director')}');

  Map<String, int> votos = {'Interestelar': 120, 'Coco': 95};

  // votos['Coco'] devuelve int? (la clave podría no existir)
  votos['Coco'] = (votos['Coco'] ?? 0) + 1;

  for (final entrada in votos.entries) {
    print('${entrada.key}: ${entrada.value} votos');
  }
}
```

**Tu turno:**
* Agrega una película nueva al mapa `votos` y suma un voto a una película que **no exista** en el mapa. ¿Qué pasa gracias al `?? 0`?
* Crea un mapa `pelicula2` con los mismos campos que `pelicula` y escribe una frase que combine ambos.

#### Ejercicio 5: Funciones (`05_funciones.dart`)

```dart
String formatearDuracion(int minutos) {
  final horas = minutos ~/ 60;
  final resto = minutos % 60;
  return '${horas}h ${resto}min';
}

double promedio(List<double> notas) {
  if (notas.isEmpty) return 0;
  double suma = 0;
  for (final nota in notas) {
    suma += nota;
  }
  return suma / notas.length;
}

String describir({required String titulo, int anio = 2024, String? director}) {
  final autor = director ?? 'director desconocido';
  return '$titulo ($anio) de $autor';
}

// Función flecha: una sola expresión
bool esClasica(int anio) => anio < 1990;

void main() {
  print(formatearDuracion(169));
  print(promedio([8.5, 9.0, 7.5]));
  print(describir(titulo: 'Coco', director: 'Lee Unkrich'));
  print(describir(titulo: 'Metrópolis', anio: 1927));
  print(esClasica(1927));
}
```

**Tu turno:**
* Escribe una función `String clasificar(double nota)` que devuelva `'Excelente'` (9 o más), `'Buena'` (7 o más) o `'Regular'`.
* Escribe una función flecha `bool esLarga(int minutos)` que sea `true` si la película dura más de 150 minutos.

#### Ejercicio 6: Clases (`06_clases.dart`)

```dart
class Pelicula {
  final String titulo;
  final int anio;
  final double calificacion;
  final String? director;   // opcional
  bool esFavorita;

  Pelicula({
    required this.titulo,
    required this.anio,
    required this.calificacion,
    this.director,
    this.esFavorita = false,
  });

  // getter: se usa como una propiedad, sin paréntesis
  String get decada => '${anio ~/ 10 * 10}s';

  void alternarFavorita() {
    esFavorita = !esFavorita;
  }

  String resumen() {
    final marca = esFavorita ? '(favorita)' : '';
    return '$titulo ($anio) - ${calificacion.toStringAsFixed(1)} $marca'.trim();
  }
}

void main() {
  final interestelar = Pelicula(
    titulo: 'Interestelar',
    anio: 2014,
    calificacion: 8.7,
    director: 'Christopher Nolan',
  );
  final coco = Pelicula(titulo: 'Coco', anio: 2017, calificacion: 8.4);

  coco.alternarFavorita();

  print(interestelar.resumen());
  print(coco.resumen());
  print('Década: ${interestelar.decada}');

  final catalogo = <Pelicula>[interestelar, coco];
  print('Catálogo con ${catalogo.length} películas');
}
```

**Tu turno:**
* Agrega a `Pelicula` la propiedad `final String genero` y actualiza el constructor y el resumen.
* Crea cuatro películas más, guárdalas en la lista `catalogo` e imprime el resumen de cada una con un `for`.
* Agrega un método `bool esMejorQue(Pelicula otra)` que compare las calificaciones.

Cuando termines, registra el tercer commit:

```bash
git add .
git commit -m "feat: agregar ejercicios de dart del tema basico"
```

---

### Paso 9: Subir el proyecto a GitHub

1. Crea un **repositorio nuevo y vacío** en [github.com/new](https://github.com/new) (sin marcar *Add a README* ni *Add .gitignore*).
2. Ejecuta:

```bash
git status    # build/ y .dart_tool/ NO deben aparecer
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

3. Abre la página del repositorio y verifica que se vean `lib/`, `ejercicios_dart/` y `docs/` con las dos capturas.

Estructura final esperada:

```text
inventario_gadgets/
├── docs/
│   ├── flutter-doctor.png
│   └── app-ejecutando.png
├── ejercicios_dart/
│   ├── 01_variables.dart
│   ├── 02_null_safety.dart
│   ├── 03_listas.dart
│   ├── 04_mapas.dart
│   ├── 05_funciones.dart
│   └── 06_clases.dart
├── lib/
│   └── main.dart
├── pubspec.yaml
└── ... (resto de archivos generados por flutter create)
```

---

## Alternativas y retos opcionales

### Ejemplo de referencia (personalización de la app de ejemplo)

* **Título de la app:** *Inventario de gadgets*
* **Título de la barra superior:** *Mi inventario*
* **Color base (`seedColor`):** `Colors.indigo`
* **Texto del contador:** *Películas vistas:*
* **Ícono del botón flotante:** `Icons.movie`, con tooltip *Marcar como vista*.

### Otras alternativas técnicas

1. **Probar Dart sin instalar nada:** [DartPad](https://dartpad.dev/) ejecuta Dart en el navegador. Útil para los ejercicios, pero no reemplaza el entorno de Flutter.
2. **Elegir el destino de ejecución:**
   * **Emulador o dispositivo físico (recomendado):** es el escenario real del curso.
   * `flutter run -d chrome`: ejecuta la app en el navegador. Sirve como respaldo para practicar si el emulador falla, pero **no cuenta** como evidencia en la entrega.
3. **Crear un proyecto solo para Android:** `flutter create --platforms=android inventario_gadgets` evita generar carpetas de otras plataformas.
4. **Proyecto Dart puro:** `dart create nombre_proyecto` crea un proyecto de consola sin Flutter, útil cuando solo se quiere practicar el lenguaje.
5. **Tipos explícitos o `var`:** ambos estilos son válidos. Para empezar, escribir el tipo ayuda a entender qué contiene cada variable.
6. **Gestionar varias versiones de Flutter:** herramientas como **FVM** permiten usar versiones distintas por proyecto. No es necesario en este curso.

### Retos opcionales

1. **`Set`:** reemplaza una lista de géneros por un `Set<String>` y comprueba que no admite repetidos.
2. **`enum`:** crea `enum Genero { accion, drama, comedia }` y úsalo en `Pelicula` en lugar de un `String`.
3. **`toString()`:** sobrescribe `toString()` en `Pelicula` para que `print(pelicula)` muestre el resumen directamente.
4. **Más cambios en la app:** modifica el incremento del contador (por ejemplo, de 1 en 1 a de 2 en 2) y agrega un segundo botón que lo reduzca.

---

## Checklist y solución de errores

### Checklist antes de entregar

- [ ] `flutter doctor` sin `[✗]` y con captura en `docs/flutter-doctor.png`.
- [ ] Diagnóstico inicial en `docs/diagnostico.md`.
- [ ] Análisis de una app móvil en `docs/analisis-app.md`, con problema, propuesta y evidencia.
- [ ] Proyecto creado desde cero como `inventario_gadgets` y estructura explicada en el README.
- [ ] App ejecutándose en emulador o dispositivo, con captura en `docs/app-ejecutando.png`.
- [ ] `main.dart` con al menos 4 cambios y sin textos residuales de la plantilla.
- [ ] 6 archivos en `ejercicios_dart/`, cada uno ejecutándose con `dart run` y con "Tu turno" completado.
- [ ] Primer commit creado desde terminal y repositorio público con historial.
- [ ] `build/` y `.dart_tool/` no aparecen en GitHub.
- [ ] Enlace al repositorio listo para entregar.

### Errores frecuentes: entorno

* **`flutter` no se reconoce como comando:** la carpeta `flutter/bin` no está en el PATH, o abriste la terminal antes de modificarlo. Corrige la variable y abre una terminal nueva.
* **`cmdline-tools component is missing`:** instala *Android SDK Command-line Tools (latest)* desde **Android Studio > SDK Manager > SDK Tools**.
* **`Android license status unknown` o licencias sin aceptar:** ejecuta `flutter doctor --android-licenses` y acepta todas.
* **`Unable to locate Android SDK`:** abre Android Studio al menos una vez, o indica la ruta con `flutter config --android-sdk <ruta>`.
* **`flutter devices` no muestra nada:** inicia el emulador desde Device Manager. En un dispositivo físico revisa el cable, la depuración USB y el aviso de autorización en la pantalla del teléfono. Si el emulador no arranca, verifica que la virtualización esté habilitada en la BIOS.
* **La primera ejecución parece congelada:** Gradle está descargando dependencias. Espera unos minutos; no cierres la terminal.
* **`"Clase01" is not a valid Dart package name`:** usa solo minúsculas, números y guion bajo: `inventario_gadgets`.

### Errores frecuentes: Dart

* **`A value of type 'Null' can't be assigned to a variable of type 'String'`:** la variable no admite `null`. Si el valor puede faltar, declárala como `String?`.
* **`The property 'length' can't be unconditionally accessed because the receiver can be 'null'`:** usa `?.length`, un valor por defecto con `??`, o comprueba `if (x != null)` antes.
* **`A value of type 'int?' can't be assigned to a variable of type 'int'`:** ocurre al leer un mapa (`votos['Coco']`). Agrega `?? 0` o similar.
* **`Constant variables must be initialized with a constant value`:** usaste `const` con un valor que solo se conoce al ejecutar (como `DateTime.now()`). Cambia a `final`.
* **`The named parameter 'titulo' is required, but there's no corresponding argument`:** falta pasar un parámetro marcado con `required` al crear el objeto.
* **`The argument type 'String' can't be assigned to the parameter type 'int'`:** el tipo del argumento no coincide con el que declara la función. Revisa el orden y el tipo.
* **`RangeError (index): Invalid value`:** el índice no existe en la lista. Los índices van de `0` a `length - 1`.
* **Faltan o sobran llaves, paréntesis o `;`:** el compilador marca la línea siguiente al error. Revisa también la anterior.

### Errores frecuentes: ejecución y Git

* **Cambié el valor inicial de una variable y no se refleja:** *hot reload* conserva el estado. Usa *hot restart* (`R`).
* **El cambio de color no se ve:** revisa que guardaste el archivo y que editaste el `theme` de `MyApp`, no otro archivo.
* **`build/` o `.dart_tool/` aparecen en `git status`:** el `.gitignore` fue borrado o modificado. Restáuralo y ejecuta `git rm -r --cached build .dart_tool`.
* **`rejected ... fetch first` al hacer `git push`:** creaste el repositorio con README o `.gitignore`. Crea uno nuevo completamente vacío.

## Recursos y documentación

- [Instalación oficial de Flutter](https://docs.flutter.dev/get-started/install)
- [Documentación del lenguaje Dart](https://dart.dev/language)
- [DartPad](https://dartpad.dev/), para probar fragmentos de Dart sin configurar un proyecto local.
- [Flutter: hot reload](https://docs.flutter.dev/tools/hot-reload)
- Documenta en el README del proyecto los pasos para ejecutar la app, la estructura de `ejercicios_dart/` y las evidencias de `docs/`.

## Ejemplos en la industria

- **Flutter:** equipos como Google usan Flutter para crear experiencias multiplataforma con una base de código compartida; la decisión de plataforma sigue dependiendo de las necesidades del producto.
- **Dart:** la separación entre tipos, datos y comportamiento que se practica con `Pelicula` es un patrón común para modelar entidades de dominio en aplicaciones.
- **Herramientas de desarrollo:** los ciclos rápidos de actualización visual, como *hot reload*, ayudan a validar hipótesis de interfaz antes de invertir en una compilación completa.

## Reflexión final

- ¿Qué parte del proceso de configuración te tomó más tiempo y cómo podrías hacerla reproducible para otra persona?
- ¿Qué te aportaron los tipos y *null safety* al detectar errores antes de ejecutar el programa?
- ¿Qué cambio visual verificaste con *hot reload* y qué aprendiste al comparar con *hot restart*?