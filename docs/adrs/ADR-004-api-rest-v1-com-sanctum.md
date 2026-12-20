# ADR-004: API REST v1 com Sanctum

- Status: Accepted
- Data: 2021-02-17

## Contexto
O app de paciente precisava de uma interface de integração. Em fevereiro de 2021, o canal de arquitetura decidiu expor endpoints REST versionados; o token precisava poder ser revogado quando um dispositivo fosse perdido ou bloqueado.

## Opções consideradas
- REST sob `/api/v1`.
- GraphQL, mencionado no documento de arquitetura de 2019 como plano futuro, sem evidência de implementação.
- JWT com blacklist/refresh versus tokens opacos Sanctum revogáveis.

## Decisão
Publicar API REST versionada em `/api/v1` e autenticar pacientes com Laravel Sanctum, um token por dispositivo, armazenado e revogável.

## Consequências
### Positivas
- Tokens podem ser revogados apagando o registro; dependência mantida pelo ecossistema Laravel.
- Contrato independente do painel Blade.
### Negativas
- A API v1 permanece contrato a manter; tenant precisa ser identificado antes da autenticação, com slug enviado pelo cliente.

## Evidências
- Commit `4381c6b` — `composer.json` (Sanctum).
- Commit `e75f608` — `routes/api.php` (login de paciente).
- `contexto/slack/arquitetura.md`, mensagens de 17–24/02/2021.
- Código atual: `routes/api.php`, `app/Http/Controllers/Api/V1/`.
