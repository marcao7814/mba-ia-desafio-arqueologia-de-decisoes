# ADR-002: Isolamento dos dados de cada clínica em um schema PostgreSQL próprio

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima, Juliana Prado, Helena Duarte
- **Relações:** superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e problema

O sistema guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa (Dr. Otávio) recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra".

Era preciso decidir como separar os dados das clínicas (multi-tenancy) no banco PostgreSQL.

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`), com as mesmas tabelas em cada schema; a aplicação aponta o `search_path` para o schema da clínica do usuário logado.
2. **Banco único com coluna `clinica_id`** em cada tabela, filtrando nas consultas.

## Decisão

Opção 1. O schema `public` guardaria só o que é comum (`tenants` e `users`), e cada clínica teria seu schema com profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos.

A opção 2 foi descartada "pelo risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro para mostrar dados de outra clínica" (ata do kickoff).

Implementação: middleware `DefinirSchemaTenant` trocando o `search_path`, migrations da clínica em `database/migrations/tenant`, comandos `tenants:migrate` e `tenants:criar`.

## Consequências

### Positivas

- Uma consulta sem filtro não enxerga outra clínica: o isolamento vinha "de graça" pela separação física (palavras da DPO no e-mail de 2022-05-03).
- Atendeu à orientação jurídica da época.

### Negativas

- Exigiu ferramental próprio: migrations separadas, `tenants:migrate` percorrendo todos os schemas e `tenants:criar` para clínica nova. Regra frágil documentada: migration de tabela de clínica na pasta errada "quebra a tela".
- O tempo de migration cresceu linearmente com o número de clínicas. Em 2022-04-12, com 380 schemas, o deploy da release 2.14 levou cerca de 5h30, com erro 500 para as clínicas ainda não migradas (postmortem).
- Estado misto durante o deploy: parte das clínicas no schema novo e parte no antigo.
- Esses problemas levaram à substituição por [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md), concluída em 2022-06-28 (`827b1b7`).

## Evidências

- Commits: `3b304c1` (2019-05-06, "wip tenancy"), `7a4da6a` (2019-05-08, schema por clínica e `search_path` no middleware), `797ec44` (2019-05-10, `tenants:migrate`), `47031f4` (2019-05-17, `tenants:criar`), `827b1b7` (2022-06-28, remoção).
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php` e `app/Tenancy/GerenciadorSchemas.php` (criados em `7a4da6a`, removidos em `827b1b7`), `app/Console/Commands/TenantsMigrate.php`, `database/migrations/2019_05_06_140000_create_tenants_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3), `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas"), `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/slack/arquitetura.md` (2019-05-14).
