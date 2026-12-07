# Decisões arquiteturais da Horalis (2019–2025)

Porta de entrada das ADRs reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`). Formato MADR, em português. Cada ADR cita commits e arquivos que a sustentam; o que as fontes não respondem está marcado como **Needs Input**.

## Linha do tempo

| # | Título | Status | Data | Observação |
|---|--------|--------|------|------------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito em PHP/Laravel com telas em Blade | Accepted | 2019-04-02 | |
| [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md) | Isolamento por schema PostgreSQL por clínica | Superseded | 2019-04-02 | substituída pela ADR-014 |
| [ADR-003](ADR-003-producao-em-vps-unica.md) | Produção em uma VPS única, com deploy por script | Superseded | 2019-04-02 | substituída pela ADR-010; Needs Input |
| [ADR-004](ADR-004-lembretes-sincronos-em-comando-agendado.md) | Envio síncrono dos lembretes em comando agendado | Superseded | 2019-06-04 | substituída pela ADR-005 |
| [ADR-005](ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md) | Fila no Redis com worker dedicado para lembretes | Accepted | 2020-02-12 | |
| [ADR-006](ADR-006-interface-canal-lembrete.md) | Interface `CanalLembrete` | Accepted | 2020-03-10 | |
| [ADR-007](ADR-007-lembretes-por-sms-via-twilio.md) | Lembretes por SMS via Twilio | Superseded | 2020-03-10 | substituída pela ADR-016; Needs Input |
| [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md) | API REST versionada na URL (`/api/v1`) no monólito | Accepted | 2021-02-17 | Needs Input (GraphQL) |
| [ADR-009](ADR-009-autenticacao-da-api-com-sanctum.md) | Autenticação da API com Sanctum em vez de JWT | Accepted | 2021-02-17 | |
| [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md) | Migração da VPS para a AWS (RDS e ElastiCache) | Accepted | 2021-06-07 | Needs Input |
| [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3 com URL pré-assinada | Accepted | 2021-08-10 | Needs Input (alternativas) |
| [ADR-012](ADR-012-sessoes-no-redis.md) | Sessões do painel no Redis | Accepted | 2021-08-10 | Needs Input (alternativas) |
| [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) | Criptografia de CPF e notas clínicas em nível de campo | Accepted | 2022-05-04 | |
| [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com `tenant_id` e escopo global | Accepted | 2022-05-20 | divergência de motivo registrada |
| [ADR-015](ADR-015-evento-de-dominio-para-mudanca-de-status-do-agendamento.md) | Evento de domínio para mudança de status | Accepted | 2022-10-04 | Needs Input |
| [ADR-016](ADR-016-whatsapp-como-canal-principal-com-fallback-sms.md) | WhatsApp como canal principal com fallback SMS | Accepted | 2023-09-12 | |

Decisões vigentes no HEAD: 001, 005, 006, 008, 009, 010, 011, 012, 013, 014, 015 e 016.

## Relações entre as ADRs

Cada seta corresponde a uma relação declarada nos metadados das ADRs (uma seta por par).

```mermaid
graph LR
    ADR001["ADR-001 Monólito Laravel/Blade"]
    ADR002["ADR-002 Schema por clínica"]
    ADR003["ADR-003 VPS única"]
    ADR004["ADR-004 Lembretes síncronos"]
    ADR005["ADR-005 Fila Redis + worker"]
    ADR006["ADR-006 Interface CanalLembrete"]
    ADR007["ADR-007 SMS via Twilio"]
    ADR008["ADR-008 API /api/v1"]
    ADR009["ADR-009 Sanctum"]
    ADR010["ADR-010 Migração para AWS"]
    ADR011["ADR-011 Anexos no S3"]
    ADR012["ADR-012 Sessões no Redis"]
    ADR013["ADR-013 Criptografia de campos"]
    ADR014["ADR-014 Schema único + tenant_id"]
    ADR015["ADR-015 Evento de status"]
    ADR016["ADR-016 WhatsApp + fallback SMS"]

    ADR014 -- supersedes --> ADR002
    ADR010 -- supersedes --> ADR003
    ADR005 -- supersedes --> ADR004
    ADR016 -- supersedes --> ADR007
    ADR006 -- depends on --> ADR005
    ADR007 -- depends on --> ADR006
    ADR016 -- depends on --> ADR006
    ADR009 -- depends on --> ADR008
    ADR011 -- depends on --> ADR010
    ADR012 -- depends on --> ADR005
    ADR014 -- depends on --> ADR013
    ADR008 -- relates to --> ADR001
    ADR011 -- relates to --> ADR012

    classDef superseded fill:#eee,stroke:#999,color:#666,stroke-dasharray: 4 3
    class ADR002,ADR003,ADR004,ADR007 superseded
```

A ADR-015 não tem relação declarada com outra ADR.

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es. Uma decisão vira ADR quando é **estrutural** (muda a forma do sistema, é cara de reverter), **evidente** (há prova nas fontes de que foi decidida) e **estável** (vigorou, não foi um teste ou ajuste passageiro).

| Candidato | Evidência | Por que ficou de fora |
|-----------|-----------|-----------------------|
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf` (2023-01-10); `contexto/slack/geral.md` (2023-01-10) | Não é **estrutural**: ferramenta de formatação de código, sem efeito na arquitetura em execução. É matéria de guideline de engenharia. |
| Teste de busca com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57` (2023-05) e reverts `a9de541`, `307e564`, `c99efbb` (2023-06-06); `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | Não é **estável**: foi um experimento com prazo ("é teste. duas semanas e a gente decide"), totalmente revertido. Nada dele existe no HEAD. Um POC descartado não vira ADR, nem como Rejected. |
| Upgrades do Laravel/PHP (6, 8, 9, 10) | `5f57d55` (2019-12-10), `2069974` (2021-01-12), `9cae2ef` (2022-09-13), `40d1dc9` (2023-07-11); `contexto/slack/arquitetura.md` (2023-07-05) | Não é **estrutural**: manutenção de versão dentro da mesma escolha ([ADR-001](ADR-001-monolito-laravel-com-blade.md)); "a api não mudou nada pra fora... só dependência". |
| Ajuste de `timeout`, `tries` e `backoff` dos jobs | `83763e2` (2024-03-12); `contexto/slack/arquitetura.md` (2024-03-12) | Não é **estrutural**: parametrização operacional da fila já decidida em [ADR-005](ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md), trocável por configuração. |
| Upgrades de Postgres e Redis no compose e tags fixas de imagem | `ea99585` (2022-01-18), `3962b4f` (2023-04-11), `c83bd4a` (2024-05-14), `989d7cc` (2025-11-18) | Não é **estrutural**: atualização de versão das mesmas tecnologias e higiene do ambiente de desenvolvimento. |
| Remoção do canal de e-mail dos lembretes | `5b4aca3` (2023-12-05); `app/Lembretes/FabricaDeCanais.php` em `16d93d2` | Não é uma decisão nova (**evidente** só como limpeza): desde `16d93d2` a fábrica só monta `whatsapp` e `sms`, então o `EmailCanal` já era código morto. É consequência da [ADR-016](ADR-016-whatsapp-como-canal-principal-com-fallback-sms.md). |
| Extração do serviço `Disponibilidade` | `e3b2252` (2025-01-21), `a09664a`, `8cd4f7d` | Não é **estrutural**: refatoração interna do monólito, sem mudar componentes, contratos ou tecnologia. |
| "Próximos passos" do `docs/ARQUITETURA.md` (API GraphQL, microsserviço de agenda em 2020) | `dd800dc` (2019-07-03, atualização do doc); `docs/ARQUITETURA.md` | Não é **evidente** como decisão: são intenções de 2019 que nunca foram implementadas nem decididas nas fontes (a API saiu REST, a agenda continua no monólito). A ausência do GraphQL está registrada como Needs Input na [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md). |
| Regras de deploy (sem deploy na sexta, congelamento de fim de ano, deploy fora do horário comercial) | `contexto/slack/arquitetura.md` (2020-02-14, 2020-11-27, 2022-12-15); `contexto/slack/geral.md` (2024-12-13); `a3612e0` (postmortem) | Não é **estrutural**: são regras de processo, não de arquitetura do sistema. |
| Rota de health check | `3f8c39d` (2021-06-22) | Não é **estrutural**: detalhe operacional de um endpoint, sem alternativas ou trade-offs registrados. Aparece no HLD. |
