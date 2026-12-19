---
x-title: SEO en Baidu — búsqueda en chino, registro ICP y Baidu Search Resource Platform
x-desc: >-
  Baidu es el motor de búsqueda dominante en chino y concentra ~75 % del
  mercado de búsqueda en chino en 2026. Los sitios de China continental
  necesitan el registro ICP. La Baidu Search Resource Platform
  (ziyuan.baidu.com) sirve para enviar el sitemap y URL de forma manual.
x-sidebar: SEO en Baidu
x-keywords: baidu seo, baidu search resource platform, registro icp, baidu spider, baidu zhanzhang
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'SEO en Baidu'
      inLanguage: 'es'
      about: 'Optimización para el motor de búsqueda Baidu'
---

# SEO en Baidu — búsqueda en chino, registro ICP y Baidu Search Resource Platform

**Baidu** es el motor de búsqueda dominante en chino y concentra aproximadamente el **75 % del mercado de búsqueda en chino** en 2026. Para contenido en chino dirigido a China continental, Baidu es el motor por defecto: Google está bloqueado en su mayor parte.

Baidu tiene sus propios factores de posicionamiento, sus propios rastreadores (Baiduspider / Baiduspider-image), su propia herramienta para webmasters (Baidu Search Resource Platform, 百度搜索资源平台) y su propio ecosistema de productos (Baidu Tieba, Baike, Zhidao, Maps).

Este artículo cubre el SEO específico de Baidu: cómo optimizar para Baidu, los requisitos del registro ICP y en qué se diferencia Baidu de Google.

> **TL;DR.** SEO en Baidu = registro ICP + contenido en chino + Baidu Search Resource Platform + vínculos con los productos propios de Baidu. Indexa más despacio que Google; favorece los dominios antiguos; da mucho peso al title, la meta y la densidad de palabras clave; admite Schema.org JSON-LD.

## ¿Por qué Baidu?

- **~75 % del mercado de búsqueda en chino** (StatCounter, 2.º trimestre de 2026).
- **~50 %+ del tráfico de búsqueda de China continental** por volumen de consultas.
- **Motor de búsqueda por defecto en los navegadores en chino.**
- **Fuerte inversión en funciones de IA** — Baidu Ernie, AI Overviews en chino.

Si tu audiencia está en China continental o habla chino, Baidu es el objetivo principal. El público de Hong Kong, Taiwán y de la diáspora china también usa Baidu, pero ahí Google pesa más como segunda opción.

## Baidu frente a Google — qué cambia

El algoritmo de Baidu se parece al de Google en lo básico (calidad del contenido, backlinks, salud técnica), pero con énfasis distintos.

### En qué se diferencia Baidu de Google

- **Registro ICP obligatorio** para los sitios de China continental (si no, los resultados de búsqueda pueden restringirse o eliminarse).
- **El title y las meta keywords pesan más.** Baidu ha valorado históricamente la etiqueta `<meta name="keywords">` (que Google ignora).
- **Densidad de palabras clave** — Baidu pondera la repetición de palabras clave en el cuerpo más que Google.
- **Antigüedad del dominio** — Baidu favorece los dominios antiguos más que Google.
- **Enlaces de Tieba / Baike / Zhidao** — Baidu posiciona mejor sus propios productos en los resultados.
- **HTTPS** — obligatorio desde 2015.
- **Indexación lenta** — de 1 a 4 semanas para sitios nuevos frente a 1–7 días en Google.
- **Compatibilidad con móviles** — tiene sus propias reglas para móvil.

### En qué coincide Baidu con Google

- **Calidad del contenido + señales parecidas a E-E-A-T** (Baidu tiene su propia versión, a veces llamada "搜索结果质量").
- **Backlinks** — calidad y cantidad.
- **Datos estructurados** — Baidu admite Schema.org JSON-LD.
- **Móvil** — es imprescindible que el sitio sea compatible con móviles.
- **Velocidad de página** — incluido el framework MIP de Baidu (casi abandonado en 2026 y sustituido por las Accelerated Mobile Pages estándar).
- **Sitemap** — se aceptan sitemaps XML.

## Registro ICP (备案)

Para los servidores de China continental, China exige un **registro ICP** (备案, "bei'an") ante el Ministerio de Industria y Tecnologías de la Información (MIIT).

Sin registro ICP:

- Los proveedores de acceso a internet chinos pueden bloquear los sitios servidos desde servidores de China continental.
- Baidu puede suprimir en los resultados los sitios sin registrar.
- Apple exige el registro ICP para que los editores de apps no chinos puedan distribuir apps en China.

Cómo hacer el registro:

1. Aloja tu sitio en un servidor de China continental (Aliyun, Tencent Cloud, etc.).
2. Regístrate en el proveedor de alojamiento.
3. Envía el registro a través del portal del proveedor de alojamiento; él lo tramita ante el MIIT en tu nombre.
4. Espera de 7 a 20 días hasta la aprobación.
5. Añade el número ICP al pie de página de tu sitio (obligatorio).

Dos tipos:

- **ICP备案** (bei'an) — obligatorio para todos los sitios servidos desde China.
- **公安备案** (gongan bei'an) — obligatorio para sitios con contenido generado por los usuarios (foros, comentarios).

Para servidores en el extranjero (Hong Kong, Singapur, EE. UU.), el registro ICP **no** es obligatorio. Baidu seguirá indexando tu sitio, pero puede que tengas menos ventaja competitiva que los sitios alojados en China.

## Baidu Search Resource Platform

**[百度搜索资源平台](https://ziyuan.baidu.com/)** es la herramienta gratuita para webmasters de Baidu. Es el equivalente de Google Search Console + Bing Webmaster Tools.

### Configuración

1. Entra en [百度搜索资源平台](https://ziyuan.baidu.com/).
2. Inicia sesión con una cuenta de Baidu (百度账号).
3. Verifica tu sitio mediante:
   - **Archivo HTML** — `baidu_verify_*.html` en la raíz.
   - **Etiqueta meta** — `<meta name="baidu-site-verification" content="...">`.
   - **CNAME de DNS** — registro de verificación específico de Baidu.
4. Una vez verificado, los datos empiezan a recopilarse en un plazo de 24 a 72 horas.

### Flujo de trabajo diario / semanal

1. **数据监控** → consultas de búsqueda, páginas indexadas, errores de rastreo.
2. **链接提交** → enviar sitemap, envío manual de URL, envío por API.
3. **抓取诊断** → estado del rastreador, comprobación de robots.txt.
4. **搜索展现** → aspecto en las SERP, resultados enriquecidos.
5. **移动适配** → prueba de compatibilidad con móviles.
6. **百度站长工具** → análisis de backlinks, análisis de palabras clave.

## Enviar URL a Baidu

Baidu ofrece cuatro formas de enviar URL:

### 1. Envío del sitemap

El mismo formato de sitemap XML que en Google / Bing. Envíalo con la herramienta de sitemaps de la Baidu Search Resource Platform.

### 2. Envío manual

En la Search Resource Platform, pega una sola URL o hasta 20 URL. Úsalo con moderación, para contenido nuevo importante.

### 3. Envío por API

```sh
curl -X POST "https://ziyuan.baidu.com/linksubmit/jsonandsubmit" \
  -d 'site=example.com&token=YOUR_TOKEN&type=original' \
  -F "urls[]=https://example.com/new-page-1" \
  -F "urls[]=https://example.com/new-page-2"
```

Límites: 1000 URL por envío; 10 envíos al día por sitio.

### 4. Envío automático (fragmento de JS)

Baidu ofrece un fragmento de JavaScript que se incrusta en tu página y envía las URL a Baidu a medida que los usuarios las visitan.

```html
<script>
(function(){
    var bp = document.createElement('script');
    bp.src = '//push.zhanzhang.baidu.com/push.js';
    var s = document.getElementsByTagName("script")[0];
    s.parentNode.insertBefore(bp, s);
})();
</script>
```

Es el mecanismo de «envío automático» más sencillo para Baidu: cada visita a una página envía la URL a la cola de Baidu.

## Factores de posicionamiento específicos de Baidu

### Contenido

- **Title** — la señal on-page más ponderada. Incluye la palabra clave principal.
- **Meta description** — Baidu la tiene en cuenta (Google no la usa para posicionar).
- **Meta keywords** — Baidu las lee (Google las ignora).
- **H1 / H2 / H3** — la estructura importa.
- **Densidad de palabras clave** — el 2–3 % es el punto óptimo histórico (Google lo ignora).
- **Contenido original** — Baidu penaliza el contenido copiado (scraping) o agregado.
- **Presencia en Baidu Tieba / Baike / Zhidao** — tener páginas relevantes en los productos de Baidu puede impulsar tu sitio de forma indirecta.

### Técnico

- **Registro ICP** — para China continental.
- **HTTPS** — obligatorio.
- **Compatible con móviles** — obligatorio.
- **Velocidad de página** — el framework MIP (mobile instant page) de Baidu está casi abandonado en 2026.
- **Datos estructurados** — Baidu admite Schema.org JSON-LD; también admite sus propios esquemas específicos (Baidu Tongyong, 百度通用).
- **Sitemap** — envíalo a través de la Search Resource Platform.

### Off-page

- **Backlinks** — calidad y cantidad. Baidu da más peso a los backlinks de dominios chinos (`.cn`, `.com.cn`, `.com`) que a los de dominios extranjeros.
- **Texto ancla** — Baidu pondera el texto ancla de concordancia exacta más que Google.
- **Antigüedad del dominio** — los dominios chinos más antiguos posicionan mejor.

## Funciones de IA de Baidu

En 2026, Baidu ofrece:

- **AI 摘要** — el equivalente de AI Overview para consultas en chino.
- **Baidu Ernie** — el LLM en el que se apoya Baidu.
- **AI Search** — interfaz de consulta basada en chat.

Mismo patrón que con Google / DuckDuckGo: cita fuentes de calidad; gana el contenido largo en chino de primera mano.

## Errores habituales de SEO en Baidu

- **Sin registro ICP** — los sitios alojados fuera de China no lo necesitan, pero los sitios alojados en China continental sin ICP salen perjudicados.
- **Contenido solo en inglés dirigido a China** — Baidu posiciona mejor el contenido en chino. Traduce al chino simplificado y usa palabras clave en chino simplificado.
- **Relleno de palabras clave en el title** — `<title>SEO|SEM|PPC|...
  </title>` se penaliza.
- **Texto oculto** — el mismo color de fondo y de texto se penaliza.
- **Compra de enlaces** — Baidu puede suprimir el sitio.
- **Sitemap sin enviar** — sin sitemap, el rastreador de Baidu puede pasar por alto páginas.
- **Sin presencia en Tieba / Baike / Zhidao** — tener presencia en los productos propios de Baidu ayuda de forma indirecta.

## Lista rápida de comprobación de Baidu

Una lista de 1 hora para sitios del mercado chino:

- [ ] Registro ICP obtenido (servidores de China continental).
- [ ] Número ICP visible en el pie de página.
- [ ] Cuenta de Baidu Search Resource Platform creada.
- [ ] Sitio verificado mediante HTML / meta / DNS.
- [ ] Sitemap XML enviado.
- [ ] Fragmento JS de envío automático instalado.
- [ ] Todos los title + meta description en chino simplificado.
- [ ] HTTPS forzado.
- [ ] La prueba de compatibilidad con móviles se supera.
- [ ] Datos estructurados implementados (JSON-LD o específicos de Baidu).
- [ ] 3+ backlinks de dominios chinos `.cn` / `.com.cn`.

## Baidu frente a Google — de un vistazo

| Dimensión | Baidu | Google |
| --- | --- | --- |
| Idioma | Chino (simplificado) principal | Global |
| Registro ICP | Obligatorio (China continental) | Ninguno |
| Meta keywords | Se tienen en cuenta | Se ignoran |
| Densidad de palabras clave | Se tiene en cuenta | Se ignora |
| Antigüedad del dominio | Se tiene en cuenta | Poco peso |
| Tieba / Baike | Productos propios muy bien posicionados | N/A |
| Sitemap | ✅ | ✅ |
| Datos estructurados | Schema.org + específicos de Baidu | Schema.org |
| Velocidad de indexación | 1–4 semanas (lenta) | 1–7 días |
| Funciones de IA | AI 摘要 + Ernie | AI Overviews + Gemini |
| Cuota de mercado (2.º trim. 2026) | ~75 % en chino | ~91 % global |

## Siguientes pasos

Los primos de Baidu en el ámbito chino son [Shenma](https://x-cmd.com/seo/shenma) y [Sogou](https://x-cmd.com/seo/sogou).

## Fuentes y recursos oficiales

- **[Baidu Search Resource Platform](https://ziyuan.baidu.com/)**
- **[Baidu Tieba](https://tieba.baidu.com/)**
- **[Baidu Baike](https://baike.baidu.com/)**
- **[Baidu Zhidao](https://zhidao.baidu.com/)**
- **[Baidu Maps](https://map.baidu.com/)**
- **[Información sobre el registro ICP (Aliyun)](https://help.aliyun.com/knowledge_detail/31745.html)**
- **[Baidu Search Help (zh)](https://help.baidu.com/question?prod_en=zhidao)**
