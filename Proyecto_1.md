# 🚀 Primer Corte: Desarrollo de Aplicaciones Móviles con Flutter

Bienvenido al espacio central del **Primer Corte (Clases 01 a 06)**. Aquí encontrarás las tareas semanales y el proyecto integrador: **replicar en Flutter un flujo de una aplicación de referencia y mejorar cuatro de sus componentes**, aplicando Dart, widgets, temas, diseño adaptable, navegación y formularios.

Usa este documento como tu **lista de verificación (checklist)** cada semana para saber exactamente qué llevas avanzado y qué te falta por entregar.

### Condición transversal de evaluación

No basta con que el código tenga una función: debe utilizarse correctamente. La entrega debe mostrar decisiones de UX/UI justificadas, un flujo completo, contraste y etiquetas accesibles, pruebas con usuarios y una sustentación clara. El APK instalado es evidencia obligatoria de uso móvil; el despliegue web es complementario.

### Metodología UX obligatoria

La intervención debe seguir una secuencia visible:

1. **Investigar:** delimitar usuarios, tarea principal y problemas observables.
2. **Sintetizar:** documentar hallazgos y priorizar exactamente cuatro componentes.
3. **Idear y prototipar:** justificar cambios y crear estados navegables en Figma.
4. **Evaluar:** probar con 2–3 personas y registrar éxitos, dudas y errores.
5. **Iterar:** aplicar al menos un ajuste derivado de la evaluación.
6. **Comprobar:** volver a probar el flujo final en Android y documentar criterios de éxito.

Cada evidencia debe indicar qué decisión produjo y qué dato la sustentó.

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
| **Proyecto del corte** | **Réplica de un flujo + mejora de 4 componentes** | **App de referencia elegida por el estudiante** | [ ] |

---

## 🏆 Proyecto del Primer Corte: Réplica y mejora de una App

### Objetivo
Seleccionar una aplicación móvil de referencia, reproducir en Flutter **un flujo acotado de 3 a 4 pantallas** y mejorar **exactamente cuatro componentes de interfaz** que presenten problemas de usabilidad o claridad. El proyecto integra las bases de las Clases 01 a 06: Dart, widgets, identidad visual, tema claro/oscuro, adaptación a distintos tamaños, navegación y formularios.

La réplica se limita a la estructura y al comportamiento necesarios para el flujo elegido. No copies código, logotipos, textos extensos ni recursos protegidos de la aplicación original: usa una identidad propia y recursos creados por ti o con licencia adecuada. Documenta cuál fue la referencia y qué decisiones cambiaste.

**Ejemplo de cuatro componentes a mejorar:** navegación/encabezado, tarjeta de contenido, formulario de búsqueda/filtros y acción o ficha de detalle. Puedes elegir otros cuatro si justificas su relación con el problema detectado.

---

### Fases y checklist del proyecto

#### Fase 1: Selección de referencia y diagnóstico
Delimita un flujo concreto y encuentra cuatro oportunidades de mejora; el objetivo no es reconstruir toda la aplicación.
- [ ] **Selección y alcance:** Identificar la aplicación de referencia, su público y una tarea principal que pueda representarse en 3–4 pantallas.
- [ ] **Réplica de referencia:** Registrar el flujo original mediante capturas propias o enlaces públicos y un diagrama breve de navegación.
- [ ] **Auditoría de cuatro componentes:** Documentar exactamente cuatro componentes a mejorar. Para cada uno, registrar el problema observado, el cambio propuesto y cómo se comprobará la mejora.
- [ ] **Validación breve:** Pedir a 2–3 personas que intenten completar la tarea en la referencia o en un recorrido equivalente. Anotar dudas y errores observables; no recopilar datos personales.
- [ ] **Criterios de éxito:** Definir al menos 3 criterios comprobables (por ejemplo, encontrar una opción, completar el formulario sin errores y regresar al listado sin perder el contexto).
- [ ] **Síntesis:** Añadir al README la referencia, alcance, los cuatro componentes y los hallazgos de la prueba.

#### Fase 2: Prototipo y diseño de los cuatro componentes
- [ ] **Sistema visual:** Definir paleta, jerarquía tipográfica y espaciado; verificar que texto normal tenga contraste suficiente (WCAG AA, 4.5:1 como referencia).
- [ ] **Diseño adaptable:** Mostrar cómo se reorganiza el flujo en teléfono y tableta; usar la rejilla y los puntos de quiebre trabajados en Clase 04.
- [ ] **Prototipo de 3–4 pantallas:** Incluir las vistas necesarias para completar la tarea elegida (por ejemplo, inicio/listado, detalle, búsqueda/resultados).
- [ ] **Comparación de componentes:** Presentar para cada uno de los cuatro componentes una versión de referencia y una propuesta mejorada, con una justificación breve.
- [ ] **Prototipo navegable en Figma:** Enlazar las pantallas del flujo principal y los estados clave; entregar el enlace de visualización en el README.
- [ ] **Prueba del prototipo:** Pedir a 2–3 personas que realicen la tarea y registrar al menos un ajuste derivado de sus observaciones.

#### Fase 3: Implementación en Flutter
Implementa el flujo y las cuatro mejoras con las herramientas vistas en las Clases 01–06:
- [ ] **Estructura de carpetas organizada:** `lib/models/`, `lib/data/`, `lib/theme/`, `lib/layout/`, `lib/screens/`, `lib/utils/`.
- [ ] **Identidad y assets:** Logo propio integrado, ícono de app configurado (`flutter_launcher_icons`) y 2 familias tipográficas locales en `pubspec.yaml`.
- [ ] **Tema global (`AppTheme`):** `ThemeData` claro y oscuro (`ThemeMode.system`) con `ColorScheme`, `TextTheme` y temas de componente. Los componentes mejorados usan el tema en lugar de duplicar estilos.
- [ ] **Adaptabilidad real:** Escala `Espacio` (múltiplos de 4) y clase `Rejilla` (4, 8 y 12 columnas) con `LayoutBuilder` y `MediaQuery`. Sin franjas amarillas de *overflow* en vertical, horizontal ni con texto aumentado.
- [ ] **Navegación completa:** Rutas organizadas, validación de argumentos (`is!`), flujo de retorno con `Navigator.pop` y confirmación visual con `SnackBar`.
- [ ] **Formulario funcional:** Mínimo 4 campos de filtro/búsqueda, `TextEditingController` liberados en `dispose()`, teclados adecuados, al menos 3 validadores (uno cruzado entre campos) y pantalla de resultados con estado vacío.
- [ ] **Cuatro mejoras verificables:** Implementar las cuatro mejoras escogidas, enlazarlas al flujo principal y documentar su antes/después. No se evalúa añadir funciones ajenas al alcance.
- [ ] **Calidad básica:** Ejecutar `flutter analyze` y `flutter test`; incluir pruebas para validadores, navegación o los componentes mejorados. Revisar claro/oscuro, teléfono/tableta y teclado abierto cuando corresponda.

#### Fase 4: Pruebas, Git, despliegue y documentación
- [ ] **Pruebas de implementación:** Ejecutar `flutter analyze` y `flutter test`; probar además el flujo completo en emulador o dispositivo y registrar resultados de casos exitosos y errores.
- [ ] **Historial Git:** Mantener al menos **6 commits semánticos**, hechos durante el desarrollo. El historial debe incluir cambios de implementación (`feat:`), pruebas (`test:`), correcciones derivadas de pruebas (`fix:`) y documentación (`docs:`); no se aceptan commits vacíos o agrupados al final.
- [ ] **Repositorio:** GitHub público, sin `build/` ni `.dart_tool/`; incluye el código y los archivos de prueba.
- [ ] **APK obligatorio:** Compilar `flutter build apk --release`, instalar el APK en Android y probar el flujo completo en una pantalla real o emulador. Documentar navegación, validaciones, claro/oscuro, adaptación y teclado.
- [ ] **Despliegue web:** Ejecutar `flutter build web` y publicar la app en una URL accesible (por ejemplo, GitHub Pages, Firebase Hosting, Netlify o Vercel). La versión web complementa la entrega y permite compartirla, pero no sustituye la comprobación en Android.
- [ ] **Documento de release:** Registrar versión, identificador, pasos de build e instalación, dispositivo usado, resultados de pruebas y cualquier limitación conocida sin publicar claves o credenciales.
- [ ] **README final:** Incluir enlace al deploy y al prototipo de Figma; referencia y alcance; diagrama de navegación; tabla de los cuatro componentes (problema, mejora y evidencia); resultados de pruebas funcionales/automatizadas y criterios de éxito.
- [ ] **Evidencias:** Capturas comparativas de la referencia y la app implementada, pantallas del prototipo, evidencia de instalación Android y evidencia de que el deploy web funciona.

---

### Rúbrica del proyecto (nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Réplica y diagnóstico** | El flujo de referencia está delimitado y reproducido en 3–4 pantallas; identifica problemas concretos y criterios de éxito. | El flujo se entiende, pero la referencia o los problemas están descritos superficialmente. | La app no guarda relación verificable con una referencia o intenta cubrirla completa sin foco. | No presenta el flujo. |
| **2. Mejora de cuatro componentes** | Mejora exactamente 4 componentes, justifica cada cambio y presenta comparación antes/después con evidencia de prueba. | Presenta cuatro componentes, pero alguna mejora o su justificación no es clara. | Hay menos de cuatro mejoras verificables o cambios cosméticos sin resolver problemas. | No presenta mejoras. |
| **3. Diseño, accesibilidad y usabilidad** | Prototipo probado, tema coherente, contraste ≥4.5:1, etiquetas y controles accesibles, adaptación y ajustes documentados. | Funciona con inconsistencias menores de contraste, etiquetas, adaptación o evidencia de prueba. | Interfaz confusa, inaccesible o con desbordamientos que impiden completar la tarea. | No presenta diseño funcional. |
| **4. Implementación Flutter** | Usa las bases de Dart, widgets, `ThemeData`, diseño adaptable, navegación y formularios según el alcance elegido; pruebas y análisis sin errores críticos. | Funciona con faltantes puntuales en validación, tema, navegación o adaptabilidad. | No compila o el flujo principal no se puede completar. | No presenta código. |
| **5. Evaluación, Android, Git y documentación** | APK instalado y probado, al menos 6 commits semánticos, pruebas documentadas, deploy web complementario y README completo. | APK, web o historial presentes, pero falta una prueba, evidencia o parte de la documentación. | No hay comprobación Android verificable, pruebas rastreables o historial suficiente. | No entrega el repositorio, APK ni documentación. |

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