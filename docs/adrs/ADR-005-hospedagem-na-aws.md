# ADR-005: Hospedagem na AWS

- Status: Accepted
- Data: 2021-06-04

## Contexto
A migração da VPS para AWS foi concluída na sexta-feira, 04/06/2021, conforme mensagem de 07/06. A VPS seria desligada até o fim do mês.

## Opções consideradas
- Continuar hospedando os componentes na VPS.
- Migrar aplicação, worker, banco e Redis para AWS gerenciada/infraestrutura AWS.
- Needs Input: os rastros não registram alternativas formais, critérios de custo, disponibilidade ou capacidade que motivaram a migração.

## Decisão
Migrar o ambiente de produção para AWS, com RDS, ElastiCache, aplicação e worker.

## Consequências
### Positivas
- Banco e Redis gerenciados; Slack posterior confirma serviços em produção.
### Negativas
- Dependência de serviços AWS e custo operacional associado.
- Needs Input: objetivos e trade-offs originais da escolha não aparecem nas fontes disponíveis.

## Evidências
- Commit `cad4e26` — `scripts/deploy.sh` (remoção do script de deploy da VPS; trilha de migração).
- Commit `69b2887` — `docker/nginx/default.conf` (configuração para balanceador).
- `contexto/slack/arquitetura.md`, mensagem de 07/06/2021.
- `docs/postmortems/2022-04-12-deploy-travado.md`, infraestrutura descrita.
