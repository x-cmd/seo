---
x-title: SEO para o Shenma — o buscador mobile do UC Browser para usuários mobile chineses
x-desc: >-
  O Shenma (神马) é o buscador chinês focado em dispositivos móveis do UC
  Browser / Alibaba. Tem peso relevante nos aparelhos móveis da China, com
  fatores de ranqueamento próprios e um sistema de anúncios no estilo AdRank.
  Como otimizar para o Shenma.
x-sidebar: SEO para o Shenma
x-keywords: shenma seo, busca shenma, uc browser, m.shenma, sm.cn, seo mobile china
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'SEO para o Shenma'
      inLanguage: 'pt-BR'
      about: 'Otimização para o buscador Shenma'
---

# SEO para o Shenma — o buscador mobile do UC Browser para usuários mobile chineses

O **Shenma (神马)** é o buscador chinês focado em dispositivos móveis operado pelo **UC Browser** (hoje parte do Alibaba). Lançado em 2014, o Shenma nasceu da barra de busca padrão que o UC Browser já tinha e hoje funciona como um produto de busca independente nos dispositivos móveis da China.

O Shenma é relevante porque **o UC Browser é um dos navegadores mobile mais populares da China**, principalmente em aparelhos Android de entrada e nas cidades de segundo e terceiro nível (tier-2/tier-3). Os resultados de busca mobile do Shenma são agregados de várias fontes (incluindo o ecossistema do próprio Alibaba e índices de terceiros).

Este artigo cobre o SEO específico do Shenma: como otimizar para ele, no que ele difere do Baidu e quais são os passos práticos para ranquear no mobile na China.

> **Resumo.** SEO para o Shenma = SEO mobile-first para usuários chineses. Agrega resultados de várias fontes; favorece páginas otimizadas para mobile; integra-se ao ecossistema do Alibaba (UC, Alipay); não tem ferramenta própria para webmasters — use o Baidu Search Resource Platform e o Google Search Console (o Shenma lê o Googlebot).

## Por que o Shenma?

- **Um dos principais buscadores mobile da China.** O UC Browser é o navegador padrão em muitos aparelhos Android de entrada e intermediários na China.
- **Apoiado pelo Alibaba.** Integração profunda com o ecossistema do Alibaba: UC Browser, Alipay, Taobao / Tmall, 1688.
- **Resultados agregados.** Reúne dados de várias fontes (rastreamentos semelhantes aos do Google, APIs de parceiros).
- **Recursos de IA.** AI 智能回答 (respostas de IA) desde 2024.

Para o público mobile chinês, o Shenma tem peso. No desktop, ele fica mais abaixo; para chineses que vivem no exterior, é menos relevante.

## Shenma vs Baidu — o que muda

O algoritmo e os fatores de ranqueamento do Shenma se sobrepõem aos do Baidu (é um buscador em chinês com um público parecido), mas com ênfases distintas:

### Onde o Shenma difere do Baidu

- **Mobile-first.** O Shenma é só mobile; o ranqueamento no desktop não importa.
- **Índice agregado.** Reúne páginas rastreadas pelo Googlebot (o Shenma lê o índice do Google), Baidu Tieba / Baike e APIs de parceiros.
- **Peso do ecossistema do Alibaba.** Páginas com links vindos do Taobao / Tmall / 1688 / Alipay ranqueiam melhor.
- **Integração com o UC Browser.** Barra de busca padrão; páginas feitas para o UC Browser ranqueiam bem.
- **Sem ferramenta própria para webmasters.** Diferente do ziyuan.baidu.com do Baidu, o Shenma não tem uma ferramenta pública para webmasters.

### Onde o Shenma concorda com o Baidu

- **Compatibilidade com mobile é obrigatória.**
- **HTTPS recomendado.**
- **Dados estruturados** (Schema.org JSON-LD).
- **Registro ICP recomendado** (o Shenma também opera na China; o ICP ajuda no ranqueamento).
- **Integração com Tieba / Baike / Zhidao** (o Shenma puxa conteúdo desses sites).
- **Title + meta description** têm peso alto.

## Como otimizar para o Shenma

### SEO técnico mobile-first

O Shenma é só mobile. Garanta que:

- **O design seja responsivo / otimizado para mobile.** Use um único template responsivo, não um m.example.com separado.
- **Use AMP / frameworks de velocidade mobile.** A velocidade da página pesa mais no mobile.
- **Os alvos de toque tenham o tamanho certo.** No mínimo 48px.
- **Evite interstitials intrusivos.** Pop-ups que bloqueiam o conteúdo prejudicam o ranqueamento.
- **Use HTTPS.** Usuários mobile confiam mais em HTTPS.

### Conteúdo mobile

Usuários mobile querem um conteúdo diferente do dos usuários de desktop:

- **Parágrafos mais curtos.** 2 a 3 frases por parágrafo.
- **Listas com marcadores.** Listas fáceis de escanear.
- **CTAs claros.** Telefones, endereços, botões.
- **Informações locais.** Quem usa mobile costuma estar em movimento; inclua horário de funcionamento, localização e contato.
- **Orientação vertical.** Design mobile-first.
- **Sem Flash nem animações pesadas.** A capacidade de renderização no mobile é limitada.

### Integração com o ecossistema do Alibaba

Se o seu negócio está no ecossistema do Alibaba:

- **Abra uma loja no Taobao / Tmall.** As buscas do Taobao / Tmall aparecem nos resultados do Shenma.
- **Anuncie no 1688** se você for atacadista.
- **Conta empresarial no Alipay.** Gera confiança.
- **Compatibilidade com o UC Browser.** Teste seu site no UC Browser.

Isso impulsiona o ranqueamento no Shenma de forma indireta.

### A realidade do índice agregado

O Shenma agrega resultados. Para ranquear bem:

- **Otimize para o Google (GSC).** O Shenma lê o rastreamento do Google.
- **Otimize para o Bing (BWT + IndexNow).** O índice do Bing alimenta o Shenma por meio de parcerias.
- **Otimize para o Baidu.** Ter presença no Tieba / Baike / Zhidao também ajuda no Shenma.
- **Envie diretamente ao Shenma** pela API de parceiros (não oficial) — veja abaixo.

### Envio direto ao Shenma

O Shenma não tem uma ferramenta pública para webmasters como o Baidu ou o Google. Os métodos de envio são:

- **Envio de sitemap.** Naturalmente — o crawler do Shenma (Shenma-Slurp) lê o seu sitemap XML se ele estiver referenciado no robots.txt.
- **UC Browser PUSH JS.** Como o auto-push do Baidu: incorpore um snippet de JS que envia URLs para o índice do UC Browser.
- **Envio direto por API** (somente por convite). Alguns grandes parceiros têm acesso à API.
- **Canais de parceiros do Alibaba.** Se você é parceiro do Taobao / Tmall / 1688 / Alipay, use esses canais.

A maioria dos profissionais de SEO depende da otimização para Google / Baidu e da descoberta via sitemap para o Shenma.

## Fatores de ranqueamento específicos do Shenma

### Compatibilidade com mobile

O principal filtro do Shenma: a página precisa ser bem renderizada no mobile.

- **Design responsivo.**
- **Carregamento mobile rápido.** LCP < 3 s em 3G.
- **Sem rolagem horizontal no mobile.**
- **Texto legível sem dar zoom.**
- **Alvos de toque ≥ 48px.**

### Qualidade do conteúdo mobile

- **Títulos concisos.**
- **Parágrafos curtos.**
- **Multimídia.** Usuários mobile gostam de imagens e vídeos.
- **Relevância local.** Usuários mobile pesquisam por perto.

### Ecossistema do Alibaba

- **Anúncios no Taobao / Tmall / 1688.**
- **Integração com o Alipay.**
- **Marcação específica do UC Browser.**
- **Logística Cainiao** (para e-commerce).

### Sinais agregados

- **Ranqueamento do Googlebot** — o Shenma lê páginas rastreadas pelo Googlebot.
- **Ranqueamento do Bingbot** — o Shenma lê páginas rastreadas pelo Bing.
- **Baidu Tieba / Baike / Zhidao** — o Shenma agrega esse conteúdo.

## Recursos de IA do Shenma

Em 2024, o Shenma lançou o **AI 智能回答** (respostas de IA) — resumos gerados por IA no topo de algumas buscas, semelhantes ao AI Overviews do Google e ao AI 摘要 do Baidu.

O padrão é o mesmo: cite fontes de qualidade; conteúdo longo, de primeira mão e em chinês é o que vence.

## Erros comuns de SEO no Shenma

- **Design só para desktop.** O Shenma não vai ranquear você para usuários mobile.
- **Carregamento mobile lento.** LCP > 3 s em 3G derruba o ranqueamento.
- **Sem presença no ecossistema do Alibaba.** Se o seu negócio é voltado para a China, ter presença no Taobao / Tmall / Alipay ajuda de forma indireta.
- **Sem registro ICP.** Ajuda no ranqueamento se a hospedagem for na China continental.
- **Sem dados estruturados.** O Shenma é compatível com Schema.org; isso ajuda a obter rich results.
- **Conteúdo só em inglês.** Como o Baidu, o Shenma ranqueia melhor o conteúdo em chinês simplificado.

## Checklist rápido do Shenma

Um checklist de 1 hora:

- [ ] Design responsivo para mobile (um único template, sem subdomínio m.).
- [ ] LCP mobile < 3 s em 3G.
- [ ] Alvos de toque ≥ 48px.
- [ ] Sem interstitials intrusivos.
- [ ] HTTPS forçado.
- [ ] Sitemap XML referenciado no robots.txt.
- [ ] Snippet UC Browser PUSH JS instalado.
- [ ] Se a hospedagem for na China continental: registro ICP.
- [ ] Presença no ecossistema do Alibaba (Taobao / Tmall / 1688 / Alipay), se aplicável.
- [ ] Dados estruturados (JSON-LD).
- [ ] Conteúdo em chinês simplificado.
- [ ] Presença no Tieba / Baike / Zhidao para termos de marca.

## Shenma vs Baidu vs Google — em resumo

| Dimensão | Shenma | Baidu | Google |
| --- | --- | --- | --- |
| Plataforma | Somente mobile | Todas | Todas |
| Idioma | Chinês (simplificado) | Chinês | Global |
| Apoiado por | Alibaba / UC Browser | Baidu Inc. | Alphabet |
| Ferramenta para webmasters | Nenhuma (não oficial) | Search Resource Platform | Search Console |
| Índice | Agregado (Google, Bing, parceiros) | Próprio do Baidu | Próprio do Google |
| Compatível com mobile | Obrigatório | Obrigatório | Obrigatório |
| Recursos de IA | AI 智能回答 | AI 摘要 | AI Overviews |
| Registro ICP | Recomendado (se hospedado na China continental) | Obrigatório (se hospedado na China continental) | N/A |
| Posição de mercado | Top 3 no mobile chinês | Dominante na China | Dominante no mundo |

## Para onde ir daqui

O Shenma é um buscador entre vários. Os fundamentos estão em [Noções básicas de SEO](https://x-cmd.com/seo/seo-basics), [Google SEO + Search Console](https://x-cmd.com/seo/google-seo), [Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow), [Yahoo Search](https://x-cmd.com/seo/yahoo), [DuckDuckGo](https://x-cmd.com/seo/duckduckgo), [Yandex](https://x-cmd.com/seo/yandex), [Baidu](https://x-cmd.com/seo/baidu) e [Sogou](https://x-cmd.com/seo/sogou).

## Fontes e recursos oficiais

- **[Shenma Search](https://m.sm.cn/)**
- **[UC Browser](https://www.ucweb.com/)**
- **[Alibaba UC](https://www.alibabagroup.com/)**
- **[Documentação de SEO mobile do Shenma](https://m.sm.cn/static/seo-help.html)**
- **[Baidu Search Resource Platform (use para o Shenma)](https://ziyuan.baidu.com/)**
