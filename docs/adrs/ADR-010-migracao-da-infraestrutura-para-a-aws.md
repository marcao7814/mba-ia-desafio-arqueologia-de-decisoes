# ADR-010: Migração da infraestrutura da VPS para a AWS (RDS e ElastiCache)

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input (as fontes só mostram Rafael Lima anunciando a conclusão)
- **Relações:** supersedes [ADR-003](ADR-003-producao-em-vps-unica.md)

## Contexto e problema

Desde 2019 a produção rodava numa VPS única ([ADR-003](ADR-003-producao-em-vps-unica.md)). Em 2021 a migração para a AWS aparece nas fontes **só depois de concluída**: "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30" (Rafael, #arquitetura, 2021-06-07). Antes disso, o único rastro é o commit `69b2887` (2021-05-11, "configuração para rodar atrás do load balancer"), que passa a confiar em qualquer proxy (`$proxies = '*'` no `TrustProxies`) e troca o log de arquivo diário (`LOG_CHANNEL=daily`) para a saída do processo (`stderr`). A mensagem não cita AWS nem motivo.

Sinais anteriores de limitação da VPS existem (Postgres "apertado na VPS de tarde" em 2020-02-12, disco em 85% em 2020-05-06, SMTP lento), mas **nenhuma fonte os liga à decisão de migrar**.

## Opções consideradas

**Needs Input:** as fontes não registram as alternativas avaliadas (outra VPS maior, outro provedor de nuvem, PaaS). A única menção anterior à AWS é de 2020-02-12, quando o SQS foi descartado porque "a gente nem tá na aws" ([ADR-005](ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md)).

## Decisão

Migrar a produção para a AWS: PostgreSQL gerenciado (RDS), Redis gerenciado (ElastiCache), aplicação e worker na AWS, aplicação atrás de um balanceador. A VPS foi desligada em 2021-06-30 e o script de deploy da VPS removido (`cad4e26`).

**Needs Input:** o motivo da migração não está registrado em nenhuma fonte. Falta saber o que a motivou (escala, disponibilidade, backups, chegada do app em 2021-03?), quem decidiu e quando. O LEIA-ME de `contexto/` avisa que "há decisões que aparecem só depois de tomadas, sem a discussão que levou até elas" — este é um desses casos. Não adotamos nenhum dos sinais de 2020 como motivo, porque nenhuma fonte faz essa ligação.

## Consequências

### Positivas

- Serviços gerenciados de banco e Redis (backups e operação deixam de depender de uma pessoa na VPS).
- Possibilitou rodar mais de uma instância da aplicação atrás do balanceador — o que, por sua vez, expôs o estado local em disco e motivou [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) e [ADR-012](ADR-012-sessoes-no-redis.md).
- No postmortem de 2022, a infraestrutura descrita é: RDS, duas instâncias atrás do balanceador, um worker, ElastiCache para fila e sessões, Sentry.

### Negativas

- O limite de conexões do RDS passou a ser uma preocupação ("o limite de conexões do RDS já é uma preocupação hoje", ata de 2022-05-20).
- Custo de infraestrutura em nuvem (citado em 2023 pela Helena e pelo Thiago).
- O processo de deploy (pipeline) que substituiu o `scripts/deploy.sh` não está versionado neste repositório.

## Evidências

- Commits: `69b2887` (2021-05-11, "configuração para rodar atrás do load balancer"), `cad4e26` (2021-06-08, "remove script de deploy da vps"), `d93c79b` (2021-06-15, scheduler em contêiner próprio).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `.env.example` (`LOG_CHANNEL` em `69b2887`), `scripts/deploy.sh` (removido em `cad4e26`), `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2021-06-07), `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura"), `contexto/atas/2022-05-20-reuniao-tenancy.md` (opção b), `contexto/LEIA-ME.md`.
