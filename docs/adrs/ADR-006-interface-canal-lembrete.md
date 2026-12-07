# ADR-006: Interface `CanalLembrete` para desacoplar o envio de lembretes do meio de envio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, Juliana Prado, Marcos Teixeira
- **Relações:** depends on [ADR-005](ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md)

## Contexto e problema

Em março de 2020 as clínicas relataram que pacientes não liam o e-mail de lembrete (faltas a 22% na Odonto Vila Mariana em fevereiro). Decidiu-se adotar SMS ([ADR-007](ADR-007-lembretes-por-sms-via-twilio.md)), e Helena pediu: "um dia vai ter WhatsApp, deixa preparado". O job `EnviarLembreteAgendamento` ([ADR-005](ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md)) enviava e-mail diretamente.

## Opções consideradas

1. **O job chama diretamente o provedor do canal** (por exemplo, o Twilio).
2. **Uma interface `CanalLembrete`** com `enviar($paciente, $mensagem)`, da qual e-mail, SMS e futuros canais são implementações.

## Decisão

Opção 2. "o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela. O SMS é outra implementação. quando vier whatsapp é só mais uma" (Rafael, #arquitetura, 2020-03-10). A escolha do canal ficaria "por enquanto simples: um canal pra todo mundo, configurado no .env".

A opção 1 não foi discutida como alternativa explícita; ela aparece só como o que o Rafael pediu para não fazer.

## Consequências

### Positivas

- Em 2023 o WhatsApp entrou "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job"; "a interface de 2020 se pagou" (#geral, 2023-09-12) — ver [ADR-016](ADR-016-whatsapp-como-canal-principal-com-fallback-sms.md).
- Permitiu um canal `LogCanal` para desenvolvimento (`8e6ba6a`) e testes dos canais isolados (`4c4d6a8`, `0e38e8f`).

### Negativas

- Uma camada de abstração a mais (interface, fábrica, decorator de log).
- Canal único para todas as clínicas, configurado no `.env`: não há escolha de canal por clínica.

## Evidências

- Commits: `850b301` (2020-03-10, "interface de canal pros lembretes"), `8e6ba6a` (2020-07-08, canal log em dev), `16d93d2` (2023-09-12, cadeia com fallback).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php` (criado em `850b301`, removido em `5b4aca3`), `app/Lembretes/Canais/LogCanal.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Jobs/EnviarLembreteAgendamento.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10), `contexto/slack/geral.md` (2023-09-12).
