---
x-title: Buscadores en Vietnam — Cốc Cốc, Google y un índice local de verdad
x-desc: >-
  Cómo funciona la búsqueda en vietnamita en 2026: el dominio de Google, Cốc
  Cốc como ejemplo poco común de índice independiente a escala nacional, los
  diacríticos del vietnamita y lo que tiene que hacer quien optimiza para el
  mercado vietnamita.
x-sidebar: Buscadores en Vietnam
x-keywords: buscador vietnam, coccoc, navegador coc coc, seo vietnamita, diacríticos, coccocbot, google vietnam
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Buscadores en Vietnam — Cốc Cốc y un índice local de verdad'
      inLanguage: 'es'
      about: 'Cuota de mercado de los buscadores en Vietnam y SEO para Cốc Cốc'
---

# Buscadores en Vietnam — Cốc Cốc, Google y un índice local de verdad

A primera vista, Vietnam parece otro mercado dominado solo por Google, y en su mayor parte lo es. Pero alberga uno de los pocos índices de búsqueda nacionales realmente independientes que quedan en el mundo: **Cốc Cốc**, una empresa vietnamita que rastrea la web vietnamita con su propio bot, la posiciona con sus propias señales y la distribuye dentro de su propio navegador basado en Chromium. Si quieres entender qué puede seguir siendo un «buscador local» en 2026, este es uno de los pocos ejemplos vivos.

> **TL;DR.** Referencias de tráfico 2025: Google 94,2 %, Cốc Cốc 4,4 %, Bing 0,7 %, Yahoo! 0,5 %. Google es la estrategia. Cốc Cốc es la parte interesante: un índice vietnamita independiente con su propio rastreador (`coccocbot`), su propio navegador y una cuota que ha ido *subiendo* (5,6 % a finales de 2025). La trampa práctica para el contenido son los diacríticos del vietnamita: mantenlos en el texto y no des por hecho que una página en inglés vaya a aparecer alguna vez.

## ¿Cómo es realmente el mercado?

Esta es la cuota de Vietnam en 2025, en todos los dispositivos, según los promedios mensuales de [StatCounter](https://gs.statcounter.com/search-engine-market-share/all/viet-nam):

[![Cuota de búsqueda en Vietnam 2025](https://x-cmd.com/draw?type=hbar&t=opendata&unit=%25&title=Vietnam%20search%20share%202025&labels=Google,CocCoc,Bing,Yahoo!,DuckDuckGo&values=94.2,4.4,0.7,0.5,0.1)](https://x-cmd.com/draw/explore?type=hbar&t=opendata&unit=%25&title=Vietnam%20search%20share%202025&labels=Google,CocCoc,Bing,Yahoo!,DuckDuckGo&values=94.2,4.4,0.7,0.5,0.1)

Google supera el 94 % y todo lo que queda es, en esencia, Cốc Cốc. Bing es aquí inusualmente *pequeño* —0,7 % frente a un promedio mundial de ~4 %—, lo cual ya es revelador: donde los valores predeterminados de Windows no bastan, Bing no se expande por sí solo.

## Cốc Cốc: cómo es hoy un índice independiente

Cốc Cốc es el objeto interesante de este mercado y merece la pena entenderlo aunque nunca vayas a optimizar para él.

La empresa empezó como fabricante de navegadores vietnamita —**Cốc Cốc Browser**, un fork de Chromium ajustado a la web vietnamita— y construyó un buscador para integrarlo. El buscador no es un envoltorio ni un metabuscador. Mantiene **su propio índice de la web vietnamita**, rastreado por su propio bot (`coccocbot` / `coccocbot-web`), con señales de posicionamiento ajustadas al vietnamita.

Esa combinación —un índice a escala nacional más el navegador que lo distribuye— está casi extinta. La lista corta de buscadores que rastrean y posicionan por su cuenta la web de su país a gran escala es esta: Google, Bing, Yandex, Baidu, Naver, Seznam y Cốc Cốc. Todos los demás licencian un índice o mezclan resultados ajenos.

La cuota de Cốc Cốc también se ha movido: del 3,9 % en agosto de 2025 al 5,3–6,0 % entre octubre y diciembre de 2025, y luego oscilando entre aproximadamente el 3,6 % y el 6 % a lo largo de 2026: una tendencia al alza con una volatilidad mensual considerable. Su fuerte está en las consultas donde ser vietnamita realmente ayuda: servicios locales, comercio electrónico en vietnamita y consultas escritas sin diacríticos, donde su manejo de la ortografía vietnamita es más tolerante que el de Google.

La dirección declarada del buscador es una búsqueda con IA como prioridad, construida sobre su propio corpus vietnamita, y sus materiales públicos subrayan que tener un índice a escala nacional es lo que hace que sus respuestas de IA se basen en fuentes vietnamitas. Ese argumento —un índice independiente como foso defensivo de un producto nacional de búsqueda con IA— es exactamente el que esgrime Seznam en checo y Naver en Corea.

## Diacríticos del vietnamita: la trampa práctica

El vietnamita se escribe con alfabeto latino más una capa densa de diacríticos: **tiếng Việt** lleva tanto marcas de tono como marcas de vocal, y la diferencia entre una palabra con marcas y una sin ellas suele ser la diferencia entre dos palabras distintas.

Dos consecuencias para la búsqueda:

**Si la consulta se escribe sin diacríticos, el buscador tiene que adivinar.** Los usuarios vietnamitas escriben con frecuencia `nha hang` en lugar de `nhà hàng`, en parte porque teclear las marcas de tono es lento. Google lo maneja bien, pero no a la perfección; Cốc Cốc presenta su tratamiento del vietnamita sin marcas como una fortaleza específica. En cualquier caso, una página que solo escribe sus palabras clave con todos los diacríticos puede no coincidir con la forma en que escribe de verdad la mitad de su audiencia.

**No elimines los diacríticos de las URL ni del contenido.** El contenido debe llevar vietnamita completo y correcto, con todas sus marcas. Para las URL, la convención segura es transliterar a ASCII (`nha-hang-ha-noi`) y asegurarse de que el CMS lo haga de forma consistente. El error que hay que evitar es la codificación inconsistente: la misma palabra con marcas en un sitio y sin ellas en otro, en URL que cambian entre versiones.

Si tu sitio está en inglés y quieres llegar a Vietnam, asume que no lo conseguirás de forma orgánica. Los usuarios vietnamitas buscan en vietnamita, y una página sin nada de vietnamita no ofrece nada con lo que la consulta pueda coincidir. Si el mercado te importa, el contenido tiene que escribirse en vietnamita, no traducirse palabra por palabra.

## Qué significa esto en la práctica

1. **Google, en vietnamita.** La disciplina de siempre —Search Console, sitemap, datos estructurados, rendimiento mobile-first— aplicada con palabras clave y contenido en vietnamita. El móvil concentra la mayor parte del tráfico vietnamita, así que el rendimiento móvil va primero.
2. **Mantén todos los diacríticos en el contenido.** Escribe đúng chính tả —ortografía vietnamita correcta, con todas las marcas— en títulos, descripciones, cuerpo del texto y texto alternativo.
3. **Translitera las URL a ASCII**, de forma consistente, a través del CMS.
4. **Permite `coccocbot` en robots.txt** y deja que rastree. No existe un portal de envío independiente comparable a Search Console; la vía de entrada es ser rastreable. Si el tráfico vietnamita te importa, el 4–6 % que tiene Cốc Cốc es tráfico real, y te cuesta una línea en el archivo robots.
5. **No gastes en Bing** específicamente para Vietnam. Su 0,7 % allí ya queda cubierto con el trabajo de Bing que harías de todos modos para otros mercados.
6. **Enlaces locales y fichas locales.** Los directorios vietnamitas y los medios locales son la capa de citas para las consultas locales.

## Para seguir leyendo

Vietnam combina de forma natural con la [República Checa](https://x-cmd.com/seo/czech): Seznam es el otro índice independiente a escala nacional que sobrevive en este capítulo, y la comparación muestra qué puede y qué no puede sostener frente a Google un buscador de esta forma. La [visión general regional](https://x-cmd.com/seo/overview) explica las salvedades de medición detrás de cada cifra de esta página, y [Fundamentos de SEO](https://x-cmd.com/seo/seo-basics) cubre la mecánica del rastreo y la indexación.

## Fuentes y recursos oficiales

- **[StatCounter — Cuota de mercado de buscadores en Vietnam](https://gs.statcounter.com/search-engine-market-share/all/viet-nam)** — las cifras basadas en referencias de tráfico.
- **[Cốc Cốc](https://coccoc.com)** — el buscador y el navegador.
- **[Cốc Cốc — publicidad](https://ads.coccoc.com)** — su plataforma de anuncios y herramientas para comerciantes.
- **[coccocbot — documentación del rastreador](https://bot.coccoc.com)** — los user agents del bot y su gestión de robots.
- **[Google Search Console](https://search.google.com/search-console)** — la herramienta para el buscador que más importa.
- **[Google Vietnam](https://www.google.com.vn)** — la interfaz local de Google.
