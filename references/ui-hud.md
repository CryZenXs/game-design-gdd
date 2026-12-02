# UI e HUD: como fazer mockups que não pareçam genéricos

Estas regras vêm de correções reais do usuário. São o padrão: adapte ao estilo de cada jogo (um jogo fofo não usa linhas finas de ficção científica), mas mantenha os princípios: legibilidade, HUD contextual, ícone + rótulo, toque confortável. Quando o usuário corrigir algo novo de UI, adicione aqui.

## Antes de desenhar
1. **Pesquise o HUD real da referência.** Abra capturas de tela (interfaceingame.com, guias com imagens) e escreva o "DNA" que você observou: espessura das linhas, formas (hexágono, losango, quadrado), posição de cada bloco, tipografia, cores por significado, como os avisos aparecem. O usuário pediu "muito bem feito, nada genérico de IA, nada de quadrados arredondados".
2. Separe **o que vem da referência** (layout, comportamento, linguagem visual) do **que é nosso** (ícones, fonte, cor de identidade, detalhes próprios). Diga isso na resposta.

## Linguagem visual
- **Zero cantos arredondados** em painéis e botões. Use linhas finas de 1 px, cantos chanfrados, hexágonos e losangos. Círculo só para medidores em anel e para o analógico.
- Os elementos ficam direto sobre o mundo, com uma sombra leve, sem cards e sem caixas de fundo, exceto onde a referência usa.
- Números grandes e finos, rótulos pequenos em maiúsculas com espaçamento largo.
- Uma cor de identidade (sinal/objetivo) e cores por significado (perigo, informação, tipos de dano). A cor de cada recurso é a mesma em qualquer cenário.
- Faixas de aviso centralizadas que somem nas pontas: vermelho para perigo, azul para informação.
- No Roblox: nada de `UICorner`; use 9-slice para chanfros, `UIGradient` para as faixas, `BillboardGui` para marcadores no mundo e `ScreenInsets = DeviceSafeInsets` no celular.

## Regras de conteúdo
- **HUD contextual:** cada elemento só aparece quando a condição está acontecendo agora. Por exemplo, a barra de calor só aparece num lugar quente enquanto o jogador está sofrendo calor; a vida e o escudo aparecem em combate; o jetpack, enquanto é usado. Mas **não limpe demais**: o usuário rejeitou uma versão ultralimpa. Mostre o estado em que tudo está ativo e anote numa nota a regra de quando cada coisa aparece.
- **Tudo identificável:** cada barra tem ícone **e** rótulo (ESCUDO, VIDA, CALOR, SUP. VIDA). Uma barra sem rótulo é "não sei o que é" para o usuário.
- **Identidade do lugar:** o nome do local (por exemplo, o planeta) tem um ícone próprio (planeta com anel), não um símbolo abstrato como "//", e vem junto com o bioma ou tipo.
- **Missão sempre visível**, no mesmo padrão no PC e no celular: linha de destaque, nome da missão, título e objetivos com progresso.
- **Alinhamento:** blocos da mesma borda alinham pela borda do desenho do botão vizinho (por exemplo, a missão alinhada à direita com o botão de menu).

## Celular
- **Botões pequenos no desenho, com área de toque grande:** o botão principal com ~54 px visíveis e 64 px de toque; os secundários com ~40 px e 48 px de toque; nenhum toque abaixo de 44 px; 8 px de folga entre as áreas de toque. Inclua um ajuste para ver as áreas de toque.
- **Cada botão tem ícone reconhecível + rótulo curto** de até ~7 letras (MINERAR, JATO, SCAN, MENU). Sem rótulo, o jogador não adivinha. Cuidado com a tradução automática do Roblox, que aumenta as palavras.
- **O botão de interagir é contextual:** ícone e rótulo mudam conforme o alvo (COLETAR, ABRIR, ENTRAR).
- **Botões contextuais somem quando não servem** (por exemplo, POUSAR só aparece perto de um lugar de pouso).
- No máximo ~6 botões de ação na tela. O status que estaria embaixo à esquerda sobe para cima, porque ali fica o analógico.

## Telas a produzir
- Para cada modo do jogo (a pé, veículo...): **PC e celular**.
- Se houver as duas câmeras: o HUD em **primeira pessoa** (informação nos instrumentos da cabine) e em **terceira pessoa** (os instrumentos viram elementos de tela e a mira é projetada à frente). Mostre o modelo do veículo na terceira pessoa, inclusive no celular.
- Um **kit de componentes**: marcadores, barras e seus estados, alerta, botão de segurar para confirmar, ícones da bússola, notificações, tipografia e cores.

## Armadilhas técnicas dos mockups
- Não use `transform: skewX` em SVG para inclinar painéis: ele desloca tudo em relação à origem e deixa o conteúdo fora das caixas. Desenhe paralelogramos com `polygon` e coordenadas exatas.
- Confira se o texto cabe dentro das caixas e se nada sobrepõe a área dos botões.
