# Clase 10: Listas Eficientes (`ListView.builder` / `GridView.builder`), Búsqueda y Datos desde JSON

En esta clase el catálogo se prepara para colecciones extensas mediante listas y cuadrículas que construyen elementos bajo demanda. También se cargan películas desde JSON y se integran búsqueda, filtros, estados vacíos y manejo de datos inválidos.

## Contenido

- [Objetivo](#objetivo)
- [Tarea](#tarea)
- [Fundamentos UX/UI](#fundamentos-uxui)
- [Rúbrica de evaluación](#rúbrica-de-evaluación)
- [Dinámica de clase](#dinámica-de-clase)
- [Fundamentos teóricos](#fundamentos-teóricos)
- [Guía paso a paso](#guía-paso-a-paso)
- [Alternativas y retos opcionales](#alternativas-y-retos-opcionales)
- [Checklist y solución de errores](#checklist-y-solución-de-errores)
- [Recursos y documentación](#recursos-y-documentación)
- [Ejemplos en la industria](#ejemplos-en-la-industria)
- [Reflexión final](#reflexión-final)

## Objetivo

Escalar el catálogo para que maneje **colecciones extensas y datos externos estructurados en JSON** sin sacrificar fluidez visual ni claridad arquitectónica. Se trabajan `ListView.builder`, `ListView.separated`, `GridView.builder`, `SliverList` / `SliverGrid` (vía `CustomScrollView`), **búsqueda reactiva con filtros combinables** y **decodificación segura de JSON** (`jsonDecode` + `Pelicula.fromMap`) conectada con el flujo desde la lista hasta el detalle de cada elemento.

Desde los pilares del curso, la sesión enfatiza **Clean Code** (separar el parseo de JSON y la lógica de filtrado de los widgets), **UX/UI** (scroll fluido a $60\text{–}120\text{ FPS}$, retroalimentación de búsqueda, estados vacío y de error de datos), **Desarrollo con Flutter** (construcción perezosa bajo demanda) y **Evaluación de app** (medición de elementos construidos en pantalla, resiliencia ante JSON malformado o vacío y pruebas sobre búsqueda/parseo).

### Cambio pedagógico

La colección debe permitir explorar información, no solo mostrar tarjetas. Además del catálogo de películas, puede trabajarse el archivo JSON de cartas o actividades del juego social. La interfaz debe diferenciar carga inicial, búsqueda activa, resultados y lista vacía.

### Ejercicio asignado: Explorador de recetas

Esta clase empieza desde cero con `flutter create explorador_recetas`. Carga al menos 10 recetas desde JSON local y usa `.builder`, búsqueda, filtros y estados vacío/error. No continúes el panel de equipo ni uses una API remota.

> **Requisito técnico:** Flutter 3.35 o superior (Dart 3.x) y paquete `provider` heredado de la Clase 09.

## Tarea

### De la Lista al Detalle

Crea desde cero un proyecto llamado `explorador_recetas`. Usa un JSON local propio, construye listas y cuadrículas bajo demanda y añade búsqueda, filtros y navegación al detalle sin continuar el panel de equipo.

### Requisitos obligatorios del entregable

1. **Fuente de datos JSON (`assets/data/peliculas.json`):** Crear un archivo JSON válido con al menos 10 películas, declararlo en `pubspec.yaml` dentro de `flutter.assets` y cargar/decodificarlo con `dart:convert` (`jsonDecode`) y `Pelicula.fromMap`, manejando campos faltantes o tipos inesperados sin romper la aplicación.

2. **Listas y cuadrículas perezosas (`.builder` / `.separated`):** Reemplazar el renderizado ansioso de listas/cuadrículas por `ListView.builder` / `ListView.separated` en la vista detallada y `GridView.builder` en la vista compacta (o `CustomScrollView` con slivers), garantizando scroll fluido y navegación al detalle de cada ítem.

3. **Búsqueda y filtrado en el catálogo:** Incorporar un campo de búsqueda (por título, género o año) con botón para limpiar el texto, combinable con el filtro *"Favoritas"* y el ordenamiento de la Clase 07, mostrando un **estado vacío específico** cuando la consulta no arroje coincidencias.

4. **Separación de responsabilidades (Clean Code):** Ubicar la carga y decodificación de JSON en una clase o servicio dedicado (por ejemplo, `lib/data/repositorio_peliculas.dart`) y mantener la lógica de búsqueda/filtrado fuera de `build()`.

5. **Evaluación de rendimiento y resiliencia:** Incluir en el `README.md` del proyecto una tabla con los **tiempos/comportamiento de scroll**, **casos de prueba de búsqueda y JSON corrupto/vacío** y el **análisis UX/UI** de la búsqueda.

6. **Git y evidencias:** Mínimo **3 commits semánticos**, repositorio limpio (sin `build/` ni `.dart_tool/`, `flutter analyze` sin errores) y capturas en `docs/`: `lista-builder.png`, `busqueda-activa.png` y `json-sin-resultados.png`.

> **Alcance de la sesión:** En esta clase se carga el catálogo desde JSON local y se habilita la búsqueda en el flujo de lista a detalle. La integración con servicios remotos asincrónicos (`FutureBuilder` / `StreamBuilder`) y estados de carga en red se profundiza en la **Clase 12**, y la persistencia de favoritos/votos en **Clase 13**.

## Fundamentos UX/UI

Para una lista extensa, rendimiento y orientación son parte de la experiencia:

- **Fluidez:** construye los elementos bajo demanda para que el desplazamiento siga respondiendo al crecer el catálogo.
- **Feedback de búsqueda:** deja claro qué consulta está activa y permite limpiarla con facilidad.
- **Estados completos:** diferencia carga, error de datos, consulta sin resultados y lista disponible.
- **Contenido resiliente:** valida JSON externo para que campos inesperados no interrumpan la navegación.
- **Continuidad:** conserva filtros y acceso al detalle de cada elemento, también al cambiar entre lista y cuadrícula.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **1. Carga y decodificación JSON** | `assets/data/peliculas.json` registrado en `pubspec.yaml`, decodificado con `jsonDecode` y `Pelicula.fromMap` con manejo seguro de nulos/tipos y errores. | Carga el JSON, pero falla ante campos faltantes o mezcla el parseo directamente dentro de widgets. | Mantiene la lista hardcodeada o lanza excepciones no controladas al leer el JSON. | No implementa carga desde JSON. | **/ 1.0** | 
| **2. Uso de `.builder` / `.separated`** | `ListView.separated` / `ListView.builder` y `GridView.builder` (o slivers) implementados correctamente; navegación al detalle funcional en todas las vistas. | Usa `.builder` en una vista y deja `Wrap`/lista completa en otra, o presenta problemas de scroll/restricciones. | Renderiza colecciones grandes con `Column` o `ListView(children: ...)` sin construcción bajo demanda. | No implementa listas dinámicas. | **/ 1.0** | 
| **3. Búsqueda y UX/UI** | Búsqueda reactiva con botón de limpiar, combinación con filtros existentes, estado vacío informativo y sin desbordamientos en tema claro/oscuro. | Busca solo por título sin limpiar rápido o carece de estado vacío específico al no haber resultados. | La búsqueda rompe el layout o no filtra correctamente. | No implementa búsqueda. | **/ 1.0** | 
| **4. Clean Code y modularidad** | Servicio de datos separado, lógica de búsqueda limpia, `TextEditingController` liberado en `dispose()` y `flutter analyze` sin errores. | Código funcional pero con lógica de búsqueda/JSON mezclada en `build` o sin `dispose()` del controlador. | Código duplicado o desordenado que dificulta su lectura y prueba. | No cumple criterios básicos de Clean Code. | **/ 1.0** | 
| **5. Evaluación, Git y evidencias** | $\ge 3$ commits semánticos, 3 capturas en `docs/`, pruebas de búsqueda/JSON documentadas y análisis UX/UI completo en el README. | Commits genéricos o falta una captura/prueba documentada. | Subida manual sin historial Git, incluye `build/` o repositorio privado. | No entrega enlace. | **/ 1.0** | 

## Dinámica de clase

### "El Mapa de tu App"

* **Duración sugerida:** 120 minutos

* **Modalidad:** Demostración guiada + laboratorio práctico + auditoría de rendimiento y datos en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento — ¿Qué pasa con 500 tarjetas en un `ListView(children: ...)`? (15 min)**

   * Comparación en **el mapa de la app** entre construir todos los widgets de golpe frente a construir solo los visibles en el viewport (`itemBuilder`).

2. **Bloque 2: Constructores `builder`, `separated` y `GridView.builder` (25 min)**

   * Anatomía de `itemCount` e `itemBuilder`, separadores con `ListView.separated`, cuadrículas adaptativas con `SliverGridDelegateWithMaxCrossAxisExtent` o `FixedCrossAxisCount` y cuidados de *layout* (`shrinkWrap`, `Expanded`, `SliverFillRemaining`).

3. **Bloque 3: Laboratorio guiado — JSON local y repositorio de datos (30 min)**

   * Estructura de `assets/data/peliculas.json`, registro en `pubspec.yaml`, uso de `jsonDecode` + `Pelicula.fromMap` y validación defensiva ante datos incompletos.

4. **Bloque 4: Reto práctico — Barra de búsqueda, filtros combinados y estado vacío (30 min)**

   * *Checkpoint en aula:* escribir un término en el buscador, verificar coincidencias parciales insensibles a mayúsculas, limpiar la búsqueda y comprobar el estado vacío cuando no hay coincidencias.

5. **Bloque 5: Evaluación de casos borde y rendimiento (15 min)**

   * Simulación de JSON vacío o con campos corruptos, prueba de desplazamiento rápido y revisión de *warnings* en consola.

6. **Bloque 6: Análisis estático, Git y cierre (5 min)**

   * Ejecución de `flutter analyze`, registro de commits semánticos y revisión del checklist.

## Fundamentos teóricos

### 1. Construcción perezosa (*Lazy*) vs. construcción ansiosa (*Eager*)

Cuando renderizas una colección con `Column(children: [...])` o `ListView(children: [...])`, Flutter instancia **todos** los widgets hijos de inmediato, incluso los que están fuera de la pantalla. Si el catálogo crece a cientos de elementos, el tiempo de inicio y el consumo de memoria aumentan antes de que el usuario desplace un solo píxel.

Los constructores **`.builder`** y **`.separated`** invocan `itemBuilder` **bajo demanda**, únicamente para los elementos cercanos al área visible (*viewport*) y reciclando o destruyendo los que quedan lejos al hacer scroll.

| Constructor | Cuándo conviene usarlo | Ventaja principal | 
| ----- | ----- | ----- | 
| `ListView.builder` | Listas extensas o de longitud dinámica en un eje | Crea ítems solo bajo demanda conforme avanza el scroll | 
| `ListView.separated` | Listas con divisores o separadores entre elementos | Inserta `separatorBuilder` solo entre ítems adyacentes (no tras el último) | 
| `GridView.builder` | Catálogos en cuadrícula (pósters, tarjetas compactas) | Combina construcción perezosa con distribución en columnas mediante `gridDelegate` | 
| `CustomScrollView` + `Sliver*` | Pantallas con cabecera colapsable, bloques mixtos o scroll unificado | Coordina múltiples secciones desplazables dentro de un único *viewport* | 

### 2. Anatomía de `ListView.builder` y `GridView.builder`

```
ListView.separated(
  padding: const EdgeInsets.all(16),
  itemCount: elementos.length,
  separatorBuilder: (context, index) => const SizedBox(height: 12),
  itemBuilder: (context, index) {
    final pelicula = elementos[index];
    return TarjetaPelicula(
      pelicula: pelicula,
      onTap: () => abrirDetalle(context, pelicula),
    );
  },
)

```

Para cuadrículas en `GridView.builder`, `gridDelegate` define cómo se reparten las columnas:

* **`SliverGridDelegateWithMaxCrossAxisExtent`:** Calcula automáticamente cuántas columnas caben según `maxCrossAxisExtent` y el ancho disponible, adaptándose de forma natural a teléfonos y tabletas.

* **`SliverGridDelegateWithFixedCrossAxisCount`:** Fija el número exacto de columnas (`crossAxisCount`) y controla proporciones con `childAspectRatio` o `mainAxisExtent`.

> **Regla de layout en Flutter:** Un `ListView` o `GridView` necesita **restricciones de tamaño acotadas** en su eje principal. Si va dentro de una `Column`, envuélvelo en `Expanded` (o usa `shrinkWrap: true` solo cuando la lista sea corta y esté dentro de un contenedor desplazable, evitando anidar listas grandes).

### 3. Lectura y decodificación segura de JSON en Dart

Un archivo `.json` en `assets/` es texto plano hasta que se decodifica. El flujo estándar en Dart combina `rootBundle.loadString` (o carga previa/servicio), `jsonDecode` de `dart:convert` y el constructor `factory Pelicula.fromMap(...)`:

```
import 'dart:convert';
import 'package:flutter/services.dart' show rootBundle;
import '../models/pelicula.dart';

Future<List<Pelicula>> cargarCatalogoDesdeAsset(String rutaAsset) async {
  final textoJson = await rootBundle.loadString(rutaAsset);
  final decodificado = jsonDecode(textoJson);

  if (decodificado is! List) {
    throw const FormatException('El JSON raíz debe ser una lista de películas');
  }

  final resultado = <Pelicula>[];
  for (final item in decodificado) {
    if (item is Map<String, dynamic>) {
      resultado.add(Pelicula.fromMap(item));
    }
  }
  return resultado;
}

```

#### Buenas prácticas al trabajar con JSON (Clean Code y Evaluación)

* **Validación de estructura:** Comprueba el tipo devuelto por `jsonDecode` antes de castear (`is! List`, `is Map<String, dynamic>`).

* **Valores por defecto (`??`):** Un JSON real puede omitir sinopsis, calificación o imagen; `fromMap` debe asignar valores seguros en lugar de lanzar errores nulos.

* **Separación de capas:** Mantén el acceso a `rootBundle` y `jsonDecode` fuera de los widgets para poder probar y auditar el parseo con facilidad.

### 4. Diseño de búsqueda y experiencia de usuario (UX/UI)

Una búsqueda efectiva en aplicaciones móviles no solo filtra texto: **guía y responde al usuario** en cada instante:

| Principio UX/UI | Qué exige en la búsqueda del catálogo | Beneficio percibido | 
| ----- | ----- | ----- | 
| **Visibilidad inmediata** | Mostrar el conteo de resultados o el filtro activo mientras se escribe | El usuario sabe si la búsqueda está restringiendo el catálogo | 
| **Prevención y recuperación rápida** | Incluir un botón de limpiar (`Icons.clear`) cuando el campo tiene texto | Evita borrar carácter por carácter con el teclado | 
| **Búsqueda tolerante** | Comparar en minúsculas (`.toLowerCase()`) y recortar espacios (`.trim()`) | Coincide aunque el usuario escriba con mayúsculas o espacios extra | 
| **Estado vacío útil** | Si no hay coincidencias, mostrar mensaje claro + botón *"Limpiar búsqueda"* | Evita pantallas vacías confusas o callejones sin salida | 

## Guía paso a paso

### Paso 1: Preparar el proyecto base

Crea desde cero el proyecto asignado. No copies carpetas ni código de clases anteriores.

```
flutter create explorador_recetas
cd explorador_recetas
flutter pub get
git init
git add .
git commit -m "chore: iniciar proyecto desde base de clase 09"

```

### Paso 2: Crear `assets/data/peliculas.json` y registrarlo en `pubspec.yaml`

Crea la carpeta `assets/data/` y agrega `assets/data/peliculas.json` con al menos 10 películas estructuradas como objetos JSON:

```
[
  {
    "id": 1,
    "titulo": "El Viaje de Chihiro",
    "genero": "Animación",
    "anio": 2001,
    "calificacion": 8.6,
    "imagen": "assets/img/pelicula_1.jpg",
    "sinopsis": "Una niña queda atrapada en un mundo de espíritus y debe encontrar la forma de liberar a sus padres."
  },
  {
    "id": 2,
    "titulo": "Interestelar",
    "genero": "Ciencia Ficción",
    "anio": 2014,
    "calificacion": 8.7,
    "imagen": "assets/img/pelicula_2.jpg",
    "sinopsis": "Un grupo de exploradores viaja a través de un agujero de gusano en busca de un nuevo hogar para la humanidad."
  }
]

```

Registra la carpeta de assets en `pubspec.yaml`:

```
flutter:
  uses-material-design: true
  assets:
    - assets/img/
    - assets/data/peliculas.json

```

Ejecuta `flutter pub get` y guarda el avance:

```
git add .
git commit -m "feat: agregar archivo peliculas.json y registrar assets"

```

### Paso 3: Crear el servicio de carga y decodificación (`lib/data/repositorio_peliculas.dart`)

Crea `lib/data/repositorio_peliculas.dart` para centralizar la lectura del asset, la decodificación JSON y el mapeo seguro hacia `Pelicula`:

```
import 'dart:convert';
import 'package:flutter/services.dart' show rootBundle;
import '../models/pelicula.dart';

class RepositorioPeliculas {
  final String rutaAsset;

  const RepositorioPeliculas({
    this.rutaAsset = 'assets/data/peliculas.json',
  });

  Future<List<Pelicula>> obtenerPeliculas() async {
    final contenido = await rootBundle.loadString(rutaAsset);
    final datos = jsonDecode(contenido);

    if (datos is! List) {
      throw const FormatException('Estructura JSON inválida: se esperaba una lista.');
    }

    final peliculasCargadas = <Pelicula>[];
    for (final elemento in datos) {
      if (elemento is Map<String, dynamic>) {
        peliculasCargadas.add(Pelicula.fromMap(elemento));
      }
    }
    return peliculasCargadas;
  }
}

```

> **Consejo de Clean Code:** Si `Pelicula.fromMap` recibe un campo `anio` o `calificacion` con tipos inconsistentes en algún registro de prueba, normaliza esos campos en `Pelicula.fromMap` usando `num` / `int.tryParse` para que un registro defectuoso no tumbe todo el catálogo.

### Paso 4: Implementar la lógica de búsqueda y filtrado (`lib/logica/busqueda_catalogo.dart`)

Crea `lib/logica/busqueda_catalogo.dart` para mantener la regla de búsqueda pura y reutilizable fuera de los widgets:

```
import '../models/pelicula.dart';

/// Filtra películas por consulta de texto (título, género o año)
/// y opcionalmente restringe al conjunto de IDs favoritos.
List<Pelicula> buscarPeliculas(
  List<Pelicula> origen, {
  required String consulta,
  required bool soloFavoritas,
  required Set<int> idsFavoritos,
}) {
  final termino = consulta.trim().toLowerCase();

  return origen.where((pelicula) {
    if (soloFavoritas && !idsFavoritos.contains(pelicula.id)) {
      return false;
    }
    if (termino.isEmpty) {
      return true;
    }
    final coincideTitulo = pelicula.titulo.toLowerCase().contains(termino);
    final coincideGenero = pelicula.genero.toLowerCase().contains(termino);
    final coincideAnio = pelicula.anio.toString().contains(termino);
    return coincideTitulo || coincideGenero || coincideAnio;
  }).toList();
}

```

Registra el repositorio y la lógica de búsqueda en Git:

```
git add .
git commit -m "feat: agregar repositorio JSON y logica de busqueda filtrable"

```

### Paso 5: Construir la barra de búsqueda y el estado vacío de búsqueda

En la pantalla principal (`lib/screens/home_screen.dart`), declara un `TextEditingController _busquedaController` y una cadena `_consultaBusqueda = ''` dentro de `_HomeScreenState`. Recuerda liberar `_busquedaController.dispose()` en `dispose()`.

```
Widget _construirBuscador(BuildContext context) {
  return TextField(
    controller: _busquedaController,
    textInputAction: TextInputAction.search,
    decoration: InputDecoration(
      hintText: 'Buscar por título, género o año...',
      prefixIcon: const Icon(Icons.search),
      suffixIcon: _consultaBusqueda.isEmpty
          ? null
          : IconButton(
              tooltip: 'Limpiar búsqueda',
              icon: const Icon(Icons.clear),
              onPressed: () {
                _busquedaController.clear();
                setState(() => _consultaBusqueda = '');
              },
            ),
      border: OutlineInputBorder(
        borderRadius: BorderRadius.circular(12),
      ),
    ),
    onChanged: (valor) => setState(() => _consultaBusqueda = valor),
  );
}

Widget _construirSinCoincidencias(BuildContext context) {
  return Padding(
    padding: const EdgeInsets.symmetric(vertical: Espacio.xl),
    child: Column(
      children: [
        const Icon(Icons.search_off, size: 64),
        const SizedBox(height: Espacio.m),
        Text(
          _consultaBusqueda.isEmpty
              ? 'No hay películas que cumplan con los filtros activos.'
              : 'No se encontraron resultados para "$_consultaBusqueda".',
          textAlign: TextAlign.center,
        ),
        const SizedBox(height: Espacio.m),
        OutlinedButton(
          onPressed: () {
            _busquedaController.clear();
            setState(() {
              _consultaBusqueda = '';
              _soloFavoritas = false;
            });
          },
          child: const Text('Restablecer filtros'),
        ),
      ],
    ),
  );
}

```

### Paso 6: Migrar a `ListView.separated` y `GridView.builder`

Reemplaza las colecciones renderizadas de forma ansiosa por constructores perezosos conectando cada ítem con `abrirDetalle(context, pelicula)`:

```
Widget _construirListaDetallada(List<Pelicula> elementos) {
  return ListView.separated(
    itemCount: elementos.length,
    separatorBuilder: (_, __) => const SizedBox(height: Espacio.m),
    itemBuilder: (context, index) {
      final pelicula = elementos[index];
      return _construirTarjeta(context, pelicula);
    },
  );
}

Widget _construirCuadriculaCompacta(List<Pelicula> elementos) {
  return GridView.builder(
    itemCount: elementos.length,
    gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
      maxCrossAxisExtent: 220,
      mainAxisSpacing: Espacio.m,
      crossAxisSpacing: Espacio.m,
      childAspectRatio: 2 / 3,
    ),
    itemBuilder: (context, index) {
      final pelicula = elementos[index];
      return _construirCompacta(context, pelicula);
    },
  );
}

```

> **Cuidado con el scroll anidado:** Si toda la pantalla ya se desplaza con un único `SingleChildScrollView` o `CustomScrollView`, evita colocar un `ListView` sin altura acotada adentro; usa `Expanded` cuando el constructor viva dentro de una `Column`, o emplea `SliverList` / `SliverGrid` dentro de un `CustomScrollView`.

Registra la búsqueda y los constructores `.builder` en Git:

```
git add .
git commit -m "feat: integrar busqueda reactiva y vistas con ListView y GridView builder"

```

### Paso 7: Evaluar búsqueda, JSON y rendimiento

Ejecuta estas verificaciones antes de tomar las evidencias:

| Escenario de prueba | Resultado esperado | Eje evaluado | 
| ----- | ----- | ----- | 
| Escribir parte de un título o género en el buscador | Filtra en tiempo real sin distinguir mayúsculas/minúsculas | UX/UI (respuesta inmediata) | 
| Pulsar el botón de limpiar (`X`) en el buscador | Vacía el campo y restaura la lista correspondiente | UX/UI (recuperación rápida) | 
| Buscar un texto inexistente (ej. `"zzzz"`) | Muestra `_construirSinCoincidencias` con botón *"Restablecer filtros"* | UX/UI (estado vacío útil) | 
| Tocar una película en vista detallada, compacta o búsqueda | Abre `DetalleScreen` conservando favoritos y votos del `Provider` | Flutter (flujo lista $\rightarrow$ detalle) | 
| Alterar temporalmente un campo opcional en `peliculas.json` | La app parsea sin crashear aplicando valores por defecto | Evaluación (resiliencia de datos) | 
| Desplazar rápidamente el catálogo con scroll | Fluidez constante sin desbordamientos (`RenderFlex overflow`) | Clean Code y UX/UI | 

### Paso 8: Documentar evidencias y subir a GitHub

Guarda las capturas `docs/lista-builder.png`, `docs/busqueda-activa.png` y `docs/json-sin-resultados.png`, corre `flutter analyze` y agrega estas secciones al `README.md` de tu repositorio:

```
### Evaluación de listas, búsqueda y JSON
| Aspecto evaluado | Comportamiento observado | Mejora o hallazgo |
| :--- | :--- | :--- |
| Construcción perezosa (`.builder` / `.separated`) | ... | ... |
| Búsqueda + filtro *"Favoritas"* | ... | ... |
| Resiliencia ante JSON incompleto o sin resultados | ... | ... |

### Análisis UX/UI de la búsqueda
| Interacción | Respuesta del sistema | Retroalimentación | Qué pasaría si faltara |
| :--- | :--- | :--- | :--- |
| Escribir término de búsqueda | Filtra coincidencias en vivo | Lista actualizada + conteo visible | El usuario no sabría si el filtro actúa |
| Pulsar limpiar (`X`) | Borra texto y restaura vista | Campo limpio al instante | Borrado manual lento en móvil |
| Sin coincidencias | Muestra estado vacío con acción | Mensaje claro + *"Restablecer filtros"* | Pantalla vacía sin guía de salida |

```

```
flutter analyze
git add .
git commit -m "docs: agregar evaluacion de listas, busqueda, JSON y capturas"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main

```

## Alternativas y retos opcionales

### Ejemplo de referencia

En **CineMóvil**, migrar a JSON y constructores `.builder` prepara el catálogo para crecer sin reescribir la interfaz:

* **Catálogo desacoplado:** `assets/data/peliculas.json` alimenta a `RepositorioPeliculas`, que entrega instancias tipadas de `Pelicula` mediante `Pelicula.fromMap`.

* **Exploración fluida:** La vista detallada usa `ListView.separated` y la vista compacta usa `GridView.builder`, permitiendo buscar por título, género o año y abrir directamente el detalle de cualquier película.

### Otras alternativas técnicas

1. **`SearchDelegate` / `SearchAnchor`:** Componentes nativos de Material 3 para experiencias de búsqueda dedicadas o con barra expandible.

2. **`CustomScrollView` con `SliverAppBar`, `SliverList` y `SliverGrid`:** Ideal cuando se desea combinar un encabezado que se oculta al hacer scroll con listas o cuadrículas perezosas en una sola superficie desplazable.

3. **`compute()` / `Isolate.run()`:** Útil cuando el archivo JSON es muy grande y decodificarlo en el hilo principal podría retrasar fotogramas.

4. **Pruebas unitarias sobre `buscarPeliculas` y `Pelicula.fromMap`:** Verificar con `flutter_test` la búsqueda insensible a mayúsculas, la combinación con favoritas y la tolerancia a campos ausentes en mapas JSON.

### Retos opcionales

1. **Búsqueda con *debounce*:** Retrasa ligeramente la ejecución de la búsqueda mientras el usuario teclea rápido para evitar cálculos redundantes.

2. **Chips de género rápidos:** Agrega chips horizontales junto al buscador para filtrar por género con un toque y combinarlos con el texto ingresado.

3. **Pruebas automatizadas de búsqueda y JSON:** Escribe tests unitarios en `test/busqueda_json_test.dart` cubriendo coincidencias parciales, lista vacía y `fromMap` con datos faltantes.

4. **Migración a `CustomScrollView`:** Reemplaza el contenedor principal por un `CustomScrollView` usando `SliverToBoxAdapter` y `SliverList` / `SliverGrid`.

## Checklist y solución de errores

### Checklist antes de entregar

* \[ \] `assets/data/peliculas.json` existe, tiene al menos 10 películas y está declarado en `pubspec.yaml`.

* \[ \] `RepositorioPeliculas` decodifica con `jsonDecode` y `Pelicula.fromMap` sin mezclar lógica en los widgets.

* \[ \] Se utilizan `ListView.builder` / `ListView.separated` y `GridView.builder` (o slivers) con navegación al detalle.

* \[ \] La búsqueda funciona en tiempo real, incluye botón para limpiar, se combina con los filtros y muestra un estado vacío ante 0 resultados.

* \[ \] `_busquedaController` se libera en `dispose()` y `flutter analyze` finaliza sin errores.

* \[ \] El repositorio contiene las 3 capturas en `docs/`, el análisis UX/UI y de evaluación en el `README.md` y al menos 3 commits semánticos.

### Errores frecuentes

* **`Unable to load asset: assets/data/peliculas.json`:** Falta declarar la ruta en `pubspec.yaml` bajo `flutter: assets:` o no ejecutaste `flutter pub get` / *hot restart* (`R`) tras editar `pubspec.yaml`.

* **`FormatException: Unexpected character` al llamar a `jsonDecode`:** El archivo JSON tiene comas colgantes, comillas simples o sintaxis inválida; valídalo antes de ejecutar.

* **`Vertical viewport was given unbounded height`:** Colocaste un `ListView.builder` o `GridView.builder` dentro de una `Column` sin darle altura finita (`Expanded`) o sin usar slivers.

* **`_TextEditingController` usado después de `dispose()`:** Asegúrate de llamar a `_busquedaController.dispose()` dentro de `dispose()` en el `State` y no acceder a él tras desmontar el widget.

* **No aparecen resultados al escribir en mayúsculas:** Normaliza tanto la consulta como los campos de texto con `.toLowerCase()`.

* **La búsqueda no se limpia al tocar el chip *"Restablecer filtros"*:** Asegúrate de limpiar tanto `_busquedaController.clear()` como `_consultaBusqueda = ''` dentro de `setState`.

## Recursos y documentación

- [Flutter: listas largas con `ListView.builder`](https://docs.flutter.dev/cookbook/lists/long-lists)
- [API de `GridView.builder`](https://api.flutter.dev/flutter/widgets/GridView/GridView.builder.html)
- [Dart: codificación y decodificación JSON](https://dart.dev/libraries/dart-convert)
- [Flutter: agregar assets](https://docs.flutter.dev/ui/assets/assets-and-images)
- Documenta los resultados de rendimiento, casos de JSON inválido y el comportamiento de búsqueda.

## Ejemplos en la industria

- **Catálogos de streaming:** cargan carátulas conforme el usuario se desplaza para manejar colecciones extensas.
- **Tiendas en línea:** combinan búsqueda, filtros y cuadrículas de productos manteniendo el estado de selección.
- **Aplicaciones de noticias:** procesan datos estructurados de servicios externos y distinguen carga, error y ausencia de contenido.

## Reflexión final

- ¿Qué diferencia percibiste entre construir todos los elementos y construirlos bajo demanda?
- ¿Qué debería ver la persona usuaria cuando el JSON está vacío, incompleto o malformado?
- ¿Cómo evitarías que una búsqueda activa se pierda al entrar al detalle y volver?