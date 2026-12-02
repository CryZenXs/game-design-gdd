# Aprendizados acumulados

Lições que valem para qualquer jogo. Cada uma traz a regra, o porquê e a origem. Adicione novas no fim da seção certa, edite as que mudarem e apague as que deixarem de valer.

## Processo
- **Pesquise a referência ANTES de propor cada sistema,** não depois de o usuário pedir. Por quê: o usuário pediu "pesquise, não faça só de cabeça" ao ver uma proposta de flora feita de memória. Faça uma pesquisa rápida (wiki do jogo, notas de atualização) e cite as fontes na resposta. Origem: jogo 1.
- **Uma decisão importante por resposta, com recomendação.** Por quê: perguntas múltiplas geraram respostas parciais; o usuário responde bem a escolhas fechadas (A/B/C). Origem: jogo 1 (exploração espacial), 2026-12.
- **Quando o usuário diz "inspirado X% no jogo Y", siga a referência e adapte só o necessário à plataforma.** Por quê: ele considera o core loop da referência já comprovado e não quer reinventar. Origem: jogo 1.
- **Avisos jurídicos mínimos.** O usuário rejeitou cautela excessiva com termos comuns (nomes de elementos químicos) e com "parecer" o jogo de referência. Avise só diante de cópia direta de nome, arte ou designs específicos. Origem: jogo 1.
- **O nome precisa combinar com o tom do jogo.** O formato "chiclete" do Roblox (verbo + a + coisa, como Grow a Garden) serve para jogos casuais; para um jogo mais sério de exploração, o usuário achou que soava como jogo "brain rot" e trocou. Pergunte o tom antes e ofereça nomes evocativos ligados à história quando o jogo for sério. Revise o nome de novo depois que a história estiver definida. Origem: jogo 1 (Claim a Planet foi escolhido e depois rejeitado).
- **Os prazos e regras de sistemas persistentes são do usuário.** Ele ajustou os prazos de inatividade mais de uma vez (6 → 14 dias; liberação só sob demanda). Proponha um valor, mas espere ajuste e registre o final. Origem: jogo 1.

- **Personagens com quem o jogador conversa devem ser humanoides** (com proporções, pele e detalhes alienígenas), para não ficarem estranhos demais. No Roblox, isso também permite reaproveitar rigs R15, animações e roupas. Origem: jogo 1.

- **Pergunte cedo quem vai produzir o jogo** (sozinho com IA, equipe pequena, equipe grande) e dimensione o MVP de acordo. Por quê: só no fechamento descobrimos que era um dev solo com IA, e o MVP desenhado era grande demais; foi preciso reorganizar em lançamento por fases. Faça essa pergunta na abertura, junto com plataforma e público. Origem: jogo 1.

## Sistemas
- **Construções persistentes num mundo procedural precisam ser imunes ao gerador**, senão uma atualização enterra ou afoga as bases. **Não aplaine o terreno para isso:** preserve o terreno natural da área (fixe a versão do gerador usada na região, ou salve um retrato dos voxels), porque arcos, penhascos e cavernas são justamente os lugares que os jogadores escolhem. Origem: jogo 1 (a primeira proposta aplainava e foi revista).
- **Construção criativa (padrão NMS):** sem física estrutural (as peças podem flutuar ou ficar presas no teto de um arco), grade local ancorada na primeira peça em vez de uma grade do mundo, várias "ilhas" de grade por base, área em volume (inclui altura) e variedade de peças. Por quê: o usuário mostrou bases criativas do NMS como requisito. Origem: jogo 1.
- **Nunca apague o progresso do jogador por inatividade:** esconda, reserve e, no limite, empacote e devolva ao dono. Origem: jogo 1.
- **Controles no PC podem copiar a referência exatamente; no celular, adapte.** Pesquise as teclas reais em vez de inventar. Origem: jogo 1.
- **Conteúdo procedural precisa de coerência, não de sorteio livre.** Fauna, flora e estruturas de um mesmo lugar compartilham um tema ("genoma" do planeta, abundância → papéis por habitat → espécies), com combinações curadas por artista e uma ferramenta de revisão em lote. Por quê: o usuário rejeitou animais aleatórios ("fica estranho") e pediu que essa parte fosse muito bem feita. Origem: jogo 1.
- **Quando o usuário pede "a mesma variedade do jogo X", quantifique a referência** (quantos tipos de inimigo, espécies por planeta, comportamentos) a partir de fontes, e use esses números como meta. Por quê: a primeira proposta tinha 5 tipos de guardião e o usuário apontou que a referência tem muito mais. Origem: jogo 1.
- **Interações com alvo funcionam como interruptor:** clicar trava, clicar de novo destrava, clicar em outro troca, clicar no vazio não faz nada. Origem: jogo 1.

## Monetização
- **Os jogos são gratuitos (free-to-play): pense em monetização em cada sistema, não só no fim.** Ao desenhar um sistema, já diga onde ele vende: conveniência (passes), consumíveis (Developer Products), cosméticos, expansões. Por quê: o usuário corrigiu uma proposta tímida demais; sem venda do jogo, as microtransações são a receita. Respeite as regras do Roblox (divulgar odds, `PolicyService`, textos sem pressão). Origem: jogo 1.
- **"Pagar para vencer" só pesa onde há competição entre jogadores** (PvP, rankings, corridas de "primeiro a descobrir", disputa de território). Num jogo sem PvP, vender progresso é aceitável. O cuidado que sobra é de **ritmo**: não deixar o jogador comprar o fim do jogo e perder o motivo de jogar. Aponte só os pontos competitivos que existirem. Por quê: o usuário corrigiu um excesso de cautela com "pay to win" num jogo PvE. Origem: jogo 1.
- **Restrições de jogabilidade viram produto de conveniência.** Exemplo: a transferência só perto da nave virou um passe de "transferência remota". Ao escolher a opção mais restritiva, aponte a versão paga. Origem: jogo 1.

## UI e HUD
Ver `ui-hud.md`; as regras de lá vieram todas de correções reais do usuário.

## Ferramentas e técnica
- **Pipeline de arte preferido pelo usuário: Blender** para modelos, texturas e animações (o Roblox Studio só para conferir). A IA usa scripts `bpy` com o Blender em segundo plano e confere os renders antes de entregar. Padrão de qualidade alto: tudo deve parecer feito à mão e pensado, mesmo quando feito por IA. Origem: jogo 1.
- **Mockups em SVG:** não use `transform: skewX` para inclinar painéis, porque ele desloca o conteúdo em relação à origem. Use `polygon` com coordenadas exatas. Origem: jogo 1 (painéis da cabine fora das caixas).
