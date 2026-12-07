# Segundo Corte: Desarrollo de Aplicaciones Móviles con Flutter

Bienvenido al espacio central del **Segundo Corte (Clases 07 a 11)**. Aquí encontrarás la guía del proyecto integrador —una app de juego social desarrollada en **grupos de 2 a 4 personas**, desde cero, con evaluación UX/UI, prototipo en Figma, JSON, listas dinámicas, pruebas, despliegue y documentación— y el seguimiento de las tareas semanales.

Usa este documento como tu **tablero de control y lista de verificación** para coordinar el trabajo en equipo, validar el avance técnico y asegurar una entrega sólida en los cuatro ejes del curso: **Desarrollo con Flutter**, **UX/UI**, **Evaluación de app** y **Clean Code**.

## Estrategia de las prácticas y el proyecto integrador

Las prácticas semanales de las Clases 07 a 11 son ejercicios distintos creados desde cero. Cada clase conserva su propia temática asignada y no continúa automáticamente el proyecto de la semana anterior. El proyecto integrador del juego social se desarrolla **en paralelo**, desde un proyecto nuevo, y aplica las técnicas aprendidas a un producto distinto.

Al finalizar, entrega el proyecto integrador y las evidencias o repositorios de las prácticas semanales claramente identificados.

### Condición transversal de evaluación

Una regla debe comprenderse y completarse; no se califica solo que el botón exista. El prototipo, la interfaz, las interacciones, la accesibilidad, la prueba con usuarios, la arquitectura y el README deben demostrar que la partida puede iniciarse, continuarse, pausarse o recuperarse con claridad en Android.

### Metodología UX obligatoria

1. **Investigar:** revisar dos juegos o dinámicas y observar cómo se inicia, entiende y termina una partida.
2. **Sintetizar:** definir el público, el bucle de juego y los criterios de éxito.
3. **Idear y prototipar:** diseñar estados Figma para configuración, turnos, carta, búsqueda y resultado.
4. **Evaluar:** realizar una prueba breve y una partida con usuarios reales.
5. **Iterar:** registrar ajustes de comprensión, ritmo, legibilidad o recuperación.
6. **Comprobar:** validar la partida final en Android y documentar el caso de pasar una carta.

Una prueba solo cuenta como evidencia si incluye tarea, observación, hallazgo y cambio aplicado.

### Alineación entre prácticas 07–11 y el proyecto

| Clase | Ejercicio distinto desde cero | Aplicación paralela en el juego social |
|---|---|---|
| 07 | Motor lógico de un torneo | Modelo `CartaJuego`, filtros, carga local y streams opcionales |
| 08 | Seguimiento de hábitos con estado local | Estado de turno, ronda, carta actual y acciones |
| 09 | Panel compartido de equipo con Provider | Provider para jugadores, marcador y estado compartido |
| 10 | Explorador de recetas desde JSON | 30+ cartas desde JSON, búsqueda y estado vacío |
| 11 | Componentes reutilizables de finanzas personales | Tarjeta de juego, indicador de ronda y marcador |

---

## Tablero de Control Rápido: ¿Qué deben entregar?

| Entregable | Enfoque | Temática / Alcance | Estado | 
| ----- | ----- | ----- | ----- | 
| **Clase 07** | Dart avanzado, colecciones y asincronía | Lógica pura, closures, `Future`, `Stream` | \[ \] | 
| **Clase 08** | Estado local (`StatefulWidget` y `setState`) | Interacciones locales y retroalimentación UX | \[ \] | 
| **Clase 09** | Estado compartido con `Provider` | `ChangeNotifier`, `watch`, `read`, `select` | \[ \] | 
| **Clase 10** | Listas dinámicas (`.builder`), búsqueda y JSON | Carga desde JSON, filtros y scroll fluido | \[ \] | 
| **Clase 11** | Componentes reutilizables y composición | Widgets modulares, API limpia y pruebas | \[ \] | 
| **Proyecto Final (Corte 2)** | **Juego social gamificado (Flutter + JSON + Provider)** | **Grupos de 2 a 4 personas; modo de juego elegido por el equipo** | \[ \] |

---

## Proyecto Final del Segundo Corte: Juego Social Gamificado en Flutter

### Objetivo

Diseñar y construir, en **grupos de 2 a 4 integrantes**, una aplicación móvil de juego social para usar con **2 a 8 participantes** en fiestas, reuniones, salidas grupales o encuentros casuales. El juego debe ser fácil de iniciar en un solo dispositivo compartido, funcionar sin conexión y usar gamificación —turnos, puntos, rondas, rachas o insignias— para mantener la participación.

Cada equipo elige una temática concreta, por ejemplo trivia por equipos, mímica, retos creativos, preguntas rompehielos o un juego cooperativo. La app debe implementar un flujo jugable completo y los contenidos deben ser voluntarios, inclusivos y seguros: ofrecer siempre una opción para pasar, evitar retos peligrosos, humillantes o que presionen a revelar información privada, y no basar las mecánicas en consumo de alcohol ni en datos de ubicación.

El proyecto se limita a una sesión local en un dispositivo, con contenido desde JSON local. No requiere cuentas, backend, multijugador por internet ni persistencia en base de datos; estos temas no forman parte de las Clases 07–11.

---

### Fases y checklist del proyecto (grupos de 2 a 4 personas)

#### Fase 1: Concepto, reglas y prueba de jugabilidad
Antes de programar, definan el contexto grupal, el bucle de juego y qué hace divertida y clara una ronda:
* [ ] **Equipo y propuesta:** Registrar 2–4 integrantes, responsabilidades y una temática o mecánica diferenciadora. Todos los equipos construyen un juego social; no se depende de un catálogo asignado.
* [ ] **Referencia y evaluación:** Revisar al menos 2 juegos o dinámicas conocidas. Identificar qué facilita o dificulta empezar, entender una consigna, tomar turnos y terminar una partida.
* [ ] **Bucle jugable:** Especificar cómo se inicia una sesión, cómo se determina el turno, cómo se presenta una carta, qué opciones tiene el grupo y cómo se cierra una ronda o partida. El flujo debe incluir entre 2 y 8 participantes.
* [ ] **Gamificación:** Definir al menos 2 elementos medibles (por ejemplo puntos por ronda, marcador por equipo, rachas, insignias o progreso). Completar una consigna puede sumar progreso; pasarla no resta puntos ni expone a la persona.
* [ ] **Prueba rápida:** Probar el prototipo en papel o Figma con 4–6 personas en un contexto de reunión o salida simulada. Registrar dónde hubo dudas y qué ajuste hicieron; no registrar datos personales.
* [ ] **Criterios de éxito:** Definir 3 criterios observables, por ejemplo iniciar una ronda en menos de un minuto, entender la consigna sin explicación adicional y poder pasar/reanudar sin perder el turno.
* [ ] **README:** Documentar público/contexto, reglas, modo de juego, mecánicas de puntuación, observaciones de la prueba y límites de seguridad e inclusión.

#### Fase 2: Diseño y prototipo del flujo
* [ ] **Sistema visual:** Definir color, tipografía de lectura rápida, espaciado y componentes; verificar contraste y estados de interacción. Las consignas y botones deben poder leerse y tocarse cómodamente en un teléfono compartido por el grupo.
* [ ] **Diseño adaptable:** Priorizar el uso alrededor de un teléfono que el grupo comparte; comprobar también tamaños compactos y amplios.
* [ ] **Diseño UX/UI en Figma:** Crear un prototipo navegable de al menos 5 pantallas/estados y compartir el enlace de visualización:
  1. **Inicio y configuración:** modo/categoría y cantidad de jugadores o equipos.
  2. **Turnos o equipos:** nombres opcionales, orden de turnos y acceso a comenzar.
  3. **Ronda activa:** consigna legible, progreso de ronda y acciones claras (completar, pasar y siguiente).
  4. **Explorador de cartas:** búsqueda y filtros por categoría o dificultad.
  5. **Marcador y cierre:** puntos/insignias, resumen de la sesión y opciones de jugar otra ronda o reiniciar.
* [ ] **Flujo prototipado:** Permitir recorrer en Figma desde configuración a partida y resultado, incluyendo el caso de pasar una carta.
* [ ] **Prueba del prototipo:** Validar con 4–6 personas y documentar al menos un cambio aplicado por comprensión, ritmo o legibilidad.

#### Fase 3: Desarrollo en Flutter (Clases 07–11)
La aplicación debe crearse desde cero (`flutter create`), reflejar el flujo diseñado y permitir jugar una sesión completa sin conexión:
* [ ] **Arquitectura limpia y modular:** Organizar el código en carpetas claras (`lib/models/`, `lib/data/`, `lib/logic/`, `lib/providers/`, `lib/widgets/`, `lib/screens/`, `lib/theme/`, `lib/layout/`).
* [ ] **Modelo y lógica (Clase 07):** Crear un modelo tipado (por ejemplo `CartaJuego`) con parseo seguro `fromMap`, `toMap`/`copyWith`, filtros y ordenamientos que no muten la lista base, y carga local asíncrona con `Future` y estados de error explícitos. Como extensión, representar eventos o turnos progresivos con `Stream`.
* [ ] **Sesión jugable (Clase 08):** Usar estado local para el modo, ronda y carta actual. Implementar acciones inequívocas para completar, pasar y avanzar; pasar no penaliza y las acciones que alteren el marcador se pueden deshacer cuando aplique.
* [ ] **Estado compartido (Clase 09):** Gestionar con `Provider` el marcador, jugadores/equipos y elementos favoritos que se consultan desde más de una pantalla. Mantener el estado puramente visual en la pantalla y usar `watch`, `read` y `select` según corresponda.
* [ ] **Cartas y colecciones (Clase 10):** Incluir al menos **30 cartas originales** en JSON local, con campos documentados (id, categoría, consigna y nivel o puntos). Cargar y validar los datos, manejar JSON vacío/inválido y usar `.builder` para explorar y jugar con colecciones.
* [ ] **Búsqueda y filtros:** Filtrar por texto y categoría; mostrar resultados vacíos con una acción para limpiar o cambiar criterios.
* [ ] **Componentes reutilizables (Clase 11):** Crear al menos 3 widgets cohesivos (por ejemplo `TarjetaJuego`, `IndicadorRonda`, `MarcadorEquipo`, `EstadoVacioJuego`) con API tipada y sin lógica de carga de datos dentro del componente.
* [ ] **Calidad:** Ejecutar `flutter analyze` y `flutter test`; incluir pruebas para reglas de puntuación, parseo de JSON o un componente interactivo.

#### Fase 4: Evaluación, evidencias y documentación
* [ ] **Prueba de juego:** Hacer una partida completa con 4–6 personas. Revisar comprensión de turnos, legibilidad, duración, marcador y opción de pasar; registrar observaciones y cambios.
* [ ] **Pruebas de implementación:** Ejecutar `flutter analyze` y `flutter test`, probar el flujo completo y registrar los casos de reglas, carga JSON y estados vacíos.
* [ ] **Trabajo en Git:** Mantener al menos **8 commits semánticos** repartidos durante el proyecto, con contribuciones del equipo. El historial debe mostrar implementación (`feat:`), pruebas (`test:`), correcciones hechas tras probar (`fix:`), refactorización (`refactor:`) y documentación (`docs:`); no se aceptan commits vacíos ni un único commit final.
* [ ] **Repositorio en GitHub:** Público y limpio (sin `build/` ni `.dart_tool/` en el historial del código fuente), con ramas o autores que permitan identificar el trabajo colaborativo.
* [ ] **APK obligatorio:** Ejecutar `flutter build apk --release`, instalar el APK en Android y probar una partida completa en un dispositivo real o emulador. Verificar configuración, turnos, marcadores, pasar carta, reinicio y estados vacíos.
* [ ] **Despliegue web:** Ejecutar `flutter build web` y publicar la app en una URL accesible (por ejemplo, GitHub Pages, Firebase Hosting, Netlify o Vercel). Verificar desde la URL el inicio de juego, carga de JSON, navegación y assets como comprobación complementaria.
* [ ] **`README.md` completo del proyecto:** Debe incluir:
  1. Integrantes, propósito, público/contexto, modo de juego y reglas de seguridad/inclusión.
  2. Enlaces al prototipo Figma, repositorio GitHub y deploy funcional.
  3. Resultados de evaluación UX y prueba de juego, con ajustes realizados.
  4. Esquema JSON, diagrama de proveedores, componentes reutilizables y decisiones de estado.
  5. Instrucciones de ejecución y resultados de `flutter analyze`, `flutter test` y pruebas manuales.
  6. Resumen del historial de commits de implementación, pruebas y correcciones.
  7. Versión del APK, dispositivo o emulador utilizado, pasos de instalación y resultado de una partida completa en release.

---

### Rúbrica del proyecto (nota máxima de 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| ----- | ----- | ----- | ----- | ----- |
| **1. Concepto y experiencia de juego** | Reglas claras y partida completa; ritmo adecuado para reunión/salida, turnos comprensibles, opción de pasar y juego inclusivo. | El juego funciona, pero hay dudas puntuales en reglas, ritmo o recuperación. | No se entiende cómo iniciar, continuar o terminar una ronda. | No presenta juego. |
| **2. Gamificación y gestión del estado** | Puntos/progreso aportan al juego; estado local y compartido tienen límites claros y se sincronizan entre vistas. | Mecánicas presentes con alguna inconsistencia o estado redundante. | Marcador desincronizado, puntuación arbitraria o no existe progreso de juego. | No implementa estado jugable. |
| **3. Datos, listas y componentes** | 30+ cartas propias desde JSON validado, búsqueda/filtros y listas `.builder`; componentes reutilizables con pruebas. | La mayoría funciona, pero falta una validación, filtro, prueba o reutilización clara. | Datos estáticos incrustados en widgets, errores al cargar o listas no funcionales. | No presenta catálogo jugable. |
| **4. Evaluación, equipo, Git y pruebas** | Prueba documentada con jugadores, responsabilidades visibles, al menos 8 commits semánticos que incluyen implementación/pruebas/correcciones y pruebas automatizadas ejecutadas. | Prueba o historial aceptable, pero faltan commits de pruebas/correcciones o no se distingue el aporte del equipo. | Sin prueba de juego, sin pruebas automatizadas o historial insuficiente/desordenado. | No presenta repositorio ni pruebas. |
| **5. UX/UI, accesibilidad, Android y documentación** | Prototipo y flujo probados, contraste/etiquetas/controles accesibles, ajustes registrados, APK instalado y probado y README completo. | Evidencias menores faltantes de APK, Figma, pruebas de usuarios o accesibilidad. | No hay instalación Android verificable, prueba útil o prototipo navegable. | No presenta documentación, Android ni flujo probado. |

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