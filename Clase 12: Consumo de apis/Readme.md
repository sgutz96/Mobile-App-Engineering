# Clase 12: APIs, FutureBuilder y manejo de errores

En esta clase la app deja de depender de datos locales y consulta una API REST. Se mantiene el ciclo completo de una petición (HTTP, JSON, modelo tipado, presentación asíncrona) y se diseñan los cuatro estados de la interfaz: **loading, success, empty y error**, incluyendo los fallos de conectividad.

## Objetivo

- **Mantener HTTP y serialización JSON:** `http.get`, validación de `statusCode`, `jsonDecode`.
- **Introducir modelos de datos:** convertir el JSON en clases Dart tipadas con `fromMap` defensivo.
- **Diferenciar loading, success, empty y error** como cuatro estados con interfaz propia.
- **Trabajar fallos de conectividad:** sin conexión, tiempo agotado, error del servidor y datos inesperados.
- **Mantener `FutureBuilder` como contenido central** de la clase.
- **Dejar `StreamBuilder` para un ejercicio complementario** (no evaluado).

**Entregable:** una integración de API con estados UX completos (ejercicio asignado: `transporte_publico`).

> **Requisito técnico:** Flutter 3.35 o superior (Dart 3.x) y conexión a internet. Instala la dependencia con `flutter pub add http`.

## Ejercicio asignado: Pronóstico para tu trayecto

Crea desde cero `flutter create transporte_publico`. La app muestra el pronóstico por hora (temperatura y probabilidad de lluvia) para ayudar a decidir cuándo salir a tomar el transporte público. Usa la API gratuita **Open-Meteo**, que no requiere clave. No reutilices proyectos de clases anteriores.

Ejemplo de endpoint (ajusta las coordenadas a tu ciudad y verifica los nombres de campos en la documentación):

```
https://api.open-meteo.com/v1/forecast?latitude=4.711&longitude=-74.072&hourly=temperature_2m,precipitation_probability&forecast_days=1&timezone=auto
```

La respuesta trae series paralelas dentro de `hourly`, no una lista de objetos. Convertirlas en modelos es parte del ejercicio:

```
{
  "hourly": {
    "time": ["2026-12-07T08:00", "2026-12-07T09:00"],
    "temperature_2m": [13.5, 14.0],
    "precipitation_probability": [10, 60]
  }
}
```

Si prefieres otra API pública de transporte o alertas, es válida siempre que respete sus límites y condiciones de uso.

### Requisitos obligatorios

1. **Servicio HTTP** en `lib/services/`: ejecuta el GET con un `http.Client` inyectable, aplica *timeout*, valida el código HTTP y devuelve datos tipados. Ninguna vista llama a `http.get`.
2. **Modelo tipado** (`PronosticoHora`) con `fromMap` defensivo. Un registro inválido se omite; una estructura raíz inválida lanza `FormatException`.
3. **`FutureBuilder` central** con cuatro estados diferenciados (cargando, datos, vacío, error) y botón de reintento que genera una nueva solicitud. El `Future` no se crea dentro de `build`.
4. **Fallos de conectividad:** sin conexión, tiempo agotado, error HTTP y JSON inesperado, cada uno con un mensaje claro y sin trazas técnicas.
5. **Pruebas sin red** con `MockClient`: al menos 4 casos (respuesta válida, vacía, HTTP 500, JSON inesperado o sin conexión).
6. **Documentación y evidencias:** API usada, endpoint, modelo, tabla de escenarios probados y decisiones UX/UI en el `README.md`. Capturas en `docs/`: `pronostico-cargando.png`, `pronostico-datos.png`, `pronostico-vacio.png` y `pronostico-error.png`.
7. **Git y calidad:** mínimo 3 commits semánticos, `flutter analyze` y `flutter test` sin errores, sin `build/`, `.dart_tool/`, claves ni tokens.

> **Credenciales:** si usas una API con clave, configúrala localmente y exclúyela del repositorio. No publiques tokens en código, capturas ni commits.

> **Complementario (no evaluado):** el ejercicio de `StreamBuilder` aparece al final de la guía.

## Fundamentos UX/UI

- **Visibilidad del estado:** la persona siempre sabe si la app está cargando, terminó o falló.
- **Sin incertidumbre:** nada de pantallas en blanco ni indicadores que giran sin explicación.
- **Estado vacío distinto del error:** *sin datos para mostrar* no es lo mismo que *no pudimos cargar*.
- **Mensajes accionables:** explican qué ocurrió en lenguaje claro y ofrecen reintentar.
- **Accesibilidad:** indicadores con etiqueta semántica, contraste suficiente y mensajes legibles con texto grande.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| --- | --- | --- | --- | --- |
| **1. Servicio HTTP, JSON y modelos** | Petición encapsulada con cliente inyectable, timeout, validación HTTP y conversión segura a modelo tipado. | Servicio funcional con validaciones incompletas. | Petición dentro de la vista o uso extensivo de `dynamic`. | No consume API. |
| **2. `FutureBuilder` y cuatro estados** | Loading, success, empty y error con interfaz propia y reintento que lanza una nueva solicitud. | Presenta tres estados o el reintento no funciona. | Solo carga y éxito. | Pantalla en blanco o bloqueo. |
| **3. Conectividad y errores** | Distingue sin conexión, timeout, HTTP y formato, con mensajes específicos y sin trazas. | Mensaje genérico único para todos los errores. | Excepciones sin controlar. | No maneja errores. |
| **4. UX/UI y evaluación** | Mensajes claros, accesibilidad, 4 pruebas con `MockClient` y escenarios documentados. | Interfaz comprensible con pruebas o documentación limitadas. | Sin pruebas ni evidencias. | No evalúa la experiencia. |
| **5. Clean Code, Git y documentación** | Capas separadas, README completo, 4 capturas y 3 o más commits semánticos. | Documentación o historial incompleto. | Lógica acoplada, sin historial o con claves en Git. | No entrega enlace. |

## Dinámica de clase (120 minutos)

1. **¿De dónde vienen los datos? (10 min):** comparar JSON local y respuesta HTTP; identificar endpoint, método y estructura. Abrir el endpoint en el navegador.
2. **HTTP y JSON (20 min):** instalar `http`, GET, `statusCode`, `body` y `jsonDecode`.
3. **Modelos y servicio (25 min):** `PronosticoHora`, parser defensivo y servicio con `http.Client` inyectable.
4. **`FutureBuilder` y cuatro estados (30 min):** conectar servicio y pantalla; diseñar cargando, datos, vacío y error con reintento.
5. **Fallos de conectividad y pruebas (30 min):** modo avión, endpoint inválido, latencia simulada y pruebas con `MockClient`.
6. **Cierre (5 min):** `flutter analyze`, `flutter test`, evidencias y commits.

## Fundamentos teóricos

### 1. Ciclo de una petición

Solicitud (método, URL, parámetros), respuesta (código y cuerpo), decodificación con `jsonDecode`, conversión a modelos y presentación. Valida el código antes de interpretar el cuerpo: `200` indica éxito, `404` recurso inexistente, `429` demasiadas solicitudes y `500` error del servidor.

### 2. Modelos de datos

Un modelo tipado evita `dynamic` y concentra la conversión en un solo lugar. El JSON externo no es de fiar: valida la estructura antes de castear y omite o corrige los registros defectuosos en lugar de tumbar toda la pantalla.

### 3. Los cuatro estados

| Estado | Cuándo ocurre | Qué ve la persona | Acción |
| --- | --- | --- | --- |
| Loading | El `Future` no ha terminado | Indicador y mensaje *Consultando el pronóstico...* | Esperar |
| Success | Llegó una lista con datos | La lista de horas | Consultar, recargar |
| Empty | Llegó una lista vacía | *No hay datos de pronóstico por ahora* | Recargar |
| Error | El `Future` terminó con excepción | Mensaje según el tipo de fallo | Reintentar |

### 4. Fallos de conectividad

| Situación | Se detecta como | Mensaje al usuario |
| --- | --- | --- |
| Sin red o DNS | `SocketException` o `http.ClientException` | Sin conexión a internet. Revisa tu red. |
| Respuesta lenta | `TimeoutException` | El servicio tardó demasiado en responder. |
| HTTP distinto de 200 | `statusCode` | El servicio no está disponible por ahora. |
| JSON inesperado | `FormatException` | Recibimos datos que no pudimos interpretar. |

El código HTTP y la excepción original son para depuración; nunca se muestran al usuario, igual que las URL privadas o los tokens.

### 5. `FutureBuilder`

Reconstruye la interfaz según el estado del `Future`. Regla clave: **no crees el `Future` dentro de `build`**, porque cada reconstrucción lanzaría otra solicitud. Guárdalo en el `State` (`initState`) y reemplázalo con `setState` al reintentar.

> **Permiso de red:** en Android, la app necesita `android.permission.INTERNET` en `AndroidManifest.xml` (los proyectos nuevos lo traen en el manifiesto de depuración). En macOS hay que habilitar `com.apple.security.network.client` en los *entitlements*.

## Guía paso a paso

### Paso 1: Crear el proyecto

```
flutter create transporte_publico
cd transporte_publico
flutter pub add http
git init
git add .
git commit -m "chore: crear proyecto transporte_publico"
```

### Paso 2: Modelo y parser

`lib/models/pronostico_hora.dart`:

```
class PronosticoHora {
  final DateTime hora;
  final double temperatura;
  final int probabilidadLluvia;

  const PronosticoHora({
    required this.hora,
    required this.temperatura,
    required this.probabilidadLluvia,
  });

  factory PronosticoHora.fromMap(Map<String, dynamic> m) {
    final hora = DateTime.tryParse('${m['hora']}');
    final temperatura = double.tryParse('${m['temperatura']}');
    if (hora == null || temperatura == null) {
      throw const FormatException('Registro de pronóstico incompleto');
    }
    return PronosticoHora(
      hora: hora,
      temperatura: temperatura,
      probabilidadLluvia: (num.tryParse('${m['lluvia']}') ?? 0).round(),
    );
  }
}
```

`lib/models/parser_pronostico.dart` transforma las series paralelas en una lista de modelos:

```
import 'pronostico_hora.dart';

List<PronosticoHora> parsearPronostico(Object? json) {
  if (json is! Map<String, dynamic>) {
    throw const FormatException('Se esperaba un objeto JSON');
  }
  final hourly = json['hourly'];
  if (hourly is! Map<String, dynamic>) {
    throw const FormatException('Falta el bloque hourly');
  }
  final tiempos = hourly['time'];
  final temperaturas = hourly['temperature_2m'];
  final lluvia = hourly['precipitation_probability'];
  if (tiempos is! List || temperaturas is! List) {
    throw const FormatException('Faltan series de datos');
  }

  final resultado = <PronosticoHora>[];
  for (var i = 0; i < tiempos.length && i < temperaturas.length; i++) {
    try {
      resultado.add(PronosticoHora.fromMap({
        'hora': tiempos[i],
        'temperatura': temperaturas[i],
        'lluvia': lluvia is List && i < lluvia.length ? lluvia[i] : 0,
      }));
    } on FormatException {
      continue; // se omite el registro inválido
    }
  }
  return resultado;
}
```

### Paso 3: Servicio HTTP con errores tipados

`lib/services/servicio_pronostico.dart`:

```
import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'package:http/http.dart' as http;
import '../models/parser_pronostico.dart';
import '../models/pronostico_hora.dart';

enum TipoError { sinConexion, tiempoAgotado, servidor, formato }

class ErrorDeCarga implements Exception {
  final TipoError tipo;
  final int? codigoHttp;
  const ErrorDeCarga(this.tipo, {this.codigoHttp});
}

class ServicioPronostico {
  final http.Client _cliente;

  ServicioPronostico({http.Client? cliente})
      : _cliente = cliente ?? http.Client();

  static final Uri _endpoint = Uri.https('api.open-meteo.com', '/v1/forecast', {
    'latitude': '4.711',
    'longitude': '-74.072',
    'hourly': 'temperature_2m,precipitation_probability',
    'forecast_days': '1',
    'timezone': 'auto',
  });

  Future<List<PronosticoHora>> obtenerPronostico() async {
    try {
      final respuesta =
          await _cliente.get(_endpoint).timeout(const Duration(seconds: 10));
      if (respuesta.statusCode != 200) {
        throw ErrorDeCarga(TipoError.servidor, codigoHttp: respuesta.statusCode);
      }
      return parsearPronostico(jsonDecode(utf8.decode(respuesta.bodyBytes)));
    } on ErrorDeCarga {
      rethrow;
    } on TimeoutException {
      throw const ErrorDeCarga(TipoError.tiempoAgotado);
    } on SocketException {
      throw const ErrorDeCarga(TipoError.sinConexion);
    } on http.ClientException {
      throw const ErrorDeCarga(TipoError.sinConexion);
    } on FormatException {
      throw const ErrorDeCarga(TipoError.formato);
    }
  }
}
```

El cliente inyectable permite sustituir la red por un `MockClient` en las pruebas. Haz commit:

```
git add .
git commit -m "feat: agregar modelo, parser y servicio de pronostico"
```

### Paso 4: Widgets de estado

Crea tres componentes sencillos en `lib/widgets/`: `EstadoCargando`, `EstadoVacio` y `EstadoError`. El de error traduce el tipo de fallo a un mensaje y ofrece reintento:

```
import 'package:flutter/material.dart';
import '../services/servicio_pronostico.dart';

class EstadoError extends StatelessWidget {
  final TipoError tipo;
  final VoidCallback onReintentar;

  const EstadoError({super.key, required this.tipo, required this.onReintentar});

  String get _mensaje => switch (tipo) {
        TipoError.sinConexion =>
          'Sin conexión a internet. Revisa tu red e inténtalo de nuevo.',
        TipoError.tiempoAgotado =>
          'El servicio tardó demasiado en responder.',
        TipoError.servidor =>
          'El servicio no está disponible por ahora.',
        TipoError.formato =>
          'Recibimos datos que no pudimos interpretar.',
      };

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Icon(Icons.cloud_off, size: 64, color: Theme.of(context).colorScheme.error),
            const SizedBox(height: 16),
            Text(_mensaje, textAlign: TextAlign.center),
            const SizedBox(height: 16),
            FilledButton(onPressed: onReintentar, child: const Text('Reintentar')),
          ],
        ),
      ),
    );
  }
}
```

`EstadoCargando` muestra un `CircularProgressIndicator` envuelto en `Semantics(label: 'Cargando pronóstico')` y el texto *Consultando el pronóstico...*. `EstadoVacio` recibe un mensaje y un `onRecargar`.

### Paso 5: `FutureBuilder` como centro de la pantalla

`lib/screens/pantalla_pronostico.dart`:

```
class _PantallaPronosticoState extends State<PantallaPronostico> {
  final _servicio = ServicioPronostico();
  late Future<List<PronosticoHora>> _futuro;

  @override
  void initState() {
    super.initState();
    _futuro = _servicio.obtenerPronostico();
  }

  void _recargar() {
    setState(() {
      _futuro = _servicio.obtenerPronostico();
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Pronóstico para tu trayecto')),
      body: FutureBuilder<List<PronosticoHora>>(
        future: _futuro,
        builder: (context, snapshot) {
          if (snapshot.connectionState != ConnectionState.done) {
            return const EstadoCargando();
          }
          if (snapshot.hasError) {
            final error = snapshot.error;
            return EstadoError(
              tipo: error is ErrorDeCarga ? error.tipo : TipoError.servidor,
              onReintentar: _recargar,
            );
          }
          final horas = snapshot.data ?? const <PronosticoHora>[];
          if (horas.isEmpty) {
            return EstadoVacio(
              mensaje: 'No hay datos de pronóstico por ahora.',
              onRecargar: _recargar,
            );
          }
          return ListView.builder(
            padding: const EdgeInsets.all(16),
            itemCount: horas.length,
            itemBuilder: (context, i) => TarjetaHora(pronostico: horas[i]),
          );
        },
      ),
    );
  }
}
```

`TarjetaHora` es un widget propio y sencillo: hora, temperatura y probabilidad de lluvia (con ícono y texto, no solo color). Haz commit:

```
git add .
git commit -m "feat: integrar FutureBuilder con estados loading, success, empty y error"
```

### Paso 6: Pruebas sin red con `MockClient`

`test/servicio_pronostico_test.dart`:

```
import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:transporte_publico/services/servicio_pronostico.dart';

ServicioPronostico servicioCon(MockClientHandler manejador) =>
    ServicioPronostico(cliente: MockClient(manejador));

Matcher errorDeTipo(TipoError tipo) =>
    isA<ErrorDeCarga>().having((e) => e.tipo, 'tipo', tipo);

void main() {
  test('convierte una respuesta válida en modelos', () async {
    final cuerpo = jsonEncode({
      'hourly': {
        'time': ['2026-12-07T08:00', '2026-12-07T09:00'],
        'temperature_2m': [13.5, 14.0],
        'precipitation_probability': [10, 60],
      },
    });
    final servicio = servicioCon((_) async => http.Response(cuerpo, 200));

    final horas = await servicio.obtenerPronostico();

    expect(horas, hasLength(2));
    expect(horas.last.probabilidadLluvia, 60);
  });

  test('una respuesta sin horas devuelve lista vacía', () async {
    final cuerpo = jsonEncode({
      'hourly': {'time': [], 'temperature_2m': []},
    });
    final servicio = servicioCon((_) async => http.Response(cuerpo, 200));

    expect(await servicio.obtenerPronostico(), isEmpty);
  });

  test('HTTP 500 produce error de servidor', () async {
    final servicio = servicioCon((_) async => http.Response('error', 500));

    expect(servicio.obtenerPronostico(), throwsA(errorDeTipo(TipoError.servidor)));
  });

  test('JSON inesperado produce error de formato', () async {
    final servicio = servicioCon((_) async => http.Response('[]', 200));

    expect(servicio.obtenerPronostico(), throwsA(errorDeTipo(TipoError.formato)));
  });

  test('pérdida de red produce error de conexión', () async {
    final servicio = servicioCon((_) async => throw const SocketException('sin red'));

    expect(servicio.obtenerPronostico(), throwsA(errorDeTipo(TipoError.sinConexion)));
  });

  test('una respuesta demasiado lenta agota el tiempo', () async {
    final servicio = servicioCon((_) async => throw TimeoutException('lento'));

    expect(servicio.obtenerPronostico(), throwsA(errorDeTipo(TipoError.tiempoAgotado)));
  });
}
```

```
flutter analyze
flutter test
git add .
git commit -m "test: probar servicio con MockClient"
```

### Paso 7: Probar en el dispositivo

| Escenario | Cómo provocarlo | Resultado esperado |
| --- | --- | --- |
| Carga normal | Ejecutar con red | Loading breve y luego la lista de horas |
| Carga lenta | Añadir `await Future.delayed(const Duration(seconds: 3))` al servicio, temporalmente | Se ve el estado de carga con mensaje; luego quitar el retraso |
| Sin conexión | Activar modo avión y reintentar | Mensaje de conexión y botón *Reintentar* |
| Recuperación | Desactivar modo avión y pulsar *Reintentar* | Nueva solicitud y lista de horas |
| Endpoint inválido | Cambiar la ruta a `/v1/forecastt` | Mensaje de servicio no disponible (HTTP 404) |
| Respuesta vacía | Prueba con `MockClient` (no se provoca en la app real) | Estado vacío con acción de recarga |
| Tema oscuro y texto grande | Cambiar tema y escala de texto del sistema | Sin desbordes ni pérdida de legibilidad |

Para la captura del estado vacío, crea temporalmente el servicio con un `MockClient` que devuelva una lista vacía y revírtelo después.

### Paso 8: Documentar y publicar

```
### API utilizada
- Proveedor, endpoint (sin secretos), parámetros y límites de uso.

### Modelo
| Campo JSON | Campo del modelo | Tratamiento si falta |
| :--- | :--- | :--- |
| hourly.time | hora | Se omite el registro |
| hourly.temperature_2m | temperatura | Se omite el registro |
| hourly.precipitation_probability | probabilidadLluvia | Valor 0 |

### Escenarios probados
| Escenario | Resultado observado | Mensaje mostrado |
| :--- | :--- | :--- |
| ... | ... | ... |

### Análisis UX/UI
| Estado | Qué ve la persona | Qué pasaría si faltara |
| :--- | :--- | :--- |
| Loading | ... | Pantalla en blanco sin explicación |
| Empty | ... | Se confunde con un error |
| Error | ... | Sin forma de recuperarse |
```

```
git add .
git commit -m "docs: documentar API, modelo, escenarios y capturas"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/transporte_publico.git
git push -u origin main
```

## Ejercicio complementario: `StreamBuilder` (no evaluado)

Un `Future` entrega un resultado; un `Stream` entrega una secuencia de eventos. Para comprobarlo, añade al servicio una actualización periódica y móstrala con `StreamBuilder`:

```
Stream<List<PronosticoHora>> actualizarCada(Duration intervalo) async* {
  yield await obtenerPronostico();
  yield* Stream.periodic(intervalo).asyncMap((_) => obtenerPronostico());
}
```

```
StreamBuilder<List<PronosticoHora>>(
  stream: _flujo,
  builder: (context, snapshot) {
    if (snapshot.hasError) return const Text('No se pudo actualizar.');
    if (!snapshot.hasData) return const EstadoCargando();
    return Text('Horas disponibles: ${snapshot.data!.length}');
  },
)
```

| Herramienta | Representa | Cuándo usarla |
| --- | --- | --- |
| `FutureBuilder` | Un resultado asíncrono | Cargar el pronóstico una vez |
| `StreamBuilder` | Varios eventos en el tiempo | Actualización automática o datos en vivo |

Preguntas para discutir: ¿qué muestra la pantalla si una actualización falla y ya había datos anteriores?, ¿cuándo se cancela la suscripción?

## Retos opcionales

1. **Pull to refresh** con `RefreshIndicator`.
2. **Fecha de última actualización** visible en la pantalla.
3. **Detalle por hora** con navegación desde la tarjeta.
4. **Filtro** de horas sin lluvia, con su propio estado vacío.
5. **Caché en memoria** para mostrar el último pronóstico si falla una recarga.

## Checklist y errores frecuentes

- [ ] `http` está declarado en `pubspec.yaml`.
- [ ] El servicio valida código HTTP, aplica timeout y recibe un `http.Client`.
- [ ] El modelo y el parser omiten registros inválidos y rechazan estructuras inválidas.
- [ ] `FutureBuilder` diferencia loading, success, empty y error.
- [ ] El `Future` vive en el `State` y *Reintentar* crea una solicitud nueva.
- [ ] Cada fallo de conectividad tiene su mensaje, sin trazas.
- [ ] 4 o más pruebas con `MockClient` en verde.
- [ ] Sin claves ni tokens en Git.
- [ ] 4 capturas, README completo y 3 o más commits semánticos.

| Problema | Causa probable | Acción |
| --- | --- | --- |
| `SocketException` en el emulador | Sin red, DNS o falta de permiso | Verificar conexión y permiso `INTERNET` |
| `404` | Ruta o parámetros incorrectos | Comparar con la documentación |
| `429` | Demasiadas solicitudes | Esperar y reducir la frecuencia |
| `type 'List<dynamic>' is not a subtype...` | Cast directo sobre JSON | Usar `is` y `whereType` o el parser |
| Carga infinita | `Future` recreado en `build` o estado sin resolver | Guardar el `Future` en el `State` |
| La prueba no termina | El `MockClient` no responde | Devolver siempre una `Response` o lanzar la excepción esperada |
| Caracteres raros en textos | Decodificación incorrecta | Usar `utf8.decode(respuesta.bodyBytes)` |

## Recursos

- [Flutter: obtener datos de internet](https://docs.flutter.dev/cookbook/networking/fetch-data)
- [Paquete `http`](https://pub.dev/packages/http)
- [Documentación de Open-Meteo](https://open-meteo.com/en/docs)
- [API de `FutureBuilder`](https://api.flutter.dev/flutter/widgets/FutureBuilder-class.html)
- [API de `StreamBuilder`](https://api.flutter.dev/flutter/widgets/StreamBuilder-class.html)
- [Dart: programación asíncrona](https://dart.dev/language/async)

## Reflexión final

- ¿Qué diferencia hay, para la persona usuaria, entre un estado vacío y un error, y cómo lo reflejaste en la interfaz?
- ¿Qué mensaje de error te costó más redactar sin mostrar detalles técnicos?
- Si la red falla después de haber cargado datos, ¿qué debería ver la persona: los datos anteriores, un error o ambos?
