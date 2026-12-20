# HLD da Horalis (estado atual)

Retrato da Horalis no HEAD deste repositório, conferido no código, no `docker-compose.yml` e nas migrations. Decisões vigentes estão linkadas às ADRs em [`docs/adrs/`](./adrs/README.md). O documento [`docs/ARQUITETURA.md`](./ARQUITETURA.md) descreve 2019 e não vale como retrato atual.

## 1. Objetivo técnico

A Horalis é um SaaS de agendamento para clínicas. No HEAD ela entrega:

- painel web para a equipe da clínica (login, agenda, pacientes, profissionais, lista de espera, anexos e mudança de status do agendamento);
- API REST `/api/v1` para o app do paciente (o app em si não está neste repositório);
- lembretes automáticos de consulta, enfileirados e enviados por WhatsApp com fallback para SMS.

O sistema é um monólito Laravel 10 em PHP 8.2, com telas Blade no painel ([ADR-001](./adrs/ADR-001-monolito-laravel-com-blade.md)) e a API no mesmo processo ([ADR-008](./adrs/ADR-008-api-rest-versionada-v1.md)).

## 2. Arquitetura geral

O runtime declarado no repositório é o `docker-compose.yml`:

```
navegador / app  -->  nginx:8080  --FastCGI-->  app (PHP-FPM)
                                              |-- PostgreSQL 16
                                              |-- Redis 7 (sessão, cache, fila)
                                              |-- S3 (anexos; s3mock no compose)
scheduler (schedule:work) --> comando lembretes:enfileirar --> Redis
worker (queue:work)       --> Redis --> WhatsApp Cloud API / Twilio
app / worker              --> Sentry (quando o DSN está configurado)
```

Containers do compose:

| Serviço | Papel |
|---------|--------|
| `nginx` | HTTP na porta 8080, gzip, FastCGI para `app:9000` |
| `app` | Laravel em PHP-FPM; o entrypoint espera o Postgres, roda `migrate` e `db:seed` |
| `worker` | `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` |
| `scheduler` | `php artisan schedule:work` |
| `postgres` | PostgreSQL 16, banco `horalis` |
| `redis` | Redis 7 |
| `s3` | `adobe/s3mock` com o bucket `horalis-anexos` (substituto local do S3) |

Produção, segundo os rastros posteriores à VPS: AWS com RDS, ElastiCache, aplicação e worker ([ADR-010](./adrs/ADR-010-migracao-da-vps-para-aws.md)); duas instâncias da aplicação atrás de balanceador a partir de 2021-08; anexos no S3 ([ADR-011](./adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)); sessão e cache no Redis ([ADR-012](./adrs/ADR-012-sessoes-e-cache-no-redis.md)). O compose descreve o ambiente de desenvolvimento, não replica o balanceador.

Não fazem parte do estado atual: schema por clínica, disco local de anexos, lembrete por e-mail, Mailhog, Meilisearch/Scout, MinIO e a VPS única com `scripts/deploy.sh`.

## 3. Componentes

### Borda HTTP

- `nginx` serve `public/` e encaminha PHP ao FPM (`docker/nginx/default.conf`).
- Middleware global: `TrustProxies` (inclui cabeçalhos de ELB), CORS, manutenção, tamanho do POST.
- Grupo `web`: cookies, sessão Redis, CSRF.
- Grupo `api`: throttle de 60 req/min por usuário ou IP (`RouteServiceProvider`).

### Aplicação Laravel

- Painel: `LoginController`, `AgendaController`, `AgendamentoController`, `PacienteController`, `ProfissionalController`, `ListaEsperaController`, `AnexoController`. Views em `resources/views/`.
- API: `Api\V1\AuthController`, `HorarioController`, `AgendamentoController`, recurso `AgendamentoResource`.
- Tenancy: `IdentificarTenant`, `TenantContext`, `BelongsToTenant`, `TenantScope` ([ADR-014](./adrs/ADR-014-schema-unico-com-tenant-id.md)).
- Agenda: serviço `App\Agenda\Disponibilidade` (faixas, bloqueios, feriados, conflito de horário).
- Anexos: `ArmazenamentoAnexos` no disco `s3`, URL temporária de 10 minutos.
- Criptografia: cast `encrypted` em `Paciente.cpf` e `Agendamento.notas_clinicas`; `HashCpf` com `CPF_HASH_KEY` ([ADR-013](./adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas.md)).
- Lembretes: `FabricaDeCanais`, `CanalComFallback`, `WhatsAppCloud`, `SmsTwilio`, `LogCanal` em desenvolvimento ([ADR-006](./adrs/ADR-006-interface-canal-lembrete.md), [ADR-016](./adrs/ADR-016-whatsapp-como-canal-principal-com-fallback-sms.md)).
- Fila: job `EnviarLembreteAgendamento` na fila `notificacoes` ([ADR-005](./adrs/ADR-005-fila-redis-com-worker-para-lembretes.md)).
- Eventos: `AgendamentoStatusAlterado` dispara `RegistrarMudancaDeStatus` e `AvisarListaEspera` (o aviso da lista de espera grava `avisado_em` e registra log; não envia WhatsApp/SMS).

### Processos auxiliares

- Scheduler: `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping` (`app/Console/Kernel.php`).
- Worker: consome `notificacoes` e `default`.
- Comandos ainda presentes: `relatorios:faltas`, `pacientes:criptografar`.

### Dados e infraestrutura de apoio

- PostgreSQL: schema único, tabelas compartilhadas com `tenant_id`.
- Redis: `SESSION_DRIVER`, `CACHE_DRIVER` e `QUEUE_CONNECTION` ([ADR-012](./adrs/ADR-012-sessoes-e-cache-no-redis.md), [ADR-005](./adrs/ADR-005-fila-redis-com-worker-para-lembretes.md)).
- S3: disco `anexos` da aplicação (`FILESYSTEM_DISK` padrão continua `local`, mas o código de anexos usa explicitamente o disco `s3`).
- Sentry: `sentry/sentry-laravel`; `Handler` reporta exceções não tratadas.

## 4. Fluxo de requisição

### Painel web (Blade)

1. `GET /login` — formulário. `POST /login` autentica `User` por e-mail e senha no guard `web` (sessão).
2. Rotas autenticadas passam por `auth` e `tenant`. `IdentificarTenant` lê `$request->user()->tenant_id`, carrega o `Tenant` e grava no `TenantContext`.
3. O controller consulta models com `BelongsToTenant`. O `TenantScope` filtra `tenant_id` enquanto o contexto estiver ativo.
4. A resposta é HTML Blade (`resources/views/agenda`, `pacientes`, `agendamentos`, `profissionais`, `lista-espera`).
5. Upload de anexo: `POST /agendamentos/{id}/anexos` grava no S3 e persiste metadados. Download: `GET /anexos/{id}` autentica, resolve o anexo no tenant e redireciona para URL temporária.

### API v1 (Sanctum)

1. `POST /api/v1/auth/token` recebe `email`, `senha`, `clinica` (slug) e `dispositivo` opcional. O controller resolve o tenant pelo slug, define o contexto, busca o `Paciente` e emite token Sanctum ([ADR-009](./adrs/ADR-009-autenticacao-da-api-com-sanctum.md)).
2. Demais rotas usam `auth:sanctum` e `tenant`. O tenant da API autenticada é o `tenant_id` do paciente dono do token.
3. `GET /api/v1/horarios` devolve horários livres. `GET/POST /api/v1/agendamentos` lista e cria. `DELETE /api/v1/agendamentos/{id}` cancela o agendamento do próprio paciente.
4. A API limita 60 requisições por minuto.

### Lembretes assíncronos (scheduler + Redis + worker)

1. O container `scheduler` executa `lembretes:enfileirar` a cada 10 minutos.
2. O comando percorre `Tenant`, calcula a janela de 24 horas no fuso da clínica e seleciona agendamentos `agendado` ou `confirmado` ainda sem `lembrete_enviado_em`.
3. Para cada id, `Cache::add("lembretes:enfileirado:{id}")` evita despacho duplicado; em seguida `EnviarLembreteAgendamento` entra na fila Redis `notificacoes`.
4. O `worker` executa o job: recarrega o agendamento, aborta se inativo ou já lembrado, monta a mensagem e chama `CanalLembrete`.
5. `FabricaDeCanais` monta a cadeia `whatsapp` → `sms` (`config/lembretes.php`). WhatsApp exige `aceita_whatsapp` e telefone; SMS exige telefone. Falha ou recusa de um canal tenta o seguinte.
6. Em desenvolvimento, `LEMBRETES_WHATSAPP_DRIVER=log` e `LEMBRETES_SMS_DRIVER=log` encapsulam o canal real em `LogCanal` (não chama Meta nem Twilio).
7. Sucesso grava `lembrete_enviado_em`. O job tem `tries=3`, `timeout=30` e `backoff=[30, 120, 300]`.

## 5. Modelo de dados

Schema único no PostgreSQL. Tabelas da clínica carregam `tenant_id`. `tenants` não tem mais a coluna `schema`.

| Tabela | tenant_id | Campos e relações relevantes |
|--------|-----------|------------------------------|
| `tenants` | — | `nome`, `slug` único, `timezone` |
| `users` | sim (índice; sem FK na migration) | login da equipe; `email` único global; `papel` (`admin`, `recepcao`, `profissional`) |
| `profissionais` | sim | `nome`, `especialidade`, `registro`, `email`, `ativo` |
| `servicos` | sim | `nome`, `duracao_minutos` |
| `disponibilidades` | sim | `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` |
| `bloqueios` | sim | `profissional_id` nulo = clínica inteira; `data`, `data_fim`, `motivo` |
| `pacientes` | sim | `nome`, `cpf` criptografado, `cpf_hash`, `telefone`, `email` único por tenant, `data_nascimento`, `senha`, `aceita_whatsapp` |
| `agendamentos` | sim | `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status`, `notas_clinicas` criptografadas, `link_teleconsulta`, `convenio`, `lembrete_enviado_em` |
| `anexos` | sim | `agendamento_id`, `caminho` no S3, `nome_original`, `tipo`, `tamanho` |
| `lista_espera` | sim | `paciente_id`, `profissional_id` e `servico_id` opcionais, `data_desejada`, `observacao`, `avisado_em` |
| `personal_access_tokens` | — | tokens Sanctum (`tokenable` aponta para `Paciente`) |
| `failed_jobs` | — | falhas da fila |
| `password_resets` | — | tabela criada pela migration; `config/auth.php` aponta `password_reset_tokens` |

Relacionamentos principais: clínica 1:N usuários, profissionais, pacientes e demais tabelas; profissional 1:N disponibilidades, bloqueios e agendamentos; paciente 1:N agendamentos; agendamento 1:N anexos; serviço 1:N agendamentos.

Campos criptografados em repouso na aplicação: `pacientes.cpf` e `agendamentos.notas_clinicas`. A busca por CPF usa `pacientes.cpf_hash` (HMAC-SHA256).

Status de agendamento: `agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`. Lembrete só sai para `agendado` e `confirmado`.

## 6. Interfaces públicas

### Saúde

- `GET /health` → `{"status":"ok"}`. Não consulta banco, Redis nem S3.

### Painel (sessão, middleware `web`)

| Método | Caminho | Auth |
|--------|---------|------|
| GET/POST | `/login` | guest |
| POST | `/logout` | auth |
| GET | `/` | auth + tenant (redireciona para `/agenda`) |
| GET | `/agenda` | auth + tenant |
| GET/POST | `/agendamentos/novo`, `/agendamentos` | auth + tenant |
| PATCH | `/agendamentos/{id}/status` | auth + tenant |
| POST | `/agendamentos/{id}/anexos` | auth + tenant |
| GET | `/anexos/{id}` | auth + tenant |
| GET/POST | `/pacientes`, `/pacientes/busca`, `/pacientes/{id}` | auth + tenant |
| GET | `/profissionais` | auth + tenant |
| GET | `/lista-espera` | auth + tenant |

Autenticação do painel: sessão Laravel, cookie, CSRF. Credenciais: e-mail e senha de `users`.

### API (`prefixo /api`, middleware `api`)

| Método | Caminho | Auth |
|--------|---------|------|
| POST | `/api/v1/auth/token` | público; corpo `email`, `senha`, `clinica`, `dispositivo` |
| GET | `/api/v1/horarios` | Bearer Sanctum + tenant |
| GET | `/api/v1/agendamentos` | Bearer Sanctum + tenant |
| POST | `/api/v1/agendamentos` | Bearer Sanctum + tenant |
| DELETE | `/api/v1/agendamentos/{id}` | Bearer Sanctum + tenant |

Contrato do token: resposta `201` com `token`, `tipo: Bearer` e `paciente.{id,nome}`. Requests seguintes: `Authorization: Bearer <token>`.

Não há endpoint de anexo, lista de espera ou opt-in de WhatsApp na API v1.

## 7. Escalabilidade

O que o código e os rastros sustentam hoje:

- Aplicação HTTP, worker e scheduler são processos separados no compose; a fila Redis desacopla o envio de lembrete do request e do cron ([ADR-005](./adrs/ADR-005-fila-redis-com-worker-para-lembretes.md)).
- Sessão e cache no Redis permitem mais de uma instância da aplicação ([ADR-012](./adrs/ADR-012-sessoes-e-cache-no-redis.md)). Os rastros de 2021 registram duas instâncias atrás de balanceador.
- Anexos no S3 removem a afinidade de arquivo com a instância que recebeu o upload ([ADR-011](./adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)).
- Schema único: uma migration por release, sem varrer um schema por clínica ([ADR-014](./adrs/ADR-014-schema-unico-com-tenant-id.md)).
- A busca de pacientes permanece no PostgreSQL (`ilike` no nome e `cpf_hash` no CPF). Scout e Meilisearch foram avaliados e recusados ([ADR-015](./adrs/ADR-015-rejeicao-de-scout-e-meilisearch.md)).

Limites visíveis no HEAD: um único worker no compose; scheduler com `withoutOverlapping`; throttle da API em 60/min; lock pessimista (`lockForUpdate`) na criação de agendamento pela API; PostgreSQL e Redis como dependências compartilhadas de sessão, cache, fila e dados.

## 8. Segurança

- **Painel:** sessão (`guard` `web`), senha com hash, CSRF, cookie. Logout invalida a sessão.
- **API:** token opaco Sanctum por dispositivo, revogável pela linha em `personal_access_tokens` ([ADR-009](./adrs/ADR-009-autenticacao-da-api-com-sanctum.md)). Login exige o slug da clínica.
- **Isolamento:** `IdentificarTenant` + `TenantScope` em todo model com `BelongsToTenant`. Testes em `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` cobrem leitura cruzada, busca por CPF, alteração de status, download de anexo e cancelamento pela API ([ADR-014](./adrs/ADR-014-schema-unico-com-tenant-id.md)).
- **Campos sensíveis:** `cpf` e `notas_clinicas` com cast `encrypted` (`APP_KEY`); `cpf_hash` com `CPF_HASH_KEY` ([ADR-013](./adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas.md)). `Paciente` oculta `cpf`, `cpf_hash` e `senha` na serialização.
- **Anexos:** bucket não público; download autenticado redireciona para URL temporária de 10 minutos ([ADR-011](./adrs/ADR-011-anexos-no-s3-com-url-temporaria.md)). Upload limitado a 10 MB e tipos `pdf`, `jpg`, `jpeg`, `png`, `txt`.
- **Validação de tenant em escrita:** criação de agendamento no painel usa `Rule::exists(...)->where('tenant_id', ...)`.
- **Proxy:** `TrustProxies` confia em cabeçalhos encaminhados, inclusive os de ELB da AWS.

## 9. Observabilidade

- Logs: `.env.example` define `LOG_CHANNEL=stderr`. Canais Laravel padrão continuam em `config/logging.php`.
- Sentry: DSN em `SENTRY_LARAVEL_DSN`; o `Handler` chama `Integration::captureUnhandledException`. Sample de traces no exemplo local é `0`.
- Health: `GET /health` responde JSON fixo; o healthcheck do compose da `app` só verifica o arquivo `/tmp/horalis-pronto` criado pelo entrypoint depois de migrate/seed.
- Fila: falhas vão para `failed_jobs`. O job e o `CanalComFallback` registram warning quando um canal falha.
- Eventos de agenda: mudança de status e “aviso” da lista de espera geram `Log::info`. A lista de espera não dispara mensagem ao paciente.
- Desenvolvimento: lembretes com driver `log` escrevem telefone e texto no log.

Não há métricas de aplicação, tracing próprio nem health check de dependências no código.

## 10. Riscos

Riscos lidos no código e na infra atuais, sem proposta de mudança:

1. **Isolamento só na aplicação.** `TenantScope` não filtra quando o `TenantContext` está inativo. Comandos e o job de lembrete consultam `Agendamento` por id ou com `tenant_id` explícito; o job não chama `TenantContext::definir`. `CriptografarDadosPacientes` usa `DB::table` sem escopo. A ata de 2022 já registrava esse risco de `DB::table` / consulta fora do escopo.
2. **`tenant_id` anulável** nas tabelas alteradas em `2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`. Um registro sem tenant escapa do modelo pretendido.
3. **`users.tenant_id` sem foreign key** na migration atual, diferente das demais tabelas da clínica.
4. **`/health` não verifica dependências.** O balanceador ou o compose podem considerar a aplicação saudável com Postgres, Redis ou S3 fora.
5. **Dependência única de Redis** para sessão, cache (incluindo a trava de lembrete) e fila. Indisponibilidade do Redis derruba login do painel, agenda de lembretes e o worker.
6. **Dois provedores externos no lembrete** (Meta Cloud API e Twilio). Timeout, template ou credencial inválida esgota o fallback e o job falha após as tentativas.
7. **Driver `log` de lembrete grava telefone e mensagem.** Em ambiente com esse driver, dado de contato vai para o log.
8. **`config/feriados.php` lista feriados móveis só de 2019 e 2020.** `Disponibilidade::diaBloqueado` consulta essa lista; feriados móveis posteriores não bloqueiam a agenda por esse mecanismo.
9. **Divergência `password_resets` vs `password_reset_tokens`.** A migration cria `password_resets`; `config/auth.php` usa `password_reset_tokens`. Recuperação de senha, se acionada, aponta para tabela que as migrations do HEAD não criam.
10. **Documentação de 2019 desatualizada.** `docs/ARQUITETURA.md` ainda descreve schema por clínica, e-mail, disco local e VPS. Quem tratar esse arquivo como vigente opera o sistema errado.
11. **Opt-in de WhatsApp só no painel.** `aceita_whatsapp` entra no cadastro de paciente da recepção; a API v1 não expõe o campo. Paciente sem aceite recebe SMS, se houver telefone.
12. **Chaves de criptografia.** Sem `APP_KEY` não se lê CPF/notas; sem `CPF_HASH_KEY` a busca por CPF quebra. O `.env.example` traz chave de desenvolvimento fixa para o hash.

## ADRs vigentes linkadas neste HLD

- [ADR-001](./adrs/ADR-001-monolito-laravel-com-blade.md) — monólito Laravel + Blade
- [ADR-005](./adrs/ADR-005-fila-redis-com-worker-para-lembretes.md) — fila Redis e worker
- [ADR-006](./adrs/ADR-006-interface-canal-lembrete.md) — interface `CanalLembrete`
- [ADR-007](./adrs/ADR-007-sms-via-twilio-como-canal-padrao.md) — SMS Twilio (hoje fallback)
- [ADR-008](./adrs/ADR-008-api-rest-versionada-v1.md) — API `/api/v1`
- [ADR-009](./adrs/ADR-009-autenticacao-da-api-com-sanctum.md) — Sanctum
- [ADR-010](./adrs/ADR-010-migracao-da-vps-para-aws.md) — hospedagem AWS
- [ADR-011](./adrs/ADR-011-anexos-no-s3-com-url-temporaria.md) — S3 e URL temporária
- [ADR-012](./adrs/ADR-012-sessoes-e-cache-no-redis.md) — sessão e cache no Redis
- [ADR-013](./adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas.md) — criptografia de campos
- [ADR-014](./adrs/ADR-014-schema-unico-com-tenant-id.md) — schema único e `tenant_id`
- [ADR-015](./adrs/ADR-015-rejeicao-de-scout-e-meilisearch.md) — Scout/Meilisearch recusados
- [ADR-016](./adrs/ADR-016-whatsapp-como-canal-principal-com-fallback-sms.md) — WhatsApp + fallback SMS
