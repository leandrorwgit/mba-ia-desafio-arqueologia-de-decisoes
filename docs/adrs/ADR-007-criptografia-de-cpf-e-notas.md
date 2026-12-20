# ADR-007: Criptografia de CPF e notas clínicas

- Status: Accepted
- Data: 2022-05-03
- Depends on: [ADR-002](ADR-002-schema-por-clinica.md)

## Contexto
A DPO recomendou criptografia em nível de campo para CPF e notas clínicas, além de HMAC para permitir busca por CPF, antes de unificar schemas. O e-mail explica que criptografia de disco não protege contra acesso por aplicação/consulta.

## Opções consideradas
- Manter os campos em claro e confiar na criptografia de disco: explicitamente considerada insuficiente pela DPO.
- Criptografia de campo para CPF e notas clínicas, mais hash HMAC de CPF para busca.

## Decisão
Criptografar CPF e notas clínicas na aplicação, guardar `cpf_hash` para busca e converter os dados existentes antes da migração de tenancy.

## Consequências
### Positivas
- Texto em claro não fica diretamente visível em consultas ao banco; CPF continua pesquisável por HMAC.
- A condição de segurança precedeu a mudança de modelo de tenancy.
### Negativas
- Perda da chave afeta leitura; busca depende de chave separada; exige migração/conversão.
- A criptografia de campo não corrige falhas de autorização ou isolamento.

## Evidências
- Commit `1be1d22` — `app/Models/Paciente.php` (trilha dos casts/campos criptografados).
- Commit `1896d92` — `app/Console/Commands/CriptografarDadosPacientes.php`.
- `contexto/emails/2022-05-03-dpo-criptografia.md`.
- `contexto/atas/2022-05-20-reuniao-tenancy.md`, condição para migração.
- Divergência: não identificada entre fontes sobre o motivo; o e-mail da DPO e a ata convergem.
