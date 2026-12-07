# Clase 07: Dart Avanzado, Colecciones y Programación Asíncrona (`async/await`)

En esta clase se profundiza en Dart para separar la lógica del catálogo de la interfaz. Se practican colecciones, funciones componibles, ordenamiento, modelos inmutables y operaciones asíncronas con `Future` y `Stream`.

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

Profundizar en Dart para que la lógica del negocio viva en **funciones puras, desacopladas y fáciles de probar**, separadas de los widgets de interfaz. Se aplican **funciones de orden superior y closures**, métodos de colecciones (`where`, `map`, `reduce`, `fold`, `sort`, `any`, `every`), **constructores con nombre**, `copyWith`, `extension` y **programación asíncrona** (`Future`, `async/await`, manejo de excepciones y `Stream`), preparando la arquitectura de datos para conectar la vista de lista con el detalle de cada elemento.

Al finalizar la sesión, el catálogo contará con filtros componibles, ordenamiento inmutable y una **simulación de carga con retardo y fallo controlado**, todo ejecutable desde consola mediante `dart run`.

### Cambio pedagógico

Esta clase introduce la lógica pura como un laboratorio independiente de la interfaz. También puede usarse el dominio del juego social para practicar, por ejemplo, filtros de actividades, ordenamiento por puntos y carga asíncrona de turnos. El resultado debe ser una función predecible y testeable, no una pantalla nueva.

### Ejercicio asignado: Motor lógico de un torneo

Esta clase empieza desde cero con `flutter create torneo_logico`. Implementa participantes, fases, puntuaciones y cierres de ronda como lógica pura y crea un formulario funcional para registrar o configurar una ronda. Practica funciones, colecciones, modelos, `Future` y estados de interfaz; no continúes una app anterior.

> **Requisito técnico:** Flutter 3.35 o superior (Dart 3.x: se emplean `switch` como expresión y `enum` con campos).

---

## Tarea

### Registro y lógica de un torneo

Crea desde cero un proyecto nuevo llamado `torneo_logico`. El trabajo combina la capa de dominio y datos (`lib/models/`, `lib/logica/`) con un formulario que permite registrar participantes o configurar una ronda.

### Requisitos obligatorios del entregable

1. **Modelo ampliado (`lib/models/participante.dart`):** Implementar constructor con nombre, `fromMap`, `toMap` y `copyWith`, garantizando valores por defecto seguros ante datos incompletos.
2. **Filtrado componible (`lib/logica/torneo.dart`):** Definir al menos 3 criterios como closures y una función combinadora que evalúe múltiples criterios sin alterar la lista original.
3. **Ordenamiento inmutable y agregaciones:** Ordenar participantes por nombre y puntuación sobre una copia, calcular promedios con `fold` y controlar listas vacías.
4. **Carga asíncrona y flujo de datos (`lib/logica/carga.dart`):** Implementar `Future` con retardo y excepción propia, además de un `Stream` opcional para cambios progresivos.
5. **Formulario funcional:** Crear un `Form` con mínimo 4 campos: nombre, categoría o fase, puntuación y participantes/equipos. Liberar los controladores en `dispose()`.
6. **UX Writing y prevención de errores:** Usar etiquetas persistentes, instrucciones breves, mensajes accionables y límites válidos; no depender solo del marcador de posición.
7. **Estados completos:** Diferenciar inicial, escribiendo, validando, éxito, error de validación y estado vacío o sin participantes.
8. **Validación y evaluación UX:** Implementar al menos 3 validadores, uno cruzado, probar el formulario con al menos una persona y documentar una mejora aplicada.
9. **Scripts de verificación (`ejercicios_dart/`):** Crear y ejecutar los 5 scripts con `dart run`, resolviendo cada sección "Tu turno".
10. **Control de versiones y documentación:** Registrar mínimo 3 commits semánticos, excluir `build/` y `.dart_tool/`, guardar capturas en `docs/` y documentar funciones y decisiones UX.

> **Alcance de la sesión:** En esta clase se construye y valida la lógica pura en Dart. La reactividad en pantalla con `setState` corresponde a la **Clase 08**, y el consumo asíncrono en widgets con `FutureBuilder` / `StreamBuilder` a la **Clase 12**.

---

## Fundamentos UX/UI

Aunque esta clase se concentra en la lógica y los datos, su diseño impacta la experiencia de la app:

- **Resultados predecibles:** filtros combinables y ordenamientos deben producir resultados consistentes y no alterar accidentalmente los datos originales.
- **Feedback de carga:** las operaciones asíncronas deben distinguir carga, éxito y error para que la espera no parezca una interfaz bloqueada.
- **Resiliencia:** ante datos incompletos o fallos de carga, comunica el problema de forma comprensible y conserva opciones para reintentar.
- **Coherencia:** los modelos y las funciones de dominio deben representar claramente la información que las pantallas presentan al usuario.
- **UX Writing:** los mensajes deben explicar qué ocurrió y cómo corregirlo. Ejemplo: "La puntuación máxima es 100. Ingresa un número entre 0 y 100".
- **Prevención de errores:** limita opciones imposibles con menús, rangos y validación cruzada antes del envío.
- **Etiquetas accesibles:** conserva etiquetas visibles y asociadas al campo; no uses el marcador de posición como reemplazo.
- **Estados completos:** el usuario debe reconocer si el formulario está inicial, incompleto, validando, guardado o fallido.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Modelo y constructores** | Incluye `fromMap`, `toMap`, `copyWith` y un constructor con nombre; `fromMap` tolera datos faltantes con `??` y conversión segura de tipos. | Falta uno de los métodos o `fromMap` falla ante claves ausentes. | Conserva únicamente el constructor posicional/nombrado original. | No modifica el modelo. | **/ 1.0** |
| **2. Filtrado (Clean Code)** | Implementa $\ge 3$ criterios como closures, los combina con `every` y mantiene intacta la colección original. | Usa condicionales `if` repetitivos sin closures o implementa menos de 3 criterios. | Muta la lista original al filtrar o mezcla lógica con UI. | No implementa filtros. | **/ 1.0** |
| **3. Orden y cálculos** | Ordena en ambos sentidos sobre una copia, usa `fold` controlando listas vacías y agrupa correctamente por género. | Ordena la lista original o lanza excepción con listas vacías. | Solo ordena en un sentido o presenta errores de cálculo. | No implementa orden ni cálculos. | **/ 1.0** |
| **4. Asincronía (`Future` / `Stream`)** | `Future` con retardo y excepción propia capturada con `try/catch/finally`; `Stream` consumido con `await for` y uso correcto de `await`. | Implementa `Future`, pero omite manejo de errores o el `Stream`. | Usa `then` sin sincronizar o imprime resultados antes de completarse el `Future`. | No hay simulación asíncrona. | **/ 1.0** |
| **5. UX, formulario y evidencias** | Formulario completo con estados inicial, válido, error y éxito; UX Writing accionable, etiquetas accesibles y prueba breve documentada. | El formulario funciona, pero falta un estado, una etiqueta o la evidencia de prueba. | Hay validaciones, pero mensajes confusos, estado vacío de error o controles difíciles de identificar. | No presenta formulario evaluable ni evidencias. | **/ 1.0** |

---

## Dinámica de clase

### "El Mapa de tu App"

- **Duración sugerida:** 120 minutos
- **Modalidad:** Demostración guiada + laboratorio incremental + reto de cierre en aula

### Cronograma de la sesión

1. **Bloque 1: Arquitectura de datos y ejecución asíncrona (15 min)**
   - Trazado del "mapa" de responsabilidades de la app: separación entre **Modelo**, **Lógica de dominio**, **Fuente de datos** y **UI**.
   - Ejercicio de predicción: análisis del orden de ejecución en consola frente a operaciones con `await` y sin `await`.
2. **Bloque 2: Colecciones y funciones de orden superior (25 min)**
   - Transformación y filtrado declarativo (`where`, `map`, `fold`, `reduce`, `every`, `any`) e inmutabilidad al ordenar.
3. **Bloque 3: Modelado robusto en Dart 3 (20 min)**
   - Constructores con nombre, `factory`, `copyWith`, `extension` y `enum` con propiedades.
4. **Bloque 4: Asincronía, excepciones y `Stream` (30 min)**
   - Implementación de `Future.delayed`, excepciones personalizadas y flujos con `async*` / `yield`.
   - *Checkpoint en aula:* explicar con palabras propias por qué `main` retorna `Future<void>` al usar `await` y qué ocurre si una excepción asíncrona no se captura.
5. **Bloque 5: Práctica guiada y sección "Tu turno" (25 min)**
   - Ejecución y extensión de los 5 scripts de prueba en `ejercicios_dart/`.
   - Diseño breve del formulario y selección de estados inicial, validación, éxito y error.
6. **Bloque 6: Análisis estático, Git y cierre (5 min)**
   - Validación con `flutter analyze`, prueba del formulario con una persona, registro de una mejora y revisión del checklist.

---

## Fundamentos teóricos

### 1. Funciones como ciudadanos de primera clase y closures

En Dart, toda función es un objeto: puede asignarse a variables, pasarse como parámetro o retornarse como resultado. Una función que **recibe o devuelve otra función** se denomina **función de orden superior**.

```dart
typedef Criterio = bool Function(Pelicula p); // Alias de firma para mayor legibilidad

Criterio desdeAnio(int anio) => (p) => p.anio >= anio; // Retorna una closure
```

Una **closure** es una función que captura y conserva el acceso a las variables del ámbito léxico donde fue creada: al invocar `desdeAnio(2010)`, la función devuelta "recuerda" el umbral `2010` para evaluarlo posteriormente sobre cada película.

---

### 2. Métodos esenciales de colecciones

| Método | Propósito | Tipo de retorno |
| :--- | :--- | :--- |
| `where(f)` | Filtra los elementos que satisfacen el predicado | `Iterable<T>` |
| `map(f)` | Proyecta o transforma cada elemento | `Iterable<R>` |
| `any(f)` / `every(f)` | Verifica si alguno o todos cumplen la condición | `bool` |
| `firstWhere(f, orElse: ...)` | Obtiene el primer elemento que coincide | `T` |
| `reduce(f)` | Combina elementos en un único valor del mismo tipo | `T` |
| `fold(inicial, f)` | Acumula elementos partiendo de un valor inicial y tipo libre | `R` |
| `sort(f)` | Ordena **in-place** (muta la lista receptora) | `void` |
| `take(n)` / `skip(n)` | Toma los primeros $n$ o omite los primeros $n$ elementos | `Iterable<T>` |
| `expand(f)` | Aplana colecciones anidadas en una sola secuencia | `Iterable<R>` |
| `toList()` / `toSet()` | Materializa el `Iterable` en memoria | `List<T>` / `Set<T>` |

#### Cuatro fuentes frecuentes de errores con colecciones

- **Evaluación perezosa (*lazy*):** `where` y `map` devuelven un `Iterable` que no se ejecuta hasta que se recorre o materializa con `.toList()`.
- **Mutabilidad de `sort`:** `sort` altera la lista original y retorna `void`. Para preservar la inmutabilidad: `final copia = [...lista]..sort(...);`.
- **Lista vacía en `reduce`:** `reduce` lanza `StateError` si la colección está vacía. Usa `fold` con un valor inicial seguro cuando el resultado pueda ser cero.
- **Estabilidad del ordenamiento:** `sort` no garantiza conservar el orden relativo entre elementos empatados; si se requiere determinismo, define un segundo criterio de desempate.

```dart
final titulos = peliculas
    .where((p) => p.anio >= 2010)
    .map((p) => p.titulo)
    .toList();

final suma = peliculas.fold<double>(0, (acc, p) => acc + p.calificacion);
```

**Operadores útiles de colección:** propagación (`[...a, ...b]`), `if` y `for` dentro de literales (`[if (activo) 'Estreno', for (final p in lista) p.titulo]`) y conversión a `Set` para deduplicar (`lista.toSet().toList()`).

---

### 3. Modelado de clases y utilidades en Dart 3

| Recurso | Propósito | Ejemplo |
| :--- | :--- | :--- |
| **Constructor con nombre** | Expresar intenciones claras al instanciar | `Pelicula.estreno(...)` |
| **Lista de inicialización** | Inicializar campos `final` antes del cuerpo | `: calificacion = 0` |
| **`factory`** | Controlar la construcción, validar o mapear datos externos | `factory Pelicula.fromMap(...)` |
| **`copyWith`** | Simular inmutabilidad generando copias modificadas | `p.copyWith(calificacion: 9.0)` |
| **`extension`** | Añadir getters o métodos a tipos existentes sin herencia | `lista.titulos` |
| **Enum con campos** | Representar opciones finitas asociadas a metadatos | `Orden.anio.etiqueta` |

---

### 4. Programación asíncrona: `Future`, `async` y `await`

Las operaciones de red o almacenamiento no deben bloquear el hilo principal de la interfaz. Un `Future<T>` representa un valor (o un error) que estará disponible en un instante posterior.

| Concepto | Descripción |
| :--- | :--- |
| `Future<T>` | Promesa de un resultado futuro de tipo `T` |
| `async` | Habilita el uso de `await` dentro de la función y envuelve su retorno en un `Future` |
| `await` | Suspende la ejecución de la función actual hasta que el `Future` se resuelva |
| `Future.delayed(d)` | Crea un `Future` que se completa tras la duración `d` |
| `Future.wait([...])` | Ejecuta múltiples `Future` en paralelo y espera a que todos terminen |
| `timeout(d)` | Lanza `TimeoutException` si el `Future` excede el tiempo límite |

```dart
Future<void> main() async {
  print('1. Solicitando catálogo...');
  final lista = await cargarPeliculas(); // Espera sin bloquear el entorno
  print('2. Recibidas ${lista.length} películas');
}
```

#### Manejo de excepciones asíncronas

```dart
try {
  final lista = await cargarPeliculas(fallar: true);
  print(lista.length);
} on ErrorDeCarga catch (e) {
  print('Fallo controlado: ${e.mensaje}');
} finally {
  print('Operación finalizada');
}
```

> **Regla crítica:** Si llamas a una función `async` sin `await`, obtienes una instancia de `Future` sin resolver y cualquier excepción interna quedará sin capturar en ese punto.

---

### 5. Flujos continuos de datos: `Stream`

| Característica | `Future<T>` | `Stream<T>` |
| :--- | :--- | :--- |
| **Cantidad de eventos** | Un único valor o error | Cero, uno o múltiples valores en el tiempo |
| **Caso de uso típico** | Consultar un catálogo o detalle | Mensajes en tiempo real, sensores, progreso |
| **Consumo** | `await` | `await for` o `.listen(...)` |
| **Producción** | `async` / `return` | `async*` / `yield` |

```dart
Stream<int> contar() async* {
  for (var i = 1; i <= 3; i++) {
    await Future.delayed(const Duration(milliseconds: 300));
    yield i;
  }
}

await for (final n in contar()) {
  print(n);
}
```

> Si utilizas `.listen(...)`, almacena la `StreamSubscription` y llama a `await suscripcion.cancel()` al terminar para evitar fugas de memoria.

---

## Guía paso a paso

### Paso 1: Preparar el proyecto base

Crea desde cero el proyecto asignado. No copies carpetas ni código de clases anteriores.

```bash
flutter create torneo_logico
cd torneo_logico
flutter pub get
git init
git add .
git commit -m "chore: iniciar proyecto desde base de clase 06"
```

> **Nota de ejecución:** Los scripts en `ejercicios_dart/` importan tus archivos con `package:clase07_flutter/...`. Para que funcionen con `dart run`, los archivos importados (`models`, `data`, `logica`) **no deben importar `package:flutter/material.dart`**.

---

### Paso 2: Ampliar el modelo (`lib/models/pelicula.dart`)

Conserva los atributos y el constructor principal de `Pelicula`, y añade el constructor con nombre, serialización y `copyWith`:

```dart
  // Constructor con nombre para estrenos sin calificación registrada
  const Pelicula.estreno({
    required this.id,
    required this.titulo,
    required this.genero,
    required this.anio,
    required this.imagen,
    required this.sinopsis,
  }) : calificacion = 0;

  // Constructor factory desde un mapa (ej. respuesta JSON decodificada)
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

**Claves de diseño:**
- `(mapa['calificacion'] as num?)?.toDouble() ?? 0` evita fallos cuando un origen JSON entrega enteros (`8`) en lugar de decimales (`8.0`).
- `copyWith` omite `id` para preservar la identidad inmutable de la entidad.

---

### Paso 3: Implementar la lógica del catálogo (`lib/logica/catalogo.dart`)

Crea la carpeta `lib/logica/` y dentro el archivo `catalogo.dart`:

```dart
import '../models/pelicula.dart';

typedef Criterio = bool Function(Pelicula p);

// Criterios construidos como closures
Criterio porGenero(String genero) => (p) => p.genero == genero;
Criterio desdeAnio(int anio) => (p) => p.anio >= anio;
Criterio conCalificacionMinima(double minima) =>
    (p) => p.calificacion >= minima;
Criterio conTexto(String texto) =>
    (p) => p.titulo.toLowerCase().contains(texto.trim().toLowerCase());

/// Combina múltiples criterios (AND lógico).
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

/// Retorna una nueva lista ordenada sin mutar la colección original.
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
  final suma =
      lista.fold<double>(0, (acumulado, p) => acumulado + p.calificacion);
  return suma / lista.length;
}

Pelicula? mejorCalificada(List<Pelicula> lista) {
  if (lista.isEmpty) return null;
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

Registra el avance en Git:

```bash
git add .
git commit -m "feat: ampliar modelo Pelicula y agregar logica de filtrado y orden"
```

---

### Paso 4: Implementar la carga asíncrona (`lib/logica/carga.dart`)

Crea `lib/logica/carga.dart` para simular peticiones remotas y emisión por flujo:

```dart
import '../data/peliculas.dart';
import '../models/pelicula.dart';

class ErrorDeCarga implements Exception {
  final String mensaje;
  const ErrorDeCarga(this.mensaje);

  @override
  String toString() => 'ErrorDeCarga: $mensaje';
}

/// Simula la descarga del catálogo completo con retardo y fallo opcional.
Future<List<Pelicula>> cargarPeliculas({
  Duration espera = const Duration(seconds: 2),
  bool fallar = false,
}) async {
  await Future.delayed(espera);
  if (fallar) throw const ErrorDeCarga('No se pudo conectar con el servidor');
  return List.of(peliculas);
}

/// Emite las películas de forma progresiva cada cierto intervalo.
Stream<Pelicula> emitirPeliculas({
  Duration cada = const Duration(milliseconds: 500),
}) async* {
  for (final p in peliculas) {
    await Future.delayed(cada);
    yield p;
  }
}
```

---

### Paso 5: Crear y ejecutar los scripts de práctica (`ejercicios_dart/`)

Crea la carpeta `ejercicios_dart/` en la raíz del proyecto y ejecuta cada archivo con `dart run ejercicios_dart/<archivo>.dart`.

#### 1. `ejercicios_dart/01_colecciones.dart`

```dart
import 'package:clase07_flutter/data/peliculas.dart';

void main() {
  final titulos = peliculas.map((p) => p.titulo).toList();
  print('Títulos: $titulos');

  final recientes = peliculas.where((p) => p.anio >= 2015).toList();
  print('Desde 2015: ${recientes.length}');

  final hayClasica = peliculas.any((p) => p.anio < 1990);
  final todasBuenas = peliculas.every((p) => p.calificacion >= 7);
  print('¿Alguna clásica? $hayClasica · ¿Todas >= 7? $todasBuenas');

  final suma = peliculas.fold<double>(0, (acc, p) => acc + p.calificacion);
  final promedio = peliculas.isEmpty ? 0.0 : suma / peliculas.length;
  print('Promedio: ${promedio.toStringAsFixed(2)}');

  final copia = [...peliculas]
    ..sort((a, b) => b.calificacion.compareTo(a.calificacion));
  print('Mejor: ${copia.first}');
  print('Original intacta: ${peliculas.first}');

  final top3 = copia.take(3).map((p) => p.titulo).toList();
  print('Top 3: $top3');
}
```

**Tu turno:**
- Imprime los títulos en mayúsculas ordenados alfabéticamente sin alterar `peliculas`.
- Obtén con `reduce` la película más antigua y documenta en un comentario qué ocurre si la lista está vacía.
- Usa `expand` para construir una sola lista con todas las palabras de todos los títulos.

---

#### 2. `ejercicios_dart/02_clases.dart`

```dart
import 'package:clase07_flutter/models/pelicula.dart';

void main() {
  const estreno = Pelicula.estreno(
    id: 100,
    titulo: 'Próximamente',
    genero: 'Drama',
    anio: 2026,
    imagen: 'assets/img/pelicula_1.jpg',
    sinopsis: 'Una historia por descubrir.',
  );
  print(estreno);

  final desdeMapa = Pelicula.fromMap({
    'id': 7,
    'titulo': 'Sin datos completos',
    'anio': 2001,
  });
  print('${desdeMapa.genero} / ${desdeMapa.calificacion}');

  final valorada = estreno.copyWith(calificacion: 9.1);
  print('Original: ${estreno.calificacion} · Copia: ${valorada.calificacion}');
  print(valorada.toMap());
}
```

**Tu turno:**
- Prueba pasar `'anio': '2001'` (como `String`) a `Pelicula.fromMap`, observa el error en tiempo de ejecución y explica cómo lo prevendrías con `int.tryParse`.
- Añade al modelo el getter `bool get esEstreno => calificacion == 0;`.
- Crea una `extension` sobre `Pelicula` con un método `String ficha()` que retorne un resumen formateado.

---

#### 3. `ejercicios_dart/03_filtros.dart`

```dart
import 'package:clase07_flutter/data/peliculas.dart';
import 'package:clase07_flutter/logica/catalogo.dart';

void main() {
  final criterio = todos([
    desdeAnio(2010),
    conCalificacionMinima(8.0),
  ]);
  final seleccion = filtrar(peliculas, criterio);
  print('Cumplen criterios: ${seleccion.titulos}');

  for (final orden in Orden.values) {
    final lista = ordenar(peliculas, orden, descendente: true);
    print('${orden.etiqueta}: ${lista.titulos}');
  }

  print('Promedio: ${promedioCalificacion(peliculas).toStringAsFixed(2)}');
  print('Mejor: ${mejorCalificada(peliculas)}');
  print('Lista vacía -> ${mejorCalificada([])}');

  agruparPorGenero(peliculas).forEach((genero, lista) {
    print('$genero: ${lista.length}');
  });
}
```

**Tu turno:**
- Implementa la closure `Criterio enGeneros(List<String> generos)` para filtrar películas que pertenezcan a cualquiera de los géneros indicados.
- Crea la función `List<Pelicula> topN(List<Pelicula> lista, int n)` ordenada por calificación descendente.
- Comprueba en consola que el primer elemento de `peliculas` sigue siendo el mismo después de ejecutar `ordenar`.

---

#### 4. `ejercicios_dart/04_future.dart`

```dart
import 'package:clase07_flutter/logica/carga.dart';

Future<void> main() async {
  final reloj = Stopwatch()..start();
  print('1. Solicitando catálogo...');

  try {
    final lista = await cargarPeliculas();
    print('2. Llegaron ${lista.length} películas (${reloj.elapsedMilliseconds} ms)');
  } on ErrorDeCarga catch (e) {
    print('Error controlado: ${e.mensaje}');
  } finally {
    print('3. Fin del primer intento');
  }

  try {
    await cargarPeliculas(fallar: true);
  } on ErrorDeCarga catch (e) {
    print('Fallo esperado: ${e.mensaje}');
  }

  // Ejecución concurrente: tarda aproximadamente lo de una sola petición
  reloj.reset();
  final resultados = await Future.wait([
    cargarPeliculas(espera: const Duration(seconds: 1)),
    cargarPeliculas(espera: const Duration(seconds: 1)),
  ]);
  print(
    'Dos cargas concurrentes en ${reloj.elapsedMilliseconds} ms: '
    '${resultados.map((r) => r.length).toList()}',
  );
}
```

**Tu turno:**
- Elimina temporalmente el primer `await`, observa la salida en consola y explica por qué cambia el orden de los mensajes.
- Encadena `.timeout(const Duration(seconds: 1))` a una carga de 3 segundos y captura `TimeoutException` (`import 'dart:async';`).
- Implementa `Future<List<Pelicula>> cargarConReintentos(int maxIntentos)` que reintente la descarga ante un `ErrorDeCarga`.

---

#### 5. `ejercicios_dart/05_stream.dart`

```dart
import 'package:clase07_flutter/logica/carga.dart';

Future<void> main() async {
  print('Recibiendo películas progresivamente...');
  var total = 0;

  await for (final pelicula in emitirPeliculas()) {
    total++;
    print('  #$total: $pelicula');
  }
  print('Stream cerrado. Total recibido: $total');

  // Uso de listen con cancelación explícita
  final suscripcion = emitirPeliculas(cada: const Duration(milliseconds: 200))
      .listen((p) => print('listen -> ${p.titulo}'));

  await Future.delayed(const Duration(milliseconds: 500));
  await suscripcion.cancel();
  print('Suscripción cancelada correctamente');
}
```

**Tu turno:**
- Transforma el `Stream` usando `.where` y `.map` para emitir únicamente los títulos de películas con calificación mayor a `8.0`.
- Implementa `Stream<int> cuentaRegresiva(int desde)` con `async*` que emita desde `desde` hasta `0` con intervalos de 1 segundo.
- Limita la emisión con `.take(2)` y verifica que el ciclo `await for` finaliza automáticamente.

Registra los scripts completados en Git:

```bash
git add .
git commit -m "feat: agregar carga asincrona y scripts de practica en Dart"
```

---

### Paso 6: Análisis estático, evidencias y cierre

Ejecuta el analizador de Dart/Flutter y corre los scripts requeridos para capturar la evidencia:

```bash
flutter analyze
dart run ejercicios_dart/03_filtros.dart
dart run ejercicios_dart/04_future.dart
```

1. Guarda la captura de la terminal en `docs/salida-dart.png`.
2. Añade al `README.md` de tu repositorio la tabla con las firmas implementadas:

```markdown
### Funciones de la lógica

| Función | Firma | Descripción |
| :--- | :--- | :--- |
| `filtrar` | `List<Pelicula> Function(List<Pelicula>, Criterio)` | Filtra la lista según un predicado sin mutarla |
| `ordenar` | `List<Pelicula> Function(List<Pelicula>, Orden, {bool descendente})` | Devuelve una copia ordenada por el campo indicado |
| `promedioCalificacion` | `double Function(List<Pelicula>)` | Calcula el promedio usando `fold` con control de lista vacía |
| `mejorCalificada` | `Pelicula? Function(List<Pelicula>)` | Retorna la película con mayor puntaje o `null` si está vacía |
| `agruparPorGenero` | `Map<String, List<Pelicula>> Function(List<Pelicula>)` | Agrupa las películas en un mapa indexado por género |
| `cargarPeliculas` | `Future<List<Pelicula>> Function({Duration espera, bool fallar})` | Simula una consulta asíncrona con retardo y fallo opcional |
| `emitirPeliculas` | `Stream<Pelicula> Function({Duration cada})` | Emite las películas de forma secuencial en un `Stream` |
```

3. Sube los cambios finales a GitHub:

```bash
git add .
git commit -m "docs: agregar tabla de firmas y captura de ejecucion"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

---

## Alternativas y retos opcionales

### Ejemplo de referencia

En una aplicación de catálogo como **CineMóvil**, esta arquitectura permite que toda la lógica de negocio sea independiente del framework visual:
- **Criterios componibles:** `todos([porGenero('Ciencia Ficción'), desdeAnio(2015), conCalificacionMinima(8.0)])` produce un filtro reutilizable tanto en consola como en futuros controladores de estado.
- **Tiempos esperados en `04_future.dart`:** el primer mensaje aparece en `0 ms`, la carga individual responde alrededor de `2000 ms`, y las dos cargas concurrentes con `Future.wait` finalizan cerca de `1000 ms` (no `2000 ms`).

### Otras alternativas técnicas

1. **Records y desestructuración (Dart 3):** `(String titulo, double nota) resumen(Pelicula p) => (p.titulo, p.calificacion);` permite devolver múltiples valores tipados sin declarar clases auxiliares.
2. **`Completer<T>`:** Útil para convertir APIs basadas en callbacks antiguos en un `Future<T>` moderno.
3. **`StreamController<T>`:** Permite emitir eventos imperativamente hacia uno o varios oyentes (fundamento de arquitecturas reactivas).
4. **Evaluación perezosa (`Iterable`):** Encadenar `.where(...).map(...).take(5)` evita crear listas intermedias en colecciones extensas hasta el `.toList()` final.
5. **`Isolate.run` / `compute`:** Para parsear archivos JSON masivos o ejecutar cálculos intensivos en segundo plano sin afectar los 60/120 FPS de la interfaz en Flutter.

### Retos opcionales

1. **Desempate determinista en `ordenar`:** Si dos participantes tienen la misma puntuación, desempata alfabéticamente por nombre.
2. **Índice en tiempo constante ($O(1)$):** Implementa `Map<int, Participante> indexarPorId(List<Participante> lista)` para preparar búsquedas rápidas.
3. **Pruebas unitarias reales:** Crea `test/torneo_test.dart` usando `package:flutter_test` y verifica filtros, inmutabilidad y excepciones con `flutter test`.
4. **Resiliencia ante fallos:** Implementa `cargarConReintentos` y pruébalo con una función que falle las dos primeras llamadas y responda en la tercera.

---

## Checklist y solución de errores

### Checklist antes de entregar

- [ ] `Participante` implementa constructor con nombre, `fromMap`, `toMap` y `copyWith`.
- [ ] Existen al menos 3 criterios como closures y la función combinadora `todos`.
- [ ] `ordenar` devuelve una copia sin mutar la lista; los cálculos manejan listas vacías.
- [ ] `cargarParticipantes` incluye retardo y excepción propia; el flujo opcional se consume con `await for`.
- [ ] El formulario tiene mínimo 4 campos, controladores con `dispose()` y al menos 3 validadores.
- [ ] Mensajes de error explican el problema y cómo corregirlo; las etiquetas son visibles y accesibles.
- [ ] Se muestran estados inicial, escribiendo, validación, éxito y error.
- [ ] Una persona prueba el formulario y el README registra observación y ajuste aplicado.
- [ ] Los 5 archivos de `ejercicios_dart/` ejecutan con `dart run` y resuelven la sección **"Tu turno"**.
- [ ] `flutter analyze` finaliza sin errores ni advertencias críticas.
- [ ] El repositorio contiene `docs/salida-dart.png`, la tabla de funciones en `README.md` y al menos 3 commits semánticos.

### Errores frecuentes

- **`Instance of 'MappedListIterable<...>'` al imprimir:** Olvidaste materializar el resultado con `.toList()` después de `map` o `where`.
- **`Bad state: No element`:** Invocaste `reduce`, `first` o `last` sobre una lista vacía. Valida `lista.isEmpty` antes o usa `fold`.
- **`Unsupported operation: Cannot modify an unmodifiable list`:** Intentaste llamar `.sort()` o `.add()` sobre una lista `const`. Clónala primero con `[...lista]` o `List.of(lista)`.
- **Mensajes desordenados en consola:** Falta `await` delante de una función que retorna `Future`, o usaste `async` dentro de `.forEach(...)` (usa `for (final x in lista)` en su lugar).
- **`The 'await' expression can only be used in an 'async' function`:** Agrega `async` a la firma de la función y cambia su retorno a `Future<...>`.
- **`type 'String' is not a subtype of type 'int' in type cast`:** El `Map` de entrada contiene un tipo distinto al esperado en `as int`. Valida el origen de datos o usa `int.tryParse`.
- **`Bad state: Stream has already been listened to`:** Un `Stream` de suscripción única se escuchó dos veces. Vuelve a invocar la función generadora para obtener un nuevo flujo.
- **El script no finaliza en terminal:** Quedó una `StreamSubscription` abierta sin llamar a `await suscripcion.cancel()`.
- **`Target of URI doesn't exist: 'package:clase07_flutter/...'`:** El nombre del paquete en el `import` no coincide con `name:` en `pubspec.yaml`, o falta ejecutar `flutter pub get`.
- **`dart run` falla indicando error en `dart:ui` o `material.dart`:** El script importa directa o indirectamente un archivo con dependencias de Flutter. Asegúrate de importar solo `models`, `data` y `logica`.

## Recursos y documentación

- [Dart: colecciones](https://dart.dev/language/collections)
- [Dart: funciones](https://dart.dev/language/functions)
- [Dart: programación asíncrona](https://dart.dev/language/async)
- [Dart API: `Future`](https://api.dart.dev/dart-async/Future-class.html) y [`Stream`](https://api.dart.dev/dart-async/Stream-class.html)
- Documenta en el README del proyecto la firma y responsabilidad de cada función, junto con la forma de ejecutar los scripts.

## Ejemplos en la industria

- **Catálogos multimedia:** filtran y ordenan colecciones por título, año, popularidad o género sin mutar la fuente de datos.
- **Aplicaciones de transporte:** reciben actualizaciones progresivas de ubicación o estado, un caso habitual para flujos de eventos.
- **Tiendas en línea:** cargan resultados de manera asíncrona y muestran estados de espera y error cuando el servicio no responde.

## Reflexión final

- ¿Qué operación del catálogo conviene mantener como función pura y por qué?
- ¿Cómo puede una interfaz comunicar una demora o fallo sin dejar al usuario sin orientación?
- ¿Qué riesgos evitaste al copiar la lista antes de ordenarla o transformar los datos?

**Entregable final:** un motor lógico de torneo desde cero con modelo, filtros, ordenamiento, asincronía y un formulario funcional evaluado desde UX.