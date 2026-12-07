# ADR-014: Schema único com coluna `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:** supersedes [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md); depends on [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)

## Contexto e problema

Em 2022-04-12, o deploy da release 2.14 rodou `tenants:migrate` em 380 schemas por cerca de 5h30; clínicas ainda não migradas ficaram com erro 500 no painel, na API e nos lembretes. O postmortem criou a ação "Avaliar o modelo de multi-tenancy (responsável: Rafael)".

A reunião de 2022-05-20 definiu dois problemas que qualquer opção precisava resolver:

1. o tempo de migration cresce com o número de clínicas (380 na época, previsão de mais de 600 até o fim de 2023);
2. durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Opções consideradas

1. **(a) Manter schema por clínica, com migrations em paralelo por schema.** Protótipo da Juliana: 8 processos reduziriam 5h30 para cerca de 50 min. Descartada: "só reduz o tempo; não muda a natureza do problema" — o tempo continua crescendo, o estado misto continua, e índices em paralelo podem derrubar o desempenho para todos (Thiago).
2. **(b) Um banco por clínica.** Descartada: piora a migração (380 bancos) e a gestão de conexões, com o limite de conexões do RDS "já é uma preocupação hoje".
3. **(c) Schema único com Row Level Security do Postgres.** Descartada: conflita com o pool de conexões (risco de uma requisição herdar a variável de sessão da anterior e enxergar outra clínica) e ninguém do time domina RLS. "Pode ser revisitada se o time ganhar experiência."
4. **(d) Schema único com coluna `tenant_id` e escopo global na aplicação.** Proposta do Rafael e do Marcos.

## Decisão

Opção (d). Todas as tabelas da clínica ganham `tenant_id`; a trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação; o middleware `IdentificarTenant` define a clínica da requisição a partir do usuário logado (ou do dono do token, na API); os jobs carregam o tenant; o `tenants:migrate` deixa de existir e volta o `php artisan migrate` normal.

Motivo: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto."

**Condição:** a unificação só começa depois da criptografia de campos em produção ([ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)).

Execução: janela de sábado concluída em 2022-06-25/26 ("janela de sábado concluída, contagens batendo em todas as tabelas", Thiago, 2022-06-27); remoção do código de schema por clínica em `827b1b7` (2022-06-28).

## Divergência entre fontes sobre o motivo

- **Ata de 2022-05-20 (Notion, redigida por Marcos Teixeira):** o motivo é o deploy (tempo de migration e estado misto). A redução de conexões e a possibilidade de uma instância de RDS menor são citadas como "efeito colateral bem-vindo" e, textualmente, "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- **#geral, 2023-10-17:** Helena afirma "a unificação do banco foi pra economizar no RDS", e Thiago responde "sim, a conta caiu bastante depois disso"; a frase foi para um slide do conselho.

**Fonte adotada: a ata.** Ela é contemporânea à decisão, foi escrita por um participante da reunião, registra as opções e os critérios, e antecipa e rejeita exatamente a leitura econômica. A mensagem de 2023 é posterior (17 meses), escrita de memória num contexto de apresentação comercial, e a resposta do Thiago confirma o efeito (a conta caiu), não o motivo. O LEIA-ME de `contexto/` também alerta que "as pessoas falam de memória".

## Consequências

### Positivas

- Uma migration por deploy, independentemente do número de clínicas (900 clínicas ativas em 2025-02-03), sem estado misto.
- Menos conexões e metadados; a conta de RDS caiu depois da migração (efeito colateral, não motivo).
- Testes de isolamento entre clínicas na suíte (`f61f605`, `e5cb391`).

### Negativas

- O isolamento passa a depender da aplicação: uma consulta fora do escopo global (`DB::table`, SQL cru, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigação combinada: testes de isolamento e revisão obrigatória desses usos — no HEAD, `EnfileirarLembretes` e `CriptografarDadosPacientes` consultam fora do contexto de tenant (risco registrado no HLD).
- A separação física deixa de existir; o peso dos dados sensíveis aumenta (mitigado por [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md)).
- Regressão introduzida na reescrita do `lembretes:enfileirar` durante a unificação: comparação de horário em UTC fez lembretes saírem 3 horas adiantados até o hotfix de 2022-11-08 (`81c9949`).

## Evidências

- Commits: `396964c` (2022-06-07, escopo global de tenant nos models), `e75b0d0` (2022-06-08, middleware `IdentificarTenant`), `08fab1a` (2022-06-09, tabelas no schema public com `tenant_id`), `f60eb60` (2022-06-14, comando para copiar dados dos schemas), `f61f605` (2022-06-21, testes de isolamento), `827b1b7` (2022-06-28, remove schema por clínica), `9356b12` (2022-07-12, tenant pelo dono do token).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `app/Console/Commands/UnificarSchemas.php` (removido em `d7a7363`).
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`, `docs/postmortems/2022-04-12-deploy-travado.md`, `contexto/emails/2022-05-03-dpo-criptografia.md`, `contexto/slack/arquitetura.md` (2022-05-20, 2022-06-27), `contexto/slack/geral.md` (2022-11-08, 2023-10-17).
