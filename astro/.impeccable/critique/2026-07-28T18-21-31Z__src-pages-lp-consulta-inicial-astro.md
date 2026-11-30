---
target: /lp/consulta-inicial
total_score: 21
max_score: 36
na_heuristics: 7
p0_count: 3
p1_count: 2
timestamp: 2026-07-28T18-21-31Z
slug: src-pages-lp-consulta-inicial-astro
---
Method: dual-agent (A: design review · B: detector/browser evidence) — ambas isoladas, sintetizadas depois.

# Crítica — /lp/consulta-inicial (Persuade · mobile 375×812 · 90% do tráfego)

## Contexto medido em produção (30d, excluído localhost)
- 181 sessões · 25 cliques de WhatsApp · **13,8%**
- Chegou a 90% de rolagem: **24%** — igual aos benchmarks internos (limpeza 24%/22,2% conv; emergência 30%/31,9% conv)
- **Atenção não é o gargalo.** As páginas que convertem 2–3× têm a mesma profundidade de leitura.
- LP intocada desde 06/07 (sticky bar); hero de 03/07. **13 das 16 LPs PT usam a mesma pilha de componentes.**
- É a única LP de tráfego alto **sem LPStatsBar**.
- **13,5% dos leads novos procuram convênio** (Last Mile, 2 semanas); entre pacientes da base, zero.

## Design Health Score

| # | Heurística | Nota | Questão-chave |
|---|---|---|---|
| 1 | Visibilidade do estado | 3 | 10,2 telas sem indicador de progresso; link externo abre nova aba sem aviso |
| 2 | Correspondência com o mundo real | 2 | O H1 não contém nenhuma palavra que a pessoa buscou |
| 3 | Controle e liberdade | 3 | Nada modal; mas 6 CTAs em `target="_blank"` e nenhuma saída além do WhatsApp |
| 4 | Consistência e padrões | 2 | 5 rótulos p/ a mesma ação; "CRO-RJ 27509" vs "27.509" na mesma dobra; 4 verdes diferentes no código |
| 5 | Prevenção de erros | 2 | Nada diz que é particular antes do 4º item do FAQ → lead de convênio se auto-agenda |
| 6 | Reconhecimento vs. memorização | 2 | "WhatsApp 24h" 6× vs "Seg–Sex 9h–19h" no rodapé; passos sem numeração |
| 7 | Flexibilidade e eficiência | n/a | Superfície de ação e visita únicas — não há acelerador a projetar |
| 8 | Estética e minimalismo | 2 | 8.282px (10,2 telas) para "mandar uma mensagem"; stats repetidos 3× |
| 9 | Recuperação (tratamento de objeção) | 2 | FAQ bom, mas a 78% de rolagem e todo fechado; telefone não é link `tel:` |
| 10 | Ajuda e documentação | 3 | 6 perguntas legítimas e honestas — perdem por posição |
| **Total** | | **21/36 = 58%** | **Aceitável, com teto baixo** |

## Veredicto de especificidade
**Genérica com boa pele.** Confirmado por três vias independentes: a crítica de design (composição de componentes compartilhados, foto do hero é o default do componente, ícones atribuídos por índice do array), o git (nenhuma mudança de conteúdo desde 06/07) e a varredura de pilha (13 de 16 LPs iguais). A paleta é autoral; a arquitetura não.

## Onde os dois assessments concordaram (alta confiança)
- Botão de WhatsApp do header: **74×34px** — abaixo do alvo de toque de 44px, e é o CTA sempre visível
- Eyebrow do hero e selos de confiança: **3,28:1** — reprovam AA
- **Landscape mobile decapita o H1**: header fixo cobre o eyebrow inteiro e ~43px do título
- 6 CTAs de WhatsApp, 5 rótulos diferentes
- **Zero regras de `:focus`/`:focus-visible`** em 216 regras CSS
- Página com 8.282px = 10,2 telas
- CTA do hero em y=713 num viewport útil de 703–723px

## O detector achou o que a crítica de design não viu
**O CTA principal reprova contraste — e é o pior caso do site.**

| Verde | Contraste c/ branco | Onde |
|---|---|---|
| `#25D366` → `#20BD5A` | **1,98:1 – 2,47:1** | `LPHeroFullBleed.astro:137` — CTA do hero de ~13 LPs |
| `#128C4A` | 4,31:1 | componentes do site |
| `#0F7540` | **5,77:1** ✅ | LP de clareamento (V2) |

O `clareamento-dental.astro:612` já traz o comentário com o raciocínio: *"O #128C4A do site dá 4,30:1 com texto branco — reprova AA por pouco. #0F7540 (já usado como hover no site) dá 5,8:1."* **A correção existe, está documentada e foi aplicada em uma LP só.** O componente de hero de todas as outras usa o pior verde do repositório.

## A crítica de design achou o que o detector não pega
- **H1 sem message match**: "Cada Caso É Único — Sua Consulta Também Deveria Ser" não tem "dentista", "Ipanema" nem "consultório". O único texto com correspondência é o eyebrow de 11,5px que reprova contraste.
- **Convênio/particular escondidos** no 4º de 6 acordeões, a 78% da rolagem.
- **`LPGuide.astro:37-39` descarta o campo `number`** do config e desenha o mesmo check dourado nos 4 passos — o processo vira lista de features.
- **Ícone errado por fallback**: `getStatIconPath('Mínimo por Consulta')` não casa "hora" e cai no default — "1h+" recebe ícone de medalha, igual a "20+ Anos".
- **Único link externo da página leva ao Google Maps**, colado abaixo do CTA principal — manda o comparador para a lista de concorrentes de Ipanema.
- Telefone do rodapé não é link `tel:`.
- Os mesmos 4 fatos aparecem 3× com 3 redações diferentes.

## Falsos positivos e ruído descartados
- `overused-font: Montserrat` (6 ocorrências): mecanicamente correto, mas Montserrat é a fonte da marca no BRAND.md. **O briefing manda — descartado.**
- `flat-type-hierarchy` em `Base.astro:208`: o agente verificou que os seletores são dos slots padrão do Base, **substituídos integralmente pelo LPLayout**. É CSS morto enviado ao cliente, não um problema renderizado.
- `side-tab` em `LPProblem.astro:87`: borda dourada de 4px — é a linguagem visual da casa, não um defeito.

## Problemas prioritários

**[P0] O CTA principal é ilegível por contraste (1,98:1).** Texto branco sobre verde WhatsApp claro, no botão que carrega todo o funil, numa página onde 90% do tráfego é mobile — frequentemente na rua, sob sol. Fix: trocar o gradiente de `LPHeroFullBleed.astro:137` por `#0F7540`, que já existe no repo, já está validado em 5,77:1 e já roda na LP de clareamento. Uma linha; afeta o CTA de ~13 LPs.

**[P0] A dobra não confirma que a pessoa chegou no lugar certo.** ~90% do tráfego vem de "dentista zona sul", "consultório dentista", "dentista Ipanema", "dentista leblon" — buscas de comparação. O maior texto da página não responde nenhuma delas. Fix: H1 com as palavras da busca ("Dentista em Ipanema há 20 anos — sua consulta dura no mínimo 1 hora") e o aforismo atual como subheadline.

**[P0] Particular/convênio invisível até 78% da rolagem.** Custo medido: 13,5% dos leads novos. Decisão do Patrick: deve constar, sem gritar. Fix: adotar o `LPStatsBar` logo após o hero — é o padrão das LPs que convertem, é discreto por construção, e resolve dois problemas juntos (sobe os sinais de confiança hoje enterrados em 14px cinza e declara o particular).

**[P1] Alvo de toque do CTA sempre visível: 74×34px.** É o primeiro CTA da página e o único permanentemente na tela. Fix: altura mínima 44px e rótulo visível a partir de 375px.

**[P1] Landscape mobile decapita o H1.** A partir de 768px de largura o hero vira desktop (`min-height:86vh` + centralização) e, com 375px de altura, o conteúdo cai atrás do header fixo. Fix: condicionar o bloco desktop a `(min-width:768px) and (min-height:600px)`.

**[P2] Zero estilo de foco em 216 regras CSS.** Não há supressão de `outline`, então o padrão do navegador aparece — mas é laranja de 0,79px sobre botão verde.

## Red flags por persona (auto-selecionadas: Jordan, Casey, Riley)
- **Jordan (comparando 4 dentistas):** o endereço só aparece a 96% da página, em texto pequeno no rodapé roxo. Não há mapa, foto da fachada nem do consultório — as duas únicas imagens são retratos da doutora. Para busca local, endereço é critério nº 1.
- **Casey (mobile, uma mão):** o CTA do hero fica na borda inferior ou abaixo dela com a barra do Chrome; o único link externo da página está colado nele e leva ao Google Maps; 5 telas inteiras entre o primeiro e o segundo ponto de conversão.
- **Riley (borda):** landscape quebra o hero; os 6 `<details>` abrem simultâneos e empurram o conteúdo sem ancoragem; telefone não é `tel:`.

## Perguntas
1. Se o visitante levasse **uma frase** desta página, qual deveria ser? Hoje leva "cada caso é único", que qualquer dentista escreve.
2. O único link externo leva de volta à lista de concorrentes. Foi decidido ou herdado?
3. A LP de limpeza converte 22,2% com arquitetura quase idêntica. A diferença não é o layout — é a intenção da busca. O que esta página precisa fazer que a de limpeza não precisa? (Fechar uma comparação, não explicar um serviço.)
4. 4.000+ pacientes em 20 anos e 18 avaliações no Google. Quanto vale uma campanha de avaliações comparada a este trabalho todo?
