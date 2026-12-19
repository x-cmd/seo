---
x-title: Yahoo Search — rastreadores e produtos próprios, com o índice do Bing
x-desc: >-
  O Yahoo Search usa o índice do Bing desde 2009, mas o Yahoo mantém o seu
  próprio pipeline de SEO (Yahoo Site Explorer / rastreadores Slurp), o seu
  próprio ecossistema de produtos e, historicamente, sinais de classificação
  próprios. Como otimizar para o Yahoo em 2026.
x-sidebar: Yahoo Search
x-keywords: yahoo search, yahoo seo, slurp, yahoo site explorer, yahoo answers
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Yahoo Search'
      inLanguage: 'pt-PT'
      about: 'Otimização para o motor de pesquisa do Yahoo'
---

# Yahoo Search — rastreadores e produtos próprios, com o índice do Bing

O **Yahoo Search** é o motor de pesquisa da Yahoo Inc. Desde 2009, os resultados de pesquisa web do Yahoo são **fornecidos pelo Microsoft Bing**, ao abrigo de um contrato de 10 anos que foi prorrogado em 2015. Mas o Yahoo opera **os seus próprios rastreadores**, **o seu próprio ecossistema de produtos** (Yahoo Mail, News, Finance, Sports, Answers) e, historicamente, **os seus próprios sinais de classificação**.

Este artigo trata do SEO específico para o Yahoo: como otimizar para o Yahoo, o que o Yahoo acrescenta ao Bing e que produtos quem faz SEO para o Yahoo precisa de conhecer.

> **TL;DR.** Resultados web do Yahoo = Bing. Mas o Yahoo acrescenta rastreadores próprios (Slurp / Yahoo!), integrações de produtos próprias (Yahoo News, Yahoo Answers, Yahoo Finance) e, historicamente, sinais de classificação próprios. Otimize primeiro para o Bing; ajuste o Yahoo News e as integrações de produtos do Yahoo em separado.

## Porquê o Yahoo?

- **~1,5 % do mercado global de pesquisa** (StatCounter, 2.º trim. de 2026).
- **~2,5 % do mercado de pesquisa em desktop nos EUA** (mais alto nos EUA).
- **Marca historicamente importante** — utilizadores mais velhos, verticais como Finance e News.
- **Yahoo News / Finance / Sports / Mail** — grandes audiências.
- **Yahoo Answers** — site histórico de perguntas e respostas, ainda indexado para pesquisas com intenção «yahoo answers».

Os resultados web do Yahoo vêm do back-end do Bing, mas o ecossistema de produtos do Yahoo (News, Finance, Mail) é próprio. Pode otimizar para o Yahoo News como uma vertical separada.

## Yahoo + Bing — a história do back-end

Em **2009**, o Yahoo e a Microsoft assinaram um contrato de 10 anos: a pesquisa web do Yahoo usa o índice do Bing, e a Microsoft obtém exclusividade de mais longo prazo sobre o negócio de publicidade em pesquisa do Yahoo. O acordo foi **prorrogado em 2015** por mais 10 anos; o Yahoo continua a usar o índice do Bing na pesquisa web geral.

O que o Yahoo opera de forma independente:

- **Yahoo News** — equipa editorial própria + classificação própria.
- **Yahoo Finance** — dados próprios + classificação própria.
- **Yahoo Sports** — conteúdo próprio + classificação própria.
- **Yahoo Mail** — produto próprio.
- **Yahoo Answers** — plataforma histórica de perguntas e respostas; menos ativa desde os anos 2020.
- **Rastreador do Yahoo** (Yahoo! Slurp / `Y!J-ASR` / rastreador do Yahoo! Pipes) — o Yahoo rastreia alguns URL de forma independente do Bingbot.

## Como otimizar para a pesquisa web do Yahoo

Se já otimizou para o Bing (veja `bing-indexnow.en.md`), já percorreu 90 % do caminho para a pesquisa web do Yahoo.

### Os 90 % partilhados

A pesquisa web do Yahoo usa o índice do Bing. Os fatores de classificação sobrepõem-se. Backlinks, qualidade do conteúdo, sinais do tipo E-E-A-T, HTTPS, compatibilidade com dispositivos móveis, dados estruturados, velocidade da página — tudo é partilhado com o Bing.

Otimize estes pontos e fica bem classificado nos dois.

### Os 10 % específicos do Yahoo

O que muda:

- **Idade do domínio** — o algoritmo antigo do Yahoo dava mais peso à idade do domínio do que o Bing ou o Google. Os domínios mais antigos ainda têm uma ligeira vantagem.
- **Domínios `.com` / `.net`** — historicamente, o Yahoo favorecia certos domínios de topo. Continua a ser um fator menor.
- **Correspondência exata em título + URL** — o Bing já pondera a correspondência exata; o Yahoo pondera-a mais.
- **Integrações de produtos do Yahoo** — ser citado no Yahoo News ou no Yahoo Finance aumenta a visibilidade na pesquisa web do Yahoo.
- **Rastreador Yahoo Slurp** — parte do rastreio do Yahoo usa o agente próprio `Y!J-ASR`. Não o bloqueie no `robots.txt`.

### SEO para o Yahoo News

O Yahoo News é um produto separado, com pipeline editorial e de classificação próprios.

Para ser destacado:

- **Submeta ao Yahoo News** através do Yahoo News Publisher ([Yahoo News Publisher](https://partner.yahoo.com/)).
- **Notícias originais / comunicados de imprensa** — o Yahoo News prefere fontes originais, não agregadores.
- **Assinatura do autor** — o Yahoo News dá muito peso à assinatura do autor.
- **Atualidade** — a frescura importa; as publicações mais antigas perdem peso.
- **Autoridade da marca** — as fontes de notícias consolidadas ganham mais visibilidade.

### SEO para o Yahoo Finance

O Yahoo Finance é semelhante:

- **Cobertura por símbolo bolsista (ticker)** — se o seu conteúdo tratar de uma empresa cotada, o Yahoo Finance pode ligar para si.
- **Análise financeira original** — o Yahoo Finance cita analistas.
- **Comunicados de imprensa** — o Yahoo Finance é uma das maiores redes de distribuição de PR.

### SEO para o Yahoo Answers (histórico)

O Yahoo Answers era uma plataforma de perguntas e respostas com elevada autoridade de domínio. Foi encerrado em 2021 (preservou-se um arquivo só de leitura). Os URL ainda são bem classificados para algumas pesquisas antigas — e as pesquisas com intenção «yahoo answers» podem ser valiosas em temas de nicho.

Não existe um sucessor do Yahoo Answers para efeitos de SEO.

## Os rastreadores do Yahoo

O Yahoo usa o **Yahoo! Slurp** (também conhecido como `Y!J-ASR` / `Mozilla/5.0 (compatible; Yahoo! Slurp;`) como rastreador. Parte do rastreio do Yahoo é independente do Bingbot; parte é partilhada.

### User agent do Yahoo! Slurp

```
Mozilla/5.0 (compatible; Yahoo! Slurp; http://help.yahoo.com/help/us/ysearch/slurp)
```

Permita no `robots.txt`:

```txt
User-agent: Yahoo! Slurp
Allow: /
```

Não bloqueie o Yahoo Slurp, ou as suas páginas podem passar despercebidas ao rastreador independente do Yahoo (embora o rastreador do Bing ainda as possa encontrar).

## IndexNow e Yahoo

O IndexNow é suportado pelo Bing. A pesquisa web do Yahoo corre sobre o índice do Bing, pelo que **as submissões via IndexNow são captadas automaticamente pelo Yahoo** — não é preciso fazer uma submissão separada.

Para o Yahoo News / Finance / Sports (produtos próprios do Yahoo), o IndexNow não ajuda diretamente. Submeta através da interface de Publisher do Yahoo correspondente.

## Yahoo Webmaster Tools — histórico

O Yahoo tinha o **Yahoo Site Explorer** como ferramenta para webmasters, encerrado em 2011, quando o acordo com o Microsoft Bing entrou em vigor. Atualmente não existe uma ferramenta para webmasters exclusiva do Yahoo.

Para a pesquisa web do Yahoo (baseada no Bing), use o **Bing Webmaster Tools** (veja `bing-indexnow.en.md`). Para o Yahoo News, submeta através do Yahoo News Publisher.

## Lista de verificação rápida do Yahoo

- [ ] Otimize para o Bing (BWT + IndexNow + fatores de classificação do Bing). A web do Yahoo acompanha.
- [ ] Permita o Yahoo! Slurp no `robots.txt`.
- [ ] Para ter visibilidade no Yahoo News, submeta ao Yahoo News Publisher.
- [ ] Para ter visibilidade no Yahoo Finance, distribua comunicados de imprensa pelos canais de PR aprovados do Yahoo Finance.
- [ ] Acompanhe o tráfego do Yahoo na análise web — o tráfego de pesquisa do Yahoo é pequeno, mas valioso.

## Yahoo vs Bing vs Google — num relance

| Dimensão | Yahoo | Bing | Google |
| --- | --- | --- | --- |
| Índice | o do Bing (desde 2009) | o do Bing | o do Google |
| Rastreador | Yahoo! Slurp + Bingbot | Bingbot | Googlebot |
| Ferramenta para webmasters | nenhuma (use o BWT) | Bing Webmaster Tools | Google Search Console |
| Suporte para IndexNow | ✅ (via Bing) | ✅ | ❌ |
| Notícias | Yahoo News (próprio) | Microsoft News | Google News |
| Finanças | Yahoo Finance (próprio) | MSN Money | Google Finance (descontinuado) |
| Peso da idade do domínio | Maior | Médio | Médio |
| Quota de mercado (2.º trim. de 2026) | ~1,5 % global | ~3,5 % | ~91 % |

## Para onde ir a partir daqui

O Yahoo Search corre sobre o índice do Bing, por isso veja também [Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow), [DuckDuckGo](https://x-cmd.com/seo/duckduckgo), [Yandex](https://x-cmd.com/seo/yandex), [Baidu](https://x-cmd.com/seo/baidu), [Shenma](https://x-cmd.com/seo/shenma) e [Sogou](https://x-cmd.com/seo/sogou).

## Fontes e recursos oficiais

- **[Yahoo Search](https://search.yahoo.com/)**
- **[Yahoo Help — Slurp](https://help.yahoo.com/kb/SLN22600.html)**
- **[Yahoo News Publisher](https://partner.yahoo.com/)**
- **[Bing Webmaster Tools (para a web do Yahoo)](https://www.bing.com/webmasters)**
- **[Parceria Bing + Yahoo (Wikipedia)](https://en.wikipedia.org/wiki/Yahoo!_Search#Microsoft_partnership)**
