# Segundo Corte: Desarrollo de Aplicaciones Móviles con Flutter

Bienvenido al espacio central del **Segundo Corte (Clases 07 a 11)**. Aquí encontrarás la guía completa del **Proyecto Final del Segundo Corte** (desarrollado en **grupos de 2 a 4 personas**, desde cero, con evaluación UX/UI, prototipo en Figma, implementación en Flutter basada en JSON y listas dinámicas, despliegue y documentación) junto con el seguimiento de las **Tareas Semanales (Clases 07 a 11)**.

Usa este documento como tu **tablero de control y lista de verificación** para coordinar el trabajo en equipo, validar el avance técnico y asegurar una entrega sólida en los cuatro ejes del curso: **Desarrollo con Flutter**, **UX/UI**, **Evaluación de app** y **Clean Code**.

---

## Tablero de Control Rápido: ¿Qué deben entregar?

| Entregable | Enfoque | Temática / Alcance | Estado | 
| ----- | ----- | ----- | ----- | 
| **Clase 07** | Dart avanzado, colecciones y asincronía | Lógica pura, closures, `Future`, `Stream` | \[ \] | 
| **Clase 08** | Estado local (`StatefulWidget` y `setState`) | Interacciones locales y retroalimentación UX | \[ \] | 
| **Clase 09** | Estado compartido con `Provider` | `ChangeNotifier`, `watch`, `read`, `select` | \[ \] | 
| **Clase 10** | Listas dinámicas (`.builder`), búsqueda y JSON | Carga desde JSON, filtros y scroll fluido | \[ \] | 
| **Clase 11** | Componentes reutilizables y composición | Widgets modulares, API limpia y pruebas | \[ \] | 
| **Proyecto Final (Corte 2)** | **Juego Tipo Fiesta (Figma + Flutter + JSON + Deploy)** | **Grupos de 2 a 4 personas (catálogo asignado en clase)** | \[ \] | 

---

## Proyecto Final del Segundo Corte: Juego Tipo Fiesta en Flutter

### Objetivo

Diseñar, evaluar, construir y desplegar **desde cero** una aplicación móvil tipo **juego de fiesta (*party game*)** —con mecánicas como *Verdad o Reto*, *"Yo nunca he"*, preguntas rápidas o dinámicas de juego de mesa— en **grupos de 2 a 4 integrantes**. Cada grupo trabajará sobre un **catálogo o enfoque asignado en clase** (para que cada equipo tenga una propuesta distinta) alimentado por **archivos JSON y listas dinámicas**, aplicando de forma integral lo aprendido entre las **Clases 07 y 11** junto con los fundamentos de diseño, adaptabilidad y navegación del Primer Corte.

---

### Fases y Checklist del Proyecto Final (Grupos de 2 a 4 Personas)

#### Fase 1: Evaluación de Experiencia, Mecánica de Juego y Catálogo JSON
Antes de diseñar pantallas o programar, el equipo debe definir las reglas del juego, el catálogo asignado en clase y validar su jugabilidad inicial:
* [ ] **Conformación y asignación en clase:** Registrar el equipo (2 a 4 personas), definir el rol o enfoque de cada integrante y confirmar el **catálogo temático o modalidad asignada en clase** (para diferenciar la app de cada grupo).
* [ ] **Evaluación previa de mecánicas y UX:** Evaluar al menos 2 juegos tipo fiesta existentes o dinámicas de mesa (identificando puntos fuertes y fricciones como textos largos, lectura confusa en grupo, pantallas saturadas o transiciones lentas entre turnos).
* [ ] **Prueba de dinámica con grupo real (mínimo 6 a 8 jugadores):** Probar una ronda rápida o prototipo en papel/Figma con un grupo de amigos o compañeros y medir claridad de consignas, ritmo de partida y comodidad visual en grupo.
* [ ] **Diseño del JSON de cartas/retos (`assets/data/...json`):** Crear uno o más archivos JSON estructurados con un mínimo de **25 a 40 cartas/dinámicas** clasificadas por tipo o categoría (por ejemplo: *Verdad*, *Reto*, *"Yo nunca he"*, *Pregunta*, *Ronda de mesa*), intensidad o nivel, y metadatos seguros.
* [ ] **Síntesis en el `README.md`:** Documentar los hallazgos de la evaluación previa, las reglas del juego, la estructura del JSON y **3 objetivos concretos de UX/UI y calidad**.

#### Fase 2: Evaluación y Prototipado en Figma
* [ ] **Sistema de diseño en Figma:** Definir paleta de colores (claro y oscuro) con contraste verificado ($\ge 4.5:1$ en textos y controles clave), tipografía legible a distancia en reuniones/grupos, espaciados en múltiplos de 4/8 y rejilla adaptable (4 columnas en móvil, 8/12 en pantallas amplias).
* [ ] **Evaluación heurística del prototipo:** Revisar el diseño en Figma aplicando criterios de visibilidad del estado, retroalimentación inmediata, legibilidad rápida en partida y prevención de errores (por ejemplo, evitar avanzar de turno por accidente o dejar rondas sin salida).
* [ ] **Flujo interactivo en Figma (mínimo 5 vistas/estados):**
  1. **Inicio / Configuración de partida:** Selección de modo/categoría, número de jugadores o tipo de ronda.
  2. **Tablero o mazo en juego:** Carta/reto actual, categoría, contador de turno/ronda y acciones principales.
  3. **Detalle o regla de carta:** Vista ampliada o variante del reto/pregunta con acción de favorito o marcado.
  4. **Explorador / Búsqueda de cartas:** Listado filtrable por tipo de dinámica (*Verdad*, *Reto*, *"Yo nunca he"*, *Preguntas*, etc.) o texto.
  5. **Favoritos / Resumen de partida:** Cartas guardadas o historial/resumen de la sesión con opción de deshacer o reiniciar.
* [ ] **Validación con usuarios:** Recoger observaciones de al menos 4 personas probando el flujo en Figma y anotar ajustes aplicados antes de codificar.

#### Fase 3: Desarrollo en Flutter (Clases 07 a 11 + Bases del Corte 1)
La aplicación debe crearse **desde cero** (`flutter create`), reflejando el prototipo de Figma y aplicando **Clean Code** y **buenas prácticas de Flutter**:
* [ ] **Arquitectura limpia y modular:** Organizar el código en carpetas claras (`lib/models/`, `lib/data/`, `lib/logic/`, `lib/providers/`, `lib/widgets/`, `lib/screens/`, `lib/theme/`, `lib/layout/`).
* [ ] **Modelos y lógica pura en Dart (Clase 07):** Clase de modelo (ej. `CartaJuego` o `RetoItem`) con constructores con nombre/`factory` (`fromMap`), `toMap`, `copyWith`, funciones de orden superior/closures para filtrar y ordenar sin mutar listas originales, y manejo seguro de asincronía/errores (`Future` / `try-catch`).
* [ ] **Estado local y retroalimentación UX (Clase 08):** Uso correcto de `StatefulWidget` y `setState` para estados efímeros de pantalla, retroalimentación visual/háptica, `SnackBar` con **"Deshacer"** donde aplique y estados vacíos útiles.
* [ ] **Estado compartido con `Provider` (Clase 09):** Proveedores con `ChangeNotifier` (sin mezclar UI dentro del modelo), `MultiProvider` sobre `MaterialApp`, uso adecuado de `context.watch`, `context.read`, `context.select` y/o `Consumer` sin notificaciones innecesarias.
* [ ] **JSON y listas dinámicas (Clase 10):** Carga del JSON desde `assets/` con `jsonDecode` y mapeo tolerante a datos faltantes o tipos inesperados; uso de `ListView.builder` / `ListView.separated` y `GridView.builder` (o slivers) para listas de cartas/categorías y búsqueda/filtrado fluido.
* [ ] **Componentes reutilizables y calidad (Clase 11):** Widgets modulares en `lib/widgets/` (ej. `TarjetaCarta`, `InsigniaCategoria`, `BotonFavorito`, `EstadoVacioJuego`) con API limpia, `flutter analyze` sin errores y pruebas unitarias o de widgets (`flutter test`).

#### Fase 4: Despliegue (*Deploy*), Evidencias y Documentación
* [ ] **Compilación y despliegue web:** Ejecutar `flutter build web` sin errores y publicar la versión desplegada en **Vercel, Netlify, Firebase Hosting o GitHub Pages**, verificando que el JSON, las fuentes, los íconos y las rutas carguen correctamente.
* [ ] **Repositorio en GitHub:** Repositorio público y limpio (sin `build/` ni `.dart_tool/` en el historial del código fuente), con **commits semánticos** claros (`feat:`, `fix:`, `refactor:`, `docs:`, `test:`) y participación visible del equipo.
* [ ] **`README.md` completo del proyecto:** Debe incluir:
  1. Enlaces al **Deploy en vivo**, **Prototipo en Figma** y **Repositorio en GitHub**, más integrantes y catálogo asignado en clase.
  2. **Evaluación UX y de partida:** Hallazgos previos, prueba con jugadores, evaluación del diseño y métricas/observaciones recogidas.
  3. **Arquitectura y decisiones técnicas:** Estructura del JSON, árbol de `Provider`, uso de `watch`/`read`/`select`, listas `.builder` y componentes reutilizables.
  4. **Guía de ejecución y evaluación de calidad:** Pasos para correr en local/web, resultados de `flutter analyze` y `flutter test`, y límites/mejoras futuras.

---

### Rúbrica del Proyecto Final del Segundo Corte (Nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| ----- | ----- | ----- | ----- | ----- |
| **1. Evaluación UX, mecánica y JSON** | Evaluación previa clara, prueba con jugadores documentada, JSON propio bien estructurado según asignación de clase y tolerante a datos incompletos. | Evaluación básica o JSON con pocas cartas/sin validación defensiva ante campos faltantes. | Sin evaluación ni prueba con usuarios o JSON copiado sin adaptar al catálogo asignado. | No presenta fase 1. |
| **2. Diseño en Figma y UX/UI** | Sistema de diseño coherente, contraste verificado, rejilla adaptable, flujo completo de juego y retroalimentación UX cuidada. | Prototipo funcional pero incompleto en alguna vista o con detalles menores de contraste/espaciado. | Diseño desordenado, sin coherencia visual o desconectado de la app implementada. | No presenta Figma. |
| **3. Desarrollo en Flutter y Clean Code** | Integra modelos con `fromMap`/`copyWith`, lógica pura, `Provider` (`watch`/`read`/`select`), `.builder`, búsqueda y widgets reutilizables; `flutter analyze` limpio y pruebas en `test/`. | Implementa la mayoría de los temas, pero con algún acoplamiento, abuso de `watch` o faltan pruebas/refinamientos. | Errores de ejecución, listas estáticas sin `.builder`, estado desincronizado o código desordenado. | No presenta código funcional. |
| **4. Trabajo en equipo y Git** | Distribución equilibrada del trabajo entre los 2–4 integrantes, repositorio limpio sin carpetas de compilación y commits semánticos claros. | Historial de commits aceptable pero con aporte desigual o mensajes poco descriptivos. | Subida tardía o manual con pocos commits y archivos temporales incluidos. | No entrega repositorio. |
| **5. Despliegue y documentación** | URL de *deploy* activa y sin errores en assets/JSON + `README.md` claro, completo y estructurado con evidencias y análisis. | *Deploy* funcional con fallos menores de carga o documentación parcialmente incompleta. | Enlace de *deploy* roto o `README.md` vacío/genérico. | No realiza despliegue ni documentación. |

---

## Tareas Semanales: "El Mapa de tu App" (Clases 07 a 11)

> **Regla de avance semanal:** Cada semana construye sobre tu avance práctico del curso manteniendo **Clean Code**, **UX/UI**, **Evaluación de app** y **Flutter** conectados. Revisa aquí el checklist de cada sesión y marca tu progreso.

---

### Clase 07: Dart Avanzado, Colecciones y Programación Asíncrona
* **Enfoque:** Funciones de orden superior, closures, colecciones (`where`, `map`, `fold`, `reduce`, `sort`), constructores con nombre, `fromMap`/`toMap`/`copyWith`, `extension`, `Future`/`async/await` y `Stream`.
* **Checklist de verificación:**
  * [ ] Modelo ampliado con constructor con nombre, `fromMap` seguro, `toMap` y `copyWith`.
  * [ ] Criterios de filtrado como closures y ordenamiento inmutable (sin mutar la lista original).
  * [ ] Carga simulada con `Future` (retardo y excepción personalizada) y `Stream` (`async*` / `yield`).
  * [ ] Scripts ejecutados con `dart run`, `flutter analyze` sin errores y tabla de firmas en el `README.md`.

---

### Clase 08: Estado Local, `StatefulWidget`, `setState` y UX/UI
* **Enfoque:** Estado efímero de pantalla, ciclo de vida de `State`, retroalimentación inmediata y redundante, `SnackBar` con *"Deshacer"*, límites de controles y estados vacíos.
* **Checklist de verificación:**
  * [ ] Pantalla convertida a `StatefulWidget` mutando estado solo dentro de `setState`.
  * [ ] Acciones con retroalimentación accesible (ícono relleno/vacío, `tooltip`, *"Deshacer"*, áreas táctiles $\ge 48\text{ dp}$).
  * [ ] Controles con límites protegidos y estado vacío útil con acción de recuperación.
  * [ ] Tabla de interacciones UX/UI, prueba con 2 personas, límites documentados y capturas en `docs/`.

---

### Clase 09: Estado Compartido con `Provider`
* **Enfoque:** Fuente única de verdad con `ChangeNotifier`, `notifyListeners`, `MultiProvider`, `context.watch`, `context.read`, `context.select` y `Consumer`.
* **Checklist de verificación:**
  * [ ] Proveedores `ChangeNotifier` desacoplados de UI y registrados sobre `MaterialApp`.
  * [ ] Estado compartido sincronizado entre pantallas y estado local conservado donde corresponde.
  * [ ] Uso justificado de `watch`, `read`, `select` y `Consumer`, más prueba unitaria con `flutter test`.
  * [ ] Árbol de proveedores, tabla de decisiones, análisis de reconstrucciones y capturas en `docs/`.

---

### Clase 10: Listas Eficientes (`.builder`), Búsqueda y JSON
* **Enfoque:** Carga y decodificación segura de JSON (`jsonDecode` + `fromMap`), `ListView.builder` / `ListView.separated`, `GridView.builder` y búsqueda filtrable.
* **Checklist de verificación:**
  * [ ] Archivo JSON de datos creado, registrado en `pubspec.yaml` y cargado mediante repositorio/servicio.
  * [ ] Listas y cuadrículas perezosas implementadas con navegación fluida al detalle.
  * [ ] Búsqueda en tiempo real con botón de limpiar, combinación de filtros y estado vacío ante 0 coincidencias.
  * [ ] Evaluación de búsqueda/JSON/rendimiento, análisis UX/UI y capturas en `docs/`.

---

### Clase 11: Componentes Reutilizables y Arquitectura Limpia de Widgets
* **Enfoque:** Composición, diseño de API limpia en widgets, reutilización responsable entre vistas, accesibilidad y pruebas de componentes.
* **Checklist de verificación:**
  * [ ] Al menos 3 componentes reutilizables cohesivos en `lib/widgets/` aplicados en el flujo de lista a detalle.
  * [ ] API clara basada en parámetros y *callbacks*, sin lógica de datos acoplada dentro de los widgets.
  * [ ] Prueba de widget ejecutada con `flutter test` y `flutter analyze` sin errores.
  * [ ] Catálogo de componentes, criterio sobre cuándo NO extraer un widget, análisis UX/UI y capturas en `docs/`.