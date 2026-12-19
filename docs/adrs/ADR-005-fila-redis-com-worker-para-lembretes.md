# ADR-005: Fila Redis com worker dedicado para envio de lembretes

- Status: Accepted
- Date: 2020-02-12
- relates to: [ADR-003](./ADR-003-lembretes-por-email.md)
- relates to: [ADR-012](./ADR-012-sessoes-e-cache-no-redis.md)

## Contexto

O comando `lembretes:enviar` rodava a cada 10 minutos e enviava cada e-mail de forma síncrona, com uma conexão SMTP por mensagem. Com 3 clínicas, Juliana Prado registrou que rodava em cerca de 20 segundos.

Em 2020-02-11 a Clínica Movimento reclamou de lembrete duplicado, às vezes triplicado. Marcos Teixeira viu no log que a execução das 18h tinha levado 14 minutos. Como o cron chamava a cada 10 minutos, a execução seguinte começava antes da anterior terminar e as duas pegavam os mesmos agendamentos. O SMTP da VPS ficava lento à tarde.

Rafael Lima sugeriu `withoutOverlapping` como paliativo. Juliana respondeu que isso evitaria a duplicação, mas atrasaria lembretes, sem resolver o tempo. A decisão combinada naquele dia foi tirar o envio de dentro do comando e manter o `withoutOverlapping`.

## Opções Consideradas

Discutidas em 2020-02-12 no Slack `#arquitetura`:

1. Driver `database` da fila do Laravel. Marcos apontou que era o mais fácil: só a tabela `jobs`. Rafael recusou: o worker faria polling e lock o tempo todo na tabela, pesando no PostgreSQL da VPS, e havia dúvida de em qual schema essa tabela ficaria (o sistema ainda usava um schema por clínica).
2. Amazon SQS. Juliana considerou a opção; Rafael recusou abrir conta na AWS só para ter fila e disse que reveriam se um dia fossem para a AWS.
3. Redis: subir Redis na VPS e rodar o worker em processo separado. Juliana considerou Redis leve. Foi a opção fechada.

`withoutOverlapping` sozinho foi tratado como paliativo insuficiente para o tempo de envio; mesmo assim entrou no schedule junto com a fila.

## Decisão

Usar fila Redis e um worker dedicado. O comando passou a ser `lembretes:enfileirar`: só seleciona o que precisa sair e despacha um job por lembrete. O job `EnviarLembreteAgendamento` corre na fila `notificacoes`, separada da `default` porque haveria outras coisas nesta última.

Complementos registrados:

- 2020-02-12: Redis e worker no `docker-compose`;
- 2020-02-13: job de envio;
- 2020-02-17: `lembretes:enviar` vira `lembretes:enfileirar`, com `withoutOverlapping`; deploy combinado para segunda de manhã, não sexta;
- 2020-02-19: tabela `failed_jobs`;
- 2020-02-27: trava no cache por agendamento para não despachar o mesmo lembrete duas vezes se o worker atrasar.

O worker em produção, segundo o Slack de 2020-02-17, rodava no container `worker` com supervisor.

## Consequências Positivas

- O enfileiramento passou a levar cerca de 3 segundos (Juliana, 2020-02-17).
- Deixaram de chegar reclamações de duplicado a partir de 2020-02-18.
- Jobs da fila `notificacoes` puderam ser reprocessados no incidente de 2022-04-12, conforme o postmortem.

## Consequências Negativas

- Passou a existir Redis e um processo worker para operar, além da aplicação web.
- A trava de 2020 usava o cache; o driver padrão de cache só foi para Redis em 2021-08-17 (ADR-012). Até lá o `.env.example` mantinha `CACHE_DRIVER=file`.
- Timeout, tries e backoff do job precisaram de ajuste em 2024-03-12; esse ajuste operacional está no índice como caso que não pede ADR.

A fila Redis e o worker continuam no HEAD (`QUEUE_CONNECTION=redis`, serviço `worker`, fila `notificacoes`).

## Evidências

- Commits: `e4cf1d529e4d30ee85d420fffeab644f8dae13a1` (2020-02-12); `2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d` (2020-02-13); `d79772dcc23b7b2158cfb6e051cba7285b812311` (2020-02-17); `62520257bc81ca9a0e1ce1ebe6a8859f8ea328b5` (2020-02-19); `8142e75d0b2ee1555c2af49408d22b04ab9c85ae` (2020-02-27).
- Arquivos: `app/Console/Commands/EnfileirarLembretes.php`; `app/Jobs/EnviarLembreteAgendamento.php`; `app/Console/Kernel.php`; `docker-compose.yml`; `config/queue.php`; `database/migrations/2019_08_19_000000_create_failed_jobs_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18).
