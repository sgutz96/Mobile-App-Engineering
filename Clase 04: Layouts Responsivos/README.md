# Clase 04: Layouts Responsivos, Rejilla de 4, 8 y 12 Columnas y Espaciado en Múltiplos

En esta clase se adapta la interfaz a distintos tamaños y orientaciones, usando restricciones, puntos de quiebre y una rejilla de 4, 8 y 12 columnas. También se aplica una escala consistente de espaciado para mantener el contenido ordenado y legible.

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

Construir interfaces que **se adaptan al tamaño y a la orientación de la pantalla**. Se trabajan `Flex`, `Expanded`, `Flexible`, `Wrap`, `LayoutBuilder` y `MediaQuery`, apoyados en dos reglas de diseño: una **rejilla de columnas (4, 8 y 12)** para decidir cuánto ocupa cada elemento y una **escala de espaciado en múltiplos de 4 y 8** para decidir cuánto aire hay entre ellos.

Al finalizar, la pantalla de inicio del catálogo se ve bien en teléfono y en tableta, en vertical y en horizontal, sin desbordamientos.

### Cambio pedagógico

Aplica un enfoque mobile-first y evalúa comportamiento, no solo dimensiones. Debe revisar orientación vertical y horizontal, texto ampliado, contenido largo y reorganización de acciones. Una adaptación correcta conserva comprensión y acceso, además de evitar desbordamientos.

### Ejercicio asignado: Catálogo de cursos y talleres

Esta clase empieza desde cero con `flutter create catalogo_cursos`. Construye una interfaz adaptable para cursos o talleres creativos usando 4, 8 y 12 columnas. No continúes el directorio de cafeterías.

### Estrategia mobile-first

Diseña primero el tamaño compacto y agrega comportamiento a medida que aumenta el ancho:

1. Contenido y acciones imprescindibles primero.
2. Una columna en teléfono compacto.
3. Dos columnas en tamaño medio.
4. Tres columnas o una composición destacada en tamaño expandido.

En el README, documenta en qué tamaño cambia cada elemento y qué contenido se conserva en cada orientación.

> **Requisito de versión:** Flutter 3.35 o superior, igual que en las clases anteriores.

---

## Tarea

### Pantalla de Inicio Adaptable

Crea desde cero un proyecto llamado `catalogo_cursos`. Diseña la pantalla de inicio para que se reorganice según el ancho disponible, con tema claro y oscuro propio.

### Requisitos obligatorios del entregable

1. **Pruebas mobile-first:** Probar teléfono vertical como punto de partida y añadir progresivamente teléfono horizontal, tableta y tamaño extendido.
2. **Orientación:** Verificar que cursos destacados y acciones sigan disponibles al rotar y que el diseño no pierda el orden de lectura.
3. **Texto dinámico:** Aumentar el tamaño de fuente del sistema y comprobar que no haya recortes, superposiciones ni controles inaccesibles.
4. **Contenido extenso:** Usar títulos y descripciones largos en al menos dos tarjetas y comprobar truncamiento, ajuste de altura y desplazamiento.
5. **Uso combinado:** Mantener `LayoutBuilder`, `MediaQuery`, `Flex`, `Expanded`, `Flexible` y `Wrap` con una justificación escrita para cada uso relevante.

6. **Rejilla de columnas:** Crear `lib/layout/rejilla.dart` con ventanas compacta (4), media (8) y expandida (12), con margen y medianil.
7. **Espaciado en múltiplos:** Crear `lib/theme/espaciado.dart` con 4, 8, 16, 24 y 32; todo margen y relleno debe ser múltiplo de 4.
8. **Reorganización real:** Mostrar 1 tarjeta por fila en compacto, 2 en medio y 3 en expandido; usar además `Expanded`, `Flexible`, `Wrap` y `MediaQuery`.
9. **Sin desbordamientos:** Verificar teléfono vertical/horizontal y tableta sin franjas amarillas ni texto truncado de forma accidental.
10. **Git y evidencias:** Repositorio público con mínimo 3 commits y capturas vertical, horizontal, tableta y rejilla.

> **Alcance:** no hay navegación ni estado todavía. El botón "Ver ahora" sigue sin hacer nada (Clase 05) y las listas eficientes (`ListView`, `GridView`) se estudian en la Clase 10.

**Entregable final:** un catálogo de cursos desde cero que conserve jerarquía y acciones en teléfono vertical, teléfono horizontal y tableta, con texto ampliado y contenido extenso sin desbordamientos.

---

## Fundamentos UX/UI

- **Diseño adaptable, no solo fluido:** reorganiza el contenido cuando cambia el espacio; evita estirar una tarjeta hasta volverla difícil de leer.
- **Continuidad:** conserva la identidad, las acciones y el orden de importancia en teléfono y tableta.
- **Legibilidad y accesibilidad:** prueba la escala de texto del sistema y deja que el contenido se desplace cuando no cabe verticalmente.
- **Espaciado y proximidad:** agrupa lo relacionado y separa secciones; usa la escala para que la interfaz se perciba ordenada.
- **Interacción táctil:** conserva áreas de toque cómodas y evita controles demasiado juntos en pantallas pequeñas.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Rejilla de columnas** | `rejilla.dart` con 4, 8 y 12 columnas, márgenes y medianiles. Los anchos se calculan con la rejilla y el README la documenta. | La rejilla existe, pero solo se usa en parte de la pantalla o quedan anchos fijos escritos a mano para las columnas. | Solo hay un punto de quiebre sin relación con columnas. | No presenta rejilla. | **/ 1.0** |
| **2. Espaciado en múltiplos** | Escala en `espaciado.dart` aplicada a toda la pantalla; ningún espacio fuera de múltiplos de 4. | Entre 1 y 5 valores fuera de la escala. | La escala se declara pero casi no se usa. | No hay escala. | **/ 1.0** |
| **3. Adaptación** | 1, 2 y 3 tarjetas por fila según el ancho; destacada 8 + 4 en expandida; `LayoutBuilder`, `MediaQuery`, `Expanded` y `Flexible` con sentido. | Se adapta en solo dos tamaños, o no usa alguno de los widgets pedidos. | La pantalla solo se estira: la organización no cambia. | No presenta cambios. | **/ 1.0** |
| **4. Sin desbordamientos y legibilidad** | Sin franjas amarillas en ningún tamaño ni orientación, con texto aumentado incluido. Ambos temas siguen funcionando. | Un desbordamiento en un caso puntual, o contenido muy estirado en tableta. | Desbordamientos en varios tamaños. | La app no compila. | **/ 1.0** |
| **5. Git y evidencias** | Repositorio limpio, mínimo 3 commits semánticos y las cuatro capturas. | Commits genéricos, menos de 3 o faltan capturas. | Archivos subidos desde la web, incluye `build/` o es privado. | No entrega enlace. | **/ 1.0** |

---

## Dinámica de clase

### "Una Pantalla, Muchos Tamaños"

* **Duración sugerida:** 120 minutos
* **Modalidad:** Demostración guiada + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento, romper la pantalla (15 min)**
   * Se gira el emulador y se abre la app de la Clase 03 en una tableta: ¿qué se ve estirado o desaprovechado?
2. **Bloque 2: Rejilla y múltiplos (20 min)**
   * Columnas, márgenes y medianiles. Ejercicio en papel: dibujar la pantalla en 4, 8 y 12 columnas.
3. **Bloque 3: Laboratorio guiado, `Flex`, `Expanded`, `Flexible`, `LayoutBuilder` y `MediaQuery` (25 min)**
4. **Bloque 4: Reto práctico, aplicar la rejilla al catálogo (30 min)**
   * *Checkpoint en aula:* activar la capa de columnas y verificar que los elementos se alinean.
5. **Bloque 5: Pruebas en varios tamaños y orientaciones (20 min)**
6. **Bloque 6: Capturas, documentación y Git (10 min)**

---

## Fundamentos teóricos

### Responsivo y adaptable

| Concepto | Qué hace | Ejemplo en el catálogo |
| :--- | :--- | :--- |
| **Responsivo** | El mismo diseño se estira o encoge | Las tarjetas se ensanchan con la pantalla |
| **Adaptable** | La organización cambia según el espacio | De 1 a 3 tarjetas por fila |

Una buena pantalla combina ambos.

---

### dp: la unidad de medida

Flutter mide en **píxeles lógicos** (en Android, **dp**), no en píxeles físicos. Un teléfono de 1080 px de ancho con densidad 2,625 mide unos **411 dp**. Por eso los puntos de quiebre se definen en dp.

---

### Puntos de quiebre

Las [clases de tamaño de ventana](https://developer.android.com/develop/adaptive-apps/guides/use-window-size-classes) de Android y Material clasifican el ancho disponible:

| Clase | Ancho | Situación habitual |
| :--- | :---: | :--- |
| **Compacta** | menos de 600 dp | Teléfono en vertical |
| **Media** | 600 a 839 dp | Tableta en vertical, plegable abierto |
| **Expandida** | 840 dp o más | Tableta en horizontal, escritorio |

> Se decide por el **ancho disponible**, no por el tipo de aparato. Un teléfono grande en horizontal puede superar los 840 dp, y una tableta en pantalla dividida puede ser compacta. (Material define además las clases *large*, desde 1200 dp, y *extra-large*, desde 1600 dp; en este curso se agrupan en la expandida).

---

### La rejilla: columnas, medianiles y márgenes

```text
|margen| col |medianil| col |medianil| col |medianil| col |margen|
```

* **Columnas:** las franjas donde se ubica el contenido.
* **Medianil (*gutter*):** el espacio entre columnas.
* **Margen:** el espacio entre la rejilla y el borde de la pantalla.

| Clase | Columnas | Margen | Medianil | Cada tarjeta ocupa | Tarjetas por fila |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Compacta | **4** | 16 | 16 | 4 columnas | 1 |
| Media | **8** | 24 | 16 | 4 columnas | 2 |
| Expandida | **12** | 24 | 24 | 4 columnas | 3 |

> Los 4, 8 y 12 vienen de la rejilla de Material Design. Los márgenes y medianiles son la convención de este curso; puedes ajustarlos si mantienes los múltiplos.

**¿Por qué 4, 8 y 12?** Porque se dividen fácil. Con 12 columnas puedes repartir en mitades (6 + 6), tercios (4 + 4 + 4), cuartos (3 + 3 + 3 + 3) o contenido y lateral (8 + 4).

**Fórmulas:**

```text
anchoContenido = anchoDisponible - 2 × margen
anchoColumna   = (anchoContenido - medianil × (columnas - 1)) / columnas
anchoElemento  = anchoColumna × tramos + medianil × (tramos - 1)
```

| Ancho disponible | Columnas | Ancho de columna | Elemento de 4 columnas |
| :---: | :---: | :---: | :---: |
| 360 | 4 | 70 | 328 |
| 800 | 8 | 80 | 368 |
| 1200 | 12 | 74 | 368 |

Observa que la tarjeta casi no cambia de tamaño entre tableta vertical y horizontal: lo que cambia es **cuántas caben**.

---

### Múltiplos de 4 y 8

Elegir espacios al azar (10, 14, 18) produce pantallas desalineadas. La regla: **usar múltiplos de 8 y, para ajustes finos, de 4**.

| Nombre | Valor | Uso |
| :--- | :---: | :--- |
| `xs` | 4 | Entre un título y su dato |
| `s` | 8 | Entre ícono y texto, entre líneas relacionadas |
| `m` | 16 | Relleno de tarjetas, margen compacto |
| `l` | 24 | Entre secciones, margen en tableta |
| `xl` | 32 | Separaciones grandes |

El 12 (4 × 3) también es válido cuando 8 queda apretado y 16 sobra.

* **Proximidad:** lo relacionado va más junto que lo independiente.
* **Escalan bien:** los múltiplos de 4 dan píxeles enteros en densidades como 1,5, 2 y 3.
* **Área táctil:** los elementos que se tocan deben medir al menos **48 × 48 dp**.
* La regla aplica a **espacios y tamaños de caja**, no obliga a los tamaños de letra.

---

### Los widgets de la clase

| Widget | Para qué sirve |
| :--- | :--- |
| `Flex` | Base de `Row` y `Column`; permite elegir la dirección en ejecución (`direction`) |
| `Expanded` | El hijo **debe llenar** el espacio sobrante |
| `Flexible` | El hijo **puede usar hasta** el espacio sobrante, pero puede ser menor |
| `Wrap` | Como una fila que baja a la siguiente línea cuando no cabe |
| `LayoutBuilder` | Entrega las restricciones que da **el widget padre** |
| `MediaQuery` | Informa sobre **la ventana**: tamaño, orientación, escala de texto, zonas seguras |
| `ConstrainedBox` | Limita el tamaño, por ejemplo el ancho máximo del contenido |

**Regla de Flutter:** las restricciones bajan, los tamaños suben y el padre decide la posición.

```dart
// Expanded y Flexible aceptan flex: proporción del espacio sobrante
Row(
  children: [
    Expanded(flex: 2, child: Container(color: Colors.indigo, height: 80)), // 2/3
    Expanded(flex: 1, child: Container(color: Colors.amber, height: 80)),  // 1/3
  ],
)
```

**¿`LayoutBuilder` o `MediaQuery`?**

| Pregunta | Usa |
| :--- | :--- |
| ¿Cuánto espacio tengo **aquí**? | `LayoutBuilder` (`constraints.maxWidth`) |
| ¿Cómo es **la ventana**? | `MediaQuery.sizeOf(context)`, `MediaQuery.orientationOf(context)` |

> Prefiere `sizeOf` u `orientationOf` a `MediaQuery.of(context).size`: el widget solo se reconstruye cuando cambia ese dato.

---

## Guía paso a paso

### Paso 1: Preparar el proyecto

Crea desde cero el proyecto asignado. No copies ni continúes el proyecto de la Clase 03.

```bash
cd clase04_flutter
flutter pub get
flutter run
git init
git add .
git commit -m "chore: copiar base de la clase 03"
```

### Paso 2: Diagnóstico

Con la app abierta, gira el emulador y, si puedes, ejecútala en una tableta. Anota tres problemas. Luego busca en `home_screen.dart` los espacios que no son múltiplos de 4 (por ejemplo `10`, `14`, `2`, `6`).

### Paso 3: Calentamiento con `Flex` y `LayoutBuilder`

Prueba en [DartPad](https://dartpad.dev/) y cambia el ancho del panel de resultado:

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: Demo()));

class Demo extends StatelessWidget {
  const Demo({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: LayoutBuilder(
        builder: (context, constraints) {
          final ancho = constraints.maxWidth >= 600;
          return Flex(
            direction: ancho ? Axis.horizontal : Axis.vertical,
            children: [
              Expanded(flex: 2, child: Container(color: Colors.indigo)),
              Expanded(child: Container(color: Colors.amber)),
            ],
          );
        },
      ),
    );
  }
}
```

### Paso 4: Escala de espaciado y rejilla

**`lib/theme/espaciado.dart`**

```dart
/// Escala de espaciado en múltiplos de 4 y 8.
abstract final class Espacio {
  static const double xs = 4;
  static const double s = 8;
  static const double m = 16;
  static const double l = 24;
  static const double xl = 32;
}
```

**`lib/layout/rejilla.dart`**

```dart
import '../theme/espaciado.dart';

enum ClaseVentana { compacta, media, expandida }

/// Rejilla de columnas calculada a partir del ancho disponible.
class Rejilla {
  final ClaseVentana clase;
  final int columnas;
  final double margen;
  final double medianil;
  final double anchoContenido;

  const Rejilla._({
    required this.clase,
    required this.columnas,
    required this.margen,
    required this.medianil,
    required this.anchoContenido,
  });

  factory Rejilla.desde(double anchoDisponible) {
    if (anchoDisponible < 600) {
      return Rejilla._(
        clase: ClaseVentana.compacta,
        columnas: 4,
        margen: Espacio.m,
        medianil: Espacio.m,
        anchoContenido: anchoDisponible - Espacio.m * 2,
      );
    }
    if (anchoDisponible < 840) {
      return Rejilla._(
        clase: ClaseVentana.media,
        columnas: 8,
        margen: Espacio.l,
        medianil: Espacio.m,
        anchoContenido: anchoDisponible - Espacio.l * 2,
      );
    }
    return Rejilla._(
      clase: ClaseVentana.expandida,
      columnas: 12,
      margen: Espacio.l,
      medianil: Espacio.l,
      anchoContenido: anchoDisponible - Espacio.l * 2,
    );
  }

  double get anchoColumna =>
      (anchoContenido - medianil * (columnas - 1)) / columnas;

  /// Ancho de un elemento que ocupa [tramos] columnas.
  /// Se redondea hacia abajo para que Wrap no salte de línea por decimales.
  double ancho(int tramos) {
    assert(tramos >= 1 && tramos <= columnas);
    return (anchoColumna * tramos + medianil * (tramos - 1)).floorToDouble();
  }
}
```

**`lib/layout/capa_rejilla.dart`** (ayuda visual para revisar la alineación)

```dart
import 'package:flutter/material.dart';
import 'rejilla.dart';

/// Pinta las columnas encima de la pantalla. No bloquea los toques.
class CapaRejilla extends StatelessWidget {
  final Rejilla rejilla;

  const CapaRejilla({super.key, required this.rejilla});

  @override
  Widget build(BuildContext context) {
    final color = Theme.of(context).colorScheme.primary.withValues(alpha: 0.12);

    return IgnorePointer(
      child: Padding(
        padding: EdgeInsets.symmetric(horizontal: rejilla.margen),
        child: Row(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          spacing: rejilla.medianil,
          children: [
            for (var i = 0; i < rejilla.columnas; i++)
              Expanded(child: ColoredBox(color: color)),
          ],
        ),
      ),
    );
  }
}
```

En `lib/theme/app_theme.dart`, ajusta `cardTheme`: ahora la separación la da la rejilla y el radio entra en la escala.

```dart
cardTheme: CardThemeData(
  color: e.surfaceContainer,
  elevation: 0,
  margin: EdgeInsets.zero,
  shape: RoundedRectangleBorder(
    borderRadius: BorderRadius.circular(16),
    side: BorderSide(color: e.outlineVariant),
  ),
),
```

```bash
git add .
git commit -m "feat: agregar escala de espaciado y rejilla de 4, 8 y 12 columnas"
```

### Paso 5: Pantalla de inicio adaptable

Reemplaza `lib/screens/home_screen.dart`:

```dart
import 'package:flutter/material.dart';
import '../data/peliculas.dart';
import '../layout/capa_rejilla.dart';
import '../layout/rejilla.dart';
import '../models/pelicula.dart';
import '../theme/espaciado.dart';

class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  // Cámbialo a true para ver las columnas
  static const bool _mostrarRejilla = false;
  static const double _anchoMaximo = 1200;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Row(
          children: [
            Image.asset('assets/img/logo.png', height: 32),
            const SizedBox(width: Espacio.s),
            const Flexible(
              child: Text('CineMóvil', overflow: TextOverflow.ellipsis),
            ),
          ],
        ),
      ),
      body: SafeArea(
        child: Align(
          alignment: Alignment.topCenter,
          // En pantallas muy anchas el contenido no se estira sin límite
          child: ConstrainedBox(
            constraints: const BoxConstraints(maxWidth: _anchoMaximo),
            child: LayoutBuilder(
              builder: (context, constraints) {
                final rejilla = Rejilla.desde(constraints.maxWidth);

                return SizedBox(
                  width: constraints.maxWidth,
                  height: constraints.maxHeight,
                  child: Stack(
                    children: [
                      Positioned.fill(
                        child: _construirContenido(context, rejilla),
                      ),
                      if (_mostrarRejilla)
                        Positioned.fill(child: CapaRejilla(rejilla: rejilla)),
                    ],
                  ),
                );
              },
            ),
          ),
        ),
      ),
    );
  }

  Widget _construirContenido(BuildContext context, Rejilla rejilla) {
    final textos = Theme.of(context).textTheme;

    return SingleChildScrollView(
      padding: EdgeInsets.symmetric(
        horizontal: rejilla.margen,
        vertical: Espacio.m,
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text('Destacada', style: textos.titleLarge),
          const SizedBox(height: Espacio.m),
          _construirCabecera(context, rejilla),
          const SizedBox(height: Espacio.l),
          Text('Populares', style: textos.titleLarge),
          const SizedBox(height: Espacio.m),
          Wrap(
            spacing: rejilla.medianil,
            runSpacing: rejilla.medianil,
            children: [
              for (final pelicula in peliculas)
                SizedBox(
                  width: rejilla.ancho(4),
                  child: _construirTarjeta(context, pelicula),
                ),
            ],
          ),
        ],
      ),
    );
  }

  // Compacta y media: solo la destacada. Expandida: 8 + 4 columnas.
  Widget _construirCabecera(BuildContext context, Rejilla rejilla) {
    final pelicula = peliculas.first;

    if (rejilla.clase != ClaseVentana.expandida) {
      return _construirDestacada(context, pelicula);
    }

    return Row(
      crossAxisAlignment: CrossAxisAlignment.start,
      spacing: rejilla.medianil,
      children: [
        SizedBox(
          width: rejilla.ancho(8),
          child: _construirDestacada(context, pelicula),
        ),
        Expanded(child: _construirFicha(context, pelicula)),
      ],
    );
  }

  Widget _construirDestacada(BuildContext context, Pelicula pelicula) {
    final tema = Theme.of(context);
    final textos = tema.textTheme;
    final colores = tema.colorScheme;
    // 40 % del alto de la ventana, entre 240 y 400
    final altoBase =
        (MediaQuery.sizeOf(context).height * 0.4).clamp(240.0, 400.0);
    // Si el usuario agranda la letra, la destacada también crece
    final escala =
        (MediaQuery.textScalerOf(context).scale(14) / 14).clamp(1.0, 1.6);
    final alto = altoBase * escala;

    return ClipRRect(
      borderRadius: BorderRadius.circular(16),
      child: Stack(
        children: [
          Image.asset(
            pelicula.imagen,
            width: double.infinity,
            height: alto,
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
            left: Espacio.m,
            right: Espacio.m,
            bottom: Espacio.m,
            child: Column(
              mainAxisSize: MainAxisSize.min,
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Container(
                  padding: const EdgeInsets.symmetric(
                    horizontal: 12,
                    vertical: Espacio.xs,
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
                const SizedBox(height: Espacio.s),
                Text(
                  pelicula.titulo,
                  maxLines: 2,
                  overflow: TextOverflow.ellipsis,
                  style: textos.headlineMedium?.copyWith(color: Colors.white),
                ),
                const SizedBox(height: Espacio.xs),
                Row(
                  children: [
                    Icon(Icons.star, color: colores.tertiary, size: 16),
                    const SizedBox(width: Espacio.xs),
                    Flexible(
                      child: Text(
                        '${pelicula.calificacion} · ${pelicula.anio}',
                        overflow: TextOverflow.ellipsis,
                        style: textos.bodyMedium?.copyWith(
                          color: Colors.white70,
                        ),
                      ),
                    ),
                  ],
                ),
                const SizedBox(height: Espacio.m),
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

  // Panel lateral que solo aparece en la clase expandida
  Widget _construirFicha(BuildContext context, Pelicula pelicula) {
    final textos = Theme.of(context).textTheme;

    return Card(
      child: Padding(
        padding: const EdgeInsets.all(Espacio.m),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text('Sinopsis', style: textos.titleMedium),
            const SizedBox(height: Espacio.s),
            Text(pelicula.sinopsis, style: textos.bodyLarge),
            const SizedBox(height: Espacio.m),
            Text(
              '${pelicula.genero} · ${pelicula.anio}',
              style: textos.bodySmall,
            ),
          ],
        ),
      ),
    );
  }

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
              borderRadius: BorderRadius.circular(8),
              child: Image.asset(
                pelicula.imagen,
                width: 80,
                height: 112,
                fit: BoxFit.cover,
              ),
            ),
            const SizedBox(width: 12),
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    pelicula.titulo,
                    maxLines: 1,
                    overflow: TextOverflow.ellipsis,
                    style: textos.titleMedium,
                  ),
                  const SizedBox(height: Espacio.xs),
                  Text(
                    '${pelicula.genero} · ${pelicula.anio}',
                    maxLines: 1,
                    overflow: TextOverflow.ellipsis,
                    style: textos.bodySmall,
                  ),
                  const SizedBox(height: Espacio.s),
                  Row(
                    children: [
                      Icon(Icons.star, color: colores.tertiary, size: 16),
                      const SizedBox(width: Espacio.xs),
                      Flexible(
                        child: Text(
                          '${pelicula.calificacion}',
                          style: textos.bodySmall,
                        ),
                      ),
                    ],
                  ),
                  const SizedBox(height: Espacio.s),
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

* `LayoutBuilder` decide la rejilla; `MediaQuery` solo se usa para el alto de la destacada (ventana y escala de texto).
* Las tres clases usan `ancho(4)`: no hace falta un `if` para las tarjetas.
* `Wrap` construye todas las tarjetas a la vez. Para listas largas se usará `GridView.builder` (Clase 10).
* Las tarjetas no tienen altura fija. La destacada sí, por eso crece con la escala de texto; revisa que con letra muy grande no se recorte.

```bash
git add .
git commit -m "feat: adaptar pantalla de inicio a telefono y tableta"
```

### Paso 6: Probar en varios tamaños

1. En **Device Manager** crea un teléfono (por ejemplo *Pixel 8*) y una tableta (por ejemplo *Pixel Tablet*).
2. Prueba cada uno en vertical y en horizontal (botón de rotar del emulador, con el giro automático activo).
3. Sin crear otro emulador, puedes simular una tableta:

```bash
adb shell wm size 1600x2560
adb shell wm density 320      # equivale a 800 x 1280 dp

adb shell wm size reset       # volver al original
adb shell wm density reset
```

| Prueba | Clase esperada | Tarjetas por fila |
| :--- | :--- | :---: |
| Teléfono vertical | Compacta | 1 |
| Teléfono horizontal | Media o expandida, según su ancho | 2 o 3 |
| Tableta vertical (800 dp) | Media | 2 |
| Tableta horizontal (1280 dp) | Expandida | 3 |

4. Pon `_mostrarRejilla = true`, haz *hot restart* y toma `docs/rejilla.png`. Vuelve a `false`.
5. En los ajustes del dispositivo aumenta el tamaño de letra y revisa que nada se desborde.

### Paso 7: Documentar y subir

Agrega al `README.md` del proyecto las capturas y tu tabla de rejilla:

```markdown
### Rejilla
| Clase | Ancho | Columnas | Margen | Medianil | Tarjetas por fila |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Compacta | < 600 | 4 | 16 | 16 | 1 |
| Media | 600-839 | 8 | 24 | 16 | 2 |
| Expandida | 840+ | 12 | 24 | 24 | 3 |
```

```bash
git add .
git commit -m "docs: agregar rejilla y capturas en varios tamanos"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

---

## Alternativas y retos opcionales

### Ejemplo de referencia (CineMóvil)

* **Compacta:** destacada a todo el ancho y una tarjeta por fila.
* **Media:** destacada a todo el ancho y dos tarjetas por fila.
* **Expandida:** destacada (8 columnas) con ficha lateral (4) y tres tarjetas por fila.

### Otras alternativas técnicas

1. **`OrientationBuilder`:** reconstruye según la proporción del espacio del padre. Útil para casos puntuales; el ancho suele ser mejor criterio.
2. **`GridView.extent`:** calcula las columnas a partir de un ancho máximo por elemento (Clase 10).
3. **`AspectRatio` y `FractionallySizedBox`:** mantienen proporciones sin calcular tamaños.
4. **Paquete `device_preview`:** previsualiza muchos dispositivos desde la app.
5. **`flutter run -d chrome`:** redimensionar la ventana sirve para practicar, pero no reemplaza las pruebas en emulador.

### Retos opcionales

1. Agrega una cuarta clase *large* (desde 1200 dp) con 4 tarjetas por fila (3 columnas cada una) y sube el ancho máximo.
2. Cambia la tarjeta a diseño vertical (póster arriba) en la clase expandida.
3. Escribe una prueba de widgets que abra la pantalla en 360, 800 y 1280 de ancho y compruebe que no hay excepciones.

---

## Checklist y solución de errores

### Checklist antes de entregar

- [ ] `lib/layout/rejilla.dart` y `lib/theme/espaciado.dart` en uso.
- [ ] 1, 2 y 3 tarjetas por fila según el ancho; destacada 8 + 4 en expandida.
- [ ] Todos los espacios son múltiplos de 4.
- [ ] Sin franjas amarillas en vertical, horizontal, tableta y texto aumentado.
- [ ] Modo claro y oscuro siguen funcionando.
- [ ] `_mostrarRejilla` en `false`.
- [ ] Cuatro capturas en `docs/` y tabla de rejilla en el README.
- [ ] Mínimo 3 commits, sin `build/` ni `.dart_tool/`.

### Errores frecuentes

* **`A RenderFlex overflowed by N pixels`:** usa `Expanded` o `Flexible`, limita con `maxLines` y `overflow`, o permite desplazar.
* **`RenderFlex children have non-zero flex but incoming height constraints are unbounded`:** hay un `Expanded` vertical dentro de un `SingleChildScrollView`. Quítalo: en un scroll no existe "espacio sobrante".
* **`Incorrect use of ParentDataWidget`:** `Expanded` y `Flexible` solo van dentro de `Row`, `Column` o `Flex`.
* **Las tarjetas quedan una por fila en tableta:** el ancho de cada hijo del `Wrap` no está limitado con `SizedBox`, o supera el calculado por la rejilla.
* **La pantalla no gira:** activa el giro automático del dispositivo.
* **El emulador quedó con un tamaño extraño:** ejecuta `adb shell wm size reset` y `adb shell wm density reset`.
* **No cambia la organización al probar:** compara el ancho en dp, no en píxeles.

## Recursos y documentación

- [Diseño adaptable en Flutter](https://docs.flutter.dev/ui/adaptive-responsive)
- [Window size classes de Android](https://developer.android.com/develop/adaptive-apps/guides/use-window-size-classes)
- [Material Design: layout](https://m3.material.io/foundations/layout/understanding-layout/overview)
- [Flutter DevTools](https://docs.flutter.dev/tools/devtools)
- El README del proyecto debe incluir los puntos de quiebre, la tabla de columnas y las capturas de teléfono, tableta y rejilla.

## Ejemplos en la industria

- **Google Maps:** cambia la disposición y el uso de paneles según el espacio disponible, manteniendo el mapa como contenido principal.
- **Gmail para tabletas:** aprovecha el ancho para mostrar lista y detalle juntos, mientras que en móvil prioriza una vista a la vez.
- **Spotify:** reorganiza navegación y contenido para pantallas grandes en vez de limitarse a ampliar las tarjetas del diseño móvil.

## Reflexión final

- ¿En qué punto de quiebre cambia realmente la tarea que puede hacer la persona usuaria?
- ¿Qué elemento de tu interfaz necesitó reorganizarse y cuál solo necesitó cambiar de tamaño?
- ¿Qué descubriste al probar la escala de texto y una orientación distinta a la habitual?
