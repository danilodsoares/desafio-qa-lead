# QA Success Criteria

[← Voltar ao README](../README.md)

O QA Lead **só assina o release final** se todos os critérios abaixo forem atendidos. Os limites são uma proposta inicial, a ser acordada com producers e leads na QA Strategy.

## Critérios de release (go / no-go)

| Categoria | Critério | Limite proposto |
|-----------|----------|-----------------|
| Bugs | Bugs críticos abertos | **0** (ou ≤ 1% a 3% dos jogadores afetados, com workaround e aprovação dos stakeholders) |
| Bugs | Bugs altos abertos | Todos triados, com workaround documentado |
| Bugs | Fixes do freeze | 100% verificados por QA |
| Testes | Smoke Test na build de release | 100% aprovado |
| Testes | Regressão completa no RC | ≥ 95% aprovada e 100% dos casos P0 aprovados |
| Estabilidade | Crash rate em sessões de teste | Dentro do limite definido pelo time |
| Performance | FPS, memória e carregamento | Sem regressão em relação à versão anterior |
| Network | Matchmaking, desconexão e reconexão | Sem falha bloqueante |
| Progressão | Save/load e sincronização de progresso | 0 perda de progresso |
| Build | Builds de produção | Sem menus ou flags de debug; comunicação com o servidor de produção OK |

## Indicadores de acompanhamento (por ciclo)

| Indicador | Baseline | Meta de direção |
|-----------|----------|-----------------|
| Bugs críticos após o freeze | 28 (2 meses) | ↓ |
| Escape defects críticos | 9 (último release) | ↓ |
| % de bugs encontrados tardiamente | 40% | ↓ |
| Tempo médio de correção | 3 dias | ↓ |
| % de features testadas em branch antes do merge | 0% | ↑ |
