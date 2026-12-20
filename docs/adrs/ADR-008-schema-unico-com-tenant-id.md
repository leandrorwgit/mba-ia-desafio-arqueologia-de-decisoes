# ADR-008: Schema único com tenant_id

- Status: Accepted
- Data: 2022-05-20
- Supersedes: [ADR-002](ADR-002-schema-por-clinica.md)
- Depends on: [ADR-007](ADR-007-criptografia-de-cpf-e-notas.md)

## Contexto
O postmortem documentou migration de 5h30 em 380 schemas, com estado misto e erros 500. A ata de 20/05 comparou quatro modelos. A DPO condicionou unificação à criptografia de CPF e notas clínicas e conversão prévia dos dados.

## Opções consideradas
- Manter schemas e paralelizar migrations: reduz duração, mantém estado misto e pressiona banco.
- Um banco por clínica: mais bancos/conexões e migrations.
- Schema único com RLS: time sem experiência e riscos de contexto em conexões reaproveitadas.
- Schema único com `tenant_id` e escopo global nos models.

## Decisão
Unificar as tabelas de clínicas no schema `public`, com `tenant_id`, escopo global na aplicação e middleware que define o tenant; jobs carregam o identificador. A migração só começa após a criptografia da ADR-007. A ata escolhe essa opção para eliminar migrações repetidas por clínica e o estado misto.

## Consequências
### Positivas
- Migrations rodam uma vez; deixa de haver um grupo de clínicas em schema antigo durante deploy.
- Menos schemas e metadados; a possível economia de RDS foi explicitamente efeito colateral, não motivo.
### Negativas
- Falha em SQL cru, `withoutGlobalScopes` ou consultas sem escopo pode cruzar tenants.
- Exige testes de isolamento e revisão; separação física por schema desaparece.

## Evidências
- Commit `08fab1a` — migration de `tenant_id` em tabelas da clínica.
- Commit `396964c` — `app/Tenancy/BelongsToTenant.php` (escopo global).
- Commit `827b1b7` — remoção de schema por clínica.
- `docs/postmortems/2022-04-12-deploy-travado.md`.
- `contexto/atas/2022-05-20-reuniao-tenancy.md`.
- Divergência de motivo: Helena associa a mudança a economia de RDS em `contexto/slack/geral.md` (17/10/2023); a ata contemporânea diz que economia não foi motivo. Adoto a ata de decisão, que registra opções, riscos e decisão de 20/05/2022, corroborada pelo postmortem que originou a ação.

