# stron-dev-brand — skill de contenido para Instagram (Claude Code)

Una [Skill de Claude Code](https://docs.claude.com/en/docs/claude-code/skills)
que convierte a Claude en **editor + estratega + diseñador** de contenido
para tu marca personal de developer en Instagram: define qué publicar, te
hace declarar objetivo y emoción antes de escribir, te muestra los textos en
texto plano para aprobar antes de gastar tokens en diseño, y genera cada
slide como HTML autocontenido listo para convertir a PNG.

Es la skill que corre detrás de **stron.dev** — la compartimos para que
cualquier developer que quiera armar su marca personal la use tal cual o la
adapte a la suya.

## Qué resuelve

La mayoría de la gente que intenta usar IA para contenido termina con posts
genéricos, sin criterio de qué publicar, y sin memoria de qué funcionó. Esta
skill ataca eso directamente:

- **Modo Estratega**: si no tenés una idea, te propone 5-10 con tipo,
  objetivo y por qué puede funcionar — y recomienda una, no se queda neutral.
- **Regla de autenticidad**: nunca inventa experiencias, errores o métricas
  tuyas. Si necesita un dato personal, lo busca en tu `knowledge-base.md` o
  te pregunta — nunca lo rellena con una anécdota falsa.
- **Test de humanidad**: filtra activamente contra sonar a ChatGPT, a
  Twitter/LinkedIn, o a aforismo de póster motivacional.
- **Memoria que crece**: `docs/ideas.md`, `publicados.md`, `learnings.md` y
  `metrics.md` — la skill deja de seguir reglas genéricas y empieza a seguir
  los datos reales de tu audiencia.
- **4 sistemas de diseño en HTML/CSS puro** (ver `examples/`) para que el
  feed no se sienta repetitivo: un sistema "poster" premium, uno de
  "editor/git diff" para contenido sobre procesos, uno "bento grid" al
  estilo dashboard 2026, y uno "release/changelog" para anuncios — todo sin
  depender de imágenes generadas por IA.

## Preview

| Skin "poster" | Skin "editor/git diff" |
|---|---|
| ![poster](examples/previews/skin-poster.png) | ![editor diff](examples/previews/skin-editor-diff.png) |

| Skin "bento grid" | Skin "release/changelog" |
|---|---|
| ![bento](examples/previews/skin-bento.png) | ![release](examples/previews/skin-release.png) |

## Instalación

1. Copiá `.claude/skills/stron-dev-brand/` a tu propio proyecto (o cloná
   este repo entero como punto de partida).
2. Copiá la carpeta `docs/` a la raíz de tu proyecto.
3. Abrí [.claude/skills/stron-dev-brand/SKILL.md](.claude/skills/stron-dev-brand/SKILL.md)
   y seguí la sección **"Cómo personalizar esta skill para tu marca"** —
   son 5 cambios puntuales (wordmark, posicionamiento, paleta, temas,
   vaciar los docs si no los vaciaste).
4. Listo — pedile a Claude Code un post o carrusel para tu marca y va a
   activar la skill automáticamente.

Requiere Python (para servir los HTML localmente antes de capturarlos a
PNG) y, opcionalmente, el MCP de Playwright si querés capturas automatizadas
en vez de manuales.

## Estructura del repo

```
.claude/skills/stron-dev-brand/SKILL.md   # la skill en sí
docs/                                      # memoria de marca (vacía, para llenar)
├── brand-guidelines.md                    # paleta/tipografía — ejemplo: stron.dev
├── knowledge-base.md                      # tus experiencias, decisiones, opiniones reales
├── ideas.md                                # inbox de ideas de la vida real
├── publicados.md                          # historial editorial
├── learnings.md                           # qué funciona con tu audiencia
└── metrics.md                              # números crudos por post
examples/                                  # slides HTML de ejemplo, uno por skin de diseño
```

## Cómo funciona un post, en corto

1. Le pedís un tema (o le pedís que te proponga uno — Modo Estratega).
2. Declara objetivo (guardar/comentar/compartir) y la emoción que busca.
3. Te muestra los titulares como lista numerada de **texto plano**, sin
   generar nada de diseño todavía — para que apruebes o corrijas barato.
4. Recién con tu ok, genera un HTML autocontenido por slide.
5. Vos (o Playwright) lo capturás a PNG al tamaño exacto de Instagram.
6. Cuando publiques y tengas métricas, se las pasás y quedan guardadas para
   que la skill aprenda qué funciona con tu audiencia específica.

## Licencia

MIT — usala, adaptala, mandale un PR si mejorás algo.
