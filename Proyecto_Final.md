# 🚀 Proyecto Final: Diseño UX y Desarrollo de Aplicación Móvil en Flutter

Este documento define las especificaciones, fases progresivas y rúbrica del **Proyecto Final (30% de la nota del curso)**.

A diferencia de las **Tareas de Clase (30%)** —que consisten en ejercicios acotados entregados después de cada sesión—, el **Proyecto Final** es un desarrollo integral que evoluciona a lo largo de los tres cortes, demostrando cómo la investigación y el diseño UX/UI en Figma se materializan en una aplicación móvil funcional en Flutter.

---

## 🎯 Objetivo General

Seleccionar una **aplicación móvil existente** (o el flujo móvil de un servicio digital real) con oportunidades claras de mejora en experiencia de usuario (ej. transporte público, portal estudiantil, reservas médicas, cine local, bibliotecas o comercio de barrio), validar el problema con usuarios reales, diseñar su solución en **Figma** y desarrollarla en **Flutter** hasta su despliegue y compilación final.

---

## 🗺️ Hoja de Ruta por Cortes

El proyecto se construye de forma acumulativa en **tres hitos**:

| Hito | Clases vinculadas | Alcance principal |
| :--- | :---: | :--- |
| **Entrega 1 (Corte 1)** | Clases 01 a 06 | Diagnóstico UX + encuesta ($\ge 10$ usuarios) + prototipo en Figma (claro/oscuro + rejillas) + base funcional en Flutter (tema, rejilla 4/8/12, navegación y formulario) + *deploy* web inicial. |
| **Entrega 2 (Corte 2)** | Clases 07 a 11 | Lógica de filtrado/ordenamiento, estado local, estado compartido con `Provider`, listas dinámicas (`builder`) y librería propia de componentes reutilizables. |
| **Entrega 3 (Corte 3)** | Clases 12 a 16 | Integración de datos reales (API REST) o persistencia local (`shared_preferences`/`sqflite`), arquitectura por capas, animaciones (`Hero`/implícitas) y APK firmado + sustentación. |

---

## 📋 Checklist Detallado por Fases

### Fase 1: Diagnóstico UX y Encuesta de Impacto (Corte 1)
- [ ] **Selección del caso:** Elegir una app real con fallos evidentes de usabilidad, jerarquía visual, contraste o navegación.
- [ ] **Auditoría "Antes":** Documentar al menos **4 pantallas problemáticas** señalando fallos concretos (textos ilegibles, exceso de pasos, falta de retroalimentación, formularios sin validación).
- [ ] **Encuesta de impacto (10 a 15 usuarios):** Medir frecuencia de uso, nivel de frustración (escala 1–5), puntos de abandono y validación de la propuesta de mejora.
- [ ] **Síntesis:** Resumir hallazgos con métricas en el `README.md` del proyecto y definir **3 objetivos de mejora UX**.

### Fase 2: Sistema de Diseño y Prototipo en Figma (Corte 1)
- [ ] **Tokens y accesibilidad:** Paleta en modo claro y oscuro con contraste verificado (**WCAG AA $\ge 4.5:1$**), jerarquía tipográfica (máximo 2 familias) y escala de espaciado en múltiplos de 4 y 8.
- [ ] **Rejillas adaptables:** Pantallas diseñadas sobre rejilla de **4 columnas (móvil)** y **8/12 columnas (tableta/web)**.
- [ ] **Flujo navegable (mínimo 4 vistas):**
  1. **Inicio / Exploración:** Contenido destacado + colección de elementos.
  2. **Detalle:** Información completa de un elemento + acción principal.
  3. **Búsqueda y Filtros:** Formulario con estados de validación y resultados.
  4. **Acerca del Rediseño:** Resumen de objetivos UX y créditos.
- [ ] **Componentes:** Definir tarjetas, botones y estados (activo, vacío, error) como componentes reutilizables en Figma.

### Fase 3: Implementación en Flutter — Base Visual e Interacción (Cortes 1 y 2)
- [ ] **Identidad:** Logo propio, ícono de app configurado (`flutter_launcher_icons`) y fuentes declaradas en `pubspec.yaml`.
- [ ] **Tema global (`AppTheme`):** `ThemeData` claro y oscuro (`ThemeMode.system`) con `ColorScheme`, `TextTheme` y temas de componente (cero colores o fuentes quemados en pantallas).
- [ ] **Adaptabilidad:** Escala de espaciado (múltiplos de 4) y rejilla de 4, 8 y 12 columnas con `LayoutBuilder` y `MediaQuery`. Cero desbordamientos (*overflow*) en vertical, horizontal ni con texto aumentado.
- [ ] **Navegación y formularios:** Rutas organizadas, validación de argumentos (`is!`), retorno con `Navigator.pop` + `SnackBar`, `TextEditingController` liberados en `dispose()` y validadores accionables.
- [ ] **Estado y componentes (Corte 2):** Gestión de favoritos/filtros con `Provider`, colecciones con `ListView.builder`/`GridView.builder` y widgets propios reutilizables.

### Fase 4: Datos, Arquitectura, Animaciones y Entrega Final (Corte 3)
- [ ] **Datos reales y persistencia:** Consumo de API REST con estados de carga, vacío y error (`FutureBuilder`) y/o persistencia local (`shared_preferences` / `sqflite`).
- [ ] **Arquitectura limpia:** Separación clara en `lib/models/`, `lib/services/`, `lib/providers/`, `lib/theme/`, `lib/layout/`, `lib/widgets/` y `lib/screens/`.
- [ ] **Animaciones:** Al menos una transición `Hero` entre listado y detalle y animaciones implícitas que aporten claridad visual.
- [ ] **Despliegue y compilación:**
  - Versión web publicada (`flutter build web` en Vercel, Netlify, Firebase Hosting o GitHub Pages) para validación rápida.
  - Archivo **APK firmado** listo para instalar en Android (`flutter build apk --release`).
- [ ] **Repositorio y `README.md` final:** Código limpio (sin `build/` ni `.dart_tool/`), commits semánticos (`feat:`, `fix:`, `docs:`, `refactor:`) y documentación con enlaces a Figma, Deploy, APK, comparativa *Antes vs. Después*, resultados de encuesta y arquitectura.

---

## 📊 Rúbrica de Evaluación (Nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Investigación UX y Encuesta** | Auditoría de 4+ fallos reales, encuesta aplicada ($\ge 10$ personas) con métricas y comparativa Antes/Después. | Diagnóstico superficial o encuesta con menos de 10 respuestas sin análisis claro. | No hay evidencia de validación con usuarios ni análisis de problemas reales. | No presenta investigación. |
| **2. Diseño en Figma y Coherencia Visual** | Prototipo navegable con modo claro/oscuro, contraste WCAG $\ge 4.5:1$, rejillas y fidelidad con la app final. | Prototipo incompleto, falta modo oscuro o hay discrepancias fuertes frente al código. | Pantallas sueltas sin sistema de diseño ni criterio UX. | No presenta Figma. |
| **3. Arquitectura y Funcionalidad en Flutter** | Código por capas, tema global, adaptabilidad 4/8/12, estado (`Provider`), datos/persistencia y animaciones sin errores. | App funcional, pero con estilos quemados, problemas menores de adaptabilidad o acoplamiento de lógica en vistas. | Errores de compilación, *overflows* frecuentes o flujos rotos. | No presenta código. |
| **4. Calidad de Repositorio y Git** | Repositorio limpio (sin archivos temporales), estructura modular y commits semánticos progresivos. | Repositorio funcional con pocos commits o mensajes poco descriptivos. | Archivos subidos manualmente sin control de versiones adecuado. | No entrega repositorio. |
| **5. Despliegue, APK y Documentación** | URL web funcional, APK instalable y `README.md` completo con toda la evidencia técnica y UX. | Despliegue o APK con detalles menores (ej. algún asset roto) o `README.md` incompleto. | Los enlaces o el instalable fallan al abrir la aplicación. | No realiza despliegue ni entrega final. |
