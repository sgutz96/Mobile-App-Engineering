# Clase 15: Animaciones

En esta clase se conservan las animaciones implícitas y el `Hero`, se añaden microinteracciones con propósito y una transición de navegación, y se revisan el rendimiento y la accesibilidad, incluido el movimiento reducido. La pregunta que guía todo el trabajo es: **¿qué comunica esta animación y qué se perdería sin ella?**

## Objetivo

- **Conservar** `AnimatedContainer`, `AnimatedOpacity` y `Hero`, ligados a cambios de estado reales.
- **Incorporar microinteracciones con propósito:** feedback de una acción, avance de un progreso, aparición de un mensaje.
- **Trabajar transiciones de navegación** que mantengan la orientación y el control de regreso.
- **Revisar el rendimiento** con Flutter DevTools.
- **Considerar el movimiento reducido y la accesibilidad:** respetar la preferencia del sistema, evitar destellos y bucles, mantener los controles disponibles.

**Entregable:** animaciones justificadas desde la experiencia de usuario, con un inventario que explique qué comunica cada una (ejercicio asignado: `bienestar_diario`).

> **Requisito técnico:** proyecto nuevo con Flutter 3.35 o superior y Dart 3.x. No se necesitan paquetes adicionales.

## Ejercicio asignado: Aplicación de bienestar diario

Crea desde cero `flutter create bienestar_diario`. La app muestra las actividades del día (caminar, meditar, beber agua, estirar, dormir temprano). La persona abre una actividad, registra su progreso y vuelve al resumen, donde ve el avance del día. Se anima **solo** lo que ayuda en ese recorrido. No se continúa ningún proyecto anterior ni se usan imágenes remotas: cada actividad se representa con un ícono, lo que mantiene el `Hero` independiente de la red.

### Requisitos obligatorios

1. **Animaciones implícitas conservadas:** `AnimatedContainer` y `AnimatedOpacity` ligados a estados reales (actividad completada, mensaje de logro).
2. **`Hero`:** el ícono de la actividad conecta tarjeta y detalle con una etiqueta única y estable basada en el identificador.
3. **Dos microinteracciones con propósito** adicionales (por ejemplo `AnimatedSwitcher` para marcar como hecha y `TweenAnimationBuilder` para la barra de progreso), cada una con su ficha: momento, qué comunica y qué se pierde si se elimina.
4. **Navegación:** una transición personalizada o una estándar justificada. El botón y el gesto de regreso funcionan en las plataformas que usa el equipo.
5. **Rendimiento:** medición en modo *profile* con DevTools, sin fotogramas lentos en el flujo principal y una tabla con un hallazgo y su ajuste.
6. **Movimiento reducido y accesibilidad:** todas las animaciones respetan `disableAnimations` desde un solo punto, el `Hero` se desactiva, la transición no se desplaza, no hay bucles ni destellos, y lo invisible no recibe toques ni lecturas. Probado con el ajuste del sistema activado.
7. **Pruebas:** al menos 3 pruebas de widgets (movimiento reducido, cambio de estado con `AnimatedSwitcher` y navegación con `Hero` sin excepciones).
8. **Documentación y Git:** inventario de animaciones en el `README.md`, mínimo 3 commits semánticos, `flutter analyze` y `flutter test` sin errores, y capturas o video corto en `docs/`: `animacion-actividad.png`, `hero-lista-detalle.png`, `transicion-detalle.png` y `rendimiento-devtools.png`.

## Fundamentos UX/UI

- **Feedback:** confirma una acción (actividad registrada) sin obligar a leer.
- **Continuidad y orientación:** el `Hero` y la transición muestran que la persona va al detalle de *esa* actividad y de dónde viene.
- **Jerarquía:** el movimiento dirige la atención al cambio importante y no compite con el contenido.
- **Previsibilidad:** la misma acción produce siempre la misma respuesta.
- **Control:** el movimiento nunca impide tocar, leer ni volver.
- **Accesibilidad:** respetar el movimiento reducido, evitar destellos (más de tres por segundo) y no dejar animaciones que se repiten sin parar.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| --- | --- | --- | --- | --- |
| **1. Animaciones y microinteracciones con propósito** | `AnimatedContainer`, `AnimatedOpacity` y 2 microinteracciones ligadas a estados reales, con duraciones y curvas coherentes y una ficha de propósito cada una. | Funcionan pero faltan fichas o la coherencia es parcial. | Decorativas o sin relación con una acción. | No implementa. |
| **2. `Hero` y navegación** | `Hero` con etiqueta única y estable, transición coherente o estándar justificada, y regreso verificado. | Funciona con saltos visuales o regreso sin verificar. | Etiquetas duplicadas o regreso comprometido. | Rompe la navegación. |
| **3. Rendimiento** | Medición en modo *profile* con DevTools, flujo sin fotogramas lentos y ajuste documentado. | Revisión visual sin mediciones. | Animaciones lentas o entrecortadas. | No revisa. |
| **4. Movimiento reducido y accesibilidad** | Preferencia respetada desde un punto único, `Hero` y transición con alternativa, sin bucles ni destellos, controles siempre disponibles, probado en el dispositivo. | Respeta la preferencia en parte. | Ignora la preferencia o hay movimiento constante. | Interfaz inutilizable. |
| **5. Documentación, pruebas y Git** | Inventario completo, 3 pruebas en verde, 4 evidencias, 3 o más commits semánticos y código reutilizable. | Documentación o pruebas incompletas. | Decisiones sin justificar o código repetido. | No entrega. |

## Dinámica de clase (120 minutos)

1. **Observar antes de animar (10 min):** en una app de referencia, quitar mentalmente cada animación y decir qué información se pierde.
2. **Animaciones implícitas (20 min):** estado anterior y nuevo, `duration`, `curve` y propiedades animables.
3. **Microinteracciones con propósito (25 min):** marcar como hecha, barra de progreso y mensaje de logro.
4. **`Hero` y transiciones (25 min):** etiqueta estable, transición de ruta y verificación del regreso.
5. **Rendimiento (15 min):** modo *profile*, DevTools y propiedades costosas.
6. **Movimiento reducido y accesibilidad (20 min):** activar el ajuste del sistema, probar la app y corregir.
7. **Cierre (5 min):** inventario, commits y `flutter analyze`.

## Fundamentos teóricos

### 1. Movimiento con propósito

Una animación se justifica si cumple una función; si no, se quita.

| Función | Pregunta que responde | Ejemplo |
| --- | --- | --- |
| Feedback | ¿Mi acción funcionó? | El check aparece al registrar la actividad |
| Orientación | ¿A dónde fui y de dónde vengo? | `Hero` y transición al detalle |
| Atención | ¿Qué cambió? | Aparece el mensaje de logro |
| Progreso | ¿Cuánto falta? | La barra crece hasta el nuevo valor |

Prueba práctica: *si la elimino, ¿la interfaz sigue siendo clara?* Si la respuesta es sí, probablemente sobra.

### 2. Animaciones implícitas

Interpolan solas entre el valor anterior y el nuevo cuando una propiedad cambia y el widget se reconstruye.

| Widget | Qué anima | Uso en la app |
| --- | --- | --- |
| `AnimatedContainer` | Color, borde, tamaño, padding | Tarjeta completada |
| `AnimatedOpacity` | Opacidad | Mensaje de logro |
| `AnimatedScale` | Escala | Feedback de una selección |
| `AnimatedSwitcher` | Reemplazo de un hijo por otro | Ícono pendiente a hecho |
| `TweenAnimationBuilder` | Cualquier valor `Tween` | Barra de progreso |

`AnimatedSwitcher` necesita una `Key` distinta en cada hijo para detectar el cambio. `TweenAnimationBuilder` anima desde el valor anterior al nuevo en cada actualización.

### 3. Duración y curvas como tokens

Define los valores una sola vez para que la app sea coherente:

| Token | Valor de referencia | Uso |
| --- | --- | --- |
| `micro` | 150 a 250 ms | Feedback inmediato |
| `pantalla` | 300 a 400 ms | Transiciones y barras de progreso |
| `curva` | `Curves.easeOutCubic` | Entradas que desaceleran |

Son referencias, no reglas: pruébalas en un dispositivo real y evita esperas innecesarias.

### 4. `Hero`

Conecta dos widgets de rutas distintas que comparten `tag`. La etiqueta debe ser **única dentro de la ruta y estable**, derivada del identificador (`'icono-actividad-${actividad.id}'`), y ambos lados deben representar el mismo contenido con proporciones parecidas para evitar saltos.

### 5. Transiciones de navegación

| Opción | Ventaja | Cuidado |
| --- | --- | --- |
| Transición estándar de la plataforma | Conserva el gesto de regreso y los gestos nativos | Menos identidad propia |
| `PageTransitionsTheme` con un constructor propio | Cambia la transición de todas las rutas y mantiene el gesto de iOS si se conserva el constructor de Cupertino | Hay que definirla por plataforma |
| `PageRouteBuilder` en una ruta puntual | Control total de una pantalla | No incluye automáticamente el gesto de deslizar para volver en iOS: verifícalo |

Una transición estándar bien justificada es una decisión válida. La transición complementa la navegación; no la sustituye.

### 6. Rendimiento

Un fotograma debe resolverse en unos 16 ms a 60 Hz y 8 ms a 120 Hz. Las propiedades no cuestan lo mismo:

| Qué se anima | Costo | Recomendación |
| --- | --- | --- |
| Opacidad y transformaciones (escala, desplazamiento) | Bajo | Preferir cuando sea posible |
| Tamaño y padding | Medio: obliga a recalcular el layout | Usar con moderación y no en listas largas |
| Sombras, desenfoques y recortes | Alto: repintado costoso | Evitar o limitar a pocos elementos |

Pasa el contenido que no cambia como `child` (en `TweenAnimationBuilder` y `AnimatedBuilder`) para que no se reconstruya en cada fotograma. Mide siempre en modo *profile* (`flutter run --profile`) y en un dispositivo físico; el modo *debug* y los emuladores distorsionan los resultados.

### 7. Movimiento reducido y accesibilidad

Muchas personas activan en el sistema la opción de reducir o eliminar animaciones porque el movimiento les causa mareo o malestar. Flutter la expone con `MediaQuery.disableAnimationsOf(context)`. Las animaciones implícitas **no** la respetan por sí solas: hay que hacerlo en la app.

| Elemento | Con movimiento normal | Con movimiento reducido |
| --- | --- | --- |
| Animaciones implícitas | Duración del token | `Duration.zero`: el cambio ocurre al instante |
| `Hero` | Vuelo del ícono | Desactivado con `HeroMode` |
| Transición de ruta | Desvanecer y desplazar | Solo un desvanecimiento breve |
| Animaciones que se repiten | No usarlas | No usarlas |

Otros cuidados:

- **Invisible no es ausente:** un widget con opacidad 0 sigue recibiendo toques. Envuélvelo en `IgnorePointer` mientras esté oculto. Con opacidad 0, `AnimatedOpacity` sí lo oculta de los lectores de pantalla.
- **Cambios anunciados:** un mensaje que aparece (como el logro) debe estar en un `Semantics(liveRegion: true)` para que se anuncie.
- **Destellos y bucles:** nada que parpadee más de tres veces por segundo ni movimiento que empiece solo y dure más de cinco segundos sin forma de detenerlo.
- **No depender del movimiento:** el estado (completada o pendiente) debe verse y leerse sin necesidad de ver la animación.

## Guía paso a paso

### Paso 1: Crear el proyecto y decidir qué animar

```
flutter create bienestar_diario
cd bienestar_diario
git init
git add .
git commit -m "chore: crear proyecto bienestar_diario"
```

Antes de programar, completa el inventario con las animaciones previstas:

| Animación | Qué comunica | Widget | Duración y curva | Con movimiento reducido | Si se elimina |
| --- | --- | --- | --- | --- | --- |
| Tarjeta completada | La actividad ya está hecha | `AnimatedContainer` | `micro`, `curva` | Cambio instantáneo | Se pierde la confirmación visual |
| Check hecho | Acción registrada | `AnimatedSwitcher` | `micro` | Cambio instantáneo | El cambio pasa inadvertido |
| Barra de progreso | Cuánto falta | `TweenAnimationBuilder` | `pantalla`, `curva` | Salto directo | Pierde la sensación de avance |
| Mensaje de logro | Meta cumplida | `AnimatedOpacity` | `micro` | Aparece sin fundido | Mensaje brusco |
| Ícono compartido | Es la misma actividad | `Hero` | transición de ruta | Desactivado | Se pierde la orientación |

### Paso 2: Tokens y accesibilidad en un solo lugar

`lib/utils/movimiento.dart`:

```
import 'package:flutter/widgets.dart';

bool reducirMovimiento(BuildContext context) =>
    MediaQuery.disableAnimationsOf(context);

Duration duracion(BuildContext context, Duration normal) =>
    reducirMovimiento(context) ? Duration.zero : normal;

abstract final class Movimiento {
  static const micro = Duration(milliseconds: 200);
  static const pantalla = Duration(milliseconds: 350);
  static const curva = Curves.easeOutCubic;
}
```

Todas las animaciones de la app pasan su duración por `duracion(context, ...)`: así la preferencia se respeta en un solo punto.

### Paso 3: Modelo y estado

```
class Actividad {
  final int id;
  final String nombre;
  final IconData icono;
  final int meta;
  final String unidad;

  const Actividad({
    required this.id,
    required this.nombre,
    required this.icono,
    required this.meta,
    required this.unidad,
  });
}

class RutinaController extends ChangeNotifier {
  final List<Actividad> actividades = const [
    Actividad(id: 1, nombre: 'Caminar', icono: Icons.directions_walk, meta: 30, unidad: 'min'),
    Actividad(id: 2, nombre: 'Meditar', icono: Icons.self_improvement, meta: 10, unidad: 'min'),
    Actividad(id: 3, nombre: 'Beber agua', icono: Icons.water_drop, meta: 8, unidad: 'vasos'),
    Actividad(id: 4, nombre: 'Estirar', icono: Icons.accessibility_new, meta: 10, unidad: 'min'),
  ];

  final Map<int, int> _progreso = {};

  int progresoDe(Actividad a) => _progreso[a.id] ?? 0;
  bool estaCompleta(Actividad a) => progresoDe(a) >= a.meta;
  double get avanceDelDia =>
      actividades.where(estaCompleta).length / actividades.length;

  void registrar(Actividad a, int cantidad) {
    _progreso[a.id] = (progresoDe(a) + cantidad).clamp(0, a.meta).toInt();
    notifyListeners();
  }

  void deshacer(Actividad a) {
    _progreso[a.id] = 0;
    notifyListeners();
  }
}
```

### Paso 4: Tarjeta con `AnimatedContainer`, `AnimatedSwitcher` y `Hero`

`lib/widgets/tarjeta_actividad.dart`:

```
class TarjetaActividad extends StatelessWidget {
  const TarjetaActividad({
    super.key,
    required this.actividad,
    required this.progreso,
    required this.onTap,
  });

  final Actividad actividad;
  final int progreso;
  final VoidCallback onTap;

  bool get completa => progreso >= actividad.meta;

  @override
  Widget build(BuildContext context) {
    final colores = Theme.of(context).colorScheme;
    final estado = completa ? 'completada' : 'pendiente';

    return Semantics(
      button: true,
      label: '${actividad.nombre}, $progreso de ${actividad.meta} ${actividad.unidad}, $estado',
      child: ExcludeSemantics(
        child: AnimatedContainer(
          key: const ValueKey('fondo-tarjeta'),
          duration: duracion(context, Movimiento.micro),
          curve: Movimiento.curva,
          decoration: BoxDecoration(
            color: completa ? colores.primaryContainer : colores.surfaceContainerHighest,
            borderRadius: BorderRadius.circular(16),
            border: Border.all(
              color: completa ? colores.primary : Colors.transparent,
              width: 2,
            ),
          ),
          child: Material(
            type: MaterialType.transparency,
            child: InkWell(
              borderRadius: BorderRadius.circular(16),
              onTap: onTap,
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Row(
                  children: [
                    HeroMode(
                      enabled: !reducirMovimiento(context),
                      child: Hero(
                        tag: 'icono-actividad-${actividad.id}',
                        child: CircleAvatar(radius: 28, child: Icon(actividad.icono)),
                      ),
                    ),
                    const SizedBox(width: 16),
                    Expanded(
                      child: Text(
                        actividad.nombre,
                        style: Theme.of(context).textTheme.titleMedium,
                      ),
                    ),
                    AnimatedSwitcher(
                      duration: duracion(context, Movimiento.micro),
                      transitionBuilder: (child, animation) =>
                          ScaleTransition(scale: animation, child: child),
                      child: completa
                          ? Icon(Icons.check_circle, key: const ValueKey('hecha'), color: colores.primary)
                          : Icon(Icons.radio_button_unchecked, key: const ValueKey('pendiente'), color: colores.outline),
                    ),
                  ],
                ),
              ),
            ),
          ),
        ),
      ),
    );
  }
}
```

Tres detalles a observar: el estado se comunica también por ícono y por la etiqueta semántica, no solo por color; el `Material` transparente deja ver el efecto de toque sobre el color animado; y el área táctil de la fila supera los 48 dp.

```
git add .
git commit -m "feat: tarjeta de actividad con animaciones implicitas y hero"
```

### Paso 5: Detalle con progreso y mensaje de logro

En `DetalleActividadScreen`, el ícono grande usa el **mismo** `tag` que la tarjeta. La barra de progreso y el mensaje de logro son las otras dos animaciones:

```
HeroMode(
  enabled: !reducirMovimiento(context),
  child: Hero(
    tag: 'icono-actividad-${actividad.id}',
    child: CircleAvatar(radius: 56, child: Icon(actividad.icono, size: 56)),
  ),
),

TweenAnimationBuilder<double>(
  tween: Tween<double>(end: (progreso / actividad.meta).clamp(0.0, 1.0)),
  duration: duracion(context, Movimiento.pantalla),
  curve: Movimiento.curva,
  builder: (context, valor, _) => LinearProgressIndicator(value: valor, minHeight: 12),
),

IgnorePointer(
  ignoring: !completa,
  child: AnimatedOpacity(
    opacity: completa ? 1 : 0,
    duration: duracion(context, Movimiento.micro),
    child: Semantics(
      liveRegion: true,
      child: Row(
        children: [
          const Text('¡Meta del día completada!'),
          TextButton(
            onPressed: () => controller.deshacer(actividad),
            child: const Text('Deshacer'),
          ),
        ],
      ),
    ),
  ),
),
```

El botón *Registrar* llama a `controller.registrar(actividad, paso)` y el detalle escucha al controlador con `ListenableBuilder`. El resumen muestra `avanceDelDia` con otro `TweenAnimationBuilder`, de modo que al volver se ve cómo avanzó el día. Observa el uso de `IgnorePointer`: sin él, el botón *Deshacer* seguiría recibiendo toques estando invisible.

### Paso 6: Transición de navegación

Opción A (recomendada): una transición propia para todas las rutas Android y el comportamiento nativo en iOS, que conserva su gesto de regreso.

```
class TransicionSuave extends PageTransitionsBuilder {
  const TransicionSuave();

  @override
  Widget buildTransitions<T>(
    PageRoute<T> route,
    BuildContext context,
    Animation<double> animation,
    Animation<double> secondaryAnimation,
    Widget child,
  ) {
    if (MediaQuery.disableAnimationsOf(context)) {
      return FadeTransition(opacity: animation, child: child);
    }
    final curva = animation.drive(CurveTween(curve: Movimiento.curva));
    return FadeTransition(
      opacity: curva,
      child: SlideTransition(
        position: curva.drive(
          Tween<Offset>(begin: const Offset(0.04, 0), end: Offset.zero),
        ),
        child: child,
      ),
    );
  }
}
```

```
MaterialApp(
  theme: ThemeData(
    pageTransitionsTheme: const PageTransitionsTheme(
      builders: {
        TargetPlatform.android: TransicionSuave(),
        TargetPlatform.iOS: CupertinoPageTransitionsBuilder(),
      },
    ),
  ),
  home: const ResumenScreen(),
)
```

Se navega con `Navigator.push(context, MaterialPageRoute(builder: (_) => ...))` y el `Hero` funciona sin cambios. Opción B: mantener la transición estándar y justificarlo en el README (conserva el gesto predictivo de Android y los gestos nativos). Si usas `PageRouteBuilder`, verifica manualmente el regreso en iOS.

```
git add .
git commit -m "feat: transicion de navegacion con alternativa de movimiento reducido"
```

### Paso 7: Pruebas de widgets

`test/animaciones_test.dart`:

```
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:bienestar_diario/utils/movimiento.dart';
import 'package:bienestar_diario/widgets/tarjeta_actividad.dart';
// y los imports del modelo, el controlador y la app

Widget app(Widget hijo, {bool reducir = false}) => MaterialApp(
      builder: (context, child) => MediaQuery(
        data: MediaQuery.of(context).copyWith(disableAnimations: reducir),
        child: child!,
      ),
      home: Scaffold(body: hijo),
    );

const caminar = Actividad(
  id: 1, nombre: 'Caminar', icono: Icons.directions_walk, meta: 30, unidad: 'min',
);

void main() {
  testWidgets('con movimiento reducido las duraciones son cero', (tester) async {
    await tester.pumpWidget(app(
      TarjetaActividad(actividad: caminar, progreso: 0, onTap: () {}),
      reducir: true,
    ));

    final fondo = tester.widget<AnimatedContainer>(
      find.byKey(const ValueKey('fondo-tarjeta')),
    );
    expect(fondo.duration, Duration.zero);
  });

  testWidgets('al completar la actividad cambia el ícono', (tester) async {
    await tester.pumpWidget(app(
      TarjetaActividad(actividad: caminar, progreso: 0, onTap: () {}),
    ));
    expect(find.byKey(const ValueKey('pendiente')), findsOneWidget);

    await tester.pumpWidget(app(
      TarjetaActividad(actividad: caminar, progreso: 30, onTap: () {}),
    ));
    await tester.pumpAndSettle();

    expect(find.byKey(const ValueKey('hecha')), findsOneWidget);
  });

  testWidgets('navegar al detalle con Hero no lanza excepciones', (tester) async {
    await tester.pumpWidget(AppBienestar(controller: RutinaController()));

    await tester.tap(find.text('Caminar'));
    await tester.pumpAndSettle();

    expect(tester.takeException(), isNull);
    expect(find.byType(DetalleActividadScreen), findsOneWidget);
  });
}
```

Adapta `AppBienestar` y `DetalleActividadScreen` a los nombres de tu proyecto. Evita animaciones infinitas: `pumpAndSettle` nunca terminaría.

```
flutter analyze
flutter test
git add .
git commit -m "test: probar movimiento reducido, estados y navegacion con hero"
```

### Paso 8: Rendimiento con DevTools

1. Ejecuta `flutter run --profile` en un dispositivo físico y abre DevTools.
2. En **Performance**, graba el recorrido completo: abrir una actividad, registrar progreso hasta completarla y volver al resumen.
3. Revisa el gráfico de fotogramas: busca barras fuera del presupuesto de 16 ms (o 8 ms a 120 Hz) y anota cuándo ocurren.
4. Prueba una variante (por ejemplo, la transición con y sin desplazamiento, o una sombra animada) y compara.
5. Ajusta lo que haga falta y vuelve a medir.

| Momento del flujo | Tiempo de fotograma más alto | Hallazgo | Ajuste | Medición después |
| --- | --- | --- | --- | --- |
| Abrir el detalle | ... | ... | ... | ... |
| Completar la actividad | ... | ... | ... | ... |
| Volver al resumen | ... | ... | ... | ... |

### Paso 9: Probar con movimiento reducido

Activa en el dispositivo la opción de reducir o quitar animaciones (en Android, *Quitar animaciones* en Accesibilidad; en iOS, *Reducir movimiento*) y recorre el flujo completo.

| Elemento | Resultado esperado | Resultado observado |
| --- | --- | --- |
| Tarjeta y check | Cambian al instante | ... |
| Barra de progreso | Salta al nuevo valor | ... |
| `Hero` | No hay vuelo del ícono | ... |
| Transición de pantalla | Solo desvanecimiento | ... |
| Controles y lectura | Todo disponible y legible | ... |

También verifica con un lector de pantalla (TalkBack o VoiceOver) que la etiqueta de cada tarjeta incluye su estado y que el mensaje de logro se anuncia.

### Paso 10: Documentar y publicar

El `README.md` incluye el inventario completo del Paso 1 con valores reales, la tabla de rendimiento, la tabla de movimiento reducido y las decisiones sobre la transición.

```
git add .
git commit -m "docs: documentar inventario de animaciones, rendimiento y accesibilidad"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/bienestar_diario.git
git push -u origin main
```

## Retos opcionales

1. **Entrada escalonada** de las tarjetas de la lista, desactivada con movimiento reducido.
2. **`flightShuttleBuilder`** para personalizar el vuelo del `Hero` (por ejemplo, rotar el ícono) respetando el ajuste del sistema.
3. **`BotonRegistrarAnimado`** reutilizable con su propia ficha de propósito.
4. **Prueba de usabilidad:** compara dos curvas o duraciones con tres compañeros y registra cuál entienden mejor.
5. **Ajuste dentro de la app** para reducir el movimiento, combinado con la preferencia del sistema.
6. **`AnimationController`** para una animación explícita puntual (por ejemplo, un anillo de progreso) con su ficha y su alternativa.

## Checklist y errores frecuentes

- [ ] `AnimatedContainer`, `AnimatedOpacity` y `Hero` ligados a estados reales.
- [ ] Dos microinteracciones con ficha de propósito.
- [ ] `Hero` con etiqueta única y estable en tarjeta y detalle.
- [ ] Transición personalizada o estándar justificada, con regreso verificado.
- [ ] Todas las duraciones pasan por `duracion(context, ...)`.
- [ ] `Hero` y transición con alternativa de movimiento reducido.
- [ ] Sin bucles ni destellos; lo invisible no recibe toques.
- [ ] Medición en modo *profile* documentada.
- [ ] 3 pruebas en verde, inventario completo y 4 evidencias.

| Problema | Causa probable | Acción |
| --- | --- | --- |
| `There are multiple heroes that share the same tag` | Etiqueta repetida en la misma ruta | Incluir el identificador único en el `tag` |
| El `Hero` no vuela | Etiquetas distintas o rutas en otro `Navigator` | Comparar etiquetas y navegar con el mismo `Navigator` |
| El ícono salta durante el vuelo | Tamaño o ajuste distintos en cada lado | Mantener proporciones y estructura iguales |
| `AnimatedSwitcher` no anima | Los hijos conservan la misma identidad | Asignar una `Key` distinta a cada hijo |
| `AnimatedContainer` no anima | Cambia el tipo o la clave del widget en cada reconstrucción | Mantener el mismo widget y cambiar solo sus propiedades |
| El efecto de toque no se ve | El color del contenedor tapa la tinta | Usar `Material(type: MaterialType.transparency)` bajo el contenedor |
| Un botón invisible sigue funcionando | La opacidad 0 no bloquea toques | Envolver en `IgnorePointer` mientras esté oculto |
| No se puede volver deslizando en iOS | `PageRouteBuilder` sin gesto nativo | Usar `PageTransitionsTheme` con `CupertinoPageTransitionsBuilder` o la ruta estándar |
| `pumpAndSettle` agota el tiempo | Hay una animación infinita | Quitar el bucle o usar `pump(Duration)` |
| El scroll se entrecorta | Demasiados elementos animados o sombras costosas | Reducir, simplificar y medir en modo *profile* |

## Recursos

- [Flutter: animaciones implícitas](https://docs.flutter.dev/ui/animations/implicit-animations)
- [Flutter: animaciones Hero](https://docs.flutter.dev/ui/animations/hero-animations)
- [Flutter: animaciones y movimiento](https://docs.flutter.dev/ui/animations)
- [Flutter: accesibilidad](https://docs.flutter.dev/ui/accessibility-and-internationalization/accessibility)
- [API de `MediaQuery.disableAnimationsOf`](https://api.flutter.dev/flutter/widgets/MediaQuery/disableAnimationsOf.html)
- [API de `PageTransitionsTheme`](https://api.flutter.dev/flutter/material/PageTransitionsTheme-class.html)
- [Rendimiento en Flutter](https://docs.flutter.dev/perf)

## Reflexión final

- ¿Qué animación elimináste o simplificaste después de preguntarte qué comunicaba, y qué cambió en la experiencia?
- ¿Qué ve y qué oye una persona que usa la app con movimiento reducido y lector de pantalla, y qué información podría faltarle?
- Si el flujo fuera más largo, ¿qué medirías primero para saber si el movimiento está costando fluidez?
