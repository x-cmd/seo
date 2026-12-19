---
x-title: ¿Qué es DA? Guía sencilla del Domain Authority de Moz (y del DR de Ahrefs)
x-desc: >-
  DA (Domain Authority) es la puntuación de confianza de Moz para sitios web,
  en una escala de 0 a 100. La puntuación equivalente de Ahrefs se llama DR
  (Domain Rating). Esta página explica ambas con palabras sencillas, responde
  a la pregunta más común de quien empieza («¿el DA es de Google?») y te
  guía para consultar una sin necesidad de cuenta.
x-sidebar: ¿Qué es DA?
x-keywords: da, domain authority, moz da, dr, domain rating, ahrefs dr, autoridad de enlaces, métricas seo de terceros, guía para principiantes
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: '¿Qué es DA? Domain Authority de Moz y DR de Ahrefs explicados'
      inLanguage: 'es'
      about: 'Domain Authority y Domain Rating explicados de forma sencilla'
---

# ¿Qué es DA? Guía sencilla del Domain Authority de Moz (y del DR de Ahrefs)

Empecemos por la pregunta que probablemente escribiste en un buscador para llegar hasta aquí:

**«¿El DA es de Google?»**

La respuesta es no. El DA **no** es una puntuación de Google. Tampoco es de Bing, ni de Baidu, ni de ningún otro buscador. El DA lo crea una empresa llamada [Moz](https://moz.com/) y existe desde mediados de los años 2000. Ahrefs, otra empresa distinta, ofrece una puntuación parecida llamada DR.

Si lo que querías saber es qué opina Google de la autoridad de tu sitio, esa es otra pregunta — y Google no publica ninguna puntuación de autoridad. (Google llegó a publicar el [PageRank](https://en.wikipedia.org/wiki/PageRank), el abuelo de todas estas puntuaciones, pero retiró la barra pública de PageRank en 2016.) Lo más cercano que te da Google es **[Google Search Console](https://search.google.com/search-console)**, que te muestra cómo indexa Google tu sitio, qué consultas te traen tráfico y si has recibido alguna acción manual — pero no te da un número de «DA».

Así que cuando alguien dice «mi DA es 35», se refiere al número de Moz para su sitio, no al de Google. Ten presente esta diferencia y el resto del artículo encajará solo.

## La versión de tres segundos

Si solo vas a leer un párrafo, que sea este.

**DA (Domain Authority) y DR (Domain Rating) son puntuaciones de confianza de terceros, creadas por empresas de herramientas SEO.** Van de 0 a 100, y cuanto más alto, mejor. Sirven para comparar un sitio con otro dentro de la misma herramienta, pero no son factores de posicionamiento directos: Google no usa el DA ni el DR para decidir en qué posición muestra tu página. Son indicadores aproximados construidos a partir del perfil de backlinks de cada sitio.

Eso es todo. El resto de la página repasa cada pieza con palabras sencillas.

## Qué es realmente el DA, con palabras sencillas

DA significa **Domain Authority** (autoridad de dominio). Es un número de 0 a 100 que [Moz](https://moz.com/) asigna a cada sitio web que conoce. A Moz se le ocurrió la idea hacia 2005, cuando la empresa aún se llamaba «SEOmoz». Es la puntuación original de autoridad de enlaces: la mayoría de las demás puntuaciones de este ámbito descienden de ella.

Cuando Moz calcula tu DA, se fija sobre todo en dos cosas:

- **Cuántos sitios web distintos enlazan al tuyo.** Un enlace de `cnn.com` y un enlace de `mycousinsblog.com` cuentan los dos, pero cuentan como **dos dominios de enlace distintos**, no como dos enlaces. Por eso, 100 enlaces de un solo sitio valen menos que 100 enlaces de 100 sitios distintos.
- **Cuánta autoridad tienen los sitios que te enlazan.** Si los sitios que te enlazan tienen un DA alto, eso sube tu DA más que los enlaces de sitios con DA bajo. Un solo enlace de la BBC vale mil enlaces de blogs cualquiera.

Moz también incorpora algunas señales menores — lo natural que parece tu patrón de enlaces, si tu sitio tiene señales de spam —, pero el grueso del DA es simplemente «cuántos sitios te enlazan y qué calidad tienen».

La mayoría de los sitios reales están entre DA 10 y DA 70. Los sitios nuevos empiezan cerca de 0. Los sitios de marcas consolidadas suelen estar entre 70 y 90. Un DA de 100 está reservado a sitios como google.com o facebook.com: sitios a los que prácticamente todos los demás sitios de la web ya enlazan.

## Qué es el DR y cómo se compara con el DA

DR significa **Domain Rating**. [Ahrefs](https://ahrefs.com/) lo lanzó unos años después del DA. Es la misma idea general — una puntuación de 0 a 100 que indica «qué tan fuerte es el perfil de backlinks de este sitio» —, pero con una receta distinta.

La diferencia práctica más importante es que **el DR solo cuenta los enlaces dofollow**. Un enlace «dofollow» es el tipo por defecto: cuando un sitio web enlaza a otro y no añade ningún marcado especial, los buscadores siguen el enlace como un voto de apoyo. Lo contrario es un enlace **nofollow**, que le dice a los buscadores «no cuentes esto como voto». El DR ignora por completo los enlaces nofollow. El DA les da un crédito parcial.

El DR también mira menos cosas: solo cuántos dominios de referencia dofollow tienes y el DR de esos dominios. No mira el tráfico. No mira el texto ancla (las palabras sobre las que se hace clic dentro del enlace). No mezcla ninguna señal adicional. Eso convierte al DR en una métrica del grafo de enlaces más «pura» que el DA.

En la práctica, las dos puntuaciones suelen quedar en el mismo orden de magnitud para un sitio dado, pero no coinciden exactamente. Un sitio con mucha trayectoria que recibe enlaces de lugares conocidos probablemente puntuará alto en ambas. Un sitio con un perfil de enlaces inusual — por ejemplo, sobre todo firmas de foros o sobre todo menciones de prensa con nofollow — puede puntuar muy distinto en una y otra herramienta.

## Cómo funciona la escala de 0 a 100

Tanto el DA como el DR usan una escala **logarítmica**. «Logarítmica» suena a jerga, pero el significado práctico es simple: **cada escalón es más difícil que el anterior**.

Si alguna vez has oído hablar de la escala de Richter para los terremotos, ya conoces una escala logarítmica. Un terremoto de magnitud 5 no es 5 veces mayor que uno de magnitud 1: es unas 100 000 veces mayor. Cada escalón es más grande que el anterior. La escala de Richter es logarítmica.

El DA y el DR funcionan igual:

- Pasar de DA 10 a DA 20 — alcanzable en unos meses con una construcción normal de backlinks.
- Pasar de DA 30 a DA 40 — notablemente más difícil.
- Pasar de DA 50 a DA 60 — todavía más difícil.
- Pasar de DA 70 a DA 80 — muy difícil.
- Pasar de DA 80 a DA 90 — nivel élite; solo lo alcanzan sitios con una cobertura masiva y sostenida.

Así que cuando alguien dice «subimos nuestro DR de 12 a 35 en seis meses», es una mejora significativa: un gran salto en el tramo bajo-medio. Cuando alguien dice «subimos nuestro DR de 78 a 82 en seis meses», en realidad es un logro mucho mayor, aunque el número solo haya cambiado en 4. La parte alta de la escala se mueve a saltos más grandes que la baja.

## Por qué los dos números no coinciden

Si consultas el mismo sitio en Moz y en Ahrefs, lo normal es que obtengas dos números distintos. Hay dos razones.

**Ven partes distintas de la web.** Moz tiene su propio rastreador: la base de datos se llama Mozscape y el rastreador en sí es Rogerbot. Ahrefs también tiene el suyo, llamado AhrefsBot. Dos rastreadores, dos visiones. Un sitio que un rastreador vio y el otro no solo aparecerá en una herramienta. Un enlace que un rastreador encontró y el otro no solo contará en una herramienta.

**Usan fórmulas distintas.** El DA mezcla algunas señales adicionales además de los enlaces en bruto, como la autoridad del sitio en conjunto y la calidad del patrón de enlaces. El DR se mantiene más cerca del simple recuento de enlaces. Así, aunque ambas herramientas vieran exactamente el mismo conjunto de enlaces, las puntuaciones resultantes no serían iguales, porque las matemáticas son distintas.

La conclusión práctica es sencilla: **el DA y el DR sirven para comparar sitios dentro de una misma herramienta, no entre herramientas.** «Mi DR es más alto que el de mi competidor» es una comparación útil. «Mi DA es 35 y el suyo 50, así que me posiciono peor» no es una inferencia válida.

## Cómo consultar el DA o el DR de cualquier sitio

Esta es la parte práctica. Hay cuatro herramientas que conviene conocer, ordenadas por lo fáciles que son de usar.

### Ahrefs Website Authority Checker — sin login, solo una verificación humana

La forma más rápida y sin login de obtener un DR es el **[Ahrefs Website Authority Checker](https://ahrefs.com/zh/website-authority-checker/)**. Solo te da el DR (Ahrefs crea el DR, no el DA), pero es la consulta más rápida y no cuesta nada.

Esto es lo que tienes que hacer:

1. Abre [ahrefs.com/zh/website-authority-checker](https://ahrefs.com/zh/website-authority-checker/) en tu navegador.
2. La página te pide completar una «verificación humana»: la casilla habitual de «No soy un robot». Márcala.
3. Escribe un dominio como `example.com` en el cuadro de entrada.
4. Pulsa Enter.
5. Verás el DR del dominio y algunas métricas relacionadas: cuántos sitios lo enlazan, cómo ha evolucionado el número de enlaces con el tiempo, los principales países desde los que lo enlazan, etc.

Sin cuenta. Sin tarjeta de crédito. Sin correo electrónico. La parte `/zh/` de la URL te da una interfaz en chino, que puede resultar más cómoda a los usuarios de habla china. Si prefieres inglés, quita el `/zh/` y visita la página en la URL raíz.

Es la primera parada recomendada para casi todo el mundo: lleva alrededor de un minuto y da un número útil.

### Moz Domain Analysis — requiere login, da el DA

Moz, que inventó el DA, no tiene una consulta anónima gratuita. Para ver el DA necesitas una cuenta de Moz.

La página que debes usar es **[Moz Domain Analysis](https://moz.com/domain-analysis)**. Las cuentas gratuitas de Moz tienen un número pequeño de consultas al mes (según lo último que sabíamos, unas 10 al mes). Las cuentas de pago de Moz Pro tienen consultas ilimitadas y acceso completo a la base de datos de backlinks de Moz.

Si ya tienes una cuenta de Moz, gratuita o de pago, inicia sesión y consúltalo. Si no tienes una y solo quieres el número, el verificador de Ahrefs de arriba te da el DR gratis. El DA y el DR se parecen lo bastante como para que el DR solo sea suficiente para la mayoría de los fines.

### Semrush Authority Score — requiere login, el tercero en discordia

Si ya pagas por Semrush, su métrica competidora es el **[Semrush Authority Score](https://www.semrush.com/analytics/overview/)**, también de 0 a 100, que combina backlinks con algunas señales adicionales. Semrush tampoco ofrece consultas anónimas: necesitas una prueba gratuita o una cuenta de pago. Si ya pagas por Semrush, merece la pena usar el Authority Score como segunda opinión junto a Moz y Ahrefs.

### Majestic Trust Flow y Citation Flow — nivel gratuito parcial

[Majestic](https://majestic.com/) es más antiguo que Moz y Ahrefs. Sus dos puntuaciones son **Trust Flow** (calidad de los enlaces) y **Citation Flow** (cantidad de enlaces), cada una de 0 a 100. Son anteriores al DA y al DR por años. Majestic tiene un [Site Explorer público y gratuito](https://majestic.com/reports/site-explorer), pero con profundidad limitada: las consultas completas requieren login.

## Qué significa realmente la puntuación (y qué no)

Esta es la parte que la mayoría de las guías se salta, y es la que más importa.

El DA y el DR sirven para la **comparación relativa**, no como juicio absoluto. Unos ejemplos de interpretaciones útiles e inútiles.

### Interpretaciones útiles

- «Mi DR pasó de 12 a 35 en seis meses.» Significa que tu perfil de backlinks ha crecido de forma sustancial. Buena señal.
- «Mi competidor tiene DR 65 y el mío es DR 30.» Tienes una brecha de enlaces importante que cerrar antes de competir en términos dominados por el grafo de enlaces. Planifica en consecuencia.
- «Mi DR es 70.» Un filtro razonable para los mercados de backlinks: la mayoría de los vendedores de enlaces «DR 50+» ofrecen sitios de este nivel.

### Interpretaciones inútiles

- «Mi DA es 35, así que mis páginas se posicionarán alto.» No. El DA no te dice si tu página responde a la consulta, qué tan rápido carga, si es compatible con móviles ni si Google la considera fiable. El DA es una entrada entre muchas.
- «Debería comprar backlinks baratos para subir mi DR.» Comprar enlaces de baja calidad para manipular el DR suele ser contraproducente. Google penaliza la compra evidente de enlaces. Y aunque funcione, no mueve la aguja tanto como esperarías: el DR pondera mucho más los enlaces de DR alto que los de DR bajo.
- «DA 30 más DR 50 es lo mismo que DA 50 más DR 30.» No lo es. Cada herramienta mide algo ligeramente distinto, y la diferencia te dice algo del grafo de enlaces, no del posicionamiento.

## Confusiones comunes

Algunas cosas que hacen tropezar a la gente. Ninguna es un obstáculo grave; solo conviene saberlas.

**Tu puntuación puede moverse sin que hagas nada.** Tanto Moz como Ahrefs actualizan sus índices de enlaces de forma continua. Un sitio puede variar entre 2 y 5 puntos de DR arriba o abajo en una semana sin que nadie consiga o pierda un solo enlace. No te alarmes por pequeñas fluctuaciones.

**Las puntuaciones en caché mienten.** Algunos sitios incrustan en su página de inicio una insignia «DR / DA» que lleva meses sin actualizarse. Comprueba siempre la marca de tiempo de la métrica original o, mejor, consúltala de nuevo.

**El Spam Score es una métrica distinta de Moz.** Moz muestra un [Spam Score](https://moz.com/learn/seo/spam-score) junto al DA: una puntuación aparte de 0 a 100 que estima si un dominio parece spam. Un DA alto con un Spam Score alto es una señal de alarma: normalmente significa que el DA se infló con enlaces de baja calidad. Úsalo al evaluar un dominio, no como una ocurrencia tardía.

**Nofollow frente a dofollow importa.** El DR ignora por completo los enlaces nofollow. El DA les da un crédito parcial. Si tu perfil de backlinks es en su mayoría nofollow (un montón de enlaces de perfiles de foros, por ejemplo), el DR se verá débil mientras que el DA puede verse sano. Ambas visiones son útiles.

**Lo que se puntúa es el dominio raíz, no el subdominio.** El DA y el DR puntúan dominios raíz. Un blog potente en `blog.example.com` aporta a la puntuación de `example.com`, no a una puntuación propia de `blog.example.com`. Si tienes contenido en un subdominio, el crédito va al dominio principal.

**El índice de Moz no siempre está al día.** El rastreador de Moz es más lento que el de Ahrefs. Si Moz no ha rastreado tus enlaces recientemente, tu DA puede ir semanas por detrás de la realidad. El DR (de Ahrefs) suele estar más actualizado.

## Un ejemplo paso a paso: comprobar un sitio

Supongamos que quieres consultar el DR de `wikipedia.org`. Esto es lo que harías en la práctica.

**Paso 1.** Ve a [ahrefs.com/zh/website-authority-checker](https://ahrefs.com/zh/website-authority-checker/) en tu navegador.

**Paso 2.** Marca la casilla «No soy un robot» para superar la verificación humana. Normalmente basta un clic.

**Paso 3.** Escribe `wikipedia.org` en el cuadro de entrada y pulsa Enter.

**Paso 4.** Verás el DR de Wikipedia — en algún punto de los 90, ya que Wikipedia es uno de los sitios más enlazados de internet — y algunos números relacionados: cuántos sitios la enlazan, cómo ha evolucionado el número de enlaces, los principales países desde los que la enlazan, etc.

**Paso 5.** Ese es tu DR. Hecho en menos de un minuto, sin cuenta.

Si además quieres el DA en concreto, irías a [Moz Domain Analysis](https://moz.com/domain-analysis), iniciarías sesión con una cuenta de Moz, escribirías el mismo dominio y verías el DA de Wikipedia. El DA de Wikipedia también es muy alto (más de 90), pero probablemente algo distinto de su DR, por las diferencias de índice y de fórmula explicadas antes.

Esa es toda la consulta. Para la mayoría de los fines, el DR solo basta. El DA aporta información extra si ya tienes una suscripción a Moz.

## Comparativa de un vistazo

| Herramienta | Métrica | Rango | ¿Login? | Dónde consultar |
| --- | --- | --- | --- | --- |
| Moz | DA (Domain Authority) | 0–100 | Sí — cuenta gratuita o de pago | [Moz Domain Analysis](https://moz.com/domain-analysis) |
| Ahrefs | DR (Domain Rating) | 0–100 | **No** — solo una verificación humana | [Ahrefs Website Authority Checker](https://ahrefs.com/zh/website-authority-checker/) |
| Semrush | Authority Score | 0–100 | Sí — prueba gratuita o de pago | [Semrush Analytics Overview](https://www.semrush.com/analytics/overview/) |
| Majestic | Trust Flow / Citation Flow | 0–100 cada una | Parcial — nivel gratuito limitado | [Majestic Site Explorer](https://majestic.com/reports/site-explorer) |

## Siguientes pasos

El DA y el DR sirven para hacerse una idea rápida de la autoridad de un sitio; no son el objetivo en sí. El trabajo real de posicionamiento ocurre a nivel de buscador. Si optimizas para Google (el mayor buscador con diferencia), lo siguiente que debes leer es [google-seo](https://x-cmd.com/seo/google-seo). Añade los demás buscadores según lo requiera tu audiencia.

Estas son las páginas de origen con las definiciones oficiales:

- [Explicación de Moz sobre el DA](https://moz.com/learn/seo/domain-authority)
- [Explicación de Ahrefs sobre el DR](https://ahrefs.com/blog/domain-rating/)
- [Explicación de Moz sobre el Spam Score](https://moz.com/learn/seo/spam-score)

También vale la pena leer el artículo de Wikipedia sobre [PageRank](https://en.wikipedia.org/wiki/PageRank): el PageRank fue la puntuación original de Google basada en enlaces, de finales de los años 90, y el DA, el DR y cualquier otra métrica de autoridad de este ámbito son sus descendientes espirituales.
