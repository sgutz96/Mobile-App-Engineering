# Clase 06: Inputs y Formularios, Validación, Búsqueda y Filtros

En esta clase se construye un formulario de búsqueda para el catálogo, con campos apropiados, controladores y validaciones que orientan al usuario. Los criterios se aplican para mostrar resultados, contemplando también el estado sin coincidencias.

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

**Capturar datos del usuario** de forma ordenada y segura con `TextField`, `Form`, `TextFormField`, `DropdownButtonFormField`, **controladores** y **validaciones**.

Al finalizar, el catálogo tiene un formulario de búsqueda y filtros que muestra errores claros y lleva a una pantalla de resultados. Con esta clase se **cierra el primer corte**.

### Secuencia de la clase

1. **Problema UX:** ayudar al usuario a completar la búsqueda sin dudas ni errores evitables.
2. **Concepto técnico:** usar controles, etiquetas, controladores y validadores.
3. **Laboratorio:** diseñar estados vacío, obligatorio, error y éxito en el formulario.
4. **Validación:** comprobar mensajes accionables, navegación por teclado, lector de pantalla y corrección de errores.

### Ejercicio asignado: Buscador de adopción de mascotas o biblioteca

Esta clase empieza desde cero con `flutter create buscador_adopcion` o `flutter create buscador_biblioteca`. Construye un formulario con filtros, validaciones, resultados y estado vacío propio de ese dominio. No continúes la guía turística.

### UX Writing y prevención de errores

El formulario debe ayudar antes, durante y después de una acción:

- etiquetas explícitas y ejemplos que describan el formato;
- instrucciones antes de que aparezca un error;
- mensajes que indiquen qué ocurrió y cómo corregirlo;
- prevención de combinaciones imposibles;
- estado exitoso que confirme dónde quedaron los resultados;
- estado vacío distinto de un error técnico.

Las etiquetas no pueden depender solo del marcador de posición; cada campo debe conservar su nombre y estar asociado a su estado de error.

> **Requisito de versión:** Flutter 3.35 o superior (se usan `initialValue` en el menú desplegable e `InputDecorationThemeData`).

---

## Tarea

### Búsqueda y Filtros del Catálogo

Crea desde cero un proyecto llamado `buscador_adopcion` o `buscador_biblioteca`, según el dominio asignado. No continúes la guía turística.

### Requisitos obligatorios del entregable

1. **UX Writing:** Crear instrucciones y mensajes con tono claro, breve y accionable; evitar textos técnicos o culpabilizantes.
2. **Prevención de errores:** Limitar opciones inválidas, usar teclados adecuados y validar rangos o campos cruzados antes del envío.
3. **Estados completos:** Diferenciar inicial, escribiendo, error, validando, éxito y resultados vacíos.
4. **Accesibilidad:** Etiquetas visibles, mensajes asociados al campo, foco legible, contraste y áreas táctiles suficientes.
5. **Prueba con usuarios:** Pedir a al menos una persona que complete una búsqueda y registrar dónde dudó o no entendió un mensaje.
6. **Evaluación UX:** Documentar al menos un ajuste realizado después de observar un error o duda.

7. **Formulario:** Pantalla con `Form` y mínimo 4 campos adecuados al dominio elegido.
8. **Controladores:** Crear controladores en `State` y liberarlos en `dispose()`.
9. **Validación:** Implementar mínimo 3 validadores con mensajes accionables y una validación cruzada.
10. **Resultados:** Navegar a resultados válidos, mostrar estado vacío y permitir volver o limpiar.
11. **Usabilidad:** Usar teclado adecuado, un botón principal, limpiar formulario y evitar desbordamientos con el teclado.
12. **Git y evidencias:** Mínimo 3 commits y capturas de formulario, errores y resultados.

> **Alcance:** se usa `StatefulWidget` solo para crear y liberar los controladores. `setState` y los filtros que actualizan la lista en vivo se trabajan en la Clase 08.

**Entregable final:** un formulario de adopción o biblioteca desde cero, con UX Writing claro, prevención de errores, estados completos, accesibilidad y evidencia de una prueba breve con usuarios.

---

## Fundamentos UX/UI

- **Etiquetas y expectativas:** cada campo debe indicar qué dato se solicita y si es opcional; el teclado debe corresponder al tipo de respuesta.
- **Prevención y recuperación de errores:** valida cerca del campo, explica cómo corregirlo y conserva los datos ya ingresados.
- **Control del usuario:** permite limpiar los filtros y volver a editarlos sin perder el contexto.
- **Eficiencia:** usa menús para opciones conocidas y evita pedir información que no aporte a la búsqueda.
- **Accesibilidad:** no dependas solo del color para indicar errores y comprueba que el formulario pueda recorrerse con teclado abierto y texto ampliado.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Formulario y controladores** | `Form` con 4 campos, controladores liberados en `dispose()`. | Faltan campos o algún `dispose()`. | Campos sueltos sin `Form`. | No hay formulario. | **/ 1.0** |
| **2. Validación** | 3 validadores o más, uno entre campos, con mensajes claros. | Mensajes genéricos ("error") o sin comparación entre campos. | Validaciones que no impiden enviar datos inválidos. | No valida. | **/ 1.0** |
| **3. Búsqueda y resultados** | Los filtros se combinan correctamente; hay estado vacío y acceso al detalle. | Algún filtro no funciona o falta el estado vacío. | Los resultados ignoran el formulario. | No hay resultados. | **/ 1.0** |
| **4. Usabilidad y diseño** | Teclados adecuados, jerarquía de botones, estilo desde el tema, adaptable. | Teclado genérico o estilos repetidos en cada campo. | El teclado tapa campos o hay desbordamientos. | La app no compila. | **/ 1.0** |
| **5. Git y evidencias** | Repositorio limpio, 3 commits semánticos y 3 capturas. | Commits genéricos o falta una captura. | Archivos subidos desde la web, incluye `build/` o es privado. | No entrega enlace. | **/ 1.0** |

---

## Dinámica de clase

### "Formularios que Ayudan"

* **Duración sugerida:** 120 minutos
* **Modalidad:** Demostración guiada + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento, el peor formulario (15 min)**
   * Cada equipo muestra un formulario frustrante y explica por qué.
2. **Bloque 2: `TextField`, controladores y teclados (20 min)**
3. **Bloque 3: Laboratorio guiado, `Form` y validadores (30 min)**
4. **Bloque 4: Reto práctico, resultados y estado vacío (30 min)**
   * *Checkpoint en aula:* un compañero intenta "romper" el formulario.
5. **Bloque 5: Pruebas de usabilidad con teclado abierto (15 min)**
6. **Bloque 6: Git y cierre del primer corte (10 min)**

---

## Fundamentos teóricos

### `TextField` y `TextFormField`

| | `TextField` | `TextFormField` |
| :--- | :--- | :--- |
| **Uso** | Un campo suelto | Un campo dentro de un `Form` |
| **Validación** | Manual | Parámetro `validator` |
| **Reiniciar y validar en grupo** | No | Sí, desde el `Form` |

### Controladores y ciclo de vida

Un `TextEditingController` permite **leer, escribir y limpiar** el texto. Ocupa recursos, por eso se crea en el `State` y se libera en `dispose()`.

```dart
class _BusquedaState extends State<Busqueda> {
  final _titulo = TextEditingController();

  @override
  void dispose() {
    _titulo.dispose();
    super.dispose();
  }
  // ...
}
```

> No crees controladores dentro de `build`: se perdería lo escrito en cada reconstrucción.

### `Form` y `GlobalKey`

```dart
final _formKey = GlobalKey<FormState>();

Form(key: _formKey, child: Column(children: [...]));
```

| Método de `FormState` | Qué hace |
| :--- | :--- |
| `validate()` | Ejecuta todos los validadores; `true` si no hay errores |
| `reset()` | Devuelve los campos a su valor inicial |
| `save()` | Llama al `onSaved` de cada campo |

### Validadores

Un validador recibe el valor (`String?`) y devuelve **`null` si es correcto** o el **mensaje de error**.

```dart
validator: (valor) {
  if (valor == null || valor.trim().isEmpty) return 'Escribe un título';
  return null;
}
```

Para convertir texto en número usa `int.tryParse` o `double.tryParse`: devuelven `null` en lugar de fallar.

### Menú desplegable

`DropdownButton` muestra opciones; `DropdownButtonFormField` es su versión para formularios. El valor inicial se indica con `initialValue` (el parámetro `value` quedó [obsoleto en este widget](https://docs.flutter.dev/release/breaking-changes/deprecate-dropdownbuttonformfield-value)).

### Buenos formularios

* **Pide solo lo necesario** y marca lo opcional.
* **Etiqueta visible** (`labelText`): el texto de ayuda desaparece al escribir.
* **Teclado según el dato:** `keyboardType` y `textInputAction`.
* **Mensajes útiles:** "El año debe estar entre 1888 y el actual", no "Dato inválido".
* **No solo color:** el error lleva texto.
* **Evita errores antes de que ocurran:** menús para opciones cerradas y `inputFormatters` para números.

---

## Guía paso a paso

### Paso 1: Preparar el proyecto

Crea desde cero el proyecto asignado. No copies ni continúes el proyecto de la Clase 05.

```bash
cd clase06_flutter
flutter pub get
git init
git add .
git commit -m "chore: copiar base de la clase 05"
```

### Paso 2: Estilo de los campos en el tema

En `lib/theme/app_theme.dart`, dentro de `ThemeData` en `_construir`:

```dart
inputDecorationTheme: InputDecorationThemeData(
  filled: true,
  fillColor: e.surfaceContainer,
  errorMaxLines: 2,
  border: OutlineInputBorder(borderRadius: BorderRadius.circular(12)),
),
```

### Paso 3: Filtro, validadores y contenedor de página

**`lib/models/filtro.dart`**

```dart
import 'pelicula.dart';

class Filtro {
  final String texto;
  final String? genero;
  final int? anioDesde;
  final int? anioHasta;
  final double? calificacionMinima;

  const Filtro({
    this.texto = '',
    this.genero,
    this.anioDesde,
    this.anioHasta,
    this.calificacionMinima,
  });

  bool get estaVacio =>
      texto.isEmpty &&
      genero == null &&
      anioDesde == null &&
      anioHasta == null &&
      calificacionMinima == null;

  bool coincide(Pelicula p) {
    final desde = anioDesde;
    final hasta = anioHasta;
    final minima = calificacionMinima;

    return p.titulo.toLowerCase().contains(texto.toLowerCase()) &&
        (genero == null || p.genero == genero) &&
        (desde == null || p.anio >= desde) &&
        (hasta == null || p.anio <= hasta) &&
        (minima == null || p.calificacion >= minima);
  }
}
```

**`lib/utils/validadores.dart`**

```dart
/// Devuelven null si el valor es correcto, o el mensaje de error.
/// Un campo vacío es válido: los filtros son opcionales.
class Validadores {
  Validadores._();

  static String? titulo(String? valor) {
    final texto = valor?.trim() ?? '';
    if (texto.length == 1) return 'Escribe al menos 2 letras';
    return null;
  }

  static String? anio(String? valor) {
    final texto = valor?.trim() ?? '';
    if (texto.isEmpty) return null;

    final numero = int.tryParse(texto);
    final actual = DateTime.now().year;
    if (numero == null || numero < 1888 || numero > actual) {
      return 'Escribe un año entre 1888 y $actual';
    }
    return null;
  }

  static String? calificacion(String? valor) {
    final texto = (valor?.trim() ?? '').replaceAll(',', '.');
    if (texto.isEmpty) return null;

    final numero = double.tryParse(texto);
    if (numero == null || !(numero >= 0 && numero <= 10)) {
      return 'Escribe un número entre 0 y 10';
    }
    return null;
  }
}
```

**`lib/layout/pagina.dart`** (evita repetir la estructura adaptable)

```dart
import 'package:flutter/material.dart';
import '../theme/espaciado.dart';
import 'rejilla.dart';

class Pagina extends StatelessWidget {
  final Widget Function(BuildContext context, Rejilla rejilla) builder;

  const Pagina({super.key, required this.builder});

  @override
  Widget build(BuildContext context) {
    return SafeArea(
      child: Align(
        alignment: Alignment.topCenter,
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 1200),
          child: LayoutBuilder(
            builder: (context, constraints) {
              final rejilla = Rejilla.desde(constraints.maxWidth);

              return SingleChildScrollView(
                padding: EdgeInsets.symmetric(
                  horizontal: rejilla.margen,
                  vertical: Espacio.m,
                ),
                child: SizedBox(
                  width: rejilla.anchoContenido,
                  child: builder(context, rejilla),
                ),
              );
            },
          ),
        ),
      ),
    );
  }
}
```

```bash
git add .
git commit -m "feat: agregar filtro, validadores y estilo de campos"
```

### Paso 4: Pantalla de búsqueda

**`lib/screens/busqueda_screen.dart`**

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import '../data/peliculas.dart';
import '../layout/pagina.dart';
import '../layout/rejilla.dart';
import '../models/filtro.dart';
import '../theme/espaciado.dart';
import '../utils/validadores.dart';
import 'resultados_screen.dart';

class BusquedaScreen extends StatefulWidget {
  static const String ruta = '/buscar';

  const BusquedaScreen({super.key});

  @override
  State<BusquedaScreen> createState() => _BusquedaScreenState();
}

class _BusquedaScreenState extends State<BusquedaScreen> {
  final _formKey = GlobalKey<FormState>();
  final _titulo = TextEditingController();
  final _desde = TextEditingController();
  final _hasta = TextEditingController();
  final _calificacion = TextEditingController();
  String? _genero;

  // Géneros sin repetir, tomados de los datos
  final List<String> _generos =
      peliculas.map((p) => p.genero).toSet().toList()..sort();

  @override
  void dispose() {
    _titulo.dispose();
    _desde.dispose();
    _hasta.dispose();
    _calificacion.dispose();
    super.dispose();
  }

  // Validación entre dos campos
  String? _validarHasta(String? valor) {
    final error = Validadores.anio(valor);
    if (error != null) return error;

    final desde = int.tryParse(_desde.text.trim());
    final hasta = int.tryParse(valor?.trim() ?? '');
    if (desde != null && hasta != null && hasta < desde) {
      return 'Debe ser igual o posterior al año "desde"';
    }
    return null;
  }

  void _buscar() {
    final formulario = _formKey.currentState;
    if (formulario == null || !formulario.validate()) return;
    FocusScope.of(context).unfocus(); // cierra el teclado

    final filtro = Filtro(
      texto: _titulo.text.trim(),
      genero: _genero,
      anioDesde: int.tryParse(_desde.text.trim()),
      anioHasta: int.tryParse(_hasta.text.trim()),
      calificacionMinima: double.tryParse(
        _calificacion.text.trim().replaceAll(',', '.'),
      ),
    );

    if (filtro.estaVacio) {
      ScaffoldMessenger.of(context)
        ..hideCurrentSnackBar()
        ..showSnackBar(
          const SnackBar(content: Text('Llena al menos un filtro')),
        );
      return;
    }

    Navigator.pushNamed(context, ResultadosScreen.ruta, arguments: filtro);
  }

  void _limpiar() {
    _formKey.currentState?.reset();
    _titulo.clear();
    _desde.clear();
    _hasta.clear();
    _calificacion.clear();
    _genero = null;
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Buscar')),
      body: Pagina(builder: _construirFormulario),
    );
  }

  Widget _construirFormulario(BuildContext context, Rejilla rejilla) {
    Widget campo(Widget hijo) =>
        SizedBox(width: rejilla.ancho(4), child: hijo);

    return Form(
      key: _formKey,
      autovalidateMode: AutovalidateMode.onUserInteraction,
      child: Wrap(
        spacing: rejilla.medianil,
        runSpacing: Espacio.m,
        children: [
          SizedBox(
            width: rejilla.ancho(rejilla.columnas),
            child: TextFormField(
              controller: _titulo,
              textInputAction: TextInputAction.next,
              decoration: const InputDecoration(
                labelText: 'Título (opcional)',
                prefixIcon: Icon(Icons.search),
              ),
              validator: Validadores.titulo,
            ),
          ),
          campo(
            DropdownButtonFormField<String?>(
              initialValue: _genero,
              isExpanded: true,
              decoration: const InputDecoration(labelText: 'Género'),
              items: [
                const DropdownMenuItem(value: null, child: Text('Todos')),
                for (final genero in _generos)
                  DropdownMenuItem(value: genero, child: Text(genero)),
              ],
              onChanged: (valor) => _genero = valor,
            ),
          ),
          campo(
            TextFormField(
              controller: _desde,
              keyboardType: TextInputType.number,
              textInputAction: TextInputAction.next,
              inputFormatters: [
                FilteringTextInputFormatter.digitsOnly,
                LengthLimitingTextInputFormatter(4),
              ],
              decoration: const InputDecoration(labelText: 'Año desde'),
              validator: Validadores.anio,
            ),
          ),
          campo(
            TextFormField(
              controller: _hasta,
              keyboardType: TextInputType.number,
              textInputAction: TextInputAction.next,
              inputFormatters: [
                FilteringTextInputFormatter.digitsOnly,
                LengthLimitingTextInputFormatter(4),
              ],
              decoration: const InputDecoration(labelText: 'Año hasta'),
              validator: _validarHasta,
            ),
          ),
          campo(
            TextFormField(
              controller: _calificacion,
              keyboardType: const TextInputType.numberWithOptions(
                decimal: true,
              ),
              textInputAction: TextInputAction.search,
              onFieldSubmitted: (_) => _buscar(),
              decoration: const InputDecoration(
                labelText: 'Calificación mínima',
                hintText: 'De 0 a 10',
              ),
              validator: Validadores.calificacion,
            ),
          ),
          SizedBox(
            width: rejilla.ancho(rejilla.columnas),
            child: Wrap(
              spacing: Espacio.s,
              runSpacing: Espacio.s,
              children: [
                FilledButton.icon(
                  onPressed: _buscar,
                  icon: const Icon(Icons.search),
                  label: const Text('Buscar'),
                ),
                OutlinedButton(
                  onPressed: _limpiar,
                  child: const Text('Limpiar'),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

### Paso 5: Pantalla de resultados

**`lib/screens/resultados_screen.dart`**

```dart
import 'package:flutter/material.dart';
import '../data/peliculas.dart';
import '../layout/pagina.dart';
import '../models/filtro.dart';
import '../models/pelicula.dart';
import '../theme/espaciado.dart';
import 'detalle_screen.dart';
import 'no_encontrada_screen.dart';

class ResultadosScreen extends StatelessWidget {
  static const String ruta = '/resultados';

  const ResultadosScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final filtro = ModalRoute.of(context)?.settings.arguments;
    if (filtro is! Filtro) return const NoEncontradaScreen();

    final resultados = peliculas.where(filtro.coincide).toList();

    return Scaffold(
      appBar: AppBar(title: Text('Resultados (${resultados.length})')),
      body: Pagina(
        builder: (context, rejilla) {
          if (resultados.isEmpty) return _construirVacio(context);

          return Wrap(
            spacing: rejilla.medianil,
            runSpacing: rejilla.medianil,
            children: [
              for (final pelicula in resultados)
                SizedBox(
                  width: rejilla.ancho(4),
                  child: _construirFila(context, pelicula),
                ),
            ],
          );
        },
      ),
    );
  }

  Widget _construirVacio(BuildContext context) {
    return Column(
      children: [
        const Icon(Icons.search_off, size: 64),
        const SizedBox(height: Espacio.m),
        const Text(
          'Ninguna película coincide. Prueba con menos filtros.',
          textAlign: TextAlign.center,
        ),
        const SizedBox(height: Espacio.m),
        OutlinedButton(
          onPressed: () => Navigator.pop(context),
          child: const Text('Cambiar filtros'),
        ),
      ],
    );
  }

  Widget _construirFila(BuildContext context, Pelicula p) {
    return Card(
      clipBehavior: Clip.antiAlias,
      child: ListTile(
        leading: Image.asset(p.imagen, width: 40, height: 56, fit: BoxFit.cover),
        title: Text(p.titulo),
        subtitle: Text('${p.genero} · ${p.anio} · ${p.calificacion}'),
        onTap: () => _abrirDetalle(context, p),
      ),
    );
  }

  Future<void> _abrirDetalle(BuildContext context, Pelicula p) async {
    final mensaje = await Navigator.pushNamed(
      context,
      DetalleScreen.ruta,
      arguments: p,
    );
    if (!context.mounted || mensaje is! String) return;

    ScaffoldMessenger.of(context)
      ..hideCurrentSnackBar()
      ..showSnackBar(SnackBar(content: Text(mensaje)));
  }
}
```

### Paso 6: Conectar las rutas

En `lib/main.dart`, importa las dos pantallas y agrégalas a `routes`:

```dart
BusquedaScreen.ruta: (context) => const BusquedaScreen(),
ResultadosScreen.ruta: (context) => const ResultadosScreen(),
```

En el `AppBar` de `home_screen.dart`, importa `busqueda_screen.dart` y agrega en `actions`:

```dart
IconButton(
  tooltip: 'Buscar',
  icon: const Icon(Icons.search),
  onPressed: () => Navigator.pushNamed(context, BusquedaScreen.ruta),
),
```

```bash
git add .
git commit -m "feat: agregar formulario de busqueda y resultados"
```

### Paso 7: Intentar romperlo

| Prueba | Resultado esperado |
| :--- | :--- |
| Buscar sin llenar nada | Aviso: llena al menos un filtro |
| Un título de una letra | Error en el campo |
| Año `1500` | Error de rango |
| "Desde" 2020 y "hasta" 2000 | Error en "hasta" |
| Calificación `8,5` | Se acepta |
| Calificación `once` o `15` | Error |
| Título que no existe | Estado vacío |
| "Limpiar" y buscar | Aviso de formulario vacío |

Prueba también con el teclado abierto en teléfono horizontal.

### Paso 8: Documentar y subir

Agrega las capturas al `README.md` del proyecto y describe cada validación.

```bash
git add .
git commit -m "docs: agregar capturas y reglas de validacion"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

---

## Alternativas y retos opcionales

### Ejemplo de referencia (CineMóvil)

* **Filtros:** título, género, año desde, año hasta y calificación mínima.
* **Distribución:** 1 campo por fila en teléfono, 2 en tableta vertical y 3 en horizontal.

### Otras alternativas técnicas

1. **`DropdownMenu`:** versión de Material 3 con búsqueda dentro de las opciones.
2. **`RangeSlider`:** elegir el rango de años sin escribir.
3. **`FilterChip` o `SegmentedButton`:** filtros visibles de un toque (necesitan estado, Clase 08).
4. **`SearchBar` y `SearchAnchor`:** búsqueda con sugerencias.

### Retos opcionales

1. Agrega un `SwitchListTile` "Solo clásicas" usando un `FormField`.
2. Muestra en los resultados un resumen de los filtros aplicados.
3. Escribe pruebas unitarias para `Validadores` y `Filtro`.

---

## Checklist y solución de errores

### Checklist antes de entregar

- [ ] `Form` con 4 campos o más y controladores liberados.
- [ ] Mensajes de error claros, con una validación entre campos.
- [ ] Resultados correctos, estado vacío y acceso al detalle.
- [ ] Teclados adecuados y sin desbordamientos.
- [ ] Ambos temas legibles.
- [ ] Tres capturas y mínimo 3 commits.

### Errores frecuentes

* **`validate()` siempre devuelve `true`:** el campo no está dentro del `Form` o usaste `TextField`.
* **El texto se borra solo:** el controlador se crea dentro de `build`.
* **`There should be exactly one item with [DropdownButton]'s value`:** el valor inicial no está en `items` o está repetido.
* **El menú desplegable se desborda:** usa `isExpanded: true`.
* **`The named parameter 'initialValue' isn't defined`:** actualiza Flutter.
* **El teclado tapa los campos:** el formulario debe estar en un widget desplazable.
* **La coma decimal no se reconoce:** reemplázala por punto antes de `double.tryParse`.

## Recursos y documentación

- [Flutter: crear y validar formularios](https://docs.flutter.dev/cookbook/forms/validation)
- [TextField y entrada de texto](https://api.flutter.dev/flutter/material/TextField-class.html)
- [TextFormField](https://api.flutter.dev/flutter/material/TextFormField-class.html)
- [Material Design: formularios y campos de texto](https://m3.material.io/components/text-fields/overview)
- En el README del proyecto describe los filtros disponibles, las validaciones, el estado vacío y enlaza las capturas de formulario, errores y resultados.

## Ejemplos en la industria

- **Google Flights:** combina campos, selectores y valores predeterminados para hacer una búsqueda compleja más guiada.
- **Airbnb:** usa filtros opcionales y controles especializados para reducir la cantidad de texto que el usuario debe escribir.
- **Google Forms:** muestra errores asociados al campo y permite corregir respuestas antes de enviar el formulario.

## Reflexión final

- ¿Qué mensaje de validación fue más útil para que otra persona corrigiera el formulario sin pedir ayuda?
- ¿Qué filtros deberían ser opcionales y cómo evitaste que una búsqueda vacía pareciera un fallo?
- ¿Cómo cambia la experiencia al completar el formulario con el teclado abierto o con texto más grande?
