# ADR-004: Envio síncrono dos lembretes dentro de um comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-04
- **Decisores:** Rafael Lima, Juliana Prado
- **Relações:** superseded by [ADR-005](ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md)

## Contexto e problema

O escopo do MVP incluía "lembrete do atendimento para o paciente por e-mail". No kickoff ficou registrado apenas "Lembretes: comando agendado no cron (detalhes com a Juliana)". Era preciso definir como os lembretes seriam disparados.

## Opções consideradas

1. **Comando Artisan agendado (`lembretes:enviar`) que seleciona e envia os e-mails na própria execução, de forma síncrona.**
2. Envio assíncrono por fila. Rafael menciona a alternativa só implicitamente ("por enquanto síncrono mesmo, são 3 clínicas"); não há registro de que tenha sido avaliada em detalhe.

## Decisão

Opção 1. O comando `lembretes:enviar` roda a cada 10 minutos pelo scheduler do Laravel (cron chamando `schedule:run` a cada minuto), busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail pelo SMTP configurado e grava `lembrete_enviado_em`.

Motivo registrado: volume pequeno. "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, #arquitetura, 2019-06-03).

## Consequências

### Positivas

- Implementação simples, sem infraestrutura adicional.
- A coluna `lembrete_enviado_em` continua sendo usada no HEAD para não reenviar lembretes.

### Negativas

- O tempo de execução cresceu com o número de clínicas. Em 2020-02-10, o comando levou 14 minutos; como o cron o chama a cada 10, duas execuções se sobrepuseram e pacientes receberam o lembrete duas ou três vezes (#arquitetura, 2020-02-11).
- Uma conexão SMTP por e-mail, com o SMTP da VPS lento à tarde.
- Substituída pela fila com worker dedicado ([ADR-005](ADR-005-fila-redis-e-worker-dedicado-para-lembretes.md)).

## Evidências

- Commits: `2187466` (2019-06-04, "lembrete de consulta por email"), `4115d91` (2019-07-05, não mandar lembrete para cancelado), `d79772d` (2020-02-17, "lembretes:enviar vira lembretes:enfileirar").
- Arquivos: `app/Console/Commands/EnviarLembretes.php` e `app/Mail/LembreteConsulta.php` (criados em `2187466`), `app/Console/Kernel.php`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2), `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11), `docs/ARQUITETURA.md` (seção "Lembretes").
