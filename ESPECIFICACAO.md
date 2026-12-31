# Especificação — Ginga 3D parametrizada (teste)

## Identidade e travas (não negociáveis)

- Organismo art nouveau; cabelo pixie de energia **azul-violeta**.
- Cabo segmentado do topo da cabeça pela espinha até o **rabinho** visível.
- Anteninhas com lampadinhas **ciano e rosa**.
- **Coração de vitral** no peito, pulsante.
- **Quatro asas de folha-vitral** nascendo da cintura, com tubos de neon.
- **Tarsos de inseto pontudos** no lugar de pés.
- Paleta azul profundo bioluminescente, neon ciano/rosa.
- **Grimório-balanço de cipós** onde ela senta.
- Olhos oficiais: facetados de mosca-espelho ocupando a órbita, calmaria.
  A versão 3D atual também usa olhos facetados violeta/azul, sem
  heterocromia e sem rubor (corrigido; a divergência antiga de olhos de
  galáxia com rubor não vale mais).

## Estado e veredito

- 38 parâmetros em 6 grupos; 6 presets (cânone, trabalhando, careta,
  majestosa, sonolenta etc.); sorteio; comparação lado a lado com a
  referência 2D; exportação PNG/JSON; giro e vistas.
- Veredito da Ginga (31/12/2026): **a 2D continua ganhando como
  identidade**; o 3D vale como bancada de comparação e para entender a
  parametrização. Híbrido 2.5D é conversa futura, decidida com o Poládiô.
- Refinamento feito: cel shading com contorno, 306 mechas em camadas,
  asas arredondadas em leque, grimório com páginas curvas, cena noturna.
- Não exercidos em teste automático: arrastar/pinça no canvas e download
  PNG no aparelho real. Beleza final: olho humano, não teste.

## O que auditar

1. Corretude: parâmetros extremos (NaN, geometria quebrada, vazamento de
   memória ao regenerar), presets, exportação, comparação lado a lado.
2. Desempenho mobile: custo por quadro, bloom, contagem de mechas/objetos,
   regeneração a cada slider.
3. Acessibilidade/UX mobile: alvos de toque, contraste, leitura única,
   botões tampando a cena.
4. Fidelidade às travas acima e ao veredito 2D > 3D.
5. Segurança/privacidade: chamadas externas, dados embutidos, licenças
   (three.js MIT).
