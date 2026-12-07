# Clase 09: Estado Compartido con Provider, `ChangeNotifier`, `watch`, `read` y `select`

En esta clase el estado que necesitan varias pantallas se centraliza con `Provider` y `ChangeNotifier`. Favoritos y votos se sincronizan entre catálogo, detalle y búsqueda, mientras se eligen suscripciones que eviten reconstrucciones innecesarias.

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

Superar la frontera arquitectónica de la Clase 08: los datos de jugadores, turnos y puntuación no pueden vivir únicamente dentro de una pantalla si varias rutas necesitan leerlos o modificarlos. En esta sesión se trasladan a una **única fuente de verdad** (`ChangeNotifier`) accesible mediante `Provider`.

Se trabajan `ChangeNotifier`, `notifyListeners`, `ChangeNotifierProvider`, `MultiProvider`, `Consumer`, `context.watch`, `context.read` y `context.select`, estableciendo criterios claros de **Clean Code** (separar el estado de dominio de la interfaz y encapsular colecciones mutables), **UX/UI** (coherencia total entre lista, detalle, búsqueda y pantalla de favoritas) y **Evaluación de app** (medición de reconstrucciones innecesarias y pruebas unitarias sobre proveedores).

### Cambio pedagógico

La práctica debe resolver una sincronización observable. Además del catálogo, se puede usar el juego social para mantener el turno actual, el marcador y los participantes iguales en configuración, ronda activa y resultado. El estado compartido existe solo cuando varias pantallas necesitan la misma fuente de verdad.

### Ejercicio asignado: Panel compartido de equipo

Esta clase empieza desde cero con `flutter create panel_equipo`. Gestiona tareas o puntos compartidos entre un panel, el detalle de una tarea y el resumen del equipo. Usa `Provider` y una única fuente de verdad; no reutilices el proyecto de hábitos.

> **Requisito técnico:** Flutter 3.35 o superior y el paquete `provider` (`flutter pub add provider` instala la versión compatible más reciente de la serie 6.1+).

---

## Tarea

### De la Lista al Detalle

Crea desde cero un proyecto llamado `panel_equipo`. El estado de tareas o puntos debe residir en proveedores centrales y mantenerse sincronizado entre el panel, el detalle y el resumen, sin continuar el proyecto de hábitos.

### Requisitos obligatorios del entregable

1. **Proveedores desacoplados (`lib/providers/`):** Implementar `EquipoProvider` y `TurnoProvider` o una separación equivalente, extendiendo `ChangeNotifier`, sin importar widgets y llamando a `notifyListeners()` solo ante cambios reales.
2. **Inyección en la raíz:** Registrar los proveedores con `MultiProvider` por encima de `MaterialApp` y conservar cobertura sobre todas las rutas.
3. **Coherencia entre pantallas:** Sincronizar jugadores, turno actual y puntuación en al menos tres pantallas: configuración, ronda activa y resumen.
4. **Estado local y compartido:** Mantener filtros o selección visual como estado local; documentar por qué jugadores, turnos y puntuaciones viven en providers.
5. **Uso preciso del contexto:** Usar `context.watch` dentro de `build`, `context.read` en acciones y al menos `context.select` o `Consumer` para acotar reconstrucciones.
6. **Gamificación verificable:** Definir al menos dos reglas medibles, como puntos y racha o progreso por ronda, y mostrar el efecto de una acción.
7. **Git y evidencias:** Mínimo 3 commits semánticos, capturas de las tres pantallas y documentación del diagrama de providers, decisiones y reconstrucciones.

> **Alcance de la sesión:** El cambio de vista (`detallada`/`compacta`) y el filtro temporal *"Favoritas"* **permanecen como estado local** en `HomeScreen`, ya que solo afectan la presentación de esa pantalla. La persistencia en almacenamiento local corresponde a la **Clase 13**.

---

## Fundamentos UX/UI

El estado compartido evita que la misma acción tenga resultados distintos según la pantalla:

- **Consistencia:** favoritos y votos deben coincidir en inicio, detalle, búsqueda y la vista de favoritas.
- **Feedback y reversibilidad:** confirma cambios y ofrece deshacer cuando sea posible.
- **Rendimiento percibido:** suscribe cada componente solo a los datos que necesita para reducir reconstrucciones innecesarias.
- **Responsabilidad clara:** decide qué estado debe persistir entre pantallas y qué estado es temporal de una sola vista.
- **Evaluación:** prueba el flujo entre rutas y comunica estados vacíos, actualizaciones y fallos de forma comprensible.

### Gamificación

En un juego o actividad por equipos, el estado compartido representa reglas visibles:

- **turnos:** indican quién actúa y en qué momento;
- **puntos y rachas:** hacen explícitos el progreso y el esfuerzo;
- **progreso:** explica qué falta para completar una ronda o alcanzar una meta;
- **feedback inmediato:** confirma una acción sin relegar el resultado a una pantalla invisible;
- **recuperación:** permite deshacer o pasar sin confundir el turno o penalizar de forma ambigua.

El estado compartido no debe decorar con insignias: cada elemento debe corresponder a una regla, una acción y una consecuencia comprensible.

### Gamificación en e-learning

En e-learning, los mismos principios pueden representar aprendizaje:

- puntos o estrellas por completar ejercicios;
- progreso de módulos o unidades;
- rachas de práctica;
- insignias obtenidas tras cumplir criterios definidos;
- niveles que desbloquean contenido solo cuando la condición es verificable.

La gamificación debe apoyar comprensión y motivación. Evita puntuaciones arbitrarias, presión excesiva, datos sociales sensibles y mecánicas que castigan el error. Ofrece siempre una vía para revisar, continuar o recuperarse.

### Estado local frente a estado compartido

| Estado | Dónde vive | Ejemplo |
|---|---|---|
| **Local** | Dentro de una pantalla o widget | Filtro temporal, texto de búsqueda, vista compacta o carta mostrada |
| **Compartido** | En `ChangeNotifier`/`Provider` | Jugadores, turno actual, puntuación, progreso y selección consultada desde varias rutas |

Usa estado local cuando el dato solo afecta una vista. Usa estado compartido cuando varias pantallas necesitan leer o modificar la misma información. La persistencia es una decisión posterior: compartir en memoria no significa guardar en SQLite.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Proveedores y Clean Code** | Dos `ChangeNotifier` puros (sin widgets), API expresiva, encapsulan jugadores/puntuaciones y notifican solo ante cambios reales. | Funcionan, pero notifican siempre o exponen colecciones mutables. | Un proveedor monolítico mezcla reglas con `BuildContext` o widgets. | No implementa `Provider`. | **/ 1.0** |
| **2. Arquitectura e integración** | `MultiProvider` sobre `MaterialApp`; configuración, ronda y resumen usan una fuente coherente para jugadores, turno y puntos. | Sincroniza solo dos pantallas o ubica el proveedor de forma incorrecta. | Persisten copias locales desincronizadas del estado. | La app lanza excepciones de `ProviderNotFound`. | **/ 1.0** |
| **3. Rendimiento (`watch`, `read`, `select`)** | Uso estricto según contexto, reconstrucciones acotadas con `select`/`Consumer` y evidencia medida en el README. | Funciona, pero abusa de `watch` reconstruyendo listas completas o usa `watch` en callbacks. | Excepciones en ejecución por escucha fuera del árbol de widgets. | No justifica ni optimiza lecturas. | **/ 1.0** |
| **4. UX/UI, gamificación y componentes** | Turnos, puntos y progreso se muestran sin ambigüedad, con feedback y reglas medibles; los componentes reutilizables mantienen coherencia. | Falta una métrica, estado de recuperación o componente reutilizable. | Marcador desincronizado o reglas que el usuario no puede comprender. | No implementa una experiencia gamificada jugable. | **/ 1.0** |
| **5. Evaluación, Git y evidencias** | $\ge 3$ commits, 3 capturas, diagrama de providers, tabla estado local/compartido y análisis de reconstrucción. | Commits genéricos o falta una evidencia documental/captura. | Subida manual sin historial Git, incluye `build/` o repositorio privado. | No entrega enlace. | **/ 1.0** |

---

## Dinámica de clase

### "El Mapa de tu App"

* **Duración sugerida:** 120 minutos
* **Modalidad:** Demostración guiada + refactorización incremental + auditoría de rendimiento en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento — El costo del *prop drilling* (15 min)**
   * Se reproduce el fallo de la Clase 08 (marcar favorita en inicio y abrir detalle) y se traza en **el mapa de la app** cuántos constructores habría que modificar para propagar el dato manualmente entre rutas.
2. **Bloque 2: Arquitectura de fuente única de verdad (25 min)**
   * Del patrón Observador e `InheritedWidget` a `ChangeNotifier` y `Provider`. Criterios de separación entre estado de aplicación y estado efímero de pantalla.
3. **Bloque 3: Laboratorio guiado — `FavoritosProvider` y `BotonFavorito` (30 min)**
   * Creación del primer proveedor puro, encapsulación del `Set<int>` y extracción del primer widget reutilizable con `context.select`.
4. **Bloque 4: Reto práctico — `VotosProvider`, integración en 4 pantallas y `FavoritosScreen` (30 min)**
   * *Checkpoint en aula:* marcar una favorita en resultados de búsqueda y verificar en vivo su sincronización en el `Badge`, inicio, detalle y pantalla de favoritas.
5. **Bloque 5: Evaluación de reconstrucciones (`watch`, `read`, `select`) (15 min)**
   * Activación temporal de `debugPrintRebuildDirtyWidgets` para comparar el impacto de `watch` frente a `select`.
6. **Bloque 6: Análisis estático, Git y cierre (5 min)**
   * Verificación con `flutter analyze`, limpieza de flags de depuración y commits semánticos.

---

## Fundamentos teóricos

### 1. El problema: estado transversal entre rutas

En la Clase 08 elevamos el estado al ancestro común (`HomeScreen`). Esa estrategia funciona dentro de una misma pantalla, pero `DetalleScreen`, `ResultadosScreen` y `FavoritosScreen` son **rutas independientes** gestionadas por `Navigator`:

* **Ruido (*prop drilling*):** Pasar parámetros a través de widgets intermedios que no los necesitan.
* **Fragilidad:** Añadir una nueva pantalla obliga a alterar firmas de constructores en toda la cadena.
* **Inconsistencia UX:** Mantener copias locales provoca que una película aparezca como favorita en una vista y no en otra.

La solución arquitectónica es una **única fuente de verdad** (*Single Source of Truth*): el estado vive fuera del árbol de pantallas y notifica automáticamente a quienes lo observan.

```text
Antes (Clase 08: estado fragmentado)      Ahora (Clase 09: fuente única de verdad)

HomeScreen  ──► estado local              FavoritosProvider (ChangeNotifier)
Detalle     ──► ✗ sin acceso                  ▲        ▲          ▲          ▲
Resultados  ──► ✗ sin acceso               Inicio   Detalle   Resultados  Favoritas
```

### 2. Anatomía de `Provider` sobre `InheritedWidget`

`provider` simplifica `InheritedWidget` (el mismo mecanismo interno detrás de `Theme.of(context)` y `MediaQuery.of(context)`), encargándose además del ciclo de vida (`create` y `dispose`) de nuestros modelos observables:

| Pieza | Responsabilidad | Implementación en Flutter |
| :--- | :--- | :--- |
| **Modelo observable** | Encapsula el estado y las reglas de negocio; emite avisos al mutar | `class FavoritosProvider extends ChangeNotifier` |
| **Proveedor** | Instancia el modelo, lo expone al subárbol y lo libera al desmontarse | `ChangeNotifierProvider(create: (_) => FavoritosProvider())` |
| **Consumidor** | Lee o escucha cambios del modelo desde cualquier descendiente | `context.watch<T>()`, `context.select<T, R>()`, `Consumer<T>` |

```text
acción del usuario ─► método del Provider ─► mutación controlada ─► notifyListeners()
        ▲                                                                   │
        └───────── se reconstruyen SOLO los widgets suscritos ◄─────────────┘
```

### 3. Reglas de diseño para `ChangeNotifier` (Clean Code)

```dart
class ContadorProvider extends ChangeNotifier {
  int _valor = 0;

  int get valor => _valor; // Exposición de solo lectura

  void sumar() {
    _valor++;
    notifyListeners(); // Notifica a los oyentes activos
  }
}
```

1. **Estado privado, mutaciones explícitas:** Nunca expongas colecciones mutables (`Set`, `Map`, `List`) directamente mediante un getter; entrega vistas derivadas (`List.unmodifiable` o `.toList()`) y métodos con intención clara (`fijar`, `alternar`, `limpiar`).
2. **Notificación condicional:** Invoca `notifyListeners()` solo cuando el estado realmente cambie; evitar notificaciones redundantes ahorra reconstrucciones innecesarias.
3. **Cero dependencias de UI:** Un `ChangeNotifier` no debe importar `material.dart` ni recibir `BuildContext` o mostrar `SnackBar`. Así permanece desacoplado y 100 % verificable con pruebas unitarias.

### 4. Ubicación estratégica en el árbol de widgets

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

* **Siempre por encima de `MaterialApp`:** Las pantallas abiertas con `Navigator.pushNamed` son hijas del `Navigator` interno de `MaterialApp`, no de `HomeScreen`. Colocar un proveedor dentro de `HomeScreen` deja sin acceso a las rutas hermanas.
* **Carga perezosa y limpieza automática:** `create` se ejecuta la primera vez que un widget solicita el proveedor, y `Provider` llama automáticamente a `dispose()` cuando sale del árbol.
* **Nunca instancies dentro de `build`:** Crear el modelo dentro de `build` reinicia el estado en cada redibujo.

### 5. Estrategias de lectura: `watch`, `read`, `select` y `Consumer`

| Método / Widget | ¿Se suscribe a cambios? | Dónde debe usarse | Caso de uso en el catálogo |
| :--- | :---: | :--- | :--- |
| `context.watch<T>()` | **Sí** (todo el modelo) | Dentro de `build` | `FavoritosScreen` que renderiza toda la lista de favoritas |
| `context.read<T>()` | **No** (lectura puntual) | Callbacks (`onPressed`), `initState` | Ejecutar `favoritos.alternar(id)` al tocar el botón |
| `context.select<T, R>(fn)` | **Sí** (solo si cambia `R`) | Dentro de `build` | `BotonFavorito` observando únicamente el `bool` de su película |
| `Consumer<T>` | **Sí** (acotado al `builder`) | Dentro de `build` para aislar subárboles | `Badge` en el `AppBar` reutilizando el `Icon` estático vía `child` |

> **Impacto real en rendimiento:** Con 6 películas la diferencia es imperceptible; con 600 tarjetas en scroll, usar `context.watch` dentro de cada `BotonFavorito` reconstruiría los 600 botones al marcar una sola película. Con `context.select`, Flutter reconstruye **únicamente** el botón cuyo `bool` cambió.

### 6. Frontera entre estado compartido y estado local

| Pregunta guía | Si la respuesta es **SÍ** | Si la respuesta es **NO** |
| :--- | :--- | :--- |
| ¿Lo leen o modifican **dos o más pantallas**? | `Provider` (compartido) | Evaluar alcance local |
| ¿Debe **persistir** al navegar entre rutas? | `Provider` (compartido) | Estado efímero en `State` |
| ¿Es un ajuste visual temporal de **una sola vista**? | — | `StatefulWidget` + `setState` |

| Dato en CineMóvil | Ubicación correcta | Justificación arquitectónica |
| :--- | :--- | :--- |
| Conjunto de películas favoritas | `FavoritosProvider` | Se lee y modifica en 4 pantallas y en el `Badge` global |
| Conteo de votos por película | `VotosProvider` | Sincronizado entre tarjeta de inicio y pantalla de detalle |
| Modo de vista (`detallada` / `compacta`) | `HomeScreen` (`setState`) | Preferencia de presentación exclusiva del inicio |
| Filtro activo *"Solo favoritas"* | `HomeScreen` (`setState`) | Filtro temporal de la vista principal |
| Controladores de texto (`TextEditingController`) | Pantalla del formulario | Ciclo de vida ligado al montaje/desmontaje local |

### 7. Conexión con UX/UI y panorama técnico

* **Coherencia y confianza:** El usuario percibe un sistema íntegro cuando marcar una película en el inicio se refleja de inmediato en el detalle, los resultados y el contador `Badge` superior.
* **Control y libertad:** El `SnackBar` con *"Deshacer"* funciona de manera uniforme desde cualquier pantalla gracias a que `BotonFavorito` encapsula tanto la interacción como su reversión.
* **Evolución del ecosistema:** Los principios de fuente única de verdad e inmutabilidad aprendidos aquí se trasladan directamente a **Riverpod** (proveedores independientes de `BuildContext` y seguros en tiempo de compilación) y **Bloc/Cubit** (flujos explícitos de eventos y estados).

---

## Guía paso a paso

### Paso 1: Preparar el proyecto e instalar `provider`

Crea desde cero el proyecto asignado. No copies carpetas ni código de clases anteriores.

```bash
flutter create panel_equipo
cd panel_equipo
flutter pub add provider
flutter pub get
git init
git add .
git commit -m "chore: iniciar proyecto desde base de clase 08 e instalar provider"
```

### Paso 2: Reproducir el problema de sincronización

Ejecuta la aplicación heredada de la Clase 08, marca una película como favorita en `HomeScreen` y navega a `DetalleScreen`. Comprueba que el estado no se refleja en el detalle y registra en tus notas por qué las rutas hermanas no comparten el `State` de `HomeScreen`.

### Paso 3: Crear los proveedores (`lib/providers/`)

Crea `lib/providers/favoritos_provider.dart`:

```dart
import 'package:flutter/foundation.dart';
import '../data/peliculas.dart';
import '../models/pelicula.dart';

class FavoritosProvider extends ChangeNotifier {
  final Set<int> _ids = {};

  bool esFavorita(int id) => _ids.contains(id);

  int get cantidad => _ids.length;

  /// Devuelve las películas favoritas respetando el orden del catálogo.
  List<Pelicula> get favoritas =>
      peliculas.where((p) => _ids.contains(p.id)).toList();

  /// Establece el estado de favorito y notifica solo si hubo cambio real.
  void fijar(int id, bool valor) {
    final huboCambio = valor ? _ids.add(id) : _ids.remove(id);
    if (huboCambio) notifyListeners();
  }

  void alternar(int id) => fijar(id, !_ids.contains(id));

  /// Elimina todas las favoritas y retorna una copia previa para permitir "Deshacer".
  Set<int> limpiar() {
    final anteriores = {..._ids};
    if (anteriores.isEmpty) return anteriores;
    _ids.clear();
    notifyListeners();
    return anteriores;
  }

  void restaurar(Set<int> ids) {
    if (ids.isEmpty) return;
    _ids.addAll(ids);
    notifyListeners();
  }
}
```

Crea `lib/providers/votos_provider.dart`:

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
    if (actual == 0) return; // Regla de dominio encapsulada en el proveedor
    _votos[id] = actual - 1;
    notifyListeners();
  }
}
```

Registra los proveedores en Git:

```bash
git add .
git commit -m "feat: implementar FavoritosProvider y VotosProvider"
```

### Paso 4: Extraer widgets y utilidades reutilizables

Crea `lib/widgets/boton_favorito.dart`:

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

    // Solo se reconstruye si cambia el estado booleano de ESTA película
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
    // En callbacks se usa read: ejecuta acción sin suscribirse a cambios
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

Crea `lib/widgets/control_votos.dart`:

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

Centraliza la navegación al detalle en `lib/utils/navegacion.dart`:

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

### Paso 5: Registrar `MultiProvider` en `lib/main.dart`

Envuelve `MyApp` con `MultiProvider` en `lib/main.dart` y declara la ruta hacia `FavoritosScreen`:

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'providers/favoritos_provider.dart';
import 'providers/votos_provider.dart';
import 'screens/favoritos_screen.dart';
// Conserva tus imports existentes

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

Registra este hito:

```bash
git add .
git commit -m "feat: registrar MultiProvider y componentes reutilizables"
```

### Paso 6: Refactorizar `HomeScreen` (adelgazar el estado local)

En `lib/screens/home_screen.dart`, conserva `_vista` y `_soloFavoritas` como estado local de pantalla, pero **elimina** `_favoritas`, `_votos`, `_fijarFavorita`, `_alternarFavorita`, `_cambiarVotos`, `_construirBotonFavorito`, `_construirVotos` y el `_abrirDetalle` duplicado.

1. **Lista visible en `_construirContenido`:**
   ```dart
   final favoritos = context.watch<FavoritosProvider>();
   final visibles = _soloFavoritas ? favoritos.favoritas : peliculas;
   ```

2. **`FilterChip` con selector granular en `_construirControles`:**
   ```dart
   FilterChip(
     label: Text(
       'Favoritas (${context.select<FavoritosProvider, int>((f) => f.cantidad)})',
     ),
     selected: _soloFavoritas,
     onSelected: (valor) => setState(() => _soloFavoritas = valor),
   ),
   ```

3. **Acciones en tarjeta detallada y compacta:**
   * En `_construirTarjeta`, reemplaza los botones antiguos por `BotonFavorito(pelicula: pelicula)` y `ControlVotos(pelicula: pelicula)`.
   * En `_construirCompacta`, reemplaza el botón de corazón por `BotonFavorito(pelicula: pelicula)`.
   * En los eventos `onTap`, invoca `abrirDetalle(context, pelicula)`.

4. **Acceso directo con `Badge` en el `AppBar` usando `Consumer`:**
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
     // Conserva las acciones de búsqueda y "Acerca de"
   ],
   ```

### Paso 7: Conectar `DetalleScreen` y `ResultadosScreen`

* **En `lib/screens/detalle_screen.dart`:**
  * Añade `actions: [BotonFavorito(pelicula: dato)]` en el `AppBar`.
  * En la sección de información, incorpora `ControlVotos(pelicula: p)` junto a su etiqueta `"Votos"`.
* **En `lib/screens/resultados_screen.dart`:**
  * Elimina su método local `_abrirDetalle`.
  * En cada `ListTile`, asigna `trailing: BotonFavorito(pelicula: p)` y `onTap: () => abrirDetalle(context, p)`.

### Paso 8: Crear `FavoritosScreen` (`lib/screens/favoritos_screen.dart`)

Implementa la vista dedicada a las películas favoritas con vaciado masivo reversible:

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

Registra la integración completa en Git:

```bash
git add .
git commit -m "feat: sincronizar estado entre pantallas y crear FavoritosScreen"
```

### Paso 9: Protocolo de evaluación de coherencia y reconstrucciones

1. **Matriz de coherencia entre pantallas:**

| Escenario de prueba | Resultado esperado | Eje evaluado |
| :--- | :--- | :--- |
| Marcar favorita en `HomeScreen` y abrir `DetalleScreen` | El corazón del `AppBar` aparece relleno | UX/UI (coherencia entre rutas) |
| Desmarcar en `DetalleScreen` y regresar a `HomeScreen` | La tarjeta y el `Badge` se actualizan de inmediato | Flutter (fuente única de verdad) |
| Marcar favorita en `ResultadosScreen` | Se refleja en `FavoritosScreen` y en el `Badge` | Flutter (cobertura `MultiProvider`) |
| Usar *"Quitar todas"* y pulsar *"Deshacer"* | Se restauran exactamente las favoritas previas | UX/UI (control y libertad) |
| Incrementar votos en `DetalleScreen` | La tarjeta en `HomeScreen` muestra el mismo total | Clean Code (`ControlVotos` único) |
| Cerrar completamente la app y volver a abrir | El estado se reinicia (sin persistencia aún) | Evaluación (alcance arquitectónico) |

2. **Auditoría de reconstrucciones (`debugPrintRebuildDirtyWidgets`):**
   Activa **temporalmente** en `lib/main.dart` la bandera de diagnóstico para observar qué widgets se redibujan al tocar un corazón:

   ```dart
   import 'package:flutter/widgets.dart' show debugPrintRebuildDirtyWidgets;

   void main() {
     debugPrintRebuildDirtyWidgets = true;
     runApp(...);
   }
   ```

   Registra en tu `README.md` qué widgets se reconstruyen gracias a `context.select` y `Consumer`, y **elimina esa línea** antes de hacer el commit final.

### Paso 10: Documentar evidencias y subir a GitHub

Guarda las capturas `docs/favorito-inicio.png`, `docs/favorito-detalle.png` y `docs/pantalla-favoritas.png`, ejecuta `flutter analyze` y añade estas secciones al `README.md` de tu repositorio:

```markdown
### Árbol de proveedores y suscriptores
MultiProvider (sobre MaterialApp)
├── FavoritosProvider  → escuchan: BotonFavorito (select), Badge (Consumer),
│                         FavoritosScreen (watch), HomeScreen (watch, select)
└── VotosProvider      → escuchan: ControlVotos (select)

### Decisiones de estado: ¿compartido o local?
| Estado | Ubicación | Justificación |
| :--- | :--- | :--- |
| Favoritos | `FavoritosProvider` | Se consulta y modifica en 4 pantallas y en el `Badge` |
| Votos | `VotosProvider` | Sincronizado entre `HomeScreen` y `DetalleScreen` |
| Vista (`detallada`/`compacta`) | `HomeScreen` (local) | Preferencia visual exclusiva de la pantalla principal |
| Filtro *"Favoritas"* | `HomeScreen` (local) | Estado efímero de visualización en el inicio |

### Justificación de `watch`, `read`, `select` y `Consumer`
| Archivo | Llamada | Justificación técnica |
| :--- | :--- | :--- |
| `boton_favorito.dart` | `context.select` | Solo reconstruye el botón cuya película cambió su booleano |
| `boton_favorito.dart` | `context.read` | Ejecuta `fijar()` dentro de `onPressed` sin suscribirse |
| `home_screen.dart` | `Consumer` | Aísla el `Badge` del `AppBar` preservando el `Icon` en `child` |
| `favoritos_screen.dart` | `context.watch` | Necesita reconstruir la lista completa al agregar o quitar elementos |

### Límites vigentes
- Los favoritos y votos viven en memoria y se reinician al cerrar la aplicación (se resuelve en la Clase 13).
```

```bash
flutter analyze
git add .
git commit -m "docs: agregar arbol de proveedores, analisis de reconstrucciones y capturas"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

---

## Alternativas y retos opcionales

### Ejemplo de referencia

En **CineMóvil**, `MultiProvider` eleva los datos de negocio por encima de `MaterialApp`:

* **Estado global limpio:** `FavoritosProvider` y `VotosProvider` actúan como modelos puros observables.
* **Cuatro pantallas sincronizadas:** `HomeScreen`, `DetalleScreen`, `ResultadosScreen` y `FavoritosScreen` comparten `BotonFavorito` y `ControlVotos` sin duplicar lógica.
* **Rendimiento quirúrgico:** `context.select` evita redibujar tarjetas no afectadas cuando el usuario marca o vota una película.

### Otras alternativas técnicas

1. **`Selector<T, R>`:** Equivalente declarativo en forma de widget de `context.select`, útil cuando se desea acotar una sección específica dentro de un `build` extenso.
2. **`ChangeNotifierProxyProvider`:** Permite que un proveedor dependa reactivamente de otro (por ejemplo, cargar favoritos asociados al perfil de un usuario autenticado).
3. **`ListenableBuilder`:** Widget nativo de Flutter que escucha cualquier `ChangeNotifier` o `ValueNotifier` sin dependencias externas cuando se pasa la referencia directamente.
4. **Riverpod (`NotifierProvider` / `AsyncNotifierProvider`):** Evolución moderna creada por el autor de `provider`; elimina la dependencia del `BuildContext` para leer proveedores, previene excepciones `ProviderNotFound` en tiempo de compilación y simplifica el manejo de estado asíncrono.
5. **Pruebas unitarias directas sobre proveedores (`flutter_test`):** Al no depender de widgets, `FavoritosProvider` y `VotosProvider` pueden verificarse de forma aislada:

```dart
// test/favoritos_provider_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:clase09_flutter/providers/favoritos_provider.dart';

void main() {
  test('alternar agrega y quita, notificando solo ante cambios reales', () {
    final favoritos = FavoritosProvider();
    var notificaciones = 0;
    favoritos.addListener(() => notificaciones++);

    favoritos.alternar(1);
    expect(favoritos.esFavorita(1), isTrue);

    favoritos.fijar(1, true); // Ya era favorita: no debe notificar
    expect(notificaciones, 1);

    favoritos.alternar(1);
    expect(favoritos.esFavorita(1), isFalse);
    expect(notificaciones, 2);
  });
}
```

### Retos opcionales

1. **Suite de pruebas unitarias:** Ejecuta `flutter test` con el ejemplo anterior y añade casos para `limpiar()`, `restaurar()` y el límite inferior en `0` de `VotosProvider`.
2. **Película más votada en vivo:** Implementa `Pelicula? get mejorVotada` en `VotosProvider` y muéstrala en un banner superior usando `context.select`.
3. **Experimento de sobre-ingeniería:** Mueve `_vista` a un `VistaProvider` y redacta una breve crítica evaluando por qué empeora la cohesión según la tabla de decisiones.
4. **Badge sin paquetes:** Sustituye el `Consumer` del `AppBar` por un `ListenableBuilder` nativo escuchando `context.read<FavoritosProvider>()`.

---

## Checklist y solución de errores

### Checklist antes de entregar

- [ ] `FavoritosProvider` y `VotosProvider` están en `lib/providers/` sin imports de `material.dart` y notifican solo cuando hay cambios reales.
- [ ] `MultiProvider` envuelve a `MaterialApp` en `lib/main.dart`.
- [ ] Favoritos y votos se sincronizan en inicio, detalle, resultados y pantalla de favoritas.
- [ ] El `Badge` del `AppBar` actualiza su contador en tiempo real.
- [ ] `FavoritosScreen` incluye estado vacío accionable y *"Quitar todas"* con opción *"Deshacer"*.
- [ ] `BotonFavorito`, `ControlVotos` y `abrirDetalle` eliminan toda duplicación de la Clase 08.
- [ ] `watch`, `read` y `select`/`Consumer` se usan según su contexto y están justificados en el `README.md`.
- [ ] Se eliminó `debugPrintRebuildDirtyWidgets` y `flutter analyze` pasa sin errores.
- [ ] El repositorio contiene las 3 capturas en `docs/`, el árbol de proveedores, las tablas de decisión y al menos 3 commits semánticos.

### Errores frecuentes

* **`Error: Could not find the correct Provider<FavoritosProvider> above this ... Widget`:** El proveedor se colocó dentro de `HomeScreen` en lugar de estar por encima de `MaterialApp` en `main.dart`. Tras moverlo, ejecuta *hot restart* (`R`).
* **`Tried to listen to a value exposed with provider, from outside of the widget tree`:** Usaste `context.watch` o `context.select` dentro de `onPressed`, `initState` o un método auxiliar de evento. Cámbialo por `context.read`.
* **`setState() or markNeedsBuild() called during build`:** Invocaste un método que ejecuta `notifyListeners()` directamente durante `build` o `initState`. Dispara la mutación desde una interacción o mediante `WidgetsBinding.instance.addPostFrameCallback`.
* **El estado cambia en memoria pero la UI no se actualiza:** Falta llamar a `notifyListeners()` al final del método mutador, o estás leyendo el proveedor con `context.read` dentro de `build` en lugar de `watch`/`select`.
* **Toda la pantalla se redibuja al marcar una película:** Hay un `context.watch` en un widget contenedor grande. Baja la suscripción al componente mínimo usando `context.select` o `Consumer`.
* **El estado vuelve a cero inesperadamente:** Instanciaste el `ChangeNotifier` dentro de `build` o usaste `ChangeNotifierProvider.value` pasando una nueva instancia en cada reconstrucción.
* **`The method 'watch' isn't defined for the type 'BuildContext'`:** Falta `import 'package:provider/provider.dart';` en el archivo del widget.
* **Los cambios internos en la clase del proveedor no surten efecto:** *Hot reload* no recrea instancias ya montadas en `MultiProvider`. Ejecuta *hot restart* (`R`).
* **Una colección interna muta sin notificar:** Evita devolver `_ids` o `_votos` directamente; expón getters inmutables o copias (`[...lista]`) y muta exclusivamente mediante métodos del proveedor.

## Recursos y documentación

- [Paquete Provider](https://pub.dev/packages/provider)
- [Flutter: gestión del estado](https://docs.flutter.dev/data-and-backend/state-mgmt)
- [API de `ChangeNotifier`](https://api.flutter.dev/flutter/foundation/ChangeNotifier-class.html)
- Documenta el árbol de proveedores y suscriptores, la decisión entre estado local/compartido y el uso de `watch`, `read` y `select`.

## Ejemplos en la industria

- **Carrito de compras:** el mismo contenido se refleja en el catálogo, el detalle del producto y el resumen del carrito.
- **Listas de favoritos:** una selección hecha en una vista permanece sincronizada en resultados y perfil.
- **Aplicaciones colaborativas:** varios componentes reaccionan a una única fuente de datos compartida para evitar estados contradictorios.

## Reflexión final

- ¿Qué datos de tu app realmente necesitan vivir fuera de una pantalla?
- ¿Qué componentes se reconstruyen cuando cambia un favorito y cómo podrías acotar esas actualizaciones?
- ¿Qué comportamiento debería mantenerse si más adelante agregas persistencia local?