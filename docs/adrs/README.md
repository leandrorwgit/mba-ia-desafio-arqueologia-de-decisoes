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

- **Laravel 10 / PHP 8.2 (40d1dc9, `composer.json`)**: não introduz decisão estrutural, pois o Slack registra upgrade somente de dependências sem mudança externa na API; é evidente como atualização de versão no histórico e não é estável como escolha arquitetural independente, podendo evoluir em upgrades rotineiros.
- **Meilisearch / Scout (a08461f, `contexto/slack/geral.md`)**: foi piloto de busca, não estrutura estável; o período e a reversão são evidentes no Slack e nos commits `307e564` e `c99efbb`; não se tornou componente duradouro.
- **Laravel Pint (d179407, `contexto/slack/geral.md`)**: formatador não estrutural para arquitetura de runtime; a troca é evidente no commit e no Slack, mas a ferramenta/convenção é revisável e não constitui decisão estável de arquitetura.
- **Timeout e tentativas do worker (83763e2, `contexto/slack/arquitetura.md`)**: são parâmetros operacionais, não uma estrutura do sistema; incidente e ajuste são evidentes no rastro, e os valores são deliberadamente revisáveis, portanto não estáveis como decisão arquitetural.
- **Compose aguardar Postgres e rodar migrations (eff7ee9, `docker-compose.yml`)**: conveniência de inicialização local, não estrutura de produção; o comportamento é evidente no commit, mas é específico do ambiente de desenvolvimento e revisável, sem estabilidade arquitetural.
- **Postgres 16 (c83bd4a, `docker-compose.yml`)**: atualização da versão do container local, não mudança estrutural no desenho; o bump é evidente no commit, mas versões mudam por manutenção e não formam decisão arquitetural estável.
