# ADR-001: Monólito em PHP/Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado (desenvolvedora), Helena Duarte (CEO)
- **Relações:** relates to [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)

## Contexto e problema

A Horalis começou como um MVP para três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar), com prazo **inegociável de três meses**: as parceiras começariam a pagar mensalidade em julho de 2019. O escopo era agenda por profissional, cadastro de pacientes, marcação/cancelamento pela recepção, lembrete por e-mail e relatório simples. App do paciente estava fora do MVP.

Era preciso escolher a stack e a forma de construir o sistema.

## Opções consideradas

1. **Monólito PHP/Laravel com views Blade renderizadas no servidor**, sem front-end separado.
2. **Back-end em Node com SPA em React.**

## Decisão

Opção 1: um monólito em PHP com Laravel e telas em Blade, sem front-end separado nem build de JavaScript. O scaffold de front-end (Vue, Sass, webpack.mix) foi removido no mesmo dia em que o projeto foi criado.

Motivos registrados na ata do kickoff:

- o time (Rafael e Juliana) domina PHP e Laravel e já entregou projetos assim;
- com três meses de prazo, não havia espaço para aprender stack nova nem para manter dois projetos (API + front);
- as telas do MVP são formulários e listagens, sem necessidade de interface muito dinâmica.

A opção 2 foi descartada porque ninguém do time tinha experiência real com Node + React e o prazo não comportava a curva de aprendizado. Rafael registrou que "pode fazer sentido rever no futuro se houver app ou front mais rico".

## Consequências

### Positivas

- MVP entregue no prazo: "MVP no ar pras três parceiras" em 2019-07-01 (#arquitetura).
- Um único projeto, um único deploy e uma única base de código para o time pequeno.
- Quando o app do paciente surgiu (2021), a API foi construída dentro do mesmo monólito ([ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)), reaproveitando models e regras.
- O monólito acompanhou o framework por quatro upgrades maiores (Laravel 5.8 → 6 → 8 → 9 → 10) sem mudança de arquitetura.

### Negativas

- Interface limitada a páginas renderizadas no servidor; qualquer interação mais rica exige JavaScript avulso.
- Todo o sistema (painel, API, comandos, worker) escala como uma unidade só.
- O plano de "separar a agenda num microsserviço em 2020", registrado em `docs/ARQUITETURA.md`, nunca foi executado; no HEAD o sistema continua um monólito.

## Evidências

- Commits: `c5c258b` (2019-04-01, "projeto inicial (laravel 5.8)"), `92b00f0` (2019-04-01, "remove frontend do skeleton, vamos de blade puro"), `40d1dc9` (2023-07-11, upgrade para Laravel 10 e PHP 8.2).
- Arquivos: `composer.json`, `routes/web.php`, `resources/views/agenda/index.blade.php`, `public/css/painel.css`, `webpack.mix.js` (removido em `92b00f0`).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2), `docs/ARQUITETURA.md` (seção "Visão geral"), `contexto/slack/arquitetura.md` (2019-07-01).
