# ADR-013: Criptografia em nível de campo para CPF e notas clínicas, com hash com chave para busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, Helena Duarte, por orientação de Paula Mendes (DPO)
- **Relações:** nenhuma (a dependência é declarada na ADR-014, que depende desta)

## Contexto e problema

Depois do incidente de 2022-04-12, o time passou a avaliar unificar os dados das clínicas em uma base só. Rafael e Helena consultaram a DPO. A resposta (e-mail de 2022-05-03) diz que unificar "não é proibido, mas muda o nível de proteção que hoje vem 'de graça' pela separação", e que a criptografia de disco do RDS "não basta": protege contra roubo de disco ou backup, não contra acesso pela aplicação ou uma consulta que traga registros de outra clínica.

A recepção busca pacientes por CPF o tempo todo, e um campo criptografado não pode ser pesquisado diretamente.

## Opções consideradas

1. **Só a criptografia em repouso do banco gerenciado** (já ativa): considerada insuficiente pela DPO.
2. **Criptografia em nível de campo de `cpf` e `notas_clinicas` pela aplicação, com um hash com chave do CPF para a busca.**
3. **Unificar primeiro e "criptografar depois":** explicitamente não recomendado pela DPO.

## Decisão

Opção 2, antes de qualquer unificação. Rafael respondeu em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu."

Implementação: cast `encrypted` do Laravel em `Paciente::cpf` e `Agendamento::notas_clinicas`; coluna `cpf_hash` com HMAC-SHA256 dos dígitos do CPF usando a chave `CPF_HASH_KEY`, separada da `APP_KEY`; comando para converter os dados existentes em todos os schemas.

## Consequências

### Positivas

- Quem lê a tabela diretamente vê só texto cifrado; uma consulta que escape do filtro de clínica não expõe CPF nem notas em texto claro.
- A busca por CPF continua funcionando por igualdade do hash.
- Destravou a unificação ([ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)), que a ata de 2022-05-20 condiciona a esta mudança.

### Negativas

- Não é possível buscar CPF parcial nem ordenar ou filtrar pelos campos cifrados no banco.
- Duas chaves a proteger e rotacionar (`APP_KEY` e `CPF_HASH_KEY`); perder a `APP_KEY` torna os dados ilegíveis.
- `.env.example` traz um valor de exemplo para `CPF_HASH_KEY` (risco registrado no HLD).

## Evidências

- Commits: `1be1d22` (2022-05-10, "criptografia de cpf e notas clínicas"), `98ff77d` (2022-05-12, "busca de paciente por cpf com hash"), `1896d92` (2022-05-17, comando para criptografar dados existentes), `0b019de` (2022-05-24, testes).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `config/app.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail da DPO de 2022-05-03 e resposta do Rafael de 2022-05-04), `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
