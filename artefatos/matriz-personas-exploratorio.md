# Matriz de Personas: testes exploratórios

[← Voltar ao README](../README.md)

**Quando:** em qualquer fase e em qualquer build · **Duração:** de 1h a 4h, conforme a Persona · **Formato:** não 100% scriptado

Cada Persona "acessa" diferentes partes e estágios do jogo, o que leva o QA a explorar formas diferentes de interagir com ele. O **x** marca os casos de teste que cada Persona deve cobrir.

<table>
  <thead>
    <tr>
      <th colspan="2" rowspan="2">Personas</th>
      <th colspan="8">Casos de teste</th>
    </tr>
    <tr>
      <th>Login</th>
      <th>Completar o FTUE e Tutoriais</th>
      <th>Progredir na Campanha principal</th>
      <th>Comprar IAPs</th>
      <th>Completar desafios diários e missões</th>
      <th>Jogar o Multiplayer</th>
      <th>Jogar eventos</th>
      <th>Usar as features Sociais</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Persona 1:</b></td>
      <td>Novo jogador, casual. Mora no Brasil e não costuma gastar em jogos. Joga apenas para passar o tempo durante o trajeto no metrô</td>
      <td align="center"></td>
      <td align="center">x</td>
      <td align="center">x</td>
      <td align="center"></td>
      <td align="center">x</td>
      <td align="center"></td>
      <td align="center">x</td>
      <td align="center"></td>
    </tr>
    <tr>
      <td><b>Persona 2:</b></td>
      <td>Jogador antigo hardcore. Jogador whale top 5 do servidor americano. Passa horas jogando por dia</td>
      <td align="center">x</td>
      <td align="center"></td>
      <td align="center"></td>
      <td align="center">x</td>
      <td align="center">x</td>
      <td align="center">x</td>
      <td align="center">x</td>
      <td align="center">x</td>
    </tr>
    <tr>
      <td><b>Persona 3:</b></td>
      <td>Jogador novo, hardcore. Gostou bastante do jogo e busca uma progressão rápida. Passa horas jogando por dia e busca nos fóruns sobre glitches e formas diferentes de progredir rapidamente</td>
      <td align="center">x</td>
      <td align="center">x</td>
      <td align="center">x</td>
      <td align="center">x</td>
      <td align="center">x</td>
      <td align="center"></td>
      <td align="center">x</td>
      <td align="center">x</td>
    </tr>
  </tbody>
</table>

## Sessão de Edge Cases

Casos específicos que não aparecem no dia a dia dos testes scriptados, por exemplo:

- Fechar o jogo **durante** o salvamento de progresso
- Duas sessões da mesma conta ao mesmo tempo
- Receber uma recompensa com o inventário cheio
- Mudar a data e a hora do dispositivo com eventos temporários ativos
- Spam de cliques em botões de compra ou de recompensa

## Saída de cada sessão

- Bugs reportados no [template de bug](../.github/ISSUE_TEMPLATE/bug_report.yml)
- Novos casos candidatos ao [Regression Test](matriz-regressao.md)
- Notas sobre áreas de risco para as próximas sessões
