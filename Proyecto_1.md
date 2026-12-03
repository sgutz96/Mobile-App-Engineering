# 🚀 Primer Corte: Desarrollo de Aplicaciones Móviles con Flutter

Bienvenido al espacio central del **Primer Corte (Clases 01 a 06)**. Aquí encontrarás el mapa completo de tus entregables: tanto el **Trabajo General del Corte** (donde rediseñarás una aplicación real con investigación UX, prototipo en Figma, desarrollo en Flutter y despliegue) como las **Tareas Semanales** (diseñadas para que practiques cada tema desde cero hasta dominarlo).

Usa este documento como tu **lista de verificación (checklist)** cada semana para saber exactamente qué llevas avanzado y qué te falta por entregar.

---

## 📋 Tablero de Control Rápido: ¿Qué debes entregar?

| Entregable | Enfoque | Dominio / Temática | Estado |
| :--- | :--- | :--- | :---: |
| **Clase 01** | Entorno, Git y Dart básico | Inventario de Videojuegos / Gadgets | [ ] |
| **Clase 02** | Widgets básicos, logo y tipografía | Cartelera de Eventos Culturales | [ ] |
| **Clase 03** | Tema propio (`ThemeData`), color y modo oscuro | Directorio de Cafeterías Locales | [ ] |
| **Clase 04** | Layouts responsivos y rejilla (4, 8, 12) | Catálogo de Cursos / Talleres | [ ] |
| **Clase 05** | Navegación, rutas y paso de datos | Guía Turística de la Ciudad | [ ] |
| **Clase 06** | Formularios, controladores y validaciones | Buscador de Adopción o Biblioteca | [ ] |
| **Trabajo General** | **Rediseño UX App + Figma + Encuesta + Flutter + Deploy** | **App real elegida por el estudiante** | [ ] |

---

## 🏆 Trabajo General del Primer Corte: Rediseño UX de una App Real

### Objetivo
Seleccionar una **aplicación móvil existente** (o el flujo móvil de un servicio digital) que presente problemas evidentes de experiencia de usuario (ej. app de transporte público, portal estudiantil, reservas médicas, cine local o domicilio de barrio), investigar su impacto con usuarios reales, prototipar la solución en **Figma**, programarla en **Flutter** integrando todo lo visto de la Clase 01 a la 06 y publicarla mediante un **despliegue (*deploy*) funcional y documentado**.

---

### Fases y Checklist del Trabajo General

#### Fase 1: Diagnóstico UX y Encuesta de Impacto (Investigación)
Antes de abrir Figma o VS Code, debes validar que el problema es real y medir qué tanto impacto tendrá tu mejora.
- [ ] **Selección de la app:** Elegir una app real con fallos claros de usabilidad, jerarquía visual, contraste o navegación.
- [ ] **Auditoría "Antes":** Capturar al menos **4 pantallas problemáticas** de la app actual señalando específicamente qué falla (ej. textos ilegibles, exceso de pasos, formularios sin validación clara, botones ocultos).
- [ ] **Encuesta de impacto (mínimo 10 a 15 usuarios):** Diseñar y aplicar una encuesta corta (Google Forms / Typeform) dirigida a usuarios reales o potenciales de esa app para medir:
  - *Frecuencia de uso y frustración actual:* ¿Qué tan difícil les resulta completar la tarea principal? (escala 1 a 5).
  - *Puntos de dolor:* ¿En qué paso abandonan o se confunden más?
  - *Validación de impacto:* Si existiera una versión con [tu propuesta de mejora], ¿qué tanto mejoraría su experiencia o ahorraría tiempo?
- [ ] **Síntesis de hallazgos:** Resumir en el `README.md` del proyecto los resultados clave con datos/porcentajes y definir **3 objetivos de mejora UX**.

#### Fase 2: Prototipado e Identidad en Figma
- [ ] **Sistema de diseño en Figma:** Definir paleta de colores (modo claro y oscuro) con **contraste verificado (WCAG AA $\ge 4.5:1$)**, escala tipográfica (2 familias) y espaciado en múltiplos de 4 y 8.
- [ ] **Rejilla adaptable:** Diseñar pantallas aplicando rejilla de **4 columnas (móvil)** y **8/12 columnas (tableta/web)**.
- [ ] **Flujo interactivo (mínimo 4 pantallas):**
  1. **Inicio / Exploración:** Contenido destacado + listado de elementos.
  2. **Detalle:** Vista ampliada de un elemento con acción principal.
  3. **Búsqueda y Filtros:** Formulario limpio con estados de error y resultados.
  4. **Acerca del Rediseño:** Resumen de la mejora UX y créditos.
- [ ] **Prueba rápida de concepto (opcional recomendado):** Mostrar el prototipo de Figma a 3–5 encuestados de la Fase 1 para confirmar que la solución resuelve su frustración.

#### Fase 3: Desarrollo en Flutter (Arquitectura Limpia)
Tu código en Flutter debe reflejar fielmente el prototipo de Figma y aplicar **todas** las buenas prácticas del corte:
- [ ] **Estructura de carpetas organizada:** `lib/models/`, `lib/data/`, `lib/theme/`, `lib/layout/`, `lib/screens/`, `lib/utils/`.
- [ ] **Identidad y assets:** Logo propio integrado, ícono de app configurado (`flutter_launcher_icons`) y 2 familias tipográficas locales en `pubspec.yaml`.
- [ ] **Tema global (`AppTheme`):** `ThemeData` claro y oscuro (`ThemeMode.system`) con `ColorScheme`, `TextTheme` y temas de componente. Cero colores o fuentes escritos a mano en las pantallas.
- [ ] **Adaptabilidad real:** Escala `Espacio` (múltiplos de 4) y clase `Rejilla` (4, 8 y 12 columnas) con `LayoutBuilder` y `MediaQuery`. Sin franjas amarillas de *overflow* en vertical, horizontal ni con texto aumentado.
- [ ] **Navegación completa:** Rutas organizadas, validación de argumentos (`is!`), flujo de retorno con `Navigator.pop` y confirmación visual con `SnackBar`.
- [ ] **Formulario funcional:** Mínimo 4 campos de filtro/búsqueda, `TextEditingController` liberados en `dispose()`, teclados adecuados, al menos 3 validadores (uno cruzado entre campos) y pantalla de resultados con estado vacío.

#### Fase 4: Despliegue (*Deploy*) y Documentación
Para que cualquier persona (y el docente) pueda probar tu app sin instalar nada, debes desplegar su versión web:
- [ ] **Compilación limpia:** Ejecutar `flutter build web` sin errores ni advertencias críticas.
- [ ] **Publicación en vivo:** Subir la carpeta `build/web` a **Vercel, Netlify, Firebase Hosting o GitHub Pages** y verificar que las imágenes, fuentes y rutas carguen correctamente en la URL pública.
- [ ] **Repositorio en GitHub:** Público, limpio (sin `build/` ni `.dart_tool/` en el código fuente) y con historial de **commits semánticos** progresivos (`feat:`, `fix:`, `docs:`, `refactor:`).
- [ ] **`README.md` de entrega final completo:** Debe incluir:
  1. Enlace al **Deploy en vivo** y enlace al **Archivo/Prototipo de Figma**.
  2. **Auditoría UX ("Antes vs. Después"):** Capturas comparativas de la app original vs. tu app en Flutter.
  3. **Resultados de la Encuesta:** Resumen de respuestas, métricas de impacto y cómo guiaron el diseño.
  4. **Documentación Técnica:** Paleta con tabla de contrastes verificados, justificación tipográfica, tabla de rejilla (4/8/12), diagrama de rutas e instrucciones de ejecución/despliegue.

---

### Rúbrica del Trabajo General (Nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Investigación UX y Encuesta** | Auditoría clara de 4+ fallos reales, encuesta aplicada ($\ge 10$ personas) con análisis de impacto y comparativa Antes/Después. | Diagnóstico superficial o encuesta con menos de 10 respuestas sin análisis claro. | No hay encuesta ni evidencia de problemas reales en la app elegida. | No presenta investigación. |
| **2. Prototipo en Figma y Diseño** | Prototipo navegable con identidad, modo claro/oscuro, contraste WCAG $\ge 4.5:1$, rejilla y coherencia total con la app final. | Prototipo incompleto, falta modo oscuro o hay diferencias fuertes respecto al código. | Pantallas sueltas sin sistema de diseño ni criterio UX. | No presenta Figma. |
| **3. Implementación en Flutter** | Integra arquitectura limpia, tema global, rejilla 4/8/12, navegación validada y formulario con `dispose()` y validadores. | Funciona, pero presenta estilos a mano, falta adaptabilidad en algún tamaño o faltan validaciones. | Errores de compilación, *overflows* frecuentes o navegación rota. | No presenta código. |
| **4. Git y Calidad de Código** | Repositorio limpio (sin `build/` ni `.dart_tool/`), estructura modular y commits semánticos progresivos. | Repositorio funcional pero con pocos commits o mensajes genéricos. | Archivos subidos manualmente desde la web o carpetas temporales incluidas. | No entrega repositorio. |
| **5. Despliegue y Documentación** | URL de *deploy* activa y funcional (assets y fuentes cargan bien) + `README.md` completo con toda la evidencia. | *Deploy* funcional con detalles menores (ej. alguna imagen rota) o `README.md` incompleto. | El enlace de *deploy* no abre o falla al cargar la aplicación. | No realiza despliegue. |

---

## 📅 Tareas Semanales: "Desde Cero y Acumulando"

> **Regla de oro semanal:** Para fijar lo aprendido y desarrollar memoria muscular en Flutter, **cada tarea semanal se crea desde cero (`flutter create`)** con una temática distinta. **No está permitido copiar y pegar carpetas de semanas anteriores**; debes volver a construir las capas previas integrando el nuevo tema de la semana.

---

### Semana 1: Entorno, Git y Fundamentos de Dart
* **Temática del proyecto:** Inventario de Videojuegos o Gadgets (`clase01_flutter`).
* **Qué construyes:** Configuración de entorno, personalización completa de la app contador de ejemplo y resolución de los 6 ejercicios de Dart (*variables, null safety, listas, mapas, funciones y clases*).
* **Checklist de verificación:**
  - [ ] Captura `docs/flutter-doctor.png` con Flutter, Android toolchain e IDE en `[✓]`.
  - [ ] Captura `docs/app-ejecutando.png` en emulador o dispositivo físico.
  - [ ] Mínimo 4 cambios en `lib/main.dart` (título, color, texto, ícono) sin textos de plantilla.
  - [ ] 6 ejercicios en `ejercicios_dart/` ejecutándose con `dart run` y sección *"Tu turno"* resuelta.
  - [ ] Repositorio público en GitHub con mínimo 3 commits desde terminal.

---

### Semana 2: Widgets Básicos e Identidad Visual
* **Temática del proyecto:** Cartelera de Eventos Culturales o Conciertos (`clase02_flutter`).
* **Reconstruyes desde cero:** Proyecto nuevo, estructura de carpetas (`models/`, `data/`, `screens/`), clase modelo con constructor `const` y lista de mínimo 6 eventos.
* **Integras nuevo:** Árbol de widgets (`Text`, `Container`, `Row`, `Column`, `Stack`, `Image`, `Icon`), logo propio en `AppBar`, ícono adaptable del dispositivo y 2 familias tipográficas locales.
* **Checklist de verificación:**
  - [ ] Uso con sentido de los 7 widgets básicos sin franjas de *overflow*.
  - [ ] Ícono propio instalado en el dispositivo (sin ícono de Flutter) y nombre de app actualizado.
  - [ ] 2 tipografías locales declaradas en `pubspec.yaml` con jerarquía clara y tildes/`ñ` visibles.
  - [ ] `README.md` con árbol de widgets, justificación tipográfica y capturas (`inicio.png`, `icono-app.png`).
  - [ ] Repositorio limpio con mínimo 3 commits semánticos.

---

### Semana 3: Temas (`ThemeData`), Color y Modo Oscuro
* **Temática del proyecto:** Directorio de Cafeterías o Restaurantes Locales (`clase03_flutter`).
* **Reconstruyes desde cero:** Proyecto nuevo, modelo/datos de cafeterías, pantalla con los 7 widgets básicos, logo y 2 fuentes locales.
* **Integras nuevo:** Archivo `lib/theme/app_theme.dart` con `AppTheme.claro` y `AppTheme.oscuro`, `ColorScheme` propio, `TextTheme`, mínimo 3 temas de componente (`AppBarThemeData`, `CardThemeData`, `FilledButtonThemeData`) y cero colores/fuentes escritos a mano en las pantallas.
* **Checklist de verificación:**
  - [ ] `MaterialApp` configurado con `theme`, `darkTheme` y `themeMode: ThemeMode.system`.
  - [ ] Búsqueda en pantallas sin `Color(0x...)` ni `fontFamily` escritos a mano (salvo texto sobre imagen).
  - [ ] Capturas `docs/modo-claro.png` y `docs/modo-oscuro.png` con todo legible (incluido el logo).
  - [ ] `README.md` con paleta por roles, 4 pares de contraste verificados ($\ge 4.5:1$), 3 adjetivos de marca y justificación psicológica.
  - [ ] Repositorio limpio con mínimo 3 commits semánticos.

---

### Semana 4: Layouts Responsivos y Rejilla (4, 8 y 12 Columnas)
* **Temática del proyecto:** Catálogo de Cursos o Talleres Creativos (`clase04_flutter`).
* **Reconstruyes desde cero:** Proyecto nuevo, modelo/datos de cursos, widgets básicos, identidad visual y `AppTheme` claro/oscuro.
* **Integras nuevo:** `lib/theme/espaciado.dart` (múltiplos de 4 y 8) y `lib/layout/rejilla.dart` (4 columnas compacta, 8 media, 12 expandida) usando `LayoutBuilder`, `MediaQuery`, `Expanded`, `Flexible` y `Wrap`.
* **Checklist de verificación:**
  - [ ] La lista reorganiza tarjetas a **1, 2 y 3 columnas** según el ancho; en expandida la destacada usa **8 + 4 columnas**.
  - [ ] Todos los márgenes y espacios son múltiplos de 4.
  - [ ] Cero desbordamientos en vertical, horizontal, tableta y con tamaño de fuente aumentado.
  - [ ] Capturas `telefono-vertical.png`, `telefono-horizontal.png`, `tableta.png` y `rejilla.png` + tabla de rejilla en `README.md`.
  - [ ] Repositorio limpio con mínimo 3 commits semánticos.

---

### Semana 5: Navegación, Rutas y Paso de Datos
* **Temática del proyecto:** Guía Turística de Lugares de la Ciudad (`clase05_flutter`).
* **Reconstruyes desde cero:** Proyecto nuevo, modelo/datos turísticos, identidad visual, `AppTheme` claro/oscuro y `Rejilla` adaptable.
* **Integras nuevo:** Mínimo 3 pantallas (`Inicio`, `Detalle`, `Acerca de` + `NoEncontrada`), rutas organizadas, envío de objeto y validación (`is!`), retorno con `Navigator.pop` devolviendo mensaje y `SnackBar` con `context.mounted`.
* **Checklist de verificación:**
  - [ ] Tocar cualquier tarjeta o botón principal abre el detalle de **ese** lugar específico.
  - [ ] Pantalla de detalle adaptable (columna en móvil, 4 + 8 columnas en tableta horizontal) y con tema claro/oscuro.
  - [ ] Botón en detalle regresa con `pop` y dispara un `SnackBar` en el inicio sin duplicar pantallas en la pila.
  - [ ] Capturas `inicio.png`, `detalle.png` y `detalle-tableta.png` + diagrama de rutas en `README.md`.
  - [ ] Repositorio limpio con mínimo 3 commits semánticos.

---

### Semana 6: Inputs, Formularios y Validaciones (Cierre de Corte)
* **Temática del proyecto:** Buscador de Adopción de Mascotas o Biblioteca (`clase06_flutter`).
* **Reconstruyes desde cero:** Proyecto nuevo, modelo/datos, identidad visual, `AppTheme` claro/oscuro, `Rejilla` adaptable y navegación Inicio ↔ Detalle con `SnackBar`.
* **Integras nuevo:** Pantalla de búsqueda con `Form`, mínimo 4 campos (texto, `DropdownButtonFormField`, rango numérico y calificación/edad), `TextEditingController` liberados en `dispose()`, al menos 3 validadores (uno comparando dos campos) y pantalla de resultados con estado vacío.
* **Checklist de verificación:**
  - [ ] Controladores creados en `State` y liberados correctamente en `dispose()`.
  - [ ] Validaciones con mensajes accionables (incluyendo validación cruzada entre dos campos).
  - [ ] Botón "Limpiar" reinicia formulario, controladores y estado visual; botón "Buscar" filtra y navega a resultados.
  - [ ] Pantalla de resultados maneja el estado vacío ("sin coincidencias") y permite abrir el detalle.
  - [ ] Sin *overflow* con el teclado abierto y capturas `formulario.png`, `errores.png` y `resultados.png` en `docs/`.