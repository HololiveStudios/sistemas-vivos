# 01 — Psicologia de Conversão: landing pages e portfólios que vendem

> Base teórica para o portfólio-modelo. Regra deste documento: nenhum número sem fonte; nenhum gatilho sem mecanismo; nenhuma tática que dependa de mentira. Conversão sustentável = psicologia aplicada sobre fatos reais.

---

## 0. O modelo mental: perceber → decidir → agir

Toda visita é uma sequência de três gargalos, cada um com limite medido:

1. **Perceber** — o olho não lê, escaneia. Em análise de Jakob Nielsen (2008) sobre comportamento de leitura web, usuários leem em média **20–28% das palavras** de uma página (citado em [Screen reading — Wikipedia](https://en.wikipedia.org/wiki/Screen_reading)). Quem projeta para leitura completa projeta para ninguém.
2. **Decidir** — memória de trabalho é pequena (teoria da carga cognitiva de John Sweller, fim dos anos 1980): cada campo, opção e rótulo confuso ocupa um slot antes de qualquer decisão (resumo em [Progressive Disclosure & Cognitive Load in CRO](https://academy.suryalokesh.com/learn/cro/progressive-disclosure-cognitive-load)).
3. **Agir** — o clique tem custo motor (Fitts) e a escolha tem custo cognitivo (Hick). Fricção nos dois = abandono.

Conversão não é "convencer". É **remover tudo que bloqueia** uma decisão que a pessoa já quase tomou, e **dar a ela as provas** de que decidir é seguro.

---

## 1. Os gatilhos de Cialdini (1984)

Robert Cialdini, psicólogo social da Arizona State University, publicou *Influence: The Psychology of Persuasion* (1984) após anos de observação participante dentro de profissões de persuasão (vendas, telemarketing, arrecadação) combinada com experimentos de laboratório. Seis princípios — atalhos mentais automáticos, não truques ([síntese dos seis princípios](https://www.actuaries.asn.au/research-analysis/the-six-principles-of-influence-and-how-to-make-them-work-for-you); [o próprio Cialdini explicando](https://bigthink.com/my-classes/persuading-others/persuading-others-2/)). Em *Pre-Suasion* (2016) ele adicionou um sétimo, **unidade** (identidade compartilhada).

### 1.1 Reciprocidade — "eu devo"
Receber algo gera obrigação de retribuir, mesmo sem ter pedido. Cialdini cita estudo em loja de chocolates: quem recebia um pedaço de chocolate ao entrar tinha **42% mais probabilidade** de comprar no caixa (relatado pelo próprio autor em [Big Think](https://bigthink.com/my-classes/persuading-others/persuading-others-2/)).
- **No portfólio:** entregar valor antes de pedir contato — diagnóstico gratuito, checklist, mini-auditoria, conteúdo que resolve um problema real do visitante. O presente precisa ser genuíno; reciprocidade fabricada (isca vazia) é detectada e cobra o preço em confiança.

### 1.2 Compromisso e consistência — "eu já disse sim"
Depois de assumir uma posição (sobretudo pública ou ativa), a pessoa age para ser consistente com ela. Pequenos "sins" preparam "sins" maiores.
- **No portfólio:** escada de microcompromissos — responder uma pergunta ("qual seu maior gargalo hoje?"), escolher um tipo de projeto, ver um case. Cada passo é um sim pequeno e voluntário. Formulário que começa pedindo tudo quebra a escada no primeiro degrau.

### 1.3 Prova social — "outros já fizeram"
Sob incerteza, olhamos o comportamento dos outros — especialmente de pessoas parecidas conosco.
- **No portfólio:** depoimentos reais com nome/foto/contexto, logos de empresas atendidas (com permissão), números verificáveis (anos de produção, projetos entregues), avaliações. Prova social inventada é o atalho mais rápido para destruir o ativo que ela deveria construir: confiança.

### 1.4 Autoridade — "um especialista disse"
Símbolos de expertise (títulos, credenciais, demonstração de domínio) disparam deferência automática. A versão ética é autoridade **demonstrada**, não decorada.
- **No portfólio:** mostrar o trabalho funcionando (demo ao vivo > screenshot > descrição), código público, decisões técnicas explicadas, resultados mensurados. Para desenvolvedor, o repositório é o jaleco — mas só se estiver limpo e legível.

### 1.5 Afinidade (liking) — "eu gosto dessa pessoa"
Dizemos sim a quem conhecemos e de quem gostamos: semelhança, elogio genuíno, cooperação, familiaridade.
- **No portfólio:** rosto real, voz própria no texto, história concreta, linguagem do cliente (não jargão de dev). Portfólio genérico de template mata afinidade porque não há pessoa ali.

### 1.6 Escassez — "está acabando"
O que é raro ou está para acabar é percebido como mais valioso. É o gatilho mais abusado (contadores falsos) e o que mais rápido vira dark pattern.
- **No portfólio:** só escassez verdadeira — agenda real ("2 vagas de projeto neste trimestre", se for verdade), disponibilidade honesta. Escassez falsa descoberta uma vez contamina todos os outros gatilhos.

### 1.7 Unidade — "somos do mesmo grupo"
Identidade compartilhada (mesma cidade, mesmo setor, mesma dor vivida) aumenta influência além da afinidade.
- **No portfólio:** falar a língua do nicho atendido (varejo, delivery, clínicas), mostrar que você já esteve do lado de dentro da operação.

**Regra ética de Cialdini:** os princípios funcionam eticamente quando revelam informação genuína; viram manipulação quando fabricam o gatilho. A diferença não é moralismo — é durabilidade comercial.

---

## 2. Aversão à perda (Kahneman & Tversky)

A teoria da perspectiva (Kahneman & Tversky, *Econometrica*, 1979) mostrou que pessoas avaliam resultados como **ganhos e perdas relativos a um ponto de referência**, não como riqueza final — e que **perdas pesam mais que ganhos equivalentes** ("losses loom larger than gains"). A estimativa clássica do coeficiente é em torno de 2:1; meta-análise de Brown et al. (2024, *Journal of Economic Literature*) com 607 estimativas de 150 artigos encontrou média de **1,955** (síntese em [Loss Aversion — Rework](https://resources.rework.com/libraries/cognitive-biases-at-work/loss-aversion)). Há debate acadêmico (Gal & Rucker, 2018, questionam a generalidade), mas para design a implicação prática é estável e o NN/g a aplica diretamente a UX em [Prospect Theory and Loss Aversion: How Users Make Decisions](https://www.nngroup.com/articles/prospect-theory/).

Implicações:
- **Enquadramento:** "pare de perder vendas toda semana com site lento" move mais que "ganhe mais vendas com site rápido" — mesma oferta, referência diferente.
- **Status quo é o concorrente:** não contratar também é uma decisão, e ela parece "segura" porque não envolve perda visível. A página precisa tornar o custo de não agir visível e concreto (horas manuais, pedidos perdidos, retrabalho).
- **Redução de risco percebido:** garantia, etapa inicial pequena, preço fechado, prazo com marcos — tudo que transforma "posso perder dinheiro" em "o pior caso é limitado". É por isso que reversão de risco converte: ela ataca a aversão à perda, não o desejo.

---

## 3. Hierarquia visual e eye-tracking

### 3.1 Padrão F — o sintoma, não a meta
O estudo clássico do Nielsen Norman Group (2006) registrou **232 usuários** com eye-tracking em milhares de páginas: leitura em duas faixas horizontais no topo + varredura vertical pela esquerda — o "F" ([F-Shaped Pattern For Reading Web Content](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content-discovered/)). Revisão posterior do NN/g (2017, Pernice) corrige o uso popular: o F aparece em **texto denso e mal formatado, com leitor eficiente e pouco comprometido**; é um padrão **negativo** — sinal de que a página não deu caminho melhor ao olho. Com títulos claros, surgem outros padrões (layer-cake: varredura de títulos; spotted: saltos para elementos salientes).
- **Regra:** não projete "para o F". Projete títulos que carregam informação, primeiras linhas com o essencial, palavras-chave no início de cada bloco — e o olho ganha um caminho melhor que o F.

### 3.2 Padrão Z / diagrama de Gutenberg — heurística, não medição
O Z (topo-esquerda → topo-direita → diagonal → base-direita, CTA no canto terminal) descende do diagrama de Gutenberg do design impresso (atribuído a Edmund Arnold, anos 1950). Revisões honestas registram: **não há estudo controlado de eye-tracking que demonstre o Z** como comportamento; é um checklist de posicionamento para páginas esparsas com um único CTA ([análise crítica](https://theconceptlibrary.com/concept/z-pattern); [F vs Z](https://ux360.design/f-pattern-vs-z-pattern/)). Funciona como disciplina de composição (poucos elementos, cantos com função, vazio no meio), não como lei do olho.
- **Regra:** hero esparso pode usar a lógica Z (identidade, ação secundária, proposição, CTA). Página densa, não.

### 3.3 Saliência — quem ganha o primeiro olhar
Antes de ler, o sistema visual captura o que **contrasta localmente**: luminância, cor saturada em paleta contida, tamanho, isolamento (espaço ao redor), movimento e rostos. Saliência é **comparativa, não absoluta**: botão vermelho numa página de etiquetas vermelhas desaparece ([Visual Saliency in CRO](https://www.metricuno.com/visual-saliency); [mapas de saliência](https://gridlok.co/blog/what-is-a-saliency-map/)). É um orçamento de soma zero por viewport: tudo destacado = nada destacado.
- **Regra:** um único elemento mais saliente por tela — e ele deve ser o próximo passo desejado. Cor de acento é recurso escasso: se o acento aparece em dez lugares, ele não aponta para nenhum.

### 3.4 Hierarquia é ordem de leitura projetada
Saliência decide onde o olho pousa; hierarquia (escala tipográfica, peso, espaçamento, agrupamento por proximidade — Gestalt) decide para onde ele vai depois. Página boa = pouso certo + caminho óbvio.

---

## 4. Fricção cognitiva e carga mental

Teoria da carga cognitiva (Sweller): memória de trabalho limitada; carga **intrínseca** (dificuldade real da tarefa) não se remove; carga **extrânea** (rótulos confusos, campos desnecessários, nove planos de preço) é culpa do design e é removível ([síntese](https://academy.suryalokesh.com/learn/cro/progressive-disclosure-cognitive-load)).

Evidência de campo — Baymard Institute, benchmark de checkout (números compilados de 50 estudos; relatados em [Conversion and UX psychology](https://keferboeck.com/en-ie/articles/conversion-and-ux-psychology-the-science-of-why-users-click-or-bounce)):
- Abandono médio de carrinho: **70,22%** (média não ponderada de 50 estudos).
- Entre quem abandonou (excluindo quem só estava olhando): **40%** custos extras surpresa; **19%** desconfiança para informar cartão; **18%** criação de conta forçada; **17%** checkout longo/complicado.
- Checkout médio: **11,3 campos**; o necessário costuma ser ~8 (benchmark Baymard 2024).
- Estimativa Baymard: melhor design de checkout pode elevar conversão de grandes e-commerces em **35,26%** em média.

Tradução para portfólio (o "checkout" é o contato):
- **Custo surpresa = preço escondido.** Não mostrar faixa de investimento gera a mesma desconfiança do frete revelado no fim.
- **Conta forçada = formulário longo antes da conversa.** Pedir briefing completo para "solicitar orçamento" é o equivalente.
- **Desconfiança = ausência de prova.** Sem rosto, sem case, sem processo claro, o visitante protege o "cartão" dele: o tempo e o WhatsApp.

**Divulgação progressiva:** mostrar só o necessário para o passo atual; revelar o resto quando a pessoa sinaliza prontidão. Mas esconder decisão obrigatória (preço, prazo, requisito) não é divulgação progressiva — é violação de confiança que explode na revelação.

---

## 5. Lei de Hick e Lei de Fitts

### Hick (1952) / Hick–Hyman (1953)
Tempo de escolha cresce com o **logaritmo** do número de alternativas igualmente prováveis: `T = b · log2(n + 1)`. Dobrar opções adiciona um incremento constante (~150 ms por bit nos experimentos clássicos), não dobra o tempo ([síntese das leis](https://waggertron.github.io/tech-learning/topics/cs/technology-laws/ui-quantitative/)). Vale para escolhas simples e desconhecidas — não prova "menu de no máximo 7 itens" (isso é Miller, outra coisa) nem governa deliberação complexa.
- **Regra:** poucos caminhos de ação por tela, agrupados e rotulados; um CTA primário óbvio e no máximo um secundário discreto. Portfólio com 6 serviços, 4 CTAs e 3 redes sociais no hero está cobrando imposto de decisão antes de entregar valor.

### Sobrecarga de escolha (Iyengar & Lepper, 2000)
Estudo de campo clássico: banca com **24 geleias** atraiu mais gente (60% dos passantes pararam, contra 40% na banca de 6), mas vendeu muito menos — **~30% de quem parou comprou na banca de 6, contra ~3% na de 24** ([abstract original](https://pubmed.ncbi.nlm.nih.gov/11138768/); [números completos e caveats](https://www.thewhyweproject.com/articles/choice-overload-after-the-jam-study)). Meta-análises posteriores (Scheibehenne et al., 2010; Chernev et al., 2015) mostram efeito médio pequeno e dependente de condições: opções difíceis de comparar, tarefa difícil, preferência incerta, pressa. Contratar desenvolvedor reúne as quatro condições.
- **Regra:** vitrine ampla atrai (mostre repertório), decisão estreita converte (3 pacotes comparáveis, 1 recomendado). Atrair e decidir são momentos diferentes da página.

### Fitts (1954)
Tempo para atingir um alvo cresce com a **distância** e cai com o **tamanho**: `MT = a + b · log2(D/W + 1)` (forma de Shannon). Referências práticas: alvo mínimo de **44×44 pt no iOS**, **48 dp no Android**, 24×24 px no WCAG 2.2 ([UX Laws](https://nextgensoft.co/blog/ux-laws/)).
- **Regra mobile:** CTA primário grande, na zona do polegar (terço inferior), longe de alvos concorrentes. Botão de WhatsApp flutuante funciona porque é Fitts puro: perto, grande, sempre no mesmo lugar.

---

## 6. Efeito Von Restorff (isolamento)

Hedwig von Restorff (1933): numa lista de itens homogêneos, o item **distinto** é lembrado significativamente melhor ([Von Restorff effect](https://en.wikipedia.org/wiki/Von_Restorff_effect)). O efeito é relacional: o mesmo item perde a vantagem se tudo ao redor também for diferente. Mecanismos: atenção extra na codificação + categoria própria na recuperação.
- **Regra:** um elemento isolado por seção — o plano recomendado entre três, o número que importa entre os números, a palavra em itálico/cor numa manchete monocromática. Dois destaques competindo anulam um ao outro. É a base psicológica do "um acento só" da saliência (§3.3) aplicada à memória: o que se destaca é o que a pessoa conta para o sócio depois.

---

## 7. Peak-end: a memória decide, não a experiência

Kahneman e colegas (estudo da água gelada, *Psychological Science*, 1993; colonoscopias, Redelmeier & Kahneman, 1996/2003): a avaliação retrospectiva de uma experiência é dominada pelo **momento mais intenso (pico)** e pelo **final**, com **negligência de duração** — quanto tempo durou quase não entra na conta. Meta-análise de Alaybek et al. (2022, *Organizational Behavior and Human Decision Processes*), 174 tamanhos de efeito: pico+final preveem a avaliação retrospectiva com **r = 0,581**, e o efeito da duração foi essencialmente nulo para episódios curtos ([síntese com limites](https://cognitivebiases.academy/peak-end-rule)).
- **Regra:** projete um **pico** deliberado (o momento "uau" — demo interativa, visual generativo, resultado chocante de case) e um **final** impecável (última seção = convite claro, caloroso, sem fricção; pós-clique = confirmação imediata e próximo passo nomeado). O meio pode ser denso; pico e fim são o que fica. Quem projeta o final projeta a memória — e é a memória que decide voltar, indicar e contratar.

---

## 8. Fluência de processamento: fácil = bonito = verdadeiro

Reber, Schwarz & Winkielman (*Personality and Social Psychology Review*, 2004): quanto mais fluentemente algo é processado, mais positiva a resposta estética — contraste figura-fundo, simetria, repetição, prototipicalidade e priming aumentam prazer estético via fluência ([artigo](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1295305)). Experimentos anteriores do grupo (1998) mostraram que manipular fluência (prime correspondente, contraste, duração de exposição) aumenta julgamentos de "bonito" ([PDF](http://pages.ucsd.edu/~pwinkiel/reber-winkielman-schwarz-Fluency-PS-1998.pdf)). A fluência também transborda para julgamentos de verdade e confiança: o que é fácil de processar parece mais verdadeiro e mais seguro.
- **Regra:** tipografia legível, contraste alto onde importa, alinhamento rigoroso, vocabulário familiar, padrões de interface conhecidos (Lei de Jakob: usuário espera que seu site funcione como os outros). Originalidade deve morar na direção de arte e no conteúdo — nunca em fazer a pessoa reaprender como clicar. Beleza aqui não é gosto: é custo de processamento baixo.

**Tensão produtiva:** fluência pede familiaridade; Von Restorff pede ruptura. A síntese: estrutura fluente + **um** elemento de ruptura por tela. É exatamente o que design premiado faz — e o que template genérico não faz (fluente sem ruptura = esquecível; ruptura sem fluência = confuso).

---

## 9. Regras aplicáveis — portfólio de desenvolvedor que vende serviço

Checklist de decisão. Cada regra tem o mecanismo entre colchetes.

### Hero (primeiros segundos)
1. **Uma promessa, uma pessoa, um botão.** Manchete = resultado para o cliente (não cargo), sublinha = prova rápida (anos/projetos/setor), um CTA primário saliente e grande. [Hick, saliência, F]
2. **Custo de não agir nomeado** na sublinha ou logo abaixo ("sua operação perde X horas/semana em processo manual"). [aversão à perda]
3. **Rosto e nome reais** visíveis sem rolar. [afinidade, confiança Baymard]
4. **Um único acento de cor** no hero, gasto no CTA ou na palavra-chave da manchete — nunca nos dois em competição. [Von Restorff, saliência]

### Prova (autoridade + prova social)
5. **Demo > screenshot > texto.** Mostre sistema funcionando, nem que seja vídeo curto ou interativo. [autoridade demonstrada, pico]
6. **Cases com estrutura fixa:** problema → decisão → resultado mensurável. Número sem fonte não entra; resultado sem número vira descrição honesta. [autoridade, fluência]
7. **Depoimento com nome, cargo e contexto** ou nenhum. Depoimento anônimo lê como inventado. [prova social]
8. **Repertório amplo, decisão estreita:** grade de projetos pode ser generosa; oferta de serviços, máximo 3 pacotes comparáveis com 1 recomendado isolado visualmente. [Iyengar & Lepper, Von Restorff]

### Oferta e preço
9. **Faixa de investimento visível.** Preço escondido = custo surpresa = abandono tipo Baymard. [fricção, confiança]
10. **Reversão de risco explícita:** etapa inicial paga pequena/descontável, marcos com aprovação, garantia de correção. [aversão à perda]
11. **Escassez só se verdadeira** e específica (agenda, vagas reais). Contador regressivo falso está proibido. [escassez ética]
12. **Reciprocidade antes do pedido:** diagnóstico/checklist gratuito e útil, entregue de verdade antes de pedir contato. [reciprocidade]

### Contato (o "checkout")
13. **Escada de microcompromissos:** pergunta simples → tipo de projeto → contato. Nunca briefing completo no primeiro passo. [compromisso, carga cognitiva]
14. **Máximo de campos que o passo exige** — nome + WhatsApp/e-mail bastam para começar conversa. [Baymard: 11,3 vs ~8]
15. **CTA na zona do polegar**, alvo ≥44–48 px, sempre no mesmo lugar no mobile. [Fitts]
16. **Resposta com prazo nomeado** ("respondo em até 1 dia útil") e confirmação imediata pós-envio com próximo passo. [peak-end, confiança]

### Estrutura e memória
17. **Um pico projetado** no meio da página (interativo, visual generativo, case forte) e **final impecável**: última seção é convite, não rodapé burocrático. [peak-end]
18. **Títulos que carregam informação** e primeiras linhas com o essencial; ninguém lê 100% — projete para os 20–28%. [F-pattern, Nielsen]
19. **Estrutura familiar, ruptura única:** navegação e padrões conhecidos; originalidade concentrada em um elemento por tela. [fluência × Von Restorff]
20. **Linguagem do cliente, não do dev:** "sistema que organiza pedidos" antes de "API REST com Workers". Stack é prova de autoridade para quem entende — vai depois do benefício. [afinidade, unidade, fluência]

### Proibições (dark patterns que destroem o ativo)
- Escassez/urgência falsa, depoimento inventado, número sem fonte, preço escondido até o fim, formulário-armadilha, CTA disfarçado, pop-up que bloqueia leitura. Cada um converte uma vez e cobra em confiança — e confiança é o produto de quem vende serviço.

---

## Fontes principais

- Cialdini, R. *Influence: The Psychology of Persuasion* (1984); *Pre-Suasion* (2016) — [princípios explicados pelo autor](https://bigthink.com/my-classes/persuading-others/persuading-others-2/)
- Kahneman & Tversky, Prospect Theory, *Econometrica* (1979) — [NN/g: Prospect Theory and Loss Aversion](https://www.nngroup.com/articles/prospect-theory/)
- Nielsen Norman Group, eye-tracking 2006/2017 — [F-Shaped Pattern](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content-discovered/)
- Baymard Institute, benchmarks de checkout — compilado em [keferboeck.com](https://keferboeck.com/en-ie/articles/conversion-and-ux-psychology-the-science-of-why-users-click-or-bounce)
- Hick (1952), Hyman (1953), Fitts (1954) — [síntese](https://waggertron.github.io/tech-learning/topics/cs/technology-laws/ui-quantitative/)
- Iyengar & Lepper, *J. Personality and Social Psychology* (2000) — [PubMed](https://pubmed.ncbi.nlm.nih.gov/11138768/)
- Von Restorff (1933) — [efeito de isolamento](https://en.wikipedia.org/wiki/Von_Restorff_effect)
- Kahneman et al., peak-end (1993–2003); Alaybek et al. meta-análise (2022) — [síntese](https://cognitivebiases.academy/peak-end-rule)
- Reber, Schwarz & Winkielman (2004), fluência e prazer estético — [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1295305)
- Sweller, teoria da carga cognitiva — [síntese aplicada a CRO](https://academy.suryalokesh.com/learn/cro/progressive-disclosure-cognitive-load)
