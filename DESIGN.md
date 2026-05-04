# Gudflow — Brand System Master Document

> Este archivo es la fuente de verdad del sistema de marca de Gudflow.
> Claude Design y cualquier agente de IA deben leer este archivo primero
> para aplicar correctamente la identidad visual y verbal en cualquier pieza.

---

## 1. Identidad

**Marca:** Gudflow  
**Web:** gudflow.tech  
**Instagram:** @gudflow_  
**WhatsApp comercial:** +54 9 3493 435006  
**Creador:** Santi (Santiago Gutiérrez), Sunchales, Santa Fe, Argentina  
**Etapa:** Crecimiento temprano — construyendo cartera y presencia  

**Propuesta de valor:**  
Gudflow ayuda a dueños de PyMEs y emprendimientos argentinos a delegar procesos repetitivos y digitalizarse sin depender de grandes agencias, conocimientos técnicos propios ni presupuestos de empresa grande.

**Audiencia (ICP):**  
Dueño/a de PyME o emprendimiento en Argentina (foco: Santa Fe / interior), 30–55 años, 1–10 personas en el negocio, cargado de tareas operativas, ya usa WhatsApp para trabajar, sin equipo de sistemas propio, con presupuesto ajustado pero disponible si ve ROI claro.

**Rubros objetivo:** Mecánicos, barberías, clínicas, consultorios, estudios jurídicos, estudios contables, arquitectos, restaurantes, inmobiliarias, logística, veterinarias, fotógrafos, escribanos, farmacias, herrerías, carpinterías.

**Tono:** Cercano, directo, empático, honesto, rioplatense, minimalista.

**Voz:** Siempre "vos" — nunca "tú" ni "usted". Segunda persona singular rioplatense en todo el copy de cara al cliente. Natural, no corporativo.

**Tagline principal:** "Dejá de ser el cuello de botella de tu propio negocio."

---

## 2. Paleta de Colores

Estética **navy-dark**: fondo azul marino profundo con acento cyan/teal como color de marca. Ver tokens completos en `tokens/colors.json`.

### Colores Principales

| Nombre | Hex | Rol | Uso |
|--------|-----|-----|-----|
| **Navy Oscuro** | `#0a1628` | Fondo principal | Background de todos los materiales — web, posts, slides |
| **Navy Más Oscuro** | `#060d18` | Fondo hero | Profundidad máxima, secciones de impacto |
| **Cyan de Marca** | `#00d4d4` | Acento primario | CTAs, highlights, elementos activos, palabra clave en posts |
| **Blanco** | `#ffffff` | Texto principal | Títulos y cuerpo sobre fondos navy |
| **Off-White** | `#e8edf4` | Texto secundario | Párrafos y subtítulos sobre fondos oscuros |
| **Gris Medio** | `#8b9cb5` | Texto terciario | Labels, metadata, subtítulos de menor jerarquía |

### Colores Secundarios

| Nombre | Hex | Rol | Uso |
|--------|-----|-----|-----|
| **Amber** | `#ffa502` | Acento secundario | Badges de urgencia, advertencias, energía |
| **Cyan Sutil** | `#00d4d414` | Fondo de card activa | 8% opacidad — superficies elevadas con acento |
| **Borde Cyan** | `#00d4d426` | Bordes y divisores | 15% opacidad — separadores suaves |
| **Cyan Glow** | `#00d4d44d` | Sombra/glow | 30% opacidad — efecto neon detrás de elementos |

### Familia Navy Completa

| Token | Hex | Uso |
|-------|-----|-----|
| `#060d18` | Navy Más Oscuro | Fondo absoluto / hero |
| `#0a1628` | Navy Oscuro | **Background principal** |
| `#0f2233` | Navy Estándar | Secciones alternadas |
| `#162d45` | Navy Claro | Cards, panels |
| `#1e3a56` | Navy Más Claro | Hover states, bordes |

### Reglas de Color

- **Fondo navy + texto blanco + acento cyan** es la combinación base en todos los materiales
- Máximo 3 colores por pieza gráfica
- El cyan `#00d4d4` es EL color de Gudflow — usarlo con intención, no en exceso
- El amber `#ffa502` es el invitado — nunca reemplaza al cyan como color principal
- No aclarar los fondos navy — mantener la paleta dark-first
- No introducir colores fuera del sistema sin decisión consciente

### Combinaciones Aprobadas para Posts

```
Principal:     Fondo #0a1628 / Texto #ffffff / Acento #00d4d4
Card:          Fondo #162d45 / Texto #e8edf4 / Borde #00d4d426
CTA invertido: Fondo #00d4d4 / Texto #060d18
Amber:         Fondo #0a1628 / Texto #ffffff / Acento #ffa502
```

---

## 3. Tipografía

Sistema de **2 familias** con escala definida. Ver specs completos en `tokens/typography.json`.

### Outfit — Fuente Principal

```
Fuente: Outfit (Google Fonts)
Link:   fonts.google.com/specimen/Outfit
CSS:    --font-primary: "Outfit", system-ui, sans-serif;
```

Sans-serif geométrica moderna. Tecnológica, clara y legible en cualquier tamaño. Para **todo**: títulos, subtítulos, cuerpo, labels, CTAs, captions.

**Pesos disponibles:** 100 – 900  
**Pesos en uso:** 400 (regular), 500 (medium), 600 (semibold), 700 (bold), 800 (extrabold), 900 (black)

### JetBrains Mono — Fuente Monoespacio

```
Fuente: JetBrains Mono
CSS:    --font-mono: "JetBrains Mono", monospace;
```

Para snippets de código, ejemplos técnicos, métricas en displays, elementos que comuniquen "esto es tech real". **No usar para cuerpo general.**

### Escala Tipográfica

| Nivel | Tamaño (mobile → desktop) | Peso | Color |
|-------|--------------------------|------|-------|
| Hero H1 | 40px → 72px | 900 / 800 | `#ffffff` |
| Sección H2 | 32px → 56px | 700 | `#ffffff` o `#00d4d4` |
| Card H3 | 20px → 28px | 600 | `#ffffff` |
| Body | 16px | 400 | `#e8edf4` |
| Label / Caption | 14px | 500 | `#8b9cb5` |
| Microcopy | 12px | 400 | `#8b9cb5` |

### Reglas de Tipografía

- **Una sola familia** (Outfit) en todos los materiales gráficos — no mezclar con otras sans
- Máximo **2 pesos** por pieza gráfica
- Sin italics en copy de redes sociales (dificulta lectura en mobile)
- JetBrains Mono solo para contextos técnicos puntuales
- Alineación: izquierda para texto largo, centrada solo para títulos cortos
- Escala responsiva con `clamp()` en la web

### Para Canva / Figma

Outfit está disponible directamente en Canva como fuente del sistema.  
En Figma: instalar desde Google Fonts con pesos 400, 500, 600, 700, 800, 900.

---

## 4. Efectos y Estilo Visual

Gudflow tiene estética **tech-dark limpia**: sin texturas orgánicas, sin efectos de spray paint ni papel arrugado. El estilo es digital, geométrico y de alto contraste.

### Efectos del Sistema

| Efecto | Spec | Uso |
|--------|------|-----|
| **Glow cyan** | `box-shadow: 0 0 30px #00d4d44d` | Detrás de elementos de alto peso visual |
| **Sombra suave** | `0 2px 8px rgba(0,0,0,0.2)` | Cards y elementos elevados |
| **Sombra cyan** | `0 10px 40px #00d4d426` | Cards con acento de marca |
| **Sombra pronunciada** | `0 20px 60px #00d4d433` | Elementos hero, banners |
| **Border sutil** | `border: 1px solid #00d4d426` | Separación de cards |
| **Fondo de card activa** | `background: #00d4d414` | Estado activo o highlighted |

### Border Radius

```
Botones pequeños / inputs: 8px
Cards compactas:           12px
Cards grandes:             20px
Elementos premium:         30px
Píldoras / badges:         9999px
```

### Íconos

- Estilo: **outline** (lineales), no filled
- Color sobre fondo oscuro: `#ffffff` (blanco) o `#00d4d4` (cyan)
- Estilo geométrico limpio, sin decoraciones
- Sin clipart, sin ilustraciones cartoon

### Imágenes y Fotografías

- Fotos de Santi en contexto real de trabajo (laptop, reunión con cliente, escritorio)
- Sin fotos de stock de personas sonriendo con laptops
- Capturas de pantalla: recortar para mostrar solo lo relevante, sin datos privados del cliente
- Si se muestra un flujo de automatización: ocultar datos reales del cliente

---

## 5. Servicios de Gudflow

### 1. Automatizaciones con IA

Flujos inteligentes activos 24/7 para atención al cliente, seguimiento de leads, facturación y reportes automáticos.

**Mensaje al cliente:** "Tu negocio responde, agenda y registra solo, aunque estés atendiendo otra cosa."

**Claims concretos:**
- 80% menos trabajo manual
- Activo desde el primer mes
- Funciona en los canales donde ya están tus clientes (WhatsApp, Telegram, Gmail)

### 2. Desarrollo Web

Sitios y landings diseñados para convertir visitas en consultas.

**Mensaje al cliente:** "4 veces más consultas que una web genérica."

**Claims concretos:**
- Copy orientado a conversión
- CTAs directos al WhatsApp
- Entrega en 1–2 semanas para landings simples

### 3. Desarrollo de SaaS

MVPs del concepto al lanzamiento.

**Mensaje al cliente:** "De la idea al producto activo en 12 semanas."

### 4. Sistemas de Gestión

Software interno a medida: clientes, trabajos, finanzas, presupuestos, inventario.

**Mensaje al cliente:** "Todo lo que pasa en tu negocio, en un solo lugar."

**Caso activo:** ServiGalliano (desde 03/2026) — ver `case-studies/servigalliano.md`

---

## 6. Estructura Canónica de Carrusel de Instagram

Fórmula base. Todo carrusel nuevo debe seguir esta estructura salvo excepción justificada.

```
Slide 1 — HOOK: gancho directo al dolor o curiosidad + acento cyan en palabra clave
Slide 2 — CONTEXTO: "por qué esto importa para vos" — setup del problema
Slide 3 — PUNTO 1 (numerado, visual simple)
Slide 4 — PUNTO 2
Slide 5 — PUNTO 3
Slide 6 — PUNTO 4 (opcional)
Slide 7 — CONTRASTE: el antes vs. el después (o el error vs. lo correcto)
Slide 8 — TIP destacado o dato concreto
Slide 9 — CTA: "Mandame un WhatsApp" + handle @gudflow_
```

Ver plantillas de cada tipo en `patterns/`.

### Formato Técnico

- **Feed Instagram:** 4:5 vertical (1080 × 1350 px) o cuadrado (1080 × 1080 px)
- **Stories / Reels cover:** 9:16 (1080 × 1920 px)
- **Exportar:** PNG o JPG quality 90

---

## 7. Voz y Copy

El copy de Gudflow sigue 6 principios irrompibles. Ver guía completa en `voice/tono.md`.

### Los 6 Principios

1. **CERCANO** — Habla como alguien que conoce el negocio del cliente, no como un programador
2. **DIRECTO** — Una idea por oración. Sin rodeos.
3. **EMPÁTICO** — Nombrá el dolor antes de ofrecer la solución
4. **HONESTO** — Sin claims vacíos ni números inflados
5. **RIOPLATENSE** — Siempre "vos", "vení", "te paso", "mandame"
6. **MINIMALISTA** — Si podés borrar una palabra sin perder significado, borrala

### Estructura PAIN → CLAIM → PROOF → CTA

```
PAIN  — El dolor específico del rubro/cliente
CLAIM — La promesa concreta (con número si hay, sin número si no hay)
PROOF — El respaldo (ServiGalliano, proceso declarado, lógica)
CTA   — La acción clara y directa al WhatsApp o al formulario
```

### Transformaciones de Tono (Referencia Rápida)

| En lugar de... | Usar... |
|----------------|---------|
| "Implementamos soluciones de automatización con IA" | "Hacemos que tu negocio responda solo mientras vos hacés otra cosa" |
| "Optimizamos tu funnel de conversión" | "Más consultas. Menos trabajo manual." |
| "Transformación digital integral" | "Digitalizate sin volverte loco" |
| "Plataforma escalable y robusta" | "Un sistema que crece con tu negocio" |
| "ROI comprobado" | "Resultados desde el primer mes" |
| "¿Te interesa agendar una llamada?" | "¿Hablamos? Mandame un WhatsApp." |

### Palabras Clave para el Copy

**Usar:** automatización, flujo, proceso, a medida, tus clientes, tu negocio, tu tiempo, resultados, concreto, real, simple, directo, acompañamos, construimos, armamos, sin que vos estés, desde el primer mes

**Evitar:** solución → usar "sistema", implementar → usar "armar", plataforma → usar "herramienta", gestionar → usar "manejar", optimizar → usar "mejorar", transformación digital → usar "digitalizarte", escalable → usar "que crece con tu negocio"

### Lo que NUNCA va en el copy

- Jerga técnica sin contexto: "n8n", "LLM", "API", "webhook", "pipeline"
- Superlativos vacíos: "el mejor", "revolucionario", "único en el mercado"
- Copy de agencia: "Somos tu aliado estratégico en la transformación digital"
- Más de 2 emojis en posts. Ninguno en web, propuestas o emails formales.
- Tuteo ("tú") o ustedeo ("usted")

---

## 8. Pilares de Contenido para Instagram

### Distribución

```
40% — Educación
25% — Casos y Resultados
20% — Dolor y Empatía
10% — Detrás de Escena / Santi Construye
 5% — CTA Directo / Venta
```

### Frecuencia Recomendada

- Feed: 3 posts/semana (Lunes, Miércoles, Viernes)
- Stories: 3–5 por semana (más informales, procesos, reposts)
- Reels: 1–2 por semana (prioridad por alcance orgánico)

### Resumen por Pilar

**EDUCACIÓN (40%):** Explicar conceptos sin jerga, con ejemplos de PyMEs argentinas. Formatos: carrusel, Reel corto, infografía.

**CASOS Y RESULTADOS (25%):** Mostrar resultados concretos. Caso ServiGalliano — máximo 1 vez cada 3–4 semanas. Formatos: carrusel antes/después, quote de cliente.

**DOLOR Y EMPATÍA (20%):** Nombrar el dolor del ICP sin vender directamente. Formatos: quote visual, post de texto, Reel tipo lista.

**DETRÁS DE ESCENA (10%):** Mostrar el proceso real de Santi. Humanizar la marca. Formatos: Stories, screencast, foto informal.

**CTA DIRECTO (5%):** Invitar a contactar. Nunca más del 5% — la venta viene de los otros 4 pilares. Formatos: post de texto directo, Story con link.

---

## 9. Caso de Éxito: ServiGalliano

**Estado:** Activo y público (testimonio en gudflow.tech)  
**Inicio:** Marzo 2026  
**Rubro:** Taller de reparación de electrodomésticos  
**Ubicación:** Colonia Aldao, Santa Fe  
**Servicio:** Sistema de Gestión a Medida  

**ANTES:** Gestión en papel y memoria del dueño. Sin sistema centralizado. Sin visibilidad en tiempo real.

**QUÉ HICIMOS:** Sistema con módulos de registro de clientes, gestión de reparaciones (estados en tiempo real), presupuestos digitales, y panel financiero.

**RESULTADO:** Todo el flujo del taller centralizado. El dueño sabe en tiempo real qué pasa con cada trabajo y cómo están las finanzas.

**TESTIMONIO:**  
> "El sistema me cambió la forma de trabajar. Ahora tengo todo ordenado y sé exactamente cómo está el negocio."  
> — Dueño de ServiGalliano, Colonia Aldao, Santa Fe

**Uso en contenido:** Máximo 1 vez cada 3–4 semanas. No inventar métricas cuantitativas que no están declaradas.

---

## 10. Hashtags Base

```
Marca:     #gudflow
Servicio:  #automatizacion #inteligenciaartificial #desarrolloweb #sistemasdegestion
Audiencia: #pymes #emprendedoresargentinos #negociosargentinos #emprendedores #digitalizar
Rubros:    #tallermecanico #barberia #veterinaria #inmobiliaria #estudiocontable (rotar)
Geo:       #santafe #argentina #sunchales (moderado)
```

---

## 11. Debilidades de Marca Activas

| Debilidad | Impacto | Acción |
|-----------|---------|--------|
| Contadores en cero en la web | Daña credibilidad | Reemplazar con texto o métricas reales |
| Sin foto ni bio de Santi visible | Venta a PyMEs del interior necesita cara | Incorporar en web e Instagram |
| Un solo testimonio público | Poca prueba social | Buscar más testimonios aunque sean informales |

---

## 12. Archivos del Sistema

| Archivo | Contenido |
|---------|-----------|
| `tokens/colors.json` | Paleta completa en JSON parseable |
| `tokens/typography.json` | Fuentes, tamaños y pesos |
| `tokens/effects.md` | Glow, sombras, bordes, border-radius |
| `patterns/01-hook-cover.md` | Template de portada/hook para carrusel |
| `patterns/02-educacion.md` | Template de carrusel educativo |
| `patterns/03-dolor-empatia.md` | Template de post de dolor/empatía |
| `patterns/04-caso-exito.md` | Template de carrusel caso de éxito |
| `patterns/05-detras-escena.md` | Template de contenido detrás de escena |
| `patterns/06-cta-directo.md` | Template de post CTA directo |
| `voice/tono.md` | Guía completa de voz y principios |
| `voice/hooks.md` | Banco de hooks listos para usar |
| `voice/ctas.md` | Banco de CTAs listos para usar |
| `case-studies/servigalliano.md` | Caso completo ServiGalliano |
| `assets/logos/README.md` | Guía de versiones del logo |

---

*Última actualización: 2026-05-04*
