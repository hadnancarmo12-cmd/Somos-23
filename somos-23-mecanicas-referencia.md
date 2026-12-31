# Somos 23 — referências públicas de mecânicas Roblox

Pesquisa na web pública em 30/12/2026 (horário de Brasília, UTC-3). Nenhum repositório foi clonado, alterado ou copiado. Os itens abaixo são só referências: nome, URL, o que oferecem, licença quando declarada, e se dá para reutilizar.

Estilo de referência: jogo isométrico de investigação e terror, próximo de *Enigma do Medo* (Steam, Dumativa / Cellbit), com lanterna. Não foi encontrado kit oficial de Roblox para *Enigma do Medo*, nem recurso público que reproduza o jogo. As recomendações cobrem as quatro mecânicas pedidas.

Critério de “reutilizável”: o link abriu, o material existe de fato, e há permissão clara de uso (licença, documentação oficial, place uncopylocked, ou termos da Creator Store). Sem licença declarada, o item fica como referência de estudo, não como base para copiar.

---

## 1. Lanterna / flashlight

### Mais úteis

**In-game tools (documentação oficial)**  
URL: https://create.roblox.com/docs/players/tools  
O que oferece: como montar um `Tool` com parte `Handle`, soldas, `Grip`, inventário (`StarterPack`) e eventos `Equipped` / `Activated`. O próprio texto usa uma lanterna pendurada por `RopeConstraint` como exemplo de ferramenta física.  
Licença: documentação em https://github.com/Roblox/creator-docs, CC-BY-4.0.  
Reutilizável: sim. É a base mais segura para a lanterna do Somos 23. Não é um sistema pronto de bateria ou oscilação.

**Light sources (documentação oficial)**  
URL: https://create.roblox.com/docs/effects/light-sources  
Referências de API: https://create.roblox.com/docs/reference/engine/classes/PointLight e https://create.roblox.com/docs/reference/engine/classes/SpotLight  
O que oferece: `PointLight` para luz esférica (lâmpadas, tochas) e `SpotLight` para cone direcional (lanternas de mão, faróis). Propriedades compartilhadas: `Color`, `Brightness`, `Range`, `Shadows`.  
Licença: CC-BY-4.0 (creator-docs).  
Reutilizável: sim. Para uma lanterna isométrica no estilo de *Enigma do Medo*, `PointLight` no modelo da lanterna costuma ler melhor do que um cone de primeira pessoa. `SpotLight` serve se a lanterna apontar para onde o personagem olha.

**Vinny's Flashlight (Foxxive)**  
Post: https://devforum.roblox.com/t/flashlight-tool-animated-customisable-plug-and-play/2398846  
Modelo: https://create.roblox.com/store/asset/13600790122/Vinnys-Flashlight  
O que oferece: ferramenta de flashlight com flare, feixe, sons, suporte a R6/R15, tecla e botão móvel. O autor pede para não reivindicar o trabalho como próprio. Animações de equipar não vêm prontas para todos os rigs.  
Licença: publicada na Creator Store; uso dentro de experiências Roblox segue os Creator Store Terms. O repositório https://github.com/Foxxive/Open-Source-Stuff é MPL-2.0, mas não contém este flashlight.  
Reutilizável: sim, como modelo de Creator Store, depois de inspecionar os scripts. É flashlight direcional, não lanterna de área. Serve de referência de ferramenta, não como visual final.

**Flash Light Tool (fabsili2020_DE)**  
URL: https://create.roblox.com/store/asset/10093563208/Flash-Light-Tool  
O que oferece: flashlight com scripts, descrita como gratuita, com opção de ligar pela tecla F. Atualizada em 9/06/2025. Cerca de 6 mil votos e 92% de aprovação na página consultada.  
Licença: Creator Store; o autor escreve “Free to use!”.  
Reutilizável: sim, com a mesma ressalva de inspecionar scripts de modelo gratuito. Continua sendo flashlight, não lanterna.

**Flashlight com bateria (noufbmdev/Roblox-Scripts)**  
URL: https://github.com/noufbmdev/Roblox-Scripts  
O que oferece: pasta `Tools/Flashlight` com um script. O README descreve ligar/desligar, bateria e upgrades de bateria, alcance e brilho. O README diz que os scripts podem ser usados livremente e que crédito é apreciado, não obrigatório.  
Licença: nenhuma licença SPDX no GitHub. A permissão está só no README.  
Reutilizável: com ressalva. Há um script real, mas o repositório é pequeno, sem licença formal e sem manutenção desde julho de 2023. Melhor tratar como referência de bateria do que como dependência.

### Referências, com limite de uso

**Advanced Flashlight (Horror Game), Sirius_AZA**  
URL: https://devforum.roblox.com/t/advanced-flashlight-horror-game/1972508  
O que oferece: módulo aberto de flashlight de terror, com anel de luz que segue a câmera, no estilo Apeirophobia. O autor diz que é só cliente e que não serve para terceira pessoa. Exige Future lighting.  
Licença: o post chama o módulo de open source; não há licença SPDX.  
Reutilizável: pouco para este jogo. A câmera isométrica é de terceira pessoa, e o próprio autor restringe o módulo a primeira pessoa.

**Making an Advanced Flashlight System**  
URL: https://devforum.roblox.com/t/making-an-advanced-flashlight-system/1880977  
O que oferece: tutorial de flashlight com ferramenta, `SpotLight` e sons.  
Licença: tutorial de fórum, sem licença de redistribuição.  
Reutilizável: como tutorial, não como pacote. O código publicado no fio está incompleto em vários trechos.

**FREE Lantern System (BuiltByBit, skaterstudios)**  
URL: https://builtbybit.com/resources/free-lantern-system.71433/  
O que oferece: a página anuncia lanterna soldada ao torso e sistema de ligar/desligar; marca o recurso como open source, sem DRM e sem ofuscação, EULA gratuita, publicado em 16/07/2025.  
Licença: “Free EULA” na listagem.  
Reutilizável: incerto. A página abriu na busca, mas pedidos HTTP automatizados receberam 403. Não foi possível confirmar o arquivo sem baixar. Não usar sem abrir a página e ler a EULA.

**Lantern Light Lamp Glow Night Tool**  
URL: https://create.roblox.com/store/asset/116893744616818/Lantern-Light-Lamp-Glow-Night-Tool  
O que oferece: a listagem da Creator Store descreve um modelo com 3 scripts, criado em 10/02/2026, sem avaliações.  
Licença: Creator Store, se o asset continuar publicado.  
Reutilizável: não confirmado. Um pedido HTTP devolveu 200 e a leitura da página devolveu 404. Não tratar como recurso estável.

**Avalanche Relay**  
URL: https://github.com/Kausarkhanx/avalanche-relay  
O que oferece: jogo cooperativo de parkour em que se carrega e se arremessa uma lanterna.  
Licença: MIT.  
Reutilizável: o código é MIT, mas a mecânica é de corrida, não de lanterna de terror. Serve só como exemplo de objeto luminoso compartilhado.

**Immersive Environments e Truly Dynamic Lighting**  
Ver seção 3. Controlam lanternas de cenário (parte neon + `PointLight` + partículas), não a lanterna na mão do jogador.

---

## 2. Câmera isométrica ou top-down

### Mais úteis

**Control the user's camera (documentação oficial)**  
URL: https://create.roblox.com/docs/tutorials/use-case-tutorials/input-and-camera/control-the-users-camera  
Espelho do texto: https://github.com/Roblox/creator-docs/blob/main/content/en-us/tutorials/use-case-tutorials/input-and-camera/control-the-users-camera.md  
O que oferece: tutorial oficial de câmera scriptável, inclusive uma câmera isométrica que segue o personagem com o mesmo deslocamento em X, Y e Z, `CFrame.lookAt` e `FieldOfView` baixo para achatar a perspectiva. O mesmo esquema pode virar top-down.  
Licença: CC-BY-4.0.  
Reutilizável: sim. É a referência mais segura. Ainda falta oclusão de paredes, zoom e rotação, que este tutorial não cobre.

**CameraService (LugicalDev)**  
Repositório: https://github.com/LugicalDev/CameraService  
Documentação: https://lugicaldev.github.io/CameraService/  
Post: https://devforum.roblox.com/t/cameraservice-a-new-camera-for-a-new-roblox/1988655  
O que oferece: câmera alternativa com vistas customizadas, zoom, offset, suavização, tremor, inclinação e trava de pan. Uma vista isométrica pode ser criada como vista customizada; o projeto não entrega um modo “isométrico” pronto com esse nome. Último push visto: 11/06/2026.  
Licença: MIT.  
Reutilizável: sim. É o framework de câmera mais mantido entre os encontrados. Exige configurar a vista; não é um preset isométrico de um clique.

**Fast Camera Systems (4thAxiz)**  
URL: https://github.com/4thAxiz/Fast-Camera-Systems-Outdated-  
O antigo endereço https://github.com/4thAxiz/Fast-Camera-Systems redireciona para este.  
O que oferece: modos Over The Shoulder, Top Down, Isometric, Side-Scrolling e Follow-Mouse. O autor marca o repositório como otimizações desatualizadas, “use for the intention of functionality”. Último push: 27/09/2023. Há `License.md` e código em `src`.  
Licença: MIT.  
Reutilizável: sim, com ressalva. É o único repositório encontrado com modo isométrico explícito e licença MIT. Está parado e o autor avisa que está desatualizado. Bom para estudar o modo; CameraService ou o tutorial oficial são bases mais estáveis.

### Referências, com limite de uso

**Isometric Camera View (Mr_CatPanda)**  
URL: https://devforum.roblox.com/t/isometric-camera-view/3167056  
O que oferece: tutorial de projeção quase paralela, com FOV muito baixo e câmera longe. O autor avisa para desligar o fog, porque a distância extrema empilha a névoa e impede de ver. Comentários relatam artefatos de céu e som.  
Licença: tutorial de fórum.  
Reutilizável: com cuidado. A projeção “verdadeira” briga com névoa de terror. Para Somos 23, o tutorial oficial com FOV moderado combina melhor com Atmosphere.

**Câmera estilo Project Zomboid**  
URL: https://devforum.roblox.com/t/project-zomboid-camera/2731454  
O que oferece: aponta o tutorial oficial e discute zoom ao entrar em área.  
Licença: fio de fórum.  
Reutilizável: como discussão, não como sistema.

**Oclusão de paredes em vista de cima**  
Fios:  
https://devforum.roblox.com/t/top-down-view-game-roofs-and-walls-go-transparent-when-in-between-player-and-camera/2582202  
https://devforum.roblox.com/t/invisicam-camera-mode/3245493  
O que oferecem: deixar telhado e parede transparentes quando ficam entre a câmera e o personagem. Invisicam nativo depende da câmera padrão; um comentário no segundo fio diz que não funcionou com `CameraType.Scriptable`.  
Licença: fórum.  
Reutilizável: a técnica é necessária num isométrico de interiores, mas os fios não são um pacote. `Camera:GetPartsObscuringTarget` aparece como caminho citado pela comunidade.

**Zombest**  
URL: https://github.com/mayaralj/Zombest  
O que oferece: jogo de zumbis com câmera isométrica própria, rotação, zoom e oclusão de paredes. O README diz que o código é para revisão de portfólio, não um projeto executável isolado.  
Licença: o README declara copyright e “All rights reserved”. O GitHub não mostra licença SPDX.  
Reutilizável: não. Só leitura de arquitetura, sem permissão de reuso.

**Gist de câmera isométrica travada**  
URL: https://gist.github.com/unitycoder/ca28c3f96c26773f0c8b73209253be4c  
O que oferece: nota antiga (2019) com offset fixo.  
Licença: gist público, sem licença declarada.  
Reutilizável: não como base. O tutorial oficial cobre o mesmo problema com manutenção atual.

---

## 3. Terror: atmosfera, sustos, som, luz dinâmica

### Mais úteis

**Global lighting e Atmosphere (documentação oficial)**  
https://create.roblox.com/docs/environment/lighting  
https://create.roblox.com/docs/environment/atmosphere  
https://create.roblox.com/docs/reference/engine/classes/ColorCorrectionEffect  
https://create.roblox.com/docs/tutorials/use-case-tutorials/lighting/enhance-indoor-environments  
O que oferecem: `Ambient`, `OutdoorAmbient`, `Brightness`, `ExposureCompensation`, sombras, `LightingStyle` Realistic, e Atmosphere (`Density`, `Haze`, `Color`, `Offset`, `StartDistance`). ColorCorrection cobre saturação, contraste e tint. É o caminho oficial para um interior escuro, sem depender de módulo de terceiro.  
Licença: CC-BY-4.0.  
Reutilizável: sim. Deve ser a base da atmosfera. A documentação atual substitui o antigo modo Future por `LightingStyle` Realistic.

**The Mystery of Duvall Drive**  
Documentação: https://create.roblox.com/docs/resources/the-mystery-of-duvall-drive  
Som: https://create.roblox.com/docs/resources/the-mystery-of-duvall-drive/design-dark-soundscapes  
Place: https://www.roblox.com/games/7902470429/The-Mystery-of-Duvall-Drive  
O que oferece: showcase oficial de casa escura e mistério. A página do place diz “This place is free to copy and use.” A documentação cobre materiais, narrativa no ambiente, StreamingEnabled e, na página de som, áudio volumétrico, grupos de som e ducking para priorizar sons de puzzle sobre ambiência.  
Licença: place uncopylocked, “free to copy and use”. Documentação CC-BY-4.0.  
Reutilizável: sim. É a melhor referência oficial de atmosfera sonora e visual de terror em Roblox. Não é um sistema de jumpscare.

**Beyond the Dark**  
Documentação: https://create.roblox.com/docs/resources/beyond-the-dark  
Place: https://www.roblox.com/games/7208091524/Beyond-the-Dark-Vistech-Showcase  
O que oferece: showcase de estação espacial com criaturas, luz e som. A página do place diz “This place is free to copy and use.” A documentação avisa que processos podem ter mudado desde a publicação.  
Licença: place uncopylocked.  
Reutilizável: sim, como referência de criatura, luz e som. Menos próximo de um sanatório isométrico do que Duvall Drive.

**Som 3D e objetos de som**  
https://create.roblox.com/docs/sound/objects  
https://create.roblox.com/docs/tutorials/use-case-tutorials/audio/add-3D-audio  
https://create.roblox.com/docs/reference/engine/classes/SoundService  
O que oferecem: áudio posicional e volumétrico, rolloff e presets de reverb.  
Licença: CC-BY-4.0.  
Reutilizável: sim, junto com a página de soundscape de Duvall Drive.

**Luz piscando**  
Tutorial: https://devforum.roblox.com/t/how-to-make-a-flickering-light-on-a-rope-in-4-simple-steps/1414866  
Várias luzes: https://devforum.roblox.com/t/flickering-lights/2311491  
Lanterna que pisca perto do monstro: https://devforum.roblox.com/t/flashlight-to-flicker-when-monster-is-nearby/978347  
O que oferecem: ligar e desligar `PointLight`/`SpotLight` em intervalos, e a ideia de a lanterna falhar quando a ameaça se aproxima.  
Licença: fórum.  
Reutilizável: a ideia sim; o código dos fios é curto e antigo. Não é um sistema pronto.

**Jumpscare básico**  
URL: https://devforum.roblox.com/t/beginner-tutorial-2-how-to-make-a-jumpscare/2805079  
O que oferece: tutorial de imagem em tela cheia, som e debounce ao tocar uma parte.  
Licença: tutorial de fórum.  
Reutilizável: como padrão mínimo. Para Somos 23, sustos de investigação combinam mais com som, luz e aparição do que com imagem de jumpscare clássico. O tutorial não trata de acessibilidade nem de câmera isométrica.

**qLight**  
URL: https://devforum.roblox.com/t/qlight-light-animations-made-quick-and-easy/3219853  
O que oferece: presets de animação de luz, inclusive Flicker, FluorescentFlicker, Candle e Strobe, por tag e atributo.  
Licença: o post informa preço de US$ 4,99. Não é gratuito.  
Reutilizável: só se a equipe comprar. Não é recurso livre.

### Referências, com limite de uso

**Immersive Environments V2 (https_KingPie)**  
Repositório: https://github.com/httpsKingPie/Immersive-Environments  
Post: https://devforum.roblox.com/t/immersive-environments-v2-advanced-package-based-audio-and-lighting-control/962709  
O que oferece: controle de luz e áudio por horário e por região, com suporte explícito a instâncias compostas como lanterna (parte, partícula e `PointLight`). O código citado no README está no formato Rojo, pasta `src`. Último push visto: 08/05/2025.  
Licença: nenhuma licença no GitHub. O post apresenta o sistema como recurso da comunidade e aponta modelo na Library, mas não há SPDX.  
Reutilizável: incerto sem licença. É a referência mais completa de luz dinâmica por região. Não copiar o código sem permissão clara do autor.

**Truly Dynamic Lighting**  
Post: https://devforum.roblox.com/t/truly-dynamic-lighting-module-advanced-lighting-capabilities-and-control/508173  
Repositório: https://github.com/httpsKingPie/DynamicLightingModule  
O que oferece: períodos de luz e lanternas multi-instância. O autor marcou o módulo como desatualizado e aponta Immersive Environments. O repositório está arquivado.  
Licença: nenhuma no GitHub.  
Reutilizável: não. Usar só como histórico; o sucessor também não tem licença declarada.

**Dead Air (gahitchi/rblx-horror)**  
URL: https://github.com/gahitchi/rblx-horror  
O que oferece: protótipo cooperativo de terror com flashlight, blecaute, névoa, luzes vermelhas e monstro que caça por som.  
Licença: o README diz “Proprietary, all rights reserved”.  
Reutilizável: não. Só referência de design.

**Sounder**  
URL: https://github.com/MaxQiisagayassrigger/sounder  
O que oferece: terror cooperativo em labirinto escuro; a luz vem de um pulso de eco, não de lanterna.  
Licença: MIT.  
Reutilizável: o código é MIT, mas o jogo é um protótipo específico. A ideia de luz limitada é útil; o sistema de eco não é a lanterna do Somos 23.

**Zombest, Stayville, Silencio**  
https://github.com/mayaralj/Zombest — all rights reserved.  
https://github.com/Adii0906/Stayville — sem licença; flashlight, bateria e blecaute num jogo de sobrevivência.  
https://github.com/erladitia14/Silencio — sem licença; terror cooperativo com puzzle de bateria e portas.  
Reutilizável: não, por falta de permissão clara. Podem ser lidos como exemplos de design.

**Jumpscare Creator (plugin)**  
URL: https://devforum.roblox.com/t/plugin-jumpscare-creator/2394575  
O que oferece: plugin que cria partes de jumpscare com imagem e som.  
Licença: não declarada no post.  
Reutilizável: baixo. Jumpscare de imagem combina pouco com o tom de investigação pedido.

---

## 4. Puzzles e enigmas

### Mais úteis

**Boneheads — puzzle mechanics (amostra oficial)**  
Visão geral: https://create.roblox.com/docs/resources/boneheads  
Mecânicas: https://create.roblox.com/docs/resources/boneheads/puzzle-mechanics  
Código: https://github.com/Roblox/resources/tree/main/experiences/boneheads  
Place: https://www.roblox.com/games/114108261963852/Boneheads  
O que oferece: sistema de mecanismos no servidor. Alavancas, placas de pressão, alvos, portões contadores e portas ligam-se por entradas. A documentação da amostra apresenta o código como aberto para remix. O repositório `Roblox/resources` é MIT.  
Licença: MIT no repositório.  
Reutilizável: sim. É o sistema de puzzle mais reutilizável encontrado. Cobre circuitos de porta e alavanca. Não cobre, sozinho, enigmas de texto, códigos ou pistas de investigação; isso entra por cima, com validação no servidor.

**Proximity prompts (documentação oficial)**  
https://create.roblox.com/docs/ui/proximity-prompts  
https://create.roblox.com/docs/reference/engine/classes/ProximityPrompt  
O que oferece: interação por proximidade em portas, interruptores e objetos, com tecla, toque e gamepad, distância, linha de visão e tempo de segurar. A documentação de puzzles aponta prompts para alavancas. Em câmera isométrica, `RequiresLineOfSight` precisa de teste, porque a câmera não está atrás do personagem.  
Licença: CC-BY-4.0.  
Reutilizável: sim. É a forma oficial de “examinar” e “usar” objetos, no espírito de investigação.

**Porta com senha (tutorial de fórum)**  
URL: https://devforum.roblox.com/t/how-to-make-a-door-that-has-a-password-and-a-guide-that-says-the-numbers-one-by-one/360901  
O que oferece: exemplo antigo de porta com código de 4 dígitos, botões e tween. O próprio exemplo abre a porta só no cliente de quem acerta, o que é frágil em multijogador.  
Licença: tutorial de 2019, sem licença.  
Reutilizável: só como ideia. A checagem do código precisa ser no servidor. Não copiar o fluxo cliente como está.

**Keypad (fio de suporte)**  
URL: https://devforum.roblox.com/t/keypad-numbers-system/2660983  
O que oferece: discussão e um arquivo `KeyPad.rbxm` anexado por um participante, com entrada numérica e conferência.  
Licença: anexo de fórum, sem licença.  
Reutilizável: baixo. Útil para ver o problema; não é um pacote mantido.

### Referências, com limite de uso

**Hint-Driven Word Puzzle System**  
URL: https://github.com/evyyyy-dev/word-puzzle-system  
O que oferece: o README descreve caixas de puzzle, dicas, portas e validação no servidor. Na data da consulta, o repositório público continha só `README.md`, `code-snippets.lua` e `images`.  
Licença: nenhuma.  
Reutilizável: não. O sistema completo descrito no README não está publicado como código.

**Paradox**  
URL: https://github.com/harshita-pihoo/Paradox  
O que oferece: jogo de aventura com puzzles de código Morse, projeto Rojo e arquivos `.rbxl`.  
Licença: nenhuma.  
Reutilizável: não, sem licença. O tema de decifrar sinais é próximo de investigação, mas não há permissão de reuso.

**Interaction System (PolyHall)**  
Post: https://devforum.roblox.com/t/modular-and-open-source-interaction-system/1817021  
Código: https://github.com/PolyHall-0/InteractionSystem  
O que oferece: interação por tecla em objetos marcados, alternativa a ProximityPrompt. Comentários no fio relatam falha quando o plugin carregava um módulo privado.  
Licença: nenhuma no GitHub.  
Reutilizável: não como dependência. ProximityPrompt oficial é o caminho mais seguro.

**Keycard doors**  
https://devforum.roblox.com/t/free-model-keycard-door-system-modular-animated-and-easy-to-use/3632000  
https://create.roblox.com/store/asset/108992196083155  
O que oferece: porta que abre com keycard, tween, luzes e sons.  
Licença: modelo gratuito na Creator Store, conforme o post.  
Reutilizável: possível para porta trancada, depois de inspecionar scripts. Não é um sistema de enigmas.

**Repositórios de “toolkit” de escape room**  
https://github.com/Gwisty/rooms-and-doors-roblox-toolkit  
https://github.com/hakemiabdul/escape-room-roblox-scripting-lab  
https://github.com/cholander/escape-room-space-station-roblox-toolkit  
O que oferecem: READMEs longos prometendo puzzles, IA e suporte 24 horas. Na consulta, os dois primeiros eram sobretudo README; o de salas e portas não tinha código além do README. Um link de “licença” apontava para um zip.  
Licença: os READMEs dizem MIT, mas o GitHub não mostrou licença SPDX nesses repositórios.  
Reutilizável: não. Não tratar como recurso pronto.

**Riddle me this obstacle**  
URL: https://devforum.roblox.com/t/riddle-me-this-obstacle/2188272  
O que oferece: pedido de revisão de um obstáculo de charada; o código publicado no primeiro post não confere a resposta corretamente.  
Licença: fórum.  
Reutilizável: não. Mostra o problema, não uma solução pronta.

---

## Recomendação por categoria

**1. Lanterna.** Montar a lanterna com a documentação oficial de Tools e de Light sources: `Tool` com `Handle`, modelo próprio, e `PointLight` (luz de área, legível na câmera isométrica). Usar `SpotLight` só se a lanterna precisar apontar. Vinny's Flashlight e Flash Light Tool servem como modelos de Creator Store para estudar uma ferramenta que liga e desliga, depois de revisar os scripts. Não adotar o módulo de flashlight de primeira pessoa do Sirius_AZA. Não há, nesta busca, um sistema aberto, licenciado e atual de lanterna de terror com bateria, oscilação e replicação para os outros jogadores. Bateria, falha perto da ameaça e luz visível para o grupo precisam ser especificados no projeto.

**2. Câmera.** Começar pelo tutorial oficial de câmera isométrica, com FOV moderado, para a névoa continuar visível. Se o jogo precisar de tremor, transição e vistas extras, CameraService (MIT) é o framework mais mantido. Fast Camera Systems (MIT) é a referência com modo isométrico já nomeado, mas o autor o marca como desatualizado. Evitar a receita de FOV extremo do fórum enquanto Atmosphere e fog fizerem parte do visual. Planejar oclusão de paredes à parte: Invisicam nativo não é confiável com câmera scriptável.

**3. Terror.** Base oficial: Lighting, Atmosphere, ColorCorrection e luzes locais. Para som e clima de casa escura, Duvall Drive (place livre para copiar e documentação de soundscape). Beyond the Dark serve para criatura e luz, com a ressalva de que a documentação é antiga. Piscadas de luz e jumpscares de fórum são ideias, não sistemas. Immersive Environments é a referência comunitária mais forte para luz por região e lanternas de cenário, mas não tem licença no GitHub; não copiar sem permissão. qLight é pago.

**4. Puzzles.** Boneheads (MIT) para o grafo de mecanismos no servidor: alavanca, placa, porta, contagem. ProximityPrompt para examinar pistas e acionar objetos. Enigmas de texto, códigos e combinações de pistas não têm um pacote aberto, licenciado e completo nesta busca; a validação deve ficar no servidor, no mesmo espírito do sistema de Boneheads. Descartar os “toolkits” de escape room cujo repositório é só README, e não reutilizar Paradox, Silencio ou o word-puzzle enquanto não houver código publicado com licença.

---

## O que esta busca não encontrou

- Nenhum recurso público que entregue, junto, câmera isométrica, lanterna de área, atmosfera de terror e enigmas de investigação.
- Nenhum port oficial ou kit comunitário de *Enigma do Medo* para Roblox.
- Nenhum sistema de lanterna de terror, com licença clara, pensado para câmera em terceira pessoa e replicado para 1 a 4 jogadores.
- Vários repositórios recentes de terror no GitHub existem, mas estão sem licença ou com todos os direitos reservados. Foram citados só quando ajudam a mostrar o que não reutilizar.

Links conferidos por abertura HTTP em 30/12/2026. BuiltByBit e a página de termos da Roblox Help responderam 403 a cliente automatizado; a listagem do lantern system tinha aberto antes na busca. O asset de lanterna da Creator Store `116893744616818` oscilou entre 200 e 404.
