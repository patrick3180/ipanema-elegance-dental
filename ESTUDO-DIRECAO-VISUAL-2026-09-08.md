# Aparência genérica e direção visual do site

Data: 08/09/2026. Escopo: estudo e documentação; nenhuma implementação visual ou publicação.

## Diagnóstico

Há uma presença moderada de aparência genérica, concentrada no miolo da home. “AI slop” descreve aqui uma impressão de repetição, artificialidade e decoração sem propósito; não é uma inferência de autoria nem uma métrica objetiva. Não foi feita pesquisa com pacientes.

A identidade tem bons fundamentos: retrato real da Dra., paleta reconhecível, especialidade e localização explícitas, promessa concreta de tempo por consulta. A maior fragilidade está na apresentação repetida de informação: etiquetas pequenas, títulos centralizados, traço dourado, ícones em caixas arredondadas, sombras e cartões.

## O que eu mudaria

| Prioridade | Evidência observada | Sugestão | Dependência |
|---|---|---|---|
| Alta | Home: quatro cartões de diferenciais quase idênticos, com ícones de relógio, coração, impressão digital e escudo | Trocar o bloco por cena real de escuta e fatos abertos, sem caixas individuais | Nova fotografia e aprovação da composição |
| Alta | Home: nove tratamentos com renders anatômicos, fundo escuro e título sobre imagem | Reduzir protagonismo dos renders, experimentar títulos e descrições fora da imagem e manter navegação dos nove tratamentos | Curadoria de imagens e protótipo |
| Alta | `.svc-card` cresce 5% e sua foto 10%; descrição é revelada por hover | Manter cards estáveis e informações essenciais visíveis em mouse, teclado e toque | Mudança de componente |
| Alta | Branco sobre dourado e verde vivo aparece em ações do site | Melhorar contraste com ameixa/branco, verde escuro/branco ou ameixa/dourado | Verificação de cada contexto e preservação de tracking |
| Média | Repetição de etiqueta em caixa alta, título central e traço dourado | Remover decoração redundante e variar alinhamento conforme o conteúdo | Pode ser prototipado antes das fotos |
| Média | Seção iTero parece apresentação de produto: recorte, brilho e selo de liderança | Mostrar a Dra. usando a tecnologia para explicar o planejamento; linguagem factual | Foto e revisão de copy |
| Média | Home combina CTA dourado, CTA ameixa e WhatsApp verde vivo | Definir hierarquia de ações e reduzir quantidade de efeitos por botão | Decisão visual; sem trocar destinos ou labels |
| Média | Hero de Implantes em 390 px coloca retrato alto antes do título | Testar corte/ordem que revele assunto e ação mais cedo | Validação responsiva |
| Baixa | Contadores e decoração ao redor de fatos profissionais | Considerar números estáticos e apresentação mais direta | Aprovação visual; preservar valores reais |

## O que não mudaria agora

- Playfair Display e Montserrat: fazem parte da marca. Não são problema por si só.
- Ameixa, bege e dourado: preservar cores; melhorar papéis e contraste.
- Retrato da Dra.: é uma âncora de autenticidade, a ser enriquecida pela sessão profissional.
- Nome do tratamento, conteúdo SEO e CTA de consulta: não reescrever durante uma simplificação de layout sem avaliar o objetivo de cada página.
- LP Consulta Inicial: a primeira tela mobile observada é mais compacta e direta que o hero de Implantes. Não aplicar o diagnóstico da home a todas as LPs.
- Animações já aprovadas: não há motivo para desfazer tudo; há motivo para selecionar melhor onde cada gesto aparece.

## Exemplos de direção de conteúdo

Exemplos para aprovação, não textos já aplicados:

- “Tecnologia Digital Avançada” → “Planejamento com iTero Element 5D”.
- “Atendimento Individualizado” → “O plano é explicado antes de começar”.
- “Diferenciais / Por que a Dra. Carla Christoph?” → seção “Como é a sua consulta”, acompanhada de fotografia real e explicação concreta.

Não atribuir resultados clínicos à nova redação. Confirmar que cada frase corresponde à rotina da Dra. Não transformar todos os títulos em frases poéticas: tratamentos continuam fáceis de localizar pelo nome.

## Relação com o estudo anterior

O estudo “Movimento Silencioso” já resultou em luz, grão, hero sequenciado, botões, revelações, transições e WhatsApp animado. Esses itens não entram como trabalho novo nesta proposta.

Minha prioridade atual é composição e fotografia. Eu não avançaria em botão magnético, tilt de cards ou WebGL decorativo. A proposta conceitual de porcelana e luz apresentada na conversa anterior permanece experimental: pode também parecer genérica se for apenas uma escultura bonita sem informação. Não é uma recomendação para substituir todos os renders por objetos abstratos.

## Sequência sugerida

1. Usar DESIGN.md para orientar os próximos trabalhos sem mudar produção.
2. Após aprovação, preparar uma prévia de Diferenciais + Tratamentos com menos decoração; aproveitar fotos atuais enquanto as novas não chegam.
3. Incorporar as fotos profissionais, com foco em conversa e planejamento, e comparar novamente.
4. Validar leitura, contraste, teclado, mobile, performance e tracking; então decidir publicação e registrar o marco de marketing.

Não foi feita estimativa de ganho de conversão. Efeitos de negócio precisam ser medidos; uma comparação antes/depois isolada não prova causalidade.

## Evidências e limites

- Código: `astro/src/pages/index.astro`, especialmente `.diff-card`, `.svc-card`, `.svc-content p`, `.gold-sep`, `.eyebrow`, `.tech-glow` e CTAs.
- Sistema: `astro/src/layouts/Base.astro`, `SiteLayout.astro`, `LPLayout.astro`, `astro/src/styles/treatment.css`, `TreatmentHero.astro` e `SiteHeader.astro`.
- Observação no navegador: home desktop; hero Implantes desktop e 390 × 844; hero Consulta Inicial 390 × 844. Não realizada auditoria completa de blog, inglês e todas as LPs.
- Contraste calculado para cores sólidas: branco/dourado 2,85:1; branco/verde vivo 1,98:1; branco/verde escuro 5,77:1. Não são medições de todos os pixels do site.
- Divergências documentais: nomes de cores reutilizados com valores diferentes; formulário de contato presente apesar de decisão histórica; arquitetura Astro versus referências antigas ao React. Nenhuma dessas divergências foi corrigida neste estudo.
- Não usei nota percentual de “IA”: não há instrumento objetivo nesta análise que justifique esse número.

Documento de referência: [DESIGN.md](DESIGN.md).
