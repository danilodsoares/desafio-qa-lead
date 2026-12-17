# Modelo de Regression Test

[← Voltar ao README](../README.md)

**Completo (P0–P3):** no 1º Release Candidate, de 1 a 2 dias · **Reduzido (P0 + P1):** quando necessário durante o desenvolvimento

Cada Test Suite aponta para os seus Test Cases, escritos no [modelo de Test Cases](modelo-test-case.md).

| Regression Test Nebula Forge Studios | |
|---|---|
| **Data:** | 17/12/26 |
| **Tipo da run:** | Completo |
| **QA Lead:** | Danilo Dias |

| Test Suites: | QA Assigned: | Test Status: | Bugs encontrados: | Notas: |
|---|---|---|---|---|
| [Login 3P (Facebook) - Test Cases](modelo-test-case.md) | João A. | 🟢 Passed | | |
| [Login 3P (Discord) - Test Cases](modelo-test-case.md) | Mário B. | 🟢 Passed | | |
| [FTUE & Tutoriais - Test Cases](modelo-test-case.md) | João A. | 🔴 Failed | - Bug 1<br>- Bug 2<br>- Bug 3 | |
| [Campanha - Test Cases](modelo-test-case.md) | João A. | 🟡 Pending | | |
| [IAPs - Test Cases](modelo-test-case.md) | Mário B. | 🟢 Passed | | |
| [Multiplayer - Test Cases](modelo-test-case.md) | João A. | 🔴 Failed | - Bug 1<br>- Bug 2<br>- Bug 3 | |
| [Desafios e Missões - Test Cases](modelo-test-case.md) | Mário B. | 🟡 Pending | | |
| [Eventos - Test Cases](modelo-test-case.md) | Mário B. | 🟡 Pending | | |
| [Chat e Features Sociais - Test Cases](modelo-test-case.md) | Mário B. | 🟢 Passed | | |
| [Progressão (XP, níveis, desbloqueios) - Test Cases](modelo-test-case.md) | João A. | ⛔ Blocked | - Bug 1 | Não foi possível progredir após o nível 5, bug linkado |
| [Economia (moedas, recompensas, loja) - Test Cases](modelo-test-case.md) | João A. | 🟡 Pending | | |
| [Network - Test Cases](modelo-test-case.md) | Mário B. | 🔴 Failed | - Bug 1<br>- Bug 2<br>- Bug 3 | |
| [Inventário e equipamentos - Test Cases](modelo-test-case.md) | Mário B. | 🟢 Passed | | |
| [Performance (FPS, memória, carregamento) - Test Cases](modelo-test-case.md) | João A. | 🟢 Passed | | |
| [Compatibility (plataformas e dispositivos) - Test Cases](modelo-test-case.md) | João A. | 🟢 Passed | | |
| [UI, settings e localização](modelo-test-case.md) | Mário B. | 🟡 Pending | | |

**Legenda de status:** 🟢 Passed · 🔴 Failed · 🟡 Pending · ⛔ Blocked

## Regras

- **Feature nova** entra no Regression Test como uma nova Test Suite, com prioridade definida no Test Plan (Fase I).
- **Bug escapado para produção** vira um Test Case de regressão na suite correspondente.
- **Bug crítico** encontrado durante a run é comunicado na hora, sem esperar o fim do Regression Test.
