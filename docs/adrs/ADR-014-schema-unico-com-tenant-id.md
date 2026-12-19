# ADR-014: Schema único com tenant_id e escopo global na aplicação

- Status: Accepted
- Date: 2022-05-20
- supersedes: [ADR-002](./ADR-002-isolamento-por-schema-por-clinica.md)
- depends on: [ADR-013](./ADR-013-criptografia-de-cpf-e-notas-clinicas.md)

## Contexto

Em 2022-04-12 a release 2.14 (coluna `convenio`) exigiu `tenants:migrate` em 380 schemas. O comando levou cerca de 5h30. Código novo no ar com schemas ainda não migrados gerou erro 500 no painel e no app. O postmortem de 2022-04-14 registrou a ação "Avaliar o modelo de multi-tenancy", com prazo 2022-05-20.

Rafael Lima lembrou dois problemas: o tempo de migration cresce com o número de clínicas (380 então, previsão comercial acima de 600 até o fim de 2023); durante o deploy existe estado misto.

A DPO já tinha condicionado a unificação à criptografia de campos (ADR-013). A reunião leu esse e-mail.

## Opções Consideradas

Registradas na ata de 2022-05-20:

**(a)** Manter um schema por clínica e paralelizar `tenants:migrate`. Protótipo da Juliana: cerca de 50 minutos com 8 processos, contra 5h30. Descartada: só reduz o tempo; o tempo continua crescendo com o número de clínicas; o deploy continua com estado misto; paralelismo limitado pela carga do banco; índices em paralelo podem derrubar o desempenho.

**(b)** Um banco por clínica, levantada pelo Thiago por completude. Descartada: piora a migration (380 bancos e conexões separadas) e o limite de conexões do RDS já preocupava.

**(c)** Schema único com Row Level Security do Postgres, trazida pela Beatriz. Descartada por dois motivos: conflito com pool de conexões (variável de sessão por request/transação, risco de herdar a clínica anterior) e falta de domínio de RLS no time.

**(d)** Schema único com coluna `tenant_id` e escopo global na aplicação: trait `BelongsToTenant`, middleware de identificação da clínica, jobs com `tenant_id` no payload, `php artisan migrate` único. Escolhida.

A opção (d) é, em essência, a alternativa descartada em 2019 (coluna de clínica + filtro). Em 2019 o motivo do descarte foi o risco de consulta sem filtro. Em 2022 o risco foi aceito com mitigações: testes de isolamento e revisão obrigatória de `withoutGlobalScopes` e `DB::table`. A separação física deixava de existir; a mitigação combinada foi a criptografia da ADR-013.

## Decisão

Unificar as tabelas das clínicas no schema único, com `tenant_id`, escopo global nos models e middleware que identifica a clínica da requisição. Encerrar `tenants:migrate`.

A ata escolheu essa opção porque a migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto.

Implementação:

- 2022-06-07: escopo global (`396964c`);
- 2022-06-08: middleware `IdentificarTenant` (`e75b0d0`);
- 2022-06-09: `tenant_id` e migrations da clínica de volta a `database/migrations` (`08fab1a`);
- 2022-06-14: comando para copiar dados dos schemas (`f60eb60`);
- 2022-06-21: testes de isolamento (`f61f605`);
- 2022-06-27: janela de sábado concluída, contagens batendo (Slack);
- 2022-06-28: remove schema por clínica (`827b1b7`);
- 2022-07-12: tenant da API identificado pelo dono do token (`9356b12`);
- 2022-08-09: remove comandos de migração já executados (`d7a7363`).

## Divergência sobre o motivo

Duas fontes divergem sobre o motivo da unificação:

- Ata de 2022-05-20: o motivo é o deploy (tempo de migration e estado misto). Thiago citou queda de conexões e possível RDS menor como efeito colateral bem-vindo. Rafael pediu para não vender a mudança internamente como economia, "porque o motivo é o deploy".
- Slack `#geral` de 2023-10-17: Helena Duarte afirmou que a unificação do banco foi para economizar no RDS. Thiago respondeu que a conta caiu bastante depois disso. Helena disse que colocaria isso no slide do conselho.

Fonte adotada: a ata de 2022-05-20. Ela registra a reunião que escolheu a opção, lista as alternativas e traz o pedido explícito de Rafael para não tratar economia como motivo. O Slack de 2023 é posterior, em conversa de apresentação ao conselho, e não reabre a ata. A queda de custo pode ter ocorrido como efeito; as fontes não autorizam tratá-la como motivo da decisão.

## Consequências Positivas

- Uma migration por release, sem percorrer centenas de schemas.
- Sem estado misto de schema durante o deploy.
- `tenants:migrate`, `tenants:criar` e `DefinirSchemaTenant` saíram do código.

## Consequências Negativas

- Uma consulta que fuja do escopo global (`DB::table`, SQL cru, `withoutGlobalScopes`) pode ler outra clínica. A mitigação registrada foram testes de isolamento e revisão desses usos.
- A garantia deixa de ser física e passa a ser de aplicação + criptografia de campos.
- `docs/ARQUITETURA.md` continua descrevendo schema por clínica, `DefinirSchemaTenant` e `database/migrations/tenant`. Esse retrato não vale no HEAD.

No HEAD, `IdentificarTenant`, `BelongsToTenant`, `TenantScope` e `tenant_id` nas tabelas da clínica são o mecanismo vigente. `users` também usa `BelongsToTenant`.

## Evidências

- Commits: `bc6e413514fbe570e658e48d6b2295613e058b49` (2022-04-11, convênio); `a3612e0b662771e0880f23e6272387591b1ef243` (2022-04-14, postmortem); `396964c118618412a1348f5e32f91c7936a3d59d` (2022-06-07); `e75b0d0be105ca7bb80710b31dff58e9f4a14d43` (2022-06-08); `08fab1a32bdad056719035be7f9ff32346cc3092` (2022-06-09); `f60eb60863b5805ba133ad1a2eb58d95ac4f8961` (2022-06-14); `f61f6057e15d1fc064616766bfdc744c7a7e3e86` (2022-06-21); `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (2022-06-28); `9356b121db7b7a40b395f9a8108f1ccced9e6bb0` (2022-07-12).
- Arquivos: `app/Tenancy/BelongsToTenant.php`; `app/Tenancy/TenantScope.php`; `app/Tenancy/TenantContext.php`; `app/Http/Middleware/IdentificarTenant.php`; `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`; `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`; `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`; `docs/ARQUITETURA.md`; `docs/postmortems/2022-04-12-deploy-travado.md`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/slack/arquitetura.md` (2022-05-20 e 2022-06-27); `contexto/slack/geral.md` (2023-10-17); `contexto/emails/2022-05-03-dpo-criptografia.md`.
