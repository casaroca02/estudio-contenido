# Plan SEO de cocinaslaflora.com (vivo)

Lo lee el **Agente SEO** cada semana, junto con `../GUIA.md` (reglas de marca). Carlos aprobó el 5 nov 2026 que el agente edite y publique la web de forma automática.

## Meta
Ser el primer resultado en Google (orgánico y Google Maps) en Cali para las búsquedas de arriendo de cocinas.

## Palabras clave (prioridad)
| # | Búsqueda | Página destino |
|---|---|---|
| 1 | alquiler de cocinas Cali / arriendo cocina Cali | / |
| 2 | cocina oculta Cali / cocinas ocultas Cali | / |
| 3 | dark kitchen Cali / ghost kitchen Cali | /dark-kitchen-cali/ |
| 4 | cocina industrial en arriendo Cali | /cocina-industrial-arriendo-cali/ |
| 5 | local para comida a domicilio Cali / cocina para domicilios Cali | /cocina-para-domicilios-cali/ |
| 6 | cuánto cuesta arrendar una cocina en Cali | /cuanto-cuesta-arrendar-una-cocina-cali/ |
| 7 | qué es una cocina oculta | /que-es-una-cocina-oculta/ |
| 8 | cocina para emprender comida Cali / cocina para postres Cali / cocina para catering Cali | una página por nicho |
| 9 | cocina en arriendo Chipichape / norte de Cali / La Flora | / y /ubicacion-norte-de-cali/ |

## Reglas que no se rompen
- **El objetivo es posicionamiento, no rediseño (Carlos, 5 nov 2026).** Prohibido cambiar el diseño de la web: colores, tipografías, estructura, secciones, orden, animaciones, videos e imágenes de la página principal quedan como están. Solo se permite: páginas nuevas aparte con el mismo diseño, metadatos (título, descripción, schema, sitemap, robots), velocidad sin cambio visible, textos con datos equivocados o prohibidos, y un enlace de texto en el pie o en las preguntas hacia las páginas nuevas. Cualquier cambio visible en la página principal se propone a Carlos y espera su aprobación.
- Solo datos oficiales (GUIA.md sección 2): desde $1.300.000/mes solo el espacio, servicios ~$350.000, contrato desde 6 meses, 3 modalidades, 100 % privada, «2 o más puntos de gas: nos ajustamos a tu necesidad». Nunca «sin depósito». Nunca inventar cifras, clientes ni testimonios.
- No mostrar a los clientes actuales (Turk House, Caramela, El Chingón) en la web.
- Dirección exacta: solo en el Perfil de Empresa de Google, salvo que Carlos autorice ponerla en la web (pendiente).
- Solo fotos de cocinas industriales (las reales primero). Nunca cocinas de casa.
- Cada página nueva: título único (≤ 60 caracteres), meta descripción (≤ 155), un H1, texto útil de 600–1.000 palabras con preguntas reales, enlace al inicio y botón de WhatsApp, FAQ con schema FAQPage, misma cabecera y pie de la web, y entrada en `sitemap.xml`.
- Un cambio grande por semana como máximo; nunca romper la página principal. Antes de publicar, revisar con Playwright que la página carga y se ve bien en móvil.

## Backlog (el agente toma el primero pendiente)
- [x] 5 nov: corregir «2 puntos de gas» y quitar la foto de cocina de casa.
- [x] 11 nov: crear /que-es-una-cocina-oculta/ (explica el término: mucha gente en Cali no lo entiende).
- [x] 18 nov: crear /cuanto-cuesta-arrendar-una-cocina-cali/ (precio, servicios, comparación con un local de referencia $5,3 M).
- [x] 25 nov: crear /cocina-para-domicilios-cali/.
- [x] 2 dic: crear /dark-kitchen-cali/ (enlace desde las preguntas de la principal; el pie ya no admite más enlaces en escritorio).
- [x] 9 dic: crear /cocina-industrial-arriendo-cali/ (enlace desde las preguntas de la principal).
- [x] 16 dic: crear /cocina-para-postres-cali/ (enlace desde las preguntas de la principal).
- [x] 23 dic: crear /cocina-para-almuerzos-cali/ (enlace desde las preguntas de la principal).
- [x] 30 dic: crear /cocina-para-catering-cali/ (enlace desde las preguntas de la principal).
- [ ] Páginas por nicho que faltan (una por semana): marcas virtuales.
- [ ] Mejorar el schema LocalBusiness (geo, horario 8:00–22:00, areaServed Cali y Yumbo) cuando Carlos autorice la dirección.
- [ ] Optimizar peso de videos e imágenes (Core Web Vitals).
- [ ] Acortar el título (hoy 74 caracteres, máx. 60) y la meta descripción (hoy 210, máx. 155) de la página principal. Es solo metadato, sin cambio visible.

## Pendientes de Carlos
- 2 dic: el pie de la principal ya no admite más enlaces en escritorio (con uno más se aplasta el logo). Propuesta para aprobar: pasar los enlaces de las guías a una segunda fila del pie («Guías: …»). Mientras tanto, las páginas nuevas se enlazan desde las preguntas.
- [x] 5 nov: Cloudflare Pages conectado al repositorio (proyecto cocinaslaflora-web, carpeta `web/`); dominio cocinaslaflora.com y www movidos al proyecto nuevo.
- **Prioridad (16 dic):** 3 de las 6 páginas publicadas antes del 16 dic no salen en la búsqueda site:. Hay que confirmar en Search Console si están indexadas y pedir la indexación.
- **Nuevo (23 dic):** www.cocinaslaflora.com responde 200 en vez de redirigir a cocinaslaflora.com, y Google ya muestra páginas con www. El canonical apunta bien al dominio sin www, pero conviene una regla de redirección 301 en Cloudflare (Reglas → Redirect Rules: www.cocinaslaflora.com/* → https://cocinaslaflora.com/${1}). No se puede hacer desde el repositorio.
- Google Search Console: verificar el dominio (Cloudflare lo hace con un clic) y enviar el sitemap.
- Pasar los códigos de Google Analytics 4 y del Pixel de Meta.
