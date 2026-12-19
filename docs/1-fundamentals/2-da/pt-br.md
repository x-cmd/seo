---
x-title: O que é DA? Um guia em linguagem simples sobre o Domain Authority da Moz (e o DR da Ahrefs)
x-desc: >-
  DA (Domain Authority) é a nota de confiança de terceiros que a Moz dá aos
  sites, de 0 a 100. A nota parecida da Ahrefs se chama DR (Domain Rating).
  Esta página explica as duas em palavras simples, responde à dúvida mais
  comum de quem está começando ("DA é do Google?") e mostra como consultar
  o valor sem criar conta.
x-sidebar: O que é DA?
x-keywords: da, domain authority, moz da, dr, domain rating, ahrefs dr, autoridade de links, métricas de seo de terceiros, guia para iniciantes
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'O que é DA — Domain Authority da Moz e DR da Ahrefs explicados'
      inLanguage: 'pt-BR'
      about: 'Domain Authority e Domain Rating explicados de forma simples'
---

# O que é DA? Um guia em linguagem simples sobre o Domain Authority da Moz (e o DR da Ahrefs)

Vamos começar pela pergunta que você provavelmente digitou no buscador para chegar aqui:

**"DA é do Google?"**

A resposta é não. O DA **não** é uma nota do Google. Também não é do Bing, nem do Baidu, nem de nenhum mecanismo de busca. O DA é feito por uma empresa chamada [Moz](https://moz.com/) e existe desde meados dos anos 2000. A Ahrefs, outra empresa, faz uma nota parecida chamada DR.

Se você queria saber o que o Google pensa da autoridade do seu site, essa é outra pergunta — e o Google simplesmente não publica nenhuma nota de autoridade. (O Google já publicou o [PageRank](https://en.wikipedia.org/wiki/PageRank), o avô de todas essas notas, mas aposentou a barra pública de PageRank em 2016.) O mais próximo que o Google oferece é o **[Google Search Console](https://search.google.com/search-console)**, que mostra como o Google indexa seu site, quais consultas trazem tráfego e se você recebeu alguma ação manual — mas ele não entrega um número de "DA".

Então, quando alguém diz "meu DA é 35", está falando da nota da Moz para o site dessa pessoa, não do Google. Guarde essa distinção e o resto do artigo se encaixa.

## A versão de três segundos

Se for ler só um parágrafo, leia este.

**DA (Domain Authority) e DR (Domain Rating) são notas de confiança de terceiros, criadas por empresas de ferramentas de SEO.** Vão de 0 a 100, e quanto maior, melhor. Servem para comparar um site com outro dentro da mesma ferramenta, mas não são fatores diretos de ranqueamento — o Google não usa DA nem DR para decidir onde posicionar sua página. São aproximações grosseiras, construídas a partir do perfil de backlinks de cada site.

É só isso. O resto da página passa por cada peça em palavras simples.

## O que o DA realmente é, em palavras simples

DA significa **Domain Authority**. É um número de 0 a 100 que a [Moz](https://moz.com/) atribui a todo site que ela conhece. A ideia surgiu por volta de 2005, quando a empresa ainda se chamava "SEOmoz". É a nota original de autoridade de links — a maioria das outras notas desse segmento descende dela.

Ao calcular o seu DA, a Moz olha principalmente para duas coisas:

- **Quantos sites diferentes linkam para o seu.** Um link do `cnn.com` e um link do `mycousinsblog.com` contam, mas contam como **dois domínios de origem diferentes**, não como dois links. Então 100 links de um único site valem menos que 100 links de 100 sites diferentes.
- **Quão autoritativos são os sites que linkam para você.** Se os sites que apontam para você têm DA alto, isso eleva o seu DA mais do que links de sites com DA baixo. Um único link da BBC vale mil links de blogs aleatórios.

A Moz também incorpora alguns sinais menores — quão natural é o seu padrão de links, se o site tem sinais de spam —, mas a maior parte do DA é simplesmente "quantos sites linkam para você e quão bons eles são".

A maioria dos sites reais fica entre DA 10 e DA 70. Sites novos começam perto de 0. Sites de marcas consolidadas costumam ficar na faixa de 70 a 90. O DA 100 é reservado a sites como google.com ou facebook.com — sites para os quais praticamente todos os outros da web já apontam.

## O que é o DR e como ele se compara ao DA

DR significa **Domain Rating**. A [Ahrefs](https://ahrefs.com/) o lançou alguns anos depois do DA. A ideia geral é a mesma — uma nota de 0 a 100 que diz "quão forte é o perfil de backlinks deste site" —, mas com outra receita.

A maior diferença prática é que **o DR só conta links dofollow**. Um link "dofollow" é o tipo padrão — quando um site linka para outro sem adicionar nenhuma marcação especial, os mecanismos de busca o seguem como um voto de apoio. O oposto é o link **nofollow**, que diz aos mecanismos de busca "não conte isto como voto". O DR ignora completamente os links nofollow. O DA dá a eles crédito parcial.

O DR também olha para menos coisas — só quantos domínios de origem dofollow você tem e o DR desses domínios. Não considera tráfego. Não considera o texto âncora (as palavras clicáveis dentro do link). Não mistura nenhum sinal extra. Isso faz do DR uma métrica de grafo de links mais "pura" que o DA.

Na prática, as duas notas costumam cair na mesma faixa para um mesmo site, mas não batem exatamente. Um site antigo, que recebe links de lugares conhecidos, provavelmente vai bem nas duas. Um site com um perfil de links incomum — por exemplo, quase só assinaturas de fórum ou quase só menções na imprensa com nofollow — pode ter notas bem diferentes entre as duas ferramentas.

## Como funciona a escala de 0 a 100

Tanto o DA quanto o DR usam uma escala **logarítmica**. "Logarítmica" parece jargão, mas o significado prático é simples: **cada degrau é mais difícil que o anterior**.

Se você já ouviu falar da escala Richter para terremotos, já conhece uma escala logarítmica. Um terremoto de magnitude 5 não é 5 vezes maior que um de magnitude 1 — é cerca de 100.000 vezes maior. Cada degrau é maior que o anterior. A escala Richter é logarítmica.

O DA e o DR funcionam do mesmo jeito:

- Ir de DA 10 para DA 20 — alcançável em alguns meses com construção normal de backlinks.
- Ir de DA 30 para DA 40 — claramente mais difícil.
- Ir de DA 50 para DA 60 — mais difícil ainda.
- Ir de DA 70 para DA 80 — muito difícil.
- Ir de DA 80 para DA 90 — nível de elite, que só sites com cobertura massiva e constante alcançam.

Então, quando alguém diz "subimos nosso DR de 12 para 35 em seis meses", é um ganho relevante — um salto grande na faixa baixa e média. Quando alguém diz "subimos nosso DR de 78 para 82 em seis meses", é uma conquista muito maior, mesmo que o número tenha mudado só 4 pontos. O topo da escala se move em passos maiores que a base.

## Por que os dois números não batem

Se você consultar o mesmo site na Moz e na Ahrefs, provavelmente vai obter dois números diferentes. Há dois motivos.

**Elas enxergam partes diferentes da web.** A Moz tem seu próprio rastreador — o banco de dados se chama Mozscape e o rastreador é o Rogerbot. A Ahrefs também tem o dela, o AhrefsBot. Dois rastreadores, duas visões. Um site que um rastreador viu e o outro não só aparece em uma ferramenta. Um link que um rastreador achou e o outro não só conta em uma ferramenta.

**Elas usam fórmulas diferentes.** O DA incorpora alguns sinais além dos links brutos — coisas como a autoridade do site como um todo e a qualidade do padrão de links. O DR fica mais perto da contagem pura de links. Então, mesmo que as duas ferramentas vissem exatamente o mesmo conjunto de links, as notas não seriam iguais, porque a matemática é outra.

A conclusão prática é simples: **DA e DR servem para comparar sites dentro da mesma ferramenta, não entre ferramentas.** "Meu DR é maior que o do meu concorrente" é uma comparação útil. "Meu DA é 35 e o deles é 50, então eu ranqueio pior" não é uma inferência válida.

## Como consultar o DA ou o DR de qualquer site

Esta é a parte prática. Há quatro ferramentas que vale conhecer, em ordem de facilidade de uso.

### Ahrefs Website Authority Checker — sem login, só uma verificação humana

O jeito mais rápido e sem login de obter um número de DR é o **[Ahrefs Website Authority Checker](https://ahrefs.com/zh/website-authority-checker/)**. Ele só mostra o DR (a Ahrefs faz o DR, não o DA), mas é a consulta mais rápida e não custa nada.

Veja o que fazer:

1. Abra [ahrefs.com/zh/website-authority-checker](https://ahrefs.com/zh/website-authority-checker/) no navegador.
2. A página pede uma "verificação humana" — aquela caixa de "não sou um robô". Clique nela.
3. Digite um domínio como `example.com` no campo de entrada.
4. Aperte Enter.
5. Você verá o número de DR do domínio, mais algumas métricas relacionadas — quantos sites linkam para ele, como a quantidade de links evoluiu ao longo do tempo, os principais países de origem dos links, e assim por diante.

Sem conta. Sem cartão de crédito. Sem e-mail. A parte `/zh/` da URL abre a interface em chinês, que pode ser mais confortável para quem fala chinês. Se preferir inglês, basta remover o `/zh/` e acessar a página pela URL raiz.

Esta é a primeira parada recomendada para quase todo mundo — leva cerca de um minuto e entrega um número útil.

### Moz Domain Analysis — exige login, mostra o DA

A Moz, que inventou o DA, não tem consulta anônima gratuita. Para ver o DA, você precisa de uma conta na Moz.

A página a usar é o **[Moz Domain Analysis](https://moz.com/domain-analysis)**. Contas gratuitas da Moz têm um número pequeno de consultas por mês (até onde sabemos, cerca de 10 por mês). Contas pagas do Moz Pro têm consultas ilimitadas, além de acesso completo ao banco de dados de backlinks da Moz.

Se você já tem uma conta na Moz — gratuita ou paga —, faça login e consulte. Se não tem e só quer o número, o verificador da Ahrefs acima mostra o DR de graça. DA e DR são parecidos o bastante para que só o DR seja suficiente na maioria dos casos.

### Semrush Authority Score — exige login, o terceiro jogador

Se você já paga pelo Semrush, a métrica concorrente deles é o **[Semrush Authority Score](https://www.semrush.com/analytics/overview/)**, também de 0 a 100, combinando backlinks com alguns sinais adicionais. O Semrush também não oferece consulta anônima — é preciso um teste gratuito ou uma conta paga. Se você já paga pelo Semrush, vale usar o Authority Score como segunda opinião ao lado da Moz e da Ahrefs.

### Majestic Trust Flow e Citation Flow — plano gratuito parcial

O [Majestic](https://majestic.com/) é mais antigo que a Moz e a Ahrefs. As duas notas dele são o **Trust Flow** (qualidade dos links) e o **Citation Flow** (quantidade de links), cada uma de 0 a 100. Elas antecedem o DA e o DR em anos. O Majestic tem um [Site Explorer público gratuito](https://majestic.com/reports/site-explorer), mas a profundidade é limitada — consultas completas exigem login.

## O que a nota realmente significa (e o que não significa)

Esta é a parte que a maioria dos guias pula, e é a que mais importa.

O DA e o DR servem para **comparação relativa**, não como julgamento absoluto. Alguns exemplos de interpretações úteis e inúteis.

### Interpretações úteis

- "Meu DR foi de 12 para 35 em seis meses." Isso significa que seu perfil de backlinks cresceu bastante. Bom sinal.
- "Meu concorrente tem DR 65, o meu é DR 30." Existe uma distância significativa de links a fechar antes de competir no terreno do grafo de links. Planeje-se de acordo.
- "Meu DR é 70." Um filtro razoável para mercados de backlinks — a maioria dos vendedores de links "DR 50+" oferece sites dessa faixa.

### Interpretações inúteis

- "Meu DA é 35, então minhas páginas vão ranquear bem." Não. O DA não diz se sua página responde à consulta, quão rápido ela carrega, se é amigável para celular ou se o Google a considera confiável. O DA é um fator entre muitos.
- "Devo comprar backlinks baratos para subir meu DR." Comprar links de baixa qualidade para manipular o DR costuma ser contraproducente. O Google penaliza compra óbvia de links. E, mesmo quando funciona, não move o ponteiro tanto quanto você espera — o DR dá muito mais peso a links de DR alto do que a links de DR baixo.
- "DA 30 mais DR 50 é o mesmo que DA 50 mais DR 30." Não é. Cada ferramenta mede algo um pouco diferente, e a diferença diz algo sobre o grafo de links, não sobre o ranqueamento.

## Confusões comuns

Algumas coisas que costumam pegar as pessoas. Nenhuma é um impedimento — só vale saber.

**Sua nota pode mudar sem você fazer nada.** Tanto a Moz quanto a Ahrefs atualizam seus índices de links em ciclos contínuos. Um site pode oscilar de 2 a 5 pontos de DR para mais ou para menos em uma semana sem que ninguém ganhe ou perca um único link. Não entre em pânico com pequenas flutuações.

**Notas em cache mentem.** Alguns sites embutem na página inicial um selo de "DR / DA" que não é atualizado há meses. Sempre confira a data da métrica original ou simplesmente consulte de novo.

**O Spam Score é uma métrica separada da Moz.** A Moz mostra o [Spam Score](https://moz.com/learn/seo/spam-score) junto com o DA — uma nota separada de 0 a 100 que estima se um domínio parece spam. Um DA alto com um Spam Score alto é sinal de alerta — geralmente significa que o DA foi inflado por links de baixa qualidade. Use-o ao avaliar um domínio, não como detalhe de última hora.

**Nofollow versus dofollow importa.** O DR ignora totalmente os links nofollow. O DA dá a eles crédito parcial. Se o seu perfil de backlinks é quase todo nofollow (um monte de links de perfis de fórum, por exemplo), o DR vai parecer fraco enquanto o DA pode parecer saudável. As duas visões são úteis.

**A nota é do domínio raiz, não do subdomínio.** DA e DR pontuam domínios raiz. Um blog forte em `blog.example.com` contribui para a nota de `example.com`, não para uma nota própria de `blog.example.com`. Se você tem conteúdo em um subdomínio, o crédito vai para o domínio pai.

**O índice da Moz nem sempre é recente.** O rastreador da Moz é mais lento que o da Ahrefs. Se a Moz não rastreou seus links recentemente, seu DA pode ficar semanas atrás da realidade. O DR (da Ahrefs) tende a ser mais atualizado.

## Passo a passo: consultando um site

Digamos que você queira consultar o DR de `wikipedia.org`. Veja o que você faria na prática.

**Passo 1.** Acesse [ahrefs.com/zh/website-authority-checker](https://ahrefs.com/zh/website-authority-checker/) no navegador.

**Passo 2.** Clique na caixa "não sou um robô" para passar pela verificação humana. Em geral basta um clique.

**Passo 3.** Digite `wikipedia.org` no campo de entrada e aperte Enter.

**Passo 4.** Você verá o DR da Wikipédia — na casa dos 90, já que a Wikipédia é um dos sites mais linkados da internet — mais alguns números relacionados: quantos sites linkam para ela, como a quantidade de links evoluiu, os principais países de origem dos links, e assim por diante.

**Passo 5.** Esse é o seu DR. Pronto em menos de um minuto, sem conta.

Se você também quiser o DA especificamente, vá ao [Moz Domain Analysis](https://moz.com/domain-analysis), entre com uma conta da Moz, digite o mesmo domínio e veja o DA da Wikipédia. O DA da Wikipédia também é altíssimo (acima de 90), mas provavelmente um pouco diferente do DR — por causa das diferenças de índice e de fórmula vistas acima.

Essa é a consulta inteira. Para a maioria dos fins, só o DR basta. O DA acrescenta informação se você já tem uma assinatura da Moz.

## Comparação num relance

| Ferramenta | Métrica | Faixa da nota | Login? | Onde consultar |
| --- | --- | --- | --- | --- |
| Moz | DA (Domain Authority) | 0–100 | Sim — conta gratuita ou paga | [Moz Domain Analysis](https://moz.com/domain-analysis) |
| Ahrefs | DR (Domain Rating) | 0–100 | **Não** — só uma verificação humana | [Ahrefs Website Authority Checker](https://ahrefs.com/zh/website-authority-checker/) |
| Semrush | Authority Score | 0–100 | Sim — teste gratuito ou conta paga | [Semrush Analytics Overview](https://www.semrush.com/analytics/overview/) |
| Majestic | Trust Flow / Citation Flow | 0–100 cada | Parcial — plano gratuito limitado | [Majestic Site Explorer](https://majestic.com/reports/site-explorer) |

## Para onde ir daqui

DA e DR são úteis como uma leitura rápida da autoridade de um site — não são o objetivo em si. O trabalho de ranqueamento de verdade acontece no nível do mecanismo de busca. Se você está otimizando para o Google (de longe o maior mecanismo), o próximo texto a ler é [google-seo](https://x-cmd.com/seo/google-seo). Adicione os outros mecanismos conforme o seu público exigir.

Para as definições oficiais, estas são as páginas de origem:

- [Explicação do DA pela Moz](https://moz.com/learn/seo/domain-authority)
- [Explicação do DR pela Ahrefs](https://ahrefs.com/blog/domain-rating/)
- [Explicação do Spam Score pela Moz](https://moz.com/learn/seo/spam-score)

O artigo da Wikipédia sobre o [PageRank](https://en.wikipedia.org/wiki/PageRank) também vale a leitura — o PageRank foi a nota original do Google baseada em links, do fim dos anos 1990, e o DA, o DR e todas as outras métricas de autoridade desse segmento são seus descendentes espirituais.
