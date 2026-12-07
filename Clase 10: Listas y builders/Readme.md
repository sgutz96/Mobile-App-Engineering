# Clase 10: Listas y builders

En esta clase se construye un explorador de información dinámico: los datos viven en un JSON local, se muestran con `ListView.builder` y `GridView.builder`, y la persona usuaria puede buscar, filtrar y ordenar, con estados vacíos y de error bien resueltos.

## Objetivo

Trabajar colecciones extensas sin sacrificar fluidez ni claridad arquitectónica:

- Cargar listas desde un **JSON local** con decodificación segura (`jsonDecode` + `fromMap`).
- Mantener la **construcción bajo demanda** con `ListView.builder` (o `.separated`) y `GridView.builder`.
- Incorporar **búsqueda y filtros** combinables.
- Resolver **estados vacíos y sin resultados**.
- Introducir **ordenamiento** (nombre, tiempo, calificación).

**Entregable:** un explorador de información dinámico (ejercicio asignado: `explorador_recetas`).

> **Requisito técnico:** Flutter 3.35 o superior (Dart 3.x). No se usa API remota ni se continúa el proyecto de clases anteriores.

## Ejercicio asignado: Explorador de recetas

Crea desde cero `flutter create explorador_recetas`. Carga **al menos 10 recetas** desde `assets/data/recetas.json` y construye una pantalla con vista de lista y vista de cuadrícula, ambas con navegación a un detalle.

### Requisitos obligatorios

1. **JSON local:** archivo válido con al menos 10 elementos, declarado en `pubspec.yaml`, decodificado con `jsonDecode` y `Receta.fromMap`, tolerante a campos faltantes o con tipo inesperado.
2. **Builders:** `ListView.builder` o `ListView.separated` en la vista de lista y `GridView.builder` en la vista de cuadrícula (o `CustomScrollView` con slivers). Ambas navegan al detalle.
3. **Búsqueda y filtros:** campo de búsqueda (nombre o categoría) con botón de limpiar, combinable con un filtro (categoría o *Favoritas*).
4. **Ordenamiento:** al menos tres criterios (por ejemplo nombre A-Z, tiempo de preparación, calificación) que se combinen con la búsqueda y los filtros.
5. **Estados:** carga inicial, error de datos, lista vacía y **sin resultados** (con acción para restablecer filtros).
6. **Clean Code:** carga de JSON en `lib/data/repositorio_recetas.dart`; búsqueda, filtrado y ordenamiento en `lib/logica/` como funciones puras; `TextEditingController` liberado en `dispose()`.
7. **README y evidencias:** tabla de comportamiento de scroll, casos de prueba (búsqueda, orden, JSON vacío o corrupto) y análisis UX/UI. Capturas en `docs/`: `lista-builder.png`, `busqueda-activa.png`, `sin-resultados.png`.
8. **Git:** mínimo 3 commits semánticos, sin `build/` ni `.dart_tool/`, y `flutter analyze` sin errores.

> **Alcance:** los favoritos de esta clase viven solo en memoria (un `Set<int>` en el estado). Los servicios remotos asincrónicos (`FutureBuilder` / `StreamBuilder`) se ven en la Clase 12 y la persistencia en la Clase 13.

## Fundamentos UX/UI

- **Fluidez:** construir bajo demanda mantiene el scroll ágil aunque el catálogo crezca.
- **Feedback de búsqueda:** la consulta activa y el conteo de resultados deben ser visibles, y limpiar debe tomar un toque.
- **Estados completos:** distinguir carga, error de datos, lista vacía y consulta sin resultados.
- **Contenido resiliente:** un campo inesperado en el JSON no debe interrumpir la navegación.
- **Continuidad:** los filtros y el orden se conservan al cambiar entre lista y cuadrícula.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| --- | --- | --- | --- | --- |
| **1. JSON local** | Asset registrado, `jsonDecode` + `fromMap` con manejo seguro de nulos, tipos y errores. | Carga el JSON pero falla con campos faltantes o parsea dentro de widgets. | Lista hardcodeada o excepciones sin controlar. | No usa JSON. |
| **2. Builders** | `ListView.builder`/`.separated` y `GridView.builder` correctos, con detalle funcional en ambas. | `.builder` en una vista y construcción ansiosa en la otra. | Colecciones con `Column` o `ListView(children: ...)`. | No hay listas dinámicas. |
| **3. Búsqueda, filtros y orden** | Búsqueda reactiva con limpiar, filtro y al menos 3 órdenes combinables, sin desbordamientos en tema claro u oscuro. | Búsqueda o filtro funcionan pero no se combinan, o hay menos de 3 órdenes. | Rompe el layout o no filtra bien. | No implementa. |
| **4. Estados vacíos y errores** | Cuatro estados diferenciados con mensaje claro y acción de recuperación. | Solo vacío genérico, sin acción de salida. | Pantalla en blanco o excepción visible. | No implementa. |
| **5. Clean Code, Git y evidencias** | Servicio y lógica separados, `dispose()`, analyze limpio, 3+ commits semánticos, 3 capturas y README completo. | Lógica mezclada en `build`, commits genéricos o falta una evidencia. | Sin historial Git o incluye `build/`. | No entrega enlace. |

## Dinámica de clase (120 minutos)

1. **Calentamiento (15 min):** ¿qué pasa con 500 tarjetas en un `ListView(children: ...)`? Comparar construcción ansiosa y perezosa.
2. **Builders y cuadrículas (25 min):** `itemCount`, `itemBuilder`, `separatorBuilder`, `SliverGridDelegateWithMaxCrossAxisExtent` y cuidados de layout (`Expanded`, `shrinkWrap`).
3. **Laboratorio JSON (25 min):** estructura del archivo, registro en `pubspec.yaml`, repositorio y `fromMap` defensivo.
4. **Reto: búsqueda, filtros y orden (30 min):** buscador con limpiar, combinación con filtros y menú de ordenamiento. *Checkpoint:* probar mayúsculas, texto inexistente y cambio de orden.
5. **Casos borde (20 min):** JSON vacío, campos corruptos, scroll rápido y revisión de *warnings*.
6. **Cierre (5 min):** `flutter analyze`, commits y checklist.

## Fundamentos teóricos

### 1. Construcción perezosa vs. ansiosa

`Column(children: [...])` y `ListView(children: [...])` instancian **todos** los hijos de inmediato. Los constructores `.builder` y `.separated` llaman a `itemBuilder` solo para los elementos cercanos al área visible.

| Constructor | Cuándo usarlo |
| --- | --- |
| `ListView.builder` | Listas extensas o de longitud dinámica |
| `ListView.separated` | Listas con divisores entre elementos |
| `GridView.builder` | Cuadrículas de tarjetas o imágenes |
| `CustomScrollView` + slivers | Cabeceras colapsables o bloques mixtos con un solo scroll |

Para cuadrículas, `SliverGridDelegateWithMaxCrossAxisExtent` calcula las columnas según el ancho disponible y `SliverGridDelegateWithFixedCrossAxisCount` fija un número exacto.

> **Regla de layout:** un `ListView` o `GridView` necesita altura acotada. Dentro de una `Column`, envuélvelo en `Expanded`.

### 2. JSON seguro

Valida el tipo devuelto por `jsonDecode` antes de castear, usa valores por defecto con `??` y mantén `rootBundle` y `jsonDecode` fuera de los widgets.

### 3. Búsqueda, filtros y orden como lógica pura

Una función que recibe la lista original y los criterios, y devuelve la lista visible, es fácil de probar y evita lógica dentro de `build()`. El orden de aplicación recomendado es: **filtrar, buscar y luego ordenar**.

### 4. UX de la búsqueda

| Principio | Qué exige | Beneficio |
| --- | --- | --- |
| Visibilidad inmediata | Mostrar conteo de resultados y filtros activos | La persona sabe si el catálogo está restringido |
| Recuperación rápida | Botón de limpiar cuando hay texto | Evita borrar carácter por carácter |
| Búsqueda tolerante | `.trim()` y `.toLowerCase()` | Coincide con mayúsculas o espacios extra |
| Estado vacío útil | Mensaje claro y botón *Restablecer filtros* | Sin callejones sin salida |

## Guía paso a paso

### Paso 1: Crear el proyecto

```
flutter create explorador_recetas
cd explorador_recetas
git init
git add .
git commit -m "chore: crear proyecto explorador_recetas"
```

### Paso 2: Crear `assets/data/recetas.json` y registrarlo

Agrega al menos 10 objetos con esta forma:

```
[
  {
    "id": 1,
    "nombre": "Arepas rellenas",
    "categoria": "Desayuno",
    "tiempoMin": 30,
    "calificacion": 4.6,
    "ingredientes": ["harina de maíz", "queso", "pollo"],
    "descripcion": "Arepas doradas rellenas de pollo y queso."
  },
  {
    "id": 2,
    "nombre": "Sancocho de gallina",
    "categoria": "Almuerzo",
    "tiempoMin": 120,
    "calificacion": 4.8,
    "ingredientes": ["gallina", "plátano", "yuca"],
    "descripcion": "Sopa tradicional con tubérculos y plátano."
  }
]
```

Regístralo en `pubspec.yaml`, ejecuta `flutter pub get` y haz commit:

```
flutter:
  uses-material-design: true
  assets:
    - assets/data/recetas.json
```

```
git commit -am "feat: agregar recetas.json y registrar asset"
```

### Paso 3: Modelo y repositorio

`lib/models/receta.dart` normaliza tipos para que un registro defectuoso no tumbe el catálogo:

```
class Receta {
  final int id;
  final String nombre;
  final String categoria;
  final int tiempoMin;
  final double calificacion;
  final String descripcion;

  const Receta({
    required this.id,
    required this.nombre,
    required this.categoria,
    required this.tiempoMin,
    required this.calificacion,
    required this.descripcion,
  });

  factory Receta.fromMap(Map<String, dynamic> m) {
    return Receta(
      id: int.tryParse('${m['id']}') ?? 0,
      nombre: m['nombre']?.toString() ?? 'Sin nombre',
      categoria: m['categoria']?.toString() ?? 'Otras',
      tiempoMin: int.tryParse('${m['tiempoMin']}') ?? 0,
      calificacion: double.tryParse('${m['calificacion']}') ?? 0,
      descripcion: m['descripcion']?.toString() ?? '',
    );
  }
}
```

`lib/data/repositorio_recetas.dart` centraliza la lectura y la validación de estructura:

```
import 'dart:convert';
import 'package:flutter/services.dart' show rootBundle;
import '../models/receta.dart';

class RepositorioRecetas {
  final String rutaAsset;
  const RepositorioRecetas({this.rutaAsset = 'assets/data/recetas.json'});

  Future<List<Receta>> obtenerRecetas() async {
    final contenido = await rootBundle.loadString(rutaAsset);
    final datos = jsonDecode(contenido);
    if (datos is! List) {
      throw const FormatException('Se esperaba una lista de recetas.');
    }
    return [
      for (final e in datos)
        if (e is Map<String, dynamic>) Receta.fromMap(e),
    ];
  }
}
```

La pantalla llama al repositorio dentro de `initState` y guarda tres estados: `cargando`, `error` y `recetas`. Si `obtenerRecetas()` lanza una excepción, muestra el estado de error con un botón *Reintentar*.

### Paso 4: Lógica de búsqueda, filtro y orden

`lib/logica/consulta_recetas.dart`:

```
import '../models/receta.dart';

enum Orden { nombreAZ, tiempoAsc, calificacionDesc }

List<Receta> filtrarYOrdenar(
  List<Receta> origen, {
  required String consulta,
  String? categoria,
  required bool soloFavoritas,
  required Set<int> favoritos,
  required Orden orden,
}) {
  final termino = consulta.trim().toLowerCase();

  final resultado = origen.where((r) {
    if (soloFavoritas && !favoritos.contains(r.id)) return false;
    if (categoria != null && r.categoria != categoria) return false;
    if (termino.isEmpty) return true;
    return r.nombre.toLowerCase().contains(termino) ||
        r.categoria.toLowerCase().contains(termino);
  }).toList();

  switch (orden) {
    case Orden.nombreAZ:
      resultado.sort((a, b) => a.nombre.compareTo(b.nombre));
    case Orden.tiempoAsc:
      resultado.sort((a, b) => a.tiempoMin.compareTo(b.tiempoMin));
    case Orden.calificacionDesc:
      resultado.sort((a, b) => b.calificacion.compareTo(a.calificacion));
  }
  return resultado;
}
```

```
git add .
git commit -m "feat: agregar repositorio JSON y logica de consulta"
```

### Paso 5: Buscador, orden y estado sin resultados

En el `State` de la pantalla declara `_busquedaController`, `_consulta`, `_categoria`, `_soloFavoritas`, `_orden` y `_favoritos`. Libera el controlador en `dispose()`.

```
Widget _construirBuscador() {
  return TextField(
    controller: _busquedaController,
    textInputAction: TextInputAction.search,
    decoration: InputDecoration(
      hintText: 'Buscar por nombre o categoría...',
      prefixIcon: const Icon(Icons.search),
      suffixIcon: _consulta.isEmpty
          ? null
          : IconButton(
              tooltip: 'Limpiar búsqueda',
              icon: const Icon(Icons.clear),
              onPressed: () {
                _busquedaController.clear();
                setState(() => _consulta = '');
              },
            ),
      border: OutlineInputBorder(borderRadius: BorderRadius.circular(12)),
    ),
    onChanged: (v) => setState(() => _consulta = v),
  );
}

Widget _construirMenuOrden() {
  return PopupMenuButton<Orden>(
    tooltip: 'Ordenar',
    icon: const Icon(Icons.sort),
    initialValue: _orden,
    onSelected: (o) => setState(() => _orden = o),
    itemBuilder: (_) => const [
      PopupMenuItem(value: Orden.nombreAZ, child: Text('Nombre A-Z')),
      PopupMenuItem(value: Orden.tiempoAsc, child: Text('Más rápidas')),
      PopupMenuItem(value: Orden.calificacionDesc, child: Text('Mejor calificadas')),
    ],
  );
}

Widget _construirSinResultados() {
  return Center(
    child: Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        const Icon(Icons.search_off, size: 64),
        const SizedBox(height: 12),
        Text(
          _consulta.isEmpty
              ? 'Ninguna receta cumple los filtros activos.'
              : 'Sin resultados para "$_consulta".',
          textAlign: TextAlign.center,
        ),
        const SizedBox(height: 12),
        OutlinedButton(
          onPressed: () {
            _busquedaController.clear();
            setState(() {
              _consulta = '';
              _categoria = null;
              _soloFavoritas = false;
            });
          },
          child: const Text('Restablecer filtros'),
        ),
      ],
    ),
  );
}
```

Muestra encima de la colección un texto con el conteo, por ejemplo `8 recetas · Orden: Más rápidas`, para que el filtro activo sea visible.

### Paso 6: Lista y cuadrícula con builders

Calcula `visibles` una sola vez por construcción llamando a la función pura `filtrarYOrdenar`. Si `visibles` está vacía, muestra `_construirSinResultados()`; si no, la vista elegida.

```
Widget _construirLista(List<Receta> items) {
  return ListView.separated(
    padding: const EdgeInsets.all(16),
    itemCount: items.length,
    separatorBuilder: (_, __) => const SizedBox(height: 12),
    itemBuilder: (context, i) => _construirTarjeta(context, items[i]),
  );
}

Widget _construirCuadricula(List<Receta> items) {
  return GridView.builder(
    padding: const EdgeInsets.all(16),
    itemCount: items.length,
    gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
      maxCrossAxisExtent: 220,
      mainAxisSpacing: 12,
      crossAxisSpacing: 12,
      childAspectRatio: 3 / 4,
    ),
    itemBuilder: (context, i) => _construirCompacta(context, items[i]),
  );
}
```

Colócalos dentro de `Expanded` si viven en una `Column`, y conecta cada tarjeta con `Navigator.push` hacia la pantalla de detalle.

```
git add .
git commit -m "feat: integrar busqueda, filtros, orden y vistas builder"
```

### Paso 7: Evaluar

| Escenario | Resultado esperado |
| --- | --- |
| Escribir parte de un nombre en mayúsculas | Filtra en vivo sin distinguir mayúsculas |
| Pulsar limpiar | Vacía el campo y restaura la lista |
| Buscar `zzzz` | Muestra el estado sin resultados con *Restablecer filtros* |
| Cambiar el orden con una búsqueda activa | La lista filtrada se reordena sin perder el filtro |
| Combinar categoría, *Favoritas* y búsqueda | Se aplican los tres criterios a la vez |
| Cambiar entre lista y cuadrícula | Se conservan búsqueda, filtros y orden |
| Dejar el JSON vacío (`[]`) | Muestra el estado de lista vacía, sin excepción |
| Dañar el JSON (coma de más) | Muestra el estado de error con *Reintentar* |
| Quitar un campo opcional de un registro | Se usan valores por defecto y la app no se cae |
| Scroll rápido | Sin `RenderFlex overflow` ni *warnings* en consola |

### Paso 8: Documentar y publicar

Guarda las capturas en `docs/`, ejecuta `flutter analyze` y agrega al `README.md`:

```
### Evaluación de listas, búsqueda, orden y JSON
| Aspecto | Comportamiento observado | Hallazgo o mejora |
| :--- | :--- | :--- |
| Construcción perezosa | ... | ... |
| Búsqueda + filtros + orden | ... | ... |
| JSON vacío o corrupto | ... | ... |

### Análisis UX/UI
| Interacción | Respuesta del sistema | Qué pasaría si faltara |
| :--- | :--- | :--- |
| Escribir una consulta | Filtra en vivo y muestra conteo | No se sabría si el filtro actúa |
| Limpiar | Restaura la vista al instante | Borrado manual lento |
| Sin resultados | Mensaje y acción de restablecer | Pantalla vacía sin salida |
| Cambiar orden | Reordena y muestra el criterio activo | Orden invisible y confuso |
```

```
flutter analyze
git add .
git commit -m "docs: agregar evaluacion y capturas"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/explorador_recetas.git
git push -u origin main
```

## Retos opcionales

1. **Debounce:** retrasa la búsqueda unos 300 ms mientras se teclea.
2. **Chips de categoría** junto al buscador, combinables con el texto.
3. **Pruebas unitarias** en `test/consulta_recetas_test.dart` para `filtrarYOrdenar` y `Receta.fromMap` con datos faltantes.
4. **`CustomScrollView`** con `SliverAppBar`, `SliverList` y `SliverGrid`.
5. **`SearchAnchor`** de Material 3 como alternativa al `TextField`.
6. **`Isolate.run()`** para decodificar JSON muy grandes fuera del hilo principal.

## Checklist y errores frecuentes

- [ ] `recetas.json` tiene 10 o más elementos y está en `pubspec.yaml`.
- [ ] La carga y el parseo están en `RepositorioRecetas`, no en widgets.
- [ ] Lista con `.builder`/`.separated` y cuadrícula con `GridView.builder`, ambas con detalle.
- [ ] Búsqueda con limpiar, filtro, 3 órdenes y estado sin resultados.
- [ ] Estados de carga, error, vacío y sin resultados diferenciados.
- [ ] `_busquedaController.dispose()` y `flutter analyze` sin errores.
- [ ] 3 capturas, README con análisis y 3 o más commits semánticos.

| Error | Causa y solución |
| --- | --- |
| `Unable to load asset` | Falta declarar el asset en `pubspec.yaml` o hacer `flutter pub get` y *hot restart*. |
| `FormatException` en `jsonDecode` | JSON inválido (comas colgantes o comillas simples). Valídalo antes de ejecutar. |
| `Vertical viewport was given unbounded height` | `ListView` o `GridView` dentro de `Column` sin `Expanded`. |
| Controlador usado tras `dispose()` | No accedas a `_busquedaController` después de desmontar el widget. |
| El orden no cambia | Ordenaste la lista original; ordena la copia filtrada y llama a `setState`. |
| No se limpia al restablecer | Haz `_busquedaController.clear()` y reinicia `_consulta` dentro de `setState`. |

## Recursos

- [Listas largas con `ListView.builder`](https://docs.flutter.dev/cookbook/lists/long-lists)
- [API de `GridView.builder`](https://api.flutter.dev/flutter/widgets/GridView/GridView.builder.html)
- [Dart: JSON con `dart:convert`](https://dart.dev/libraries/dart-convert)
- [Flutter: agregar assets](https://docs.flutter.dev/ui/assets/assets-and-images)

## Reflexión final

- ¿Qué diferencia percibiste entre construir todos los elementos y construirlos bajo demanda?
- ¿Qué debería ver la persona usuaria cuando el JSON está vacío, incompleto o malformado?
- ¿Cómo evitarías que la búsqueda, el filtro y el orden activos se pierdan al entrar al detalle y volver?
