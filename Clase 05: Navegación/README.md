# Clase 05: Navegación, Rutas, Paso de Datos y Detalle de Película

En esta clase la app pasa de una sola vista a varias pantallas conectadas. Se practican rutas, navegación de ida y vuelta, envío de datos entre pantallas y la construcción adaptable del detalle de una película.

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

Convertir una app de una sola pantalla en una app con **varias pantallas conectadas**. Se trabajan `Navigator` (apilar y desapilar), `MaterialPageRoute`, las **rutas con nombre** del parámetro `routes` de `MaterialApp`, el **envío y la devolución de datos** entre pantallas y, como introducción, el paquete **`go_router`**.

Al finalizar, al tocar una película del catálogo se abre su **detalle**, y desde allí se puede volver.

### Secuencia de la clase

1. **Problema UX:** describir qué tarea debe completar el usuario y qué decisiones toma al navegar.
2. **Concepto técnico:** definir rutas, paso de datos, profundidad y retorno.
3. **Laboratorio:** dibujar el user flow y implementarlo con `Navigator` y rutas con nombre.
4. **Validación:** recorrer el flujo completo y verificar orientación, datos faltantes y regreso sin pantallas duplicadas.

### Ejercicio asignado: Guía turística de la ciudad

Esta clase empieza desde cero con `flutter create guia_turistica`. Implementa inicio, detalle y un destino adicional; usa objetos turísticos reales o ficticios documentados. No continúes el catálogo de cursos.

### Arquitectura de información y flujo

Antes de escribir rutas, diseña:

- el objetivo principal del usuario;
- navegación principal (inicio, exploración y detalle);
- navegación secundaria (acerca de, ayuda o filtros);
- profundidad de pantallas y regreso;
- estados de ruta válida, ruta desconocida y datos ausentes.

El User Flow y el diagrama de navegación deben existir en Figma o como archivo/documento antes de implementar `Navigator`.

> **Requisito de versión:** Flutter 3.35 o superior.

---

## Tarea

### De la Lista al Detalle

Crea desde cero un proyecto llamado `guia_turistica`. Implementa inicio, detalle y otra pantalla propia sin continuar el catálogo de cursos.

### Requisitos obligatorios del entregable

1. **User Flow en Figma:** Dibujar el recorrido desde inicio hasta detalle, retorno y al menos un destino secundario.
2. **Arquitectura de información:** Diferenciar navegación principal y secundaria y justificar la profundidad de la estructura.
3. **Navegación base:** Mantener `Navigator`, `routes` o `MaterialPageRoute` y paso de parámetros tipado y validado.
4. **Estados de navegación:** Manejar dato correcto, dato inválido o ausente y ruta desconocida.
5. **Retorno y continuidad:** Recuperar información al volver y evitar duplicar pantallas en la pila.
6. **Ampliación opcional:** `go_router` puede usarse como alternativa documentada, pero no sustituye la comprensión de rutas y retorno.

7. **Pantallas separadas:** Mínimo 3 pantallas: inicio, detalle y una adicional.
8. **Rutas con nombre:** Declarar `routes` en `MaterialApp` y constantes de ruta en cada pantalla.
9. **Paso de datos:** Abrir el detalle del destino seleccionado y mostrar una pantalla segura si falta o es inválido el dato.
10. **Regreso con respuesta:** Volver al inicio y devolver un mensaje visible mediante `SnackBar`.
11. **Detalle adaptable:** Mantener tema y adaptación sin desbordamientos en teléfono ni tableta.
6. **Git y evidencias:** Mínimo **3 commits descriptivos**, sin `build/` ni `.dart_tool/`. En `docs/`: `inicio.png`, `detalle.png` y `detalle-tableta.png`. En el `README.md` del proyecto, un diagrama de las rutas.

> **Alcance:** el mensaje "Me interesa" no se guarda. El estado se trabaja en la Clase 08 y las animaciones de transición (`Hero`) en la Clase 15. `go_router` es **opcional** en esta entrega.

**Entregable final:** una guía turística desde cero con arquitectura de información, User Flow en Figma y un flujo navegable implementado en Flutter, incluyendo retorno y estados seguros de parámetros.

---

## Fundamentos UX/UI

- **Orientación:** la persona debe saber dónde está y cómo volver; títulos, flecha de regreso y rutas deben ser predecibles.
- **Continuidad:** el detalle debe corresponder al elemento que se seleccionó, y el regreso debe conservar el contexto de la lista.
- **Feedback:** confirma acciones importantes con una respuesta visible, como el `SnackBar` después de volver.
- **Prevención de errores:** valida argumentos de navegación y presenta un estado de error comprensible en vez de cerrar la app.
- **Accesibilidad:** ofrece más de una forma familiar de regresar (barra, botón principal o gesto del sistema) sin duplicar pantallas en la pila.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Pantallas y rutas** | 3 pantallas en archivos propios, rutas declaradas en `routes` con constantes. | Rutas escritas como texto repetido, o solo 2 pantallas. | Todo en un mismo archivo o sin rutas con nombre. | No hay navegación. | **/ 1.0** |
| **2. Paso de datos** | Cada tarjeta y "Ver ahora" abren la película correcta; el argumento se valida. | Funciona, pero usa `!` o conversiones sin comprobar. | El detalle muestra siempre la misma película o datos escritos a mano. | No hay detalle. | **/ 1.0** |
| **3. Flujo de regreso** | Se vuelve con la flecha, con el gesto del sistema y con el botón principal, que devuelve el mensaje. Sin pantallas duplicadas en la pila. | Regresa, pero no devuelve el mensaje. | Para "volver" se apila otra vez la pantalla de inicio. | No se puede regresar. | **/ 1.0** |
| **4. Detalle adaptable y con tema** | Usa rejilla, espaciado y tema; correcto en ambos modos y tamaños. | Algún valor escrito a mano o diseño muy estirado en tableta. | Desbordamientos visibles. | La app no compila. | **/ 1.0** |
| **5. Git y evidencias** | Repositorio limpio, mínimo 3 commits semánticos, capturas y diagrama de rutas. | Commits genéricos o falta una evidencia. | Archivos subidos desde la web, incluye `build/` o es privado. | No entrega enlace. | **/ 1.0** |

---

## Dinámica de clase

### "El Mapa de tu App"

* **Duración sugerida:** 120 minutos
* **Modalidad:** Demostración guiada + práctica paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento, dibujar el flujo (15 min)**
   * Cada estudiante dibuja las pantallas de una app que usa y las flechas entre ellas.
2. **Bloque 2: La pila de navegación, `push` y `pop` (25 min)**
3. **Bloque 3: Laboratorio guiado, rutas con nombre y argumentos (30 min)**
4. **Bloque 4: Reto práctico, pantalla de detalle adaptable (25 min)**
   * *Checkpoint en aula:* abrir tres películas distintas y volver de cada una.
5. **Bloque 5: Demostración de `go_router` (15 min)**
6. **Bloque 6: Git, documentación y cierre (10 min)**

---

## Fundamentos teóricos

### La navegación es una pila

Cada pantalla es una **ruta** y `Navigator` las guarda en una **pila**: la que está arriba es la que se ve.

```text
push →  │ Detalle │  ← visible
        │ Inicio  │
        └─────────┘
pop  →  │ Inicio  │  ← visible (Detalle se destruye)
        └─────────┘
```

| Método | Qué hace | Ejemplo de uso |
| :--- | :--- | :--- |
| `push` / `pushNamed` | Apila una pantalla | Abrir un detalle |
| `pop` | Quita la pantalla actual | Volver |
| `pushReplacementNamed` | Cambia la actual por otra | De un inicio de sesión al inicio |
| `pushNamedAndRemoveUntil` | Apila y elimina las anteriores | Cerrar sesión |

> **Para volver se usa `pop`, no `push`.** Hacer `push` del inicio crea una copia más en la pila.

El `AppBar` muestra la flecha de regreso automáticamente cuando hay una pantalla debajo.

---

### Tres formas de navegar

| Forma | Cómo se ve | Cuándo usarla |
| :--- | :--- | :--- |
| **Anónima** | `Navigator.push(context, MaterialPageRoute(...))` | Apps pequeñas; datos por constructor |
| **Con nombre** | `Navigator.pushNamed(context, '/detalle')` | Para aprender a organizar rutas en un solo lugar |
| **Declarativa (`go_router`)** | `context.go('/pelicula/3')` | Apps con enlaces profundos, web o flujos complejos |

> **Importante:** la [documentación de Flutter](https://docs.flutter.dev/ui/navigation) **no recomienda las rutas con nombre para la mayoría de apps**, porque su manejo de enlaces profundos no se puede personalizar. En esta clase se estudian porque muestran con claridad la idea de ruta y aparecen en mucho código existente. Para un proyecto nuevo, considera `MaterialPageRoute` o `go_router`.

---

### Enviar y recibir datos

| Dirección | Con `Navigator` |
| :--- | :--- |
| Ida, por constructor | `DetalleScreen(pelicula: p)` |
| Ida, con ruta con nombre | `pushNamed(context, ruta, arguments: p)` |
| Lectura | `ModalRoute.of(context)?.settings.arguments` |
| Vuelta | `Navigator.pop(context, resultado)` |

`arguments` es de tipo `Object?`: hay que **comprobar** lo que llega.

```dart
final argumento = ModalRoute.of(context)?.settings.arguments;
if (argumento is! Pelicula) {
  return const NoEncontradaScreen();
}
// aquí Dart ya sabe que argumento es una Pelicula
```

---

### Esperar una respuesta

`push` devuelve un `Future`: un resultado que llegará **después**, cuando la pantalla se cierre. Con `async` y `await` se espera (se profundiza en la Clase 07).

Después de un `await`, comprueba `context.mounted` antes de usar `context`: la pantalla pudo haber desaparecido.

---

## Guía paso a paso

### Paso 1: Preparar el proyecto

Crea desde cero el proyecto asignado. No copies ni continúes el proyecto de la Clase 04.

```bash
cd clase05_flutter
flutter pub get
flutter run
git init
git add .
git commit -m "chore: copiar base de la clase 04"
```

### Paso 2: Calentamiento, `push` y `pop`

En `home_screen.dart`, cambia **temporalmente** el `onPressed` del botón "Ver ahora":

```dart
onPressed: () {
  Navigator.push(
    context,
    MaterialPageRoute(
      builder: (context) => Scaffold(
        appBar: AppBar(title: Text(pelicula.titulo)),
        body: Center(
          child: OutlinedButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('Volver'),
          ),
        ),
      ),
    ),
  );
},
```

Observa la flecha del `AppBar` y el gesto de regreso del sistema.

### Paso 3: Pantallas de apoyo

**`lib/screens/no_encontrada_screen.dart`**

```dart
import 'package:flutter/material.dart';

class NoEncontradaScreen extends StatelessWidget {
  const NoEncontradaScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Ups')),
      body: const Center(child: Text('No encontramos lo que buscas.')),
    );
  }
}
```

**`lib/screens/acerca_screen.dart`**

```dart
import 'package:flutter/material.dart';
import '../theme/espaciado.dart';

class AcercaScreen extends StatelessWidget {
  static const String ruta = '/acerca';

  const AcercaScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Acerca de')),
      body: const Padding(
        padding: EdgeInsets.all(Espacio.m),
        child: Text('CineMóvil: catálogo de películas hecho con Flutter.'),
      ),
    );
  }
}
```

### Paso 4: Pantalla de detalle

**`lib/screens/detalle_screen.dart`**

```dart
import 'package:flutter/material.dart';
import '../layout/rejilla.dart';
import '../models/pelicula.dart';
import '../theme/espaciado.dart';
import 'no_encontrada_screen.dart';

class DetalleScreen extends StatelessWidget {
  static const String ruta = '/detalle';

  /// Opcional: si no llega por constructor, se lee de los argumentos.
  final Pelicula? pelicula;

  const DetalleScreen({super.key, this.pelicula});

  @override
  Widget build(BuildContext context) {
    final dato = pelicula ?? ModalRoute.of(context)?.settings.arguments;
    if (dato is! Pelicula) {
      return const NoEncontradaScreen();
    }

    return Scaffold(
      appBar: AppBar(title: Text(dato.titulo)),
      body: SafeArea(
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
                    child: _construirContenido(context, rejilla, dato),
                  ),
                );
              },
            ),
          ),
        ),
      ),
    );
  }

  // Expandida: póster (4 columnas) e información (8). Resto: en columna.
  Widget _construirContenido(
    BuildContext context,
    Rejilla rejilla,
    Pelicula p,
  ) {
    if (rejilla.clase == ClaseVentana.expandida) {
      return Row(
        crossAxisAlignment: CrossAxisAlignment.start,
        spacing: rejilla.medianil,
        children: [
          SizedBox(
            width: rejilla.ancho(4),
            child: AspectRatio(aspectRatio: 2 / 3, child: _poster(p)),
          ),
          Expanded(child: _informacion(context, p)),
        ],
      );
    }

    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        SizedBox(
          width: double.infinity,
          height: (MediaQuery.sizeOf(context).height * 0.4).clamp(240.0, 400.0),
          child: _poster(p),
        ),
        const SizedBox(height: Espacio.l),
        _informacion(context, p),
      ],
    );
  }

  Widget _poster(Pelicula p) {
    return ClipRRect(
      borderRadius: BorderRadius.circular(16),
      child: Image.asset(p.imagen, fit: BoxFit.cover),
    );
  }

  Widget _informacion(BuildContext context, Pelicula p) {
    final tema = Theme.of(context);
    final textos = tema.textTheme;

    return Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Text(p.titulo, style: textos.headlineMedium),
        const SizedBox(height: Espacio.s),
        Text('${p.genero} · ${p.anio}', style: textos.bodySmall),
        const SizedBox(height: Espacio.s),
        Row(
          children: [
            Icon(Icons.star, color: tema.colorScheme.tertiary, size: 16),
            const SizedBox(width: Espacio.xs),
            Text('${p.calificacion}', style: textos.bodyMedium),
          ],
        ),
        const SizedBox(height: Espacio.m),
        Text(p.sinopsis, style: textos.bodyLarge),
        const SizedBox(height: Espacio.l),
        FilledButton.icon(
          onPressed: () =>
              Navigator.pop(context, 'Te interesa: ${p.titulo}'),
          icon: const Icon(Icons.thumb_up),
          label: const Text('Me interesa'),
        ),
      ],
    );
  }
}
```

### Paso 5: Declarar las rutas

**`lib/main.dart`**

```dart
import 'package:flutter/material.dart';
import 'screens/acerca_screen.dart';
import 'screens/detalle_screen.dart';
import 'screens/home_screen.dart';
import 'screens/no_encontrada_screen.dart';
import 'theme/app_theme.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'CineMóvil',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.claro,
      darkTheme: AppTheme.oscuro,
      themeMode: ThemeMode.system,
      initialRoute: HomeScreen.ruta,
      routes: {
        HomeScreen.ruta: (context) => const HomeScreen(),
        DetalleScreen.ruta: (context) => const DetalleScreen(),
        AcercaScreen.ruta: (context) => const AcercaScreen(),
      },
      onUnknownRoute: (settings) => MaterialPageRoute(
        builder: (context) => const NoEncontradaScreen(),
      ),
    );
  }
}
```

> Si usas `routes` con la entrada `'/'`, no declares además `home:`.

### Paso 6: Conectar el inicio

En `lib/screens/home_screen.dart` haz estos cambios.

**a. Imports**

```dart
import 'acerca_screen.dart';
import 'detalle_screen.dart';
```

**b. Nombre de la ruta y método para abrir el detalle**, dentro de la clase `HomeScreen`:

```dart
static const String ruta = '/';

Future<void> _abrirDetalle(BuildContext context, Pelicula pelicula) async {
  final mensaje = await Navigator.pushNamed(
    context,
    DetalleScreen.ruta,
    arguments: pelicula,
  );

  // Si se volvió con la flecha, no llega mensaje
  if (!context.mounted || mensaje is! String) return;

  ScaffoldMessenger.of(context)
    ..hideCurrentSnackBar()
    ..showSnackBar(SnackBar(content: Text(mensaje)));
}
```

**c. Botón "Ver ahora"** (reemplaza lo del calentamiento):

```dart
onPressed: () => _abrirDetalle(context, pelicula),
```

**d. Tarjetas tocables:** en `_construirTarjeta`, envuelve el `Padding` con un `InkWell`.

```dart
return Card(
  clipBehavior: Clip.antiAlias, // la onda respeta las esquinas
  child: InkWell(
    onTap: () => _abrirDetalle(context, pelicula),
    child: Padding(
      padding: const EdgeInsets.all(12),
      child: Row(
        // ... el mismo contenido de la Clase 04
      ),
    ),
  ),
);
```

**e. Acceso a "Acerca de"**, en el `AppBar`:

```dart
actions: [
  IconButton(
    tooltip: 'Acerca de',
    icon: const Icon(Icons.info_outline),
    onPressed: () => Navigator.pushNamed(context, AcercaScreen.ruta),
  ),
],
```

Haz *hot restart* (`R`), prueba el flujo y registra los commits:

```bash
git add lib/screens lib/main.dart
git commit -m "feat: navegar de la lista al detalle con rutas con nombre"
```

### Paso 7 (opcional): La misma app con `go_router`

Trabaja en una rama para no afectar la entrega:

```bash
git switch -c go-router
flutter pub add go_router
```

**`lib/router.dart`**

```dart
import 'package:go_router/go_router.dart';
import 'data/peliculas.dart';
import 'screens/acerca_screen.dart';
import 'screens/detalle_screen.dart';
import 'screens/home_screen.dart';
import 'screens/no_encontrada_screen.dart';

final router = GoRouter(
  errorBuilder: (context, state) => const NoEncontradaScreen(),
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => const HomeScreen(),
      routes: [
        GoRoute(
          path: 'acerca',
          builder: (context, state) => const AcercaScreen(),
        ),
        GoRoute(
          path: 'pelicula/:id',
          builder: (context, state) {
            final id = int.tryParse(state.pathParameters['id'] ?? '');
            final pelicula = peliculas.where((p) => p.id == id).firstOrNull;
            if (pelicula == null) return const NoEncontradaScreen();
            return DetalleScreen(pelicula: pelicula);
          },
        ),
      ],
    ),
  ],
);
```

En `main.dart`, usa `MaterialApp.router` con `routerConfig: router` (conserva el tema y quita `initialRoute`, `routes` y `onUnknownRoute`). En el inicio:

```dart
import 'package:go_router/go_router.dart';

// detalle
final mensaje = await context.push<String>('/pelicula/${pelicula.id}');

// acerca de
onPressed: () => context.push('/acerca'),
```

**`go` frente a `push`:** `go` reemplaza la pila por la que corresponde a la ruta; `push` apila encima y permite esperar un resultado.

Guarda el trabajo en su rama **antes** de volver; si no, los cambios sin commit pasan a la rama principal:

```bash
git add .
git commit -m "feat: probar navegacion con go_router"
```

### Paso 8: Documentar y subir

Vuelve a la rama principal si hiciste el paso opcional (`git switch main` o `git switch master`). Agrega las capturas y el diagrama al `README.md` del proyecto:

```markdown
### Rutas
/ (Inicio)
├── /detalle   (recibe una Pelicula, devuelve un mensaje)
└── /acerca
```

```bash
git add .
git commit -m "docs: agregar capturas y mapa de rutas"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

---

## Alternativas y retos opcionales

### Ejemplo de referencia (CineMóvil)

* **Inicio:** destacada y tarjetas; todas abren su detalle.
* **Detalle:** póster, título, datos, sinopsis y botón "Me interesa".
* **Acerca de:** se abre desde el ícono de la barra superior.

### Otras alternativas técnicas

1. **Datos por constructor con `MaterialPageRoute`:** el tipo se comprueba al compilar; no requiere validar argumentos.
2. **`onGenerateRoute`:** crea las rutas en una función y permite leer los argumentos allí.
3. **Rutas con tipos en `go_router`:** evitan errores al escribir las direcciones como texto.
4. **Menús de navegación:** `NavigationBar` en teléfono y `NavigationRail` en tableta.

### Retos opcionales

1. Agrega al detalle una sección "Del mismo género" que abra otro detalle.
2. Agrega un botón "Ir al inicio" con `Navigator.popUntil`.
3. En la rama `go-router`, usa un parámetro de consulta para filtrar por género.

---

## Checklist y solución de errores

### Checklist antes de entregar

- [ ] Mínimo 3 pantallas y rutas en `routes` con constantes.
- [ ] Cada tarjeta y "Ver ahora" abren la película correcta.
- [ ] El argumento se comprueba antes de usarlo.
- [ ] "Me interesa" vuelve y muestra el `SnackBar`.
- [ ] Detalle correcto en teléfono, tableta, modo claro y oscuro.
- [ ] Capturas, diagrama de rutas y mínimo 3 commits.

### Errores frecuentes

* **`Could not find a generator for route`:** el nombre no está en `routes`. Usa las constantes.
* **`If the home property is specified, the routes table cannot include an entry for "/"`:** quita `home:`.
* **El detalle muestra "No encontramos lo que buscas":** faltó `arguments: pelicula` en `pushNamed`.
* **Error de tipos al usar `pushNamed<String>` con `routes`:** no indiques el tipo; recibe el resultado y compruébalo con `is`.
* **`Navigator operation requested with a context that does not include a Navigator`:** usas un `context` que está por encima de `MaterialApp`.
* **Aviso `use_build_context_synchronously`:** comprueba `context.mounted` después del `await`.
* **Al volver se repite la pantalla de inicio:** usaste `push` en lugar de `pop`.
* **El toque en la tarjeta no muestra la onda:** el `InkWell` debe estar dentro de la `Card`.
* **Cambié las rutas y no pasa nada:** haz *hot restart* (`R`).

## Recursos y documentación

- [Navegación y enrutamiento en Flutter](https://docs.flutter.dev/ui/navigation)
- [Paquete go_router](https://pub.dev/packages/go_router)
- [Material navigation patterns](https://m3.material.io/foundations/navigation/overview)
- El README del proyecto debe contener el diagrama de rutas, las capturas de inicio y detalle, y las decisiones de paso y retorno de datos.

## Ejemplos en la industria

- **Google Play:** permite pasar de una lista de productos a una ficha de detalle y volver al listado conservando el contexto.
- **Netflix:** presenta una ficha de contenido relacionada con la tarjeta seleccionada y ofrece rutas claras para cerrar el detalle.
- **Aplicaciones de comercio electrónico:** usan enlaces profundos y rutas declarativas cuando una ficha debe poder abrirse desde una notificación o un enlace compartido.

## Reflexión final

- ¿El usuario puede predecir cómo regresar desde cada pantalla y conservar el lugar donde estaba?
- ¿Qué estado vacío o argumento inválido puede ocurrir en tu flujo y cómo se comunica?
- ¿Cuándo las rutas simples dejan de ser suficientes y justificarían adoptar un enrutador declarativo?
