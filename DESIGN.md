# DESIGN.md — @pacotobarra.performance / Método V

> Nota de método: los colores marcados como "medido" se extrajeron por muestreo de píxeles directo sobre tus dos capturas (`IMG_2503.PNG`, `IMG_2504.PNG`), no son estimaciones visuales. Todo lo demás (tono, frases, estructura) es lectura directa de lo que aparece en esas dos imágenes — es decir, portadas de posts (grid) y bio, no los captions completos ni los reels en sí, que no pude ver. Donde no tengo evidencia suficiente lo digo explícitamente.

---

## 1. Colores (medidos por píxel, alta confianza)

| Uso | Hex medido | RGB | Muestra |
|---|---|---|---|
| Negro de fondo (posts oscuros, ej. "Pierdes el duelo") | `#080808` | (8,8,8) | ~17.500 px, un solo color dominante → muy consistente |
| Dorado/mostaza (texto de énfasis, en fondo negro y en fondo blanco) | `#BF924F` (rango medido `#BE934F`–`#C39533`) | (191,146,79) | Medido en 2 posts distintos con fondos opuestos, resultado casi idéntico → confiable |
| Blanco puro (fondo carrusel "LESIONES") | `#FFFFFF` | (255,255,255) | ~6.600 px |
| Crema/hueso (fondo post "¿Cómo trabajamos en el Método V?") | `#FAF9F6` | (250,249,246) | ~5.400 px |

**Aviso de discrepancia:** en conversaciones anteriores contigo había registrado el negro como `#1A1A1A` y el dorado como `#C9A84C`. Lo medido ahora en estas capturas da un negro más puro (`#080808`) y un dorado ligeramente más apagado (`#BF924F`). Puede deberse a que uses distintas variantes según la plantilla, o a compresión de la captura/pantalla. **Te recomiendo verificar el hex exacto en tu archivo fuente de Canva/Figma** antes de usarlo en producción — no puedo garantizar al 100% que la captura no altere ligeramente el color real.

## 2. Tipografía (observación visual, no 100% verificado)

No tengo forma de confirmar el nombre exacto de la fuente sin acceso al archivo de diseño o un identificador de fuentes — esto es una lectura visual, no una certeza:

- **Titulares grandes de portada** (ej. "ESTRUCTURA", "ENTRENAMIENTO", "IVAN HUJO"): sans-serif condensada, muy bold, mayúsculas — compatible con **Bebas Neue** o **Anton**, coincide con lo que teníamos registrado.
- **Cuerpo de carrusel educativo** (ej. "VAS A LESIONARTE LA RODILLA", "SI NO HACES ESTO"): sans-serif redondeada y gruesa, no condensada — compatible con **Poppins ExtraBold** o similar (Montserrat también es candidata, no puedo distinguirlas con certeza en captura).
- **Palabra de conexión pequeña** (ej. "LA" antes de "ESTRUCTURA", "PARA QUE LLEGUES / COMO UN AVIÓN / A PRETEMPORADA"): un serif fino, usado como acento secundario — no puedo identificar cuál con seguridad.

Si quieres el nombre exacto, lo mejor es revisarlo directamente en tu archivo de Canva/Figma en vez de fiarte de mi lectura visual.

## 3. Estilo visual

Dos plantillas recurrentes, claramente diferenciadas:

**A) "Hook oscuro"** — fondo negro (`#080808`), foto del jugador o de Paco en blanco/negro o color, titular en blanco + una línea de énfasis en dorado (`#BF924F`), a veces con el motivo "V" grande como marca de agua de fondo (post "¿Cómo trabajamos en el Método V?").

**B) "Carrusel educativo"** — fondo blanco/crema, etiqueta de categoría arriba a la izquierda con subrayado (ej. "LESIONES", "VERDADES"), titular en negro bold, línea de remate en dorado, y el CTA fijo **"LO QUE NO TE DICEN →"** cerca del final, con el handle "PacoTobarra.Performance" como watermark discreto abajo.

Fotografía: retratos directos a cámara (mirada seria/confrontacional), o jugadores en acción con desenfoque de movimiento. Contraste alto, poco color saturado fuera del dorado.

## 4. Bio / perfil (texto literal de tu captura)

> Paco Tobarra | Preparador físico de fútbol online
> Entrenador
> "Hago futbolistas más rápidos y fuertes en el 80' que la mayoria en el 10' en 30 días con menos de 5h/Semana fuera del equipo"
> 📥Escribe YO para más info
> calendly.com/pacotobarra-performance/-

Estructura de la promesa: **resultado comparativo** (más rápidos/fuertes que la mayoría) + **especificidad temporal** (minuto 80 vs 10, 30 días) + **objeción resuelta por adelantado** (menos de 5h/semana, fuera del equipo). CTA de una sola palabra ("YO") como filtro de entrada al embudo de ManyChat.

## 5. Tono de voz (inferido de los titulares visibles en el grid)

- Segunda persona directa, casi siempre confrontativa: "Vas a lesionarte la rodilla si no haces esto", "Pierdes el duelo. Otra vez."
- Frase corta + remate en dorado que contradice una creencia común: "Más entrenamiento no significa más mejora."
- Preguntas retóricas como gancho: "¿Quién soy y de dónde vengo?", "¿Cómo trabajamos en el Método V?"
- Autoridad por casos reales con nombre propio de jugador: "IVAN HUJO", "La razón por la que Olise se regatea a todos".
- Etiquetas de serie fijas que actúan como categorías de contenido: **LESIONES**, **VERDADES**.
- CTA de cierre recurrente: **"LO QUE NO TE DICEN →"**.

## 6. Frases que uso / frases que nunca uso

**Confirmado que usas** (aparece literal en las capturas): "Lo que no te dicen", "Escribe YO para más info", "Método V", categorías "Lesiones" / "Verdades", preguntas tipo "¿Quién soy...?" / "¿Cómo trabajamos...?".

**"Frases que nunca uso"**: esto no lo puedo determinar de forma fiable solo con dos capturas de portadas — necesitaría ver un volumen mayor de captions reales (no solo las imágenes de portada) para poder decir con confianza qué evitas sistemáticamente. Si quieres esa sección completa, mándame capturas de varios captions de texto (no solo las miniaturas del grid) y la relleno con evidencia real en vez de suponerla.

---

**Limitaciones de este análisis:** se basa únicamente en 2 capturas (grid de 12 portadas + pantalla de perfil/bio). No incluye captions completos, Reels, Stories destacadas abiertas, ni el copy real de tus DMs/ManyChat. Para un DESIGN.md más completo, lo ideal sería añadir capturas de 3-4 captions completos y, si puedes, exportar los valores hex directamente desde tu archivo de Canva.
