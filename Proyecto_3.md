# Tercer Corte: Aplicación completa integrada con APIs REST

Bienvenido al proyecto integrador del Tercer Corte (Clases 12 a 16). Aquí construirás una aplicación móvil completa que consuma tres API REST, conserve datos importantes en el dispositivo, tenga una arquitectura mantenible, incluya animaciones y se prepare para distribución.

Usa este documento como plan de trabajo, checklist y guía de evaluación.

---

## Tablero de control rapido

| Entregable | Enfoque | Alcance minimo | Estado |
| :--- | :--- | :--- | :--- |
| Clase 12 | Consumo REST y manejo asincrónico | 3 servicios HTTP, modelos tipados y estados de carga/error | [ ] |
| Clase 13 | Persistencia local | Preferencias, favoritos o resultados guardados con SQLite | [ ] |
| Clase 14 | Arquitectura por capas | Modelos, servicios, repositorios, providers y vistas separadas | [ ] |
| Clase 15 | Animaciones y navegacion | Animaciones implícitas, Hero y transición entre pantallas | [ ] |
| Clase 16 | Compilación y entrega | APK release firmado, prueba en dispositivo y documentacion | [ ] |
| Proyecto final | **App completa con tres APIs** | **Flujo integrado, persistencia, arquitectura, animación y release** | [ ] |

---

## Proyecto integrador: Aplicación completa con tres servicios externos

### Objetivo

Diseñar e implementar una aplicación Flutter que resuelva una necesidad real combinando información proveniente de exactamente tres API REST. El producto debe permitir consultar datos, navegar a detalles, guardar información útil en el dispositivo, recuperar el contenido guardado y funcionar de forma comprensible cuando exista una falla de red.

El proyecto integra los contenidos de las Clases 12 a 16:

- consumo de servicios REST con `http`;
- manejo de respuestas JSON y errores;
- persistencia con `shared_preferences` y `sqflite`;
- organización por capas;
- estado compartido con `Provider`;
- animaciones y transiciones;
- compilación APK/AAB y entrega.

El alcance recomendado es individual o en equipos de máximo dos personas. Los integrantes y sus responsabilidades deben quedar documentados.

---

## Reglas del proyecto

1. La aplicación debe consumir exactamente tres API REST externas independientes.
2. No se permite usar tres endpoints diferentes de una misma API como sustituto de tres integraciones independientes.
3. Las tres API deben aportar información al flujo principal y no solo mostrarse como datos decorativos.
4. Las claves, tokens y credenciales deben almacenarse fuera del repositorio.
5. Todas las respuestas remotas deben convertirse a modelos Dart tipados.
6. Los datos guardados localmente deben tener una utilidad clara y poder consultarse sin red.
7. El proyecto debe conservar temas claro y oscuro, adaptación a teléfonos y tableta y navegación funcional.
8. No se permite publicar una app con configuración de prueba o secretos de desarrollo.

---

## Tema y propuesta

Cada equipo elige una temática concreta, como viaje, salud, cine, educación, clima, finanzas personales, deportes, gastronomía, eventos o recursos públicos.

La aplicación debe presentar un problema y un usuario definidos. Documenta:

- público objetivo;
- necesidad que resuelve;
- las tres API seleccionadas y su relación;
- el flujo principal de principio a fin;
- límites, datos no disponibles y decisiones del alcance;
- condiciones de uso y atribución exigidas por cada proveedor.

### Ejemplos de combinación

Estos ejemplos sirven como inspiración. Cada equipo puede proponer una combinación equivalente:

- **Guía de viaje:** lugares turísticos, pronóstico climático y imágenes o noticias relacionadas.
- **Explorador de películas:** catálogo de películas, detalles de personas y proveedores o valoraciones externas.
- **App deportiva:** eventos, información de equipos y clima de la sede.
- **Guía gastronómica:** restaurantes, opiniones o reseñas y datos geográficos.
- **Centro de aprendizaje:** cursos, perfiles de instituciones y recursos multimedia.

En todos los casos, las tres integraciones deben contribuir a una decisión o flujo observable del usuario.

---

## Fase 1: Selección de APIs y diseño del flujo

### Fase 1A: Definir el problema

- [ ] Identificar usuario, necesidad y escenario de uso.
- [ ] Escribir al menos tres historias de usuario.
- [ ] Definir el flujo principal con búsqueda, consulta, detalle y acción del usuario.
- [ ] Establecer criterios medibles de éxito.
- [ ] Elegir una temática original y describir qué aporta frente a una lista estática.

### Fase 1B: Seleccionar las tres API

Para cada API, documenta:

- nombre y URL oficial;
- endpoint utilizado;
- método HTTP;
- parámetros y filtros;
- forma de autenticación;
- estructura JSON relevante;
- límites de uso;
- estados posibles;
- licencia o atribución;
- fuente de los datos.

No copies respuestas completas en el repositorio. Incluye solo ejemplos mínimos necesarios para explicar el modelo.

### Fase 1C: Diseñar estados y fallos

- [ ] Definir carga inicial y carga por paginación o actualización.
- [ ] Diferenciar éxito, lista vacía, error de red y error del servidor.
- [ ] Definir timeout y reintento para cada integración.
- [ ] Crear un comportamiento coherente si una API falla mientras las otras siguen disponibles.
- [ ] Evitar depender de datos falsos o asumir que una respuesta tiene campos presentes.

---

## Fase 2: Prototipo UX/UI

- [ ] Crear prototipo navegable en Figma con al menos cinco pantallas o estados:
  1. inicio y búsqueda;
  2. resultados integrados;
  3. detalle principal;
  4. información complementaria de las API;
  5. favoritos o historial y ajustes.
- [ ] Incluir carga, vacío, error, reintento y sin conexión.
- [ ] Diseñar tema claro y oscuro.
- [ ] Comprobar teléfono compacto, teléfono amplio y tableta.
- [ ] Verificar contraste, áreas táctiles y texto ampliado.
- [ ] Realizar una prueba breve con al menos tres personas y documentar un ajuste realizado.

---

## Fase 3: Implementación en Flutter

### 1. Arquitectura limpia

Organiza el proyecto con responsabilidades claras:

```text
lib/
├── main.dart
├── models/
├── services/
│   ├── api/
│   └── local/
├── repositories/
├── providers/
├── screens/
├── widgets/
├── theme/
└── utils/
```

También puedes organizar por funcionalidades. Lo importante es que cada clase tenga una responsabilidad visible y las vistas no dependan directamente de HTTP o SQL.

Requisitos:

- [ ] modelos independientes de widgets, HTTP y SQLite;
- [ ] un servicio por integración o una abstracción común reutilizable;
- [ ] repositorios que coordinen API y persistencia;
- [ ] providers que mantengan estado compartido;
- [ ] pantallas enfocadas en presentar estados y enviar acciones.

### 2. Consumo de las tres API

Implementa una integración completa con tres API REST:

- [ ] usar el paquete `http`;
- [ ] encapsular cada petición fuera de las pantallas;
- [ ] validar código HTTP;
- [ ] aplicar timeout;
- [ ] convertir JSON seguro a modelos tipados;
- [ ] manejar `SocketException`, timeout, JSON inválido y respuestas inesperadas;
- [ ] mostrar mensajes generales al usuario sin trazas técnicas;
- [ ] incluir reintento sin duplicar peticiones en `build`;
- [ ] permitir consultar un detalle desde cada resultado.

Las respuestas pueden combinarse en una vista, pero las llamadas deben estar separadas y ser rastreables.

Estados obligatorios para las fuentes remotas:

- carga;
- éxito;
- vacío;
- error;
- reintento;
- sin conexión.

### 3. Modelos y conversión JSON

Cada modelo debe:

- tener un `fromJson` seguro;
- validar campos obligatorios;
- aplicar valores iniciales razonables;
- evitar usar `dynamic` sin controles;
- implementar `copyWith` si el dato necesita transformarse o guardarse.

Documenta la estructura JSON y las decisiones sobre campos opcionales.

### 4. Persistencia local

Implementa los dos mecanismos vistos en las Clases 12 y 13:

- [ ] `shared_preferences` para al menos una preferencia real: tema, vista, filtros, orden o región;
- [ ] `sqflite` para guardar favoritos, historial, elementos cacheados o planes creados por el usuario;
- [ ] claves únicas para evitar duplicados;
- [ ] operaciones CRUD o el mínimo real necesario: insertar, consultar y eliminar;
- [ ] recuperación al iniciar;
- [ ] eliminación y estado vacío;
- [ ] manejo explícito si SQLite o preferencias fallan.

Las pantallas no deben ejecutar sentencias SQL ni conocer detalles de tablas.

Prueba el modo sin conexión usando únicamente datos persistidos o cachados. Aclara qué contenido sigue disponible y qué requiere internet.

### 5. Provider y estado

- [ ] registrar providers sobre `MaterialApp`;
- [ ] usar `watch`, `read`, `select` o `Consumer` según la reconstrucción necesaria;
- [ ] mantener una sola fuente de verdad para favoritos, preferencias y datos compartidos;
- [ ] delegar llamadas remotas y persistencia en repositorios;
- [ ] distinguir estado local de pantalla y estado compartido.

Documenta el árbol de providers y el flujo de datos entre API, repositorio y vista.

### 6. Experiencia de usuario

- [ ] navegación completa con rutas nombradas o `go_router`;
- [ ] formulario o filtros funcionales;
- [ ] búsqueda y estado vacío;
- [ ] confirmaciones mediante `SnackBar`, ícono o cambio de estado;
- [ ] controles accesibles y etiquetas semánticas;
- [ ] sin desbordamientos en texto, teclado abierto o orientación horizontal;
- [ ] tiempos de carga razonables y botones protegidos contra múltiples acciones.

### 7. Animaciones

Implementa como mínimo:

- [ ] dos animaciones implícitas;
- [ ] una transición `Hero` con etiqueta única y estable;
- [ ] una transición personalizada o una transición estándar justificada;
- [ ] movimiento ligado a una acción real, no a decoración sin propósito;
- [ ] preferencia de movimiento reducido cuando sea posible;
- [ ] retorno funcional desde detalle.

Documenta duración, curva y el motivo UX de cada animación.

---

## Fase 4: Calidad, pruebas y documentacion

### Pruebas

- [ ] ejecutar `flutter analyze` sin errores críticos;
- [ ] incluir pruebas unitarias o de widget;
- [ ] probar los modelos con JSON válido e inválido;
- [ ] probar estados vacíos y respuestas HTTP fallidas;
- [ ] probar persistencia al cerrar y reabrir;
- [ ] probar las tres API con datos reales;
- [ ] probar una API fallida mientras las otras siguen disponibles;
- [ ] probar modo sin conexión;
- [ ] verificar claro/oscuro, teléfono, tableta y orientación.

Casos sugeridos:

- API disponible y datos válidos;
- API disponible pero sin resultados;
- timeout;
- error HTTP;
- desconexión;
- JSON inesperado;
- campo opcional ausente;
- favorito agregado y eliminado;
- reapertura con datos guardados;
- navegación al detalle y retorno;
- no duplicar favoritos.

### Git y colaboracion

- [ ] mantener al menos 8 commits semánticos repartidos durante el desarrollo;
- [ ] incluir `feat:`, `fix:`, `test:`, `refactor:` y `docs:`;
- [ ] usar ramas o autores que permitan identificar el trabajo;
- [ ] no incluir un único commit masivo al final;
- [ ] no subir `build/`, `.dart_tool/`, archivos temporales, claves o tokens.

### README del proyecto

El README del proyecto entregado debe incluir:

1. nombre, propósito y público;
2. integrantes y responsabilidades;
3. enlaces al prototipo, repositorio y deploy si aplica;
4. tabla de las tres API: endpoint, autenticación, datos usados y límites;
5. ejemplo mínimo de cada formato JSON;
6. diagrama de navegación;
7. diagrama de arquitectura y providers;
8. esquema de SQLite y claves de preferencias;
9. decisiones de caché y modo sin conexión;
10. animaciones implementadas y su intención;
11. casos probados y resultados;
12. instrucciones de ejecución y configuración segura;
13. resultados de `flutter analyze` y `flutter test`;
14. capturas y, si es posible, video corto;
15. resumen de commits y distribución del trabajo;
16. APK disponible y hash o tamaño del archivo.

---

## Fase 5: Compilacion, firma y entrega

- [ ] definir nombre visible e identificador de paquete único;
- [ ] configurar versión y número de compilación;
- [ ] configurar un icono propio;
- [ ] revisar permisos y eliminar permisos innecesarios;
- [ ] retirar endpoints de prueba, claves y registros sensibles;
- [ ] configurar firma Android mediante keystore fuera del repositorio;
- [ ] generar un APK release firmado;
- [ ] generar un AAB release firmado;
- [ ] instalar el APK en un dispositivo o emulador;
- [ ] probar navegación, las tres API, persistencia, sin conexión y animaciones;
- [ ] verificar el comportamiento de la aplicación en modo release;
- [ ] entregar APK, repositorio público y documentación.

El keystore y sus contraseñas no deben subirse al repositorio. Los archivos generados pueden excluirse de Git o mantenerse fuera de la rama fuente.

Comandos de referencia:

```bash
flutter clean
flutter pub get
flutter analyze
flutter test
flutter build apk --release
flutter build appbundle --release
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

Rutas habituales:

```text
build/app/outputs/flutter-apk/app-release.apk
build/app/outputs/bundle/release/app-release.aab
```

La publicación real en tiendas no es obligatoria, pero la sustentación debe explicar de forma general el proceso de Google Play y Apple App Store.

---

## Entregables

### Criterio transversal de experiencia

Cada entregable debe superar una prueba de uso real, no solo comprobar existencia técnica. Se evaluarán justificación UX, coherencia UI, flujo completo, accesibilidad, pruebas con usuarios, arquitectura y sustentación. El APK instalado en Android seguirá siendo evidencia obligatoria; el despliegue web y el AAB serán complementarios a esa comprobación.

### Metodología UX obligatoria

La aplicación debe recorrer una metodología verificable:

1. **Investigar:** identificar usuario, necesidad y escenarios de consulta.
2. **Sintetizar:** relacionar hallazgos con decisiones de las tres API y el alcance.
3. **Idear y prototipar:** validar flujo, estados remotos, favoritos y sin conexión.
4. **Evaluar:** probar el prototipo y el APK con al menos tres personas.
5. **Iterar:** aplicar ajustes derivados de obstáculos observados.
6. **Comprobar:** repetir los criterios de éxito en Android y documentar los resultados.

Entrega todos los elementos siguientes:

- aplicación Flutter compilable;
- consumo funcional de tres API REST independientes;
- persistencia local con preferencias y SQLite;
- arquitectura documentada;
- animaciones y navegación;
- APK release firmado;
- AAB release firmado;
- repositorio público y limpio;
- README completo;
- prototipo Figma;
- capturas y evidencias de pruebas;
- resultados de análisis y pruebas;
- archivo o enlace seguro para descargar el APK.

---

## Rúbrica del proyecto

Rúbrica sobre nota máxima de 5.0:

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Integración de las tres API** | Las tres fuentes tienen servicio separado, modelos tipados, timeout y manejo completo de estados y errores. | Todas funcionan, pero falta algún estado, validación o recuperación. | Una integración está incompleta, mezclada con UI o produce fallos en el flujo. | Consume menos de tres API o no funciona. |
| **2. Persistencia y estado** | Preferencias y SQLite funcionan, se recuperan al iniciar y mantienen sincronizadas las vistas. | Persistencia principal funcional con inconsistencias menores o casos incompletos. | Los datos se pierden al reiniciar o quedan desincronizados. | No implementa persistencia. |
| **3. Arquitectura y calidad** | Separación clara, repositorios, providers y vistas mantenibles; análisis y pruebas pasan. | Arquitectura comprensible con acoplamientos menores. | Código acoplado, dependencias mezcladas o análisis con errores. | No compila o no entrega estructura verificable. |
| **4. UX, accesibilidad y evaluación** | Figma y APK probados, contraste/etiquetas/controles accesibles, ajustes registrados y movimiento intencional. | Flujo funcional con ajustes menores de accesibilidad, UX o evidencia. | Interfaz confusa, inaccesible, inestable o sin prueba útil con usuarios. | No presenta UX evaluable ni flujo completo. |
| **5. Firma, Git y documentación** | APK y AAB firmados, instalación probada, commits semánticos y README completo sin secretos. | Entrega principal correcta con documentación o historial incompleto. | Build inseguro, repo desordenado o pruebas no documentadas. | No entrega APK ni repositorio verificable. |

---

## Checklist final de entrega

- [ ] Definí una necesidad clara y un público objetivo.
- [ ] Consumí exactamente tres API REST independientes.
- [ ] Integré carga, éxito, vacío, error y reintento.
- [ ] Implementé `shared_preferences` y `sqflite`.
- [ ] Probé la app después de cerrar y volver a abrir.
- [ ] Organicé modelos, servicios, repositorios, providers y vistas.
- [ ] Implementé animaciones con intención.
- [ ] Probé claro/oscuro, teléfonos, tableta y conexión fallida.
- [ ] Ejecuté `flutter analyze` y `flutter test`.
- [ ] Creé APK y AAB release firmados.
- [ ] Instalé el APK en un dispositivo real o emulador.
- [ ] Protegí claves y keystore.
- [ ] Completé el README con enlaces y evidencias.
- [ ] Mantuve commits semánticos durante el desarrollo.
- [ ] Preparé una sustentación técnica y de experiencia de usuario.
