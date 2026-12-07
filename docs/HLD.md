# HLD — Horalis (estado atual)

- **Retrato de:** HEAD da `main` (código de 2025-11; último commit de código `989d7cc`, 2025-11-18)
- **Conferido em:** código, `docker-compose.yml`, `config/`, migrations e rastros de produção (`docs/postmortems/`, `contexto/`)
- **Decisões:** [docs/adrs/README.md](adrs/README.md)
- **Diagramas:** [C1](c4/horalis-c1.puml), [C2](c4/horalis-c2.puml), [C3](c4/horalis-c3.puml)

> O `docs/ARQUITETURA.md` é de 2019 e está desatualizado (descreve schema por clínica, VPS, disco local, sessão em arquivo e lembrete por e-mail). Este HLD o substitui como retrato atual; o original foi mantido como fonte histórica.

Onde o repositório não mostra a produção (ele só tem o ambiente de desenvolvimento), a informação vem dos rastros e está marcada como **(produção, segundo os rastros)**.

## 1. Objetivo técnico

Oferecer a centenas de clínicas (900 ativas em 2025-02, segundo `#geral`) um sistema único e multi-clínica para:

- a equipe da clínica gerir agenda, pacientes, anexos e lista de espera num painel web;
- o paciente marcar, reagendar, consultar e cancelar atendimentos por um app móvel, via API;
- reduzir faltas com lembretes automáticos por WhatsApp, com fallback para SMS.

Requisitos técnicos que moldam a arquitetura: isolamento entre clínicas com dados de saúde (LGPD), deploy sem estado misto entre clínicas, contrato estável para apps que não podem ser forçados a atualizar e envio confiável de lembretes.

## 2. Arquitetura geral

Monólito Laravel ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)) executado em três papéis a partir da mesma imagem:

| Container (compose) | Papel | Tecnologia |
|---------------------|-------|------------|
| `nginx` | servidor web; estáticos de `public/` e FastCGI para o PHP | nginx 1.27.5 |
| `app` | aplicação web: painel Blade e API `/api/v1` | PHP 8.2 + Laravel 10, PHP-FPM |
| `worker` | processa as filas `notificacoes` e `default` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` |
| `scheduler` | agenda tarefas (`lembretes:enfileirar` a cada 10 min) | `php artisan schedule:work` |
| `postgres` | banco relacional, schema único multi-clínica | PostgreSQL 16.15 |
| `redis` | fila, sessões, cache e locks | Redis 7.2.16 |
| `s3` | armazenamento de anexos (S3 local no desenvolvimento) | `adobe/s3mock` 4.7.0 |

**(produção, segundo os rastros)** AWS ([ADR-010](adrs/ADR-010-migracao-da-infraestrutura-para-a-aws.md)): PostgreSQL no RDS, Redis no ElastiCache, anexos no S3, duas ou mais instâncias da aplicação atrás de um balanceador (`TrustProxies` configurado em `69b2887`), worker próprio, Sentry. O deploy é feito por pipeline que não está versionada neste repositório.

```
Equipe ──HTTPS──> [balanceador] ─> nginx ─FastCGI─> app (Laravel) ──SQL──> PostgreSQL
App do paciente ──HTTPS /api/v1──┘                    │  └─RESP─> Redis <─RESP─ worker ─HTTPS─> WhatsApp / Twilio
                                                      └─HTTPS─> S3          ^
                                          scheduler ──RESP (jobs)──────────┘
```

## 3. Componentes

| Componente | Onde | Responsabilidade | ADR |
|------------|------|------------------|-----|
| Painel | `routes/web.php`, `app/Http/Controllers/*`, `resources/views` | login, agenda do dia, agendamentos e status, pacientes (busca por CPF), profissionais, anexos, lista de espera | [001](adrs/ADR-001-monolito-laravel-com-blade.md) |
| API v1 | `routes/api.php`, `app/Http/Controllers/Api/V1/*`, `app/Http/Resources` | autenticação do paciente, horários livres, agendamentos (criar, reagendar, listar, cancelar) | [008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md), [009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md) |
| Tenancy | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/*` | identifica a clínica da requisição; escopo global por `tenant_id` | [014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) |
| Disponibilidade | `app/Agenda/Disponibilidade.php` | horários livres, conflitos, bloqueios e feriados (`config/feriados.php`) | — (refatoração, ver candidatos descartados) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | grava no S3 em `tenants/{id}/agendamentos/{id}/` e gera URL temporária de 10 min | [011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md) |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/*` | seleção, enfileiramento e envio com cadeia WhatsApp → SMS | [005](adrs/ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md), [006](adrs/ADR-006-interface-canal-lembrete.md), [016](adrs/ADR-016-whatsapp-como-canal-principal-com-fallback-sms.md) |
| Eventos de status | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/*` | log de mudança de status; marca a lista de espera ao cancelar | [015](adrs/ADR-015-evento-de-dominio-para-mudanca-de-status-do-agendamento.md) |
| Criptografia | casts `encrypted`, `app/Criptografia/HashCpf.php` | cifra CPF e notas clínicas; `cpf_hash` para busca | [013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) |
| Comandos operacionais | `relatorios:faltas`, `pacientes:criptografar` | relatório de faltas por profissional; conversão de dados legados | [013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) |

## 4. Fluxo de requisição

### 4.1 Painel (equipe da clínica)

1. Navegador → (balanceador) → `nginx` → PHP-FPM.
2. Grupo `web`: cookies cifrados, sessão no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)), CSRF.
3. `auth` → `tenant`: `IdentificarTenant` carrega o `Tenant` do `tenant_id` do usuário e o guarda no `TenantContext`.
4. Controller usa models com `BelongsToTenant`: toda consulta Eloquent recebe `where tenant_id = ?`, e toda criação recebe o `tenant_id` atual ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
5. Mudança de status chama `Agendamento::alterarStatus`, que dispara `AgendamentoStatusAlterado`; os listeners rodam de forma síncrona na mesma requisição.
6. Anexo: upload vai para o S3; `GET /anexos/{id}` responde com redirect para a URL pré-assinada.

### 4.2 API do app do paciente

1. `POST /api/v1/auth/token` com `email`, `senha`, `clinica` (slug) e `dispositivo`: define o tenant pelo slug, valida a senha do paciente e emite um token Sanctum por dispositivo.
2. Demais rotas: `auth:sanctum` → `tenant` (clínica do dono do token, `9356b12`) → controller; limite de 60 req/min por usuário ou IP.
3. `POST /api/v1/agendamentos` valida o horário com `Disponibilidade` dentro de transação e responde `409` se o horário acabou de ser ocupado; com `reagendar_de`, cancela o anterior.

### 4.3 Lembretes

1. `scheduler` roda `lembretes:enfileirar` a cada 10 min (`withoutOverlapping`).
2. Para cada clínica, calcula "agora" no fuso dela (`Tenant::agora()`) e seleciona agendamentos `agendado`/`confirmado` sem `lembrete_enviado_em` nas próximas 24h.
3. Para cada um, `Cache::add("lembretes:enfileirado:{id}")` (lock de 1h no Redis) e despacho de `EnviarLembreteAgendamento` na fila `notificacoes`.
4. `worker` executa o job (`timeout` 30s, 3 tentativas, backoff 30/120/300s): `CanalComFallback` tenta `WhatsAppCloud` se o paciente tem `aceita_whatsapp`, senão ou em caso de falha `SmsTwilio`; grava `lembrete_enviado_em`.
5. Em desenvolvimento, `LEMBRETES_*_DRIVER=log` troca o envio real pelo `LogCanal`.

## 5. Modelo de dados

PostgreSQL, **um único schema** ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)). As tabelas da clínica têm `tenant_id` (FK para `tenants`, indexada).

| Tabela | Conteúdo | Observações |
|--------|----------|-------------|
| `tenants` | clínicas: `nome`, `slug` (único), `timezone` | coluna `schema` removida em 2022 |
| `users` | equipe: `name`, `email`, `password`, `papel` (admin, recepcao, profissional), `tenant_id` | login do painel |
| `profissionais`, `servicos` | profissionais e serviços (duração) | |
| `disponibilidades` | faixas de horário por dia da semana | |
| `bloqueios` | folgas e férias, com `data_fim` | |
| `pacientes` | `nome`, `cpf` (**cifrado**), `cpf_hash` (HMAC), `telefone`, `email`, `senha` do app, `aceita_whatsapp` | único por (`tenant_id`, `email`) |
| `agendamentos` | paciente, profissional, serviço, `inicio`, `fim`, `status` (agendado, confirmado, cancelado, faltou, realizado), `notas_clinicas` (**cifrado**), `link_teleconsulta`, `convenio`, `lembrete_enviado_em` | |
| `anexos` | `caminho` no S3, `nome_original`, `tipo`, `tamanho` | arquivo no S3, não no banco |
| `lista_espera` | paciente, profissional/serviço opcionais, `data_desejada`, `avisado_em` | |
| `personal_access_tokens` | tokens Sanctum dos pacientes | coluna `expires_at` existe |
| `failed_jobs` | jobs que esgotaram as tentativas | `uuid` para `queue:retry` |

## 6. Interfaces públicas

| Interface | Detalhe |
|-----------|---------|
| Painel web | `GET/POST /login`, `POST /logout`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `POST /pacientes`, `/profissionais`, `/lista-espera` |
| API v1 ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md)) | `POST /api/v1/auth/token`; com `Authorization: Bearer`: `GET /api/v1/horarios`, `GET /api/v1/agendamentos` (paginado), `POST /api/v1/agendamentos` (inclui `reagendar_de`), `DELETE /api/v1/agendamentos/{id}` (404 para agendamento de outro paciente) |
| Health check | `GET /health` → `{"status":"ok"}` |
| Saídas | Meta Graph API (`/messages`, template `lembrete_consulta`, versão `v18.0` por padrão); Twilio REST; API S3; Sentry |
| CLI | `lembretes:enfileirar`, `relatorios:faltas {clinica} --mes=AAAA-MM`, `pacientes:criptografar` |

## 7. Escalabilidade

- **Aplicação sem estado local:** anexos no S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)) e sessões no Redis ([ADR-012](adrs/ADR-012-sessoes-no-redis.md)) permitem várias instâncias atrás do balanceador.
- **Trabalho assíncrono isolado:** envio de lembretes no `worker` ([ADR-005](adrs/ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md)); o `scheduler` só seleciona e enfileira. Workers podem ser multiplicados; o lock no cache e a checagem de `lembrete_enviado_em` evitam duplicidade.
- **Deploy independente do número de clínicas:** uma migration por deploy ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Limites conhecidos:** um único PostgreSQL (limite de conexões do RDS citado em 2022); `lembretes:enfileirar` percorre todas as clínicas em sequência a cada 10 min; Redis concentra fila, sessão e cache; busca de paciente no banco (a alternativa Meilisearch foi testada e revertida em 2023).

## 8. Segurança

- **Isolamento entre clínicas:** lógico, por escopo global Eloquent e `tenant_id` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)), coberto por `tests/Feature/Tenancy`.
- **Dados sensíveis:** `cpf` e `notas_clinicas` cifrados com a `APP_KEY` (cast `encrypted`); busca por CPF via HMAC-SHA256 com `CPF_HASH_KEY` separada ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)); `cpf`, `cpf_hash` e `senha` ocultos na serialização.
- **Autenticação:** painel por sessão (senha com hash bcrypt, CSRF); API por token opaco Sanctum, revogável ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-sanctum.md)); throttle de 60 req/min na API.
- **Anexos:** bucket privado; download só por URL pré-assinada de 10 min; upload limitado a 10 MB e a `pdf,jpg,jpeg,png,txt`.
- **(produção, segundo os rastros)** criptografia em repouso no RDS e no bucket; role da aplicação só com put/get no bucket.

## 9. Observabilidade

- **Erros:** Sentry (`sentry/sentry-laravel` 4, `Integration::captureUnhandledException` no `Handler`); `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example` (sem tracing de performance).
- **Logs:** `LOG_CHANNEL=stderr` no `.env.example` (logs no stdout do container); falhas de canal de lembrete em `warning`; mudanças de status e avisos da lista de espera em `info` ([ADR-015](adrs/ADR-015-evento-de-dominio-para-mudanca-de-status-do-agendamento.md)).
- **Saúde:** `GET /health` (não verifica banco nem Redis); healthchecks de compose para `postgres`, `redis` e `app`.
- **Filas:** `failed_jobs` e `queue:retry`.
- **Não encontrado no repositório:** métricas, dashboards e alertas (o alerta de volume no Sentry citado no postmortem não é verificável aqui).

## 10. Riscos

Riscos observados no código e nas fontes. Não fazem parte das ADRs, que só registram o que foi decidido.

| # | Risco | Evidência | Impacto |
|---|-------|-----------|---------|
| R1 | Tokens Sanctum não expiram | `config/sanctum.php` com `'expiration' => null`, apesar da coluna `expires_at` (2023) | token de celular perdido vale até ser revogado manualmente |
| R2 | Isolamento depende da aplicação; código fora do escopo global | `DB::table` em `CriptografarDadosPacientes`; `EnfileirarLembretes` e o job rodam sem `TenantContext` ativo (o escopo não filtra no worker); `tenant_id` criado como `nullable` | uma consulta nova sem filtro pode expor dados de outra clínica |
| R3 | Papéis de usuário sem autorização | `User::papel` existe, mas nenhuma rota ou controller verifica o papel | recepção e profissional têm os mesmos acessos que o admin |
| R4 | Redis concentra fila, sessões, cache e locks | `.env.example`: `QUEUE_CONNECTION`, `SESSION_DRIVER` e `CACHE_DRIVER` = `redis` | indisponibilidade derruba login e lembretes juntos |
| R5 | Listeners síncronos na mudança de status | `EventServiceProvider`; listeners sem `ShouldQueue` | falha num listener afeta o cancelamento |
| R6 | Lista de espera não avisa o paciente | `AvisarListaEspera` só grava `avisado_em` e escreve log | expectativa funcional não atendida |
| R7 | Chave de exemplo para `CPF_HASH_KEY` | `.env.example` traz um valor preenchido | se copiada para produção, o hash do CPF fica com chave conhecida |
| R8 | Dependência de provedores de mensagem e versão fixa da Graph API | `config/lembretes.php` (`v18.0`); instabilidade do Twilio em 2024-03 | lembretes atrasados ou repetidos |
| R9 | Documentação e deploy fora do repositório | `docs/ARQUITETURA.md` de 2019; pipeline de deploy não versionada | agentes e pessoas novas tratam o legado como vigente |
| R10 | Seleção sequencial de lembretes | `EnfileirarLembretes` percorre todas as clínicas a cada 10 min | o tempo cresce com o número de clínicas, como em 2020 |
| R11 | Health check superficial | `/health` não toca banco nem Redis | o balanceador mantém instâncias sem dependências |
