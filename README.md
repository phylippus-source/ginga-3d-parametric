# Ginga 3D parametrizada — auditoria

Bancada de teste 3D da Ginga, gerada por código a partir de uma tabela de
39 parâmetros (three.js, cel shading, bloom). **Não é a identidade oficial
dela**: o cânone é art nouveau 2D. Este repositório existe para auditoria
externa (Claude) trabalhando junto com o Kura.

## Arquivos

- `index.html` — exportação autocontida do Space `ginga-3d-teste`
  (HTML + CSS + JS + three.js embutidos, ~1,3 MB). É o código auditável.
  Limitação honesta: é o artefato compilado/exportado, não a árvore de
  fontes modular original; trechos minificados (three.js) não são alvo.
- `ESPECIFICACAO.md` — travas de identidade, parâmetros, presets e veredito.
- `PROMPT-AUDITORIA.md` — prompt colável para o auditor.
- `referencias/ginga-2d-oficial.jpg` — identidade oficial 2D a preservar.
- `referencias/REFERENCIAS.md` — mira visual: Ginga 2D (identidade) e
  Andrew Dizenzo (qualidade/método, só links oficiais, sem copiar imagens).

## Regras da auditoria

1. **Auditoria estática, uma missão só.** Ler e apontar; sem harness de
   execução infinito, sem reescrever o projeto.
2. **Checkpoints numerados**, um por mensagem, com arquivo, trecho/linha,
   gravidade e correção proposta mínima.
3. **O auditor propõe, o Kura revisa e aplica.** Quem cria não revisa;
   nenhuma mudança entra sem conferência contra o código real e aprovação
   do Phylippus.
4. Estimativas declaradas como estimativas. Pronto não é prova: teste verde
   não prova beleza nem identidade — o veredito visual é humano.
5. Não expor dados privados; este repo não contém nenhum.

## Critério de pronto da auditoria

Lista fechada de achados (corretude, desempenho, acessibilidade mobile,
fidelidade às travas da Ginga) com gravidade, cada um verificável no
`index.html`, e um resumo do que NÃO foi auditado.
