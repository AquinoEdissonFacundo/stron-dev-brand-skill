> **Este archivo es un ejemplo funcional (la paleta real de stron.dev).**
> Reemplazá los valores de color, tipografía y voz por los de tu propia
> marca — la skill `stron-dev-brand` lee este archivo como fuente de verdad
> del diseño, así que lo que pongas acá se aplica automáticamente a todos
> los posts que generes.

# Brand Guidelines v1.0 — stron.dev

> Last updated: 2026-07-03
> Status: Draft — ajustar colores/tipografía si stron.dev ya tiene valores definitivos.

## Quick Reference

| Element | Value |
|---------|-------|
| Primary / fondo dark | #050F0F (onyx — negro con tinte verdoso) |
| Claro / texto sobre dark | #DFEEF6 (alice blue — blanco azulado) |
| Accent Color | #D59C00 (goldenrod — usar con moderación, 1 acento por pieza) |
| Accent claro (gradientes) | #F0B429 (dorado claro, solo como extremo de gradiente del acento) |
| Primary Font | Inter |
| Mono Font | JetBrains Mono (código, terminal, snippets) |
| Voice | Directo, en primera persona, técnico, sin relleno motivacional. Construye productos reales y muestra el proceso completo, incluido el negocio |

---

## 1. Paleta de color

Regla de marca: **muy pocos colores, mucho contraste**. Por defecto, monocromático
(negro/blanco) + un único acento. Nunca más de 2 colores además de neutros.

### Primarios

| Nombre | Hex | Uso |
|--------|-----|-----|
| Onyx | #050F0F | Fondo principal dark, texto sobre claro, elementos de máximo peso |
| Alice blue | #DFEEF6 | Texto sobre dark, fondo en slides claros |

### Acento (uso mínimo)

| Nombre | Hex | Uso |
|--------|-----|-----|
| Goldenrod | #D59C00 | Un único acento: palabra clave, highlight, CTA, detalle gráfico, dot activo. Nunca como color de fondo grande. |
| Goldenrod claro | #F0B429 | Solo como extremo claro del gradiente del acento (#F0B429 → #D59C00) |

### Superficies y neutros (derivados, con tinte onyx)

| Nombre | Hex / valor | Uso |
|--------|-------------|-----|
| Card dark | #0A1414 | Tarjetas, terminal, superficies sobre onyx |
| Texto secundario dark | rgba(223,238,246,0.72) | Texto de apoyo sobre onyx |
| Muted dark | rgba(223,238,246,0.45) | Captions, wordmark, metadata |
| Borde dark | rgba(223,238,246,0.09) | Bordes de cards, divisores |
| Grilla | rgba(223,238,246,0.06) | Líneas de la grilla de fondo |

### Semánticos

| Estado | Hex | Uso |
|--------|-----|-----|
| Success | #28C840 | Solo semántico (checks, estados ok), nunca decorativo |

### Accesibilidad

- Alice blue sobre onyx: contraste >15:1 (AAA)
- Goldenrod sobre onyx: ~9:1 (AAA para texto grande y elementos gráficos)
- No usar goldenrod sobre alice blue para texto chico (contraste justo) — solo para elementos grandes o gráficos

---

## 2. Tipografía

```css
--font-heading: 'Inter', system-ui, -apple-system, sans-serif;
--font-body: 'Inter', system-ui, -apple-system, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;
```

| Elemento | Tamaño (1080px canvas) | Peso | Line height |
|----------|------------------------|------|-------------|
| Título / idea principal | 64–96px | 700 | 1.1 |
| Subtítulo | 32–40px | 500 | 1.3 |
| Body / caption | 24–28px | 400 | 1.5 |
| Label / tag | 16–18px | 600 (uppercase, tracking amplio) | 1.4 |

Regla: **una sola idea por slide** → normalmente eso significa un título grande
y como máximo una línea de apoyo. Evitar párrafos largos en el diseño (el
detalle va en el copy/caption de Instagram, no en la imagen).

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
```

---

## 3. Logo

Sin logo definido todavía. Cuando exista, agregar variantes (horizontal,
icono, monocromo) y reglas de espacio mínimo en esta sección. Hasta entonces,
usar el texto `stron.dev` en Inter 600 como wordmark provisional.

---

## 4. Voz y tono

Posicionamiento: **"Construyo productos reales desde cero y comparto todo el
proceso: decisiones, errores, aprendizajes y negocio."** La meta es que la
gente piense "ese es el que construye productos", no "el que sabe React".

Regla maestra: nunca escribir para demostrar conocimiento — escribir para
provocar una reacción ("me pasó", "no estoy de acuerdo", "lo guardo").

Autenticidad: nunca inventar experiencias, errores, clientes, resultados ni
métricas. Si no existen, escribir desde reflexión u opinión (ver
`docs/knowledge-base.md`).

| Rasgo | Somos | No somos |
|-------|-------|----------|
| Directo | Al grano, sin relleno | Vago, corporativo |
| Real | Primera persona, proceso real, errores incluidos | Cuenta de curso motivacional |
| Técnico | Preciso, con vocabulario correcto | Simplificado al punto de ser impreciso |
| Confiado | Seguro de lo que muestra | Arrogante o vendehumo |
| Constructor | Muestra decisiones, números y negocio detrás del código | Tutorialero genérico de React/IA |

### Términos a evitar

| Evitar | Por qué |
|--------|---------|
| Revolucionario | Genérico, sin sustento |
| Un simple truco que... | Suena a clickbait barato |
| Emojis decorativos en el diseño | Rompe el estilo premium/minimalista |
| Frases motivacionales genéricas | No es el tono de la marca |

---

## 5. Imágenes / iconografía

- Iconos: outline, stroke consistente (1.5–2px), sin relleno, sin emojis como
  ícono estructural.
- Fotografía (si se usa): real, sin stock genérico de oficinas sonrientes.
- Screenshots de código: siempre con buen contraste, fondo oscuro o claro
  consistente con el resto del post, nunca capturas crudas sin recortar.

---

## 6. Componentes de diseño

| Token | Valor |
|-------|-------|
| Radio de borde (cards) | 16–24px |
| Radio de borde (tags/pills) | 9999px |
| Espaciado base | escala 8px (8/16/24/32/48/64/96) |
| Sombra | sutil o ninguna — el contraste viene de espacio y tipografía, no de sombras |

---

## Changelog

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 2026-07-03 | Guía inicial derivada de la identidad de marca de stron.dev |
