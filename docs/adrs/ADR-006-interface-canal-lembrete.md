# ADR-006: Abstração CanalLembrete para o envio de lembretes

- Status: Accepted
- Date: 2020-03-10
- relates to: [ADR-007](./ADR-007-sms-via-twilio-como-canal-padrao.md)
- relates to: [ADR-016](./ADR-016-whatsapp-como-canal-principal-com-fallback-sms.md)

## Contexto

Em 2020-03-10 ficou decidido passar os lembretes para SMS (ADR-007). No mesmo dia, Helena Duarte pediu para deixar preparado um futuro WhatsApp. Rafael Lima recusou acoplar o job ao Twilio: o job não chamaria o Twilio direto.

Naquele momento o envio já saía da fila (ADR-005) e o canal em uso era e-mail (ADR-003).

## Opções Consideradas

1. O job chamar o provedor de SMS diretamente.
2. Uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, o e-mail como uma implementação e o SMS como outra; WhatsApp, quando viesse, seria mais uma implementação.

A opção 1 não foi adotada. Rafael registrou a opção 2 no Slack no mesmo dia.

Sobre quem escolhe o canal, Juliana perguntou se a clínica escolheria nas configurações. Rafael respondeu: "por enquanto simples: um canal pra todo mundo, configurado no .env".

Needs Input: as fontes não registram outras formas de extensão além da interface e da escolha global no `.env`.

## Decisão

Introduzir a interface `CanalLembrete` e fazer o job depender dela, não de um provedor. O e-mail virou `EmailCanal`. A escolha do canal ativo ficou em configuração (`config/lembretes.php` / `.env`), um canal para todas as clínicas.

O commit `850b301` (2020-03-10) cria a interface, o `EmailCanal` e o bind no container, e remove o mailer `LembreteConsulta`.

## Consequências Positivas

- O job `EnviarLembreteAgendamento` deixou de conhecer SMTP ou Twilio.
- Em 2023 o WhatsApp entrou como mais uma implementação da mesma interface; Marcos Teixeira registrou que quase não mexeram no job, e Juliana Prado escreveu que "a interface de 2020 se pagou".

## Consequências Negativas

- A escolha de canal continuou global, não por clínica, até a cadeia WhatsApp → SMS de 2023.
- A interface evoluiu: no HEAD ela também declara `nome()` e `aceita(Paciente)`, acréscimos visíveis no commit da cadeia de fallback (`16d93d2`).

A interface permanece em `app/Lembretes/CanalLembrete.php`. A fábrica atual (`FabricaDeCanais`) monta a cadeia configurada em `config/lembretes.php`.

## Evidências

- Commits: `850b301b9730bc3157ab30506e9cbb5809d42bc2` (2020-03-10); `8aad430050f5c92105c156df9f0f32b597241d66` (2020-03-12, SMS como implementação); `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` (2023-09-12, fábrica e fallback sobre a mesma interface).
- Arquivos: `app/Lembretes/CanalLembrete.php`; `app/Jobs/EnviarLembreteAgendamento.php`; `app/Lembretes/FabricaDeCanais.php`; `app/Providers/AppServiceProvider.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10); `contexto/slack/geral.md` (2023-09-12).
