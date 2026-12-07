# Clase 12: APIs REST, `FutureBuilder`, `StreamBuilder` y manejo de errores

El catálogo deja de depender exclusivamente de información local y comienza a consultar un servicio web. Se estudia el ciclo de una petición HTTP: solicitud, respuesta, decodificación JSON, conversión a modelos, presentación asíncrona y recuperación ante fallos.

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

Integrar una API REST en Flutter mediante `http`, transformar respuestas JSON en modelos Dart y presentar resultados asíncronos con `FutureBuilder`. La aplicación debe distinguir carga, éxito, contenido vacío y error; además, se introduce `StreamBuilder` para comprender flujos que emiten más de un resultado.

Se articulan **Desarrollo con Flutter** (peticiones HTTP y widgets asíncronos), **Clean Code** (modelos y servicios separados), **UX/UI** (feedback y recuperación) y **Evaluación de app** (pruebas con respuestas válidas, vacías, lentas y fallidas).

### Cambio pedagógico

La petición remota debe responder a una necesidad visible del usuario. Además de cargar datos, la interfaz explica qué está ocurriendo y cómo recuperarse. Cada laboratorio debe distinguir loading, success, empty y error, y probar pérdida de conexión o JSON inesperado.

### Ejercicio asignado: Información de transporte público

Esta clase empieza desde cero con `flutter create transporte_publico`. Consulta una API pública de transporte, clima o alertas de ruta y convierte su JSON a modelos tipados. No reutilices el proyecto de finanzas ni continúes una app anterior.

> **Requisito técnico:** Flutter 3.35 o superior, Dart 3.x y conexión a internet. Instalar `http` con `flutter pub add http`.

## Tarea

### La información de transporte se conecta al mundo real

Crea desde cero un proyecto nuevo. La app consultará una API pública relacionada con transporte, clima o alertas y mostrará resultados remotos. La interfaz debe seguir siendo comprensible cuando la conexión sea lenta, no existan resultados o el servidor responda con un error.

### Requisitos obligatorios del entregable

1. **Servicio HTTP:** crear un servicio en `lib/services/` o `lib/data/` responsable de ejecutar GET, validar el código HTTP y devolver datos tipados. La vista no debe ejecutar `http.get` directamente.
2. **Modelo de respuesta:** implementar `Pelicula.fromJson` o adaptar el modelo existente. Convertir de forma segura campos opcionales, números, textos e imágenes según el JSON real.
3. **Catálogo remoto:** reemplazar la fuente local por la respuesta de la API y conservar tarjetas reutilizables y navegación al detalle.
4. **Estados asíncronos:** utilizar `FutureBuilder` para carga, datos, lista vacía y error. Incluir reintento.
5. **Manejo de errores:** contemplar falta de internet, timeout, HTTP no exitoso, JSON inesperado y respuesta sin resultados. No mostrar trazas técnicas al usuario.
6. **Documentación y evidencias:** documentar API, endpoint (sin secretos), modelo, casos de prueba y decisiones UX/UI. Guardar `docs/catalogo-cargando.png`, `docs/catalogo-api.png` y `docs/catalogo-error.png`.
7. **Git y calidad:** mínimo 3 commits semánticos; ejecutar `flutter analyze` y `flutter test` cuando existan pruebas. No incluir `build/`, `.dart_tool/`, claves ni tokens.

**Credenciales:** si la API requiere clave, configúrala localmente y exclúyela del repositorio. No publiques tokens en código, capturas ni commits. La API seleccionada debe respetar sus límites y condiciones de uso.

## Fundamentos UX/UI

- **Visibilidad del estado:** indicar si la aplicación está cargando, terminó o encontró un problema.
- **Prevención de incertidumbre:** evitar pantallas en blanco e indicadores infinitos.
- **Mensajes accionables:** explicar qué ocurrió y ofrecer reintentar.
- **Estado vacío distinto del error:** “No hay películas” no equivale a “No fue posible cargar el catálogo”.
- **Continuidad:** conservar navegación y diseño de las tarjetas de la Clase 11.
- **Accesibilidad:** indicadores semánticos, contraste suficiente y mensajes legibles.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Servicio HTTP y modelo** | Petición encapsulada, validación HTTP y conversión segura a modelo tipado. | Servicio funcional con validaciones incompletas. | Petición mezclada con la vista o uso extensivo de `dynamic`. | No consume API. | **/ 1.0** |
| **2. Integración del catálogo** | Datos remotos integrados y navegación al detalle funcional. | Catálogo remoto funcional con detalles menores. | Muestra datos, pero rompe navegación o diseño. | No presenta resultados. | **/ 1.0** |
| **3. Estados y errores** | Diferencia carga, éxito, vacío y error; incluye reintento. | Presenta estados principales, omite algún caso. | Solo contempla carga y éxito. | Pantalla en blanco o bloqueo. | **/ 1.0** |
| **4. UX/UI y evaluación** | Mensajes claros, accesibilidad y pruebas de escenarios documentadas. | Interfaz comprensible con pruebas limitadas. | Mensajes genéricos y sin evidencias. | No evalúa experiencia. | **/ 1.0** |
| **5. Clean Code, Git y documentación** | Servicio separado, README completo y ≥3 commits semánticos. | Documentación o historial incompleto. | Lógica acoplada y entrega poco documentada. | No entrega enlace o app ejecutable. | **/ 1.0** |

## Dinámica de clase

**Duración sugerida: 120 minutos. Modalidad:** explicación, demostración, laboratorio y pruebas de fallos.

1. **¿De dónde vienen los datos? (10 min):** comparar JSON local y respuesta HTTP; identificar endpoint, método y estructura.
2. **Peticiones HTTP y JSON (25 min):** instalar `http`, ejecutar GET, revisar `statusCode` y `body`, decodificar con `jsonDecode`.
3. **Modelo y servicio (25 min):** implementar `Pelicula.fromJson`, encapsular la petición y probar la respuesta.
4. **`FutureBuilder` (25 min):** conectar el servicio y construir carga, error, vacío y éxito.
5. **Fallos y `StreamBuilder` (25 min):** probar timeout y desconexión. Comparar `Future` (un resultado) con `Stream` (secuencia de eventos).
6. **Revisión y cierre (10 min):** `flutter analyze`, evidencias y commits.

## Fundamentos teóricos

### 1. API REST y HTTP

Una API permite intercambiar información mediante solicitudes y respuestas. Métodos habituales:

| Método | Uso |
| --- | --- |
| `GET` | Consultar recursos |
| `POST` | Crear un recurso |
| `PUT` / `PATCH` | Actualizar |
| `DELETE` | Eliminar |

La respuesta incluye un código HTTP y, con frecuencia, JSON. Un `200` suele indicar éxito; `404`, recurso inexistente; `500`, error del servidor. Valida el código antes de interpretar el cuerpo.

### 2. Petición con `http`

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

Future<List<Pelicula>> obtenerPeliculas() async {
  final uri = Uri.parse('https://api.example.com/movies');
  final respuesta = await http.get(uri).timeout(
    const Duration(seconds: 15),
  );

  if (respuesta.statusCode != 200) {
    throw Exception('No fue posible consultar el catálogo');
  }

  final decoded = jsonDecode(utf8.decode(respuesta.bodyBytes));
  if (decoded is! List) {
    throw const FormatException('Formato de respuesta inesperado');
  }

  return decoded
      .whereType<Map<String, dynamic>>()
      .map(Pelicula.fromJson)
      .toList();
}
```

`api.example.com` es ilustrativo. Sustitúyelo por el endpoint real. Si el JSON devuelve un objeto contenedor como `{ "results": [...] }`, extrae esa lista antes de convertirla.

### 3. Modelo de datos

```dart
class Pelicula {
  final int id;
  final String titulo;
  final String? posterUrl;

  const Pelicula({
    required this.id,
    required this.titulo,
    this.posterUrl,
  });

  factory Pelicula.fromJson(Map<String, dynamic> json) {
    return Pelicula(
      id: (json['id'] as num).toInt(),
      titulo: (json['title'] ?? 'Sin título').toString(),
      posterUrl: json['poster_path']?.toString(),
    );
  }
}
```

Adapta las claves al contrato real de la API. No todos los proveedores usan `title`, `poster_path` o el mismo formato de identificador.

### 4. `FutureBuilder`

Un `Future` representa una operación que entregará un resultado o error. `FutureBuilder` reconstruye la interfaz según su estado.

```dart
FutureBuilder<List<Pelicula>>(
  future: futurePeliculas,
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return const Center(child: CircularProgressIndicator());
    }
    if (snapshot.hasError) {
      return Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            const Text('No pudimos cargar el catálogo.'),
            ElevatedButton(
              onPressed: recargar,
              child: const Text('Reintentar'),
            ),
          ],
        ),
      );
    }
    final peliculas = snapshot.data ?? [];
    if (peliculas.isEmpty) {
      return const Center(child: Text('No hay películas disponibles.'));
    }
    return ListView.builder(
      itemCount: peliculas.length,
      itemBuilder: (context, index) =>
          TarjetaPelicula(pelicula: peliculas[index]),
    );
  },
)
```

No crees el `Future` en cada reconstrucción de `build`, porque podrías disparar solicitudes repetidas. Inicialízalo en `initState` o consérvalo en estado y reemplázalo al reintentar.

### 5. `FutureBuilder` frente a `StreamBuilder`

| Herramienta | Representa | Ejemplo |
| --- | --- | --- |
| `FutureBuilder` | Un resultado asíncrono | Descargar el catálogo una vez |
| `StreamBuilder` | Secuencia de eventos | Actualizaciones periódicas o eventos en tiempo real |

`StreamBuilder` no reemplaza a `FutureBuilder`: úsalo cuando la fuente emita múltiples valores.

### 6. Manejo de errores

- **`SocketException`:** informar que no hay conexión y permitir reintentar.
- **Timeout:** explicar que el servicio tardó demasiado.
- **HTTP no exitoso:** registrar el código para depuración y mostrar un mensaje general.
- **`FormatException`:** evitar que un campo inesperado rompa toda la vista.
- **Lista vacía:** mostrar estado vacío, no una alerta de error.

No muestres tokens, URLs privadas ni trazas completas al usuario.

## Guía paso a paso

1. Crea el proyecto `transporte_publico` con `flutter create` y verifica que compile desde cero.
2. Instala `flutter pub add http`.
3. Selecciona una API pública y revisa documentación, límites y estructura JSON.
4. Crea `lib/services/pelicula_service.dart`.
5. Adapta `lib/models/pelicula.dart` al JSON real.
6. Prueba el servicio sin interfaz y valida respuesta correcta y fallida.
7. Conecta el servicio con `FutureBuilder`.
8. Implementa carga, éxito, vacío, error y reintento.
9. Verifica tarjetas y navegación al detalle.
10. Simula desconexión o endpoint inválido y registra resultados.
11. Ejecuta `flutter analyze`, realiza capturas y registra commits.

## Alternativas y retos opcionales

- Incorporar paginación si la API la soporta.
- Agregar búsqueda remota con parámetros de consulta.
- Implementar caché temporal en memoria.
- Crear pruebas del servicio con respuestas simuladas.
- Mostrar la fecha de última actualización.

## Checklist y solución de errores

- [ ] `http` está declarado en `pubspec.yaml`.
- [ ] URL y parámetros corresponden a la documentación.
- [ ] Servicio valida código HTTP y timeout.
- [ ] Modelo coincide con el JSON real.
- [ ] `FutureBuilder` diferencia carga, error, vacío y éxito.
- [ ] Reintentar genera una nueva solicitud.
- [ ] No hay claves privadas en Git.
- [ ] Se conservan navegación y componentes reutilizables.
- [ ] Se documentaron pruebas y evidencias.

| Problema | Causa probable | Acción |
| --- | --- | --- |
| `SocketException` | Red, DNS o endpoint inaccesible | Verificar conexión y URL |
| `401` / `403` | Clave ausente o permisos | Revisar autenticación |
| `404` | Endpoint incorrecto | Comparar con documentación |
| Error de tipo JSON | Estructura asumida incorrecta | Inspeccionar respuesta y adaptar modelo |
| Carga infinita | Future recreado o estado no resuelto | Conservar Future y revisar operación |
| Imágenes no aparecen | URL incompleta o ruta relativa | Construir URL según el proveedor |

## Recursos y documentación

- [Flutter: Fetch data from the internet](https://docs.flutter.dev/cookbook/networking/fetch-data)
- [Paquete `http`](https://pub.dev/packages/http)
- [API `FutureBuilder`](https://api.flutter.dev/flutter/widgets/FutureBuilder-class.html)
- [API `StreamBuilder`](https://api.flutter.dev/flutter/widgets/StreamBuilder-class.html)
- [Dart: Convert JSON](https://dart.dev/libraries/dart-convert)
- [Dart: Asynchronous programming](https://dart.dev/language/async)

## Reflexión final

Una API amplía las posibilidades de una aplicación, pero introduce incertidumbre: la red puede ser lenta, los datos cambian y el servidor puede fallar. Una buena implementación conserva una experiencia clara y recuperable en todos esos escenarios.
