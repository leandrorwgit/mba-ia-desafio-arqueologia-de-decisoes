# ADR-003: Lembretes em fila Redis

- Status: Accepted
- Data: 2020-02-12

## Contexto
Em 11/02/2020, o comando síncrono levou 14 minutos, excedeu o intervalo do cron e enviou lembretes duplicados. O SMTP lento contribuía para a demora.

## Opções consideradas
- Evitar sobreposição do agendamento: reduziria duplicações, mas atrasaria execuções.
- Fila Laravel com Redis e worker dedicado.
- Driver database e SQS foram avaliados e descartados: polling pressionaria Postgres e SQS exigiria AWS, respectivamente.

## Decisão
Separar seleção e envio: o comando enfileira um job por lembrete numa fila `notificacoes`, processada por worker dedicado com Redis; usar trava contra despacho duplicado.

## Consequências
### Positivas
- O comando passou de 14 minutos para cerca de 3 segundos e cessaram reclamações de duplicidade após a implantação.
- Back-end de fila separado do Postgres.
### Negativas
- Adiciona Redis e worker para operar, além de retentativas e possibilidade de atraso.

## Evidências
- Commit `e4cf1d5` — `docker-compose.yml` (Redis e worker).
- Commit `2fb26b9` — `app/Jobs/EnviarLembreteAgendamento.php`.
- `contexto/slack/arquitetura.md`, mensagens de 11 a 18/02/2020.
- Configuração atual em `config/queue.php` e `docker-compose.yml`.
