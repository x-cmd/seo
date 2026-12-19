---
x-title: SEO no Baidu — busca em chinês, registro ICP e Baidu Search Resource Platform
x-desc: >-
  O Baidu é o mecanismo de busca dominante em chinês e detém ~75% do mercado
  de busca em chinês em 2026. Sites da China continental precisam do registro
  ICP. A Baidu Search Resource Platform (ziyuan.baidu.com) serve para enviar
  sitemap e URLs manualmente.
x-sidebar: SEO no Baidu
x-keywords: baidu seo, baidu search resource platform, registro icp, baidu spider, baidu zhanzhang
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'SEO no Baidu'
      inLanguage: 'pt-BR'
      about: 'Otimização para o mecanismo de busca Baidu'
---

# SEO no Baidu — busca em chinês, registro ICP e Baidu Search Resource Platform

O **Baidu** é o mecanismo de busca dominante em chinês e detém cerca de **75% do mercado de busca em chinês** em 2026. Para conteúdo em chinês voltado à China continental, o Baidu é o mecanismo de busca padrão — o Google está bloqueado na maior parte do país.

O Baidu tem seus próprios fatores de ranqueamento, seus próprios rastreadores (Baiduspider / Baiduspider-image), sua própria ferramenta para webmasters (Baidu Search Resource Platform, 百度搜索资源平台) e seu próprio ecossistema de produtos (Baidu Tieba, Baike, Zhidao, Maps).

Este artigo trata do SEO específico do Baidu: como otimizar para o Baidu, os requisitos do registro ICP e no que o Baidu difere do Google.

> **TL;DR.** SEO no Baidu = registro ICP + conteúdo em chinês + Baidu Search Resource Platform + vínculos com os produtos do próprio Baidu. Indexação mais lenta que a do Google; favorece domínios mais antigos; dá muito peso a title / meta / densidade de palavras-chave; oferece suporte a Schema.org JSON-LD.

## Por que o Baidu?

- **~75% do mercado de busca em chinês** (StatCounter, 2º tri de 2026).
- **~50%+ do tráfego de busca da China continental** em volume de consultas.
- **Mecanismo de busca padrão nos navegadores em chinês.**
- **Forte investimento em recursos de IA** — Baidu Ernie, AI Overviews em chinês.

Se o seu público está na China continental ou fala chinês, o Baidu é o alvo principal. O público de Hong Kong, de Taiwan e de chineses no exterior também usa o Baidu, mas nesses casos o Google é uma segunda opção mais forte.

## Baidu vs Google — o que muda

O algoritmo do Baidu é parecido com o do Google na base (qualidade do conteúdo, backlinks, saúde técnica), mas com ênfases diferentes.

### Onde o Baidu difere do Google

- **Registro ICP obrigatório** para sites da China continental (caso contrário, os resultados de busca podem ser restringidos ou removidos).
- **Title e meta keywords pesam mais.** O Baidu historicamente leva em conta a tag `<meta name="keywords">` (que o Google ignora).
- **Densidade de palavras-chave** — o Baidu pesa a repetição de palavras-chave no corpo do texto mais que o Google.
- **Idade do domínio** — o Baidu favorece domínios mais antigos mais que o Google.
- **Links de Tieba / Baike / Zhidao** — o Baidu ranqueia os próprios produtos mais alto nos resultados.
- **HTTPS** — obrigatório desde 2015.
- **Indexação lenta** — de 1 a 4 semanas para sites novos, contra 1–7 dias no Google.
- **Compatibilidade com dispositivos móveis** — tem regras próprias para mobile.

### Onde o Baidu concorda com o Google

- **Qualidade do conteúdo + sinais parecidos com E-E-A-T** (o Baidu tem sua própria versão, às vezes chamada de "搜索结果质量").
- **Backlinks** — qualidade e quantidade.
- **Dados estruturados** — o Baidu aceita Schema.org JSON-LD.
- **Mobile** — é preciso ser compatível com dispositivos móveis.
- **Velocidade da página** — incluindo o framework MIP do próprio Baidu (em grande parte descontinuado em 2026, substituído pelas Accelerated Mobile Pages padrão).
- **Sitemap** — sitemaps XML são aceitos.

## Registro ICP (备案)

Para servidores na China continental, a China exige um **registro ICP** (备案, "bei'an") junto ao Ministério da Indústria e Tecnologia da Informação (MIIT).

Sem o registro ICP:

- Sites servidos por servidores da China continental podem ser bloqueados pelos provedores de internet chineses.
- O Baidu pode suprimir sites não registrados nos resultados de busca.
- A Apple exige o registro ICP para que desenvolvedores de apps de fora da China distribuam apps no país.

Como fazer o registro:

1. Hospede seu site em um servidor da China continental (Aliyun, Tencent Cloud etc.).
2. Cadastre-se no provedor de hospedagem.
3. Envie o registro pelo portal do provedor de hospedagem — ele faz a solicitação ao MIIT em seu nome.
4. Aguarde de 7 a 20 dias pela aprovação.
5. Adicione o número ICP ao rodapé do seu site (obrigatório).

Dois tipos:

- **ICP备案** (bei'an) — obrigatório para todos os sites servidos a partir da China.
- **公安备案** (gongan bei'an) — obrigatório para sites com conteúdo gerado por usuários (fóruns, comentários).

Para servidores no exterior (Hong Kong, Singapura, EUA), o registro ICP **não** é obrigatório. O Baidu ainda vai indexar seu site, mas você pode ter menos vantagem competitiva que os sites hospedados na China.

## Baidu Search Resource Platform

A **[百度搜索资源平台](https://ziyuan.baidu.com/)** é a ferramenta gratuita do Baidu para webmasters. É o equivalente ao Google Search Console + Bing Webmaster Tools.

### Configuração

1. Acesse a [百度搜索资源平台](https://ziyuan.baidu.com/).
2. Entre com uma conta do Baidu (百度账号).
3. Verifique seu site por meio de:
   - **Arquivo HTML** — `baidu_verify_*.html` na raiz.
   - **Meta tag** — `<meta name="baidu-site-verification" content="...">`.
   - **CNAME de DNS** — registro de verificação específico do Baidu.
4. Depois de verificado, a coleta de dados começa em 24 a 72 horas.

### Rotina diária / semanal

1. **数据监控** → consultas de busca, páginas indexadas, erros de rastreamento.
2. **链接提交** → enviar sitemap, envio manual de URL, envio por API.
3. **抓取诊断** → status do rastreador, verificação do robots.txt.
4. **搜索展现** → aparência nas SERPs, resultados avançados.
5. **移动适配** → teste de compatibilidade com dispositivos móveis.
6. **百度站长工具** → análise de backlinks, análise de palavras-chave.

## Enviando URLs ao Baidu

O Baidu oferece quatro formas de enviar URLs:

### 1. Envio de sitemap

O mesmo formato de sitemap XML do Google / Bing. Envie pela ferramenta de sitemap da Baidu Search Resource Platform.

### 2. Envio manual

Na Search Resource Platform, cole uma única URL ou até 20 URLs. Use com moderação — para conteúdo novo importante.

### 3. Envio por API

```sh
curl -X POST "https://ziyuan.baidu.com/linksubmit/jsonandsubmit" \
  -d 'site=example.com&token=YOUR_TOKEN&type=original' \
  -F "urls[]=https://example.com/new-page-1" \
  -F "urls[]=https://example.com/new-page-2"
```

Limites: 1.000 URLs por envio; 10 envios por dia por site.

### 4. Envio automático (snippet JS)

O Baidu fornece um snippet de JavaScript para incorporar às suas páginas, que envia as URLs ao Baidu conforme os usuários as visitam.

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

Esse é o mecanismo de "envio automático" mais fácil para o Baidu — cada visualização de página coloca a URL na fila do Baidu.

## Fatores de ranqueamento específicos do Baidu

### Conteúdo

- **Title** — o sinal on-page de maior peso. Inclua a palavra-chave principal.
- **Meta description** — o Baidu a considera (o Google não a usa para ranqueamento).
- **Meta keywords** — o Baidu as lê (o Google as ignora).
- **H1 / H2 / H3** — a estrutura importa.
- **Densidade de palavras-chave** — 2–3% é a faixa ideal histórica (o Google ignora isso).
- **Conteúdo original** — o Baidu penaliza conteúdo copiado (scraping) ou agregado.
- **Presença em Baidu Tieba / Baike / Zhidao** — ter páginas relevantes nos produtos do Baidu pode impulsionar seu site de forma indireta.

### Técnico

- **Registro ICP** — para a China continental.
- **HTTPS** — obrigatório.
- **Compatível com dispositivos móveis** — obrigatório.
- **Velocidade da página** — o framework MIP (mobile instant page) do Baidu está em grande parte descontinuado em 2026.
- **Dados estruturados** — o Baidu aceita Schema.org JSON-LD; também aceita schemas próprios (Baidu Tongyong, 百度通用).
- **Sitemap** — envie pela Search Resource Platform.

### Off-page

- **Backlinks** — qualidade e quantidade. O Baidu dá mais peso a backlinks de domínios chineses (`.cn`, `.com.cn`, `.com`) do que de domínios estrangeiros.
- **Texto âncora** — o Baidu pesa mais que o Google o texto âncora de correspondência exata.
- **Idade do domínio** — domínios chineses mais antigos ranqueiam melhor.

## Recursos de IA do Baidu

Em 2026, o Baidu oferece:

- **AI 摘要** — o equivalente ao AI Overview para consultas em chinês.
- **Baidu Ernie** — o LLM que serve de base ao Baidu.
- **AI Search** — interface de consulta baseada em chat.

Mesmo padrão do Google / DuckDuckGo: cite fontes de qualidade; conteúdo longo em chinês, de primeira mão, vence.

## Erros comuns de SEO no Baidu

- **Sem registro ICP** — sites hospedados fora da China não precisam dele, mas sites hospedados na China continental sem ICP ficam em desvantagem.
- **Conteúdo só em inglês voltado à China** — o Baidu ranqueia conteúdo em chinês mais alto. Traduza para o chinês simplificado e use palavras-chave em chinês simplificado.
- **Keyword stuffing no title** — `<title>SEO|SEM|PPC|...
  </title>` é penalizado.
- **Texto oculto** — usar a mesma cor para fundo e texto é penalizado.
- **Compra de links** — o Baidu pode suprimir o site.
- **Sitemap não enviado** — sem sitemap, o rastreador do Baidu pode deixar páginas passarem.
- **Sem presença em Tieba / Baike / Zhidao** — ter presença nos produtos do próprio Baidu ajuda de forma indireta.

## Checklist rápido do Baidu

Um checklist de 1 hora para sites voltados ao mercado chinês:

- [ ] Registro ICP obtido (servidores da China continental).
- [ ] Número ICP exibido no rodapé.
- [ ] Conta na Baidu Search Resource Platform criada.
- [ ] Site verificado via HTML / meta / DNS.
- [ ] Sitemap XML enviado.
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
| Registro ICP | Obrigatório (China continental) | Nenhum |
| Meta keywords | Consideradas | Ignoradas |
| Densidade de palavras-chave | Considerada | Ignorada |
| Idade do domínio | Considerada | Peso leve |
| Tieba / Baike | Produtos próprios ranqueiam alto | N/A |
| Sitemap | ✅ | ✅ |
| Dados estruturados | Schema.org + específicos do Baidu | Schema.org |
| Velocidade de indexação | 1–4 semanas (lenta) | 1–7 dias |
| Recursos de IA | AI 摘要 + Ernie | AI Overviews + Gemini |
| Participação de mercado (2º tri 2026) | ~75% em chinês | ~91% global |

## Para onde ir daqui

Os primos do Baidu no universo chinês são o [Shenma](https://x-cmd.com/seo/shenma) e o [Sogou](https://x-cmd.com/seo/sogou).

## Fontes e recursos oficiais

- **[Baidu Search Resource Platform](https://ziyuan.baidu.com/)**
- **[Baidu Tieba](https://tieba.baidu.com/)**
- **[Baidu Baike](https://baike.baidu.com/)**
- **[Baidu Zhidao](https://zhidao.baidu.com/)**
- **[Baidu Maps](https://map.baidu.com/)**
- **[Informações sobre o registro ICP (Aliyun)](https://help.aliyun.com/knowledge_detail/31745.html)**
- **[Baidu Search Help (zh)](https://help.baidu.com/question?prod_en=zhidao)**
