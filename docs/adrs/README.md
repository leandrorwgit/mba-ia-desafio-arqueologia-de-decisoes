# Decisões arquiteturais

## Linha do tempo

| ADR | Decisão | Status | Data |
|---|---|---|---|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito Laravel com Blade | Accepted | 2019-04-02 |
| [ADR-002](ADR-002-schema-por-clinica.md) | Um schema por clínica | Superseded | 2019-04-02 |
| [ADR-003](ADR-003-lembretes-em-fila-redis.md) | Lembretes em fila Redis | Accepted | 2020-02-12 |
| [ADR-004](ADR-004-api-rest-v1-com-sanctum.md) | API REST v1 com Sanctum | Accepted | 2021-02-17 |
| [ADR-005](ADR-005-hospedagem-na-aws.md) | Hospedagem na AWS | Accepted | 2021-06-04 |
| [ADR-006](ADR-006-anexos-s3-e-sessoes-redis.md) | Anexos no S3 e sessões Redis | Accepted | 2021-08-10 |
| [ADR-007](ADR-007-criptografia-de-cpf-e-notas.md) | Criptografia de CPF e notas clínicas | Accepted | 2022-05-03 |
| [ADR-008](ADR-008-schema-unico-com-tenant-id.md) | Schema único com tenant_id | Accepted | 2022-05-20 |
| [ADR-009](ADR-009-whatsapp-com-fallback-sms.md) | WhatsApp com fallback SMS | Accepted | 2023-09-12 |

## Relações

```mermaid
graph TD
  ADR002[ADR-002 Schema por clínica] -->|superseded by| ADR008[ADR-008 Schema único com tenant_id]
  ADR008[ADR-008 Schema único com tenant_id] -->|depends on| ADR007[ADR-007 Criptografia de CPF e notas]
```

## Candidatos avaliados sem ADR

- **Laravel 10 / PHP 8.2 (40d1dc9, `composer.json`)**: atualização de versão de stack, mas o Slack registra que foi somente dependência sem mudança de API; não há evidência de escolha estrutural nova, evidente como atualização de versão e estável como diretriz de arquitetura.
- **Meilisearch / Scout (a08461f, `contexto/slack/geral.md`)**: piloto explicitamente temporário por duas semanas e revertido em 06/06/2023; não foi estável nem se tornou parte estrutural.
- **Laravel Pint (d179407, `contexto/slack/geral.md`)**: ferramenta de formatação, não estrutura do sistema; mudança evidente no histórico e sujeita a convenção de equipe.
- **Timeout e tentativas do worker (83763e2, `contexto/slack/arquitetura.md`)**: ajuste operacional motivado por incidente e parâmetros revisáveis; não define estrutura de componentes.
- **Compose aguardar Postgres e rodar migrations (eff7ee9, `docker-compose.yml`)**: conveniência do ambiente de desenvolvimento, não arquitetura de produção.
- **Postgres 16 (c83bd4a, `docker-compose.yml`)**: atualização de versão do container local; não há rastro de decisão estrutural.


