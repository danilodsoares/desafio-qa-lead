# Smoke Test Checklist (P0)

[← Voltar ao README](../README.md)

**Quando:** toda nova build semanal · **Duração:** de 30 min a 1h · **Resultado:** build **aprovada** ou **reprovada** para testes

> Exemplo de estrutura. Os casos reais saem das features P0 do jogo.

| ID | Área | Caso de teste | Resultado |
|----|------|---------------|-----------|
| SM-01 | Build | O jogo instala e abre sem crash | ☐ |
| SM-02 | Conta | Login com conta existente | ☐ |
| SM-03 | Conta | Criação de conta nova / primeiro acesso | ☐ |
| SM-04 | Onboarding | O tutorial inicia e pode ser concluído | ☐ |
| SM-05 | Progressão | Ganho de XP e subida de nível em uma partida | ☐ |
| SM-06 | Progressão | O progresso é salvo e mantido após reiniciar o jogo | ☐ |
| SM-07 | Multiplayer | O matchmaking encontra partida | ☐ |
| SM-08 | Multiplayer | A partida completa termina com o resultado correto | ☐ |
| SM-09 | Multiplayer | Criar party e entrar com outro jogador | ☐ |
| SM-10 | Network | Reconexão após queda de rede durante a partida | ☐ |
| SM-11 | Economia | Recompensa recebida ao fim da partida | ☐ |
| SM-12 | Economia | Compra na loja com moeda do jogo | ☐ |
| SM-13 | Inventário | Equipar e remover um item | ☐ |
| SM-14 | UI | Navegação pelos menus principais sem bloqueio | ☐ |
| SM-15 | Settings | Alterar gráficos e áudio e as configurações persistirem | ☐ |
| SM-16 | Features novas | Caso P0 de cada feature nova da semana | ☐ |

**Regra:** qualquer falha em SM-01, SM-02, SM-06 ou SM-07 → **build reprovada** e comunicação imediata ao time.

Ao final, preencher o [Template de Report](template-report-teste.md).
