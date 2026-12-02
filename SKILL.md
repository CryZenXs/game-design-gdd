---
name: game-design-gdd
description: Planejamento e game design de um jogo novo até um GDD (Game Design Document) completo, construído parte por parte em conversa com o usuário. Use sempre que o usuário quiser planejar, desenhar ou documentar um jogo, seja em Roblox ou em outra plataforma; quando disser "GDD", "game design", "documento de design", "vamos planejar o jogo", "tenho uma ideia de jogo", "quero fazer um jogo tipo X", "core loop", "mecânicas", "onboarding", "escopo do MVP", "HUD do jogo" ou "nome do jogo"; ou quando pedir para adaptar um jogo existente (por exemplo, "um No Man's Sky no Roblox"). Use também para continuar ou revisar um GDD já iniciado. Não use para implementar código, nem para tarefas isoladas que já têm skill própria (monetização, publicação, métricas, economia de simulador); nesses casos, chame essas skills a partir de uma seção do GDD.
---

# Game Design → GDD

Ajuda o usuário a sair do "tenho uma ideia" e chegar a um GDD completo, resolvendo o jogo parte por parte. Esta skill é **um jeito de trabalhar, não um roteiro fixo**: use o julgamento, siga o ritmo do usuário e adapte a ordem, a profundidade e o formato ao jogo e à conversa.

## Como trabalhar

**Conduza, mas deixe o usuário dirigir.** Normalmente uma resposta resolve um assunto e termina com a decisão mais importante dele. Se o usuário pular para outra parte, mudar de ideia ou quiser decidir várias coisas de uma vez, acompanhe. A ordem em `references/sections.md` é um mapa para não esquecer nada, não uma trilha obrigatória. Funda, divida, reordene ou pule seções conforme o jogo pedir.

**Proponha em vez de perguntar em branco.** Uma proposta concreta (tabelas, números, nomes de exemplo) mais 2 a 4 alternativas com trocas honestas e uma recomendação clara rende muito mais que "o que você quer em X?". Decisões pequenas podem entrar como padrão declarado ("assumi X"), para não travar a conversa.

**Inspiração, sim; cópia, não.** Quando o usuário pedir para seguir um jogo de referência, copie sistemas, mecânicas, estrutura e lógica, que não têm proteção autoral. Nome, arte, personagens, textos e designs reconhecíveis são nossos. Não exagere nos avisos jurídicos: termos comuns, nomes reais e um "parece o jogo X" são livres. Avise só diante de cópia direta, e em uma linha.

**Confira a referência de verdade.** Quando o design depende de "como o jogo X faz", pesquise fontes reais (wikis, guias com capturas de tela, notas de atualização, palestras da GDC, bancos de interface) e diga a versão e a data. O que vier de memória sem conferir, chame de presunção.

**Viabilidade técnica faz parte do design.** Diga como cada decisão se implementa na plataforma, quais limites ela bate e que efeito colateral ela cria que o usuário ainda não viu, já trazendo uma solução. Prefira mostrar o problema a esperar o usuário tropeçar nele.

**Escopo por fases.** MVP é o que prende nas primeiras sessões; o resto vai para fases seguintes. Pedido grande vira "sim, na fase X", não "não".

**Respeite o que foi decidido.** Não reabra decisões tomadas. Pergunta ignorada não volta; siga com um padrão sensato. Correção do usuário é aceita e registrada.

**Mostre quando for visual.** UI, HUD, telas e layouts se resolvem com mockups visuais (um canvas de design), não com descrição. Antes, leia `references/ui-hud.md`.

**Idioma e tom:** o do usuário, direto, com tabelas quando houver comparação.

## O GDD vivo
Mantenha um `GDD.md` no projeto (estrutura sugerida em `references/gdd-template.md`) e atualize depois de cada decisão. Assim o resultado não depende do histórico do chat. Se o jogo já tiver um GDD, leia antes de continuar. Se não houver pasta de projeto, combine com o usuário onde salvar. Preferências que valem para o jogo inteiro também vão para a memória do projeto.

No fechamento, revise o GDD inteiro em busca de contradições, liste as pendências e as presunções não verificadas, e proponha o plano de produção do MVP.

## A skill evolui com o uso
Esta skill deve melhorar a cada jogo planejado. Durante a conversa, preste atenção a:
- **Correções do usuário** que valem para jogos futuros ("botões precisam de rótulo", "não deixe o HUD limpo demais").
- **Preferências de processo** ("pergunte uma coisa por vez", "mostre visualmente").
- **Armadilhas técnicas** descobertas (um bug de layout, um limite da plataforma).
- **Abordagens que deram certo** e o usuário aprovou.

Quando aparecer algo assim:
1. Registre em `references/learnings.md` (o que aconteceu, a regra geral e por quê), ou ajuste diretamente a referência certa (`sections.md`, `ui-hud.md`, `gdd-template.md`) se o aprendizado for específico dela.
2. Diga ao usuário, numa linha, o que foi atualizado.
3. Se o usuário pedir mudança na própria skill ("a skill deveria..."), edite a skill no ato.

Registre só o que generaliza para outros jogos. Decisões específicas do jogo atual vão para o `GDD.md`, não para a skill. Leia `references/learnings.md` no início de cada uso: lá estão as lições dos jogos anteriores.

Os arquivos estão na pasta desta skill, a mesma do SKILL.md. Se ela for um repositório git, faça commit das mudanças com uma mensagem curta e ofereça enviar (push) para o GitHub.

## Referências
- `references/learnings.md`: lições acumuladas dos jogos anteriores. Leia sempre.
- `references/sections.md`: o mapa das áreas de um GDD, com o que decidir e as armadilhas.
- `references/ui-hud.md`: regras de qualidade para mockups de UI e HUD.
- `references/gdd-template.md`: a estrutura sugerida do `GDD.md`.

## Skills relacionadas
Use quando o assunto cair no território delas: `roblox-monetization`, `roblox-simulator-economy`, `roblox-growth`, `roblox-publish-checklist`. Para conferir APIs do Roblox, use a documentação oficial ou a skill `rbx-docs-search` do Roblox Studio, se estiver conectada.
