# Ginga 2.5D — status

- Artefato: `ginga-25d.html` (branch `correcao/ginga-25d`, sem merge; o teste 3D em `index.html` fica intacto).
- Estratégia: camadas texturizadas recortadas da arte oficial (`referencias/ginga-balanco-grimorio-witchpedia.jpg`) com shader único (chroma-key do fundo branco, matiz/equilíbrio seletivos, emissão HDR para o bloom), câmera em cone yaw ±0,36 rad / pitch ±0,22 rad / zoom 0,75–1,85, paralaxe por profundidade estilo Live2D.
- Nenhum slider reconstrói a cena: todos atuam em scale/rotation/uniforms.
- Correções da auditoria incorporadas: exportação PNG com trava e restauração no callback do `toBlob`, pausa em `visibilitychange`, zoom por toque único (botões + pinça), sem `preserveDrawingBuffer`, sem Base64, sem `innerHTML`, aviso MIT do Three.js r186 no cabeçalho.
- Limites honestos: os recortes são aproximações por região da arte (sem atlas WebP com alpha nem inpainting atrás das partes móveis ainda); o vão sem pescoço e o cabo único vêm da própria arte, sem ribbon recalculado; veredito estético é o olho do Phylippus/Poládiô no celular, lado a lado com a 2D.
- Correção 2027-01-01 (print do Phylippus: Ginga repetida em cada retângulo): causa era o ShaderMaterial ignorar `texture.repeat/offset`; recorte agora vai no uniform `uUvRect`. Camada-base única com a arte inteira (sem chroma-key) + camadas de brilho aditivas só com a parte emissiva (coração, lampadinhas, asas, tela), sem bordas de retângulo. Palco na proporção real da imagem. Sem screenshot headless nesta rodada; conferir no celular.
