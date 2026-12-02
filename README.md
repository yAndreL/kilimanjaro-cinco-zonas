# Kilimanjaro, cinco zonas

Página única sobre o Kilimanjaro, organizada pelas cinco zonas climáticas da subida. Usa quatro efeitos:

- **Liquid cursor reveal:** o cursor vira uma mancha líquida que mostra a imagem de satélite de 1993 do cume, com mais gelo, por baixo da de 2000.
- **Clip-path reveal:** a foto real de cada zona entra por um recorte que sobe conforme você rola.
- **Object click momentum:** pedras vulcânicas com física; o cursor empurra e o clique arremessa.
- **Agentic build:** os cursores do guia, do carregador e do cozinheiro montam os cards das rotas conforme você rola.

Feito com Three.js (r128), canvas 2D e GSAP 3.12.5 + ScrollTrigger, carregados por CDN. As fotos são do Wikimedia Commons, com licença livre; os créditos estão no rodapé da página.

Para rodar: sirva a pasta com um servidor local (por exemplo `npx serve .`) e abra no navegador.
