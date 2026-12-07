# Clase 08: Estado Local, `StatefulWidget`, `setState` y su Efecto en la Experiencia de Usuario

En esta clase la interfaz responde a acciones del usuario mediante estado local con `StatefulWidget` y `setState`. Se implementan favoritos, votos, cambios de vista y estados vacíos, con retroalimentación accesible y opciones para deshacer acciones.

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

Lograr que la interfaz **reaccione de forma predecible, accesible y limpia a las acciones del usuario**. Se trabajan `StatefulWidget`, `setState`, el **ciclo de vida** de un widget con estado y el principio declarativo central de Flutter: **la interfaz es una función del estado** ($UI = f(\text{estado})$).

En el ejercicio se incorporan tres microinteracciones independientes: **marcar un hábito como completado con deshacer**, **ajustar una racha o contador con límites** y **seleccionar la vista o periodo mostrado**. Cada interacción debe justificar qué comunica al usuario y verificarse con una prueba básica.

Desde los ejes del curso, la sesión conecta **Clean Code** (separar el estado mutable de los datos inmutables y mantener funciones de construcción pequeñas), **UX/UI** (retroalimentación inmediata, redundante y accesible ante cada acción) y **Evaluación de app** (verificación de casos borde, límites y pruebas de usabilidad).

### Cambio pedagógico

Además del catálogo, diseña tres microinteracciones y explica qué comunica cada una. Para el laboratorio del juego social pueden usarse completar, pasar y avanzar un turno. Cada acción debe tener respuesta visible, límite protegido, reversibilidad cuando aplique y prueba de comprensión con al menos dos personas.

### Ejercicio asignado: Seguimiento de hábitos

Esta clase empieza desde cero con `flutter create seguimiento_habitos`. Implementa tres microinteracciones distintas: completar hoy, ajustar una racha y cambiar una vista. Usa `StatefulWidget` y `setState`; no continúes el ejercicio del torneo ni introduzcas Provider.

### Entregable: tres interacciones justificadas

La entrega debe contener exactamente tres microinteracciones funcionales y documentadas:

1. **Selección/completado:** cambia entre pendiente y completado con forma, texto o ícono, muestra feedback y permite deshacer.
2. **Contador/racha:** suma y resta con límites claros y un estado deshabilitado cuando no sea válido continuar.
3. **Cambio de vista o selección:** alterna una vista, filtro o periodo y conserva una selección coherente.

Cada interacción debe incluir propósito UX, respuesta visual, estado inicial, caso límite, accesibilidad y prueba de interacción.

> **Requisito de versión:** Flutter 3.35 o superior.

## Tarea

### Seguimiento diario desde cero

Crea desde cero un proyecto llamado `seguimiento_habitos`. Construye una app independiente con `StatefulWidget` para gestionar el estado local del seguimiento diario, sin continuar ni copiar el ejercicio de la Clase 07.

### Requisitos obligatorios del entregable

1. **Completar hábito con deshacer:** Alternar pendiente/completado sin depender solo del color. Comunicar selección con forma, texto o ícono y ofrecer `Tooltip` y `SnackBar` con **"Deshacer"**.
2. **Racha o contador con límites:** Permitir sumar y restar dentro de límites definidos. El valor no debe bajar de 0, los controles inválidos deben deshabilitarse y el cambio debe anunciarse a lectores de pantalla.
3. **Cambio de vista o selección:** Usar `SegmentedButton`, `FilterChip` o `ChoiceChip` para cambiar periodo o vista y mostrar la selección actual de forma inmediata.
4. **Ciclo de vida:** Usar `initState`, liberar recursos en `dispose` y explicar cuándo aplicar `didChangeDependencies`, `mounted` y `setState`.
5. **Prueba básica de interacción:** Crear al menos una `testWidgets` por microinteracción o una prueba parametrizada que valide selección, límites y cambio de vista.
6. **Análisis UX/UI:** Incluir una tabla de las tres microinteracciones con acción, propósito, feedback, caso límite y consecuencia si falla; añadir prueba breve con al menos 2 personas.
7. **Git y evidencias:** Mínimo 3 commits semánticos, `flutter analyze`, `flutter test`, repositorio limpio y capturas de las tres interacciones en `docs/`.

> **Alcance arquitectónico:** El estado vive **dentro de `HomeScreen`** y se pierde al cerrar la aplicación o al navegar a pantallas hermanas que no reciban el dato. Compartir estado global entre pantallas corresponde a la **Clase 09 (`Provider`)** y persistirlo en almacenamiento local a la **Clase 13**. Documentar explícitamente esta frontera forma parte de la evaluación.

## Fundamentos UX/UI

La clase aplica principios de interacción que ayudan a que el estado local sea comprensible y controlable:

- **Feedback inmediato:** cada acción debe producir un cambio visible y coherente con la intención.
- **Prevención y recuperación:** limita los votos a cero, permite deshacer favoritos y ofrece una salida útil al estado vacío.
- **Accesibilidad:** comunica selección con forma e ícono además del color, añade etiquetas y respeta áreas táctiles adecuadas.
- **Consistencia:** el cambio de vista no debe ocultar el estado ni quitar el acceso a las acciones importantes.
- **Prueba con personas:** observa si los controles y mensajes se entienden sin explicar previamente cómo usarlos.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Estado y Clean Code (`setState`)** | `StatefulWidget` bien estructurado; el estado muta únicamente dentro de `setState`; `build` libre de efectos secundarios; métodos de UI desacoplados y legibles. | Funciona, pero muta variables fuera de `setState` o concentra demasiada lógica dentro de `build`. | Algunas interacciones no actualizan la interfaz o causan errores de ciclo de vida. | No implementa estado. | **/ 1.0** |
| **2. Completar y deshacer** | Selección con respuesta inmediata, forma/texto además del color, semántica, `Tooltip` y reversibilidad idempotente. | Alterna el estado, pero falta una forma redundante, tooltip o deshacer. | La interfaz no coincide con el dato interno o no permite recuperar la acción. | No implementa la interacción. | **/ 1.0** |
| **3. Contador y prevención de errores** | Suma/resta protegidas, límite inferior válido, área táctil de $48\text{ dp}$ y `Semantics` activo. | Funciona, pero permite un estado inválido menor o falta anuncio accesible. | El contador reinicia o comparte valores entre elementos incorrectamente. | No implementa contador o racha. | **/ 1.0** |
| **4. Cambio de vista o selección** | El control comunica selección, mantiene consistencia interna y cambia el contenido sin mutar datos base ni duplicar estados. | Falta claridad visual, conserva datos redundantes o omite un caso vacío. | El control cambia solo la apariencia o pierde la selección al reconstruir. | No implementa cambio de vista. | **/ 1.0** |
| **5. Ciclo de vida, pruebas y evidencias** | Tabla de 3 microinteracciones, ciclo de vida documentado, pruebas `testWidgets`, prueba con 2 personas, capturas y commits. | Falta una prueba, evidencia o explicación del ciclo de vida. | Pruebas solo manuales o código sin verificar casos límite. | No entrega pruebas ni evidencias. | **/ 1.0** |

## Dinámica de clase

### "El Mapa de tu App"

* **Duración sugerida:** 120 minutos
* **Modalidad:** Demostración guiada + laboratorio incremental + evaluación entre pares en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento — La app que no responde (15 min)**
   * Se proyecta una pantalla con un botón de "Me gusta" sin cambio visual ni confirmación. En parejas, los estudiantes registran cuántos toques hicieron y qué percepción de calidad genera.
2. **Bloque 2: Estado, `StatefulWidget` y ciclo de vida (25 min)**
   * Laboratorio breve en DartPad: experimentar qué ocurre al omitir `setState`, observar cuándo se disparan `initState`, `build` y `dispose`, y trazar en el **mapa de la app** dónde vive cada dato.
3. **Bloque 3: Implementación guiada — Favoritos y contador de votos (30 min)**
   * Migración de `HomeScreen` a `StatefulWidget` y creación de acciones limpias y desacopladas (`_fijarFavorita`, `_alternarFavorita`, `_cambiarVotos`).
4. **Bloque 4: Estado, heurísticas UX/UI y accesibilidad (15 min)**
   * Relación entre tiempos de respuesta, retroalimentación redundante, estados de componente (habilitado/deshabilitado/seleccionado) y prevención de errores.
5. **Bloque 5: Reto práctico — Cambio de vista, filtro y prueba de usabilidad (25 min)**
   * *Checkpoint en aula:* un compañero prueba la app sin instrucciones previas mientras el autor observa y registra puntos de fricción.
6. **Bloque 6: Análisis estático, Git y cierre (10 min)**
   * Ejecución de `flutter analyze`, commits semánticos y revisión del checklist.

## Fundamentos teóricos

### 1. ¿Qué es el estado y cómo piensa Flutter?

El **estado** es toda información que **cambia durante la ejecución de la app** y determina lo que se renderiza en pantalla: qué películas están marcadas como favoritas, cuántos votos tiene cada una o qué modo de visualización está activo. Los datos inmutables del dominio (título, año, sinopsis) no son estado.

Flutter sigue un paradigma **declarativo**: en lugar de modificar manualmente propiedades de un widget existente, se describe **cómo debe verse la interfaz para un estado dado** y, cada vez que dicho estado cambia, el framework vuelve a ejecutar `build()`.

```text
estado ──► build() ──► interfaz
   ▲                      │
   └─── acción del usuario (toque) ◄───┘
```

| Alcance del estado | Dónde vive | Ejemplo en el catálogo | Clase del curso |
| :--- | :--- | :--- | :--- |
| **Efímero (local)** | Encapsulado dentro de un `State` | Vista activa, filtro *"Favoritas"*, votos locales | **Clase 08** |
| **Compartido (de app)** | Fuera del árbol local, accesible por varias rutas | Favoritas sincronizadas entre lista, detalle y búsqueda | Clase 09 |
| **Persistente** | Almacenamiento local o remoto | Favoritas que sobreviven al cerrar la aplicación | Clase 13 |

### 2. `StatelessWidget` frente a `StatefulWidget`

| Característica | `StatelessWidget` | `StatefulWidget` |
| :--- | :--- | :--- |
| **Estado interno mutable** | No posee | Sí, gestionado en una clase `State<T>` asociada |
| **Cuándo se reconstruye** | Cuando cambian los parámetros recibidos del padre o un `InheritedWidget` | Además de lo anterior, cada vez que invoca `setState` |
| **Ejemplo típico** | Una insignia estática, un separador, una tarjeta de solo lectura | Un contador interactivo, un selector de vista, un formulario |

Un `StatefulWidget` se divide en **dos clases** por Clean Code y rendimiento: el widget público (inmutable, conserva su configuración) y su clase privada `_NombreState` (preserva los datos mutables entre reconstrucciones).

```dart
class Contador extends StatefulWidget {
  const Contador({super.key});

  @override
  State<Contador> createState() => _ContadorState();
}

class _ContadorState extends State<Contador> {
  int _cuenta = 0; // Estado privado del widget

  @override
  Widget build(BuildContext context) {
    return FilledButton(
      onPressed: () => setState(() => _cuenta++), // Muta el estado y solicita redibujo
      child: Text('Votos: $_cuenta'),
    );
  }
}
```

### 3. Reglas de oro de `setState` (Clean Code y rendimiento)

* **Notifica la reconstrucción:** `setState` marca el widget como *dirty* para que Flutter ejecute `build()` en el siguiente fotograma.
* **La mutación ocurre dentro del callback:** `setState(() { _cuenta++; });`. Modificar variables fuera de `setState` altera el dato en memoria pero deja la pantalla desactualizada.
* **Solo operaciones síncronas:** El callback pasado a `setState` nunca debe ser `async`. Si existe un `await`, resuelve primero la operación asíncrona y luego llama a `setState` con el resultado.
* **Prohibido dentro de `build`:** Llamar a `setState` durante `build()` desencadena un bucle infinito de reconstrucción.
* **Verifica `mounted` tras un `await`:** Antes de llamar a `setState` después de una espera asíncrona, comprueba `if (!mounted) return;` para evitar excepciones si el usuario abandonó la pantalla.
* **Mantén `build` liviano:** `setState` reconstruye todo el subárbol del `State` actual. Extraer subwidgets limpios (profundizado en la **Clase 11**) mejora la legibilidad y evita trabajo innecesario.

### 4. Ciclo de vida de un `State`

| Método | Momento de ejecución | Responsabilidad principal |
| :--- | :--- | :--- |
| `createState()` | Una vez al instanciar el widget | Crea la instancia de `State` vinculada |
| `initState()` | Una vez al insertarse en el árbol | Inicializar estado dependiente de parámetros o controladores |
| `didChangeDependencies()` | Tras `initState` y ante cambios en dependencias heredadas (`Theme`, `MediaQuery`) | Consultar recursos del `BuildContext` cuando aún no estaban listos |
| `build()` | Múltiples veces durante la vida del widget | Construir de forma pura el árbol de widgets según el estado actual |
| `didUpdateWidget()` | Cuando el padre reconstruye el widget con nuevos argumentos | Sincronizar estado interno si cambiaron las propiedades recibidas |
| `dispose()` | Una vez al desmontarse definitivamente | **Liberar** controladores, suscripciones (`StreamSubscription`) y temporizadores |

> **Nota sobre desarrollo:** *Hot reload* (`r`) conserva el estado actual en memoria y **no vuelve a ejecutar `initState()`**. Si modificas valores iniciales, ejecuta un *hot restart* (`R`).

### 5. Levantar el estado (*Lifting State Up*)

Cuando dos widgets hermanos necesitan leer o modificar el mismo dato, el estado se eleva a su **ancestro común**: los valores descienden por parámetros y los eventos ascienden mediante funciones (*callbacks*).

```text
HomeScreen (posee _favoritas y _alternarFavorita)
 ├── TarjetaDetalle(esFavorita: true,  onAlternar: () => ...)
 └── VistaCompacta(esFavorita: false, onAlternar: () => ...)
```

Esta estrategia funciona muy bien dentro de una misma pantalla, pero pasar propiedades a través de múltiples niveles (*prop drilling*) o compartirlas entre rutas distintas vuelve rígido el código; ese problema motiva el uso de `Provider` en la **Clase 09**.

### 6. Estado y experiencia de usuario (UX/UI)

Para quien usa la aplicación no existe el concepto técnico de "variable de estado": existe **lo que percibe y siente al interactuar**. Un fallo de sincronización entre el modelo interno y la interfaz se percibe como una **mentira visual** (tocar un ícono que no responde o ver un contador inconsistente), erosionando la confianza del usuario.

| Principio UX/UI | Implicación técnica en Flutter | Aplicación en el catálogo |
| :--- | :--- | :--- |
| **Visibilidad del estado del sistema** | Todo estado relevante debe reflejarse visualmente de inmediato | Corazón relleno cuando es favorita; cifra actualizada en el contador |
| **Tiempos de respuesta** | $< 0.1\text{ s}$ se siente instantáneo; $> 1\text{ s}$ requiere indicador | `setState` actualiza en un fotograma ($\approx 16\text{ ms}$ a $60\text{ fps}$) |
| **Retroalimentación redundante** | Combinar canales visuales, textuales y hápticos | Cambio de ícono + `tooltip` + `SnackBar` + `HapticFeedback` |
| **Estados de un componente** | Distinguir normal, seleccionado y deshabilitado | Botón de restar con `onPressed: null` cuando votos $= 0$ |
| **Control y libertad del usuario** | Permitir revertir acciones accidentales sin fricción | `SnackBarAction(label: 'Deshacer', ...)` al marcar/desmarcar |
| **Prevención de errores** | Bloquear estados inválidos antes de que ocurran | Validación `if (nuevo < 0) return;` más botón deshabilitado |
| **Estados vacíos útiles** | Explicar la ausencia de datos y ofrecer una salida clara | Mensaje guía + botón *"Ver todas"* cuando no hay favoritas |
| **Accesibilidad inclusiva** | No depender solo del color y soportar lectores de pantalla | `isSelected` + `selectedIcon` + áreas táctiles de $48\text{ dp}$ + `Semantics` |

> **Fronteras conocidas del estado local:** (1) Al abrir la pantalla de detalle o el buscador, el corazón marcado en `HomeScreen` aún no se refleja allí; (2) al cerrar completamente la app, las favoritas y votos se reinician. Documentar ambas limitaciones demuestra criterio arquitectónico y de evaluación de producto.

## Guía paso a paso

### Paso 1: Preparar el proyecto base

Crea desde cero el proyecto asignado. No copies carpetas ni código de clases anteriores.

```bash
flutter create seguimiento_habitos
cd seguimiento_habitos
flutter pub get
flutter run
git init
git add .
git commit -m "chore: iniciar proyecto desde base de la clase 07"
```

### Paso 2: Calentamiento en DartPad (experimentar `setState`)

Prueba este fragmento mínimo en [DartPad](https://dartpad.dev/) antes de modificar el proyecto:

```dart
import 'package:flutter/material.dart';

void main() => runApp(
      const MaterialApp(
        home: Scaffold(body: Center(child: Contador())),
      ),
    );

class Contador extends StatefulWidget {
  const Contador({super.key});

  @override
  State<Contador> createState() => _ContadorState();
}

class _ContadorState extends State<Contador> {
  int _cuenta = 0;

  @override
  Widget build(BuildContext context) {
    return FilledButton(
      onPressed: () => _cuenta++, // Falta envolver en setState
      child: Text('Votos: $_cuenta'),
    );
  }
}
```

**Tu turno:**
1. Presiona el botón y observa que el texto no cambia; corrígelo envolviendo `_cuenta++` dentro de `setState`.
2. Añade `print` en `initState`, `build` y `dispose` para comprobar el ciclo de vida.
3. Coloca dos instancias de `Contador` dentro de una `Column` y verifica que cada una administra su propio estado independiente.

### Paso 3: Convertir `HomeScreen` en `StatefulWidget`

En `lib/screens/home_screen.dart`, separa la definición inmutable del widget de su clase `State` mutable:

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
// Conserva los imports existentes de modelos, datos, tema y pantallas

enum VistaCatalogo { detallada, compacta }

class HomeScreen extends StatefulWidget {
  static const String ruta = '/';

  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  static const bool _mostrarRejilla = false;
  static const double _anchoMaximo = 1200;

  // ---- ESTADO LOCAL DE LA PANTALLA ----
  final Set<int> _favoritas = {}; // IDs de películas favoritas
  final Map<int, int> _votos = {}; // Mapa idPelicula -> cantidad de votos
  VistaCatalogo _vista = VistaCatalogo.detallada;
  bool _soloFavoritas = false;

  // Traslada aquí build() y los métodos privados _construir... de la clase anterior
}
```

> **Nota:** Dentro de `_HomeScreenState`, `context` es una propiedad heredada de `State`, por lo que todos tus métodos auxiliares que reciban `BuildContext` seguirán funcionando sin cambios.

Verifica que la aplicación compile igual que antes y registra el avance:

```bash
git add .
git commit -m "refactor: convertir HomeScreen a StatefulWidget"
```

### Paso 4: Implementar las mutaciones de estado

Añade dentro de `_HomeScreenState` los métodos encargados de modificar `_favoritas` y `_votos` de forma controlada:

```dart
void _fijarFavorita(int id, bool valor) {
  setState(() {
    if (valor) {
      _favoritas.add(id);
    } else {
      _favoritas.remove(id);
    }
  });
}

void _alternarFavorita(Pelicula pelicula) {
  final eraFavorita = _favoritas.contains(pelicula.id);
  _fijarFavorita(pelicula.id, !eraFavorita);
  HapticFeedback.selectionClick(); // Retroalimentación háptica sutil

  ScaffoldMessenger.of(context)
    ..hideCurrentSnackBar()
    ..showSnackBar(
      SnackBar(
        content: Text(
          eraFavorita
              ? 'Quitada de favoritas: ${pelicula.titulo}'
              : 'Agregada a favoritas: ${pelicula.titulo}',
        ),
        action: SnackBarAction(
          label: 'Deshacer',
          onPressed: () => _fijarFavorita(pelicula.id, eraFavorita),
        ),
      ),
    );
}

void _cambiarVotos(Pelicula pelicula, int delta) {
  final actual = _votos[pelicula.id] ?? 0;
  final nuevo = actual + delta;
  if (nuevo < 0) return; // Protección defensiva contra valores negativos

  setState(() => _votos[pelicula.id] = nuevo);
}
```

**Puntos clave de Clean Code:**
* `_fijarFavorita` centraliza la mutación del `Set`: tanto el toque directo como el botón *"Deshacer"* usan la misma fuente de verdad sin duplicar lógica ni disparar otro `SnackBar`.
* `_votos[pelicula.id] ?? 0` maneja de forma segura las claves aún no registradas en el mapa.

### Paso 5: Construir el botón de favorito accesible

```dart
Widget _construirBotonFavorito(BuildContext context, Pelicula pelicula) {
  final colores = Theme.of(context).colorScheme;
  final esFavorita = _favoritas.contains(pelicula.id);

  return IconButton(
    tooltip: esFavorita ? 'Quitar de favoritas' : 'Agregar a favoritas',
    isSelected: esFavorita,
    icon: const Icon(Icons.favorite_border),
    selectedIcon: Icon(Icons.favorite, color: colores.primary),
    onPressed: () => _alternarFavorita(pelicula),
  );
}
```

> Usar `isSelected` junto con `selectedIcon` comunica el estado tanto visualmente (cambio de forma + color de acento `primary`) como semánticamente a TalkBack/VoiceOver.

### Paso 6: Construir el contador de votos con límites

```dart
Widget _construirVotos(BuildContext context, Pelicula pelicula) {
  final textos = Theme.of(context).textTheme;
  final votos = _votos[pelicula.id] ?? 0;

  return Row(
    mainAxisSize: MainAxisSize.min,
    children: [
      IconButton(
        tooltip: 'Quitar un voto',
        icon: const Icon(Icons.remove),
        onPressed: votos == 0 ? null : () => _cambiarVotos(pelicula, -1),
      ),
      Semantics(
        liveRegion: true, // Anuncia cambios dinámicos a lectores de pantalla
        child: Text(
          '$votos',
          style: textos.titleMedium,
          semanticsLabel: '$votos votos',
        ),
      ),
      IconButton(
        tooltip: 'Agregar un voto',
        icon: const Icon(Icons.add),
        onPressed: () => _cambiarVotos(pelicula, 1),
      ),
    ],
  );
}
```

### Paso 7: Actualizar la tarjeta detallada con la barra de acciones

Integra `_construirBotonFavorito` y `_construirVotos` dentro de `_construirTarjeta`:

```dart
Widget _construirTarjeta(BuildContext context, Pelicula pelicula) {
  final tema = Theme.of(context);
  final textos = tema.textTheme;
  final colores = tema.colorScheme;

  return Card(
    clipBehavior: Clip.antiAlias,
    child: InkWell(
      onTap: () => _abrirDetalle(context, pelicula),
      child: Padding(
        padding: const EdgeInsets.all(12),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Row(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                ClipRRect(
                  borderRadius: BorderRadius.circular(8),
                  child: Image.asset(
                    pelicula.imagen,
                    width: 80,
                    height: 112,
                    fit: BoxFit.cover,
                  ),
                ),
                const SizedBox(width: 12),
                Expanded(
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      Text(
                        pelicula.titulo,
                        maxLines: 1,
                        overflow: TextOverflow.ellipsis,
                        style: textos.titleMedium,
                      ),
                      const SizedBox(height: Espacio.xs),
                      Text(
                        '${pelicula.genero} · ${pelicula.anio}',
                        maxLines: 1,
                        overflow: TextOverflow.ellipsis,
                        style: textos.bodySmall,
                      ),
                      const SizedBox(height: Espacio.s),
                      Row(
                        children: [
                          Icon(Icons.star, color: colores.tertiary, size: 16),
                          const SizedBox(width: Espacio.xs),
                          Text('${pelicula.calificacion}', style: textos.bodySmall),
                        ],
                      ),
                      const SizedBox(height: Espacio.s),
                      Text(
                        pelicula.sinopsis,
                        maxLines: 2,
                        overflow: TextOverflow.ellipsis,
                        style: textos.bodyMedium,
                      ),
                    ],
                  ),
                ),
              ],
            ),
            const SizedBox(height: Espacio.s),
            Row(
              children: [
                _construirBotonFavorito(context, pelicula),
                const Spacer(),
                _construirVotos(context, pelicula),
              ],
            ),
          ],
        ),
      ),
    ),
  );
}
```

### Paso 8: Implementar la vista compacta, los controles y el estado vacío

Añade los constructores de la vista alternativa, la barra de filtros y el estado vacío:

```dart
Widget _construirCompacta(BuildContext context, Pelicula pelicula) {
  final colores = Theme.of(context).colorScheme;
  final textos = Theme.of(context).textTheme;

  return AspectRatio(
    aspectRatio: 2 / 3,
    child: ClipRRect(
      borderRadius: BorderRadius.circular(12),
      child: Stack(
        fit: StackFit.expand,
        children: [
          Image.asset(pelicula.imagen, fit: BoxFit.cover),
          const DecoratedBox(
            decoration: BoxDecoration(
              gradient: LinearGradient(
                begin: Alignment.center,
                end: Alignment.bottomCenter,
                colors: [Colors.transparent, Colors.black87],
              ),
            ),
          ),
          Positioned(
            left: Espacio.s,
            right: Espacio.s,
            bottom: Espacio.s,
            child: Text(
              pelicula.titulo,
              maxLines: 2,
              overflow: TextOverflow.ellipsis,
              style: textos.titleMedium?.copyWith(color: Colors.white),
            ),
          ),
          Positioned.fill(
            child: Semantics(
              button: true,
              label: '${pelicula.titulo}, ${pelicula.genero}',
              child: Material(
                type: MaterialType.transparency,
                child: InkWell(onTap: () => _abrirDetalle(context, pelicula)),
              ),
            ),
          ),
          // Fondo propio para garantizar contraste del botón sobre cualquier póster
          Positioned(
            top: Espacio.xs,
            right: Espacio.xs,
            child: Material(
              color: colores.surface.withValues(alpha: 0.85),
              shape: const CircleBorder(),
              child: _construirBotonFavorito(context, pelicula),
            ),
          ),
        ],
      ),
    ),
  );
}

Widget _construirControles(BuildContext context) {
  return Wrap(
    spacing: Espacio.m,
    runSpacing: Espacio.s,
    crossAxisAlignment: WrapCrossAlignment.center,
    children: [
      FilterChip(
        label: Text('Favoritas (${_favoritas.length})'),
        selected: _soloFavoritas,
        onSelected: (valor) => setState(() => _soloFavoritas = valor),
      ),
      SegmentedButton<VistaCatalogo>(
        showSelectedIcon: false,
        segments: const [
          ButtonSegment(
            value: VistaCatalogo.detallada,
            icon: Icon(Icons.view_agenda_outlined),
            label: Text('Detallada'),
          ),
          ButtonSegment(
            value: VistaCatalogo.compacta,
            icon: Icon(Icons.grid_view),
            label: Text('Compacta'),
          ),
        ],
        selected: {_vista},
        onSelectionChanged: (seleccion) =>
            setState(() => _vista = seleccion.first),
      ),
    ],
  );
}

Widget _construirVacio(BuildContext context) {
  return Padding(
    padding: const EdgeInsets.symmetric(vertical: Espacio.xl),
    child: Column(
      children: [
        const Icon(Icons.favorite_border, size: 64),
        const SizedBox(height: Espacio.m),
        const Text(
          'Aún no tienes favoritas. Toca el corazón de una película para guardarla aquí.',
          textAlign: TextAlign.center,
        ),
        const SizedBox(height: Espacio.m),
        OutlinedButton(
          onPressed: () => setState(() => _soloFavoritas = false),
          child: const Text('Ver todas'),
        ),
      ],
    ),
  );
}
```

En `_construirContenido`, calcula la lista visible derivada del estado y renderiza la sección *"Populares"*:

```dart
final visibles = _soloFavoritas
    ? peliculas.where((p) => _favoritas.contains(p.id)).toList()
    : peliculas;
```

```dart
Text('Populares', style: textos.titleLarge),
const SizedBox(height: Espacio.s),
_construirControles(context),
const SizedBox(height: Espacio.m),
if (visibles.isEmpty)
  _construirVacio(context)
else
  Wrap(
    spacing: rejilla.medianil,
    runSpacing: rejilla.medianil,
    children: [
      for (final pelicula in visibles)
        SizedBox(
          width: rejilla.ancho(_vista == VistaCatalogo.detallada ? 4 : 2),
          child: _vista == VistaCatalogo.detallada
              ? _construirTarjeta(context, pelicula)
              : _construirCompacta(context, pelicula),
        ),
    ],
  ),
```

Registra la funcionalidad completa en Git:

```bash
git add .
git commit -m "feat: agregar favoritos, votos, cambio de vista y estado vacio"
```

### Paso 9: Protocolo de evaluación funcional y UX

Ejecuta esta matriz de verificación sobre tu aplicación antes de capturar evidencias:

| Caso de prueba | Resultado esperado | Eje evaluado |
| :--- | :--- | :--- |
| Tocar el botón de favorito | Cambia forma y color al instante, vibra y muestra `SnackBar` | UX/UI (visibilidad y feedback) |
| Tocar *"Deshacer"* en el `SnackBar` | Revierte el estado exacto anterior sin apilar otro mensaje | UX/UI (control del usuario) |
| Presionar restar cuando votos $= 0$ | El botón permanece deshabilitado y el contador no baja de 0 | Evaluación (prevención de error) |
| Alternar entre vista detallada y compacta | Se conservan tanto favoritos como votos acumulados | Clean Code (estado único) |
| Activar *"Favoritas"* sin elementos marcados | Muestra el estado vacío con mensaje claro y botón *"Ver todas"* | UX/UI (estados vacíos) |
| Rotar el dispositivo / navegar al detalle y volver | El estado de `HomeScreen` persiste mientras permanezca en la pila | Flutter (ciclo de vida `State`) |
| Abrir el detalle o buscar una película favorita | No se refleja el corazón marcado (frontera del estado local) | Evaluación (límites de arquitectura) |
| Cerrar completamente la app y volver a abrir | El estado se reinicia (sin persistencia aún) | Evaluación (límites de arquitectura) |

### Paso 10: Documentar evidencias y subir a GitHub

Guarda las capturas `docs/favoritos.png`, `docs/vista-compacta.png` y `docs/estado-vacio.png`, ejecuta `flutter analyze` y añade estas secciones al `README.md` de tu repositorio:

```markdown
### Análisis UX/UI de las interacciones
| Acción | Respuesta del sistema | Retroalimentación | Qué pasaría si faltara |
| :--- | :--- | :--- | :--- |
| Tocar el corazón | Alterna favorita en `_favoritas` | Ícono relleno, vibración leve y `SnackBar` | El usuario repetiría el toque pensando que el botón no funciona |
| Restar con 0 votos | Acción bloqueada (`onPressed: null`) | Ícono atenuado sin respuesta táctil | Aparecerían votos negativos inconsistentes |
| ... | ... | ... | ... |

### Prueba de usabilidad (2 personas)
| Participante | Tarea asignada | Qué ocurrió | Qué cambiaría en la UI |
| :--- | :--- | :--- | :--- |
| Persona 1 | Marcar dos favoritas y deshacer una | ... | ... |
| Persona 2 | Filtrar por favoritas y volver al catálogo | ... | ... |

### Límites del estado local
- **Pérdida al reiniciar:** Al cerrar la app se pierden favoritas y votos (se resuelve en Clase 13).
- **Desincronización entre pantallas:** La pantalla de detalle y búsqueda no comparten `_favoritas` (se resuelve en Clase 09 con `Provider`).
```

```bash
flutter analyze
git add .
git commit -m "docs: agregar analisis ux, prueba de usabilidad y evidencias"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

## Alternativas y retos opcionales

### Ejemplo de referencia

En **CineMóvil**, el estado local convierte una vitrina estática en una interfaz responsiva y confiable:
* **Favoritos:** transición entre `Icons.favorite_border` y `Icons.favorite` en color `primary`, acompañada de `SnackBar` con acción *"Deshacer"*.
* **Votos:** control compacto con límite inferior en `0`, botón deshabilitado y etiqueta accesible anunciada por lectores de pantalla.
* **Modos de exploración:** vista detallada (1, 2 o 3 tarjetas según ancho de pantalla) y vista compacta (2, 4 o 6 pósters por fila) compartiendo exactamente los mismos conjuntos `_favoritas` y `_votos`.

### Otras alternativas técnicas

1. **`ValueNotifier<T>` y `ValueListenableBuilder`:** Permite encapsular un valor reactivo puntual (como los votos de una tarjeta) y reconstruir únicamente ese subárbol sin redibujar toda la pantalla.
2. **`ValueKey(pelicula.id)`:** Indispensable cuando los elementos de una lista dinámica tienen estado propio y cambian de orden o se filtran, evitando que Flutter reutilice el `State` de otra película.
3. **`AnimatedSwitcher`:** Suaviza visualmente la transición entre el ícono vacío y el relleno (se profundiza en la Clase 15).
4. **`Dismissible`:** Permite deslizar una tarjeta en la vista de favoritas para quitarla con opción de deshacer.
5. **`RestorationMixin`:** Mecanismo nativo de Flutter para restaurar estado efímero si el sistema operativo destruye la actividad en segundo plano por falta de memoria.

### Retos opcionales

1. **Indicador global en el `AppBar`:** Muestra un `Badge` con el total de películas favoritas o la suma total de votos del catálogo en la barra superior.
2. **Transición animada accesible:** Envuelve el ícono del corazón en un `AnimatedSwitcher` respetando la preferencia del sistema `MediaQuery.disableAnimationsOf(context)`.
3. **Experimento de *Prop Drilling*:** Pasa `esFavorita` y `onAlternar` por constructor hasta `DetalleScreen` para comprobar por qué escalar esto hacia búsqueda y filtros requiere `Provider` (Clase 09).
4. **Auditoría con lector de pantalla:** Navega toda la pantalla con TalkBack o VoiceOver activo y documenta qué elementos se anuncian bien y cuáles requieren mejoras semánticas.

## Checklist y solución de errores

### Checklist antes de entregar

- [ ] `HomeScreen` es `StatefulWidget` y todas las mutaciones ocurren dentro de `setState`.
- [ ] Existe una interacción de completar hábito con confirmación y deshacer.
- [ ] Existe una racha o contador con límites, control deshabilitado y semántica accesible.
- [ ] Existe una selección o cambio de vista que mantiene consistencia interna.
- [ ] `initState`, `dispose` y `mounted` están usados o documentados según corresponda.
- [ ] Hay al menos una prueba de interacción por microinteracción o una prueba parametrizada equivalente.
- [ ] Se incluyó una prueba breve con al menos 2 personas y un ajuste derivado.
- [ ] Las tres microinteracciones tienen propósito, feedback y caso límite documentados.
- [ ] `flutter analyze` finaliza sin errores ni desbordamientos visuales en tema claro y oscuro.
- [ ] `flutter test` verifica selección, límites y cambio de vista.
- [ ] El repositorio contiene 3 capturas en `docs/` y al menos 3 commits semánticos.

### Errores frecuentes

* **Toco un botón y la pantalla no se actualiza:** Falta envolver el cambio dentro de `setState(() { ... })`, o se está modificando una variable local dentro de `build` en lugar de un campo del `State`.
* **`setState() called after dispose()`:** Se llamó a `setState` tras un `await` o temporizador cuando el usuario ya salió de la pantalla. Verifica `if (!mounted) return;` antes de actualizar.
* **`setState() or markNeedsBuild() called during build`:** Invocaste una función con paréntesis dentro de `build` (por ejemplo, `onPressed: _alternarFavorita(p)` en lugar de `onPressed: () => _alternarFavorita(p)`).
* **El valor inicial no cambia al guardar (`r`):** *Hot reload* preserva el `State` vivo en memoria. Ejecuta *hot restart* (`R`) para reiniciar `initState()` y los campos iniciales.
* **`Unsupported operation: Cannot modify an unmodifiable list`:** Intentaste modificar directamente la lista `const peliculas`. El estado mutable debe residir en `_favoritas` y `_votos`, nunca sobre los datos estáticos.
* **El botón de favorito sobre el póster no se distingue:** Falta un contenedor con fondo propio (`Material` con `colorScheme.surface` semitransparente) para garantizar contraste sobre imágenes claras u oscuras.
* **Los `SnackBar` se acumulan uno tras otro:** Llama a `ScaffoldMessenger.of(context)..hideCurrentSnackBar()..showSnackBar(...)` antes de mostrar la nueva notificación.
* **"Deshacer" vuelve a alternar en lugar de restaurar:** El callback de `SnackBarAction` debe fijar explícitamente el estado previo (`_fijarFavorita(id, eraFavorita)`), no volver a invertirlo.
* **TalkBack no anuncia los cambios del contador:** Asegúrate de envolver el `Text` del contador en `Semantics(liveRegion: true)` con su `semanticsLabel`.

## Recursos y documentación

- [Flutter: crear interfaces con estado](https://docs.flutter.dev/ui)
- [API de `StatefulWidget`](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html)
- [API de `Semantics`](https://api.flutter.dev/flutter/widgets/Semantics-class.html)
- [Material Design: accesibilidad](https://m3.material.io/foundations/accessible-design/overview)
- Registra en el README del proyecto las interacciones, observaciones de usabilidad y límites del estado local.

## Ejemplos en la industria

- **Aplicaciones de música:** actualizan al instante el estado visual de reproducción, favoritos y controles de volumen.
- **Aplicaciones de votación o reseñas:** aplican límites y deshabilitan controles cuando la acción ya no es válida.
- **Interfaces de filtros:** muestran un estado vacío cuando no hay coincidencias y permiten borrar o modificar los filtros fácilmente.

## Reflexión final

- ¿Qué interacción de tu pantalla ofrece una confirmación más clara y cuál podría generar dudas?
- ¿Qué estado solo pertenece a una pantalla y qué información necesitará compartirse con otras vistas?
- ¿Qué cambio harías después de observar a una persona usando la interfaz sin instrucciones?

**Entregable final:** un proyecto `seguimiento_habitos` desde cero con tres microinteracciones funcionales y justificadas: selección/completado, racha o contador y cambio de vista o selección.