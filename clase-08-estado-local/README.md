# Clase 08: Estado Local (`StatefulWidget` y `setState`)

> **Corte:** 2 | **Repositorio:** `USBAcademic_MultimediaMoviles`

---

## 1. Objetivo de la sesión

Hacer que componentes interactivos respondan al instante a las acciones del usuario sin reconstruir innecesariamente toda la app.

---

## 2. El puente Diseño ↔ Desarrollo

- **Eje central de la clase:** Microinteracciones inmediatas y retroalimentación visual ↔ ciclo de vida de `StatefulWidget` y actualización puntual con `setState`.
- **En el aula:** Analizamos primero el impacto visual y de experiencia de usuario en Figma/prototipo, y luego implementamos la solución técnica en Flutter observando cómo las restricciones reales del dispositivo retroalimentan el diseño.

---

## 3. Actividad / Tarea de la clase (Componente Tareas — 30%)

- **Reto:** Implementar controles interactivos locales (botón de favorito animado, contador y selector de vista) documentando qué dispara cada `setState`.
- **Entregable:** Enlace al repositorio en GitHub con código limpio, carpeta `docs/` con capturas de evidencia y una nota breve en el `README.md` explicando la relación entre las decisiones de diseño y la implementación en Flutter.

---

## 4. Conexión con el Proyecto Final y Prueba Técnica

- **Proyecto Final (30%):** Integra los conceptos y criterios de esta sesión en el avance correspondiente de [`Proyecto_Final.md`](../Proyecto_Final.md).
- **Prueba Técnica (30%):** Practica la construcción de este patrón desde cero y sin copiar bloques completos de código.
