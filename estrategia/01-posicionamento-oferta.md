# 01 — Posicionamento e oferta

> Documento de estratégia do portfólio-modelo. Base: `SINTESE-TEORIA.md`,
> `pesquisa/01-psicologia-conversao.md`, `pesquisa/03-funil-anuncio-venda.md`.
> Regra: nenhum resultado, cliente, depoimento ou métrica inventada. Preços aqui são
> **proposta de posicionamento a validar em conversa real**, não estatística de mercado.

---

## 0. O problema que este documento resolve

Carlos tem dois públicos com moedas diferentes:

| | Pequeno negócio (litoral do MA) | Vaga pleno remota |
|---|---|---|
| Compra | Resultado: pedido, reserva, cliente | Risco reduzido: alguém que entrega em produção |
| Medo | Pagar e não voltar; sumir depois | Contratar e não sustentar sistema real |
| Linguagem | "pedido", "taxa", "WhatsApp", "Google" | "produção", "integração", "log", "deploy" |
| Prova que convence | Tela funcionando no celular dele | Código, arquitetura, histórico verificável |
| CTA | WhatsApp, 1 toque | GitHub / currículo / LinkedIn |

Página genérica ("desenvolvedor full-stack apaixonado por tecnologia") não fala com
nenhum dos dois: o dono da pousada não sabe o que é full-stack; o recrutador já leu
essa frase 400 vezes. A solução não é duas páginas desconectadas nem uma página
morna — é **um núcleo de identidade com duas portas de entrada** (§6).

O ativo que une os dois públicos é o mesmo fato, lido em duas línguas:

> **3 anos e 6 meses sustentando sistema em produção real** (São Jorge Super:
> ERP/PDV TOTVS, Oracle/SQLite, ferramentas internas, automação, integração via API).
> Para o negócio: "quem fez o sistema do supermercado faz o seu".
> Para a vaga: "já operou onde erro custa dinheiro, não onde erro custa nota".

Isso é o posicionamento. Não é "faço sites bonitos" (todo mundo diz) nem "domino
React" (commodity). É **software de operação, feito por quem já esteve do lado de
dentro da operação** — unidade de Cialdini (mesma dor vivida) + autoridade demonstrada.

---

## 1. Persona A — dono de pequeno negócio no litoral do Maranhão

Não é uma persona só; são quatro variações do mesmo arquétipo: **dono-operador**.
Ele atende, compra, fecha o caixa e responde o WhatsApp. Não tem equipe de
marketing, não tem tempo, e tecnologia para ele é custo até provar que é receita.

### 1.1 Restaurante / delivery

- **Dor concreta:** taxa de marketplace comendo a margem de cada pedido; pedido
  pelo WhatsApp virando bagunça em horário de pico (endereço errado, item
  esquecido, cliente sem resposta); cardápio em PDF/foto que ninguém atualiza.
- **Perda que ele sente (aversão à perda):** "cada pedido pelo app deixa uma fatia
  que era minha" — perda recorrente e visível, melhor enquadramento que "ganhe mais".
- **Objeções:** "já tenho iFood/Instagram" · "meu cliente não vai entrar em site" ·
  "não tenho tempo de alimentar outro sistema" · "quanto custa manter isso?"
- **Linguagem dele:** pedido, taxa, cardápio, entrega, horário de pico, cliente fiel.
  Nunca: "plataforma", "solução digital", "presença online", "engajamento".
- **Prova que funciona:** abrir no celular dele um cardápio que vira pedido no
  WhatsApp em 3 toques (projeto Delivery Sem Taxa como demonstração de conceito,
  rotulado honestamente como projeto/demonstração, não como cliente).
- **Momento de compra:** depois de fechar o mês e ver a taxa; quando o concorrente
  da esquina aparece no Google e ele não.

### 1.2 Pousada / hospedagem

- **Dor concreta:** comissão de OTA (Booking etc.) em cada reserva; dependência de
  plataforma que muda regra e ranking; hóspede que pesquisa no Google, não acha
  canal direto e reserva pelo intermediário.
- **Perda sentida:** reserva que era direta virando reserva comissionada.
- **Objeções:** "o Booking me traz hóspede" (verdade — não combater, complementar:
  canal direto é para quem já te conhece/indicado) · "temporada é curta, não compensa"
  · "não sei mexer com isso".
- **Linguagem:** reserva direta, diária, temporada, hóspede, indicação.
- **Prova que funciona:** página rápida com fotos, preço e botão de reserva no
  WhatsApp; aparecer na busca pelo nome da pousada + cidade.
- **Momento de compra:** pré-temporada; depois de uma reserva perdida por demora
  em responder.

### 1.3 Salão / barbearia / estética

- **Dor concreta:** agendamento por mensagem solta, furo de horário, cliente que
  marca e não vem, agenda no caderno/cabeça de uma pessoa só.
- **Perda sentida:** horário vazio que era dinheiro; sábado caótico.
- **Objeções:** "minha clientela é do bairro, vem pelo boca a boca" · "app de
  agendamento já existe" · preço (ticket do serviço é baixo, sensibilidade alta).
- **Linguagem:** horário, agenda, cliente fiel, sábado cheio.
- **Prova que funciona:** link de agendamento que o cliente abre e marca sozinho.
- **Observação honesta:** é o nicho de menor ticket e maior sensibilidade a preço
  dos quatro. Serve como volume/indicação, não como âncora de receita. Não liderar
  anúncio pago por aqui.

### 1.4 Loja / comércio local (varejo)

- **Dor concreta:** catálogo só no Instagram (some no feed, não aparece no Google);
  cliente perguntando preço um a um no direct; estoque/preço desatualizado.
- **Perda sentida:** cliente que procurou, não achou preço, comprou do concorrente.
- **Objeções:** "Instagram já vende" · "site é coisa de empresa grande".
- **Linguagem:** catálogo, preço, vitrine, cliente que chega pronto.
- **Prova que funciona:** catálogo rápido com botão de pedido (Oli Poli Shop como
  demonstração de conceito, rotulado como projeto).

### 1.5 Traços comuns (o que a página precisa respeitar)

1. **Celular é o escritório.** Ele vai abrir a página no 4G, entre um atendimento
   e outro. Performance não é detalhe técnico; é respeito pelo tempo dele.
2. **Confiança é local e pessoal.** Rosto, nome, cidade, "sou daqui / atendo a
   região" pesam mais que qualquer selo. Indicação vale mais que anúncio — o site
   precisa ser indicável (link que ele manda no grupo da família sem vergonha).
3. **Preço escondido = golpe na cabeça dele.** Faixa visível filtra curioso e
   desarma desconfiança (Baymard: custo surpresa é o maior motivo de abandono).
4. **Ele não compra site; compra o telefone tocando.** Toda seção traduz tecnologia
   em consequência operacional ou sai da página.
5. **Medo de ficar refém.** "E se você sumir?" é a objeção silenciosa nº 1 de quem
   já foi queimado por sobrinho/agência. Domínio e acessos no nome dele é argumento
   de venda, não detalhe contratual.

---

## 2. Persona B — recrutador / tech lead de vaga pleno remota

- **Dor concreta:** pilha de currículos indistinguíveis; medo de contratar quem só
  fez tutorial e trava no primeiro incidente em produção; vaga remota exige
  autonomia e comunicação escrita, que não aparecem no CV.
- **O que ele escaneia em segundos:** nível real (pleno de verdade ou júnior
  inflado?), stack compatível, evidência de produção, GitHub vivo e legível.
- **Objeções:** título formal anterior era de suporte (não "desenvolvedor") ·
  formação ainda em curso (ADS, UniCesumar — declarar "cursando", sem inflar) ·
  projetos pessoais são reais ou de curso?
- **Linguagem:** produção, integração, causa raiz, log, deploy, autonomia remota.
- **Prova que funciona:** repositórios públicos com README que explica decisão,
  projetos com arquitetura de verdade (PDV C++/Qt, PTZ Tracker YOLO, edge/Workers),
  e a narrativa São Jorge contada como engenharia, não como suporte.
- **O que ele NÃO quer ver:** lista de 40 tecnologias, barra de porcentagem de
  skill, "apaixonado por código", métrica inventada. Recrutador técnico detecta
  inflação em segundos e descarta o resto junto.

---

## 3. Proposta de valor em 3 níveis

Mesma verdade, três profundidades. Cada nível tem um lugar na página.

### Nível 1 — Manchete (3 segundos, teste dos 5 segundos)

Para o negócio (porta principal):
> **Seu negócio recebendo pedido e reserva direto — sem deixar taxa no caminho.**
> Site e sistema feitos por quem sustentou a operação de um supermercado por 3 anos e meio.

Para a vaga (porta secundária, §6):
> **Desenvolvedor Full-Stack que já operou em produção.**
> 3 anos e 6 meses de ferramentas internas, integrações e ERP/PDV onde erro custava dinheiro.

Regra: manchete é resultado + prova comprimida. Cargo e stack são sublinha, nunca manchete.

### Nível 2 — Mecanismo (por que funciona, 30 segundos)

"O problema não é falta de Instagram. É que cada pedido pelo marketplace paga
taxa, cada reserva pela plataforma paga comissão, e cada cliente que procura no
Google e não te acha compra do concorrente. Um canal direto seu — rápido no
celular, com pedido/reserva caindo no seu WhatsApp — corta o intermediário onde
ele não agrega e organiza o que hoje vive em mensagem solta."

Três perdas nomeadas (taxa, comissão, invisibilidade) — aversão à perda com fato,
não com terrorismo. Nenhum número de resultado prometido; a matemática da taxa é
do próprio negócio dele, ele faz a conta sozinho.

### Nível 3 — Prova e processo (2 minutos, para quem rolou)

- Demonstrações vivas dos projetos (rotuladas como projetos/demonstrações).
- Histórico São Jorge como estudo de caso de operação.
- Processo em 4 passos com o que ele precisa fornecer (quase nada) e prazos.
- Faixa de investimento, pacotes, reversão de risco, FAQ de objeções.

---

## 4. Oferta — pacotes com ancoragem

Princípios (Hick + Von Restorff + Baymard): **3 pacotes, 1 recomendado isolado
visualmente, preço visível, fronteira clara do que entra e do que não entra.**
Vitrine ampla atrai; decisão estreita converte.

> Faixas abaixo são proposta de posicionamento coerente com a meta já discutida
> (sair da faixa ≤R$300, trabalhar em R$400–600 no projeto de entrada e acima no
> sistema). Validar/ajustar com as primeiras conversas reais; não apresentar como
> "preço de mercado".

### Pacote 1 — Vitrine Direta (entrada)
- **Para quem:** pousada, salão, loja que precisa existir no Google e receber
  contato/reserva sem intermediário.
- **Entrega:** site rápido mobile-first (página única completa ou poucas páginas),
  fotos/serviços/preços, botão WhatsApp com mensagem pré-preenchida, Google Meu
  Negócio configurado/orientado, domínio no nome do cliente.
- **Faixa proposta:** **R$ 490–790** (preço fechado após escopo de 15 min).
- **Prazo:** dias, não meses — declarar prazo real por projeto, nunca genérico falso.

### Pacote 2 — Pedido Direto (recomendado, o Von Restorff da seção)
- **Para quem:** restaurante/delivery e comércio que vende todo dia.
- **Entrega:** tudo da Vitrine + cardápio/catálogo atualizável + pedido estruturado
  caindo no WhatsApp (itens, endereço, forma de pagamento) + página pensada para
  anúncio (message match por nicho).
- **Faixa proposta:** **R$ 990–1.490**.
- **Por que é o recomendado:** é onde a perda evitada (taxa por pedido) paga o
  investimento de forma visível para o próprio dono — a conta fecha na cabeça dele
  sem promessa nossa.

### Pacote 3 — Sistema Sob Medida (âncora alta)
- **Para quem:** operação que já não cabe em planilha/mensagem (agendamento,
  controle interno, integração).
- **Entrega:** sistema web sob medida (agenda, pedidos, controle), integração via
  API quando fizer sentido, treinamento de uso.
- **Faixa proposta:** **a partir de R$ 1.990**, escopo fechado por etapas.
- **Função psicológica:** âncora que torna o Pacote 2 razoável e sinaliza teto de
  capacidade ("ele faz sistema de verdade, não só site") — inclusive para o
  recrutador que ler a mesma página.

### Recorrência — Cuidado Mensal (onde a conta do anúncio fecha)
- **Entrega:** hospedagem/domínio acompanhados, atualizações de conteúdo
  (cardápio, preço, foto), backup, suporte no WhatsApp em horário comercial,
  relatório simples do que foi feito.
- **Faixa proposta:** **R$ 79–149/mês**, sem fidelidade forçada (cancela quando
  quiser; o site e o domínio são do cliente).
- **Por que existe:** a pesquisa 03 mostrou que ticket único baixo não paga tráfego
  frio (ex.: R$500 de ticket vs. ~R$375 de custo por cliente no cenário calculado).
  Recorrência + indicação transformam o cálculo. E para o cliente é a resposta
  concreta ao "você some depois?".

### Ancoragem honesta (sem teatro)
- Comparar com o custo que ele já paga: taxa/comissão recorrente, não com preço
  fictício riscado. **Proibido** "de R$ 2.999 por R$ 499" inventado.
- Parcelamento/entrada: entrada para começar + restante na entrega (reduz risco
  dos dois lados). Pix; cartão se houver meio real de receber.
- Escopo fechado por escrito (mensagem/documento simples): o que entra, o que não
  entra, prazo, revisões inclusas. Surpresa de escopo é o "custo surpresa" do serviço.

---

## 5. Reversão de risco, escassez ética, reciprocidade

### Reversão de risco (ataca aversão à perda, não o desejo)
1. **Primeira versão antes do pagamento final:** ele vê funcionando no celular
   dele antes de quitar. Se não entregar o combinado, não cobra o restante.
2. **Domínio e acessos no nome do cliente** desde o dia 1 — ele nunca fica refém.
3. **Revisões inclusas** em número declarado (ex.: 2 rodadas de ajuste de conteúdo/layout).
4. **Suporte pós-entrega** por período declarado (ex.: 30 dias) incluso; depois,
   Cuidado Mensal opcional.
5. **Sem fidelidade** na recorrência.
- Limite honesto: garantia é sobre **entrega e funcionamento do combinado**, nunca
  sobre venda/faturamento do negócio dele (isso depende de produto, preço, atendimento).

### Escassez ética
- Só agenda real: "pego poucos projetos por vez porque sou eu quem faz e sustenta"
  — e, quando for verdade, número e mês ("2 vagas em [mês]"). Se não houver fila,
  não fingir fila; a escassez verdadeira aqui é estrutural (uma pessoa, produção
  real) e basta dizê-la com calma.
- Proibido: contador regressivo, "só hoje", vaga que se renova sozinha.

### Reciprocidade (valor antes do pedido)
- Diagnóstico gratuito e útil: olhar o Google/Instagram do negócio e devolver
  3 observações concretas (ex.: "seu cardápio não abre no celular", "você não
  aparece buscando [nicho] em [cidade]") — entregue de verdade, sem isca vazia.
- Na página: checklist curto "antes de pagar anúncio, confira isto" — útil mesmo
  para quem não contratar.

### Microcompromisso (escada de sim)
CTA não pede contrato; pede conversa: "Me chama no WhatsApp e me diz qual é o seu
negócio" → 3 perguntas de qualificação → proposta fechada. Cada passo pequeno e
voluntário; briefing completo nunca é o primeiro passo.

---

## 6. Um site, dois públicos — sem diluir

Diluir é falar com os dois na mesma frase. A arquitetura correta é **hierarquia
de portas**, não média dos públicos:

1. **Porta principal (home): o negócio.** É quem paga projeto e recorrência, é para
   quem o anúncio aponta (message match por nicho: hero varia restaurante/pousada/
   loja). Manchete de resultado, prova demonstrável, pacotes, WhatsApp.
2. **Porta secundária visível, sem competir:** link discreto e permanente
   ("Para empresas e recrutadores →" / GitHub) levando a uma página/seção própria
   com a narrativa de engenharia: São Jorge como produção, projetos com decisão
   técnica, stack, currículo. Um foco por tela continua valendo — cada porta tem
   sua tela.
3. **A prova é compartilhada, a leitura é traduzida:** o mesmo projeto aparece nas
   duas portas com legendas diferentes. Delivery Sem Taxa: para o restaurante,
   "pedido sem taxa"; para o recrutador, "Worker na borda + API + testes".
   PDV: "sistema de caixa" / "C++/Qt com camada de dados". PTZ Tracker: quase só
   porta técnica (profundidade fora do web). Chamados: "organiza atendimento" /
   "React + TypeScript + Firestore".
4. **O conceito-assinatura serve aos dois:** "o sistema está vivo" — para o dono,
   sensação de negócio funcionando; para o recrutador, demonstração de craft.
   A performance do próprio site é prova nas duas línguas.
5. **Nunca misturar CTA:** tela de negócio só tem WhatsApp; tela técnica só tem
   GitHub/currículo/contato profissional. Dois CTAs competindo = Hick cobrando imposto.

Risco assumido e gerenciado: recrutador que cair na home vê página comercial —
por isso a porta técnica precisa estar a **um toque** e nomeada sem ambiguidade,
e o link compartilhado em candidatura deve apontar direto para a porta técnica,
não para a home. Simetricamente, anúncio nunca aponta para a porta técnica.

---

## 7. Diferenciação

| Contra | Eles | Aqui |
|---|---|---|
| Agência | Processo lento, atendimento por intermediário, preço de estrutura, site-template com logo trocado | Quem vende é quem faz e sustenta; preço de uma pessoa; sistema pensado para a operação dele |
| Freelancer genérico | Portfólio de telas bonitas, some depois da entrega, preço escondido | Histórico de produção real (supermercado), suporte e recorrência declarados, faixa de preço visível |
| Sobrinho / "faz de graça" | Sem prazo, sem suporte, sem domínio no nome dele | Escopo, prazo, acessos do cliente, reversão de risco — sem atacar o sobrinho, o contraste faz o trabalho |
| IA / construtor automático | Gera página genérica em minutos; não conhece a operação, não sustenta, não responde no WhatsApp quando quebra | Direção de arte + conhecimento de operação + responsabilidade humana pós-entrega. A IA é ferramenta declarada de produção, não o produto |

Frase de diferenciação (uso interno, não slogan): **"Não vendo site. Instalo o
canal direto do seu negócio e fico responsável por ele funcionar."**

---

## 8. O que NUNCA prometer

1. Venda, faturamento, número de pedidos/reservas ou "primeiro anúncio já vende".
2. Posição no Google ("primeiro lugar garantido") ou prazo de ranqueamento.
3. Depoimento, cliente, logo ou número que não exista / sem autorização.
4. Escassez, desconto ou prazo que não seja verdade naquele dia.
5. Formação concluída (ADS é "cursando"), título que não teve, stack que não domina.
6. Que o canal direto substitui marketplace/OTA — ele complementa; prometer
   substituição quebra confiança quando o óbvio aparece.
7. Suporte 24h, prazo impossível ou escopo aberto ("faço qualquer ajuste para sempre").
8. Resultado de anúncio: CPC, conversão e fechamento variam; o que se promete é
   página congruente, rápida, medida — e orçamento de teste com teto de perda.
9. Preço "de mercado" ou comparação inventada. Faixa é proposta nossa, dita como nossa.
10. Que tecnologia resolve problema de produto/preço/atendimento do negócio.

---

## 9. Decisões que esta estratégia impõe à página

1. Hero = resultado para o negócio + prova São Jorge comprimida + 1 CTA WhatsApp
   (zona do polegar, cor de ação única). Porta técnica discreta no topo.
2. Seção de perda nomeada (taxa/comissão/invisibilidade) antes da oferta.
3. Demonstrações vivas rotuladas honestamente; nenhum "cliente" fictício.
4. Pacotes 3 + recorrência, preço visível, Pacote 2 isolado como recomendado.
5. Processo em 4 passos + o que ele fornece + reversão de risco explícita.
6. FAQ = objeções da §1.5/§4 respondidas na linguagem dele.
7. Final = convite de conversa (peak-end), não rodapé burocrático.
8. Variações de hero por nicho para anúncio (message match) — mesma página,
   manchete e prova trocadas; nunca tráfego pago para hero genérico.
9. Página técnica separada, linkada em candidatura, com projetos traduzidos
   para engenharia e GitHub limpo como prova.
