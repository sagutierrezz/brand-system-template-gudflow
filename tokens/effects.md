# Efectos Visuales — Gudflow

Gudflow tiene estética **tech-dark limpia**: geométrica, de alto contraste, sin texturas orgánicas.
Los efectos son sutiles y funcionales — comunican profundidad y jerarquía, no decoración.

---

## Sombras

```css
--shadow-sm:   0 2px 8px rgba(0, 0, 0, 0.2);      /* Sombra neutra suave — elevación leve */
--shadow-md:   0 10px 40px #00d4d426;               /* Sombra con tinte cyan — cards */
--shadow-lg:   0 20px 60px #00d4d433;               /* Sombra cyan pronunciada — elementos hero */
--shadow-glow: 0 0 30px #00d4d44d;                  /* Glow efecto neon — detrás de CTAs, íconos activos */
```

**Cuándo usar cada una:**
- `shadow-sm` → cards simples, inputs, elementos secundarios
- `shadow-md` → cards de servicios, paneles principales
- `shadow-lg` → hero sections, banners, elementos de máximo peso visual
- `shadow-glow` → botones de CTA, el monograma en el logo, íconos destacados

**Nunca:** sombras drop-shadow en el logo. Las sombras no se aplican sobre el logotipo.

---

## Bordes

```css
--border-color: #00d4d426;              /* 15% opacidad — separación suave entre elementos */
border: 1px solid #00d4d426;            /* Uso estándar en cards */
border: 1px solid #00d4d44d;            /* Uso para cards activas o seleccionadas */
```

---

## Fondos de Card con Acento

```css
/* Card activa o en estado "seleccionado" */
background: #00d4d414;                  /* 8% opacidad cyan — sutil, no invasivo */

/* Card hover */
background: #162d45;                    /* navy-light — sube un nivel en la escala de navy */
```

---

## Glow Neon (efecto cyan)

El glow es el efecto más característico de Gudflow.
Se aplica detrás de elementos que necesitan máximo peso visual.

```css
/* Botón de CTA */
box-shadow: 0 0 30px #00d4d44d;

/* Ícono activo */
filter: drop-shadow(0 0 8px #00d4d4);

/* Texto destacado (usar con moderación) */
text-shadow: 0 0 20px #00d4d44d;
```

**Reglas del glow:**
- Máximo 1–2 elementos con glow por pieza visual
- No aplicar glow a texto largo o cuerpo de post
- El glow está presente como acento, no como ruido de fondo

---

## Border Radius

```css
--radius-sm:   8px;     /* Botones pequeños, inputs */
--radius-md:   12px;    /* Cards compactas */
--radius-lg:   20px;    /* Cards grandes, secciones */
--radius-xl:   30px;    /* Elementos premium, hero cards */
--radius-full: 9999px;  /* Píldoras, badges, botones redondeados */
```

---

## Íconos

- Estilo: **outline** (lineales), no filled/sólidos
- Color principal: `#ffffff` sobre fondo oscuro, `#00d4d4` para íconos activos
- Estilo: geométrico limpio, trazo regular
- Sin decoraciones, sin sombras en íconos, sin gradientes en íconos

---

## Composición de Posts de Instagram

### Reglas de Composición

- **Una idea visual dominante** por post — nunca tres elementos compitiendo
- **Margen interior generoso** — el texto no llega hasta el borde de la imagen
- El texto tiene que ser **legible en el preview del feed** (antes de abrir el post)
- El acento cyan se aplica a **un solo elemento** por slide — la palabra o dato más importante

### Slide 1 (Portada del Carrusel)

- El gancho debe funcionar como **preview standalone** — tiene que ser el más impactante
- Una oración. Sin párrafos. El lector decide si desliza en 1 segundo.
- Fondo: `#0a1628` o `#060d18`
- Título: Outfit Bold/ExtraBold, `#ffffff`
- Palabra clave (opcional): `#00d4d4`
- Logo o handle `@gudflow_` visible en el slide

### Slides Internos

- Consistencia visual entre slides: mismo fondo, misma tipografía, mismo acento
- Tipografía: Outfit en máximo 2 pesos por slide
- Fondo oscuro en todos los slides — no romper con fondos claros salvo excepción justificada

### Slide CTA (Último)

- Texto de CTA limpio y directo
- WhatsApp o handle `@gudflow_` visible
- Acento cyan en el elemento de acción

---

## Lo que NO se hace

- No usar negro puro `#000000` como fondo (usar navy en cambio)
- No texturas de papel, spray paint, ni efectos orgánicos
- No múltiples elementos con glow compitiendo en la misma pieza
- No sombras dramáticas tipo drop-shadow en el logo
- No degradados (no son parte del sistema visual de Gudflow)
- No efectos 3D, bisel, ni brillo en tipografía
