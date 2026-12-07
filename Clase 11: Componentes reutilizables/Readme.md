# Clase 11: Componentes reutilizables

En esta clase se construye una pequeña biblioteca de componentes reutilizables. Cada componente se relaciona con su par en Figma, expone una API parametrizada con variantes y estados, se prueba con pruebas de widgets y se revisa desde la accesibilidad.

## Objetivo

- **Relacionar componentes Figma y widgets Flutter:** componente, variante y propiedad en Figma equivalen a widget, `enum` y parámetro en Flutter.
- **Crear componentes parametrizados** con una API clara, mínima y tipada.
- **Trabajar variantes y estados:** compacta o detallada, normal, seleccionada y deshabilitada.
- **Introducir pruebas de widgets** con `testWidgets`.
- **Revisar la accesibilidad** de cada componente: semántica, áreas táctiles, contraste y escala de texto.

**Entregable:** una pequeña biblioteca de componentes reutilizables (ejercicio asignado: `componentes_finanzas`), con una pantalla galería que muestra todas las variantes y estados.

> **Requisito técnico:** Flutter 3.35 o superior (Dart 3.x). El proyecto empieza desde cero: no se continúa el explorador de la Clase 10 ni se usa `provider`.

## Ejercicio asignado: Biblioteca de componentes para finanzas personales

Crea desde cero `flutter create componentes_finanzas`. Construye componentes para **movimiento**, **saldo**, **categoría** y **estado vacío**, y documenta para cada uno su par en Figma, sus variantes, sus parámetros, sus estados y su prueba.

### Requisitos obligatorios

1. **Biblioteca en `lib/widgets/`:** al menos 4 componentes cohesivos: `TarjetaMovimiento`, `InsigniaCategoria`, `ResumenSaldo` y `EstadoVacio`.
2. **Correspondencia con Figma:** una tabla en el `README.md` que asocie cada componente, variante y propiedad de Figma con su widget, `enum` o parámetro en Flutter. Si no tienes archivo en Figma, usa un boceto con la misma estructura.
3. **API limpia:** cada widget recibe solo datos y *callbacks* (sin `rootBundle`, sin lógica de negocio), usa `Theme.of(context)` y evita más de tres parámetros booleanos.
4. **Variantes y estados:** al menos un componente con dos variantes (por ejemplo compacta y detallada) y estados normal, seleccionado y deshabilitado.
5. **Galería:** una pantalla `GaleriaComponentes` que muestre cada componente en todas sus variantes y estados, en tema claro y oscuro.
6. **Pruebas de widgets:** al menos 3 pruebas en `test/` (render y *callback*, etiqueta semántica, y escala de texto 2.0 o área táctil mínima).
7. **Accesibilidad:** checklist en el `README.md` con semántica, áreas táctiles de al menos 48 dp, contraste, información que no dependa solo del color y escala de texto.
8. **Git y evidencias:** mínimo 3 commits semánticos, sin `build/` ni `.dart_tool/`, `flutter analyze` y `flutter test` sin errores, y capturas en `docs/`: `galeria-componentes.png`, `estados-componente.png` y `estado-vacio.png`.

> **Alcance:** esta clase trabaja componentes con datos de ejemplo en memoria. Los servicios remotos y los estados de red se ven en la Clase 12 y la persistencia en la Clase 13.

## Fundamentos UX/UI

- **Consistencia:** un componente se ve y se comporta igual en todas las pantallas donde aparece.
- **Variantes con propósito:** cada variante responde a un contexto de uso real, no a una preferencia estética.
- **Estados completos:** el usuario debe distinguir qué se puede tocar, qué está seleccionado y qué está deshabilitado.
- **Accesibilidad por defecto:** la etiqueta semántica, el área táctil y el contraste viven dentro del componente, de modo que corregirlos mejora todas las pantallas a la vez.
- **Reutilización responsable:** se extrae lo que se repite o aclara una pantalla, no todo lo que se pueda extraer.

## Rúbrica de evaluación

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) |
| --- | --- | --- | --- | --- |
| **1. Componentes y API** | 4 o más widgets en `lib/widgets/` con API clara, parámetros sensatos, sin duplicación y `flutter analyze` limpio. | Extrae componentes, pero quedan bloques duplicados o constructores confusos. | Métodos `_construir...` enormes en las pantallas o lógica de datos dentro de widgets. | No crea componentes. |
| **2. Figma a Flutter, variantes y estados** | Tabla completa de correspondencia; variantes con `enum` y estados normal, seleccionado y deshabilitado bien resueltos. | Tabla parcial o estados incompletos. | Variantes con muchos booleanos sueltos o sin relación con el diseño. | No documenta ni implementa variantes. |
| **3. Pruebas de widgets** | 3 o más pruebas que cubren render, *callback*, semántica y escala de texto o área táctil, todas en verde. | 1 o 2 pruebas básicas. | Pruebas que no se ejecutan o no verifican nada. | No incluye pruebas. |
| **4. Accesibilidad** | `Semantics` correcto, áreas de al menos 48 dp, contraste suficiente, sin depender solo del color, sin desbordes con texto al 200 %. | Cumple la mayoría, con algún detalle pendiente. | Controles difíciles de operar o información solo por color. | Ignora la accesibilidad. |
| **5. Galería, Git y evidencias** | Galería completa en tema claro y oscuro, 3 capturas, 3 o más commits semánticos y README completo. | Falta una evidencia o los commits son genéricos. | Sin historial Git o incluye `build/`. | No entrega enlace. |

## Dinámica de clase (120 minutos)

1. **Calentamiento (15 min):** inspeccionar un componente en Figma (propiedades, variantes, estados) y dibujar su API antes de escribir código.
2. **Figma y Flutter (20 min):** tabla de correspondencia, `enum` para variantes, parámetros requeridos u opcionales y *callbacks* tipados.
3. **Laboratorio (30 min):** construir `EstadoVacio` y `TarjetaMovimiento` con variantes y estados.
4. **Pruebas de widgets (25 min):** `testWidgets`, `pumpWidget`, `find`, `tap`, semántica y escala de texto.
5. **Accesibilidad y galería (25 min):** auditar con `Semantics`, probar texto al 200 % y revisar el tema oscuro en la galería.
6. **Cierre (5 min):** `flutter analyze`, `flutter test`, commits y checklist.

## Fundamentos teóricos

### 1. De Figma a Flutter

Un componente bien diseñado en Figma ya trae su API: propiedades, variantes y estados. El trabajo en Flutter es traducirla con fidelidad.

| Figma | Flutter | Ejemplo |
| --- | --- | --- |
| Componente | Widget en `lib/widgets/` | `TarjetaMovimiento` |
| Variante (propiedad con opciones cerradas) | `enum` | `VarianteTarjeta { compacta, detallada }` |
| Propiedad booleana | `bool` con valor por defecto | `seleccionada = false` |
| Propiedad de texto | `String` | `etiquetaAccion` |
| Propiedad de instancia (*slot*) | `Widget?` | `trailing` |
| Estado (hover, pressed, disabled) | `InkWell`, `onTap: null`, `ColorScheme` | tarjeta deshabilitada si `onTap` es `null` |
| Estilos y variables | `Theme.of(context)` y tokens | `Espacio.m`, `colorScheme.primary` |

### 2. Componentes parametrizados, variantes y estados

- **Requerido lo indispensable, opcional con valor por defecto sensato.** Un componente debe poder usarse con dos o tres parámetros.
- **Variantes cerradas con `enum`**, no con una colección de booleanos que permiten combinaciones imposibles.
- **Estados derivados de datos y *callbacks*:** si `onTap` es `null`, el componente se ve y se comporta como deshabilitado.
- **Un solo origen de estilo:** colores y tipografías vienen del tema, nunca de valores fijos dentro del widget.

| Estado | Cómo se expresa | Qué debe percibir el usuario |
| --- | --- | --- |
| Normal | Valores por defecto | Se puede tocar |
| Seleccionado | `seleccionada: true` | Fondo distinto, no solo un cambio de color |
| Deshabilitado | `onTap: null` | No responde y se anuncia como no interactivo |
| Vacío | `EstadoVacio` con acción | Qué pasó y cómo salir |

### 3. Cuándo extraer y cuándo no

| Situación | Decisión |
| --- | --- |
| El bloque aparece en 2 o más lugares | Extraer a `lib/widgets/` |
| Una pantalla tiene un bloque largo que oculta su estructura | Extraer para aclarar `build()` |
| Un `Text` simple que aparece una sola vez | No extraer |
| Un widget necesita muchos booleanos para cambiar de aspecto | Dividir o componer, no añadir otro flag |

### 4. Pruebas de widgets

Una prueba de widget monta un componente en un entorno controlado y verifica lo que el usuario ve y puede hacer.

- `tester.pumpWidget(...)` monta el componente (siempre dentro de `MaterialApp` y `Scaffold`).
- `find.text`, `find.byType` y `find.bySemanticsLabel` localizan elementos.
- `tester.tap` y `tester.pump` simulan interacción.
- `tester.ensureSemantics()` habilita el árbol semántico para probar etiquetas.
- `tester.takeException()` revela desbordes y errores de layout durante la prueba.

### 5. Accesibilidad de componentes

| Aspecto | Qué revisar en el componente |
| --- | --- |
| Semántica | Una etiqueta que resuma el contenido (`Semantics`) y que indique si es botón o está seleccionado |
| Área táctil | Al menos 48 x 48 dp en todo lo interactivo |
| Contraste | Texto y fondo legibles en tema claro y oscuro (`colorScheme`) |
| No solo color | Ingreso y gasto se distinguen además por ícono y signo |
| Escala de texto | Sin desbordes con `TextScaler.linear(2.0)` |

## Guía paso a paso

### Paso 1: Crear el proyecto

```
flutter create componentes_finanzas
cd componentes_finanzas
flutter pub add intl
git init
git add .
git commit -m "chore: crear proyecto componentes_finanzas"
```

### Paso 2: Tokens, modelo y formato

`lib/theme/espaciado.dart`:

```
class Espacio {
  static const double xs = 4;
  static const double s = 8;
  static const double m = 16;
  static const double l = 24;
  static const double xl = 32;
}
```

`lib/models/movimiento.dart`:

```
enum TipoMovimiento { ingreso, gasto }

class Movimiento {
  final String concepto;
  final String categoria;
  final double monto;
  final TipoMovimiento tipo;
  final DateTime fecha;

  const Movimiento({
    required this.concepto,
    required this.categoria,
    required this.monto,
    required this.tipo,
    required this.fecha,
  });
}
```

`lib/utils/formato.dart`:

```
import 'package:intl/intl.dart';

final _moneda = NumberFormat.currency(
  locale: 'es_CO',
  symbol: r'$',
  decimalDigits: 0,
);

String formatearMonto(double valor) => _moneda.format(valor);
```

### Paso 3: Diseñar la API antes del código

Antes de programar, completa esta ficha por componente (con su par en Figma):

| Componente | Propósito | Parámetros requeridos | Parámetros opcionales | Variantes | Estados |
| --- | --- | --- | --- | --- | --- |
| `TarjetaMovimiento` | Mostrar un movimiento | `movimiento` | `variante`, `seleccionada`, `onTap` | compacta, detallada | normal, seleccionada, deshabilitada |
| `InsigniaCategoria` | Etiquetar una categoría | `nombre`, `icono` | `compacta` | normal, compacta | normal |
| `ResumenSaldo` | Saldo, ingresos y gastos | `saldo`, `ingresos`, `gastos` | `onVerDetalle` | con y sin acción | normal |
| `EstadoVacio` | Comunicar ausencia de datos | `icono`, `titulo`, `mensaje` | `etiquetaAccion`, `onAccion` | con y sin acción | normal |

### Paso 4: Laboratorio, `EstadoVacio`

`lib/widgets/estado_vacio.dart`:

```
import 'package:flutter/material.dart';
import '../theme/espaciado.dart';

class EstadoVacio extends StatelessWidget {
  final IconData icono;
  final String titulo;
  final String mensaje;
  final String? etiquetaAccion;
  final VoidCallback? onAccion;

  const EstadoVacio({
    super.key,
    required this.icono,
    required this.titulo,
    required this.mensaje,
    this.etiquetaAccion,
    this.onAccion,
  });

  @override
  Widget build(BuildContext context) {
    final tema = Theme.of(context);
    final colores = tema.colorScheme;

    return Center(
      child: Padding(
        padding: const EdgeInsets.all(Espacio.l),
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 420),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Icon(icono, size: 64, color: colores.primary),
              const SizedBox(height: Espacio.m),
              Text(
                titulo,
                textAlign: TextAlign.center,
                style: tema.textTheme.titleMedium,
              ),
              const SizedBox(height: Espacio.xs),
              Text(
                mensaje,
                textAlign: TextAlign.center,
                style: tema.textTheme.bodyMedium?.copyWith(
                  color: colores.onSurfaceVariant,
                ),
              ),
              if (etiquetaAccion != null && onAccion != null) ...[
                const SizedBox(height: Espacio.m),
                OutlinedButton(
                  onPressed: onAccion,
                  child: Text(etiquetaAccion!),
                ),
              ],
            ],
          ),
        ),
      ),
    );
  }
}
```

### Paso 5: Laboratorio, `TarjetaMovimiento` con variantes y estados

`lib/widgets/tarjeta_movimiento.dart`:

```
import 'package:flutter/material.dart';
import '../models/movimiento.dart';
import '../theme/espaciado.dart';
import '../utils/formato.dart';

enum VarianteTarjeta { compacta, detallada }

class TarjetaMovimiento extends StatelessWidget {
  final Movimiento movimiento;
  final VarianteTarjeta variante;
  final bool seleccionada;
  final VoidCallback? onTap;

  const TarjetaMovimiento({
    super.key,
    required this.movimiento,
    this.variante = VarianteTarjeta.detallada,
    this.seleccionada = false,
    this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    final tema = Theme.of(context);
    final colores = tema.colorScheme;
    final esIngreso = movimiento.tipo == TipoMovimiento.ingreso;
    final colorMonto = esIngreso ? colores.primary : colores.error;
    final tipoTexto = esIngreso ? 'Ingreso' : 'Gasto';
    final signo = esIngreso ? '+' : '-';
    final monto = '$signo${formatearMonto(movimiento.monto)}';
    final etiqueta =
        '$tipoTexto: ${movimiento.concepto}, $monto, categoría ${movimiento.categoria}';

    return Semantics(
      container: true,
      button: onTap != null,
      enabled: onTap != null,
      selected: seleccionada,
      label: etiqueta,
      child: ExcludeSemantics(
        child: Card(
          color: seleccionada ? colores.secondaryContainer : null,
          child: InkWell(
            onTap: onTap,
            child: ConstrainedBox(
              constraints: const BoxConstraints(minHeight: 48),
              child: Padding(
                padding: EdgeInsets.all(
                  variante == VarianteTarjeta.compacta ? Espacio.s : Espacio.m,
                ),
                child: Row(
                  children: [
                    Icon(
                      esIngreso ? Icons.arrow_downward : Icons.arrow_upward,
                      color: colorMonto,
                    ),
                    const SizedBox(width: Espacio.m),
                    Expanded(
                      child: Column(
                        crossAxisAlignment: CrossAxisAlignment.start,
                        children: [
                          Text(
                            movimiento.concepto,
                            maxLines: 2,
                            overflow: TextOverflow.ellipsis,
                            style: tema.textTheme.titleSmall,
                          ),
                          if (variante == VarianteTarjeta.detallada)
                            Text(
                              movimiento.categoria,
                              style: tema.textTheme.bodySmall,
                            ),
                        ],
                      ),
                    ),
                    const SizedBox(width: Espacio.s),
                    Text(
                      monto,
                      style: tema.textTheme.titleMedium?.copyWith(
                        color: colorMonto,
                        fontWeight: FontWeight.w600,
                      ),
                    ),
                  ],
                ),
              ),
            ),
          ),
        ),
      ),
    );
  }
}
```

Observa tres decisiones de diseño: la variante es un `enum` y no un booleano; el estado deshabilitado se deriva de `onTap == null`; y ingreso y gasto se distinguen por ícono, signo y color, no solo por color.

Crea `InsigniaCategoria` y `ResumenSaldo` siguiendo las fichas del Paso 3, y haz commit:

```
git add .
git commit -m "feat: crear componentes EstadoVacio, TarjetaMovimiento, InsigniaCategoria y ResumenSaldo"
```

### Paso 6: Galería de variantes y estados

`lib/screens/galeria_componentes.dart` muestra cada componente en todas sus combinaciones. Es la mejor fuente para las capturas y para revisar el tema oscuro.

```
class GaleriaComponentes extends StatelessWidget {
  const GaleriaComponentes({super.key});

  @override
  Widget build(BuildContext context) {
    final gasto = Movimiento(
      concepto: 'Mercado del mes',
      categoria: 'Alimentación',
      monto: 185000,
      tipo: TipoMovimiento.gasto,
      fecha: DateTime(2026, 1, 5),
    );

    return Scaffold(
      appBar: AppBar(title: const Text('Galería de componentes')),
      body: ListView(
        padding: const EdgeInsets.all(Espacio.m),
        children: [
          Text('TarjetaMovimiento', style: Theme.of(context).textTheme.titleLarge),
          const SizedBox(height: Espacio.s),
          TarjetaMovimiento(movimiento: gasto, onTap: () {}),
          TarjetaMovimiento(
            movimiento: gasto,
            variante: VarianteTarjeta.compacta,
            onTap: () {},
          ),
          TarjetaMovimiento(movimiento: gasto, seleccionada: true, onTap: () {}),
          TarjetaMovimiento(movimiento: gasto),
          const SizedBox(height: Espacio.l),
          const SizedBox(
            height: 280,
            child: EstadoVacio(
              icono: Icons.receipt_long,
              titulo: 'Sin movimientos',
              mensaje: 'Registra tu primer ingreso o gasto.',
            ),
          ),
        ],
      ),
    );
  }
}
```

Agrega un `Switch` en la barra de la galería que alterne `ThemeMode.light` y `ThemeMode.dark` para comprobar los dos temas.

### Paso 7: Pruebas de widgets

`test/tarjeta_movimiento_test.dart`:

```
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:componentes_finanzas/models/movimiento.dart';
import 'package:componentes_finanzas/widgets/tarjeta_movimiento.dart';

final gasto = Movimiento(
  concepto: 'Mercado',
  categoria: 'Alimentación',
  monto: 85000,
  tipo: TipoMovimiento.gasto,
  fecha: DateTime(2026, 1, 5),
);

Widget envolver(Widget hijo, {double escala = 1.0}) {
  return MaterialApp(
    builder: (context, child) => MediaQuery(
      data: MediaQuery.of(context).copyWith(
        textScaler: TextScaler.linear(escala),
      ),
      child: child!,
    ),
    home: Scaffold(body: hijo),
  );
}

void main() {
  testWidgets('muestra el concepto y responde al toque', (tester) async {
    var tocada = false;
    await tester.pumpWidget(
      envolver(TarjetaMovimiento(movimiento: gasto, onTap: () => tocada = true)),
    );

    expect(find.text('Mercado'), findsOneWidget);
    await tester.tap(find.byType(InkWell));
    await tester.pump();
    expect(tocada, isTrue);
  });

  testWidgets('expone una etiqueta semántica con tipo y monto', (tester) async {
    final handle = tester.ensureSemantics();
    await tester.pumpWidget(envolver(TarjetaMovimiento(movimiento: gasto)));

    expect(find.bySemanticsLabel(RegExp('Gasto: Mercado')), findsOneWidget);
    handle.dispose();
  });

  testWidgets('no desborda con texto al 200 % y mantiene 48 dp', (tester) async {
    await tester.pumpWidget(
      envolver(TarjetaMovimiento(movimiento: gasto, onTap: () {}), escala: 2.0),
    );

    expect(tester.takeException(), isNull);
    expect(
      tester.getSize(find.byType(InkWell)).height,
      greaterThanOrEqualTo(48),
    );
  });
}
```

Crea además una prueba para `EstadoVacio` (título visible y *callback* de la acción) y ejecuta:

```
flutter analyze
flutter test
git add .
git commit -m "test: agregar pruebas de widgets para componentes"
```

### Paso 8: Documentar y publicar

Guarda las capturas en `docs/` y agrega al `README.md`:

```
### Correspondencia Figma y Flutter
| Componente Figma | Variante o propiedad | Widget Flutter | Parámetro o enum |
| :--- | :--- | :--- | :--- |
| Tarjeta movimiento | Variante: compacta, detallada | TarjetaMovimiento | VarianteTarjeta |
| Tarjeta movimiento | Estado: seleccionada | TarjetaMovimiento | seleccionada |
| Tarjeta movimiento | Estado: deshabilitada | TarjetaMovimiento | onTap nulo |

### Catálogo de componentes
| Componente | Propósito | Parámetros | Dónde se usa |
| :--- | :--- | :--- | :--- |
| ... | ... | ... | ... |

### Checklist de accesibilidad
| Componente | Semántica | Área 48 dp | Contraste | No solo color | Texto 200 % |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ... | ... | ... | ... | ... | ... |

### Cuándo NO extraer un widget
- ...
```

```
git add .
git commit -m "docs: documentar biblioteca, correspondencia con Figma y accesibilidad"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/componentes_finanzas.git
git push -u origin main
```

## Retos opcionales

1. **Prueba golden** de `TarjetaMovimiento` en tema claro y oscuro.
2. **`ThemeExtension`** con colores semánticos de ingreso y gasto, en lugar de usar `primary` y `error`.
3. **Slot `trailing`** (`Widget?`) en la tarjeta para sustituir un parámetro booleano.
4. **Variante de `ResumenSaldo`** con indicador de cambio frente al mes anterior.
5. **Auditoría de sobre-ingeniería:** identifica un widget con demasiados parámetros opcionales y simplifícalo.

## Checklist y errores frecuentes

- [ ] 4 o más componentes en `lib/widgets/`, sin lógica de negocio ni acceso a datos.
- [ ] Tabla de correspondencia Figma y Flutter en el `README.md`.
- [ ] Variantes con `enum` y estados normal, seleccionado y deshabilitado.
- [ ] Galería completa, probada en tema claro y oscuro.
- [ ] 3 o más pruebas de widgets en verde.
- [ ] Checklist de accesibilidad completo.
- [ ] 3 capturas, 3 o más commits semánticos y `flutter analyze` sin errores.

| Error | Causa y solución |
| --- | --- |
| `RenderFlex overflow` con texto grande | Envuelve el texto en `Expanded` o `Flexible` y limita líneas con `maxLines` y `overflow`. |
| La prueba falla por falta de `Material` | Monta el componente dentro de `MaterialApp` y `Scaffold`. |
| `find.bySemanticsLabel` no encuentra nada | Llama a `tester.ensureSemantics()` antes de montar el widget. |
| El widget tiene muchos booleanos | Reemplázalos por un `enum` de variante o divide el componente. |
| La tarjeta se lee dos veces con lector de pantalla | Envuelve el contenido con `ExcludeSemantics` y deja una sola etiqueta en `Semantics`. |
| El componente solo sirve en una pantalla | Pasa datos y *callbacks* por parámetro en lugar de acoplarlo a una ruta. |

## Recursos

- [Flutter: pruebas de widgets](https://docs.flutter.dev/cookbook/testing/widget/introduction)
- [Flutter: accesibilidad](https://docs.flutter.dev/ui/accessibility-and-internationalization/accessibility)
- [API de `Semantics`](https://api.flutter.dev/flutter/widgets/Semantics-class.html)
- [Material Design: accesibilidad](https://m3.material.io/foundations/accessible-design/overview)
- [Figma: componentes y variantes](https://help.figma.com/hc/en-us/articles/360056440594-Create-and-use-variants)

## Reflexión final

- ¿Qué propiedades o variantes de Figma resultaron difíciles de traducir a parámetros de Flutter, y por qué?
- ¿Qué estado de un componente olvidarías con más facilidad, y cómo te ayudaría la galería a detectarlo?
- ¿Cómo comprobarías que un cambio en un componente no empeora la accesibilidad en ninguna de las pantallas que lo usan?
