# Clase 13: Persistencia de datos con `shared_preferences` y `sqflite`

En esta sesión la aplicación deja de olvidar las decisiones del usuario al cerrarse. Se introducen dos mecanismos de almacenamiento local: preferencias sencillas con `shared_preferences` y datos estructurados con SQLite mediante `sqflite`.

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
- [Reflexión final](#reflexión-final)

## Objetivo

Implementar persistencia local para conservar información entre ejecuciones. Se diferencian los datos simples de configuración, adecuados para `shared_preferences`, de los datos estructurados que requieren consultas y modificaciones, adecuados para SQLite con `sqflite`.

Se trabajan **Flutter** (lectura y escritura local), **Clean Code** (servicio/repositorio), **UX/UI** (continuidad y feedback) y **Evaluación de app** (pruebas de cierre, reapertura, actualización y eliminación).

### Cambio pedagógico

La persistencia se organiza alrededor de necesidades reales: preferencias simples con `shared_preferences` y datos estructurados con SQLite. El laboratorio principal será CRUD, recuperación al abrir y funcionamiento offline limitado a datos existentes. No duplicar ambos sistemas en profundidad: SQLite es la práctica estructurada principal.

### Ejercicio asignado: Agenda de viajes guardada

Esta clase empieza desde cero con `flutter create agenda_viajes`. Guarda una preferencia de unidad o región y destinos favoritos en SQLite. La reapertura debe conservar configuraciones y la lista de destinos; no continúes el proyecto de transporte.

> **Requisito técnico:** Crear una app nueva con Flutter 3.35 o superior y Dart 3.x. Instalar `shared_preferences` y `sqflite path`. `sqflite` está orientado principalmente a plataformas móviles; verifica los destinos soportados.

## Tarea

### Los destinos guardados deben sobrevivir al cierre

Crea desde cero una agenda de viajes local. Implementa preferencias y una tabla SQLite para que el usuario marque destinos como favoritos, cierre la aplicación y los encuentre nuevamente al abrirla.

### Requisitos obligatorios del entregable

1. **`shared_preferences`:** guardar al menos una preferencia sencilla (vista, orden o tema) y recuperarla al iniciar.
2. **SQLite:** configurar `sqflite` y crear una tabla `favoritos`. Como mínimo, almacenar identificador estable y campos necesarios para representar el elemento cuando no haya conexión.
3. **CRUD:** insertar, consultar y eliminar favoritos. Evitar duplicados mediante clave primaria o restricción `UNIQUE`.
4. **Separación:** encapsular apertura de base de datos y consultas en un servicio/repositorio. Las pantallas no ejecutan SQL.
5. **Integración con Provider:** cargar favoritos al iniciar y sincronizar almacenamiento y UI al agregar o quitar.
6. **Prueba de persistencia:** demostrar que los favoritos se conservan después de cerrar completamente y volver a abrir la app. Probar eliminación y lista vacía.
7. **Documentación:** explicar esquema, claves, operaciones y carga inicial. Guardar `docs/favoritos-guardados.png`, `docs/preferencias-app.png` y `docs/favoritos-reapertura.png`.
8. **Git y calidad:** mínimo 3 commits semánticos; ejecutar `flutter analyze` y pruebas disponibles. No subir datos privados ni archivos temporales.

**Alcance:** `shared_preferences` es para preferencias simples, no sustituye una base de datos. SQLite almacena favoritos estructurados. El modo sin conexión se limita a la información guardada localmente; no significa que toda la API funcione offline.

## Fundamentos UX/UI

- **Continuidad:** una preferencia debe mantenerse después de reiniciar.
- **Feedback:** la interfaz refleja si se guardó o quitó un favorito.
- **Confianza:** no confirmes una operación antes de conocer su resultado.
- **Estado vacío:** explica cómo agregar el primer favorito y permite volver al catálogo.
- **Resiliencia:** si la base falla, informa el problema y evita mostrar datos falsos.
- **Privacidad:** guarda lo necesario; no almacenes credenciales sensibles en preferencias simples.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. `shared_preferences`** | Guarda y recupera preferencia tipada con valor inicial razonable. | Funciona, pero falta recuperación o valor inicial. | Guarda, pero no restaura correctamente. | No implementa. | **/ 1.0** |
| **2. SQLite y modelo** | Tabla y modelo correctos, ID único y esquema documentado. | Base funcional con validaciones incompletas. | Estructura frágil o datos duplicados. | No crea base. | **/ 1.0** |
| **3. CRUD e integración** | Agregar, consultar y quitar actualiza almacenamiento y vistas. | Operaciones principales con inconsistencias menores. | UI y base se desincronizan. | No gestiona favoritos. | **/ 1.0** |
| **4. UX/UI y pruebas** | Evidencia cierre/reapertura, vacío, errores y feedback. | Prueba persistencia básica. | No demuestra reapertura o feedback confuso. | No prueba. | **/ 1.0** |
| **5. Clean Code, Git y documentación** | Servicio aislado, README y ≥3 commits semánticos. | Documentación o commits incompletos. | SQL mezclado con widgets. | No entrega. | **/ 1.0** |

## Dinámica de clase

**Duración: 120 minutos. Modalidad:** demostración, laboratorio y prueba de reapertura.

1. **¿Qué debe recordar la app? (10 min):** clasificar preferencias, favoritos y datos remotos.
2. **Preferencias simples (20 min):** instalar `shared_preferences`, guardar una opción y recuperarla al inicio.
3. **SQLite (25 min):** explicar tabla, columnas, clave primaria, tipos y restricciones.
4. **Repositorio CRUD (30 min):** insertar, consultar y eliminar; convertir filas en modelos.
5. **Provider y prueba real (25 min):** integrar persistencia, cerrar y reabrir.
6. **Revisión (10 min):** duplicados, estados vacíos, análisis estático y evidencias.

## Fundamentos teóricos

### 1. Elegir el almacenamiento

| Tipo de dato | Ejemplo | Solución |
| --- | --- | --- |
| Preferencia simple | Vista compacta, orden | `shared_preferences` |
| Colección estructurada | Favoritos | SQLite (`sqflite`) |
| Datos remotos | Catálogo del servicio | API / caché |
| Credencial | Token privado | Almacenamiento seguro especializado |

### 2. `shared_preferences`

Adecuado para valores sencillos como `bool`, `int`, `double`, `String` y listas de texto. No es una base relacional ni debe almacenar grandes colecciones de objetos.

```dart
import 'package:shared_preferences/shared_preferences.dart';

class PreferenciasService {
  Future<void> guardarVistaCompacta(bool valor) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setBool('vista_compacta', valor);
  }

  Future<bool> obtenerVistaCompacta() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getBool('vista_compacta') ?? false;
  }
}
```

Las operaciones son asíncronas. La pantalla debe contemplar la lectura inicial y no asumir que el valor ya está disponible en el primer `build`.

### 3. SQLite con `sqflite`

SQLite es una base de datos relacional local. La información se organiza en tablas y filas.

```dart
import 'package:sqflite/sqflite.dart';
import 'package:path/path.dart';

Future<Database> abrirBaseDatos() async {
  final ruta = join(await getDatabasesPath(), 'catalogo.db');
  return openDatabase(
    ruta,
    version: 1,
    onCreate: (db, version) async {
      await db.execute('''
        CREATE TABLE favoritos (
          id INTEGER PRIMARY KEY,
          titulo TEXT NOT NULL,
          poster_url TEXT
        )
      ''');
    },
  );
}
```

El ejemplo guarda una copia mínima para identificar y mostrar el favorito. Adapta columnas y tipos al modelo real. El identificador remoto debe ser estable y único.

### 4. CRUD

| Operación | SQL conceptual | Método |
| --- | --- | --- |
| Create | `INSERT` | `db.insert()` |
| Read | `SELECT` | `db.query()` |
| Update | `UPDATE` | `db.update()` |
| Delete | `DELETE` | `db.delete()` |

```dart
Future<void> guardarFavorito(
  Database db,
  Map<String, Object?> fila,
) async {
  await db.insert(
    'favoritos',
    fila,
    conflictAlgorithm: ConflictAlgorithm.replace,
  );
}
```

Utiliza consultas parametrizadas mediante `sqflite`; evita concatenar texto del usuario en sentencias SQL.

### 5. Repositorio y estado

La vista no debe conocer SQL. Un repositorio expone `obtenerFavoritos()`, `agregarFavorito()` y `eliminarFavorito(id)`. Provider coordina el estado visible y delega al repositorio.

```text
Inicio de la app
   ↓
FavoritosProvider
   ↓ carga inicial
FavoritosRepository
   ↓
SQLite
   ↓
Lista de favoritos actualizada
```

Al agregar un favorito, espera la operación de almacenamiento antes de confirmar el resultado o gestiona explícitamente el estado de guardado y la recuperación si falla. Mantén una única fuente de verdad.

### 6. Versionado y migraciones

Cuando cambie el esquema, incrementa la versión y define `onUpgrade`. No borres la base de cada usuario para agregar una columna: diseña una migración que conserve los datos.

## Guía paso a paso

1. Crea desde cero el proyecto `agenda_viajes` con `flutter create` y verifica que compile.
2. Instala `shared_preferences`, `sqflite` y `path`.
3. Define una preferencia sencilla y su valor inicial.
4. Crea `PreferenciasService` y prueba lectura/escritura.
5. Diseña `favoritos` con identificador estable y campos mínimos.
6. Crea `DatabaseService` o `FavoritosRepository`.
7. Implementa conversión entre modelo y fila (`toMap` / `fromMap`).
8. Integra el repositorio con Provider y carga los registros al iniciar.
9. Conecta tarjetas y pantalla de favoritos con operaciones persistentes.
10. Cierra completamente la app, vuelve a abrir y verifica los datos.
11. Prueba quitar un favorito y abrir la pantalla vacía.
12. Documenta esquema, pruebas y evidencias; registra commits.

## Alternativas y retos opcionales

- Añadir una tabla de historial de consultas.
- Persistir tema y orden desde una pantalla de ajustes.
- Crear migración que agregue una columna sin perder favoritos.
- Exportar/importar favoritos en JSON.
- Diseñar caché de detalles para consulta sin conexión.

## Checklist y solución de errores

- [ ] Se distingue entre preferencias y datos estructurados.
- [ ] Preferencia se recupera al reiniciar.
- [ ] Base de datos tiene versión.
- [ ] Tabla evita identificadores duplicados.
- [ ] CRUD está encapsulado.
- [ ] Provider carga y sincroniza favoritos.
- [ ] Se probó cierre y reapertura.
- [ ] Se documentan esquema y límites offline.

| Problema | Causa probable | Acción |
| --- | --- | --- |
| Favoritos desaparecen | Solo se guardaron en memoria | Verificar llamada al repositorio |
| Registros duplicados | Sin clave única | Usar ID estable y restricción primaria |
| Pantalla inicia vacía | Consulta asíncrona | Mostrar carga inicial |
| `no such table` | Tabla no creada o nombre distinto | Revisar `onCreate`, versión y migraciones |
| Cambios no aparecen | Provider no notifica | Revisar flujo repositorio-proveedor |
| `sqflite` no funciona en destino | Plataforma no soportada/configurada | Verificar soporte del paquete |

## Recursos y documentación

- [Paquete `shared_preferences`](https://pub.dev/packages/shared_preferences)
- [Paquete `sqflite`](https://pub.dev/packages/sqflite)
- [Paquete `path`](https://pub.dev/packages/path)
- [Flutter: Persist data with SQLite](https://docs.flutter.dev/cookbook/persistence/sqlite)
- [SQLite: documentación oficial](https://www.sqlite.org/docs.html)

## Reflexión final

La persistencia transforma una interacción temporal en una experiencia continua. El reto es elegir el almacenamiento correcto, mantener la interfaz sincronizada y comprobar que la información sobrevive al cierre.
