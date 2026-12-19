---
x-title: Motores de pesquisa no Vietname — Cốc Cốc, Google e um índice local a sério
x-desc: >-
  Como funciona a pesquisa em vietnamita em 2026 — o domínio do Google, o Cốc
  Cốc como raro exemplo de índice independente à escala nacional, os
  diacríticos do vietnamita e o que quem otimiza tem de fazer no mercado
  vietnamita.
x-sidebar: Motores de pesquisa no Vietname
x-keywords: motor de pesquisa vietname, coccoc, navegador coc coc, seo vietnamita, diacríticos, coccocbot, google vietname
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Motores de pesquisa no Vietname — Cốc Cốc e um índice local a sério'
      inLanguage: 'pt-PT'
      about: 'Quota de mercado dos motores de pesquisa no Vietname e SEO para o Cốc Cốc'
---

# Motores de pesquisa no Vietname — Cốc Cốc, Google e um índice local a sério

À primeira vista, o Vietname parece mais um mercado só do Google — e, na maior parte, é mesmo. Mas alberga um dos poucos índices de pesquisa nacionais verdadeiramente independentes que ainda restam no mundo: o **Cốc Cốc**, uma empresa vietnamita que rastreia a web vietnamita com um bot próprio, ordena os resultados com sinais próprios e entrega tudo dentro de um navegador próprio baseado em Chromium. Se quer perceber o que um «motor de pesquisa local» ainda pode ser em 2026, este é um dos poucos exemplos vivos.

> **TL;DR.** Referências de 2025: Google 94,2%, Cốc Cốc 4,4%, Bing 0,7%, Yahoo! 0,5%. O Google é a estratégia. O Cốc Cốc é a parte interessante — um índice vietnamita independente, com rastreador próprio (`coccocbot`), navegador próprio e uma quota que tem vindo a *subir* (5,6% no final de 2025). A armadilha prática para o conteúdo são os diacríticos do vietnamita: mantenha-os no texto e não parta do princípio de que uma página em inglês alguma vez vai aparecer.

## Como é, na prática, o mercado?

Esta é a quota do Vietname em 2025, em todos os dispositivos, segundo as médias mensais do [StatCounter](https://gs.statcounter.com/search-engine-market-share/all/viet-nam):

[![Quota de pesquisa no Vietname em 2025](https://x-cmd.com/draw?type=hbar&t=opendata&unit=%25&title=Vietnam%20search%20share%202025&labels=Google,CocCoc,Bing,Yahoo!,DuckDuckGo&values=94.2,4.4,0.7,0.5,0.1)](https://x-cmd.com/draw/explore?type=hbar&t=opendata&unit=%25&title=Vietnam%20search%20share%202025&labels=Google,CocCoc,Bing,Yahoo!,DuckDuckGo&values=94.2,4.4,0.7,0.5,0.1)

O Google ultrapassa os 94%, e tudo o que sobra é, no essencial, o Cốc Cốc. O Bing é invulgarmente *pequeno* aqui — 0,7%, contra uma média global de ~4% —, o que por si só é revelador: onde as predefinições do Windows não bastam, o Bing não se expande sozinho.

## Cốc Cốc — como ainda é um índice independente

O Cốc Cốc é o objeto interessante deste mercado e vale a pena percebê-lo mesmo que nunca otimize para ele.

A empresa começou como fabricante de navegadores vietnamita — o **Cốc Cốc Browser**, um fork do Chromium afinado para a web vietnamita — e construiu um motor de pesquisa para ir lá dentro. O motor não é um wrapper nem um metamotor de pesquisa. Mantém **o seu próprio índice da web vietnamita**, rastreado por um bot próprio (`coccocbot` / `coccocbot-web`), com sinais de ordenação afinados para o vietnamita.

Essa combinação — um índice à escala nacional mais o navegador que o distribui — está quase extinta. A lista curta de motores que rastreiam e ordenam por conta própria a web do seu país em grande escala é: Google, Bing, Yandex, Baidu, Naver, Seznam e Cốc Cốc. Todos os outros licenciam um índice ou agregam resultados de terceiros.

A quota do Cốc Cốc também tem estado em movimento: de 3,9% em agosto de 2025 para 5,3–6,0% entre outubro e dezembro de 2025, oscilando depois entre cerca de 3,6% e 6% ao longo de 2026 — uma tendência de subida com volatilidade real de mês para mês. A sua força está nas pesquisas em que ser vietnamita realmente ajuda — serviços locais, comércio eletrónico em vietnamita e pesquisas escritas sem diacríticos, em que o tratamento da ortografia vietnamita é mais tolerante do que o do Google.

A direção declarada do motor é uma pesquisa com IA em primeiro lugar, construída sobre o seu próprio corpus vietnamita, e os materiais públicos da empresa sublinham que ter um índice à escala nacional é o que faz com que as respostas de IA se baseiem em fontes vietnamitas. Esse argumento — um índice independente como fosso defensivo de um produto nacional de pesquisa com IA — é exatamente o que o Seznam usa na República Checa e o Naver na Coreia.

## Diacríticos do vietnamita — a armadilha prática

O vietnamita escreve-se com alfabeto latino mais uma camada densa de diacríticos: o **tiếng Việt** leva tanto marcas de tom como marcas de vogal, e a diferença entre uma palavra com marcas e outra sem elas é muitas vezes a diferença entre duas palavras distintas.

Duas consequências para a pesquisa:

**Se a pesquisa é escrita sem diacríticos, o motor tem de adivinhar.** Os utilizadores vietnamitas escrevem com frequência `nha hang` em vez de `nhà hàng`, em parte porque introduzir marcas de tom no teclado é lento. O Google lida bem com isso, mas não na perfeição; o Cốc Cốc apresenta o tratamento do vietnamita sem marcas como uma força específica. De qualquer modo: uma página que só escreve as suas palavras-chave com todos os diacríticos pode não corresponder ao modo como metade do público realmente escreve.

**Não retire os diacríticos dos URL — nem do conteúdo.** O conteúdo deve trazer vietnamita completo e correto, com todas as marcas. Para os URL, a convenção segura é transliterar para ASCII (`nha-hang-ha-noi`) e garantir que o CMS o faz de forma consistente. O erro a evitar é a codificação inconsistente — a mesma palavra a aparecer com marcas num sítio e sem marcas noutro, em URL que mudam entre versões.

Para um site em inglês que espera chegar ao Vietname: parta do princípio de que, organicamente, não vai chegar. Os utilizadores vietnamitas pesquisam em vietnamita, e uma página sem nada em vietnamita não tem nada a que a pesquisa possa corresponder. Se o mercado é importante, o conteúdo tem de ser escrito em vietnamita, não traduzido palavra a palavra.

## O que isto significa na prática

1. **Google, em vietnamita.** A disciplina habitual — Search Console, sitemap, dados estruturados, desempenho mobile-first — aplicada com palavras-chave e conteúdo em vietnamita. O telemóvel representa a maior parte do tráfego vietnamita, por isso o desempenho em dispositivos móveis vem primeiro.
2. **Mantenha todos os diacríticos no conteúdo.** Escreva đúng chính tả — ortografia vietnamita correta, com todas as marcas — em títulos, descrições, corpo do texto e texto alternativo.
3. **Transliterar os URL para ASCII**, de forma consistente, através do CMS.
4. **Permita o `coccocbot` no robots.txt** e deixe-o rastrear. Não existe um portal de submissão separado comparável ao Search Console; a porta de entrada é ser rastreável. Se o tráfego vietnamita é importante para si, os 4–6% que o Cốc Cốc detém são tráfego real, e custam-lhe uma linha num ficheiro robots.
5. **Não gaste com o Bing** especificamente para o Vietname. Os 0,7% de lá já ficam cobertos pelo trabalho de Bing que faria de qualquer forma para outros mercados.
6. **Ligações locais e listagens locais.** Os diretórios vietnamitas e os meios de comunicação locais são a camada de citações para pesquisas locais.

## Para onde ir a seguir

O Vietname combina naturalmente com a [República Checa](https://x-cmd.com/seo/czech) — o Seznam é o outro índice independente à escala nacional que sobrevive neste capítulo, e a comparação mostra o que este tipo de motor consegue e não consegue sustentar perante o Google. A [visão geral regional](https://x-cmd.com/seo/overview) explica as ressalvas de medição por trás de cada número desta página, e os [Fundamentos de SEO](https://x-cmd.com/seo/seo-basics) cobrem a mecânica de rastreio e indexação.

## Fontes e recursos oficiais

- **[StatCounter — quota de mercado dos motores de pesquisa no Vietname](https://gs.statcounter.com/search-engine-market-share/all/viet-nam)** — os números baseados em referências.
- **[Cốc Cốc](https://coccoc.com)** — o motor de pesquisa e o navegador.
- **[Cốc Cốc — publicidade](https://ads.coccoc.com)** — a plataforma de anúncios e as ferramentas para comerciantes.
- **[coccocbot — documentação do rastreador](https://bot.coccoc.com)** — os user agents do bot e o tratamento de robots.
- **[Google Search Console](https://search.google.com/search-console)** — a ferramenta para o motor que mais importa.
- **[Google Vietname](https://www.google.com.vn)** — a interface local do Google.
