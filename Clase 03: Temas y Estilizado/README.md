# Clase 03: Temas y Estilizado, Teoría del Color, Contraste y Modo Oscuro

En esta clase se centralizan colores, tipografías y estilos de componentes en un tema reutilizable de Flutter. Se aplican principios de teoría del color, contraste y accesibilidad para crear versiones claras y oscuras coherentes.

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

Aprender a **definir la apariencia de toda la app en un solo lugar** mediante `ThemeData`: paleta de colores (`ColorScheme`), tipografías y estilos de texto (`TextTheme`), estilos de componentes (barra superior, tarjetas, botones) y **modo claro y oscuro**. En lugar de dar estilo widget por widget, se crea un **tema propio** y se aplica de forma global.

La clase incorpora además la base de diseño que sostiene un buen tema: las **reglas del color en apps**, el **contraste** y su verificación, cómo **guiar la mirada del usuario con el color** y la **psicología del color** para elegir una paleta con intención.

### Cambio pedagógico

Construye el tema desde un pequeño Design System: tokens de color y espaciado, escala tipográfica, estados semánticos y variantes de componentes. Documenta el sistema en Figma y traduce esos contratos a `ThemeData`, `ColorScheme`, `TextTheme` y temas de componentes.

### Ejercicio asignado: Directorio de cafeterías locales

Esta clase empieza desde cero con `flutter create directorio_cafeterias`. Crea una paleta y tema propios para cafeterías o restaurantes locales, con modo claro y oscuro. No continúes la cartelera cultural.

### Design System y Design Tokens

Construye el resultado como un pequeño sistema visual, no como una colección de colores sueltos:

- **Primitivos:** paletas base, tamaños tipográficos y unidades de espaciado.
- **Semánticos:** `primary`, `onPrimary`, `surface`, `onSurface`, `success`, `warning`, `error` y sus variantes sobre claro y oscuro.
- **Componentes:** AppBar, tarjeta, botón principal, campo de entrada y estados deshabilitados.
- **Tipografía:** escala de display, título, cuerpo y etiqueta, con línea y peso definidos.
- **Espaciado:** tokens `space4`, `space8`, `space16`, `space24` y `space32`.

El sistema debe representarse en Figma y traducirse a `ThemeData`, `ColorScheme`, `TextTheme` y temas de componentes.

> **Requisito de versión:** esta clase usa las clases `AppBarThemeData`, `CardThemeData` y `FilledButtonThemeData`, que exige **Flutter 3.35 o superior**. Verifica con `flutter --version` y, si hace falta, actualiza con `flutter upgrade`.

---

## Tarea

### Tema propio para el directorio de cafeterías

Crea desde cero un proyecto nuevo llamado `directorio_cafeterias`. Diseña **toda su apariencia desde un tema propio**, con versión clara y oscura. La paleta no se elige por gusto: se **justifica con teoría del color, contraste verificado y psicología del color**.

### Requisitos obligatorios del entregable

1. **Sistema visual en Figma:** Crear una página con tokens de color, escalas tipográficas y espaciado, estados de componentes y una vista clara/oscura.
2. **Paleta semántica:** Definir roles visuales y utilizar `success`, `warning` y `error` para comunicar estados con texto e icono además del color.
3. **Tipografía y espaciado:** Documentar al menos cinco niveles tipográficos y una escala de espaciado coherente; aplicarlos mediante el tema.
4. **Accesibilidad WCAG:** Verificar contraste texto/fondo (4.5:1 para texto normal y 3:1 para texto grande) y áreas táctiles; documentar al menos 4 pares reales.
5. **Modo claro y oscuro:** Implementar `theme`, `darkTheme` y `ThemeMode.system`, sin valores manuales de color o fuente fuera de casos justificados sobre imágenes.
6. **Contraste en estados:** Comprobar botón, tarjeta, campo, seleccionados, deshabilitados y texto secundario en ambos modos.

7. **Tema propio en un archivo:** Crear `lib/theme/app_theme.dart` con `AppTheme.claro` y `AppTheme.oscuro`. Cada uno debe incluir un `ColorScheme` con la paleta propia, un `TextTheme` con las familias locales y mínimo 3 temas de componente.
8. **Aplicación global:** `MaterialApp` debe usar `theme`, `darkTheme` y `themeMode`. La pantalla no debe contener colores ni fuentes manuales salvo texto sobre una imagen.
9. **Modo claro y oscuro:** Ambos modos deben verse bien y cambiar según la configuración del dispositivo. Adjuntar `modo-claro.png` y `modo-oscuro.png`.
10. **Paleta documentada:** Incluir roles semánticos, contrastes verificados, tres adjetivos de marca y el foco visual de las acciones principales.
11. **Git y evidencias:** Repositorio público con mínimo 3 commits descriptivos, sin `build/` ni `.dart_tool/`.

> **Alcance:** el modo claro/oscuro sigue la configuración del sistema (`ThemeMode.system`). Un botón que cambie el tema dentro de la app requiere estado y se trabaja más adelante (Clases 08 y 09). El botón "Ver ahora" de la película destacada aún no hace nada: la navegación llega en la Clase 05.

**Entregable final:** un directorio de cafeterías desde cero con un pequeño sistema visual reproducido en Figma y Flutter, paleta semántica, tipografía, espaciado, contraste comprobado y modos claro/oscuro funcionando.

---

## Fundamentos UX/UI

- **Consistencia:** un sistema de diseño centralizado evita que componentes equivalentes se vean distintos en pantallas diferentes.
- **Accesibilidad:** verifica contraste en los dos modos y no uses el color como único indicador de estado o importancia.
- **Jerarquía:** reserva el acento para acciones prioritarias; las superficies y el texto secundario deben apoyar, no competir.
- **Preferencias del usuario:** el modo del sistema y la escala de texto deben respetarse para reducir fricción y mejorar legibilidad.
- **Contexto visual:** prueba el logo, los íconos y los textos sobre fondos claros y oscuros, no solo el `ColorScheme`.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Tema propio (`ThemeData`)** | `app_theme.dart` con `claro` y `oscuro`. `ColorScheme` con la paleta propia, `TextTheme` con las dos familias y mínimo 3 temas de componente. | Tema funcional, pero con menos de 3 temas de componente, o `TextTheme` parcial, o `ColorScheme.fromSeed` sin personalizar. | `ThemeData` con solo un color semilla, sin tipografías ni temas de componente. | No presenta tema. | **/ 1.0** |
| **2. Aplicación global** | `MaterialApp` con `theme`, `darkTheme` y `themeMode`. La pantalla lee todo con `Theme.of(context)`. Cambiar un color en `app_theme.dart` actualiza toda la app. | El tema se aplica, pero quedan entre 1 y 5 colores o estilos escritos a mano en los widgets. | El tema existe, pero la pantalla sigue estilizada widget por widget. | El tema no se aplica. | **/ 1.0** |
| **3. Modo claro y oscuro** | Ambos modos son legibles (texto, íconos, tarjetas y logo), cambian con el sistema y hay dos capturas. | Ambos modos existen, pero algún elemento queda ilegible en uno de ellos (logo, íconos o texto) o falta una captura. | Solo un modo funciona, o el oscuro es una simple inversión que rompe la legibilidad. | No hay modo oscuro ni claro definido. | **/ 1.0** |
| **4. Color: contraste, jerarquía y psicología** | README con paleta por roles, mínimo 4 pares con contraste verificado (texto 4,5:1 o más; íconos 3:1 o más), tres adjetivos de marca con justificación y un único botón de acción principal en el color de acento. | Paleta documentada, pero sin contrastes verificados o sin justificación psicológica. | Hay pares de texto con contraste inferior a 4,5:1 sin corregir, o los colores no tienen criterio. | No documenta la paleta. | **/ 1.0** |
| **5. Git y evidencias** | Repositorio público limpio, mínimo 3 commits semánticos y las capturas de ambos modos en `docs/`. | Funcional, pero con commits genéricos, menos de 3 commits o falta una captura. | Archivos subidos manualmente, el repositorio incluye `build/` o es privado. | No entrega enlace al repositorio. | **/ 1.0** |

---

## Dinámica de clase

### "Una Sola Fuente de Verdad para el Diseño"

* **Duración sugerida:** 120 minutos
* **Modalidad:** Demostración guiada + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento, el problema de estilizar widget por widget (20 min)**
   * Demostración sobre la pantalla de la Clase 02: cambiar el color de acento obliga a editar varios sitios.
   * Discusión: ¿qué emoción quiere transmitir tu app? Cada estudiante elige **tres adjetivos** para su marca.
2. **Bloque 2: Teoría del color aplicada (25 min)**
   * Regla 60-30-10, roles de color y cómo se guía la vista.
   * Contraste: verificación de pares de color con una herramienta (WebAIM o Material Theme Builder).
3. **Bloque 3: Laboratorio guiado, `ThemeData`, `ColorScheme` y `TextTheme` (25 min)**
   * Creación de `app_theme.dart` y temas de componente.
4. **Bloque 4: Reto práctico, aplicar el tema y limpiar la pantalla (30 min)**
   * Refactorizar `home_screen.dart` para leer todo desde `Theme.of(context)`.
   * *Checkpoint en aula:* búsqueda en el proyecto de `Color(0x` y `fontFamily` para confirmar que no quedan estilos a mano.
5. **Bloque 5: Modo oscuro y pruebas de legibilidad (10 min)**
   * Cambio de modo en el dispositivo y "prueba de escala de grises" para validar la jerarquía visual.
6. **Bloque 6: Documentación, Git y cierre (10 min)**
   * README con paleta, contrastes y justificación; commits y `git push`.

---

## Fundamentos teóricos

### ¿Qué es un tema y por qué usarlo?

Un **tema** es el conjunto de decisiones visuales de la app (colores, tipografías, formas, estilos de componentes) definido **una sola vez** y heredado por todos los widgets. Flutter lo representa con `ThemeData`, que se entrega a `MaterialApp`.

| Aspecto | Estilo widget por widget | Tema global (`ThemeData`) |
| :--- | :--- | :--- |
| **Cambiar el color de marca** | Buscar y editar cada widget | Cambiar un valor y toda la app se actualiza |
| **Coherencia** | Fácil que dos pantallas se vean distintas | Garantizada: todos leen la misma fuente |
| **Modo oscuro** | Hay que duplicar cada color en cada widget | Se define una paleta clara y una oscura |
| **Código** | Estilos repetidos en cada pantalla | Los widgets quedan limpios y solo describen estructura |
| **Trabajo en equipo** | Cada persona decide sus colores | El diseño vive en un archivo revisable |

> **Regla práctica:** si escribes `Color(0xFF...)` o `fontFamily:` dentro de un widget de pantalla, probablemente debería estar en el tema.

---

### Anatomía de un `ThemeData`

```text
ThemeData
├── colorScheme          → la paleta, organizada por roles (primary, surface, error...)
├── textTheme            → la escala tipográfica (títulos, cuerpo, etiquetas)
├── scaffoldBackgroundColor
└── temas de componente  → appBarTheme, cardTheme, filledButtonTheme, ...
```

* **Se hereda hacia abajo:** el tema que se entrega a `MaterialApp` llega a todos los widgets descendientes. Cualquier widget lo lee con `Theme.of(context)`.
* **Se puede cambiar en un tramo:** `Theme(data: Theme.of(context).copyWith(...), child: ...)` aplica un tema distinto solo a esa parte del árbol.
* **Orden de prioridad (de mayor a menor):** el valor escrito directamente en el widget, luego el tema de componente (por ejemplo `cardTheme`), luego el `ColorScheme` y los valores por defecto. Por eso un `color:` escrito a mano **anula** el tema.

```dart
final tema = Theme.of(context);
final colores = tema.colorScheme;     // paleta
final textos = tema.textTheme;        // estilos de texto

Text('Hola', style: textos.titleLarge);
Container(color: colores.surfaceContainer);
```

---

### `ColorScheme`: la paleta por roles

En Material 3 los colores no se piden por nombre ("azul") sino por **rol** ("color principal", "superficie"). Cada color de fondo tiene su pareja **"on"**, el color del contenido que va encima y que garantiza contraste.

| Rol | Pareja "on" | Para qué se usa |
| :--- | :--- | :--- |
| `primary` | `onPrimary` | Color de marca y de acción: botón principal, estados activos |
| `secondary` | `onSecondary` | Acciones y elementos de apoyo |
| `tertiary` | `onTertiary` | Acento que equilibra al principal (en la app: la calificación con estrellas) |
| `surface` | `onSurface` | Fondo de la pantalla y texto principal |
| `surfaceContainer` | `onSurface` | Fondo de tarjetas y contenedores |
| `onSurfaceVariant` | (sobre `surface`) | Texto secundario (metadatos, descripciones) |
| `outline` / `outlineVariant` | | Bordes y divisores |
| `error` | `onError` | Errores y acciones destructivas |

**`ColorScheme.fromSeed`** genera una paleta completa y armónica a partir de **un color semilla**, tanto para modo claro como oscuro:

```dart
ColorScheme.fromSeed(seedColor: const Color(0xFF38BDF8), brightness: Brightness.dark)
```

> **Importante:** el color semilla **no se convierte exactamente en `primary`**. Material genera tonos relacionados con él. Si necesitas que un color de marca sea exacto, se ajusta con `.copyWith(primary: ...)`, como se hace en la guía.

---

### `TextTheme`: la escala tipográfica

El `TextTheme` define estilos con **nombre de rol**, no con tamaños sueltos. Los widgets piden el rol (`textTheme.titleLarge`) y el tema decide cómo se ve.

| Rol | Tamaño por defecto | Uso típico | Estilo de esta clase |
| :--- | :---: | :--- | :--- |
| `headlineMedium` | 28 | Título principal de pantalla o tarjeta destacada | Poppins 26, Bold |
| `titleLarge` | 22 | Título de sección | Poppins 18, SemiBold |
| `titleMedium` | 16 | Título de tarjeta | Poppins 16, SemiBold |
| `bodyLarge` | 16 | Texto de lectura grande | Lato 16 |
| `bodyMedium` | 14 | Texto de lectura estándar | Lato 14 |
| `bodySmall` | 12 | Metadatos y notas | Lato 13, color secundario |
| `labelLarge` | 14 | Texto de botones | Lato 14, Bold |
| `labelMedium` | 12 | Etiquetas pequeñas | Lato 12, Bold |

Algunos estilos del `TextTheme` pueden ser `null` en el tipo, por lo que al modificar uno se usa `?.`: `textos.titleLarge?.copyWith(color: Colors.white)`.

---

### Temas de componente

Cada componente de Material tiene su propio tema, que define su aspecto por defecto en toda la app. Los de esta clase:

| Tema | Controla | Ejemplo |
| :--- | :--- | :--- |
| `AppBarThemeData` | Fondo, color, elevación y título de la barra superior | `appBarTheme: AppBarThemeData(...)` |
| `CardThemeData` | Color, forma, borde, margen y elevación de `Card` | `cardTheme: CardThemeData(...)` |
| `FilledButtonThemeData` | Forma y relleno de los botones `FilledButton` | `filledButtonTheme: FilledButtonThemeData(...)` |

> **Nombres según la versión:** hasta hace poco existían `AppBarTheme` y `CardTheme` para este uso. Las versiones recientes de Flutter exigen las clases terminadas en `ThemeData` (`AppBarThemeData`, `CardThemeData`, `InputDecorationThemeData`). Si ves el error de tipo en un tutorial antiguo, es por este cambio.

---

### Modo claro y oscuro

`MaterialApp` recibe tres parámetros:

```dart
MaterialApp(
  theme: AppTheme.claro,        // tema para modo claro
  darkTheme: AppTheme.oscuro,   // tema para modo oscuro
  themeMode: ThemeMode.system,  // sigue la configuración del dispositivo
)
```

* `ThemeMode.system` (valor por defecto): usa el modo que el usuario eligió en su teléfono.
* `ThemeMode.light` o `ThemeMode.dark`: fuerza un modo.
* Para saber en qué modo se está: `Theme.of(context).brightness`.

**Buenas prácticas para el modo oscuro**

* **No es invertir los colores.** Se diseñan dos paletas con la misma identidad.
* **Evita el negro puro y el blanco puro.** Un fondo muy oscuro pero no negro (azul noche, gris carbón) y un texto casi blanco cansan menos la vista.
* **Los colores de acento cambian de tono.** En modo oscuro se usan versiones más claras y menos intensas del color de marca; en modo claro, versiones más oscuras. Por eso la app usa un azul oscuro (`#0369A1`) en claro y un celeste (`#38BDF8`) en oscuro.
* **Revisa lo que no depende del tema:** el logo, las imágenes y los íconos propios deben verse bien sobre ambos fondos.
* **Texto sobre imágenes:** no depende del modo; se garantiza con el degradado oscuro que se puso en la Clase 02.

---

### Reglas del color en las apps

**1. Parte del propósito, no del gusto.** Antes de elegir colores define qué debe sentir y entender el usuario (los tres adjetivos de marca) y para quién es la app.

**2. Estructura de la paleta:** un **color de marca** + un **acento** + **neutros** + **colores semánticos** (error, éxito, advertencia). Más colores que eso suelen generar ruido.

**3. Armonías de color** (relaciones en la rueda cromática):

| Armonía | Descripción | Efecto |
| :--- | :--- | :--- |
| **Monocromática** | Un solo color con distintas luminosidades | Sobria y coherente, pero con poco énfasis |
| **Análoga** | Colores vecinos en la rueda | Suave y armónica |
| **Complementaria** | Colores opuestos (por ejemplo azul y naranja) | Máximo contraste y energía; buena para un acento |
| **Triádica** | Tres colores equidistantes | Vibrante; requiere dominar uno y usar los otros como apoyo |

La app de ejemplo usa una base azul con un acento ámbar: una relación casi complementaria.

**4. Regla 60-30-10.** Reparte el color por proporción visual:

| Proporción | Rol | En CineMóvil |
| :---: | :--- | :--- |
| **60 %** | Color dominante, neutro (fondos y superficies) | Azul noche (oscuro) o blanco azulado (claro) |
| **30 %** | Color secundario (tarjetas, barras, texto de apoyo) | Azul pizarra y grises |
| **10 %** | Acento (acciones y elementos clave) | Celeste del botón principal y ámbar de las estrellas |

**5. Cada color tiene un significado y no cambia.** Si el celeste indica "acción", no se usa también para decorar. Si el rojo es "error", no se usa como color de marca decorativo en la misma pantalla.

**6. Los colores semánticos son convención universal.** Rojo para errores, verde para éxito, ámbar para advertencias y azul para información. No los reemplaces por el color de marca.

**7. No dependas solo del color.** Según las cifras habituales, cerca de 1 de cada 12 hombres tiene algún tipo de daltonismo. Acompaña el color con un ícono, un texto o una forma (un error lleva ícono y mensaje, no solo texto rojo).

**8. Define la paleta una sola vez:** en el tema, nunca repartida por las pantallas.

**9. Usa escalas tonales.** Cada color existe en varias luminosidades (de muy claro a muy oscuro). Material 3 las genera automáticamente y usa los tonos claros en modo oscuro y los oscuros en modo claro.

---

### Contraste: que el texto se pueda leer

El **contraste** es la diferencia de luminosidad entre dos colores. Se mide con una relación que va de **1:1** (idénticos) a **21:1** (negro sobre blanco). Las pautas de accesibilidad **WCAG** definen mínimos:

| Elemento | Mínimo recomendado (AA) | Ideal (AAA) |
| :--- | :---: | :---: |
| Texto normal | **4,5 : 1** | 7 : 1 |
| Texto grande (aprox. 24 px, o 19 px en negrita, o más) | **3 : 1** | 4,5 : 1 |
| Íconos y componentes de interfaz (bordes de campos, íconos informativos) | **3 : 1** | |
| Elementos decorativos o deshabilitados | Sin requisito | |

**Pares de la paleta de CineMóvil** (valores aproximados; verifícalos siempre con una herramienta):

| Texto o ícono | Fondo | Contraste aprox. | Resultado |
| :--- | :--- | :---: | :--- |
| `#F8FAFC` (texto principal, oscuro) | `#0F172A` | 17 : 1 | Cumple |
| `#94A3B8` (texto secundario, oscuro) | `#1E293B` | 5,7 : 1 | Cumple |
| `#0F172A` (sobre botón, oscuro) | `#38BDF8` | 8,3 : 1 | Cumple |
| `#0F172A` (texto principal, claro) | `#F8FAFC` | 17 : 1 | Cumple |
| `#475569` (texto secundario, claro) | `#FFFFFF` | 7,6 : 1 | Cumple |
| Blanco (sobre botón, claro) | `#0369A1` | 5,9 : 1 | Cumple |
| `#D97706` (estrellas, claro) | `#FFFFFF` | 3,2 : 1 | Cumple para íconos, **no** para texto |
| `#CBD5E1` (gris claro) | `#FFFFFF` | 1,5 : 1 | **No cumple** |

**Cómo verificar:**

* [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/): escribes los dos colores en hexadecimal y devuelve la relación y el resultado AA/AAA.
* [Material Theme Builder](https://m3.material.io/theme-builder): genera paletas claras y oscuras que ya cumplen contraste entre cada rol y su pareja "on".
* En Android, la aplicación **Accessibility Scanner** revisa pantallas reales en busca de contrastes bajos.

> **Texto sobre imágenes:** el contraste depende de lo que haya detrás. Se garantiza con un degradado oscuro (*scrim*) debajo del texto, como en la película destacada.

---

### Guiar la vista con el color

El ojo no lee una pantalla de forma pareja: se dirige primero a lo que **más contrasta, más satura, más grande es y está mejor ubicado**. El color es la herramienta más rápida para decidir qué se mira primero.

* **Si todo destaca, nada destaca.** El color de acento debe usarse poco (el 10 % de la regla 60-30-10) y siempre para lo importante.
* **Un solo botón de acción principal por pantalla.** El `FilledButton` lleva el color de acento; las acciones secundarias van en estilos más discretos (`OutlinedButton`, `TextButton`). Así el usuario sabe qué hacer sin leer.
* **Jerarquía tonal del texto:** tres niveles bastan: principal (`onSurface`), secundario (`onSurfaceVariant`) y deshabilitado. Un texto gris más tenue se percibe como menos importante.
* **Agrupar con superficies:** una tarjeta con fondo ligeramente distinto al de la pantalla indica "estos elementos van juntos".
* **Señalar estados:** el acento marca lo activo o seleccionado (un favorito, una pestaña, un filtro). Lo inactivo queda neutro.
* **Resaltar el dato clave:** en el catálogo, la calificación lleva un ámbar propio, distinto del azul de las acciones: el color distingue "información" de "acción".
* **Interfaz neutra, contenido protagonista:** en un catálogo de películas, los pósters ya aportan mucho color. Una interfaz de colores calmados (azul noche, grises) deja que las imágenes sean las protagonistas.
* **Colores saturados "avanzan" y los neutros "retroceden":** usa esa propiedad para llevar la mirada hacia adelante.

**Prueba de escala de grises:** si al convertir la pantalla a grises sigues entendiendo qué es lo principal y todo se lee, la jerarquía es sólida y no depende solo del tono. En Android: **Opciones de desarrollador > Simular espacio de color > Monocromacia** (también sirve para simular tipos de daltonismo).

---

### Psicología del color en las apps

Los colores generan **asociaciones emocionales** que influyen en cómo se percibe una app. Dos advertencias importantes: las asociaciones **varían entre culturas y contextos**, y el efecto depende mucho de la **saturación y luminosidad** (un rojo vivo no transmite lo mismo que un rojo vino). La psicología del color orienta, no determina: lo decisivo es que el color encaje con el propósito de la app y con su público.

| Color | Asociaciones habituales | Uso frecuente en apps | Precaución |
| :--- | :--- | :--- | :--- |
| **Rojo** | Energía, pasión, urgencia, peligro | Entretenimiento, comida a domicilio, ofertas, alertas | Cansa si abunda; compite con el rojo de error |
| **Naranja** | Calidez, entusiasmo, cercanía | Botones de acción, comida, juegos, apps sociales | Muy llamativo; úsalo en pocos elementos |
| **Amarillo / ámbar** | Optimismo, atención, advertencia | Destacados, calificaciones, avisos | Bajo contraste sobre blanco; no sirve para texto en fondos claros |
| **Verde** | Crecimiento, salud, éxito, naturaleza, dinero | Finanzas, bienestar, confirmaciones | Es también el color de "éxito": no lo uses para decorar sin sentido |
| **Azul** | Confianza, calma, seguridad, profesionalismo | Banca, productividad, redes sociales, salud | Es tan común que cuesta diferenciarse; es frío |
| **Morado** | Creatividad, imaginación, lujo | Apps creativas, meditación, servicios *premium* | Requiere cuidado de contraste en tonos medios |
| **Rosa** | Ternura, juventud, diversión | Moda, belleza, apps para público joven | Depende mucho del tono y del público |
| **Negro / oscuros** | Elegancia, sofisticación, inmersión | Cine, música, fotografía, apps *premium* | El negro puro cansa; mejor un oscuro con matiz |
| **Blanco / claros** | Limpieza, simplicidad, espacio | Apps funcionales, lectura, salud | Puede sentirse frío o impersonal sin acentos |
| **Gris** | Neutralidad, sobriedad | Apoyo, texto secundario, bordes | Demasiado gris se siente apagado |

**Cómo elegir una paleta con intención:**

1. **Define tres adjetivos** de la marca (por ejemplo: *inmersiva, confiable, cálida*).
2. **Relaciona cada adjetivo con un color** o una familia de colores (oscuros para inmersión, azul para confianza, ámbar para calidez).
3. **Mira a la competencia:** las apps de una misma categoría comparten convenciones que el usuario espera (los bancos tienden a azules y verdes; las apps de comida, a rojos y naranjas; el *streaming*, a fondos oscuros). Sigue lo que el usuario necesita reconocer y diferénciate en un detalle (el acento o el logo).
4. **Verifica contraste y modo oscuro** antes de enamorarte de una combinación.
5. **Justifica por escrito** cada decisión: es lo que se pide en el README del proyecto.

**Ejemplo de justificación (CineMóvil):** *inmersiva, confiable, cálida.* El **azul noche** evoca la sala de cine oscura (inmersión) y la **calma** del azul transmite confianza; el **celeste** funciona como luz de proyector sobre ese fondo y se reserva para la acción principal; el **ámbar** recuerda las estrellas doradas y aporta calidez al dato más importante, la calificación.

---

## Guía paso a paso

### Paso 1: Preparar el proyecto a partir de la Clase 02

Crea desde cero el proyecto asignado. No copies ni continúes el proyecto de la Clase 02.

```bash
cd clase03_flutter
```

Abre `pubspec.yaml` y cambia la línea `name: clase02_flutter` por `name: clase03_flutter`. Luego:

```bash
flutter --version     # Debe ser 3.35 o superior; si no, flutter upgrade
flutter pub get
flutter run
git init
git add .
git commit -m "chore: copiar base de la clase 02"
```

Así la entrega de la Clase 02 queda intacta en su propio repositorio.

> **En el dispositivo:** el identificador de Android del proyecto copiado sigue siendo el de la Clase 02, por lo que al ejecutarlo **reemplaza** la app instalada de esa clase. El código de la entrega anterior no se modifica.

---

### Paso 2: Diagnóstico, ¿cuántos estilos están escritos a mano?

Abre `lib/screens/home_screen.dart` y, con la búsqueda global del IDE (`Ctrl + Shift + F`), busca `Color(0x` y `fontFamily`. Cuenta las coincidencias: ese es el trabajo que habría que repetir cada vez que cambie la identidad de la app, y el que haría falta duplicar para un modo oscuro. En los siguientes pasos pasarán todas al tema.

---

### Paso 3: Definir la paleta por roles (antes de programar)

Completa esta tabla con **tus** colores. Verifica cada par de texto con una herramienta de contraste (WebAIM o Material Theme Builder) y ajusta hasta cumplir. La tabla se copia después a tu README.

| Rol | Modo claro | Modo oscuro | Uso |
| :--- | :---: | :---: | :--- |
| `primary` | `#0369A1` | `#38BDF8` | Botón principal, estados activos |
| `onPrimary` | `#FFFFFF` | `#0F172A` | Texto sobre el color principal |
| `tertiary` | `#D97706` | `#FBBF24` | Acento: calificación |
| `surface` | `#F8FAFC` | `#0F172A` | Fondo de pantalla |
| `onSurface` | `#0F172A` | `#F8FAFC` | Texto principal |
| `onSurfaceVariant` | `#475569` | `#94A3B8` | Texto secundario |
| `surfaceContainer` | `#FFFFFF` | `#1E293B` | Fondo de tarjetas |
| `outlineVariant` | `#CBD5E1` | `#334155` | Bordes (decorativo) |

> Estos valores son los de la app de ejemplo. Reemplázalos por tu paleta, partiendo de tus tres adjetivos de marca y de la psicología del color.

---

### Paso 4: Crear el tema (`lib/theme/app_theme.dart`)

```dart
import 'package:flutter/material.dart';

/// Tema de la app: única fuente de verdad para colores,
/// tipografías y estilos de componentes.
class AppTheme {
  AppTheme._(); // evita crear instancias: solo se usa de forma estática

  // Color semilla: Material 3 genera el resto de la paleta a partir de él
  static const Color _semilla = Color(0xFF38BDF8);

  // Se usan getters (no variables) para que el hot reload los refresque.
  static ColorScheme get _esquemaClaro => ColorScheme.fromSeed(
        seedColor: _semilla,
        brightness: Brightness.light,
      ).copyWith(
        primary: const Color(0xFF0369A1),
        onPrimary: Colors.white,
        tertiary: const Color(0xFFD97706),
        onTertiary: Colors.white,
        surface: const Color(0xFFF8FAFC),
        onSurface: const Color(0xFF0F172A),
        onSurfaceVariant: const Color(0xFF475569),
        surfaceContainer: Colors.white,
        outlineVariant: const Color(0xFFCBD5E1),
      );

  static ColorScheme get _esquemaOscuro => ColorScheme.fromSeed(
        seedColor: _semilla,
        brightness: Brightness.dark,
      ).copyWith(
        primary: const Color(0xFF38BDF8),
        onPrimary: const Color(0xFF0F172A),
        tertiary: const Color(0xFFFBBF24),
        onTertiary: const Color(0xFF0F172A),
        surface: const Color(0xFF0F172A),
        onSurface: const Color(0xFFF8FAFC),
        onSurfaceVariant: const Color(0xFF94A3B8),
        surfaceContainer: const Color(0xFF1E293B),
        outlineVariant: const Color(0xFF334155),
      );

  // Escala tipográfica: títulos en Poppins, lectura en Lato
  static TextTheme _textTheme(ColorScheme e) {
    return TextTheme(
      headlineMedium: const TextStyle(
        fontFamily: 'Poppins',
        fontWeight: FontWeight.w700,
        fontSize: 26,
      ),
      titleLarge: const TextStyle(
        fontFamily: 'Poppins',
        fontWeight: FontWeight.w600,
        fontSize: 18,
      ),
      titleMedium: const TextStyle(
        fontFamily: 'Poppins',
        fontWeight: FontWeight.w600,
        fontSize: 16,
      ),
      bodyLarge: const TextStyle(
        fontFamily: 'Lato',
        fontSize: 16,
        height: 1.5,
      ),
      bodyMedium: const TextStyle(
        fontFamily: 'Lato',
        fontSize: 14,
        height: 1.4,
      ),
      bodySmall: TextStyle(
        fontFamily: 'Lato',
        fontSize: 13,
        color: e.onSurfaceVariant, // texto secundario
      ),
      labelLarge: const TextStyle(
        fontFamily: 'Lato',
        fontWeight: FontWeight.w700,
        fontSize: 14,
      ),
      labelMedium: const TextStyle(
        fontFamily: 'Lato',
        fontWeight: FontWeight.w700,
        fontSize: 12,
      ),
    );
  }

  // Construye un ThemeData completo a partir de un esquema de color
  static ThemeData _construir(ColorScheme e) {
    return ThemeData(
      colorScheme: e,
      fontFamily: 'Lato', // fuente por defecto para todo lo no definido arriba
      textTheme: _textTheme(e),
      scaffoldBackgroundColor: e.surface,
      appBarTheme: AppBarThemeData(
        backgroundColor: e.surface,
        foregroundColor: e.onSurface,
        elevation: 0,
        scrolledUnderElevation: 0,
        titleTextStyle: TextStyle(
          fontFamily: 'Poppins',
          fontWeight: FontWeight.w700,
          fontSize: 20,
          color: e.onSurface,
        ),
      ),
      cardTheme: CardThemeData(
        color: e.surfaceContainer,
        elevation: 0,
        margin: const EdgeInsets.only(bottom: 14),
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(14),
          side: BorderSide(color: e.outlineVariant),
        ),
      ),
      filledButtonTheme: FilledButtonThemeData(
        style: FilledButton.styleFrom(
          padding: const EdgeInsets.symmetric(horizontal: 20, vertical: 12),
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(999),
          ),
        ),
      ),
    );
  }

  static ThemeData get claro => _construir(_esquemaClaro);
  static ThemeData get oscuro => _construir(_esquemaOscuro);
}
```

**Puntos para observar:**

* `ColorScheme.fromSeed(...).copyWith(...)`: se genera una paleta completa y se **fijan** los colores de marca exactos. Lo que no se sobrescribe (por ejemplo `error`) lo completa Material.
* `_textTheme` recibe el esquema para poder usar `e.onSurfaceVariant` en `bodySmall`: el texto secundario ya nace con su color, y los widgets no tienen que repetirlo.
* Los **temas de componente** (`AppBarThemeData`, `CardThemeData`, `FilledButtonThemeData`) leen sus colores del mismo esquema, de modo que cambian solos entre claro y oscuro.
* `AppTheme._()` es un constructor privado: la clase solo agrupa miembros `static`.

Registra el commit:

```bash
git add .
git commit -m "feat: crear tema claro y oscuro con ColorScheme, TextTheme y componentes"
```

---

### Paso 5: Aplicar el tema en `main.dart`

```dart
import 'package:flutter/material.dart';
import 'screens/home_screen.dart';
import 'theme/app_theme.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'CineMóvil',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.claro,
      darkTheme: AppTheme.oscuro,
      themeMode: ThemeMode.system,
      home: const HomeScreen(),
    );
  }
}
```

---

### Paso 6: Limpiar la pantalla para que lea el tema

Reemplaza `lib/screens/home_screen.dart`. Compara con la versión de la Clase 02: **desaparecen** todas las constantes de color y de estilo, y se agrega el botón de acción principal en la película destacada.

```dart
import 'package:flutter/material.dart';
import '../data/peliculas.dart';
import '../models/pelicula.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final textos = Theme.of(context).textTheme;

    return Scaffold(
      appBar: AppBar(
        title: Row(
          children: [
            Image.asset('assets/img/logo.png', height: 32),
            const SizedBox(width: 10),
            const Text('CineMóvil'), // su estilo viene de appBarTheme
          ],
        ),
      ),
      body: SafeArea(
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text('Destacada', style: textos.titleLarge),
              const SizedBox(height: 12),
              _construirDestacada(context, peliculas.first),
              const SizedBox(height: 24),
              Text('Populares', style: textos.titleLarge),
              const SizedBox(height: 12),
              for (final pelicula in peliculas)
                _construirTarjeta(context, pelicula),
            ],
          ),
        ),
      ),
    );
  }

  // Película destacada: imagen + degradado + texto, superpuestos con Stack
  Widget _construirDestacada(BuildContext context, Pelicula pelicula) {
    final tema = Theme.of(context);
    final textos = tema.textTheme;
    final colores = tema.colorScheme;

    return ClipRRect(
      borderRadius: BorderRadius.circular(16),
      child: Stack(
        children: [
          Image.asset(
            pelicula.imagen,
            width: double.infinity,
            height: 280,
            fit: BoxFit.cover,
          ),
          // Degradado oscuro: garantiza el contraste del texto sobre la imagen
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
                    color: colores.primary,
                    borderRadius: BorderRadius.circular(999),
                  ),
                  child: Text(
                    pelicula.genero,
                    style: textos.labelMedium?.copyWith(
                      color: colores.onPrimary,
                    ),
                  ),
                ),
                const SizedBox(height: 8),
                // Texto sobre imagen: siempre blanco, no depende del modo
                Text(
                  pelicula.titulo,
                  style: textos.headlineMedium?.copyWith(color: Colors.white),
                ),
                const SizedBox(height: 4),
                Row(
                  children: [
                    Icon(Icons.star, color: colores.tertiary, size: 18),
                    const SizedBox(width: 4),
                    Text(
                      '${pelicula.calificacion} · ${pelicula.anio}',
                      style: textos.bodyMedium?.copyWith(
                        color: Colors.white70,
                      ),
                    ),
                  ],
                ),
                const SizedBox(height: 14),
                // Única acción principal de la pantalla: color de acento
                FilledButton.icon(
                  onPressed: () {}, // sin lógica por ahora (Clase 05)
                  icon: const Icon(Icons.play_arrow),
                  label: const Text('Ver ahora'),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  // Tarjeta de película: el estilo viene de cardTheme y textTheme
  Widget _construirTarjeta(BuildContext context, Pelicula pelicula) {
    final tema = Theme.of(context);
    final textos = tema.textTheme;
    final colores = tema.colorScheme;

    return Card(
      child: Padding(
        padding: const EdgeInsets.all(12),
        child: Row(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            ClipRRect(
              borderRadius: BorderRadius.circular(10),
              child: Image.asset(
                pelicula.imagen,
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
                  Text(pelicula.titulo, style: textos.titleMedium),
                  const SizedBox(height: 2),
                  Text(
                    '${pelicula.genero} · ${pelicula.anio}',
                    style: textos.bodySmall,
                  ),
                  const SizedBox(height: 6),
                  Row(
                    children: [
                      Icon(Icons.star, color: colores.tertiary, size: 16),
                      const SizedBox(width: 4),
                      Text('${pelicula.calificacion}', style: textos.bodySmall),
                    ],
                  ),
                  const SizedBox(height: 6),
                  Text(
                    pelicula.sinopsis,
                    maxLines: 2,
                    overflow: TextOverflow.ellipsis,
                    style: textos.bodyMedium,
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

**Puntos para observar:**

* `Theme.of(context)` se llama **dentro de `build`** (o de métodos que reciben `context`). Por eso los métodos auxiliares ahora reciben `BuildContext`.
* Ya no hay `const` en los `Text` que usan el tema: su estilo se conoce solo al ejecutar.
* La `Card` no recibe color, forma ni margen: los toma de `cardTheme`.
* El `Text('CineMóvil')` del `AppBar` no tiene estilo: lo hereda de `titleTextStyle`.
* El texto sobre la imagen sigue siendo blanco **a propósito**: se apoya en el degradado oscuro, no en el tema.
* **Un solo `FilledButton`** con el color de acento: la acción principal de la pantalla.

Repite la búsqueda del Paso 2: en `home_screen.dart` no debe quedar `Color(0x` ni `fontFamily`.

```bash
git add .
git commit -m "refactor: aplicar tema global y quitar estilos escritos a mano"
```

---

### Paso 7: Probar el modo claro y el modo oscuro

La app sigue el modo del dispositivo. Cámbialo y observa cómo se actualiza al instante:

* **Emulador de Android:** barra de ajustes rápidos > **Dark theme**, o en **Ajustes > Pantalla > Tema oscuro**.
* **Desde la terminal (Android 10 o superior):**

```bash
adb shell "cmd uimode night yes"    # modo oscuro
adb shell "cmd uimode night no"     # modo claro
```

**Revisa en ambos modos:**

* [ ] El texto principal y el secundario se leen sin esfuerzo.
* [ ] Las tarjetas se distinguen del fondo.
* [ ] **El logo se ve** sobre el fondo claro y sobre el oscuro. Si es de un solo color y desaparece en uno de los modos, prepara una segunda versión o ajusta el logo para que funcione en ambos fondos.
* [ ] El botón "Ver ahora" es lo primero que atrae la mirada.
* [ ] Las estrellas se ven en ambos modos.

**Prueba de escala de grises:** activa **Opciones de desarrollador > Simular espacio de color > Monocromacia** y mira la pantalla. ¿Se sigue entendiendo qué es lo principal? ¿Se lee todo? Desactívala al terminar.

Toma las capturas `docs/modo-claro.png` y `docs/modo-oscuro.png`.

> **Tip de *hot reload*:** si cambias un color del tema y no lo ves reflejado, haz *hot restart* (`R`). Los valores de tema son los más propensos a necesitarlo.

---

### Paso 8: Documentar y subir a GitHub

Reemplaza el `README.md` del proyecto con esta plantilla y complétala con tus datos:

```markdown
# CineMóvil - Tema propio (Clase 03)

Catálogo de películas con tema claro y oscuro, hecho con Flutter.

### Capturas
| Modo claro | Modo oscuro |
| :---: | :---: |
| ![Modo claro](docs/modo-claro.png) | ![Modo oscuro](docs/modo-oscuro.png) |

### Identidad y psicología del color
- **Tres adjetivos de la marca:** inmersiva, confiable, cálida.
- **Justificación:** (explica qué color representa cada adjetivo y por qué)

### Paleta por roles
| Rol | Modo claro | Modo oscuro | Uso |
| :--- | :---: | :---: | :--- |
| primary | #0369A1 | #38BDF8 | Botón principal |
| ... | ... | ... | ... |

### Verificación de contraste
| Texto / ícono | Fondo | Contraste | Mínimo | Cumple |
| :--- | :--- | :---: | :---: | :---: |
| #F8FAFC | #0F172A | 17 : 1 | 4,5 : 1 | Sí |
| (agrega al menos 4 pares, incluyendo modo claro y oscuro) | | | | |

Herramienta usada: (WebAIM, Material Theme Builder, etc.)

### Cómo guía la vista el color
(Explica cuál es la acción principal de la pantalla, qué color usa y qué elementos
quedaron intencionalmente neutros.)
```

Haz el commit de documentación y sube el proyecto:

```bash
git add .
git commit -m "docs: agregar paleta, contrastes y justificacion psicologica del color"

git status    # build/ y .dart_tool/ NO deben aparecer
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

Estructura final esperada (lo nuevo respecto a la Clase 02 está marcado):

```text
clase03_flutter/
├── assets/ ...
├── docs/
│   ├── modo-claro.png          # nuevo
│   └── modo-oscuro.png         # nuevo
├── lib/
│   ├── data/peliculas.dart
│   ├── models/pelicula.dart
│   ├── screens/home_screen.dart    # ahora lee todo desde el tema
│   ├── theme/app_theme.dart        # nuevo: tema claro y oscuro
│   └── main.dart                   # theme, darkTheme y themeMode
├── pubspec.yaml
└── README.md
```

---

## Alternativas y retos opcionales

### Ejemplo de referencia (identidad de CineMóvil)

* **Adjetivos de marca:** inmersiva, confiable, cálida.
* **Paleta oscura:** fondo azul noche `#0F172A`, tarjetas `#1E293B`, acción en celeste `#38BDF8`, acento ámbar `#FBBF24`.
* **Paleta clara:** fondo `#F8FAFC`, tarjetas blancas, acción en azul `#0369A1`, acento `#D97706`.
* **Tipografía:** Poppins para títulos, Lato para lectura (definidas una vez en `TextTheme`).
* **Jerarquía visual:** un único botón con color de acento por pantalla, calificación en ámbar y todo lo demás en neutros para que los pósters protagonicen.

### Otras alternativas técnicas

1. **Material Theme Builder:** la herramienta de [m3.material.io/theme-builder](https://m3.material.io/theme-builder) genera paletas claras y oscuras a partir de un color y permite exportarlas como código de Flutter. Útil para explorar paletas; comprende primero la versión manual de esta guía.
2. **Variantes del color semilla:** `ColorScheme.fromSeed` acepta `dynamicSchemeVariant` (por ejemplo `DynamicSchemeVariant.vibrant` o `fidelity`) para cambiar el carácter de la paleta generada.
3. **Tipografía con `google_fonts`:** `GoogleFonts.poppinsTextTheme()` construye un `TextTheme` completo. En esta guía se mantienen fuentes locales para que la app funcione sin conexión.
4. **`ThemeExtension`:** permite agregar colores o valores propios al tema (por ejemplo, un `colorFavorito`) que no existen en `ColorScheme`.
5. **Color dinámico en Android 12 o superior:** el paquete `dynamic_color` toma la paleta del fondo de pantalla del usuario. Es una opción interesante, pero **sacrifica el control de la identidad de marca**.
6. **Constantes de diseño:** además de color y texto, muchos equipos centralizan espaciados y radios en una clase (`AppSpacing`, `AppRadius`) para no repetir números como `16` o `14`.
7. **Cambiar el tema desde la app:** un botón que alterne claro/oscuro necesita estado (`StatefulWidget` o `Provider`). Se resolverá en las Clases 08 y 09.

### Retos opcionales

1. **Jerarquía de botones:** agrega un `OutlinedButton` secundario ("Más información") junto al botón principal y comprueba que el principal sigue dominando la mirada.
2. **Tema local:** envuelve una sección en `Theme(data: Theme.of(context).copyWith(...), child: ...)` para darle una apariencia distinta solo a ese tramo.
3. **Variantes de paleta:** prueba tres valores de `dynamicSchemeVariant` y elige el que mejor represente tus adjetivos de marca.
4. **Prueba de daltonismo:** con **Simular espacio de color** prueba protanopía o deuteranopía y verifica que nada dependa solo del color.
5. **Segundo acento semántico:** define un color de éxito y otro de advertencia con `ThemeExtension` y úsalos en un mensaje de confirmación.

---

## Checklist y solución de errores

### Checklist antes de entregar

- [ ] `lib/theme/app_theme.dart` con `claro` y `oscuro`, `ColorScheme` propio, `TextTheme` con dos familias y mínimo 3 temas de componente.
- [ ] `MaterialApp` con `theme`, `darkTheme` y `themeMode`.
- [ ] En `home_screen.dart` no hay `Color(0x` ni `fontFamily` (salvo texto sobre imagen).
- [ ] Ambos modos se ven bien, incluido el logo, y hay dos capturas en `docs/`.
- [ ] README con paleta por roles, 4 pares de contraste verificados, tres adjetivos de marca con justificación y explicación de cómo se guía la vista.
- [ ] Hay un solo botón de acción principal en el color de acento.
- [ ] Repositorio público con mínimo 3 commits desde terminal y sin `build/` ni `.dart_tool/`.

### Errores frecuentes: temas y colores

* **`The argument type 'AppBarTheme' can't be assigned to the parameter type 'AppBarThemeData?'`** (o lo mismo con `CardTheme` y `CardThemeData`): estás usando una guía antigua. En las versiones recientes de Flutter se usan las clases terminadas en `ThemeData`.
* **`'AppBarThemeData' isn't a class` o `Undefined class 'CardThemeData'`:** tu versión de Flutter es anterior a la requerida. Ejecuta `flutter upgrade` y verifica con `flutter --version`.
* **`'color' is deprecated ... Use backgroundColor instead` en la barra superior:** en `AppBarThemeData` el fondo se define con `backgroundColor`.
* **`'background' is deprecated` o `'surfaceVariant' is deprecated`:** son nombres antiguos de `ColorScheme`. Usa `surface` en lugar de `background`, y `surfaceContainerHighest` o `surfaceContainer` en lugar de `surfaceVariant`.
* **`The method 'copyWith' can't be unconditionally invoked because the receiver can be 'null'`:** los estilos del `TextTheme` pueden ser nulos. Usa `textos.titleLarge?.copyWith(...)`.
* **`Invalid constant value` o `Not a constant expression`:** pusiste `const` en un widget que usa `Theme.of(context)` o un color del esquema. Quita el `const` de ese widget.
* **`Theme.of(context)` no devuelve mi tema:** estás usando un `context` que está **por encima** de `MaterialApp` (por ejemplo, dentro de `MyApp.build`). Léelo en un widget que sea descendiente de `MaterialApp`, como `HomeScreen`.
* **Un widget no cambia de color aunque modifiqué el tema:** probablemente tiene un `color:` escrito directamente, que **anula** el tema. Quítalo para que herede.
* **Cambié un color del tema y no se ve:** haz *hot restart* (`R`) en lugar de *hot reload*.
* **El texto se ve en una fuente distinta a la esperada:** el nombre de `fontFamily` no coincide con el declarado en `pubspec.yaml`, o falta el peso (`weight`) usado. Flutter cae en la fuente por defecto sin avisar.
* **La paleta no es exactamente la que elegí:** `fromSeed` genera tonos a partir de la semilla. Fija los colores de marca con `.copyWith(primary: ...)`.

### Errores frecuentes: modo claro y oscuro

* **El modo oscuro no cambia nada:** el dispositivo está en modo claro, o falta `darkTheme` en `MaterialApp` (sin él se usa siempre `theme`), o `themeMode` quedó fijo en `ThemeMode.light`.
* **Texto negro sobre fondo oscuro (o blanco sobre claro):** hay un `Colors.black` o `Colors.white` escrito en el widget. Usa `colorScheme.onSurface` o el estilo del `TextTheme`.
* **El logo desaparece en uno de los modos:** un logo de un solo color necesita una versión alternativa, o un diseño que funcione sobre fondos claros y oscuros.
* **El fondo oscuro se ve "negro puro" y cansa:** usa un oscuro con matiz (azul noche o gris carbón) para `surface`.
* **Los colores de acento del modo oscuro se ven "chillones":** usa un tono más claro y menos saturado del color de marca para ese modo.

### Errores frecuentes: contraste y diseño

* **Texto secundario difícil de leer:** el gris es demasiado claro o está sobre un fondo parecido. Verifícalo con la herramienta y oscurece (modo claro) o aclara (modo oscuro) hasta llegar a 4,5 : 1.
* **El ámbar (o amarillo) casi no se ve en modo claro:** ese color tiene muy poco contraste con blanco. Usa un tono más oscuro (como `#D97706`) para íconos y nunca para texto.
* **Todo en la pantalla "grita":** hay demasiados elementos con color de acento. Deja el acento para una sola acción principal y pasa lo demás a neutros.
* **El botón principal no destaca:** su color es muy parecido al del fondo o al de otros elementos. Revisa el contraste y quita el acento de elementos decorativos.
* **El texto sobre la imagen no se lee en algunos pósters:** aumenta la opacidad del degradado o amplía la zona oscura bajo el texto.

### Errores frecuentes: Git

* **`build/` o `.dart_tool/` aparecen en `git status`:** el `.gitignore` se perdió al copiar el proyecto (es un archivo oculto). Cópialo de nuevo y ejecuta `git rm -r --cached build .dart_tool`.
* **`rejected ... fetch first` al hacer `git push`:** creaste el repositorio en GitHub con README o `.gitignore`. Crea uno completamente vacío.

## Recursos y documentación

- [Temas y estilos de Flutter](https://docs.flutter.dev/cookbook/design/themes)
- [Material 3 Color System](https://m3.material.io/styles/color/system/overview)
- [Material Theme Builder](https://m3.material.io/theme-builder)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- En el README del proyecto documenta la paleta por roles, los pares de contraste medidos y la justificación de marca; adjunta las capturas de ambos modos.

## Ejemplos en la industria

- **Material 3:** organiza el color en roles semánticos y pares de contenido/fondo, lo que facilita construir temas coherentes y accesibles.
- **YouTube y Netflix:** sus interfaces usan superficies oscuras y acentos para destacar acciones y contenido; la jerarquía debe seguir siendo clara aun con muchas imágenes.
- **Apps bancarias:** suelen reservar colores semánticos para estados como error y confirmación, evitando que el color de marca se confunda con el significado del estado.

## Reflexión final

- ¿Qué decisión de color ayuda más a reconocer la acción principal y cómo comprobaste que funciona en claro y oscuro?
- ¿Qué elemento no heredó el tema y requirió una variante adicional?
- ¿Qué mejorarías para que la jerarquía visual se mantenga comprensible sin depender del color?