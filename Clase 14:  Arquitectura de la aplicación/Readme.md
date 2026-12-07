# Clase 14: Arquitectura de la aplicación, capas y organización del proyecto

En esta sesión se reorganiza el proyecto para separar responsabilidades. El catálogo, la API, la base de datos, el estado y las vistas pasan a una estructura comprensible, comprobable y ampliable.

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

Refactorizar la aplicación en capas con responsabilidades definidas: modelos, servicios/repositorios, proveedores y vistas. La interfaz no debe depender directamente de HTTP o SQL; los modelos no contienen lógica visual y el estado compartido coordina las capas.

Se trabajan **Clean Code** (cohesión y bajo acoplamiento), **Flutter** (organización por capas o funcionalidades), **UX/UI** (consistencia sin alterar flujos) y **Evaluación de app** (análisis estático, DevTools y pruebas de regresión).

### Cambio pedagógico

Esta sesión audita y refactoriza el producto real del estudiante. Presentación, datos y lógica de negocio deben quedar separados; los modelos no conocen widgets y las vistas no ejecutan HTTP ni SQL. Conserva el flujo funcional mientras documenta dependencias y decisiones.

### Ejercicio asignado: Catálogo de productos locales

Esta clase empieza desde cero con `flutter create catalogo_locales`. Implementa primero un flujo pequeño de productos o comercios locales, luego organiza explícitamente modelos, servicios, repositorios, providers y vistas. No reutilices código de agenda de viajes ni automatices la reorganización sin explicar las responsabilidades.

> **Requisito técnico:** Proyecto nuevo con Flutter 3.35 o superior, Dart 3.x y `provider`. Esta clase reorganiza esa aplicación desde su propio diseño de arquitectura.

## Tarea

### De un proyecto que funciona a uno mantenible

Crea desde cero el proyecto `catalogo_locales`. Diseña el flujo principal y luego reorganiza el código desde el inicio para separar API o datos locales, persistencia si aplica, estado y pantallas.

### Requisitos obligatorios del entregable

1. **Estructura por capas:** organizar como mínimo `models/`, `services/` o `data/`, `providers/` y `screens/` o `views/`. Se permite organizar por funcionalidades si las responsabilidades son claras.
2. **Modelos independientes:** representan datos y conversiones; no importan widgets ni ejecutan HTTP o SQL.
3. **Servicios y repositorios:** encapsulan API y base de datos. Las vistas no ejecutan `http.get`, `openDatabase` ni sentencias SQL.
4. **Estado compartido:** Provider coordina datos y acciones delegando en servicios/repositorios. No duplicar fuentes de verdad.
5. **Vistas enfocadas:** componen widgets, presentan estados y envían acciones; no contienen lógica de infraestructura en `build`.
6. **Diagrama y documentación:** incluir árbol de carpetas, diagrama de dependencias, responsabilidad por capa, dos decisiones de arquitectura y un límite conocido.
7. **Verificación:** ejecutar `flutter analyze`, `flutter test` si hay pruebas y recorrer catálogo, detalle, favoritos, persistencia y errores de API. Guardar `docs/estructura-proyecto.png`, `docs/flujo-catalogo.png` y `docs/devtools-inspector.png`.
8. **Git:** mínimo 3 commits semánticos. Separar estructura, movimiento de responsabilidades y correcciones; evitar un único commit masivo.

## Fundamentos UX/UI

- **Consistencia:** cambios en favoritos se reflejan en catálogo, detalle y favoritos.
- **Menos regresiones:** cambiar API sin rehacer la interfaz.
- **Estados explícitos:** carga, error y vacío conservan lenguaje visual coherente.
- **Mantenibilidad:** nombres y carpetas predecibles facilitan el trabajo en equipo.
- **Accesibilidad:** no eliminar etiquetas, semántica, áreas táctiles ni foco durante la refactorización.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Organización por capas** | Estructura coherente y árbol documentado; responsabilidades claras. | Organización funcional con algunas mezclas. | Archivos grandes y estructura difícil de seguir. | No reorganiza. | **/ 1.0** |
| **2. Separación de dependencias** | Vistas sin HTTP/SQL; servicios sin widgets; modelos independientes. | Separa la mayoría de dependencias. | Infraestructura y UI acopladas. | No separa. | **/ 1.0** |
| **3. Estado y flujo de datos** | Provider delega en repositorios y mantiene fuente de verdad. | Funciona con duplicación puntual. | Estado desincronizado o lógica duplicada. | Se rompen funciones. | **/ 1.0** |
| **4. Calidad y evaluación** | Analyze, pruebas y DevTools documentados; flujos verificados. | Verificación parcial sin errores críticos. | No prueba regresiones. | La app no compila. | **/ 1.0** |
| **5. Documentación y Git** | Diagrama, árbol, decisiones y ≥3 commits semánticos. | Documentación o historial incompleto. | Refactorización sin explicar decisiones. | No entrega. | **/ 1.0** |

## Dinámica de clase

**Duración: 120 minutos. Modalidad:** auditoría, diseño de arquitectura y refactorización guiada.

1. **Diagnóstico (15 min):** localizar HTTP, SQL, modelos, Provider y widgets; detectar archivos con múltiples responsabilidades.
2. **Diseñar capas (20 min):** crear diagrama de dependencias y decidir qué pertenece a cada carpeta.
3. **Refactorizar servicios (25 min):** mover API y persistencia fuera de pantallas.
4. **Refactorizar Provider y vistas (25 min):** hacer que Provider coordine repositorios y las pantallas presenten datos y acciones.
5. **DevTools y regresión (25 min):** inspeccionar árbol, reconstrucciones, errores y rendimiento; recorrer flujos.
6. **Documentación (10 min):** revisar diagrama, árbol, commits y `flutter analyze`.

## Fundamentos teóricos

### 1. ¿Por qué separar responsabilidades?

Cuando una pantalla realiza HTTP, ejecuta SQL, transforma JSON y construye widgets, cualquier cambio puede afectar varias partes. Separar responsabilidades reduce acoplamiento y facilita probar cada capa.

Estructura de referencia:

```text
lib/
├── main.dart
├── models/
│   └── pelicula.dart
├── services/
│   ├── api/
│   │   └── pelicula_api_service.dart
│   └── local/
│       ├── database_service.dart
│       └── preferencias_service.dart
├── repositories/
│   └── peliculas_repository.dart
├── providers/
│   ├── catalogo_provider.dart
│   └── favoritos_provider.dart
├── screens/
│   ├── home_screen.dart
│   ├── detalle_screen.dart
│   └── favoritos_screen.dart
├── widgets/
│   ├── tarjeta_pelicula.dart
│   └── estado_catalogo.dart
└── utils/
```

Es una referencia, no una obligación literal. También puede organizarse por funcionalidades (`features/catalogo`, `features/favoritos`) manteniendo responsabilidades claras.

### 2. Responsabilidad de cada capa

| Capa | Responsabilidad | No debería hacer |
| --- | --- | --- |
| `models` | Representar entidades y conversiones | Construir pantallas o llamar APIs |
| `services` | Comunicarse con API, SQLite o preferencias | Decidir apariencia |
| `repositories` | Coordinar fuentes y exponer operaciones de dominio | Renderizar widgets |
| `providers` | Mantener y notificar estado compartido | Ejecutar SQL en `build` |
| `screens` / `views` | Componer pantallas y presentar estados | Conocer detalles HTTP/SQL |
| `widgets` | Componentes reutilizables | Ser una capa de persistencia |

### 3. Dirección de dependencias

```text
Screen / View
     │ acciones y estado
     ▼
Provider
     │ operaciones de dominio
     ▼
Repository
   ┌─┴──────────┐
   ▼            ▼
API Service   Local DB Service
   │            │
   ▼            ▼
Red           SQLite
```

La dirección evita que un servicio importe una pantalla o que un modelo dependa de Material. Evita ciclos entre capas.

### 4. Ejemplo de separación

Servicio:

```dart
class PeliculaApiService {
  Future<List<Pelicula>> obtenerPeliculas() async {
    // HTTP, validación y transformación JSON.
    throw UnimplementedError();
  }
}
```

Repositorio:

```dart
class PeliculasRepository {
  PeliculasRepository(this.apiService);
  final PeliculaApiService apiService;

  Future<List<Pelicula>> cargarCatalogo() {
    return apiService.obtenerPeliculas();
  }
}
```

Proveedor:

```dart
class CatalogoProvider extends ChangeNotifier {
  CatalogoProvider(this.repository);
  final PeliculasRepository repository;

  List<Pelicula> _peliculas = [];
  bool _cargando = false;
  String? _error;

  List<Pelicula> get peliculas => List.unmodifiable(_peliculas);
  bool get cargando => _cargando;
  String? get error => _error;

  Future<void> cargar() async {
    _cargando = true;
    _error = null;
    notifyListeners();
    try {
      _peliculas = await repository.cargarCatalogo();
    } catch (_) {
      _error = 'No fue posible cargar el catálogo.';
    } finally {
      _cargando = false;
      notifyListeners();
    }
  }
}
```

El ejemplo es ilustrativo. Adapta inyección y manejo de errores; durante depuración conserva registros técnicos seguros.

### 5. DevTools

- **Flutter Inspector:** jerarquía, constraints y problemas de layout.
- **Performance:** frames lentos y trabajo excesivo en UI.
- **Memory:** crecimiento de memoria y objetos retenidos.
- **Logging:** excepciones y trazas.

DevTools complementa pruebas y análisis estático, no los reemplaza.

## Guía paso a paso

1. Crea una rama Git y confirma que la app funciona.
2. Dibuja el flujo actual: API, modelos, Provider, base de datos y pantallas.
3. Crea carpetas de destino y mueve primero modelos.
4. Extrae HTTP a `services/api/` y SQLite a `services/local/`.
5. Crea o ajusta repositorios con operaciones de dominio.
6. Refactoriza proveedores para depender de repositorios.
7. Actualiza pantallas para consumir Provider y presentar estados.
8. Revisa imports y elimina dependencias circulares.
9. Ejecuta `flutter analyze` y pruebas; recorre los flujos.
10. Abre DevTools e inspecciona árbol, layout o reconstrucciones.
11. Documenta árbol, diagrama y decisiones; registra commits pequeños.

## Alternativas y retos opcionales

- Organizar por funcionalidades.
- Introducir interfaces de repositorios para pruebas con implementaciones falsas.
- Crear pruebas unitarias del repositorio.
- Añadir inyección de dependencias sin paquete adicional.
- Documentar decisiones mediante ADR (*Architecture Decision Record*).

## Checklist y solución de errores

- [ ] Modelos no importan `material.dart`.
- [ ] Pantallas no realizan HTTP ni SQL.
- [ ] Servicios no conocen widgets.
- [ ] Provider coordina estado y repositorios.
- [ ] No hay dos fuentes de verdad para favoritos.
- [ ] Árbol y diagrama coinciden con el código.
- [ ] `flutter analyze` se ejecuta correctamente.
- [ ] Catálogo, detalle, favoritos y persistencia funcionan.

| Problema | Causa probable | Acción |
| --- | --- | --- |
| `Target of URI doesn't exist` | Import incorrecto tras mover archivos | Actualizar rutas y mayúsculas |
| Dependencia circular | Dos capas se importan mutuamente | Revisar dirección de dependencias |
| Provider no encontrado | Proveedor fuera del árbol | Revisar `MultiProvider` |
| App deja de cargar | Enlace proveedor-repositorio roto | Seguir el flujo desde la vista |
| Estado duplicado | Pantalla y Provider mantienen copias | Definir fuente de verdad |
| Muchas reconstrucciones | Suscripción demasiado amplia | Revisar `watch`, `select` y alcance |

## Recursos y documentación

- [Flutter: arquitectura recomendada](https://docs.flutter.dev/app-architecture)
- [Flutter DevTools](https://docs.flutter.dev/tools/devtools)
- [Flutter Inspector](https://docs.flutter.dev/tools/devtools/inspector)
- [Dart: Effective Dart](https://dart.dev/effective-dart)
- [Provider](https://pub.dev/packages/provider)

## Reflexión final

Una aplicación mantenible no se define por la cantidad de carpetas, sino por la claridad de sus responsabilidades y dependencias. La arquitectura debe ayudar a entender, probar y ampliar el proyecto sin alterar lo que ya funciona.
