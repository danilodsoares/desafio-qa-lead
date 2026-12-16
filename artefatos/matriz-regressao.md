# Matriz de Regressão

[← Voltar ao README](../README.md)

**Completa (P0–P3):** no 1º Release Candidate, de 1 a 2 dias · **Reduzida (P0 + P1):** quando necessário durante o desenvolvimento

> Exemplo de estrutura. A suíte cresce com as features de cada release.

| Área | Risco | Prioridade | Smoke | Regressão reduzida | Regressão completa |
|------|:-----:|:----------:|:-----:|:------------------:|:------------------:|
| Login e conta | Alto | P0 | ✅ | ✅ | ✅ |
| Save/load e sincronização de progresso | Alto | P0 | ✅ | ✅ | ✅ |
| Matchmaking e sessão multiplayer | Alto | P0 | ✅ | ✅ | ✅ |
| Progressão (XP, níveis, desbloqueios) | Alto | P0 | ✅ | ✅ | ✅ |
| Economia (moedas, recompensas, loja) | Alto | P1 | | ✅ | ✅ |
| Network (latência, reconexão) | Alto | P1 | | ✅ | ✅ |
| Inventário e equipamentos | Médio | P1 | | ✅ | ✅ |
| Social (party, amigos, chat) | Médio | P2 | | | ✅ |
| Missões e eventos | Médio | P2 | | | ✅ |
| Performance (FPS, memória, carregamento) | Médio | P2 | | | ✅ |
| Compatibility (plataformas e dispositivos) | Médio | P2 | | | ✅ |
| UI, settings e localização | Baixo | P3 | | | ✅ |

## Regras

- **Feature nova** entra na matriz com prioridade definida no Test Plan (Fase I).
- **Bug escapado para produção** vira um caso de regressão na área correspondente.
- **Bug crítico** encontrado durante a run é comunicado na hora, sem esperar o fim da regressão.
