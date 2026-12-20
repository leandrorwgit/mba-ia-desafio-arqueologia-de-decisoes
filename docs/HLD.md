# HLD — Horalis no HEAD

## Objetivo técnico
O repositório mostra um SaaS Laravel para operação de agenda clínica: painel web de equipe em Blade, API REST para o app do paciente, persistência relacional compartilhada com isolamento por tenant e processamento assíncrono de lembretes. O app mobile não está neste repositório; seu comportamento interno não é inferido.

## Arquitetura geral
O sistema é um monólito Laravel 10 / PHP 8.2. Nginx recebe HTTP e encaminha ao container `app`; `worker` processa filas Redis e `scheduler` executa o scheduler Laravel. PostgreSQL guarda os dados e Redis atende fila, cache e sessão. Anexos usam armazenamento S3. A composição local de desenvolvimento está em `docker-compose.yml`; os rastros de produção citam AWS RDS, ElastiCache, balanceador e S3.

A interface Blade e o uso de Laravel decorrem da [ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md). A API e Sanctum seguem a [ADR-004](adrs/ADR-004-api-rest-v1-com-sanctum.md). Fila Redis: [ADR-003](adrs/ADR-003-lembretes-em-fila-redis.md). S3 e sessões Redis: [ADR-006](adrs/ADR-006-anexos-s3-e-sessoes-redis.md).

## Componentes
- **Nginx**: proxy HTTP, publica porta 8080 no compose local.
- **Aplicação Laravel (`app`)**: controllers web e API, modelos, autenticação, tenancy, agenda, anexos e canais de lembrete.
- **Worker**: `queue:work redis`, filas `notificacoes,default`, três tentativas e timeout de 60 segundos.
- **Scheduler**: `schedule:work`, dispara tarefas agendadas.
- **PostgreSQL**: banco Horalis, tabelas compartilhadas; tabelas tenant têm `tenant_id` e escopo global nos models. A [ADR-008](adrs/ADR-008-schema-unico-com-tenant-id.md) registra a mudança; criptografia de campos na [ADR-007](adrs/ADR-007-criptografia-de-cpf-e-notas.md).
- **Redis**: fila, cache e sessões.
- **S3**: objetos de anexos, acesso por URL temporária.
- **Integrações**: WhatsApp Cloud API e Twilio SMS, selecionadas pelos canais de lembrete; Sentry para erros.

## Fluxo de requisição
1. Navegador ou cliente do app chama Nginx, que encaminha à aplicação Laravel.
2. Para painel, middleware web mantém sessão; controladores consultam models e views Blade.
3. Para API, rotas `/api/v1` incluem emissão de token; rotas protegidas aplicam `auth:sanctum` e middleware `tenant`.
4. Middleware define o tenant do usuário/token. Models tenant-scoped filtram e preenchem `tenant_id`.
5. Upload/download de anexo passa pela aplicação; o serviço retorna URL S3 temporária para download.
6. Scheduler identifica lembretes elegíveis, enfileira jobs; worker envia WhatsApp com fallback SMS segundo consentimento e resultado.

## Modelo de dados
PostgreSQL contém dados comuns e tabelas de clínica no schema compartilhado com `tenant_id`. Entidades de domínio vistas nos models/migrations incluem clínicas/tenants, usuários, profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos, anexos e lista de espera. CPF é criptografado e sua busca usa `cpf_hash`; notas clínicas são criptografadas. Agendamento referencia paciente/profissional/serviço e horários/status. Consulte migrations e models para o esquema exato.

## Interfaces públicas
- Painel web em rotas Laravel (`routes/web.php`), Blade.
- API REST versionada em `/api/v1` (`routes/api.php`): autenticação por token, horários, listagem/criação/cancelamento de agendamento. O consumidor é o app de paciente ausente do repositório.
- Integrações de saída: Cloud API Meta para WhatsApp e endpoint Twilio para SMS; configuração por variáveis de ambiente.
- Anexos S3 com URL temporária.

## Escalabilidade
A separação entre app, worker e scheduler e os serviços compartilhados Redis/PostgreSQL/S3 permitem múltiplas instâncias da aplicação, como documentado no postmortem de 2022. Banco e Redis são pontos compartilhados. Jobs de lembrete têm timeout/retries configurados. Não há evidência no repositório para afirmar autoscaling, particionamento ou limites de throughput atuais. O histórico registrou um piloto do Meilisearch revertido; ele não faz parte do estado atual.

## Segurança
Sanctum protege as rotas de API autenticadas. Middleware e escopos globais aplicam tenant; SQL cru e remoção de escopos são riscos registrados na ata de 2022. CPF e notas clínicas usam criptografia em nível de campo e CPF tem HMAC para busca. Anexos não são públicos e download é feito com URL temporária. Segredos e credenciais são configurados por ambiente; `.env.example` contém valores de desenvolvimento. Cookies de sessão têm `http_only` e `same_site=lax`. Revisar política de rotação/gestão de chaves, autorização granular, limites e configuração de produção: Needs Input, não especificados integralmente pelos arquivos presentes.

## Observabilidade
Sentry Laravel reporta exceções (`sentry/sentry-laravel`, `app/Exceptions/Handler.php`). Logs seguem configuração Laravel (`LOG_CHANNEL`, localmente stderr). Healthcheck do container `app` verifica arquivo de prontidão. Postmortem registra alerta de Sentry durante incidente. Métricas de negócio, tracing distribuído e retenção/alertas atuais: Needs Input.

## Riscos
- Falha em aplicar `tenant_id` em SQL cru, query builder ou escopo removido pode expor dados entre clínicas.
- PostgreSQL/Redis compartilhados são dependências centrais; indisponibilidade afeta múltiplos tenants.
- Criptografia de campo depende da disponibilidade e proteção das chaves; perda impede leitura.
- Jobs e integrações externas podem atrasar ou duplicar comunicações; fallback não elimina indisponibilidade dos provedores.
- URL assinada pode ser usada por quem a obtiver até expirar.
- O estado real de produção (topologia, sizing, backup, política de chaves e alertas) não está descrito totalmente no código de desenvolvimento; confirmar com operação.
