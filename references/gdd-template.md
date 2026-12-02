# Modelo do GDD.md (documento vivo)

Atualize a seção correspondente depois de cada decisão. Cada seção traz: **Decidido**, **Detalhes** (tabelas e números), **Técnico** (como implementar e limites) e **Em aberto**. Datas no formato absoluto (AAAA-MM-DD).

```markdown
# <Nome do jogo> · GDD
Status: <seção atual> · Última atualização: <data>
Plataforma: <Roblox / ...> · Público: <...> · Referência: <jogo, % de inspiração>

## Registro de decisões
| Data | Seção | Decisão | Alternativas descartadas |
|---|---|---|---|

## 1. Ideia e referência
## 2. Nome
## 3. Core loop
## 4. Onboarding
## 5. Escopo por fases (MVP / v2 / v3)
## 6. Narrativa
## 7. Geração do mundo
## 8. Modelo de servidor
## 9. Persistência
## 10. Posse e inatividade
## 11. Direção de arte
## 12. Personagem
## 13. Câmera
## 14. UI e HUD   (link do canvas de mockups)
## 15. Áudio
## 16. Controles
## 17. Movimento, viagem e veículos
## 18. Ferramentas e upgrades
## 19. Recursos, crafting e inventário
## 20. Combate e morte
## 21. Criaturas e NPCs
## 22. Construção
## 23. Descoberta e nomeação
## 24. Missões e história
## 25. Economia
## 26. Social e multiplayer
## 27. Monetização, retenção, classificação etária, arquitetura, métricas e plano

## Presunções não verificadas
- <coisa que veio de memória e precisa ser conferida>

## Pendências
- <decisão adiada, com o motivo>
```

Exemplo de seção preenchida:

```markdown
## 10. Posse e inatividade
**Decidido (2026-12-02):** 0–14 dias offline: base visível. 14–30 dias: escondida e reservada. Mais de 30 dias: reservada até alguém tentar construir no lugar; aí é empacotada e devolvida ao dono.
**Detalhes:** conflito = distância entre os centros < raio A + raio B + 20 studs. Notificação no dia 23 e quando a base for empacotada.
**Técnico:** a reserva fica no índice do planeta (`UpdateAsync`, escrita atômica); a base fica nos dados do dono. A liberação é sob demanda, sem rotina diária.
**Em aberto:** limite de bases por jogador (proposta: 3).
```
