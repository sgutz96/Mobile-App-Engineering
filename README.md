# Mobile App Engineering - Flutter

**Mobile App Engineering** es una asignatura de diseño y desarrollo de aplicaciones móviles centradas en el usuario. Combina investigación UX, diseño UI, prototipado, implementación con Flutter y Dart, evaluación con usuarios y prácticas de ingeniería de software.

Durante 16 semanas, el estudiante recorre el ciclo **investigar → diseñar → desarrollar → evaluar** y construye una solución mantenible, accesible y probada en Android. Los laboratorios técnicos utilizan temas asignados cada semana y los proyectos integradores permiten aplicar los aprendizajes a productos distintos.

---

## Contenido

1. [Objetivo y resultados de aprendizaje](#objetivo-y-resultados-de-aprendizaje)
2. [Metodología del curso](#metodología-del-curso)
3. [Mapa curricular](#mapa-curricular)
4. [Laboratorios y proyectos integradores](#laboratorios-y-proyectos-integradores)
5. [Cortes y evaluación](#cortes-y-evaluación)
6. [Navegación por clases y proyectos](#navegación-por-clases-y-proyectos)
7. [Requisitos](#requisitos)
8. [Instalación](#instalación)
9. [Recursos](#recursos)
10. [Presentación en GitHub](#presentación-en-github)

## Objetivo y resultados de aprendizaje

### Objetivo general
Formar al estudiante en el diseño, desarrollo, estructuración y despliegue de aplicaciones móviles centradas en el usuario con Flutter y Dart. La asignatura integra investigación UX, prototipado, implementación, evaluación de usabilidad y calidad de ingeniería.

### Resultados de aprendizaje (RA)

| Área | Resultado de aprendizaje |
|---|---|
| **UX/UI** | Investiga usuarios y contextos, sintetiza hallazgos, crea flujos y prototipos navegables y justifica decisiones visuales. |
| **Programación** | Configura Flutter/Dart e implementa widgets adaptables, navegación, formularios, estado, listas y animaciones. |
| **Ingeniería** | Integra APIs y persistencia, aplica Provider y arquitectura por capas y mantiene fuentes de verdad coherentes. |
| **Calidad y comunicación** | Ejecuta análisis y pruebas, evalúa accesibilidad y usabilidad, documenta decisiones y prepara una entrega Android. |

---

## Metodología del curso

Las clases alternan los siguientes momentos:

1. **Investigar:** identificar la necesidad, el contexto y el problema observable.
2. **Diseñar:** elaborar wireframes, arquitectura de información, sistema visual y prototipo navegable.
3. **Desarrollar:** implementar el ejercicio asignado con Flutter y Dart.
4. **Evaluar:** comprobar funcionalidad, estados, accesibilidad, usabilidad y calidad técnica.

Cada concepto técnico tiene un propósito de experiencia: primero se formula el problema, luego se introduce la herramienta de Flutter y finalmente se valida que el usuario pueda usar el resultado correctamente.

---

## Mapa curricular

| Corte | Semanas | Resultado |
|---|---|---|
| Diseño y fundamentos | 01–06 | Aplicación diseñada, navegable e implementada con identidad visual |
| Programación e interacción | 07–11 | Aplicación interactiva con estado, listas y componentes |
| Integración y producto | 12–16 | Producto completo, probado, persistente, mantenible e instalable |

---

## Laboratorios y proyectos integradores

Los laboratorios son ejercicios independientes creados desde cero. Los proyectos integradores son productos separados que permiten demostrar la transferencia de conocimientos a una experiencia distinta.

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
| **Tercer corte** | 12 a 16 | **Producto integrado:** continuar el proyecto integrador elegido, evolucionarlo con APIs, persistencia, arquitectura, animaciones y entrega, o desarrollar el proyecto completo con tres APIs. |

---

## Cortes y evaluación

| Corte | Semanas | Peso en la nota final | Enfoque de evaluación |
|-------|---------|-----------------------|----------------------|
| Primer corte | 01 a 06 | 30% | Entorno funcional, ejercicios de Dart, tema global, layout responsivo, navegación y formulario validado del catálogo. |
| Segundo corte | 07 a 11 | 30% | Lógica de colecciones/asincronía, estado local y con `Provider`, listas/cuadrículas dinámicas y biblioteca de componentes reutilizables. |
| Tercer corte | 12 a 16 | 40% | Integración de servicios y persistencia, arquitectura por capas, animaciones, pruebas, APK firmado y sustentación del proyecto elegido por el equipo. |

El tercer corte concentra el mayor porcentaje (40%) porque integra todos los componentes del sistema en un producto completo, mantenible y listo para su entrega.

### Opciones para el tercer corte

El equipo puede continuar:

- el proyecto integrador 1 de réplica y mejora;
- el proyecto integrador 2 de juego social gamificado;
- el proyecto integrador 3, cuando el objetivo sea una app que combine tres API REST independientes.

No se exige que todas las opciones sean una aplicación de catálogo de películas. La rúbrica debe valorar el alcance acordado, la integridad del flujo y la evidencia de calidad.

---

## Lista completa de clases

| Semana / Clase | Tema principal | Corte |
|----------------|----------------|-------|
| 01 | [Entorno y Dart básico](./Clase%2001:%20entorno%20dart%20basico/README.md) | Primero (30%) |
| 02 | [Widgets básicos](./Clase%2002:%20Widgets%20Básicos/README.md) | Primero (30%) |
| 03 | [Temas y estilizado](./Clase%2003:%20Temas%20y%20Estilizado/README.md) | Primero (30%) |
| 04 | [Layouts responsivos](./Clase%2004:%20Layouts%20Responsivos/README.md) | Primero (30%) |
| 05 | [Navegación](./Clase%2005:%20Navegación/README.md) | Primero (30%) |
| 06 | [Inputs y formularios](./Clase%2006:%20Inputs%20y%20Formularios/README.md) | Primero (30%) |
| 07 | [Dart avanzado y async/await](./Clase%2007:%20Dart%20Avanzado/Readme.md) | Segundo (30%) |
| 08 | [Estado local](./Clase%2008:%20Estado%20Local/Readme.md) | Segundo (30%) |
| 09 | [Provider](./Clase%2009:%20Estado%20Compartido%20con%20Provider/Readme.md) | Segundo (30%) |
| 10 | [Listas y builders](./Clase%2010:%20Listas%20y%20builders/Readme.md) | Segundo (30%) |
| 11 | [Componentes reutilizables](./Clase%2011:%20Componentes%20reutilizables/Readme.md) | Segundo (30%) |
| 12 | [APIs, FutureBuilder y manejo de errores](./Clase%2012:%20Consumo%20de%20apis/Readme.md) | Tercero (40%) |
| 13 | [Persistencia de datos](./Clase%2013:%20Persistencia%20de%20datos/Readme.md) | Tercero (40%) |
| 14 | [Arquitectura de la aplicación](./Clase%2014:%20%20Arquitectura%20de%20la%20aplicación/Readme.md) | Tercero (40%) |
| 15 | [Animaciones](./Clase%2015:%20Animaciones/Readme.md) | Tercero (40%) |
| 16 | [Compilación y entrega](./Clase%2016:%20Compilación%20y%20entrega/Readme.md) | Tercero (40%) |

---

## Navegación por clases y proyectos

- **Proyectos integradores:** [Proyecto 1](./Proyecto_1.md) · [Proyecto 2](./Proyecto_2.md) · [Proyecto 3](./Proyecto_3.md)
- **Primer corte:** [Clase 01](./Clase%2001:%20entorno%20dart%20basico/README.md) · [Clase 02](./Clase%2002:%20Widgets%20Básicos/README.md) · [Clase 03](./Clase%2003:%20Temas%20y%20Estilizado/README.md) · [Clase 04](./Clase%2004:%20Layouts%20Responsivos/README.md) · [Clase 05](./Clase%2005:%20Navegación/README.md) · [Clase 06](./Clase%2006:%20Inputs%20y%20Formularios/README.md)
- **Segundo corte:** [Clase 07](./Clase%2007:%20Dart%20Avanzado/Readme.md) · [Clase 08](./Clase%2008:%20Estado%20Local/Readme.md) · [Clase 09](./Clase%2009:%20Estado%20Compartido%20con%20Provider/Readme.md) · [Clase 10](./Clase%2010:%20Listas%20y%20builders/Readme.md) · [Clase 11](./Clase%2011:%20Componentes%20reutilizables/Readme.md)
- **Tercer corte:** [Clase 12](./Clase%2012:%20Consumo%20de%20apis/Readme.md) · [Clase 13](./Clase%2013:%20Persistencia%20de%20datos/Readme.md) · [Clase 14](./Clase%2014:%20%20Arquitectura%20de%20la%20aplicación/Readme.md) · [Clase 15](./Clase%2015:%20Animaciones/Readme.md) · [Clase 16](./Clase%2016:%20Compilación%20y%20entrega/Readme.md)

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

## Recursos

### Documentación oficial

- [Flutter](https://docs.flutter.dev/) — Widgets, layouts, navegación, animaciones, rendimiento y compilación.
- [Dart](https://dart.dev/guides) — Lenguaje, *null safety*, colecciones y asincronía.
- [Arquitectura Flutter](https://docs.flutter.dev/app-architecture) — Estructura recomendada y dependencias.
- [Flutter Cookbook](https://docs.flutter.dev/cookbook) — Ejemplos de formularios, redes, persistencia y animaciones.

### Herramientas UX/UI

- [Figma](https://www.figma.com/) — Wireframes, sistema visual y prototipos navegables.
- [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/) — Contraste, semántica y accesibilidad.
- [Material Design](https://m3.material.io/) — Componentes, estados y patrones de interfaz.

### Paquetes Flutter

- [pub.dev](https://pub.dev/) — Catálogo oficial de paquetes.
- `http`, `provider`, `shared_preferences`, `sqflite` y `go_router`.

### Libros recomendados

- Windmill, E. (2020). *Flutter in Action*. Manning Publications.
- Napoli, M. L. (2022). *Beginning Flutter: A Hands On Guide to App Development* (2.ª ed.). Wiley.
- Sneath, T. (2023). *Flutter Apprentice*. Kodeco.

---

## Estructura del repositorio

El repositorio está organizado en una carpeta por clase/semana y tres documentos independientes para los proyectos integradores:

```text
Mobile-App-Engineering/
├── Clase 01: entorno dart basico/       (01. Entorno y Dart básico)
├── Clase 02: Widgets Básicos/           (02. Widgets básicos)
├── Clase 03: Temas y Estilizado/        (03. Temas y estilizado)
├── Clase 04: Layouts Responsivos/       (04. Layouts responsivos)
├── Clase 05: Navegación/                (05. Navegación)
├── Clase 06: Inputs y Formularios/      (06. Inputs y formularios)
├── Clase 07: Dart Avanzado/             (07. Dart avanzado)
├── Clase 08: Estado Local/              (08. Estado local)
├── Clase 09: Estado Compartido con Provider/ (09. Provider)
├── Clase 10: Listas y builders/         (10. Listas y builders)
├── Clase 11: Componentes reutilizables/ (11. Componentes reutilizables)
├── Clase 12: Consumo de apis/           (12. Consumo de APIs)
├── Clase 13: Persistencia de datos/     (13. Persistencia de datos)
├── Clase 14:  Arquitectura de la aplicación/ (14. Arquitectura)
├── Clase 15: Animaciones/               (15. Animaciones)
├── Clase 16: Compilación y entrega/     (16. Compilación y entrega)
├── Proyecto_1.md
├── Proyecto_2.md
└── Proyecto_3.md
```

Los nombres anteriores corresponden exactamente a las carpetas publicadas. Cada carpeta contiene la guía Markdown de su clase; las carpetas no incluyen un proyecto Flutter ya creado y cada estudiante crea uno nuevo con `flutter create` según la temática asignada.

- [Proyecto integrador 1](./Proyecto_1.md)
- [Proyecto integrador 2](./Proyecto_2.md)
- [Proyecto integrador 3](./Proyecto_3.md)

---

## Requisitos

- **Flutter:** versión 3.35 o superior.
- **Dart:** versión 3.x (incluida con Flutter).
- **Android Studio:** SDK, Android toolchain y emulador configurados.
- **VS Code:** alternativa válida con las extensiones oficiales de Flutter y Dart.
- **Git:** control de versiones y acceso a GitHub desde terminal.
- **Figma:** prototipos navegables y sistema visual; se puede usar el plan educativo disponible para el curso.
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
   cd Mobile-App-Engineering
   ```

2. Consulta la guía de la clase que vas a realizar. Por ejemplo, para la Clase 01:

   ```bash
   ls 'Clase 01: entorno dart basico'
   ```

   Las carpetas numeradas contienen las guías Markdown y no incluyen un proyecto Flutter ya configurado. Debes crear tu proyecto desde cero según la temática asignada:

   ```bash
   flutter create inventario_gadgets
   cd inventario_gadgets
   ```

3. Instala las dependencias del proyecto creado:

   ```bash
   flutter pub get
   ```

4. Ejecuta la aplicación en el emulador o dispositivo conectado:

   ```bash
   flutter run
   ```

---

## Presentación en GitHub

- **Descripción:** Asignatura de diseño y desarrollo de aplicaciones móviles centradas en el usuario con Flutter y Dart.
- **Sitio:** enlace al repositorio o al despliegue elegido por el profesor.
- **Topics:** `flutter`, `dart`, `mobile-development`, `flutter-course`, `ux-ui`, `rest-api`, `sqlite`, `android`, `education`.
