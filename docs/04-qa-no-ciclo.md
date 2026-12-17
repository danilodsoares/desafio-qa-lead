# 4. QA no ciclo de produção do jogo

[← Voltar ao README](../README.md)

QA fica alocado em **todas as fases** do ciclo.

```mermaid
flowchart LR
    F1["Fase I<br/>Desenvolvimento inicial"] --> F2["Fase II<br/>Corte de release"] --> F3["Fase III<br/>Code Freeze"] --> F4["Fase IV<br/>Produção"] --> F5["Fase V<br/>LIVE Ops"]
    F3 -. "QA Success Criteria<br/>não atingido" .-> F3
```

| Fase | Momento | Responsabilidades de QA | Critério de saída |
|------|---------|-------------------------|-------------------|
| **I. Desenvolvimento inicial** | Implementação das novas features | Criar Test Plans (Test Cases no [modelo padrão](../artefatos/modelo-test-case.md), Test Suites, estratégia); testar as branches nas builds de *Feature/QA*, sem afetar a pipeline semanal de DEV; reportar bugs cedo | 0 bugs críticos na feature → **merge liberado** para a Main |
| **II. Corte de release** | Features estáveis; o corte é feito | Regression Tests, Exploratory Tests, Performance Checks, Compatibility; reportar bugs novos; retestar fixes; comunicar ao time qualquer instabilidade | Bugs críticos do release identificados e em correção |
| **III. Code Freeze** | Preparação para o release; nenhuma alteração de código além de fixes | Verificar todos os bugs corrigidos; retestar as áreas afetadas pelos fixes; Exploratory Tests; nova regressão se muitos fixes entrarem perto do freeze | Bugs alvo corrigidos, build estável e [QA Success Criteria](../artefatos/qa-success-criteria.md) atingido → **QA Lead libera as builds de produção** |
| **IV. Produção** | Geração das builds públicas | Garantir que não há debug nas builds; validar estabilidade; Smoke Test, incluindo a comunicação com o servidor de produção; **Release Report**; **assinar ou recusar o release** | Sign-off do QA Lead |
| **V. LIVE Ops** | Após o lançamento | Smoke Test em LIVE; acompanhar a comunidade (fóruns, Discord, Facebook etc.); reproduzir novos reports de jogadores | Release confirmado como estável; novos bugs entram no próximo ciclo |

## Release Report (Fase IV)

O QA Lead gera um report com:

- As tarefas executadas por QA durante todo o ciclo
- As novas features e mudanças da versão
- A situação de cada item do QA Success Criteria
- A decisão: **aprovado** ou **recusado** (com justificativa)
