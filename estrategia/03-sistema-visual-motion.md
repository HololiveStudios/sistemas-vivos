# 03 — Sistema visual e motion

> Conceito-assinatura: **“o sistema está vivo”**. O núcleo neural é a única ruptura; a estrutura de capítulos é a fluência; o âmbar é a única cor de ação. Este documento fixa valores implementáveis. Qualquer desvio precisa declarar qual função psicológica ganha e qual perde.
>
> Base: `SINTESE-TEORIA.md`, `pesquisa/02-direcao-arte-apple-awwwards.md` e `pesquisa/04-mobile-performance-acessibilidade.md`. Contrastes abaixo foram calculados pela fórmula WCAG de luminância relativa, não estimados visualmente.

## 1. Decisões estruturais do sistema

| Movimento | Escolha única | Função psicológica | Proibição decorrente |
|---|---|---|---|
| Estrutural | Capítulos de tela cheia com um foco por viewport | Fluência, deferência e leitura em afirmações; reduz carga cognitiva | Grade de cards equivalentes, dashboards e várias ofertas competindo |
| Tipográfico | Grotesca pesada + serifada itálica em uma palavra por headline | Autoridade técnica com voz humana; a palavra serifada vira memória verbal | Terceira família decorativa, itálico em frases inteiras |
| Textura | Grão fino + vinheta óptica sobre quase-preto azulado | Profundidade e materialidade sem imagem pesada; evita fundo digital “chapado” | Gradientes coloridos, glassmorphism e sombras de card |
| Motion | Núcleo neural reativo + revelação progressiva no scroll | Curiosidade, agência e prova viva da promessa “software em produção” | Efeitos independentes por seção, parallax decorativo, cursor customizado |

A página alterna **quase-preto** e **off-white frio** apenas em capítulos de prova/leitura longa. A troca de fundo é pontuação narrativa, não tema claro/escuro alternado mecanicamente. O capítulo de decisão volta ao escuro para o pico final e para o âmbar recuperar escassez.

## 2. Paleta

### 2.1 Tokens

| Token | Hex | Uso permitido | Justificativa psicológica / perceptiva |
|---|---:|---|---|
| `--bg-abyss` | `#07090C` | Fundo dominante dos capítulos escuros | Quase-preto azulado: profundidade, foco e sensação de instrumento ligado; evita halação do preto puro sob texto claro |
| `--bg-panel` | `#0C1016` | Superfície rara: log, área atrás de texto sobre canvas, capítulo técnico | Um degrau acima do fundo; separa sem desenhar caixa. Se precisar de borda visível, a hierarquia falhou |
| `--ink` | `#E9F1EE` | Texto principal sobre escuro; fundo do capítulo claro | Off-white frio: legível sem o brilho agressivo do branco puro; combina com ciano sem virar “tema gamer” |
| `--ink-2` | `#A7B8B2` | Apoio, legenda longa e texto secundário sobre escuro | Recua sem desaparecer; mantém leitura sob sol e em tela barata |
| `--ink-3` | `#7E918A` | Meta, coordenadas, índices e notas curtas sobre escuro | Hierarquia por luminância, não por tamanho minúsculo. Não usar em parágrafo nem em informação decisiva |
| `--neural` | `#59E3FF` | Núcleo, sinapses, foco de teclado, palavra-chave técnica e estado “vivo” | Ciano elétrico: competência tecnológica, energia e sinal; é a cor do sistema, **não** a cor de comprar |
| `--neural-deep` | `#2F7BFF` | Profundidade do núcleo, conexões distantes e gradiente interno do canvas | Azul mais profundo cria distância atmosférica; nunca usar sozinho para texto pequeno |
| `--action` | `#FFB454` | Somente CTA primário, seu anel de foco quando sobre âmbar e micro-sinal de decisão | Âmbar quente contra campo frio: Von Restorff máximo. Calor humano no instante do contato; escassez torna o significado inequívoco |
| `--action-ink` | `#1A1206` | Texto e ícone dentro do CTA âmbar | Quase-preto quente; leitura imediata e sensação de objeto físico, não link |
| `--paper-ink` | `#0A0E12` | Texto principal no capítulo claro | Preto azulado coerente com o fundo escuro; evita contraste “documento Word” |
| `--paper-ink-2` | `#44554F` | Texto secundário no capítulo claro | Cinza-esverdeado frio; hierarquia sem recorrer a cinza neutro sem relação com a paleta |
| `--danger` | `#FF6B5E` | Erro real, indisponibilidade ou alerta operacional | Vermelho dessaturado o bastante para não virar segunda cor de ação; sempre acompanhado de texto |

### 2.2 Regra 90/9/1

- **90%** da área visível: `--bg-abyss`, `--bg-panel` ou `--ink` no capítulo claro.
- **9%**: texto e núcleo em off-white/ciano/azul profundo.
- **≤1%**: âmbar. Em uma viewport de 390×844 px, o CTA fixo de 342×56 px ocupa 5,8% da área; por isso ele é o **único** âmbar da tela e não coexiste com selos, preços ou destaques âmbar. Em capítulos sem CTA fixo, o teto volta a 1%.
- Ciano nunca preenche botão. Âmbar nunca colore headline, ícone decorativo, preço, estrela, borda ou gráfico. Se o visitante vir âmbar, a única interpretação possível é **“aqui eu ajo”**.
- Verde de WhatsApp não entra como cor de marca da página. O destino é reconhecido pelo texto “Chamar no WhatsApp” e pelo glifo; pintar o botão de verde criaria uma segunda cor de ação e diluiria o Von Restorff.

### 2.3 Contraste WCAG calculado

Razão = `(L1 + 0,05) / (L2 + 0,05)`, com luminância relativa sRGB. AA exige 4,5:1 para texto normal e 3:1 para texto grande/componentes de interface.

| Frente | Fundo | Razão | Veredito e uso |
|---|---|---:|---|
| `#E9F1EE` | `#07090C` | **17,35:1** | AAA; texto principal |
| `#A7B8B2` | `#07090C` | **9,63:1** | AAA; apoio e legenda |
| `#7E918A` | `#07090C` | **5,98:1** | AA; meta curta, nunca parágrafo decisivo |
| `#59E3FF` | `#07090C` | **13,15:1** | AAA; palavra-chave e foco |
| `#2F7BFF` | `#07090C` | **5,12:1** | AA para texto normal, mas reservado a profundidade gráfica; não usar em meta de 11 px porque contraste aprovado não compensa tamanho pequeno |
| `#FFB454` | `#07090C` | **11,30:1** | AAA; superfície do CTA sobre fundo |
| `#1A1206` | `#FFB454` | **10,51:1** | AAA; texto do CTA |
| `#E9F1EE` | `#0C1016` | **16,60:1** | AAA; texto sobre painel |
| `#A7B8B2` | `#0C1016` | **9,21:1** | AAA; apoio sobre painel |
| `#0A0E12` | `#E9F1EE` | **16,86:1** | AAA; capítulo claro |
| `#44554F` | `#E9F1EE` | **6,88:1** | AA; secundário no claro |
| `#FF6B5E` | `#07090C` | **7,14:1** | AA; erro com texto |
| `#0B5FFF` | `#E9F1EE` | **4,46:1** | **Reprovado para texto normal** por 0,04; não usar azul de link no capítulo claro. Link claro usa `#0A0E12` sublinhado ou `#0B4FD6` após recalcular |

Texto sobre canvas não depende da sorte do frame: atrás de qualquer bloco textual sobre o núcleo há véu `linear-gradient(180deg, rgba(7,9,12,0) 0%, rgba(7,9,12,.72) 46%, rgba(7,9,12,.94) 100%)` ou painel `#0C1016` a 88% com `backdrop-filter` proibido no mobile. O contraste especificado vale para o fundo composto final, não para o pixel mais claro do canvas.

### 2.4 Cor por estado psicológico

| Estado do visitante | Campo cromático | O que muda | O que não muda |
|---|---|---|---|
| Atenção | Escuro + ciano concentrado | Hub central sobe de 55% para 85% de luminância aparente | Âmbar ausente ou só no CTA |
| Curiosidade | Ciano/azul em movimento | Pulsos viajam; conexões próximas ao dedo acendem | Nenhuma cor nova entra |
| Confiança | Off-white dominante ou escuro calmo | Movimento desacelera; texto ganha área e contraste máximo | Ciano vira detalhe, não espetáculo |
| Decisão | Escuro + âmbar isolado | Núcleo converge para um hub; CTA é o único objeto quente | Preço e prova permanecem neutros |

## 3. Tipografia

### 3.1 Famílias e arquivos

1. **Archivo variável** — grotesca de trabalho, pesos 200–900. Display usa 800–900; afirmações usam 300–500; corpo usa 400. Subset latino/latino-estendido, WOFF2, `font-display: swap`.
2. **Instrument Serif Italic** — somente a palavra de tensão em headlines e uma citação curta por página. Nunca corpo, botão ou meta.
3. **JetBrains Mono 400/500** — coordenadas, índices, log e status. É voz de instrumento, não “fonte de programador” decorativa.

Orçamento: três arquivos subsetados, **≤40 KB somados**. Preload apenas da Archivo variável. Fallbacks com métrica casada: `Arial, Helvetica, sans-serif` para Archivo; `Georgia, serif` para Instrument; `ui-monospace, SFMono-Regular, monospace` para JetBrains. Se a fonte display falhar, a hierarquia continua por peso, escala e caixa.

### 3.2 Escala fluida

Base `16px`; razão modular aproximada de 1,333 nos tamanhos de leitura e salto deliberado no display. `clamp(mínimo, preferido, máximo)` impede tanto o título tímido no desktop quanto a quebra destrutiva em 320 px.

| Papel | `font-size` | Peso | `line-height` | `letter-spacing` | Uso |
|---|---:|---:|---:|---:|---|
| Display hero | `clamp(3.75rem, 15vw, 13.75rem)` = 60–220 px | 900 | 0,82 | -0,045em | Máximo 3 linhas; uma palavra serifada itálica |
| Display capítulo | `clamp(2.75rem, 9vw, 8.75rem)` = 44–140 px | 850 | 0,88 | -0,04em | Uma afirmação por capítulo |
| Headline projeto | `clamp(2.125rem, 5.5vw, 4.625rem)` = 34–74 px | 800 | 0,92 | -0,032em | Índice editorial, não card |
| Afirmação | `clamp(1.75rem, 4vw, 3.25rem)` = 28–52 px | 300 | 1,08 | -0,022em | Benefício/prova em frase completa |
| Lead | `clamp(1.125rem, 1.6vw, 1.375rem)` = 18–22 px | 300 | 1,55 | -0,008em | Uma ideia, máximo 34 palavras |
| Corpo | `1rem` = 16 px | 400 | 1,65 | 0 | Máximo 62 caracteres por linha no desktop; 38–46 no mobile |
| Corpo pequeno | `0.9375rem` = 15 px | 400 | 1,6 | 0 | Só apoio não decisivo; nunca abaixo disso em parágrafo |
| Meta/label | `0.6875rem` = 11 px | 500 mono | 1,35 | +0,16em, caixa alta | Cantos, índice, status; máximo 4 palavras |
| Log | `0.8125rem` = 13 px | 400 mono | 1,9 | 0 | Diário de produção; timestamps em `--ink-3` |
| Número/spec | `clamp(2.5rem, 6vw, 5.5rem)` = 40–88 px | 200 | 0,95 | -0,035em | Número verdadeiro + legenda de 11 px; sem número, não inventar spec |

Regras de composição tipográfica:

- Headline em caixa alta só na grotesca; a palavra serifada fica em caixa baixa itálica. O contraste de caixa é parte da assinatura.
- Nenhuma headline passa de **7 palavras**. Se passar, vira afirmação em peso 300.
- Viúvas de uma palavra são corrigidas com quebra manual em 390 px e 1440 px; `text-wrap: balance` é apoio, não substitui revisão.
- Sublinhado de link: `text-decoration-thickness: 1px; text-underline-offset: 0,22em`. Link não muda para ciano apenas por ser link; ciano é estado/sistema.
- Números usam `font-variant-numeric: tabular-nums` no log e em qualquer contagem.

## 4. Grade, respiro e quebras intencionais

### 4.1 Grade base

- **Mobile 320–767 px:** 4 colunas, margem lateral `20px` (5,1% em 390 px), gutter `16px`. Conteúdo textual ocupa 4 colunas; meta ocupa 2+2 nos cantos.
- **Tablet 768–1100 px:** 8 colunas, margem `40px`, gutter `20px`.
- **Desktop ≥1101 px:** 12 colunas, margem `5vw` com teto de `96px`, gutter `24px`, largura máxima de composição `1600px`. Texto corrido nunca usa as 12 colunas: máximo 5 colunas ou `62ch`, o que for menor.
- Unidade vertical: **8 px**. Espaçamentos permitidos: 8, 16, 24, 32, 48, 64, 96, 128, 160 px. Valor fora da escala exige justificativa óptica registrada.
- Capítulo padrão: `min-height: 100svh`, padding vertical `clamp(96px, 14vh, 160px)`. Capítulo de leitura pode passar de uma tela; capítulo de afirmação não pode.
- Cantos como moldura: meta a `20px` das bordas no mobile e `32px` no desktop, sempre fora da zona do CTA fixo. Superior esquerdo = identidade; superior direito = contexto; inferior esquerdo = índice do capítulo; inferior direito = status. No mobile, só dois cantos por capítulo para não virar HUD de videogame.

### 4.2 As três quebras permitidas

Grade existe para ser quebrada **três vezes**, sempre no mesmo lugar narrativo:

1. **Hero — núcleo fora do centro.** Centro óptico do núcleo em `x=62%, y=40%` no desktop e `x=68%, y=34%` no mobile. O título nasce na margem esquerda e invade a área do núcleo. Função: tensão e curiosidade; o olho alterna entre palavra e sistema vivo.
2. **Pico — numeral ou palavra sangrando.** No capítulo de maior prova, um numeral verdadeiro ou a palavra serifada ultrapassa a margem em `4vw` e é cortado pela borda. Função: peak-end; escala maior que a página sugere realidade maior que o layout. Cortar texto legível é proibido; só sangra elemento já lido ou decorativo.
3. **Decisão — CTA fora da grade textual.** O CTA final ocupa a largura útil inteira no mobile e 7 de 12 colunas no desktop, alinhado à esquerda, enquanto o texto acima ocupa 5. Função: o objeto de ação é fisicamente maior que o argumento; Fitts e Von Restorff coincidem.

Qualquer quarta quebra vira ruído. Rotação é permitida apenas em meta lateral de `-90deg` no desktop e em preview de projeto a `-3deg`; headline nunca rotaciona.

### 4.3 Densidade

- Uma afirmação, um visual dominante e no máximo um dado de apoio por viewport.
- Máximo de **55 palavras visíveis** por tela no mobile, excluindo meta e CTA. Acima disso, dividir capítulo.
- Respiro mínimo entre headline e apoio: `32px` mobile, `48px` desktop. Entre capítulos, a troca de fundo ou 128–160 px de vazio faz a pontuação; linhas divisórias só no índice de projetos e no log.

## 5. Textura, grão e profundidade

### 5.1 Grão

- SVG `feTurbulence` inline como data-URI ou canvas estático pré-renderizado de `256×256px`, repetido, `opacity: .045` sobre escuro e `.035` sobre claro, `mix-blend-mode: overlay` apenas no desktop; no mobile, blend normal para economizar composição.
- Grão é **estático**. Grão animado custa repaint, compete com o núcleo e lê como defeito de vídeo.
- Tamanho aparente do grão: 1 px CSS. Em DPR 2–3, não escalar a textura; ela deve continuar fina.
- Custo-alvo: ≤3 KB inline, zero requisição, zero animação.

### 5.2 Vinheta e atmosfera

- Vinheta radial fixa por capítulo escuro: centro transparente até 55%, bordas `rgba(0,0,0,.42)` em 100%. Função: concentrar saliência no foco e esconder a borda do canvas.
- Halo do núcleo: gradiente radial ciano a no máximo `rgba(89,227,255,.10)` no centro, zero em 62% do raio. Halo maior vira “nebulosa gamer” e rouba contraste do texto.
- Sem `filter: blur()` animado, sem `backdrop-filter` em área grande no mobile, sem sombra difusa em card. Profundidade vem de escala, luminância, parallax contido e sobreposição.

### 5.3 Bordas e superfícies

- Linha estrutural: `1px solid rgba(233,241,238,.14)` sobre escuro; `rgba(10,14,18,.16)` sobre claro.
- Raio: CTA `999px` (objeto tocável), preview de projeto `18px`, painel de log `0` (instrumento, não card). Misturar raios aleatórios é proibido.
- Elevação: nenhuma sombra em repouso. No hover desktop, preview usa `0 24px 64px rgba(0,0,0,.38)` porque ele literalmente flutua sobre o índice.

## 6. Iconografia e símbolos

### 6.1 Vocabulário fechado

| Símbolo | Forma | Significado | Onde pode aparecer |
|---|---|---|---|
| `◈` | Losango com ponto central, desenhado em SVG | Núcleo/identidade; o sistema percebe | Loader, favicon, assinatura final. Nunca como bullet |
| `●` pulsante | Círculo de 8 px ciano | Sistema vivo/disponível | Status, sempre com texto (“Disponível · remoto”) |
| `→` | Seta horizontal de 1,5 px | Continuidade, próximo capítulo | Fim de capítulo e hover de projeto |
| `↗` | Seta diagonal | Sai da página | GitHub, LinkedIn, projeto externo |
| `[00]` | Índice mono entre colchetes | Coordenada de capítulo | Canto inferior e índice de projetos |
| Anel quebrado | 3 arcos concêntricos interrompidos | Órbita/sincronização do núcleo | Loader, transição e estado de decisão; não vira logo repetido em toda seção |

- Ícones de linha: grade de `24×24px`, traço `1,5px`, cantos retos, `stroke-linecap: square`. Sem biblioteca de ícones genérica e sem emoji como ícone.
- Ícone nunca aparece sem rótulo quando a ação é decisiva. O CTA diz “Chamar no WhatsApp”; o glifo é reforço, não enigma.
- Checkmarks só em lista de entregáveis reais, desenhados como `✓` tipográfico em ciano de 14 px. Estrelas, selos, medalhas e “verificado” são proibidos sem prova externa.
- Setas não apontam para baixo em loop. Scroll é sugerido por conteúdo cortado pela dobra e por uma única meta “role” que desaparece após 24 px de rolagem.

## 7. Núcleo neural: estados psicológicos

O núcleo não é fundo animado: é o **instrumento que mostra o estado da relação**. Cada estado tem parâmetros numéricos, gatilho e saída. Transições entre estados duram 600–900 ms com interpolação de parâmetros, nunca corte seco.

### 7.1 Parâmetros-base

- Clusters: **6** no desktop, **5** no mobile; hubs assimétricos, nunca nos quatro cantos, nunca formando X/cruz.
- Nós: 150–190 desktop, 80–110 mobile. Raio de nó comum: 0,6–2,2 px CSS; hub: 3,2 px, pulsando até 4,0 px.
- Conexões: distância máxima de `0,42R` entre nós comuns e `1,5R` entre hubs, onde `R = min(largura, altura) × 0,34`. Curvas quadráticas com desvio de `-0,05R`; linha reta diagonal é proibida porque recria a cruz rejeitada.
- Anéis: 3 anéis quebrados em 5 arcos cada, raios `1,12R`, `1,29R` e `1,46R`, inclinação aparente de 0,42/0,56/0,70, velocidades angulares de 0,25/0,37/0,49 rad/s em sentidos alternados.
- Respiração: deslocamento senoidal de até 4 px, frequências de 1,1–1,4 Hz defasadas por nó. Em repouso, nada pisca: luminância varia entre 35% e 90% de forma contínua.
- Interação: raio de atração do ponteiro/dedo de 220 px CSS, deslocamento máximo de 26 px, retorno elástico em 700 ms. Canvas com `pointer-events:none`; a posição é lida na janela para nunca roubar scroll ou toque do CTA.

### 7.2 Mapa estado → psicologia

| Estado | Gatilho | Parâmetros | Leitura psicológica | Saída |
|---|---|---|---|---|
| **Repouso / atenção** | Hero visível, sem interação por 0–2,5 s | Respiração lenta; pulso entre hubs a cada 3,2 s; anéis girando; centro em 62%/40% | “Há algo vivo aqui, mas sob controle.” Curiosidade sem alarme | Ponteiro/dedo entra ou scroll começa |
| **Percepção / curiosidade** | Ponteiro ou toque a ≤220 px | Nós próximos são atraídos até 26 px; conexões locais sobem de 28% para 65% de opacidade; hub mais próximo acende | Agência: “o sistema percebeu você.” A promessa é demonstrada, não afirmada | Ponteiro sai; retorno em 700 ms |
| **Interpretação** | Scroll de 0–40% do hero ou entrada em capítulo de problema | Clusters se reorganizam 12–18 px em direção ao eixo de leitura; pulsos aceleram de 3,2 s para 1,8 s | “Ele está processando o meu problema.” Transição de espetáculo para relevância | Capítulo de prova entra |
| **Confiança / produção** | Capítulos de prova, log e stack | Amplitude cai para 1,5 px; velocidade dos anéis cai 45%; ciano recua, texto domina; núcleo vira eco lateral a 35% de opacidade | Calma operacional: sistema estável não precisa se exibir. Confiança é ausência de ruído | Capítulo de oferta/decisão |
| **Decisão / convergência** | CTA final a ≥60% visível | Anéis alinham os arcos por 900 ms; pulsos convergem ao hub mais próximo do CTA; um único pulso âmbar de 600 ms viaja do núcleo ao botão | Peak-end e compromisso: o sistema inteiro aponta para uma ação. Âmbar aparece como consequência, não como anúncio | Clique ou saída do capítulo |
| **Erro / indisponível** | Falha real de carregamento ou status indisponível | Um cluster em `#FF6B5E`, resto desacelera 60%; sem glitch | Honestidade operacional. Nunca simular erro para criar urgência | Recuperação ou fallback estático |

Regras de honestidade do núcleo: ele reage a presença, scroll e estado real da página. Não finge “analisar o visitante”, não mostra porcentagem falsa, não simula digitação de IA e não usa escassez encenada.

### 7.3 Orçamento do canvas

- DPR: `min(devicePixelRatio, 1.5)` mobile; `min(devicePixelRatio, 2)` desktop.
- Frame: ≤8 ms de JS/desenho em CPU mobile com throttling 4×; um único ticker compartilhado com GSAP.
- Sem `shadowBlur` por frame: brilho pré-renderizado em sprite offscreen de `64×64px` e aplicado com `drawImage`. Sem alocação de objetos no loop; arrays pré-alocados.
- Pausa total fora do viewport (`IntersectionObserver`, margem de 10%) e em aba oculta (`visibilitychange`).
- Degradação adaptativa: se a média de 30 frames passar de 12 ms, reduzir nós em 30%; se ainda passar, DPR cai para 1,0; se ainda passar, canvas vira frame estático. Celular fraco recebe calma, não travamento.

## 8. Catálogo de motion

Easing-assinatura: `cubic-bezier(.22,1,.36,1)` para entradas (saída longa, chegada macia) e `cubic-bezier(.55,0,.55,1)` para transições simétricas. GSAP equivalente aproximado: `power4.out` em entradas e `power2.inOut` em scrub. Linear só em marquee e rotação de anel. Durações: micro <300 ms; transição 300–700 ms; cinematográfico >700 ms apenas loader, hero e convergência final.

| # | Animação | Gatilho | Duração / easing | Função psicológica | Custo | Reduced-motion |
|---|---|---|---|---|---|---|
| M1 | Loader-cortina: `◈` desenha, contador 0→100, cortina sobe | Primeira pintura | Máx. 900 ms; saída 550 ms `cubic-bezier(.76,0,.24,1)` | Ritual de entrada e qualidade percebida; nunca espera rede além do primeiro frame útil | CSS transform; ≤2 KB | Sem loader; conteúdo direto |
| M2 | Hero: linhas do título sobem com máscara, stagger de 90 ms | Fim do loader | 1100 ms por linha, `power4.out`, deslocamento 110%→0 | Afirmação encenada; olho lê na ordem escrita | Transform/clip; sem layout | Título estático |
| M3 | Núcleo acende do hub central para os clusters | Fim do loader | 1400 ms, opacidade/raio interpolados | Nascimento do sistema; pico inicial de curiosidade | Canvas dentro do orçamento §7.3 | Frame estático já aceso |
| M4 | Meta dos cantos entra por fade | +400 ms após título | 500 ms, stagger 60 ms | Moldura editorial; contexto sem competir | Opacity | Visível de imediato |
| M5 | Scroll: núcleo recua e desfoca por escala/opacidade | Hero 0–100% de saída, scrub | Ligado ao scroll; escala 1→0,92, opacidade 1→0,35 | Deferência: espetáculo cede à leitura | Transform/opacity; sem blur animado | Sem scrub; some no capítulo seguinte |
| M6 | Manifesto acende palavra a palavra | Capítulo 15–75% no viewport, scrub | Opacidade 0,13→1 por palavra | Leitura guiada; visitante “completa” a frase e internaliza a tese | Opacity em spans pré-criados | Texto integralmente legível |
| M7 | Reveal de capítulo: headline sobe 48 px, apoio 24 px | Topo do capítulo a 78% do viewport | 800/650 ms, stagger 90 ms, `power3.out` | Revelação progressiva estilo Apple; uma ideia por vez | Transform/opacity | Fade de 150 ms ou nada |
| M8 | Índice de projetos: título desliza 18 px e preview surge rotacionado -3° | Hover desktop / foco | 380 ms, `cubic-bezier(.22,1,.36,1)` | Affordance e recompensa exploratória; a lista é a composição | Transform/opacity; preview pré-carregado | Preview estático ao foco; sem rotação |
| M9 | Trilho horizontal de projetos com pin | Scroll vertical no capítulo | Scrub 1:1, sem easing próprio; distância = largura do trilho − viewport | Movimento estrutural único; quebra de ritmo no meio da página | Transform; pin só ≥768 px | Lista vertical normal |
| M10 | Log de produção: linhas entram da esquerda | Log a 75% do viewport | 450 ms por linha, stagger 110 ms | Prova operacional com ritmo de terminal; autoridade sem depoimento | Transform/opacity | Todas as linhas visíveis |
| M11 | Numeral de spec conta até o valor real | Numeral a 70% do viewport | 900 ms, `power2.out`, uma única vez | Magnitude percebida; número vira evento, não enfeite | Texto; sem layout shift com `tabular-nums` | Valor final direto |
| M12 | Marquee tipográfico | Sempre visível no capítulo | 22 s linear por ciclo, pausa fora da tela | Textura rítmica e tese repetida sem ocupar capítulo | Transform; compositor | Estático, cortado nas bordas |
| M13 | CTA: preenchimento âmbar inunda da esquerda no hover | Hover/foco desktop | 320 ms, `cubic-bezier(.22,1,.36,1)` | O objeto responde antes do clique; convite físico | Pseudo-elemento em transform | Mudança instantânea de estado |
| M14 | CTA: compressão ao toque | `pointerdown` | 90 ms até `scale(.97)`, retorno 180 ms | Feedback <100 ms; toque reconhecido, sem toque duplo | Transform | Só mudança de cor |
| M15 | Pulso de convergência núcleo→CTA | CTA final 60% visível, uma vez | 600 ms, ponto âmbar de 6 px em curva | Peak-end: sistema aponta para a ação | Canvas; um objeto | Sem pulso; CTA já visível |
| M16 | Transição de capítulo claro↔escuro | Fronteira entre capítulos | Fundo interpola em 500 ms de scroll, sem linha | Pontuação narrativa sentida pelo corpo antes da leitura | Background-color em elemento único | Troca instantânea na fronteira |
| M17 | Barra de CTA mobile entra de baixo | Após 70% do hero rolado | 420 ms, `translateY(110%)→0`, easing-assinatura | Ação entra na thumb zone depois que a promessa foi lida; não bloqueia o hero | Transform; respeita safe-area | Aparece sem deslizar |
| M18 | Seta `→` viaja 6 px e volta | Hover de link de capítulo | 360 ms ida e volta | Direção e continuidade sem texto extra | Transform | Estática |

Proibições de motion: bounce, elastic em texto, parallax em mais de duas camadas, zoom de página, scroll hijack, autoplay de vídeo com som, animação infinita fora do núcleo/marquee, e qualquer movimento que continue fora da tela.

## 9. CTA: anatomia e microinterações

### 9.1 Anatomia

- Um único CTA primário por viewport. Texto de ação específico: **“Chamar no WhatsApp”** no contexto de serviço; **“Ver projetos no GitHub”** é link secundário neutro, nunca botão âmbar.
- Mobile: altura `56px`, largura `calc(100vw - 40px)` na barra fixa, raio `999px`, fonte Archivo 600 de `16px`, ícone de 20 px + gap de `10px`. Área de toque total ≥56 px de altura; nada tocável a menos de `8px` dele.
- Desktop: altura `60px`, padding horizontal `36px`, largura pelo conteúdo com mínimo de `280px` no capítulo final.
- Barra fixa mobile: fundo `rgba(7,9,12,.88)`, sem blur pesado, padding `12px 20px calc(12px + env(safe-area-inset-bottom))`, borda superior de 1 px a 12% de opacidade. Ela some quando o CTA final está visível para não duplicar a ação.
- Sob o CTA, uma linha de reversão de risco em 13 px `--ink-2`: resposta, prazo ou próximo passo verdadeiro. Sem “vagas limitadas” inventado.

### 9.2 Estados

| Estado | Especificação | Função |
|---|---|---|
| Repouso | Âmbar `#FFB454`, texto `#1A1206`, sem sombra, sem pulso | Escassez cromática faz o trabalho; botão que pisca parece anúncio |
| Hover desktop | Inundação de `#FFC478` em 320 ms + seta anda 4 px | Resposta física e direção |
| Foco teclado | Anel `2px solid #59E3FF` com offset de `3px`; sobre âmbar, anel externo ciano + interno `#1A1206` de 1 px | Foco visível sem depender só de cor |
| Pressionado | `scale(.97)` em 90 ms, fundo `#F2A33C` | Confirmação tátil imediata |
| Após clique | Texto muda para “Abrindo WhatsApp…” por até 1,2 s; botão não desabilita visualmente antes da navegação | Status honesto, sem fingir envio |
| Indisponível | Fundo `#0C1016`, texto `--ink-2`, borda 1 px, texto explica o motivo e oferece e-mail | Erro nunca usa âmbar; ação impossível não pode parecer ação |

Links secundários: texto `--ink`, sublinhado de 1 px a 35% de opacidade, hover sobe a opacidade para 100% e desloca a seta. Nunca viram botão fantasma competindo com o CTA.

## 10. Loader e primeira pintura

- O loader é cortina de teatro, não tela de espera: fundo `--bg-abyss`, `◈` de 28 px desenhando em 450 ms, contador mono de 11 px no canto inferior esquerdo, nome no superior esquerdo. Duração máxima **900 ms**, mesmo se fontes ainda não chegaram; título pinta em fallback e troca sem salto.
- Se o HTML principal demorar, o loader não pode depender de GSAP nem de fonte web: CSS e SVG inline apenas.
- Saída: cortina sobe 100% em 550 ms com `cubic-bezier(.76,0,.24,1)`, revelando o hero já em movimento (M2/M3 começam 150 ms antes do fim da cortina). Nunca fade genérico de página inteira.
- Segunda visita na mesma sessão: loader de 300 ms ou nenhum. Repetir ritual vira fricção.
- Sem JavaScript: nenhum loader, conteúdo e CTA funcionais. Canvas ausente não pode deixar buraco: hero mantém fundo, vinheta e título.

## 11. Transições entre capítulos

1. **Escuro → escuro:** núcleo muda de estado (§7.2) e meta de índice troca; nenhum divisor desenhado. Continuidade de sistema.
2. **Escuro → claro:** fundo interpola em 500 ms de scroll (M16); núcleo some por opacidade antes da fronteira; tipografia assume. É o capítulo de prova respirando.
3. **Claro → escuro:** retorno ao instrumento; um pulso ciano único marca a reentrada. Prepara oferta/decisão.
4. **Índice → projeto externo:** clique não usa transição de página falsa; `↗` comunica saída. Se houver página interna futura, cortina de 450 ms com `◈` e título do destino, nunca spinner.
5. **Fim da página:** após o CTA final, só assinatura `◈`, nome, lugar e ano em meta de 11 px. Nada de footer com 20 links diluindo o peak-end.

## 12. Mobile específico

Mobile não é desktop estreito; é outra composição com o mesmo conceito.

| Aspecto | Desktop | Mobile (≤767 px) |
|---|---|---|
| Núcleo | Centro em 62%/40%, 6 clusters, 150–190 nós | Centro em 68%/34%, 5 clusters, 80–110 nós; título ocupa a metade inferior |
| Hero | Título à esquerda, meta nos 4 cantos | Título em 3 linhas ocupando 100% da largura útil; só 2 metas; CTA do hero acima da dobra ou barra após 70% de scroll |
| Projetos | Trilho horizontal com pin e preview no hover | Lista vertical editorial; visual generativo de cada projeto visível sem hover, altura `240px`, título abaixo; gesto nunca é o único caminho |
| Pin/scrub longo | Permitido em um capítulo | Proibido pin acima de `100svh`; manifesto acende em scrub curto ou já legível |
| Parallax | 2 camadas, fatores 0,3 e 0,6 | Desligado; profundidade vem de escala e luminância |
| CTA | Inline nos capítulos | Barra fixa inferior de 56 px após o hero, some no CTA final, respeita safe-area |
| Alvos | ≥44 px | ≥48×48 px; primário ≥56 px; ≥8 px entre vizinhos |
| Tipografia | Display até 220 px | Display mínimo de 60 px em 390 px de largura; corpo 16 px; meta 11 px só em rótulo curto |
| Canvas | DPR ≤2 | DPR ≤1,5, pausa fora da tela, degradação automática §7.3 |
| Hover | Preview, inundação, seta | Inexistente como requisito; `:active` em <100 ms é o feedback |

Teste obrigatório em 320×568, 360×740, 390×844 e 430×932 px, com uma mão, brilho baixo e CPU throttling 4×. Se o título quebrar em 4 linhas, a frase está longa — encurtar a frase, não encolher a fonte abaixo de 56 px no hero.

## 13. Orçamento e critérios de aceite

| Item | Teto |
|---|---:|
| Transferido na primeira visita | ≤400 KB |
| JS total com GSAP, gzip | ≤120 KB |
| Fontes subsetadas | ≤40 KB, ≤3 arquivos, 1 preload |
| Imagens externas no hero | 0 |
| LCP em 4G simulado, CPU 4× | ≤2,0 s |
| INP | ≤150 ms |
| CLS | ≤0,05, meta ~0 |
| Frame do canvas | ≤8 ms de JS/desenho |
| Contraste de texto | AA mínimo, medido no fundo composto |
| Alvo tocável | ≥48 px; CTA ≥56 px |

Rejeitar a implementação se: houver segunda cor de ação; âmbar fora do CTA; headline acima de 7 palavras; mais de uma quebra de grade fora das três permitidas; animação sem função declarada neste catálogo; canvas roubando toque; texto sobre canvas sem véu; ou qualquer número/depoimento sem fonte real.

## 14. Tokens prontos para implementação

```css
:root{
  --bg-abyss:#07090C; --bg-panel:#0C1016;
  --ink:#E9F1EE; --ink-2:#A7B8B2; --ink-3:#7E918A;
  --neural:#59E3FF; --neural-deep:#2F7BFF;
  --action:#FFB454; --action-hover:#FFC478; --action-press:#F2A33C;
  --action-ink:#1A1206;
  --paper-ink:#0A0E12; --paper-ink-2:#44554F;
  --danger:#FF6B5E;
  --line-dark:rgba(233,241,238,.14);
  --line-light:rgba(10,14,18,.16);
  --ease-out:cubic-bezier(.22,1,.36,1);
  --ease-inout:cubic-bezier(.55,0,.55,1);
  --ease-curtain:cubic-bezier(.76,0,.24,1);
  --dur-micro:240ms; --dur-transition:520ms; --dur-cinema:1100ms;
  --margin-mobile:20px; --margin-desktop:5vw;
  --cta-height-mobile:56px; --cta-height-desktop:60px;
}
@media (prefers-reduced-motion: reduce){
  :root{--dur-micro:0ms;--dur-transition:150ms;--dur-cinema:0ms}
}
```
