# Clase 14: Arquitectura de la aplicación

Esta sesión es de **prioridad alta**: el equipo audita y refactoriza su proyecto real para separar **Presentación, Lógica de negocio (dominio) y Datos**. Se introducen servicios y repositorios, se prueban los repositorios y se usa Flutter DevTools para verificar que la refactorización no empeoró la app.

## Objetivo

- **Introducir la separación Presentation, Domain y Data**, con una dirección de dependencias clara.
- **Trabajar servicios y repositorios:** el servicio habla con una fuente; el repositorio decide entre fuentes y expone operaciones de dominio.
- **Separar widgets, modelos y acceso a datos:** ningún widget conoce HTTP o SQL; ningún modelo conoce Flutter.
- **Incorporar pruebas de repositorios** con servicios falsos, sin red ni base de datos real.
- **Introducir Flutter DevTools** (Inspector, Performance, Network y Memory) para evaluar el resultado.

**Entregable:** la refactorización del **proyecto real del equipo**, con la misma funcionalidad, una estructura documentada y pruebas.

> **Requisito técnico:** el proyecto que el equipo ya viene desarrollando, con Flutter 3.35 o superior y Dart 3.x. Esta clase **no empieza desde cero**: se refactoriza lo existente sin cambiar lo que la persona usuaria ve.

## Ejercicio asignado: Refactorizar el proyecto del equipo

Cada equipo audita su proyecto, diseña la arquitectura objetivo, mueve las responsabilidades en pasos pequeños y demuestra con pruebas y DevTools que todo sigue funcionando. Los fragmentos de código de esta guía usan un catálogo de `Producto` solo como ejemplo: sustitúyelo por la entidad de tu proyecto.

No se acepta una reorganización automática de carpetas sin explicar las responsabilidades de cada capa.

### Requisitos obligatorios

1. **Diagnóstico inicial:** árbol de carpetas actual, «olores» detectados con evidencia (búsquedas de código o capturas), lista de flujos de regresión y resultado de `flutter analyze` antes de empezar.
2. **Estructura en tres capas:** `presentation/` (pantallas, widgets, providers), `domain/` (modelos, interfaces de repositorio, reglas de negocio) y `data/` (servicios y repositorios concretos). Se permite organizar por funcionalidades si las capas siguen siendo reconocibles dentro de cada una.
3. **Dominio puro:** modelos y reglas de negocio sin imports de Flutter, HTTP ni SQL. Al menos una regla extraída a una función o caso de uso con su prueba.
4. **Datos encapsulados:** servicios para API, base de datos o preferencias, y una implementación del repositorio. Ningún widget ni provider importa `http`, `sqflite` ni `rootBundle`.
5. **Presentación desacoplada:** los providers dependen de la interfaz del repositorio, inyectada por constructor; las pantallas solo presentan estados y envían acciones. Una sola fuente de verdad por dato.
6. **Pruebas:** al menos 4 pruebas de repositorio con fakes y 1 de la regla de negocio, todas en verde, y `flutter analyze` sin errores.
7. **DevTools:** uso del Inspector y de Performance (y Network si hay API) sobre el proyecto. Documenta 2 hallazgos y qué se hizo con ellos, con una comparación antes y después.
8. **Documentación, Git y trabajo en equipo:** árbol, diagrama de dependencias, responsabilidad por capa, 2 decisiones de arquitectura, 1 límite conocido y reparto del equipo. Mínimo 6 commits semánticos que separen estructura, movimiento de responsabilidades y correcciones, y al menos un *pull request* revisado por otra persona. Capturas en `docs/`: `estructura-antes-despues.png`, `devtools-inspector.png`, `devtools-rendimiento.png` y `pruebas-repositorio.png`.

## Fundamentos UX/UI

- **Cero regresiones visibles:** la refactorización no cambia el flujo ni el aspecto; si algo cambia, es un defecto.
- **Consistencia de estado:** un cambio (por ejemplo marcar un favorito) se refleja igual en todas las pantallas porque hay una sola fuente de verdad.
- **Estados explícitos:** carga, error, vacío y datos guardados mantienen el mismo lenguaje visual.
- **Accesibilidad intacta:** mover código no debe eliminar etiquetas semánticas, áreas táctiles ni foco.
- **Mantenibilidad:** nombres y carpetas predecibles permiten que cualquier integrante encuentre dónde cambiar algo.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| --- | --- | --- | --- | --- |
| **1. Diagnóstico y capas** | Auditoría con evidencia y estructura Presentation, Domain y Data coherente, con árbol documentado. | Organización funcional con algunas mezclas o diagnóstico parcial. | Archivos grandes y estructura difícil de seguir. | No reorganiza. |
| **2. Dirección de dependencias** | Dominio sin Flutter, HTTP ni SQL; widgets y providers sin infraestructura; verificado con comandos. | Separa la mayoría de dependencias. | Infraestructura y UI acopladas. | No separa. |
| **3. Repositorios, dominio y estado** | Interfaz en dominio, implementación en datos, regla de negocio extraída y provider con fuente única de verdad. | Funciona con duplicación puntual o sin interfaz. | Estado desincronizado o lógica duplicada. | Se rompen funciones. |
| **4. Pruebas, DevTools y regresión** | 5 pruebas en verde, uso documentado de DevTools con comparación y todos los flujos verificados. | Pruebas o DevTools parciales, sin errores críticos. | No prueba regresiones. | La app no compila. |
| **5. Documentación, Git y equipo** | Diagrama, árbol, decisiones, reparto, 6 o más commits semánticos y un PR revisado. | Documentación o historial incompletos. | Refactorización sin explicar decisiones. | No entrega. |

## Dinámica de clase (120 minutos)

1. **Diagnóstico (20 min):** localizar HTTP, SQL, modelos, estado y widgets con búsquedas de código; detectar archivos con varias responsabilidades.
2. **Diseño de capas (20 min):** cada equipo dibuja su diagrama de dependencias, decide qué va en cada carpeta y reparte el trabajo.
3. **Capa de datos (25 min):** extraer servicios y escribir el repositorio concreto.
4. **Dominio y presentación (20 min):** modelos puros, interfaz del repositorio, regla de negocio y providers desacoplados.
5. **Pruebas de repositorio (15 min):** fakes, casos de éxito, fallo y caché.
6. **DevTools (15 min):** Inspector, Performance y comparación antes y después.
7. **Cierre (5 min):** regresión, `flutter analyze` y commits.

## Fundamentos teóricos

### 1. Por qué separar

Cuando una pantalla hace la petición HTTP, ejecuta SQL, transforma JSON y construye widgets, cualquier cambio puede romper varias cosas y nada se puede probar de forma aislada. Separar responsabilidades reduce el acoplamiento y hace posible probar cada parte.

### 2. Las tres capas

| Capa | Qué contiene | Qué no debe hacer |
| --- | --- | --- |
| **Presentation** | Pantallas, widgets reutilizables, providers (estado de la interfaz) | Llamar a APIs o ejecutar SQL |
| **Domain** | Modelos, reglas de negocio e interfaces de repositorio (Dart puro) | Importar Flutter, `http` o `sqflite` |
| **Data** | Servicios (API, SQLite, preferencias) e implementación de repositorios | Decidir cómo se ve la interfaz |

```
lib/
  main.dart
  presentation/
    screens/
    widgets/
    providers/
  domain/
    models/
    repositories/      (interfaces)
    usecases/          (reglas de negocio, solo si aportan)
  data/
    services/
      api/
      local/
    repositories/      (implementaciones)
```

Es una referencia: también puede organizarse por funcionalidades (`features/catalogo/` con sus tres capas dentro).

### 3. Dirección de las dependencias

```
Presentation  --->  Domain  <---  Data
(screens,           (modelos,      (servicios,
 providers)          reglas,        repositorios
                     interfaces)    concretos)
```

Presentation y Data dependen de Domain; Domain no depende de nadie. La capa de datos **implementa** las interfaces que define el dominio, así el provider conoce `ProductosRepository` (interfaz) y no `ProductosRepositoryImpl`, y en las pruebas se puede sustituir por un falso. Esto evita ciclos entre capas.

### 4. Servicio y repositorio

| Pieza | Responsabilidad | Ejemplo |
| --- | --- | --- |
| **Servicio** | Hablar con una sola fuente | `ProductoApiService`, `ProductoLocalService` |
| **Repositorio** | Combinar fuentes y exponer operaciones de dominio | Intentar la red, guardar el resultado y recurrir al caché si falla |

El repositorio es donde viven políticas como *qué mostrar si no hay red*. Por eso es la pieza que más vale la pena probar.

### 5. Lógica de negocio

Las reglas de la app (filtrar, calcular, validar) viven en el dominio como funciones puras o casos de uso, no dentro de `build()` ni dentro del provider. No toda línea necesita un caso de uso: extrae solo las reglas que se repiten, que son difíciles de leer o que conviene probar.

### 6. Refactorizar sin romper

- Antes de tocar nada: rama nueva, etiqueta Git del estado actual y lista de flujos que deben seguir funcionando.
- Pasos pequeños, cada uno con la app compilando y un commit.
- Mover primero (con `git mv`), cambiar comportamiento después: nunca mezclar ambas cosas en el mismo commit.
- Tras cada paso: `flutter analyze` y recorrer los flujos de regresión.

### 7. Flutter DevTools

| Pestaña | Para qué sirve en esta clase |
| --- | --- |
| **Inspector** | Ver el árbol de widgets, las restricciones de layout y qué se reconstruye |
| **Performance** | Detectar fotogramas lentos y trabajo excesivo en la interfaz |
| **Network** | Revisar las peticiones HTTP (estado, tiempo y tamaño) |
| **Memory** | Observar el crecimiento de memoria y objetos retenidos |
| **Logging** | Ver excepciones y mensajes |

DevTools complementa las pruebas y el análisis estático, no los reemplaza. Para medir rendimiento ejecuta la app en modo *profile* (`flutter run --profile`) y en un dispositivo real: el modo *debug* distorsiona los resultados.

## Guía paso a paso

### Paso 1: Preparar la refactorización

```
git checkout -b refactor/arquitectura
git tag pre-refactor
flutter analyze
flutter test
```

Registra el resultado y define los **flujos de regresión** del equipo (por ejemplo: abrir el catálogo, ver detalle, marcar y quitar favorito, cerrar y reabrir, error de red). Acordad en el equipo una pausa de funcionalidades nuevas mientras dure el refactor.

### Paso 2: Auditar el proyecto

Busca las dependencias que no deberían estar en cada capa:

```
grep -rn "package:http\|package:sqflite\|rootBundle" lib/screens lib/widgets lib/providers
grep -rn "package:flutter\|package:http\|package:sqflite" lib/models
wc -l lib/**/*.dart | sort -n | tail
```

Registra en una tabla cada olor: archivo, problema, capa a la que debe pasar y riesgo.

| Archivo | Olor detectado | Destino | Riesgo |
| --- | --- | --- | --- |
| `home_screen.dart` | Hace `http.get` y filtra la lista dentro de `build` | `data/services/api` y `domain/usecases` | Medio |
| ... | ... | ... | ... |

### Paso 3: Diseñar la arquitectura objetivo y repartir

Dibuja el árbol objetivo y el diagrama de dependencias de tu proyecto. Reparte el trabajo por capa para evitar conflictos:

| Tarea | Responsable | Rama | Revisor |
| --- | --- | --- | --- |
| Mover y limpiar el dominio | ... | `refactor/domain` | ... |
| Extraer servicios y repositorio | ... | `refactor/data` | ... |
| Desacoplar providers y pantallas | ... | `refactor/presentation` | ... |

```
git commit -m "docs: documentar auditoria y arquitectura objetivo"
```

### Paso 4: Capa de dominio

`lib/domain/models/producto.dart` (Dart puro):

```
class Producto {
  final int id;
  final String nombre;
  final String categoria;
  final double precio;
  final bool favorito;

  const Producto({
    required this.id,
    required this.nombre,
    required this.categoria,
    required this.precio,
    this.favorito = false,
  });

  Producto copiarCon({bool? favorito}) => Producto(
        id: id,
        nombre: nombre,
        categoria: categoria,
        precio: precio,
        favorito: favorito ?? this.favorito,
      );
}
```

`lib/domain/repositories/productos_repository.dart` define el contrato:

```
import '../models/producto.dart';

class ResultadoCatalogo {
  final List<Producto> productos;
  final bool desdeCache;
  const ResultadoCatalogo(this.productos, {required this.desdeCache});
}

abstract class ProductosRepository {
  Future<ResultadoCatalogo> obtenerCatalogo();
  Future<void> alternarFavorito(Producto producto);
}
```

Una regla de negocio como función pura, `lib/domain/usecases/filtrar_productos.dart`:

```
import '../models/producto.dart';

List<Producto> filtrarProductos(
  List<Producto> origen, {
  String consulta = '',
  bool soloFavoritos = false,
}) {
  final termino = consulta.trim().toLowerCase();
  return origen.where((p) {
    if (soloFavoritos && !p.favorito) return false;
    return termino.isEmpty || p.nombre.toLowerCase().contains(termino);
  }).toList();
}
```

La conversión JSON o SQL (`fromMap`, `toMap`) puede quedarse en el modelo o moverse a un *mapper* en `data/`. Decide una opción y justifícala en las decisiones de arquitectura: lo importante es que el modelo no importe Flutter ni SQL.

```
git commit -m "refactor: mover modelos y reglas a la capa de dominio"
```

### Paso 5: Capa de datos

Mueve la lógica de red y de base de datos a servicios (`data/services/api/` y `data/services/local/`). Cada servicio habla con una sola fuente; la base se abre de forma perezosa dentro del servicio. El repositorio concreto, `lib/data/repositories/productos_repository_impl.dart`, combina ambas:

```
import '../../domain/models/producto.dart';
import '../../domain/repositories/productos_repository.dart';
import '../services/api/producto_api_service.dart';
import '../services/local/producto_local_service.dart';

class ProductosRepositoryImpl implements ProductosRepository {
  ProductosRepositoryImpl({required this.api, required this.local});

  final ProductoApiService api;
  final ProductoLocalService local;

  @override
  Future<ResultadoCatalogo> obtenerCatalogo() async {
    final favoritos = await local.obtenerIdsFavoritos();
    try {
      final remotos = await api.obtenerProductos();
      await local.guardarCatalogo(remotos);
      return ResultadoCatalogo(_marcar(remotos, favoritos), desdeCache: false);
    } catch (_) {
      final guardados = await local.obtenerCatalogo();
      if (guardados.isEmpty) rethrow;
      return ResultadoCatalogo(_marcar(guardados, favoritos), desdeCache: true);
    }
  }

  @override
  Future<void> alternarFavorito(Producto producto) async {
    if (producto.favorito) {
      await local.quitarFavorito(producto.id);
    } else {
      await local.agregarFavorito(producto.id);
    }
  }

  List<Producto> _marcar(List<Producto> items, Set<int> favoritos) => [
        for (final p in items) p.copiarCon(favorito: favoritos.contains(p.id)),
      ];
}
```

```
git commit -m "refactor: extraer servicios y repositorio a la capa de datos"
```

### Paso 6: Capa de presentación

El provider depende de la **interfaz** y es la única fuente de verdad de la lista. `lib/presentation/providers/catalogo_provider.dart`:

```
import 'package:flutter/foundation.dart';
import '../../domain/models/producto.dart';
import '../../domain/repositories/productos_repository.dart';

enum EstadoCatalogo { cargando, listo, vacio, error }

class CatalogoProvider extends ChangeNotifier {
  CatalogoProvider(this._repo);
  final ProductosRepository _repo;

  EstadoCatalogo estado = EstadoCatalogo.cargando;
  bool desdeCache = false;
  List<Producto> _productos = [];

  List<Producto> get productos => List.unmodifiable(_productos);

  Future<void> cargar() async {
    estado = EstadoCatalogo.cargando;
    notifyListeners();
    try {
      final resultado = await _repo.obtenerCatalogo();
      _productos = resultado.productos;
      desdeCache = resultado.desdeCache;
      estado = _productos.isEmpty ? EstadoCatalogo.vacio : EstadoCatalogo.listo;
    } catch (_) {
      estado = EstadoCatalogo.error;
    }
    notifyListeners();
  }

  Future<void> alternarFavorito(Producto producto) async {
    await _repo.alternarFavorito(producto);
    _productos = [
      for (final p in _productos)
        p.id == producto.id ? p.copiarCon(favorito: !p.favorito) : p,
    ];
    notifyListeners();
  }
}
```

La composición se hace en un solo lugar, `main.dart`; ninguna otra clase crea servicios ni repositorios:

```
void main() {
  final ProductosRepository repo = ProductosRepositoryImpl(
    api: ProductoApiService(),
    local: ProductoLocalService(),
  );
  runApp(
    MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => CatalogoProvider(repo)..cargar()),
      ],
      child: const App(),
    ),
  );
}
```

Las pantallas leen el estado con `context.watch` o `context.select` (para limitar reconstrucciones), llaman a `filtrarProductos` para obtener lo visible y muestran un aviso cuando `desdeCache` es verdadero. Ninguna pantalla importa `http`, `sqflite` ni `rootBundle`.

```
git commit -m "refactor: desacoplar providers y pantallas del acceso a datos"
```

### Paso 7: Pruebas de repositorio

Los servicios concretos pueden sustituirse con *fakes* usando `implements`. `test/productos_repository_test.dart`:

```
import 'package:flutter_test/flutter_test.dart';
import 'package:mi_app/data/repositories/productos_repository_impl.dart';
import 'package:mi_app/data/services/api/producto_api_service.dart';
import 'package:mi_app/data/services/local/producto_local_service.dart';
import 'package:mi_app/domain/models/producto.dart';

Producto producto(int id) =>
    Producto(id: id, nombre: 'P$id', categoria: 'Frutas', precio: 1000);

class ApiFalsa implements ProductoApiService {
  ApiFalsa({this.productos = const [], this.falla = false});
  final List<Producto> productos;
  final bool falla;

  @override
  Future<List<Producto>> obtenerProductos() async {
    if (falla) throw Exception('sin red');
    return productos;
  }
}

class LocalFalso implements ProductoLocalService {
  List<Producto> catalogo = [];
  final Set<int> favoritos = {};

  @override
  Future<Set<int>> obtenerIdsFavoritos() async => {...favoritos};

  @override
  Future<void> guardarCatalogo(List<Producto> productos) async {
    catalogo = productos;
  }

  @override
  Future<List<Producto>> obtenerCatalogo() async => catalogo;

  @override
  Future<void> agregarFavorito(int id) async {
    favoritos.add(id);
  }

  @override
  Future<void> quitarFavorito(int id) async {
    favoritos.remove(id);
  }
}

void main() {
  test('con red devuelve datos remotos y los guarda', () async {
    final local = LocalFalso();
    final repo = ProductosRepositoryImpl(
      api: ApiFalsa(productos: [producto(1), producto(2)]),
      local: local,
    );

    final r = await repo.obtenerCatalogo();

    expect(r.desdeCache, isFalse);
    expect(r.productos, hasLength(2));
    expect(local.catalogo, hasLength(2));
  });

  test('sin red usa el catálogo guardado', () async {
    final local = LocalFalso()..catalogo = [producto(1)];
    final repo = ProductosRepositoryImpl(api: ApiFalsa(falla: true), local: local);

    final r = await repo.obtenerCatalogo();

    expect(r.desdeCache, isTrue);
    expect(r.productos.single.id, 1);
  });

  test('sin red y sin datos guardados propaga el error', () async {
    final repo = ProductosRepositoryImpl(
      api: ApiFalsa(falla: true),
      local: LocalFalso(),
    );

    expect(repo.obtenerCatalogo(), throwsException);
  });

  test('marca los favoritos y alternarFavorito los persiste', () async {
    final local = LocalFalso()..favoritos.add(2);
    final repo = ProductosRepositoryImpl(
      api: ApiFalsa(productos: [producto(1), producto(2)]),
      local: local,
    );

    final r = await repo.obtenerCatalogo();
    expect(r.productos.firstWhere((p) => p.id == 2).favorito, isTrue);

    await repo.alternarFavorito(r.productos.first);
    expect(local.favoritos, contains(1));
  });
}
```

Añade una prueba de `filtrarProductos` (búsqueda en mayúsculas, solo favoritos y lista vacía) y ejecuta:

```
flutter analyze
flutter test
git commit -m "test: agregar pruebas de repositorio y regla de filtrado"
```

Adapta los nombres de los métodos del fake a los de tus servicios: si alguno falta, el compilador lo señala.

### Paso 8: DevTools

1. Ejecuta `flutter run --profile` en un dispositivo físico y abre DevTools con el enlace que imprime la consola o desde tu IDE.
2. **Inspector:** localiza un widget que se reconstruye más de lo necesario (por ejemplo, la lista completa al marcar un favorito) y revisa un problema de layout si existe. Si tu versión lo ofrece, activa el conteo de reconstrucciones.
3. **Performance:** graba una sesión de scroll y de marcado de favoritos; anota fotogramas lentos.
4. **Network:** confirma que la carga del catálogo hace una sola petición y no una por reconstrucción.
5. Aplica una mejora (por ejemplo `context.select` o extraer un widget) y mide de nuevo.

| Hallazgo | Pestaña | Medición antes | Cambio aplicado | Medición después |
| --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... |

### Paso 9: Regresión y verificación de dependencias

Recorre todos los flujos del Paso 1 y verifica la dirección de las dependencias con comandos que no deben devolver ningún resultado:

```
grep -rn "package:flutter\|package:http\|package:sqflite" lib/domain
grep -rn "package:http\|package:sqflite\|rootBundle" lib/presentation
grep -rn "presentation/" lib/domain lib/data
```

| Flujo | Antes | Después | Resultado |
| --- | --- | --- | --- |
| Abrir catálogo | ... | ... | ... |
| Marcar y quitar favorito | ... | ... | ... |
| Cerrar y reabrir | ... | ... | ... |
| Error o falta de red | ... | ... | ... |

### Paso 10: Documentar y publicar

El `README.md` debe incluir: árbol antes y después, diagrama de dependencias, tabla de responsabilidad por capa, **dos decisiones de arquitectura** y **un límite conocido**.

```
### Decisión 1: <título>
- Contexto:
- Decisión:
- Alternativa descartada:
- Consecuencias:

### Límite conocido
- Qué no se resolvió y por qué.
```

Abre un *pull request* de cada rama hacia `main` y pide revisión a otra persona del equipo con este criterio: la app compila, `flutter analyze` y `flutter test` pasan, los flujos de regresión funcionan y ninguna dependencia viola la dirección de las capas.

```
git commit -m "docs: documentar arquitectura, decisiones y resultados de devtools"
git push -u origin refactor/arquitectura
```

## Retos opcionales

1. **Interfaces para los servicios** y repositorios totalmente intercambiables.
2. **Mappers** entre modelo de dominio y modelo de datos (DTO).
3. **Casos de uso** como clases (`ObtenerCatalogo`, `AlternarFavorito`) cuando la lógica crezca.
4. **Prueba de arquitectura:** un test que lea los archivos de `lib/domain` y falle si importan Flutter, `http` o `sqflite`.
5. **Registro de decisiones (ADR)** como archivos en `docs/adr/`.
6. **Organización por funcionalidades** (`features/`) manteniendo las tres capas dentro de cada una.

## Checklist y errores frecuentes

- [ ] Diagnóstico inicial, etiqueta `pre-refactor` y flujos de regresión definidos.
- [ ] Dominio sin imports de Flutter, `http` ni `sqflite` (verificado con `grep`).
- [ ] Widgets y providers sin `http`, `sqflite` ni `rootBundle`.
- [ ] Providers dependen de la interfaz del repositorio, inyectada en `main`.
- [ ] Una sola fuente de verdad por dato.
- [ ] 5 o más pruebas en verde y `flutter analyze` sin errores.
- [ ] DevTools usado con 2 hallazgos y comparación antes y después.
- [ ] Árbol, diagrama, decisiones y límite conocido en el README.
- [ ] 6 o más commits semánticos y un PR revisado.

| Problema | Causa probable | Acción |
| --- | --- | --- |
| `Target of URI doesn't exist` | Import roto al mover archivos | Actualizar rutas y revisar mayúsculas; mover con `git mv` |
| Dependencia circular | Dos capas se importan entre sí | Revisar la dirección y mover el contrato al dominio |
| `Could not find the correct Provider` | Provider fuera del árbol o creado en otro lugar | Revisar `MultiProvider` en `main` |
| La app deja de cargar | Enlace provider-repositorio roto | Seguir el flujo desde la pantalla hasta el servicio |
| El fake no compila | Faltan métodos del servicio | Implementar todos los métodos públicos del servicio |
| Estado duplicado | La pantalla y el provider guardan copias | Dejar la lista solo en el provider |
| Muchas reconstrucciones | Suscripción demasiado amplia | Usar `context.select` o extraer widgets |
| Conflictos de Git constantes | Todos movieron los mismos archivos | Repartir por capa y mezclar ramas con frecuencia |
| Rendimiento distinto al esperado | Se midió en modo debug o en emulador | Repetir en modo profile y en dispositivo físico |

## Recursos

- [Flutter: arquitectura de aplicaciones](https://docs.flutter.dev/app-architecture)
- [Flutter DevTools](https://docs.flutter.dev/tools/devtools)
- [Flutter Inspector](https://docs.flutter.dev/tools/devtools/inspector)
- [Rendimiento en Flutter](https://docs.flutter.dev/perf)
- [Effective Dart](https://dart.dev/effective-dart)
- [Paquete `provider`](https://pub.dev/packages/provider)

## Reflexión final

- ¿Qué olor de código fue el más difícil de separar en vuestro proyecto y por qué?
- ¿Qué decisión de arquitectura defenderíais ante alguien que solo ve carpetas y no responsabilidades?
- ¿Qué os dio más confianza de que la refactorización no rompió nada: las pruebas, DevTools o recorrer los flujos?
