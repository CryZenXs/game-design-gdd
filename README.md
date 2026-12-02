# game-design-gdd

Skill do [Claude Code](https://claude.com/claude-code) para planejar um jogo e chegar a um **GDD (Game Design Document) completo**, construído parte por parte em conversa.

## O que ela faz
- Conduz o planejamento por áreas (ideia, nome, core loop, onboarding, escopo do MVP, geração do mundo, servidor, persistência, arte, câmera, HUD, áudio, controles, combate, economia, monetização...), sem ordem fixa.
- Em cada passo, traz uma proposta concreta, alternativas com prós e contras e uma recomendação, e termina com a decisão mais importante.
- Copia mecânicas de jogos de referência sem copiar nome, arte ou designs, e pesquisa a referência real em vez de confiar na memória.
- Mostra como implementar cada decisão e os riscos técnicos (foco em Roblox, mas serve para outras plataformas).
- Monta mockups visuais de UI e HUD (PC e celular) com regras de qualidade para fugir do visual genérico.
- Mantém um `GDD.md` vivo no projeto.
- **Evolui com o uso:** o que você corrigir e que valha para outros jogos é registrado em `references/learnings.md`.

## Instalação
Clone o repositório dentro da pasta de skills do Claude Code:

```bash
git clone https://github.com/CryZenXs/game-design-gdd ~/.claude/skills/game-design-gdd
```

Depois é só pedir algo como "vamos planejar um jogo" ou "quero montar o GDD do meu jogo".

## Estrutura
```
SKILL.md                    o jeito de trabalhar
references/learnings.md     lições acumuladas (atualizado com o uso)
references/sections.md      o mapa das áreas de um GDD
references/ui-hud.md        regras para mockups de UI e HUD
references/gdd-template.md  estrutura sugerida do GDD.md
```

## Licença
[MIT](LICENSE): use, modifique e redistribua à vontade, mantendo o aviso de copyright.
