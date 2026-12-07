# Desarrollo Móvil en Flutter — Multimedia Móviles

Repositorio oficial de materiales, talleres y guías del curso **Desarrollo Móvil en Flutter**. A lo largo de las 16 sesiones se estudia **cómo el diseño (UX/UI) define la arquitectura y el código en Flutter, y cómo las capacidades y restricciones técnicas de Flutter retroalimentan el diseño**.

---

## Contenido

1. [Enfoque pedagógico: Diseño ↔ Desarrollo](#enfoque-pedagógico-diseño--desarrollo)
2. [Sistema de evaluación](#sistema-de-evaluación)
3. [Mapa completo de clases (01 a 16)](#mapa-completo-de-clases-01-a-16)
4. [Primer corte: clases 01 a 06](#primer-corte-clases-01-a-06)
5. [Segundo corte: clases 07 a 11](#segundo-corte-clases-07-a-11)
6. [Tercer corte: clases 12 a 16](#tercer-corte-clases-12-a-16)
7. [Proyecto Final](#proyecto-final)
8. [Estructura del repositorio](#estructura-del-repositorio)
9. [Requisitos e instalación](#requisitos-e-instalación)

---

## Enfoque pedagógico: Diseño ↔ Desarrollo

En el desarrollo móvil profesional, el diseño y la programación no ocurren en compartimentos aislados:

- **Cómo el diseño define el código:** La jerarquía visual, los tokens de color/tipografía, la arquitectura de información, los estados de retroalimentación y las transiciones determinan la estructura del árbol de widgets, el tema global, las rutas y la gestión de estado.
- **Cómo el código afecta al diseño:** Los desbordamientos (*overflow*), la diversidad de resoluciones, el ciclo de renderizado, los tiempos de respuesta de red (carga, vacío, error) y el rendimiento de listas obligan a ajustar y validar las decisiones tomadas en Figma.

Cada clase incluye una demostración práctica de esta relación bidireccional y una **Actividad / Tarea** específica.

---

## Sistema de evaluación

La evaluación del curso (y su seguimiento en cada corte) se distribuye en cuatro componentes:

| Componente | Peso | Qué evalúa | Dinámica |
| :--- | :---: | :--- | :--- |
| **Tareas de clase** | **30%** | Aplicación práctica de cada sesión (código + criterio de diseño) | 1 actividad corta por clase (01 a 16) entregada en repositorio |
| **Proyecto Final** | **30%** | Integración completa: diagnóstico UX, Figma, desarrollo en Flutter y despliegue/APK | Entregas progresivas por corte y sustentación final (ver [`Proyecto_Final.md`](./Proyecto_Final.md)) |
| **Parcial (Prueba Técnica)** | **30%** | Dominio individual en vivo sin depender de plantillas | Construcción o refactorización cronometrada en clase (Flutter + criterio visual) |
| **Comportamiento y Participación** | **10%** | Asistencia activa, revisiones entre pares (*critiques* de diseño/código) y trabajo en aula | Seguimiento continuo durante el semestre |

---

## Mapa completo de clases (01 a 16)

| Clase | Tema principal | Eje Diseño ↔ Desarrollo | Corte |
| :---: | :--- | :--- | :---: |
| 01 | Entorno y Dart básico | Modelado de datos vs. densidad de información en pantalla | 1 |
| 02 | Widgets básicos | Anatomía de componentes en Figma vs. árbol de widgets | 1 |
| 03 | Temas y estilizado | Design Tokens y contraste WCAG vs. `ThemeData` global | 1 |
| 04 | Layouts responsivos | Rejillas (4/8/12) y *overflow* vs. `LayoutBuilder` y `MediaQuery` | 1 |
| 05 | Navegación | Flujos de usuario y arquitectura de información vs. rutas y argumentos | 1 |
| 06 | Inputs y formularios | Fricción en formularios y teclado vs. `Form`, validadores y `dispose()` | 1 |
| 07 | Dart avanzado y `async/await` | Filtros, ordenamiento y latencia vs. colecciones y `Future` | 2 |
| 08 | Estado local | Microinteracciones inmediatas vs. `StatefulWidget` y `setState` | 2 |
| 09 | Estado compartido con Provider | Consistencia de estado entre vistas vs. `ChangeNotifier` y `Provider` | 2 |
| 10 | Listas y builders | Catálogos escalables y *aspect ratio* vs. `ListView.builder` y `GridView.builder` | 2 |
| 11 | Componentes reutilizables | Librería de componentes en Figma vs. widgets parametrizados | 2 |
| 12 | APIs, `FutureBuilder` y errores | Estados *Loading / Empty / Error* vs. consumo REST y manejo de excepciones | 3 |
| 13 | Persistencia de datos | Experiencia *offline-first* vs. `shared_preferences` y `sqflite` | 3 |
| 14 | Arquitectura de la aplicación | Evolución visual sin romper lógica vs. separación por capas | 3 |
| 15 | Animaciones | Continuidad espacial y *motion design* vs. `AnimatedContainer` y `Hero` | 3 |
| 16 | Compilación y entrega | Identidad final en dispositivo real vs. APK/AAB firmado | 3 |

---

## Primer corte: clases 01 a 06

**Objetivo:** Dominar el entorno, escribir Dart con soltura y traducir un sistema de diseño (identidad, color, tipografía, rejilla adaptable, navegación y formularios) a una interfaz Flutter limpia y sin desbordamientos.

- **Clase 01 — Entorno y Dart básico:** Configuración de Flutter/Git y fundamentos de Dart (`null safety`, colecciones, funciones y clases) para modelar los datos que alimentan la interfaz.
- **Clase 02 — Widgets básicos:** Construcción del árbol de widgets (`Text`, `Container`, `Row`, `Column`, `Stack`, `Image`, `Icon`) a partir de la estructura visual de Figma.
- **Clase 03 — Temas y estilizado:** Implementación de `ThemeData` (modo claro y oscuro), `ColorScheme` y `TextTheme` respetando contraste accesible ($\ge 4.5:1$).
- **Clase 04 — Layouts responsivos:** Adaptación a móvil y tableta con rejillas de 4, 8 y 12 columnas usando `LayoutBuilder`, `MediaQuery`, `Expanded`, `Flexible` y `Wrap`.
- **Clase 05 — Navegación:** Conexión entre pantallas (`Inicio`, `Detalle`, `Acerca de`), paso tipado de argumentos y retorno con `Navigator.pop` y `SnackBar`.
- **Clase 06 — Inputs y formularios:** Formularios con `Form`, `TextEditingController` liberados en `dispose()`, validadores simples/cruzados y manejo de estados vacíos.

---

## Segundo corte: clases 07 a 11

**Objetivo:** Dotar a la interfaz de lógica real, estado local y compartido, colecciones dinámicas eficientes y una biblioteca propia de componentes reutilizables.

- **Clase 07 — Dart avanzado y `async/await`:** Funciones de orden superior (`map`, `where`, `reduce`), constructores con nombre y simulación de asincronía con `Future` y `Stream`.
- **Clase 08 — Estado local:** Gestión de interacciones inmediatas en pantalla (favoritos, contadores, cambio de vista) mediante `StatefulWidget` y `setState`.
- **Clase 09 — Estado compartido con Provider:** Sincronización de estado global entre múltiples pantallas con `ChangeNotifier`, `ChangeNotifierProvider` y `Consumer`.
- **Clase 10 — Listas y builders:** Renderizado eficiente de colecciones dinámicas en lista y cuadrícula (`ListView.builder` y `GridView.builder`).
- **Clase 11 — Componentes reutilizables:** Extracción de tarjetas, botones, encabezados y estados vacíos a widgets propios configurables que reflejan los componentes de Figma.

---

## Tercer corte: clases 12 a 16

**Objetivo:** Conectar la aplicación con datos remotos y almacenamiento local, estructurarla por capas, enriquecerla con animaciones y compilar el entregable final.

- **Clase 12 — APIs, `FutureBuilder` y manejo de errores:** Consumo de APIs REST (`http`), serialización JSON y diseño explícito de estados de carga, vacío y error.
- **Clase 13 — Persistencia de datos:** Conservación de preferencias y favoritos en el dispositivo con `shared_preferences` y `sqflite`.
- **Clase 14 — Arquitectura de la aplicación:** Organización en capas (`models`, `services`, `providers`, `screens`, `widgets`) y depuración con Flutter DevTools.
- **Clase 15 — Animaciones:** Animaciones implícitas (`AnimatedContainer`, `AnimatedOpacity`) y transiciones compartidas (`Hero`) con propósito funcional.
- **Clase 16 — Compilación y entrega:** Configuración de ícono adaptativo, nombre de paquete, generación de APK/AAB firmado y sustentación.

---

## Proyecto Final

El **Proyecto Final (30%)** consiste en el diagnóstico UX, prototipado en Figma, desarrollo en Flutter con arquitectura limpia y despliegue/compilación de una aplicación móvil real. Consulta todos los requisitos, entregas por corte y rúbrica en [`Proyecto_Final.md`](./Proyecto_Final.md).

---

## Estructura del repositorio

```text
USBAcademic_MultimediaMoviles/
├── README.md
├── Proyecto_Final.md
├── PLANTILLA_CLASE.md
├── Talleres/
│   └── mapas/
├── clase-01-entorno-dart-basico/
│   └── README.md
├── clase-02-widgets-basicos/
│   └── README.md
├── clase-03-temas-estilizado/
│   └── README.md
├── clase-04-layouts-responsivos/
│   └── README.md
├── clase-05-navegacion/
│   └── README.md
├── clase-06-inputs-formularios/
│   └── README.md
├── clase-07-dart-avanzado-async/
│   └── README.md
├── clase-08-estado-local/
│   └── README.md
├── clase-09-estado-compartido-provider/
│   └── README.md
├── clase-10-listas-builders/
│   └── README.md
├── clase-11-componentes-reutilizables/
│   └── README.md
├── clase-12-apis-futurebuilder/
│   └── README.md
├── clase-13-persistencia-datos/
│   └── README.md
├── clase-14-arquitectura/
│   └── README.md
├── clase-15-animaciones/
│   └── README.md
└── clase-16-compilacion-entrega/
    └── README.md
```

---

## Requisitos e instalación

- **Flutter:** 3.35 o superior (`flutter doctor` sin errores críticos)
- **Dart:** 3.x (incluido en el SDK de Flutter)
- **Editor:** VS Code o Android Studio con extensiones oficiales de Flutter y Dart
- **Dispositivo:** Emulador Android o teléfono físico con depuración USB activada

```bash
git clone https://github.com/sgutz96/USBAcademic_MultimediaMoviles.git
cd USBAcademic_MultimediaMoviles
flutter doctor
```
