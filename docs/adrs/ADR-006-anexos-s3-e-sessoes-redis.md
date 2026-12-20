# ADR-006: Anexos no S3 e sessões Redis

- Status: Accepted
- Data: 2021-08-10

## Contexto
Ao subir uma segunda instância em 10/08/2021, anexos e sessões locais ficaram indisponíveis quando requisições chegavam à outra instância. O time relacionou os 404 e os logouts ao armazenamento local por instância.

## Opções consideradas
- Manter uma instância e armazenamento local.
- Compartilhar anexos em S3 e sessões em Redis já disponível no ElastiCache.

## Decisão
Armazenar anexos em S3 privado, entregues por URL temporária, e sessões de painel em Redis para permitir múltiplas instâncias.

## Consequências
### Positivas
- Upload e download funcionam alternando instâncias; sessões compartilham estado.
- Acesso a anexos expira e não torna os objetos públicos.
### Negativas
- Dependência de S3 e Redis e necessidade de migração de aproximadamente 41 mil arquivos.
- URLs temporárias são credenciais portadoras durante sua validade.

## Evidências
- Commit `72295a3` — `config/filesystems.php`.
- Commit `4e96d46` — `config/session.php`.
- `contexto/slack/arquitetura.md`, mensagens de 10–19/08/2021.
- Código atual: `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php`, `config/session.php`.
