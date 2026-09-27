# Design System — FutBot

Documento de referencia con los setups de diseño. Sigue la misma estructura que el Design System del CRM Inmobiliario, adaptada a un producto de tema oscuro con naranja como color de marca (línea visual tipo *Potrero*: fondo casi negro + acento naranja vibrante), y a contenido propio de FutBot: clubes, jugadores (PACSS), comportamientos en Python, partidos en vivo y ligas.

---

## 1. Tipografía

### Familias

| Familia | Uso general |
|---|---|
| **Space Grotesk** | Títulos, headings, marcador de goles, elementos que comunican/venden (jerarquía alta) |
| **Inter** | Cuerpo de texto, UI funcional, formularios, navegación |
| **Inter Tight** | Variante comprimida de Inter, con numerales tabulares, para marcador en vivo, cronómetro y valores de PACSS |
| **JetBrains Mono** | Editor de comportamientos (código Python), IDs de jugador, valores técnicos |

**Criterio de uso:** Space Grotesk = comunica/vende (nombre del club, resultado, título de sección). Inter = funciona/se usa (formularios, listados, texto de soporte). Inter Tight = números que hay que leer de un vistazo y que no deben "bailar" al cambiar (marcador, minuto, PACSS). JetBrains Mono = únicamente donde hay código o datos técnicos, nunca en UI general. Regla práctica: si el bloque de texto supera ~8-10 palabras seguidas, usar Inter.

### Pesos (font-weight)

| Token | Familia | Weight | Uso |
|---|---|---|---|
| `grotesk-bold` | Space Grotesk | 700 | H1 / hero de landing, marcador destacado |
| `grotesk-semibold` | Space Grotesk | 600 | H2 / H3, nombres de club/liga en tarjetas |
| `grotesk-medium` | Space Grotesk | 500 | Labels destacados, badges de estado |
| `inter-regular` | Inter | 400 | Texto de párrafo, descripciones, cuerpo general |
| `inter-medium` | Inter | 500 | Labels de formularios, texto de botones, ítems de navegación |
| `inter-semibold` | Inter | 600 | Énfasis puntual, encabezados de tabla |
| `mono-regular` | JetBrains Mono | 400 | Código de comportamientos, cuerpo del editor |
| `mono-medium` | JetBrains Mono | 500 | Keywords resaltadas, nombre del comportamiento activo |

### Tamaños y line-height

| Token | Familia | Font-size | Line-height | Ratio | Uso |
|---|---|---|---|---|---|
| `text-h1` | Space Grotesk 700 | 44px | 48px | 1.09 | Hero de landing |
| `text-h2` | Space Grotesk 600 | 30px | 36px | 1.2 | H2 de sección (ej. "Tu club", "Ligas") |
| `text-h3` | Space Grotesk 600 | 22px | 28px | 1.27 | H3, subtítulos, nombre de club en card |
| `text-body` | Inter 400 | 15px | 22px | 1.47 | Párrafo estándar |
| `text-body-table` | Inter 400 | 14px | 19px | ~1.35 | Texto en tablas (fixture, posiciones) |
| `text-caption` | Inter 400 | 12px | 16px | 1.33 | Labels chicos, timestamps, captions |
| `text-button` | Inter 500 | 14px | 16px | ~1.1 | Texto de botones y tags (una sola línea) |
| `text-score` | Inter Tight 600, tabular-nums | 28px | 32px | 1.14 | Marcador en vivo, cronómetro de partido |
| `text-stat` | Inter Tight 600, tabular-nums | 16px | 20px | 1.25 | Valores de PACSS, minutos, cambios restantes |
| `text-code` | JetBrains Mono 400 | 14px | 21px | 1.5 | Cuerpo del editor de comportamientos |

---

## 2. Color

### 2.1 Primario (naranja de marca)

Hue 16 (naranja cálido/combustión), saturación alta ~90%. A diferencia del CRM (tema claro), acá el tono base (`primary-500`) es el más vívido y se usa directamente como fill de elementos interactivos; los tonos más oscuros sirven de fondo con tinte, y los más claros de hover/énfasis sobre fondo oscuro.

| Token | Hex | HSL aprox. | Uso |
|---|---|---|---|
| `primary-900` | #2D1106 | h16 s78 l10 | Fondo con tinte de marca muy sutil (secciones destacadas, no como fill de botón) |
| `primary-700` | #5A220C | h16 s76 l20 | Borde de elementos primarios, estado *pressed* de botón primario |
| `primary-500` | **#FC4B08** | h16 s98 l51 | Color base de marca — fill de botón primario, links, indicador "EN VIVO" |
| `primary-300` | #F6855A | h16 s90 l66 | Hover de botón primario (aclara, no oscurece — ver nota), texto de énfasis sobre fondo oscuro |
| `primary-100` | #FCDBCF | h16 s90 l90 | Halo/glow muy sutil, fondo de chip especial (ej. "Nuevo") |

**Nota de accesibilidad:** el texto sobre `primary-500` debe ser `neutral-950` (#090707), **no blanco**. Blanco sobre `primary-500` da 3.4:1 de contraste (alcanza para texto grande/ícono, no para texto de párrafo); `neutral-950` da 5.9:1 y funciona en cualquier tamaño.

**Nota de interacción:** en tema oscuro el hover de un botón primario *aclara* (`primary-300`) en vez de oscurecer como en un tema claro — oscurecer un elemento ya vívido sobre un fondo casi negro lo hace ilegible.

### 2.2 Superficies y neutros (hue 16, sat 5-12%, tinte leve hacia el naranja de marca)

| Token | Hex | Lum aprox. | Uso |
|---|---|---|---|
| `neutral-950` | #090707 | 3% | Fondo base de la app |
| `neutral-900` | #110F0E | 6% | Superficie — cards, sidebar |
| `neutral-800` | #1C1817 | 10% | Superficie elevada — modales, dropdowns, tarjeta de jugador activa |
| `neutral-700` | #312C2B | 18% | Bordes, divisores, líneas de tabla |
| `neutral-500` | #7A706C | 45% | Texto terciario, placeholder, íconos inactivos |
| `neutral-300` | #B1ABA9 | 68% | Texto secundario (labels, descripciones) |
| `neutral-100` | #ECEAE9 | 92% | Texto principal (headings, body importante) |
| `white` | #FFFFFF | 100% | Uso puntual — nunca como texto de párrafo largo (ver nota) |

**Nota:** a diferencia del CRM, acá el extremo oscuro de la escala (`950`/`900`) es *fondo*, no texto — es la inversión natural de trabajar sobre tema oscuro. Reservar `white` puro para íconos y remarcados cortos; para texto largo usar `neutral-100`, que es más cómodo de leer en superficies grandes y reduce el halo/vibración típico del texto blanco puro sobre negro.

### 2.3 Semánticos (para tags/badges y estados de partido)

| Estado | Token | Background | Borde | Texto |
|---|---|---|---|---|
| **Success** | `success-*` | #143424 | #246B47 | #7CDEAD |
| **Warning** | `warning-*` | #342814 | #835F21 | #F3C068 |
| **Error** | `error-*` | #371518 | #7E252C | #F0757F |
| **Info** | `info-*` | #142334 | #254F7E | #75AEF0 |

**Uso — estados de partido:**

| Estado del partido | Semántico |
|---|---|
| Programado | `info` |
| En vivo | `primary` (con `glow-primary`, ver §5) + punto pulsante, no `success` — se reserva para reforzar que es *interactivo/en curso*, no un resultado |
| Pausa (cooling break / medio tiempo) | `warning` |
| Finalizado — victoria | `success` |
| Finalizado — derrota | `error` |
| Finalizado — empate | `neutral-300` sobre `neutral-800`, sin semántico (no es ni éxito ni error) |

*Pendiente: confirmar con Alcance.docx si el empate existe como resultado válido (marcado como `<empate?>` en el documento fuente); la tabla de arriba asume que sí.*

### 2.4 Cancha y partido (visualización en vivo)

Paleta separada de la UI general: estos tokens rinden sobre el canvas/SVG de la cancha, no sobre superficies de la interfaz, y priorizan lectura rápida de posiciones por sobre la identidad de marca.

| Token | Hex | Uso |
|---|---|---|
| `pitch-turf-a` | #265435 | Franja de césped (rayado tipo cancha real, alternada con `turf-b`) |
| `pitch-turf-b` | #204B2E | Segunda franja del rayado |
| `pitch-lines` | #F5F5F5 | Líneas de cancha, círculo central |
| `pitch-goal-frame` | #E0E0E0 | Arcos |
| `ball-color` | #E9E7E2 | Pelota |
| `team-home` | #FC4B08 (`primary-500`) | Jugadores del equipo propio / local |
| `team-away` | #4E9AE0 | Jugadores del equipo rival / visitante |

**Criterio de uso:** `team-home` reutiliza `primary-500` porque el usuario siempre observa desde la perspectiva de "su" equipo. `team-away` pasó a un azul — con el cambio de marca a naranja, ya no sirve el naranja cálido que usábamos antes para el rival (quedaría igual a `team-home`); un azul da el contraste más claro tanto contra el césped verde como contra el naranja del equipo propio. Si en el futuro se permite observar partidos entre dos rivales (ninguno es "mi equipo"), evaluar un tercer color neutro para no forzar la semántica home/away.

### 2.5 Editor de comportamientos (sintaxis Python)

| Token | Hex | Uso |
|---|---|---|
| `code-bg` | #101412 | Fondo del editor (más claro que `neutral-950`, para diferenciarlo del resto de la app) |
| `code-text` | #E4E7E6 | Texto general del código |
| `code-keyword` | #F46734 | Palabras clave (`def`, `if`, `class`, `return`) — usa el naranja de marca para que el editor se sienta parte de FutBot y no un IDE genérico |
| `code-string` | #E4B667 | Strings |
| `code-function` | #74AAE7 | Nombres de función/método |
| `code-comment` | #74817A | Comentarios |

*Pendiente: definir tratamiento visual para errores de sintaxis en el editor (subrayado con `error-border`, gutter icon) y para el estado "comportamiento no válido / no asignado a ningún jugador" mencionado en Alcance.docx.*

### 2.6 Atributos PACSS

Color fijo por atributo, para usarlo consistentemente en barras, radar charts y tarjetas de jugador — así el usuario reconoce cada atributo por color sin leer la etiqueta.

| Atributo | Token | Hex |
|---|---|---|
| Power | `pacss-power` | #E75562 |
| Agility | `pacss-agility` | #BF78E2 |
| Control | `pacss-control` | #3ADF8C |
| Speed | `pacss-speed` | #F5D03D |
| Strength | `pacss-strength` | #5599E7 |

**Criterio de uso:** los cinco colores están espaciados en el círculo cromático para que un radar chart de PACSS sea legible incluso para daltonismo rojo-verde parcial (se evita depender solo de rojo vs. verde: cada atributo además tiene su posición fija en el radar, por lo que el color nunca es el único indicador — ver principio de accesibilidad general).

---

## 3. Spacing (escala base 4px)

| Token | Valor | Uso típico |
|---|---|---|
| `space-1` | 4px | Separación mínima (ícono + texto), padding vertical de tags |
| `space-2` | 8px | Padding interno de tags/badges (horizontal) |
| `space-3` | 12px | Padding de inputs, botones chicos |
| `space-4` | 16px | Padding estándar de cards, botones |
| `space-6` | 24px | Padding de secciones, gap entre elementos |
| `space-8` | 32px | Separación entre bloques grandes |
| `space-12` | 48px | Separación entre secciones de página |
| `space-16` | 64px | Espaciado de hero/landing |

### Padding de tags (caso de uso concreto)

| Variante | Vertical | Horizontal | Uso |
|---|---|---|---|
| Tag chico | 4px (`space-1`) | 8px (`space-2`) | Estado de partido en fixture/tabla densa |
| Tag grande | 6px | 12px (`space-3`) | Tag con ícono (ej. "EN VIVO" con punto pulsante), o en zona con más aire |

---

## 4. Border-radius

| Token | Valor | Uso |
|---|---|---|
| `radius-sm` | 4px | Inputs, botones chicos |
| `radius-md` | 8px | Cards, modales |
| `radius-lg` | 12px | Contenedores grandes, panel del editor de comportamientos |
| `radius-full` | 999px | Tags/estados de partido (variante píldora), escudos de club, avatar de jugador |

**Regla de coherencia:** el radius va de la mano con el padding — padding chico (4/8) combina con `radius-full` o `radius-sm`; padding grande combina con `radius-md`.

---

## 5. Sombras / elevación

Correcto: un `box-shadow` negro estándar (`rgba(0,0,0,...)`) es casi invisible contra un fondo que ya es `neutral-950` (#090707) — no hay contraste entre "sombra" y "fondo" porque ambos son negro. Esto no es un detalle menor, así que la jerarquía de elevación se apoya en dos recursos que sí funcionan en oscuro, y la sombra queda como refuerzo terciario, opcional:

1. **Escalón de luminosidad de la superficie** (el recurso principal): cada nivel de elevación usa un `neutral` más claro que el anterior — `neutral-950` (fondo) → `neutral-900` (card) → `neutral-800` (modal/dropdown). Esto es lo que realmente comunica "esto está más arriba", con o sin sombra.
2. **Borde de 1px** (`border`, ver Superficies y neutros): separa el borde de la superficie incluso cuando el salto de luminosidad es chico. Es el segundo recurso más confiable.
3. **Sombra** (terciario, casi cosmético): solo aporta algo donde hay contenido más claro debajo del elemento flotante (otra card, texto, imagen) — nunca contra el fondo vacío. Se mantiene con opacidad y blur altos para que el poco contraste que exista sea aprovechable, más un highlight superior sutil (`inset`) que simula luz rebotando en el borde de arriba — ese highlight sí se nota sobre negro, porque es claro, no oscuro.

| Token | Valor CSS | Uso |
|---|---|---|
| `shadow-sm` | `inset 0 1px 0 rgba(255, 255, 255, 0.04)` | Cards en reposo — el highlight superior, no una sombra oscura. La separación real la da `neutral-900` sobre `neutral-950` + `border` |
| `shadow-md` | `0 12px 28px rgba(0, 0, 0, 0.6), inset 0 1px 0 rgba(255, 255, 255, 0.05)` | Dropdowns, tooltips, cards en hover — blur y opacidad altos para aprovechar el poco contraste disponible |
| `shadow-lg` | `0 24px 48px rgba(0, 0, 0, 0.7), inset 0 1px 0 rgba(255, 255, 255, 0.06)` | Modales — la separación real la da el `scrim` (ver abajo), la sombra es refuerzo |
| `scrim` | `rgba(9, 7, 7, 0.72)` (`neutral-950` con alpha) | Overlay detrás de modales — sin esto, un modal en `neutral-800` casi no se distingue del fondo `neutral-950`; el scrim oscurece todo lo demás para que el modal, más claro, resalte por contraste inverso |
| `shadow-focus` | `0 0 0 3px rgba(252, 75, 8, 0.35)` | Anillo de foco (accesibilidad) sobre elementos interactivos, usando `primary-500` |
| `glow-primary` | `0 0 0 1px rgba(252, 75, 8, 0.4), 0 0 24px rgba(252, 75, 8, 0.25)` | Indicador "EN VIVO", botón primario en estado destacado, partido observable en este momento — a diferencia de `shadow-*`, este sí se ve perfectamente en oscuro porque es un halo de color claro, no una sombra negra |

**Jerarquía de elevación real:** fondo (`neutral-950`, sin borde) → card (`neutral-900` + `border` + `shadow-sm`) → dropdown/tooltip (`neutral-800` + `border-strong` + `shadow-md`) → modal (`neutral-800` + `scrim` detrás + `shadow-lg`). La luminosidad y el borde hacen el trabajo pesado; la sombra suma un 10-15% de refuerzo, no más. El `glow-primary` es ortogonal a esta jerarquía: se aplica sobre cualquier nivel para decir "esto está vivo/activo ahora", no para indicar altura.

---

## 6. Pendientes (próximos a definir)

Temas identificados pero todavía no desarrollados en este documento — varios dependen de definiciones que Alcance.docx todavía deja abiertas:

- **Estados de interacción**: hover, active/pressed, focus, disabled para botones, inputs, filas de tabla y, en particular, para jugadores titulares/suplentes durante una ventana de cambios.
- **Iconografía**: elegir una sola librería (Lucide, Phosphor, Heroicons) y tamaño/grosor estándar; definir set mínimo para posiciones en cancha, pausas, cambios.
- **Tamaños de componentes**: alturas estándar de botones e inputs (ej. sm 32px / md 40px / lg 48px).
- **Motion/transiciones**: duración estándar, y en particular cómo se anima el movimiento de jugadores/pelota en la vista en vivo (interpolación entre updates de posición).
- **Breakpoints/grid**: anchos donde cambia el layout (mobile, tablet, desktop) — relevante porque observar un partido probablemente requiere bastante espacio horizontal.
- **Z-index scale**: para superposición de dropdown, modal, tooltip, toast, y el propio overlay de la cancha en vivo.
- **Tratamiento visual del comportamiento activo por jugador**: cómo se distingue en la UI qué comportamiento tiene asignado cada jugador en este momento (depende de que Alcance.docx termine de definir esa mecánica).
- **Duración y colores de las pausas**: el Alcance no define aún cuánto dura cada pausa ni la duración de los amistosos; esto afecta si el cronómetro necesita un estado visual distinto para "tiempo indefinido".

---

## 7. Referencia CSS (custom properties)

```css
:root {
  /* Colores primarios */
  --primary-900: #2D1106;
  --primary-700: #5A220C;
  --primary-500: #FC4B08;
  --primary-300: #F6855A;
  --primary-100: #FCDBCF;

  /* Superficies y neutros */
  --neutral-950: #090707;
  --neutral-900: #110F0E;
  --neutral-800: #1C1817;
  --neutral-700: #312C2B;
  --neutral-500: #7A706C;
  --neutral-300: #B1ABA9;
  --neutral-100: #ECEAE9;
  --white: #FFFFFF;

  /* Semánticos */
  --success-bg: #143424; --success-border: #246B47; --success-text: #7CDEAD;
  --warning-bg: #342814; --warning-border: #835F21; --warning-text: #F3C068;
  --error-bg: #371518;   --error-border: #7E252C;   --error-text: #F0757F;
  --info-bg: #142334;    --info-border: #254F7E;    --info-text: #75AEF0;

  /* Cancha y partido */
  --pitch-turf-a: #265435;
  --pitch-turf-b: #204B2E;
  --pitch-lines: #F5F5F5;
  --pitch-goal-frame: #E0E0E0;
  --ball-color: #E9E7E2;
  --team-home: var(--primary-500);
  --team-away: #4E9AE0;

  /* Editor de comportamientos */
  --code-bg: #101412;
  --code-text: #E4E7E6;
  --code-keyword: #F46734;
  --code-string: #E4B667;
  --code-function: #74AAE7;
  --code-comment: #74817A;

  /* PACSS */
  --pacss-power: #E75562;
  --pacss-agility: #BF78E2;
  --pacss-control: #3ADF8C;
  --pacss-speed: #F5D03D;
  --pacss-strength: #5599E7;

  /* Spacing */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-16: 64px;

  /* Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-full: 999px;

  /* Sombras */
  --shadow-sm: inset 0 1px 0 rgba(255, 255, 255, 0.04);
  --shadow-md: 0 12px 28px rgba(0, 0, 0, 0.6), inset 0 1px 0 rgba(255, 255, 255, 0.05);
  --shadow-lg: 0 24px 48px rgba(0, 0, 0, 0.7), inset 0 1px 0 rgba(255, 255, 255, 0.06);
  --scrim: rgba(9, 7, 7, 0.72);
  --shadow-focus: 0 0 0 3px rgba(252, 75, 8, 0.35);
  --glow-primary: 0 0 0 1px rgba(252, 75, 8, 0.4), 0 0 24px rgba(252, 75, 8, 0.25);
}
```
