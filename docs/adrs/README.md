# ADRs do Horalis

Índice das decisões arquiteturais reconstruídas a partir do git, do código e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. A numeração segue a ordem cronológica das datas registradas.

## Linha do tempo

| ADR | Título | Status | Data |
|-----|--------|--------|------|
| [ADR-001](./ADR-001-monolito-laravel-com-blade.md) | Monólito Laravel com telas em Blade | Accepted | 2019-04-01 |
| [ADR-002](./ADR-002-isolamento-por-schema-por-clinica.md) | Isolamento multi-tenant por um schema por clínica | Superseded | 2019-04-02 |
| [ADR-003](./ADR-003-lembretes-por-email.md) | Lembretes de consulta por e-mail | Superseded | 2019-06-04 |
| [ADR-004](./ADR-004-anexos-em-disco-local.md) | Anexos de agendamento no disco local do servidor | Superseded | 2019-06-07 |
| [ADR-005](./ADR-005-fila-redis-com-worker-para-lembretes.md) | Fila Redis com worker dedicado para envio de lembretes | Accepted | 2020-02-12 |
| [ADR-006](./ADR-006-interface-canal-lembrete.md) | Abstração CanalLembrete para o envio de lembretes | Accepted | 2020-03-10 |
| [ADR-007](./ADR-007-sms-via-twilio-como-canal-padrao.md) | SMS via Twilio como canal padrão dos lembretes | Accepted | 2020-03-16 |
| [ADR-008](./ADR-008-api-rest-versionada-v1.md) | API REST versionada em /api/v1 para o app do paciente | Accepted | 2021-02-17 |
| [ADR-009](./ADR-009-autenticacao-da-api-com-sanctum.md) | Autenticação da API do paciente com Laravel Sanctum | Accepted | 2021-02-17 |
| [ADR-010](./ADR-010-migracao-da-vps-para-aws.md) | Migração da hospedagem da VPS única para a AWS | Accepted | 2021-06-07 |
| [ADR-011](./ADR-011-anexos-no-s3-com-url-temporaria.md) | Anexos no S3 com URL temporária | Accepted | 2021-08-10 |
| [ADR-012](./ADR-012-sessoes-e-cache-no-redis.md) | Sessões e cache no Redis | Accepted | 2021-08-10 |
| [ADR-013](./ADR-013-criptografia-de-cpf-e-notas-clinicas.md) | Criptografia de CPF e notas clínicas, com hash para busca | Accepted | 2022-05-04 |
| [ADR-014](./ADR-014-schema-unico-com-tenant-id.md) | Schema único com tenant_id e escopo global na aplicação | Accepted | 2022-05-20 |
| [ADR-015](./ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md) | WhatsApp como canal principal dos lembretes, com fallback para SMS | Accepted | 2023-09-12 |

## Relações entre ADRs

```mermaid
flowchart TD
  ADR001["ADR-001 Monólito Laravel + Blade"]
  ADR002["ADR-002 Schema por clínica"]
  ADR003["ADR-003 Lembretes por e-mail"]
  ADR004["ADR-004 Anexos em disco local"]
  ADR005["ADR-005 Fila Redis"]
  ADR006["ADR-006 Interface CanalLembrete"]
  ADR007["ADR-007 SMS via Twilio"]
  ADR008["ADR-008 API REST /api/v1"]
  ADR009["ADR-009 Sanctum"]
  ADR010["ADR-010 Hospedagem AWS"]
  ADR011["ADR-011 Anexos no S3"]
  ADR012["ADR-012 Sessões e cache no Redis"]
  ADR013["ADR-013 Criptografia de campos"]
  ADR014["ADR-014 Schema único + tenant_id"]
  ADR015["ADR-015 WhatsApp + fallback SMS"]

  ADR008 -->|relates to| ADR001
  ADR014 -->|supersedes| ADR002
  ADR003 -->|relates to| ADR005
  ADR007 -->|supersedes| ADR003
  ADR011 -->|supersedes| ADR004
  ADR012 -->|relates to| ADR005
  ADR006 -->|relates to| ADR007
  ADR006 -->|relates to| ADR015
  ADR015 -->|amends| ADR007
  ADR009 -->|depends on| ADR008
  ADR011 -->|depends on| ADR010
  ADR012 -->|depends on| ADR010
  ADR014 -->|depends on| ADR013
```

## Candidatos avaliados que não pedem ADR

Cada item abaixo foi lido no histórico e deixado de fora pela regra dos 3 Es: a decisão precisaria ser estrutural, evidente e estável ao mesmo tempo.

1. **PostgreSQL como banco do sistema.** Evidência: commit `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39` (`DB_CONNECTION=pgsql`, serviço `postgres` no compose); ata `contexto/atas/2019-04-02-kickoff-tecnico.md` ("Banco: Postgres (o Rafael já deixou configurado)"). Estrutural e estável (continua no HEAD, `postgres:16` no compose). Não é evidente como decisão deliberada: a ata registra o banco já configurado e não registra alternativas nem o porquê. Sem deliberação nas fontes, fica como premissa do projeto inicial, não como ADR.

2. **Envio síncrono de lembretes dentro do comando cron.** Evidência: `2187466d07265a1f018c23af82235832e0d99297`; Slack `#arquitetura` 2019-06-03 ("por enquanto síncrono mesmo, são 3 clínicas"). Foi um arranjo provisório de capacidade, não uma escolha estável. A decisão estrutural que permaneceu é a fila Redis (ADR-005).

3. **Hospedagem original numa VPS única.** Evidência: `48fa4b5607e100d644f0786655fdc05b77d9d986`; `docs/ARQUITETURA.md`; ata de 2019-04-02. Estrutural e evidente em 2019, mas não estável: foi substituída pela AWS (ADR-010) e o script de deploy foi removido em `cad4e262aea79e3908d6ed40c086e6c8707fd116`.

4. **Upgrades de Laravel e PHP** (5.8→6, 8, 9, 10). Evidência: `5f57d55eba6cef474fddde79203bc89281db14dc`, `2069974c6e9fbb0afcfdd17583dc4f9e6cd222eb`, `9cae2ef4e8387d16f0e50feafec4517f8c7656e8`, `40d1dc920a67d06ba275319ba5a08b52ea31e078`. Slack 2023-07-05: "a api não mudou nada pra fora, né?" / "nada, só dependência." Não são estáveis (a série se repete) e não mudam a estrutura além de acompanhar o framework. O monólito Laravel permanece o da ADR-001.

5. **Troca do php-cs-fixer pelo Pint e o commit de formatação.** Evidência: `d1794073071cb7cb398a449f7e4a3a5e6151d563`, `97ab0bf1e98e3c4afc095bd5b347f9744e8947cf`; Slack `#geral` 2023-01-10. Não é estrutural: só ferramenta de estilo.

6. **Hotfix dos lembretes 3 horas adiantados.** Evidência: `81c99499d36a0cbb4dc1c738d5670afddbe0ec27`; Slack `#geral` 2022-11-08. Correção de fuso depois da reescrita do comando na unificação. Não é uma decisão arquitetural nova; o mecanismo de fila e tenant já estava decidido.

7. **Ajuste de timeout, tries e backoff do job de lembrete.** Evidência: `83763e2beb4958222488dd3b5d155b52557f7e02`; Slack `#arquitetura` 2024-03-12. Parâmetro operacional do worker e do job. Não muda a estrutura da fila Redis (ADR-005).

8. **Inclusão do Sentry.** Evidência: `2bc64ae064287f55df5d36950b667cfa4c472758`. Observabilidade pontual. Needs Input: as fontes não registram alternativas. Não há discussão de desenho; o postmortem de 2022 só constata que o Sentry já existia. Não é evidente como decisão arquitetural deliberada.

9. **Teleconsulta (link no agendamento).** Evidência: `e28ebbc665b65eb0f4cfe5e8f29e5e7072f618d7`. Campo de produto no agendamento e no texto do lembrete. Não altera estrutura, integrações de infraestrutura nem o modelo de tenancy.

10. **Lista de espera.** Evidência: `7af58abf012b8f26dfcfed9a7c6414b28f8928ed`, `3f249420ac7606110f1b7816dbcbea99f174ee0b`. Funcionalidade de agenda com tabela própria e `tenant_id`. Não redefine o desenho do sistema.

11. **Evento de mudança de status do agendamento.** Evidência: `8aad4ed19f20dd9810bcc786988511cd9442b0ff`, `9c5c3ab1cb193d5c8adb19698500904d81600284`. Evento interno e listener de log. Não é uma fronteira estrutural nova.

12. **Extração do serviço de disponibilidade.** Evidência: `e3b22522a2d372e212768e44a73b79c11eb419ce`, `8cd4f7d229c8e4a459e66ae8e84114a991e2b167`. Refatoração interna de 2025 para reuso entre painel e API. A regra de horários já existia; não há rastro de decisão arquitetural.

13. **Remoção do canal de e-mail em 2023-12-05.** Evidência: `5b4aca3d6165cd03e1c2420f945091cd2bd2686f`. Limpeza de código morto: o e-mail deixou de ser canal padrão em 2020 (ADR-007). Não é estável como decisão nova nem reabre o desenho de canais.

14. **Remoção do Mailhog e `MAIL_MAILER=log`.** Evidência: `9ca4b390d4fa54ec7d4b3d8eeb252802657e6fd9`. Ajuste do compose de desenvolvimento depois que o lembrete deixou de ser e-mail. Não é estrutural para produção.

15. **Troca do MinIO pelo adobe/s3mock no compose.** Evidência: `23ac85a2d81e81e9e46ead4bfd469b35a6a0de5c`. Muda o dublê local de S3. A decisão estrutural de anexos no S3 permanece a ADR-011. Não é estável como escolha de produto (já houve MinIO antes) e o Slack de 2021 falava em MinIO só para desenvolvimento.

16. **Bumps de versão de Postgres, Redis e imagens do compose.** Evidência: `ea995858705bf0b1cfc7c617988c58c2a5428a2d`, `3962b4f174e66b138730d1f7d7b30678bf3555c3`, `c83bd4a26be20914901eaecb83e8a2abd747c4ee`, `989d7ccb94f1387756a408cabbe15e375c6a987f`. Manutenção de versão. Não é estável e não muda o desenho.

17. **Rota /health, gzip no nginx, entrypoint que espera o Postgres, banco horalis_test.** Evidência: `3f8c39d61acd6ac387c10c0d28264dcbf4065c29`, `239b90b9f1bea4fb990e05f75b0ab28148029b98`, `eff7ee971f61ade7cfebc6ad26f8ee13b0c648b4`, `5bedfc938f04c2f4007f2e60f907b12e2bd885db`. Ajustes de operação e de ambiente local. Não são estruturais no sentido de redefinir componentes ou fronteiras.

18. **Identificação do tenant da API pelo dono do token.** Evidência: `9356b121db7b7a40b395f9a8108f1ccced9e6bb0`. Correção depois do schema único: o header `X-Clinica` deixou de definir o tenant nas rotas autenticadas. É emenda de implementação da ADR-014, não uma decisão arquitetural independente com opções registradas. Needs Input: não há Slack nem ata sobre essa troca de 2022-07-12.

19. **Versionamento do `composer.lock` no upgrade para Laravel 10.** Evidência: `40d1dc920a67d06ba275319ba5a08b52ea31e078`; Slack 2023-07-05. Higiene de dependências. Não é estrutural.

20. **Previsões não executadas: API GraphQL, app React Native no repositório, microsserviço de agenda.** Evidência: `docs/ARQUITETURA.md` (seção Próximos passos). Não há commit que as implemente. Não são decisões vigentes; a API real está na ADR-008.

21. **Prova de conceito de busca de pacientes com Laravel Scout e Meilisearch.** Evidência: `a08461fc0cb50af41cc54b34c174871369376799` (2023-05-16, Scout POC); `0494bd3dd45e5b63bbc1907479ce7c6f4a39c626` (2023-05-16, Meilisearch no compose); `8629f57bfac93805951caaa655e00a959f5058b8` (2023-05-18, indexação); `a9de541185860b5e164fdb14b2c329185673d6e7`, `307e5646c83b09b9c5473f5ad69b03268945080b`, `c99efbbac1a1724a64b197d73d141070b8cf849b` (2023-06-06, reverts); Slack `#geral` 2023-05-09 a 2023-06-07. Foi um teste de duas semanas: a POC entrou em maio de 2023 e foi revertida em 2023-06-06. Enquanto o índice externo existiu, a mudança era estrutural, e o Slack registra a deliberação (Marcos e Thiago propuseram o teste; Rafael autorizou reverter). Não é estável: no HEAD a busca por nome do painel usa `ilike` em `PacienteController`, e não há Scout nem Meilisearch no `composer.json` nem no `docker-compose.yml`. Um teste que não permanece no HEAD não é decisão arquitetural vigente; a busca continua no PostgreSQL.
