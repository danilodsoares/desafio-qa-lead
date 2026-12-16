# 6. Plano para elevar o nível do time de QA (8 semanas)

[← Voltar ao README](../README.md)

## A iniciativa

Colocar em prática os conceitos das respostas anteriores, com foco principal em **aproximar QA dos ciclos iniciais do desenvolvimento**:

- Acompanhar os QAs de perto
- Documentar todos os processos e as falhas encontradas durante o ciclo
- Montar uma **agenda das 8 semanas**, com as tasks e prioridades de cada dia, em **um só lugar** de fácil acesso para os QAs

## Timeline

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    axisFormat  Sem %W
    section Fundação
    QA Strategy + QA Success Criteria      :a1, 2027-01-04, 14d
    Smoke Test estruturado                 :a2, 2027-01-04, 14d
    section Shift Left
    Piloto em 1 feature                    :b1, 2027-01-11, 14d
    Shift Left em todas as features        :b2, after b1, 28d
    section Suítes
    Regressão (P0-P1) e depois (P2-P3)     :c1, 2027-01-18, 28d
    Matriz de Personas + Exploratório      :c2, 2027-02-01, 21d
    Performance / Network / Compatibility  :c3, 2027-02-08, 21d
    section Time
    1:1 semanais + pairing com o QA Lead   :d1, 2027-01-04, 56d
    Retrospectiva e ajustes                :d2, 2027-02-22, 7d
```

| Semanas | Foco | Entregas | Desenvolvimento dos QAs |
|---------|------|----------|-------------------------|
| **1–2** | Fundação | QA Strategy publicada; QA Success Criteria acordado com producers e leads; Smoke Test rodando em toda build | Pairing com o QA Lead na execução do Smoke e na escrita de reports |
| **3–4** | Shift Left (piloto) | Piloto em 1 feature: Test Plan feito pelo QA e teste em branch; regressão P0–P1 escrita | Cada QA escreve o seu primeiro Test Plan, revisado pelo QA Lead |
| **5–6** | Expansão | Shift Left em todas as features novas; regressão P2–P3; matriz de Personas | QAs conduzem sessões exploratórias com charters e passam a aprovar merges |
| **7–8** | Consolidação | Performance, Network e Compatibility checks; comparação dos indicadores com o baseline; retrospectiva | QAs apresentam os resultados ao time; plano individual para o próximo ciclo |

## Rotina semanal de QA (modelo)

| Dia | Atividade principal |
|-----|---------------------|
| **Segunda** | Smoke Test da nova build semanal + report |
| **Terça** | Testes de feature em branch (Shift Left) + Test Plans |
| **Quarta** | Testes de feature em branch + verificação de fixes |
| **Quinta** | Sessões exploratórias (Personas) + regressão reduzida, se necessário |
| **Sexta** | Verificação de fixes, atualização de suítes, 1:1 e alinhamento da próxima semana |

## Como medir a evolução

- Indicadores de qualidade comparados ao baseline (ver [Questão 1](01-diagnostico-e-prioridades.md#como-medir-o-sucesso))
- % de features que passaram por teste em branch antes do merge
- Autonomia dos QAs: Test Plans aprovados sem retrabalho e merges aprovados por eles
