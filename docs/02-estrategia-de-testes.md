# 2. Estratégia de testes: Smoke, Regressão e Exploratório

[← Voltar ao README](../README.md)

## Visão geral

| | Smoke Test | Regression Test | Exploratory Test |
|---|---|---|---|
| **Quando** | Toda nova build semanal | No 1º Release Candidate, semanas antes do Code Freeze | Em qualquer fase e em qualquer build |
| **Escopo** | Casos P0 de cada feature, sessões multiplayer e sistemas do jogo (incluindo progressões chave para a gameplay) | **Completa:** todas as Test Suites do release (P0–P3), ampliada a cada release.<br>**Reduzida:** P0 + P1, quando necessário durante o desenvolvimento | Matriz de Personas + sessão de Edge Cases |
| **Duração** | 30 min a 1h | 1 a 2 dias (8h a 16h) | 1h a 4h, conforme a Persona |
| **Saída** | Report para producers, leads e stakeholders | Bugs críticos comunicados **durante** a run + report final | Bugs e novos casos candidatos à regressão |

---

## Smoke Test

- **Objetivo:** garantir que a build está estável o bastante para QA seguir com os demais testes.
- **Conteúdo:** casos de maior prioridade (P0) de cada feature, sessões multiplayer e sistemas do jogo, incluindo as progressões chave da gameplay. Ver o [Smoke Test Checklist](../artefatos/smoke-test-checklist.md).
- **Report:** ao final da run, o QA responsável envia um [report](../artefatos/template-report-teste.md) para producers, leads e stakeholders com sucessos, falhas e bugs novos, **com destaque para os bugs críticos**.

## Regression Test

- **Completa (P0–P3):** executada assim que o primeiro Release Candidate fica pronto, semanas antes do Code Freeze. Ver o [modelo de Regression Test](../artefatos/matriz-regressao.md) e o [modelo de Test Cases](../artefatos/modelo-test-case.md).
- **Reduzida (P0 + P1):** usada quando é preciso rodar uma regressão durante a fase de desenvolvimento.
- **Comunicação durante a run:** como o teste é longo, o QA Lead comunica os bugs críticos **assim que são encontrados**, sem esperar o fim da regressão.
- **Report final:** sucessos, falhas, bugs novos, **áreas de maior impacto** e destaque para os bugs críticos.

## Exploratory Test

- **Não é 100% scriptado.** É estruturado por uma **matriz de Personas**: cada Persona "acessa" uma parte e um estágio de progresso diferente do jogo. Ver a [Matriz de Personas](../artefatos/matriz-personas-exploratorio.md).
- Cada Persona leva o QA a interagir com o jogo de formas diferentes, o que aumenta a cobertura de cenários.
- **Sessão de Edge Cases:** casos específicos que os testes scriptados do dia a dia não cobrem.

## Testes complementares (multiplayer e progressão)

- **Performance Checks:** FPS, uso de memória e tempos de carregamento
- **Compatibility:** plataformas e dispositivos suportados
- **Network Tests:** latência, perda de pacote, desconexão e reconexão durante a partida

---

## O que eu NÃO testaria agora

> **Features e sistemas que não foram modificados ou iterados neste ciclo.**

Com 2 QAs e sem uma suíte estruturada, o esforço precisa ir para onde existe risco, ou seja, código novo ou alterado. As áreas estáveis continuam cobertas indiretamente pelo Smoke (P0) e voltam ao escopo na regressão completa do Release Candidate.
