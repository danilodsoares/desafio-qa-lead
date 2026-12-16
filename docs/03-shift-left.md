# 3. Mudança no fluxo para antecipar bugs

[← Voltar ao README](../README.md)

## A mudança principal: Shift Left

Todas as mudanças das respostas anteriores ajudam a antecipar bugs críticos. A de **maior impacto é o modelo Shift Left**: os QAs passam a fazer parte do desenvolvimento **muito mais cedo** do que hoje. Isso funciona junto com a estruturação dos testes scriptados (Smoke e Regressão).

## Antes x depois

```mermaid
flowchart LR
    subgraph ANTES["Antes: QA reativo"]
        direction LR
        a1[Dev implementa] --> a2[Merge na Main] --> a3[Builds semanais] --> a4[Code Freeze] --> a5["QA testa<br/>⚠️ bugs críticos tardios"] --> a6[Release]
    end
```

```mermaid
flowchart LR
    subgraph DEPOIS["Depois: Shift Left"]
        direction LR
        b0["QA cria o Test Plan<br/>junto com a feature"] --> b1[Dev implementa] --> b2["QA testa a branch<br/>na build de Feature/QA"]
        b2 -->|"0 bugs críticos"| b3[Merge na Main]
        b2 -->|"bug crítico"| b1
        b3 --> b4["Smoke semanal"] --> b5["Regressão no RC"] --> b6["Code Freeze<br/>apenas verificação de fixes"] --> b7[Release]
    end
```

## Como funciona na prática

1. **Test Plan desde o início:** QA cria os Test Cases e Test Suites da feature enquanto ela é desenvolvida.
2. **Teste em branch:** QA testa a feature em builds de *Feature/QA*, que **não interferem na pipeline semanal de DEV**.
3. **Regra de merge:** com bug crítico aberto na feature, não há merge na Main. Com 0 bugs críticos, o merge é liberado.
4. **Smoke em toda build semanal:** pega regressões cedo, ainda em código recente.
5. **Regressão no 1º Release Candidate:** acontece *antes* do freeze, e não depois.

## Por que funciona com as restrições

- **Cadência mantida:** a pipeline semanal não muda e o teste em branch roda em paralelo.
- **Velocidade dos devs:** corrigir um bug na branch, com o código fresco na cabeça, é mais rápido do que corrigir no freeze, semanas depois. Isso ataca diretamente os 40% de bugs tardios e o tempo médio de correção de 3 dias.
