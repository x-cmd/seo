---
x-title: Mecanismos de busca no Vietnã — Cốc Cốc, Google e um índice local de verdade
x-desc: >-
  Como funciona a busca em vietnamita em 2026 — o domínio do Google, o Cốc Cốc
  como raro exemplo de índice independente em escala nacional, os diacríticos
  do vietnamita e o que quem otimiza precisa fazer no mercado vietnamita.
x-sidebar: Mecanismos de busca no Vietnã
x-keywords: mecanismo de busca vietnã, coccoc, navegador coc coc, seo vietnamita, diacríticos, coccocbot, google vietnã
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Mecanismos de busca no Vietnã — Cốc Cốc e um índice local de verdade'
      inLanguage: 'pt-BR'
      about: 'Participação de mercado dos mecanismos de busca no Vietnã e SEO para o Cốc Cốc'
---

# Mecanismos de busca no Vietnã — Cốc Cốc, Google e um índice local de verdade

À primeira vista, o Vietnã parece mais um mercado só do Google — e, na maior parte, é mesmo. Mas ele abriga um dos poucos índices de busca nacionais realmente independentes que restam no mundo: o **Cốc Cốc**, uma empresa vietnamita que rastreia a web vietnamita com um bot próprio, ranqueia com sinais próprios e entrega tudo dentro de um navegador próprio baseado em Chromium. Se você quer entender o que um "mecanismo de busca local" ainda pode ser em 2026, este é um dos poucos exemplos vivos.

> **TL;DR.** Referências de 2025: Google 94,2%, Cốc Cốc 4,4%, Bing 0,7%, Yahoo! 0,5%. O Google é a estratégia. O Cốc Cốc é a parte interessante — um índice vietnamita independente, com crawler próprio (`coccocbot`), navegador próprio e uma participação que vem *subindo* (5,6% no fim de 2025). A armadilha prática para o conteúdo são os diacríticos do vietnamita: mantenha-os no texto e não presuma que uma página em inglês algum dia vá aparecer.

## Como é o mercado de fato?

Esta é a participação do Vietnã em 2025, em todos os dispositivos, segundo as médias mensais do [StatCounter](https://gs.statcounter.com/search-engine-market-share/all/viet-nam):

[![Participação de busca no Vietnã em 2025](https://x-cmd.com/draw?type=hbar&t=opendata&unit=%25&title=Vietnam%20search%20share%202025&labels=Google,CocCoc,Bing,Yahoo!,DuckDuckGo&values=94.2,4.4,0.7,0.5,0.1)](https://x-cmd.com/draw/explore?type=hbar&t=opendata&unit=%25&title=Vietnam%20search%20share%202025&labels=Google,CocCoc,Bing,Yahoo!,DuckDuckGo&values=94.2,4.4,0.7,0.5,0.1)

O Google passa de 94%, e tudo o que sobra é, essencialmente, o Cốc Cốc. O Bing é incomumente *pequeno* aqui — 0,7%, contra uma média global de ~4% —, o que já diz bastante: onde os padrões do Windows não bastam, o Bing não se espalha sozinho.

## Cốc Cốc — como ainda é um índice independente

O Cốc Cốc é o objeto interessante deste mercado e vale a pena entendê-lo mesmo que você nunca otimize para ele.

A empresa começou como fabricante de navegadores vietnamita — o **Cốc Cốc Browser**, um fork do Chromium ajustado para a web vietnamita — e construiu um mecanismo de busca para ir dentro dele. O mecanismo não é um wrapper nem um metabuscador. Ele mantém **seu próprio índice da web vietnamita**, rastreado por um bot próprio (`coccocbot` / `coccocbot-web`), com sinais de ranqueamento ajustados para o vietnamita.

Essa combinação — um índice em escala nacional mais o navegador que o distribui — está quase extinta. A lista curta de mecanismos que rastreiam e ranqueiam por conta própria a web de seu país em grande escala é: Google, Bing, Yandex, Baidu, Naver, Seznam e Cốc Cốc. Todos os outros licenciam um índice ou mesclam resultados de terceiros.

A participação do Cốc Cốc também vem se movendo: de 3,9% em agosto de 2025 para 5,3–6,0% entre outubro e dezembro de 2025, oscilando depois entre cerca de 3,6% e 6% ao longo de 2026 — uma tendência de alta com volatilidade real de um mês para o outro. A força dele está nas consultas em que ser vietnamita realmente ajuda — serviços locais, e-commerce em vietnamita e consultas digitadas sem diacríticos, em que o tratamento da ortografia vietnamita é mais tolerante que o do Google.

A direção declarada do mecanismo é uma busca com IA em primeiro lugar, construída sobre seu próprio corpus vietnamita, e os materiais públicos da empresa enfatizam que ter um índice em escala nacional é o que torna as respostas de IA baseadas em fontes vietnamitas. Esse argumento — um índice independente como fosso defensivo de um produto nacional de busca com IA — é exatamente o que o Seznam usa na República Tcheca e o Naver na Coreia.

## Diacríticos do vietnamita — a armadilha prática

O vietnamita é escrito com alfabeto latino mais uma camada densa de diacríticos: **tiếng Việt** carrega tanto marcas de tom quanto marcas de vogal, e a diferença entre uma palavra com marcas e outra sem elas muitas vezes é a diferença entre duas palavras distintas.

Duas consequências para a busca:

**Se a consulta é digitada sem diacríticos, o mecanismo precisa adivinhar.** Usuários vietnamitas com frequência digitam `nha hang` em vez de `nhà hàng`, em parte porque inserir marcas de tom no teclado é lento. O Google lida bem com isso, mas não perfeitamente; o Cốc Cốc divulga o tratamento do vietnamita sem marcas como uma força específica. De qualquer modo: uma página que só escreve suas palavras-chave com todos os diacríticos pode não corresponder ao jeito como metade do público realmente digita.

**Não remova os diacríticos das URLs — nem do conteúdo.** O conteúdo deve trazer vietnamita completo e correto, com todas as marcas. Para as URLs, a convenção segura é transliterar para ASCII (`nha-hang-ha-noi`) e garantir que o CMS faça isso de forma consistente. O erro a evitar é a codificação inconsistente — a mesma palavra aparecendo com marcas num lugar e sem marcas em outro, em URLs que mudam entre versões.

Para um site em inglês que espera alcançar o Vietnã: presuma que, organicamente, não vai alcançar. Usuários vietnamitas pesquisam em vietnamita, e uma página sem nada em vietnamita não tem o que a consulta possa casar. Se o mercado importa, o conteúdo precisa ser escrito em vietnamita, não traduzido palavra por palavra.

## O que isso significa na prática

1. **Google, em vietnamita.** A disciplina de sempre — Search Console, sitemap, dados estruturados, desempenho mobile-first — aplicada com palavras-chave e conteúdo em vietnamita. O celular responde pela maior parte do tráfego vietnamita, então o desempenho mobile vem em primeiro lugar.
2. **Mantenha todos os diacríticos no conteúdo.** Escreva đúng chính tả — ortografia vietnamita correta, com todas as marcas — em títulos, descrições, corpo do texto e texto alternativo.
3. **Transliterar as URLs para ASCII**, de forma consistente, pelo CMS.
4. **Permita o `coccocbot` no robots.txt** e deixe-o rastrear. Não existe um portal de envio separado comparável ao Search Console; a porta de entrada é ser rastreável. Se o tráfego vietnamita importa para você, os 4–6% que o Cốc Cốc tem são tráfego real, e custam uma linha num arquivo robots.
5. **Não gaste com o Bing** especificamente para o Vietnã. Os 0,7% de lá já são cobertos pelo trabalho de Bing que você faria de qualquer forma para outros mercados.
6. **Links locais e listagens locais.** Diretórios vietnamitas e a mídia local são a camada de citações para consultas locais.

## Para onde ir daqui

O Vietnã combina naturalmente com a [República Tcheca](https://x-cmd.com/seo/czech) — o Seznam é o outro índice independente em escala nacional que sobrevive neste capítulo, e a comparação mostra o que esse tipo de mecanismo consegue e não consegue sustentar diante do Google. A [visão geral regional](https://x-cmd.com/seo/overview) explica as ressalvas de medição por trás de cada número desta página, e [Fundamentos de SEO](https://x-cmd.com/seo/seo-basics) cobre a mecânica de rastreamento e indexação.

## Fontes e recursos oficiais

- **[StatCounter — participação de mercado dos mecanismos de busca no Vietnã](https://gs.statcounter.com/search-engine-market-share/all/viet-nam)** — os números baseados em referências.
- **[Cốc Cốc](https://coccoc.com)** — o mecanismo de busca e o navegador.
- **[Cốc Cốc — publicidade](https://ads.coccoc.com)** — a plataforma de anúncios e as ferramentas para lojistas.
- **[coccocbot — documentação do crawler](https://bot.coccoc.com)** — os user agents do bot e o tratamento de robots.
- **[Google Search Console](https://search.google.com/search-console)** — a ferramenta para o mecanismo que mais importa.
- **[Google Vietnã](https://www.google.com.vn)** — a interface local do Google.
