---
x-title: Fundamentos de SEO — qué es y cómo indexar sitios pequeños
x-desc: >-
  Una introducción práctica al SEO: qué buscan los motores de búsqueda, el
  proceso de rastreo, indexación y posicionamiento, y cómo lograr que un sitio
  pequeño se indexe rápido con sitemaps, robots.txt, datos estructurados y
  backlinks.
x-sidebar: Fundamentos de SEO
x-keywords: seo, optimización para motores de búsqueda, rastreo, indexación, posicionamiento, sitemap, robots.txt, backlinks
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Fundamentos de SEO — qué es y cómo indexar sitios pequeños'
      inLanguage: 'es'
      about: 'Fundamentos de SEO para sitios pequeños'
---

# Fundamentos de SEO — qué es y cómo indexar sitios pequeños

El **SEO (Search Engine Optimization, optimización para motores de búsqueda)** es la práctica de lograr que las páginas web se puedan descubrir, rastrear e indexar, y que compitan bien en los resultados de búsqueda. En un sitio pequeño, lo habitual es centrarse primero en los tres primeros puntos —asegurarse de que los motores de búsqueda puedan **encontrar, leer y confiar** en la página— antes de preocuparse por el puesto n.º 1 en palabras clave muy disputadas.

Esta página es el primer artículo de la biblioteca de SEO y cubre los fundamentos. La guía específica de cada motor está en los artículos siguientes (Google, Bing, Yahoo, DuckDuckGo, Baidu, Shenma).

> **Resumen.** SEO = **Rastrear → Indexar → Posicionar**. Para que te indexen: envía un sitemap, escribe un `robots.txt` sensato, usa datos estructurados (JSON-LD / Schema.org), consigue unos pocos backlinks de calidad y espera. Con eso, los sitios pequeños suelen indexarse en unos días o semanas.

## ¿Qué es el SEO?

El SEO consiste en mejorar la visibilidad de una página en los resultados orgánicos (no pagados). Tiene tres etapas:

1. **Rastreo.** El rastreador de un motor de búsqueda (Googlebot, Bingbot, Baiduspider, …) descarga la página.
2. **Indexación.** El rastreador procesa la página y la guarda en el índice del motor, organizado en torno a entidades y consultas.
3. **Posicionamiento.** Cuando un usuario busca, el motor ordena las páginas indexadas por relevancia + autoridad + frescura + … y muestra los mejores resultados.

El SEO consiste en influir en cada etapa. Rastreo: que la página sea accesible y rápida. Indexación: que la página se pueda analizar, tenga datos estructurados y esté enlazada internamente. Posicionamiento: construir autoridad con backlinks, calidad de contenido y señales E-E-A-T.

## Cómo funcionan los motores de búsqueda — el proceso

```mermaid
flowchart LR
  A[Páginas web<br/>+ sitemap] --> B[Rastreo<br/>Googlebot / Bingbot / Baiduspider]
  B --> C[Análisis<br/>HTML, CSS, JS, datos estructurados]
  C --> D[Indexación<br/>organizada por entidad / consulta]
  D --> E[Consulta<br/>búsqueda del usuario]
  E --> F[Posicionamiento<br/>relevancia + autoridad + frescura]
  F --> G[SERP<br/>página de resultados]
```

Cinco etapas. El SEO actúa sobre cada una:

| Etapa | Qué ocurre | Palanca de SEO |
| --- | --- | --- |
| **Rastreo** | El rastreador descarga la página. | `robots.txt` lo permite, el servidor es rápido, sin enlaces rotos. |
| **Análisis** | Se analizan HTML / CSS / JS / imágenes. | Marcado limpio, carga diferida de imágenes, renderizado en el servidor para JS. |
| **Indexación** | La página se guarda en el índice. | Datos estructurados (JSON-LD / Schema.org), metaetiquetas, sitemap. |
| **Posicionamiento** | La consulta se compara con el índice; el algoritmo puntúa las páginas. | Calidad del contenido, backlinks, E-E-A-T, Core Web Vitals. |
| **SERVIR** | Se muestran los mejores resultados al usuario. | Etiqueta title, meta description, elegibilidad para resultados enriquecidos. |

## Cómo indexar rápido un sitio pequeño

El problema de SEO más común en sitios pequeños es «mi página nueva no aparece en Google». Esta es la lista de comprobación.

### 1. Enviar un sitemap

Un **sitemap** es un archivo XML que enumera todas las URL que quieres indexar. La mayoría de los motores de búsqueda aceptan sitemaps a través de sus herramientas para webmasters.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2026-09-22</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://example.com/about</loc>
    <lastmod>2026-09-20</lastmod>
  </url>
</urlset>
```

Dónde enviarlo:

- **Google:** [Search Console](https://search.google.com/search-console) → Sitemaps.
- **Bing:** [Webmaster Tools](https://www.bing.com/webmasters) → Sitemaps.
- **Baidu:** [搜索资源平台](https://ziyuan.baidu.com/) → envío de sitemap.

### 3. Usar un `robots.txt` sensato

El `robots.txt` está en la raíz de tu dominio. Indica a los rastreadores qué pueden descargar.

```txt
# Allow everything by default
User-agent: *
Allow: /

# Block the admin panel
Disallow: /admin/

# Sitemap location
Sitemap: https://example.com/sitemap.xml
```

Errores comunes:

- **Bloquear CSS / JS.** Los motores de búsqueda los necesitan para renderizar la página; bloquearlos perjudica el posicionamiento.
- **Bloquear todo el sitio.** Es un error de tipeo fácil de cometer.
- **No declarar el sitemap.** Añade la línea `Sitemap:`.

### 4. Usar datos estructurados (JSON-LD / Schema.org)

Los datos estructurados ayudan a los motores de búsqueda a entender la página. La mayoría los usa para habilitar resultados enriquecidos (acordeón de FAQ, tarjeta de artículo, tarjeta de producto).

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "SEO Basics — What It Is and How Small Sites Get Indexed",
  "author": {
    "@type": "Organization",
    "name": "x-cmd"
  },
  "datePublished": "2026-09-22",
  "dateModified": "2026-09-22",
  "publisher": {
    "@type": "Organization",
    "name": "x-cmd"
  }
}
</script>
```

Tipos comunes:

| Tipo | Uso |
| --- | --- |
| `Article` | Entrada de blog, noticia, artículo editorial. |
| `Product` | Página de producto de una tienda en línea. |
| `FAQPage` | Preguntas frecuentes con varias preguntas y respuestas. |
| `HowTo` | Instrucciones paso a paso. |
| `Organization` | Página de inicio de una empresa o proyecto. |
| `BreadcrumbList` | Navegación de migas de pan. |
| `WebSite` + `SearchAction` | Cuadro de búsqueda del sitio en las SERP. |

### 5. Conseguir backlinks

Los backlinks son enlaces de otros sitios hacia el tuyo. Son la señal de posicionamiento externa n.º 1 para Google y Bing.

Para sitios pequeños:

- **Enviar a directorios.** Hacker News, Product Hunt, GitHub trending, el subreddit pertinente, directorios de nicho.
- **Artículos como invitado.** Escribe para otros blogs de tu nicho con un enlace de vuelta.
- **Investigación original.** Publica datos o análisis que otros citen.
- **Prensa / menciones.** Anuncia lanzamientos; responde a las consultas de periodistas en HARO / Qwoted.

Evita:

- **Granjas de enlaces.** Google las penaliza.
- **Enlaces de pago.** Las directrices de Google los prohíben; pueden acarrear una acción manual.

### 6. Esperar y revisar la cobertura

Tras enviar un sitemap, calcula lo siguiente:

- **Google:** de 1 a 7 días en sitios pequeños. Más rápido si la página tiene enlaces internos y externos.
- **Bing:** en muchos casos más rápido que Google (de horas a días).
- **Baidu:** el más lento; de 1 a 4 semanas en sitios nuevos. Además, para ciertos tipos de contenido Baidu exige una ICP备案 (registro chino).

Revisa la cobertura en la herramienta para webmasters de cada motor. Consulta los artículos de cada motor para ver la URL exacta.

## Factores de posicionamiento — lo que de verdad importa

Una lista para 2026 (centrada en Google; Bing y Baidu tienen factores parecidos, pero no idénticos):

### Contenido

- **Calidad + originalidad.** El contenido extenso y original gana.
- **E-E-A-T.** Experience, Expertise, Authoritativeness, Trustworthiness (experiencia, pericia, autoridad, fiabilidad). Es especialmente importante en temas YMYL (Your Money or Your Life).
- **Frescura.** Lo más reciente es mejor en consultas sensibles al tiempo.
- **Coincidencia con la intención de búsqueda.** ¿La página responde a la consulta?

### Técnico

- **Core Web Vitals.** LCP (Largest Contentful Paint), INP (Interaction to Next Paint), CLS (Cumulative Layout Shift). Para competir hay que tener todos en «Bueno».
- **Compatible con móviles.** Indexación mobile-first desde 2018.
- **HTTPS.** Obligatorio desde 2014.
- **Datos estructurados.** Ayudan a obtener resultados enriquecidos.

### Fuera de la página

- **Backlinks.** El factor externo n.º 1.
- **Menciones de marca.** Cuentan incluso las menciones sin enlace.
- **Autoridad de dominio.** Se acumula a lo largo de los años.

### Señales de usuario

- **CTR desde las SERP.** Importan el title y la meta description.
- **Tiempo de permanencia.** Si los usuarios vuelven enseguida a las SERP (pogo-sticking), la página se posiciona peor.
- **Tasa de rebote.** Una señal similar.

## Errores de SEO comunes en sitios pequeños

- **Sin enlazado interno.** Las páginas no se referencian entre sí; los rastreadores no las encuentran.
- **Renderizado solo con JavaScript.** Los rastreadores ven una página vacía. Usa renderizado en el servidor o prerrenderizado.
- **Páginas lentas.** Los Core Web Vitals importan; un LCP > 2,5 s pierde.
- **Contenido duplicado.** Varias URL sirven el mismo contenido. Usa etiquetas canonical.
- **Contenido escaso.** Una página con < 300 palabras rara vez se posiciona.
- **Comprar enlaces.** Arriesgado; puede acarrear una acción manual.
- **Relleno de palabras clave.** Oculta el contenido real; se penaliza.
- **Olvidarse del móvil.** La indexación mobile-first es real.
- **Sin datos estructurados.** Se pierden los resultados enriquecidos.
- **Indexación lenta.** Enviaste un sitemap, pero no notificaste a IndexNow / Bing.

## Herramientas que todo sitio pequeño necesita

| Herramienta | Para qué sirve | Coste |
| --- | --- | --- |
| **Google Search Console** | Estado de indexación, consultas, acciones manuales. | Gratis |
| **Bing Webmaster Tools** | Lo mismo, para Bing. | Gratis |
| **Baidu Search Resource Platform** | Lo mismo, para Baidu. | Gratis |
| **IndexNow** | Envío instantáneo de URL a Bing, Yandex, Seznam y otros. | Gratis |
| **Lighthouse** | Core Web Vitals + auditoría de accesibilidad. | Gratis, en Chrome |
| **PageSpeed Insights** | Lighthouse en la nube. | Gratis |
| **Ahrefs / Semrush / Moz** | Investigación de backlinks y palabras clave. | De pago |
| **Screaming Frog** | Rastrea tu sitio; encuentra enlaces rotos, etc. | Freemium |
| **schema.org validator** | Valida los datos estructurados. | Gratis |

## Lista rápida — primera indexación

Una lista de 30 minutos para indexar un sitio recién creado:

- [ ] El dominio está registrado y el DNS resuelve.
- [ ] El sitio se sirve por HTTPS.
- [ ] El `robots.txt` está en la raíz y no bloquea el sitio.
- [ ] Un `sitemap.xml` enumera todas las páginas importantes.
- [ ] Cada página tiene un `<title>` y un `<meta name="description">` únicos.
- [ ] Al menos un bloque de datos estructurados en la página de inicio.
- [ ] Google Search Console: verifica el dominio y envía el sitemap.
- [ ] Bing Webmaster Tools: verifica y envía el sitemap.
- [ ] Baidu Search Resource Platform: verifica y envía el sitemap.
- [ ] IndexNow: envía las URL (indexación instantánea en Bing / Yandex / Seznam).
- [ ] Lighthouse: LCP < 2,5 s, INP < 200 ms, CLS < 0,1.

## Siguientes pasos

La búsqueda es solo una palanca. La parte de métricas de la «autoridad» se trata en [DA / DR — Moz vs Ahrefs](https://x-cmd.com/seo/da), [Google SEO + Search Console](https://x-cmd.com/seo/google-seo), [Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow), [Yahoo Search](https://x-cmd.com/seo/yahoo), [DuckDuckGo](https://x-cmd.com/seo/duckduckgo), [Yandex](https://x-cmd.com/seo/yandex), [Baidu](https://x-cmd.com/seo/baidu), [Shenma](https://x-cmd.com/seo/shenma) y [Sogou](https://x-cmd.com/seo/sogou).

## Fuentes y recursos oficiales

- **[Google Search Central](https://developers.google.com/search)**
- **[Bing Webmaster Tools](https://www.bing.com/webmasters)**
- **[IndexNow](https://www.indexnow.org/)**
- **[Schema.org](https://schema.org/)**
- **[Webmasters Stack Exchange](https://webmasters.stackexchange.com/)**
- **[MDN — `robots.txt`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Robots-Tag)**
