# ADR-007: SMS via Twilio como canal padrão dos lembretes

- Status: Accepted
- Date: 2020-03-16
- supersedes: [ADR-003](./ADR-003-lembretes-por-email.md)
- amended by: [ADR-015](./ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)
- relates to: [ADR-006](./ADR-006-interface-canal-lembrete.md)

## Contexto

Em 2020-03-10 Helena Duarte relatou que as clínicas diziam que o paciente não lê e-mail. A Odonto Vila Mariana mediu faltas de 22% em fevereiro. As clínicas pediam SMS; muitas também pediam WhatsApp, que Juliana Prado considerou burocrático naquele momento. SMS dava para fazer rápido.

O canal vigente era e-mail (ADR-003). A abstração de canal foi decidida no mesmo dia (ADR-006).

## Opções Consideradas

1. Continuar só no e-mail e melhorar texto ou horário (por exemplo 24h antes e de novo 2h antes). Marcos Teixeira levantou essa opção. Helena respondeu que o paciente não abre o e-mail, então não era questão de horário. Rafael concordou: ficar só no e-mail não resolvia as faltas.
2. SMS por provedor externo. Rafael: "não vou inventar nada"; olhou o Twilio, API simples e com número brasileiro.
3. WhatsApp naquele momento. Juliana considerou o WhatsApp oficial burocrático; Helena pediu para deixar preparado, sem adotá-lo em 2020.

## Decisão

Adotar SMS como canal dos lembretes, via Twilio, atrás da interface `CanalLembrete`.

Linha do tempo no git e no Slack:

- 2020-03-10: decisão de ir de SMS; Rafael faria a interface; Marcos plugaria o Twilio;
- 2020-03-11: conta Twilio criada; credenciais no `.env` de produção;
- 2020-03-12: `SmsTwilio` e `config/lembretes.php`, ainda com default `email`;
- 2020-03-16: default de `lembretes.canal` passa a `sms`; `LEMBRETES_CANAL=sms` no `.env.example`; SMS em produção nas 3 parceiras primeiro.

O envio usava Guzzle contra a API do Twilio, sem SDK específico no `composer.json` daquele commit.

## Consequências Positivas

- O lembrete deixou de depender de o paciente abrir e-mail.
- O job continuou falando só com `CanalLembrete`.

## Consequências Negativas

- Custo por mensagem. Em 2023-09-12 Rafael ainda descreveu o SMS como caro por mensagem e menos lido que o WhatsApp; no piloto de 2023 o SMS sozinho correspondia a 18% de faltas.
- Dependência de provedor externo. Em 2024-03-12 o Twilio estourou timeout e expôs problema de timeout/retry do job (caso operacional listado no índice).
- Pacientes sem telefone válido ficavam de fora; houve correção de telefone sem DDD em 2020-09-09 (`13eb367`), fora do escopo desta ADR.

O SMS deixou de ser o canal principal em 2023-09-12 e permanece como fallback (ADR-015). Por isso esta ADR continua Accepted, emendada, e não Superseded: o canal SMS segue no sistema.

## Evidências

- Commits: `8aad430050f5c92105c156df9f0f32b597241d66` (2020-03-12); `ecca671ee90ae556433cf8878f91fc705bf215a5` (2020-03-16, default `sms`).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`; `config/lembretes.php`; `composer.json`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16); `contexto/slack/geral.md` (2023-09-12, SMS como fallback e custo).
