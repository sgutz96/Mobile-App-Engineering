# Clase 02: Widgets Básicos, Composición Visual y Pantalla de Inicio

En esta clase se aprende a construir interfaces con el árbol de widgets de Flutter. Primero se crea un wireframe en Figma y se aplica la jerarquía visual y los principios Gestalt; después se traduce el diseño a una pantalla de cartelera cultural con logo, ícono propio y tipografías legibles.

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

Comprender la idea central de Flutter: **todo es un widget**. Se trabajan los widgets `Text`, `Container`, `Row`, `Column`, `Stack`, `Image` e `Icon`, y se aprende a **leer y a escribir el árbol de widgets** que forma una pantalla. Antes de implementar, se diseña un wireframe y se aplican principios de jerarquía visual y composición.

Además, la clase aborda la **identidad visual de la app**: por qué una app bien presentada importa, cómo convertir el **logo** que ya sabes crear en el **ícono de la aplicación** y cómo elegir y aplicar **tipografías** pensando en legibilidad y en diseño.

### Secuencia de la clase

1. **Problema UX:** identificar qué información necesita ver primero una persona al abrir el catálogo.
2. **Concepto técnico:** usar widgets para expresar jerarquía visual, proximidad y alineación.
3. **Laboratorio:** crear un wireframe sencillo en Figma y compararlo con el árbol de widgets.
4. **Validación:** comprobar que jerarquía, lectura y composición sean comprensibles en teléfono.

### Ejercicio asignado: Cartelera de eventos culturales

Esta clase empieza desde cero con `flutter create cartelera_eventos`. Construye una pantalla de eventos culturales o conciertos con identidad propia. No reutilices ni continúes proyectos de la Clase 01.

### Proceso obligatorio de diseño e implementación

1. **Investigar y ordenar:** identificar el evento destacado, la tarea principal y la información secundaria.
2. **Wireframear en Figma:** crear una pantalla móvil de baja fidelidad con jerarquía, espaciado y zonas de contenido.
3. **Revisar composición:** comprobar proximidad, semejanza, continuidad y alineación antes de programar.
4. **Traducir a widgets:** convertir cada región del wireframe en `Column`, `Row`, `Stack`, `Container`, `Text`, `Image` e `Icon`.
5. **Implementar y comparar:** ejecutar la pantalla y cotejar el resultado con el wireframe original.
6. **Validar:** pedir a una persona que identifique el evento destacado y la acción principal sin explicación previa.

---

## Tarea

### Pantalla de inicio de la cartelera cultural

Para esta entrega semanal, construirás desde cero la **pantalla de inicio de una cartelera de eventos culturales** con datos fijos: un evento destacado, una lista de eventos próximos, el logo propio en la barra superior y el ícono instalado en el dispositivo.

La entrega comienza con un wireframe de Figma y termina con la pantalla Flutter correspondiente. El wireframe debe diferenciar claramente encabezado, evento destacado, lista y acciones. No se evalúa la coincidencia píxel a píxel; sí se evalúa que la estructura, jerarquía y orden visual se hayan mantenido.

### Requisitos obligatorios del entregable

1. **Wireframe en Figma:** Crear una pantalla móvil de baja fidelidad con al menos una vista, jerarquía visual, evento destacado, información secundaria y lista de eventos. Guardar el enlace público de visualización o una captura en `docs/wireframe.png`.
2. **Composición y Gestalt:** Aplicar proximidad para agrupar datos relacionados, semejanza para mantener tarjetas consistentes y continuidad para ordenar la lectura. Documentar dos decisiones en el README.
3. **Traducción wireframe–widgets:** Anotar la correspondencia entre cada bloque del wireframe y su implementación Flutter. La pantalla debe usar con sentido `Text`, `Container`, `Row`, `Column`, `Stack`, `Image` e `Icon`.
4. **Datos estáticos y pantalla completa:** Crear el modelo `Evento` en `lib/models/` y una lista de mínimo 6 eventos en `lib/data/`. Mostrar un evento destacado con `Stack` y una lista generada a partir de datos. Ningún dato se escribirá repetido dentro de los widgets.
5. **Logo e ícono de la app:** Usar el logo propio como ícono de la aplicación, cambiar el nombre visible y mostrar el logo en `AppBar`.
6. **Tipografías propias:** Usar dos familias locales con jerarquía clara y justificarlas en el README.
7. **Git y evidencias:** Repositorio público con mínimo 3 commits, sin `build/` ni `.dart_tool/`. Incluir `docs/wireframe.png`, `docs/inicio.png` y `docs/icono-app.png`, además de una comparación breve antes/después.

> **Alcance:** los colores y estilos se escriben directamente en los widgets. La Clase 03 los centraliza en un tema (`ThemeData`). No se usan aún `ListView`, navegación ni estado: la lista se arma con datos fijos y la interacción llegará más adelante.

---

## Fundamentos UX/UI

- **Jerarquía visual:** la película destacada, los títulos de sección y las tarjetas deben tener niveles de atención distintos y reconocibles.
- **Consistencia:** reutiliza la misma pareja tipográfica, paleta y tratamiento de imágenes en toda la pantalla.
- **Legibilidad:** limita las sinopsis extensas, mantén contraste suficiente y comprueba la lectura de tildes y `ñ`.
- **Identidad:** el ícono, el logo y la tipografía deben expresar una misma personalidad sin competir con el contenido del catálogo.
- **Accesibilidad:** evita comunicar género o calificación solo mediante el color; acompaña los datos con texto o íconos.

### Principios Gestalt aplicados

| Principio | Aplicación en la cartelera |
|---|---|
| **Proximidad** | Título, fecha y lugar del evento aparecen cerca dentro de la misma tarjeta. |
| **Semejanza** | Todas las tarjetas usan la misma estructura, tamaño de metadatos e íconos para representar el mismo tipo de información. |
| **Continuidad** | La dirección visual guía desde el evento destacado hacia la lista y las siguientes acciones. |
| **Cierre o figura-fondo** | Una imagen, degradado o contenedor diferencia el contenido destacado del fondo. |

Estos principios permiten agrupar y diferenciar información antes de usar color o tipografía.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Wireframe y traducción** | Presenta un wireframe claro en Figma o como captura, relaciona cada bloque con widgets Flutter y mantiene la jerarquía y composición en la implementación. | El wireframe existe, pero falta la correspondencia completa o hay cambios visuales importantes sin justificar. | Hay una maqueta superficial o el código no sigue la estructura diseñada. | No presenta wireframe ni relación con la implementación. | **/ 1.0** |
| **2. Widgets, Gestalt y datos** | Los 7 widgets se usan con sentido, proximidad y semejanza agrupan información, continuidad organiza la lectura y mínimo 6 eventos provienen de `lib/data/`. | Cumple la mayoría de principios y datos, pero uno de los elementos o widgets principales no está claro. | Datos escritos dentro de los widgets, composición confusa o desbordamientos visibles. | No presenta pantalla de inicio ni datos. | **/ 1.0** |
| **3. Logo e ícono de la app** | Ícono propio visible en el dispositivo (captura), con versión adaptable de Android, nombre de app actualizado y logo en el `AppBar`. No queda el ícono de Flutter. | El ícono cambió pero se recorta mal en la máscara circular, falta el logo en el `AppBar`, o el nombre sigue siendo `clase02_flutter`. | Sigue el ícono por defecto de Flutter o la configuración del ícono tiene errores. | No presenta logo ni ícono. | **/ 1.0** |
| **4. Tipografía** | Dos familias locales declaradas en `pubspec.yaml` y aplicadas con jerarquía clara. Tildes y `ñ` se ven bien, el contraste es suficiente y hay justificación breve en el `README.md`. | Usa una sola familia, o la aplica solo en parte de la pantalla, o falta la justificación. | La fuente está declarada pero no se ve aplicada (el nombre no coincide), o el texto es difícil de leer por tamaño o contraste. | Usa solo la fuente por defecto. | **/ 1.0** |
| **5. Git y evidencias** | Repositorio público limpio (sin `build/` ni `.dart_tool/`), mínimo 3 commits semánticos y las dos capturas en `docs/`. | Funcional, pero con commits genéricos, menos de 3 commits o falta una de las capturas. | Archivos subidos manualmente desde la web de GitHub, el repositorio incluye `build/` o es privado. | No entrega enlace al repositorio. | **/ 1.0** |

---

## Dinámica de clase

### "Armando la Pantalla de Inicio, Widget por Widget"

* **Duración sugerida:** 120 minutos
* **Modalidad:** Demostración guiada + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Jerarquía, composición y wireframe (25 min)**
   * Identificar evento destacado, tareas principales y niveles de atención.
   * Aplicar proximidad, semejanza, continuidad y figura-fondo.
   * Crear el wireframe móvil en Figma.
2. **Bloque 2: Laboratorio guiado, `Text`, `Container`, `Row`, `Column` e `Icon` (25 min)**
   * Preparación del proyecto y experimentos pequeños con *hot reload*.
   * Ejes principal y cruzado de `Row` y `Column`.
3. **Bloque 3: `Stack` e `Image`, el evento destacado (20 min)**
   * Imagen de fondo, degradado y texto superpuesto con `Stack` y `Positioned`.
4. **Bloque 4: Reto práctico, datos estáticos y tarjetas (25 min)**
   * Modelo `Evento`, lista de datos y tarjetas generadas con `for`.
   * *Checkpoint en aula:* revisión de pantallas para validar rutas de imágenes, desbordamientos y uso del *Flutter Inspector*.
5. **Bloque 5: Identidad visual, logo y tipografía (20 min)**
   * Fuentes en `pubspec.yaml`, ícono de la app con `flutter_launcher_icons` y cambio del nombre.
6. **Bloque 6: Git, documentación y cierre (10 min)**
   * Commits por etapas, README con árbol de widgets y `git push`.

---

## Fundamentos teóricos

### ¿Por qué importan las aplicaciones móviles?

El teléfono es el dispositivo personal que más acompaña a las personas durante el día. Por eso, una gran parte de lo que se hace hoy con tecnología (pagar, moverse por la ciudad, estudiar, ver una película, pedir comida, hablar con otras personas) ocurre dentro de una **app**.

* **Siempre a la mano:** la app vive en la pantalla de inicio. Su ícono es una **presencia diaria de la marca**, incluso cuando no se abre.
* **Aprovecha el dispositivo:** cámara, ubicación, sensores, biometría y notificaciones se integran de forma directa y confiable.
* **Experiencia fluida y offline:** puede guardar datos en el dispositivo y seguir funcionando con poca o ninguna conexión.
* **Canal directo con el usuario:** permite construir una relación continua (notificaciones, cuentas, preferencias, favoritos) y sostiene modelos de negocio como suscripciones, compras dentro de la app, publicidad o comercio electrónico.
* **Un medio para el perfil Multimedia:** una app es un producto donde conviven diseño visual, imagen, tipografía, movimiento, narrativa e interacción. Es también una pieza fuerte de portafolio.

| Aspecto | Sitio web (responsive) | Aplicación móvil |
| :--- | :--- | :--- |
| **Acceso** | Se abre desde el navegador con una URL | Se instala desde una tienda y vive en la pantalla de inicio |
| **Funciones del dispositivo** | Acceso más limitado y desigual entre navegadores | Acceso amplio a cámara, sensores, notificaciones y almacenamiento |
| **Uso sin conexión** | Limitado | Posible y controlado por la app |
| **Presencia de marca** | Una pestaña entre muchas | Un ícono propio, siempre visible |
| **Distribución** | Publicar y listo | Requiere compilar y publicar en tiendas (se ve en la Clase 16) |

> **¿Qué hace buena a una app?** Un propósito claro, una primera pantalla que se entiende en pocos segundos, una identidad visual coherente (logo, color y tipografía), texto legible y respuesta rápida. La primera impresión se juega en tres lugares: **el ícono, la pantalla de inicio y la tipografía**. Esta clase trabaja los tres.

---

### Todo es un widget

En Flutter, **cada elemento de la interfaz es un widget**: un texto, un botón, un margen, una imagen, una fila y hasta la propia aplicación. Los widgets se **anidan** unos dentro de otros y forman un **árbol**. Construir una pantalla es decidir qué widget contiene a cuál.

Un widget propio es una clase que extiende `StatelessWidget` y devuelve otros widgets en su método `build`:

```dart
class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return const Text('Hola, widgets');   // build siempre devuelve un widget
  }
}
```

* **`Stateless`** significa "sin estado interno": el widget se dibuja igual siempre que reciba los mismos datos. El estado (datos que cambian) se estudia en la Clase 08.
* **`const`** en un widget indica que no cambiará nunca, y Flutter puede reutilizarlo sin reconstruirlo. El analizador de código sugiere agregarlo cuando es posible.
* **Estructura básica de una pantalla:** `Scaffold` (el esqueleto) con un `appBar` (barra superior) y un `body` (el contenido).

---

### Los widgets de la clase

| Widget | Para qué sirve | Propiedades clave |
| :--- | :--- | :--- |
| **`Text`** | Muestra texto | `style` (`TextStyle`), `maxLines`, `overflow`, `textAlign` |
| **`Container`** | Caja que agrupa un hijo y le da tamaño, espacio y apariencia | `padding`, `margin`, `width`, `height`, `decoration` (`BoxDecoration`: `color`, `borderRadius`, `border`, `gradient`) |
| **`Row`** | Coloca hijos en **horizontal** | `children`, `mainAxisAlignment`, `crossAxisAlignment`, `mainAxisSize` |
| **`Column`** | Coloca hijos en **vertical** | Las mismas que `Row` |
| **`Stack`** | **Superpone** hijos uno sobre otro | `children`, `alignment`; con `Positioned` se ubica cada hijo |
| **`Image`** | Muestra una imagen | `Image.asset(...)`, `fit`, `width`, `height` |
| **`Icon`** | Muestra un ícono vectorial | `Icons.xxx`, `size`, `color` |

**Widgets de apoyo** que aparecerán en la guía: `Scaffold`, `AppBar`, `SafeArea`, `SingleChildScrollView` (permite desplazar el contenido), `SizedBox` (espacio fijo entre widgets), `ClipRRect` (recorta con esquinas redondeadas) y `Expanded` (reparte el espacio sobrante, se profundiza en la Clase 04).

> **Regla práctica:** `Container` para dar caja y fondo, `Padding`/`SizedBox` para separar, `Row` y `Column` para ordenar, `Stack` solo cuando algo debe quedar *encima* de otra cosa.

---

### Row y Column: eje principal y eje cruzado

`Row` y `Column` ordenan a sus hijos a lo largo de un **eje principal** y los alinean en el **eje cruzado** (el perpendicular).

| | Eje principal (`mainAxis`) | Eje cruzado (`crossAxis`) |
| :--- | :--- | :--- |
| **`Row`** | Horizontal | Vertical |
| **`Column`** | Vertical | Horizontal |

| `mainAxisAlignment` | Efecto |
| :--- | :--- |
| `start` / `center` / `end` | Agrupa los hijos al inicio, centro o final |
| `spaceBetween` | Primer y último hijo en los extremos, espacio igual entre ellos |
| `spaceAround` / `spaceEvenly` | Reparte el espacio libre alrededor o de forma pareja |

Para `crossAxisAlignment` los valores habituales son `start`, `center`, `end` y `stretch` (estira los hijos a todo el ancho o alto disponible).

> **Importante:** una `Column` ocupa por defecto **todo el alto disponible** (`mainAxisSize: MainAxisSize.max`). Cuando se quiere que ocupe solo lo que necesita, se usa `mainAxisSize: MainAxisSize.min`.

---

### Stack y Positioned

`Stack` apila sus hijos: el primero queda al fondo y el último arriba. Su tamaño lo define el hijo **no posicionado** más grande. Con `Positioned` se fija un hijo a los bordes del `Stack`:

```dart
Stack(
  children: [
    Image.asset('assets/img/evento_1.jpg'),        // fondo
    Positioned(left: 16, bottom: 16, child: Text('Título')),   // encima, abajo a la izquierda
  ],
)
```

`Positioned.fill` estira un hijo para cubrir todo el `Stack`, y es la forma habitual de poner un **degradado** sobre una imagen para que el texto se lea bien.

---

### Leer el árbol de widgets

Leer el árbol es la habilidad central de esta clase: dado un diseño, saber qué widgets lo componen y cómo se anidan. El árbol de la pantalla de esta clase es:

```text
MaterialApp
└── HomeScreen
    └── Scaffold
        ├── AppBar
        │   └── Row
        │       ├── Image            (logo)
        │       ├── SizedBox
        │       └── Text             (nombre de la app)
        └── SafeArea
            └── SingleChildScrollView
                └── Column
                    ├── Text         ("Destacada")
                    ├── ClipRRect
                    │   └── Stack
                    │       ├── Image
                    │       ├── Positioned.fill → Container   (degradado)
                    │       └── Positioned → Column
                    │           ├── Container → Text          (etiqueta de género)
                    │           ├── Text                      (título)
                    │           └── Row → Icon + Text         (calificación)
                    ├── Text         ("Populares")
                    └── Container × n    (una tarjeta por película)
                        └── Row
                            ├── ClipRRect → Image
                            └── Expanded → Column
                                ├── Text (título)
                                ├── Text (género y año)
                                ├── Row → Icon + Text
                                └── Text (sinopsis)
```

Con la app en ejecución, el **Flutter Inspector** (en Android Studio, o en las *DevTools* desde VS Code) muestra este mismo árbol y permite seleccionar un elemento de la pantalla para ver qué widget lo produce.

---

### Identidad visual: el logo como ícono de la app

Ya sabes diseñar logos; en esta clase ese logo se convierte en el **ícono de la aplicación**. Esto es lo que debes tener en cuenta:

**Archivos que necesitas**

| Archivo | Descripción | Uso |
| :--- | :--- | :--- |
| `assets/icon/icon.png` | PNG **cuadrado de 1024 × 1024 px**, **opaco** (con el color de fondo incluido), logo centrado y sin esquinas redondeadas. | iOS y Android clásico |
| `assets/icon/icon_foreground.png` | PNG de 1024 × 1024 px con **fondo transparente** y solo el logo, con aire alrededor. | Capa frontal del ícono adaptable de Android |
| `assets/img/logo.png` | Logo en PNG con fondo transparente, para mostrar dentro de la app (por ejemplo, `AppBar`). | Interfaz |

**Criterios de diseño**

* **Forma simple y reconocible:** pocos elementos, uno o dos colores, alto contraste con el fondo.
* **Debe leerse pequeño:** redúcelo a 48 × 48 px y comprueba que se sigue entendiendo. Evita textos largos y detalles finos.
* **Deja margen de seguridad:** Android recorta el ícono con una máscara (círculo, cuadrado redondeado u otras formas según el fabricante). Mantén lo importante en el **centro, aproximadamente el 60 %** del lienzo.
* **Coherencia:** usa la misma paleta y el mismo carácter visual de la app (colores y tipografía).
* **iOS no admite transparencia** en el ícono, y exige que el diseño llene todo el cuadrado. Por eso `icon.png` es opaco y de borde a borde.
* **Originalidad:** usa un logo propio. No copies marcas existentes.

**Nombre de la app:** es el texto que aparece bajo el ícono. Debe ser **corto** (idealmente de unos 12 caracteres o menos) para que el sistema no lo trunque.

> **Ícono adaptable de Android:** se compone de dos capas, una de fondo y una de frente, que el sistema recorta y puede mover ligeramente. Por eso se entrega el logo en una capa transparente aparte y el fondo como un color.

---

### Tipografía: legibilidad y diseño

La tipografía es una de las decisiones que más afectan la percepción de una app, porque **casi toda la interfaz es texto**. Una buena elección equilibra dos objetivos: que el texto se **lea sin esfuerzo** y que **exprese la personalidad** del producto.

**Principios**

* **Máximo dos familias:** una para **títulos** (con carácter) y otra para **texto de lectura** (neutra y muy legible). Más familias generan ruido visual.
* **Títulos con personalidad, cuerpo con claridad:** una fuente decorativa sirve en un título corto, pero cansa en un párrafo.
* **La jerarquía se construye con tamaño y peso**, no con más fuentes. Un título más grande y en negrita, un metadato más pequeño y en gris.
* **Tamaños en pantalla móvil:** el texto de lectura funciona bien desde **14 px** en adelante. Evita bajar de **12 px** y evita pesos muy finos en tamaños pequeños.
* **Contraste suficiente:** la recomendación de accesibilidad (WCAG AA) es una relación de **4,5:1** para texto normal. Puedes comprobarlo con el *Contrast Checker* de WebAIM.
* **Interlineado cómodo:** para párrafos, entre 1,4 y 1,6 veces el tamaño de letra (`height: 1.4` en `TextStyle`).
* **Evita el texto todo en mayúsculas** en frases largas: se lee más lento.
* **Verifica los caracteres del español:** la fuente debe incluir `á é í ó ú ñ ü ¿ ¡`. Si faltan, aparecen cuadros vacíos.
* **Respeta el tamaño de texto del usuario:** quien aumenta la letra en los ajustes del teléfono no debe ver la interfaz rota. Por eso no se fijan alturas ajustadas en cajas que contienen texto.

**Pareja de fuentes sugeridas** (todas en [Google Fonts](https://fonts.google.com/), con licencia libre que permite incluirlas en una app):

| Estilo | Títulos | Texto de lectura | Cuándo usarla |
| :--- | :--- | :--- | :--- |
| **Moderno y limpio** | Poppins | Lato | Catálogos, apps de contenido, interfaces actuales |
| **Editorial / cine clásico** | Playfair Display | Source Sans 3 | Cartelera, crítica, estilo elegante |
| **Cinematográfico** | Bebas Neue (solo títulos cortos) | Roboto | Afiches y portadas con impacto |
| **Tecnológico** | Montserrat | Open Sans | Apps funcionales y neutras |

**Escala tipográfica de la pantalla de esta clase:**

| Rol | Familia | Tamaño | Peso |
| :--- | :--- | :---: | :--- |
| Título de la película destacada | Poppins | 26 | Bold (700) |
| Título de sección | Poppins | 18 | SemiBold (600) |
| Título de tarjeta | Poppins | 16 | SemiBold (600) |
| Sinopsis (texto de lectura) | Lato | 14 | Regular (400) |
| Género y año (metadatos) | Lato | 13 | Regular (400) |
| Etiqueta | Lato | 12 | Bold (700) |

> En la **Clase 03** esta escala se centralizará en el tema de la app (`ThemeData` y `TextTheme`), de modo que los estilos se definan una sola vez.

---

## Guía paso a paso

### Paso 1: Crear el proyecto y limpiar la plantilla

```bash
flutter create clase02_flutter
cd clase02_flutter
```

Reemplaza todo el contenido de `lib/main.dart` por:

```dart
import 'package:flutter/material.dart';
import 'screens/home_screen.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Cartelera Cultural',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(
          seedColor: Colors.indigo,
          brightness: Brightness.dark,
        ),
        scaffoldBackgroundColor: const Color(0xFF0F172A),
      ),
      home: const HomeScreen(),
    );
  }
}
```

Crea el archivo `lib/screens/home_screen.dart` con una versión mínima para que el proyecto compile:

```dart
import 'package:flutter/material.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return const Scaffold(
      body: Center(child: Text('Hola, widgets')),
    );
  }
}
```

Ejecuta `flutter run` y comprueba que se ve el texto. Borra también el archivo `test/widget_test.dart` (hace referencia a la app de ejemplo que ya no existe y fallaría).

---

### Paso 2: Preparar los recursos (imágenes, logo y fuentes)

**Estructura de carpetas de recursos:**

```text
clase02_flutter/
└── assets/
    ├── fonts/
    │   ├── Poppins-Regular.ttf
    │   ├── Poppins-SemiBold.ttf
    │   ├── Poppins-Bold.ttf
    │   ├── Lato-Regular.ttf
    │   └── Lato-Bold.ttf
    ├── icon/
    │   ├── icon.png                  # 1024x1024, opaco
    │   └── icon_foreground.png       # 1024x1024, fondo transparente
    └── img/
        ├── logo.png                  # logo para el AppBar
        ├── evento_1.jpg
        ├── evento_2.jpg
        └── ... (mínimo 6)
```

**Fuentes:**

1. Entra a [fonts.google.com](https://fonts.google.com/), busca **Poppins** y **Lato**, y descarga cada familia.
2. Del archivo descomprimido copia a `assets/fonts/` solo los pesos que vas a usar (*Regular*, *SemiBold* y *Bold* para Poppins; *Regular* y *Bold* para Lato).
3. **Los nombres de archivo pueden variar** según la versión de la descarga (algunas incluyen una carpeta `static/`). Copia el nombre exacto que descargaste en el `pubspec.yaml`.

**Imágenes de los eventos:**
* Usa imágenes libres de derechos o de tu propia autoría (por ejemplo, de [Unsplash](https://unsplash.com/) o [Pexels](https://www.pexels.com/)), o pósteres propios para eventos ficticios.
* **Reduce su tamaño** antes de usarlas: con unos 600 px de ancho y menos de 300 KB por imagen es suficiente. Las imágenes enormes ralentizan la app.
* Nombres en minúsculas, **sin espacios ni tildes**.

**Declarar recursos y fuentes en `pubspec.yaml`:**

Busca la sección `flutter:` y déjala así. **La indentación con espacios (nunca tabuladores) es parte de la sintaxis de YAML**:

```yaml
flutter:
  uses-material-design: true

  assets:
    - assets/img/

  fonts:
    - family: Poppins
      fonts:
        - asset: assets/fonts/Poppins-Regular.ttf
        - asset: assets/fonts/Poppins-SemiBold.ttf
          weight: 600
        - asset: assets/fonts/Poppins-Bold.ttf
          weight: 700
    - family: Lato
      fonts:
        - asset: assets/fonts/Lato-Regular.ttf
        - asset: assets/fonts/Lato-Bold.ttf
          weight: 700
```

Guarda y ejecuta:

```bash
flutter pub get
```

> `assets/img/` (con la barra final) declara **toda la carpeta**. La carpeta `assets/icon/` no se declara: solo la lee la herramienta que genera el ícono (Paso 6), la app no la carga al ejecutarse.

---

### Paso 3: Modelo y datos estáticos

**`lib/models/evento.dart`**

```dart
class Evento {
  final int id;
  final String nombre;
  final String categoria;
  final String fecha;
  final String lugar;
  final String imagen;
  final String descripcion;

  const Evento({
    required this.id,
    required this.nombre,
    required this.categoria,
    required this.fecha,
    required this.lugar,
    required this.imagen,
    required this.descripcion,
  });
}
```

El constructor es `const` para declarar datos estáticos como constantes.

**`lib/data/eventos.dart`**

```dart
import '../models/evento.dart';

const List<Evento> eventos = [
  Evento(
    id: 1,
    nombre: 'Festival de música',
    categoria: 'Música',
    fecha: 'Viernes 18:30',
    lugar: 'Parque central',
    imagen: 'assets/img/evento_1.jpg',
    descripcion: 'Descripción corta del evento.',
  ),
  Evento(
    id: 2,
    nombre: 'Exposición de arte',
    categoria: 'Arte',
    fecha: 'Sábado 11:00',
    lugar: 'Museo local',
    imagen: 'assets/img/evento_2.jpg',
    descripcion: 'Descripción corta del evento.',
  ),
  // ... hasta completar mínimo 6 eventos, cada uno con un id distinto
];
```

Registra el primer commit:

```bash
git init
git add .
git commit -m "chore: agregar recursos, fuentes, modelo y datos de eventos"
```

---

### Paso 4: Calentamiento, los widgets uno por uno

Antes de armar la pantalla final, experimenta. Reemplaza el contenido de `home_screen.dart` por este ejemplo y úsalo con *hot reload*:

```dart
import 'package:flutter/material.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Hola, widgets')),
      body: Center(
        child: Container(
          padding: const EdgeInsets.all(20),
          decoration: BoxDecoration(
            color: Colors.indigo,
            borderRadius: BorderRadius.circular(16),
          ),
          child: const Row(
            mainAxisSize: MainAxisSize.min,
            children: [
              Icon(Icons.movie, color: Colors.white),
              SizedBox(width: 10),
              Text(
                'Mi primer widget compuesto',
                style: TextStyle(color: Colors.white, fontSize: 18),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

**Tu turno (no se entrega, es para entender):**

* Cambia `Row` por `Column` y observa cómo cambia el eje principal. Ajusta `mainAxisAlignment` y `crossAxisAlignment`.
* Agrega `width: 300` al `Container` y prueba `mainAxisAlignment: MainAxisAlignment.spaceBetween` en el `Row` (quita antes `mainAxisSize: MainAxisSize.min`).
* Reemplaza el `Icon` por `Image.asset('assets/img/evento_1.jpg', width: 60)` y prueba los valores de `fit`: `BoxFit.cover`, `contain` y `fill`.
* Envuelve el `Container` dentro de un `Stack` junto a otro `Container` de otro color y observa el orden de las capas.
* Escribe un texto más largo que la pantalla y observa la franja amarilla y negra de desbordamiento (`overflow`).

---

### Paso 5: Construir la pantalla de inicio

Reemplaza `lib/screens/home_screen.dart` por la versión completa. Léela de arriba a abajo siguiendo el árbol de la teoría:

```dart
import 'package:flutter/material.dart';
import '../data/eventos.dart';
import '../models/evento.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  // Colores (en la Clase 03 pasarán al tema de la app)
  static const Color _fondo = Color(0xFF0F172A);
  static const Color _fondoTarjeta = Color(0xFF1E293B);
  static const Color _borde = Color(0xFF334155);
  static const Color _acento = Color(0xFF38BDF8);

  // Estilos de texto: títulos en Poppins, lectura en Lato
  static const TextStyle _estiloSeccion = TextStyle(
    fontFamily: 'Poppins',
    fontWeight: FontWeight.w600,
    fontSize: 18,
    color: Colors.white,
  );
  static const TextStyle _estiloTituloDestacada = TextStyle(
    fontFamily: 'Poppins',
    fontWeight: FontWeight.w700,
    fontSize: 26,
    color: Colors.white,
  );
  static const TextStyle _estiloTituloTarjeta = TextStyle(
    fontFamily: 'Poppins',
    fontWeight: FontWeight.w600,
    fontSize: 16,
    color: Colors.white,
  );
  static const TextStyle _estiloMeta = TextStyle(
    fontFamily: 'Lato',
    fontSize: 13,
    color: Color(0xFF94A3B8),
  );
  static const TextStyle _estiloCuerpo = TextStyle(
    fontFamily: 'Lato',
    fontSize: 14,
    height: 1.4,
    color: Color(0xFFCBD5E1),
  );
  static const TextStyle _estiloEtiqueta = TextStyle(
    fontFamily: 'Lato',
    fontWeight: FontWeight.w700,
    fontSize: 12,
    color: _fondo,
  );

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: _fondo,
        title: Row(
          children: [
            Image.asset('assets/img/logo.png', height: 32),
            const SizedBox(width: 10),
            const Text(
              'Cartelera Cultural',
              style: TextStyle(
                fontFamily: 'Poppins',
                fontWeight: FontWeight.w700,
                fontSize: 20,
              ),
            ),
          ],
        ),
      ),
      body: SafeArea(
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              const Text('Destacada', style: _estiloSeccion),
              const SizedBox(height: 12),
              _construirDestacado(eventos.first),
              const SizedBox(height: 24),
              const Text('Populares', style: _estiloSeccion),
              const SizedBox(height: 12),
              for (final evento in eventos) _construirTarjeta(evento),
            ],
          ),
        ),
      ),
    );
  }

  // Evento destacado: imagen + degradado + texto, superpuestos con Stack
  Widget _construirDestacado(Evento evento) {
    return ClipRRect(
      borderRadius: BorderRadius.circular(16),
      child: Stack(
        children: [
          Image.asset(
            evento.imagen,
            width: double.infinity,
            height: 240,
            fit: BoxFit.cover,
          ),
          Positioned.fill(
            child: Container(
              decoration: const BoxDecoration(
                gradient: LinearGradient(
                  begin: Alignment.topCenter,
                  end: Alignment.bottomCenter,
                  colors: [Colors.transparent, Colors.black87],
                ),
              ),
            ),
          ),
          Positioned(
            left: 16,
            right: 16,
            bottom: 16,
            child: Column(
              mainAxisSize: MainAxisSize.min,
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Container(
                  padding: const EdgeInsets.symmetric(
                    horizontal: 10,
                    vertical: 4,
                  ),
                  decoration: BoxDecoration(
                    color: _acento,
                    borderRadius: BorderRadius.circular(999),
                  ),
                  child: Text(evento.categoria, style: _estiloEtiqueta),
                ),
                const SizedBox(height: 8),
                Text(evento.nombre, style: _estiloTituloDestacada),
                const SizedBox(height: 4),
                Row(
                  children: [
                    const Icon(Icons.location_on, color: Colors.amber, size: 18),
                    const SizedBox(width: 4),
                    Text(
                      '${evento.fecha} · ${evento.lugar}',
                      style: _estiloCuerpo,
                    ),
                  ],
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  // Tarjeta de evento: Container con un Row (imagen + textos)
  Widget _construirTarjeta(Evento evento) {
    return Container(
      margin: const EdgeInsets.only(bottom: 14),
      padding: const EdgeInsets.all(12),
      decoration: BoxDecoration(
        color: _fondoTarjeta,
        borderRadius: BorderRadius.circular(14),
        border: Border.all(color: _borde),
      ),
      child: Row(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          ClipRRect(
            borderRadius: BorderRadius.circular(10),
            child: Image.asset(
              evento.imagen,
              width: 80,
              height: 110,
              fit: BoxFit.cover,
            ),
          ),
          const SizedBox(width: 12),
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(evento.nombre, style: _estiloTituloTarjeta),
                const SizedBox(height: 2),
                Text(
                  '${evento.categoria} · ${evento.fecha}',
                  style: _estiloMeta,
                ),
                const SizedBox(height: 6),
                Row(
                  children: [
                    const Icon(Icons.location_on, color: Colors.amber, size: 16),
                    const SizedBox(width: 4),
                    Expanded(
                      child: Text(evento.lugar, style: _estiloMeta),
                    ),
                  ],
                ),
                const SizedBox(height: 6),
                Text(
                  evento.descripcion,
                  maxLines: 2,
                  overflow: TextOverflow.ellipsis,
                  style: _estiloCuerpo,
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

**Puntos para observar:**

* `for (final evento in eventos) _construirTarjeta(evento)` es un **`for` dentro de una lista de widgets**: genera una tarjeta por cada evento. Es el `for` de la Clase 01 aplicado a la interfaz. En la Clase 10 se reemplaza por `ListView.builder`.
* `Expanded` hace que la columna de textos use **solo el ancho sobrante** de la fila; sin él, un texto largo desborda.
* `Column(mainAxisSize: MainAxisSize.min)` dentro de `Positioned` evita que la columna ocupe todo el alto del `Stack` y deje el texto arriba.
* `ClipRRect` recorta la imagen con esquinas redondeadas. `Container` no recorta a sus hijos por sí solo.
* `_construirDestacada` y `_construirTarjeta` son métodos auxiliares para mantener el código legible. En la **Clase 11** se convertirán en widgets propios y reutilizables.

Con el logo ya incluido en `assets/img/logo.png`, ejecuta la app. Si no tienes aún el logo, deja un archivo provisional con ese nombre.

```bash
git add .
git commit -m "feat: construir pantalla de inicio con Stack, Row y Column"
```

---

### Paso 6: Ícono de la app y nombre

**6.1 Configurar `flutter_launcher_icons`**

Agrega el paquete como dependencia de desarrollo:

```bash
flutter pub add dev:flutter_launcher_icons
```

Luego agrega este bloque en `pubspec.yaml`, **al nivel de `flutter:`** (sin indentación, como una sección propia del archivo):

```yaml
flutter_launcher_icons:
  android: true
  ios: true
  image_path: "assets/icon/icon.png"
  remove_alpha_ios: true
  adaptive_icon_background: "#0F172A"
  adaptive_icon_foreground: "assets/icon/icon_foreground.png"
```

* `image_path`: el ícono opaco de 1024 × 1024 px.
* `adaptive_icon_background`: color de fondo del ícono adaptable de Android (pon el color de tu paleta).
* `adaptive_icon_foreground`: el logo con fondo transparente.
* `remove_alpha_ios`: quita la transparencia en iOS, que no la admite.

Genera los íconos:

```bash
flutter pub get
dart run flutter_launcher_icons
```

La herramienta crea todos los tamaños necesarios dentro de `android/` y `ios/`.

**6.2 Cambiar el nombre de la app (Android)**

Abre `android/app/src/main/AndroidManifest.xml` y modifica el atributo `android:label` de la etiqueta `<application>`:

```xml
<application
    android:label="Cartelera Cultural"
    android:name="${applicationName}"
    android:icon="@mipmap/ic_launcher">
```

> Deja los demás atributos como están. Solo cambia el valor de `android:label`.

**6.3 Reinstalar y verificar**

Los cambios de ícono y nombre son **recursos nativos**: *hot reload* y *hot restart* no los aplican. Desinstala la app del dispositivo (o del emulador) y vuelve a ejecutarla:

```bash
flutter run
```

Sal de la app (botón de inicio) y busca el ícono en el menú de aplicaciones. Toma las dos capturas: `docs/inicio.png` (la app abierta) y `docs/icono-app.png` (el ícono y el nombre en el menú).

```bash
git add .
git commit -m "feat: agregar icono propio y nombre de la app"
```

---

### Paso 7: Documentar y subir a GitHub

Reemplaza el `README.md` del proyecto por una versión propia con este contenido mínimo:

```markdown
# Cartelera Cultural - Pantalla de inicio (Clase 02)

Pantalla de inicio de una cartelera cultural construida desde un wireframe en Figma.

### Capturas
![Wireframe](docs/wireframe.png)
![Pantalla de inicio](docs/inicio.png)
![Ícono de la app](docs/icono-app.png)

### Árbol de widgets
(pega aquí el árbol de tu pantalla, como en la guía de la clase)

### Correspondencia wireframe–widgets
Explica qué bloque del wireframe corresponde a `Column`, `Row`, `Stack`, `Container`, `Text`, `Image` e `Icon`.

### Decisiones de composición
- **Proximidad:** agrupa...
- **Semejanza:** mantiene...
- **Continuidad:** organiza...

### Tipografías
- **Títulos: [nombre de la fuente].** Por qué la elegí (personalidad, relación con la temática).
- **Texto de lectura: [nombre de la fuente].** Por qué la elegí (legibilidad, tamaños, tildes y ñ).

### Identidad
Breve descripción del logo: qué representa, qué colores usa y cómo se adapta a la paleta de la app.
```

Haz el commit de documentación y sube el proyecto:

```bash
git add .
git commit -m "docs: agregar capturas, arbol de widgets y justificacion de tipografias"

git status    # build/ y .dart_tool/ NO deben aparecer
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

Estructura final esperada:

```text
cartelera_eventos/
├── android/ ios/ ...            # generados por Flutter (con tu ícono)
├── assets/
│   ├── fonts/
│   ├── icon/
│   └── img/
├── docs/
│   ├── inicio.png
│   └── icono-app.png
├── lib/
│   ├── data/eventos.dart
│   ├── models/evento.dart
│   ├── screens/home_screen.dart
│   └── main.dart
├── .gitignore
├── pubspec.yaml
└── README.md
```

---

## Alternativas y retos opcionales

### Ejemplo de referencia (identidad de la app)

* **Nombre:** *Cartelera Cultural*
* **Logo:** una combinación de escenario y estrellas, simplificada en celeste (`#38BDF8`) sobre azul noche (`#0F172A`).
* **Ícono adaptable:** fondo azul noche, logo centrado en la capa frontal.
* **Tipografías:** Poppins (títulos) y Lato (texto de lectura).
* **Pantalla:** un evento destacado con imagen y categoría, seguido de una lista de tarjetas con fecha, lugar, descripción y una estructura visual repetible.

### Otras alternativas técnicas

1. **Fuentes con el paquete `google_fonts`:** `flutter pub add google_fonts` y luego `GoogleFonts.poppins(...)`. Es cómodo, pero por defecto **descarga la fuente por internet** la primera vez. Para esta clase se usan archivos locales porque la app funciona sin conexión y se entiende qué declara `pubspec.yaml`.
2. **Ícono sin paquetes:** en Android Studio, clic derecho sobre la carpeta `android/app/src/main/res` > **New > Image Asset** genera los tamaños de forma visual. Es una opción válida, pero el resultado queda solo en el proyecto de Android.
3. **`Card` en lugar de `Container`:** `Card` es un widget de Material que ya incluye elevación y bordes redondeados. Usamos `Container` porque permite ver y controlar cada propiedad de `BoxDecoration`.
4. **`ListView` en lugar de `SingleChildScrollView` + `Column`:** `ListView` es más eficiente con listas largas. Se estudia en la Clase 10.
5. **Espacios con `spacing`:** a partir de Flutter 3.27, `Row` y `Column` aceptan el parámetro `spacing` para separar hijos sin usar `SizedBox`. Con versiones anteriores no existe.
6. **Logo en SVG:** el paquete `flutter_svg` permite mostrar logos vectoriales que escalan sin perder nitidez. Se puede explorar como ampliación.
7. **Imágenes desde internet:** `Image.network('https://...')` sirve para prototipos, pero depende de la conexión. Se usará en la Clase 12 con una API.

### Retos opcionales

1. **Categoría sobre la imagen:** coloca la categoría en una esquina de la imagen usando un `Stack` y un `Positioned`.
2. **Sombras:** agrega `boxShadow` a la `BoxDecoration` de las tarjetas.
3. **Íconos de acción:** agrega a la `AppBar` el parámetro `actions` con un `Icon(Icons.search)` (aún sin funcionalidad).
4. **Prueba de accesibilidad:** en los ajustes del teléfono aumenta el tamaño de la letra y comprueba que la pantalla no muestra desbordamientos.
5. **Otra pareja de fuentes:** prueba la combinación *Editorial* de la tabla y compara la personalidad de la pantalla.

---

## Checklist y solución de errores

### Checklist antes de entregar

- [ ] Wireframe móvil creado en Figma y guardado o enlazado.
- [ ] Wireframe aplica jerarquía visual y los principios de proximidad, semejanza y continuidad.
- [ ] README relaciona bloques del wireframe con widgets y explica cambios realizados al implementar.
- [ ] `Evento` y mínimo 6 eventos están separados de la construcción visual.
- [ ] Captura `docs/wireframe.png` o enlace Figma y capturas `docs/inicio.png` e `docs/icono-app.png`.
- [ ] La pantalla usa `Text`, `Container`, `Row`, `Column`, `Stack`, `Image` e `Icon`.
- [ ] Existen `lib/models/evento.dart` y `lib/data/eventos.dart` con mínimo 6 eventos.
- [ ] No hay franjas amarillas de desbordamiento ni advertencias en la consola.
- [ ] Las imágenes cargan, están proporcionadas y no pesan demasiado.
- [ ] Dos familias de fuentes en `assets/fonts/`, declaradas en `pubspec.yaml` y visibles en pantalla.
- [ ] Las tildes y la `ñ` se ven correctamente.
- [ ] El ícono propio aparece en el menú del dispositivo, con el nombre actualizado.
- [ ] El logo aparece en el `AppBar`.
- [ ] `README.md` con capturas, árbol de widgets y justificación de las tipografías.
- [ ] Repositorio público con mínimo 3 commits desde terminal y sin `build/` ni `.dart_tool/`.

### Errores frecuentes: widgets y diseño

* **`A RenderFlex overflowed by N pixels on the right` (franja amarilla y negra):** el contenido de un `Row` o `Column` es más grande que el espacio. Envuelve el hijo largo en `Expanded`, limita el texto con `maxLines` y `overflow: TextOverflow.ellipsis`, o permite desplazar con `SingleChildScrollView`.
* **`Incorrect use of ParentDataWidget`:** `Positioned` solo funciona como hijo directo de un `Stack`, y `Expanded` solo dentro de un `Row` o `Column`.
* **`Cannot provide both a color and a decoration to the Container`:** si usas `decoration`, el color va dentro de `BoxDecoration(color: ...)`, no como parámetro aparte.
* **`Not a constant expression` o `Invalid constant value`:** usaste `const` con un dato que se conoce al ejecutar (por ejemplo, `const Text(evento.nombre)`). Quita el `const` de ese widget.
* **El texto del `Stack` queda arriba y no abajo:** falta `mainAxisSize: MainAxisSize.min` en la `Column` que está dentro del `Positioned`.
* **Vertical viewport was given unbounded height:** colocaste un `ListView` o similar dentro de una `Column` sin límite de altura. En esta clase no hace falta `ListView`: usa `SingleChildScrollView` + `Column`.
* **La imagen se ve estirada o deformada:** agrega `fit: BoxFit.cover` y define `width` y `height`.
* **`Bad state: No element`:** usaste `eventos.first` con una lista vacía. Verifica que `eventos.dart` tenga datos.

### Errores frecuentes: recursos, fuentes e ícono

* **`Unable to load asset: "assets/img/evento_1.jpg"`:** la ruta no coincide (mayúsculas, extensión o carpeta), la carpeta no está declarada en `pubspec.yaml`, o no se ejecutó `flutter pub get`. Tras cambiar `pubspec.yaml` haz *hot restart* o vuelve a ejecutar la app.
* **`Error on line X, column Y: Mapping values are not allowed here` en `pubspec.yaml`:** error de indentación. YAML usa **espacios** (no tabuladores) y cada nivel debe estar bien alineado.
* **La fuente no se aplica y no aparece ningún error:** Flutter usa la fuente por defecto en silencio. Verifica que el nombre de `family:` en `pubspec.yaml` sea **idéntico** a `fontFamily:` en el código, que las rutas de los `.ttf` existan y que hayas reiniciado la app.
* **Aparecen cuadros vacíos en lugar de tildes o `ñ`:** la fuente no incluye esos caracteres. Elige una con soporte para el alfabeto latino extendido (las de la tabla de la clase lo tienen).
* **El peso (`FontWeight.w600`) no cambia el aspecto:** falta declarar ese archivo con su `weight:` en `pubspec.yaml`.
* **El ícono no cambia en el dispositivo:** desinstala la app y ejecútala de nuevo. Si persiste, ejecuta `flutter clean`, `flutter pub get`, `dart run flutter_launcher_icons` y vuelve a ejecutar.
* **El ícono se ve recortado en la máscara circular:** el logo ocupa demasiado de la capa frontal. Deja más aire alrededor (el centro, aproximadamente el 60 %) en `icon_foreground.png`.
* **El ícono se ve con un cuadro negro en iOS:** el ícono tenía transparencia. Usa un `icon.png` opaco y mantén `remove_alpha_ios: true`.
* **El nombre bajo el ícono sigue siendo `clase02_flutter`:** falta cambiar `android:label` en `AndroidManifest.xml`, o no desinstalaste la app antes de volver a ejecutarla.
* **Aviso `'withOpacity' is deprecated`:** si usas transparencias en un color, reemplaza `color.withOpacity(0.5)` por `color.withValues(alpha: 0.5)` (disponible desde Flutter 3.27). En esta guía se evita con `Colors.black87` y `Colors.transparent`.

### Errores frecuentes: Git

* **`build/` o `.dart_tool/` aparecen en `git status`:** el `.gitignore` fue borrado o modificado. Restáuralo y ejecuta `git rm -r --cached build .dart_tool`.
* **El repositorio pesa demasiado:** probablemente subiste imágenes sin reducir. Optimízalas antes de hacer commit.
* **`rejected ... fetch first` al hacer `git push`:** creaste el repositorio en GitHub con README o `.gitignore`. Crea uno nuevo completamente vacío.

## Recursos y documentación

- [Catálogo de widgets de Flutter](https://docs.flutter.dev/ui/widgets)
- [Flutter Inspector](https://docs.flutter.dev/tools/devtools/inspector)
- [Agregar recursos y fuentes a una app](https://docs.flutter.dev/ui/assets/assets-and-images)
- [Google Fonts](https://fonts.google.com/) para explorar familias tipográficas con soporte para español.
- Incluye en el README del proyecto las capturas, el árbol real de widgets, la justificación de las fuentes y la identidad del logo.

## Ejemplos en la industria

- **Netflix:** usa imágenes de contenido como foco visual; el contraste y la jerarquía ayudan a descubrir rápidamente qué ver.
- **Spotify:** combina carátulas, títulos y metadatos en patrones repetibles, de forma que el usuario puede recorrer catálogos extensos.
- **Google Play:** muestra íconos de app en tamaños pequeños, donde la silueta y la simplicidad son clave para reconocer una marca.

## Reflexión final

- ¿Qué widget o combinación de widgets hizo más clara la estructura de tu pantalla?
- ¿Tu logo y tus tipografías siguen siendo reconocibles en tamaños pequeños y en una pantalla con imágenes variadas?
- ¿Qué mejorarías para que una persona entienda en pocos segundos cuál es el contenido destacado?