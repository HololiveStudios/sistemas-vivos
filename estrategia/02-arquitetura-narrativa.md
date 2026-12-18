# 02 — Arquitetura narrativa: storyboard seção a seção

**Conceito-assinatura:** *o sistema está vivo* — um núcleo neural (clusters, hubs, sinapses,
anéis quebrados) que reage ao visitante, nasce no hero, adoece no capítulo da dor, se organiza
no capítulo do método, vira índice de projetos, e no fechamento pulsa em sincronia com o CTA.
A metáfora não é enfeite: ela é a tese comercial — *"software não é página bonita, é organismo
que sustenta a operação"*. Se trocar o nome no topo, o site quebra: nenhum outro desenvolvedor
tem esse núcleo como identidade.

**Gramática fixa de capítulo (Apple):** headline-afirmação → visual dominante → 1–2 linhas de
apoio → dado concreto em tipo pequeno. Um foco por tela. Saliência é soma zero: em cada tela,
**um** elemento é o mais saliente, e ele é sempre o próximo passo mental desejado.

**Sistema de cor com escassez:** fundo quase-preto `#07090c`, off-white `#e8f2f0`, e **um único
acento ciano `#59e3ff`** que só aparece em três funções: (1) a palavra-chave da headline,
(2) o estado "vivo" do núcleo, (3) o CTA. Nunca em ícone decorativo, nunca em borda de card.
Âmbar aparece **uma única vez na página inteira** — no capítulo da dor (cap. 3) — e some para
sempre; é o Von Restorff negativo que faz o ciano do restante parecer saúde por contraste.

**Tipografia:** grotesca display gigante (tracking −0,04em, leading 0,85) + serifada itálica
como voz de contraste (a palavra emocional de cada headline) + mono 11px caixa-alta nos cantos
(meta: nome, lugar, índice do capítulo, status). A serifada itálica é sempre o verbo/sentimento;
a grotesca é sempre o fato. O visitante aprende essa gramática no cap. 1 e lê o resto sem esforço
(fluência construída).

**Regra de leitura:** o visitante lê 20–28% das palavras. Portanto **as headlines sozinhas,
lidas em sequência, contam a história inteira**: "Eu construo sistemas vivos → Sua operação
está sangrando em silêncio → Eu já estive do lado de dentro → Sistemas que rodam hoje →
Como um sistema nasce → Sem surpresa, sem refém → Quanto custa parar de sangrar →
Vamos ligar o sistema?" Quem só escaneia títulos recebe o pitch completo (layer-cake).

---

## Mapa da página (12 capítulos)

| # | Capítulo | Trabalho psicológico | Gatilho principal |
|---|----------|---------------------|-------------------|
| 0 | Ignição (loader-cortina) | Qualidade percebida em 1s | Fluência / expectativa |
| 1 | Hero — o núcleo acorda | Identidade + promessa em 3s | Ruptura (Von Restorff) + autoridade |
| 2 | Manifesto — design primeiro | Crença compartilhada | Unidade / afinidade |
| 3 | A dor — sistema doente | Custo de não agir | Aversão à perda |
| 4 | Origem — lado de dentro | "Ele entende minha operação" | Unidade + autoridade demonstrada |
| 5 | Prova — índice de projetos | Evidência, não promessa | Autoridade / prova social honesta |
| 6 | **Pico** — sistema ao vivo | Momento "uau" memorável | Peak-end (pico) + compromisso |
| 7 | Método — como nasce | Previsibilidade = segurança | Redução de risco |
| 8 | Oferta — 3 caminhos | Decisão estreita | Hick + Von Restorff (recomendado) |
| 9 | Preço — faixa aberta | Sem custo surpresa | Fricção removida (Baymard) |
| 10 | Objeções — perguntas reais | Desarmar o "mas…" | Reversão de risco |
| 11 | Fechamento — ligar o sistema | Ação em 1 toque | Peak-end (fim) + compromisso |
| — | Rodapé mínimo | Confiança burocrática | Fluência |

Onde ficam as peças comerciais: **prova** nos caps. 4–6 (antes de qualquer oferta),
**objeções** no cap. 10 (depois do preço, porque é lá que elas nascem), **preço** no cap. 9
(nunca escondido, nunca no hero), **fechamento** no cap. 11 com CTA repetido — e só —
nos caps. 1, 9 e 11 (escassez de CTA: três aparições, sempre idênticas).

---

## Capítulo 0 — Ignição (loader-cortina, ≤1,2s)

- **Objetivo psicológico:** definir o padrão de qualidade antes da primeira palavra. Os
  primeiros 2 segundos calibram se isto é "site de dev" ou "produto dirigido". Também compra
  tempo para fontes/canvas sem tela branca (fluência: nunca mostrar o esqueleto).
- **Gatilho:** expectativa/priming — o que vem depois é julgado contra esta abertura.
- **Olho:** 1º o ponto central único (um nó acende) → 2º o anel que se fecha ao redor dele →
  3º o contador mono no canto inferior ("sistema iniciando… 100%").
- **Headline:** nenhuma. Só meta mono: `CARLOS AUGUSTO — SISTEMAS EM PRODUÇÃO`.
- **Copy de apoio:** nenhuma. Silêncio é o luxo.
- **Visual/motion e função:** um único nó ciano pulsa no centro, sinapses se conectam em
  cascata de 40ms até formar o núcleo em miniatura, e a cortina **se abre a partir dele**
  para o hero (o núcleo do loader *é* o núcleo do hero, só muda de escala — continuidade
  espacial, sem corte). Função: ensinar em 1s que existe um organismo aqui.
- **CTA:** ausente, deliberadamente. Pedir antes de entregar quebra a reciprocidade.
- **Tempo de atenção:** 0,8–1,2s (teto rígido; se assets atrasarem, o núcleo já está vivo e
  a cortina abre mesmo assim — loader nunca espera rede).
- **Se remover:** o hero entra "frio", fontes trocam na frente do visitante (CLS percebido),
  e perde-se o priming de qualidade. O site passa a parecer página, não produto.

## Capítulo 1 — Hero: o núcleo acorda

- **Objetivo psicológico:** em 3 segundos responder *quem é, o que faz por mim, por que
  acredito* — e plantar a imagem que será lembrada amanhã (a ruptura).
- **Gatilho:** Von Restorff (o núcleo reativo não existe em nenhum outro portfólio) +
  autoridade imediata (dado de produção na primeira tela).
- **Olho:** 1º o núcleo (movimento + brilho = saliência máxima, deslocado para a direita/
  centro-superior) → 2º a headline gigante ancorada embaixo à esquerda → 3º a linha de
  status com ponto pulsante e, ao lado, o CTA. No desktop o caminho desenha um Z preguiçoso;
  no mobile é vertical: núcleo → headline → status/CTA na zona do polegar.
- **Headline exata:** `Eu construo / sistemas *vivos*` ("vivos" em serifada itálica ciano).
- **Copy de apoio (2 linhas, linguagem do cliente):** "Ferramentas internas, integrações e
  automação que sustentam a operação todos os dias — não páginas bonitas que ninguém usa."
  Meta nos cantos: `CARLOS AUGUSTO` · `PAÇO DO LUMIAR — MA` · `FULL-STACK / BACK-END`.
  Spec em tipo pequeno: `3 ANOS E 6 MESES EM PRODUÇÃO REAL`.
- **Visual/motion e função:** núcleo neural em canvas reagindo ao cursor/toque (nós atraídos,
  pulsos viajando entre hubs, anéis quebrados orbitando). Função dupla: é a **prova ao vivo**
  da promessa (o site já é um sistema que reage) e o ímã de saliência que segura o olho
  tempo suficiente para a headline ser lida. Respiração lenta em repouso — vivo, não ansioso.
- **CTA:** um, primário, ciano sólido, ≥56px de altura: **"Falar no WhatsApp"**. Sem CTA
  secundário competindo; quem quer ver trabalho rola (a seta mono `role ↓` é o único convite
  secundário, em cinza).
- **Tempo de atenção:** 3s para decidir ficar; 6–10s para quem interage com o núcleo
  (interação = microcompromisso involuntário: quem tocou já investiu).
- **Se remover:** não há página. É o hook emocional (8–10% do arco Apple) e a única ruptura
  que justifica o resto ser fluente.

## Capítulo 2 — Manifesto: design primeiro

- **Objetivo psicológico:** transformar visitante em cúmplice. Quem concorda com a tese aqui
  passa a julgar os concorrentes por ela (compromisso com uma crença).
- **Gatilho:** unidade/afinidade — "pensamos igual sobre o que é um site bom".
- **Olho:** 1º a primeira palavra gigante à esquerda → 2º a palavra itálica ciano no meio da
  frase → 3º o fim da frase, que só acende quando o scroll chega (o olho é puxado pela luz).
- **Headline exata (é o próprio texto, tipografia-manifesto):** "Design primeiro. Código
  depois. A interface não nasce de componentes empilhados — nasce de *direção de arte*,
  tipografia e movimento. O código é só o mecanismo que apresenta a ideia."
- **Copy de apoio:** nenhuma além do manifesto. Capítulo de respiro: densidade mínima.
- **Visual/motion e função:** palavras acendem uma a uma conforme o scroll (scrub), de 13%
  para 100% de opacidade. Função: o visitante **controla o ritmo da leitura** e sente que
  está revelando, não recebendo — revelação progressiva Apple aplicada a texto. O núcleo
  some aqui; o silêncio visual depois do hero é o contraste que faz o manifesto parecer
  importante (respiro = preço).
- **CTA:** ausente. Capítulo de crença não vende; vender aqui barateia a tese.
- **Tempo de atenção:** 8–15s (é o capítulo mais lento da primeira metade — proposital:
  quem atravessa o manifesto já se auto-selecionou).
- **Se remover:** o site vira vitrine de projetos sem ponto de vista; o visitante compara
  preço com qualquer dev. É este capítulo que justifica cobrar mais que o template.

## Capítulo 3 — A dor: o sistema doente

- **Objetivo psicológico:** tornar visível o custo de **não** agir. Até aqui foi desejo;
  aqui entra a perda — que pesa ~2× o ganho equivalente.
- **Gatilho:** aversão à perda + status quo como concorrente.
- **Olho:** 1º o núcleo agora **âmbar e dessincronizado** (única aparição do âmbar na página
  — o olho vai direto ao que mudou) → 2º a headline → 3º as três afirmações de dor em
  cascata.
- **Headline exata:** "Sua operação está *sangrando* em silêncio."
- **Copy de apoio (três afirmações, nunca bullets):**
  "Pedido anotado no papel é pedido que some." /
  "Planilha que só uma pessoa entende é um funcionário refém." /
  "Site lento não perde visita. Perde o cliente que já ia comprar."
  Spec pequena: `CADA PROCESSO MANUAL É UM CUSTO QUE SE REPETE TODO DIA`.
- **Visual/motion e função:** o mesmo núcleo do hero, mas com clusters falhando: nós apagam
  aleatoriamente, pulsos morrem no meio do caminho, um anel gira fora de eixo, brilho âmbar
  discreto num cluster. Função: a metáfora vira diagnóstico — o visitante *vê* a própria
  operação doente sem ler um relatório. Movimento irregular = desconforto corporal leve,
  resolvido só nos capítulos seguintes (tensão narrativa).
- **CTA:** ausente ainda. Dor sem saída imediata empurra para o scroll (a saída é o próximo
  capítulo), não para o clique prematuro.
- **Tempo de atenção:** 6–10s. Desconforto não se prolonga; capítulo curto e cortante.
- **Se remover:** a oferta vira "mais um site" em vez de "parar a perda"; o preço do cap. 9
  passa a ser comparado com zero (não fazer nada) em vez de comparado com o sangramento.

## Capítulo 4 — Origem: eu já estive do lado de dentro

- **Objetivo psicológico:** responder "esse cara entende o meu mundo ou só sabe código?"
  antes que a pergunta seja feita. É o capítulo de confiança pessoal.
- **Gatilho:** unidade (mesma trincheira) + autoridade demonstrada (história verificável,
  sem número inventado).
- **Olho:** 1º o retrato/nome (rostos capturam saliência antes de texto) → 2º a headline →
  3º o diário de produção em mono, lido em varredura vertical.
- **Headline exata:** "Eu não aprendi operação em curso. *Vivi* ela."
- **Copy de apoio:** "Três anos e seis meses dentro de uma rede de supermercados: ERP e PDV
  TOTVS no ar, fila no caixa, balança, impressora, rede caindo em horário de pico — e as
  ferramentas internas que eu construía para a operação não parar."
  Diário mono (log de sistema, linhas entrando em cascata):
  `[2022-12] início — suporte, integração, ferramentas internas` ·
  `[deploy] ferramentas web/desktop em produção diária` ·
  `[integração] APIs REST entre sistemas que não se falavam` ·
  `[sustentação] ERP/PDV · Oracle · SQLite · análise de logs` ·
  `[automação] rotinas manuais virando processo automático` ·
  `[2026-06] 3 anos e 6 meses de produção real`.
- **Visual/motion e função:** fundo clareia pela primeira vez (alternância claro↔escuro como
  pontuação de capítulo) **ou** mantém escuro com o núcleo se reorganizando ao fundo, âmbar
  desaparecendo. O log entra linha a linha como terminal vivo. Função: o formato-log é prova
  de identidade — só quem viveu produção escreve assim; e a cascata guia o olho na ordem certa.
- **CTA:** ausente. Confiança se constrói sem pedir nada.
- **Tempo de atenção:** 10–18s (capítulo de leitura real; é onde o visitante decide se gosta
  da pessoa — afinidade).
- **Se remover:** sobra um dev genérico com stack genérica; perde-se o diferencial que nenhum
  concorrente de template consegue copiar (a biografia).

## Capítulo 5 — Prova: índice de sistemas

- **Objetivo psicológico:** trocar promessa por evidência. Repertório amplo aqui (atrai),
  decisão estreita depois (converte) — lição das geleias de Iyengar & Lepper.
- **Gatilho:** autoridade demonstrada; prova social honesta (trabalho real, sem depoimento
  inventado — depoimento só entra com nome e permissão, e a ausência dele é compensada por
  demo e código público).
- **Olho:** 1º o título do primeiro projeto em escala gigante → 2º o visual que surge no
  hover/toque → 3º a meta mono (stack/ano) e o número do índice, descendo em layer-cake.
- **Headline exata:** "Sistemas que *rodam* hoje." (Não "meus projetos": rodar é o verbo da tese.)
- **Copy de apoio:** uma linha por projeto, problema→decisão, sem métrica inventada:
  PDV — "Ponto de venda nativo: o código encontra o caixa da loja." ·
  Chamados — "A fila do suporte virando processo com dono e prazo." ·
  Oli Poli Shop — "Loja rodando na borda, perto de quem compra." ·
  Delivery Sem Taxa — "Pedido direto, sem intermediário comendo a margem." ·
  PTZ Tracker — "Visão computacional que segue pessoas em tempo real."
  Meta: stack em mono pequeno (autoridade para quem entende, invisível para quem não).
- **Visual/motion e função:** índice editorial (número + título enorme + meta), **nunca grade
  de cards**. Cada projeto tem visual generativa própria em canvas (grade pulsante, fluxo,
  equalizador, órbitas, retículo de rastreamento) revelada no hover (desktop) ou já visível
  em faixa no toque/scroll (mobile). Função: cada visual é uma mini-demonstração de que o
  sistema está vivo — e o índice, por ser lista tipográfica, lê como repertório sério, não
  como vitrine de template.
- **CTA:** nenhum comercial; cada linha é link para o repositório/case (autoridade verificável
  em 1 clique). O clique aqui é investimento, não conversão.
- **Tempo de atenção:** 15–40s conforme interesse; é o capítulo de maior variância — quem
  fica aqui está se convencendo sozinho.
- **Se remover:** a página pede confiança sem apresentar prova; o preço vira ato de fé.
  É o capítulo que separa portfólio de anúncio.

## Capítulo 6 — Pico: o sistema ao vivo (clímax)

- **Objetivo psicológico:** criar o **momento mais intenso da visita**, aquele que a memória
  guarda (peak-end). Depois daqui, o visitante não lembra de "um site", lembra de "aquele
  sistema que reagiu a mim".
- **Gatilho:** peak-end (pico) + compromisso (interagir = investir) + reciprocidade (entregar
  uma experiência/ferramenta antes de pedir contato).
- **Olho:** 1º o núcleo em tela cheia, maior que no hero → 2º a instrução mono piscando
  (`toque para injetar um pedido`) → 3º o contador de eventos ao vivo no canto.
- **Headline exata:** "Isto não é uma imagem. *É um sistema.*" 
- **Copy de apoio:** "Cada toque seu vira um evento: entra, é processado pelos clusters e
  sai como resposta. É assim que eu construo — inclusive esta página, que está rodando
  agora no seu celular sem travar."
- **Visual/motion e função:** capítulo pinado (scroll preso por ~150vh): o visitante injeta
  eventos com toque/clique; pulsos nascem no ponto do toque, convergem aos hubs, disparam
  entre clusters e acendem um "log de produção" ao vivo (`[evento] pedido recebido →
  processado em 38ms`). Ao rolar, os anéis quebrados se alinham progressivamente — a
  sincronização como clímax visual. Função: transformar a tese em experiência corporal;
  e provar performance (a promessa "produção" demonstrada no aparelho do visitante).
  Reduced-motion: frame estático digno + log textual, sem punir quem desativou animação.
- **CTA:** ausente durante o pico (não interromper o clímax com venda); ao fim do pin, uma
  única linha mono: `quer um sistema assim na sua operação? continue ↓`.
- **Tempo de atenção:** 20–45s — o capítulo mais longo, de propósito (negligência de duração:
  o tempo aqui não pesa na memória, o pico pesa).
- **Se remover:** a página vira bem-feita e esquecível; sem pico, a avaliação retrospectiva
  depende só do final, e o preço perde a âncora emocional que o justifica.

## Capítulo 7 — Método: como um sistema nasce

- **Objetivo psicológico:** depois do desejo (pico), vem o medo: "como isso funciona na
  prática? vou ficar refém? vai atrasar?" O método vende previsibilidade.
- **Gatilho:** redução de risco percebido (ataca a aversão à perda, não o desejo).
- **Olho:** 1º o numeral gigante do passo atual (01→04, oversized, vazado) → 2º a afirmação
  do passo → 3º a linha de apoio e o prazo em mono.
- **Headline exata:** "Sem surpresa. *Sem refém.*"
- **Copy de apoio (4 afirmações, uma por tela curta ou em cascata):**
  "01 Diagnóstico — eu mapeio onde sua operação perde tempo e dinheiro antes de escrever código."
  "02 Protótipo vivo — você usa a primeira versão em dias, não em meses."
  "03 Produção acompanhada — marcos com a sua aprovação; nada entra no ar sem você ver."
  "04 Autonomia — código, acessos e documentação são seus. Eu construo, você é dono."
  Spec pequena: `CADA ETAPA TEM ENTREGÁVEL E PRAZO NOMEADOS`.
- **Visual/motion e função:** numerais oversized com contorno vazado que se preenchem conforme
  o scroll; uma linha-sinapse vertical conecta os passos (o núcleo virou processo). Função:
  ordem visual = ordem mental; o preenchimento progressivo comunica avanço sem barra de
  progresso genérica.
- **CTA:** ausente. Método é capítulo de segurança; o pedido vem depois da oferta.
- **Tempo de atenção:** 12–20s.
- **Se remover:** o visitante deseja mas não se sente seguro; a objeção "e se der errado?"
  fica sem resposta até o cap. 10 — tarde demais, ele já saiu.

## Capítulo 8 — Oferta: três caminhos, um recomendado

- **Objetivo psicológico:** converter repertório amplo em decisão estreita. Três opções
  comparáveis, uma isolada como recomendada.
- **Gatilho:** Hick (poucas opções) + Von Restorff (o recomendado é o único diferente) +
  compromisso (escolher um caminho já é um "sim" parcial).
- **Olho:** 1º o caminho central/recomendado (maior, ciano, elevado) → 2º os dois laterais
  para comparar → 3º a linha "não sabe qual? o diagnóstico decide" abaixo.
- **Headline exata:** "Três jeitos de *começar*."
- **Copy de apoio (nomes pelo resultado, nunca pela tecnologia):**
  **Presença** — "Site que vende sua empresa enquanto você dorme." ·
  **Operação** *(recomendado)* — "Sistema interno que corta o processo manual da sua equipe." ·
  **Produto** — "Sua ideia virando software que clientes pagam para usar."
  Cada um com 3 entregáveis concretos em linhas curtas. Abaixo: "Não sabe qual é o seu?
  O diagnóstico gratuito aponta — sem compromisso de fechar."
- **Visual/motion e função:** três colunas tipográficas assimétricas (a central ~15% maior,
  única com acento ciano e núcleo em miniatura pulsando); no mobile, pilha vertical com o
  recomendado **primeiro** (polegar e olho encontram a recomendação antes das alternativas).
  Hover/toque levanta o caminho e acende suas sinapses. Função: a hierarquia visual decide
  antes da leitura — quem não quer pensar escolhe o que brilha, e é a escolha certa.
- **CTA:** um por caminho, mas só o recomendado em ciano sólido ("Começar pela Operação");
  os outros em contorno discreto. Três botões, um saliente — saliência continua soma zero.
- **Tempo de atenção:** 15–30s (capítulo de comparação; tempo aqui é bom sinal).
- **Se remover:** o visitante sai com desejo difuso ("um dia eu faço um site") em vez de uma
  escolha nomeada; e o WhatsApp recebe "quanto custa um site?" em vez de "quero o caminho
  Operação" — conversa muito mais fraca.

## Capítulo 9 — Preço: faixa aberta

- **Objetivo psicológico:** eliminar o custo surpresa, o maior assassino de conversão do
  Baymard (40% dos abandonos). Preço visível é sinal de confiança, não de barateamento.
- **Gatilho:** fricção removida + ancoragem (faixa alta primeiro ancora o valor) +
  reciprocidade (diagnóstico gratuito como porta de entrada de risco zero).
- **Olho:** 1º o número grande da faixa do caminho recomendado → 2º "a partir de" e as
  condições em mono → 3º a linha do diagnóstico gratuito com o CTA.
- **Headline exata:** "Investimento *sem susto*."
- **Copy de apoio:** faixas honestas por caminho — `[definir valores reais antes de publicar;
  formato: "a partir de R$ X · parcelável · manutenção opcional de R$ Y/mês"]` — mais a
  reversão de risco: "Primeira etapa com preço fechado e entregável definido. Se não fizer
  sentido para você, paramos ali — sem multa, sem refém."
- **Visual/motion e função:** números em escala display (gramática Apple de spec callout:
  número gigante + legenda pequena), respiro máximo ao redor — preço cercado de espaço lê
  como valor; preço apertado em card lê como promoção. O núcleo, ao fundo, pulsa calmo.
  Função: calma visual no momento de maior tensão da página.
- **CTA:** segunda aparição do CTA principal, idêntico ao do hero: **"Pedir diagnóstico
  gratuito"** (WhatsApp, mensagem pré-preenchida com o caminho escolhido no cap. 8 —
  message match interno: a conversa já começa no contexto certo).
- **Tempo de atenção:** 10–20s.
- **Se remover:** volta o "preço só no orçamento", que o visitante lê como "caro demais para
  mostrar" ou "vai me enrolar" — e a conversa no WhatsApp começa defensiva.

## Capítulo 10 — Objeções: as perguntas que você faria

- **Objetivo psicológico:** desarmar, na ordem em que nascem, os "mas…" que impedem o clique
  depois do preço: prazo, refém, suporte, "já tenho site", "não entendo de tecnologia".
- **Gatilho:** reversão de risco + afinidade (responder como pessoa, não como FAQ corporativo).
- **Olho:** 1º a pergunta em serifada itálica grande (a voz do visitante) → 2º a resposta
  curta em grotesca → 3º a próxima pergunta, em cascata.
- **Headline exata:** "Perguntas de quem já *quase* fechou."
- **Copy de apoio (pergunta → resposta de 1–2 linhas, tom direto):**
  "E se eu não gostar?" → "Você aprova cada marco antes de seguir. O risco é da primeira
  etapa, não do projeto inteiro." ·
  "Vou ficar refém de você?" → "Código, acessos e documentação são seus desde o primeiro dia." ·
  "Já tenho site/sistema." → "Então o diagnóstico mostra onde ele perde dinheiro — e se não
  perder, eu digo." ·
  "Não entendo nada de tecnologia." → "Ótimo: meu trabalho é traduzir operação em sistema,
  não te ensinar jargão." ·
  "Quanto tempo leva?" → "Protótipo em dias, produção com marcos nomeados. Prazo sem data
  é promessa; aqui é cronograma."
- **Visual/motion e função:** perguntas entram como falas (serifada = voz humana) e respostas
  como fato (grotesca) — a gramática tipográfica da página virando diálogo. Sem acordeão
  escondendo resposta (esconder = fricção + desconfiança); tudo aberto, rolável.
- **CTA:** ausente. Objeção respondida não precisa de empurrão; o fechamento é o próximo capítulo.
- **Tempo de atenção:** 15–30s para quem lê tudo; a maioria lê só a "sua" pergunta — e é
  exatamente para isso que cada par é autossuficiente.
- **Se remover:** as objeções vão para a conversa no WhatsApp (onde viram negociação) ou para
  o silêncio (onde viram abandono). Respondidas aqui, a conversa começa no "como começamos?".

## Capítulo 11 — Fechamento: ligar o sistema

- **Objetivo psicológico:** o **fim** que a memória guarda (peak-end). Última impressão =
  convite claro, caloroso, zero fricção. Nada de rodapé burocrático como última tela.
- **Gatilho:** peak-end (fim) + compromisso (micro-passo nomeado) + escassez apenas se
  verdadeira (agenda real, se houver — nunca contador falso).
- **Olho:** 1º o núcleo sincronizado, anéis alinhados, pulsando no ritmo do CTA → 2º a
  headline gigante → 3º o botão ciano na zona do polegar e, abaixo, a promessa de resposta.
- **Headline exata:** "Vamos *ligar* o sistema?"
- **Copy de apoio:** "Um toque abre a conversa. Você me conta onde a operação sangra; eu
  respondo com o diagnóstico e o primeiro passo — sem formulário, sem robô, sem compromisso."
  Spec pequena: `RESPOSTA EM ATÉ 1 DIA ÚTIL · DIAGNÓSTICO GRATUITO`.
- **Visual/motion e função:** o núcleo retorna em tela cheia, agora **sincronizado**: anéis
  alinhados girando como um só, pulsos regulares — a resolução visual da doença do cap. 3.
  O CTA pulsa no mesmo ritmo do núcleo (o botão faz parte do organismo). Função: fechamento
  emocional da metáfora — o visitante viu o sistema doente, viu o método, e agora vê o
  sistema saudável ao alcance de um toque.
- **CTA:** terceira e última aparição, idêntica: **"Falar no WhatsApp"**, ≥56px, zona do
  polegar, mensagem pré-preenchida. Pós-clique: a conversa já abre com contexto; se houver
  página de obrigado, confirmação imediata + próximo passo nomeado (peak-end pós-ação).
- **Tempo de atenção:** 5–10s para decidir; o capítulo é curto porque a decisão já foi
  construída — aqui só se colhe.
- **Se remover:** a página termina em FAQ/rodapé, a memória guarda burocracia, e o visitante
  que chegou até o fim (o mais quente) não encontra a porta.

## Rodapé mínimo (não é capítulo)

Uma linha mono: nome · cidade · GitHub · LinkedIn · © ano. Função: confiança burocrática e
saída para quem quer verificar (autoridade). Sem menu gigante, sem newsletter, sem redes
sociais competindo com o CTA que acabou de passar.

---

## Curva emocional da página (peak-end projetado)

```
intensidade
  ▲                                    ╭─ pico (cap.6)
  │        ╭─ manifesto               ╱
  │  hero ╱        ╲ dor    prova ╱‾‾‾╲ método/oferta
  │ ╱‾‾‾╱            ╲___╱‾‾‾‾‾╱       ╲___ preço/objeções
  │╱                                        ╲___╱‾‾ fechamento (fim alto)
  └──────────────────────────────────────────────────────► scroll
   0    1    2    3    4    5    6    7    8    9   10   11
```

- **Abertura alta** (hero): ruptura imediata — quem não sente nada em 3s não fica para o resto.
- **Vale deliberado** (dor, cap. 3): desconforto controlado; sem vale, não há alívio para vender.
- **Subida por evidência** (caps. 4–5): confiança acumulando, sem pico ainda.
- **Pico** (cap. 6): o momento mais intenso, posicionado a ~55% da página — depois da prova
  (para não ser truque vazio) e antes da oferta (para a oferta herdar a emoção).
- **Platô racional** (caps. 7–10): método, oferta, preço, objeções — emoção baixa, clareza
  alta; é onde a decisão se justifica para o "eu racional" e para o sócio.
- **Fim alto** (cap. 11): segundo ponto mais alto da curva. Pico + fim são o que a memória
  guarda (r=0,581 na meta-análise); a duração do meio quase não conta — por isso o meio pode
  ser denso em prova sem medo de "página longa".

## Caminho do olho — mobile × desktop

**Desktop** (viewport largo, mouse): capítulos esparsos permitem a lógica Z — meta nos cantos
emoldura, núcleo à direita, headline à esquerda embaixo, CTA no terminal inferior. Hover é
recompensa: índice de projetos revela visual, caminhos da oferta se levantam. O olho viaja
em diagonais longas; o respiro lateral é o que faz parecer caro.

**Mobile** (360–430px, polegar, maioria do tráfego de anúncio): **composição própria, não
desktop espremido**. Um eixo vertical único: visual no topo → headline → apoio → ação na zona
do polegar (terço inferior, alvo ≥56px). Meta dos cantos reduz a dois itens (nome + status).
Índice de projetos vira pilha com visual já visível (sem hover para revelar — toque é clique,
não pode ser prévia). Oferta empilha com o recomendado primeiro. Motion reduzida em amplitude,
nunca removida: o núcleo continua vivo com DPR ≤1,5 e pausa fora da tela. Headline quebra
projetada para 360px primeiro; desktop herda a quebra e ganha respiro.

**Constante nos dois:** primeiro olhar = o elemento vivo/diferente; segundo = a headline;
terceiro = o próximo passo. Se um capítulo precisar de um quarto ponto de atenção, ele está
com dois trabalhos — dividir ou cortar.

## Regras de integridade (inegociáveis)

- Nenhum depoimento, métrica, cliente ou prazo inventado. Prova é trabalho real + código
  público + história verificável.
- Escassez só se a agenda for real e nomeada; preço em faixa real antes de publicar
  (cap. 9 tem placeholder marcado até os valores serem definidos).
- Um anúncio = uma página de nicho: esta é a página-mãe; variantes por nicho (delivery,
  clínica, varejo) reaproveitam a arquitetura trocando hero, dor e prova (message match).
- Orçamento de performance da síntese vale para todos os capítulos: ≤400 KB, LCP ≤2,0s em
  4G, canvas pausado fora da tela, `prefers-reduced-motion` respeitado em cada motion acima.
