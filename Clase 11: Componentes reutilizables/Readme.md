# Clase 11: Componentes Reutilizables, Composición y Arquitectura Limpia de Widgets

En esta clase se refactoriza la interfaz en widgets pequeños y reutilizables para mantener una experiencia coherente entre catálogo, búsqueda, favoritos y detalle. Se diseña una API clara para cada componente, separando presentación, datos y lógica.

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

Consolidar una arquitectura de interfaz modular y mantenible mediante **componentes reutilizables** que unifiquen la experiencia visual desde la lista hasta el detalle de cada película. Se profundiza en **composición frente a herencia**, diseño de **API pública clara y mínima** en widgets, **desacoplamiento de datos y estado**, **variantes configurables** y **reutilización responsable** sin caer en la sobre-ingeniería.

Desde los cuatro ejes del curso, la sesión articula **Clean Code** (extraer widgets cohesivos, evitar duplicación y separar presentación de lógica/estado), **UX/UI** (consistencia visual entre vistas, jerarquía tipográfica, estados de interacción y accesibilidad uniforme), **Desarrollo con Flutter** (composición con parámetros tipados, callbacks y `Theme.of(context)`) y **Evaluación de app** (detección de *code smells* de UI, pruebas de componentes y auditoría de reutilización).

### Cambio pedagógico

Relaciona los componentes Flutter con variantes y propiedades documentadas en Figma. Además de tarjetas de películas, puede construirse una biblioteca pequeña para el juego social: tarjeta de actividad, indicador de ronda, marcador y estado vacío. Cada componente debe incluir propósito, variantes, parámetros, uso y prueba.

### Ejercicio asignado: Biblioteca de componentes para finanzas personales

Esta clase empieza desde cero con `flutter create componentes_finanzas`. Crea componentes para movimiento, saldo, categoría y estado vacío; documenta variantes, parámetros y pruebas. No continúes el explorador de recetas.

> **Requisito técnico:** Flutter 3.35 o superior (Dart 3.x) y paquete `provider` configurado desde la Clase 09.

## Tarea

### De la Lista al Detalle

Crea desde cero un proyecto llamado `componentes_finanzas`. Construye una biblioteca independiente de componentes reutilizables para movimientos, saldo, categorías y estados vacíos.

### Requisitos obligatorios del entregable

1. **Catálogo de componentes reutilizables (`lib/widgets/`):** Diseñar y utilizar al menos **3 componentes reutilizables cohesivos** (por ejemplo, `TarjetaPelicula` con variantes o modos compactos/detallados, `InsigniaCalificacion` o `MetadatosPelicula`, y `EstadoVacioCatalogo`), además de conservar/refinar `BotonFavorito` y `ControlVotos`.

2. **API limpia y desacoplada:** Cada widget reutilizable debe recibir únicamente los datos o `Pelicula` y *callbacks* necesarios (sin lógica de negocio ni acceso directo a `rootBundle` o `jsonDecode`), apoyándose en el tema (`Theme.of(context)`) y en los proveedores solo cuando corresponda.

3. **Consistencia en el flujo de lista a detalle:** Utilizar los mismos componentes clave en la lista principal, la búsqueda/filtros, la pantalla de favoritas y la cabecera/resumen de detalle, verificando que los toques y acciones respondan de forma homogénea.

4. **Auditoría de reutilización y UX/UI:** Documentar en el `README.md` del proyecto un **catálogo de componentes** (propósito, parámetros de entrada, dónde se usa), una **evaluación de cuándo NO extraer un widget** (anti-patrones y fragmentación excesiva) y un **análisis UX/UI** de coherencia y accesibilidad.

5. **Verificación de calidad (`flutter analyze` y pruebas):** Ejecutar `flutter analyze` sin errores ni advertencias críticas, e incluir al menos una prueba de widget o de lógica asociada a los componentes.

6. **Git y evidencias:** Mínimo **3 commits semánticos**, repositorio limpio (sin `build/` ni `.dart_tool/`) y capturas en `docs/`: `componentes-catalogo.png`, `componente-detalle.png` y `estado-vacio-reutilizable.png`.

> **Alcance de la sesión:** En esta clase se perfecciona la modularidad, composición y reutilización de la UI sobre el flujo de lista a detalle. La integración con servicios asíncronos remotos y manejo de estados de carga/error en red corresponde a la **Clase 12**, y la persistencia local a la **Clase 13**.

## Fundamentos UX/UI

La reutilización debe mejorar la experiencia y no solo reducir líneas de código:

- **Consistencia:** componentes compartidos mantienen el mismo lenguaje visual e interacción en catálogo, búsqueda, favoritas y detalle.
- **Accesibilidad uniforme:** etiquetas, áreas táctiles, estados seleccionados y mensajes deben comportarse igual donde se reutilice el componente.
- **API clara:** ofrece únicamente los datos, variantes y callbacks necesarios para que el componente sea fácil de integrar.
- **Responsabilidad única:** un widget presenta información y emite acciones; la lógica de negocio y la carga de datos permanecen fuera de él.
- **Reutilización responsable:** extrae componentes cuando comparten estructura o comportamiento real, evitando fragmentar la interfaz sin beneficio.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **1. Diseño de componentes y Clean Code** | Widgets reutilizables en `lib/widgets/` con API clara, parámetros nulos/opcionales sensatos, sin duplicación en pantallas y `flutter analyze` limpio. | Extrae componentes, pero persisten bloques duplicados o constructores con demasiados parámetros confusos. | Mantiene métodos `_construir...` gigantescos dentro de las pantallas o mezcla lógica de datos en widgets. | No crea componentes reutilizables. | **/ 1.0** | 
| **2. Composición y flujo lista-detalle** | Integra los componentes de forma coherente en lista, búsqueda, favoritas y detalle; navegación y acciones funcionan sin fisuras. | Integra componentes en la lista principal, pero deja vistas secundarias sin actualizar o con inconsistencias. | Rompe la navegación al detalle o duplica comportamiento distinto entre pantallas. | La app no compila o falla al navegar. | **/ 1.0** | 
| **3. UX/UI y accesibilidad** | Aplica `Theme.of(context)` y espaciados del sistema, mantiene contraste y áreas táctiles $\ge 48\text{ dp}$, y unifica estados vacíos y acciones. | Aplica tema y retroalimentación básica, pero omite algún detalle de accesibilidad o deja estados vacíos dispares. | Presenta desbordamientos, bajo contraste o controles difíciles de operar. | Ignora criterios de UX/UI. | **/ 1.0** | 
| **4. Criterio de evaluación y anti-patrones** | Documenta claramente cuándo reutilizar vs. cuándo no extraer, justificando decisiones con criterio técnico y de producto. | Incluye tabla o notas básicas sobre reutilización sin profundizar en trade-offs. | Abusa de extraer widgets diminutos sin propósito o justifica mal las decisiones. | No documenta criterios de evaluación. | **/ 1.0** | 
| **5. Git, pruebas y evidencias** | $\ge 3$ commits semánticos, 3 capturas en `docs/`, documentación completa en el `README.md` y prueba ejecutada (`flutter test`). | Commits genéricos o falta una evidencia/prueba. | Subida manual sin historial Git, incluye `build/` o repositorio privado. | No entrega enlace. | **/ 1.0** | 

## Dinámica de clase

### "El Mapa de tu App"

* **Duración sugerida:** 120 minutos

* **Modalidad:** Demostración guiada + refactorización en vivo + code review por parejas en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento — Detectar duplicación en el mapa de la app (15 min)**

   * Revisión visual de las pantallas actuales: identificar bloques repetidos (insignias de calificación, estados vacíos, tarjetas) y trazar en **el mapa de la app** qué componentes pueden compartirse entre lista, búsqueda, favoritas y detalle.

2. **Bloque 2: Composición en Flutter y diseño de API de widgets (25 min)**

   * Principio de composición (*favor composition over inheritance*), parámetros requeridos vs. opcionales, *callbacks* tipados y responsabilidad única de cada widget.

3. **Bloque 3: Laboratorio guiado — `InsigniaCalificacion` y `EstadoVacioCatalogo` (30 min)**

   * Construcción de dos componentes pequeños y altamente reutilizables, cuidando tema, semántica y acciones de recuperación.

4. **Bloque 4: Reto práctico — `TarjetaPelicula` y unificación con `DetalleScreen` (30 min)**

   * *Checkpoint en aula:* usar el mismo componente o bloques compartidos en catálogo, búsqueda y detalle, comprobando que un cambio visual o de acción se propaga limpiamente.

5. **Bloque 5: Code review por parejas — ¿Cuándo NO extraer un widget? (15 min)**

   * Auditoría cruzada entre compañeros para detectar widgets sobre-parametrizados o micro-widgets artificiales que dificultan la lectura.

6. **Bloque 6: Pruebas, análisis estático, Git y cierre (5 min)**

   * Ejecución de `flutter analyze` y `flutter test`, registro de commits semánticos y revisión del checklist.

## Fundamentos teóricos

### 1. Pensar en componentes y composición

En Flutter, **todo es un widget** y la reutilización natural ocurre mediante **composición**: ensamblar widgets pequeños y especializados dentro de contenedores más amplios en lugar de crear jerarquías rígidas por herencia.

Un buen componente reutilizable tiene:

* **Responsabilidad única:** Hace una cosa bien (mostrar una calificación, representar un estado vacío, presentar una tarjeta) y delega las decisiones de navegación o estado superior mediante *callbacks*.

* **API explícita y predecible:** Sus parámetros (`required` para lo indispensable, opcionales con valores por defecto sensatos para variantes) dejan claro cómo usarlo sin leer su implementación interna.

* **Independencia del contexto externo innecesario:** Lee estilos desde `Theme.of(context)` y evita acoplarse a rutas fijas o fuentes de datos concretas cuando puede recibir `onTap` o datos tipados.

### 2. Anatomía de un widget reutilizable bien diseñado

```
import 'package:flutter/material.dart';
import '../theme/espaciado.dart';

class InsigniaCalificacion extends StatelessWidget {
  final double calificacion;
  final bool compacta;

  const InsigniaCalificacion({
    super.key,
    required this.calificacion,
    this.compacta = false,
  });

  @override
  Widget build(BuildContext context) {
    final tema = Theme.of(context);
    final colores = tema.colorScheme;
    final textos = tema.textTheme;
    final textoNota = calificacion.toStringAsFixed(1);

    return Semantics(
      label: 'Calificación $textoNota de 10',
      child: Container(
        padding: EdgeInsets.symmetric(
          horizontal: compacta ? Espacio.xs : Espacio.s,
          vertical: Espacio.xs,
        ),
        decoration: BoxDecoration(
          color: colores.secondaryContainer,
          borderRadius: BorderRadius.circular(8),
        ),
        child: Row(
          mainAxisSize: MainAxisSize.min,
          children: [
            Icon(
              Icons.star_rounded,
              size: compacta ? 14 : 18,
              color: colores.tertiary,
            ),
            const SizedBox(width: Espacio.xs),
            Text(
              textoNota,
              style: (compacta ? textos.labelSmall : textos.labelLarge)?.copyWith(
                color: colores.onSecondaryContainer,
                fontWeight: FontWeight.w600,
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

### 3. ¿Cuándo SÍ y cuándo NO extraer un componente?

La reutilización mal aplicada también degrada el código. Evaluar cada extracción desde **Clean Code** y **Evaluación de app** evita dos extremos:

| Situación | Decisión recomendada | Riesgo si se hace mal | 
| ----- | ----- | ----- | 
| Un bloque visual aparece en **2 o más lugares** con estructura similar | **Extraer widget** en `lib/widgets/` con parámetros claros | Mantener copias desincronizadas al cambiar diseño o accesibilidad | 
| Un sub-bloque es largo o complejo dentro de una pantalla grande | **Extraer widget privado o de módulo** para aclarar `build()` | Métodos `build()` de cientos de líneas difíciles de leer | 
| Un bloque aparece **una sola vez** y es trivial (ej. un `Text` simple) | **No extraer**; mantenerlo directo en su contexto | Fragmentar el proyecto en decenas de archivos diminutos sin valor | 
| Un widget necesita **demasiados booleanos/modos** para comportarse distinto | **Dividir o componer** en lugar de crear un "mega-widget" con 12 flags | Constructor confuso y lógica condicional ramificada (`if/else` por todas partes) | 

### 4. Conexión con UX/UI y evaluación de calidad

* **Coherencia visual y confianza:** Cuando las tarjetas, etiquetas y estados vacíos comparten el mismo lenguaje visual y de interacción, el usuario aprende el patrón una sola vez y lo reconoce en toda la app (inicio, búsqueda, favoritas y detalle).

* **Accesibilidad centralizada:** Corregir una etiqueta semántica, un tamaño de ícono o un contraste dentro de un widget reutilizable mejora **simultáneamente** todas las pantallas donde ese componente se renderiza.

* **Evaluación y mantenibilidad:** Los componentes puros (que dependen de sus parámetros y del tema) son más fáciles de inspeccionar en *code review* y de probar de forma aislada con `testWidgets`.

## Guía paso a paso

### Paso 1: Preparar el proyecto base

Crea desde cero el proyecto asignado. No copies carpetas ni código de clases anteriores.

```
flutter create componentes_finanzas
cd componentes_finanzas
flutter pub get
git init
git add .
git commit -m "chore: iniciar proyecto desde base de clase 10"
```

### Paso 2: Auditar duplicaciones en el proyecto actual

Revisa `lib/screens/` y `lib/widgets/` del proyecto base y anota:

1. Qué elementos visuales se repiten o se construyen con estructuras parecidas en distintas pantallas.
2. Qué lógicas de navegación o acciones se repiten en `onTap` o `onPressed`.
3. Qué estados vacíos existen y si todos ofrecen una acción clara al usuario.

### Paso 3: Crear `EstadoVacioCatalogo` (`lib/widgets/estado_vacio_catalogo.dart`)

Unifica los distintos estados vacíos (sin favoritas, sin resultados de búsqueda o catálogo vacío) en un componente reutilizable y accesible:

```
import 'package:flutter/material.dart';
import '../theme/espaciado.dart';

class EstadoVacioCatalogo extends StatelessWidget {
  final IconData icono;
  final String titulo;
  final String mensaje;
  final String? etiquetaAccion;
  final VoidCallback? onAccion;

  const EstadoVacioCatalogo({
    super.key,
    required this.icono,
    required this.titulo,
    required this.mensaje,
    this.etiquetaAccion,
    this.onAccion,
  });

  @override
  Widget build(BuildContext context) {
    final tema = Theme.of(context);
    final colores = tema.colorScheme;
    final textos = tema.textTheme;

    return Center(
      child: Padding(
        padding: const EdgeInsets.symmetric(
          horizontal: Espacio.l,
          vertical: Espacio.xl,
        ),
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 420),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Icon(
                icono,
                size: 64,
                color: colores.primary,
              ),
              const SizedBox(height: Espacio.m),
              Text(
                titulo,
                textAlign: TextAlign.center,
                style: textos.titleMedium,
              ),
              const SizedBox(height: Espacio.xs),
              Text(
                mensaje,
                textAlign: TextAlign.center,
                style: textos.bodyMedium?.copyWith(
                  color: colores.onSurfaceVariant,
                ),
              ),
              if (etiquetaAccion != null && onAccion != null) ...[
                const SizedBox(height: Espacio.m),
                OutlinedButton(
                  onPressed: onAccion,
                  child: Text(etiquetaAccion!),
                ),
              ],
            ],
          ),
        ),
      ),
    );
  }
}
```

### Paso 4: Crear `InsigniaCalificacion` y `TarjetaPelicula` (`lib/widgets/`)

Crea `lib/widgets/insignia_calificacion.dart` (usando el diseño de los fundamentos teóricos) y `lib/widgets/tarjeta_pelicula.dart` para representar una película de forma consistente, delegando la acción de abrir el detalle y componiendo `BotonFavorito`, `ControlVotos` e `InsigniaCalificacion`:

```
import 'package:flutter/material.dart';
import '../models/pelicula.dart';
import '../theme/espaciado.dart';
import 'boton_favorito.dart';
import 'control_votos.dart';
import 'insignia_calificacion.dart';

class TarjetaPelicula extends StatelessWidget {
  final Pelicula pelicula;
  final VoidCallback onTap;
  final bool mostrarControlesVotos;

  const TarjetaPelicula({
    super.key,
    required this.pelicula,
    required this.onTap,
    this.mostrarControlesVotos = true,
  });

  @override
  Widget build(BuildContext context) {
    final tema = Theme.of(context);
    final textos = tema.textTheme;

    return Card(
      clipBehavior: Clip.antiAlias,
      child: InkWell(
        onTap: onTap,
        child: Padding(
          padding: const EdgeInsets.all(Espacio.m),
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
                  const SizedBox(width: Espacio.m),
                  Expanded(
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        Row(
                          crossAxisAlignment: CrossAxisAlignment.start,
                          children: [
                            Expanded(
                              child: Text(
                                pelicula.titulo,
                                maxLines: 2,
                                overflow: TextOverflow.ellipsis,
                                style: textos.titleMedium,
                              ),
                            ),
                            const SizedBox(width: Espacio.xs),
                            InsigniaCalificacion(
                              calificacion: pelicula.calificacion,
                              compacta: true,
                            ),
                          ],
                        ),
                        const SizedBox(height: Espacio.xs),
                        Text(
                          '${pelicula.genero} · ${pelicula.anio}',
                          maxLines: 1,
                          overflow: TextOverflow.ellipsis,
                          style: textos.bodySmall,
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
                  BotonFavorito(pelicula: pelicula),
                  const Spacer(),
                  if (mostrarControlesVotos) ControlVotos(pelicula: pelicula),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

Registra los nuevos componentes en Git:

```
git add .
git commit -m "feat: crear widgets reutilizables EstadoVacioCatalogo, InsigniaCalificacion y TarjetaPelicula"
```

### Paso 5: Integrar los componentes en las pantallas y en el flujo de detalle

Actualiza tus pantallas para consumir los componentes reutilizables en lugar de repetir estructuras:

1. **En `HomeScreen`:** Usa `TarjetaPelicula` en la vista detallada y `EstadoVacioCatalogo` cuando no haya películas para mostrar (tanto por filtro de favoritas como por búsqueda sin coincidencias).
2. **En `DetalleScreen`:** Reutiliza `InsigniaCalificacion` junto a los metadatos de la película y mantén `BotonFavorito` y `ControlVotos` sincronizados con los proveedores.
3. **En `FavoritosScreen` y `ResultadosScreen`:** Usa `EstadoVacioCatalogo` para estados vacíos y `TarjetaPelicula` (o filas consistentes con `BotonFavorito` y `abrirDetalle`) para navegar al detalle.

Registra la integración en Git:

```
git add .
git commit -m "refactor: aplicar componentes reutilizables en catalogo, detalle y estados vacios"
```

### Paso 6: Agregar una prueba de widget y ejecutar `flutter analyze`

Crea `test/estado_vacio_catalogo_test.dart` para verificar el comportamiento del componente reutilizable y su acción:

```
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:clase11_flutter/widgets/estado_vacio_catalogo.dart';

void main() {
  testWidgets('muestra título, mensaje y dispara callback al pulsar acción', (tester) async {
    var accionPulsada = false;

    await tester.pumpWidget(
      MaterialApp(
        home: Scaffold(
          body: EstadoVacioCatalogo(
            icono: Icons.search_off,
            titulo: 'Sin resultados',
            mensaje: 'Intenta con otro término de búsqueda.',
            etiquetaAccion: 'Limpiar búsqueda',
            onAccion: () => accionPulsada = true,
          ),
        ),
      ),
    );

    expect(find.text('Sin resultados'), findsOneWidget);
    expect(find.text('Intenta con otro término de búsqueda.'), findsOneWidget);

    await tester.tap(find.text('Limpiar búsqueda'));
    await tester.pump();

    expect(accionPulsada, isTrue);
  });
}
```

Ejecuta las verificaciones:

```
flutter analyze
flutter test
```

### Paso 7: Documentar evidencias y subir a GitHub

Guarda las capturas `docs/componentes-catalogo.png`, `docs/componente-detalle.png` y `docs/estado-vacio-reutilizable.png`, y añade al `README.md` de tu repositorio las secciones de auditoría:

```
### Catálogo de componentes reutilizables
| Componente | Responsabilidad | Parámetros clave | Pantallas donde se usa |
| :--- | :--- | :--- | :--- |
| `TarjetaPelicula` | Presentar tarjeta de película y acción al detalle | `pelicula`, `onTap`, `mostrarControlesVotos` | Inicio, búsqueda/catálogo |
| `InsigniaCalificacion` | Mostrar calificación numérica con semántica | `calificacion`, `compacta` | Tarjeta, detalle |
| `EstadoVacioCatalogo` | Comunicar ausencia de datos y ofrecer salida | `icono`, `titulo`, `mensaje`, `etiquetaAccion`, `onAccion` | Inicio, favoritas, búsqueda |

### Cuándo NO extraer un widget
- ...

### Evaluación UX/UI y accesibilidad
- ...
```

```
git add .
git commit -m "docs: documentar catalogo de componentes, pruebas y capturas de clase 11"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

## Alternativas y retos opcionales

### Ejemplo de referencia

En **CineMóvil**, la reutilización bien pensada permite que la lista principal, la búsqueda y la pantalla de detalle compartan piezas como `InsigniaCalificacion`, `BotonFavorito` y `ControlVotos`, mientras `EstadoVacioCatalogo` ofrece una experiencia uniforme ante filtros sin resultados o listas vacías.

### Otras alternativas técnicas

1. **Widgets de presentación puros + *builders* o *slots*:** Pasar un `Widget? trailing` o `Widget? accionExtra` en lugar de multiplicar parámetros booleanos cuando una ranura admite distintos controles.

2. **Temas personalizados y `ThemeExtension<T>`:** Encapsular tokens de diseño propios del dominio (colores o estilos semánticos adicionales) dentro del `ThemeData` de la aplicación.

3. **Pruebas doradas (*Golden tests*):** Verificar visualmente componentes críticos frente a capturas de referencia para detectar cambios involuntarios de diseño.

### Retos opcionales

1. **Variante compacta configurable en `TarjetaPelicula`:** Añade soporte limpio para un modo compacto o reutiliza la misma cabecera de metadata entre lista y detalle sin duplicar estilos.

2. **Prueba de widget para `InsigniaCalificacion`:** Verifica en `test/` que el formato con un decimal y la etiqueta semántica de accesibilidad se rendericen correctamente.

3. **Auditoría de sobre-ingeniería:** Identifica un widget de tu proyecto que tenga demasiados parámetros opcionales y simplifica su diseño.

## Checklist y solución de errores

### Checklist antes de entregar

* \[ \] Existen al menos 3 componentes reutilizables cohesivos en `lib/widgets/` y se usan en el flujo de lista a detalle.

* \[ \] Los widgets reutilizables delegan lógica de negocio/navegación mediante parámetros o *callbacks* y usan `Theme.of(context)`.

* \[ \] Se incluye al menos una prueba de widget (`flutter test`) y `flutter analyze` pasa sin errores.

* \[ \] El `README.md` documenta el catálogo de componentes, cuándo NO extraer un widget y el análisis UX/UI.

* \[ \] El repositorio contiene las 3 capturas en `docs/` y al menos 3 commits semánticos.

### Errores frecuentes

* **El widget reutilizable depende de una ruta o proveedor fijo y no sirve en otra pantalla:** Pasa *callbacks* (`VoidCallback` / `ValueChanged<T>`) o datos por parámetro en lugar de acoplarlo a un único flujo.

* **Exceso de parámetros booleanos (`mostrarX`, `ocultarY`, `usarZ`):** Señal de que el widget intenta hacer demasiadas cosas distintas; considera dividir responsabilidades o usar composición.

* **`RenderFlex overflow` al insertar `InsigniaCalificacion` junto al título:** Envuelve el título en `Expanded` o `Flexible` dentro del `Row` para que el texto trunque limpiamente (`TextOverflow.ellipsis`).

* **La prueba de widget falla por falta de `Material` o `Directionality`:** Envuelve el widget bajo prueba en `MaterialApp` + `Scaffold` dentro de `testWidgets`.

## Recursos y documentación

- [Flutter: composición de widgets](https://docs.flutter.dev/ui)
- [API de `Widget`](https://api.flutter.dev/flutter/widgets/Widget-class.html)
- [Flutter: pruebas de widgets](https://docs.flutter.dev/cookbook/testing/widget/introduction)
- [Material Design: accesibilidad](https://m3.material.io/foundations/accessible-design/overview)
- Registra el propósito, parámetros y pantallas donde se usa cada componente reutilizable.

## Ejemplos en la industria

- **Design systems:** equipos grandes publican botones, campos y tarjetas compartidos para sostener consistencia en múltiples flujos.
- **Aplicaciones de comercio:** las tarjetas de producto reutilizan imagen, precio, metadatos y acciones en resultados, favoritos y recomendaciones.
- **Plataformas de contenido:** componentes de carátula y metadatos permiten mantener patrones visuales iguales en listas, búsquedas y detalles.

## Reflexión final

- ¿Qué componente extrajiste porque tenía una responsabilidad y patrón de uso compartidos?
- ¿Qué fragmento decidiste dejar en la pantalla para evitar una abstracción innecesaria?
- ¿Cómo comprobarías que un cambio en el componente no perjudica la accesibilidad de todos sus usos?