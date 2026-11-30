# Estudo — Modernização visual do site (animação, 3D, micro-interações)

**Data:** 04/09/2026 · **Status:** estudo, nada alterado no site · **Autor:** agente do site (sessão Claude Code)
**Pedido do Patrick:** "dar um upgrade no site, botar algum tipo de animação, algo 3D em botões ou no background, modernizar; sem ideias nem referências; trazer um estudo com sugestões e exemplos que caibam no nosso perfil (elegante, minimalista, luxo e confiança); dizer se testamos numa LP ou no site principal."

**Versão interativa (com as demonstrações vivas na paleta da marca):** https://claude.ai/code/artifact/d2b59537-01a5-4a9c-9aa8-e6af7d75e3fd

> Este arquivo é a versão em texto do estudo. A versão interativa tem 12 protótipos funcionais, as capturas dos sites de referência e a matriz completa. Leia lá primeiro; use este aqui como registro.

---

## 1. Tese: "Movimento Silencioso"

Luxo silencioso se move devagar. A proposta não é "animar o site", é dar a ele **material** (luz, grão, profundidade) e **ritmo** (poucas coisas, lentas, com propósito), na paleta e nas fontes que já são da marca (Ameixa `#381F47`, Latão `#B3955F`, Linho `#CFCBB4`; Playfair Display + Montserrat).

Regras da linguagem:

| Regra | O que significa |
|---|---|
| **Devagar** | 400 a 1.200 ms, curvas suaves (`cubic-bezier(.2,.7,.2,1)`), sem quique. Nada pisca. |
| **Poucos** | Um momento orquestrado por tela, não dez efeitos espalhados. |
| **Com material** | Grão, luz e profundidade em vez de cor e brilho. |
| **Sem custo de página** | Só `transform`, `opacity`, `clip-path`, `filter`. Fase 1 inteira sem JavaScript novo. Respeita `prefers-reduced-motion`. |

## 2. Diagnóstico do site atual (home, Astro em produção)

Fonte: `astro/src/pages/index.astro`, `astro/src/components/site/SiteHeader.astro`, capturas de 04/09/2026.

| Onde | Hoje | Leitura |
|---|---|---|
| Entrada do hero | 5 elementos sobem 24 px com fade em 0,7 s (`heroFadeUp`), escalonados 150 ms | Correto, mas igual a qualquer template |
| Botões | hover: `translateY(-2px)` + escurece | Sem peso, sem luz, sem resposta ao toque no celular |
| Cartões de serviço | `scale(1.05)` e imagem `scale(1.1)` em 0,5 s | O gesto mais datado do site |
| Header | vira translúcido com blur ao rolar (`.is-scrolled`) | Bom; links mudam de cor em 0,2 s (seco) |
| Ao rolar | nenhuma revelação; barra de números faz count-up em JS | Seções planas |
| Fundo | bege chapado | Sem grão, sem luz; a foto faz todo o trabalho |
| Detalhe achado | hero diz "20+ anos em Ipanema", barra abaixo diz "19+ anos de experiência" | Unificar quando mexermos na home |

**Veredito:** limpo, mas inerte. Comunica competência, não comunica *atelier*. Restrição que manda em tudo: 8 sprints de performance levaram PSI móvel a ≥ 90; qualquer gesto novo precisa manter LCP e CLS.

## 3. Referências (capturadas em 04/09/2026, 1440 px, sem banners de cookie)

### A. Odontologia que não parece odontologia
| Site | O que é | Levar | Deixar |
|---|---|---|---|
| [Apa Aesthetic](https://www.apaaesthetic.com) (NY) | odontologia estética de alto padrão | hero em vídeo lento e silencioso (skyline, luz; nada de boca); CTA secundário como texto sublinhado; frase-manifesto | antes/depois (CRO proíbe); tom celebridade |
| [Minemal](https://minemal.dental/) (Miami, Awwwards HM 14/11/2024) | grafite + creme, grão, tipografia sobreposta a fotos P&B, parallax discreto | grão como material; camadas texto/foto em velocidades diferentes; retratos de pessoas | escuro total e título gigante (grita) |
| [Grand Street Dental](https://www.grandstreetdental.com/) (Brooklyn) | geométrico e lúdico | só a lição: odontologia não precisa parecer clínica | todo o resto |

### B. Luxo silencioso fora da odontologia
| Site | Levar | Deixar |
|---|---|---|
| [Ouronyx](https://ouronyx.com/) (Londres, estética médica) — **a paleta mais próxima da nossa** | bege + dourado + serifa alta sem nada "médico" na 1ª dobra; CTA com traço dourado ("— Book your consultation"); linha que se desenha nos títulos de seção; vídeo em vez de foto no "sobre" | menu em caixa-alta dourada (contraste) |
| [Aman](https://www.aman.com) (hotelaria) | hierarquia por espaço e tamanho; vídeo em close (pele, tecido, luz); transições ~800 ms; trio etiqueta + título serifado + link fino nos cards | creme quase branco em tela cheia |
| [Clinique La Prairie](https://www.cliniquelaprairie.com) | 2ª linha do título em itálico como acento; vídeo abstrato de luz como "3D percebido" | preto total (frio em saúde no Brasil) |
| [Lanserhof](https://www.lanserhof.com/en/) | foto de vida real, luz de fim de tarde, pessoa em vez de instalação | tipografia pesada; cartões de preço |

### C. Técnica e contraste
Stripe (gradiente WebGL; fazemos a versão CSS), Linear (grão), Apple (scroll-driven), [Halo Dental](https://www.awwwards.com/sites/halo-dental) (SOTD 10/09/2024: produto, preto/laranja, 3D pesado; registro oposto ao nosso), [Awwwards busca "dental"](https://www.awwwards.com/inspiration_search/dental/). Art of Swissdent (SOTD 2021) está fora do ar (DNS).

## 4. Laboratório — 12 gestos (protótipos na versão interativa)

| # | Gesto | Onde entra | Custo | JS novo | Risco PSI | Celular | Fase |
|---|---|---|---|---|---|---|---|
| L1 | Fundo de luz com grão (3 manchas desfocadas + grão SVG) | hero, CTA final, respiros | ½ sessão | 0 KB | baixo; estático < 768 px | versão parada | **1** |
| L2 | Entrada cinematográfica (título por máscara de linha, foto 1,07→1,0 em 2,2 s, botão por último; 1,3 s) | hero home e serviços | ½ | 0 KB | nulo (não atrasa LCP) | idêntico | **1** |
| L3 | Botões com peso e luz (brilho que atravessa, borda interna, afunda ao pressionar; secundário com sublinhado que se desenha) | todos os CTAs (mesma classe/tracking) | ½ | 0 KB | nulo | feedback ao toque | **1** |
| L7 | Revelação ao rolar + números que contam (CSS `animation-timeline: view()`, `@property` para contador) | todas as seções | 1 | 0 KB (remove JS) | nulo | idêntico | **1** |
| L10 | Fotos em arco + zoom de 6 s | Sobre, serviços, depoimentos | ½ | 0 KB | nulo | zoom ao entrar | **1** |
| L11 | Header de vidro + links que se desenham + View Transitions **cross-document** (`@view-transition{navigation:auto}`, sem ClientRouter → GTM/GCLID intactos) | site inteiro (não LPs) | 1 | 0 KB | nulo (testar tracking) | idêntico | **1** |
| L12 | WhatsApp que respira (anel de 4,2 s em vez de pulso de 1,4 s) | botão flutuante | ¼ | 0 KB | nulo | idêntico | **1** |
| L5 | Hero em camadas 2.5D (foto, luz e texto em velocidades diferentes; a Dra. é o objeto 3D) | hero home e Sobre | 1 + 1 de imagem (recorte) | ~0,8 KB | baixo | deslize automático 14 s | **2** |
| L6 | Cartões com inclinação (≤ 6°) e reflexo | tratamentos, blog | ½ | ~0,8 KB | baixo | toque afunda | **2** |
| L4 | Botão magnético (desktop, `(hover) and (pointer:fine)`) | CTA hero e final | ½ | ~0,6 KB | nulo no celular | não existe | 2 · opcional |
| L8 | Seda em WebGL (1 shader fbm, sem three.js, meia resolução, pausa fora da tela) | CTA final, só desktop | 1–2 | ~3 KB + GPU | alto no celular | não carrega | 3 |
| L9 | Objeto 3D pré-renderizado (Spline/Blender → vídeo loop 6–8 s ≤ 1,5 MB + poster AVIF; nunca um dente) | Sobre ou seção iTero | 2 + modelagem | 0 KB + mídia | médio | poster | 3 |

**Não fazer:** tela de carregamento; cursor customizado; scroll "suavizado" por JS (Lenis); dente 3D girando; partículas; vidro líquido em tudo; texto que digita; 3D em tempo real no celular; parallax vertical forte; hover em tudo.

**Orçamento de página:** LCP e CLS iguais ou melhores em PSI móvel; JS novo total ≤ 5 KB gz até a Fase 2; só transform/opacity/clip-path/filter; tudo respeita "reduzir movimento"; nenhum CTA muda classe ou `data-label` (handler `js-wa-cta` e GCLID intactos).

## 5. Onde testar primeiro — recomendação: **laboratório → home → serviços → uma LP**

- **Laboratório:** página `noindex` num branch (`design/movimento`, rota `/lab/movimento`), publicada só como preview do Vercel. Aprovação gesto a gesto no celular e no desktop. Produção intocada.
- **Home:** vitrine da marca; recebe orgânico, direto e Instagram (quem "julga" o atelier). Sem campanha paga apontando para ela → não confunde o Google Ads. Medir 30 dias no GA4 (tempo, rolagem até o CTA final, cliques no WhatsApp); antes/depois com janela limpa (não há infra de A/B).
- **Serviços:** mesmos componentes, custo marginal baixo.
- **Uma LP piloto, só depois:** registro no `HISTORICO_MUDANCAS.md`, leitura T+30 pelo Agente de Marketing, nenhuma outra mudança na janela.

**Por que não a LP primeiro:** (1) mede errado — LP é o motor de conversão do Ads e vira confundidor da próxima leitura (vide RSA-B de Limpeza, em que a definição de conversão mudou no meio); (2) é onde a performance foi mais afinada (fallback HTML, preload, CLS) — pior lugar para experimentar; (3) público de meio de funil no celular quer o botão do WhatsApp, não atmosfera.

## 6. Plano

| Etapa | O quê | Esforço |
|---|---|---|
| 1 | Decidir a direção (perguntas abaixo) | uma conversa |
| 2 | Laboratório em preview (branch + `/lab/movimento` com a Fase 1 sobre cópia da home) | 1 sessão |
| 3 | Home em produção: L1, L2, L3, L7, L10, L11, L12; PSI antes/depois; registro no histórico; unificar "19+/20+" | 2 sessões + 30 dias de leitura |
| 4 | Páginas de serviço e Fase 2 (L5 e L6 se houver foto recortada) | 2 sessões |
| 5 | Uma LP piloto (L3, L7, L12), isolada; leitura T+30 | 1 sessão + 30 dias |

## 7. Decisões pendentes (Patrick / Dra. Carla)

1. **A direção está certa?** Lento, poucos, com material, sem custo de página.
2. **Que "3D"?** (a) profundidade por camadas e luz com a Dra. como objeto (L5) — **recomendado**; (b) seda em WebGL só no desktop (L8) — depois de medir; (c) objeto de marca em vídeo pré-renderizado (L9) — só se houver desejo de um objeto de marca.
3. **Foto:** recortar a atual (fundo separado da Dra.) ou fazer sessão nova pensada em camadas (fundo do consultório, ela na frente, luz lateral) — a nova rende mais e serve ao Instagram.
4. **Onde começar:** laboratório e home (recomendado) ou LP.

## 8. Fontes

Awwwards (Minemal HM 14/11/2024; Halo Dental SOTD 10/09/2024; Art of Swissdent SOTD 2021; busca "dental") · Delmain, best dental websites 2026 · Wix, web design trends 2026 ("quiet luxury": grão, gradientes monocromáticos) · Fontfabric, tendências tipográficas 2026 · Effect Labs, gradient mesh/aurora em CSS · CSS-Tricks, grainy gradients · MDN e Josh Comeau, scroll-driven animations (Chrome 115+, Firefox 132+, Safari 26+) · web.dev, animations guide · Motion, performance tier list · Tuts+, Spline e Core Web Vitals · Unicorn Icons, Lottie vs Rive (runtimes de 60–200 KB: fora da Fase 1) · OGL (8 KB gz) · Astro View Transitions + Garrett Digital (GA4 e ClientRouter) · Sygnal, 2.5D parallax.

## 9. Como o estudo foi produzido (para repetir)

Capturas em Chrome headless (`--headless=new --screenshot --window-size=1440,900 --virtual-time-budget=12000`) e, para sites com modal de cookies, via CDP (`Runtime.evaluate` removendo `[id*=cookie]`, `[class*=consent]`, OneTrust, Cookiebot, Usercentrics; depois `Page.captureScreenshot`). Compressão com o `sharp` do repositório (880 px, JPEG q68 → 15–40 KB por captura). Scripts efêmeros no scratchpad da sessão; a técnica está registrada na memória do agente (`site-carla-screenshot-cdp`).

---

## 10. Decisões e desdobramentos de 04/09/2026 (mesmo dia)

**Patrick respondeu:** direção aprovada ("acho até que a direção está certa"); **L10 (fotos em arco) descartado**; 3D não é foco agora (era só para ter ideia); **começar pela home**; pediu para ver o item 3 (foto em camadas) antes de decidir e um roteiro para fotografar a Dra. com o celular.

**Entregues em seguida:**

| Peça | Link | O que é |
|---|---|---|
| Sessão em Camadas | https://claude.ai/code/artifact/0708704d-2daf-4a57-923f-b9eece5dfdac | O hero da home montado de três jeitos: (A) foto atual; (B) foto atual recortada por IA (rembg/ISNet), com o título passando atrás da Dra. e o "fantasma" dela no fundo; (C) simulação da sessão em camadas (fundo real da recepção sem ninguém + Dra. em camada própria). Inclui versão celular, comparação B×C, as 8 regras da sessão e a recomendação: **B agora (laboratório e primeira home), C assim que houver uma manhã de fotos**. |
| Roteiro de Fotos e Vídeos | https://claude.ai/code/artifact/3bb27ede-bb0f-48d0-9665-a11d533976f1 | Checklist para o dia da sessão no celular: preparo (formato, AE/AF lock, apoio, fita no chão), regras de enquadramento, 3 cenas (recepção = hero; consultório/iTero; mesa da consulta), 4 vídeos + fundos vazios, LGPD/CRO, envio dos originais. As caixinhas ficam salvas no aparelho. |

**Material de foto encontrado:** ensaio profissional de 2023 em `drafts/fotos-ensaio/` (arquivos `RIT08xxx.jpg`, 6000×4000). Usados: RIT08430 (hero atual, braços cruzados), RIT08448 (mãos juntas), RIT08616 (parede da recepção como fundo). Camadas geradas (recorte por IA, fundo limpo por inpainting) copiadas para `drafts/fotos-ensaio/camadas/`. Ferramentas locais: `rembg` 2.0.83 + `onnxruntime` (modelo `isnet-general-use`, alpha matting) e `opencv-python-headless` no Python 3.12.

**Pendente para o Patrick:** aprovar o gesto do título atrás da Dra.; escolher o cenário da sessão (recepção recomendada); marcar a manhã de fotos.

---

## 11. Execução — Fase 1 na home (04/09/2026, produção)

**Autorização:** Patrick, no chat ("pode fazer já em produção; quando tiver pronto, verifique como ficou e faça seus testes"). Escopo pedido: L1, L2, L3 na home.

**Commits em `main` (deploy automático na Vercel):**
- `a07a858` — L1 fundo de luz com grão (hero + CTA final; manchas em gradiente sem `filter`, grão SVG estático, animação só no desktop), L2 entrada cinematográfica (H1 dividido em palavras com máscaras `overflow:hidden`, foto `scale(1.07→1)` em 2,2 s, eyebrow → título → subtítulo → selos → botão), L3 botões (`.hero-fb-cta`, `.btn-gold`, `.btn-purple`: borda interna, brilho `::after` no hover, `:active` afunda; `.hero-fb-explore` com sublinhado que se desenha). Texto do H1, classes `js-wa-cta` e `data-label` inalterados.
- `5674c09` — **correção de CLS.** A medição pós-deploy acusou CLS 0,05 (mobile) / 0,11 (desktop): o título refluía quando a Playfair 600 chegava depois da primeira pintura (só a 400 tinha preload), e as manchas ancoradas por `bottom` acompanhavam a mudança de altura do hero. Diagnóstico por `PerformanceObserver('layout-shift')` com variantes de CSS injetadas na página publicada (rede lenta simulada). Fix: preload de `playfair-display-600.woff2` em `Base.astro`; script inline marca `html.fonts-ready` quando Playfair 600 e Montserrat 600 carregam (teto 2,5 s) e só então a sequência dispara — antes disso o bloco fica `opacity:0` (só com JS), e a troca de fonte acontece invisível (não conta como shift); manchas ancoradas pelo topo.

**Verificação:** build 129 páginas; testes 7/7; QA do repo com 1 falha **pré-existente** em post do blog (CTA "Vamos Avaliar Juntos", conteúdo do Contentful); preview local e site publicado via CDP: H1 no mesmo lugar antes/depois da animação, sem rolagem horizontal no celular, LCP continua sendo a foto AVIF, `prefers-reduced-motion` respeitado, sem erros de console; layout-shift ao vivo com rede lenta = 0,0005 (botão flutuante pré-existente).

**Lighthouse (local, mesma máquina; a API do PSI estourou a cota anônima do dia):**

| | Antes (a07a858 ainda não no ar) | Depois (5674c09) |
|---|---|---|
| Mobile | 99–100 · LCP 1,7 s · CLS 0 · TBT 30–80 ms | 99 · LCP 1,8 s · CLS 0 · TBT 0–10 ms (2 rodadas) |
| Desktop | 100 · LCP 0,4 s · CLS 0,01 | 100 · LCP 0,4 s · CLS 0,002 |

**Decisões de implementação que diferem do protótipo:** grão estático (sem tremulação, mais silencioso e zero custo); manchas sem `filter: blur` (gradiente já é suave); no CTA final o `blur(64px)` antigo saiu. **Fica para as próximas fases:** L7 (revelação ao rolar), L11 (header/transições), L12 (WhatsApp que respira), L5 (hero em camadas, depende da foto), páginas de serviço, e unificar "19+/20+ anos".

## 12. Execução — restante da Fase 1 e "10.000+ pacientes" (04/09/2026, produção)

**Pedido do Patrick:** "vale 20+ anos" (já estava: o "19+" era o count-up da barra fotografado no meio da contagem); trocar "4.000+ pacientes" por **10.000+** em todos os lugares; seguir com L7, L11 e L12.

**Commit `7e254c2` (deploy ~17:25):**
- **10.000+** em 47 ocorrências: home (`data-count` 10000 + texto), `treatment/StatsBar` (9 serviços), `lp/LPStatsBar` e 3 selos de LP, 17 valores em `src/config/*.ts` (configs importadas pelas LPs Astro), `EnStatsBar` e 9 páginas EN (10,000+). Conferido no `dist`: 0 ocorrências de 4.000+/4,000+.
- **L7** (home): `.gold-sep` com `sepDraw` e `.sr` com `srRise` em `@supports (animation-timeline: view())`, ranges escalonados por `--sr-i`; fallback = IO existente. Count-up mantido em JS (formata "10.000").
- **L11**: `.nav-link` com sublinhado dourado via `background-size` (0 → 100%, 2 px, mesma geometria do ativo antigo); `.brand` escala 0,94 ao rolar; `.site-hdr { view-transition-name: site-header }` (PT e EN); em `SiteLayout`: `@view-transition { navigation: auto }`, fade de 0,45 s, header sem animação, desligado em `prefers-reduced-motion`. LPs ficam fora (LPLayout). Cross-document: cada navegação continua sendo carregamento completo (GTM/GCLID intactos). A marca do header EN não encolhe (CSS diferente; só o sublinhado e o nome de transição foram aplicados lá).
- **L12**: `.site-float-wa::before` com `waBreath` 4,2 s; some em reduced motion.

**Verificação:** preview local via CDP (estilos computados, hover do menu, marca ao rolar, páginas irmãs, mobile, reduced motion, console limpo, layout-shift 0,0005 com rede lenta). Ao vivo após o deploy: idem. Lighthouse local: home mobile 99 · LCP 1,8 s · CLS 0 · TBT 0 ms (2 rodadas); desktop 100 · LCP 0,4 s · CLS 0,002; /implantes-dentarios mobile 100 · LCP 1,7 s · CLS 0,002.

**Fase 1 concluída na home.** Próximos: mesma linguagem nas páginas de serviço e no Sobre (hero, botões, revelações); hero em camadas (L5) depois da sessão de fotos; L6 cartões com inclinação.

## 13. Execução — Fase 2: páginas de serviço e Sobre (04/09/2026, produção)

**Pedido do Patrick:** "vamos fazer a página de serviço e o sobre."

**Commit `fe1bbf9` (deploy ~19:10).** Estratégia: mexer nos **componentes compartilhados** das páginas de tratamento, então uma edição vale para as 9 páginas PT e as 7 EN.
- `layouts/SiteLayout.astro`: script inline no `<head>` marca `html.js` e `html.fonts-ready` (Playfair 400/600 + Montserrat 600, teto 2,5 s) para todas as páginas do site; a home deixou de ter o script próprio.
- `styles/treatment.css`: utilitários `ms-light`/`ms-blob-*`/`ms-grain` (L1), `ms-btn` (L3; especificidade dobrada para vencer estilos escopados), `ms-rise`/`ms-draw` (L7, `@supports (animation-timeline: view())`, escalonado por `--i`), keyframes `msRise/msFade/msLineUp/msSettle/msDraw/msSheen/msDrift*`, reduced-motion.
- `TreatmentHero`: luz + grão (manchas ancoradas pelo topo), título dividido em palavras no build (`title.split`), sequência gateada (breadcrumb 0,05 s → palavras 0,1 s + 35 ms → subtítulo 0,5 → descrição 0,58 → selos 0,66 → botão 0,76), foto `msSettle` sem fill (hover continua), CTA `ms-btn`.
- `FinalServiceCTA`: 3 manchas (dourado, linho, ameixa clara) + grão em screen; `fcta-btn` com `ms-btn` (o `opacity: .9` do hover saiu).
- `SectionDivider`: `sd-bar` e `sd-line` com `ms-draw` (origens center/right/left).
- `StatsBar`, `ProcessTimeline`, `EmpatheticPainPoints`, `RelatedTreatments`: itens com `ms-rise` e `--i`.
- `/sobre`: importa `treatment.css`; hero com luz + grão; H1 em 8 palavras (texto idêntico); `.sep-hero` se desenha; `hero-sub` e CTA em sequência; foto da recepção assenta; `btn-gold` com `ms-btn`; cards de formação, card da primeira consulta e CTA final com `ms-rise`.

**Verificação:** build 133 páginas; testes 7/7; QA só com a falha pré-existente do blog; preview via CDP em /implantes-dentarios e /sobre (H1 no mesmo lugar antes/depois, textos intactos, estilos computados, mobile sem overflow, reduced motion, console limpo), /en/dental-implants, /protese-dentaria, /clinica-geral-e-prevencao e home com `fonts-ready` vindo do layout; layout-shift 0 com rede lenta. Ao vivo: mesma bateria. Lighthouse local (mobile): implantes 100 · LCP 1,7 s · CLS 0,004 · TBT 40–60 ms (2 rodadas); sobre 100 · LCP 1,6 s · CLS 0 · TBT 0 ms (2 rodadas); home 99 · LCP 1,8–1,9 s · CLS 0 (2 rodadas); implantes desktop 100 · LCP 0,4 s · CLS 0,002.

**Fora do escopo desta fase:** `/servicos` (hub), LPs, blog, EN home/about/contact (heros próprios). Próximos: hero em camadas (L5) após a sessão de fotos; L6 cartões com inclinação; o mesmo tratamento no hub de serviços se o Patrick quiser.

## 14. Correção de fluidez — 21/10/2026 (produção, `01daca9`)

**Relato do Patrick:** no navegador do PC, as animações "travando com lag" ao subir e descer a página.

**Medição** (script `jank.mjs` no scratchpad da sessão): Chrome com janela real neste PC (RTX 5070, monitor ~160 Hz, DPR 1,25), rolagem sintética de mouse de 5.200 px para baixo e para cima, 2 rodadas por variante, contando quadros acima de 1,6× a mediana. O Chrome **sem janela não reproduziu** o problema (não segue a frequência do monitor) — só a janela real mostrou.

| Variante (home, ao vivo antes da correção) | Quadros perdidos |
|---|---|
| Atual | 21–24% |
| Tudo desligado | 1,1–1,3% |
| Sem revelação ligada à rolagem | 2,4–3,5% |
| Luz parada | 12–14% |
| Sem máscara / sem grão / sem vidro do header | 14–22% (ruído) |

**Causa:** a L7 ligada à rolagem (`animation-timeline: view()` em `.gold-sep`, `.sr`, `.ms-rise`, `.ms-draw`) obriga o navegador a recalcular as animações a cada quadro de rolagem, nos dois sentidos; somada às manchas de luz animadas sem parar, estoura o orçamento de ~6 ms por quadro do monitor de alta frequência. As páginas de serviço e o Sobre perdiam < 1% mesmo antes.

**Correção:** revelação **uma vez, por tempo** (`.is-in` via IntersectionObserver inline no `SiteLayout`; `animation ... backwards` para não travar o hover dos cards); cards `.sr` da home de volta ao observer original, sem `will-change` permanente; luz pausada (`.ms-off`) quando a seção sai da tela. **Depois:** home 3–4% de quadros perdidos (antes 21–24%; com tudo desligado, 1,5% na mesma rodada); implantes 2–3,6%; Sobre dentro do ruído da máquina (1–10% conforme a rodada, tudo desligado 2,2%); Lighthouse mobile 99 · LCP 1,8–1,9 s · CLS 0. Todas as revelações conferidas (desktop e celular) aparecem após rolar.

**Lição para as próximas fases:** animação ligada à rolagem só em 1 elemento por tela, nunca em listas de cards; medir fluidez sempre em janela real com monitor de alta frequência.
