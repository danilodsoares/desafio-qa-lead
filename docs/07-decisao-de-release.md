# 7. Bug crítico durante o freeze: decisão de release

[← Voltar ao README](../README.md)

## Cenário

- 1 bug crítico encontrado
- Afeta 20% dos jogadores
- Correção estimada em 2 dias
- Release planejado para amanhã

## Decisão: **bloquear o release**

| Critério | Valor |
|----------|-------|
| Jogadores afetados | **20%**, ou 1 em cada 5 |
| Faixa aceitável para um bug crítico | O ideal é o mais próximo possível de 0%. Pela minha experiência, de **1% a 3%** ainda pode ser aceitável, dependendo do contexto |
| Situação | Muito acima do limite → o QA Success Criteria **não** é atendido |

**Risco de liberar amanhã:** avaliações negativas no lançamento, aumento de tickets de suporte e necessidade de um hotfix de emergência, que custa mais que o adiamento.

**Por que 3 dias, e não 2:** 2 dias de correção + verificação do fix + regressão nas áreas relacionadas, para garantir que nenhum bug novo foi criado.

---

## Comunicação da decisão

> **Assunto:** [QA] Release v1.0: recomendação de adiamento
>
> Olá, time!
>
> Após a execução dos testes e checks do ciclo de release, o time de QA **não está apto a aprovar o release da v1.0 na data planejada**.
>
> Nos últimos testes, identificamos um novo bug crítico que hoje afeta cerca de **20% dos jogadores**:
> - `<bug_ID>`: `<breve descrição do bug e do impacto>`
>
> **Situação atual**
> - Estimativa do time de Dev para o fix: **2 dias**
> - Risco de liberar amanhã: 1 em cada 5 jogadores seria impactado já no lançamento, o que pode gerar avaliações negativas, aumento de tickets de suporte e a necessidade de um hotfix de emergência.
>
> **Recomendação do QA**
>
> Adiar o release em **no mínimo 3 dias**. Esse prazo cobre a correção do bug, a verificação de que o fix foi aplicado corretamente e resolve o problema, e os Regression Tests nas áreas relacionadas, garantindo que nenhum bug novo foi criado.
>
> Assim que o fix estiver disponível na build, vou atualizar o time sobre o andamento da verificação e confirmar a nova data de release.
>
> Fico à disposição para alinharmos os próximos passos.
>
> Atenciosamente,
> Danilo, QA Lead

### Princípios da comunicação

- **Decisão na primeira frase:** ninguém precisa ler o e-mail inteiro para saber o resultado.
- **Dados, não opinião:** % de jogadores afetados, prazo do fix e riscos concretos.
- **Proposta, não só bloqueio:** traz uma nova data mínima e um plano de verificação.
- **Próximo contato definido:** o time sabe quando terá a próxima atualização.
