# Proyecto 1. Réplica y mejora de una aplicación

## Primer corte: Desarrollo de aplicaciones móviles con Flutter

## 1. Descripción del proyecto

Seleccionar una aplicación móvil de referencia, reproducir en Flutter un flujo acotado de **3 a 4 pantallas** y mejorar **exactamente cuatro componentes de interfaz** que presenten problemas de usabilidad, comprensión, accesibilidad o eficiencia.

El proyecto integra los contenidos de las Clases 01 a 06: fundamentos de Dart, widgets, identidad visual, temas, diseño adaptable, navegación, paso de datos y formularios.

La réplica se limita a la estructura y al comportamiento necesarios para el flujo seleccionado. No se busca reconstruir toda la aplicación original ni copiar su código, logotipos, textos extensos o recursos protegidos. Se debe utilizar una identidad propia y recursos creados por el estudiante o con licencia adecuada.

> **Condición central:** el propósito de la intervención es mejorar la usabilidad y la experiencia de uso, no solamente cambiar la apariencia visual. Cada modificación debe responder a un problema identificado y comprobarse mediante pruebas.

## 2. Objetivo general

Analizar una aplicación móvil existente, identificar oportunidades de mejora en cuatro componentes de interfaz y diseñar e implementar una propuesta en Flutter que optimice la usabilidad de un flujo concreto, sustentando las decisiones mediante investigación, benchmark, prototipado, pruebas con usuarios y evaluación comparativa.

## 3. Alcance y restricciones

- Seleccionar una aplicación móvil de referencia.
- Delimitar una tarea principal y un flujo de **3 a 4 pantallas**.
- Seleccionar y mejorar **exactamente cuatro componentes**.
- Comparar la aplicación seleccionada con al menos **dos aplicaciones de referencia** para identificar patrones y oportunidades.
- Elaborar wireframes y un prototipo navegable de alta fidelidad en Figma.
- Validar el prototipo con 2–3 personas.
- Implementar el flujo y las cuatro mejoras en Flutter.
- Evaluar la propuesta frente a la experiencia original o su recorrido equivalente.
- Entregar APK, repositorio, prototipo y memoria de diseño.

No se amplía el alcance para rediseñar una aplicación completa. La restricción de cuatro componentes permite profundizar en el diagnóstico, la justificación y la validación de cada mejora.

## 4. Metodología de trabajo

El proyecto seguirá una secuencia de investigación, diseño, implementación y evaluación:

1. **Investigar:** identificar usuarios, contexto de uso, tarea principal y dificultades observables.
2. **Comparar:** analizar al menos dos aplicaciones de referencia y reconocer patrones de interacción.
3. **Diagnosticar:** documentar problemas y priorizar exactamente cuatro componentes.
4. **Idear y prototipar:** producir wireframes y un prototipo de alta fidelidad en Figma.
5. **Evaluar:** probar el prototipo con 2–3 personas y registrar éxitos, dudas y errores.
6. **Implementar:** desarrollar el flujo y las mejoras en Flutter.
7. **Comprobar e iterar:** probar la implementación, comparar resultados y realizar al menos un ajuste derivado de la evaluación.

Cada evidencia debe indicar qué decisión produjo y qué dato u observación la sustentó.

---

## 5. Fases y checklist del proyecto

### Fase 1. Selección, investigación y diagnóstico UX

**Objetivo:** comprender el funcionamiento de la aplicación de referencia, identificar necesidades de los usuarios y justificar la selección de cuatro componentes que requieren mejora.

#### 5.1. Selección y delimitación

- [ ] Identificar la aplicación móvil de referencia, su público objetivo y su propósito.
- [ ] Definir una tarea principal que pueda representarse en un flujo de 3–4 pantallas.
- [ ] Registrar el recorrido original mediante capturas propias, enlaces públicos o un diagrama de navegación.
- [ ] Describir el contexto en el que una persona realizaría la tarea.
- [ ] Explicar por qué se seleccionó ese flujo y qué problema se quiere resolver.

#### 5.2. Ficha de observación de usuarios

Realizar una observación breve con **2–3 personas**. Solicitarles que completen una tarea concreta en la aplicación de referencia o que recorran un flujo equivalente. Registrar comportamientos observables, sin recopilar datos personales innecesarios.

**Ficha de observación**

| Campo | Registro |
|---|---|
| Código del participante | P1 / P2 / P3 |
| Fecha de observación | |
| Aplicación y flujo observado | |
| Tarea solicitada | |
| Contexto de uso | |
| ¿Completó la tarea? | Sí / Parcialmente / No |
| Tiempo aproximado | |
| Dudas o pausas observadas | |
| Errores o retrocesos | |
| Elementos que generaron confusión | |
| Comentarios del participante | |
| Oportunidades de mejora | |

**Instrucciones para la observación:**

- Dar la misma tarea a cada participante.
- Evitar explicar cómo utilizar la interfaz durante la prueba.
- Observar dónde toca, dónde duda, qué interpreta y dónde se equivoca.
- Registrar hechos observables y separar las observaciones de las opiniones.
- No solicitar ni almacenar contraseñas, datos personales o información sensible.

#### 5.3. Benchmark: comparación de aplicaciones

Comparar la aplicación principal con **al menos dos aplicaciones de referencia** que resuelvan una tarea similar o presenten patrones de interacción relevantes.

| Aspecto | Aplicación principal | Referencia 1 | Referencia 2 |
|---|---|---|---|
| Organización de la información | | | |
| Navegación | | | |
| Claridad de acciones | | | |
| Formularios o filtros | | | |
| Retroalimentación del sistema | | | |
| Accesibilidad | | | |
| Fortalezas observadas | | | |
| Oportunidades de mejora | | | |

El benchmark debe identificar patrones útiles y explicar cuáles se podrían adaptar al proyecto. No consiste en copiar visualmente las otras aplicaciones.

#### 5.4. Diagnóstico de los cuatro componentes

Seleccionar exactamente cuatro componentes. Para cada uno, documentar el problema, la evidencia, la propuesta de cambio y el resultado que se espera comprobar.

| Componente | Problema observado y evidencia | Cambio propuesto | Mejora de usabilidad esperada | Cómo se comprobará |
|---|---|---|---|---|
| 1. | | | | |
| 2. | | | | |
| 3. | | | | |
| 4. | | | | |

Ejemplos de componentes posibles:

- Encabezado o navegación.
- Tarjeta de contenido.
- Búsqueda y filtros.
- Formulario.
- Acción principal.
- Ficha de detalle.
- Mensajes de error o confirmación.

Los ejemplos no aumentan el alcance: se deben escoger solamente cuatro.

#### 5.5. Criterios de éxito

Definir al menos tres criterios observables y medibles para el flujo. Por ejemplo:

- La persona encuentra la opción solicitada sin ayuda.
- La persona completa el formulario sin errores.
- La persona identifica cómo regresar al listado y conserva el contexto.
- La persona comprende el resultado de una acción.
- La persona completa la tarea con menos dudas o retrocesos.

**Entregable intermedio 1:** diagnóstico UX y benchmark, con ficha(s) de observación, delimitación del flujo, comparación de aplicaciones y matriz de los cuatro componentes.

---

### Fase 2. Diseño UX/UI y prototipo en Figma

**Objetivo:** traducir los hallazgos del diagnóstico en una propuesta de interfaz, justificar cada modificación y validar el flujo antes de implementarlo.

#### 5.6. Wireframes

- [ ] Elaborar wireframes de las 3–4 pantallas del flujo.
- [ ] Mostrar jerarquía de información, distribución y acciones principales.
- [ ] Representar los cuatro componentes seleccionados.
- [ ] Identificar los estados necesarios: inicial, carga, vacío, error o confirmación, según corresponda.
- [ ] Verificar que el recorrido permita completar la tarea principal.

#### 5.7. Sistema visual y accesibilidad

- [ ] Definir paleta de color y roles de color.
- [ ] Definir jerarquía tipográfica y espaciado.
- [ ] Verificar contraste suficiente; utilizar WCAG AA como referencia, con una relación de 4.5:1 para texto normal.
- [ ] Definir tamaños y áreas táctiles adecuados.
- [ ] Incluir etiquetas y nombres comprensibles para los elementos interactivos.
- [ ] Evitar que la información dependa exclusivamente del color.
- [ ] Mostrar cómo se adapta el flujo a teléfono y tableta.

#### 5.8. Prototipo de alta fidelidad

- [ ] Diseñar las 3–4 pantallas finales en Figma.
- [ ] Crear un prototipo navegable con enlaces entre pantallas.
- [ ] Incluir los estados clave del flujo.
- [ ] Mostrar los cuatro componentes antes y después, con una explicación de cada mejora.
- [ ] Mantener coherencia entre componentes, tipografía, color, espaciado e iconografía.
- [ ] Compartir el enlace de visualización del archivo de Figma.

#### 5.9. Protocolo de prueba del prototipo

Probar el prototipo con 2–3 personas. Todas deben recibir las mismas tareas y criterios de observación.

**Protocolo de prueba**

| Elemento | Definición |
|---|---|
| Objetivo de la prueba | Verificar si la propuesta permite completar el flujo con claridad y facilidad. |
| Participantes | 2–3 personas representativas del público objetivo. |
| Material | Prototipo navegable de Figma. |
| Tarea 1 | |
| Tarea 2 | |
| Tarea 3 | |
| Criterio de éxito por tarea | |
| Errores que se registrarán | |
| Dudas o solicitudes de ayuda | |
| Observaciones finales | |

**Criterios de registro:**

- **Éxito:** completa la tarea sin ayuda.
- **Éxito parcial:** completa la tarea con dudas, errores o ayuda.
- **No éxito:** no consigue completar la tarea.
- Registrar pasos incorrectos, retrocesos, dudas y comentarios relevantes.
- Identificar al menos un ajuste que se derive de los resultados.

**Entregable intermedio 2:** archivo Figma con wireframes y prototipo de alta fidelidad, enlace navegable y evidencia de validación con usuarios. Debe incluir los ajustes realizados a partir de la prueba.

---

### Fase 3. Implementación en Flutter

**Objetivo:** construir el flujo seleccionado y reproducir en Flutter las decisiones aprobadas en el prototipo.

#### 5.10. Correspondencia entre Figma y Flutter

- [ ] Implementar las mismas 3–4 pantallas del prototipo.
- [ ] Mantener la jerarquía, distribución, tipografía, colores y espaciados definidos.
- [ ] Implementar los cuatro componentes mejorados.
- [ ] Conservar los estados y las interacciones principales del prototipo.
- [ ] Documentar cualquier diferencia entre el diseño y la implementación, explicando su motivo.
- [ ] Incluir capturas comparativas de Figma y Flutter.

La implementación no debe ser una interpretación visual sin relación con el prototipo: debe existir correspondencia verificable entre ambos.

#### 5.11. Requisitos técnicos

- [ ] Organizar el proyecto, por ejemplo, en `lib/models/`, `lib/data/`, `lib/theme/`, `lib/layout/`, `lib/screens/` y `lib/utils/`.
- [ ] Integrar identidad y recursos propios.
- [ ] Configurar `ThemeData` claro y oscuro, con `ThemeMode.system`.
- [ ] Utilizar `ColorScheme`, `TextTheme` y temas de componentes.
- [ ] Implementar diseño adaptable con `LayoutBuilder`, `MediaQuery` y los recursos vistos en clase.
- [ ] Implementar navegación y paso de datos entre pantallas.
- [ ] Implementar el formulario o los controles que requiera el flujo seleccionado.
- [ ] Verificar que los controladores se liberen en `dispose()` cuando corresponda.
- [ ] Ejecutar `flutter analyze` y `flutter test`.
- [ ] Corregir errores críticos y problemas de desbordamiento.

#### 5.12. Accesibilidad en Flutter

- [ ] Verificar contraste de texto y componentes.
- [ ] Añadir etiquetas semánticas a iconos y controles que lo requieran.
- [ ] Comprobar tamaños de texto y áreas táctiles.
- [ ] Verificar que los elementos interactivos tengan nombres comprensibles.
- [ ] Comprobar el comportamiento con texto aumentado.
- [ ] Revisar navegación y lectura mediante herramientas de accesibilidad disponibles.
- [ ] No comunicar estados únicamente mediante color.

---

### Fase 4. Pruebas y evaluación comparativa

**Objetivo:** comprobar que las mejoras implementadas resuelven los problemas identificados y comparar la experiencia original con la propuesta.

#### 5.13. Protocolo de evaluación final

Aplicar tareas equivalentes a las utilizadas en la observación inicial. Cuando sea posible, utilizar los mismos criterios y condiciones para que los resultados puedan compararse.

| Tarea | Criterio de éxito | Resultado original | Resultado de la propuesta |
|---|---|---|---|
| Tarea 1 | | | |
| Tarea 2 | | | |
| Tarea 3 | | | |

Registrar para cada versión:

- Si la tarea se completó.
- Tiempo aproximado de ejecución.
- Errores y retrocesos.
- Dudas o solicitudes de ayuda.
- Comentarios del participante.
- Problemas que todavía persisten.

No se deben afirmar mejoras que no estén respaldadas por observaciones o resultados. Si una modificación no produce el efecto esperado, se debe documentar.

#### 5.14. Comparación antes y después

| Componente | Problema original | Solución implementada | Evidencia | Resultado de evaluación |
|---|---|---|---|---|
| 1. | | | | |
| 2. | | | | |
| 3. | | | | |
| 4. | | | | |

- [ ] Comparar la versión original y la propuesta utilizando las mismas tareas o tareas equivalentes.
- [ ] Revisar los criterios de éxito definidos en la Fase 1.
- [ ] Identificar qué problemas se resolvieron y cuáles permanecen.
- [ ] Realizar al menos un ajuste derivado de las pruebas.
- [ ] Documentar las limitaciones de la evaluación.

**Entregable intermedio 3:** implementación Flutter funcional, pruebas del flujo, comparación antes/después y evidencias de la evaluación final.

---

## 6. Entrega final

La entrega debe reunir los siguientes elementos:

| Elemento | Contenido requerido |
|---|---|
| **APK** | Aplicación compilada en Release, instalada y comprobada en Android. |
| **Repositorio GitHub** | Código fuente organizado, archivos de prueba e historial de commits. |
| **Prototipo Figma** | Wireframes, prototipo de alta fidelidad y navegación del flujo. |
| **Memoria de diseño** | Investigación, benchmark, diagnóstico, decisiones UX/UI y justificación de los cuatro componentes. |
| **Evidencias de pruebas** | Fichas de observación, protocolos, resultados y comparación original/propuesta. |
| **README.md** | Descripción, alcance, instrucciones, enlaces, capturas y resultados. |

### 6.1. Estructura sugerida del README

1. Nombre y descripción del proyecto.
2. Aplicación de referencia y público objetivo.
3. Tarea principal y alcance del flujo.
4. Diagrama de navegación.
5. Resultados de investigación y ficha de observación.
6. Benchmark de las dos aplicaciones de referencia.
7. Diagnóstico de los cuatro componentes.
8. Wireframes y enlace al prototipo Figma.
9. Justificación de las mejoras UX/UI.
10. Instrucciones para ejecutar el proyecto Flutter.
11. Enlace o instrucciones para instalar el APK.
12. Resultados de las pruebas con usuarios.
13. Comparación de la versión original y la propuesta.
14. Limitaciones y conclusiones.

### 6.2. Requisitos del repositorio

- Repositorio público en GitHub, salvo que se indique otro medio.
- Código fuente y pruebas incluidos.
- No incluir carpetas `build/` ni `.dart_tool/`.
- No publicar contraseñas, claves privadas ni credenciales.
- Mantener un historial de al menos 6 commits semánticos realizados durante el desarrollo.
- Incluir capturas y documentación en una carpeta `docs/`.

## 7. Rúbrica de evaluación

**Nota máxima: 5,0**

| Criterio | Excelente (1,0) | Aceptable (0,6) | Insuficiente (0,2) | No entrega (0,0) |
|---|---|---|---|---|
| **1. Investigación y diagnóstico UX** | Observación documentada, benchmark de dos aplicaciones y diagnóstico sustentado de cuatro componentes. | Investigación y benchmark presentes, pero con análisis parcial. | Diagnóstico superficial o sin evidencia de usuarios. | No presenta diagnóstico. |
| **2. Prototipo y diseño** | Wireframes y prototipo de alta fidelidad navegable, coherente y validado con usuarios. | Prototipo funcional con validación o estados incompletos. | Diseño parcial, sin navegación clara o sin validación. | No presenta prototipo. |
| **3. Mejora de cuatro componentes** | Mejora exactamente cuatro componentes y justifica cada cambio con evidencia de usabilidad. | Presenta cuatro componentes, pero alguna mejora o justificación es débil. | Cambios principalmente cosméticos o cantidad distinta de cuatro. | No presenta mejoras. |
| **4. Implementación y accesibilidad** | Implementación Flutter coherente con Figma, funcional, adaptable y con criterios de accesibilidad revisados. | Implementación funcional con inconsistencias menores. | Flujo incompleto, diferencias importantes con el prototipo o problemas de accesibilidad. | No presenta implementación. |
| **5. Evaluación y entrega** | Compara original y propuesta, documenta pruebas, entrega APK, repositorio, Figma y memoria completa. | Entrega funcional con evidencias o documentación parcial. | Faltan artefactos importantes o no hay evaluación verificable. | No presenta la entrega. |

## 8. Entregas intermedias

El proyecto se desarrollará mediante tres entregas parciales y una entrega final.

| Entrega | Momento | Productos que se revisan |
|---|---|---|
| **1. Diagnóstico UX y benchmark** | Después de la Fase 1 | Aplicación seleccionada, flujo delimitado, ficha de observación, benchmark de dos referencias y diagnóstico de cuatro componentes. |
| **2. Prototipo Figma y validación** | Después de la Fase 2 | Wireframes, prototipo de alta fidelidad, enlace navegable, protocolo y resultados de prueba con usuarios. |
| **3. Implementación Flutter y evaluación final** | Después de las Fases 3 y 4 | Aplicación funcional, correspondencia con Figma, pruebas, comparación antes/después y evidencias. |
| **Entrega final** | Cierre del proyecto | APK, repositorio, prototipo Figma, memoria de diseño y sustentación. |

## 9. Sustentación

El estudiante deberá presentar:

1. La aplicación de referencia y el flujo seleccionado.
2. Los hallazgos de la observación y el benchmark.
3. Los cuatro problemas identificados y la justificación de cada mejora.
4. Los wireframes y el prototipo navegable en Figma.
5. La aplicación implementada en Flutter.
6. La comparación entre la versión original y la propuesta.
7. Los resultados de las pruebas y los ajustes realizados.

La demostración debe mostrar el flujo funcionando en Android. No es suficiente presentar únicamente capturas o el prototipo.

## 10. Condiciones generales

- Se deben mejorar exactamente cuatro componentes.
- El flujo debe limitarse a 3–4 pantallas.
- Las mejoras deben responder a problemas de usabilidad, no solamente a preferencias estéticas.
- El benchmark debe incluir al menos dos aplicaciones de referencia.
- La investigación y las pruebas deben registrar observaciones reales, sin inventar resultados.
- El prototipo Figma y la implementación Flutter deben corresponderse.
- La entrega debe incluir un APK instalado y probado en Android.
- La aplicación original se utiliza como referencia: no se debe copiar código ni reutilizar recursos protegidos sin autorización.

## 11. Reflexión final

Una réplica no consiste en reproducir visualmente una aplicación. El reto consiste en comprender cómo las personas utilizan un producto, reconocer dónde encuentran dificultades y proponer cambios que mejoren su experiencia.

El valor del proyecto estará en la relación entre evidencia, decisión de diseño, implementación y evaluación. Cada uno de los cuatro componentes deberá demostrar qué problema resuelve y cómo se comprobó el resultado.
