# ADR-003: Produção em uma VPS única, com deploy por script

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima
- **Relações:** superseded by [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md)

## Contexto e problema

O MVP precisava de um ambiente de produção para três clínicas a partir de julho de 2019, com um time de duas pessoas desenvolvendo.

## Opções consideradas

1. **Uma VPS contratada pelo Rafael**, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor.
2. **Needs Input:** as fontes não registram nenhuma alternativa avaliada (nuvem gerenciada, PaaS etc.). A ata do kickoff só registra a escolha.

## Decisão

Opção 1. "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups" (ata do kickoff). O deploy passou a ser feito pelo `scripts/deploy.sh`, com o crontab do servidor chamando o `schedule:run`.

**Needs Input:** o motivo da escolha não está registrado. Falta saber por que a VPS foi preferida a um provedor de nuvem gerenciado (custo, familiaridade do Rafael, prazo?) e se alguma alternativa foi considerada. Ninguém do time atual participou da decisão.

## Consequências

### Positivas

- Ambiente simples, operado por uma pessoa, suficiente para o MVP de três clínicas.

### Negativas

- Ponto único de falha e operação manual: disco em 85% por dumps antigos em 2020-05-06 (#arquitetura), backups sob responsabilidade de uma pessoa.
- O banco dividia recursos com a aplicação: em 2020-02-12 Rafael descarta a fila em banco porque "o Postgres já fica apertado na VPS de tarde" (ver [ADR-005](ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md)).
- SMTP do provedor da VPS lento à tarde, um dos fatores da duplicação de lembretes em 2020.
- Substituída pela migração para a AWS em 2021 ([ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md)); o script de deploy foi removido em `cad4e26`.

## Evidências

- Commits: `48fa4b5` (2019-06-25, "script de deploy na vps"), `cad4e26` (2021-06-08, "remove script de deploy da vps").
- Arquivos: `scripts/deploy.sh`, `scripts/crontab` (ambos criados em `48fa4b5` e removidos em `cad4e26`).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack"), `docs/ARQUITETURA.md` (seção "Infraestrutura"), `contexto/slack/arquitetura.md` (2020-05-06, 2020-02-12).
