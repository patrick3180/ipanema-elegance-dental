# Estudo Técnico-Estratégico — Tecnologia do Site, SEO e Visibilidade em Busca por IA

**Site:** https://dracarlachristoph.com
**Para:** Patrick (dono)
**Data:** Julho/2026
**Escopo:** Explicar, em linguagem de dono, que tecnologia o site usa hoje, se isso ajuda ou atrapalha a ser encontrado no Google e nos buscadores de IA (ChatGPT, Perplexity, Claude, Gemini), quais são as alternativas, e qual seria o ideal.

> **Este documento é conceitual e comparativo.** Ele NÃO é o passo-a-passo de migração — esse plano está sendo escrito em separado. Aqui o objetivo é você entender o "porquê" antes de decidir o "como".

---

## Resumo em 30 segundos (para o dono ocupado)

- Seu site é uma **SPA (aplicativo de página única) em React** — um site moderno que se "monta sozinho" dentro do navegador do visitante usando JavaScript.
- Isso é ótimo para telas interativas (as landing pages, os botões de WhatsApp), mas é **ruim por natureza para quem lê o site sem rodar JavaScript** — e é exatamente isso que os robôs de busca por IA fazem.
- **Fato central e verificado (junho/2026): nenhum robô de busca por IA executa JavaScript.** GPTBot (ChatGPT), ClaudeBot, PerplexityBot e OAI-SearchBot baixam o HTML "cru" e param ali. Se o texto não está no HTML cru, para eles **o texto não existe**.
- Seu site já contornou isso nas páginas que importam para venda (serviços e landing pages), injetando um "resumo em HTML" que o robô lê. **Só o blog ficou de fora** — os robôs veem uma casca truncada, não o artigo.
- **Recomendação:** para máxima visibilidade em Google + IA, o padrão de 2026 para sites de conteúdo é **"static-first"** (conteúdo pronto no HTML), sendo o **Astro** o mais indicado para o seu caso. Ele entrega HTML pronto para o robô e ainda deixa você manter as partes interativas (WhatsApp, LPs) como "ilhas" de JavaScript. É o melhor dos dois mundos para um site que é **conteúdo + ferramenta de conversão**.

---

## 1. Que tecnologia meu site usa hoje?

Vamos traduzir cada peça para o mundo real.

### A analogia central: restaurante à la carte vs. buffet pronto

Imagine dois restaurantes:

- **Buffet pronto (site tradicional):** o cliente chega e a comida já está na bancada, pronta para servir. Basta pegar o prato. Rápido, e qualquer um consegue comer — inclusive alguém com pressa que não sabe cozinhar.
- **À la carte que monta na mesa (seu site hoje):** o cliente senta, e um chef vem à mesa montar o prato na frente dele, na hora. A experiência é sofisticada e personalizável — mas **se o cliente não tiver paciência (ou não puder esperar o chef), ele senta numa mesa vazia e vai embora achando que o restaurante não tem comida.**

Seu site hoje é o segundo tipo. O "chef que monta na mesa" é o JavaScript. Isso funciona lindamente para uma pessoa com um navegador moderno. Mas os robôs de busca por IA são exatamente aquele cliente sem paciência: eles chegam, veem a mesa vazia e vão embora.

### As peças da sua cozinha

| Peça | O que é, em português de dono | Analogia |
|------|-------------------------------|----------|
| **SPA (Single Page Application / Aplicativo de Página Única)** | Um tipo de site que carrega uma "casca" vazia uma vez e depois **desenha todo o conteúdo no próprio navegador** conforme você navega, sem recarregar a página. | O restaurante que monta o prato na sua mesa. |
| **React** | A "linguagem de montagem" que o chef usa para desenhar a interface. É a ferramenta mais popular do mundo para construir telas interativas. | O método de trabalho do chef. |
| **TypeScript** | O React com "revisão ortográfica e gramatical" ligada. Ajuda o programador a errar menos. Para você, é invisível — é só qualidade de bastidor. | A ficha técnica que evita o chef trocar sal por açúcar. |
| **Vite** | A ferramenta que "empacota" todo o código para ir para a internet de forma rápida e otimizada. | A logística que leva os ingredientes da cozinha até a mesa. |
| **Tailwind CSS + shadcn/ui** | O "kit de estilo e acabamento": cores, fontes, botões, espaçamentos. Define a aparência elegante do site. | A decoração, a louça e o padrão visual do restaurante. |
| **React Router** | Quem decide qual "página" mostrar (Home, Blog, Serviços) — **mas sem sair da mesma casca**; ele troca o conteúdo montado, não pede uma página nova ao servidor. | O maître que muda o cardápio na sua frente sem te levar a outra sala. |
| **Contentful** | Um "painel de textos" na nuvem onde os posts do blog ficam guardados. A Dra. Carla (ou o pipeline) escreve lá, e o site vai buscar. É um **CMS headless** ("gaveteiro de conteúdo sem vitrine própria"). | A despensa central de receitas, separada da cozinha. |
| **Vercel** | A empresa que **hospeda** o site (onde ele "mora" na internet) e o publica automaticamente toda vez que há uma atualização. Fica no data center de São Paulo (`gru1`). | O imóvel onde o restaurante funciona, com a equipe que abre as portas. |

### Que "tipo de site" é esse, então?

É um **site-aplicativo**: tecnicamente é um pequeno software que roda dentro do navegador. Ele é rápido e fluido para o usuário, e é ótimo para as partes "de aplicativo" (formulários, seletores, botões de WhatsApp com rastreamento, landing pages de anúncio). O preço disso: **o conteúdo só aparece depois que o JavaScript roda.** Guarde esta frase — é o eixo de todo o resto do estudo.

> Detalhe técnico confirmado no seu código: o arquivo `index.html` entrega literalmente `<div id="root"></div>` — uma **caixa vazia**. Todo o conteúdo é injetado depois por `/src/main.tsx` (o React). Quem não roda JavaScript vê a caixa vazia.

---

## 2. Isso é bom ou ruim para SEO e para os buscadores de IA me acharem?

Resposta curta: **é uma faca de dois gumes, e para conteúdo/blog o gume ruim é o que corta.**

### A tensão fundamental, em uma imagem

- **O que a SPA faz:** entrega uma casca vazia + um monte de JavaScript, e diz "monte você mesmo".
- **O que os robôs de busca querem:** um HTML já preenchido, com o texto todo lá dentro, pronto para ler.

Esses dois desejos brigam entre si. E o desempate depende de **quem é o robô**.

### Os três tipos de "leitor robô" e como cada um se comporta

| Leitor | Executa JavaScript? | O que ele vê no seu site hoje |
|--------|--------------------|-------------------------------|
| **Google (busca tradicional)** | **Sim**, mas com atraso e "orçamento" limitado, e **prefere** conteúdo já pronto no HTML | Consegue ver o conteúdo montado, mas gasta mais tempo/recurso e pode demorar a indexar. Nas páginas com fallback estático (serviços/LPs), ele já lê o texto de cara — por isso essas indexam bem. |
| **Robôs de busca por IA** (GPTBot/ChatGPT, ClaudeBot, PerplexityBot, OAI-SearchBot) | **NÃO. Nunca.** | Veem apenas o HTML cru. Onde há fallback, leem o resumo. **No blog, veem uma casca truncada.** |
| **Redes sociais** (WhatsApp, Facebook, LinkedIn ao gerar a "prévia" do link) | Não | Leem apenas as meta tags do HTML. |

### O fato que mais importa em 2026 (verificado por pesquisa web)

> **Nenhum crawler de busca por IA executa JavaScript.** Uma análise da Vercel/MERJ com **mais de 500 milhões de acessos do GPTBot** encontrou **zero** execução de JavaScript. GPTBot, ClaudeBot, PerplexityBot e OAI-SearchBot baixam o HTML e param ali.

Traduzindo para o negócio: quando alguém pergunta ao ChatGPT ou ao Perplexity *"qual dentista de Ipanema faz lentes de porcelana?"* ou *"quanto tempo dura um implante?"*, esses sistemas montam a resposta a partir do **HTML cru** das páginas que rastrearam. Se o conteúdo do seu blog **não está no HTML cru**, ele simplesmente **não entra na conversa** — mesmo que o texto exista e esteja excelente para um humano.

E o Google, embora execute JavaScript, **prefere** o conteúdo já no HTML: é mais rápido de indexar, mais confiável e não depende do "orçamento de renderização". Ou seja, HTML pronto ajuda **os dois mundos** ao mesmo tempo.

### Onde seu site está certo — e onde está furado

O seu site foi esperto e **já resolveu isso onde o dinheiro entra**:

- **Páginas de serviço e landing pages:** um script de build (`scripts/generate-static-meta.cjs`) injeta um **resumo em HTML de verdade** dentro daquela caixa `#root`, com o texto principal, as perguntas frequentes e os dados estruturados (Schema.org). O robô lê o resumo; o React depois "assume" por cima para o usuário humano. **Isso funciona** — por isso essas páginas indexam bem.

- **Blog (furo atual):** o script equivalente do blog (`scripts/generate-blog-html.js`) está **quebrado**. Ele gera "cascas" estáticas com o texto **cortado em cerca de 230 palavras**, sem o app React por cima, e ainda coloca um botão *"Ver artigo completo no site"* que aponta para a **própria página** (um beco sem saída). Confirmei no código: o conteúdo é literalmente truncado em `content.substring(0, 1500)` caracteres. Resultado prático: **para os robôs de IA, cada artigo do blog é um toco de duzentas palavras que termina abruptamente.** Todo o esforço de produção de conteúdo do blog está, do ponto de vista da busca por IA, quase invisível.

> **Conclusão da seção 2:** a arquitetura SPA não é "errada" — mas ela joga contra a visibilidade **por padrão**, e só não prejudica onde há o truque do fallback estático. As páginas de conversão têm o truque. O blog não tem. E o blog é justamente o tipo de conteúdo que os buscadores de IA mais consomem para responder perguntas.

---

## 3. Quais são as alternativas de tipo de site / tecnologia?

Existe um espectro. De um lado, "tudo pronto de antemão"; do outro, "tudo montado na hora". Vamos do mais simples ao mais complexo, sempre pensando no **seu** caso: um site pequeno, de **conteúdo + conversão**, com blog que muda e landing pages de anúncio.

### O espectro, do "buffet" ao "à la carte"

| Abordagem | Como funciona (em uma frase) | Analogia |
|-----------|------------------------------|----------|
| **(a) HTML estático puro** | Você escreve páginas prontas à mão, sem ferramentas. | Buffet montado à mão, prato por prato. |
| **(b) SSG — Gerador de Site Estático** (Astro, Eleventy, Hugo) | Uma ferramenta **gera todas as páginas prontas na hora de publicar**; o visitante recebe HTML pronto. | Cozinha industrial que pré-monta todos os pratos antes de abrir. |
| **(c) SSR / híbrido** (Next.js) | Um servidor **monta a página a cada visita** (ou usa cache), entregando HTML pronto sob demanda. | Chef que cozinha na hora, mas **na cozinha** (não na sua mesa), e te entrega o prato pronto. |
| **(d) SPA pura** (o site hoje) | O navegador monta tudo com JavaScript depois de receber uma casca vazia. | Chef que monta o prato **na sua mesa**. |

### Detalhando cada uma para um dono

#### (a) HTML estático puro
- **O que é:** páginas escritas à mão, sem sistema. Cada texto novo do blog é um arquivo criado manualmente.
- **SEO / IA:** perfeito — é HTML puro, o robô lê tudo.
- **Manutenção:** péssima para um blog ativo. Ninguém quer editar arquivo por arquivo, e a Dra. Carla não teria um painel para escrever.
- **Custo:** baixíssimo de hospedagem, altíssimo de trabalho manual.
- **Veredito:** ❌ Inviável para um blog que cresce toda semana.

#### (b) SSG — Gerador de Site Estático (Astro, Eleventy, Hugo)
- **O que é:** você mantém um painel de conteúdo (como o Contentful) e um sistema que, **no momento de publicar**, transforma tudo em páginas HTML prontas. O visitante — e o robô — recebem HTML completo, sem esperar JavaScript.
- **SEO / IA:** **excelente.** É a razão de existir dessa categoria. Todo o conteúdo já está no HTML cru; robôs de IA leem 100% do texto.
- **Manutenção:** ótima. A Dra. Carla continua escrevendo no painel; o site se regenera a cada publicação.
- **Custo:** baixo (hospedagem estática é barata, e a Vercel já cobre isso).
- **Nuance importante:** "estático" não quer dizer "sem interatividade". O **Astro**, em especial, permite ter **ilhas de interatividade** — pedaços de JavaScript (React, inclusive) apenas onde você realmente precisa: o botão de WhatsApp com rastreamento, o seletor da LP de prótese, o formulário. O resto da página é HTML puro e leve.
- **Veredito:** ✅ **A categoria ideal para o seu caso.** Astro é o nome mais indicado (detalhes na seção 4).

#### (c) SSR / híbrido (Next.js)
- **O que é:** um servidor que monta a página quando ela é pedida, entregando HTML pronto. O Next.js é o mais famoso e é da mesma empresa da sua hospedagem (Vercel).
- **SEO / IA:** **excelente** também — o robô recebe HTML pronto.
- **Manutenção:** boa, mas é uma ferramenta **mais pesada e mais complexa** do que você precisa. Next.js é feito para aplicações grandes (e-commerce, painéis logados, milhares de páginas dinâmicas). Para um site institucional + blog, é "usar um caminhão para levar uma caixa".
- **Custo:** um pouco maior e com mais partes móveis (precisa de servidor rodando, mais pontos de falha, builds mais lentos).
- **Veredito:** 🟡 Funcionaria bem para SEO/IA, mas é **mais complexidade do que o necessário**. Só se justificaria se o site fosse virar uma aplicação grande.

#### (d) Manter a SPA atual
- **O que é:** o que existe hoje, continuando a "tapar buracos" com fallbacks estáticos gerados por script.
- **SEO / IA:** **frágil.** Depende de manter, à mão, uma cópia estática de cada tipo de página. Já vimos o preço: o blog quebrou e ninguém percebeu por um tempo. Cada página nova precisa lembrar de refazer o truque, ou fica invisível para a IA.
- **Manutenção:** enganosa. Parece barata (não muda nada), mas cria uma **dívida escondida**: dois "mundos" para manter em sincronia (o React e o HTML estático espelhado). O próprio `CLAUDE.md` do projeto registra que já houve bugs sérios exatamente por essa duplicação (o layout do fallback não batia com o do React e causava "pulos" na tela).
- **Custo:** aparentemente zero, mas com risco recorrente de páginas ficarem invisíveis.
- **Veredito:** 🟡 Serve como remendo de curto prazo (consertar o blog), mas **não é uma base sólida** para máxima visibilidade em IA no longo prazo.

### Tabela-resumo do espectro

| Critério | HTML puro | **SSG (Astro)** | SSR (Next.js) | SPA atual |
|----------|:---------:|:---------------:|:-------------:|:---------:|
| Visibilidade no Google | ✅ Máxima | ✅ Máxima | ✅ Máxima | 🟡 Parcial (só onde há fallback) |
| Visibilidade em busca por IA | ✅ Máxima | ✅ Máxima | ✅ Máxima | ❌ Fraca (blog invisível) |
| Facilidade para a Dra. Carla escrever | ❌ Ruim | ✅ Ótima (mantém painel) | ✅ Ótima | ✅ Ótima |
| Manter partes interativas (WhatsApp, LPs) | ❌ Difícil | ✅ Sim (ilhas) | ✅ Sim | ✅ Sim |
| Simplicidade / poucos pontos de falha | ✅ Alta | ✅ Alta | 🟡 Média | 🟡 Média |
| Custo de hospedagem | ✅ Baixo | ✅ Baixo | 🟡 Médio | ✅ Baixo |
| Adequação ao **seu** site (conteúdo + conversão) | ❌ | ✅✅ **Ideal** | 🟡 Exagero | 🟡 Remendo |

---

## 4. Qual seria o ideal para máxima visibilidade em SEO e busca por IA?

### Recomendação clara

**Para máxima visibilidade em Google + buscadores de IA, o ideal é adotar a abordagem "static-first" (conteúdo pronto no HTML), e a ferramenta mais indicada para o seu caso é o Astro.**

Esse é o **consenso de 2026** para sites de conteúdo: entregar o texto já embutido no HTML, sem depender do visitante (ou do robô) rodar JavaScript.

### Por que Astro, em linguagem de dono

1. **Ele resolve o problema central de uma vez.** Com Astro, cada página do blog vira um HTML pronto no momento de publicar. O robô de IA que não roda JavaScript **lê o artigo inteiro** — não uma casca de 230 palavras. O buraco atual do blog deixa de existir por construção, não por remendo.

2. **Ele não te obriga a jogar fora a parte interativa.** Este é o ponto que faz o Astro ser o certo para *você* especificamente. Seu site **não é só conteúdo** — ele é também uma **ferramenta de conversão**: botões de WhatsApp com rastreamento de GCLID, 15+ landing pages de Google Ads, seletores interativos. O Astro usa o conceito de **"ilhas"**: a página inteira é HTML leve e pronto (ótimo para IA e velocidade), e apenas os pedaços que precisam de interatividade recebem JavaScript. Você pode inclusive **reaproveitar componentes React que já existem** dentro dessas ilhas. Ou seja: HTML pronto para o robô **e** interatividade para o cliente, sem escolher um ou outro.

3. **A Dra. Carla continua escrevendo no mesmo lugar.** O Contentful pode continuar sendo a "despensa" de conteúdo. O Astro busca os posts lá e gera as páginas prontas. O fluxo de trabalho dela (e o seu pipeline de blog) não precisa ser reinventado.

4. **Menos partes móveis do que Next.js.** Para um site do seu tamanho, o Astro é mais simples, mais leve e mais barato de operar do que uma solução de servidor completa. Você ganha a visibilidade máxima sem carregar a complexidade de uma aplicação corporativa.

5. **Velocidade como bônus.** Páginas static-first são naturalmente mais rápidas (menos JavaScript para o navegador processar). Isso ajuda os Core Web Vitals — a mesma métrica que os Sprints de performance do projeto vêm perseguindo — e a velocidade também é sinal de qualidade para o Google.

### A honestidade necessária: seu site é conteúdo **e** aplicativo

Seria desonesto recomendar "vira tudo estático e pronto". Seu site tem uma alma dupla:

- **Metade conteúdo** (Home, páginas de serviço, blog, versão em inglês) — quer ser encontrada. **Aqui o static-first é puro ganho.**
- **Metade aplicativo leve** (landing pages de anúncio, botões de WhatsApp rastreados, seletores) — quer converter. **Aqui você precisa de JavaScript pontual.**

É justamente por essa alma dupla que a resposta **não** é "HTML puro" (mataria a conversão) nem "manter a SPA" (mata a visibilidade do conteúdo). A resposta é o meio-termo inteligente: **static-first com ilhas de interatividade**, que é exatamente o que o Astro entrega. Você trata o conteúdo como conteúdo (pronto para o robô) e a interação como interação (JavaScript só onde importa).

### E o que fazer no curtíssimo prazo?

Independente da decisão de migrar, há uma ação de baixo custo e alto retorno: **consertar o fallback estático do blog** (`generate-blog-html.js`) para ele parar de truncar o texto em 230 palavras e passar a injetar o artigo completo dentro da `#root`, no mesmo padrão que já funciona nas páginas de serviço. Isso recupera a visibilidade do blog em IA **hoje**, enquanto a migração para Astro é avaliada com calma como o destino estrutural. *(O passo-a-passo desses dois caminhos é o outro entregável — este estudo fica no "porquê".)*

---

## Conclusão em uma frase

Seu site hoje é um **aplicativo que se monta no navegador** — elegante para o cliente, mas invisível para os robôs de IA que não rodam JavaScript; como esses robôs são cada vez mais a porta de entrada de pacientes, o caminho de máxima visibilidade é migrar o conteúdo para uma base **static-first (Astro)**, que entrega o texto pronto para o robô **e** preserva as ilhas de interatividade que fazem a conversão acontecer.
