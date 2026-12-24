# Agendamento automatizado

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Google Agenda](https://img.shields.io/badge/Google%20Agenda-4285F4?logo=googlecalendar&logoColor=white)
![Mais de 260 testes](https://img.shields.io/badge/testes-mais%20de%20260-brightgreen)
[![Varredura de segredos](https://github.com/XxZeroTeckxX/agendamento-automatizado/actions/workflows/segredos.yml/badge.svg?branch=main)](https://github.com/XxZeroTeckxX/agendamento-automatizado/actions/workflows/segredos.yml)

Sistema que lê propostas aprovadas, entende o que cada uma pede e monta sozinho a agenda das equipes de
campo: quem vai, quando, com quais equipamentos e por qual rota. O resultado aparece direto no Google
Agenda.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/telas/agenda-escuro.png">
  <img alt="Três semanas de agenda montadas pelo planejador, com o detalhe de um atendimento" src="docs/telas/agenda.png">
</picture>

## O que ele faz

- **Lê a proposta inteira:** coleta o documento no sistema de gestão, extrai os fatos com IA e só aceita o
  que passa pela validação.
- **Escolhe a equipe certa:** cruza o serviço com a competência e as autorizações de cada técnico e
  explica a escolha por escrito.
- **Reserva os equipamentos:** controla o inventário por período. Quando o equipamento fica dias no
  cliente, a retirada entra na agenda junto.
- **Planeja a viagem:** calcula rota, pausas, descanso e retorno, e aproxima atendimentos da mesma
  região.
- **Otimiza o conjunto:** compara várias sequências de atendimento e fica com a de menor custo dentro do
  prazo.
- **Respeita quem usa:** o que uma pessoa muda no calendário vira decisão fixa, e só o que depende dela é
  replanejado.
- **Trabalha sozinho:** roda em ciclos programados, se recupera de falhas e não duplica eventos.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/telas/decisao-escuro.png">
  <img alt="Explicação da escolha de equipe, logística e equipamento de uma proposta" src="docs/telas/decisao.png">
</picture>

O calendário acima foi desenhado para esta página. Os eventos, horários, rotas e motivos são a saída real
do planejador para 14 propostas fictícias, com nomes inventados de serviços, empresas, equipe, cidades e
equipamentos.

## Como foi construído

```mermaid
flowchart TB
  subgraph a[" "]
    direction LR
    P[Propostas<br/>aprovadas] --> X[Extração com IA<br/>e validação] --> N[(Fatos<br/>em JSON)]
  end
  subgraph b[" "]
    direction LR
    L[Planejador: equipe, data,<br/>equipamento e rota] <-- ajustes de quem usa --> G[Google<br/>Agenda]
  end
  a --> b
  style a fill:none,stroke:none
  style b fill:none,stroke:none
```

| Camada       | Tecnologia                                                                  |
| ------------ | --------------------------------------------------------------------------- |
| Linguagem    | JavaScript no Node.js                                                       |
| Coleta       | Playwright, com navegador automatizado                                      |
| Extração     | Modelos de linguagem com saída em esquema fixo e provedores intercambiáveis |
| Planejamento | Motor próprio, com regras determinísticas e busca local                     |
| Rotas        | OpenRouteService, com cache persistente                                     |
| Calendário   | API do Google Agenda, com reconciliação a cada ciclo                        |
| Operação     | Agendador de Tarefas do Windows, com trava contra execuções simultâneas     |
| Testes       | Mais de 260 testes automatizados                                            |

## Decisões que sustentam o projeto

1. **A IA lê, o código decide.** O modelo de linguagem só transforma o documento em fatos. Equipe, data,
   equipamento e rota saem de regras que podem ser testadas e explicadas.
2. **Fato e decisão ficam separados.** Entre a leitura e o planejamento existe um JSON normalizado, então
   dá para refazer a agenda inteira sem chamar a IA de novo.
3. **A mudança feita por uma pessoa tem prioridade.** Data, equipe, local, equipamento e status podem ser
   fixados campo a campo, com versão, origem e histórico.
4. **Grava tudo ou nada.** O plano novo só vale depois de validado. Se algo falha no caminho, o estado
   anterior continua intacto.
5. **Uma falha não para o resto.** Cada integração tem novas tentativas e disjuntor próprio, e uma
   proposta com problema fica isolada das outras.

Mais detalhes em [docs/ARQUITETURA.md](docs/ARQUITETURA.md).

## Sobre este repositório

Aqui estão a apresentação e a arquitetura do projeto. O código-fonte é fechado. Para relatar uma falha de
segurança em particular, veja [SECURITY.md](SECURITY.md).

Textos e imagens: copyright © 2026 Luiz Henrique Egiert. Veja [LICENSE](LICENSE).
