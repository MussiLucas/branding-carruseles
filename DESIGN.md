# WGROUP · DESIGN.md
# Branding completo · Referencia visual y tonal
# Generado: Junio 2026 · Fuente: Imágenes de Instagram + web winnings.group + documentos internos

---

## 1. PALETA DE COLORES

### Colores base (web y piezas digitales)

| Nombre interno       | Hex        | Uso                                                         |
|----------------------|------------|-------------------------------------------------------------|
| Verde primario       | `#2dd4a8`  | CTAs, acentos de texto, highlights, tags, checks, métricas  |
| Verde oscuro fondo   | `#021a10`  | Fondo principal de la web y slides                          |
| Verde medio fondo    | `#041f15`  | Fondo alternativo de secciones                              |
| Verde claro fondo    | `#052e1f`  | Fondo de cards destacadas                                   |
| Card oscura          | `#0a1a12`  | Cards y contenedores internos                               |
| Card media           | `#111816`  | Superficie secundaria                                       |
| Borde sutil          | `rgba(255,255,255,0.06)` | Bordes de cards, separadores                  |
| Borde medio          | `#1e2d26`  | Separadores con más peso                                    |
| Blanco puro          | `#FFFFFF`  | Texto principal, titulares en peso bold                     |
| Slate 400            | `#94a3b8`  | Texto secundario descriptivo                                |
| Slate 500            | `#64748b`  | Texto terciario, labels menores                             |
| Rojo alerta          | `#E24B4A`  | Estados negativos, alertas, datos "sin Wgroup"              |

### Notas de uso de color

- El verde `#2dd4a8` no es decorativo: es semántico. Aparece en datos positivos, resultados, progreso, CTAs principales.
- El rojo `#E24B4A` aparece exclusivamente en contextos negativos (lead perdido, estado crítico, dato de problema).
- El fondo siempre es oscuro. Nunca fondo blanco ni gris claro en piezas de Wgroup.
- En Instagram (carruseles), el fondo es `#021a10` casi puro con textura sutil de puntos o círculo decorativo parcial en verde muy transparente.

---

## 2. TIPOGRAFÍA

### Web

| Rol                        | Fuente           | Peso             |
|----------------------------|------------------|------------------|
| UI general, body, copy     | Inter            | 400, 500, 600    |
| Datos, métricas, labels    | JetBrains Mono   | 400, 500         |
| Tags / pills / badges      | JetBrains Mono   | 400              |

### Instagram / contenido visual

| Rol                        | Estilo observado                                              |
|----------------------------|---------------------------------------------------------------|
| Titular principal          | Sans-serif condensada ultra bold (similar a Oswald ExtraBold o Barlow Condensed Black), uppercase, tracking normal o ligeramente apretado |
| Label de categoría (top)   | Sans-serif regular lowercase, tamaño pequeño, peso 400        |
| Body text (slide detalle)  | Sans-serif regular, tamaño legible, interlineado amplio       |
| Marca "Wgroup" / URL       | Sans-serif light lowercase                                    |

> Nota: La tipografía de Instagram es condensada ultra bold uppercase para los titulares de impacto. Es visualmente más agresiva que la tipografía de la web. El contraste entre titular enorme y body pequeño es una decisión estética deliberada.

---

## 3. ELEMENTOS VISUALES RECURRENTES

### Textura y fondo

- Fondo oscuro con textura de dots (puntos) muy sutiles, apenas perceptibles.
- Círculo decorativo parcial de color verde muy transparente (`#2dd4a8` con opacidad ~5-8%) en esquina o centro de la composición. Nunca completo, siempre cortado. Da profundidad sin distraer.
- No hay gradientes agresivos. Los gradientes son sutiles, entre tonos muy próximos del fondo.

### Mocks y UI embebida

- Los mocks de producto (diagnóstico, roadmap, dashboard) son componentes React renderizados o imágenes que simulan interfaces reales de Wgroup.
- Siempre tienen: borde `border-white/[0.06]`, fondo `#0a1a12` o `#111816`, tipografía JetBrains Mono en datos.
- Las métricas dentro de los mocks (`15%`, `35%`) se muestran con contraste alto: blanco o verde primario.
- Labels de estado como "SEM. 1-2" o "PILARES 1+2 EN PRODUCCIÓN" usan el tag pill verde.

### Tags / pills

```
bg-[#2dd4a8]/10  text-[#2dd4a8]  border border-[#2dd4a8]/20
font-mono text-xs px-2 py-1 rounded-full
```

Ejemplos de texto: `INFRAESTRUCTURA COMERCIAL · SOFTWARE B2B · LATAM`, `SEM. 1-2`, `Implementación ERP`

### Cards

- `bg-[#0a1a12] border border-white/[0.06] rounded-xl`
- Separadores internos: `border-t border-white/[0.05]`
- Checks de entregables: `text-[#2dd4a8] text-xs`

### Separador de secciones

- `border-t border-white/[0.05]`  o  `border-b border-white/[0.05]`
- Nunca líneas con color opaco. Siempre sutil.

### Números decorativos de fondo

- `text-white/[0.025] font-bold select-none pointer-events-none`
- Se usan como decoración de fondo en bento grids y secciones de pilares.

---

## 4. COMPOSICIÓN EN INSTAGRAM

### Estructura de un slide tipo "titular de impacto"

```
[Label de categoría - arriba izquierda, pequeño]         [Ícono de compartir - arriba derecha]

[TITULAR UPPERCASE BOLD CONDENSADO
 EN 2-4 LÍNEAS
 MUY GRANDE]

[Wgroup - abajo izquierda]                               [winnings.group - abajo derecha]
```

- El titular ocupa 60-75% del área del slide.
- No hay subtítulo en los slides de impacto. El mensaje es autosuficiente.
- Los slides de detalle (como imagen 4) tienen titular mediano + body de 3-5 líneas + segundo párrafo de remate.

### Estructura de un slide tipo "detalle/diagnóstico"

```
[Label categoría]                                        [Número de slide - derecha]

[TITULAR EN 3-4 PALABRAS]

[Body: 3-4 líneas explicando la situación concreta]

[Párrafo remate: 1-2 líneas de conclusión]

[Wgroup]                                                 [winnings.group]
```

---

## 5. TONO DE VOZ

### Principios

- **Autoridad sin arrogancia.** Wgroup sabe más del proceso comercial del cliente que el cliente mismo. Lo demuestra con datos y situaciones concretas, no con afirmaciones genéricas.
- **Claridad sin simplismo.** Los conceptos complejos se explican con situaciones reconocibles, no con jerga técnica.
- **Directo al punto.** No hay introducción. No hay relleno. La primera frase ya dice algo que el CEO reconoce.
- **Desde el dolor del cliente, no desde el servicio.** El contenido empieza siempre en la situación del CEO, no en lo que hace Wgroup.

### El cliente que está leyendo

CEO o founder de SaaS B2B, 10-30 empleados, México o Colombia. Invierte en ads. Genera leads. No los convierte. Ya gastó en agencias. Tiene cinismo acumulado. Googlea lo que no le cierra.

---

## 6. FRASES QUE USAMOS

Estas frases son las que Wgroup usa y puede usar. Reflejan el tono, el nivel de especificidad y el tipo de situación desde la que se habla.

### Titulares de impacto (Instagram / web)

- "Tu proceso comercial funciona. Pero no escala."
- "Ya probaste con una agencia. Y no funcionó."
- "Operás por intuición. No por datos."
- "Pagaste por ese lead. Lo dejaste ir."
- "Tu embudo está mal armado. Por eso no convertís."
- "Lo que no sabés: cuántos leads entraron ayer por canal."
- "El lead llegó el sábado. El lunes ya eligió otro."
- "De cada 10 leads, 8 se pierden antes del primer contacto."
- "Antes de construir el sistema, identificamos las causas reales de lo que no convierte."
- "Sin eso, cualquier decisión de marketing es una suposición."

### Copy explicativo (subtítulos, cuerpo web)

- "Diagnosticamos tu comercial. Construimos la trazabilidad. Optimizamos la adquisición con los datos que el sistema genera."
- "El problema no son los leads. Es cómo los trata tu operación cuando llegan."
- "El 85% de tu inversión en ads se pierde antes de que alguien hable con ese prospecto."
- "Si el 80% de los leads no responde, duplicar el presupuesto solo duplica lo que se pierde."
- "El producto está listo. Lo que frena el crecimiento es que el proceso de ventas no escala con él."
- "Ningún humano puede responder en 60 segundos las 24 horas."
- "El cuello de botella no es el mercado. Es el proceso."

### Frases de posicionamiento / diferenciación

- "Diagnóstico primero. Sistema después. Adquisición con datos reales."
- "Un solo proceso. Tres pilares. En ese orden."
- "No construimos agentes. Diagnosticamos el comercial, construimos la trazabilidad y optimizamos la adquisición con los datos que el sistema genera."
- "Entendemos el negocio antes de construir cualquier cosa."
- "Las demás agencias construyen el sistema y después lo ajustan. Nosotros diagnosticamos el negocio y construimos el sistema correcto desde el principio."

### Métricas y datos que aparecen

- `15% → 35%` de tasa de contacto (Cloud Info, mes 1, mismo presupuesto de ads)
- `42 horas`: mediana de tiempo de respuesta B2B
- `7%`: empresas B2B que responden en menos de 5 minutos
- `27%`: leads que nunca son contactados
- `21x`: más probable calificar un lead si se responde en menos de 5 minutos vs. después de 24 horas
- `78%`: compradores B2B que cierran con el primer proveedor que responde
- `60 segundos`: SLA del agente IA de Wgroup
- `30 minutos`: duración de la discovery

---

## 7. FRASES QUE NUNCA USAMOS

### Palabras prohibidas

- Revolucionar / revolucionamos / revolución
- Potenciar / potenciamos
- Transformar / transformamos
- Infraestructura IA (usar "infraestructura comercial")
- Chatbot (usar "agente" o "agente IA" solo cuando es necesario)
- Innovador / innovación
- Disruptivo
- Ecosistema
- Sinergia
- De la mano
- Solución integral

### Patrones de copy prohibidos

- Empezar con "En el mundo actual de los negocios..."
- "Nuestro equipo de expertos..."
- "Con más de X años de experiencia..."
- Promesas de volumen de leads ("te conseguimos X leads por mes")
- Resultados sin fuente ("aumentamos tus ventas un 300%")
- Frases que cualquier otra agencia de automatización podría publicar
- Jerga de IA: "modelos de lenguaje", "LLM", "machine learning", "prompt engineering"
- Tuteo (siempre voseo en contenido de marca)
- Guiones largos ( — ) en cualquier contexto

### Estructuras de copy que no usamos

- Listas de características del servicio sin anclar en el dolor del cliente
- Titulares que hablan del servicio antes de hablar del problema
- CTAs vagos como "conocé más", "descubrí nuestras soluciones"
- Testimonios inventados o paráfrasis no atribuibles

---

## 8. CTA Y ACCIONES

### CTAs válidos

- "Agendar discovery →"
- "Ver cómo funciona ↓"
- "Coordinar Reunión"
- "Agendar diagnóstico"
- "Ver casos de éxito"

### CTAs prohibidos

- "Contactanos" (genérico)
- "Conocé más"
- "Empezá hoy"
- "Solicitá una demo" (no hacemos demos, hacemos discoveries)
- "Quiero saber más"

---

## 9. REGLAS DE PUNTUACIÓN Y FORMATO

- **Sin guiones largos ( — ).** Reemplazar por punto medio ( · ), coma, punto o punto y seguido.
- **Punto medio ( · )** como separador en tags y labels: `INFRAESTRUCTURA COMERCIAL · SOFTWARE B2B · LATAM`
- Frases cortas. Una idea por oración.
- Puntos al final de cada frase, incluso en titulares de impacto.
- Voseo rioplatense en todo contenido de marca: "convertís", "operás", "probaste", "dejaste ir".
- Copy para clientes Cloud Info (México): español neutro, sin voseo.
- El tiempo de la discovery es siempre **30 minutos**. No 25.

---

## 10. LO QUE EL DISEÑO NO HACE

- No usa cursor personalizado (fue eliminado como bug histórico · no reintroducir).
- No usa fondo blanco ni paleta clara.
- No muestra precios en ninguna página pública.
- No menciona al equipo por nombre en páginas públicas.
- No posiciona el agente IA como protagonista. El diagnóstico es el protagonista.
- No usa elementos `animate-pulse` decorativos sin función (generaron bugs históricos).
- No reproduce los mocks con números no validados: sin `68%`, sin `100 demos`, sin `75%`.
- No usa imágenes de stock de personas. El contenido visual es data, mocks, métricas y tipografía.
- No usa ilustraciones planas tipo "startup kit". El estilo es técnico, oscuro, denso en datos.

---

## 11. REFERENCIA DE MARCA EN REDES

| Canal                | Handle / URL                        | Estado          |
|----------------------|-------------------------------------|-----------------|
| Instagram            | @wgroup_agencia (ex @winningsgroup_)| Canal principal |
| Web                  | winnings.group                      | Producción      |
| LinkedIn empresa     | Wgroup / Winnings Group             | Secundario      |
| YouTube              | @WinningsGroup                      | Activo          |
| Footer web           | `winnings.group`                    | No `@winningsgroup_` |

---

Wgroup · DESIGN.md · Versión Junio 2026
Actualizar cuando cambie la paleta, tipografía, posicionamiento o reglas de copy.
Uso interno · No compartir con clientes ni externos.
