# ADR-015: Evento de domínio `AgendamentoStatusAlterado` com listeners para reações à mudança de status

- **Status:** Accepted
- **Data:** 2022-10-04
- **Decisores:** Needs Input (os commits são de Marcos Teixeira; não há discussão nas fontes)
- **Relações:** nenhuma

## Contexto e problema

Até 2022, a mudança de status de um agendamento (agendado, confirmado, cancelado, faltou, realizado) era tratada diretamente nos controllers do painel e da API. Em outubro de 2022 foi introduzido um evento disparado pelo model a cada mudança de status, com listeners registrados no `EventServiceProvider`.

**Needs Input:** as fontes não trazem o problema que motivou a mudança. Não há mensagem no Slack, ata ou e-mail sobre ela; o único registro é o código. Falta saber por que um evento foi preferido a chamadas diretas (auditoria? preparação para a lista de espera de 2023? exigência da DPO sobre rastreabilidade?).

## Opções consideradas

1. **Evento de domínio disparado pelo model, com listeners desacoplados.**
2. **Needs Input:** não há registro de alternativas avaliadas (chamadas diretas nos controllers, observers do Eloquent, tabela de auditoria).

## Decisão

Opção 1. `Agendamento` dispara `AgendamentoStatusAlterado` (com o status anterior) quando o status muda, tanto pelo painel quanto pela API. Listeners no HEAD:

- `RegistrarMudancaDeStatus` (`9c5c3ab`, 2022-10-06): grava no log agendamento, tenant, status anterior e novo e o usuário;
- `AvisarListaEspera` (`3f24942`, 2023-11-14): ao cancelar, marca como avisadas as entradas da lista de espera daquela data e profissional.

Os listeners são síncronos (não implementam `ShouldQueue`).

## Consequências

### Positivas

- Novas reações a mudanças de status entram sem mexer nos controllers: a lista de espera (2023) foi plugada como mais um listener.
- Painel e API passam pelo mesmo ponto.

### Negativas

- Listeners síncronos rodam dentro da requisição; uma falha ou lentidão neles afeta o cancelamento.
- O "aviso" da lista de espera no HEAD só grava `avisado_em` e escreve no log; nenhuma mensagem é enviada ao paciente (observação do código, registrada no HLD).
- O registro de mudança de status vai só para o log (`stderr` no `.env.example`), não para uma tabela consultável.

## Evidências

- Commits: `8aad4ed` (2022-10-04, "evento de mudança de status do agendamento"), `9c5c3ab` (2022-10-06, "listener registra mudanças de status no log"), `3f24942` (2023-11-14, "avisa a lista de espera quando um agendamento é cancelado").
- Arquivos: `app/Events/AgendamentoStatusAlterado.php`, `app/Models/Agendamento.php`, `app/Providers/EventServiceProvider.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php`.
- Rastros: nenhum. `contexto/LEIA-ME.md` registra que parte das conversas aconteceu em call ou DM e se perdeu.
