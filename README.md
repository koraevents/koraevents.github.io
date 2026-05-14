# Kora Events — Sistema de Diseño

> Sistema visual completo para diseñar y programar la landing page de Kora Events.
> **Versión 1.0** · Mayo 2026 · Río Segundo, Córdoba.

---

## 1. Qué es esto

Carpeta autocontenida con todo lo necesario para construir la landing:

- **Tokens** (color, tipografía, spacing, radii, sombras, motion) en CSS y JSON.
- **CSS listo para usar** (`tokens.css`, `fonts.css`, `base.css`, `components.css`).
- **Logo y portada** en alta resolución.
- **Iconos SVG** sueltos.
- **Starter HTML** que arma una landing mínima ya estilada.
- **Documentación** humana (este README) y para agentes de IA (`AGENTS.md`).

---

## 2. Estructura

```
design-system/
├── README.md                         ← este archivo
├── AGENTS.md                         ← instrucciones específicas para IA
├── design-tokens.json                ← tokens machine-readable (W3C-like)
├── brand-guidelines.html             ← guía visual navegable
├── landing-starter.html              ← scaffold inicial de la landing
├── css/
│   ├── tokens.css                    ← variables CSS (importar 1°)
│   ├── fonts.css                     ← import de Google Fonts (importar 2°)
│   ├── base.css                      ← reset + tipografía base (importar 3°)
│   └── components.css                ← componentes UI (importar 4°)
├── assets/
│   ├── kora-logo.png                 ← logo neón sobre follaje (1024×1536)
│   ├── kora-fb-cover.png             ← portada Facebook (1640×624, PNG)
│   └── kora-fb-cover.jpg             ← portada Facebook (1640×624, JPEG)
└── icons/
    ├── pin.svg                       ← ubicación
    ├── phone.svg                     ← teléfono
    ├── mail.svg                      ← email
    ├── calendar.svg                  ← agenda / fecha
    ├── clock.svg                     ← horario
    ├── users.svg                     ← personas
    ├── star.svg                      ← experiencia premium
    ├── home.svg                      ← salón
    ├── arrow-right.svg               ← CTA
    └── whatsapp.svg                  ← WhatsApp
```

---

## 3. Cómo importar el CSS

En el `<head>` de cualquier HTML:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link rel="stylesheet" href="design-system/css/tokens.css">
<link rel="stylesheet" href="design-system/css/fonts.css">
<link rel="stylesheet" href="design-system/css/base.css">
<link rel="stylesheet" href="design-system/css/components.css">
```

> **Orden importante.** Cargar `tokens.css` primero — define las variables que el resto consume.

---

## 4. Las tres fuentes

| Familia | Para qué | Pesos | Cómo se ve | Variable CSS |
|---|---|---|---|---|
| **Cormorant Garamond** | Titulares (h1–h4), citas, nombres de experiencias | 400 / 500 / 600 + italic | Serif italiano, elegante, contraste alto | `--kora-font-display` |
| **Jost** | Eyebrows, etiquetas, navegación, botones | 400 / 500 | Sans geométrica en uppercase, letter-spacing amplio | `--kora-font-ui` |
| **Outfit** | Cuerpo de texto, párrafos, descripciones, inputs | 300 / 400 / 500 | Sans neutra, peso 300 para textos largos | `--kora-font-body` |
| JetBrains Mono | Códigos hex, captions técnicas | 400 / 500 | Monospace técnica | `--kora-font-mono` |

**Las cuatro se importan automáticamente** al cargar `fonts.css`. URL única:

```
https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Jost:wght@300;400;500;600&family=Outfit:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap
```

**Regla de oro:** ningún screen usa más de 3 familias activas al mismo tiempo.

---

## 5. Paleta de color (resumen)

| Token | Hex | Para qué |
|---|---|---|
| `--kora-neon` | `#34ff5a` | CTAs primarios, focus, glyphs activos |
| `--kora-neon-soft` | `#7cff95` | Cursivas serif resaltadas, hover |
| `--kora-leaf-900` | `#04110a` | Body background |
| `--kora-leaf-800` | `#061a0c` | Sección elevada |
| `--kora-leaf-700` | `#0a1e10` | Card background |
| `--kora-paper-100` | `#f4efe6` | Color de texto principal |
| `--kora-ink-700` | `rgba(244,239,230,0.78)` | Body copy |
| `--kora-line` | `rgba(244,239,230,0.12)` | Bordes, separadores |

**Proporción 70 · 25 · 5** — 70 % verdes oscuros, 25 % papel, 5 % neón.

---

## 6. Componentes disponibles

| Clase | Uso |
|---|---|
| `.kora-btn .kora-btn--primary` | CTA principal (verde neón) |
| `.kora-btn .kora-btn--ghost` | CTA secundario (outline) |
| `.kora-btn .kora-btn--link` | Acción tipo link |
| `.kora-tag`, `.kora-tag--accent` | Chips / tags |
| `.kora-input` | Inputs de formulario |
| `.kora-card` | Tarjeta genérica |
| `.kora-tier`, `.kora-tier--featured` | Tarjeta de experiencia (Básica/Regular/Premium) |
| `.kora-field` + `.kora-field-icon` | Campo con icono (datos de contacto) |
| `.kora-pill` | Notificación pequeña |
| `.kora-nav` | Navegación sticky |
| `.kora-hero` | Sección hero con gradientes |
| `.kora-section` | Sección estándar (padding 110 px) |
| `.kora-container` | Contenedor max-width 1200 |
| `.kora-eyebrow` | Etiqueta superior de sección |
| `.kora-label` | Etiqueta pequeña (uppercase) |
| `.kora-footer` | Footer minimal |

Ver `components.css` para el HTML mínimo de cada uno.

---

## 7. Arquitectura recomendada de la landing

| # | Sección | Contenido |
|---|---|---|
| 01 | Hero | Headline + foto neón + CTA primario |
| 02 | El salón en datos | 3–4 números grandes (capacidad, m², ambientes) |
| 03 | Para qué eventos | Cumpleaños · Reuniones · Clases · Corporativos |
| 04 | Galería | Grid asimétrico 4×3 |
| 05 | Experiencias | 3 tier cards (Básica · Regular · Premium destacada) |
| 06 | Cómo reservar | 3 pasos + botón WhatsApp |
| 07 | Testimonios | 2–3 citas en cursiva serif |
| 08 | Ubicación & contacto | Mapa + dirección + teléfono + email |
| 09 | CTA final | Botón grande para reservar |
| 10 | Footer | Una línea minimal |

---

## 8. Datos del negocio (para copy)

| | |
|---|---|
| Nombre | **Kora Events** |
| Rubro | Salón de eventos premium adaptable |
| Dirección | Calle Río Cuarto 1220, Río Segundo, Córdoba, Argentina |
| Teléfono | +54 3572 44-5802 (WhatsApp) |
| Email | koraevents720@gmail.com |
| Horario | Todos los días · 10 a 21 h |
| Eventos | Cumpleaños · Reuniones · Clases y talleres · Corporativos |
| Experiencias | Básica · Regular · Premium |
| Tagline | "Donde cada encuentro se ilumina." |

---

## 9. Tono y copy

- **Cálido, confiable, sofisticado.** No vendedor, no efusivo.
- Usar cursiva serif sólo para resaltar 1 palabra clave del titular.
- Frases cortas. Punto antes que coma.
- Evitar superlativos ("el mejor", "increíble", "inolvidable").
- Evitar emojis y signos de exclamación.
- **Sí:** "Tu evento, a tu manera." · "Reservá tu fecha." · "El espacio se adapta a vos."
- **No:** "¡El mejor salón de la zona!" · "Vivila al máximo!!!"

---

## 10. Empezar

1. Abrir `brand-guidelines.html` en el navegador → ver el sistema visual completo.
2. Abrir `landing-starter.html` → ya trae las 10 secciones armadas con placeholders.
3. Duplicar `landing-starter.html` como `index.html` y reemplazar contenido.
4. Si vas a usar React / Next / Astro: copiar `css/` adentro del proyecto y consumir los tokens desde tus componentes.

---

## 11. ¿Cambios al sistema?

Si necesitás un color, fuente o componente nuevo:

1. Agregar el token a `tokens.css` Y a `design-tokens.json` (los dos).
2. Documentarlo en este README (sección 5 o 6).
3. Bumpear `$meta.version` en el JSON.
4. Si es un color o tipografía nueva, agregarlo a `brand-guidelines.html`.

Mantener la guía como única fuente de verdad evita el caos.
