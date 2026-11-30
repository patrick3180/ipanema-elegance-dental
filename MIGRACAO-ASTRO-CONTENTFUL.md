# Plano de Migração — Blog para Astro (mantendo o Contentful)

**Site:** https://dracarlachristoph.com
**Objetivo:** gerar **HTML estático de verdade** para o blog (~69 posts), para que buscadores e crawlers de IA (que **não executam JavaScript**) leiam o conteúdo completo — sem quebrar nada que já funciona.
**Fonte de conteúdo:** continua sendo o **Contentful** (o pipeline N8N e a revisão da Dra. Carla ficam **intactos**).
**Data:** Julho/2026
**Leitura:** o dono do site (visão geral, decisões) + quem for executar (dev/IA — detalhes técnicos).

---

## Glossário rápido (para o dono do site)

| Termo | O que significa, em português claro |
|---|---|
| **SPA (React)** | "Single Page Application". O site atual: o navegador baixa um "programa" em JavaScript que **monta a página no seu computador**. O robô que não roda JavaScript vê uma página quase vazia. |
| **Astro** | Um gerador de sites que **monta a página no servidor, durante o build**, e entrega HTML pronto. O robô vê o texto completo na hora. |
| **Build** | O momento em que o site é "compilado" antes de publicar. É aí que o Astro vai buscar os posts no Contentful e transformá-los em páginas prontas. |
| **Contentful (CMS)** | O painel onde os posts vivem. O N8N cria rascunhos lá; a Dra. Carla revisa e aprova lá. **Nada disso muda.** |
| **Rich text** | O formato em que o Contentful guarda o texto do post (com títulos, negritos, imagens). Precisa ser "traduzido" para HTML. |
| **Crawler de IA** | Robô do ChatGPT, Perplexity, Google IA etc. que lê o site. Hoje (jun/2026) **não executa JavaScript** → só vê HTML puro. |
| **Deploy hook** | Um "botão" (na verdade uma URL secreta) que, quando acionado, manda a Vercel reconstruir e publicar o site. Serve para republicar quando a Dra. Carla aprova um post novo. |

---

## 0. Diagnóstico do estado atual (o "por quê" em uma tela)

Hoje o blog funciona assim:

1. O site é um **SPA React**. A rota `/blog/:slug` (arquivo `src/pages/BlogPost.tsx`) busca o post no Contentful **no navegador do visitante**, via `getBlogPostBySlug()` (`src/services/contentful/queries.ts`), e monta a página com React.
2. Para tapar o buraco de SEO, existe um script de "pré-render": `scripts/generate-blog-html.js`. Ele gera um HTML estático em `dist/blog/[slug]/index.html`.
3. **O problema:** esse HTML estático é uma versão **degradada** — ele injeta apenas os **primeiros 1500 caracteres** do texto em **texto puro** (`content.substring(0, 1500)`), sem a formatação, sem as imagens do corpo, e com um botão "Ver artigo completo no site". Ou seja: o crawler de IA que não roda JS vê **um resumo truncado**, não o artigo inteiro.

**O que o Astro resolve:** ele renderiza o **artigo completo** (rich text → HTML de verdade, com títulos, listas, imagens, FAQ, JSON-LD) **no build**, gerando um `/blog/[slug]/index.html` que já é a página final. O visitante e o robô veem exatamente o mesmo conteúdo completo.

> **Boa notícia técnica:** o projeto **já tem** a peça mais difícil pronta. O arquivo `src/services/contentful/transformers.ts` já usa `@contentful/rich-text-html-renderer` (`documentToHtmlString`) com um conjunto rico de regras de renderização (títulos, listas, citações, imagens embutidas, links). Essa lógica roda igualmente bem no build do Astro. **Não vamos reinventar a renderização — vamos reaproveitá-la.**

---

## 1. Arquitetura-alvo — como o Astro busca o Contentful no build

### 1.1 Fluxo em uma frase

No **build**, o Astro chama a API do Contentful, recebe os ~69 posts, transforma o rich text de cada um em HTML, e escreve um arquivo HTML por post. A Vercel publica esses arquivos. Pronto: HTML estático real, sem JavaScript necessário para ler o conteúdo.

```
  BUILD (na Vercel, uma vez por publicação)
  ┌──────────────────────────────────────────────────────────────┐
  │  Astro                                                         │
  │    1. getEntries({ content_type: 'blogCarla' })  ── SDK/REST ─┼──► Contentful (cdn.contentful.com)
  │    2. para cada post:                                          │
  │         rich text (conteudo) ──► documentToHtmlString() ──► HTML
  │         + quickAnswerBox, keyTakeaways, faqStructured, PAA     │
  │         + JSON-LD (BlogPosting + FAQPage)                      │
  │    3. escreve dist/blog/<slug>/index.html  (HTML final)        │
  └──────────────────────────────────────────────────────────────┘
                              │
                              ▼
              Vercel publica  →  /blog/<slug>  (HTML puro, indexável)
```

### 1.2 As duas peças do Astro que usamos

**a) Content Collections (a "prateleira" de dados)**
O Astro tem um recurso chamado **content collections** com "loaders". Existe inclusive um loader oficial de Contentful, mas para o nosso caso — em que já temos uma camada de transformação madura (`transformers.ts`) — é mais simples e mais seguro usar um **loader inline** (uma função que chama o Contentful e devolve os posts já transformados). Assim reaproveitamos 100% da lógica atual e não ficamos reféns do formato do loader de terceiros.

**b) Rotas dinâmicas `[slug].astro` (a "fôrma" da página)**
Um único arquivo `src/pages/blog/[slug].astro` funciona como fôrma. A função especial `getStaticPaths()` diz ao Astro **quais** slugs existem (buscando a lista no Contentful) e o corpo do arquivo **como** renderizar cada um. O Astro roda a fôrma uma vez por slug e gera um HTML por post. As URLs ficam **idênticas** às de hoje (`/blog/:slug`), preservando o SEO.

### 1.3 Esqueleto de código (referência para o dev)

**Camada de dados — `src/lib/contentful.ts`** (Node, roda no build):
```ts
import { createClient } from 'contentful';
import { documentToHtmlString } from '@contentful/rich-text-html-renderer';
// Reaproveitar as MESMAS options de render de src/services/contentful/transformers.ts

const client = createClient({
  space: import.meta.env.CONTENTFUL_SPACE_ID,
  accessToken: import.meta.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getAllPosts() {
  const res = await client.getEntries({
    content_type: 'blogCarla',
    include: 10,          // traz assets/entradas embutidas (imagens do corpo)
    order: ['-sys.createdAt'],
    limit: 1000,
  });
  return res.items.map((item) => mapPost(item, res)); // mapPost = porte de transformBlogPostEntry
}

export async function getPostBySlug(slug: string) {
  const all = await getAllPosts();
  return all.find((p) => p.slug === slug) ?? null;
}
```

> **Cuidado com o dual-naming dos campos.** O `mapPost` deve replicar a tolerância que já existe hoje: `titulo` **ou** `title`, `resumo` **ou** `excerpt`, `conteudo` **ou** `content`, e o campo com typo `quickAnswerBoquickAnswerBoxx` como fallback de `quickAnswerBox`. Isso está tudo em `transformers.ts` e `types.ts` — é só portar.

**A fôrma — `src/pages/blog/[slug].astro`:**
```astro
---
import { getAllPosts } from '../../lib/contentful';
import BlogLayout from '../../layouts/BlogLayout.astro';

export async function getStaticPaths() {
  const posts = await getAllPosts();
  return posts.map((post) => ({ params: { slug: post.slug }, props: { post } }));
}

const { post } = Astro.props;   // já vem com content = HTML pronto
---
<BlogLayout {post}>
  <article set:html={post.content} />   {/* HTML completo do rich text */}
</BlogLayout>
```

O `BlogLayout.astro` monta `<head>` (title, meta description, canonical, Open Graph), os blocos de AI-Search (Quick Answer, Key Takeaways, FAQ, People Also Ask) e os **JSON-LD** (`BlogPosting` + `FAQPage`). Detalhe na Seção 3.

---

## 2. Estratégia de coexistência — duas opções (com recomendação)

O site tem muito mais que o blog: ~28 páginas de serviço, 15+ landing pages de Google Ads, o micro-site em inglês, tracking, a rota `/go/whatsapp`. **Não queremos arriscar tudo isso de uma vez.** Há dois caminhos.

### Opção A — Incremental: migrar SÓ o blog primeiro (RECOMENDADA)

Só o blog vira Astro. Todo o resto continua sendo a SPA React atual, sem tocar em uma linha.

**Como fazer os dois conviverem no mesmo domínio, na Vercel** — três sub-abordagens, da mais simples à mais complexa:

| Sub-abordagem | Como funciona | Veredito |
|---|---|---|
| **A1. Astro standalone só do blog, output para `/blog/*`, colado no build** | Um projeto Astro separado gera **apenas** `dist/blog/**`. O `buildCommand` da Vercel roda o build da SPA **e** o build do Astro, e copia a saída do Astro para dentro de `dist/blog/`. O rewrite catch-all do `vercel.json` precisa de **uma exceção**: `/blog/*` serve o arquivo estático; o resto continua caindo no `index.html` da SPA. | ✅ **Recomendada.** Menor risco, menor esforço, zero mudança no resto do site. |
| **A2. Monorepo com dois apps** | Dois pacotes (`apps/site` React, `apps/blog` Astro) e a Vercel montando as saídas. | Mais "arrumado", mas monorepo é overhead desnecessário para um blog. |
| **A3. Astro hospeda tudo, React vira "island"** | É a Opção B disfarçada. Fora de escopo aqui. | Ver Opção B. |

**A "pegadinha" dos dois sistemas de build no mesmo domínio (ler com atenção):**

- **Roteamento.** Hoje o `vercel.json` tem um catch-all `"/(.*)" → "/index.html"`. Se ele continuar engolindo tudo, `/blog/foo` cairá na SPA em vez do HTML do Astro. **Solução:** garantir que o **arquivo físico** `dist/blog/foo/index.html` exista — a Vercel serve arquivo estático **antes** de aplicar o rewrite catch-all. Ou seja, colocar o HTML do Astro no lugar certo já resolve, sem inventar regra nova. Validar isso é item de QA (Fase 4).
- **Estilo/visual.** O blog em Astro terá seu **próprio CSS** (pode importar o mesmo `tailwind.config.ts` e as fontes self-hosted). O header/footer do blog pode ser recriado em Astro (são simples) **ou** importado como island React (ver abaixo). Risco: pequenas diferenças visuais entre o header do blog e o do resto do site — resolver reusando os mesmos tokens de cor/fonte.
- **Componentes interativos do blog.** O CTA de WhatsApp, o "sticky WhatsApp", o compartilhamento — hoje são React. No Astro eles viram **islands**: componentes React embutidos numa página estática, hidratados sob demanda com `client:visible` (só quando entram na tela) ou `client:load`. O HTML ao redor continua estático. **O tracking (GTM/GCLID/CTAs) precisa ser preservado nesses islands** — ver Seção 3.
- **Dois `node_modules` / dois builds.** O tempo de build sobe um pouco (roda React **e** Astro). Aceitável para ~69 posts.

**Por que A é a recomendada:** o **objetivo declarado é consertar o SEO/IA do blog** — que é justamente a parte hoje mais quebrada (HTML truncado). O blog é a fatia **mais isolável** do site (URLs próprias `/blog/*`, poucos componentes interativos). Migrar só ele entrega ~100% do ganho pretendido com uma fração do risco. As LPs de Google Ads são `noindex` (SEO orgânico não importa nelas) e já foram muito otimizadas em performance nos Sprints 1–8 — mexer nelas agora é risco sem retorno.

### Opção B — Migração total: site inteiro em Astro

Tudo vira Astro. As partes interativas (LPs, botões WhatsApp, tracking, formulários) reaproveitam os componentes React atuais como **islands** (`client:load` / `client:visible`).

**Prós:** um único sistema de build; todas as páginas ganham HTML estático real (bom para as páginas de serviço indexáveis); fim da SPA e de suas complexidades de hidratação.

**Contras (grandes):**
- **Risco alto.** Reescreve-se o roteamento inteiro (hoje em `App.tsx` via React Router), as ~28 páginas de serviço, 15+ LPs, o micro-site EN. Cada uma tem tracking, critical CSS inline, fallback HTML — muita superfície para regressão.
- **Joga fora trabalho recente.** Os Sprints 1–8 de performance (documentados no CLAUDE.md, seção 10) ajustaram finamente a hidratação, os chunks, os fallbacks de CLS das LPs. A migração total obriga a refazer/re-testar tudo isso.
- **Esforço muito maior** (ver Seção 4) e **janela de risco** longa antes de qualquer ganho.

**Veredito:** a Opção B é o **destino desejável a longo prazo** (site inteiro estático é arquitetura superior para este caso), mas **não é o próximo passo**. Fazer o blog primeiro (Opção A) valida o padrão Astro+Contentful com risco baixo; **se** o resultado agradar, a migração total vira uma continuação natural, página por página, reusando o loader e o layout já criados.

> ### ✅ Recomendação
> **Fazer a Opção A (só o blog) agora.** Ela entrega o objetivo real (HTML de verdade para SEO/IA do blog) com o menor risco e esforço. Deixar a Opção B como fase futura opcional, a ser decidida depois de ver o blog no ar.

---

## 3. Preservar o que já funciona (mapa de "não quebrar")

| O que | Muda? | Como fica no Astro |
|---|---|---|
| **Pipeline N8N** (Perplexity → N8N → cria DRAFT no Contentful) | ❌ Não muda | Continua escrevendo no Contentful exatamente como hoje. O Astro só **lê**. |
| **Revisão da Dra. Carla no Contentful** | ❌ Não muda | A UI de revisão/aprovação do Contentful é a razão do CMS existir. Intacta. |
| **Campos de AI-Search** (`quickAnswerBox`, `keyTakeaways`, `faqStructured`, `peopleAlsoAsk`) | ✅ Melhora | Mapeados no `BlogLayout.astro` como HTML visível **e** como JSON-LD. Hoje eles só aparecem completos quando o JS roda; no Astro entram no HTML estático. |
| **JSON-LD `BlogPosting`** | ✅ Igual/melhor | Gerado no build a partir dos campos do post. Referência: o objeto `structuredData` de `BlogPost.tsx` (linhas ~102–128) e o bloco de `generate-blog-html.js`. |
| **JSON-LD `FAQPage`** | ✅ Igual | Gerado de `faqStructured` (mesma lógica de `generate-blog-html.js`, linhas ~69–80). |
| **Meta / canonical / Open Graph** | ✅ Igual | Portados para o `<head>` do `BlogLayout.astro`, preservando `canonical = https://dracarlachristoph.com/blog/<slug>`. |
| **Tracking (GTM / GCLID / CTAs WhatsApp)** | ⚠️ Preservar com cuidado | Ver detalhamento abaixo. |
| **Sitemap** (`api/sitemap.js`) | ⚠️ Escolher | Ver detalhamento abaixo. |
| **Redirects** (`vercel.json`) | ❌ Não muda | Todos os `redirects` (inclusive os `/blog/*` → páginas de serviço) continuam válidos. **Não remover nenhum.** |
| **`/go/whatsapp`** (função Vercel) | ❌ Não muda | Continua como Vercel Function; não tem relação com o blog. |
| **Imagens do Contentful** | ✅ Continua via CDN | Ver Seção 5. |

### 3.1 Tracking — o ponto mais sensível

Regras invioláveis do CLAUDE.md que **continuam valendo**:
- **GTM carrega só via `index.html`.** No blog Astro, o GTM precisa estar no `<head>` do layout do blog (equivalente ao `index.html` da SPA) — **não** dentro de componente React.
- **GCLID usa `localStorage`** e é capturado no boot. No blog Astro, incluir o mesmo `captureGCLID()` num `<script>` no `<head>`/boot do layout, para que um visitante que chegue direto num post ainda tenha o GCLID capturado.
- **Todo CTA de WhatsApp** dispara `dataLayer.push` + `gtag conversion` + `sendGCLIDToWebhook()` com o Conversion ID único `AW-16894364517/OQZvCMXV0foZEOqP7vY9`. Os CTAs do blog (`BlogCTA`, `BlogStickyWhatsApp`) são React → embutir como **islands** que reusam o mesmo handler. **Nada de recriar o CTA do zero.**
- Delay do GTM = **2 segundos** (manter).

> **Validação obrigatória de tracking (Fase 4):** abrir um post no blog Astro, clicar no CTA de WhatsApp, e confirmar no `dataLayer` / rede que a conversão e o `sendGCLIDToWebhook` dispararam igual à SPA. Sem isso, não sobe para produção.

### 3.2 Sitemap — duas opções (recomendação)

Hoje `api/sitemap.js` é uma Vercel Function que busca os posts no Contentful **em runtime** e monta o XML (o `vercel.json` faz `/sitemap.xml` → `/api/sitemap`).

| Opção | Prós | Contras |
|---|---|---|
| **Manter a função atual** (recomendado no curto prazo) | Zero trabalho; já funciona; inclui posts + páginas estáticas. | Depende do Contentful em runtime (mas já tem fallback). |
| **Gerar sitemap estático no build do Astro** | Sem dependência de runtime; um arquivo `sitemap.xml` estático. | Precisa reescrever a lógica; precisa re-gerar a cada publicação (o deploy hook já cobre isso). |

**Recomendação:** **manter `api/sitemap.js` como está** na migração do blog (não é gargalo). Migrar o sitemap para estático é candidato natural **junto com** a eventual Opção B.

---

## 4. Passo a passo em fases (com esforço realista)

Estimativas em **dias-ideais** (dia de trabalho focado, sem interrupções). Faixas refletem incerteza honesta — casos de rich text e paridade de tracking costumam consumir mais que o previsto.

### Fase 0 — Setup do projeto Astro · **0,5–1 dia**
- [ ] Criar o projeto Astro (dentro do repo, ex.: pasta `blog-astro/`, ou um app no monorepo se preferir).
- [ ] Adicionar integração React ao Astro (`@astrojs/react`) para reusar os componentes interativos como islands.
- [ ] Instalar `contentful`, `@contentful/rich-text-html-renderer`, `@contentful/rich-text-types` (já são dependências do projeto atual — mesma versão).
- [ ] Configurar Tailwind no Astro reusando o `tailwind.config.ts` e as fontes self-hosted (`@fontsource/*`).
- [ ] Portar as variáveis de ambiente do Contentful (`CONTENTFUL_SPACE_ID`, `CONTENTFUL_ACCESS_TOKEN`) para o ambiente de build.

### Fase 1 — Camada de dados + fôrma do post · **1,5–3 dias**
- [ ] `src/lib/contentful.ts`: `getAllPosts()` / `getPostBySlug()` — **portar** `transformBlogPostEntry` e as `options` de render de `richTextToHtml` (de `src/services/contentful/transformers.ts`). Preservar o dual-naming de campos e o fallback do typo `quickAnswerBox`.
- [ ] `src/layouts/BlogLayout.astro`: `<head>` (title, description, canonical, OG/Twitter), GTM, boot do GCLID; blocos de AI-Search; JSON-LD `BlogPosting` + `FAQPage`.
- [ ] `src/pages/blog/[slug].astro`: `getStaticPaths()` + render de `post.content` via `set:html`.
- [ ] `src/pages/blog/index.astro`: a listagem (grid de cards) — portar de `BlogPage.tsx` (é majoritariamente estática; filtro por categoria pode virar um pequeno island ou links por categoria).
- [ ] Embutir os CTAs interativos (`BlogCTA`, `BlogStickyWhatsApp`, share) como **islands** React (`client:visible`) reusando os handlers de tracking existentes.

### Fase 2 — Migrar conteúdo e conferir paridade · **1–2 dias**
- [ ] Rodar o build do Astro localmente e conferir que os **~69 posts** geram `/blog/<slug>/index.html`.
- [ ] Escolher 5–8 posts representativos (um com muitas imagens no corpo, um com tabela comparativa, um com FAQ grande, um com People Also Ask, um curto) e comparar **lado a lado** com a versão atual: mesmo texto, mesmas imagens, mesmos blocos de AI-Search, mesmo JSON-LD.
- [ ] Conferir que slugs, títulos, canonical e datas batem 1:1 com a produção atual (evitar 404 / conteúdo duplicado).

### Fase 3 — Roteamento e deploy · **1–2 dias**
- [ ] Ajustar o `buildCommand` da Vercel para rodar o build da SPA **e** o build do Astro e depositar a saída em `dist/blog/**` (Opção A1).
- [ ] Garantir que `/blog/*` seja servido pelos arquivos estáticos do Astro e **não** caia no catch-all `→ /index.html`. Validar com a Vercel (preview deploy).
- [ ] Confirmar que **todos os `redirects` do `vercel.json` continuam** (inclusive `/blog/protese-dentaria-historia` → `/protese-dentaria` etc.).
- [ ] Manter `api/sitemap.js` e `/go/whatsapp` intocados; confirmar que ainda respondem.

### Fase 4 — QA (portão de qualidade) · **1–2 dias**
- [ ] **`curl` do HTML cru:** `curl https://<preview>/blog/<slug>` deve retornar o **artigo completo** no HTML (não truncado, com títulos/imagens/FAQ). Este é **o teste-chave** — é o que o crawler de IA vê.
- [ ] **Tracking:** clicar num CTA de WhatsApp num post e confirmar `dataLayer.push` + `gtag conversion` + `sendGCLIDToWebhook` (rede/console), igual à SPA.
- [ ] **JSON-LD:** validar `BlogPosting` e `FAQPage` no Rich Results Test do Google.
- [ ] **PSI (PageSpeed Insights):** conferir que o post não regrediu (esperado: melhora, já que é estático).
- [ ] **URLs idênticas:** varrer os ~69 slugs e confirmar 200 (nenhum 404 novo). Comparar com a lista do sitemap atual.
- [ ] **GSC (Search Console):** após publicar, pedir re-indexação de alguns posts e acompanhar cobertura/Core Web Vitals nas semanas seguintes.
- [ ] Registrar a mudança em `Agencia de MKT/HISTORICO_MUDANCAS.md` (regra do projeto).

### Fase 5 — Rebuild-ao-publicar (webhook) · **0,5 dia**
- [ ] Criar um **Deploy Hook** na Vercel (URL secreta que dispara build+deploy).
- [ ] No Contentful, configurar um **webhook** que chama esse Deploy Hook quando um post é **publicado/despublicado** (evento "publish"/"unpublish" do content type `blogCarla`). Assim, quando a Dra. Carla aprova um rascunho, o site se reconstrói sozinho em poucos minutos. Ver Seção 5 (mitigações).

**Esforço total (Opção A):** ~**5,5–10,5 dias-ideais** (planejar ~2–3 semanas de calendário com testes e revisão).
**Esforço da Opção B (migração total), para contraste:** ordem de **4–8 semanas** de calendário — não recomendada agora.

---

## 5. Riscos e mitigações

| Risco | Impacto | Mitigação |
|---|---|---|
| **Dependência do Contentful no build** — se a API estiver fora/lenta no momento do build, o deploy pode falhar ou sair sem posts. | Deploy quebrado ou blog vazio. | 1) `retryOnError` + timeout (já usado no client atual). 2) Fazer o build **falhar explicitamente** se vier 0 post (evita publicar blog vazio). 3) O conteúdo já publicado continua no ar mesmo se um build futuro falhar (a Vercel só troca ao concluir com sucesso). |
| **Casos extremos de rich text** — nós embutidos raros (entry-hyperlink, embedded entry, asset sem URL) renderizando errado. | Post com bloco quebrado. | Reusar as `options` de `transformers.ts`, que **já tratam** esses casos com fallbacks. Fase 2 testa justamente os posts "difíceis". |
| **Imagens do Contentful** | Imagem quebrada/lenta. | **Manter as imagens via CDN do Contentful** (`images.ctfassets.net`) com os parâmetros de otimização (`?fm=webp&q=…&w=…`) que o código já aplica. Não baixar/reprocessar como asset local do Astro — o CDN do Contentful já entrega WebP responsivo e é o que o site usa hoje. `preconnect` para `images.ctfassets.net` no `<head>` (já feito no script atual). |
| **Post novo não aparece sem novo build** (conteúdo estático não se atualiza sozinho). | Dra. Carla aprova, mas o site não mostra até rebuildar. | **Webhook Contentful → Deploy Hook Vercel** (Fase 5). Fallback manual: um botão "Republicar" (acionar o Deploy Hook) documentado para o Patrick. |
| **URLs mudarem e criarem 404** | Perda de SEO, links quebrados. | **URLs idênticas** (`/blog/:slug`) é requisito. Fase 4 varre os ~69 slugs. **Não** remover nenhum `redirect` do `vercel.json`. |
| **Catch-all da SPA engolir `/blog/*`** | Post cai na SPA em vez do HTML estático. | Garantir o arquivo físico em `dist/blog/<slug>/index.html` (servido antes do rewrite). Validar em preview antes de produção. |
| **Divergência visual header/footer do blog** | Blog parece "outro site". | Reusar tokens de cor/fonte (`tailwind.config.ts`, fontes self-hosted). Opcionalmente importar o Header/Footer React como island. |
| **Regressão de tracking** | Conversões deixam de contar (dinheiro real). | Portão de QA da Fase 4 bloqueia produção até o tracking ser confirmado idêntico. |

---

## 6. Estratégia de rollback

O blog Astro **coexiste** com a SPA; o rollback é barato:

1. **Rollback instantâneo (Vercel):** promover o deploy anterior no painel da Vercel (o botão "Promote to Production" no deploy que ainda usava o blog SPA). Volta tudo em segundos.
2. **Rollback por roteamento:** reverter no `vercel.json` a exceção de `/blog/*`, fazendo o catch-all voltar a mandar o blog para a SPA (`index.html`). A SPA React do blog **nunca é removida** durante a Opção A — ela fica no código como rede de segurança até o Astro provar estabilidade em produção.
3. **Rollback por git:** `git revert` do commit que adicionou o build do Astro / ajustou o `buildCommand`. O site volta ao pipeline anterior (`vite build` + `generate-blog-html.js`).
4. **Só depois de estável:** quando o blog Astro estiver validado por algumas semanas (GSC ok, tracking ok), aí sim remover `BlogPost.tsx`/`BlogPage.tsx` da SPA e o `generate-blog-html.js`, como limpeza.

> Não apagar `scripts/generate-blog-html.js` nem as rotas React de blog **até** o Astro estar comprovadamente estável em produção.

---

## 7. Sequência recomendada (resumo enxuto)

1. **Decisão:** Opção A — migrar **só o blog** para Astro agora; deixar o resto na SPA. (Opção B, migração total, fica como fase futura opcional.)
2. **Fase 0–1:** montar o Astro, portar a camada de dados (reaproveitando `transformers.ts`) e a fôrma `blog/[slug].astro` + `BlogLayout.astro` com AI-Search e JSON-LD.
3. **Fase 2:** gerar os ~69 posts localmente e conferir paridade (texto, imagens, blocos, schema) em posts representativos.
4. **Fase 3:** encaixar o build do Astro na Vercel, servir `/blog/*` estático, **preservando redirects, sitemap e `/go/whatsapp`**.
5. **Fase 4 (portão):** `curl` do HTML cru mostra o artigo completo; **tracking WhatsApp idêntico à SPA**; JSON-LD válido; sem 404 novos; PSI ok. Só então promover a produção.
6. **Fase 5:** webhook Contentful → Deploy Hook Vercel, para republicar sozinho quando a Dra. Carla aprova um post.
7. **Manter a SPA do blog como rollback** por algumas semanas; limpar só depois de estável.
8. **Registrar** a mudança em `Agencia de MKT/HISTORICO_MUDANCAS.md`.

**Ganho central:** o crawler de IA passa a receber o **artigo inteiro** em HTML puro (hoje recebe um resumo truncado de 1500 caracteres), sem mexer no pipeline de conteúdo nem na rotina de aprovação da Dra. Carla.
