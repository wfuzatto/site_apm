# Site APM — prévia técnica

## Testar
Baixe a branch main, extraia o ZIP e publique o conteúdo da pasta site_apm-main em um diretório da hospedagem HTTP/HTTPS (por exemplo public_html/apm). Abra index.html pelo endereço HTTP. Não abrir via file://, pois o catálogo usa fetch. Não exige Node.js, Docker ou build. Three.js 0.170.0 é carregado via CDN; conexão externa e WebGL são necessários para a cena.

## Estado
Catálogo inicial de 29 produtos em cinco marcas, navegação por rolagem, toque e teclado, filtros, modais, geometrias paramétricas provisórias, materiais físicos e retorno por quaternion de 1000 ms. Não representa embalagens oficiais. Nenhum modelo externo foi incorporado ou validado. Sem testes executados em navegador nesta entrega.

## Ativos pendentes
Obter arquivos oficiais de logos, rótulos planos UV (frente e verso), fotografias de produtos e frutas recortadas, medidas e modelos GLB de PET 310/510 ml, Premium 310 ml, 1,5/2 L, Frutix e Fórmula X 300/450 ml, P4 Lemon 500 ml, copos 200/300 ml e galões 5/10/20 L. Candidatos anteriormente identificados: https://mint.gg/free-3d-models/plastic-water-bottle e modelos PET da biblioteca Innerscene; validar geometria, licença e qualidade antes de incorporar. O código atual não utiliza esses candidatos.

Conteúdo institucional completo, formulário comercial com backend, fotos, condensação, integração GLTFLoader e validação visual/mobile são pendências. Não publicar como versão final do cliente. O contato direciona ao site oficial, sem simular envio.
