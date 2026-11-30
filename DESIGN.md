---
name: Dra Carla Christoph
description: Referência visual do site Astro com inventário observado e recomendações separadas
colors:
  primary: "#381F47"
  gold: "#B3955F"
  gold-dark: "#9D7F4F"
  linen: "#CFCBB4"
  warm-surface: "#FAF7F2"
  canvas-base: "#E8DFD2"
  white: "#FFFFFF"
  body-ink: "#333333"
  secondary-ink: "#525252"
  legacy-gray: "#6B6B6B"
  hero-ink: "#5C5647"
  whatsapp-bright: "#25D366"
  whatsapp-dark: "#0F7540"
typography:
  home-display-desktop:
    fontFamily: "Playfair Display, Georgia, serif"
    fontSize: "2.625rem"
    fontWeight: 600
    lineHeight: 1.14
  treatment-display-desktop:
    fontFamily: "Playfair Display, Georgia, serif"
    fontSize: "3.75rem"
    fontWeight: 400
    lineHeight: 1.25
  section-desktop:
    fontFamily: "Playfair Display, Georgia, serif"
    fontSize: "2.25rem"
    fontWeight: 600
    lineHeight: "2.5rem"
  body:
    fontFamily: "Montserrat, system-ui, -apple-system, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.5
  navigation:
    fontFamily: "Montserrat, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 500
  section-label:
    fontFamily: "Montserrat, system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 500
    letterSpacing: "0.2em"
rounded:
  button: "6px"
  hero-button: "8px"
  lp-button: "10px"
  treatment-card: "12px"
  portrait: "16px"
  pill: "9999px"
spacing:
  inline-small: "8px"
  content-small: "16px"
  gutter-mobile: "24px"
  gutter-desktop: "32px"
  section-mobile: "64px"
  section-tablet: "80px"
  section-desktop: "96px"
components:
  button-purple-current:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
    rounded: "{rounded.button}"
    padding: "1.25rem 1.5rem"
  button-gold-current:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.white}"
    rounded: "{rounded.button}"
    padding: "1.5rem 2rem"
  hero-button-current:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.white}"
    rounded: "{rounded.hero-button}"
    padding: "0.9rem 1.75rem"
  lp-button-current:
    backgroundColor: "{colors.whatsapp-dark}"
    textColor: "{colors.white}"
    rounded: "{rounded.lp-button}"
  differential-card-current:
    backgroundColor: "{colors.white}"
    textColor: "{colors.primary}"
    rounded: "{rounded.portrait}"
    padding: "2rem"
---

# Design system da Dra Carla Christoph

## Overview

**Referência de marca: luxo silencioso.** Uma profissional experiente, presente e acessível, com tempo para ouvir, explicar e planejar. A imagem do consultório deve transmitir esse cuidado por pessoas, espaço, linguagem e legibilidade.

**Data:** 08/09/2026. **Status:** inventário descritivo e proposta de direção; nenhuma alteração visual executada. O frontmatter registra valores encontrados, inclusive variantes com limitações. Nomes terminados em `current` identificam o estado atual, não a aprovação de sua reprodução indiscriminada. Recomendações neste documento ainda não são decisões de redesign aprovadas.

**Hierarquia:** AGENTS.md / CLAUDE.md e BRAND.md continuam definindo as regras do projeto. TRACKING.md rege conversões; CONTENT.md rege páginas e conteúdo. Este arquivo complementa esses documentos, sem substituir decisões de marca, marketing ou SEO. Divergências entre documentação histórica e código são registradas, não resolvidas automaticamente.

### Escopo e fontes

- Inspeção visual publicada: home em desktop, hero de Implantes em desktop e celular, hero de Consulta Inicial em celular. Leitura adicional dos componentes compartilhados. Não é uma auditoria visual de todas as rotas, nem um teste completo de acessibilidade ou conversão.
- Implementação atual: `astro/src/pages/index.astro`, `astro/src/layouts/Base.astro`, `SiteLayout.astro`, `LPLayout.astro`, `astro/src/styles/treatment.css`, componentes `site`, `treatment` e `lp`.
- Fontes de marca: BRAND.md e decisões de ESTUDO-MODERNIZACAO-VISUAL.md. TECH.md e trechos do brain ainda descrevem a SPA React; para extrair o visual atual, consultar primeiro Astro. Não aplicar mudanças ao React legado supondo que atingirão produção.
- Formato: YAML com tokens e seções compatíveis com a referência DESIGN.md. Metadados complementares em `.impeccable/design.json`; diagnóstico em `ESTUDO-DIRECAO-VISUAL-2026-09-08.md`.

### O que preservar

Retratos verdadeiros da Dra., paleta ameixa e bege, Playfair Display com Montserrat, conteúdo específico, identificação profissional, consulta de no mínimo uma hora e acesso direto ao WhatsApp. O fato de uma fonte ou cor também aparecer em sites gerados por IA não justifica descartar uma identidade já adotada.

### Composição e espaçamento observados

Home: container com limites progressivos de 640, 768, 1024, 1280 e 1400 px; padding lateral de 24 px, passando a 32 px a partir de 1024 px. Serviços: `.container-custom` com máximo de 1400 px; `.content-container` com máximo de 80rem. Seções usam 64 / 80 / 96 px por lado vertical nos breakpoints 768 e 1024 px. Esses valores descrevem padrões compartilhados; heros e LPs têm exceções.

**Proposta:** variar composição pela função. Apresentação pode ter retrato com texto; a consulta pode usar uma cena real e etapas abertas; tratamentos precisam de navegação clara; FAQ continua sendo pergunta e resposta. Não aplicar automaticamente título centralizado, traço dourado e grade de cartões a todas as seções.

## Colors

### Paleta observada e uso

| Papel | Token deste documento | Origem e cuidado |
|---|---|---|
| Ameixa | `primary` | Comum à home, Base e serviços. Principal referência de títulos e ações institucionais. |
| Dourado | `gold`, `gold-dark` | Acentos, botões e separadores atuais. Não presumir contraste adequado para texto. |
| Bege da home e serviços | `linen` | Home declara HSL 51 22% 76%; serviços usam #CFCBB4. São próximos, não uma equivalência exata. |
| Superfície clara | `warm-surface` | `--dental-beige` em Base é #FAF7F2, diferente do bege de serviços. |
| Fundo base | `canvas-base` | Background do body em Base; seções frequentemente o cobrem. |
| Textos | `body-ink`, `secondary-ink`, `legacy-gray`, `hero-ink` | Diferentes papéis observados, sem uma escala semântica única consolidada. |
| WhatsApp | `whatsapp-bright`, `whatsapp-dark` | Verde vivo no site global; verde escuro confirmado no CTA da LP Consulta Inicial. Não copiar isoladamente CSS antigo do LPHero ignorando overrides. |

### Contraste e evolução proposta

Cálculo sobre cores sólidas sRGB, sem fotografia, transparência, sombra ou gradiente:

| Texto / fundo | Contraste aproximado | Leitura |
|---|---:|---|
| Branco / dourado | 2,85:1 | Insuficiente mesmo para texto grande pelo critério AA de contraste. |
| Branco / verde vivo | 1,98:1 | Insuficiente para texto. |
| Branco / verde escuro | 5,77:1 | Adequado para texto normal. |
| Ameixa / dourado | 5,07:1 | Alternativa viável para rótulos em fundo dourado. |
| Cinza #525252 / bege #CFCBB4 | 4,78:1 | Adequado para texto normal sólido. |

**Proposta:** preservar a paleta e melhorar suas combinações. Preferir ameixa com texto branco nas ações institucionais; usar o verde escuro já existente para WhatsApp com texto branco. Dourado pode continuar em detalhes ou com texto ameixa. Validar cada composição final, inclusive foco, links, transparências e texto sobre foto.

Para futuras implementações, definir papéis semânticos de fundo, superfície, texto e ação antes de consolidar as variáveis CSS. Não substituir globalmente todas as ocorrências de “beige” ou “gray”: seus usos atuais diferem.

## Typography

### Identidade e hierarquia atual

Fontes locais em Base: Playfair Display 400 / 600; Montserrat 400 / 500 / 600. Não introduzir CDN de fontes para reproduzir o sistema.

| Uso | Tamanho observado | Peso e entrelinha |
|---|---|---|
| H1 home | `clamp(1.75rem, 5.2vw, 2.625rem)`; desktop 2.625rem | 600; 1,14 |
| H1 TreatmentHero | 2.25 / 3 / 3.75rem em mobile / 768 / 1024 px | 400; 1,25 |
| H2 compartilhado | 1.875rem; 2.25rem a partir de 768 px | 600; 2.25 / 2.5rem |
| Texto base | 1rem | 400; 1,5 |
| Descrição de tratamento | 1.125rem | Entrelinha 1,625; máximo 42rem |
| Menu desktop | 0.875rem | 500 |
| Etiqueta de seção da home | 0.75rem | 500; caixa alta; tracking 0,2em |

LPs têm escalas próprias. O hero publicado da Consulta Inicial, a 390 px, apresentou H1 de 25,6 px, peso solicitado 700 e entrelinha 29,184 px. Não elevar esse valor a padrão global. Há seletores pedindo 700 ou 500 de Playfair sem esses arquivos em Base; revisar pesos sintetizados antes de adicionar fontes.

### Direção proposta

- Manter as duas famílias. Resolver repetição por hierarquia, fotografia e composição.
- Usar caixa normal nos títulos e rótulos de conteúdo. Reservar etiquetas em caixa alta a contextos onde acrescentem informação.
- Não destacar automaticamente a última expressão de todo título em dourado.
- Preferir texto de leitura alinhado à esquerda; centralizar frases realmente curtas ou blocos de síntese.
- Trabalhar com linhas de aproximadamente 55–70 caracteres para prosa; validar tamanho no celular. Não reduzir texto para encaixar um cartão.
- Preservar H1, intenção de busca e conteúdo SEO até existir escopo aprovado para copy. Uma limpeza visual não autoriza reescrever títulos estratégicos.

## Elevation

### Vocabulário atual

| Estilo | Valor observado |
|---|---|
| `.shadow-soft` em serviços | `0 4px 20px rgba(0,0,0,0.08)` |
| `.shadow-elegant` em serviços | `0 10px 40px -10px rgba(56,31,71,0.2)` |
| `.shadow-gold` em serviços | `0 4px 12px rgba(179,149,95,0.3)` |
| CTA ameixa home | `0 10px 24px rgba(56,31,71,0.18)` e duas sombras internas |
| Cartão diferencial home | Sombra suave em repouso; sombra dupla e subida de 4 px no hover |

O site usa relevo em botões, cartões, fotografias e elementos flutuantes. Isso está implementado; não significa que toda superfície nova deva receber sombra.

**Proposta:** reduzir a quantidade de elementos elevados. Texto explicativo pode ficar diretamente no fundo. Dropdown pode continuar elevado porque se sobrepõe ao conteúdo. Botão precisa distinguir seus estados, mas não acumular sombra ampla, brilho e mudança grande de escala. Evitar brilho difuso atrás do equipamento e selos decorativos sobrepostos.

### Movimento

“Movimento Silencioso” já implementado: entrada do hero, assentamento da foto, luz e grão, resposta dos botões, revelações ao rolar, sublinhado de navegação, transições de página e anel do WhatsApp. Não apresentar esses itens como novidades pendentes.

**Proposta de refinamento:** feedback de ações em cerca de 150–250 ms; entradas pontuais em 400–700 ms; conteúdo principal disponível sem esperar o término de uma apresentação. Manter reduced motion e fallback visível. Esses intervalos são propostas, não os tempos atualmente padronizados.

Não acrescentar inclinação de cartões, cursor especial, botão magnético ou animação contínua apenas para modernizar. Se mantida, luz ambiente deve ter baixa intensidade e competir pouco com a leitura. CSS e “zero JS novo” não garantem custo zero: medir LCP, CLS e resposta no celular após qualquer mudança.

## Components

### Header e navegação

Site: marca, avaliação Google real, navegação e idioma; menu móvel próprio. Fonte de implementação: `astro/src/components/site/SiteHeader.astro`. Sublinhado dourado já anima no desktop. Manter descoberta dos tratamentos e foco por teclado. Não copiar transparência do header para todos os cartões.

LP: header enxuto e sem navegação institucional, conforme `LPLayout.astro`. Não generalizar o header da home para campanhas.

### Hero

Home combina retrato real, título e CTA; serviços usam `TreatmentHero.astro`; LPs usam componentes e overrides próprios. Fotos não são intercambiáveis sem considerar corte, contraste e espaço para texto.

**Proposta mobile:** no hero de Implantes observado, a foto vem antes do título e ocupa grande parte da primeira tela. Estudar um corte menor ou ordem que apresente tratamento e ação mais cedo. A LP Consulta Inicial tem composição mais compacta e deve ser analisada separadamente.

### Ações

As variantes no YAML registram o estado atual. A proposta de combinação acessível de cores está em Colors. Um CTA primário por bloco de decisão; links secundários claramente reconhecíveis. Não esconder ação ou explicação indispensável atrás de hover.

Preservar `js-wa-cta`, `data-label`, destinos e handler de atribuição das páginas Astro em qualquer implementação futura. Ler TRACKING.md e o handler atual antes de editar. Não copiar handler React ou duplicar GTM por causa de um novo botão visual. Usar “consulta” para agendamento.

### Diferenciais

Estado atual: quatro cartões com ícone em quadrado arredondado, título e texto, sombra e hover. **Proposta:** substituir esse bloco por fotografia de uma conversa com a Dra. e três ou quatro afirmações abertas e específicas. Exemplos de temas: tempo reservado, explicação das opções, planejamento e acompanhamento. A execução depende de aprovação e das fotografias.

### Tratamentos

Estado atual na home: grade de três colunas no desktop, cards de 320 px de altura, renders anatômicos, sobreposição escura e texto. Card cresce para 1,05 e imagem para 1,1 no hover; descrições partem de opacity 0 e max-height 0.

**Proposta:** remover o crescimento conjunto, tornar descrições essenciais visíveis e testar título fora da foto. Manter nomes e links dos nove tratamentos. Um grid pode ser apropriado para navegação; evitar tratar todo conteúdo explicativo como o mesmo grid. A maior autonomia visual virá da curadoria de imagem, não de transformar todas as listas em layouts assimétricos.

Renders anatômicos podem ajudar em explicações técnicas. Não usá-los como linguagem dominante da vitrine. Não concluir que um arquivo foi gerado por IA apenas por seu aspecto.

### Tecnologia

Estado atual: seção ameixa, foto recortada do iTero, brilho, lista de benefícios e selo “Scanner #1 do Mundo”. **Proposta:** uma fotografia da Dra. explicando o planejamento com o equipamento real, acompanhada de texto específico. Revisar expressões superlativas antes de mantê-las; este documento não verifica alegações clínicas ou rankings de equipamento.

### Prova de confiança

Manter CRO visível, experiência e avaliações reais. Estatísticas são dados, não ornamentos. A contagem animada pode exibir valores intermediários e não deve ser usada para concluir que existe inconsistência nos números finais. **Proposta:** simplificar decoração e considerar exibição estática dos fatos.

Depoimentos seguem BRAND.md, com texto verdadeiro e atribuição no formato permitido. Não inventar pessoas, bairro, profissão ou citação para preencher layout. Avaliação Google e depoimento editorial são componentes diferentes.

### FAQ e formulários

FAQ: preservar estrutura de pergunta e resposta, controles acessíveis e conteúdo técnico. Não adicionar animação que atrase a leitura.

Existe formulário de contato na home publicada e no código, apesar de a documentação central dizer que foi removido. Registrar como divergência; não transformar sua presença em recomendação para novas páginas. Para manutenção do existente, conservar labels, erros legíveis, estados e foco; resolver a estratégia de contato em tarefa própria.

### Imagens e formatos

Priorizar a sessão fotográfica real. Usar o briefing em `output/pdf/Briefing-fotografia-video-Dra-Carla.pdf`: retratos horizontais e verticais, escuta, planejamento e fundos vazios correspondentes. Manter dimensões reservadas, versões responsivas e carregamento apropriado.

Fotos em arco foram descartadas no estudo anterior. Não reintroduzir por padrão. Não usar procedimentos ou antes/depois por diretriz do projeto. Não apresentar cenários ou retratos gerados como documentação real do consultório.

## Do's and Don'ts

### Preservar e fazer

- Manter identidade, autenticidade e regras do brain.
- Escolher o formato da seção conforme a informação.
- Priorizar leitura, contraste e navegação no celular.
- Usar fotos reais para mostrar pessoa, ambiente e cuidado.
- Documentar exceções de LP, serviços e home antes de unificar CSS.
- Tratar as recomendações deste documento como propostas até aprovação.

### Evitar

- Repetir etiqueta, título centralizado, traço dourado e cartões em toda seção.
- Multiplicar sombras, brilhos e selos sem função informativa.
- Usar dentes renderizados como imagem principal de todos os tratamentos na home.
- Esconder conteúdo necessário no hover ou atrás de uma sequência de entrada.
- Copiar combinações de cor do inventário sem validar contraste.
- Trocar fontes ou paleta somente por serem comuns em sites feitos com IA.
- Confundir o inventário documentado com código já padronizado ou redesign aprovado.

### Critérios para aprovar uma implementação futura

Comparar desktop, 390 px e telas estreitas; teclado; preferência por movimento reduzido; conteúdo sem JavaScript; contraste real; corte de fotografia; sobreposição do WhatsApp; navegação e conversões. Medir performance antes e depois em condições comparáveis. Registrar a mudança de marketing quando houver implementação relevante. Nenhum teste de build ou performance foi executado para esta alteração exclusivamente documental.

Referências: [formato DESIGN.md](https://raw.githubusercontent.com/google-labs-code/design.md/main/docs/spec.md), [contraste de texto WCAG](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [movimento por interação](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html). As propostas estéticas são julgamento de design, não evidência de aumento de conversão.
