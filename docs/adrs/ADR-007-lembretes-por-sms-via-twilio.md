# ADR-007: Lembretes por SMS usando o Twilio

- **Status:** Superseded
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, Juliana Prado, Marcos Teixeira
- **Relações:** depends on [ADR-006](ADR-006-interface-canal-lembrete.md); superseded by [ADR-016](ADR-016-whatsapp-como-canal-principal-com-fallback-sms.md)

## Contexto e problema

Os lembretes saíam só por e-mail. Helena conversou com seis clínicas e "todas falam a mesma coisa: paciente não lê e-mail"; a Odonto Vila Mariana mediu faltas de 22% em fevereiro de 2020. As clínicas pediam SMS e muitas pediam WhatsApp (#arquitetura, 2020-03-10).

## Opções consideradas

1. **Continuar só no e-mail**, melhorando texto e horário (por exemplo, 24h e 2h antes), proposta do Marcos.
2. **WhatsApp:** "whatsapp oficial hoje é bem burocrático" (Juliana).
3. **SMS por provedor externo (Twilio).**

## Decisão

Opção 3. Rafael: "ficar só no e-mail não resolve as faltas. vamos de SMS"; "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro". Helena descartou a opção 1: "o paciente não abre o e-mail, não é questão de horário". O SMS entrou como implementação de `CanalLembrete` ([ADR-006](ADR-006-interface-canal-lembrete.md)), com o canal escolhido no `.env` (`LEMBRETES_CANAL`, padrão `sms`). Rollout: três parceiras primeiro, depois as demais (2020-03-16).

**Needs Input:** não há registro de outros provedores de SMS comparados com o Twilio, nem dos custos avaliados (Marcos menciona "uns centavos, te mando a planilha", mas a planilha não está nas fontes).

## Consequências

### Positivas

- Canal com leitura maior que o e-mail; o link da teleconsulta passou a ir no lembrete (`b753a26`).

### Negativas

- Custo por mensagem. Em 2023, Rafael: "o SMS é o 18% do piloto. é caro por mensagem e paciente lê muito menos que whatsapp" (#geral, 2023-09-12).
- Dependência de um provedor externo: em 2024-03-11 o Twilio ficou instável e causou jobs presos e lembretes repetidos (#arquitetura, 2024-03-12).
- Telefones precisaram de normalização (`13eb367`, telefone sem DDD).
- Substituída pela [ADR-016](ADR-016-whatsapp-como-canal-principal-com-fallback-sms.md): o SMS deixa de ser o canal principal e vira fallback do WhatsApp. O `SmsTwilio` continua no HEAD nessa função.

## Evidências

- Commits: `8aad430` (2020-03-12, "canal de sms (twilio)"), `ecca671` (2020-03-16, "config dos lembretes no env"), `13eb367` (2020-09-09), `16d93d2` (2023-09-12).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `app/Lembretes/Telefone.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16, 2024-03-12), `contexto/slack/geral.md` (2023-09-12).
