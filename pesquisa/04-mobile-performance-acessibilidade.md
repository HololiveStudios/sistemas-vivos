# 04 — Mobile-first que converte: performance e acessibilidade

> Pesquisa para o portfólio/landing single-file (HTML + CSS + canvas + GSAP).
> Princípio: no celular, **velocidade e alcance do polegar são design**. Uma página bonita que demora, trava ou exige precisão de mouse não converte — ela é abandonada antes da primeira dobra terminar de pintar.
> Números abaixo vêm das fontes citadas ao lado de cada afirmação. Onde o número é recomendação nossa (orçamento), está marcado como tal.

---

## 1. Como a pessoa realmente segura o celular (thumb zones)

A base clássica é a observação de campo de Steven Hoober: **1.333 observações** em rua, aeroporto, café e transporte; em **780** delas a pessoa estava tocando a tela. Distribuição da pegada: **49% com uma mão, 36% "embalado"** (uma mão segura, a outra toca) **e 15% com duas mãos**. Somando as pegadas, **o polegar conduz ~75% das interações** no celular. Na pegada de uma mão, 67% usam o polegar direito e 33% o esquerdo — ou seja, não projete só para destros.
Fontes: [UXmatters — How Do Users Really Hold Mobile Devices?](https://www.uxmatters.com/mt/archives/2013/02/how-do-users-really-hold-mobile-devices.php/images/images/images/Device_Grasping.html) · [A List Apart — How We Hold Our Gadgets](https://alistapart.com/article/how-we-hold-our-gadgets/)

Nuance importante (o próprio Hoober corrigiu depois): o mapa rígido verde/amarelo/vermelho da "thumb zone" é simplista. As pessoas **trocam de pegada o tempo todo** e preferem olhar e tocar **o centro da tela**, onde são mais precisas. A regra prática que sai disso: alvos de ~**7 mm no centro, 9 mm nas bordas e 12 mm nos cantos**.
Fonte: [Monterail — Thumb-Friendly Navigation](https://www.monterail.com/blog/thumb-friendly-navigation-word-oriented-design)

### O que isso significa para a página

- **CTA primário na metade inferior / centro-baixo da tela**, nunca só no topo. O topo é zona de leitura (logo, título), não de ação.
- Se houver barra fixa, ela vai **embaixo** (acima da safe-area), com um único botão largo — não um menu de ícones pequenos no topo.
- Ações destrutivas/raras (fechar, sair) podem ficar longe; ação de conversão, nunca.
- Nada essencial depende de hover: no toque, hover não existe. Revelar informação só no hover = esconder de ~100% do tráfego mobile.
- Gestos (swipe horizontal de projetos, por exemplo) precisam de **alternativa tocável** (botões/setas grandes ou scroll vertical equivalente) — gesto invisível não é descoberto.

---

## 2. Tamanho de alvo de toque

O NN/g é direto: elementos interativos devem ter **no mínimo 1 cm × 1 cm (0,4" × 0,4")** de tamanho físico renderizado, para tempo de seleção adequado e sem erros de "dedo gordo". O estudo do MIT Touch Lab citado pelo NN/g mede a ponta do dedo médio em **1,6–2 cm** de largura e a área de impacto do polegar em **~2,5 cm**. CTA primário merece mais que o mínimo; contexto em movimento (ônibus, rua) também.
Fonte: [NN/g — Touch Targets on Touchscreens](https://www.nngroup.com/articles/touch-target-size/)

Referências convergentes:

| Guia | Mínimo | Espaçamento |
|---|---|---|
| NN/g | 1 × 1 cm físico | espaço suficiente entre alvos concorrentes |
| Apple HIG | 44 × 44 pt | respiro generoso |
| Android/Material | 48 × 48 dp (~9 mm) | ≥ 8 dp entre alvos |
| WCAG 2.2 AA (2.5.8) | 24 × 24 px CSS (piso legal, não meta) | — |
| WCAG AAA | 44 × 44 px | — |

Fontes: [NN/g](https://www.nngroup.com/articles/touch-target-size/) · [guia de tap targets e thumb zones](http://ngsang.app/blog/mobile-tap-targets-thumb-zones/) · [LeakySales — tap target e botão de compra](https://leakysales.com/au/resources/mobile-tap-target-size-buy-button/)

**Regra adotada:** todo alvo tocável ≥ **48 × 48 px**, CTA primário ≥ **56 px de altura** e largura generosa, ≥ **8 px** entre alvos vizinhos. Alvo visual pode ser menor só se a área de toque invisível (`padding`/pseudo-elemento) completar os 48 px.

---

## 3. Velocidade percebida e conversão

Velocidade não é vaidade técnica; é receita medida:

- Estudo da Deloitte com **37 marcas e ~30 milhões de sessões**: **0,1 s** a mais de velocidade mobile associou-se a **+8,4% de conversão no varejo** e +10,1% em viagens (dados de 2019, relatório de 2020). É correlação em grande escala, não promessa para um site específico — mas a direção é consistente.
- Case Vodafone (web.dev): **+8% de vendas** após melhorar o LCP em 31% em teste A/B.
- Peso e aprovação nos Core Web Vitals andam juntos: no Web Almanac 2025 (HTTP Archive), **57% das home pages mobile abaixo de 1 MB** passam nos três vitals, contra **30% das de 5 MB ou mais**. A mediana mobile está em **~2,6 MB** (home ~2.559 KB), com mediana de **632 KB de JavaScript** e **911 KB de imagens** — ou seja, a página típica é pesada; ser leve é diferencial competitivo visível.
Fontes: [estatísticas de velocidade compiladas com fontes primárias](https://hostingguider.com/blog/website-speed-statistics/) · [peso de página × vitals — Web Almanac 2025](https://ieudora.com/2026/09/28/why-a-fast-website-matters-more-than-ever/) · [65 estatísticas de performance com fonte](https://lazydevsagency.com/blog/web-performance-statistics)

**Velocidade percebida** (o que a pessoa sente, não só o cronômetro):

1. **Conteúdo principal primeiro**: título e CTA pintam antes de qualquer enfeite. Canvas/animação entra depois, sem bloquear texto.
2. **Nada de tela branca esperando fonte ou JS**: texto aparece em fonte de sistema e troca depois (ver §6).
3. **Resposta imediata ao toque**: feedback visual em <100 ms (estado `:active`, escala/opacidade). Toque sem resposta parece travamento e gera toque duplo.
4. **Estabilidade**: nada pula de lugar enquanto a pessoa lê ou vai tocar (CLS, §4). Layout que salta sob o polegar é erro de toque fabricado.
5. **Progresso honesto**: se algo demora, mostrar estado (skeleton coerente com o layout final), nunca spinner genérico sobre fundo vazio.

---

## 4. Core Web Vitals — as três réguas

Limiares oficiais do Google (web.dev), avaliados no **percentil 75 das visitas reais**, mobile e desktop separados. INP substituiu o FID em **12 de março de 2024** e cobre **todas** as interações da visita, não só a primeira — é a métrica que mais reprova.

| Métrica | Mede | Bom | Ruim |
|---|---|---|---|
| **LCP** | tempo até o maior elemento visível renderizar | ≤ 2,5 s | > 4 s |
| **INP** | latência de clique/toque/tecla até o próximo frame | ≤ 200 ms | > 500 ms |
| **CLS** | deslocamentos inesperados de layout | ≤ 0,1 | > 0,25 |

Contexto 2025 (Web Almanac/CrUX): só **48% dos sites mobile** passam nos três (56% no desktop); LCP bom em 62% das páginas mobile; INP bom em 77%.
Fontes: [limiares CWV com fontes Google](https://t-trends.net/en/core-web-vitals-thresholds/) · [CWV 2026 — limiares e correções](https://rgdev.studio/resources/blog/core-web-vitals-2026/) · [Web Almanac 2025 compilado](https://hostingguider.com/blog/website-speed-statistics/)

### Tradução para single-file com canvas/GSAP

- **LCP**: o maior elemento do hero provavelmente é o título (texto) — ótimo, texto é barato. Não deixar fonte web nem canvas atrasarem a pintura do título. Se houver imagem de hero, ela é o LCP: nada de `loading="lazy"` nela (~16% das páginas ainda cometem isso, segundo o Almanac 2025).
- **INP**: canvas pesado + GSAP disputando a main thread = toque que responde tarde. O loop de animação precisa caber no frame (§7) e nunca bloquear o handler do CTA.
- **CLS**: reservar espaço de tudo que entra depois (canvas com altura definida, fontes com métrica casada, nada injetado acima do conteúdo). Meta interna: **CLS ≈ 0**.

---

## 5. Peso de página

- O exemplo de orçamento do web.dev para página de produto cita **170 KB de JavaScript comprimido** como limite de referência.
- Medição de laboratório em perfil de celular (CPU 4× mais lenta, rede 1,6 Mbit/s): páginas de 200–300 KB transferidos levaram **1,2–2,6 s** até o conteúdo principal no celular contra 0,2–0,4 s no laptop — **3 a 11× mais lento**. E a mesma página variou de 1,1 s a 2,4 s entre execuções: uma medição só não é medição.
Fonte: [orçamentos de velocidade para sites pequenos](https://mobixify.com/blog/website-speed-budgets/)

Lição: **JS é o peso que mais custa**, porque além de baixar, ele executa num processador fraco. Imagem custa banda; script custa banda + CPU + bateria.

---

## 6. Fontes

Fonte web mal carregada ataca dois vitals ao mesmo tempo: atrasa o LCP (texto invisível esperando) e gera CLS (troca de fonte reflui o texto).

Regras (síntese das boas práticas do web.dev):

- **`font-display: swap`** (fallback aparece na hora, troca quando chega) ou **`optional`** (se não chegou em ~100 ms, fica o fallback naquela visita — zero CLS). Nunca `block`: Chromium/Firefox escondem o texto por até **~3 s** e o Safari pode esconder por tempo indefinido.
- **WOFF2 apenas**, com **subset** (só latim/latim-estendido para pt-BR). Exemplo citado: fonte completa ~300 KB → subset latim ~20 KB.
- **Poucos arquivos**: 1 família variável ou 2 pesos no máximo para o essencial; cada peso extra é um download e um possível salto.
- **Preload só da fonte do hero** (1 arquivo), com `crossorigin`; preload de tudo rouba banda do LCP.
- **Fallback com métrica casada** (`size-adjust`, `ascent-override` etc.) para a troca não mover nenhuma linha.
Fontes: [fontes sem layout shift](https://burhanriaz.github.io/BR-SEO-Skill/blog/web-fonts-without-layout-shift-or-slow-text/) · [estratégia de carregamento de fontes](https://sumitsingh4411.github.io/frontend-interview-questions/sections/09-performance/topics/font-loading-strategy/) · [otimização de web fonts](https://vitalswow.com/guides/web-fonts/)

Para single-file: considerar **fonte de sistema para corpo** e **uma** fonte display subsetada só para títulos. Se a fonte display falhar, o design precisa continuar de pé com o fallback.

---

## 7. Animação sem travar celular fraco (canvas + GSAP)

A física do problema: a 60 Hz, cada frame tem **~16,7 ms** para tudo (JS + estilo + layout + pintura + GPU); a 120 Hz, **~8,3 ms**. E celular tem `devicePixelRatio` 2–3: canvas em resolução cheia num aparelho 3× pinta **9× os pixels** de 1×. Fill-rate é o gargalo, e o aparelho esquenta e reduz o clock (thermal throttling) em segundos.
Fontes: [performance WebGL/canvas no mobile](https://buildmotions.com/blog/webgl-performance-mobile) · [performance de animação em canvas](https://motionmart.store/guides/canvas-animation-performance) · [60 fps em canvas mobile](https://www.atpdev.dev/en/blog/animaciones-canvas-css-60fps-capacitor-mobile)

Regras práticas:

1. **Cap de DPR**: `Math.min(devicePixelRatio, 1.5)` no mobile (2 no desktop). Conteúdo suave/decorativo não perde nitidez perceptível e pinta 1/4 dos pixels de 3×.
2. **Pausar fora da tela**: `IntersectionObserver` cancela o `requestAnimationFrame` quando o canvas sai do viewport; `visibilitychange` pausa com aba/app em segundo plano. O frame mais barato é o que não é desenhado.
3. **Um loop só**: canvas e GSAP no mesmo ticker (`gsap.ticker`), sem dois `rAF` competindo.
4. **Só `transform` e `opacity`** em animação DOM/CSS (compositor/GPU). Nada de animar `width`, `top`, `box-shadow`, `filter` em loop.
5. **Fora do loop**: `shadowBlur` e `filter` de canvas são caríssimos — pré-renderizar brilho/blur num canvas offscreen e `drawImage` por frame. Sem alocação de objetos por frame (arrays pré-alocados) para o GC não engasgar a animação.
6. **Degradação adaptativa**: medir o tempo médio de frame; se passar do orçamento, reduzir resolução do canvas e/ou número de partículas automaticamente. Celular fraco recebe versão mais leve, não versão travada.
7. **Scroll**: nada de hijack agressivo. Scroll suave (Lenis) só se não brigar com o gesto nativo; pin de seção longa no mobile costuma cansar e prender o polegar — preferir fluxo vertical com reveals. Testar com o polegar, não com a roda do mouse.
8. **Toque no canvas**: `pointer-events: none` no canvas decorativo, para nunca roubar toque/scroll do conteúdo e do CTA.

---

## 8. Acessibilidade que também converte

Acessibilidade aqui não é caridade: contraste baixo e alvo pequeno expulsam cliente pagante em tela sob sol, com vista cansada ou mão ocupada.

- **Contraste (WCAG AA)**: texto normal ≥ **4,5:1**; texto grande (≥24 px, ou ≥18,66 px bold) ≥ **3:1**; componentes de interface e indicador de foco ≥ **3:1**. AAA sobe para 7:1 / 4,5:1. Tema escuro com texto cinza "elegante" é o erro clássico — medir, não achar.
- **Reduced motion**: respeitar `prefers-reduced-motion: reduce` — parallax, zoom e movimento grande podem causar tontura/náusea em quem tem distúrbio vestibular. Na prática: canvas vira **um frame estático** bonito, reveals viram fade curto ou nada, scroll suave desliga. Em JS: `matchMedia('(prefers-reduced-motion: reduce)')`; no GSAP, `gsap.matchMedia()`.
- **Movimento > 5 s** que começa sozinho precisa de forma de pausar (WCAG 2.2.2) — o pause fora-da-tela + reduced-motion cobrem a maior parte; um controle visível é o ideal quando a animação é central.
- **Nunca só cor** para comunicar estado (erro, sucesso, destaque): acompanhar de texto/ícone.
- **Foco visível** para teclado e ordem de leitura lógica; canvas decorativo com `aria-hidden="true"`; todo CTA é `<a>`/`<button>` de verdade, com texto que faz sentido fora de contexto.
- **Zoom 200%** sem quebrar layout nem esconder CTA; texto base ≥ 16 px no mobile (também evita zoom automático do iOS em inputs).
Fontes: [contraste, cor sozinha e reduced motion](https://notes.lorens.in/note/html-colour-contrast-motion-accessibility) · [acessibilidade CSS: contraste, foco, movimento](https://careers.vsnexos.com/placement-prep/css/accessibility)

---

## 9. PWA — vale a pena?

Critérios atuais de instalação no Chrome (web.dev): **HTTPS**; manifest com `name`/`short_name`, ícones **192 px e 512 px**, `start_url`, `display` em `standalone`/`fullscreen`/`minimal-ui`/`window-controls-overlay`; engajamento mínimo (≥1 toque e ~30 s na página). **Service worker não é mais exigido para instalar** (Chrome 108 Android / 112 desktop) — ele continua necessário para **offline próprio** e push. No iPhone não há prompt de instalação; a pessoa adiciona pela tela de início manualmente.
Fontes: [critérios de instalação PWA](https://pwastack.com/guides/test-pwa-without-lighthouse) · [PWA instalável passo a passo](https://sidehunt.io/studio/how-to-turn-a-side-project-into-a-pwa) · [suporte offline PWA](https://www.sundargautam.com.np/blog/pwa-offline-support-guide/)

**Decisão para este projeto:** portfólio/landing de conversão **não precisa** de PWA completa. O que vale, barato:
- `theme-color`, ícones e manifest mínimo (instalável, cara de app se salvo na tela inicial);
- service worker enxuto **só** se houver retorno recorrente esperado — cache do shell (o próprio single-file) faz a segunda visita abrir instantânea e funcionar offline. Estratégia: navegação network-first com fallback para o cache; assets com hash cache-first.
- Nunca prompt de instalação interrompendo a primeira visita: isso compete com o CTA que paga a conta.

---

## 10. Orçamento de performance (meta do projeto)

> Recomendação nossa, derivada das fontes acima — não é número de fonte externa.

| Item | Orçamento | Por quê |
|---|---|---|
| HTML+CSS+JS próprios (gzip) | ≤ 60 KB | single-file enxuto, pinta sem esperar rede extra |
| JS total incl. GSAP (gzip) | ≤ 120 KB | abaixo dos 170 KB de referência do web.dev |
| Fontes | ≤ 40 KB, ≤ 2 arquivos | 1 display subsetada + sistema no corpo |
| Imagens | 0 externas no hero; total ≤ 200 KB | canvas substitui foto pesada; LCP = texto |
| Transferido total (1ª visita) | **≤ 400 KB** | muito abaixo da mediana de ~2,6 MB |
| Requisições | ≤ 8 | cada uma é latência em 4G fraco |
| LCP (4G simulado, CPU 4×) | ≤ 2,0 s | folga sobre o limiar de 2,5 s |
| INP | ≤ 150 ms | folga sobre 200 ms |
| CLS | ≤ 0,05 (meta ~0) | nada pula sob o polegar |
| Frame do canvas | ≤ 8 ms de JS/desenho | cabe em 60 Hz com folga p/ o resto |
| DPR do canvas | ≤ 1,5 mobile | fill-rate sob controle |

## 11. Regras práticas — checklist do single-file

**Estrutura e toque**
- [ ] CTA primário visível na primeira dobra, na metade inferior, ≥56 px de altura, texto de ação.
- [ ] Todo alvo ≥48×48 px, ≥8 px entre vizinhos; nada essencial só em hover ou gesto.
- [ ] Barra fixa (se houver) embaixo, respeitando `env(safe-area-inset-bottom)`.
- [ ] Canvas decorativo com `pointer-events:none` e `aria-hidden="true"`.

**Carregamento**
- [ ] Título/CTA pintam sem esperar fonte, canvas ou GSAP (conteúdo primeiro, enfeite depois; JS no fim/`defer`).
- [ ] `font-display: swap` ou `optional`; WOFF2 subsetado; preload só da fonte do hero.
- [ ] Sem imagem externa crítica; se houver, dimensões reservadas (`aspect-ratio`) e nada de lazy no LCP.
- [ ] Fallback completo se CDN falhar: página legível e CTA funcional sem GSAP.

**Animação**
- [ ] DPR cap 1,5; pausa fora da tela e em aba oculta; um único ticker.
- [ ] Só `transform`/`opacity`; sem `shadowBlur`/`filter` por frame; sem alocação por frame.
- [ ] Degradação automática se o frame estourar (menos partículas/resolução).
- [ ] `prefers-reduced-motion`: frame estático + sem parallax/scroll suave.

**Acessibilidade**
- [ ] Contraste AA medido (4,5:1 texto, 3:1 grande/UI/foco), inclusive sobre canvas/gradiente.
- [ ] Foco visível, HTML semântico, CTA como link/botão real, zoom 200% ok, base ≥16 px.

**Teste (antes de dizer que está pronto)**
- [ ] Lighthouse/PageSpeed mobile + teste em aparelho fraco real ou CPU throttling 4× e rede 4G lenta.
- [ ] Medir 3–5 vezes e olhar a mediana (uma execução varia até 2×).
- [ ] Testar com uma mão, andando, com brilho baixo e com reduced-motion ligado.
- [ ] Testar sem JS e com fonte bloqueada: a oferta e o CTA continuam de pé?

---

### Fontes principais
- NN/g — Touch Targets: https://www.nngroup.com/articles/touch-target-size/
- Hoober — pegadas e polegar: https://alistapart.com/article/how-we-hold-our-gadgets/
- Core Web Vitals (limiares web.dev): https://t-trends.net/en/core-web-vitals-thresholds/
- Peso × conversão/vitals (Web Almanac 2025, Deloitte): https://hostingguider.com/blog/website-speed-statistics/
- Orçamento de velocidade: https://mobixify.com/blog/website-speed-budgets/
- Fontes sem CLS: https://burhanriaz.github.io/BR-SEO-Skill/blog/web-fonts-without-layout-shift-or-slow-text/
- Canvas mobile: https://motionmart.store/guides/canvas-animation-performance
- Contraste e reduced motion: https://notes.lorens.in/note/html-colour-contrast-motion-accessibility
- PWA instalável: https://pwastack.com/guides/test-pwa-without-lighthouse
