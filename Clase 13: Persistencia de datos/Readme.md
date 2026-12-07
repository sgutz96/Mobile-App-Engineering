# Clase 13: Persistencia de datos

La app deja de olvidar. En esta clase se decide **qué se guarda y dónde**: las preferencias simples van en `shared_preferences` y los datos estructurados en SQLite con `sqflite`. El laboratorio principal es un CRUD completo que sobrevive al cierre de la aplicación y funciona sin conexión.

## Objetivo

- **Diferenciar preferencias y datos estructurados** y justificar cada decisión de almacenamiento.
- **Mantener `shared_preferences`** para configuración sencilla.
- **Trabajar SQLite con `sqflite`** como práctica estructurada principal: tabla, clave primaria, restricciones y versión.
- **Introducir las operaciones CRUD:** crear, leer, actualizar y eliminar.
- **Trabajar el funcionamiento offline:** la app usa los datos guardados cuando no hay conexión y deja claro sus límites.

**Entregable:** una app cuya información persiste después de cerrarla por completo (ejercicio asignado: `agenda_viajes`).

> **Requisito técnico:** Flutter 3.35 o superior y Dart 3.x. `sqflite` soporta Android, iOS y macOS; para web o escritorio Windows y Linux se necesita otra configuración (por ejemplo `sqflite_common_ffi`). Verifica en pub.dev los destinos soportados.

## Ejercicio asignado: Agenda de viajes guardada

Crea desde cero `flutter create agenda_viajes`. La persona registra destinos que quiere visitar, los edita, los marca como visitados y los elimina. Además, la app recuerda cómo prefiere ver la lista. Al cerrar y reabrir, —incluso sin internet— todo sigue ahí.

No se continúa el proyecto de la clase anterior ni se usa una API remota: la agenda es 100 % local, lo que hace natural el trabajo offline.

### Requisitos obligatorios

1. **Clasificación documentada:** tabla en el `README.md` que indique qué dato se guarda en `shared_preferences`, cuál en SQLite y por qué.
2. **`shared_preferences`:** al menos dos preferencias tipadas (por ejemplo orden de la lista y vista compacta), con valor inicial razonable, restauradas al iniciar.
3. **SQLite:** tabla `destinos` con clave primaria, restricción `UNIQUE`, versión de base de datos y modelo con `toMap` y `fromMap`.
4. **CRUD completo:** crear (formulario), leer (lista ordenada según la preferencia), actualizar (nota y estado visitado) y eliminar. Un destino repetido muestra un mensaje claro.
5. **Separación y estado:** el SQL vive en un repositorio; las pantallas no ejecutan consultas. El estado se maneja con `ChangeNotifier`, con una sola fuente de verdad y confirmación solo después de que la operación termina bien.
6. **Offline:** la app funciona en modo avión con los datos guardados, indica que son locales y documenta qué no funciona sin conexión.
7. **Pruebas:** al menos 4 pruebas automatizadas (CRUD en memoria, duplicado, reapertura con archivo y preferencias) más la prueba manual de cierre completo y modo avión.
8. **Git, documentación y evidencias:** mínimo 3 commits semánticos, `flutter analyze` y `flutter test` sin errores, esquema y operaciones en el `README.md`, y capturas en `docs/`: `destinos-guardados.png`, `preferencias-app.png`, `reapertura-sin-conexion.png` y `agenda-vacia.png`.

> **Alcance:** `shared_preferences` no sustituye una base de datos. El modo offline se limita a la información guardada localmente. El caché de datos remotos queda como reto opcional.

## Fundamentos UX/UI

- **Continuidad:** la preferencia y los datos se conservan tras reiniciar.
- **Feedback honesto:** el mensaje de éxito aparece después de guardar, no antes.
- **Estado vacío útil:** explica cómo agregar el primer destino y ofrece la acción para hacerlo.
- **Transparencia offline:** una indicación discreta como *Guardado en este dispositivo* evita dudas.
- **Resiliencia:** si la base falla, se informa y no se muestran datos falsos.
- **Privacidad:** se guarda lo necesario; nada sensible en preferencias simples y sin cifrar.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| --- | --- | --- | --- | --- |
| **1. Preferencias y clasificación** | Dos preferencias tipadas con valor inicial, restauradas al iniciar, y tabla que justifica qué va en cada almacenamiento. | Funciona pero falta valor inicial, restauración o justificación. | Guarda sin restaurar o usa preferencias para colecciones. | No implementa. |
| **2. SQLite y modelo** | Tabla con clave primaria, `UNIQUE`, versión y `toMap`/`fromMap`, esquema documentado. | Base funcional con validaciones incompletas. | Esquema frágil o datos duplicados. | No crea la base. |
| **3. CRUD y sincronización** | Crear, leer, actualizar y eliminar actualizan base y vista sin desincronizarse; manejo de duplicados. | Operaciones principales con inconsistencias menores o sin actualizar. | La interfaz y la base se desincronizan. | No gestiona datos. |
| **4. Offline, UX y pruebas** | Reapertura, modo avión, estado vacío, errores y feedback demostrados; 4 pruebas en verde. | Prueba de persistencia básica o pocas pruebas. | No demuestra reapertura o el feedback confunde. | No prueba. |
| **5. Clean Code, Git y documentación** | Repositorio aislado, README completo, 4 capturas y 3 o más commits semánticos. | Documentación o commits incompletos. | SQL dentro de widgets. | No entrega. |

## Dinámica de clase (120 minutos)

1. **¿Qué debe recordar la app? (10 min):** clasificar preferencias, datos estructurados, datos remotos y credenciales.
2. **Preferencias simples (15 min):** `shared_preferences`, claves, tipos y valores iniciales.
3. **SQLite (25 min):** tabla, columnas, clave primaria, `UNIQUE`, versión y modelo con `toMap` y `fromMap`.
4. **CRUD con repositorio (30 min):** insertar, consultar, actualizar y eliminar con consultas parametrizadas.
5. **Estado, offline y pruebas (35 min):** `ChangeNotifier`, carga inicial, cierre completo, modo avión y pruebas con base en memoria.
6. **Cierre (5 min):** análisis estático, evidencias y commits.

## Fundamentos teóricos

### 1. Qué se guarda y dónde

| Tipo de dato | Ejemplo | Solución | Por qué |
| --- | --- | --- | --- |
| Preferencia simple | Vista compacta, orden de la lista | `shared_preferences` | Pocos valores sueltos y lectura directa por clave |
| Colección estructurada | Destinos de la agenda | SQLite (`sqflite`) | Varias filas, consultas, orden y modificación |
| Datos remotos | Respuesta de una API | API y, si hace falta, caché | La fuente de verdad está en el servidor |
| Credencial o token | Clave privada | Almacenamiento seguro especializado | Las preferencias no están cifradas |

Regla práctica: si es un valor suelto de configuración, preferencias; si son filas que se listan, filtran, editan o eliminan, SQLite.

### 2. `shared_preferences`

Guarda `bool`, `int`, `double`, `String` y listas de texto, por clave. Es asíncrono: la pantalla debe contemplar la lectura inicial y no asumir que el valor ya está en el primer `build`. (El paquete también ofrece una API más reciente, `SharedPreferencesAsync`; esta clase usa la clásica.)

### 3. SQLite con `sqflite`

Base de datos relacional local: tablas, filas y columnas. Conceptos que se trabajan: **clave primaria** (identifica cada fila), **`UNIQUE`** (evita duplicados), **`NOT NULL`**, tipos (`INTEGER`, `TEXT`; SQLite no tiene `bool`, se guarda como 0 o 1) y **versión** de la base.

### 4. CRUD

| Operación | SQL conceptual | Método de `sqflite` |
| --- | --- | --- |
| Create | `INSERT` | `db.insert()` |
| Read | `SELECT` | `db.query()` |
| Update | `UPDATE` | `db.update()` |
| Delete | `DELETE` | `db.delete()` |

Usa siempre `where` con `whereArgs` (consultas parametrizadas) y nunca concatenes texto del usuario dentro de una sentencia SQL.

### 5. Estado y fuente única de verdad

La base de datos es la fuente de verdad. El controlador escribe en el repositorio y, **solo si la operación termina bien**, vuelve a leer la lista y notifica. Así la interfaz nunca muestra algo que no se guardó.

### 6. Funcionamiento offline

| Funciona sin conexión | No funciona sin conexión |
| --- | --- |
| Ver, crear, editar y eliminar destinos guardados | Cualquier dato que dependa de un servidor |
| Restaurar preferencias | Sincronizar con otros dispositivos |

En esta app todo es local, por eso es *offline-first* de forma natural. Cuando una app combina API y persistencia, el patrón es: intentar la red, guardar el resultado y, si falla, mostrar lo último guardado con la fecha de actualización (reto opcional).

### 7. Versionado y migraciones

Cuando cambie el esquema, incrementa `version` y define `onUpgrade`. No borres la base de cada persona para agregar una columna:

```
onUpgrade: (db, versionAnterior, versionNueva) async {
  if (versionAnterior < 2) {
    await db.execute('ALTER TABLE destinos ADD COLUMN fecha_viaje TEXT');
  }
},
```

## Guía paso a paso

### Paso 1: Crear el proyecto y dependencias

```
flutter create agenda_viajes
cd agenda_viajes
flutter pub add shared_preferences sqflite path
flutter pub add --dev sqflite_common_ffi
git init
git add .
git commit -m "chore: crear proyecto agenda_viajes"
```

### Paso 2: Clasificar los datos y preferencias

Antes de programar, completa la tabla del requisito 1. Para esta agenda:

| Dato | Almacenamiento | Clave o tabla |
| --- | --- | --- |
| Orden de la lista | `shared_preferences` | `orden` (texto) |
| Vista compacta | `shared_preferences` | `vista_compacta` (bool) |
| Destinos con nota y estado | SQLite | tabla `destinos` |

`lib/services/preferencias_service.dart`:

```
import 'package:shared_preferences/shared_preferences.dart';

class PreferenciasService {
  static const _claveOrden = 'orden';
  static const _claveVistaCompacta = 'vista_compacta';

  Future<String> obtenerOrden() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getString(_claveOrden) ?? 'nombre';
  }

  Future<void> guardarOrden(String valor) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString(_claveOrden, valor);
  }

  Future<bool> obtenerVistaCompacta() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getBool(_claveVistaCompacta) ?? false;
  }

  Future<void> guardarVistaCompacta(bool valor) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setBool(_claveVistaCompacta, valor);
  }
}
```

```
git add .
git commit -m "feat: agregar preferencias persistentes"
```

### Paso 3: Modelo

`lib/models/destino.dart`:

```
class Destino {
  final int? id;
  final String nombre;
  final String pais;
  final String nota;
  final bool visitado;

  const Destino({
    this.id,
    required this.nombre,
    required this.pais,
    this.nota = '',
    this.visitado = false,
  });

  Destino copiarCon({String? nota, bool? visitado}) => Destino(
        id: id,
        nombre: nombre,
        pais: pais,
        nota: nota ?? this.nota,
        visitado: visitado ?? this.visitado,
      );

  Map<String, Object?> toMap() => {
        'id': id,
        'nombre': nombre,
        'pais': pais,
        'nota': nota,
        'visitado': visitado ? 1 : 0,
      };

  factory Destino.fromMap(Map<String, Object?> m) => Destino(
        id: m['id'] as int?,
        nombre: (m['nombre'] as String?) ?? '',
        pais: (m['pais'] as String?) ?? '',
        nota: (m['nota'] as String?) ?? '',
        visitado: m['visitado'] == 1,
      );
}
```

### Paso 4: Repositorio SQLite con CRUD

`lib/data/repositorio_destinos.dart`:

```
import 'package:path/path.dart';
import 'package:sqflite/sqflite.dart';
import '../models/destino.dart';

class DestinoDuplicado implements Exception {
  const DestinoDuplicado();
}

class RepositorioDestinos {
  final Database _db;
  RepositorioDestinos(this._db);

  static Future<RepositorioDestinos> abrir({String? ruta}) async {
    final db = await openDatabase(
      ruta ?? join(await getDatabasesPath(), 'agenda_viajes.db'),
      version: 1,
      onCreate: (db, version) => db.execute('''
        CREATE TABLE destinos (
          id INTEGER PRIMARY KEY AUTOINCREMENT,
          nombre TEXT NOT NULL,
          pais TEXT NOT NULL,
          nota TEXT NOT NULL DEFAULT '',
          visitado INTEGER NOT NULL DEFAULT 0,
          UNIQUE (nombre, pais)
        )
      '''),
    );
    return RepositorioDestinos(db);
  }

  Future<List<Destino>> obtenerTodos({String orden = 'nombre'}) async {
    final filas = await _db.query(
      'destinos',
      orderBy: orden == 'pais' ? 'pais, nombre' : 'nombre',
    );
    return filas.map(Destino.fromMap).toList();
  }

  Future<int> agregar(Destino destino) async {
    try {
      return await _db.insert('destinos', destino.toMap());
    } on DatabaseException catch (e) {
      if (e.isUniqueConstraintError()) throw const DestinoDuplicado();
      rethrow;
    }
  }

  Future<void> actualizar(Destino destino) async {
    await _db.update(
      'destinos',
      destino.toMap(),
      where: 'id = ?',
      whereArgs: [destino.id],
    );
  }

  Future<void> eliminar(int id) async {
    await _db.delete('destinos', where: 'id = ?', whereArgs: [id]);
  }

  Future<void> cerrar() => _db.close();
}
```

```
git add .
git commit -m "feat: agregar modelo y repositorio SQLite con CRUD"
```

### Paso 5: Controlador de estado

`lib/state/agenda_controller.dart` coordina preferencias y repositorio. Escribe primero, relee después y notifica:

```
import 'package:flutter/foundation.dart';
import '../data/repositorio_destinos.dart';
import '../models/destino.dart';
import '../services/preferencias_service.dart';

enum EstadoCarga { cargando, listo, error }

class AgendaController extends ChangeNotifier {
  final RepositorioDestinos _repo;
  final PreferenciasService _prefs;
  AgendaController(this._repo, this._prefs);

  EstadoCarga estado = EstadoCarga.cargando;
  List<Destino> destinos = [];
  String orden = 'nombre';
  bool vistaCompacta = false;
  String? mensaje;

  Future<void> iniciar() async {
    try {
      orden = await _prefs.obtenerOrden();
      vistaCompacta = await _prefs.obtenerVistaCompacta();
      destinos = await _repo.obtenerTodos(orden: orden);
      estado = EstadoCarga.listo;
    } catch (_) {
      estado = EstadoCarga.error;
    }
    notifyListeners();
  }

  Future<bool> agregar(Destino destino) async {
    try {
      await _repo.agregar(destino);
      destinos = await _repo.obtenerTodos(orden: orden);
      mensaje = null;
      notifyListeners();
      return true;
    } on DestinoDuplicado {
      mensaje = 'Ese destino ya está en tu agenda.';
    } catch (_) {
      mensaje = 'No se pudo guardar. Inténtalo de nuevo.';
    }
    notifyListeners();
    return false;
  }

  Future<void> alternarVisitado(Destino destino) async {
    await _repo.actualizar(destino.copiarCon(visitado: !destino.visitado));
    destinos = await _repo.obtenerTodos(orden: orden);
    notifyListeners();
  }

  Future<void> eliminar(Destino destino) async {
    await _repo.eliminar(destino.id!);
    destinos = await _repo.obtenerTodos(orden: orden);
    notifyListeners();
  }

  Future<void> cambiarOrden(String nuevo) async {
    await _prefs.guardarOrden(nuevo);
    orden = nuevo;
    destinos = await _repo.obtenerTodos(orden: orden);
    notifyListeners();
  }
}
```

Completa `actualizar` la nota con un método equivalente (`editarNota`) y envuelve `alternarVisitado` y `eliminar` con `try/catch` para informar fallos. Si tu curso ya usa `provider`, el mismo controlador se expone con `ChangeNotifierProvider`.

### Paso 6: Interfaz con todos los estados

En `main`, abre la base antes de iniciar la app y captura el fallo:

```
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  try {
    final repo = await RepositorioDestinos.abrir();
    final controller = AgendaController(repo, PreferenciasService())..iniciar();
    runApp(AgendaApp(controller: controller));
  } catch (_) {
    runApp(const AgendaConError());
  }
}
```

La pantalla principal escucha al controlador y distingue cuatro situaciones: cargando, error, agenda vacía y lista con datos.

```
ListenableBuilder(
  listenable: controller,
  builder: (context, _) {
    switch (controller.estado) {
      case EstadoCarga.cargando:
        return const Center(child: CircularProgressIndicator());
      case EstadoCarga.error:
        return const Center(child: Text('No pudimos abrir tu agenda.'));
      case EstadoCarga.listo:
        if (controller.destinos.isEmpty) {
          return const Center(
            child: Text('Aún no tienes destinos. Toca + para agregar el primero.'),
          );
        }
        return ListView.builder(
          itemCount: controller.destinos.length,
          itemBuilder: (context, i) {
            final d = controller.destinos[i];
            return ListTile(
              title: Text(d.nombre),
              subtitle: Text(controller.vistaCompacta ? d.pais : '${d.pais} · ${d.nota}'),
              leading: Checkbox(
                value: d.visitado,
                onChanged: (_) => controller.alternarVisitado(d),
              ),
              trailing: IconButton(
                tooltip: 'Eliminar ${d.nombre}',
                icon: const Icon(Icons.delete_outline),
                onPressed: () => controller.eliminar(d),
              ),
            );
          },
        );
    }
  },
)
```

Agrega un formulario (`showDialog` con dos `TextField`) que llame a `controller.agregar` y muestre `controller.mensaje` si devuelve `false`, un menú para cambiar el orden, un `Switch` para la vista compacta y, en el pie, el texto *Guardado en este dispositivo*.

```
git add .
git commit -m "feat: interfaz de agenda con estados vacio, error y lista"
```

### Paso 7: Pruebas automatizadas

`test/repositorio_destinos_test.dart` usa una base en memoria y una base en archivo para simular la reapertura:

```
import 'dart:io';
import 'package:flutter_test/flutter_test.dart';
import 'package:path/path.dart' as p;
import 'package:sqflite_common_ffi/sqflite_ffi.dart';
import 'package:agenda_viajes/data/repositorio_destinos.dart';
import 'package:agenda_viajes/models/destino.dart';

void main() {
  setUpAll(() {
    sqfliteFfiInit();
    databaseFactory = databaseFactoryFfi;
  });

  const lisboa = Destino(nombre: 'Lisboa', pais: 'Portugal');

  test('agrega y consulta un destino', () async {
    final repo = await RepositorioDestinos.abrir(ruta: inMemoryDatabasePath);
    await repo.agregar(lisboa);

    final todos = await repo.obtenerTodos();
    expect(todos, hasLength(1));
    expect(todos.first.nombre, 'Lisboa');
    await repo.cerrar();
  });

  test('rechaza un destino duplicado', () async {
    final repo = await RepositorioDestinos.abrir(ruta: inMemoryDatabasePath);
    await repo.agregar(lisboa);

    expect(repo.agregar(lisboa), throwsA(isA<DestinoDuplicado>()));
    await repo.cerrar();
  });

  test('actualiza y elimina', () async {
    final repo = await RepositorioDestinos.abrir(ruta: inMemoryDatabasePath);
    final id = await repo.agregar(lisboa);

    await repo.actualizar(
      Destino(id: id, nombre: 'Lisboa', pais: 'Portugal', visitado: true),
    );
    expect((await repo.obtenerTodos()).first.visitado, isTrue);

    await repo.eliminar(id);
    expect(await repo.obtenerTodos(), isEmpty);
    await repo.cerrar();
  });

  test('los datos sobreviven al cerrar y reabrir la base', () async {
    final carpeta = Directory.systemTemp.createTempSync('agenda_test');
    final ruta = p.join(carpeta.path, 'agenda.db');

    final primera = await RepositorioDestinos.abrir(ruta: ruta);
    await primera.agregar(lisboa);
    await primera.cerrar();

    final segunda = await RepositorioDestinos.abrir(ruta: ruta);
    expect((await segunda.obtenerTodos()).single.nombre, 'Lisboa');
    await segunda.cerrar();
    carpeta.deleteSync(recursive: true);
  });
}
```

`test/preferencias_test.dart`:

```
import 'package:flutter_test/flutter_test.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:agenda_viajes/services/preferencias_service.dart';

void main() {
  test('usa valores iniciales cuando no hay nada guardado', () async {
    SharedPreferences.setMockInitialValues({});
    expect(await PreferenciasService().obtenerOrden(), 'nombre');
  });

  test('recupera una preferencia guardada', () async {
    SharedPreferences.setMockInitialValues({'orden': 'pais'});
    expect(await PreferenciasService().obtenerOrden(), 'pais');
  });
}
```

```
flutter analyze
flutter test
git add .
git commit -m "test: probar CRUD, reapertura y preferencias"
```

### Paso 8: Prueba real en el dispositivo

| Escenario | Cómo probarlo | Resultado esperado |
| --- | --- | --- |
| Persistencia | Agregar 3 destinos, cerrar la app por completo (sacarla de recientes) y reabrir | Los 3 destinos siguen en la lista |
| Preferencias | Cambiar orden y vista, cerrar y reabrir | Se restauran las dos preferencias |
| Offline | Activar modo avión, cerrar y reabrir | La agenda funciona y se puede crear, editar y eliminar |
| Duplicado | Agregar dos veces el mismo destino | Mensaje claro y sin segunda fila |
| Actualización | Marcar visitado, cerrar y reabrir | El estado se conserva |
| Vacío | Eliminar todos los destinos | Estado vacío con instrucción para agregar |
| Fallo de base | Forzar una ruta inválida en `abrir` temporalmente | Pantalla de error, sin datos falsos |

### Paso 9: Documentar y publicar

```
### Qué se guarda y dónde
| Dato | Almacenamiento | Por qué |
| :--- | :--- | :--- |
| ... | ... | ... |

### Esquema SQLite (versión 1)
| Columna | Tipo | Restricciones |
| :--- | :--- | :--- |
| id | INTEGER | PRIMARY KEY AUTOINCREMENT |
| nombre | TEXT | NOT NULL |
| pais | TEXT | NOT NULL |
| nota | TEXT | NOT NULL, valor por defecto vacío |
| visitado | INTEGER | NOT NULL, 0 o 1 |
| (nombre, pais) | | UNIQUE |

### Operaciones CRUD
| Operación | Método del repositorio | Cuándo se usa |
| :--- | :--- | :--- |
| ... | ... | ... |

### Funcionamiento offline
- Qué funciona sin conexión y qué no.

### Pruebas realizadas
| Escenario | Resultado |
| :--- | :--- |
| ... | ... |
```

```
git add .
git commit -m "docs: documentar persistencia, esquema y pruebas offline"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/agenda_viajes.git
git push -u origin main
```

## Retos opcionales

1. **Migración a la versión 2** que agregue `fecha_viaje` sin perder los destinos.
2. **Caché de datos remotos:** guarda el último resultado de una API con su fecha; si la red falla, muestra lo guardado con la leyenda *Última actualización*.
3. **Edición completa** del destino (nombre y país) manteniendo la restricción `UNIQUE`.
4. **Deshacer eliminación** con un `SnackBar` que reinserte el destino.
5. **Exportar e importar** la agenda como JSON.
6. **Tema claro u oscuro** persistente como tercera preferencia.

## Checklist y errores frecuentes

- [ ] Tabla del README que clasifica qué va en preferencias y qué en SQLite.
- [ ] Dos preferencias tipadas que se restauran al iniciar.
- [ ] Base con versión, clave primaria y restricción `UNIQUE`.
- [ ] CRUD completo encapsulado en el repositorio, sin SQL en widgets.
- [ ] La interfaz relee desde la base después de cada escritura exitosa.
- [ ] Cierre completo y modo avión probados.
- [ ] 4 o más pruebas en verde.
- [ ] 4 capturas, README completo y 3 o más commits semánticos.

| Problema | Causa probable | Acción |
| --- | --- | --- |
| Los destinos desaparecen al reiniciar | Solo se guardaron en memoria | Verificar que cada operación llame al repositorio |
| Registros duplicados | Sin restricción `UNIQUE` | Añadirla; si la base ya existía, subir la versión con migración |
| `no such table` | `onCreate` no se ejecutó o el nombre difiere | Revisar el esquema; en desarrollo, desinstalar la app para recrear la base |
| La lista no cambia | No se llamó a `notifyListeners` | Revisar el flujo controlador y `ListenableBuilder` |
| La pantalla arranca vacía un instante | La consulta es asíncrona | Mostrar el estado de carga inicial |
| `bool` guardado como texto o número raro | SQLite no tiene `bool` | Convertir con 0 o 1 en `toMap` y `fromMap` |
| Error de `sqflite` en web o escritorio | Plataforma no soportada por defecto | Usar `sqflite_common_ffi` o limitar el destino |
| Las pruebas no encuentran SQLite | Falta la librería nativa en el equipo | Instalar SQLite en el sistema o ejecutar en otro entorno |

## Recursos

- [Paquete `shared_preferences`](https://pub.dev/packages/shared_preferences)
- [Paquete `sqflite`](https://pub.dev/packages/sqflite)
- [Paquete `sqflite_common_ffi`](https://pub.dev/packages/sqflite_common_ffi)
- [Flutter: persistir datos con SQLite](https://docs.flutter.dev/cookbook/persistence/sqlite)
- [SQLite: documentación oficial](https://www.sqlite.org/docs.html)

## Reflexión final

- ¿Qué dato guardaste en preferencias y cuál en SQLite, y qué habría pasado si hubieras intercambiado los dos?
- ¿Qué debe ver la persona si la base de datos no se puede abrir?
- Si la agenda tuviera una parte remota, ¿qué mostrarías sin conexión y cómo evitarías hacer creer que los datos están actualizados?
