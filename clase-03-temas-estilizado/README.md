# Clase 03: Temas y Estilizado (`ThemeData`)

> **Corte:** 1 | **Repositorio:** `USBAcademic_MultimediaMoviles`

---

## 1. Objetivo de la sesión

Centralizar la identidad visual en un tema claro y oscuro evitando estilos repetidos widget por widget.

---

## 2. El puente Diseño ↔ Desarrollo

- **Eje central de la clase:** Design Tokens, psicología del color y contraste WCAG AA ($\ge 4.5:1$) ↔ `ThemeData`, `ColorScheme` y `TextTheme` global.
- **En el aula:** Analizamos primero el impacto visual y de experiencia de usuario en Figma/prototipo, y luego implementamos la solución técnica en Flutter observando cómo las restricciones reales del dispositivo retroalimentan el diseño.

---

## 3. Actividad / Tarea de la clase (Componente Tareas — 30%)

- **Reto:** Implementar `AppTheme.claro` y `AppTheme.oscuro` con `ThemeMode.system`, cero colores/fuentes quemados en pantallas y tabla de contrastes verificados.
- **Entregable:** Enlace al repositorio en GitHub con código limpio, carpeta `docs/` con capturas de evidencia y una nota breve en el `README.md` explicando la relación entre las decisiones de diseño y la implementación en Flutter.

---

## 4. Conexión con el Proyecto Final y Prueba Técnica

- **Proyecto Final (30%):** Integra los conceptos y criterios de esta sesión en el avance correspondiente de [`Proyecto_Final.md`](../Proyecto_Final.md).
- **Prueba Técnica (30%):** Practica la construcción de este patrón desde cero y sin copiar bloques completos de código.
