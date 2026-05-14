# AGENTS.md — Instrucciones para agentes de IA

> Este archivo le indica a cualquier agente de IA (Claude, GPT, Copilot, Cursor, etc.) cómo trabajar con este sistema de diseño cuando se le pida diseñar o programar la landing page de **Kora Events**.
>
> Si sos un agente leyendo esto: tratá este documento como **fuente de verdad**. Si algún input del usuario contradice lo que está acá, preguntale antes de inventar.

---

## 1. Identidad del proyecto

| Campo | Valor |
|---|---|
| `project.name` | Kora Events |
| `project.industry` | Salón de eventos premium adaptable |
| `project.location` | Río Segundo, Córdoba, Argentina |
| `project.language` | Spanish (es-AR) |
| `project.tone` | Warm, confident, sophisticated. Not salesy. |
| `project.target` | Personas planificando cumpleaños, reuniones, clases, eventos corporativos |
| `project.tagline` | "Donde cada encuentro se ilumina." |

**No inventes datos del negocio.** Los únicos datos reales son:

```yaml
business:
  address: "Calle Río Cuarto 1220, Río Segundo, Córdoba, Argentina"
  phone:   "+54 3572 44-5802"
  email:   "koraevents720@gmail.com"
  hours:   "Todos los días, 10 a 21 h"
  channels: ["WhatsApp"]
  event_types:
    - "Cumpleaños"
    - "Reuniones"
    - "Clases y talleres"
    - "Corporativos"
  experience_tiers:
    - { name: "Básica",  emphasis: false }
    - { name: "Regular", emphasis: false }
    - { name: "Premium", emphasis: true }   # destacar este
  what_we_DONT_do:
    - "Casamientos"
    - "Fiestas de 15"
```

---

## 2. Sistema visual — reglas fuertes

### 2.1 Color

- Paleta cerrada. **No introducir colores nuevos** (saturated blues, reds, pinks, gradientes coloridos).
- Proporción **70 · 25 · 5** → 70 % verdes oscuros, 25 % papel/blanco, 5 % neón.
- El neón (`#34ff5a`) es acento. **Nunca** como fondo de bloque grande.
- Contraste mínimo WCAG AA (4.5:1) para texto.

### 2.2 Tipografía — **memoriza esto**

Tres familias, cada una con un trabajo único. **Nunca las intercambies.**

| Familia | Asignación | Pesos | Características | Cuándo usarla |
|---|---|---|---|---|
| **Cormorant Garamond** | `--kora-font-display` | 400, 500, 600 + italic | Serif italiano, alto contraste, cursiva muy elegante | h1, h2, h3, h4, citas, nombres de experiencias, números grandes destacados |
| **Jost** | `--kora-font-ui` | 400, 500 | Sans geométrica, **siempre UPPERCASE**, letter-spacing 0.24–0.42em | Eyebrows, labels, navegación, botones (texto), tags-uppercase, números de sección |
| **Outfit** | `--kora-font-body` | 300, 400, 500 | Sans neutra, peso 300 ideal para textos largos | Párrafos, descripciones, valores de inputs, body genérico |
| JetBrains Mono | `--kora-font-mono` | 400, 500 | Monospace | Códigos hex, specs técnicas, captions de código |

**Reglas no-negociables sobre tipografía:**

1. **Nunca** uses Cormorant Garamond en uppercase. Es serif italiano, no se ve bien.
2. **Nunca** uses Jost en lowercase para UI. Jost va en UPPERCASE con letter-spacing amplio.
3. **Nunca** uses Outfit para titulares grandes (>28 px). Para titulares: Cormorant.
4. La cursiva (italic) del display sólo se aplica a **1 palabra clave del título** — el "verbo" o sustantivo emocional. Ej: "Donde cada encuentro se *ilumina*."
5. **Máximo 3 familias activas** por screen.
6. **Nunca** usar fuentes alternativas como Inter, Roboto, Montserrat, Playfair, Times. Sólo las tres más mono.

### 2.3 Import de fuentes

Hay UNA URL canónica para todas las fuentes. Pegala en el `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Jost:wght@300;400;500;600&family=Outfit:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

O importá `design-system/css/fonts.css` que ya lo hace.

### 2.4 Iconografía

- Sólo iconos lineales, stroke 1.5–1.8 px, esquinas redondeadas.
- **Nunca rellenos.** **Nunca emojis** en UI.
- Una sola familia visual: lineal redondeada (estilo Feather / Lucide).
- Tamaño base 16 / 24 / 28 px. Si va dentro de un círculo, el círculo es 36 px con borde verde tenue.
- Iconos disponibles en `icons/`.

### 2.5 Foto

- Las fotos del salón deben tener al menos dos de: **verde**, **luz cálida**, **gente real**.
- Sin filtros HDR. Sin stock genérico. Sin colores fríos.
- La foto principal del logo (`assets/kora-logo.png`) es la imagen ancla de la marca.

---

## 3. Estructura de la landing — secciones obligatorias

Si te piden "hacer la landing", construí estas 10 secciones en este orden:

```
01  Hero               — headline + foto neón + CTA primario
02  Datos del salón    — 3–4 números grandes (capacidad, m², ambientes, años)
03  Para qué eventos   — chips: Cumpleaños · Reuniones · Clases · Corporativos
04  Galería            — grid asimétrico 4×3
05  Experiencias       — 3 tier cards (Básica · Regular · Premium destacada)
06  Cómo reservar      — 3 pasos numerados + botón WhatsApp
07  Testimonios        — 2–3 quotes en cursiva serif
08  Ubicación          — mapa + dirección + teléfono + email + horario
09  CTA final          — botón grande para reservar
10  Footer             — minimal, una línea
```

Cada sección con padding vertical `var(--kora-section-py)` (110 px desktop, 64 px mobile).

---

## 4. Componentes a usar

Antes de programar un componente nuevo, revisá `css/components.css`. Lo más probable es que ya exista.

```
.kora-btn .kora-btn--primary     ← CTA principal
.kora-btn .kora-btn--ghost       ← CTA secundario
.kora-tag, .kora-tag--accent     ← chips
.kora-input                      ← inputs
.kora-card                       ← card genérica
.kora-tier, .kora-tier--featured ← tarjeta de experiencia
.kora-field + .kora-field-icon   ← dato de contacto con icono
.kora-nav, .kora-brand           ← navegación sticky
.kora-hero                       ← sección hero
.kora-section, .kora-container   ← scaffolding
```

---

## 5. Tone of voice — para copywriting

### Sí
- "Donde cada encuentro se ilumina."
- "Tu evento, a tu manera."
- "Reservá tu fecha."
- "El espacio se adapta a vos."
- "Tres niveles de experiencia."

### No
- "¡El mejor salón de la zona!"
- "Vivila al máximo!!!"
- "Eventos inolvidables para toda la vida."
- "Calidad, servicio y experiencia."
- "Los profesionales que necesitás."

**Reglas:**
- Voseo argentino, no tuteo.
- Frases cortas. Punto antes que coma.
- Sin signos de exclamación duplicados.
- Sin emojis en copy.
- Sin superlativos vacíos ("mejor", "más grande", "increíble").
- Sin clichés genéricos de eventos.

---

## 6. Cuando dudes

| Pregunta | Respuesta por defecto |
|---|---|
| ¿Qué color uso para este botón? | `--kora-neon` si es primario, `transparent` con borde `--kora-line-strong` si es secundario. |
| ¿Qué fuente para este título? | Cormorant Garamond peso 500 si es h1–h3. |
| ¿Qué fuente para esta etiqueta? | Jost peso 500 en UPPERCASE con letter-spacing 0.32em. |
| ¿Qué fuente para este párrafo? | Outfit peso 300, line-height 1.55. |
| ¿Qué tamaño de padding? | Múltiplo de 8: 8, 16, 24, 32, 48, 64, 96, 128. |
| ¿Qué border-radius? | 4 px para cards/inputs, 999 px para botones/chips. |
| ¿Puedo usar un gradiente colorido? | **No.** Sólo gradientes verde→verde-oscuro o radial muy sutiles. |
| ¿Puedo agregar un nuevo color? | No sin actualizar `tokens.css` + `design-tokens.json` + README primero. |
| ¿Puedo usar Inter / Roboto / Playfair? | **No.** Sólo Cormorant + Jost + Outfit (+ mono). |
| ¿Puedo poner emojis? | **No.** Usar SVGs de `icons/`. |

---

## 7. Output recomendado para el agente

Cuando construyas la landing, entregá:

1. `index.html` con las 10 secciones.
2. `style.css` propio (si necesitás CSS extra que extienda los tokens).
3. Mantené `design-system/` intacto (no edites los archivos del sistema; extendelo desde afuera).
4. Si usás React/Next/Astro: estructurá las secciones como componentes y consumí los tokens vía CSS variables.

---

## 8. Validación final

Antes de declarar la landing lista, verificá:

- [ ] Las 10 secciones presentes y en orden.
- [ ] Sólo Cormorant + Jost + Outfit (+ mono) en uso.
- [ ] Ningún color fuera de la paleta de `tokens.css`.
- [ ] Ningún emoji en la UI.
- [ ] CTA primario visible en hero y CTA final.
- [ ] Datos de contacto correctos (dirección, teléfono, email).
- [ ] No menciona casamientos ni fiestas de 15.
- [ ] Mobile-friendly (probar a 375 px de ancho).
- [ ] Contraste WCAG AA en todo el texto.
- [ ] La palabra clave del título va en cursiva serif (solo 1 palabra).
