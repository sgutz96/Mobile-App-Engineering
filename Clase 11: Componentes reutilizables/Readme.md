# Clase 09: Estado Compartido con Provider, `ChangeNotifier`, `watch`, `read` y `select`

## Objetivo

Resolver el límite que dejó la Clase 08: el favorito marcado en la lista **no se veía** en el detalle ni en los resultados de búsqueda, porque cada pantalla tenía su propia copia del estado. En esta clase el estado de favoritos y votos se traslada a **un proveedor central** que todas las pantallas consultan y modifican.

Se trabajan `ChangeNotifier`, `notifyListeners`, `ChangeNotifierProvider`, `MultiProvider`, `Consumer`, `context.watch`, `context.read` y `context.select`, y la decisión de **qué estado va en un proveedor y qué estado se queda local**. Se menciona **Riverpod** como siguiente paso.

> **Requisito de versión:** Flutter 3.35 o superior y el paquete `provider` (la guía se escribió con la serie 6.1; `flutter pub add provider` instala la última compatible).

---

## Tarea: Favoritos Compartidos en Todo el Catálogo

Partirás del **proyecto de la Clase 08**. Los favoritos y los votos dejan de vivir en `HomeScreen`.

### Requisitos obligatorios del entregable

1. **Proveedores:** `lib/providers/favoritos_provider.dart` y `lib/providers/votos_provider.dart`, ambos con `ChangeNotifier`. Solo llaman a `notifyListeners()` cuando el estado **realmente cambió**.
2. **Ubicación correcta:** Registrados con `MultiProvider` **por encima de `MaterialApp`**, para que todas las rutas los vean.
3. **Coherencia entre pantallas:** El mismo favorito y los mismos votos se ven y se modifican desde **inicio, detalle, resultados de búsqueda y una nueva pantalla de favoritas**. La barra superior del inicio muestra un **contador (`Badge`)** con el total.
4. **Uso correcto del contexto:** `watch` solo dentro de `build`; `read` dentro de acciones (`onPressed`); al menos **un `select` o `Consumer`** justificado por escrito para limitar las reconstrucciones.
5. **Widgets reutilizables:** `BotonFavorito` y `ControlVotos` en `lib/widgets/`, usados en todas las pantallas (se elimina el código duplicado de la Clase 08).
6. **Pantalla de favoritas:** Con estado vacío útil, y un botón "Quitar todas" que se puede **deshacer**.
7. **Git y evidencias:** Mínimo **3 commits descriptivos**, sin `build/` ni `.dart_tool/`. En `docs/`: `favorito-inicio.png`, `favorito-detalle.png` y `pantalla-favoritas.png`. En el `README.md` del proyecto: el **árbol de proveedores y quién escucha a quién**, la tabla de decisiones (qué es estado compartido y qué es local) y los límites que quedan (la persistencia es de la Clase 13).

> **Alcance:** los datos siguen siendo estáticos y no se guardan al cerrar la app. El cambio de vista y el filtro "Favoritas" **permanecen locales** en `HomeScreen`: son estado de pantalla, no de la app.

---

## Rúbrica de Evaluación (nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Proveedores** | Dos `ChangeNotifier` con API clara, notifican solo ante cambios reales y no exponen colecciones mutables. | Funcionan, pero notifican siempre o exponen el `Set` o `Map` interno. | Un solo proveedor con toda la lógica mezclada con la interfaz. | No usa `Provider`. | **/ 1.0** |
| **2. Integración** | `MultiProvider` sobre `MaterialApp`; 4 pantallas leen el mismo estado y el `Badge` se actualiza. | Funciona en 2 o 3 pantallas, o el proveedor está en un lugar que no cubre todas las rutas. | Sigue habiendo copias del estado en las pantallas. | La app falla. | **/ 1.0** |
| **3. `watch`, `read`, `select`** | Cada llamada se usa donde corresponde y se justifica en el README; las reconstrucciones se limitan. | Funciona, pero usa `watch` en callbacks o reconstruye pantallas completas sin necesidad. | Excepciones en ejecución por mal uso. | No hay justificación. | **/ 1.0** |
| **4. UX y componentes** | `BotonFavorito` y `ControlVotos` reutilizables, favoritas con vacío y "Deshacer", coherencia total. | Falta alguno de los componentes, o el deshacer no cubre "Quitar todas". | Elementos duplicados, estados que no coinciden entre pantallas. | No hay pantalla de favoritas. | **/ 1.0** |
| **5. Git, evidencias y documentación** | 3 commits semánticos, 3 capturas, árbol de proveedores, tabla de decisiones y límites. | Commits genéricos o falta una evidencia. | Archivos subidos desde la web, incluye `build/` o es privado. | No entrega enlace. | **/ 1.0** |

---

## Dinámica de clase: "Una Sola Fuente de Verdad"

* **Duración sugerida:** 120 minutos
* **Modalidad:** Demostración guiada + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento, reproducir el problema (15 min)**
   * Se marca una favorita en la lista y se abre el detalle: ¿qué ve el usuario? Se intenta arreglarlo pasando parámetros y se cuentan los widgets por los que hay que pasarlos.
2. **Bloque 2: `ChangeNotifier` y Provider (25 min)**
   * Del patrón observador a `InheritedWidget` y a `Provider`.
3. **Bloque 3: Laboratorio guiado, `FavoritosProvider` y `BotonFavorito` (30 min)**
4. **Bloque 4: Reto práctico, votos, detalle, resultados y pantalla de favoritas (30 min)**
   * *Checkpoint en aula:* marcar una favorita en una pantalla y comprobar que aparece en las otras tres.
5. **Bloque 5: `watch`, `read`, `select` y errores comunes (15 min)**
6. **Bloque 6: Git, documentación y cierre del segundo corte a medio camino (5 min)**

---

## Fundamentos teóricos de la semana

### El problema: estado que dos pantallas necesitan

En la Clase 08 levantamos el estado al ancestro común (`HomeScreen`). Funciona mientras los widgets que lo usan sean sus **descendientes directos**. Pero el detalle y los resultados son **otras rutas**: no son hijos de `HomeScreen`, y pasar los datos de pantalla en pantalla por constructor tiene tres costos:

* **Ruido:** parámetros que atraviesan widgets que no los usan (*prop drilling*).
* **Fragilidad:** cada nueva pantalla obliga a modificar a todas las anteriores.
* **Inconsistencias:** si dos pantallas guardan su propia copia, se desincronizan.

La solución es una **fuente única de verdad**: el estado vive **fuera** de las pantallas, en un objeto que ellas consultan y que avisa cuando cambia.

```text
Antes (Clase 08)                      Ahora (Clase 09)

HomeScreen  ← estado propio           FavoritosProvider  ← un solo estado
Detalle     ✗ no lo ve                  ▲   ▲   ▲   ▲
Resultados  ✗ no lo ve               Inicio Detalle Resultados Favoritas
```

---

### Cómo funciona Provider

`provider` es una envoltura sobre `InheritedWidget`, el mecanismo de Flutter para que un widget ancestro ofrezca datos a todos sus descendientes (así funciona `Theme.of(context)`). Provider lo hace más simple y se encarga de crear y destruir el objeto.

Tres piezas:

| Pieza | Papel | Ejemplo |
| :--- | :--- | :--- |
| **Modelo observable** | Guarda el estado y avisa cuando cambia | `class FavoritosProvider extends ChangeNotifier` |
| **Proveedor** | Crea el modelo y lo ofrece al árbol | `ChangeNotifierProvider(create: (_) => FavoritosProvider())` |
| **Consumidor** | Lee el modelo y se reconstruye al cambiar | `context.watch<FavoritosProvider>()` |

```text
acción del usuario ─► método del modelo ─► cambia el estado ─► notifyListeners()
        ▲                                                            │
        └────── se redibujan SOLO los widgets que escuchan ◄─────────┘
```

---

### `ChangeNotifier`

```dart
class ContadorProvider extends ChangeNotifier {
  int _valor = 0;

  int get valor => _valor;       // lectura pública

  void sumar() {
    _valor++;
    notifyListeners();           // avisa: "algo cambió"
  }
}
```

Reglas:

* **El estado es privado** (`_valor`) y solo se cambia con métodos del modelo. Así hay un único lugar donde puede ocurrir un cambio.
* **Cada cambio termina en `notifyListeners()`.** Sin él, nada se redibuja (el equivalente a olvidar `setState`).
* **No notifiques si nada cambió.** Cada aviso reconstruye widgets.
* **No expongas la colección interna.** Si un widget recibe el `Set` mutable, puede modificarlo sin pasar por tu método ni avisar.
* **La lógica va en el modelo, no en el widget:** el modelo se puede probar sin pantallas.

---

### Registrar el proveedor

```dart
void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => FavoritosProvider()),
        ChangeNotifierProvider(create: (_) => VotosProvider()),
      ],
      child: const MyApp(),
    ),
  );
}
```

* **Va por encima de `MaterialApp`.** Cada ruta que abre `Navigator` es hija de `MaterialApp`, no de `HomeScreen`: un proveedor colocado dentro del inicio **no llega** al detalle.
* **`create` se ejecuta una vez**, la primera vez que alguien lo lee (carga perezosa), y el proveedor **llama a `dispose()` del modelo** al destruirse.
* **`ChangeNotifierProvider.value`** ofrece un objeto ya creado y **no** lo destruye: úsalo solo si el objeto vive en otro lado.
* **Nunca** crees el modelo dentro de `build`: se crearía otra vez en cada reconstrucción.

---

### Leer el estado: `watch`, `read`, `select` y `Consumer`

| Forma | ¿Escucha cambios? | Dónde usarla | Ejemplo |
| :--- | :---: | :--- | :--- |
| `context.watch<T>()` | **Sí**, todo el modelo | Dentro de `build` | Pantalla que lista todas las favoritas |
| `context.read<T>()` | No | En acciones (`onPressed`), `initState` | `context.read<FavoritosProvider>().alternar(id)` |
| `context.select<T, R>(f)` | **Sí**, solo si cambia lo que devuelve `f` | Dentro de `build` | "¿Esta película es favorita?" (un `bool`) |
| `Consumer<T>` | Sí | Para limitar la reconstrucción a una parte del árbol | El `Badge` del `AppBar` |

**Regla práctica:** `watch` para pintar, `read` para actuar, `select` cuando solo importa un dato.

```dart
// Se reconstruye cuando CUALQUIER favorita cambia
final favoritos = context.watch<FavoritosProvider>();

// Se reconstruye solo si CAMBIA ESTE bool
final esFavorita = context.select<FavoritosProvider, bool>(
  (f) => f.esFavorita(pelicula.id),
);

// En una acción: no escucha, solo ejecuta
onPressed: () => context.read<FavoritosProvider>().alternar(pelicula.id),
```

> **Con 6 películas la diferencia no se nota; con 600, sí.** Si cada corazón usara `watch`, marcar una favorita reconstruiría los 600. Con `select`, solo cambian los dos corazones afectados.

`Consumer` hace lo mismo que `watch` pero entrega un `builder`; su parámetro `child` permite no reconstruir las partes que no dependen del modelo.

```dart
Consumer<FavoritosProvider>(
  builder: (context, favoritos, child) => Badge.count(
    count: favoritos.cantidad,
    isLabelVisible: favoritos.cantidad > 0,
    child: child,                    // este Icon no se reconstruye
  ),
  child: const Icon(Icons.favorite_border),
)
```

---

### ¿Qué estado va en el proveedor y cuál se queda local?

| Pregunta | Si la respuesta es **sí** |
| :--- | :--- |
| ¿Lo necesitan **dos o más pantallas**? | Proveedor |
| ¿Debe **sobrevivir** al cerrar la pantalla? | Proveedor |
| ¿Es parte de los **datos de la app** (favoritos, votos, sesión)? | Proveedor |
| ¿Solo afecta **cómo se ve esta pantalla** (vista, filtro, pestaña, texto de un campo)? | Local (`setState`) |

En CineMóvil:

| Estado | Dónde | Por qué |
| :--- | :--- | :--- |
| Favoritos | `FavoritosProvider` | Lo ven 4 pantallas |
| Votos | `VotosProvider` | Lo ven inicio y detalle |
| Vista (detallada o compacta) | `HomeScreen` | Solo afecta al inicio |
| Filtro "Favoritas" | `HomeScreen` | Preferencia temporal de la pantalla |
| Controladores del formulario | `BusquedaScreen` | Ciclo de vida de esa pantalla |

> Subir **todo** a un proveedor es un error común: convierte cada detalle de interfaz en estado global y complica la lectura.

---

### Más allá de Provider

| Opción | Idea | Cuándo mirarla |
| :--- | :--- | :--- |
| **Riverpod** | Del mismo autor de Provider; los proveedores son globales y **no dependen del `BuildContext`**; mejor manejo de datos asíncronos y pruebas | Cuando quieras dar el siguiente paso o tu app crezca |
| **Bloc / Cubit** | Eventos y estados explícitos, muy ordenado | Equipos grandes y flujos complejos |
| **`ValueNotifier`** | Un solo valor observable, sin paquetes | Estado muy pequeño |

Los conceptos de esta clase (una fuente única de verdad, estado inmutable hacia afuera, acciones como métodos) se trasladan a todas.

---

## Estado compartido y experiencia de usuario (UX/UI)

| Principio | Qué logra el estado compartido | En el catálogo |
| :--- | :--- | :--- |
| **Coherencia** | Lo mismo se ve igual en todas partes | El corazón del inicio es el del detalle |
| **Confianza** | El usuario no duda de lo que hizo | Marcar y encontrar la favorita en otra pantalla |
| **Visibilidad del estado** | El resumen está a la vista | El `Badge` con el total en la barra superior |
| **Reconocer antes que recordar** | El usuario no tiene que acordarse | Una pantalla con todas sus favoritas |
| **Control y libertad** | Deshacer vale en todas partes | El `SnackBar` de `BotonFavorito` funciona en cualquier pantalla |
| **Rendimiento percibido** | Menos reconstrucciones, menos tirones | `select` en cada corazón |
| **Expectativa de permanencia** | Aún **no se cumple**: al cerrar la app se pierde | Se resuelve en la Clase 13 |

---

## Guía paso a paso

### Paso 1: Preparar el proyecto

Copia el proyecto de la Clase 08 como `clase09_flutter`, sin `build/`, `.dart_tool/` ni `.git`, conservando `.gitignore`. Cambia `name:` en `pubspec.yaml` a `clase09_flutter` (y los imports `package:clase08_flutter/...` de `ejercicios_dart/`).

```bash
cd clase09_flutter
flutter pub add provider
flutter pub get
git init
git add .
git commit -m "chore: copiar base de la clase 08 y agregar provider"
```

### Paso 2: Calentamiento, reproducir el problema

Con la app de la Clase 08, marca una favorita en el inicio, abre su detalle y busca el corazón. No está. Escribe en una frase por qué (cada pantalla tiene su copia o ni siquiera conoce el estado).

### Paso 3: Los proveedores

**`lib/providers/favoritos_provider.dart`**

```dart
import 'package:flutter/foundation.dart';
import '../data/peliculas.dart';
import '../models/pelicula.dart';

class FavoritosProvider extends ChangeNotifier {
  final Set<int> _ids = {};

  bool esFavorita(int id) => _ids.contains(id);

  int get cantidad => _ids.length;

  /// Las favoritas, en el orden del catálogo.
  List<Pelicula> get favoritas =>
      peliculas.where((p) => _ids.contains(p.id)).toList();

  /// Fija el valor. Solo avisa si hubo un cambio real.
  void fijar(int id, bool valor) {
    final cambio = valor ? _ids.add(id) : _ids.remove(id);
    if (cambio) notifyListeners();
  }

  void alternar(int id) => fijar(id, !_ids.contains(id));

  /// Quita todas y devuelve las que había, para poder deshacer.
  Set<int> limpiar() {
    final anteriores = {..._ids};
    if (anteriores.isEmpty) return anteriores;
    _ids.clear();
    notifyListeners();
    return anteriores;
  }

  void restaurar(Set<int> ids) {
    _ids.addAll(ids);
    notifyListeners();
  }
}
```

`Set.add` y `Set.remove` devuelven `true` solo si el conjunto cambió: así `notifyListeners` no se llama en vano.

**`lib/providers/votos_provider.dart`**

```dart
import 'package:flutter/foundation.dart';

class VotosProvider extends ChangeNotifier {
  final Map<int, int> _votos = {};

  int votosDe(int id) => _votos[id] ?? 0;

  int get total => _votos.values.fold(0, (suma, v) => suma + v);

  void sumar(int id) {
    _votos[id] = votosDe(id) + 1;
    notifyListeners();
  }

  void restar(int id) {
    final actual = votosDe(id);
    if (actual == 0) return;              // el límite vive en el modelo
    _votos[id] = actual - 1;
    notifyListeners();
  }
}
```

**Puntos para observar:**

* Ninguno importa `package:flutter/material.dart`: es lógica pura (solo `foundation` por `ChangeNotifier`).
* No hay ningún `Widget`, `BuildContext` ni `SnackBar` aquí: **el modelo no sabe cómo se muestra**.
* `limpiar` devuelve lo que borró para que la interfaz pueda ofrecer "Deshacer".

```bash
git add .
git commit -m "feat: crear proveedores de favoritos y votos"
```

### Paso 4: Widgets reutilizables

**`lib/widgets/boton_favorito.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:provider/provider.dart';
import '../models/pelicula.dart';
import '../providers/favoritos_provider.dart';

class BotonFavorito extends StatelessWidget {
  final Pelicula pelicula;

  const BotonFavorito({super.key, required this.pelicula});

  @override
  Widget build(BuildContext context) {
    final colores = Theme.of(context).colorScheme;

    // Solo se reconstruye si CAMBIA ESTA película
    final esFavorita = context.select<FavoritosProvider, bool>(
      (favoritos) => favoritos.esFavorita(pelicula.id),
    );

    return IconButton(
      tooltip: esFavorita ? 'Quitar de favoritas' : 'Agregar a favoritas',
      isSelected: esFavorita,
      icon: const Icon(Icons.favorite_border),
      selectedIcon: Icon(Icons.favorite, color: colores.primary),
      onPressed: () => _alternar(context, esFavorita),
    );
  }

  void _alternar(BuildContext context, bool eraFavorita) {
    // En una acción se usa read: no escucha, solo ejecuta
    final favoritos = context.read<FavoritosProvider>();
    favoritos.fijar(pelicula.id, !eraFavorita);
    HapticFeedback.selectionClick();

    ScaffoldMessenger.of(context)
      ..hideCurrentSnackBar()
      ..showSnackBar(
        SnackBar(
          content: Text(
            eraFavorita
                ? 'Quitada de favoritas: ${pelicula.titulo}'
                : 'Agregada a favoritas: ${pelicula.titulo}',
          ),
          action: SnackBarAction(
            label: 'Deshacer',
            onPressed: () => favoritos.fijar(pelicula.id, eraFavorita),
          ),
        ),
      );
  }
}
```

**`lib/widgets/control_votos.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import '../models/pelicula.dart';
import '../providers/votos_provider.dart';

class ControlVotos extends StatelessWidget {
  final Pelicula pelicula;

  const ControlVotos({super.key, required this.pelicula});

  @override
  Widget build(BuildContext context) {
    final textos = Theme.of(context).textTheme;
    final votos = context.select<VotosProvider, int>(
      (v) => v.votosDe(pelicula.id),
    );

    return Row(
      mainAxisSize: MainAxisSize.min,
      children: [
        IconButton(
          tooltip: 'Quitar un voto',
          icon: const Icon(Icons.remove),
          onPressed: votos == 0
              ? null
              : () => context.read<VotosProvider>().restar(pelicula.id),
        ),
        Semantics(
          liveRegion: true,
          child: Text(
            '$votos',
            style: textos.titleMedium,
            semanticsLabel: '$votos votos',
          ),
        ),
        IconButton(
          tooltip: 'Agregar un voto',
          icon: const Icon(Icons.add),
          onPressed: () => context.read<VotosProvider>().sumar(pelicula.id),
        ),
      ],
    );
  }
}
```

**`lib/utils/navegacion.dart`** (un único `abrirDetalle` para todas las pantallas)

```dart
import 'package:flutter/material.dart';
import '../models/pelicula.dart';
import '../screens/detalle_screen.dart';

Future<void> abrirDetalle(BuildContext context, Pelicula pelicula) async {
  final mensaje = await Navigator.pushNamed(
    context,
    DetalleScreen.ruta,
    arguments: pelicula,
  );
  if (!context.mounted || mensaje is! String) return;

  ScaffoldMessenger.of(context)
    ..hideCurrentSnackBar()
    ..showSnackBar(SnackBar(content: Text(mensaje)));
}
```

### Paso 5: Registrar los proveedores

En `lib/main.dart`:

```dart
import 'package:provider/provider.dart';
import 'providers/favoritos_provider.dart';
import 'providers/votos_provider.dart';
// ... los imports que ya tenías

void main() {
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => FavoritosProvider()),
        ChangeNotifierProvider(create: (_) => VotosProvider()),
      ],
      child: const MyApp(),
    ),
  );
}
```

También agrega la ruta de la pantalla del Paso 8: `FavoritosScreen.ruta: (context) => const FavoritosScreen(),`.

```bash
git add .
git commit -m "feat: registrar proveedores y widgets reutilizables"
```

### Paso 6: Adelgazar `HomeScreen`

`HomeScreen` sigue siendo `StatefulWidget` (conserva `_vista` y `_soloFavoritas`), pero **pierde** todo el estado compartido.

**Elimina del `State`:** los campos `_favoritas` y `_votos`, y los métodos `_fijarFavorita`, `_alternarFavorita`, `_cambiarVotos`, `_construirBotonFavorito`, `_construirVotos` y `_abrirDetalle`. Quita el import de `package:flutter/services.dart` si ya no se usa.

**Agrega los imports:**

```dart
import 'package:provider/provider.dart';
import '../providers/favoritos_provider.dart';
import '../utils/navegacion.dart';
import '../widgets/boton_favorito.dart';
import '../widgets/control_votos.dart';
import 'favoritos_screen.dart';
```

**Cambios:**

a. **`visibles`**, en `_construirContenido`:

```dart
final favoritos = context.watch<FavoritosProvider>();
final visibles = _soloFavoritas ? favoritos.favoritas : peliculas;
```

b. **`FilterChip`**, en `_construirControles` (el contador viene del proveedor):

```dart
FilterChip(
  label: Text(
    'Favoritas (${context.select<FavoritosProvider, int>((f) => f.cantidad)})',
  ),
  selected: _soloFavoritas,
  onSelected: (valor) => setState(() => _soloFavoritas = valor),
),
```

c. **Fila de acciones** al final de `_construirTarjeta`:

```dart
Row(
  children: [
    BotonFavorito(pelicula: pelicula),
    const Spacer(),
    ControlVotos(pelicula: pelicula),
  ],
),
```

d. **Vista compacta:** sustituye `_construirBotonFavorito(context, pelicula)` por `BotonFavorito(pelicula: pelicula)`.

e. **Toques que abren el detalle** (tarjeta, compacta y "Ver ahora"): usa `abrirDetalle(context, pelicula)`.

f. **`AppBar`**: acceso a la pantalla de favoritas con contador, usando `Consumer`:

```dart
actions: [
  Consumer<FavoritosProvider>(
    builder: (context, favoritos, child) => IconButton(
      tooltip: 'Favoritas (${favoritos.cantidad})',
      icon: Badge.count(
        count: favoritos.cantidad,
        isLabelVisible: favoritos.cantidad > 0,
        child: child!,
      ),
      onPressed: () => Navigator.pushNamed(context, FavoritosScreen.ruta),
    ),
    child: const Icon(Icons.favorite_border),
  ),
  // ... los íconos de buscar y "Acerca de" que ya tenías
],
```

### Paso 7: Detalle y resultados

**Detalle** (`detalle_screen.dart`): importa `boton_favorito.dart` y `control_votos.dart`, y

```dart
appBar: AppBar(
  title: Text(dato.titulo),
  actions: [BotonFavorito(pelicula: dato)],
),
```

En `_informacion`, después de la fila de la calificación:

```dart
const SizedBox(height: Espacio.s),
Row(
  children: [
    Text('Votos', style: textos.bodyMedium),
    const SizedBox(width: Espacio.s),
    ControlVotos(pelicula: p),
  ],
),
```

**Resultados** (`resultados_screen.dart`): importa `boton_favorito.dart` y `utils/navegacion.dart`, borra su `_abrirDetalle`, y en `_construirFila`:

```dart
trailing: BotonFavorito(pelicula: p),
onTap: () => abrirDetalle(context, p),
```

Haz *hot restart*, marca una favorita en el inicio, abre el detalle: el corazón ya aparece relleno.

```bash
git add .
git commit -m "feat: compartir favoritos y votos entre inicio, detalle y resultados"
```

### Paso 8: Pantalla de favoritas

**`lib/screens/favoritos_screen.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import '../layout/pagina.dart';
import '../models/pelicula.dart';
import '../providers/favoritos_provider.dart';
import '../theme/espaciado.dart';
import '../utils/navegacion.dart';
import '../widgets/boton_favorito.dart';

class FavoritosScreen extends StatelessWidget {
  static const String ruta = '/favoritas';

  const FavoritosScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final lista = context.watch<FavoritosProvider>().favoritas;

    return Scaffold(
      appBar: AppBar(
        title: Text('Favoritas (${lista.length})'),
        actions: [
          if (lista.isNotEmpty)
            IconButton(
              tooltip: 'Quitar todas',
              icon: const Icon(Icons.delete_sweep_outlined),
              onPressed: () => _quitarTodas(context),
            ),
        ],
      ),
      body: Pagina(
        builder: (context, rejilla) {
          if (lista.isEmpty) return _construirVacio(context);

          return Wrap(
            spacing: rejilla.medianil,
            runSpacing: rejilla.medianil,
            children: [
              for (final pelicula in lista)
                SizedBox(
                  width: rejilla.ancho(4),
                  child: _construirFila(context, pelicula),
                ),
            ],
          );
        },
      ),
    );
  }

  void _quitarTodas(BuildContext context) {
    final favoritos = context.read<FavoritosProvider>();
    final anteriores = favoritos.limpiar();

    ScaffoldMessenger.of(context)
      ..hideCurrentSnackBar()
      ..showSnackBar(
        SnackBar(
          content: Text('Se quitaron ${anteriores.length} favoritas'),
          action: SnackBarAction(
            label: 'Deshacer',
            onPressed: () => favoritos.restaurar(anteriores),
          ),
        ),
      );
  }

  Widget _construirVacio(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: Espacio.xl),
      child: Column(
        children: [
          const Icon(Icons.favorite_border, size: 64),
          const SizedBox(height: Espacio.m),
          const Text(
            'Aún no tienes favoritas. Toca el corazón de una película para guardarla aquí.',
            textAlign: TextAlign.center,
          ),
          const SizedBox(height: Espacio.m),
          OutlinedButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('Explorar el catálogo'),
          ),
        ],
      ),
    );
  }

  Widget _construirFila(BuildContext context, Pelicula p) {
    return Card(
      clipBehavior: Clip.antiAlias,
      child: ListTile(
        leading: Image.asset(p.imagen, width: 40, height: 56, fit: BoxFit.cover),
        title: Text(p.titulo),
        subtitle: Text('${p.genero} · ${p.anio}'),
        trailing: BotonFavorito(pelicula: p),
        onTap: () => abrirDetalle(context, p),
      ),
    );
  }
}
```

```bash
git add .
git commit -m "feat: agregar pantalla de favoritas con deshacer"
```

### Paso 9: Probar la coherencia

| Prueba | Resultado esperado |
| :--- | :--- |
| Marcar favorita en el inicio y abrir su detalle | Corazón relleno |
| Quitarla desde el detalle y volver | El inicio ya la muestra sin favorita |
| El `Badge` de la barra superior | Cambia en cada acción, en todas las pantallas |
| Marcar favorita desde resultados de búsqueda | Aparece en inicio y en la pantalla de favoritas |
| Quitar una favorita desde la pantalla de favoritas | Desaparece de la lista; "Deshacer" la devuelve |
| "Quitar todas" y "Deshacer" | Se recuperan todas |
| Votar en el detalle | El contador de la tarjeta coincide |
| Filtro "Favoritas" con cero | Estado vacío con botón "Ver todas" |
| Cerrar y abrir la app | **Todo se pierde** (Clase 13) |

### Paso 10: Medir quién se reconstruye

Para el análisis que pide la entrega, agrega **temporalmente** en `main`:

```dart
import 'package:flutter/widgets.dart' show debugPrintRebuildDirtyWidgets;

void main() {
  debugPrintRebuildDirtyWidgets = true;   // imprime cada widget que se reconstruye
  runApp(...);
}
```

Marca una favorita y revisa la consola. Compara qué se reconstruye con `select` en `BotonFavorito` y qué pasaría si lo cambiaras por `watch`. Anota la diferencia en el README y **quita la línea** antes de entregar. (En Android Studio, la ventana *Flutter Performance* también permite observar las reconstrucciones.)

### Paso 11: Documentar y subir

Agrega al `README.md` del proyecto las capturas y estas secciones:

```markdown
## Proveedores
MultiProvider (sobre MaterialApp)
├── FavoritosProvider  → escuchan: BotonFavorito (select), Badge (Consumer),
│                         FavoritosScreen (watch), HomeScreen (watch, select)
└── VotosProvider      → escuchan: ControlVotos (select)

## ¿Estado compartido o local?
| Estado | Dónde | Justificación |
| :--- | :--- | :--- |
| Favoritos | FavoritosProvider | Lo ven 4 pantallas |
| Vista de la lista | HomeScreen | Solo afecta a esa pantalla |

## watch, read y select usados
| Archivo | Llamada | Por qué |
| :--- | :--- | :--- |
| boton_favorito.dart | context.select | Solo importa si esta película es favorita |
| boton_favorito.dart | context.read | Es una acción, no necesita escuchar |

## Límites
- Los favoritos se pierden al cerrar la app (Clase 13).
```

```bash
git add .
git commit -m "docs: agregar arbol de proveedores, decisiones y capturas"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

---

## Ejemplo y otras alternativas

### Ejemplo de referencia (CineMóvil)

* **Fuente única:** `FavoritosProvider` y `VotosProvider` sobre `MaterialApp`.
* **Cuatro pantallas coherentes:** inicio, detalle, resultados y favoritas.
* **Pistas visuales globales:** `Badge` con el total y corazón relleno en todas partes.
* **Estado local que se queda:** vista y filtro del inicio.

### Otras alternativas técnicas

1. **`Selector<T, R>`:** la versión en widget de `context.select`.
2. **`ProxyProvider` y `ChangeNotifierProxyProvider`:** un proveedor que depende de otro (por ejemplo, un servicio que usa el usuario de la sesión).
3. **`ListenableBuilder`:** escucha cualquier `ChangeNotifier` sin paquetes; sirve cuando el objeto se pasa por parámetro.
4. **`InheritedNotifier`:** el mecanismo de Flutter sobre el que se apoyan estas soluciones.
5. **Riverpod:** reescribir `FavoritosProvider` como `Notifier` y comparar el código es un buen proyecto de ampliación.
6. **Pruebas del modelo:** al no depender de widgets, `FavoritosProvider` se prueba en pocas líneas.

```dart
// test/favoritos_provider_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:clase09_flutter/providers/favoritos_provider.dart';

void main() {
  test('alternar agrega y quita, y notifica solo ante cambios', () {
    final favoritos = FavoritosProvider();
    var avisos = 0;
    favoritos.addListener(() => avisos++);

    favoritos.alternar(1);
    expect(favoritos.esFavorita(1), isTrue);

    favoritos.fijar(1, true);          // ya era favorita: no avisa
    expect(avisos, 1);

    favoritos.alternar(1);
    expect(favoritos.esFavorita(1), isFalse);
    expect(avisos, 2);
  });
}
```

### Retos opcionales

1. Ejecuta la prueba anterior con `flutter test` y agrega una para `limpiar` y `restaurar`.
2. Agrega a `VotosProvider` un `mejorVotada` y muéstrala en el inicio con `select`.
3. Mueve `_vista` a un `VistaProvider` y razona si fue buena idea según la tabla de decisiones.
4. Reemplaza el `Badge` por un `ListenableBuilder` sobre `FavoritosProvider`, sin usar el paquete.
5. Comparte una favorita con otra pantalla sin usar el proveedor (por parámetros) y cuenta cuántos archivos hubo que tocar.

---

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

- [ ] Dos `ChangeNotifier` en `lib/providers/`, sin imports de `material.dart`.
- [ ] `MultiProvider` por encima de `MaterialApp`.
- [ ] Favoritos y votos coherentes en inicio, detalle, resultados y favoritas.
- [ ] `Badge` actualizado; pantalla de favoritas con vacío y "Deshacer".
- [ ] `BotonFavorito` y `ControlVotos` reutilizados; sin código duplicado de la Clase 08.
- [ ] `watch` en `build`, `read` en acciones, `select` o `Consumer` justificados.
- [ ] `debugPrintRebuildDirtyWidgets` eliminado.
- [ ] Tres capturas, árbol de proveedores, tablas y mínimo 3 commits.

### Errores frecuentes

* **`Error: Could not find the correct Provider<FavoritosProvider> above this ... Widget`:** el proveedor no está por encima del widget que lo lee. Muévelo a `main`, sobre `MaterialApp`. Tras agregar un proveedor, haz *hot restart*.
* **`Tried to listen to a value exposed with provider, from outside of the widget tree`:** usaste `watch` (o `select`) dentro de un callback o de `initState`. Ahí usa `read`.
* **`setState() or markNeedsBuild() called during build`:** llamaste a un método que hace `notifyListeners()` dentro de `build` o de `initState`. Muévelo a una acción del usuario o, si es indispensable, a `WidgetsBinding.instance.addPostFrameCallback`.
* **Cambia el dato y la pantalla no:** falta `notifyListeners()`, o leíste con `read` en vez de `watch` o `select`.
* **Toda la pantalla se reconstruye al marcar un corazón:** hay un `watch` en un widget grande. Baja la escucha al widget más pequeño que la necesita (`select`, `Consumer`).
* **El estado vuelve a cero sin motivo:** el proveedor se crea en un lugar que se reconstruye, o usas `.value` con un objeto nuevo en cada `build`.
* **`Target of URI doesn't exist: 'package:provider/provider.dart'`:** falta `flutter pub add provider` y `flutter pub get`.
* **`The method 'watch' isn't defined for the type 'BuildContext'`:** falta `import 'package:provider/provider.dart';`.
* **Los cambios del proveedor no se ven tras editar la clase:** *hot reload* no recrea el modelo. Haz *hot restart* (`R`).
* **El `Set` cambia sin avisar:** expusiste la colección interna. Devuelve copias o métodos, no el `Set` original.
* **`Consumer` sin tipo:** escribe siempre el genérico: `Consumer<FavoritosProvider>`.