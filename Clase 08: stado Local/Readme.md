# Clase 08: Estado Local, `StatefulWidget`, `setState` y su Efecto en la Experiencia de Usuario

## Objetivo

Lograr que la interfaz **reaccione a lo que hace el usuario**. Se trabajan `StatefulWidget`, `setState`, el **ciclo de vida** de un widget con estado y el principio central de Flutter: **la interfaz es una función del estado** (`UI = f(estado)`).

Con ello se agregan al catálogo tres interacciones: **botón de favorito**, **contador de votos** y **cambio de vista** (detallada o compacta), además de un filtro "Solo favoritas".

La clase aborda también **por qué el estado importa para el UX/UI**: cada vez que el estado cambia, el usuario espera una respuesta inmediata, visible, comprensible y accesible. Un estado mal gestionado se percibe como una app rota.

> **Requisito de versión:** Flutter 3.35 o superior.

---

## Tarea: Catálogo Interactivo

Partirás del **proyecto de la Clase 07**. La pantalla de inicio pasa de `StatelessWidget` a `StatefulWidget`.

### Requisitos obligatorios del entregable

1. **Favorito:** Cada película tiene un botón de corazón que alterna entre favorita y no favorita. El estado se ve **sin depender solo del color** (ícono relleno o vacío), tiene texto de ayuda (`tooltip`) y confirma con un `SnackBar` con la acción **"Deshacer"**.
2. **Contador de votos:** Cada tarjeta detallada tiene un contador con botones de sumar y restar. El valor **no baja de 0**, y el botón de restar aparece **deshabilitado** en 0.
3. **Cambio de vista:** Un `SegmentedButton` alterna entre vista **detallada** (tarjetas) y **compacta** (pósters). Ambas muestran el favorito y abren el detalle.
4. **Filtro y estado vacío:** Un `FilterChip` "Favoritas" muestra solo las favoritas; si no hay ninguna, aparece un **estado vacío** que explica qué hacer y ofrece un botón para volver a ver todas.
5. **Análisis UX/UI en el README:** Una tabla con **mínimo 4 interacciones** (acción, respuesta del sistema, tipo de retroalimentación, qué pasaría si faltara) y una **prueba de usabilidad con 2 personas** (qué hicieron, qué no entendieron, qué cambiarías).
6. **Git y evidencias:** Mínimo **3 commits descriptivos**, sin `build/` ni `.dart_tool/`. En `docs/`: `favoritos.png`, `vista-compacta.png` y `estado-vacio.png`.

> **Alcance:** el estado vive **dentro de la pantalla de inicio** y se pierde al cerrar la app. Compartirlo con otras pantallas es la Clase 09 (`Provider`) y guardarlo en el dispositivo la Clase 13. Dejar documentada esa limitación es parte de la entrega.

---

## Rúbrica de Evaluación (nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Estado y `setState`** | `StatefulWidget` correcto; el estado cambia solo dentro de `setState`; `build` sin efectos secundarios; sin errores de ciclo de vida. | Funciona, pero cambia variables fuera de `setState` o reconstruye con más lógica de la necesaria. | Algunas interacciones no actualizan la pantalla. | No hay estado. | **/ 1.0** |
| **2. Favorito (UX)** | Cambio inmediato, ícono relleno o vacío, `tooltip`, `SnackBar` con "Deshacer" que funciona, retroalimentación háptica. | Cambia, pero solo por color o sin posibilidad de deshacer. | El estado visual no coincide con el real. | No hay favorito. | **/ 1.0** |
| **3. Contador y límites** | Suma y resta, límite en 0 con botón deshabilitado, valor anunciado a lectores de pantalla, área táctil de 48 dp. | Funciona, pero permite negativos o el área táctil es pequeña. | El contador se reinicia o se comparte entre tarjetas. | No hay contador. | **/ 1.0** |
| **4. Vista, filtro y estado vacío** | Ambas vistas con la rejilla, filtro correcto, estado vacío con explicación y acción. | Falta una vista, o el estado vacío no ofrece salida. | Pantalla en blanco cuando no hay favoritas. | No hay cambio de vista. | **/ 1.0** |
| **5. Análisis UX/UI, Git y evidencias** | Tabla de 4 interacciones bien razonada, prueba con 2 personas, 3 capturas, mínimo 3 commits semánticos. | Análisis superficial, o falta una evidencia. | Archivos subidos desde la web, incluye `build/` o es privado. | No entrega enlace. | **/ 1.0** |

---

## Dinámica de clase: "La Pantalla que Responde"

* **Duración sugerida:** 120 minutos
* **Modalidad:** Demostración guiada + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento, la app que no responde (15 min)**
   * Se muestra una pantalla con un botón de "me gusta" sin retroalimentación. En parejas, cada estudiante dice qué sintió y cuántas veces tocó.
2. **Bloque 2: Estado, `StatefulWidget` y ciclo de vida (25 min)**
   * Contador en DartPad: quitar `setState` y observar.
3. **Bloque 3: Laboratorio guiado, favorito y contador (30 min)**
4. **Bloque 4: Estado, UX y accesibilidad (15 min)**
   * Tiempos de respuesta, estados de un componente, "Deshacer", estado vacío.
5. **Bloque 5: Reto práctico, vista, filtro y prueba con un compañero (25 min)**
   * *Checkpoint en aula:* un compañero usa la app sin explicación y se anota dónde duda.
6. **Bloque 6: Git y cierre (10 min)**

---

## Fundamentos teóricos de la semana

### ¿Qué es el estado?

El **estado** es la información que **cambia mientras la app se usa** y que determina lo que se ve: qué películas son favoritas, cuántos votos lleva cada una, qué vista está activa. Los datos que no cambian (título, año) no son estado.

Flutter es **declarativo**: no se le dice "cambia el ícono del corazón"; se describe **cómo se ve la pantalla para un estado dado** y, cuando el estado cambia, Flutter vuelve a dibujarla.

```text
estado ──► build() ──► interfaz
   ▲                      │
   └───── acción del usuario (toque) ◄───┘
```

| Tipo | Dónde vive | Ejemplo | Clase |
| :--- | :--- | :--- | :--- |
| **Efímero (local)** | Dentro de un widget | Vista activa, filtro "Favoritas" | **08** |
| **Compartido (de la app)** | Fuera de los widgets, accesible por varios | Favoritos que ven lista, detalle y búsqueda | 09 |
| **Persistente** | En el dispositivo | Favoritos que sobreviven al cierre | 13 |

---

### `StatelessWidget` frente a `StatefulWidget`

| | `StatelessWidget` | `StatefulWidget` |
| :--- | :--- | :--- |
| **Estado interno** | No tiene | Sí, en una clase `State` |
| **Se redibuja cuando…** | Cambian los datos que recibe del padre | Además, cuando llama a `setState` |
| **Ejemplo** | Un texto fijo, una tarjeta | Un contador, un formulario |

Se escribe en **dos clases**: el widget (inmutable, con la configuración) y su `State` (mutable, con los datos).

```dart
class Contador extends StatefulWidget {
  const Contador({super.key});

  @override
  State<Contador> createState() => _ContadorState();
}

class _ContadorState extends State<Contador> {
  int _cuenta = 0;                       // el estado

  @override
  Widget build(BuildContext context) {
    return FilledButton(
      onPressed: () => setState(() => _cuenta++),   // cambia y avisa
      child: Text('Votos: $_cuenta'),
    );
  }
}
```

### `setState`: reglas

* **Avisa a Flutter** que el estado cambió y que debe volver a ejecutar `build`.
* **El cambio va dentro:** `setState(() { _cuenta++; })`. Cambiar la variable fuera no redibuja.
* **Solo para cambios síncronos.** Si hay un `await`, haz primero el trabajo y luego llama a `setState` con el resultado.
* **Nunca se llama dentro de `build`:** provoca un ciclo infinito.
* **Después de un `await`, comprueba `mounted`:** la pantalla pudo haber desaparecido.
* **Reconstruye todo el `build` de ese `State`**, no solo la línea que cambió. Por eso conviene que el estado viva **lo más abajo posible** y que `build` sea liviano (Clase 11).

---

### Ciclo de vida de un `State`

| Método | Cuándo se ejecuta | Para qué se usa |
| :--- | :--- | :--- |
| `createState` | Una vez, al crear el widget | Crea el objeto `State` |
| `initState` | Una vez, al insertarse | Valores iniciales, crear controladores |
| `didChangeDependencies` | Tras `initState` y si cambia algo heredado (tema, `MediaQuery`) | Leer `Theme.of(context)` por primera vez |
| `build` | Muchas veces | Describir la interfaz |
| `didUpdateWidget` | Si el padre entrega una configuración nueva | Reaccionar a cambios de parámetros |
| `dispose` | Una vez, al salir | **Liberar** controladores, suscripciones y temporizadores |

Ya lo usaste en la Clase 06: los controladores del formulario se crean en el `State` y se liberan en `dispose()`.

> **Hot reload conserva el estado y no vuelve a ejecutar `initState`.** Si cambias un valor inicial, haz *hot restart* (`R`).

---

### Levantar el estado

Si dos widgets necesitan el mismo dato, el estado vive en su **ancestro común** y baja como parámetro, y las acciones suben como funciones (`callbacks`):

```text
HomeScreen (guarda favoritas) 
 ├─ Tarjeta(esFavorita: true,  onAlternar: _alternar)
 └─ Tarjeta(esFavorita: false, onAlternar: _alternar)
```

Es la técnica de esta clase. Funciona con pocos niveles, pero pasar datos por muchos widgets se vuelve engorroso; ahí aparece `Provider` (Clase 09).

---

## Estado y experiencia de usuario (UX/UI)

### ¿Por qué importa?

Para el usuario no existe "el estado": existe **lo que ve y lo que siente**. Cada toque abre una pregunta silenciosa: *¿mi acción funcionó?* El estado es lo que responde. Si la respuesta es tardía, ambigua o incorrecta, la persona pierde confianza, repite acciones o abandona.

Un fallo de estado casi siempre se nota como **una mentira de la interfaz**: el corazón no cambió, la cifra no coincide con lo que acabas de tocar, la lista muestra algo que ya borraste.

### Los principios

| Principio | Qué implica para el estado | En el catálogo |
| :--- | :--- | :--- |
| **Visibilidad del estado del sistema** (primera heurística de Nielsen) | Todo estado relevante debe poder verse | El corazón relleno indica "es favorita"; el contador muestra el valor |
| **Respuesta inmediata** | Por debajo de ~0,1 s se percibe como instantáneo; hasta ~1 s el usuario mantiene su hilo; hacia 10 s pierde la atención | `setState` responde en un fotograma; las cargas largas (Clase 12) necesitan indicador |
| **Retroalimentación redundante** | Combinar canales: visual, texto, háptico, sonido | Ícono + `tooltip` + `SnackBar` + vibración leve |
| **Estados de un componente** | Un control tiene varios estados que deben distinguirse | Normal, presionado, enfocado, seleccionado y **deshabilitado** (restar en 0) |
| **Control y libertad del usuario** | Poder deshacer | "Deshacer" al quitar o agregar una favorita |
| **Prevención de errores** | Impedir lo inválido en lugar de avisar después | El contador no baja de 0; el botón se deshabilita |
| **Coherencia** | Lo mismo debe verse igual en todas partes | Si el detalle no muestra el corazón que acabas de marcar, se rompe la coherencia (se resuelve en la Clase 09) |
| **Estados vacíos útiles** | Cuando no hay datos, explicar y ofrecer una salida | "Aún no tienes favoritas" + botón "Ver todas" |
| **Carga cognitiva** | Mostrar lo necesario, ordenado | Vista compacta para explorar, detallada para leer |
| **Accesibilidad** | El estado debe poder percibirse sin ver ni distinguir colores | Ícono distinto, `isSelected`, valor anunciado, área de 48 dp |

> Referencias para ampliar: [Diez heurísticas de usabilidad (NN/g)](https://www.nngroup.com/articles/ten-usability-heuristics/) y [Tiempos de respuesta: tres límites importantes (NN/g)](https://www.nngroup.com/articles/response-times-3-important-limits/).

### Decisiones de diseño que condicionan el código

1. **No solo color.** Un corazón que cambia de gris a azul no lo percibe quien no distingue colores. Se cambia también la **forma** (vacío o relleno), como pide la regla 7 de la Clase 03.
2. **El acento marca lo activo.** Según la Clase 03, el color de acento señala lo seleccionado. El corazón activo usa `primary` y **no** el rojo, que en tu paleta significa error.
3. **Área táctil de 48 × 48 dp** (Clase 04): un ícono de 24 px dentro de un `IconButton` ya la cumple.
4. **Texto antes que adivinar:** el `tooltip` cambia según el estado ("Agregar a favoritas" o "Quitar de favoritas") y sirve de etiqueta para los lectores de pantalla.
5. **Deshacer en lugar de confirmar.** Pedir "¿Seguro?" por cada corazón frena a todos. Aplicar el cambio y ofrecer deshacerlo es más ágil y seguro.
6. **Anunciar el cambio.** El número del contador no cambia nada para un lector de pantalla salvo que se marque como zona viva (`Semantics(liveRegion: true)`).
7. **El estado vacío no es un error.** Es una oportunidad de orientar, con un mensaje y una acción.
8. **Una acción, una consecuencia.** El contador de votos resta y suma de 1 en 1; un toque no debe producir saltos inesperados.

### Lo que el estado local **no** resuelve (y se vuelve un problema de UX)

* **Incoherencia entre pantallas:** marcas una favorita y, al abrir el detalle o la búsqueda, el corazón no aparece. Para el usuario es un error; para el código, cada pantalla tiene su propia copia.
* **Pérdida al cerrar la app:** el usuario espera que sus favoritas **permanezcan**. No cumplirlo daña la confianza.
* **Rendimiento:** un `build` pesado reconstruido en cada toque se traduce en tirones (a 60 cuadros por segundo hay unos 16 ms por fotograma).

Documentar estos límites en el README es parte de la entrega: sabes qué falla y por qué la Clase 09 y la 13 existen.

---

## Guía paso a paso

### Paso 1: Preparar el proyecto

Copia el proyecto de la Clase 07 como `clase08_flutter`, sin `build/`, `.dart_tool/` ni `.git`, conservando `.gitignore`. Cambia `name:` en `pubspec.yaml` a `clase08_flutter` (y los imports `package:clase07_flutter/...` de `ejercicios_dart/`).

```bash
cd clase08_flutter
flutter pub get
flutter run
git init
git add .
git commit -m "chore: copiar base de la clase 07"
```

### Paso 2: Calentamiento en DartPad

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: Scaffold(body: Center(child: Contador()))));

class Contador extends StatefulWidget {
  const Contador({super.key});

  @override
  State<Contador> createState() => _ContadorState();
}

class _ContadorState extends State<Contador> {
  int _cuenta = 0;

  @override
  Widget build(BuildContext context) {
    return FilledButton(
      onPressed: () => _cuenta++,          // 1) ¿qué falta?
      child: Text('Votos: $_cuenta'),
    );
  }
}
```

**Tu turno:**
1. Toca el botón. No pasa nada: arréglalo con `setState`.
2. Agrega un `print` en `build`, otro en `initState` y otro en `dispose`; observa cuántas veces se ejecuta cada uno.
3. Pon dos `Contador` en una `Column`: cada uno tiene **su propio** estado.
4. Pon un `Contador` en un `Row` y cambia de `Row` a `Column` en *hot reload*. ¿Se conserva el valor?

### Paso 3: Convertir la pantalla de inicio

En `lib/screens/home_screen.dart`, la clase pasa a dos clases. Mantén `ruta` en el widget y mueve el resto al `State`.

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
// ... los imports que ya tenías

enum VistaCatalogo { detallada, compacta }

class HomeScreen extends StatefulWidget {
  static const String ruta = '/';

  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  // Constantes que antes estaban en HomeScreen
  static const bool _mostrarRejilla = false;
  static const double _anchoMaximo = 1200;

  // ---- ESTADO ----
  final Set<int> _favoritas = {};          // ids de las películas favoritas
  final Map<int, int> _votos = {};         // id -> cantidad de votos
  VistaCatalogo _vista = VistaCatalogo.detallada;
  bool _soloFavoritas = false;

  // ... aquí siguen build y los métodos _construir... que ya tenías
}
```

> Los métodos `build`, `_construirContenido`, `_construirCabecera`, `_construirDestacada`, `_construirFicha`, `_construirTarjeta` y `_abrirDetalle` pasan **tal cual** al `State`. Dentro del `State`, `context` está disponible como propiedad, así que lo que ya recibe `BuildContext` sigue funcionando.

Comprueba que la app corre igual que antes y registra:

```bash
git add .
git commit -m "refactor: convertir pantalla de inicio a StatefulWidget"
```

### Paso 4: Acciones que cambian el estado

Agrega al `State`:

```dart
void _fijarFavorita(int id, bool valor) {
  setState(() {
    if (valor) {
      _favoritas.add(id);
    } else {
      _favoritas.remove(id);
    }
  });
}

void _alternarFavorita(Pelicula pelicula) {
  final eraFavorita = _favoritas.contains(pelicula.id);
  _fijarFavorita(pelicula.id, !eraFavorita);
  HapticFeedback.selectionClick();         // vibración leve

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
          onPressed: () => _fijarFavorita(pelicula.id, eraFavorita),
        ),
      ),
    );
}

void _cambiarVotos(Pelicula pelicula, int cambio) {
  final actual = _votos[pelicula.id] ?? 0;
  final nuevo = actual + cambio;
  if (nuevo < 0) return;                    // el límite se protege aquí también

  setState(() => _votos[pelicula.id] = nuevo);
}
```

**Puntos para observar:**

* `_fijarFavorita` es el **único** lugar que cambia el conjunto: "Deshacer" lo reutiliza sin crear otro `SnackBar`.
* `_votos[id] ?? 0` es el `?? 0` de la Clase 01: leer un mapa devuelve `int?`.
* `_alternarFavorita` no es `async`, por lo que no necesita `mounted`.

### Paso 5: Botón de favorito accesible

```dart
Widget _construirBotonFavorito(BuildContext context, Pelicula pelicula) {
  final colores = Theme.of(context).colorScheme;
  final esFavorita = _favoritas.contains(pelicula.id);

  return IconButton(
    tooltip: esFavorita ? 'Quitar de favoritas' : 'Agregar a favoritas',
    isSelected: esFavorita,
    icon: const Icon(Icons.favorite_border),
    selectedIcon: Icon(Icons.favorite, color: colores.primary),
    onPressed: () => _alternarFavorita(pelicula),
  );
}
```

`isSelected` y `selectedIcon` hacen que Flutter informe el estado seleccionado a los lectores de pantalla, y la **forma** del ícono cambia además del color.

### Paso 6: Contador de votos

```dart
Widget _construirVotos(BuildContext context, Pelicula pelicula) {
  final textos = Theme.of(context).textTheme;
  final votos = _votos[pelicula.id] ?? 0;

  return Row(
    mainAxisSize: MainAxisSize.min,
    children: [
      IconButton(
        tooltip: 'Quitar un voto',
        icon: const Icon(Icons.remove),
        onPressed: votos == 0 ? null : () => _cambiarVotos(pelicula, -1),
      ),
      Semantics(
        liveRegion: true,                    // el cambio se anuncia
        child: Text('$votos', style: textos.titleMedium, semanticsLabel: '$votos votos'),
      ),
      IconButton(
        tooltip: 'Agregar un voto',
        icon: const Icon(Icons.add),
        onPressed: () => _cambiarVotos(pelicula, 1),
      ),
    ],
  );
}
```

`onPressed: null` **deshabilita** el botón y Flutter lo dibuja atenuado: ese es el estado "deshabilitado".

### Paso 7: Tarjeta detallada con acciones

Reemplaza `_construirTarjeta`. Se conserva la información de la Clase 04 y se agrega una fila de acciones:

```dart
Widget _construirTarjeta(BuildContext context, Pelicula pelicula) {
  final tema = Theme.of(context);
  final textos = tema.textTheme;
  final colores = tema.colorScheme;

  return Card(
    clipBehavior: Clip.antiAlias,
    child: InkWell(
      onTap: () => _abrirDetalle(context, pelicula),
      child: Padding(
        padding: const EdgeInsets.all(12),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Row(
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
                          Text('${pelicula.calificacion}', style: textos.bodySmall),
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
            const SizedBox(height: Espacio.s),
            Row(
              children: [
                _construirBotonFavorito(context, pelicula),
                const Spacer(),
                _construirVotos(context, pelicula),
              ],
            ),
          ],
        ),
      ),
    ),
  );
}
```

> Las dos acciones suman 4 botones de 48 dp (192 dp): caben en la tarjeta más estrecha (328 dp). Si algún día no caben, `Wrap` en lugar de `Row`.

### Paso 8: Vista compacta, controles y estado vacío

```dart
Widget _construirCompacta(BuildContext context, Pelicula pelicula) {
  final colores = Theme.of(context).colorScheme;
  final textos = Theme.of(context).textTheme;

  return AspectRatio(
    aspectRatio: 2 / 3,
    child: ClipRRect(
      borderRadius: BorderRadius.circular(12),
      child: Stack(
        fit: StackFit.expand,
        children: [
          Image.asset(pelicula.imagen, fit: BoxFit.cover),
          const DecoratedBox(
            decoration: BoxDecoration(
              gradient: LinearGradient(
                begin: Alignment.center,
                end: Alignment.bottomCenter,
                colors: [Colors.transparent, Colors.black87],
              ),
            ),
          ),
          Positioned(
            left: Espacio.s,
            right: Espacio.s,
            bottom: Espacio.s,
            child: Text(
              pelicula.titulo,
              maxLines: 2,
              overflow: TextOverflow.ellipsis,
              style: textos.titleMedium?.copyWith(color: Colors.white),
            ),
          ),
          Positioned.fill(
            child: Semantics(
              button: true,
              label: '${pelicula.titulo}, ${pelicula.genero}',
              child: Material(
                type: MaterialType.transparency,
                child: InkWell(onTap: () => _abrirDetalle(context, pelicula)),
              ),
            ),
          ),
          // El botón lleva un fondo propio: debe verse sobre cualquier póster
          Positioned(
            top: Espacio.xs,
            right: Espacio.xs,
            child: Material(
              color: colores.surface.withValues(alpha: 0.85),
              shape: const CircleBorder(),
              child: _construirBotonFavorito(context, pelicula),
            ),
          ),
        ],
      ),
    ),
  );
}

Widget _construirControles(BuildContext context) {
  return Wrap(
    spacing: Espacio.m,
    runSpacing: Espacio.s,
    crossAxisAlignment: WrapCrossAlignment.center,
    children: [
      FilterChip(
        label: Text('Favoritas (${_favoritas.length})'),
        selected: _soloFavoritas,
        onSelected: (valor) => setState(() => _soloFavoritas = valor),
      ),
      SegmentedButton<VistaCatalogo>(
        showSelectedIcon: false,
        segments: const [
          ButtonSegment(
            value: VistaCatalogo.detallada,
            icon: Icon(Icons.view_agenda_outlined),
            label: Text('Detallada'),
          ),
          ButtonSegment(
            value: VistaCatalogo.compacta,
            icon: Icon(Icons.grid_view),
            label: Text('Compacta'),
          ),
        ],
        selected: {_vista},
        onSelectionChanged: (seleccion) =>
            setState(() => _vista = seleccion.first),
      ),
    ],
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
          onPressed: () => setState(() => _soloFavoritas = false),
          child: const Text('Ver todas'),
        ),
      ],
    ),
  );
}
```

En `_construirContenido`, reemplaza el `Wrap` de "Populares" por esto (conserva `Text('Populares')` y los espacios que ya tenías):

```dart
Text('Populares', style: textos.titleLarge),
const SizedBox(height: Espacio.s),
_construirControles(context),
const SizedBox(height: Espacio.m),
if (visibles.isEmpty)
  _construirVacio(context)
else
  Wrap(
    spacing: rejilla.medianil,
    runSpacing: rejilla.medianil,
    children: [
      for (final pelicula in visibles)
        SizedBox(
          // detallada: 4 columnas; compacta: 2 (2, 4 o 6 pósters por fila)
          width: rejilla.ancho(_vista == VistaCatalogo.detallada ? 4 : 2),
          child: _vista == VistaCatalogo.detallada
              ? _construirTarjeta(context, pelicula)
              : _construirCompacta(context, pelicula),
        ),
    ],
  ),
```

Y define `visibles` al inicio de `_construirContenido`:

```dart
final visibles = _soloFavoritas
    ? peliculas.where((p) => _favoritas.contains(p.id)).toList()
    : peliculas;
```

Prueba, haz *hot restart* y registra:

```bash
git add .
git commit -m "feat: agregar favoritos, votos, cambio de vista y estado vacio"
```

### Paso 9: Probar el estado

| Prueba | Resultado esperado |
| :--- | :--- |
| Tocar el corazón | Cambia al instante, vibra, aparece el `SnackBar` |
| Tocar "Deshacer" | Vuelve al estado anterior sin otro `SnackBar` |
| Restar con 0 votos | El botón está deshabilitado |
| Votar y cambiar de vista | Los votos siguen en la tarjeta detallada |
| Marcar favorita y cambiar de vista | El corazón se conserva |
| Activar "Favoritas" sin ninguna | Estado vacío con botón "Ver todas" |
| Rotar el teléfono | El estado se conserva |
| Abrir el detalle y volver | El estado se conserva (la pantalla sigue en la pila) |
| Cerrar la app y abrirla | **Todo se pierde** (límite del estado local) |
| Abrir el detalle o los resultados de búsqueda | No muestran los corazones (límite que resuelve la Clase 09) |
| Activar TalkBack | El corazón se anuncia como seleccionado y los votos se leen |

### Paso 10: Documentar el análisis UX/UI y subir

Agrega al `README.md` del proyecto las capturas, la tabla de interacciones y la prueba de usabilidad:

```markdown
## Análisis UX/UI de las interacciones
| Acción | Respuesta del sistema | Retroalimentación | Si faltara |
| :--- | :--- | :--- | :--- |
| Tocar el corazón | Alterna favorita | Ícono relleno, vibración, SnackBar | El usuario repetiría el toque sin saber si funcionó |
| Restar con 0 votos | Botón deshabilitado | Ícono atenuado | Votos negativos sin sentido |
| ... | ... | ... | ... |

## Prueba de usabilidad (2 personas)
| Persona | Tarea | Qué pasó | Qué cambiaría |
| :--- | :--- | :--- | :--- |
| 1 | Marcar y quitar una favorita | ... | ... |
| 2 | Ver solo las favoritas | ... | ... |

## Límites del estado local
- Qué se pierde al cerrar la app.
- Qué pantallas no ven el estado y por qué.
```

```bash
git add .
git commit -m "docs: agregar analisis ux, prueba de usabilidad y limites del estado"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

---

## Ejemplo y otras alternativas

### Ejemplo de referencia (CineMóvil)

* **Favorito:** corazón vacío a corazón relleno en color `primary`; `SnackBar` con "Deshacer".
* **Votos:** contador con límite en 0 y valor anunciado.
* **Vista:** detallada (1, 2 o 3 tarjetas por fila) o compacta (2, 4 o 6 pósters por fila).
* **Estado vacío:** ícono, explicación y botón "Ver todas".

### Otras alternativas técnicas

1. **`ValueNotifier` y `ValueListenableBuilder`:** estado de un solo valor que reconstruye solo la parte que lo escucha. Útil para el contador.
2. **`Key` (`ValueKey(pelicula.id)`):** cuando una lista cambia de orden o se filtra y los hijos tienen su propio `State`, la llave permite que cada estado siga a su película.
3. **`AnimatedSwitcher`:** anima el cambio entre el corazón vacío y el relleno (se estudia en la Clase 15).
4. **`ChoiceChip` o `NavigationBar`:** otras formas de cambiar de vista.
5. **`Dismissible`:** deslizar para quitar una favorita, con deshacer.
6. **`RestorationMixin`:** restaurar el estado si el sistema cierra la app en segundo plano.

### Retos opcionales

1. Muestra el total de votos de todo el catálogo en el `AppBar` y comprueba que se actualiza.
2. Agrega un `Badge` con el número de favoritas sobre un ícono en la barra superior.
3. Anima el cambio del corazón con `AnimatedSwitcher` y respeta la configuración de **reducir animaciones** del sistema (`MediaQuery.disableAnimationsOf`).
4. Pasa `esFavorita` y `onAlternar` por parámetro a la pantalla de detalle (levantar el estado) y comprueba qué se complica al hacerlo en la búsqueda.
5. Pide a una persona que use la app con TalkBack y anota qué se entiende y qué no.

---

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

- [ ] La pantalla de inicio es `StatefulWidget` y el estado cambia solo dentro de `setState`.
- [ ] Favorito con ícono relleno o vacío, `tooltip`, `SnackBar` y "Deshacer" funcional.
- [ ] Contador con límite en 0 y botón deshabilitado.
- [ ] Vista detallada y compacta, con la rejilla.
- [ ] Filtro "Favoritas" con estado vacío útil.
- [ ] Sin desbordamientos; ambos temas legibles.
- [ ] Tabla de interacciones, prueba con 2 personas y límites documentados.
- [ ] Tres capturas y mínimo 3 commits.

### Errores frecuentes: estado

* **Toco y no cambia nada:** falta `setState`, o el valor se cambia fuera de él.
* **`setState() called after dispose()`:** hubo un `await` o un temporizador y la pantalla ya no existe. Comprueba `mounted` o cancela en `dispose`.
* **`setState() or markNeedsBuild() called during build`:** se llamó a `setState` dentro de `build` (por ejemplo, `onPressed: _funcion()` con paréntesis). Usa `onPressed: _funcion` o `() => _funcion()`.
* **El valor inicial no cambia con *hot reload*:** haz *hot restart* (`R`).
* **El estado se reinicia solo:** el widget se recrea (cambia su posición o tipo en el árbol, o se crea dentro de `build`). El estado debe vivir en un widget que permanezca.
* **`Unsupported operation: Cannot modify an unmodifiable list`:** intentas cambiar `peliculas` (es `const`). El estado va en `_favoritas` y `_votos`, no en los datos.
* **`Instance members can't be accessed from a static context`:** moviste un `static const` al lugar equivocado o usas una variable de instancia en un campo `static`.
* **`A non-null String must be provided to a Text widget`:** un valor de un mapa llegó nulo; usa `?? 0` o `?? ''`.

### Errores frecuentes: UX y accesibilidad

* **El corazón solo cambia de color:** agrega `isSelected` y `selectedIcon`, para que cambie también la forma.
* **El botón sobre el póster no se ve:** necesita un fondo propio (`Material` con `surface` semitransparente).
* **El `SnackBar` se acumula:** llama a `hideCurrentSnackBar()` antes de mostrar otro.
* **"Deshacer" repite el cambio en vez de revertirlo:** debe fijar el valor **anterior**, no alternar.
* **Dos toques seguidos desordenan el contador:** protege el límite también dentro de la función, no solo en el botón.
* **TalkBack no dice nada del contador:** falta `Semantics(liveRegion: true)` o `semanticsLabel`.
* **El área táctil se siente pequeña:** no reduzcas el tamaño del `IconButton`; usa íconos de 24 dp o más.