# Matriz de Personas: testes exploratórios

[← Voltar ao README](../README.md)

**Quando:** em qualquer fase e em qualquer build · **Duração:** de 1h a 4h por Persona · **Formato:** sessão com timebox, não 100% scriptada

Cada Persona "acessa" uma parte e um estágio diferente do jogo, o que leva o QA a interagir de formas que os testes scriptados não cobrem.

| Persona | Estado da conta | Foco da exploração | Duração |
|---------|-----------------|--------------------|:-------:|
| **Novato** | Conta nova, nível 1 | Onboarding, tutorial, primeiras recompensas, primeira partida | 1h |
| **Jogador em progresso** | Meio da progressão | Desbloqueios, economia, curva de dificuldade | 2h |
| **Veterano** | Endgame, inventário cheio | Limites de inventário e de moeda, conteúdo final, ranking | 3h |
| **Jogador que retorna** | Conta de uma versão anterior | Migração de save, mudanças de balanceamento, itens legados | 2h |
| **Jogador social** | Em party / clã | Convites, party entrando no matchmaking, chat, troca de líder | 2h |
| **Conexão instável** | Qualquer estado | Lag, queda e reconexão em momentos críticos (fim de partida, compra) | 2h |
| **Comprador** | Com moeda premium | Fluxo de compra, entrega de itens, compra interrompida | 1h |

## Sessão de Edge Cases

Casos específicos que não aparecem no dia a dia dos testes scriptados, por exemplo:

- Fechar o jogo **durante** o salvamento de progresso
- Duas sessões da mesma conta ao mesmo tempo
- Receber uma recompensa com o inventário cheio
- Mudar a data e a hora do dispositivo com eventos temporários ativos
- Spam de cliques em botões de compra ou de recompensa

## Saída de cada sessão

- Bugs reportados no [template de bug](../.github/ISSUE_TEMPLATE/bug_report.yml)
- Novos casos candidatos à [Matriz de Regressão](matriz-regressao.md)
- Notas sobre áreas de risco para as próximas sessões
