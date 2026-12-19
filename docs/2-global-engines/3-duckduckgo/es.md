---
x-title: DuckDuckGo — Buscador centrado en la privacidad, basado en Bing, con DuckAssist y AI Chat
x-desc: >-
  DuckDuckGo es el buscador centrado en la privacidad, con cerca del 0,7 %
  del mercado mundial en 2026. Sus resultados proceden sobre todo de Bing,
  además de un rastreador propio para algunos verticales (Apple Maps,
  Wikipedia). Cómo optimizar para DuckDuckGo.
x-sidebar: SEO para DuckDuckGo
x-keywords: duckduckgo, seo duckduckgo, ddg, búsqueda privada, duckassist, ai chat
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'SEO para DuckDuckGo'
      inLanguage: 'es'
      about: 'Optimización para el buscador DuckDuckGo'
---

# DuckDuckGo — Buscador centrado en la privacidad, basado en Bing, con DuckAssist y AI Chat

**DuckDuckGo (DDG)** es el buscador centrado en la privacidad que fundó Gabriel Weinberg en 2008. En 2026 tiene aproximadamente el **0,7 % del mercado mundial de búsqueda**: poco, pero con una influencia desproporcionada entre los usuarios preocupados por la privacidad, los usuarios de Linux y código abierto, y los desarrolladores.

DuckDuckGo **se apoya sobre todo en el índice de Bing** (más de 100 fuentes en total, entre ellas Bing, Yahoo, Apple Maps, Wolfram Alpha y Wikipedia para las respuestas instantáneas). También tiene un rastreador propio (DuckDuckBot) para algunos verticales y sus propias funciones de IA (DuckAssist, AI Chat).

> **Resumen.** SEO para DuckDuckGo = SEO para Bing. Posiciona el mismo contenido. Lo que cambia son los extras: no se filtra la cabecera `referer`, las respuestas de IA citan fuentes y los navegadores centrados en la privacidad incluyen DDG como buscador predeterminado. No tiene herramienta propia para webmasters: usa Bing Webmaster Tools.

## ¿Por qué DuckDuckGo?

- **~0,7 % del mercado mundial de búsqueda** (StatCounter, T2 2026).
- **Más cuota en mercados sensibles a la privacidad** (Alemania, Países Bajos, segmentos de privacidad en EE. UU.).
- **Buscador predeterminado en muchos navegadores:**
  - **Tor Browser** — predeterminado.
  - **Brave Browser** — predeterminado en ventanas privadas.
  - **Vivaldi** — se puede elegir como predeterminado.
  - **DuckDuckGo Privacy Essentials** — extensión de navegador.
- **Menor tasa de rebote** — los usuarios preocupados por la privacidad hacen clic con más criterio.
- **Funciones de IA** — DuckAssist (equivalente a AI Overviews), AI Chat.

## Cómo funciona DuckDuckGo

DuckDuckGo agrega resultados de **más de 100 verticales**:

- **Web** — principalmente el índice de Bing.
- **Imágenes** — Bing y algunas fuentes directas.
- **Vídeos** — Bing.
- **Noticias** — Bing News y fuentes seleccionadas.
- **Mapas** — Apple Maps (acuerdo propio de DuckDuckGo).
- **Respuestas instantáneas (Instant Answers)** — Wikipedia, Wolfram Alpha, Wikidata.
- **IA** — DuckAssist + AI Chat.

DuckDuckGo usa su propio rastreador, **DuckDuckBot**, para algunos verticales (sobre todo Wikipedia y conjuntos de datos abiertos). Para la búsqueda web general, los resultados provienen de Bing.

### El enfoque de privacidad

- **Sin cabecera `referer`.** Cuando un usuario hace clic en un resultado, el sitio de destino ve una redirección de DuckDuckGo sin la consulta de búsqueda.
- **No guarda el historial de búsqueda.** DDG no registra las consultas.
- **Sin datos personales.** Sin cookies y sin registrar la dirección IP.
- **Sin burbuja de filtros.** Todos ven los mismos resultados para la misma consulta (a diferencia de Google, que personaliza).
- **Principio de una página por visita.** Una consulta = una carga de página; no hay scroll infinito.

Implicaciones para el SEO:

- **Es más difícil medir el CTR desde DuckDuckGo.** El `referer` no incluye la consulta; verás el tráfico de DuckDuckGo como «búsqueda», pero sin la palabra clave.
- **Sin sesgo de personalización.** El ranking depende de la consulta, no del historial del usuario: es más cercano a un ranking «neutral».
- **Las citas en la IA importan.** DuckAssist cita fuentes de forma similar a los AI Overviews de Google.

## Cómo optimizar para DuckDuckGo

### La regla del 95 %

La búsqueda web de DuckDuckGo usa el índice de Bing. El ranking es compartido.

Optimiza para Bing (consulta `bing-indexnow.en.md`) y posicionarás en DuckDuckGo. Misma calidad de contenido y señales tipo E-E-A-T, mismos backlinks, misma salud técnica, mismos datos estructurados.

### El 5 % específico de DuckDuckGo

Lo que cambia:

- **Presencia en Wikipedia.** Si tu tema tiene un artículo en Wikipedia, es más probable que DDG lo muestre mediante respuestas instantáneas.
- **Sitios de código abierto y respetuosos con la privacidad.** El público de DDG está concienciado con la privacidad; el contenido que la respeta (herramientas de código abierto, informes de transparencia, políticas de datos claras) obtiene un pequeño impulso de interacción.
- **Citas de DuckAssist.** Igual que los AI Overviews de Google, DuckAssist cita fuentes. Gana el contenido extenso y de primera mano.
- **Apple Maps** — para el SEO local en DuckDuckGo Maps hay que optimizar para Apple Maps (Apple Business Connect) en lugar de para el Perfil de Empresa de Google.
- **Rastreador DuckDuckBot** — de alcance reducido; sobre todo para Wikipedia y conjuntos de datos abiertos. No esperes que DDG rastree tu sitio de forma independiente de Bing.

### Funciones de IA

Las funciones de IA de DuckDuckGo:

- **DuckAssist** — resumen de respuesta generado por IA en la parte superior de los resultados, con fuentes citadas.
- **AI Chat** — interfaz de chat que permite hacer preguntas de seguimiento. Funciona con modelos de OpenAI, Anthropic, Mistral y otros.
- **Respeta la privacidad** — DDG afirma que las consultas de IA no se usan para entrenar modelos.

Las citas funcionan como en los AI Overviews de Google: se citan fuentes de alta calidad y gana el contenido extenso y de primera mano.

## Medir el tráfico de DuckDuckGo

DuckDuckGo es difícil de identificar en analítica:

- **Sin palabra clave en el `referer`** — verás el tráfico de DuckDuckGo como «búsqueda», pero sin la cadena de la palabra clave.
- **Sin user agent distintivo** — el user agent de DuckDuckGo es simplemente el del navegador (Chrome en macOS, Firefox, etc.).
- **Redirección HTTPS** — los clics pasan por `duckduckgo.com/l/` y después redirigen al destino.

Para estimar el tráfico de DuckDuckGo:

1. **Analítica por fuente/medio.** Busca sesiones con `Source = duckduckgo.com` (si tu herramienta de analítica lo registra).
2. **Logs del servidor.** Compara las IP / user agents entrantes con las IP conocidas del rastreador de DDG.
3. **Preguntar directamente a los usuarios.** Una encuesta: «¿cómo nos encontraste?».

En la práctica, el tráfico de DuckDuckGo es pequeño pero de alta calidad.

## La relación de DuckDuckGo con Bing

- **2014** — DuckDuckGo pasa a usar públicamente el índice de Bing para sus resultados web.
- **2016** — Acuerdo con Apple Maps para DuckDuckGo Maps.
- **2018** — Se lanza la extensión de navegador DuckDuckGo Privacy Essentials.
- **2022** — DuckAssist, disponibilidad general.

DDG no tiene una alianza con Bing; paga por los datos de Bing.

## Los rastreadores de DuckDuckGo

El rastreador de DuckDuckGo es **DuckDuckBot**. Se ejecuta sobre todo para:

- Actualizaciones de Wikipedia.
- Fuentes de datos abiertas (OpenStreetMap, Wikidata).
- Cierta validación de enlaces.

User agent:

```
Mozilla/5.0 (compatible; DuckDuckBot-Https/1.1; https://duckduckgo.com/duckduckbot.html)
```

Permítelo en `robots.txt`:

```txt
User-agent: DuckDuckBot
Allow: /
```

La mayoría de los resultados web de DuckDuckGo llegan por el rastreo de Bingbot, no por el de DuckDuckBot.

## Prácticas de SEO que respetan la privacidad

Si tu audiencia coincide con la de DuckDuckGo, conviene que tu sitio también respete la privacidad:

- **Política de privacidad** — clara y completa.
- **Banner de consentimiento de cookies** — conforme al RGPD / CCPA.
- **Sin rastreo** — nada de Google Analytics sin consentimiento, ni Facebook Pixel, ni rastreadores de terceros.
- **HTTPS** — imprescindible.
- **Sin recolección de correos** — los correos visibles pueden ser extraídos por bots.
- **Prácticas de datos transparentes** — qué datos recopilas, por qué y durante cuánto tiempo los conservas.

Esto no mejora directamente el ranking en DuckDuckGo, pero aumenta la interacción de los usuarios preocupados por la privacidad, lo que ayuda de forma indirecta.

## Lista de comprobación rápida para DuckDuckGo

- [ ] Optimiza para Bing (BWT + IndexNow + factores de ranking de Bing). La búsqueda web de DDG lo sigue.
- [ ] Permite DuckDuckBot en `robots.txt`.
- [ ] Si tienes presencia en Wikipedia, revísala.
- [ ] Para DuckDuckGo Maps (móvil), optimiza para Apple Maps / Apple Business Connect.
- [ ] Respeta la privacidad (HTTPS, política de privacidad clara, sin rastreo invasivo).

## DuckDuckGo vs. Bing vs. Google: de un vistazo

| Dimensión | DuckDuckGo | Bing | Google |
| --- | --- | --- | --- |
| Índice | Bing + más de 100 fuentes | Bing | Google |
| Rastreador | DuckDuckBot (pequeño) | Bingbot | Googlebot |
| Privacidad | Prioridad máxima | Estándar | Estándar |
| Funciones de IA | DuckAssist + AI Chat | Copilot | AI Overviews |
| Mapas | Apple Maps | Bing Maps | Google Maps |
| Herramienta para webmasters | Ninguna | Bing Webmaster Tools | Google Search Console |
| Compatibilidad con IndexNow | ✅ (vía Bing) | ✅ | ❌ |
| Cuota de mercado (T2 2026) | ~0,7 % | ~3,5 % | ~91 % |

## Siguientes pasos

DuckDuckGo obtiene sus resultados de Bing y de otras fuentes, así que lee también [Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow), [Yahoo Search](https://x-cmd.com/seo/yahoo), [Yandex](https://x-cmd.com/seo/yandex), [Baidu](https://x-cmd.com/seo/baidu), [Shenma](https://x-cmd.com/seo/shenma) y [Sogou](https://x-cmd.com/seo/sogou).

## Fuentes y recursos oficiales

- **[DuckDuckGo](https://duckduckgo.com/)**
- **[DuckDuckBot](https://duckduckgo.com/duckduckbot)**
- **[DuckDuckGo Help](https://duckduckgo.com/duckduckgo-help-pages)**
- **[DuckDuckGo Privacy Policy](https://duckduckgo.com/privacy)**
- **[Bing Webmaster Tools (for DDG web)](https://www.bing.com/webmasters)**
