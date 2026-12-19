# ADR-010: Migração da hospedagem da VPS única para a AWS

- Status: Accepted
- Date: 2021-06-07

## Contexto

O kickoff de 2019 e `docs/ARQUITETURA.md` descrevem produção numa única VPS: nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, backup diário pelo provedor, deploy com `scripts/deploy.sh`.

Em 2020-02-12 Rafael Lima recusou abrir conta na AWS só para ter fila SQS e disse que reveriam se um dia fossem para a AWS.

Em 2021-05-11 o código ganhou configuração para rodar atrás de load balancer (`TrustProxies` e log em `stderr`). Em 2021-06-07 Rafael registrou no Slack `#arquitetura` que a migração da VPS para a AWS tinha terminado na sexta: RDS, ElastiCache, aplicação e worker rodando lá; a VPS desligaria no dia 30. No dia seguinte o script de deploy da VPS foi removido.

## Opções Consideradas

Needs Input: as fontes não registram a discussão que escolheu a AWS, nem alternativas de hospedagem (permanecer na VPS, outro provedor, outro desenho de RDS/ElastiCache). O Slack só registra o término da migração. Também não há ata dessa mudança.

O postmortem de 2022-04-12 descreve o estado já na AWS: Postgres gerenciado (RDS), duas instâncias da aplicação atrás de balanceador, um contêiner de worker, Redis gerenciado (ElastiCache) para fila e sessões, Sentry para erros. Essa descrição é posterior à migração e ao ajuste de anexos/sessão de agosto de 2021.

## Decisão

Hospedar o Horalis na AWS, com banco no RDS e Redis no ElastiCache, aplicação e worker fora da VPS original.

O que o git mostra em volta dessa data:

- `69b2887` (2021-05-11): configuração para load balancer;
- `cad4e26` (2021-06-08): remove `scripts/deploy.sh`, `scripts/crontab` e a unit do supervisor da VPS;
- `d93c79b` (2021-06-15): scheduler em contêiner próprio no compose;
- `3f8c39d` (2021-06-22): rota de health check.

Needs Input: as fontes não dizem se a decisão de migrar foi tomada em maio, antes, ou em outra data. A data desta ADR é a do registro no Slack de que a migração tinha terminado.

## Consequências Positivas

- Banco e Redis gerenciados, fora da VPS única de 2019.
- Caminho aberto para mais de uma instância da aplicação atrás de balanceador.

## Consequências Negativas

- A segunda instância, ligada em 2021-08-10, expôs anexos em disco local e sessão em arquivo (ADR-011 e ADR-012). A migração de hospedagem sozinha não tornou a aplicação apta a várias instâncias.
- `docs/ARQUITETURA.md` continua descrevendo a VPS e o `scripts/deploy.sh`, que já não existem no HEAD.
- O limite de conexões do RDS aparece depois como preocupação na ata de 2022-05-20, na discussão de um banco por clínica.

A hospedagem em AWS permanece o retrato das fontes posteriores (postmortem de 2022, e-mail da DPO sobre criptografia de disco no banco gerenciado). O `docker-compose.yml` do HEAD descreve o ambiente de desenvolvimento, não a topologia de produção.

## Evidências

- Commits: `69b2887b6af87ae28086a233c1d35914f7a477fa` (2021-05-11); `cad4e262aea79e3908d6ed40c086e6c8707fd116` (2021-06-08); `d93c79ba68e899bda630e253308c6f2448b2a726` (2021-06-15); `3f8c39d61acd6ac387c10c0d28264dcbf4065c29` (2021-06-22); `48fa4b5607e100d644f0786655fdc05b77d9d986` (2019-06-25, script de deploy na VPS, depois removido).
- Arquivos: `scripts/deploy.sh`; `app/Http/Middleware/TrustProxies.php`; `docker-compose.yml`; `docs/ARQUITETURA.md`; `docs/postmortems/2022-04-12-deploy-travado.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`; `contexto/slack/arquitetura.md` (2020-02-12 e 2021-06-07); `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md` (banco na AWS com criptografia de disco).
