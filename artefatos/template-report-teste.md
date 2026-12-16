# Template de Report de Teste (Smoke / Regressão)

[← Voltar ao README](../README.md)

**Destinatários:** producers, leads e stakeholders do projeto

---

> **[QA] `<Smoke | Regressão>`: Build `<número>`: `<✅ APROVADA | ⚠️ APROVADA COM RESSALVAS | ❌ REPROVADA>`**
>
> **Resumo**
> - Casos executados: `<x>` · Aprovados: `<x>` · Falhas: `<x>` · Bloqueados: `<x>`
> - Responsável: `<nome>` · Duração: `<tempo>`
>
> **🔴 Bugs críticos**
> - `<bug_ID>`: `<descrição curta>`: `<% de jogadores afetados / área>`
>
> **🟠 Outros bugs novos**
> - `<bug_ID>`: `<descrição curta>`
>
> **Áreas de maior impacto** *(Regressão)*
> - `<área>`: `<resumo do risco>`
>
> **Próximos passos**
> - `<ex.: aguardando fix do bug X para retestar; regressão reduzida na quinta>`

---

## Regras

- **Smoke:** report enviado logo após a run.
- **Regressão:** bugs críticos são comunicados **durante** a run; o report final é enviado ao término.
- Bug crítico sempre aparece **primeiro** no report, com destaque.
