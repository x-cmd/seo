---
x-title: Yahoo Search — rastreadores e produtos próprios, com o índice do Bing
x-desc: >-
  O Yahoo Search usa o índice do Bing desde 2009, mas o Yahoo mantém o próprio
  pipeline de SEO (Yahoo Site Explorer / rastreadores Slurp), o próprio
  ecossistema de produtos e, historicamente, sinais de ranqueamento próprios.
  Como otimizar para o Yahoo em 2026.
x-sidebar: Yahoo Search
x-keywords: yahoo search, yahoo seo, slurp, yahoo site explorer, yahoo answers
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Yahoo Search'
      inLanguage: 'pt-BR'
      about: 'Otimização para o mecanismo de busca do Yahoo'
---

# Yahoo Search — rastreadores e produtos próprios, com o índice do Bing

O **Yahoo Search** é o mecanismo de busca da Yahoo Inc. Desde 2009, os resultados de busca na web do Yahoo são **fornecidos pelo Microsoft Bing**, sob um contrato de 10 anos que foi estendido em 2015. Mas o Yahoo opera **seus próprios rastreadores**, **seu próprio ecossistema de produtos** (Yahoo Mail, News, Finance, Sports, Answers) e, historicamente, **seus próprios sinais de ranqueamento**.

Este artigo trata do SEO específico para o Yahoo: como otimizar para o Yahoo, o que o Yahoo acrescenta ao Bing e quais produtos quem faz SEO para o Yahoo precisa conhecer.

> **TL;DR.** Resultados web do Yahoo = Bing. Mas o Yahoo acrescenta rastreadores próprios (Slurp / Yahoo!), integrações de produtos próprias (Yahoo News, Yahoo Answers, Yahoo Finance) e, historicamente, sinais de ranqueamento próprios. Otimize primeiro para o Bing; ajuste o Yahoo News e as integrações de produtos do Yahoo separadamente.

## Por que o Yahoo?

- **~1,5% do mercado global de busca** (StatCounter, 2º tri de 2026).
- **~2,5% do mercado de busca em desktop nos EUA** (maior nos EUA).
- **Marca historicamente importante** — usuários mais velhos, verticais como Finance e News.
- **Yahoo News / Finance / Sports / Mail** — grandes audiências.
- **Yahoo Answers** — site histórico de perguntas e respostas, ainda indexado para consultas com intenção "yahoo answers".

Os resultados web do Yahoo vêm do back-end do Bing, mas o ecossistema de produtos do Yahoo (News, Finance, Mail) é próprio. Você pode otimizar para o Yahoo News como uma vertical separada.

## Yahoo + Bing — a história do back-end

Em **2009**, Yahoo e Microsoft assinaram um contrato de 10 anos: a busca web do Yahoo usa o índice do Bing, e a Microsoft ganha exclusividade de mais longo prazo sobre o negócio de publicidade em busca do Yahoo. O acordo foi **estendido em 2015** por mais 10 anos; o Yahoo continua usando o índice do Bing na busca web geral.

O que o Yahoo opera de forma independente:

- **Yahoo News** — equipe editorial própria + ranqueamento próprio.
- **Yahoo Finance** — dados próprios + ranqueamento próprio.
- **Yahoo Sports** — conteúdo próprio + ranqueamento próprio.
- **Yahoo Mail** — produto próprio.
- **Yahoo Answers** — plataforma histórica de perguntas e respostas; menos ativa desde os anos 2020.
- **Rastreador do Yahoo** (Yahoo! Slurp / `Y!J-ASR` / rastreador do Yahoo! Pipes) — o Yahoo rastreia algumas URLs de forma independente do Bingbot.

## Como otimizar para a busca web do Yahoo

Se você já otimizou para o Bing (veja `bing-indexnow.en.md`), já fez 90% do caminho para a busca web do Yahoo.

### Os 90% compartilhados

A busca web do Yahoo usa o índice do Bing. Os fatores de ranqueamento se sobrepõem. Backlinks, qualidade do conteúdo, sinais do tipo E-E-A-T, HTTPS, compatibilidade com dispositivos móveis, dados estruturados, velocidade da página — tudo é compartilhado com o Bing.

Otimize esses pontos e você ranqueia nos dois.

### Os 10% específicos do Yahoo

O que muda:

- **Idade do domínio** — o algoritmo antigo do Yahoo dava mais peso à idade do domínio do que o Bing ou o Google. Domínios mais antigos ainda têm uma leve vantagem.
- **Domínios `.com` / `.net`** — historicamente, o Yahoo favorecia certos domínios de primeiro nível. Ainda é um fator menor.
- **Correspondência exata em título + URL** — o Bing já pondera a correspondência exata; o Yahoo pondera mais ainda.
- **Integrações de produtos do Yahoo** — ser citado no Yahoo News ou no Yahoo Finance aumenta a visibilidade na busca web do Yahoo.
- **Rastreador Yahoo Slurp** — parte do rastreamento do Yahoo usa o agente próprio `Y!J-ASR`. Não o bloqueie no `robots.txt`.

### SEO para o Yahoo News

O Yahoo News é um produto separado, com pipeline editorial e de ranqueamento próprios.

Para ser destacado:

- **Envie para o Yahoo News** pelo Yahoo News Publisher ([Yahoo News Publisher](https://partner.yahoo.com/)).
- **Notícias originais / press releases** — o Yahoo News prefere fontes originais, não agregadores.
- **Assinatura do autor** — o Yahoo News dá muito peso à assinatura do autor.
- **Atualidade** — a recência importa; posts mais antigos perdem peso.
- **Autoridade da marca** — fontes de notícias consolidadas ganham mais visibilidade.

### SEO para o Yahoo Finance

O Yahoo Finance é parecido:

- **Cobertura por símbolo de ações (ticker)** — se o seu conteúdo trata de uma empresa de capital aberto, o Yahoo Finance pode linkar para você.
- **Análise financeira original** — o Yahoo Finance cita analistas.
- **Press releases** — o Yahoo Finance é uma das maiores redes de distribuição de PR.

### SEO para o Yahoo Answers (histórico)

O Yahoo Answers era uma plataforma de perguntas e respostas com alta autoridade de domínio. Foi encerrado em 2021 (um arquivo somente leitura foi preservado). As URLs ainda ranqueiam para algumas consultas antigas — e consultas com intenção "yahoo answers" podem ser valiosas em temas de nicho.

Não há sucessor do Yahoo Answers para fins de SEO.

## Os rastreadores do Yahoo

O Yahoo usa o **Yahoo! Slurp** (também conhecido como `Y!J-ASR` / `Mozilla/5.0 (compatible; Yahoo! Slurp;`) como rastreador. Parte do rastreamento do Yahoo é independente do Bingbot; parte é compartilhada.

### User agent do Yahoo! Slurp

```
Mozilla/5.0 (compatible; Yahoo! Slurp; http://help.yahoo.com/help/us/ysearch/slurp)
```

Permita no `robots.txt`:

```txt
User-agent: Yahoo! Slurp
Allow: /
```

Não bloqueie o Yahoo Slurp, ou suas páginas podem passar despercebidas pelo rastreador independente do Yahoo (embora o rastreador do Bing ainda possa encontrá-las).

## IndexNow e Yahoo

O IndexNow é suportado pelo Bing. A busca web do Yahoo roda sobre o índice do Bing, então **os envios via IndexNow são captados automaticamente pelo Yahoo** — não é preciso fazer um envio separado.

Para Yahoo News / Finance / Sports (produtos próprios do Yahoo), o IndexNow não ajuda diretamente. Envie pela interface de Publisher do Yahoo correspondente.

## Yahoo Webmaster Tools — histórico

O Yahoo tinha o **Yahoo Site Explorer** como ferramenta para webmasters, encerrado em 2011, quando o acordo com o Microsoft Bing entrou em vigor. Hoje não existe uma ferramenta para webmasters exclusiva do Yahoo.

Para a busca web do Yahoo (baseada no Bing), use o **Bing Webmaster Tools** (veja `bing-indexnow.en.md`). Para o Yahoo News, envie pelo Yahoo News Publisher.

## Checklist rápido do Yahoo

- [ ] Otimize para o Bing (BWT + IndexNow + fatores de ranqueamento do Bing). A web do Yahoo acompanha.
- [ ] Permita o Yahoo! Slurp no `robots.txt`.
- [ ] Para ter visibilidade no Yahoo News, envie para o Yahoo News Publisher.
- [ ] Para ter visibilidade no Yahoo Finance, distribua press releases pelos canais de PR aprovados do Yahoo Finance.
- [ ] Acompanhe o tráfego do Yahoo no analytics — o tráfego de busca do Yahoo é pequeno, mas valioso.

## Yahoo vs Bing vs Google — num relance

| Dimensão | Yahoo | Bing | Google |
| --- | --- | --- | --- |
| Índice | o do Bing (desde 2009) | o do Bing | o do Google |
| Rastreador | Yahoo! Slurp + Bingbot | Bingbot | Googlebot |
| Ferramenta para webmasters | nenhuma (use o BWT) | Bing Webmaster Tools | Google Search Console |
| Suporte a IndexNow | ✅ (via Bing) | ✅ | ❌ |
| Notícias | Yahoo News (próprio) | Microsoft News | Google News |
| Finanças | Yahoo Finance (próprio) | MSN Money | Google Finance (descontinuado) |
| Peso da idade do domínio | Maior | Médio | Médio |
| Participação de mercado (2º tri de 2026) | ~1,5% global | ~3,5% | ~91% |

## Para onde ir daqui

O Yahoo Search roda sobre o índice do Bing, então veja também [Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow), [DuckDuckGo](https://x-cmd.com/seo/duckduckgo), [Yandex](https://x-cmd.com/seo/yandex), [Baidu](https://x-cmd.com/seo/baidu), [Shenma](https://x-cmd.com/seo/shenma) e [Sogou](https://x-cmd.com/seo/sogou).

## Fontes e recursos oficiais

- **[Yahoo Search](https://search.yahoo.com/)**
- **[Yahoo Help — Slurp](https://help.yahoo.com/kb/SLN22600.html)**
- **[Yahoo News Publisher](https://partner.yahoo.com/)**
- **[Bing Webmaster Tools (para a web do Yahoo)](https://www.bing.com/webmasters)**
- **[Parceria Bing + Yahoo (Wikipedia)](https://en.wikipedia.org/wiki/Yahoo!_Search#Microsoft_partnership)**
