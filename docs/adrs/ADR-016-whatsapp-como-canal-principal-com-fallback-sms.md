# ADR-016: WhatsApp (Cloud API da Meta) como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado, Beatriz Nogueira
- **Relações:** supersedes [ADR-007](ADR-007-lembretes-por-sms-via-twilio.md); depends on [ADR-006](ADR-006-interface-canal-lembrete.md)

## Contexto e problema

Desde 2020 os lembretes saíam por SMS ([ADR-007](ADR-007-lembretes-por-sms-via-twilio.md)). As clínicas pediam WhatsApp desde então ("eu peço isso desde 2020", Helena). Um piloto em 40 clínicas em julho e agosto de 2023 mediu queda das faltas de 18% para 11%.

## Opções consideradas

1. **Continuar só no SMS.** Descartada: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (Rafael).
2. **WhatsApp por um BSP (Business Solution Provider).** Descartada: "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana).
3. **WhatsApp direto pela Cloud API da Meta**, com SMS como fallback.

## Decisão

Opção 3, anunciada em 2023-09-12 para todas as clínicas. "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

- O WhatsApp só é usado para paciente com `aceita_whatsapp` marcado (opt-in no cadastro do painel; no app, "na próxima versão").
- Sem aceite, ou se a mensagem falhar, sai SMS como antes.
- Implementação: `WhatsAppCloud` como mais uma implementação de `CanalLembrete` ([ADR-006](ADR-006-interface-canal-lembrete.md)) e `CanalComFallback` tentando os canais na ordem de `config('lembretes.canais')` = `['whatsapp', 'sms']`.

## Consequências

### Positivas

- Faltas caíram de 18% para 11% nas clínicas do piloto.
- Sem intermediário adicional guardando dados de paciente; custo sem margem de BSP.
- O job de envio quase não mudou (efeito da [ADR-006](ADR-006-interface-canal-lembrete.md)).

### Negativas

- Dependência da Meta (templates aprovados, versão da Graph API fixada em `v18.0` por padrão em `config/lembretes.php`).
- Dois provedores externos para operar (Meta e Twilio).
- O canal de e-mail ficou sem uso na cadeia e foi removido em `5b4aca3` (2023-12-05); no HEAD não há lembrete por e-mail.

## Evidências

- Commits: `174d1ba` (2023-09-05, "canal de whatsapp pela cloud api"), `e1dc55f` (2023-09-06, opt-in de whatsapp no cadastro), `16d93d2` (2023-09-12, "whatsapp como canal principal com fallback para sms"), `0e38e8f` (2023-09-19, testes do fallback), `5b4aca3` (2023-12-05, remove canal de e-mail).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12), `contexto/slack/arquitetura.md` (2020-03-10).
