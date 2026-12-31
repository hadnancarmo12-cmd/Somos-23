# Somos 23 — referências de arte

Pesquisa em 30/12/2026 (horário de Brasília, UTC-3) no GitHub e na web pública. Nenhum repositório foi clonado e nenhum asset foi copiado. Cada item é só referência: nome, URL, o que oferece, licença quando declarada, e se dá para reutilizar.

Contexto: jogo isométrico de terror psicológico, próximo de *Enigma do Medo*, no Sanatório Santa Luzia em outubro de 1998, com lanterna como luz principal. A direção de arte final ainda está em aberto.

Critério de “reutilizável”: a página abriu ou o trecho oficial da página foi lido, o material existe, e há permissão clara de uso em jogo (CC0, CC-BY, ou termos do autor que permitem uso comercial no jogo). Sem licença declarada na página, ou com licença só dentro do download, o item fica como estudo. Jogos comerciais entram só como referência de estilo.

## O que travou

O leitor de páginas (`WebFetch`) estourou o tempo em páginas do itch.io. A causa foi timeout, não bloqueio HTTP nem página inexistente. URLs:

- https://souldesignstudio.itch.io/warden-isometric-sanatorium-tileset — timeout no `WebFetch` (duas vezes). Depois a mesma URL respondeu HTTP 200 por outro cliente; o texto da licença abaixo vem dessa leitura e do trecho de busca. Não houve nova tentativa pelo `WebFetch`.
- https://thirdangle.itch.io/hospital-starter — timeout no `WebFetch`.
- https://cozyric.itch.io/pixel-iso-rooms-32x32-isometric-interiors-340-pixel-art-assets — timeout no `WebFetch`.
- https://pixlog.itch.io/dread-rooms — timeout no `WebFetch`.
- https://aiadev.itch.io/top-down-horror-assets — timeout no `WebFetch`.

Essas páginas do itch.io não foram pedidas de novo ao `WebFetch`. O restante da pesquisa usou GitHub, trechos de busca e páginas que responderam.

A busca no GitHub por `isometric horror sprites` devolveu zero repositórios. A busca por tileset isométrico de hospital, asilo ou horror devolveu sobretudo geradores de tiles, sem um kit de sanatório pronto.

---

## 1. Estilo: isometria, breu e lanterna

**Enigma do Medo (Steam)**  
URL: https://store.steampowered.com/app/1507580?l=brazilian  
O que oferece: a página oficial descreve investigação em pixel art e 3D, com iluminação dinâmica. É a referência de câmera, leitura e mistura de sprite com cenário.  
Licença: jogo comercial. Todos os direitos reservados.  
Reutilizável: não. Só estudo de estilo.

**Carolina Sá — Enigma of Fear, Art Direction**  
URL: https://carolinasa.artstation.com/projects/nEgyk4  
O que oferece: a direção de arte mistura sprites em pixel art com modelagem 3D, câmera isométrica, horror atmosférico e um traço um pouco cartoon. Cita Little Nightmares, Alice: Madness Returns e 2Dark.  
Licença: “All rights reserved”.  
Reutilizável: não.

**Catarse — Ordem Paranormal: Enigma do Medo**  
URL: https://www.catarse.com.br/ordem  
O que oferece: o texto da campanha fala em ambientes em pixel art e 3D desenhados à mão, pixel a pixel.  
Licença: material da campanha, sem licença de reuso de arte.  
Reutilizável: não.

**2Dark (Steam)**  
URL: https://store.steampowered.com/app/435100/2Dark/  
Página do estúdio: https://www.gloomywood.org/2dark/  
O que oferece: survival horror em vista de cima, com pixel e voxel. O estúdio descreve cenários em pixel art iluminados por tocha, com normal map 2D. A página da Steam cita baterias de lanterna como recurso limitado.  
Licença: jogo comercial.  
Reutilizável: não. É a referência mais próxima de lanterna em cenário escuro visto de cima.

**Little Nightmares (Steam)**  
URL: https://store.steampowered.com/app/424840/Little_Nightmares/  
O que oferece: a protagonista começa só com um isqueiro de latão. A câmera é lateral, não isométrica. Serve para paleta escura, luz pequena e silhueta legível. A direção de *Enigma do Medo* cita este jogo.  
Licença: jogo comercial, com EULA de terceiros.  
Reutilizável: não.

**STASIS (Steam)**  
URL: https://store.steampowered.com/app/380150/STASIS/  
O que oferece: terror em perspectiva isométrica, com cenários 2D detalhados. O trecho da página da Steam fala em gráficos isométricos 2D altamente detalhados. A leitura direta da página da Steam voltou quase vazia; o conteúdo acima veio do trecho de busca da mesma URL.  
Licença: jogo comercial.  
Reutilizável: não. Útil para composição isométrica de interior abandonado, não para sprite de personagem.

**Fear & Hunger (Steam)**  
URL: https://store.steampowered.com/app/1002300/Fear_Hunger/  
O que oferece: a página descreve pixel art misturado com pintura digital e atmosfera opressiva. O tom é bem mais gore do que o roteiro de Somos 23.  
Licença: jogo comercial.  
Reutilizável: não.

---

## 2. Sanatório e hospital

**WARDEN — tileset isométrico de sanatório (SoulDesignStudio)**  
URL: https://souldesignstudio.itch.io/warden-isometric-sanatorium-tileset  
O que oferece: o trecho da página descreve um sanatório abandonado de dois andares: enfermarias, cirurgia, necrotério, celas, escada, fachada de tijolo, torre e cemitério. Projeção 2:1, PNG transparente, luz fixa. A leitura posterior da página mostrou o título “Isometric Hospital Tileset, Modular Game-Ready 2D Sprites (WARDEN)” e preço a partir de 6,99 € na promoção vista.  
Licença: uso pessoal e comercial, sem crédito obrigatório. Revenda ou redistribuição dos sprites como asset não é permitida.  
Reutilizável: sim, dentro de um jogo, depois da compra. Não serve para republicar o pack.

**ThirdAngle — Isometric Hospital Starter**  
URL: https://thirdangle.itch.io/hospital-starter  
O que oferece: amostra gratuita de enfermaria isométrica 2:1, PNG 64×64, com maca, suporte de soro, cadeira de rodas e peças de sala. A página diz que a arte é gerada por IA e depois limpa.  
Licença: uso em jogos comerciais e não comerciais, modificação livre. Crédito “ThirdAngle” apreciado. Proibido revender ou redistribuir os sprites, inclusive como dado de treino.  
Reutilizável: sim, para protótipo de ala hospitalar. O visual é de hospital moderno, não de sanatório de 1998, e a origem em IA precisa entrar na decisão de arte.

**CozyRic — Pixel Iso Rooms 32x32**  
URL: https://cozyric.itch.io/pixel-iso-rooms-32x32-isometric-interiors-340-pixel-art-assets  
O que oferece: interiores isométricos em pixel art, grade 32×32, com sala de hospital: maca, soro, monitor, cadeira de rodas, parede e piso de hospital. Pack pago; a página vista pedia a partir de 4,54 USD.  
Licença: CC0, uso comercial, sem crédito obrigatório.  
Reutilizável: sim, depois da compra. Estilo cozy, longe do breu de *Enigma do Medo*.

**Mental Hospital Voxel Tileset (davididev)**  
URL: https://opengameart.org/content/mental-hospital-voxel-tileset  
O que oferece: tileset de hospital psiquiátrico em voxel, feito para um jogo de terror.  
Licença: CC-BY 3.0. Crédito pedido: davididev.com.  
Reutilizável: sim, com atribuição. É voxel, não pintura à mão.

**Sprite City Series 1 “Hospital” (Chasersgaming)**  
URL: https://opengameart.org/content/sprite-city-series-1-hospital  
O que oferece: sprite isométrico de hospital, com ambulância, helicóptero e padioleiros.  
Licença: CC0.  
Reutilizável: sim. Serve para o exterior da cidade, não para o interior do sanatório.

**Isometric city (JanaChumi)**  
URL: https://opengameart.org/content/isometric-city-0  
O que oferece: pack isométrico simples com um prédio de hospital, além de rua, árvores, escola e casas.  
Licença: CC0.  
Reutilizável: sim, como bloco de cidade. Não é interior.

**Morgue (science) (Chasersgaming)**  
URL: https://opengameart.org/content/morgue-science  
O que oferece: tilesheet de necrotério. O autor descreve a vista como ortométrica, não isométrica.  
Licença: CC0.  
Reutilizável: sim, como prop de estudo. Não monta o sanatório.

**Dread Rooms #1 — Abandoned Hospital (PixLog)**  
URL: https://pixlog.itch.io/dread-rooms  
Amostra: https://pixlog.itch.io/dread-rooms-free-version  
O que oferece: hospital abandonado em pixel art top-down, grade 16×16, peças limpas, deterioradas e de terror. Há versão gratuita de amostra. A página declara assistência de IA.  
Licença: a página diz que a licença completa está em LICENSE.txt dentro do download. O texto não foi lido, porque o download não foi feito.  
Reutilizável: ainda não confirmado. Vista de cima, não isométrica.

**Top-Down Horror Assets (AIA)**  
URL: https://aiadev.itch.io/top-down-horror-assets  
O que oferece: spritesheet top-down de hospital pós-apocalíptico.  
Licença: a página permite uso em projetos próprios, exceto venda direta dos assets. Crédito não é obrigatório.  
Reutilizável: sim, para estudo de prop hospitalar. Não é isométrico.

**Ward Zero — mapa isométrico de hospital (kuscuk123)**  
URL: https://kuscuk123.itch.io/ward-zero-isometric-zombie-map  
O que oferece: mapa isométrico pronto de um distrito morto em volta de um hospital de três andares, em PNG grandes, com dia, noite e névoa. A edição gratuita não traz sprites separados.  
Licença: uso em jogos gratuitos e comerciais, sem crédito. Proibido revender ou redistribuir os arquivos.  
Reutilizável: sim, como imagem de mapa. Não é kit modular.

**Abandoned Hospital Administration Building (Crew Froebel, Sketchfab)**  
URL: https://sketchfab.com/3d-models/abandoned-hospital-administration-building-0379b63c4a8e4f07901f9b59921940fc  
O que oferece: fotogrametria de prédio administrativo de hospital abandonado, cerca de 241 mil triângulos.  
Licença: CC Attribution.  
Reutilizável: sim, com atribuição, como referência 3D de fachada. Pesado para o jogo final.

**Regional Treatment Center — West Wing (Lakes Area 360, Sketchfab)**  
URL: https://sketchfab.com/3d-models/regional-treatment-center-west-wing-22bb32aa4c33414ebca2fc333a6b4afc  
O que oferece: cerca de um oitavo do Fergus Falls Regional Treatment Center, antigo hospital estadual. Cerca de 3,5 milhões de triângulos.  
Licença: CC Attribution.  
Reutilizável: sim, com atribuição, só como referência de volume e fachada. Pesado demais para uso direto.

**Abandoned Hospital Environment — Game Art (valen.lencinanolte, Sketchfab)**  
URL: https://sketchfab.com/3d-models/abandoned-hospital-enviroment-game-art-69ad21b2678a439794cca1fe66d94c8b  
O que oferece: ambiente de hospital abandonado em escala de game art, cerca de 25 mil triângulos. A página não descreve o conteúdo.  
Licença: CC Attribution.  
Reutilizável: sim, com atribuição, depois de inspecionar o modelo. A página não diz se o interior está completo.

**Abandoned Psychiatric Center Building (Crew Froebel, Sketchfab)**  
URL: https://sketchfab.com/3d-models/abandoned-psychiatric-center-building-0824555c9d57414cbb84baaf40ce5413  
O que oferece: fotogrametria do Kings Park Psychiatric Center.  
Licença: CC Attribution-NonCommercial.  
Reutilizável: não, para um jogo que possa ser comercial. Serve só como referência visual.

**Quaternius — Simple Buildings Pack**  
URL: https://quaternius.com/packs/simplebuildings.html  
O que oferece: dez prédios low-poly, incluindo um hospital. FBX, OBJ e Blend.  
Licença: CC0.  
Reutilizável: sim, para silhueta externa. Não é interior de sanatório.

**Poly Haven — Hospital Room HDRI**  
URL: https://polyhaven.com/a/hospital_room  
O que oferece: HDRI de quarto de hospital, autor Oliksiy Yakovlyev.  
Licença: CC0. A licença geral do site está em https://polyhaven.com/license.  
Reutilizável: sim, para luz de referência em Blender. Não é sprite.

**Poly Haven — Children's Hospital HDRI**  
URL: https://polyhaven.com/a/childrens_hospital  
O que oferece: HDRI de hospital infantil.  
Licença: CC0.  
Reutilizável: sim, como luz de referência. O clima é clínico e claro, não o do sanatório fechado.

**Poly Haven — Plastered Wall 05**  
URL: https://polyhaven.com/a/plastered_wall_05  
O que oferece: textura de parede rebocada.  
Licença: CC0.  
Reutilizável: sim, para parede de corredor.

**ambientCG — Tiles 107**  
URL: https://ambientcg.com/view?id=Tiles107  
Licença geral: https://docs.ambientcg.com/license/  
O que oferece: azulejo branco, cerca de 1 m × 1 m, com mapas PBR.  
Licença: CC0.  
Reutilizável: sim, para piso e parede de enfermaria. Precisa de sujeira e cor para ler como 1998.

---

## 3. Personagens em sprite e pintura

**Isometric Hero and Heroine (Clint Bellanger)**  
URL: https://opengameart.org/content/isometric-hero-and-heroine  
O que oferece: herói e heroína isométricos em 8 direções, renderizados no Blender, com camadas de roupa e equipamento. Escala próxima de Fallout e Diablo. Arquivos Blender inclusos.  
Licença: CC-BY 3.0. O autor pede crédito e link.  
Reutilizável: sim, com atribuição. O visual é de fantasia, não de 1998. O método de render em 8 direções é o que mais serve.

**Zombie Sprites (Clint Bellanger)**  
URL: https://opengameart.org/content/zombie-sprites  
O que oferece: zumbi isométrico, 8 direções, 36 quadros por direção, tiles 128×128.  
Licença: CC-BY 3.0.  
Reutilizável: sim, com atribuição. O roteiro pede terror sem gore; este sprite é referência de animação, não de elenco.

**Archer — Bleed's Game Art**  
URL: https://opengameart.org/content/archer-bleeds-game-art  
O que oferece: arqueiro isométrico em 8 direções, com idle, walk, run, attack e death.  
Licença: CC-BY 3.0. Crédito pedido: “Bleed - http://remusprites.carbonmade.com/”.  
Reutilizável: sim, com atribuição. Fantasia, não sanatório.

**Isometric Character Sprite Sheet — 8 Directions (SR0_Games)**  
URL: https://sr0-games.itch.io/isometric-character-sprite-sheet-8-directions  
O que oferece: personagem isométrico gratuito, 8 direções, idle, walk e attack.  
Licença: CC0.  
Reutilizável: sim, como placeholder de movimento. Não tem lanterna.

**Slasher (OpenGameArt)**  
URL: https://opengameart.org/content/slasher  
O que oferece: monstro com chifres e lâminas, animações idle, run e attack, em versão isométrica e de plataforma. Inclui arquivo Blender.  
Licença: CC0.  
Reutilizável: sim. O desenho é de monstro de ação, não do Passageiro.

**Free Animated Isometric HellBeast (Engvee)**  
URL: https://engvee.itch.io/free-animated-isometric-hellbeast  
O que oferece: fera isométrica em 16 direções, 9 animações, sombra separada. A página marca “No generative AI”.  
Licença: uso comercial e não comercial, projetos ilimitados, modificação permitida. Não é um nome Creative Commons.  
Reutilizável: sim, como criatura de protótipo.

**Horror Fantasy Assets (stealthix)**  
URL: https://opengameart.org/content/horror-fantasy-assets  
O que oferece: 18 sprites de terror desenhados à mão, paleta Endesga 32. A vista é 3/4 de cima, não isométrica.  
Licença: CC0.  
Reutilizável: sim, para estudo de silhueta. Não entra direto na câmera isométrica.

**Flare, arte-fonte no GitHub**  
Jogo: https://github.com/flareteam/flare-game  
Fontes HD: https://github.com/flareteam/flare-game-art-src  
Créditos: https://github.com/flareteam/flare-game/wiki/Credits  
O que oferece: pipeline isométrico com arquivos Blender, render em várias direções e tilesets. O repositório de fontes guarda blend atualizados para Blender moderno e EEVEE.  
Licença: a wiki diz que a arte do jogo está em CC-BY-SA 3.0, com peças avulsas em CC-BY, CC0 ou domínio público. Cada arquivo precisa do crédito correspondente. O código é GPL v3.  
Reutilizável: sim, arquivo por arquivo, com a licença daquele arquivo. Não tratar o repositório inteiro como CC0.

**CDDA-Tilesets**  
URL: https://github.com/I-am-Erk/CDDA-Tilesets  
O que oferece: tilesets de Cataclysm: Dark Days Ahead, inclusive versões isométricas UltiCa iso, IsoMSX+ e HitButton iso. Tom escuro de sobrevivência.  
Licença: o readme declara CC BY-SA 3.0 para o jogo e o tileset Ultimate Cataclysm. Alguns arquivos têm licença própria.  
Reutilizável: sim, com atribuição e ShareAlike. Não é hospital nem lanterna.

---

## 4. Lanterna e luz

**Poly Haven — Lantern 01**  
URL: https://polyhaven.com/a/Lantern_01  
O que oferece: modelo 3D de lanterna furacão de latão, com vidro, cerca de 0,3 m.  
Licença: CC0.  
Reutilizável: sim. Serve para renderizar a lanterna de latão da Nina ou o lampião de Elias, e depois pintar o sprite.

**Kenney — Holiday Kit**  
URL: https://kenney.nl/assets/holiday-kit  
O que oferece: kit 3D de fim de ano, 100 assets, CC0. Buscas de terceiros apontam um modelo de lanterna dentro do pack; a página oficial confirma o kit e a licença, sem listar o nome do arquivo.  
Licença: CC0.  
Reutilizável: sim, se o modelo de lanterna for confirmado dentro do download. Estilo low-poly de Kenney.

**Hollow Lantern (7sprite)**  
URL: https://7sprite.itch.io/hollow-lantern  
O que oferece: amostra gratuita de masmorra 2.5D em pixel art, com herói, lanterna, luz e sombra. A versão completa é um jogo Godot 4 pago.  
Licença: uso em jogos gratuitos e comerciais, com ou sem modificação. Crédito apreciado. Proibido revender ou redistribuir os assets.  
Reutilizável: sim, para estudar lanterna como luz. A câmera não é isométrica.

**Godot — 2D lights and shadows**  
URL: https://docs.godotengine.org/en/stable/tutorials/2d/2d_lights_and_shadows.html  
O que oferece: CanvasModulate para escurecer a cena, PointLight2D para tocha ou lanterna, LightOccluder2D para sombra, e normal map.  
Licença: documentação CC BY 3.0.  
Reutilizável: sim, como método. Não é arte.

**2Dark, luz de tocha**  
URL: https://www.gloomywood.org/2dark/  
O que oferece: o estúdio descreve pixel art iluminado por tocha com normal map 2D.  
Licença: material do jogo, sem licença de reuso.  
Reutilizável: não. É a referência de como a luz pequena lê no escuro.

---

## 5. Tiles isométricos genéricos, úteis para protótipo

**Kenney — Isometric Miniature Dungeon**  
URL: https://kenney.nl/assets/isometric-miniature-dungeon  
Espelho: https://opengameart.org/content/isometric-miniature-dungeon  
itch: https://kenney-assets.itch.io/isometric-dungeon-tiles  
O que oferece: paredes, pisos, móveis e escadas isométricas. A página do itch inclui um personagem em 8 direções.  
Licença: CC0. A página de suporte da Kenney confirma CC0 para os assets: https://kenney.nl/support.  
Reutilizável: sim, para protótipo de sala. O visual é claro e de masmorra, não de sanatório.

**Kenney — Isometric Miniature Prototype**  
URL: https://kenney.nl/assets/isometric-miniature-prototype  
O que oferece: 60 peças isométricas de protótipo.  
Licença: CC0.  
Reutilizável: sim, para greybox.

**Kenney — Isometric Tiles Buildings**  
URL: https://kenney.nl/assets/isometric-tiles-buildings  
O que oferece: 128 tiles isométricos de prédio e cidade.  
Licença: CC0.  
Reutilizável: sim, para o exterior de Pedra Branca. Não é hospital.

**Kenney — Graveyard Kit**  
URL: https://kenney.nl/assets/graveyard-kit  
O que oferece: 90 modelos 3D de cemitério, com animação.  
Licença: CC0.  
Reutilizável: sim, para o cemitério ou o pátio, se o cenário for 3D renderizado em isometria.

**Kenney — Prototype Kit**  
URL: https://kenney.nl/assets/prototype-kit  
O que oferece: 145 assets de protótipo. As tags da página incluem cadeira de rodas, parede e prédio.  
Licença: CC0.  
Reutilizável: sim, para bloquear o sanatório em 3D antes da pintura.

**Golden Skull Art — Free 2D Isometric Starter Kit**  
URL: https://store.godotengine.org/asset/golden-skull-art/free-2d-isometric-starter-pack/  
Licença no GitHub: https://github.com/GoldenSkullArt/GoldenSkullArtPublic/blob/main/LICENSE.md  
O que oferece: tiles isométricos desenhados à mão, sem IA: terra, grama, água, areia, pedra e um tile modelo.  
Licença: Golden Skull Free Asset License. Uso pessoal e comercial permitido. Redistribuição proibida.  
Reutilizável: sim, dentro do jogo. Não é hospital.

**Kenney no GitHub**  
Perfil: https://github.com/KenneyNL  
O que oferece: kits de projeto, não o acervo completo de arte. O pack isométrico oficial continua em kenney.nl.  
Licença: o repositório Starter-Kit-City-Builder está em MIT; a arte da Kenney é CC0 na página do asset.  
Reutilizável: o código do starter, sim. A arte isométrica deve vir da página oficial do pack.

---

## Recomendação

Não há um pack gratuito que já seja o Sanatório Santa Luzia em 1998, com sprite pintado e lanterna. O caminho mais seguro é estudar *Enigma do Medo*, *2Dark* e a nota de direção de Carolina Sá, e produzir a arte própria.

Para protótipo, com licença clara:

- Volume e sala: Kenney Isometric Miniature Prototype e Dungeon, ambos CC0, só como greybox.
- Hospital legível: Mental Hospital Voxel Tileset (CC-BY) e, se a compra for aceitável, WARDEN. ThirdAngle serve de amostra, com a ressalva de arte gerada por IA e visual moderno.
- Personagem em 8 direções: Clint Bellanger (CC-BY) ou o placeholder CC0 da SR0_Games, até existirem os sprites de Rafa, Bia, Téo e Nina.
- Lanterna: renderizar Lantern 01 (CC0) e iluminar a cena com o método de luz 2D, no espírito da tocha de *2Dark*.
- Superfície: Plastered Wall 05 e Tiles 107, ambos CC0, escurecidos e sujos para 1998.

Evitar no jogo: arte de *Enigma do Medo*, *2Dark*, *Little Nightmares*, *STASIS* e *Fear & Hunger*; o scan CC BY-NC de Kings Park; e Dread Rooms até a licença do download ser lida. Packs com sangue ou zumbi ficam fora do tom do roteiro, que pede terror sem gore.
