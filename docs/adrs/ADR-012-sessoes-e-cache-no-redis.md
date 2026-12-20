# ADR-012: Sessões e cache no Redis

- Status: Accepted
- Date: 2021-08-10
- depends on: [ADR-010](./ADR-010-migracao-da-vps-para-aws.md)
- relates to: [ADR-005](./ADR-005-fila-redis-com-worker-para-lembretes.md)

## Contexto

No mesmo 2021-08-10 em que a segunda instância quebrou o download de anexos, a Clínica Movimento e o time viram gente sendo deslogada do nada. Juliana Prado: a sessão estava em arquivo, storage/framework/sessions; ao trocar de instância, a sessão se perdia.

`docs/ARQUITETURA.md` (2019) descreve sessão padrão do Laravel em arquivo. O Redis já existia para a fila desde 2020 (ADR-005) e, depois da ADR-010, no ElastiCache.

O cache padrão também era `file` até esta mudança. A trava de lembrete duplicado (ADR-005) usava `Cache::add`.

## Opções Consideradas

Para a sessão, a opção registrada foi `SESSION_DRIVER=redis`, reusando a conexão Redis já existente. Rafael: "e no mesmo movimento a sessão vai pro Redis, que a gente já tem no ElastiCache".

Needs Input: as fontes não registram sessão em banco, sticky session ou outro store como alternativas discutidas.

Para o cache, o commit `4e96d46` troca o default de `file` para `redis` junto com a sessão. Needs Input: o Slack de 2021-08-10 fala explicitamente da sessão no Redis; não fala da troca do cache. A evidência da troca de cache é o commit, sem o porquê escrito.

## Decisão

Passar a sessão HTTP para o Redis. No mesmo commit de 2021-08-17, o driver padrão de cache também passou a Redis.

Contenção imediata em 2021-08-10: voltar a uma instância. A sessão no Redis entrou em produção junto com a volta das duas instâncias em 2021-08-18, segundo Thiago no Slack.

## Consequências Positivas

- A sessão deixa de ficar presa ao disco da instância que fez o login.
- Com duas instâncias atrás do balanceador, o logout espontâneo por troca de máquina deixa de ser o comportamento esperado.
- Cache compartilhado entre instâncias, relevante para a trava `lembretes:enfileirado`.

## Consequências Negativas

- Login do painel passa a depender do Redis, além do banco.
- Indisponibilidade do Redis afeta sessão, cache e fila.

No HEAD, `.env.example` traz `SESSION_DRIVER=redis` e `CACHE_DRIVER=redis`.

## Evidências

- Commits: `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` (2021-08-17, sessões no Redis); `e4cf1d529e4d30ee85d420fffeab644f8dae13a1` (2020-02-12, Redis já usado pela fila).
- Arquivos: `config/session.php`; `config/cache.php`; `.env.example`; `docs/ARQUITETURA.md`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18); `docs/ARQUITETURA.md` (sessão em arquivo, retrato de 2019).
