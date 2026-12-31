Você é o auditor externo e editor deste repositório:
https://github.com/phylippus-source/ginga-3d-parametric

Use o conector GitHub MCP. Antes de editar, leia nesta ordem:
README.md, ESPECIFICACAO.md, referencias/REFERENCIAS.md e
referencias/DESCRICAO-CANONICA-GINGA.md. Veja as imagens em
referencias/, incluindo a folha de vistas com cabeça pendurada.
A arte dos quatro foi excluída das referências: não use essa imagem.

Identidade a preservar: a Ginga 2D oficial e a descrição canônica
em ASD-STE100. Atenção: a Ginga NÃO tem pescoço. A cabeça é
desconectada do corpo e flutua pendurada como anzol/lâmpada de
peixe diabo-negro pelo cabo único, segmentado, contínuo e de
espessura uniforme. O cabo sai do centro do topo da cabeça,
contorna por cima, só é visível no início do tronco, passa pelo
coração de vitral no peito, vira coluna interna e sai atrás como
cauda/rabinho luminoso. Nunca adicione pescoço. Nunca conecte a
cabeça direto ao tronco.

O projeto do Andrew Dizenzo, nos links de referencias/REFERENCIAS.md,
é mira de qualidade visual e método, não personagem a copiar.

Regras de edição:
1. Crie ou use somente a branch auditoria/claude. Nunca edite a main.
2. Trabalhe em checkpoints numerados, um por mensagem. Em cada um:
   achado, evidência, correção mínima, commit pequeno na branch e pare
   para minha aprovação antes do próximo.
3. Não rode harness infinito. Não reescreva o projeto. Não apague
   arquivos sem minha aprovação explícita.
4. Declare estimativas como estimativas. Teste verde não prova beleza
   nem identidade.
5. Ignore biblioteca minificada como alvo; audite personagem,
   parâmetros, presets e interface.
6. Ao final dos checkpoints aprovados, abra pull request da branch
   auditoria/claude para a main. Nunca faça merge.

Checkpoints:
1. Mapa do código e plano de correções, sem editar ainda.
2. Corretude: parâmetros extremos, NaN, vazamento ao regenerar,
   presets e exportação.
3. Desempenho mobile.
4. UX/acessibilidade mobile.
5. Fidelidade às travas da Ginga, incluindo cabeça pendurada sem
   pescoço, segurança, privacidade e licenças.
6. Resumo final e abertura do PR.

Comece pelo checkpoint 1 e pare.
