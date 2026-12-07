# Clase XX: [Título del Tema]

> **Corte:** [1 / 2 / 3] | **Duración:** [X horas] | **Prerrequisitos:** [Clase anterior]

---

## 1. Objetivo de la sesión

Al finalizar esta clase, el estudiante será capaz de **[verbo de acción técnico y de diseño]** para resolver **[problema concreto de interfaz o experiencia de usuario]** en una aplicación móvil con Flutter.

---

## 2. El puente Diseño ↔ Desarrollo

En esta sesión analizamos cómo las decisiones visuales y el código se condicionan mutuamente:

### 🎨 Cómo el diseño define el código
- **[Decisión de diseño 1 — ej. Jerarquía tipográfica / Espaciado / Flujo]:** Explica qué decisión tomada en Figma obliga a estructurar el código de una manera específica en Dart/Flutter.
- **[Decisión de diseño 2 — ej. Estados de error / Modo oscuro]:** Explica cómo la experiencia de usuario requiere prever casos borde desde la arquitectura.

### ⚙️ Cómo el código afecta al diseño
- **[Restricción o capacidad técnica 1 — ej. Overflow / Rendimiento / Latencia]:** Explica qué ocurre en dispositivos reales cuando los datos cambian (textos largos, pantallas pequeñas, red lenta) y cómo debe ajustarse el diseño para soportarlo.
- **[Restricción o capacidad técnica 2]:** Explica qué posibilidades nativas de Flutter enriquecen la propuesta visual original.

---

## 3. Conceptos clave y construcción en clase

### 3.1 Fundamento teórico breve
*(Explicación directa de los widgets, clases o patrones protagonistas de la sesión).*

### 3.2 Implementación paso a paso
*(Código comentado mostrando la evolución desde una versión básica/ingenua hasta una solución limpia, modular y fiel al diseño).*

```dart
// Ejemplo de código limpio y comentado de la clase
```

### 3.3 Errores frecuentes y cómo evitarlos
- **Error común 1:** Qué falla en tiempo de ejecución o visualmente y cómo diagnosticarlo.
- **Error común 2:** Mala práctica de arquitectura o diseño y su corrección.

---

## 4. Actividad / Tarea de la clase (Componente Tareas — 30%)

> **Modalidad:** Individual | **Entrega:** Enlace al repositorio en GitHub con commits semánticos antes de la próxima sesión.

### Enunciado del reto
Describe aquí el ejercicio práctico de la semana (acotado para resolverse en 2–4 horas). Debe exigir tanto **implementación en Flutter** como **justificación o ajuste de diseño**.

### Requisitos mínimos
1. **Técnico (Flutter):** [Ej. Implementar X widget/patrón sin errores ni *overflow*].
2. **Diseño (UI/UX):** [Ej. Mantener contraste $\ge 4.5:1$, respetar escala de espaciado de 4/8 o actualizar el componente en Figma].
3. **Evidencia:** Incluir capturas de pantalla (`docs/`) y una breve nota en el `README.md` de la entrega explicando qué decisión de diseño influyó en el código y viceversa.

### Criterios de verificación rápida
- [ ] Compila y ejecuta sin advertencias críticas ni desbordamientos.
- [ ] Aplica correctamente el tema y la estructura vistos en clase.
- [ ] Incluye evidencia visual y commits claros en Git.

---

## 5. Conexión con el Proyecto Final y la Prueba Técnica

- **Para tu Proyecto Final (30%):** Aplica lo visto hoy en **[módulo o pantalla específica del proyecto del estudiante]**.
- **Para el Parcial / Prueba Técnica (30%):** Asegúrate de poder construir desde cero y sin copiar plantillas: **[habilidad clave evaluable en el parcial]**.
