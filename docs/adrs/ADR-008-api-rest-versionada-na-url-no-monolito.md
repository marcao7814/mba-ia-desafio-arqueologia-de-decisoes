# ADR-008: API REST para o app do paciente, versionada na URL (`/api/v1`), dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Marcos Teixeira, Juliana Prado
- **Relações:** relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto e problema

Em fevereiro de 2021 foi fechado o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então "tudo blade" ([ADR-001](ADR-001-monolito-laravel-com-blade.md)); o app precisava de uma API.

Restrição levantada pela Beatriz: "app de loja não dá pra forçar atualização, tem paciente que vai ficar meses com a versão velha instalada. então a gente não pode quebrar contrato".

## Opções consideradas

1. **REST com a versão na URL (`/api/v1/...`)**, morando no mesmo monólito, em `routes/api.php`.
2. **Versão no header** (sugestão do Marcos: "não seria mais 'correto'?").
3. **GraphQL:** o `docs/ARQUITETURA.md` de 2019 previa "App do paciente em React Native, consumindo uma API GraphQL". **Needs Input:** não há nas fontes nenhuma discussão sobre por que o GraphQL foi abandonado; a conversa de 2021 já parte de REST.

## Decisão

Opção 1. Na URL "é mais fácil de enxergar no log e de rotear. e no app é só a base url" (Beatriz); Rafael: "vai de URL. simples". Se o contrato mudar muito, "vira /api/v2 e a v1 continua viva até o pessoal atualizar". A API "mora no mesmo monolito, em routes/api.php" (Rafael). A v1 foi para produção em 2021-03-24.

## Consequências

### Positivas

- Contrato estável: "o app 3.0 continua usando /api/v1, não precisou de v2" (Beatriz, 2023-08-01); o upgrade para Laravel 10 não mudou "nada pra fora".
- Reaproveitamento dos models, das regras de agenda e do serviço de disponibilidade (`8cd4f7d`) entre painel e API.

### Negativas

- Toda evolução incompatível exige uma nova versão inteira; a regra depende de disciplina (não há teste de contrato nas fontes).
- API e painel compartilham processo e deploy: um problema no monólito derruba os dois (no incidente de 2022-04-12, `GET /api/v1/agendamentos` também deu erro 500).
- Mudanças posteriores no contrato aconteceram dentro da v1 (paginação `1cd87ff`, dados de profissional/serviço `5da94bb`, reagendamento `09c6423`), aparentemente aditivas.

## Evidências

- Commits: `4381c6b` (2021-03-02, instala sanctum), `e75f608` (2021-03-04), `c1f87bc` (2021-03-09), `5d1b376` (2021-03-11), `b267361` (2021-03-17), `4f09b9c` (2021-03-23, testes da v1).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24, 2023-07-05, 2023-08-01), `docs/ARQUITETURA.md` (seção "Próximos passos").
