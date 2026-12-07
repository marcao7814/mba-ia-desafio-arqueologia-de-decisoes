# ADR-009: Autenticação da API com tokens opacos do Laravel Sanctum em vez de JWT

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:** depends on [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)

## Contexto e problema

A API `/api/v1` ([ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)) precisava autenticar pacientes no app. Requisito levantado pela Juliana: poder derrubar o acesso — "paciente perde o celular, clínica bloqueia o paciente, como derruba o token?".

## Opções consideradas

1. **JWT com `tymon/jwt-auth`** (proposta da Beatriz, que usava no emprego anterior), com revogação por blacklist no cache ou token curto com refresh.
2. **Laravel Sanctum:** token opaco guardado no banco.

## Decisão

Opção 2, com um token por dispositivo. Motivos (#arquitetura, 2021-02-17):

- revogar JWT stateless exige blacklist ou refresh — "aí a gente reinventa sessão em cima de jwt" (Rafael); com Sanctum, "revogar é apagar a linha";
- "é oficial do laravel, menos uma dependência de terceiro" (Beatriz).

## Consequências

### Positivas

- Revogação simples (apagar o registro em `personal_access_tokens`).
- Sem dependência de terceiros para autenticação; o pacote evoluiu junto com o framework.

### Negativas

- Cada requisição autenticada consulta o banco para validar o token.
- Na época do schema por clínica, a tabela de tokens ficava no schema da clínica e exigia que o app mandasse o slug no login e no header `X-Clinica` (#arquitetura, 2021-02-18). Com o schema único ([ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)), a clínica passou a ser identificada pelo dono do token (`9356b12`).
- No HEAD, `config/sanctum.php` mantém `'expiration' => null`, apesar da coluna `expires_at` adicionada em 2023 (`2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`): os tokens não expiram por tempo (risco registrado no HLD).

## Evidências

- Commits: `4381c6b` (2021-03-02, "feat(api): instala sanctum"), `e75f608` (2021-03-04, "login do paciente por token"), `9356b12` (2022-07-12, "tenant identificado pelo dono do token").
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
