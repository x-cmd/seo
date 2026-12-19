---
x-title: Fundamentos de SEO — o que é e como sites pequenos são indexados
x-desc: >-
  Uma introdução prática ao SEO: o que os mecanismos de busca querem, o
  processo de rastreamento, indexação e ranqueamento, e como sites pequenos
  podem ser indexados rápido com sitemaps, robots.txt, dados estruturados e
  backlinks.
x-sidebar: Fundamentos de SEO
x-keywords: seo, otimização para mecanismos de busca, rastreamento, indexação, ranqueamento, sitemap, robots.txt, backlinks
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Fundamentos de SEO — o que é e como sites pequenos são indexados'
      inLanguage: 'pt-BR'
      about: 'Fundamentos de SEO para sites pequenos'
---

# Fundamentos de SEO — o que é e como sites pequenos são indexados

**SEO (Search Engine Optimization, otimização para mecanismos de busca)** é a prática de tornar as páginas web descobríveis, rastreáveis e indexáveis, e competitivas nos resultados de busca. Em sites pequenos, o foco costuma ser nos três primeiros pontos — garantir que os mecanismos de busca consigam **encontrar, ler e confiar** na página — antes de se preocupar em ficar em primeiro lugar em palavras-chave concorridas.

Esta página é o primeiro artigo da biblioteca de SEO e cobre os fundamentos. As orientações específicas de cada mecanismo estão nos artigos seguintes (Google, Bing, Yahoo, DuckDuckGo, Baidu, Shenma).

> **Resumo.** SEO = **Rastrear → Indexar → Ranquear**. Para ser indexado: envie um sitemap, escreva um `robots.txt` sensato, use dados estruturados (JSON-LD / Schema.org), consiga alguns backlinks de qualidade e espere. Com isso, sites pequenos costumam ser indexados em dias ou semanas.

## O que é SEO?

SEO é a prática de melhorar a visibilidade de uma página nos resultados orgânicos (não pagos). Tem três etapas:

1. **Rastreamento.** O rastreador de um mecanismo de busca (Googlebot, Bingbot, Baiduspider, …) baixa a página.
2. **Indexação.** O rastreador processa a página e a armazena no índice do mecanismo, organizado em torno de entidades e consultas.
3. **Ranqueamento.** Quando um usuário pesquisa, o mecanismo ordena as páginas indexadas por relevância + autoridade + atualidade + … e exibe os melhores resultados.

SEO é a prática de influenciar cada etapa. Rastreamento: garantir que a página seja acessível e rápida. Indexação: garantir que a página possa ser interpretada, tenha dados estruturados e receba links internos. Ranqueamento: construir autoridade com backlinks, qualidade do conteúdo e sinais de E-E-A-T.

## Como os mecanismos de busca funcionam — o pipeline

```mermaid
flowchart LR
  A[Páginas web<br/>+ sitemap] --> B[Rastreamento<br/>Googlebot / Bingbot / Baiduspider]
  B --> C[Análise<br/>HTML, CSS, JS, dados estruturados]
  C --> D[Indexação<br/>organizada por entidade / consulta]
  D --> E[Consulta<br/>busca do usuário]
  E --> F[Ranqueamento<br/>relevância + autoridade + atualidade]
  F --> G[SERP<br/>página de resultados]
```

Cinco etapas. O SEO atua em cada uma:

| Etapa | O que acontece | Alavanca de SEO |
| --- | --- | --- |
| **Rastreamento** | O rastreador baixa a página. | `robots.txt` permite, servidor rápido, sem links quebrados. |
| **Análise** | HTML / CSS / JS / imagens são analisados. | Marcação limpa, lazy-load de imagens, renderização no servidor para JS. |
| **Indexação** | A página é armazenada no índice. | Dados estruturados (JSON-LD / Schema.org), meta tags, sitemap. |
| **Ranqueamento** | A consulta é comparada com o índice; o algoritmo pontua as páginas. | Qualidade do conteúdo, backlinks, E-E-A-T, Core Web Vitals. |
| **EXIBIÇÃO** | Os melhores resultados aparecem para o usuário. | Tag title, meta description, elegibilidade para resultados enriquecidos. |

## Como sites pequenos são indexados rápido

O problema de SEO mais comum em sites pequenos é "minha página nova não aparece no Google". Aqui está o checklist.

### 1. Enviar um sitemap

Um **sitemap** é um arquivo XML que lista todas as URLs que você quer indexar. A maioria dos mecanismos de busca aceita sitemaps por meio de suas ferramentas para webmasters.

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

Onde enviar:

- **Google:** [Search Console](https://search.google.com/search-console) → Sitemaps.
- **Bing:** [Webmaster Tools](https://www.bing.com/webmasters) → Sitemaps.
- **Baidu:** [搜索资源平台](https://ziyuan.baidu.com/) → envio de sitemap.

### 3. Usar um `robots.txt` sensato

O `robots.txt` fica na raiz do seu domínio. Ele diz aos rastreadores o que eles podem baixar.

```txt
# Allow everything by default
User-agent: *
Allow: /

# Block the admin panel
Disallow: /admin/

# Sitemap location
Sitemap: https://example.com/sitemap.xml
```

Erros comuns:

- **Bloquear CSS / JS.** Os mecanismos de busca precisam deles para renderizar a página; bloquear prejudica o ranqueamento.
- **Bloquear o site inteiro.** É um erro de digitação fácil de cometer.
- **Não declarar o sitemap.** Adicione a linha `Sitemap:`.

### 4. Usar dados estruturados (JSON-LD / Schema.org)

Os dados estruturados ajudam os mecanismos de busca a entender a página. A maioria deles os usa para exibir resultados enriquecidos (acordeão de FAQ, card de artigo, card de produto).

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

Tipos comuns:

| Tipo | Uso |
| --- | --- |
| `Article` | Post de blog, notícia, texto editorial. |
| `Product` | Página de produto de e-commerce. |
| `FAQPage` | FAQ com várias perguntas e respostas. |
| `HowTo` | Instruções passo a passo. |
| `Organization` | Página inicial de empresa / projeto. |
| `BreadcrumbList` | Navegação por breadcrumbs. |
| `WebSite` + `SearchAction` | Caixa de busca do site nas SERPs. |

### 5. Conseguir backlinks

Backlinks são links de outros sites para o seu. São o sinal off-page de ranqueamento nº 1 para o Google e o Bing.

Para sites pequenos:

- **Enviar para diretórios.** Hacker News, Product Hunt, GitHub trending, o subreddit relevante, diretórios de nicho.
- **Guest posts.** Escreva para outros blogs do seu nicho com um link de volta.
- **Pesquisa original.** Publique dados ou análises que outros citem.
- **Imprensa / menções.** Anuncie lançamentos; responda a pedidos de jornalistas no HARO / Qwoted.

Evite:

- **Fazendas de links.** O Google as penaliza.
- **Links pagos.** As diretrizes do Google proíbem; podem levar a uma ação manual.

### 6. Esperar — e verificar a cobertura

Depois de enviar um sitemap, espere:

- **Google:** de 1 a 7 dias para sites pequenos. Mais rápido se a página tiver links internos e externos.
- **Bing:** em muitos casos mais rápido que o Google (de horas a dias).
- **Baidu:** o mais lento; de 1 a 4 semanas para sites novos. O Baidu também exige um ICP备案 (registro chinês) para alguns tipos de conteúdo.

Verifique a cobertura na ferramenta para webmasters de cada mecanismo. Veja os artigos de cada mecanismo para a URL exata.

## Fatores de ranqueamento — o que realmente importa

Uma lista para 2026 (centrada no Google; Bing e Baidu têm fatores parecidos, mas não idênticos):

### Conteúdo

- **Qualidade + originalidade.** Conteúdo longo e original ganha.
- **E-E-A-T.** Experience, Expertise, Authoritativeness, Trustworthiness (experiência, especialização, autoridade, confiabilidade). Especialmente importante em temas YMYL (Your Money or Your Life).
- **Atualidade.** O mais novo é melhor em consultas sensíveis ao tempo.
- **Correspondência com a intenção de busca.** A página responde à consulta?

### Técnico

- **Core Web Vitals.** LCP (Largest Contentful Paint), INP (Interaction to Next Paint), CLS (Cumulative Layout Shift). Todos precisam estar "Bom" para competir.
- **Compatível com dispositivos móveis.** Indexação mobile-first desde 2018.
- **HTTPS.** Obrigatório desde 2014.
- **Dados estruturados.** Ajudam nos resultados enriquecidos.

### Off-page

- **Backlinks.** O fator off-page nº 1.
- **Menções à marca.** Até menções sem link contam.
- **Autoridade de domínio.** Acumulada ao longo dos anos.

### Sinais do usuário

- **CTR nas SERPs.** Title e meta description importam.
- **Tempo de permanência.** Se os usuários voltam logo para a SERP (pogo-sticking), a página ranqueia pior.
- **Taxa de rejeição.** Sinal parecido.

## Erros de SEO comuns em sites pequenos

- **Sem links internos.** As páginas não se referenciam; os rastreadores não as encontram.
- **Renderização somente em JavaScript.** Os rastreadores veem uma página vazia. Use renderização no servidor ou pré-renderização.
- **Páginas lentas.** Os Core Web Vitals importam; LCP > 2,5 s perde.
- **Conteúdo duplicado.** Várias URLs servindo o mesmo conteúdo. Use tags canonical.
- **Conteúdo raso.** Páginas com < 300 palavras raramente ranqueiam.
- **Comprar links.** Arriscado; pode levar a uma ação manual.
- **Keyword stuffing.** Esconde o conteúdo de verdade; é penalizado.
- **Esquecer o mobile.** A indexação mobile-first é real.
- **Sem dados estruturados.** Perde os resultados enriquecidos.
- **Indexação lenta.** Enviou um sitemap, mas não notificou o IndexNow / Bing.

## Ferramentas de que todo site pequeno precisa

| Ferramenta | Finalidade | Custo |
| --- | --- | --- |
| **Google Search Console** | Status de indexação, consultas, ações manuais. | Grátis |
| **Bing Webmaster Tools** | O mesmo, para o Bing. | Grátis |
| **Baidu Search Resource Platform** | O mesmo, para o Baidu. | Grátis |
| **IndexNow** | Envio instantâneo de URLs ao Bing, Yandex, Seznam e outros. | Grátis |
| **Lighthouse** | Core Web Vitals + auditoria de acessibilidade. | Grátis, no Chrome |
| **PageSpeed Insights** | Lighthouse na nuvem. | Grátis |
| **Ahrefs / Semrush / Moz** | Pesquisa de backlinks e palavras-chave. | Pago |
| **Screaming Frog** | Rastreia seu site; encontra links quebrados etc. | Freemium |
| **schema.org validator** | Valida dados estruturados. | Grátis |

## Checklist rápido — primeira indexação

Um checklist de 30 minutos para indexar um site novinho:

- [ ] O domínio está registrado e o DNS resolve.
- [ ] O site é servido por HTTPS.
- [ ] O `robots.txt` está na raiz e não bloqueia o site.
- [ ] Um `sitemap.xml` lista todas as páginas importantes.
- [ ] Cada página tem um `<title>` e um `<meta name="description">` únicos.
- [ ] Pelo menos um dado estruturado na página inicial.
- [ ] Google Search Console: verifique o domínio e envie o sitemap.
- [ ] Bing Webmaster Tools: verifique e envie o sitemap.
- [ ] Baidu Search Resource Platform: verifique e envie o sitemap.
- [ ] IndexNow: envie as URLs (indexação instantânea no Bing / Yandex / Seznam).
- [ ] Lighthouse: LCP < 2,5 s, INP < 200 ms, CLS < 0,1.

## Para onde ir daqui

A busca é só uma alavanca. O lado das métricas de "autoridade" é tratado em [DA / DR — Moz vs Ahrefs](https://x-cmd.com/seo/da), [Google SEO + Search Console](https://x-cmd.com/seo/google-seo), [Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow), [Yahoo Search](https://x-cmd.com/seo/yahoo), [DuckDuckGo](https://x-cmd.com/seo/duckduckgo), [Yandex](https://x-cmd.com/seo/yandex), [Baidu](https://x-cmd.com/seo/baidu), [Shenma](https://x-cmd.com/seo/shenma) e [Sogou](https://x-cmd.com/seo/sogou).

## Fontes e recursos oficiais

- **[Google Search Central](https://developers.google.com/search)**
- **[Bing Webmaster Tools](https://www.bing.com/webmasters)**
- **[IndexNow](https://www.indexnow.org/)**
- **[Schema.org](https://schema.org/)**
- **[Webmasters Stack Exchange](https://webmasters.stackexchange.com/)**
- **[MDN — `robots.txt`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Robots-Tag)**
