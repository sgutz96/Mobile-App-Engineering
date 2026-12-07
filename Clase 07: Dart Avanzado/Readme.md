# Clase 07: Dart Avanzado, Colecciones y Programación Asíncrona (`async/await`)

## Objetivo

Profundizar en Dart para que la lógica del catálogo viva en **funciones propias y probables**, no dentro de los widgets. Se trabajan **funciones de orden superior y closures**, los métodos de colecciones (`where`, `map`, `reduce`, `fold`, `sort`, `any`, `every`), **clases con constructores con nombre**, `copyWith` y `extension`, y la **asincronía**: `Future`, `async/await`, manejo de errores y `Stream`.

Al finalizar, el catálogo tiene funciones de filtrado y ordenamiento y una **simulación de carga con retardo y fallo**, todo ejecutable desde la terminal con `dart run`.

> **Requisito de versión:** Flutter 3.35 o superior (Dart 3.x: se usan `switch` como expresión y enums con campos).

---

## Tarea: Lógica del Catálogo y Carga Simulada

Partirás del **proyecto de la Clase 06**. No se modifica ninguna pantalla: todo el trabajo está en `lib/logica/`, en `lib/models/pelicula.dart` y en la carpeta `ejercicios_dart/`.

### Requisitos obligatorios del entregable

1. **Modelo ampliado:** `Pelicula` con al menos **un constructor con nombre** (por ejemplo `Pelicula.estreno`), `Pelicula.fromMap`, `toMap` y `copyWith`.
2. **Filtrado:** `lib/logica/catalogo.dart` con criterios como funciones que devuelven funciones (closures) y una función que **combina varios criterios**. Mínimo 3 criterios.
3. **Ordenamiento y cálculos:** ordenar por título, año y calificación (ascendente y descendente) **sin modificar la lista original**; promedio con `fold`; agrupación por género.
4. **Carga asíncrona:** `lib/logica/carga.dart` con una función `Future` que simula una espera, un **fallo controlado** con excepción propia y un `Stream` que emite las películas de a una.
5. **Scripts de prueba:** 5 archivos en `ejercicios_dart/` que se ejecutan con `dart run`, sin errores, y completan la sección **"Tu turno"**.
6. **Git y evidencias:** Mínimo **3 commits descriptivos**, sin `build/` ni `.dart_tool/`. En `docs/`: `salida-dart.png` (la terminal con la salida de los scripts 03 y 04). En el `README.md` del proyecto, una tabla con la **firma de cada función** y qué hace.

> **Alcance:** la app no cambia. Mostrar estos datos en pantalla con `FutureBuilder` y manejar los estados de carga y error es la Clase 12; los filtros en vivo con `setState`, la Clase 08.

---

## Rúbrica de Evaluación (nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Modelo y constructores** | `fromMap`, `toMap`, `copyWith` y un constructor con nombre; `fromMap` tolera datos faltantes con `??`. | Faltan uno o dos métodos, o `fromMap` falla con datos incompletos. | Solo el constructor original. | No modifica el modelo. | **/ 1.0** |
| **2. Filtrado** | 3 o más criterios como closures, combinación con `every`, lista original intacta. | Filtros con `if` repetidos, sin closures, o menos de 3 criterios. | Filtros que modifican la lista original. | No hay filtros. | **/ 1.0** |
| **3. Orden y cálculos** | Orden en ambos sentidos sobre una copia, `fold` con lista vacía controlada, agrupación correcta. | Ordena la lista original o falla con lista vacía. | Una sola ordenación o resultados incorrectos. | No hay funciones. | **/ 1.0** |
| **4. Asincronía** | `Future` con retardo, error propio capturado con `try/catch/finally`, `Stream` consumido con `await for`; `await` donde corresponde. | Funciona, pero sin manejo de errores o sin `Stream`. | Usa `then` sin esperar, o el resultado se imprime antes de llegar. | No hay carga simulada. | **/ 1.0** |
| **5. Git y evidencias** | Repositorio limpio, 3 commits semánticos, captura y tabla de funciones en el README. | Commits genéricos o falta una evidencia. | Archivos subidos desde la web, incluye `build/` o es privado. | No entrega enlace. | **/ 1.0** |

---

## Dinámica de clase: "La Lógica Fuera de la Pantalla"

* **Duración sugerida:** 120 minutos
* **Modalidad:** Demostración guiada + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento, ¿qué pasa mientras esperas? (15 min)**
   * Analogía del restaurante: pedir, recibir un número, seguir conversando y recoger el pedido. Cada estudiante predice el orden de impresión de un fragmento con `await`.
2. **Bloque 2: Colecciones y funciones de orden superior (25 min)**
3. **Bloque 3: Clases, constructores con nombre y `extension` (20 min)**
4. **Bloque 4: Asincronía, `Future`, errores y `Stream` (30 min)**
   * *Checkpoint en aula:* explicar con sus palabras por qué `main` es `async`.
5. **Bloque 5: Reto práctico, filtros y carga simulada (25 min)**
6. **Bloque 6: Git y cierre (5 min)**

---

## Fundamentos teóricos de la semana

### Funciones como valores

En Dart una función es un objeto: se guarda en una variable, se pasa como argumento y se devuelve. Una función que **recibe o devuelve otra función** es de **orden superior**.

```dart
typedef Criterio = bool Function(Pelicula p);   // alias de tipo

Criterio desdeAnio(int anio) => (p) => p.anio >= anio;   // devuelve una función
```

Una **closure** es una función que "recuerda" las variables de donde fue creada: `desdeAnio(2010)` devuelve una función que ya lleva el 2010 dentro.

---

### Métodos de colecciones

| Método | Qué hace | Devuelve |
| :--- | :--- | :--- |
| `where(f)` | Deja los elementos que cumplen | `Iterable` |
| `map(f)` | Transforma cada elemento | `Iterable` |
| `any(f)` / `every(f)` | ¿Alguno / todos cumplen? | `bool` |
| `firstWhere(f, orElse: ...)` | Primero que cumple | elemento |
| `reduce(f)` | Combina todos en uno del mismo tipo | elemento |
| `fold(inicial, f)` | Como `reduce`, con valor inicial y tipo libre | cualquier tipo |
| `sort(f)` | Ordena **la propia lista** | `void` |
| `take(n)` / `skip(n)` | Primeros n / saltar n | `Iterable` |
| `expand(f)` | Aplana listas de listas | `Iterable` |
| `toList()` / `toSet()` | Materializa el resultado | `List` / `Set` |

Cuatro cosas que producen errores:

* **`where` y `map` son perezosos:** no hacen nada hasta que los recorres. Añade `.toList()` si necesitas una lista.
* **`sort` modifica la lista** y no devuelve nada. Para conservar el original: `final copia = [...lista]; copia.sort(...)`.
* **`reduce` falla con una lista vacía** (`StateError`). Con `fold` el valor inicial cubre ese caso.
* **`sort` no garantiza estabilidad:** dos elementos iguales pueden cambiar de orden. Si importa, desempata con un segundo criterio.

```dart
final titulos = peliculas.where((p) => p.anio >= 2010).map((p) => p.titulo).toList();
final suma = peliculas.fold<double>(0, (acc, p) => acc + p.calificacion);
```

**Atajos de colección:** el operador de propagación `[...a, ...b]`, `if` y `for` dentro de literales (`[ if (activo) 'x', for (final p in lista) p.titulo ]`) y `Set` para eliminar repetidos (`lista.toSet().toList()`).

---

### Clases: constructores y utilidades

| Recurso | Para qué sirve | Ejemplo |
| :--- | :--- | :--- |
| **Constructor con nombre** | Varias formas de crear el mismo objeto | `Pelicula.estreno(...)` |
| **Lista de inicialización** | Asignar antes de entrar al cuerpo | `: calificacion = 0` |
| **`factory`** | Puede validar o devolver un objeto existente | `factory Pelicula.fromMap(...)` |
| **`copyWith`** | Crear una copia cambiando solo algunos campos (los objetos son inmutables) | `p.copyWith(calificacion: 9)` |
| **`extension`** | Agregar métodos a un tipo existente | `lista.titulos` |
| **Enum con campos** | Opciones cerradas con datos | `Orden.anio.etiqueta` |

Dart 3 trae además **records** (`(String, int)`, valores compuestos livianos) y **patrones** (`switch` como expresión), que usamos en el ordenamiento.

---

### Asincronía: `Future`, `async` y `await`

Esperar a una red o a un disco **no debe congelar la app**. Un `Future<T>` es un valor que **llegará después**.

| Concepto | Significado |
| :--- | :--- |
| `Future<T>` | Resultado futuro, que puede terminar en valor o en error |
| `async` | Marca una función que usa `await` y que devuelve un `Future` |
| `await` | Pausa **esa función** hasta que el `Future` termine; el resto del programa sigue |
| `Future.delayed(d)` | `Future` que se completa tras una espera: para simular cargas |
| `Future.wait([...])` | Espera varios `Future` a la vez |
| `timeout(d)` | Falla con `TimeoutException` si tarda demasiado |

```dart
Future<void> main() async {
  print('Pidiendo...');
  final lista = await cargarPeliculas();   // aquí espera
  print('Llegaron ${lista.length}');       // se imprime después
}
```

> **No olvides el `await`:** sin él, obtienes el `Future` y no el dato, y el código siguiente se ejecuta antes de que llegue.

**Errores:** se atrapan con `try/catch/finally`, igual que en código síncrono.

```dart
try {
  final lista = await cargarPeliculas(fallar: true);
} on ErrorDeCarga catch (e) {
  print('No se pudo: ${e.mensaje}');
} finally {
  print('Fin de la carga');     // siempre se ejecuta
}
```

> Una excepción que se lanza dentro de un `Future` y nadie atrapa **no aparece donde la esperas**: se pierde o rompe más tarde. Atrapa siempre donde haces el `await`.

---

### `Stream`: varios valores a lo largo del tiempo

| | `Future<T>` | `Stream<T>` |
| :--- | :--- | :--- |
| **Entrega** | Un valor | Cero, uno o muchos |
| **Ejemplo** | Descargar el catálogo | Mensajes de un chat, ubicación, temporizador |
| **Se consume con** | `await` | `await for` o `listen` |
| **Se produce con** | `async` | `async*` y `yield` |

```dart
Stream<int> contar() async* {
  for (var i = 1; i <= 3; i++) {
    await Future.delayed(const Duration(milliseconds: 300));
    yield i;
  }
}

await for (final n in contar()) { print(n); }
```

Con `listen` se recibe una `StreamSubscription` que **hay que cancelar** (`cancel()`) cuando ya no se necesita. Con `await for` el ciclo termina solo cuando el `Stream` se cierra.

---

## Guía paso a paso

### Paso 1: Preparar el proyecto

Copia el proyecto de la Clase 06 como `clase07_flutter`, sin `build/`, `.dart_tool/` ni `.git`, conservando `.gitignore`. Cambia `name:` en `pubspec.yaml` a `clase07_flutter`.

```bash
cd clase07_flutter
flutter pub get
git init
git add .
git commit -m "chore: copiar base de la clase 06"
```

> Los scripts importan tus archivos con `package:clase07_flutter/...`. Ese nombre debe coincidir con `name:` de `pubspec.yaml`. Solo funcionan con archivos que **no importen Flutter** (`models`, `data`, `logica`): `dart run` no carga `material.dart`.

### Paso 2: Ampliar el modelo

En `lib/models/pelicula.dart`, **conserva** los campos y el constructor original y agrega:

```dart
  // Constructor con nombre: un estreno aún no tiene calificación
  const Pelicula.estreno({
    required this.id,
    required this.titulo,
    required this.genero,
    required this.anio,
    required this.imagen,
    required this.sinopsis,
  }) : calificacion = 0;

  // Fábrica: construye desde un Map (por ejemplo, un JSON ya convertido)
  factory Pelicula.fromMap(Map<String, dynamic> mapa) {
    return Pelicula(
      id: mapa['id'] as int,
      titulo: mapa['titulo'] as String,
      genero: mapa['genero'] as String? ?? 'Sin género',
      anio: mapa['anio'] as int,
      calificacion: (mapa['calificacion'] as num?)?.toDouble() ?? 0,
      imagen: mapa['imagen'] as String? ?? 'assets/img/logo.png',
      sinopsis: mapa['sinopsis'] as String? ?? '',
    );
  }

  Map<String, dynamic> toMap() => {
        'id': id,
        'titulo': titulo,
        'genero': genero,
        'anio': anio,
        'calificacion': calificacion,
        'imagen': imagen,
        'sinopsis': sinopsis,
      };

  Pelicula copyWith({
    String? titulo,
    String? genero,
    int? anio,
    double? calificacion,
    String? imagen,
    String? sinopsis,
  }) {
    return Pelicula(
      id: id,
      titulo: titulo ?? this.titulo,
      genero: genero ?? this.genero,
      anio: anio ?? this.anio,
      calificacion: calificacion ?? this.calificacion,
      imagen: imagen ?? this.imagen,
      sinopsis: sinopsis ?? this.sinopsis,
    );
  }

  @override
  String toString() => '$titulo ($anio) ★ $calificacion';
```

**Puntos para observar:**

* `as int` falla si llega otro tipo; `as num?` acepta `8` y `8.5` y se convierte con `toDouble()`. Es el error clásico al leer números de un JSON.
* `copyWith` no recibe `id`: la identidad no cambia.
* `toString` hace que `print(pelicula)` sea legible.

### Paso 3: Lógica de catálogo

**`lib/logica/catalogo.dart`**

```dart
import '../models/pelicula.dart';

typedef Criterio = bool Function(Pelicula p);

// Cada función devuelve un criterio (closure)
Criterio porGenero(String genero) => (p) => p.genero == genero;
Criterio desdeAnio(int anio) => (p) => p.anio >= anio;
Criterio conCalificacionMinima(double minima) =>
    (p) => p.calificacion >= minima;
Criterio conTexto(String texto) =>
    (p) => p.titulo.toLowerCase().contains(texto.toLowerCase());

/// Combina criterios: la película debe cumplirlos todos.
Criterio todos(List<Criterio> criterios) =>
    (p) => criterios.every((criterio) => criterio(p));

List<Pelicula> filtrar(List<Pelicula> lista, Criterio criterio) =>
    lista.where(criterio).toList();

enum Orden {
  titulo('Título'),
  anio('Año'),
  calificacion('Calificación');

  final String etiqueta;
  const Orden(this.etiqueta);
}

/// Devuelve una copia ordenada; la lista original no cambia.
List<Pelicula> ordenar(
  List<Pelicula> lista,
  Orden orden, {
  bool descendente = false,
}) {
  final copia = [...lista];
  copia.sort((a, b) {
    final resultado = switch (orden) {
      Orden.titulo => a.titulo.toLowerCase().compareTo(b.titulo.toLowerCase()),
      Orden.anio => a.anio.compareTo(b.anio),
      Orden.calificacion => a.calificacion.compareTo(b.calificacion),
    };
    return descendente ? -resultado : resultado;
  });
  return copia;
}

double promedioCalificacion(List<Pelicula> lista) {
  if (lista.isEmpty) return 0;
  final suma = lista.fold<double>(0, (acumulado, p) => acumulado + p.calificacion);
  return suma / lista.length;
}

Pelicula? mejorCalificada(List<Pelicula> lista) {
  if (lista.isEmpty) return null;   // reduce fallaría con una lista vacía
  return lista.reduce((a, b) => a.calificacion >= b.calificacion ? a : b);
}

Map<String, List<Pelicula>> agruparPorGenero(List<Pelicula> lista) {
  final grupos = <String, List<Pelicula>>{};
  for (final p in lista) {
    grupos.putIfAbsent(p.genero, () => []).add(p);
  }
  return grupos;
}

extension ListaDePeliculas on List<Pelicula> {
  List<String> get titulos => map((p) => p.titulo).toList();
}
```

```bash
git add .
git commit -m "feat: ampliar modelo pelicula y agregar logica de filtros y orden"
```

### Paso 4: Carga simulada

**`lib/logica/carga.dart`**

```dart
import '../data/peliculas.dart';
import '../models/pelicula.dart';

class ErrorDeCarga implements Exception {
  final String mensaje;
  const ErrorDeCarga(this.mensaje);

  @override
  String toString() => 'ErrorDeCarga: $mensaje';
}

/// Simula pedir el catálogo a un servidor.
Future<List<Pelicula>> cargarPeliculas({
  Duration espera = const Duration(seconds: 2),
  bool fallar = false,
}) async {
  await Future.delayed(espera);
  if (fallar) throw const ErrorDeCarga('Sin conexión (simulado)');
  return List.of(peliculas);   // copia modificable
}

/// Emite una película cada cierto tiempo.
Stream<Pelicula> emitirPeliculas({
  Duration cada = const Duration(milliseconds: 500),
}) async* {
  for (final p in peliculas) {
    await Future.delayed(cada);
    yield p;
  }
}
```

### Paso 5: Scripts de ejercicio

Crea `ejercicios_dart/` en la raíz. Se ejecutan con `dart run ejercicios_dart/NOMBRE.dart`.

#### Ejercicio 1: Colecciones (`01_colecciones.dart`)

```dart
import 'package:clase07_flutter/data/peliculas.dart';

void main() {
  final titulos = peliculas.map((p) => p.titulo).toList();
  print('Títulos: $titulos');

  final recientes = peliculas.where((p) => p.anio >= 2015).toList();
  print('Desde 2015: ${recientes.length}');

  final hayClasica = peliculas.any((p) => p.anio < 1990);
  final todasBuenas = peliculas.every((p) => p.calificacion >= 7);
  print('¿Alguna clásica? $hayClasica · ¿Todas buenas? $todasBuenas');

  final suma = peliculas.fold<double>(0, (acc, p) => acc + p.calificacion);
  print('Promedio: ${(suma / peliculas.length).toStringAsFixed(2)}');

  // sort modifica la lista: se hace sobre una copia
  final copia = [...peliculas]..sort((a, b) => b.calificacion.compareTo(a.calificacion));
  print('Mejor: ${copia.first}');
  print('Original intacta: ${peliculas.first}');

  final primerasTres = copia.take(3).map((p) => p.titulo).toList();
  print('Top 3: $primerasTres');
}
```

**Tu turno:**
* Imprime los títulos en mayúsculas, ordenados alfabéticamente.
* Calcula con `reduce` la película más antigua y explica qué pasaría con una lista vacía.
* Con `expand`, obtén una sola lista con todas las palabras de todos los títulos.

#### Ejercicio 2: Clases (`02_clases.dart`)

```dart
import 'package:clase07_flutter/models/pelicula.dart';

void main() {
  const estreno = Pelicula.estreno(
    id: 100,
    titulo: 'Próximamente',
    genero: 'Drama',
    anio: 2026,
    imagen: 'assets/img/pelicula_1.jpg',
    sinopsis: 'Una historia por contar.',
  );
  print(estreno);

  // Datos incompletos: fromMap completa con valores por defecto
  final desdeMapa = Pelicula.fromMap({'id': 7, 'titulo': 'Sin datos', 'anio': 2001});
  print('${desdeMapa.genero} / ${desdeMapa.calificacion}');

  final valorada = estreno.copyWith(calificacion: 9.1);
  print('Original: ${estreno.calificacion} · Copia: ${valorada.calificacion}');

  print(valorada.toMap());
}
```

**Tu turno:**
* Pasa un `Map` con `'anio': '2001'` (texto) y lee el error de tipo. ¿Dónde conviene validarlo?
* Agrega a la clase un getter `bool get esEstreno => calificacion == 0`.
* Crea una `extension` sobre `Pelicula` con el método `String ficha()` que devuelva una línea resumida.

#### Ejercicio 3: Filtros y orden (`03_filtros.dart`)

```dart
import 'package:clase07_flutter/data/peliculas.dart';
import 'package:clase07_flutter/logica/catalogo.dart';

void main() {
  final criterio = todos([
    desdeAnio(2010),
    conCalificacionMinima(8.0),
  ]);
  final seleccion = filtrar(peliculas, criterio);
  print('Cumplen: ${seleccion.titulos}');

  for (final orden in Orden.values) {
    final lista = ordenar(peliculas, orden, descendente: true);
    print('${orden.etiqueta}: ${lista.titulos}');
  }

  print('Promedio: ${promedioCalificacion(peliculas).toStringAsFixed(2)}');
  print('Mejor: ${mejorCalificada(peliculas)}');
  print('Vacía -> ${mejorCalificada([])}');

  agruparPorGenero(peliculas).forEach((genero, lista) {
    print('$genero: ${lista.length}');
  });
}
```

**Tu turno:**
* Crea el criterio `delGenero(List<String> generos)` que acepte varios géneros.
* Agrega la función `List<Pelicula> topN(List<Pelicula> lista, int n)`.
* Verifica que `peliculas` no cambió de orden después de `ordenar`.

#### Ejercicio 4: `Future` y errores (`04_future.dart`)

```dart
import 'package:clase07_flutter/logica/carga.dart';

Future<void> main() async {
  final reloj = Stopwatch()..start();
  print('1. Pidiendo el catálogo...');

  try {
    final lista = await cargarPeliculas();
    print('2. Llegaron ${lista.length} películas (${reloj.elapsedMilliseconds} ms)');
  } on ErrorDeCarga catch (e) {
    print('Error: ${e.mensaje}');
  } finally {
    print('3. Fin del primer intento');
  }

  try {
    await cargarPeliculas(fallar: true);
  } on ErrorDeCarga catch (e) {
    print('Falló como se esperaba: ${e.mensaje}');
  }

  // Dos cargas a la vez: tardan lo de una, no lo de dos
  reloj.reset();
  final resultados = await Future.wait([
    cargarPeliculas(espera: const Duration(seconds: 1)),
    cargarPeliculas(espera: const Duration(seconds: 1)),
  ]);
  print('Dos cargas en ${reloj.elapsedMilliseconds} ms: '
      '${resultados.map((r) => r.length).toList()}');
}
```

**Tu turno:**
* Quita el `await` de la primera llamada y observa qué se imprime. Explica por qué.
* Agrega `.timeout(const Duration(seconds: 1))` a una carga de 3 segundos y atrapa `TimeoutException` (`import 'dart:async';`).
* Escribe `Future<List<Pelicula>> cargarConReintentos(int intentos)` que repita la carga si falla.

#### Ejercicio 5: `Stream` (`05_stream.dart`)

```dart
import 'package:clase07_flutter/logica/carga.dart';

Future<void> main() async {
  print('Recibiendo películas una a una...');
  var total = 0;

  await for (final pelicula in emitirPeliculas()) {
    total++;
    print('  #$total: $pelicula');
  }
  print('Stream cerrado. Total: $total');

  // Con listen hay que guardar y cancelar la suscripción
  final suscripcion = emitirPeliculas(cada: const Duration(milliseconds: 200))
      .listen((p) => print('listen -> ${p.titulo}'));
  await Future.delayed(const Duration(milliseconds: 500));
  await suscripcion.cancel();
  print('Suscripción cancelada');
}
```

**Tu turno:**
* Usa `.where` y `.map` sobre el `Stream` para emitir solo los títulos con calificación mayor a 8.
* Crea un `Stream<int> cuentaRegresiva(int desde)` con `async*` que emita de `desde` a `0` cada segundo.
* Usa `.take(2)` y comprueba que el `Stream` se cierra solo.

Cuando tengas los cinco scripts funcionando:

```bash
git add .
git commit -m "feat: agregar carga simulada y ejercicios de dart avanzado"
```

### Paso 6: Analizar y documentar

```bash
flutter analyze
dart run ejercicios_dart/03_filtros.dart
dart run ejercicios_dart/04_future.dart
```

Toma `docs/salida-dart.png` con la salida de los dos últimos. En el `README.md` del proyecto agrega la tabla de funciones:

```markdown
## Funciones de la lógica
| Función | Firma | Qué hace |
| :--- | :--- | :--- |
| `filtrar` | `List<Pelicula> Function(List<Pelicula>, Criterio)` | Devuelve las que cumplen el criterio |
| `ordenar` | ... | Copia ordenada, la original no cambia |
| ... | ... | ... |
```

```bash
git add .
git commit -m "docs: agregar tabla de funciones y salida de los scripts"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

---

## Ejemplo y otras alternativas

### Ejemplo de referencia (CineMóvil)

* **Criterios:** género, año mínimo, calificación mínima y texto, combinables con `todos`.
* **Carga:** 2 segundos de espera, fallo opcional y un `Stream` que va entregando películas.
* **Salida esperada del script 04:** un primer mensaje inmediato, el segundo tras unos 2000 ms, y las dos cargas simultáneas en cerca de 1000 ms.

### Otras alternativas técnicas

1. **`Completer`:** crea un `Future` que se completa manualmente; útil para envolver código con callbacks.
2. **`StreamController`:** un `Stream` donde tú decides cuándo emitir (base de varias soluciones de estado).
3. **Records:** `(String, int) resumen(Pelicula p) => (p.titulo, p.anio);` devuelve varios valores sin crear una clase.
4. **`Iterable` perezoso:** al encadenar `where` y `map` sobre listas enormes no se crean listas intermedias hasta `toList()`.
5. **`compute` / `Isolate`:** mover cálculos pesados fuera del hilo de la interfaz. Se explica aparte, pues requiere Flutter.

### Retos opcionales

1. Haz `ordenar` con un **segundo criterio de desempate** (por título si la calificación es igual).
2. Implementa `Map<int, Pelicula> indexarPorId(List<Pelicula>)` y usa `??` al consultar un id inexistente.
3. Escribe pruebas en `test/logica_test.dart` con `package:flutter_test` y ejecútalas con `flutter test`.
4. Simula una carga que falle las dos primeras veces y funcione a la tercera, y usa `cargarConReintentos`.

---

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

- [ ] `Pelicula` con constructor con nombre, `fromMap`, `toMap` y `copyWith`.
- [ ] 3 criterios o más como closures y combinación con `todos`.
- [ ] `ordenar` no modifica la lista original; `promedioCalificacion` y `mejorCalificada` toleran listas vacías.
- [ ] `cargarPeliculas` con retardo y fallo, `Stream` consumido con `await for`.
- [ ] Los 5 scripts corren con `dart run` y tienen "Tu turno" completo.
- [ ] `flutter analyze` sin errores.
- [ ] `docs/salida-dart.png`, tabla de funciones y mínimo 3 commits.

### Errores frecuentes

* **`Instance of 'MappedListIterable<...>'` al imprimir:** falta `.toList()` después de `map` o `where`.
* **`Bad state: No element`:** usaste `reduce`, `first` o `last` con una lista vacía. Comprueba `isEmpty` o usa `fold`.
* **`Unsupported operation: Cannot modify an unmodifiable list`:** intentaste ordenar o agregar a una lista `const` (como `peliculas`). Trabaja sobre una copia: `[...peliculas]` o `List.of(peliculas)`.
* **Los resultados llegan en un orden raro:** falta un `await`, o lo usaste dentro de un `forEach`. Con `await` dentro de un ciclo usa `for`.
* **`The 'await' expression can only be used in an 'async' function`:** marca la función con `async` (y su tipo de retorno como `Future`).
* **Aviso `unawaited_futures`:** llamaste a una función asíncrona sin esperarla. Agrega `await` o, si es intencional, `unawaited(...)` de `dart:async`.
* **`type 'String' is not a subtype of type 'int' in type cast`:** el `Map` trae otro tipo del que declaraste con `as`.
* **`Bad state: Stream has already been listened to`:** un `Stream` de una sola suscripción se escuchó dos veces. Vuelve a llamar la funciClase 09: Estado Compartido con Providerón que lo crea.
* **El script no termina:** hay un `Stream` abierto o una suscripción sin cancelar.
* **`Target of URI doesn't exist: 'package:clase07_flutter/...'`:** el nombre del paquete no coincide con `name:` en `pubspec.yaml`, o falta `flutter pub get`.
* **`dart run` falla con `dart:ui` o `material.dart`:** el archivo importado depende de Flutter. Importa solo `models`, `data` y `logica`.