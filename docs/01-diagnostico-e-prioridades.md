# 1. Diagnóstico e prioridades

[← Voltar ao README](../README.md)

## Os 3 principais problemas

| # | Problema | Evidência nos dados | Impacto |
|---|----------|---------------------|---------|
| I | **Falta de testes e processos estruturados em QA** | Não existe suíte de regressão; os testes são majoritariamente exploratórios e reativos | Baixa eficiência do time e nenhuma garantia de que toda (ou grande parte) da lógica do jogo é testada por QA |
| II | **Testes de funcionalidades executados após o Code Freeze** | 28 bugs críticos encontrados após o freeze; 40% dos bugs encontrados perto do release | Bugs críticos aparecem nas semanas finais. Com tempo médio de correção de 3 dias, cada bug tardio consome parte da janela de freeze |
| III | **Alta taxa de *escape defects*** | 9 bugs críticos chegaram à produção no último release | Mais custo de operação (novos bugfixes, rollbacks, hotfixes) e impacto direto na experiência e na retenção dos jogadores |

### Ponto de atenção: estrutura do time

O time tem **6 devs para 2 QAs**, ou seja, **1 QA para cada 3 devs**. Dependendo da velocidade de implementação, essa proporção sobrecarrega os QAs e ajuda a explicar por que os testes ficam reativos e acumulados no fim do ciclo.

---

## O que eu priorizaria nas próximas 2 semanas (3 ações)

### Ação 1: Escrever a QA Strategy (Test Strategy)

Um documento único que descreve todo o processo de QA de ponta a ponta:

- Como QA atua durante toda a fase de desenvolvimento de um release e no LIVE Ops
- Headcount atual do time
- Todos os testes executados na timeline de um release (3 meses)
- Rotina diária de QA (segunda a sexta)
- **QA Success Criteria:** indicadores de sucesso acompanhados por QA. O release final só é assinado se todos forem atendidos (bugs críticos abertos, performance, estabilidade etc.). Ver [QA Success Criteria](../artefatos/qa-success-criteria.md).

**Por quê:** hoje não existe processo. Sem um acordo escrito sobre *o que* é testado, *quando* e *qual critério libera o release*, toda melhoria seguinte fica dependente de pessoas, e não do processo.

### Ação 2: Estruturar os testes scriptados

- **Smoke Tests**, **Regression Tests** e **Exploratory Tests** (ver [Questão 2](02-estrategia-de-testes.md))
- **Performance Checks**, **Compatibility** e **Network Tests**, que são essenciais para um jogo multiplayer com foco em progressão

**Por quê:** ataca diretamente o problema I. Uma suíte priorizada (P0–P3) dá cobertura previsível e permite saber o que *não* foi testado.

### Ação 3: Implementar Shift Left em QA

Trazer os QAs para o início do ciclo, com mais interação nas features novas desde as fases iniciais, e não apenas no final.

**Por quê:** ataca os problemas II e III. Bugs críticos encontrados no começo do desenvolvimento custam menos e não pressionam o freeze.

---

## Aderência às restrições

| Restrição | Como o plano respeita |
|-----------|-----------------------|
| Não reduzir a cadência | Os testes de Shift Left rodam em builds de feature/QA separadas, sem alterar a pipeline semanal de DEV |
| Máximo de 3 iniciativas | QA Strategy, testes scriptados e Shift Left |
| Resistência dos devs a perder velocidade | O dev continua entregando no mesmo ritmo. A única regra nova é não fazer merge na Main com bug crítico aberto, o que *evita* retrabalho no freeze |
| Sem orçamento para ferramentas pagas | Tudo é processo e documentação, com ferramentas gratuitas. Ferramentas pagas só depois de uma prova de conceito |

## Como medir o sucesso

| Indicador | Hoje (baseline) | Direção esperada |
|-----------|-----------------|------------------|
| Bugs críticos encontrados após o freeze | 28 (2 meses) | ↓ |
| Bugs críticos que chegaram à produção | 9 (último release) | ↓ |
| % de bugs encontrados tardiamente | 40% | ↓ |
| Tempo médio de correção | 3 dias | ↓ (bugs encontrados cedo, em código recente) |
