# Clase 15: Animaciones implícitas, `Hero` y transiciones entre pantallas

En esta sesión el catálogo incorpora movimiento con intención. Se utilizan animaciones implícitas para cambios de estado, `Hero` para conectar visualmente elementos entre pantallas y transiciones para reforzar la continuidad de navegación.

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

Aplicar animaciones implícitas y transiciones de navegación para comunicar cambios de estado y mejorar continuidad visual. Se trabajan `AnimatedContainer`, `AnimatedOpacity`, `AnimatedScale`, `AnimatedSwitcher`, `Hero` y transiciones entre rutas, seleccionando duración y curva según la función de cada interacción.

Se integran **UX/UI** (continuidad y feedback), **Flutter** (widgets animados y rutas), **Clean Code** (componentes configurables) y **Evaluación de app** (fluidez, accesibilidad y preferencias de movimiento).

### Cambio pedagógico

No se evalúa la cantidad de animaciones, sino el problema de comunicación o interacción que resuelve cada una. Toda transición debe mantener orientación, control de navegación, rendimiento y una alternativa accesible ante movimiento reducido.

### Ejercicio asignado: Aplicación de bienestar diario

Esta clase empieza desde cero con `flutter create bienestar_diario`. Anima únicamente acciones útiles de una rutina diaria: seleccionar una actividad, registrar progreso y volver al resumen. No continúes el catálogo local ni reutilices componentes completos de clases anteriores.

> **Requisito técnico:** Proyecto nuevo con Flutter 3.35 o superior y Dart 3.x. No se requieren paquetes adicionales para los ejemplos principales.

## Tarea

### Una rutina comunica con movimiento

Crea desde cero una aplicación de bienestar diario. Aplica animaciones al registro de una actividad y al recorrido hacia su resumen. El movimiento debe reforzar comprensión y feedback sin retrasar tareas ni ocultar controles.

### Requisitos obligatorios del entregable

1. **Animación implícita:** implementar al menos dos, por ejemplo `AnimatedContainer` y `AnimatedOpacity`, para comunicar cambios reales (selección, favorito o expansión).
2. **Transición Hero:** conectar portada de tarjeta y detalle mediante `Hero` con etiqueta única y estable.
3. **Transición entre pantallas:** personalizar al menos una transición de navegación o justificar una transición estándar. Mantener el retroceso.
4. **Intención y consistencia:** tiempos y curvas coherentes; no animar todo ni bloquear acciones.
5. **Accesibilidad y rendimiento:** comprobar fluidez, ausencia de saltos y controles disponibles; considerar movimiento reducido cuando sea posible.
6. **Documentación:** explicar qué comunica cada animación, duración, curva y decisión UX/UI. Guardar `docs/animacion-favorito.png`, `docs/hero-catalogo-detalle.png` y `docs/transicion-detalle.png` (capturas o video corto).
7. **Git y calidad:** mínimo 3 commits semánticos; ejecutar `flutter analyze` y probar catálogo, detalle y favoritos.

## Fundamentos UX/UI

- **Feedback:** confirma acciones como marcar favorito o expandir tarjeta.
- **Continuidad:** Hero ayuda a entender que la imagen es el mismo objeto en ambas pantallas.
- **Jerarquía:** dirige atención a cambios importantes sin competir con contenido.
- **Previsibilidad:** una misma acción produce respuesta consistente.
- **Control:** no impedir retroceder, tocar controles o leer.
- **Accesibilidad:** evitar destellos, desplazamientos bruscos y movimiento constante.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Animaciones implícitas** | Dos o más ligadas a estados reales, con tiempos y curvas coherentes. | Funcionales con ajustes mejorables. | Decorativas o sin respuesta clara. | No implementa. | **/ 1.0** |
| **2. Transición Hero** | Conecta tarjeta y detalle con tag único e imagen consistente. | Funciona con algún salto. | Tags duplicados o transición inestable. | No implementa. | **/ 1.0** |
| **3. Navegación** | Transición coherente y retorno funcional. | Funciona con detalles visuales mejorables. | Dificulta orientación o retorno. | Rompe navegación. | **/ 1.0** |
| **4. UX/UI y rendimiento** | Movimiento intencional, controles disponibles y scroll fluido. | Experiencia correcta con pendientes menores. | Animaciones excesivas o lentas. | Interfaz inutilizable. | **/ 1.0** |
| **5. Clean Code, pruebas y Git** | Código organizado, README y evidencias, ≥3 commits. | Documentación o commits incompletos. | Código repetido o decisiones sin justificar. | No entrega. | **/ 1.0** |

## Dinámica de clase

**Duración: 120 minutos. Modalidad:** análisis de referencias, demostración, laboratorio y evaluación entre pares.

1. **Observar antes de animar (10 min):** identificar momentos donde el movimiento aporta claridad.
2. **Animaciones implícitas (25 min):** estado anterior/nuevo, `duration`, `curve` y propiedades animables.
3. **Microinteracciones (25 min):** animar favorito, selección o expansión.
4. **Hero de tarjeta a detalle (25 min):** definir tag estable y conectar imagen.
5. **Transiciones y evaluación UX (25 min):** personalizar ruta, probar retorno y revisar movimiento excesivo.
6. **Evidencias y cierre (10 min):** análisis, commits y documentación.

## Fundamentos teóricos

### 1. Animación implícita

Interpola automáticamente entre un valor anterior y uno nuevo cuando cambia una propiedad.

```dart
AnimatedContainer(
  duration: const Duration(milliseconds: 250),
  curve: Curves.easeInOut,
  padding: EdgeInsets.all(seleccionada ? 20 : 12),
  decoration: BoxDecoration(
    color: seleccionada ? Colors.blue : Colors.grey.shade200,
    borderRadius: BorderRadius.circular(seleccionada ? 20 : 12),
  ),
  child: const Text('Película'),
)
```

Cuando `seleccionada` cambia y el widget se reconstruye, Flutter anima propiedades compatibles.

### 2. Widgets frecuentes

| Widget | Qué anima | Uso |
| --- | --- | --- |
| `AnimatedContainer` | Decoración, tamaño, padding y alineación | Tarjeta seleccionada |
| `AnimatedOpacity` | Opacidad | Aparición de metadatos |
| `AnimatedScale` | Escala | Feedback de selección |
| `AnimatedSwitcher` | Reemplazo de hijo | Cambiar icono favorito |
| `AnimatedAlign` | Alineación | Expandir contenido |
| `AnimatedPadding` | Espaciado | Revelar información |

```dart
AnimatedSwitcher(
  duration: const Duration(milliseconds: 200),
  child: esFavorita
      ? const Icon(Icons.favorite, key: ValueKey('activo'))
      : const Icon(Icons.favorite_border, key: ValueKey('inactivo')),
)
```

Las claves permiten identificar hijos diferentes y ejecutar la transición.

### 3. Duración y curvas

- `Curves.easeIn`: comienza suave y acelera.
- `Curves.easeOut`: comienza rápido y desacelera.
- `Curves.easeInOut`: suaviza inicio y final.
- `Curves.linear`: velocidad constante.

Una microinteracción puede iniciar entre 150 y 300 ms; una transición de pantalla puede requerir más. Son referencias, no reglas universales: prueba en dispositivo y evita esperas innecesarias.

### 4. Transición `Hero`

`Hero` conecta dos widgets de rutas distintas que comparten `tag`.

En la tarjeta:

```dart
Hero(
  tag: 'poster-${pelicula.id}',
  child: Image.network(
    pelicula.posterUrl ?? '',
    fit: BoxFit.cover,
  ),
)
```

En el detalle debe existir otro `Hero` con exactamente el mismo tag y elemento visual correspondiente.

- El tag debe ser único dentro de la ruta y usar ID estable.
- Ambas rutas deben estar en el mismo `Navigator`.
- Los elementos deben representar el mismo contenido.
- Evita tags duplicados.
- Considera placeholders y errores de imágenes remotas.

### 5. Transiciones entre rutas

`PageRouteBuilder` permite definir una transición:

```dart
PageRouteBuilder(
  pageBuilder: (context, animation, secondaryAnimation) =>
      DetalleScreen(pelicula: pelicula),
  transitionsBuilder: (context, animation, secondaryAnimation, child) {
    final curva = CurvedAnimation(
      parent: animation,
      curve: Curves.easeOutCubic,
    );
    return FadeTransition(
      opacity: curva,
      child: SlideTransition(
        position: Tween<Offset>(
          begin: const Offset(0.04, 0),
          end: Offset.zero,
        ).animate(curva),
        child: child,
      ),
    );
  },
)
```

La transición complementa la navegación, no la sustituye. El botón y gesto de regreso deben seguir funcionando.

### 6. Animación y rendimiento

Evita animaciones costosas en cada reconstrucción o animar listas completas sin necesidad. Comprueba el dispositivo real y revisa frames con DevTools.

## Guía paso a paso

1. Selecciona tres momentos del catálogo donde el movimiento aporte información.
2. Define estado, propiedad animada y significado para el usuario.
3. Implementa `AnimatedContainer` para favorito o selección.
4. Implementa `AnimatedSwitcher` o `AnimatedOpacity` para otro cambio.
5. Añade `Hero` a la portada de tarjeta y detalle.
6. Verifica que cada tag sea único y estable.
7. Implementa una transición de ruta moderada y conserva retorno.
8. Prueba imágenes lentas y fallidas.
9. Revisa scroll, contraste y disponibilidad de controles.
10. Documenta duración, curva, propósito y evidencias.

## Alternativas y retos opcionales

- Animación de entrada escalonada en lista corta.
- Transición compartida para un segundo elemento.
- Widget reutilizable `BotonFavoritoAnimado`.
- Comparar dos curvas con una prueba de usabilidad.
- Explorar `AnimationController` como extensión.

## Checklist y solución de errores

- [ ] Dos animaciones implícitas asociadas a cambios reales.
- [ ] `Hero` usa mismo tag en tarjeta y detalle.
- [ ] No hay tags duplicados en una ruta.
- [ ] Retorno y navegación funcionan.
- [ ] Duraciones y curvas justificadas.
- [ ] Movimiento no impide tocar ni leer.
- [ ] Se probaron imágenes cargando y con error.
- [ ] Evidencias y decisiones documentadas.

| Problema | Causa probable | Acción |
| --- | --- | --- |
| Multiple heroes share same tag | Tag duplicado | Usar ID único |
| Hero no se anima | Tags distintos o Navigator diferente | Verificar rutas y tags |
| Imagen salta | Tamaño o ajuste distinto | Mantener proporción y `fit` |
| Switcher no anima | Hijo conserva identidad | Asignar `Key` distinta |
| Animación no cambia | Estado no se actualiza | Revisar `setState` o Provider |
| Scroll entrecortado | Demasiados elementos animados | Reducir y medir con DevTools |

## Recursos y documentación

- [Flutter: Implicit animations](https://docs.flutter.dev/ui/animations/implicit-animations)
- [Flutter: Hero animations](https://docs.flutter.dev/ui/animations/hero-animations)
- [Flutter: Animation and motion](https://docs.flutter.dev/ui/animations)
- [API `AnimatedContainer`](https://api.flutter.dev/flutter/widgets/AnimatedContainer-class.html)
- [API `AnimatedSwitcher`](https://api.flutter.dev/flutter/widgets/AnimatedSwitcher-class.html)
- [API `PageRouteBuilder`](https://api.flutter.dev/flutter/widgets/PageRouteBuilder-class.html)

## Reflexión final

Una animación bien diseñada hace visible una relación, confirma una acción o ayuda a orientarse. Antes de agregar movimiento, pregúntate qué información comunica y si la interfaz sería menos clara sin él.
