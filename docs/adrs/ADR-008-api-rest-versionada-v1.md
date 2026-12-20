# ADR-008: API REST versionada em /api/v1 para o app do paciente

- Status: Accepted
- Date: 2021-02-17
- relates to: [ADR-001](./ADR-001-monolito-laravel-com-blade.md)

## Contexto

Em 2021-02-17 Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do app do paciente: ver horários livres, marcar, ver agendamentos e cancelar. Beatriz precisava de uma API. Rafael confirmou que tudo era Blade e que a API moraria no mesmo monólito, em `routes/api.php`.

`docs/ARQUITETURA.md` (2019) listava como próximo passo um app em React Native consumindo API GraphQL. Essa previsão não se cumpriu.

A autenticação da API foi decidida na mesma conversa e está na ADR-009.

## Opções Consideradas

Estilo da API:

- REST, conforme a proposta de Beatriz. Needs Input: as fontes de 2021 não registram GraphQL como opção reavaliada nessa conversa, apesar da previsão de 2019 em `docs/ARQUITETURA.md`. No git não há rastro de GraphQL.

Onde colocar a versão:

1. Versão na URL, /api/v1. Beatriz: app de loja não permite forçar atualização; paciente pode ficar meses com versão velha; o contrato não pode quebrar; mudança grande vira /api/v2 e a v1 continua viva.
2. Versão no header. Marcos Teixeira perguntou se não seria mais "correto". Beatriz: na URL é mais fácil de enxergar no log e de rotear; no app é só a base URL. Rafael: "vai de URL. simples".

## Decisão

Expor uma API REST no mesmo monólito, com versão na URL em /api/v1. A v1 permanece enquanto houver app antigo nas lojas.

Implementação em março de 2021: login por token, horários livres, agendamentos, cancelamento e testes da v1. Em 2021-03-24 Beatriz anunciou /api/v1 em produção. Em 2023-08-01 ela registrou que o app 3.0 continuava usando /api/v1, sem necessidade de v2.

O app mobile em si não está neste repositório.

## Consequências Positivas

- Contrato estável para clientes que não atualizam ao mesmo tempo.
- Painel Blade e API compartilham o mesmo monólito e o mesmo modelo de agenda.

## Consequências Negativas

- Qualquer quebra incompatível exige nova versão e convivência com a v1.
- A identificação da clínica na API mudou mais de uma vez (schema + header `X-Clinica`, depois cabeçalho, depois dono do token em `9356b12`). Isso é evolução do tenancy, não uma nova versão da API.

No HEAD, `routes/api.php` continua com prefixo `v1` e os endpoints de token, horários e agendamentos.

## Evidências

- Commits: `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (2021-03-04); `c1f87bc663c37552fe840188153a5a9cd3dc9d40` (2021-03-09); `5d1b376bcff091eec242a19917bb923bbaf79abc` (2021-03-11); `b2673615d8f79e10ff325c6a73d3fc7eaaf36fd3` (2021-03-17); `4f09b9cc92ba4f9a98cd5bb7c585511f180a7934` (2021-03-23).
- Arquivos: `routes/api.php`; `app/Http/Controllers/Api/V1/AuthController.php`; `app/Http/Controllers/Api/V1/HorarioController.php`; `app/Http/Controllers/Api/V1/AgendamentoController.php`; `docs/ARQUITETURA.md`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24 e 2023-08-01).

Divergência de previsão versus execução: `docs/ARQUITETURA.md` previa GraphQL; o Slack de 2021-02-17 e o código adotam REST /api/v1. Esta ADR adota o Slack e o git, porque registram a decisão efetivamente tomada e implementada. O documento de 2019 descreve um próximo passo que não foi executado.
