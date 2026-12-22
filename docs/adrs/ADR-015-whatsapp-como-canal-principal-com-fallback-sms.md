# ADR-015: WhatsApp como canal principal dos lembretes, com fallback para SMS

- Status: Accepted
- Date: 2023-09-12
- amends: [ADR-007](./ADR-007-sms-via-twilio-como-canal-padrao.md)
- relates to: [ADR-006](./ADR-006-interface-canal-lembrete.md)

## Contexto

Helena Duarte pedia WhatsApp desde 2020. Em 2020 o time adotou SMS e deixou WhatsApp para depois, atrás da interface `CanalLembrete` (ADR-006 e ADR-007).

Em 2023 houve piloto em 40 clínicas, julho e agosto. Em 2023-09-12 Rafael Lima anunciou WhatsApp como canal principal em todas as clínicas, com SMS de fallback. Números do piloto, segundo o anúncio: faltas de 18% para 11%.

O código do canal Cloud API entrou em 2023-09-05; o opt-in `aceita_whatsapp` em 2023-09-06; a cadeia principal + fallback em 2023-09-12.

## Opções Consideradas

Por que não ficar só no SMS, perguntou Thiago Fonseca em 2023-09-12. Rafael: o SMS é o 18% do piloto; é caro por mensagem e o paciente lê muito menos que WhatsApp.

Por que Cloud API da Meta direto, e não um BSP, também perguntou Thiago. Juliana Prado: olharam dois BSPs; cobram por mensagem em cima do que a Meta já cobra e seriam mais um intermediário guardando dado de paciente. Rafael: a Cloud API direta ficou simples — template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.

Envio: WhatsApp só para paciente com `aceita_whatsapp`. Sem aceite, ou se a mensagem falhar, sai SMS.

Needs Input: as fontes nomeiam "dois BSPs" sem dizer quais. Também não registram outro provedor de WhatsApp além da Cloud API e desses BSPs.

## Decisão

Tornar o WhatsApp, via Cloud API da Meta, o canal principal dos lembretes, com SMS como fallback. Respeitar o opt-in no cadastro do paciente. Implementar como mais uma `CanalLembrete` e uma cadeia `CanalComFallback`, sem redesenhar o job.

`config/lembretes.php` passou de um único `canal` para `'canais' => ['whatsapp', 'sms']`.

O canal de e-mail ainda existia no código em 2023-09-12 e foi removido em 2023-12-05; essa remoção está no índice como caso que não pede ADR, porque o e-mail já não era o canal padrão desde 2020.

## Consequências Positivas

- Canal alinhado ao piloto de faltas e ao pedido antigo das clínicas.
- Falha ou ausência de aceite no WhatsApp não deixa o paciente sem o SMS que já existia.
- O job continua dependendo só de `CanalLembrete`.

## Consequências Negativas

- Dois provedores externos (Meta e Twilio) no caminho do lembrete.
- Paciente sem aceite não recebe WhatsApp.
- Template e credenciais da Meta entram na operação (`WHATSAPP_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_TEMPLATE`).
- Beatriz Nogueira registrou em 2023-09-12 que o aceite no app ficaria para a próxima versão; Needs Input: as fontes posteriores neste repositório não mostram o opt-in na API /api/v1.

No HEAD, `FabricaDeCanais` monta WhatsApp e SMS, com driver `log` em desenvolvimento.

## Evidências

- Commits: `174d1ba2171ab50deb1b0486cb7c47b5e2623919` (2023-09-05); `e1dc55ffc4ed867224f84cf2c1d29d423871706f` (2023-09-06); `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` (2023-09-12); `0e38e8f2ddfe90b42f1230dd6fed3175a4699a93` (2023-09-19, testes de fallback); `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (2023-12-05, remove e-mail).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`; `app/Lembretes/CanalComFallback.php`; `app/Lembretes/FabricaDeCanais.php`; `config/lembretes.php`; `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`; `app/Models/Paciente.php`; `tests/Unit/CanalComFallbackTest.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12); `contexto/slack/arquitetura.md` (2020-03-10, WhatsApp adiado).
