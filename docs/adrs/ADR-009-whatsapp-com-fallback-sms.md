# ADR-009: WhatsApp com fallback SMS

- Status: Accepted
- Data: 2023-09-12

## Contexto
O Slack registra piloto em 40 clínicas, julho e agosto de 2023, com faltas passando de 18% para 11%. O time anunciou WhatsApp como canal principal, condicionado a aceite, mantendo SMS como alternativa.

## Opções consideradas
- Permanecer com SMS, que já funcionava.
- WhatsApp Cloud API diretamente, com SMS como fallback.
- Dois BSPs foram considerados e rejeitados por custo adicional por mensagem e por acrescentarem intermediário com dados de paciente.

## Decisão
Enviar WhatsApp pela Cloud API da Meta quando há consentimento; usar SMS quando não há consentimento ou quando a mensagem falha.

## Consequências
### Positivas
- O piloto reportou redução de faltas; preserva SMS como fallback.
- A interface de canal de lembrete permitiu adicionar canal sem reescrever o job.
### Negativas
- Dependência da Cloud API, templates aprovados e consentimento registrado.
- Fallback e provedores externos ampliam modos de falha e tratamento de dados pessoais.

## Evidências
- Commit `174d1ba` — `app/Lembretes/Canais/WhatsAppCloud.php`.
- Commit `16d93d2` — `app/Lembretes/` (WhatsApp principal com fallback SMS).
- `contexto/slack/geral.md`, mensagens de 12/09/2023.
- Código atual: `app/Lembretes/`, `.env.example`.
