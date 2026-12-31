# Auditoria Gemini — apontamentos

Registro para não esquecer as mudanças e sugestões da auditoria externa do Gemini.
Auditoria somente leitura: nenhum achado abaixo foi aplicado ainda, salvo indicação contrária.

- Data: 2026-12-31
- Checkpoint: 1 — Mapa e achados gerais, incluindo conclusão com o mapa do `<script>` da aplicação (`index.html:182–1546`)
- Base auditada: `main` em `dfa6902` (merge do checkpoint de desempenho)
- Material lido: `index.html` auditável com 1.548 linhas preservadas e blocos Base64 das linhas 110 e 181 substituídos por placeholder; `README.md`; `ESPECIFICACAO.md`; `referencias/DESCRICAO-CANONICA-GINGA.md`; `referencias/REFERENCIAS.md`; imagens de referência recebidas
- Status geral: pendente de decisão/aplicação item a item
- Correção do Phylippus: **Poládiô, com acento, é a grafia correta. O achado A20 é inválido; não uniformizar para “Poladio”.**

## Retificações do próprio auditor

- A classe `.verdict`, citada em A4, é usada como seletor JS em `index.html:1531`; não é código morto.
- Em A6, o JS em `index.html:329–380` implementa olhos facetados de mosca-espelho sem rubor; o texto desatualizado está em `ESPECIFICACAO.md:13–15`.

## Achados

### A1 — Duplicação de layout CSS
- Local: `index.html:52, 55–56`
- Gravidade: Baixa
- Evidência: `.presets`, `.par` e `.quatro` repetem `display:grid;grid-template-columns:1fr 1fr;gap:8px;`.
- Correção mínima: unificar em `.presets,.par,.quatro{display:grid;grid-template-columns:1fr 1fr;gap:8px;}`, mantendo `.presets button` separado.
- Status: pendente.

### A2 — Seletor CSS duplicado em linhas consecutivas
- Local: `index.html:87–88`
- Gravidade: Baixa
- Evidência: duas regras `#verdictOut` seguidas.
- Correção mínima: fundir em `#verdictOut{display:none;margin:12px 0 0;color:var(--ink);}`.
- Status: pendente.

### A3 — Regra CSS redundante
- Local: `index.html:93`
- Gravidade: Baixa
- Evidência: `.doca{top:0;}` dentro de `@media(min-width:900px)` repete `top:0` já definido em `index.html:21`.
- Correção mínima: remover a linha 93.
- Status: pendente.

### A4 — Nomenclatura inconsistente e classes CSS sem definição
- Local: `index.html:36, 45, 118, 149`
- Gravidade: Baixa
- Evidência: `btnPng` usa `class="btn primary"`, mas `.btn` não tem regra própria; outros botões usam `.barra .primary` e `.secundario`. A classe `.verdict` não existe no `<style>`, mas é usada no JS em `index.html:1531`.
- Correção mínima: trocar `.btn.primary` por `.primary` e `class="btn primary"` por `class="primary"`; manter `.verdict` como seletor JS ou renomear de forma explícita.
- Status: pendente.

### A5 — Tamanho do thumb do slider divergente entre motores
- Local: `index.html:77, 79`
- Gravidade: Baixa
- Evidência: `::-webkit-slider-thumb` usa 32×32 px; `::-moz-range-thumb` usa 26×26 px.
- Correção mínima: igualar o thumb do Firefox para 32×32 px ou usar variável CSS `--thumb:32px`.
- Status: pendente.

### A6 — Contradição documental sobre os olhos na versão 3D
- Local: `index.html:166` versus `ESPECIFICACAO.md:13–15`
- Gravidade: Média
- Evidência: a especificação diz que a versão 3D usa olhos de galáxia com rubor; o `index.html` e o JS atual usam olhos facetados de mosca-espelho sem rubor.
- Correção mínima: corrigir `ESPECIFICACAO.md:13–15` para refletir a implementação atual.
- Status: pendente.

### A7 — Textos de identidade desatualizados após a revisão de 2026-12-31
- Local: `index.html:110, 172–173` versus `referencias/DESCRICAO-CANONICA-GINGA.md:27–45, 65–79`
- Gravidade: Média
- Evidência: o `alt` da imagem de referência e a lista de travas em “Sobre este teste” omitem ausência de pescoço, cabeça desconectada pendurada pelo cabo único que passa pelo coração até a cauda, rosto sem nariz e olhos sem heterocromia/rubor.
- Correção mínima: atualizar o `alt` e o resumo de travas conforme a descrição canônica.
- Status: pendente.

### A8 — Overhead de Base64 no arquivo único e pré-carregamento oculto
- Local: `index.html:110, 181`
- Gravidade: Média (estimativa declarada)
- Evidência: Three.js é carregado por `data:application/javascript;base64,...`; Base64 infla o payload em cerca de 33% (estimativa de ~950 KB de JS virando ~1,26 MB dentro dos ~1,33 MB totais). A imagem Base64 de `#refPane` também é decodificada/mantida no DOM mesmo no estado inicial “Só 3D”.
- Correção mínima: embutir o JS minificado diretamente em `<script>...</script>`, sem Base64, mantendo arquivo único offline e cortando cerca de 300 KB estimados; avaliar carregamento preguiçoso da imagem de referência.
- Status: pendente.

### A9 — Divergência de inventário nos arquivos do repositório
- Local: `README.md:14–18` versus `referencias/REFERENCIAS.md:20–45, 64–67`
- Gravidade: Baixa
- Evidência: o README referencia `PROMPT-AUDITORIA.md` e lista apenas 1 imagem de referência; `REFERENCIAS.md` cataloga 6 imagens e registra a exclusão da arte dos quatro como referência de identidade.
- Correção mínima: sincronizar a seção de arquivos do README com o diretório real; manter a arte dos quatro fora das referências de identidade.
- Status: pendente.

### A10 — Função monolítica `build()` e sombreamento de variáveis
- Local: `index.html:675–1275`; sombreamentos citados em `729/881`, `750/1196`, `722/756/940`
- Gravidade: Alta
- Evidência: `build()` tem 601 linhas e concentra cerca de 13 subdomínios: céu, chão, halo, grimório, cipós, tronco/vestido, coração, braços/pena, pernas/tarsos, asas, cabeça/rosto, cabelo/mechas, antenas, cabo/cauda e vagalumes. O uso de `var` faz nomes como `hr` e `b` mudarem de significado dentro da mesma função.
- Correção mínima: quebrar em 12–13 funções pequenas, de 20–50 linhas, recebendo contexto `{P, rng, mats, geo, anim, stats}` — por exemplo `buildSky`, `buildBook`, `buildVines`, `buildTorso`, `buildWings`, `buildHead`, `buildHair`, `buildCable` — e trocar `var` por `const`/`let`.
- Status: pendente.

### A11 — Código morto: material `skinShade` nunca usado
- Local: `index.html:686`
- Gravidade: Média
- Evidência: `skinShade` é criado a cada `build()`, nunca atribuído a um `Mesh` e, fora da árvore `world`, não passa por `descartarMundo()`.
- Correção mínima: remover a linha 686.
- Status: pendente.

### A12 — Código morto: dicionário `paramPorId` nunca lido
- Local: `index.html:1375, 1388`
- Gravidade: Baixa
- Evidência: `paramPorId` é inicializado e preenchido, sem leitura no resto do arquivo.
- Correção mínima: remover `paramPorId` das linhas 1375 e 1388.
- Status: pendente.

### A13 — Parâmetro morto `hue` em `eyeTexture()`
- Local: `index.html:330, 1021`
- Gravidade: Baixa
- Evidência: `eyeTexture(rng,hue)` recebe `262`, mas o corpo ignora `hue` e usa matizes literais.
- Correção mínima: remover `hue` da assinatura e da chamada.
- Status: pendente.

### A14 — Divergência de especificação: parâmetros e seções
- Local: `index.html:189–236` versus `README.md:5`, `ESPECIFICACAO.md:19`
- Gravidade: Média
- Evidência: o código tem 6 grupos e 38 parâmetros; a documentação declara 39 parâmetros em sete seções.
- Correção mínima: atualizar README e especificação para “38 parâmetros em 6 seções”, salvo se um parâmetro/seção tiver sido removido sem querer.
- Status: pendente.

### A15 — Escopo global e mistura de idiomas
- Local: `index.html:183–1545`
- Gravidade: Média
- Evidência: o código roda no escopo global com `var`, expondo cerca de 50 símbolos em `window`, e mistura inglês e português no mesmo nível (`build`/`descartarMundo`, `scheduleBuild`/`aoMudarParametro`, `renderizarCena`/`animate`).
- Correção mínima: encapsular o script em IIFE com `"use strict"` e padronizar idioma e declarações `const`/`let`.
- Status: pendente.

### A16 — Tuplas posicionais mágicas em `PARAMS`
- Local: `index.html:197–236, 237, 1376–1424, 1450–1453`
- Gravidade: Média
- Evidência: cada parâmetro é um array de 9 elementos lido por índices opacos `p[0]` a `p[8]` em vários pontos; mudar a ordem quebra limites, rótulos e sorteio silenciosamente.
- Correção mínima: trocar por objetos nomeados `{id, group, label, min, max, step, def, unit, tip}` ou fábrica `defParam(...)`.
- Status: pendente.

### A17 — Duplicação de lógica e constantes mágicas
- Local: `index.html:184–187` e `1325–1328`; `305` e `1501`; `1409–1410` e `1414–1415`; `1531` e `1533`
- Gravidade: Baixa
- Evidência: exibição de erro duplicada; teto de DPR `1.3` duplicado; sequência de mudança de parâmetro duplicada nos handlers `input` e `.reset`; consulta `.verdict button` repetida dentro do evento.
- Correção mínima: extrair `showError(msg)`, constante `COMPOSER_MAX_DPR = 1.3`, `commitParamChange(p)` e guardar `verdictButtons` em constante.
- Status: pendente.

### A18 — Nomes crípticos e baixa legibilidade
- Local: `index.html:238, 383–442, 634, 771, 861, 1196, 1296, 1362`
- Gravidade: Baixa
- Evidência: identificadores como `P`, `bt`, `up`, `hy`, `hr`, `hs`, `ct`, `tu`, `td`, `bse`, `ff`, `nFF`, `folga`, `bloco`, `pa/pa2`, `pt/pt2`, `i2/i3`, `t2`.
- Correção mínima: renomear com intenção clara ao modularizar `build()`, por exemplo `params`, `bookScale`, `headRadius`, `heartSize`, `fireflyCount`.
- Status: pendente.

### A19 — Funções de textura e `buildUI` longas e acopladas a HTML em string
- Local: `index.html:330–486, 1391–1421`
- Gravidade: Baixa
- Evidência: `eyeTexture`, `pageTexture` e `stainedTexture` acumulam vários desenhos num único callback; `buildUI` monta controles por concatenação de string com `innerHTML`.
- Correção mínima: extrair helpers de desenho e separar `createParamControl(param)` em `buildUI`.
- Status: pendente.

### A20 — Grafia de Poládiô — achado inválido
- Local citado: `index.html:1528` versus `ESPECIFICACAO.md:23`, `referencias/REFERENCIAS.md:21`
- Gravidade citada: Baixa
- Evidência citada: `index.html` grafa “Poládiô”, enquanto especificação e referências grafam “Poladio”.
- Correção do Phylippus: **Poládiô, com acento, é a grafia correta. Não uniformizar para “Poladio”.** Se houver uniformização futura, ela deve levar os outros arquivos para “Poládiô”.
- Status: inválido/descartado.

## Próximos checkpoints previstos

2. Corretude: extremos, NaN, vazamento, presets e exportação.
3. Desempenho mobile: quadro, regeneração, bloom e memória.
4. UX/acessibilidade mobile.
5. Fidelidade à personagem.
6. Segurança, privacidade, licenças e resumo final.

Cada checkpoint deve parar para aprovação antes do seguinte.

## Checkpoint 2 — Corretude: extremos, NaN, vazamento, presets, exportação

Data: 2026-12-31. Status geral: pendente de decisão/aplicação item a item.

Verificações aprovadas pelo auditor, sem defeito nos limites da UI: aritmética pura e NaN nos limites dos sliders; integridade dos 6 presets; descarte intra-cena em `descartarMundo`; exportação JSON com revogação do ObjectURL após 30 s.

### C1 — Race condition na exportação PNG
- Local: `index.html:1485–1504`
- Gravidade: Alta
- Evidência: `toBlob` assíncrono, mas `finally` síncrono altera pixelRatio e chama `resize()`, descartando o drawing buffer; PNG pode sair vazio/corrompido. Sem trava contra duplo clique nem pausa de `animate()`.
- Correção mínima: flag `exporting`, ignorada em `animate()` e cliques simultâneos; restaurar pixelRatio/resize/render no callback de `toBlob` e no catch.
- Status: corrigido na branch `correcao/c1-c5` em 2026-12-31, aguardando merge aprovado.

### C2 — Slider lampadaBrilho quebrado
- Local: `index.html:640–653, 1184–1190, 1306–1309`
- Gravidade: Alta
- Evidência: está em `PARAMETROS_SEM_REGENERAR`, mas `aplicarLuzesDaCena()` não atualiza lampadinhas; com movimento desligado, controle 100% inoperante.
- Correção mínima: em `aplicarLuzesDaCena()`, percorrer `anim.bulbs` atualizando `emissiveIntensity` e opacidade do sprite a partir de `P.lampadaBrilho`.
- Status: corrigido na branch `correcao/c1-c5` em 2026-12-31, aguardando merge aprovado.

### C3 — Vazamento GPU/WebGL em ensureEnv e skinShade
- Local: `index.html:281–288, 686`
- Gravidade: Alta
- Evidência: `PMREMGenerator` e `RoomEnvironment` sem `dispose()`; render target descartado mantendo só textura; `skinShade` escapa de `descartarMundo()`, vazando material a cada regeneração.
- Correção mínima: guardar cena do ambiente, chamar `dispose()` nela e no PMREM após `fromScene()`; remover `skinShade`.
- Status: corrigido na branch `correcao/c1-c5` em 2026-12-31, aguardando merge aprovado.

### C4 — Loop infinito de erro no animate
- Local: `index.html:1288–1329`
- Gravidade: Média
- Evidência: `requestAnimationFrame(animate)` antes do try/catch; erro recorrente reescreve `#err` com `role="alert"` 30×/s.
- Correção mínima: agendar próximo quadro só no fim do try, interrompendo em erro fatal.
- Status: corrigido na branch `correcao/c1-c5` em 2026-12-31, aguardando merge aprovado.

### C5 — WebGL sem try/catch e sem webglcontextlost
- Local: `index.html:254–262`
- Gravidade: Média
- Evidência: falha do contexto aborta script antes de presets/sliders/referência 2D; sem listener de perda/restauração de contexto.
- Correção mínima: try/catch no setup com degradação para referência 2D; registrar `webglcontextlost` com `preventDefault()` e mensagem.
- Status: corrigido na branch `correcao/c1-c5` em 2026-12-31, aguardando merge aprovado.

### C6 — Quebras geométricas em extremos
- Local: `index.html:1019–1062, 1196–1230`
- Gravidade: Média
- Evidência: cabo/anéis furando coração com caboEspessura ≥167%; olhos sobrepostos/cruzando sobrancelhas/flutuando em extremos; língua desconectada da boca com sorriso negativo.
- Correção mínima: limiar dos anéis relativo a `zPeito`; sobrancelha derivada de `eyeH` e projeção dos olhos limitada ao crânio; língua ancorada na curva da boca ou restrita a sorriso ≥0.
- Status: pendente.

### C7 — Lógica contraditória na cor dos tubos neon
- Local: `index.html:985–986`
- Gravidade: Média
- Evidência: condição `equilibrio > -60` anulada pela seguinte `< -25` no intervalo [-60,-25).
- Correção mínima: expressão única com limiares ±25 e lado como padrão.
- Status: pendente.

### C8 — heartLight e world.scale
- Local: `index.html:695–740, 1265–1267`
- Gravidade: Média
- Evidência: posição da luz omite fatores de tronco/escala/inclinação; `world.scale` escala céu, lua e chão junto com personagem.
- Correção mínima: escala só no grupo personagem/grimório; `heartLight` como filho de `heartG`.
- Status: pendente.

### C9 — Race scheduleBuild × build síncrono
- Local: `index.html:675, 1370–1374, 1441, 1455`
- Gravidade: Média
- Evidência: preset/sorteio dentro da janela de 60 ms não cancela timer, gerando reconstrução redundante.
- Correção mínima: cancelar `rebuildTimer` no topo de `build()`.
- Status: pendente.

### C10 — cabeloFios quebra determinismo da semente
- Local: `index.html:634–638, 1109–1143, 1151–1165, 1251–1257`
- Gravidade: Baixa
- Evidência: laço consome rng principal com tentativas variáveis, embaralhando fios soltos e vagalumes.
- Correção mínima: PRNG dedicado derivado antes do bloco do cabelo.
- Status: pendente.

### C11 — Desligar movimento congela pose fora do repouso
- Local: `index.html:1295–1311, 1467–1471`
- Gravidade: Baixa
- Evidência: só zera rotação/posição do balanço; corpo, cabeça, asas, coração e lampadinhas ficam no instante da pausa.
- Correção mínima: `resetMotionPose()` restaurando todos os alvos animados e `heartLight`.
- Status: pendente.

### C12 — Robustez: preset ativo, entrada, resize e cópia
- Local: `index.html:1341–1342, 1409, 1415, 1515–1517`
- Gravidade: Baixa
- Evidência: reset individual não reacende preset idêntico; `parseFloat` sem `isFinite`/clamp; framebuffer pode ser 0 px; fallback de cópia frágil no iOS.
- Correção mínima: recalcular preset correspondente; validar e limitar entrada; `Math.max(1,...)`; textarea fixa invisível, somente leitura, com seleção completa.
- Status: pendente.

## Checkpoint 3 — Desempenho mobile: quadro, regeneração, bloom, memória

- Data: 2026-12-31
- Status geral: pendente de decisão/aplicação item a item
- Correção de grafia confirmada pelo auditor: **Poládiô, com acento, é a grafia canônica**; recomendação de alterar `index.html:1528` retirada. A divergência de A20 inverte para os arquivos `.md`, caso se queira alinhá-los depois.

### Orçamento medido (estático) e estimativas no estado CANON

| Métrica | Valor no CANON | Extremo dos sliders | Tipo |
|---|---|---|---|
| Draw calls — pass principal | ~605 | ~700+ | Contagem direta |
| Draw calls — pass de sombra (1024×1024, a cada 2 quadros) | ~250 | ~300+ | Contagem direta |
| Triângulos totais (cabelo + contorno = ~77k / ~120k) | ~140k–160k | ~210k–240k | Estimativa |
| Texturas CanvasTexture recriadas por `build()` (6 canvases) | ~5,8 MB base (~7,7 MB c/ mipmaps) | igual | Contagem direta / Estimativa |
| Tempo de um `build()` em celular intermediário | ~80–250 ms na main thread | ~120–320 ms | Estimativa |
| Pegada de VRAM (texturas + shadow + PMREM + composer/bloom) | ~30–50 MB (+25–45 MB no PNG 1080×1350) | igual | Estimativa |

Estimativas baseadas em GPU mobile tile-based típica Adreno/Mali com WebGL2 e HalfFloatType padrão do EffectComposer/r186.

### P1 — Explosão de draw calls por falta de InstancedMesh e reuso
- Local: `index.html:729–735, 755–764, 777–780, 823–854, 866–887, 1150–1166, 1226–1244`
- Gravidade: Alta
- Evidência: ~605 draw calls no pass principal + ~250 em sombra. Já usa InstancedMesh nas 306 mechas de cabelo (1081, 1145), mas instancia centenas de Mesh/Sprite individuais, muitos recriando BufferGeometry e Material idênticos em loops: 178–208 objetos nos cipós (52–82 folhas, 72 esferas de flores + 12 materiais, 54 esferas/materiais de glicínias), 54–96 anéis do cabo, 54 ticks/estrelas do halo, 31–50 pontos de bioluminescência, 30 fios + até 30 sprites no cabelo, 26 sprites bokeh (26 materiais), 16 pétalas do vestido e 16 fiapos da cauda. Em mobile, >150–200 draw calls/quadro já gargalam o driver CPU/WebGL.
- Correção mínima: converter para InstancedMesh (com instanceColor) os 4 maiores grupos — folhas dos cipós, flores/glicínias, anéis do cabo e ticks/estrelas do halo; compartilhar geometrias unitárias e materiais por cor (corta ~350–400 draw calls).
- Status: pendente.

### P2 — Shadow map 1024×1024 re-renderizado a 15 FPS mesmo com cena estática
- Local: `index.html:258–259, 292, 577, 582, 589, 829, 838–853, 1322`
- Gravidade: Alta
- Evidência: `if((quadro++%2)===0)renderer.shadowMap.needsUpdate=true;` (1322) roda incondicionalmente, mesmo com `motionOn=false` e sem arrasto, reprocessando ~250 meshes (incluindo folhas, pétalas minúsculas e 126 esferas de flores/glicínias) num mapa 1024×1024 a cada 2 quadros.
- Correção mínima: atualizar `shadowMap.needsUpdate` apenas com movimento ativo (cadência menor, ex. a cada 4–6 quadros) ou após `build()`; desativar `castShadow` em folhas, flores, glicínias, pétalas e detalhes pequenos; reduzir mapSize para 512×512 em telas < 768 px.
- Status: pendente.

### P3 — Regeneração total em 34 de 38 parâmetros
- Local: `index.html:330–517, 649–653, 675–1275, 1370–1374`
- Gravidade: Alta
- Evidência: apenas 4 parâmetros evitam `build()`. Arrastar escala, inclinacao, asaAbertura, neonForca ou sorriso dispara a cada 60 ms (1373) descarte e recriação completa da cena + repintura síncrona no CPU de 6 canvases (2× 640×640, 512×512, 640×320, 2× 256×320) e upload de ~7,7 MB (com mipmaps) para a GPU.
- Correção mínima: (1) mover escala, inclinacao, asaAbertura e neonForca para atualização direta em `PARAMETROS_SEM_REGENERAR`; (2) cachear as 4 texturas procedurais por chave de dependência (semente, corpoTom, vitralCelulas, equilibrio); (3) subir debounce de 60 ms para 120–160 ms no `input`, ou reconstruir no `change` para parâmetros pesados.
- Status: pendente.

### P4 — preserveDrawingBuffer:true penaliza todo frame em GPU tile-based
- Local: `index.html:255, 1492–1493`
- Gravidade: Média
- Evidência: força cópia do framebuffer a cada frame em Adreno/Mali/Apple, sendo útil só na exportação PNG — onde `btnPng` já chama `renderizarCena()` imediatamente antes de `toBlob()` (1492–1493).
- Correção mínima: remover `preserveDrawingBuffer:true` do WebGLRenderer (255) e manter `renderizarCena()` imediatamente antes de `toBlob()` no mesmo tick.
- Status: pendente.

### P5 — Loop animate() roda continuamente em segundo plano ou com cena parada
- Local: `index.html:1288–1329`
- Gravidade: Média
- Evidência: sem pausa via `document.visibilitychange`; com `motionOn === false` e `controls.autoRotate === false`, continua renderizando o composer completo 30 vezes por segundo sem alteração de câmera nem de cena.
- Correção mínima: pausar `requestAnimationFrame` quando `document.hidden === true` (retomando ao voltar) e só renderizar quando movimento, autoRotate, interação de câmera (evento `change` do OrbitControls) ou `build()` marcarem flag dirty.
- Status: pendente.

### P6 — Custo de fillrate e VRAM do UnrealBloomPass em mobile
- Local: `index.html:300–307, 1277–1281, 1341–1342`
- Gravidade: Média
- Evidência: múltiplos passes de blur em cadeia sobre a resolução total do composer (até DPR 1.3), ativo no preset padrão (`brilhoBloom = 52`) e com WebGLRenderTargets alocados/redimensionados em `resize()` mesmo com `brilhoBloom = 0`.
- Correção mínima: meia resolução (`Math.round(w*0.5)`, `Math.round(h*0.5)`) para o UnrealBloomPass, ou desabilitar composer por padrão em mobile de tela estreita quando brilhoBloom não for alterado; só chamar `composer.setSize` quando `bloomPass.strength > 0.001`.
- Status: pendente.

### P7 — eyeTexture() pintada duas vezes idênticas e anisotropy = 8 fixo
- Local: `index.html:324, 1019–1022`
- Gravidade: Média
- Evidência: loop `[-1, 1]` chama `eyeTexture(rng, 262)` duas vezes (1021), gerando duas texturas 256×320 e dois materiais para olhos simétricos (esquerdo já espelhado com `scale.x = -1`); `tex.anisotropy = 8` (324) aplicado a todas as CanvasTexture sem respeitar `renderer.capabilities.getMaxAnisotropy()`.
- Correção mínima: gerar eyeTexture e MeshBasicMaterial uma vez fora do loop; limitar anisotropia com `Math.min(4, renderer.capabilities.getMaxAnisotropy())`, usando 1 para olhos/listras.
- Status: pendente.

### P8 — Contorno do cabelo dobra a maior geometria da cena
- Local: `index.html:617, 1078–1083, 1145–1147`
- Gravidade: Baixa
- Evidência: `lockGeometry()` usa `ConeGeometry(0.17, 1, 9, 7)` (~126 tris × 306–478 mechas = ~38,5k–60k tris) e `lockOutline` duplica para ~77k–120k triângulos só nas mechas, mais da metade da geometria total.
- Correção mínima: reduzir subdivisão para `(0.17, 1, 6, 5)` (~66 tris, corta ~48% dos vértices preservando a curva t*t) e avaliar outline mais leve ou dispensar `lockOutline` em telas < 768 px.
- Status: pendente.

### P9 — Pico de memória na exportação PNG 1080×1350
- Local: `index.html:1488–1493`
- Gravidade: Baixa (estimativa)
- Evidência: `composer.setSize(1080, 1350)` realoca todos os WebGLRenderTargets do composer e da cadeia de mipmaps do bloom (estimativa: +25–45 MB de VRAM instantâneos), elevando risco de `webglcontextlost` em celulares com pouca RAM.
- Correção mínima: se o composer falhar na alocação 1080×1350, ou em dispositivos com `navigator.deviceMemory <= 4`, fallback de exportação direta no renderer ou bloom em meia resolução durante a captura.
- Status: pendente.

## Checkpoint 4 — UX e acessibilidade mobile

- Data: 2026-12-31
- Status geral: pendente de decisão/aplicação item a item

### Verificações aprovadas

- Contraste tipográfico (calculado sobre a paleta CSS): texto principal (`#f2f4ff` em `#111838` ≈ 15,5:1), texto secundário (`#c3ccee` ≈ 10,6:1), botão primário (`#06101f` em `#35e0ff` ≈ 12,3:1), estado pressionado (`#f2f4ff` em `#17304f` ≈ 12,0:1) e trilho dos sliders (`#6c7cc4` em `#111838` ≈ 4,3:1) atendem WCAG AA/AAA.
- Alvos de toque e foco: botões com `min-height: 48px`, presets e `<summary>` com 56px, sliders com área de 48px e `touch-action: pan-y`, anel `:focus-visible` de alto contraste (`#fff` + `--violet`), `aria-pressed` acompanhado de marca visual não dependente de cor (○ / ✓) e suporte a `prefers-reduced-motion: reduce`.
- Navegação básica: `<html lang="pt-BR">`, `viewport-fit=cover` com `safe-area-inset-bottom`, skip-link para `#controles` (`tabindex="-1"`) e `scrollPaddingTop` dinâmico em `folga()`.

### U1 — Sem alternativa de toque único para pinça e cena 3D sem teclado/rótulo
- Local: `index.html:109, 134–140, 270–279`
- Gravidade: Alta
- Evidência: instrução depende de gestos multiponto/trajetória (“Arraste a cena pra girar. Pinça aproxima.”), sem botões de aproximar/afastar nem `controls.listenToKeyEvents`, violando WCAG 2.5.1 (Nível A) no mobile sem scroll wheel; `#gl` e o `<canvas>` não expõem `role` nem `aria-label`.
- Correção mínima: botões de toque único + / − (zoom) na seção Câmera, ajustando a distância dentro de `[minDistance, maxDistance]`; `role="img"` + `aria-label="Cena 3D interativa da Ginga"` no `<canvas>`.
- Status: pendente.

### U2 — Estouro horizontal da .barra em 320 px ou fonte ampliada
- Local: `index.html:42–45, 113–119`
- Gravidade: Alta
- Evidência: `.barra` sem `flex-wrap: wrap` e `.seg button` com `white-space: nowrap`; estimativa em 320 px (300 px úteis) soma mínima ~336 px a 15 px, maior com zoom de fonte, provocando overflow horizontal (WCAG 1.4.10).
- Correção mínima: `flex-wrap: wrap` em `.barra`, `min-width: 0` em `.seg` e quebra/expansão (`flex: 1 1 auto`) de `.barra .primary` ao envolver.
- Status: pendente.

### U3 — .doca sticky cobre quase toda a tela em paisagem estreita
- Local: `index.html:21, 26, 91–97`
- Gravidade: Alta
- Evidência: 2 colunas só em `(orientation:landscape) and (min-width:560px)`, mas desativar sticky só cobre `(max-height:520px) and (orientation:portrait)`; em paisagem < 560 px a `.doca` ocupa ~308 px estimados (~96% da viewport); em retrato 667 px no modo “Com a 2D” com `#aviso`, ~423 px (~63%), restando ~244 px para 38 sliders.
- Correção mínima: remover `and (orientation:portrait)` da regra de 97 (`@media(max-height:520px){.doca{position:static;}}`) e teto retrato do `#stage` em `clamp(210px, 38svh, 420px)`.
- Status: pendente.

### U4 — Live regions iniciam com display:none
- Local: `index.html:49, 87, 121, 151–157, 186, 1327, 1536–1537`
- Gravidade: Média
- Evidência: `#err` (`role="alert"`) e `#verdictOut` (`role="status"`) viram `display:block` no mesmo tick do `textContent`; VoiceOver iOS e TalkBack Android frequentemente não anunciam regiões ausentes da árvore antes da mutação. Grupo `.verdict .row` sem `role="group"`/`aria-label`.
- Correção mínima: container live sempre renderizado sem `display:none` (ocultar só o visual via `:empty` ou `<p>` filho em wrapper persistente); `role="group" aria-label="Veredito de comparação"` em `.verdict .row`.
- Status: pendente.

### U5 — “Ver de frente/lado” não pausam autoRotate
- Local: `index.html:277, 1472–1478`
- Gravidade: Média
- Evidência: `controls.autoRotate` inicia ligado; ao tocar em “Ver de frente” ou “Ver de lado”, a câmera posiciona e gira para fora da vista escolhida.
- Correção mínima: nos handlers de `btnFront`/`btnSide`, `controls.autoRotate=false` e `spinBtn` com `aria-pressed="false"`.
- Status: pendente.

### U6 — Modo “Com a 2D”: troca silenciosa, legendas ocultas e clarão branco
- Local: `index.html:29, 107–111, 1349–1359`
- Gravidade: Média
- Evidência: `setView()` não notifica em `#aviso`; `.legendas` com `aria-hidden="true"` oculta “3D (teste) / 2D dela (identidade)”; `#refPane{background:#fff}` gera bloco branco puro junto ao palco noturno `#0a1030`.
- Correção mínima: anunciar troca via `aviso()`; remover `aria-hidden` de `.legendas` ou `aria-label` em `#refPane`; fundo escuro/neutro compatível (ex.: `#111838`).
- Status: pendente.

### U7 — #aviso permanente, PNG sem estado ocupado e toggles silenciosos
- Local: `index.html:46–48, 120, 1428–1431, 1459–1471, 1485–1504`
- Gravidade: Média
- Evidência: `#aviso` permanece na `.doca` subtraindo ~26–44 px sticky; `btnPng` sem `disabled`/`aria-busy` na renderização 1080×1350; `btnSpin`/`btnMotion` não atualizam `#aviso` e `btnSpin` clicável sem `controls`.
- Correção mínima: limpar `#aviso` após ~5 s com timeout cancelável ou toast fora da `.doca`; `btnPng.disabled=true` e `aria-busy="true"` durante exportação; desabilitar `btnSpin` se `!controls`.
- Status: pendente.

### U8 — Reset desabilitado parece ativo e falta reset global em Ajustes
- Local: `index.html:81, 1390–1421`
- Gravidade: Baixa
- Evidência: texto de `.reset[aria-disabled="true"]` (`#8f9ac6` sobre `#111838`, ~6,1:1) pouco diferenciado e sem resposta ao toque; desfazer vários sliders exige descobrir o preset “Cânone Ginga” no topo.
- Correção mínima: reduzir proeminência visual (ex.: `opacity: 0.45`) e botão “Voltar tudo ao padrão” abaixo do título Ajustes.
- Status: pendente.

### U9 — Largura de #btnRandom e margem do skip-link
- Local: `index.html:14–15, 54, 127`
- Gravidade: Baixa
- Evidência: `#btnRandom` (`.secundario`) sem `width: 100%`, encolhido sob o grid de presets; `.pular` com `top: -80px` pode aparecer com fonte do sistema muito grande.
- Correção mínima: `width: 100%` em `.secundario`; `transform: translateY(-200%)` em `.pular`, com `transform: none` em `:focus`.
- Status: pendente.

## Checkpoint 5 — Fidelidade à personagem (código × cânone × referências visuais)

- Data: 2026-12-31
- Escopo visual: `DESCRICAO-CANONICA-GINGA.md`, `REFERENCIAS.md`, `ESPECIFICACAO.md` e 4 imagens enviadas (balanço Witchpedia, cena com Kura, folha de vistas, pose clássica do avatar). `ginga-2d-oficial.jpg` e `ginga-folha-de-vistas-cabeca-pendurada.jpg` não vieram avulsas; cabeça pendurada aferida pela especificação textual canônica de 31/12/2026. Arte dos quatro ignorada.
- Status geral: pendente de decisão/aplicação item a item.
- **Observação do Phylippus (31/12/2026): a inspiração no método e na beleza do trabalho de Andrew Dizenzo e no anime chibi 3D é escolha estética dele, não erro automático. O cânone 2D continua sendo a identidade da Ginga; o 3D é bancada de comparação. Achados abaixo que tratam traços chibi/anime como divergência devem ser lidos com esse filtro, e a decisão final de cada item é do Phylippus (e do Poládiô, dono da personagem).**

### Matriz de aderência às travas canônicas

| Trava canônica | Status no `index.html` | Diagnóstico sintético |
|---|---|---|
| Sem pescoço / cabeça desconectada | Parcial | Não cria cilindro de pescoço, mas o vão é exíguo (0.14), o cabo cruza o eixo do pescoço (z = 0.02) e a esfera `nape` fecha a leitura por trás |
| Cabeça pendurada pelo cabo único → coração → coluna → cauda luminosa | Divergente | Cabo único chega ao rabinho com mecha luminosa, mas sai deslocado, desvia +0.55·hr para a direita, fica exposto fora da nuca/peito e não acompanha o giro da cabeça |
| Asas (4, folha-vitral, na cintura, sem flores) | Parcial | 4 asas sem flores na cintura (0.10–0.30·tronco), mas enterradas na saia sino (z = -0.38 vs raio 0.68–0.86), nervuras laterais escuras e vitral fragmentado |
| Rosto liso, sem nariz, sem rubor | Aprovado | Sem nariz e sem rubor no código |
| Olhos facetados violeta/azul, sem heterocromia | Parcial | Paleta, facetas hexagonais e simetria corretas; formato anime amendoado, delineado gatinho, pálpebras/sobrancelhas pesadas e plano reto divergem |
| Exoesqueleto pequeno de placas simples (braços/pernas segmentados, tarsos pontudos) | Divergente | Tarsos pontudos inferiores existem, mas tronco, braços e coxas viraram vestido sino com mangas bufantes, cinto e pele humana nua |
| Cabeça redonda (sem orelhas de elfo) e expressão base calma | Divergente | Queixo pontudo anime, orelhas de elfo pontudas inventadas e boca aberta com língua já no preset CANON |
| Cabelo pixie de energia azul-violeta (sem bordas duras) | Divergente | Matiz correto, mas esferas + 306 cones sólidos com contorno escuro e 30 fios longos caídos |
| Duas antenas segmentadas com lampadinhas ciano (esq.) e rosa (dir.) | Parcial | Lados das cores corretos; inventa 10 plumas de folha e omite núcleo branco aceso |
| Coração de vitral rosa/vermelho no peito | Parcial | Presente, fixo e na paleta certa, mas sem facetas de vitral |
| Grimório-balanço Witchpedia (marrom, costura amarela, tela rosa-lilás, saquinho, stylus) | Divergente | Capa roxa medieval, páginas de pergaminho sem tela rosa-lilás, sem saquinho de sementes e pena de ave no lugar do stylus |
| Veredito 2D > 3D respeitado na UI | Aprovado | Cabeçalho, "Sobre este teste" e textos de veredito preservam a 2D como identidade |

### F1 — Corpo de "fada em vestido sino" no lugar do exoesqueleto insetoide
- Local: `index.html:229–230, 488–517, 863–878, 905–917, 929–934`
- Gravidade: Crítica
- Evidência: cânone e referências mostram corpo pequeno de exoesqueleto insetoide, placas simples azul profundo com gradientes bege/rosa/laranja, sem roupa humana, braços/pernas segmentados. Código constrói vestido sino (`LatheGeometry` até raio 0.86), 16 pétalas na barra (`hemPetal`), cinto dourado com gema (875–877), mangas bufantes com punho branco (909–912), braços superiores e coxas em pele humana lisa (`skin` 913, 931), joelheiras esféricas (932) e rótulos "vestido" (229–230).
- Correção mínima: substituir perfil de saia (`prof` 863) por tronco/quadril esguio de placas segmentadas (r ≤ 0.36), remover `hemPetal`, `belt`, `puff`, `puffTrim`, `kneeCap`, estender exoesqueleto a braços superiores e coxas (preservando tarsos 935–945) e renomear textos de "vestido" para "exoesqueleto".
- Status: aplicado na branch `correcao/f1-f4` (31/12/2026): perfil esguio r ≤ 0,36 com anéis de placa bege/rosa, sem pétalas de barra, cinto, manga bufante ou joelheira; braços/coxas em placa clara, antebraço/tarso segmentados; textos "vestido" renomeados para exoesqueleto. Aguardando olho do Phylippus/Poládiô, sem merge.

### F2 — Trajeto do cabo único viola "sem pescoço" e descola da cabeça animada
- Local: `index.html:858, 995–997, 1073–1075, 1195–1233, 1300`
- Gravidade: Crítica
- Evidência: `vaoCabeca = 0.14` (~8% da altura da cabeça) pequeno demais; `cablePts[2..5]` (1202–1205) desviam +0.55·hr e expõem cabo atrás da cabeça; `cablePts[7..9]` (1207–1209) cruzam o centro do vão (z = 0.02, recriando pescoço grosso) e saltam para fora do peito acima do coração (z = 0.48 vs raio do tronco 0.40); cabo preso em `upper` (1222) não acompanha `anim.head` (1300).
- Correção mínima: aumentar `vaoCabeca` (~0.24–0.28), arco superior centrado (x = 0 ou desvio mínimo), trecho descendente entrando por trás da gola/início do tronco sem atravessar o vão sob o queixo, trecho topo→coração embutido no peito (z ≤ 0.28) emergindo só no coração, e desacoplar/suavizar rotação de gancho no encaixe.
- Status: aplicado na branch `correcao/f1-f4` (31/12/2026): vão 0,14 → 0,26; arco centrado no plano sagital, descida recuada atrás do vão, entrada por trás do tronco, trecho ao coração embutido (z ≤ 0,27) com anéis internos omitidos; trecho da cabeça gira com fração do giro dela, trecho do tronco ancorado. Aguardando olho do Phylippus/Poládiô, sem merge.

### F3 — Orelhas pontudas de elfo inventadas
- Local: `index.html:1010–1014`
- Gravidade: Crítica
- Evidência: dois cones laterais de pele com interior rosa (`ear`, `inner`) em ±headR*0.99; cânone e referências não têm orelhas, cabeça redonda e lisa sob o pixie.
- Correção mínima: remover integralmente o bloco 1010–1014.
- Status: aplicado na branch `correcao/f1-f4` (31/12/2026): cones de orelha e interior rosa removidos integralmente. Aguardando olho do Phylippus/Poládiô, sem merge.

### F4 — Cabelo pixie de energia como massa sólida espetada
- Local: `index.html:617–631, 1065–1167`
- Gravidade: Crítica
- Evidência: cânone proíbe bordas duras e massa sólida espetada; `hairBase` (1069), `nape` (1073) e 306 mechas cônicas (1081) usam `MeshToonMaterial` opaco e contorno escuro (`lockOutline` 1145–1147); 30 tubos (1150–1166) caem até -1.72·headR, além do pixie curto.
- Correção mínima: remover `lockOutline` e contorno de `hairBase`/`nape`, migrar mechas externas para material translúcido com alpha suave nas pontas e cintilação bioluminescente, encurtar fios soltos (1153–1155) ao volume pixie.
- Status: aplicado na branch `correcao/f1-f4` (31/12/2026): sem `lockOutline` nem contorno em base/nuca; mechas, base e fios translúcidos com emissivo de energia; fios soltos encurtados ao volume pixie. Aguardando olho do Phylippus/Poládiô, sem merge.

### F5 — Grimório-balanço Witchpedia descaracterizado
- Local: `index.html:383–442, 770–814, 919–927`
- Gravidade: Alta
- Evidência: cânone define capa marrom com costura amarela, tela rosa-lilás com florais via stylus e saquinho de sementes; código gera capa/lombada roxas (0x3a1c4e/0x4a2566, 774, 804) sem costura, páginas pergaminho (#fdf6e0, 386) sem tela, sem saquinho, pena de ave medieval (`quill` 919–927).
- Correção mínima: capa marrom-couro com costura tracejada amarela, página/painel como tela emissiva rosa-lilás com florais luminosos, saquinho de sementes no lado esquerdo, stylus fino metálico com ponta luminosa no lugar da pena.
- Status: aplicado na branch `correcao/f5-f10` (31/12/2026): capa marrom-couro com costura tracejada amarela, tela rosa-lilás emissiva com florais luminosos, saquinho de sementes na tela esquerda, stylus metálico de ponta luminosa no lugar da pena. Aguardando olho do Phylippus/Poládiô, sem merge.

### F6 — Olhos facetados: cor fiel, formato anime e plano reto
- Local: `index.html:333–339, 371–378, 1019–1038`
- Gravidade: Alta
- Evidência: sem heterocromia e facetas violeta/azul corretas, mas `almond()` (333–339), traço `lineWidth=15` com gatinho (371–375), tubos `lid` (1026–1031) e `brow` (1032–1038) impõem olho anime maquiado; `PlaneGeometry` reto (1020) destaca do rosto na lateral.
- Correção mínima: máscara oval arredondada preenchendo a órbita, contorno fino sem gatinho, remover `lid`, suavizar/ocultar `brow` no CANON, calota esférica curvada aderente ao crânio.
- Status: aplicado na branch `correcao/f5-f10` (31/12/2026): máscara oval arredondada preenchendo a órbita, contorno fino sem gatinho, tubo de pálpebra removido, sobrancelha suave, calota curvada aderente ao crânio no lugar do plano reto. Aguardando olho do Phylippus/Poládiô, sem merge.

### F7 — Asas na cintura, mas raízes enterradas e nervuras sem neon
- Local: `index.html:466–485, 978, 985–991`
- Gravidade: Alta
- Evidência: altura da cintura correta (978), mas z = -0.38 fica 0.36–0.47 dentro do vestido sino (0.68–0.86); só nervura central recebe `neonCol`, secundárias usam `darkMetal` (990); `stainedTexture` (474–485) fragmenta o vitral contra "peças grandes e poucas".
- Correção mínima: com tronco ajustado (F1), pivot na superfície dorsal da cintura, `neonCol` ciano/rosa em todas as nervuras (988–991), menos divisões transversais, núcleo branco quente + halo no vitral.
- Status: aplicado na branch `correcao/f5-f10` (31/12/2026): raiz da asa na superfície dorsal da cintura (z −0,38 → −0,29), nervura central e secundárias em tubo neon ciano/rosa, vitral com uma só divisão transversal, núcleo branco quente reforçado e menos fragmentação. Aguardando olho do Phylippus/Poládiô, sem merge.

### F8 — Antenas com plumas inventadas e lampadinhas sem núcleo branco
- Local: `index.html:1168–1192`
- Gravidade: Alta
- Evidência: cores de lado corretas (ciano esquerda da imagem, rosa direita), mas laço `pl = 0..4` (1177–1182) fixa 5 folhas por antena, inexistentes no cânone; lampadinhas (1184–1186) sem núcleo interno branco quente.
- Correção mínima: remover laço `plume` (1177–1182), segmentação discreta na haste fina, esfera interna branca emissiva (`bulbR*0.45`, 0xffffff) em cada lampadinha translúcida.
- Status: aplicado na branch `correcao/f5-f10` (31/12/2026): plumas removidas, haste fina segmentada mantida, núcleo interno branco quente (0,45 do raio) dentro de cada lampadinha translúcida. Aguardando olho do Phylippus/Poládiô, sem merge.

### F9 — Queixo afunilado anime e boca aberta com língua no CANON
- Local: `index.html:212, 998–1008, 1051–1056`
- Gravidade: Média
- Evidência: `skullGeo` afunila queixo (`f = 1 - 0.30*pow(-t,1.6)`, 1003) contra "cabeça redonda"; CANON com `sorriso = 62` (212) dispara `smileT > 0.45` (1051), boca aberta com língua contra "boca pequena, expressão base calma".
- Correção mínima: afunilamento quase esférico (0.30 → 0.08); abertura de boca só em expressões extremas (`smileT > 0.80` ou `lingua > 3`), CANON com boca pequena fechada.
- Status: aplicado na branch `correcao/f5-f10` (31/12/2026): afunilamento do queixo 0,30 → 0,08 (cabeça redonda), boca menor, abertura só com sorriso > 0,80 e CANON com sorriso 38 de boca pequena fechada. Aguardando olho do Phylippus/Poládiô, sem merge.

### F10 — Coração de vitral sem facetas
- Local: `index.html:889–902`
- Gravidade: Média
- Evidência: `heartOuter`/`heartInner` são extrusões lisas de cor sólida (0xc2185b/0xff7ab0), sem lapidação/facetas rosa-vermelho da folha de vistas.
- Correção mínima: textura procedural de vitral facetado rosa-rubi com brilho central branco quente e linhas finas, ou geometria facetada (`flatShading: true`).
- Status: aplicado na branch `correcao/f5-f10` (31/12/2026): extrusões com `flatShading` e menos segmentos, gemas octaédricas facetadas rosa-rubi sobre a face e núcleo branco quente central. Aguardando olho do Phylippus/Poládiô, sem merge.

### F11 — Ruído visual elevado em cipós e cenário
- Local: `index.html:720–766, 836–854`
- Gravidade: Baixa
- Evidência: 12 flores neon, 6 cachos de glicínias, 40 ticks + 14 estrelas no halo, 420 estrelas, 26 bokeh, lua e 34 vagalumes competindo com a silhueta, contra "linhas limpas, contraste alto, pouco ruído visual".
- Correção mínima: cipós trançados limpos com folhas discretas, remover cachos pesados de glicínias, reduzir ruído de fundo no CANON.
- Status: pendente.

### F12 — `alt` da referência e "Sobre este teste" incompletos
- Local: `index.html:110, 164–174`
- Gravidade: Baixa
- Evidência: `alt` (110) e resumo de travas (172–173) omitem ausência de pescoço, cabeça pendurada pelo cabo pelo coração, rosto sem nariz e sem heterocromia/rubor; 164 cita o pacote do Dizenzo sem distinguir método de estilo.
- Correção mínima: atualizar `alt` e lista de travas por `DESCRICAO-CANONICA-GINGA.md`, explicitando que do Dizenzo importa-se o método paramétrico e a inspiração estética chibi 3D é escolha do Phylippus, sem virar cânone da personagem.
- Status: pendente.

## Checkpoint 6 — Segurança, privacidade e licenças

### Verificações aprovadas

- Zero tráfego externo e zero telemetria: nenhuma chamada `fetch`, `XMLHttpRequest`, `WebSocket`, CDN, fonte remota ou script de terceiros; `index.html` opera 100% offline.
- Superfície de execução limpa: sem `eval`, `new Function`, `document.write`, `postMessage`, leitura de query string/hash, `localStorage`, cookies ou APIs de hardware sensíveis. `navigator.clipboard.writeText` (`index.html:1519`) só mediante clique explícito.
- Privacidade: nenhum e-mail, token, caminho local ou dado pessoal exposto em `index.html`; apenas nomes de contexto já declarados no repositório público (Ginga, Kura, Poládiô, Talaroa, Andrew Dizenzo).
- Andrew Dizenzo (`anime-pilot`): nenhuma imagem de `prompt/` copiada; apenas links oficiais em `REFERENCIAS.md:51–55` e crédito de método em `index.html:169`.

### S1 — Omissão do aviso de copyright e licença MIT do Three.js (r186) e addons
- Local: `index.html:181` (e 271, 283, 300–306) vs `ESPECIFICACAO.md:37`
- Gravidade: Média
- Evidência: o bundle da linha 181 empacota Three.js r186 e addons (OrbitControls, RoomEnvironment, EffectComposer, RenderPass, UnrealBloomPass, OutputPass) sem cabeçalho de copyright/licença MIT; o repositório não tem `THIRD-PARTY-NOTICES.md` nem cópia da MIT, requisito formal da licença para redistribuição.
- Correção mínima: preservar comentário de licença no topo do `<script>` da biblioteca e incluir texto integral da MIT em `THIRD-PARTY-NOTICES.md` na raiz.
- Status: pendente.

### S2 — Bundle Base64 opaco sem rastreabilidade de build e incompatível com CSP restrita
- Local: `index.html:181`
- Gravidade: Média
- Evidência: ~1,15 MB de JS em `data:application/javascript;base64,...` sem manifesto de origem, lista de módulos, hash SHA-256 ou script reproduzível; código via `data:` em `<script src>` obriga liberar `data:` em `script-src` e costuma ser bloqueado por políticas rígidas.
- Correção mínima: embutir bundle em `<script>` inline sem Base64 (cortando também o overhead de ~33% de A8) e documentar no `README.md` versão exata, addons e hash SHA-256.
- Status: pendente.

### S3 — Ausência de CSP defensiva e montagem da UI via `innerHTML`
- Local: `index.html:4–7, 1394, 1398–1402, 1437`
- Gravidade: Baixa
- Evidência: sem `<meta http-equiv="Content-Security-Policy">`; `buildUI` e `buildPresets` concatenam strings em `innerHTML`. Hoje sem DOM-XSS explorável (dados estáticos), mas importação futura de JSON/preset externo abriria vetor.
- Correção mínima: adicionar CSP defensiva após remover o `data:` da linha 181 e trocar `innerHTML` por `createElement` + `textContent`.
- Status: pendente.

### S4 — Licença autoral e direitos das ilustrações não declarados; metadados não verificados
- Local: `README.md`, `index.html:110`, `referencias/`
- Gravidade: Baixa
- Evidência: licença do `anime-pilot` delimitada, mas sem licença do próprio código nem reserva expressa dos direitos das ilustrações oficiais da Ginga (`referencias/` e JPEG embutido em `index.html:110`); sem garantia documental de remoção de EXIF/IPTC/XMP.
- Correção mínima: adicionar `LICENSE` ou seção no `README.md` separando licença do código e reserva das ilustrações; rodar strip de metadados nas imagens antes de republicar.
- Status: pendente.

## Panorama consolidado da auditoria

| Checkpoint | Crítica | Alta | Média | Baixa | Foco principal |
|---|---:|---:|---:|---:|---|
| 1. Mapa e código limpo | 0 | 1 | 7 | 12 | `build()` de 601 linhas, código morto, docs divergentes, Base64 |
| 2. Corretude | 0 | 3 | 6 | 3 | Race no PNG, `lampadaBrilho` inoperante, vazamento PMREM/`skinShade`, extremos |
| 3. Desempenho mobile | 0 | 3 | 4 | 2 | ~605 draw calls, shadow map 15 FPS parado, 6 canvases por slider |
| 4. UX / acessibilidade mobile | 0 | 3 | 4 | 2 | Sem zoom toque único, estouro da `.barra`, `.doca` em paisagem estreita |
| 5. Fidelidade à Ginga | 4 | 4 | 2 | 2 | Vestido vs exoesqueleto, trajeto do cabo, orelhas de elfo, cabelo sólido, Witchpedia |
| 6. Segurança, privacidade, licenças | 0 | 0 | 2 | 2 | Aviso MIT ausente, Base64 opaco, CSP/`innerHTML`, licença autoral |
| **Total** | **4** | **14** | **25** | **23** | **66 achados verificáveis** (sobreposição intencional A7/F12 e A11/C3) |

## Ordem de ataque recomendada

1. **Identidade primeiro (F1–F10):** remover orelhas de elfo (F3), trocar vestido/pele por exoesqueleto segmentado (F1), refazer trajeto do cabo único sem pescoço (F2), tirar contorno duro/espetado do pixie (F4); depois Witchpedia (F5), olhos ovais curvados (F6), asas/antenas/coração (F7–F10).
2. **Estabilidade e bugs reais (C1–C5, C7–C9):** race do PNG (C1), ligar `lampadaBrilho` (C2), fechar vazamentos `ensureEnv()`/`skinShade` (C3), travar loop de erro (C4), blindar contexto WebGL (C5).
3. **Alívio imediato no celular (P1–P5, U1–U3):** instanciar folhas/flores/anéis/halo (P1), parar shadow map com cena estática (P2), cachear texturas e mover 4 sliders para atualização sem `build()` (P3), botões de zoom (U1), destravar layout estreito/paisagem (U2–U3).
4. **Higiene estrutural e conformidade (A10, A14–A16, S1–S4):** fatiar `build()` em funções pequenas em IIFE, embutir Three.js sem Base64 mantendo aviso MIT, sincronizar `README.md`/`ESPECIFICACAO.md` (incluindo grafia Poládiô), fechar CSP/`innerHTML`.

## Limitações honestas do escopo auditado

- Sem execução em aparelho real: tempos de `build()` (~80–250 ms), VRAM (~30–50 MB), FPS, gestos, `toBlob` em Safari iOS/Chrome Android e VoiceOver/TalkBack são análise estática e estimativas.
- Código minificado do Three.js (`index.html:181`) ignorado por regra da auditoria; auditadas apenas fronteira de uso, tamanho e licença.
- Duas referências não enviadas avulsas: `referencias/ginga-2d-oficial.jpg` (JPEG embutido em Base64 em `index.html:110`, não renderizado como imagem) e `referencias/ginga-folha-de-vistas-cabeca-pendurada.jpg` (aferida pela descrição canônica).
- Sem varredura binária completa de EXIF/IPTC/XMP nas imagens nem no payload de `index.html:110`.
- Árvore de fontes modular original e `PROMPT-AUDITORIA.md` fora do pacote enviado.
- Veredito estético final não provado por checklist: palavra visual final do Phylippus e da Ginga/Poládiô, item a item.
