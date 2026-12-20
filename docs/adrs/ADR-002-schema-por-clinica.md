# ADR-002: Schema por clínica

- Status: Superseded
- Data: 2019-04-02
- Superseded by: [ADR-008](ADR-008-schema-unico-com-tenant-id.md)

## Contexto
Dados de saúde deveriam ter isolamento entre clínicas. A ata atribui a orientação ao advogado da empresa e registra o risco de uma consulta sem filtro em tabelas compartilhadas.

## Opções consideradas
- Um schema PostgreSQL `clinica_<slug>` por clínica.
- Tabelas compartilhadas com coluna `clinica_id` e filtro nas consultas.

## Decisão
No desenho inicial, separar os dados de cada clínica em schema próprio e selecionar o schema conforme a clínica autenticada.

## Consequências
### Positivas
- Isolamento físico lógico entre tabelas de clínicas e proteção contra consulta sem filtro.
### Negativas
- Migrations precisavam percorrer os schemas; a escala gerou deploy longo e estado misto.
- Manutenção de schemas e contexto por conexão.

## Evidências
- Commit `7a4da6a` — `app/Http/Middleware/DefinirSchemaTenant.php` (histórico).
- Commit `797ec44` — `app/Console/Commands/TenantsMigrate.php` (histórico).
- `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção “Dados das clínicas e LGPD”.
- A decisão foi substituída por [ADR-008](ADR-008-schema-unico-com-tenant-id.md).
