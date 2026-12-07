# Mobile App Engineering - Flutter

Este repositorio contiene los materiales, ejercicios prácticos y guías del curso de **Mobile App Engineering** enfocado en el desarrollo de aplicaciones móviles con **Flutter** y **Dart**. El programa recorre los fundamentos del desarrollo móvil, desde la configuración del entorno y la construcción de interfaces adaptables hasta la gestión de estado, el consumo de APIs RESTful, la persistencia local, la arquitectura en capas, las animaciones y la compilación para entrega.

A lo largo de las 16 semanas se desarrollan proyectos integradores por corte. El primero replica un flujo de una app de referencia y mejora cuatro componentes; el segundo construye un juego social gamificado para fiestas, reuniones y salidas grupales. Los cortes posteriores profundizan en integración de datos, persistencia, arquitectura y entrega.

---

## Contenido

1. [Objetivo y resultados de aprendizaje](#objetivo-y-resultados-de-aprendizaje)
2. [Tecnología del curso](#tecnología-del-curso)
3. [Proyectos integradores por corte](#proyectos-integradores-por-corte)
4. [Cortes y evaluación](#cortes-y-evaluación)
5. [Lista completa de clases](#lista-completa-de-clases)
6. [Primer corte: semanas 01 a 06 (30%)](#primer-corte-semanas-01-a-06-30)
7. [Segundo corte: semanas 07 a 11 (30%)](#segundo-corte-semanas-07-a-11-30)
8. [Tercer corte: semanas 12 a 16 (40%)](#tercer-corte-semanas-12-a-16-40)
9. [Bibliografía](#bibliografía)
10. [Estructura del repositorio](#estructura-del-repositorio)
11. [Requisitos](#requisitos)
12. [Instalación](#instalación)
13. [Avance del plan de mejora](#avance-del-plan-de-mejora)
14. [Presentación en GitHub](#presentación-en-github)

---

## Avance del plan de mejora

**Avance de la auditoría: 8/8**

| Cambio | Estado | Evidencia |
|---|---|---|
| Estructura de carpetas y comandos | Completo | Nombres reales y comandos relativos a cada clase |
| README principal y proyectos | Completo | Los tres proyectos están descritos y enlazados |
| Prácticas 07–11 alineadas | Completo | Cada clase usa su temática propia; el juego social se desarrolla en paralelo |
| Metodología UX completa | Completo | Investigación, síntesis, prototipo, evaluación e iteración |
| Pruebas unitarias y de widgets progresivas | Completo | Requisitos por corte y pruebas del producto final |
| Accesibilidad y usabilidad uniformes | Completo | Matriz común y criterios visibles en las rúbricas |
| Prueba Android y release documentado | Completo | APK obligatorio y evidencia de instalación/build |
| Presentación y navegación en GitHub | Completo | README principal y enlaces a proyectos actualizados |

### Pruebas progresivas

Las pruebas deben aumentar con el proyecto:

| Momento | Evidencia mínima |
|---|---|
| Clase 07–08 | Prueba de lógica o transformación y prueba de widget para una interacción |
| Clase 09–11 | Pruebas de Provider, JSON vacío/inválido y componentes reutilizables |
| Proyecto integrador | Pruebas de reglas, navegación, persistencia y estados remotos |
| Release | APK instalado y recorrido manual de éxito, error y recuperación |

### Criterios uniformes de accesibilidad y usabilidad

- **Contraste:** texto normal con al menos 4.5:1, salvo excepciones tipográficas justificadas.
- **Etiquetas:** botones e imágenes informativas deben tener nombre, tooltip o semántica.
- **Controles:** objetivos táctiles suficientemente amplios y navegación posible por teclado o lector de pantalla.
- **Estados:** carga, vacío, error y éxito deben tener instrucciones claras y recuperar el control.
- **Usabilidad:** las pruebas registran tarea, usuario, observación, severidad y ajuste aplicado.

---

## Presentación en GitHub

**Descripción sugerida:** Curso práctico de desarrollo móvil con Flutter y Dart: ejercicios por clase y tres proyectos integradores.

**Topics sugeridos:** `flutter`, `dart`, `mobile-development`, `flutter-course`, `ux-ui`, `rest-api`, `sqlite`, `education`, `android`.

La descripción y los topics deben configurarse en **Settings > General > Topics** del repositorio de GitHub.

---

## Objetivo y resultados de aprendizaje

### Objetivo general
Formar al estudiante en el diseño, desarrollo, estructuración y despliegue de aplicaciones móviles multiplataforma con Flutter y Dart, aplicando buenas prácticas de interfaz de usuario, manejo de estado, consumo de servicios web, persistencia local y organización arquitectónica.

### Resultados de aprendizaje (RA)
Al finalizar el curso, el estudiante estará en capacidad de:

- **RA1 — Entorno y fundamentos:** Configurar el entorno de desarrollo Flutter/Dart y emplear estructuras de datos, *null safety*, programación orientada a objetos y asincronía (`Future`, `Stream`, `async/await`).
- **RA2 — Diseño de interfaz y navegación:** Construir interfaces visuales coherentes con `ThemeData`, adaptables a distintos tamaños y orientaciones de pantalla, con navegación entre vistas y formularios validados.
- **RA3 — Estado, colecciones y modularidad:** Gestionar estado local y compartido (`ChangeNotifier` / `Provider`), renderizar colecciones dinámicas de forma eficiente y extraer componentes UI reutilizables.
- **RA4 — Datos externos, persistencia y arquitectura:** Integrar APIs RESTful con manejo de estados de red y errores, persistir datos localmente (`shared_preferences` y `sqflite`), estructurar el proyecto por capas y aplicar animaciones y compilación final.

---

## Tecnología del curso

- **Framework y lenguaje:** Flutter (3.35+) y Dart (3.x) con *null safety*.
- **Interfaz y diseño adaptativo:** `ThemeData`, `Flex`, `Expanded`, `Flexible`, `LayoutBuilder`, `MediaQuery`, `Navigator` / `go_router`, `AnimatedContainer`, `AnimatedOpacity` y `Hero`.
- **Gestión de estado y listas:** `StatefulWidget` (`setState`), `ChangeNotifier`, `ChangeNotifierProvider`, `Consumer`, `ListView.builder` y `GridView.builder` (con mención complementaria a Riverpod).
- **Redes, datos y persistencia:** Paquete `http`, serialización JSON, `FutureBuilder`, `StreamBuilder`, `shared_preferences` y `sqflite`.
- **Calidad, depuración y despliegue:** Flutter DevTools, pruebas unitarias y de widgets (complementario), generación de APK/AAB firmado y flujo demostrativo de publicación en tiendas.

---

## Proyectos integradores por corte

Los proyectos integradores aplican los contenidos de cada bloque en productos funcionales. Las clases pueden usar el catálogo de películas como ejemplo técnico, mientras que los proyectos de corte tienen los alcances siguientes:

### Condición transversal de evaluación

No se evalúa solamente que una función exista: debe poder utilizarse correctamente de principio a fin. En los tres proyectos se comprobarán estas evidencias:

| Competencia | Evidencia mínima |
|---|---|
| Diseño UX | Justificación de decisiones y ajustes derivados de pruebas |
| Diseño UI | Prototipo navegable y sistema visual coherente |
| Programación | Código Flutter funcional y separado en responsabilidades |
| Interacción | Flujos completos, estados visibles y recuperación de errores |
| Accesibilidad | Contraste, etiquetas, semántica y controles utilizables |
| Usabilidad | Pruebas con usuarios y cambios documentados |
| Ingeniería | Arquitectura clara, análisis estático y pruebas |
| Comunicación | README completo y sustentación de decisiones |

El despliegue web puede servir para compartir y probar una versión accesible, pero no sustituye la comprobación móvil. Cada proyecto integrador debe instalarse y probarse como aplicación Android en dispositivo o emulador mediante su APK.

### Regla de las prácticas semanales

- Cada estudiante crea desde cero un proyecto nuevo con `flutter create` en las Clases 01 a 16.
- No se copia ni continúa el proyecto de la semana anterior.
- Cada clase tiene una temática asignada distinta y produce un entregable específico.
- Las prácticas sirven para dominar una técnica; los proyectos integradores son productos separados y no dependen de conservar el código semanal.
- La navegación, el estado, las APIs y la persistencia se demuestran dentro del ejercicio asignado de esa clase.

| Clase | Ejercicio distinto desde cero |
|---|---|
| 01 | Inventario de videojuegos o gadgets |
| 02 | Cartelera de eventos culturales |
| 03 | Directorio de cafeterías locales |
| 04 | Catálogo de cursos y talleres |
| 05 | Guía turística de la ciudad |
| 06 | Buscador de adopción o biblioteca |
| 07 | Motor lógico de un torneo |
| 08 | Seguimiento de hábitos |
| 09 | Panel compartido de equipo |
| 10 | Explorador de recetas desde JSON |
| 11 | Componentes reutilizables de finanzas personales |
| 12 | Información de transporte público |
| 13 | Agenda de viajes guardada |
| 14 | Catálogo de productos locales |
| 15 | Aplicación de bienestar diario |
| 16 | Agenda cultural local |

### Ejercicios técnicos versus proyectos integradores

- **Ejercicios técnicos:** las carpetas `Clase 01` a `Clase 16` contienen prácticas enfocadas en un concepto específico. Son tareas acumulativas, pero cada semana se desarrolla desde un proyecto nuevo y sirve para practicar Dart y Flutter.
- **Proyecto integrador:** es un producto distinto y evaluado con una rúbrica propia. El [primer proyecto](./Proyecto_1.md) replica y mejora un flujo de referencia, el [segundo proyecto](./Proyecto_2.md) desarrolla un juego social gamificado y el [tercer proyecto](./Proyecto_3.md) construye una app completa consumiendo tres API REST.
- La carpeta de una clase no sustituye ni contiene automáticamente el proyecto integrador. Consulta el documento correspondiente al corte antes de entregar.

| Corte | Semanas | Proyecto integrador: hito y entregables |
|-------|---------|----------------------------------------|
| **Primer corte** | 01 a 06 | **Réplica y mejora de una app:** reproducir un flujo acotado de una aplicación de referencia y mejorar cuatro componentes con Dart, widgets, tema, layout adaptable, navegación y formularios. |
| **Segundo corte** | 07 a 11 | **Juego social gamificado:** app local para fiestas, reuniones y salidas grupales, con turnos, puntos/progreso, contenido JSON, estado local y compartido, búsqueda y componentes reutilizables. |
| **Tercer corte** | 12 a 16 | **App completa con tres API:** integrar servicios REST y persistencia, ordenar la arquitectura, aplicar animaciones y preparar el APK/AAB firmado del proyecto final. |

---

## Cortes y evaluación

| Corte | Semanas | Peso en la nota final | Enfoque de evaluación |
|-------|---------|-----------------------|----------------------|
| Primer corte | 01 a 06 | 30% | Entorno funcional, ejercicios de Dart, tema global, layout responsivo, navegación y formulario validado del catálogo. |
| Segundo corte | 07 a 11 | 30% | Lógica de colecciones/asincronía, estado local y con `Provider`, listas/cuadrículas dinámicas y biblioteca de componentes reutilizables. |
| Tercer corte | 12 a 16 | 40% | Integración de API y manejo de errores, persistencia local, arquitectura por capas, animaciones, APK firmado y sustentación del proyecto final. |

El tercer corte concentra el mayor porcentaje (40%) porque integra todos los componentes del sistema en un producto completo, mantenible y listo para su entrega.

---

## Lista completa de clases

| Semana / Clase | Tema principal | Corte |
|----------------|----------------|-------|
| 01 | Entorno y Dart básico | Primero (30%) |
| 02 | Widgets básicos | Primero (30%) |
| 03 | Temas y estilizado | Primero (30%) |
| 04 | Layouts responsivos | Primero (30%) |
| 05 | Navegación | Primero (30%) |
| 06 | Inputs y formularios | Primero (30%) |
| 07 | Dart avanzado y async/await | Segundo (30%) |
| 08 | Estado local | Segundo (30%) |
| 09 | Provider | Segundo (30%) |
| 10 | Listas y builders | Segundo (30%) |
| 11 | Componentes reutilizables | Segundo (30%) |
| 12 | APIs, FutureBuilder y manejo de errores | Tercero (40%) |
| 13 | Persistencia de datos | Tercero (40%) |
| 14 | Arquitectura de la aplicación | Tercero (40%) |
| 15 | Animaciones | Tercero (40%) |
| 16 | Compilación y entrega | Tercero (40%) |

---

## Primer corte: semanas 01 a 06 (30%)

Objetivo del corte: que el estudiante configure el entorno, escriba Dart con soltura y construya interfaces completas, adaptables y navegables sobre el proyecto integrador.

### Semana 01. Entorno y Dart básico

- **Qué es:** sesión de arranque. Se instala y configura Flutter, se crea el primer proyecto y se recorre su estructura de carpetas. Se introduce el lenguaje Dart: variables, tipos, *null safety*, listas, mapas, funciones simples y clases.
- **Cómo es:** práctica guiada. Cada estudiante deja su entorno funcionando, ejecuta la app de ejemplo y modifica pequeños fragmentos de código para ver el resultado.
- **Para qué sirve:** sin un entorno estable y sin bases de Dart, el resto del curso se vuelve lento. Desde la semana 02 el estudiante ya escribe Dart en cada widget.
- **Entregable:** app de ejemplo ejecutándose en emulador o dispositivo, y ejercicios cortos de Dart resueltos.

### Semana 02. Widgets básicos

- **Qué es:** introducción a la idea central de Flutter: todo es un widget. Se trabajan `Text`, `Container`, `Row`, `Column`, `Stack`, `Image` y `Icon`.
- **Cómo es:** se arma paso a paso la pantalla de inicio del catálogo con datos estáticos, combinando widgets y observando cómo se anidan.
- **Para qué sirve:** da el vocabulario visual con el que se construye cualquier pantalla y enseña a leer el árbol de widgets.
- **Entregable:** pantalla de inicio del catálogo con datos fijos.

### Semana 03. Temas y estilizado

- **Qué es:** personalización de la apariencia mediante `ThemeData`, paleta de colores, tipografías, estilos de texto y modo claro y oscuro.
- **Cómo es:** el estudiante define un tema propio y lo aplica globalmente, en lugar de dar estilo widget por widget.
- **Para qué sirve:** garantiza coherencia visual y evita repetir estilos. Es una habilidad especialmente relevante para el diseño y la experiencia multimedia.
- **Entregable:** tema propio (colores y tipografías) aplicado a toda la app.

### Semana 04. Layouts responsivos

- **Qué es:** creación de interfaces que se adaptan a distintos tamaños y orientaciones de pantalla con `Flex`, `Expanded`, `Flexible`, `LayoutBuilder` y `MediaQuery`.
- **Cómo es:** se prueba la misma pantalla en distintos tamaños de emulador y se corrigen desbordamientos y proporciones.
- **Para qué sirve:** una app real se usa en teléfonos y tabletas de tamaños muy distintos; este tema evita interfaces rotas.
- **Entregable:** pantalla de inicio adaptable a teléfono y tableta.

### Semana 05. Navegación

- **Qué es:** manejo de rutas y navegación entre pantallas con `Navigator`, el parámetro `routes` de `MaterialApp` y paso de datos entre pantallas. Se introduce `go_router` como opción moderna.
- **Cómo es:** se divide la app en varias pantallas y se conecta la lista con el detalle de cada película.
- **Para qué sirve:** casi ninguna app cabe en una sola pantalla; la navegación estructura el flujo del usuario.
- **Entregable:** navegación funcional entre lista y detalle de película.

### Semana 06. Inputs y formularios

- **Qué es:** captura de datos del usuario con `TextField`, `Form`, `TextFormField`, `DropdownButton`, validaciones y controladores.
- **Cómo es:** se construye un formulario de búsqueda y filtros, con mensajes de error claros cuando los datos no son válidos.
- **Para qué sirve:** permite que la app reciba información del usuario de forma segura y ordenada. Cierra el primer corte con una app interactiva a nivel de interfaz.
- **Entregable:** formulario de búsqueda y filtros con validación.

---

## Segundo corte: semanas 07 a 11 (30%)

Objetivo del corte: dar vida a la interfaz con lógica, estado compartido, listas dinámicas y componentes reutilizables.

### Semana 07. Dart avanzado y async/await

- **Qué es:** profundización en Dart: funciones de orden superior, manejo de colecciones (`map`, `where`, `reduce`), clases y constructores con nombre, y programación asíncrona con `Future`, `Stream` y `async/await`.
- **Cómo es:** laboratorio desde cero de lógica independiente de la interfaz. Ejercicio asignado: motor lógico de un torneo; el juego social usa técnicas equivalentes en otro proyecto.
- **Para qué sirve:** la lógica de la app y, más adelante, el consumo de APIs dependen de dominar colecciones y asincronía.
- **Entregable:** funciones de filtrado y ordenamiento, y una simulación de carga asíncrona.

### Semana 08. Estado local

- **Qué es:** gestión del estado dentro de un widget con `StatefulWidget` y `setState`, y ciclo de vida básico de un widget con estado.
- **Cómo es:** ejercicio nuevo de seguimiento de hábitos con rachas, acciones y cambio de vista.
- **Para qué sirve:** es la primera forma de hacer que la interfaz reaccione a las acciones del usuario, y prepara la necesidad de un estado compartido.
- **Entregable:** interacción de hábitos con límites, feedback y prueba de comprensión.

### Semana 09. Provider

- **Qué es:** patrón de gestión de estado con `ChangeNotifier`, `ChangeNotifierProvider` y `Consumer`. Se menciona Riverpod como siguiente paso para quienes quieran profundizar.
- **Cómo es:** ejercicio nuevo de panel compartido de equipo con tareas o puntos sincronizados.
- **Para qué sirve:** resuelve el problema de compartir estado entre pantallas sin pasar datos manualmente por todo el árbol de widgets.
- **Entregable:** estado compartido entre panel, detalle y resumen.

### Semana 10. Listas y builders

- **Qué es:** listas dinámicas y eficientes con `ListView`, `GridView`, `ListView.builder` y `GridView.builder`.
- **Cómo es:** ejercicio nuevo de recetas cargadas desde JSON con búsqueda, filtros y estados vacío/error.
- **Para qué sirve:** casi toda app muestra colecciones de elementos; los *builders* construyen solo lo visible y mantienen buen rendimiento con muchos datos.
- **Entregable:** explorador de recetas en lista y cuadrícula.

### Semana 11. Componentes reutilizables

- **Qué es:** creación de widgets propios y reutilizables: tarjetas, botones, encabezados, marcadores e indicadores de estado.
- **Cómo es:** ejercicio nuevo de biblioteca de componentes para finanzas personales, con variantes documentadas.
- **Para qué sirve:** mejora la modularidad, reduce código duplicado y facilita mantener y escalar la app. Cierra el segundo corte con una base de código ordenada.
- **Entregable:** biblioteca de componentes con pruebas y documentación.

---

## Tercer corte: semanas 12 a 16 (40%)

Objetivo del corte: conectar la app con datos reales, hacerla persistente, ordenarla con una arquitectura clara y entregarla compilada.

### Semana 12. APIs, FutureBuilder y manejo de errores

- **Qué es:** consumo de APIs RESTful con el paquete `http`, conversión de JSON a modelos de datos, y uso de `FutureBuilder` y `StreamBuilder`. Incluye el manejo de errores y los estados de carga, vacío y fallo.
- **Cómo es:** ejercicio nuevo de transporte público, clima o alertas desde una API.
- **Para qué sirve:** es el paso de una app de práctica a una app con datos reales, y enseña a diseñar la interfaz pensando en que la red puede fallar.
- **Entregable:** consulta remota con estados de carga, vacío, error y reintento.

### Semana 13. Persistencia de datos

- **Qué es:** almacenamiento local con `shared_preferences` para datos simples y `sqflite` para datos estructurados.
- **Cómo es:** ejercicio nuevo de agenda de viajes con preferencia regional y destinos SQLite.
- **Para qué sirve:** permite que la información del usuario sobreviva al cierre de la app y que parte del contenido esté disponible sin conexión.
- **Entregable:** configuración y destinos que sobreviven al cierre.

### Semana 14. Arquitectura de la aplicación

- **Qué es:** separación del código en capas (modelos, servicios, providers y vistas), organización de carpetas y depuración con DevTools.
- **Cómo es:** ejercicio nuevo de catálogo de comercios locales organizado por capas.
- **Para qué sirve:** un proyecto ordenado es más fácil de depurar, probar y ampliar; es la diferencia entre un ejercicio y una aplicación mantenible.
- **Entregable:** proyecto propio por capas con diagrama y decisiones documentadas.

### Semana 15. Animaciones

- **Qué es:** animaciones implícitas (`AnimatedContainer`, `AnimatedOpacity` y similares), transiciones con `Hero` y transiciones entre pantallas.
- **Cómo es:** ejercicio nuevo de bienestar diario con microinteracciones y continuidad visual.
- **Para qué sirve:** mejora la experiencia de usuario y el acabado visual de la app, un aspecto clave en la presentación y el diseño interactivo.
- **Entregable:** animaciones funcionales, accesibles y justificadas.

### Semana 16. Compilación y entrega

- **Qué es:** generación de APK y AAB firmado, configuración de nombre e icono de la app, y revisión demostrativa del proceso de publicación en Google Play Store y Apple App Store.
- **Cómo es:** ejercicio nuevo de agenda cultural local compilado y probado desde cero.
- **Cómo es:** cada estudiante compila su proyecto final, lo instala en un dispositivo y lo presenta. La publicación en las tiendas se explica de forma demostrativa, ya que requiere cuentas de desarrollador de pago y, para iOS, un equipo Mac.
- **Para qué sirve:** cierra el ciclo completo de una aplicación, desde la idea hasta un archivo instalable listo para distribuir.
- **Entregable:** APK firmado del proyecto final y sustentación.

---

## Bibliografía

### Documentación oficial y guías de referencia
- **Flutter Documentation:** [https://docs.flutter.dev/](https://docs.flutter.dev/) — Guía oficial de widgets, layouts, navegación, animaciones, rendimiento y compilación.
- **Dart Language Documentation:** [https://dart.dev/guides](https://dart.dev/guides) — Referencia del lenguaje Dart, *null safety*, colecciones y programación asíncrona.
- **Flutter Architectural Overview & App Architecture:** [https://docs.flutter.dev/app-architecture](https://docs.flutter.dev/app-architecture) — Lineamientos oficiales para estructurar aplicaciones Flutter en capas.
- **Flutter Cookbook:** [https://docs.flutter.dev/cookbook](https://docs.flutter.dev/cookbook) — Recetas prácticas para formularios, redes, persistencia y animaciones.

### Libros y recursos formativos recomendados
- Windmill, E. (2020). *Flutter in Action*. Manning Publications.
- Napoli, M. L. (2022). *Beginning Flutter: A Hands On Guide to App Development* (2.ª ed.). Wiley.
- Sneath, T. (2023). *Flutter Apprentice* (3.ª ed.). Kodeco.
- Paquetes clave del ecosistema: `http`, `provider`, `shared_preferences`, `sqflite` y `go_router` en [https://pub.dev/](https://pub.dev/).

---

## Estructura del repositorio

El repositorio está organizado en una carpeta por clase/semana y dos documentos independientes para los proyectos integradores:

```text
Mobile-App-Engineering/
├── Clase 01: entorno dart basico/
├── Clase 02: Widgets Básicos/
├── Clase 03: Temas y Estilizado/
├── Clase 04: Layouts Responsivos/
├── Clase 05: Navegación/
├── Clase 06: Inputs y Formularios/
├── Clase 07: Dart Avanzado/
├── Clase 08: Estado Local/
├── Clase 09: Estado Compartido con Provider/
├── Clase 10: Listas y builders/
├── Clase 11: Componentes reutilizables/
├── Clase 12: Consumo de apis/
├── Clase 13: Persistencia de datos/
├── Clase 14:  Arquitectura de la aplicación/
├── Clase 15: Animaciones/
├── Clase 16: Compilación y entrega/
├── Proyecto_1.md
├── Proyecto_2.md
└── Proyecto_3.md
```

Cada carpeta de clase contiene el material y los ejercicios técnicos de esa sesión. Los proyectos integradores están separados en `Proyecto_1.md`, `Proyecto_2.md` y `Proyecto_3.md`.

---

## Requisitos

- **Flutter:** versión 3.35 o superior.
- **Dart:** versión 3.x (incluida con Flutter).
- **IDE recomendado:** Android Studio o VS Code con las extensiones oficiales de Flutter y Dart.
- **Dispositivo de pruebas:** emulador de Android o dispositivo físico con depuración USB activada.
- **Para compilar en iOS:** equipo Mac con Xcode y cuenta de desarrollador de Apple (opcional; el curso se trabaja con Android).

Para verificar que el entorno está listo, ejecuta:

```bash
flutter doctor
```

---

## Instalación

Para comenzar a trabajar con el código, sigue estos pasos:

1. Clona este repositorio:

   ```bash
   git clone https://github.com/sgutz96/Mobile-App-Engineering.git
   ```

2. Entra en la carpeta del repositorio y luego en la clase que quieras ejecutar:

   ```bash
   cd Mobile-App-Engineering
   cd 'Clase 01: entorno dart basico'
   ```

3. Instala las dependencias:

   ```bash
   flutter pub get
   ```

4. Ejecuta la aplicación en el emulador o dispositivo conectado:

   ```bash
   flutter run
   ```
