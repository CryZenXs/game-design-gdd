# Áreas de um GDD: mapa, o que decidir, armadilhas

Isto é um **mapa** para não esquecer nada, não uma trilha obrigatória. A ordem sugerida segue as dependências (a fundação antes da jogabilidade), mas siga o usuário se ele quiser ir para outra parte. Funda, divida, crie ou pule áreas conforme o gênero. Quando descobrir uma área ou armadilha que vale para outros jogos, adicione aqui.

## Sumário
- A. Fundação (1–6)
- B. Mundo e tecnologia base (7–10)
- C. Visual e sensação (11–15)
- D. Jogabilidade (16–23)
- E. Conteúdo e progressão (24–26)
- F. Negócio e produção (27)

---

## A. Fundação

### 1. Ideia, referência e limite da inspiração
- Decidir: a ideia em uma frase, o jogo de referência, o quanto copiar ("95% do core loop"), a plataforma, o público (faixa etária, celular ou PC), **o tom** (casual ou sério, porque afeta o nome e a arte) e **quem vai produzir** (sozinho com IA, equipe pequena ou grande, porque define o tamanho do MVP).
- Armadilha: copiar nome, arte ou designs reconhecíveis. Sistemas podem ser copiados; a expressão (nome, arte, texto), não.

### 2. Nome
- Proponha 5 ou 6 nomes numa tabela (o que transmite e observação), mais o nome "chiclete".
- No Roblox, o formato "verbo + a + coisa" (Grow a Garden, Build a Boat) é fácil de lembrar. Prefira inglês curto, porque o título aparece cortado no celular.
- Diga para pesquisar o nome no Roblox e na Steam antes de fechar. O nome pode ser provisório.

### 3. Core loop
- Três camadas: curta (30 s a 2 min), média (5 a 15 min) e longa (várias sessões).
- Diga qual é a trava de progressão (o que impede o jogador de ir longe demais cedo demais).
- Se houver um jogo de referência, siga o loop dele e adapte ao público da plataforma.

### 4. Onboarding (primeiros 10 minutos)
- Tabela de passos: etapa da referência, nossa versão e adaptação para a plataforma.
- Metas: o primeiro "uau" em menos de 10 minutos, cada passo com até 90 s, recompensa a cada passo, sem morte punitiva, objetivo sempre visível na tela e tutorial pulado para quem volta.
- A história é opcional: depois do tutorial o jogador escolhe seguir a missão ou explorar livre.

### 5. Escopo por fases
- Inventário do conteúdo da referência numa tabela MVP / v2 / v3, com o motivo de cada fase.
- Critério do MVP: entra o que prende nas primeiras sessões. Ganchos fortes: descoberta, coleção, poder crescente e um lugar social.

### 6. Narrativa, se houver
- A estrutura pode seguir a referência; personagens, texto e revelação são nossos.
- Uma boa história **explica o próprio jogo**: por que o jogador começa como começa, quem são os inimigos, por que há outros jogadores e o que o verbo principal (reivindicar, construir...) significa. Proponha 4 ou 5 premissas com a virada e o encaixe nas mecânicas de cada uma; o usuário rejeitou uma premissa abstrata e escolheu a que amarrava tudo.

## B. Mundo e tecnologia base

### 7. Geração do mundo (procedural ou feito à mão)
- Seed determinística: só `Random.new(seed)` e ruído; nada de `math.random` global, `os.time` ou ordem de `pairs`. Tenha um teste de regressão do gerador.
- "Feito à mão" com procedural: o procedural decide onde colocar e o humano faz o que é colocado. Técnicas: paletas escolhidas por artista, modelos curados, carimbos de relevo, kits modulares de pontos de interesse, regras de composição e narrativa ambiental. A primeira área (ou o grupo de áreas iniciais) é feita à mão.
- Regras por "física" do mundo quando fizer sentido (tipo de estrela → planetas). Não precisa seguir 100% a ciência se a referência não segue.
- Desempenho no celular: orçamento por chunk, malhas reaproveitadas, iluminação e atmosfera fazendo a variedade visual.

### 8. Modelo de servidor
- Jogadores por servidor (comece pequeno, por exemplo 20, para encher rápido) e regiões por servidor, ou um servidor por área com `TeleportService`.
- Diga o que acontece quando o limite estoura e como disfarçar o loading (por exemplo, com uma animação de viagem).

### 9. Persistência
- Mundo = seed (não salva) + camada de mudanças (salva).
- O que o jogador constrói fica salvo nos dados dele; o mundo guarda só um índice e as reservas. Use escrita atômica (`UpdateAsync`) para disputas.
- Proteja as construções contra mudanças futuras do gerador (área imune, com altura e água salvas).

### 10. Regras de posse e inatividade
- Visível → escondido → liberado, com prazos, aviso por notificação (só para quem ativou) e liberação sob demanda (só quando alguém quer o lugar).
- Nunca apagar o progresso: empacote e devolva ao dono.
- Pedidos de exclusão de dados (LGPD/GDPR) apagam de verdade.

## C. Visual e sensação

### 11. Direção de arte
- 3 opções de estilo, por exemplo: estilizado, low-poly ou realista, comparando o peso no celular e o custo de produção.
- 5 pilares, regras de produção (paleta, legibilidade, materiais, luz, proibições) e a primeira entrega de arte (um guia de estilo).
- Legibilidade: objetos interativos mantêm a mesma cor e forma em qualquer bioma ou fase.

### 12. Personagem
- No Roblox, o padrão é avatar + roupa do jogo por cima: identidade do jogador mais progressão visual.
- Diga: R15, limite de escala do corpo, acessórios escondidos com o capacete, roupas cosméticas sem atributos.

### 13. Câmera
- Primeira, terceira pessoa ou as duas; qual é o padrão; e o que a primeira pessoa exige (braços visíveis, prévia do personagem no menu).

### 14. UI e HUD
- Mockups visuais: leia `ui-hud.md`.

### 15. Áudio
- Música adaptativa por estado, ambiente por bioma, sons de retorno para cada elemento do HUD e prioridade de mixagem (avisos > combate > interface > ambiente > música).
- De onde vem a música: compositor, biblioteca licenciada do Roblox ou IA, com a licença conferida.

## D. Jogabilidade

### 16. Controles
- Tabela por ação: PC, gamepad e celular, para cada modo (a pé, veículo).
- Um mapa de ações único (`ContextActionService` ou o Input Action System), reconfigurável. O HUD mostra o botão do último dispositivo usado.
- Se o usuário pedir "igual à referência" no PC, pesquise as teclas e o comportamento reais e diga a versão da fonte. Adapte o celular.

### 17. Movimento, viagem e veículos
- Modos de viagem, como na referência. Diga como cada um funciona no motor e como esconder os carregamentos.
- Assistência forte no celular: auto-nivelamento, pouso automático e mira assistida.
- Regras de interação com alvos (por exemplo: clicar para travar, clicar de novo para destravar, clicar em outro para trocar, clicar no vazio não faz nada).

### 18. Ferramentas, equipamentos e upgrades
- Modos, espaços de módulo, bônus por adjacência e upgrades que aparecem no visual do personagem.

### 19. Recursos, crafting e inventário
- Lista de recursos (nomes reais são livres), cadeia de refino (curta no MVP), receitas, espaços e pilhas de inventário.

### 20. Combate e morte
- Inimigos, escalada de ameaça (nível de alerta), armas, dano e penalidade de morte (por exemplo, um túmulo para recuperar o inventário). Sem perder progresso durante o onboarding.
- A validação fica no servidor.

### 21. Criaturas e NPCs
- Geração por partes, comportamento (passivo, hostil, presa), escaneamento e alimentação, voz por variação de altura.
- Além das espécies geradas, **criaturas especiais feitas à mão** (vermes gigantes, ninhos, megafauna, criaturas inspiradas em mitos), com novas a cada versão. Regra: inspiração mitológica, mas crível; nenhum poder sem explicação biológica.
- Inimigos ganham profundidade com mecânicas de outros jogos (por exemplo, ninhos fechados com explosivo, estilo Helldivers). Pergunte ao usuário quais referências de combate ele gosta.

### 22. Construção
- Peças, grade, limites (peças por base), regras de área e permissões.
- Criatividade antes de rigidez: o jogador deve poder construir em lugares naturais interessantes (topo de arco, penhasco, entrada de caverna, sobre a água), com peças sem suporte, grade local e área em volume. Não aplaine o terreno para proteger a base; preserve-o.
- No Roblox, blocos básicos coloríveis (cubo, cunha, cilindro) dão muita criatividade com pouco custo de arte.

### 23. Descoberta e nomeação
- Quem descobre primeiro dá o nome para todos. **O filtro de texto do Roblox (`TextService`) é obrigatório** em todo nome que um jogador digita.

## E. Conteúdo e progressão

### 24. Missões e história
- Missão principal opcional, missões secundárias, diárias. O rastreador de missão no HUD.

### 25. Economia
- Moedas, fontes e drenos, loja e preços. Use `roblox-simulator-economy` quando houver curvas de upgrade.

### 26. Social e multiplayer
- Grupos, PvP (sim ou não, onde), trocas, hub social, presença de amigos.

## F. Negócio e produção

### 27. Monetização, retenção, classificação etária, arquitetura, métricas e plano
- Monetização: só cosméticos e conveniência, sem pagar para vencer. Use `roblox-monetization`.
- Retenção e LiveOps: diárias, expedições sazonais, eventos. Use `roblox-growth`.
- Classificação etária: o questionário de maturidade do Roblox (combate, sangue, etc.).
- Arquitetura: autoridade do servidor, anti-exploit e orçamentos de desempenho testados num celular Android de entrada.
- Métricas do MVP (D1, D7, tempo de sessão, funil do onboarding) e plano de produção por marcos.
