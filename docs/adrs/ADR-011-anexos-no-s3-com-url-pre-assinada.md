# ADR-011: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:** depends on [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md); relates to [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto e problema

Desde 2019 os anexos (exames e documentos) ficavam no disco local do servidor, em `storage/app/anexos`, e o download passava pelo Laravel (`docs/ARQUITETURA.md`). Em 2021-08-09 o Thiago subiu uma segunda instância da aplicação atrás do balanceador. No dia seguinte, a Clínica Movimento relatou que "o anexo sumiu": o upload caía numa instância e o download na outra (#arquitetura, 2021-08-10). A segunda instância foi retirada até a solução.

## Opções consideradas

1. **Anexos no S3, com download por URL pré-assinada (`temporaryUrl`) de poucos minutos.**
2. **Needs Input:** as fontes não registram outras alternativas avaliadas (disco compartilhado, sticky sessions no balanceador, download proxiado pela aplicação a partir do S3). A única medida alternativa foi temporária: voltar a uma instância.

## Decisão

Opção 1. "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (Rafael). Bucket com bloqueio de acesso público e criptografia, role da aplicação só com put/get (Thiago). Comando `anexos:migrar-para-s3` copiou os cerca de 41 mil arquivos existentes; os arquivos locais foram apagados após conferência das contagens (2021-08-19).

No HEAD: `ArmazenamentoAnexos` grava em `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}` no disco `s3` e gera URL temporária de 10 minutos; em desenvolvimento, o compose usa um S3 local (`adobe/s3mock`).

## Consequências

### Positivas

- A aplicação deixa de guardar arquivos em disco local e pode rodar em várias instâncias; duas instâncias voltaram ao balanceador em 2021-08-18.
- O download não ocupa o PHP: o navegador baixa direto do S3.
- Arquivo nunca público; acesso limitado no tempo.

### Negativas

- Uma URL pré-assinada vazada dá acesso ao arquivo enquanto não expira (10 minutos), sem nova checagem de login.
- Dependência de serviço externo (S3) e de um serviço equivalente no ambiente de desenvolvimento.
- Ajustes posteriores necessários: content-type (`6ac7756`), Flysystem 3 (`d83fcc2`).

## Evidências

- Commits: `72295a3` (2021-08-10, "disco s3 e serviço s3 local no compose"), `1eec607` (2021-08-11, "anexos no s3 com url temporária"), `220dd2e` (2021-08-12, comando de migração), `d7a7363` (2022-08-09, remove o comando já executado), `23ac85a` (2025-07-08, bucket criado na subida do s3 local).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`, `app/Console/Commands/MigrarAnexosParaS3.php` (removido em `d7a7363`).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19), `docs/ARQUITETURA.md` (seção "Anexos").
