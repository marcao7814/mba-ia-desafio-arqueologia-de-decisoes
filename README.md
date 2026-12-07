# Horalis: arqueologia de decisões

Reconstrução das decisões arquiteturais da Horalis (2019–2025) e do retrato da arquitetura atual, a partir do código, do histórico do git e dos rastros deixados pelo time. A regra do trabalho foi uma só: **o que não tem prova não entra; o que as fontes não respondem vira Needs Input**.

O enunciado original do desafio está no commit `683762f` ([ver no repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md)).

## Como navegar a entrega

Ordem sugerida de leitura:

1. **[docs/adrs/README.md](docs/adrs/README.md)**: índice das 16 ADRs, linha do tempo, grafo de relações (Mermaid) e os candidatos que avaliei e deixei de fora pela regra dos 3 Es.
2. **[docs/adrs/](docs/adrs/)**: as ADRs `ADR-001` a `ADR-016`, em MADR, cada uma com commits, arquivos e rastros citados. Comece pelas que mudaram o sistema: [ADR-002](docs/adrs/ADR-002-isolamento-por-schema-por-clinica.md) → [ADR-013](docs/adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-em-nivel-de-campo.md) → [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md).
3. **[docs/HLD.md](docs/HLD.md)**: a Horalis como está no HEAD, com links para as ADRs vigentes e a seção de riscos.
4. **[docs/c4/](docs/c4/)**: [C1 contexto](docs/c4/horalis-c1.puml), [C2 containers](docs/c4/horalis-c2.puml) e [C3 componentes](docs/c4/horalis-c3.puml), em PlantUML com a biblioteca C4 padrão.

Fontes usadas (não alteradas): código e `docker-compose.yml`, `git log` completo (163 commits), `docs/ARQUITETURA.md` (2019), `docs/postmortems/2022-04-12-deploy-travado.md` e `contexto/` (atas, e-mail da DPO, Slack `#arquitetura` e `#geral`).

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| **Claude Code** (extensão do VS Code, modelo Claude Opus) | Agente principal: clonou o repositório com histórico completo, leu o `git log`, `git show --stat` dos commits candidatos, os rastros e o código do HEAD; propôs o mapa de decisões; redigiu ADRs, índice, HLD e C4; rodou o script de verificação de evidências. |
| **Shell (Git Bash) conduzido pelo agente** | `git log --reverse`, `git show`, `git cat-file -e` e `git log main -- <caminho>` para conferir cada hash e caminho citado. |
| **PlantUML (`-checkonly`)** | Validação de sintaxe dos três diagramas C4. |

A IA escreveu rápido; o meu trabalho foi decidir o que investigar, recusar porquês sem fonte e conferir cada afirmação contra o git e os rastros.

## Como organizei o trabalho

1. **Clone completo e linha do tempo.** Clone sem `--depth` e `git log --reverse --date=short` dos 163 commits, para ter a cronologia antes de ler qualquer rastro.
2. **Rastros, começando pelo `contexto/LEIA-ME.md`.** Ele avisa que o material está incompleto, que há decisões que "aparecem só depois de tomadas" e que "as pessoas falam de memória". Isso virou critério: Slack é fonte, não verdade.
3. **Mapa de candidatos.** Cruzei commits que mudam estrutura (pastas, containers, dependências, migrations) com as discussões. Cada candidato recebeu: data, commits, rastro do porquê (ou ausência dele), alternativas citadas, relações.
4. **Filtro dos 3 Es.** Separei decisões (estruturais, evidentes, estáveis) de ajustes, upgrades, experimentos revertidos e processos. Os descartados foram para o índice com justificativa.
5. **ADRs em ordem cronológica**, uma decisão por arquivo, com Needs Input onde faltou porquê ou alternativa, e a divergência de motivo da unificação do banco registrada na ADR-014.
6. **Verificação mecânica das evidências** (script abaixo) antes de seguir.
7. **HLD a partir do HEAD**, lendo `routes/`, `app/`, `config/`, migrations e `docker-compose.yml`; o que só existe em produção veio dos rastros e está marcado assim.
8. **C4** derivado do HLD (C1 → C2 → C3), validado com `-checkonly`.
9. **README** por último.

## Prompts que usei

Prompt de investigação do mapa de decisões:

```text
Leia o git log completo (--reverse, com data e autor) e os arquivos de contexto/,
docs/ARQUITETURA.md e docs/postmortems/. Monte uma tabela de candidatos a decisão
arquitetural com: data, commits (hash curto), arquivos tocados, rastro que explica
o porquê (arquivo + data da mensagem) e alternativas citadas. Regras:
- não infira motivo que não esteja escrito numa fonte; se não houver, escreva "Needs Input";
- se duas fontes discordarem do motivo, liste as duas com data e autor;
- marque se a decisão ainda vale no HEAD ou foi desfeita, e por qual commit.
```

Prompt para redigir cada ADR (adaptado do gerador de ADRs do curso, que traduz status e não cita commits):

```text
Escreva a ADR-NNN em MADR, em português, sobre UMA decisão: <decisão>.
Metadados: Status (Accepted|Superseded|...) e Data AAAA-MM-DD, em inglês os status,
os termos de relação (supersedes, superseded by, depends on, relates to) e "Needs Input".
A data tem que ser a de um commit ou rastro que você vai citar.
Seções: Contexto e problema, Opções consideradas, Decisão, Consequências (Positivas,
Negativas) e Evidências (commits com hash, arquivos, rastros).
Cite literalmente a fonte de cada motivo. Não registre opinião sobre a decisão:
riscos vão para o HLD.
```

Prompt de verificação das evidências (rodado depois de cada lote de ADRs):

```text
Para cada docs/adrs/ADR-*.md, extraia todo hash e todo caminho entre crases.
Rode git cat-file -e <hash>^{commit} e git log main --oneline -- <caminho>.
Liste só o que falhar. Depois confira se toda relação dos metadados aparece
no Mermaid do índice e vice-versa.
```

## Onde a IA errou e como percebi

1. **Motivo inventado para a migração para a AWS.**
   - *O que a IA afirmou:* no rascunho da ADR-010, o contexto dizia que a Horalis saiu da VPS porque ela "não aguentava mais", citando o Postgres apertado à tarde e o disco em 85%. Lido de relance, parecia bem fundamentado.
   - *Como percebi:* desconfiei porque o texto não citava nenhuma mensagem sobre a migração em si. Perguntei de onde vinha esse motivo e fui atrás das datas no `contexto/slack/arquitetura.md`. Os dois fatos existem, mas são de 2020-02-12 (discussão da fila) e 2020-05-06 (limpeza de backups), mais de um ano antes, e nenhum fala em sair da VPS. A migração só aparece em 2021-06-07, já concluída ("a migração da VPS pra AWS terminou na sexta"), sem discussão anterior. No git, o primeiro rastro é o `69b2887` (2021-05-11, Rafael Lima, "configuração para rodar atrás do load balancer"). Abri o diff com `git show 69b2887`: ele passa `$proxies` para `'*'` em `app/Http/Middleware/TrustProxies.php` e troca `LOG_CHANNEL` de `daily` para `stderr` no `.env.example`, os dois ajustes típicos de quem sai de um servidor único para containers atrás de balanceador. Mas a mensagem fala só do balanceador e não cita AWS nem motivo. O próprio `contexto/LEIA-ME.md` avisa que "há decisões que aparecem só depois de tomadas".
   - *Correção:* a IA tinha juntado dois fatos verdadeiros numa causa que nenhuma fonte afirma. Pedi para reescrever: a ADR-010 mantém os sinais de 2020 como contexto, diz explicitamente que eles **não** foram adotados como motivo e marca como Needs Input o motivo, as alternativas e quem decidiu. O `69b2887` ficou como evidência da data em que a infraestrutura nova começa a aparecer, não do porquê.

2. **Economia de RDS como motivo da unificação do banco.** Lendo o `#geral`, a frase "a unificação do banco foi pra economizar no RDS" (Helena, 2023-10-17, confirmada pelo Thiago) é convincente. A ata de 2022-05-20 diz o contrário com todas as letras: "Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy". Correção: a ADR-014 adota a ata (contemporânea, escrita por participante, com opções e critérios) e registra a divergência.

3. **POC do Meilisearch como ADR "Rejected".** O rascunho tratava o teste de Scout + Meilisearch (`a08461f` … reverts de 2023-06-06) como uma ADR com status Rejected. Pela regra dos 3 Es, falha em "estável": foi um experimento de duas semanas, revertido por inteiro, e nada dele existe no HEAD. Correção: saiu das ADRs e foi para a lista de candidatos descartados no índice.

4. **Relação fantasma no grafo.** Na ADR-013, a linha de metadados dizia "nenhuma declarada (é pré-condição de [ADR-014](...))". Um link na linha de relações seria lido como relação sem termo válido e sem seta correspondente no Mermaid. A checagem de coerência entre metadados e grafo apontou o problema; a linha passou a não ter link, e a dependência fica só na ADR-014 (`depends on`).

5. **Arquitetura de 2019 lida como atual.** O `docs/ARQUITETURA.md` descreve `DefinirSchemaTenant`, `tenants:migrate`, disco local, sessão em arquivo, VPS, `lembretes:enviar` e "API GraphQL". Conferindo no HEAD, nada disso existe (`827b1b7` removeu o schema por clínica; a API é REST em `routes/api.php`). O HLD foi escrito só a partir do código atual, e o abandono do GraphQL ficou como Needs Input na ADR-008.

## Verificação

```bash
# evidências citadas nas ADRs
for f in docs/adrs/ADR-*.md; do
  grep -oE '`[0-9a-f]{7}`' "$f" | tr -d '`' | sort -u |
    while read h; do git cat-file -e "$h^{commit}" || echo "hash inválido: $f $h"; done
done

# restrições do desafio
git merge-base --is-ancestor 683762f main && echo "base preservado"
git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'

# diagramas
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```
