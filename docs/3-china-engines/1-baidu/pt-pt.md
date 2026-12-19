---
x-title: SEO no Baidu — pesquisa em chinês, registo ICP e Baidu Search Resource Platform
x-desc: >-
  O Baidu é o motor de pesquisa dominante em chinês e detém ~75% do mercado
  de pesquisa em chinês em 2026. Os sites da China continental precisam do
  registo ICP. A Baidu Search Resource Platform (ziyuan.baidu.com) serve para
  submeter o sitemap e URLs manualmente.
x-sidebar: SEO no Baidu
x-keywords: baidu seo, baidu search resource platform, registo icp, baidu spider, baidu zhanzhang
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'SEO no Baidu'
      inLanguage: 'pt-PT'
      about: 'Otimização para o motor de pesquisa Baidu'
---

# SEO no Baidu — pesquisa em chinês, registo ICP e Baidu Search Resource Platform

O **Baidu** é o motor de pesquisa dominante em chinês e detém cerca de **75% do mercado de pesquisa em chinês** em 2026. Para conteúdo em chinês dirigido à China continental, o Baidu é o motor de pesquisa predefinido — o Google está bloqueado na maior parte do país.

O Baidu tem os seus próprios fatores de classificação, os seus próprios rastreadores (Baiduspider / Baiduspider-image), a sua própria ferramenta para webmasters (Baidu Search Resource Platform, 百度搜索资源平台) e o seu próprio ecossistema de produtos (Baidu Tieba, Baike, Zhidao, Maps).

Este artigo trata do SEO específico do Baidu: como otimizar para o Baidu, os requisitos do registo ICP e em que o Baidu difere do Google.

> **TL;DR.** SEO no Baidu = registo ICP + conteúdo em chinês + Baidu Search Resource Platform + ligações aos produtos do próprio Baidu. Indexação mais lenta do que a do Google; favorece domínios mais antigos; dá muito peso a title / meta / densidade de palavras-chave; suporta Schema.org JSON-LD.

## Porquê o Baidu?

- **~75% do mercado de pesquisa em chinês** (StatCounter, 2.º trimestre de 2026).
- **~50%+ do tráfego de pesquisa da China continental** em volume de consultas.
- **Motor de pesquisa predefinido nos navegadores em chinês.**
- **Forte investimento em funcionalidades de IA** — Baidu Ernie, AI Overviews em chinês.

Se o seu público está na China continental ou fala chinês, o Baidu é o alvo principal. O público de Hong Kong, de Taiwan e dos chineses no estrangeiro também usa o Baidu, mas nesses casos o Google é uma segunda opção mais forte.

## Baidu vs Google — o que muda

O algoritmo do Baidu é semelhante ao do Google na base (qualidade do conteúdo, backlinks, saúde técnica), mas com ênfases diferentes.

### Onde o Baidu difere do Google

- **Registo ICP obrigatório** para sites da China continental (caso contrário, os resultados de pesquisa podem ser restringidos ou removidos).
- **Title e meta keywords pesam mais.** O Baidu historicamente tem em conta a etiqueta `<meta name="keywords">` (que o Google ignora).
- **Densidade de palavras-chave** — o Baidu pondera a repetição de palavras-chave no corpo do texto mais do que o Google.
- **Idade do domínio** — o Baidu favorece domínios mais antigos mais do que o Google.
- **Ligações de Tieba / Baike / Zhidao** — o Baidu classifica os próprios produtos mais alto nos resultados.
- **HTTPS** — obrigatório desde 2015.
- **Indexação lenta** — de 1 a 4 semanas para sites novos, contra 1–7 dias no Google.
- **Compatibilidade com dispositivos móveis** — tem regras próprias para mobile.

### Onde o Baidu concorda com o Google

- **Qualidade do conteúdo + sinais semelhantes a E-E-A-T** (o Baidu tem a sua própria versão, por vezes chamada "搜索结果质量").
- **Backlinks** — qualidade e quantidade.
- **Dados estruturados** — o Baidu suporta Schema.org JSON-LD.
- **Mobile** — é preciso ser compatível com dispositivos móveis.
- **Velocidade da página** — incluindo o framework MIP do próprio Baidu (em grande parte descontinuado em 2026, substituído pelas Accelerated Mobile Pages padrão).
- **Sitemap** — os sitemaps XML são aceites.

## Registo ICP (备案)

Para servidores na China continental, a China exige um **registo ICP** (备案, "bei'an") junto do Ministério da Indústria e Tecnologia da Informação (MIIT).

Sem o registo ICP:

- Os sites servidos por servidores da China continental podem ser bloqueados pelos fornecedores de acesso à internet chineses.
- O Baidu pode suprimir sites não registados nos resultados de pesquisa.
- A Apple exige o registo ICP para que os programadores de apps de fora da China distribuam apps no país.

Como fazer o registo:

1. Aloje o seu site num servidor da China continental (Aliyun, Tencent Cloud, etc.).
2. Registe-se no fornecedor de alojamento.
3. Submeta o registo através do portal do fornecedor de alojamento — ele faz o pedido ao MIIT em seu nome.
4. Aguarde 7 a 20 dias pela aprovação.
5. Adicione o número ICP ao rodapé do seu site (obrigatório).

Dois tipos:

- **ICP备案** (bei'an) — obrigatório para todos os sites servidos a partir da China.
- **公安备案** (gongan bei'an) — obrigatório para sites com conteúdo gerado por utilizadores (fóruns, comentários).

Para servidores no estrangeiro (Hong Kong, Singapura, EUA), o registo ICP **não** é obrigatório. O Baidu continua a indexar o seu site, mas pode ter menos vantagem competitiva do que os sites alojados na China.

## Baidu Search Resource Platform

A **[百度搜索资源平台](https://ziyuan.baidu.com/)** é a ferramenta gratuita do Baidu para webmasters. É o equivalente ao Google Search Console + Bing Webmaster Tools.

### Configuração

1. Aceda à [百度搜索资源平台](https://ziyuan.baidu.com/).
2. Inicie sessão com uma conta Baidu (百度账号).
3. Verifique o seu site através de:
   - **Ficheiro HTML** — `baidu_verify_*.html` na raiz.
   - **Meta tag** — `<meta name="baidu-site-verification" content="...">`.
   - **CNAME de DNS** — registo de verificação específico do Baidu.
4. Depois de verificado, a recolha de dados começa em 24 a 72 horas.

### Rotina diária / semanal

1. **数据监控** → consultas de pesquisa, páginas indexadas, erros de rastreio.
2. **链接提交** → submeter sitemap, submissão manual de URL, submissão por API.
3. **抓取诊断** → estado do rastreador, verificação do robots.txt.
4. **搜索展现** → aspeto nas SERPs, resultados melhorados.
5. **移动适配** → teste de compatibilidade com dispositivos móveis.
6. **百度站长工具** → análise de backlinks, análise de palavras-chave.

## Submeter URLs ao Baidu

O Baidu oferece quatro formas de submeter URLs:

### 1. Submissão de sitemap

O mesmo formato de sitemap XML do Google / Bing. Submeta-o pela ferramenta de sitemap da Baidu Search Resource Platform.

### 2. Submissão manual

Na Search Resource Platform, cole um único URL ou até 20 URLs. Use com moderação — para conteúdo novo importante.

### 3. Submissão por API

```sh
curl -X POST "https://ziyuan.baidu.com/linksubmit/jsonandsubmit" \
  -d 'site=example.com&token=YOUR_TOKEN&type=original' \
  -F "urls[]=https://example.com/new-page-1" \
  -F "urls[]=https://example.com/new-page-2"
```

Limites: 1000 URLs por submissão; 10 submissões por dia por site.

### 4. Envio automático (snippet JS)

O Baidu disponibiliza um snippet de JavaScript para incorporar nas suas páginas, que envia os URLs ao Baidu à medida que os utilizadores os visitam.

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

Este é o mecanismo de «envio automático» mais fácil para o Baidu — cada visualização de página coloca o URL na fila do Baidu.

## Fatores de classificação específicos do Baidu

### Conteúdo

- **Title** — o sinal on-page de maior peso. Inclua a palavra-chave principal.
- **Meta description** — o Baidu tem-na em conta (o Google não a usa para classificação).
- **Meta keywords** — o Baidu lê-as (o Google ignora-as).
- **H1 / H2 / H3** — a estrutura importa.
- **Densidade de palavras-chave** — 2–3% é a faixa ideal histórica (o Google ignora isto).
- **Conteúdo original** — o Baidu penaliza conteúdo copiado (scraping) ou agregado.
- **Presença em Baidu Tieba / Baike / Zhidao** — ter páginas relevantes nos produtos do Baidu pode impulsionar o seu site de forma indireta.

### Técnico

- **Registo ICP** — para a China continental.
- **HTTPS** — obrigatório.
- **Compatível com dispositivos móveis** — obrigatório.
- **Velocidade da página** — o framework MIP (mobile instant page) do Baidu está em grande parte descontinuado em 2026.
- **Dados estruturados** — o Baidu suporta Schema.org JSON-LD; suporta também esquemas próprios (Baidu Tongyong, 百度通用).
- **Sitemap** — submeta-o pela Search Resource Platform.

### Off-page

- **Backlinks** — qualidade e quantidade. O Baidu dá mais peso a backlinks de domínios chineses (`.cn`, `.com.cn`, `.com`) do que de domínios estrangeiros.
- **Texto âncora** — o Baidu pondera mais do que o Google o texto âncora de correspondência exata.
- **Idade do domínio** — domínios chineses mais antigos classificam-se melhor.

## Funcionalidades de IA do Baidu

Em 2026, o Baidu disponibiliza:

- **AI 摘要** — o equivalente ao AI Overview para consultas em chinês.
- **Baidu Ernie** — o LLM que serve de base ao Baidu.
- **AI Search** — interface de consulta baseada em chat.

Mesmo padrão do Google / DuckDuckGo: cite fontes de qualidade; conteúdo longo em chinês, em primeira mão, vence.

## Erros comuns de SEO no Baidu

- **Sem registo ICP** — os sites alojados fora da China não precisam dele, mas os sites alojados na China continental sem ICP ficam em desvantagem.
- **Conteúdo só em inglês dirigido à China** — o Baidu classifica conteúdo em chinês mais alto. Traduza para chinês simplificado e use palavras-chave em chinês simplificado.
- **Keyword stuffing no title** — `<title>SEO|SEM|PPC|...
  </title>` é penalizado.
- **Texto oculto** — usar a mesma cor para o fundo e para o texto é penalizado.
- **Compra de ligações** — o Baidu pode suprimir o site.
- **Sitemap não submetido** — sem sitemap, o rastreador do Baidu pode falhar páginas.
- **Sem presença em Tieba / Baike / Zhidao** — ter presença nos produtos do próprio Baidu ajuda de forma indireta.

## Checklist rápida do Baidu

Uma checklist de 1 hora para sites dirigidos ao mercado chinês:

- [ ] Registo ICP obtido (servidores da China continental).
- [ ] Número ICP apresentado no rodapé.
- [ ] Conta na Baidu Search Resource Platform criada.
- [ ] Site verificado via HTML / meta / DNS.
- [ ] Sitemap XML submetido.
- [ ] Snippet JS de envio automático instalado.
- [ ] Todos os title + meta description em chinês simplificado.
- [ ] HTTPS forçado.
- [ ] Teste de compatibilidade com dispositivos móveis aprovado.
- [ ] Dados estruturados implementados (JSON-LD ou específicos do Baidu).
- [ ] 3+ backlinks de domínios chineses `.cn` / `.com.cn`.

## Baidu vs Google — num relance

| Dimensão | Baidu | Google |
| --- | --- | --- |
| Idioma | Chinês (simplificado) principal | Global |
| Registo ICP | Obrigatório (China continental) | Nenhum |
| Meta keywords | Consideradas | Ignoradas |
| Densidade de palavras-chave | Considerada | Ignorada |
| Idade do domínio | Considerada | Peso ligeiro |
| Tieba / Baike | Produtos próprios classificam-se alto | N/A |
| Sitemap | ✅ | ✅ |
| Dados estruturados | Schema.org + específicos do Baidu | Schema.org |
| Velocidade de indexação | 1–4 semanas (lenta) | 1–7 dias |
| Funcionalidades de IA | AI 摘要 + Ernie | AI Overviews + Gemini |
| Quota de mercado (2.º trim. 2026) | ~75% em chinês | ~91% global |

## Para onde ir a seguir

Os primos do Baidu no universo chinês são o [Shenma](https://x-cmd.com/seo/shenma) e o [Sogou](https://x-cmd.com/seo/sogou).

## Fontes e recursos oficiais

- **[Baidu Search Resource Platform](https://ziyuan.baidu.com/)**
- **[Baidu Tieba](https://tieba.baidu.com/)**
- **[Baidu Baike](https://baike.baidu.com/)**
- **[Baidu Zhidao](https://zhidao.baidu.com/)**
- **[Baidu Maps](https://map.baidu.com/)**
- **[Informações sobre o registo ICP (Aliyun)](https://help.aliyun.com/knowledge_detail/31745.html)**
- **[Baidu Search Help (zh)](https://help.baidu.com/question?prod_en=zhidao)**
