# Desafio Técnico: QA Lead | Nebula Forge Studios

> **Objetivo:** melhorar a qualidade de um jogo multiplayer focado em progressão e retenção **sem reduzir a cadência de entregas** (builds semanais, releases trimestrais).

**Autor:** Danilo, candidato a QA Lead

---

## Resumo executivo

| # | Pergunta | Resposta curta | Detalhe |
|---|----------|----------------|---------|
| 1 | Principais problemas e prioridades | **Problemas:** falta de processo e de testes estruturados; testes concentrados após o Code Freeze; alta taxa de *escape defects*.<br>**3 ações em 2 semanas:** (1) QA Strategy, (2) testes scriptados estruturados, (3) Shift Left. | [01](docs/01-diagnostico-e-prioridades.md) |
| 2 | Smoke, Regressão e Exploratório | **Smoke** (P0) em toda build semanal, de 30 min a 1h.<br>**Regressão** completa (P0–P3) no 1º Release Candidate, de 1 a 2 dias.<br>**Exploratório** com matriz de Personas, de 1h a 4h.<br>**Fora do escopo agora:** features e sistemas que não foram modificados. | [02](docs/02-estrategia-de-testes.md) |
| 3 | Antecipar bugs | **Shift Left:** QA testa as branches de feature *antes* do merge para a Main. Merge bloqueado enquanto houver bug crítico. | [03](docs/03-shift-left.md) |
| 4 | QA no ciclo de produção | QA presente nas 5 fases: Desenvolvimento inicial → Corte de release → Code Freeze → Produção → LIVE Ops. | [04](docs/04-qa-no-ciclo.md) |
| 5 | Delegar x fazer | **QA Lead:** estratégia, processos, testes scriptados, reports, sign-off e também execução de testes.<br>**QAs:** execução, Test Plans de features, aprovação de merge. | [05](docs/05-delegacao.md) |
| 6 | Evoluir o time em 8 semanas | Plano de 8 semanas com agenda diária, Shift Left acompanhado de perto e documentação de processos e falhas. | [06](docs/06-plano-8-semanas.md) |
| 7 | Bug crítico às vésperas do release | **Bloqueio do release.** 20% dos jogadores afetados está muito acima do aceitável (de 1% a 3%). Proposta de adiar no mínimo 3 dias, com comunicação estruturada. | [07](docs/07-decisao-de-release.md) |

---

## Visão do ciclo com QA

```mermaid
flowchart LR
    A["Fase I<br/>Desenvolvimento inicial<br/><i>Test Plans + testes em branch</i>"] --> B["Fase II<br/>Corte de release<br/><i>Regressão + Exploratório</i>"]
    B --> C["Fase III<br/>Code Freeze<br/><i>Verificação de fixes</i>"]
    C --> D["Fase IV<br/>Produção<br/><i>Smoke + Sign-off</i>"]
    D --> E["Fase V<br/>LIVE Ops<br/><i>Smoke LIVE + Comunidade</i>"]
```

---

## Artefatos práticos

Estes são materiais prontos para uso, que mostram como as decisões acima funcionam no dia a dia do time:

| Artefato | Para que serve |
|----------|----------------|
| [QA Success Criteria](artefatos/qa-success-criteria.md) | Critérios objetivos para o QA Lead assinar (ou recusar) um release, mais os indicadores de acompanhamento |
| [Smoke Test Checklist](artefatos/smoke-test-checklist.md) | Casos P0 executados em toda build semanal |
| [Modelo de Test Cases](artefatos/modelo-test-case.md) | Modelo para escrever os Test Cases de cada Test Suite |
| [Modelo de Regression Test](artefatos/matriz-regressao.md) | Acompanhamento da run de regressão: Test Suites, QA responsável, status e bugs |
| [Matriz de Personas (Exploratório)](artefatos/matriz-personas-exploratorio.md) | Personas × casos de teste para guiar os testes exploratórios |
| [Template de Report de Teste](artefatos/template-report-teste.md) | Report padrão de Smoke e Regressão para producers, leads e stakeholders |
| [Template de Bug Report](.github/ISSUE_TEMPLATE/bug_report.yml) | Issue form com severidade, % de jogadores afetados e build |

> Tudo aqui usa apenas documentação e ferramentas gratuitas, de acordo com a restrição de **orçamento zero sem prova de conceito**.
