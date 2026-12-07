# ADR-012: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:** depends on [ADR-005](ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md); relates to [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

As sessões do painel eram as padrão do Laravel, em arquivo (`storage/framework/sessions`), conforme `docs/ARQUITETURA.md`. Com a segunda instância atrás do balanceador (2021-08-09), usuários passaram a ser deslogados "do nada": "trocou de instância, perdeu a sessão" (Juliana, #arquitetura, 2021-08-10). O mesmo problema de estado local afetava os anexos ([ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)).

## Opções consideradas

1. **Sessão no Redis**, reaproveitando a conexão que já existia (ElastiCache, introduzido para a fila em [ADR-005](ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md)).
2. **Needs Input:** as fontes não registram outras alternativas avaliadas (sessão em banco, sticky sessions no balanceador).

## Decisão

Opção 1: "no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache"; "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael). O commit também passou o cache para o Redis.

## Consequências

### Positivas

- Sessão compartilhada entre instâncias; o painel pode escalar horizontalmente sem afinidade no balanceador.
- Nenhum componente novo: o Redis já existia.

### Negativas

- O Redis passa a concentrar fila, cache e sessões; uma indisponibilidade dele afeta login, lembretes e locks ao mesmo tempo.
- Sessões são perdidas se o Redis for reiniciado sem persistência.

## Evidências

- Commits: `4e96d46` (2021-08-17, "feat: sessões no redis").
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18), `docs/ARQUITETURA.md` (seção "Autenticação"), `docs/postmortems/2022-04-12-deploy-travado.md` ("Redis gerenciado (ElastiCache) para fila e sessões").
