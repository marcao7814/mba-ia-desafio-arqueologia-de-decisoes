# ADR-005: Fila no Redis com worker dedicado para o envio de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:** supersedes [ADR-004](ADR-004-lembretes-sincronos-em-comando-agendado.md)

## Contexto e problema

O comando síncrono `lembretes:enviar` ([ADR-004](ADR-004-lembretes-sincronos-em-comando-agendado.md)) passou a levar até 14 minutos. Como o cron o chamava a cada 10 minutos, execuções se sobrepunham e pacientes recebiam o mesmo lembrete duas ou três vezes (reclamação da Clínica Movimento, #arquitetura, 2020-02-11).

`withoutOverlapping` no schedule resolveria a duplicação, mas não o tempo: "a execução seguinte só pula e os lembretes atrasam" (Juliana). Decidiu-se tirar o envio de dentro do comando; faltava escolher o mecanismo.

## Opções consideradas

1. **Fila com driver `database`** (tabela `jobs`): mais fácil, nada novo para subir.
2. **Amazon SQS.**
3. **Redis**, com o worker em um contêiner separado.

## Decisão

Opção 3: Redis + worker dedicado. O comando passa a se chamar `lembretes:enfileirar`, só seleciona o que deve sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes` (separada da `default` "pq vai ter outras coisas lá"). Um lock no cache por agendamento evita despachar o mesmo lembrete duas vezes, e o `withoutOverlapping` entra junto.

Motivos dos descartes (#arquitetura, 2020-02-12):

- **database:** "o worker fica fazendo polling e lock na tabela jobs o tempo todo, isso pesaria no Postgres, que já fica apertado na VPS de tarde", além da dúvida de em qual schema a tabela ficaria (ver [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md));
- **SQS:** "a gente nem tá na aws"; "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê" (Rafael).

## Consequências

### Positivas

- `lembretes:enfileirar` passou a rodar em 3 segundos, e as reclamações de duplicidade pararam (#arquitetura, 2020-02-17 e 2020-02-18).
- Falhas ficam registradas (`failed_jobs`, `6252025`) e podem ser reprocessadas: no incidente de 2022-04-12 os jobs puderam ser reenviados com `queue:retry` (postmortem).
- O Redis introduzido aqui foi reaproveitado depois para sessões e cache ([ADR-012](ADR-012-sessoes-no-redis.md)).
- No HEAD, o worker roda em contêiner próprio: `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` (`docker-compose.yml`).

### Negativas

- Mais um componente de infraestrutura (Redis) e mais um processo (worker) para operar e monitorar.
- Exige ajuste fino de timeout, tentativas e `retry_after`: em 2024-03-12 jobs de SMS ficaram presos e alguns se repetiram porque o worker matava o job antes do timeout dele (`83763e2`).
- A reconsideração do SQS prometida "se um dia a gente for pra lá" não aparece nas fontes depois da migração para a AWS ([ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md)); a fila seguiu no Redis (ElastiCache).

## Evidências

- Commits: `e4cf1d5` (2020-02-12, "redis e worker no docker-compose"), `2fb26b9` (2020-02-13, "job de envio do lembrete"), `d79772d` (2020-02-17, "lembretes:enviar vira lembretes:enfileirar"), `6252025` (2020-02-19, tabela de failed jobs), `8142e75` (2020-02-27, "evita lembrete duplicado na fila").
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`, `scripts/supervisor/horalis-worker.conf` (criado em `e4cf1d5`, removido em `cad4e26`).
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18), `docs/postmortems/2022-04-12-deploy-travado.md`.
