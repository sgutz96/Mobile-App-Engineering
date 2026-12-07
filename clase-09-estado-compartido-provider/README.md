# Clase 09: Estado Compartido con Provider

> **Corte:** 2 | **Repositorio:** `USBAcademic_MultimediaMoviles`

---

## 1. Objetivo de la sesión

Sincronizar el estado global de la aplicación para que un cambio en Detalle se refleje automáticamente en Inicio y Favoritos.

---

## 2. El puente Diseño ↔ Desarrollo

- **Eje central de la clase:** Consistencia visual entre múltiples pantallas ↔ `ChangeNotifier`, `ChangeNotifierProvider`, `Consumer` y `context.watch`/`read`.
- **En el aula:** Analizamos primero el impacto visual y de experiencia de usuario en Figma/prototipo, y luego implementamos la solución técnica en Flutter observando cómo las restricciones reales del dispositivo retroalimentan el diseño.

---

## 3. Actividad / Tarea de la clase (Componente Tareas — 30%)

- **Reto:** Migrar el estado de favoritos y filtros a un `ChangeNotifier` compartido entre al menos 3 pantallas sin pasar callbacks manualmente por el árbol.
- **Entregable:** Enlace al repositorio en GitHub con código limpio, carpeta `docs/` con capturas de evidencia y una nota breve en el `README.md` explicando la relación entre las decisiones de diseño y la implementación en Flutter.

---

## 4. Conexión con el Proyecto Final y Prueba Técnica

- **Proyecto Final (30%):** Integra los conceptos y criterios de esta sesión en el avance correspondiente de [`Proyecto_Final.md`](../Proyecto_Final.md).
- **Prueba Técnica (30%):** Practica la construcción de este patrón desde cero y sin copiar bloques completos de código.
