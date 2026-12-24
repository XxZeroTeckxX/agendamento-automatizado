# Arquitetura

O sistema transforma propostas aprovadas em uma agenda pronta para as equipes de campo. A IA participa só
da leitura dos documentos. Tudo o que decide pessoa, data, equipamento e rota é código próprio, testável e
com explicação registrada.

## Módulos

| Módulo        | Responsabilidade                                                                   |
| ------------- | ---------------------------------------------------------------------------------- |
| Coleta        | Encontra as propostas aprovadas e baixa os documentos com navegador automatizado   |
| Extração      | Converte o documento em fatos, com esquema fixo e provedores de IA intercambiáveis |
| Normalização  | Padroniza cidades, datas, serviços e quantidades em um JSON único                  |
| Classificação | Agrupa os serviços e define equipe mínima, duração e equipamentos                  |
| Alocação      | Gera as equipes possíveis, confere autorizações e pontua cada uma                  |
| Planejamento  | Encaixa datas, reserva recursos, calcula rotas e otimiza o lote                    |
| Calendário    | Publica no Google Agenda e importa as mudanças feitas por pessoas                  |
| Operação      | Ciclos programados, auditoria, saúde do sistema e recuperação                      |

## O caminho de uma proposta

1. O coletor encontra a proposta aprovada e guarda o documento original.
2. Documentos grandes são divididos em blocos com o mesmo esquema e reunidos por uma regra fixa.
3. O validador confere os fatos extraídos. O que não passa volta para a fila, sem virar agenda.
4. Os fatos viram um JSON normalizado, a fronteira entre o que o documento diz e o que o sistema decide.
5. O classificador define serviços, duração, equipe mínima e equipamentos.
6. O planejador testa equipes, janelas e rotas, reserva os recursos e escolhe o melhor conjunto.
7. O plano é validado e gravado de uma vez. Depois o calendário é reconciliado.
8. Cada escolha gera um texto que explica equipe, logística, equipamento e alternativas.

## Como o plano é escolhido

- **Janelas reais:** jornada, almoço, descanso entre viagens e prazo entram na conta.
- **Recursos por período:** cada equipamento é reservado pelo tempo exato de uso, incluindo os dias em que
  fica instalado no cliente. A retirada vira um compromisso próprio.
- **Rotas encadeadas:** a origem de cada viagem é onde a equipe está, e não sempre a base.
- **Várias estratégias:** o lote é montado por prazo e por região, e uma busca local troca a ordem dos
  atendimentos para reduzir quilômetros, tempo parado e pernoites.
- **Fins de semana evitados:** serviços curtos ficam em dias úteis, e as exceções têm justificativa.

## Mudanças feitas por pessoas

Quem usa continua no Google Agenda. Ao mover um evento, trocar a equipe ou marcar uma prioridade, o
sistema importa a mudança como uma decisão fixa daquele campo, com versão, origem e histórico. No ciclo
seguinte, só os compromissos que dependem dela são replanejados.

Cada evento segue uma máquina de estados. Uma transição inválida é recusada antes de gravar.

## Continuidade

- **Gravação transacional:** os arquivos do plano são preparados, validados e trocados juntos, com volta ao
  estado anterior se algo falhar.
- **Novas tentativas e disjuntor:** cada integração espera um tempo crescente entre tentativas e pausa
  sozinha quando o outro lado está fora do ar.
- **Isolamento:** o erro em uma proposta não interrompe as demais.
- **Autorrecuperação:** o ciclo confere os arquivos reais e refaz só a etapa que falta.
- **Trava de execução:** dois ciclos nunca rodam ao mesmo tempo.
- **Modo de simulação:** o plano completo pode ser gerado sem publicar nada.
