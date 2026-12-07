# Proyecto 2. Juego social gamificado

## Segundo corte: Desarrollo de Aplicaciones Móviles con Flutter
**Clases 07 a 11 · Trabajo en equipos de 2 a 4 integrantes**

---

## 1. Descripción del proyecto

Diseñar y desarrollar desde cero una aplicación móvil de juego social para utilizar en fiestas, reuniones, salidas grupales o encuentros casuales. La aplicación debe permitir que un grupo de **2 a 8 participantes** comparta un dispositivo Android para jugar una sesión completa, de manera clara, ágil, inclusiva y preferiblemente sin conexión.

Cada equipo propondrá una temática y una mecánica propia. Algunas posibilidades son trivia por equipos, mímica, retos creativos, preguntas rompehielos, desafíos de observación o un juego cooperativo. La propuesta debe tener una identidad reconocible y reglas que puedan comprenderse sin que una persona tenga que explicar constantemente cómo funciona.

El proyecto integra los contenidos de Flutter, Dart, UX/UI, evaluación de aplicaciones y Clean Code trabajados entre las clases 07 y 11. Se desarrolla en paralelo a los ejercicios semanales: **las prácticas de clase son ejercicios independientes y no continúan automáticamente el proyecto integrador**.

## 2. Objetivo general

Diseñar, prototipar, implementar y evaluar un juego social gamificado en Flutter, aplicando modelos de datos, gestión de estado local y compartido con Provider, contenido desacoplado en JSON, componentes reutilizables y pruebas con usuarios reales.

## 3. Resultados de aprendizaje

Al finalizar, el equipo deberá demostrar que puede:

- Investigar un contexto de uso social y reconocer necesidades de los participantes.
- Definir reglas, turnos, puntuación, progreso y condiciones de cierre.
- Diseñar un User Flow que represente una partida completa, incluidos los casos alternativos.
- Prototipar en Figma los principales estados e interacciones del juego.
- Construir modelos tipados y separar datos, reglas, estado y presentación.
- Gestionar el estado local de una partida y el estado compartido con Provider.
- Cargar, validar, buscar y filtrar contenido almacenado en JSON local.
- Incorporar una alternativa para pasar una actividad sin penalización ni presión.
- Validar la comprensión de las reglas y la experiencia mediante pruebas con usuarios.
- Documentar las decisiones de diseño, arquitectura, pruebas e instalación.

---

## 4. Alcance y condiciones del juego

### 4.1 Requisitos funcionales obligatorios

- La sesión debe admitir entre **2 y 8 participantes**.
- El juego debe poder ejecutarse en un único dispositivo compartido.
- Debe existir un flujo completo: configuración, inicio, turnos o rondas, actividad, resultado y opción de volver a jugar o reiniciar.
- Las reglas deben explicar cómo se juega, cómo se avanza y cómo termina la partida.
- La aplicación debe ofrecer una acción visible para **pasar una actividad**.
- Pasar una actividad no debe restar puntos, avergonzar ni exponer a la persona.
- Deben existir mecánicas de gamificación justificadas, como puntos, rondas, progreso, rachas, insignias o marcador por equipos.
- El contenido debe estar separado de la lógica del juego y almacenado en archivos JSON locales.
- La sesión debe funcionar sin conexión a internet.
- Debe existir una forma clara de volver atrás, continuar o reiniciar cuando corresponda.

### 4.2 Límites del alcance

El proyecto se concentra en una sesión local en un dispositivo. No se exige:

- Registro de usuarios ni autenticación.
- Backend, base de datos remota o sincronización en la nube.
- Multijugador por internet.
- Geolocalización.
- Persistencia compleja de perfiles o cuentas.

La persistencia local de preferencias o historial puede incorporarse cuando tenga una utilidad clara y el equipo pueda justificarla, pero no debe desplazar la implementación del ciclo principal de juego.

### 4.3 Seguridad, inclusión y participación voluntaria

El juego debe ser apropiado para un contexto grupal amplio:

- Las actividades deben ser voluntarias y permitir pasar.
- No incluir retos peligrosos, humillantes, discriminatorios o que presionen a revelar información privada.
- No basar las mecánicas en el consumo de alcohol u otras sustancias.
- Evitar que la puntuación castigue la decisión de no participar en una actividad.
- Usar lenguaje claro, respetuoso y comprensible.
- Asegurar que los controles sean legibles y cómodos en un teléfono compartido.
- No solicitar ni almacenar datos personales que no sean necesarios.

---

## 5. Fase 1. Investigación y definición del concepto

Antes de programar, el equipo debe definir para quién es el juego, en qué contexto se utilizará y qué experiencia quiere producir.

### 5.1 Contexto de uso

Describir el escenario principal:

- ¿Se jugará en fiestas, reuniones familiares, encuentros entre amigos, actividades académicas u otro contexto?
- ¿Cuántas personas suelen participar?
- ¿El dispositivo estará en manos de una persona o circulará entre participantes?
- ¿Las personas conocerán las reglas previamente?
- ¿Qué duración aproximada tendrá una partida?
- ¿Qué condiciones pueden interrumpir el juego?

### 5.2 Investigación de referentes

Analizar al menos **dos juegos o dinámicas de referencia**. Pueden ser aplicaciones, juegos de mesa o actividades presenciales.

| Referente | Cómo inicia | Cómo se entiende una actividad | Turnos y ritmo | Qué funciona | Qué se podría mejorar |
|---|---|---|---|---|---|
| Referente 1 | | | | | |
| Referente 2 | | | | | |

La investigación debe ayudar a tomar decisiones. No basta con recopilar capturas: cada hallazgo debe relacionarse con una decisión del proyecto.

### 5.3 Definición del concepto

Documentar:

- Nombre provisional del juego.
- Descripción breve de la experiencia.
- Público y contexto de uso.
- Número mínimo y máximo de participantes.
- Modalidad: individual por turnos, equipos o cooperativa.
- Objetivo de una partida.
- Elemento diferenciador frente a los referentes.
- Duración estimada de una sesión.

### 5.4 Reglas y mecánicas

Distinguir explícitamente los siguientes elementos:

| Elemento | Pregunta que debe resolver el equipo |
|---|---|
| Reglas | ¿Qué debe hacer el grupo y qué condiciones debe respetar? |
| Turnos | ¿Quién juega y cómo se determina el siguiente participante o equipo? |
| Actividad | ¿Qué debe hacer, responder o decidir quien tiene el turno? |
| Puntuación | ¿Cuándo se suman puntos y quién los recibe? |
| Progreso | ¿Cómo se representa el avance de una ronda o partida? |
| Cierre | ¿Cuándo termina la partida y cómo se muestran los resultados? |
| Pasar | ¿Cómo se omite una actividad y qué ocurre después? |
| Recuperación | ¿Qué sucede si se toca una opción por error o se interrumpe la sesión? |

Las reglas deben ser consistentes y verificables. Si el equipo utiliza puntos, debe explicar qué comportamiento representan y evitar que el marcador contradiga la participación voluntaria.

### 5.5 Criterios de éxito

Definir al menos tres criterios observables. Por ejemplo:

- Un grupo puede configurar e iniciar una partida sin ayuda externa.
- Una persona comprende qué debe hacer al leer la actividad.
- El grupo puede pasar una actividad y continuar sin perder el estado de la partida.
- El marcador refleja correctamente las acciones realizadas.
- El grupo puede identificar cuándo termina una ronda o la partida.

---

## 6. Fase 2. User Flow y diseño de experiencia

### 6.1 User Flow de una partida completa

Crear un diagrama que represente el recorrido desde que se abre la aplicación hasta que termina una partida. Debe contemplar como mínimo:

1. Inicio del juego.
2. Selección del modo o categoría.
3. Configuración de participantes o equipos.
4. Revisión breve de las reglas.
5. Inicio de la partida.
6. Identificación del turno.
7. Presentación de una actividad o carta.
8. Decisión: completar o pasar.
9. Actualización del estado y del marcador, si aplica.
10. Avance al siguiente turno o ronda.
11. Resultado y cierre.
12. Opción de jugar otra vez o volver al inicio.

Incluir rutas alternativas para pasar una actividad, confirmar una acción, deshacer cuando corresponda, quedarse sin actividades disponibles y reiniciar.

### 6.2 Arquitectura de información y pantallas

El prototipo debe incluir, como mínimo, los siguientes estados:

| Pantalla o estado | Contenido esperado |
|---|---|
| Inicio | Identidad del juego y acceso para comenzar |
| Configuración | Modo, categoría y número de participantes |
| Participantes/equipos | Nombres opcionales y orden de juego |
| Reglas | Explicación breve y accesible de cómo jugar |
| Partida activa | Turno actual, actividad, progreso y acciones |
| Exploración de contenido | Búsqueda y filtros por categoría u otro criterio |
| Marcador | Puntos, progreso o estado de equipos |
| Resultado | Resumen y opciones para repetir o reiniciar |

Las pantallas pueden combinarse si el flujo se mantiene claro. Lo importante es que el prototipo cubra el ciclo completo, no alcanzar un número de pantallas por sí mismo.

### 6.3 Requisitos de UX/UI

- Jerarquía visual clara: la actividad y la acción principal deben destacar.
- Tipografía legible a distancia razonable en un dispositivo compartido.
- Contraste suficiente entre texto, fondo y controles.
- Botones con etiquetas comprensibles, no solo íconos ambiguos.
- Áreas táctiles cómodas; como referencia, procurar al menos 48 dp.
- Estados diferenciados para carga, contenido vacío, error y partida finalizada.
- Confirmación para acciones que puedan reiniciar o descartar el avance.
- Retroalimentación inmediata al completar, pasar o avanzar.
- Evitar animaciones o efectos que retrasen innecesariamente el ritmo del grupo.

### 6.4 Inclusión: pasar una actividad

La opción **Pasar** debe estar disponible durante la actividad, ser fácil de encontrar y no exigir una justificación.

Definir y prototipar:

- Dónde aparece la acción.
- Qué mensaje confirma que la actividad se omitió.
- Si se registra como actividad pasada o simplemente se avanza.
- Cómo se conserva el turno, la ronda y el marcador.
- Cómo se evita que pasar se interprete como fracaso.

La decisión de pasar no debe generar una penalización ni revelar información sobre la persona.

---

## 7. Fase 3. Prototipo en Figma

Crear un prototipo navegable que permita recorrer una partida completa. Debe representar:

- Configuración inicial.
- Selección o registro de participantes.
- Explicación de reglas.
- Presentación de actividad.
- Acciones de completar y pasar.
- Cambio de turno.
- Actualización del marcador o progreso.
- Resultado y reinicio.

El enlace de Figma debe permitir revisar el prototipo. Mantener consistencia entre componentes, tipografía, color, espaciado y estados.

### Prueba de comprensión del prototipo

Realizar una prueba breve con personas que no hayan diseñado el juego. No explicarles cada paso antes de observarlas.

| Tarea | Qué observar | Resultado |
|---|---|---|
| Configurar una partida | Si encuentran el inicio y completan la configuración | |
| Explicar qué deben hacer | Si comprenden las reglas y la actividad | |
| Pasar una actividad | Si identifican la opción y entienden qué sucede | |
| Avanzar al siguiente turno | Si comprenden quién juega después | |
| Consultar el resultado | Si interpretan el marcador y el cierre | |

Registrar al menos:

- Dudas o errores observados.
- Pantalla o interacción donde ocurrieron.
- Cambio realizado en el diseño.
- Razón por la que el cambio mejora la comprensión o el ritmo.

Una prueba cuenta como evidencia cuando incluye **tarea, observación, hallazgo y cambio aplicado**.

---

## 8. Fase 4. Desarrollo en Flutter

La aplicación debe crearse desde cero y mantener correspondencia entre el prototipo aprobado y la implementación.

### 8.1 Estructura sugerida

```text
lib/
├── models/
│   ├── carta_juego.dart
│   ├── jugador.dart
│   └── partida.dart
├── data/
│   ├── game_content_repository.dart
│   └── json_loader.dart
├── logic/
│   ├── game_rules.dart
│   └── turn_manager.dart
├── providers/
│   └── game_provider.dart
├── screens/
│   ├── home_screen.dart
│   ├── setup_screen.dart
│   ├── game_screen.dart
│   ├── content_screen.dart
│   └── results_screen.dart
├── widgets/
│   ├── game_card.dart
│   ├── turn_indicator.dart
│   └── score_board.dart
└── theme/
    └── app_theme.dart

assets/
└── data/
    └── cartas.json

test/
```

La estructura puede adaptarse al concepto, pero debe conservar una separación comprensible entre modelos, datos, reglas, estado y presentación.

### 8.2 Modelos de datos

Crear modelos tipados que representen los elementos reales del juego. Como referencia:

- `CartaJuego`: identificador, categoría, consigna y nivel o valor.
- `Jugador`: identificador, nombre opcional y datos necesarios para el turno.
- `Partida`: modo, participantes, ronda, turno, estado y marcador.

Los modelos deben incluir parseo seguro desde JSON (`fromMap` o equivalente) y métodos de serialización cuando sean necesarios. Evitar mapas dinámicos dispersos por los widgets.

### 8.3 Motor de turnos y reglas

Separar las reglas del código visual. La lógica debe resolver:

- Quién tiene el turno actual.
- Cómo avanza al siguiente participante o equipo.
- Cuándo comienza o termina una ronda.
- Cómo se actualizan los puntos.
- Qué ocurre al completar o pasar una actividad.
- Cómo se detecta el final de la partida.
- Cómo se reinicia una sesión.

Las reglas deben poder probarse sin tener que renderizar una pantalla. Evitar que la misma regla esté duplicada en varios widgets.

### 8.4 Estado local y Provider

Utilizar el estado local (`StatefulWidget` y `setState`) para interacciones que solo afectan una pantalla. Utilizar `Provider` y `ChangeNotifier` para el estado compartido que consultan varias vistas, por ejemplo:

- Participantes y equipos.
- Turno actual y ronda.
- Actividad actual.
- Marcador y progreso.
- Preferencias de la sesión, si corresponde.

Aplicar `context.watch`, `context.read`, `context.select` o `Consumer` según la necesidad. Documentar qué estado es local y cuál es compartido, evitando mantener dos fuentes de verdad para el mismo dato.

### 8.5 Datos JSON separados de la lógica

El contenido del juego debe estar en uno o varios archivos JSON locales y cargarse mediante una capa de datos o repositorio.

Ejemplo de estructura ilustrativa:

```json
[
  {
    "id": "actividad_001",
    "categoria": "rompehielos",
    "consigna": "Describe una habilidad que te gustaría aprender.",
    "nivel": "facil"
  }
]
```

Requisitos:

- Registrar los archivos en `pubspec.yaml`.
- Cargar el contenido de forma asíncrona cuando corresponda.
- Validar campos obligatorios y tipos.
- Gestionar archivos vacíos o JSON inválido.
- Mostrar estados de carga, error y lista vacía.
- Implementar búsqueda y filtros por texto o categoría.
- No escribir las consignas directamente dentro de los widgets.
- Mantener la lógica de puntuación y turnos fuera del archivo de contenido.

### 8.6 Cantidad de contenido: requisito flexible

La calidad del ciclo de juego tiene prioridad sobre la cantidad de cartas.

- **Requisito mínimo:** incluir un conjunto suficiente de actividades originales para demostrar el flujo, la búsqueda, los filtros, los estados vacíos y una partida repetible. Como referencia de alcance, se recomienda comenzar con **12 a 15 actividades bien diseñadas**.
- **Meta recomendada:** ampliar el catálogo a **30 o más actividades originales** si el tiempo y la calidad de las pruebas lo permiten.
- **Meta de excelencia:** 30 o más actividades originales, variadas, revisadas y organizadas en categorías, sin sacrificar la calidad de interacción, accesibilidad, pruebas o arquitectura.

No se calificará mejor un catálogo extenso si las reglas no se entienden, el juego se rompe o las actividades son repetitivas. El equipo debe justificar la cantidad final de contenido y demostrar que el conjunto disponible permite probar el juego correctamente.

### 8.7 Componentes reutilizables

Implementar al menos tres componentes reutilizables y cohesivos, por ejemplo:

- `TarjetaJuego`.
- `IndicadorTurno`.
- `IndicadorRonda`.
- `MarcadorEquipo`.
- `EstadoVacioJuego`.

Cada componente debe tener una API clara basada en parámetros y callbacks. No debe encargarse de cargar JSON ni contener reglas centrales de la partida.

### 8.8 Persistencia local (cuando corresponda)

La persistencia no es el núcleo obligatorio del proyecto. Puede añadirse si resuelve una necesidad concreta, por ejemplo:

- Recordar preferencias de configuración.
- Conservar un historial breve de partidas.
- Recuperar una sesión interrumpida.

Si se implementa, documentar qué se guarda, cuándo se actualiza y cómo se reinicia o elimina. No guardar nombres u otros datos personales si no son necesarios. No incorporar persistencia compleja a costa del flujo principal.

---

## 9. Fase 5. Pruebas y evaluación con usuarios

### 9.1 Pruebas funcionales

Como mínimo, validar:

- Configuración con el mínimo y máximo de participantes.
- Inicio de partida.
- Orden correcto de turnos.
- Avance entre actividades.
- Acción de completar.
- Acción de pasar sin penalización.
- Actualización correcta del marcador.
- Cierre y reinicio de partida.
- Búsqueda, filtros y ausencia de resultados.
- Carga de JSON válido, vacío e inválido.
- Recuperación ante acciones no permitidas o estados límite.

### 9.2 Pruebas de comprensión de reglas

Pedir a participantes que expliquen con sus propias palabras:

- Qué objetivo tiene el juego.
- Qué deben hacer durante su turno.
- Cómo se obtienen puntos o progreso.
- Qué sucede cuando pasan una actividad.
- Cómo saben que la partida terminó.

Registrar si responden correctamente sin ayuda. Si hay confusión, ajustar el texto, la jerarquía visual o el flujo y repetir la prueba.

### 9.3 Prueba de partida completa

Realizar al menos una partida con usuarios reales, idealmente con un grupo de 4 a 6 personas. Observar:

- Tiempo necesario para iniciar.
- Comprensión de las reglas.
- Claridad de turnos.
- Legibilidad de las actividades.
- Ritmo y duración.
- Uso de completar y pasar.
- Comprensión del marcador.
- Errores, interrupciones y recuperación.

No es necesario recopilar datos personales. La evidencia puede consistir en una tabla de observaciones, conclusiones y cambios implementados.

### 9.4 Pruebas técnicas

Ejecutar y documentar:

```bash
flutter analyze
flutter test
```

Incluir pruebas unitarias para reglas de turnos y puntuación, parseo de JSON y/o transiciones del estado. Añadir pruebas de widgets para componentes o interacciones relevantes.

---

## 10. Hitos obligatorios por semana

Los hitos se entregan progresivamente. Cada entrega debe incluir evidencia verificable en el repositorio o en la documentación.

| Semana | Hito | Evidencias y criterios |
|---|---|---|
| **07** | Concepto, reglas y arquitectura del juego | Contexto de uso, referentes, concepto, reglas, mecánicas, User Flow inicial, modelos propuestos y estructura de carpetas. |
| **08** | Prototipo de interacción | Figma navegable con ciclo completo, configuración, actividad, completar/pasar, turnos y resultado. Evidencia de prueba de comprensión y ajustes. |
| **09** | Motor de turnos y estado compartido | Modelos principales, reglas separadas de UI, avance de turnos, estado local y Provider para los datos compartidos. Pruebas iniciales. |
| **10** | Contenido, búsqueda y componentes | JSON local desacoplado, carga y validación, búsqueda/filtros, estados vacíos y al menos tres componentes reutilizables. |
| **11** | Prueba con usuarios y versión funcional | Partida completa funcional, prueba con usuarios, ajustes derivados de hallazgos, `flutter analyze`, `flutter test`, APK y documentación final. |

### Detalle de los hitos

#### Semana 07 — Concepto, reglas y arquitectura

- [ ] Equipo de 2 a 4 integrantes y distribución de responsabilidades.
- [ ] Contexto de uso y público definidos.
- [ ] Dos referentes analizados.
- [ ] Concepto y modalidad del juego documentados.
- [ ] Reglas, turnos, puntuación, progreso y cierre definidos.
- [ ] Opción para pasar descrita.
- [ ] User Flow inicial.
- [ ] Modelos y arquitectura inicial propuestos.

#### Semana 08 — Prototipo de interacción

- [ ] Sistema visual y componentes principales.
- [ ] Prototipo Figma navegable.
- [ ] Ciclo completo desde configuración hasta resultado.
- [ ] Interacción para completar y pasar.
- [ ] Cambio de turno y marcador representados.
- [ ] Prueba de comprensión con usuarios.
- [ ] Hallazgos y cambios registrados.

#### Semana 09 — Motor de turnos y estado compartido

- [ ] Proyecto Flutter creado.
- [ ] Modelos tipados implementados.
- [ ] Reglas del juego separadas de la interfaz.
- [ ] Motor de turnos funcional.
- [ ] Estado local aplicado a interacciones de pantalla.
- [ ] Provider implementado para estado compartido.
- [ ] Pruebas iniciales de turnos y puntuación.

#### Semana 10 — Contenido, búsqueda y componentes

- [ ] JSON local creado y registrado en `pubspec.yaml`.
- [ ] Repositorio o servicio de carga implementado.
- [ ] Validación y manejo de errores.
- [ ] Búsqueda y filtros funcionales.
- [ ] Estado vacío con acción de recuperación.
- [ ] Al menos tres componentes reutilizables.
- [ ] Cantidad de contenido justificada según el alcance.

#### Semana 11 — Prueba con usuarios y versión funcional

- [ ] Partida completa funcional en Android.
- [ ] Prueba de juego con usuarios reales.
- [ ] Prueba específica de comprensión de reglas.
- [ ] Prueba de la opción pasar.
- [ ] Ajustes implementados a partir de hallazgos.
- [ ] `flutter analyze` y `flutter test` ejecutados.
- [ ] APK generado e instalado.
- [ ] README y evidencias completos.
- [ ] Repositorio actualizado y organizado.

---

## 11. Organización del repositorio y documentación

El repositorio de GitHub debe ser público y permitir revisar el proceso de desarrollo.

### Requisitos de Git

- Mantener al menos **8 commits semánticos** distribuidos durante el proyecto.
- El historial debe mostrar avances reales de implementación, pruebas, correcciones, refactorización y documentación.
- Usar mensajes descriptivos, por ejemplo: `feat: agregar motor de turnos`, `test: validar puntuacion al completar actividad`, `fix: conservar turno al pasar carta`.
- No se aceptan commits vacíos ni un único commit final.
- Identificar la contribución de los integrantes mediante el historial de trabajo.
- No incluir `build/`, `.dart_tool/`, archivos temporales, credenciales ni secretos en el repositorio.

### Estructura sugerida de documentación

```text
docs/
├── investigacion.md
├── referentes.md
├── reglas_del_juego.md
├── user_flow.md
├── arquitectura.md
├── pruebas_ux.md
├── pruebas_tecnicas.md
└── evidencias/
```

### Contenido obligatorio del README.md

1. Nombre y descripción del juego.
2. Integrantes y responsabilidades.
3. Público, contexto y número de participantes.
4. Reglas, turnos, puntuación, progreso y condición de cierre.
5. Explicación de la opción para pasar.
6. Enlace al prototipo Figma.
7. User Flow y decisiones de UX/UI.
8. Estructura de JSON y ejemplo de un elemento.
9. Arquitectura, modelos, lógica y Provider.
10. Componentes reutilizables.
11. Instrucciones para instalar dependencias y ejecutar el proyecto.
12. Resultados de `flutter analyze` y `flutter test`.
13. Protocolo, hallazgos y ajustes de las pruebas con usuarios.
14. Cantidad y organización del contenido, con justificación.
15. Instrucciones de instalación del APK y evidencia de una partida en Android.

---

## 12. Entrega final

La entrega final debe incluir:

- [ ] **APK** de versión funcional, instalado y probado en Android.
- [ ] **Repositorio GitHub** público, organizado y con historial de commits.
- [ ] **Prototipo Figma** navegable y enlace accesible.
- [ ] **Documentación** de concepto, reglas, User Flow y arquitectura.
- [ ] **Datos JSON** separados de la lógica del juego.
- [ ] **Pruebas técnicas** y resultados de análisis.
- [ ] **Pruebas con usuarios** y cambios realizados.
- [ ] **Evidencia** de una partida completa, incluida la opción de pasar.
- [ ] **Sustentación** de decisiones de diseño, mecánicas y arquitectura.

### Construcción e instalación del APK

Como mínimo:

```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --release
```

Instalar el APK generado en un dispositivo Android o emulador y verificar el ciclo completo. Documentar el dispositivo o emulador, la versión probada y los resultados.

El despliegue web puede presentarse como evidencia complementaria si el proyecto y sus recursos son compatibles, pero no reemplaza el APK ni la validación en Android.

---

## 13. Rúbrica de evaluación

**Nota máxima: 5.0**

| Criterio | Excelente | Aceptable | Insuficiente |
|---|---|---|---|
| **1. Concepto, reglas y experiencia** | Concepto pertinente; reglas, turnos y cierre claros; partida completa y ritmo adecuado al contexto. | El juego funciona, pero existen dudas puntuales o inconsistencias. | No se comprende cómo iniciar, jugar o terminar. |
| **2. UX/UI, Figma e inclusión** | User Flow completo; prototipo coherente; opción pasar visible; interfaz legible y accesible; pruebas y ajustes documentados. | Prototipo funcional con problemas menores o evidencia parcial. | Flujo incompleto, opción pasar ausente o interfaz difícil de comprender. |
| **3. Arquitectura y estado** | Modelos claros; reglas desacopladas; estado local y compartido bien delimitados; Provider consistente. | Arquitectura funcional con acoplamientos o redundancias menores. | Lógica dispersa en widgets o estado inconsistente. |
| **4. JSON, búsqueda y componentes** | Datos externos validados; carga y errores controlados; búsqueda/filtros y componentes reutilizables funcionales. El contenido es suficiente y de calidad. | La mayoría funciona, con validaciones, filtros o reutilización incompletos. | Contenido incrustado en la UI, errores de carga o funciones centrales ausentes. |
| **5. Pruebas, Android y documentación** | Pruebas técnicas y con usuarios; cambios derivados de hallazgos; APK instalado; README, repositorio y sustentación completos. | Entrega funcional con algunas evidencias faltantes. | Sin validación suficiente, APK verificable o documentación útil. |

La cantidad de cartas se valora según la meta de alcance declarada. **No reemplaza la calidad de las reglas, la interacción, la arquitectura ni las pruebas.** Alcanzar 30 o más actividades puede considerarse un indicador de excelencia cuando el resto del proyecto está resuelto.

---

## 14. Sustentación

Cada equipo debe presentar una demostración breve que incluya:

1. Problema, contexto y público del juego.
2. Referentes investigados y decisiones tomadas.
3. Explicación de las reglas y mecánicas.
4. Recorrido por el prototipo Figma.
5. Demostración de una partida funcional en Flutter.
6. Ejemplo de completar y pasar una actividad.
7. Explicación de modelos, JSON, motor de turnos y Provider.
8. Resultados de pruebas con usuarios y mejoras aplicadas.
9. Instalación y funcionamiento del APK.

Todos los integrantes deben poder explicar las decisiones principales y reconocer las partes del código en las que participaron.

---

## 15. Checklist final del equipo

- [ ] El juego responde a un contexto de uso concreto.
- [ ] Las reglas se entienden sin explicación constante.
- [ ] El User Flow cubre una partida completa.
- [ ] El prototipo Figma representa los estados principales.
- [ ] Se puede completar o pasar una actividad.
- [ ] Pasar no penaliza ni expone a la persona.
- [ ] El motor de turnos y las reglas están separados de la UI.
- [ ] Provider administra el estado compartido necesario.
- [ ] El contenido se carga desde JSON.
- [ ] La búsqueda, los filtros y los estados vacíos funcionan.
- [ ] Hay al menos tres componentes reutilizables.
- [ ] Se realizaron pruebas de comprensión y una partida con usuarios.
- [ ] Se aplicaron mejoras a partir de los hallazgos.
- [ ] `flutter analyze` y `flutter test` se ejecutaron.
- [ ] El APK fue instalado y probado.
- [ ] El repositorio, README y sustentación están completos.

**Principio central del proyecto:** primero debe funcionar y comprenderse una partida completa. La cantidad de contenido, los efectos visuales y las funciones adicionales solo aportan valor cuando fortalecen esa experiencia.
