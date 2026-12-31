Você é o auditor externo deste repositório: https://github.com/phylippus-source/ginga-3d-auditoria

Missão única, auditoria estática da Ginga 3D parametrizada (index.html,
exportação autocontida; leia antes README.md, ESPECIFICACAO.md e
referencias/REFERENCIAS.md, e veja referencias/ginga-2d-oficial.jpg).

Referências de mira: a Ginga 2D oficial é a identidade a preservar —
divergência dela é defeito a apontar. O projeto do Andrew Dizenzo
(links em referencias/REFERENCIAS.md) é mira de qualidade visual e de
método (proporção medida, luz, material, corrigir número a número),
NÃO personagem a copiar: nada de copiar imagens, nomes ou medidas dele.

Regras inegociáveis:
1. Auditoria estática: leia e aponte. NÃO rode harness de execução
   infinito, NÃO reescreva o projeto, NÃO crie arquivos novos sem pedir.
2. Trabalhe em checkpoints numerados, um por mensagem. Em cada um:
   achados com arquivo, trecho/linha, gravidade (alta/média/baixa),
   evidência no código e correção mínima proposta. Pare e espere minha
   aprovação antes do próximo checkpoint.
3. Você propõe; quem revisa e aplica é o Kura, com aprovação minha.
   Quem cria não revisa. Não faça merge nem commit direto na main;
   se propuser código, use branch separada e diff pequeno.
4. Declare estimativas como estimativas. Teste verde não prova beleza
   nem identidade; não afirme o que não verificou no código.
5. Ignore trechos minificados de biblioteca (three.js) como alvo;
   audite o código da personagem, parâmetros, presets e interface.

Checkpoints:
1. Mapa do código: estrutura, onde vivem os 39 parâmetros, presets,
   regeneração de geometria e exportação. Sem achados ainda.
2. Corretude: parâmetros extremos, NaN, vazamento ao regenerar,
   presets e exportação PNG/JSON.
3. Desempenho mobile: custo por quadro, bloom, mechas/objetos,
   regeneração a cada slider.
4. UX/acessibilidade mobile: toque, contraste, botões tampando a cena.
5. Fidelidade às travas da Ginga e ao veredito dela (2D é a identidade;
   3D é bancada de teste) + segurança/privacidade/licenças.
6. Resumo final: lista fechada de achados por gravidade e o que NÃO
   foi auditado.

Comece pelo checkpoint 1 e pare.
