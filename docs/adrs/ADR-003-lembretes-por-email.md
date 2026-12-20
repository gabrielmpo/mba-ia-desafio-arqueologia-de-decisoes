# ADR-003: Lembretes de consulta por e-mail

- Status: Superseded
- Date: 2019-06-04
- superseded by: [ADR-007](./ADR-007-sms-via-twilio-como-canal-padrao.md)
- relates to: [ADR-005](./ADR-005-fila-redis-com-worker-para-lembretes.md)

## Contexto

O escopo do MVP, registrado na ata de 2019-04-02, incluía "lembrete do atendimento para o paciente por e-mail". A ata também diz que o envio de e-mail usaria o SMTP do provedor da VPS "por enquanto" e que os lembretes seriam um comando agendado no cron.

Em 2019-06-04 o comando `lembretes:enviar` entrou no código: percorria as clínicas, buscava agendamentos das próximas 24 horas sem lembrete, enviava o e-mail na hora e gravava `lembrete_enviado_em`. O scheduler rodava o comando a cada 10 minutos. `docs/ARQUITETURA.md` descreve esse fluxo e afirma que os pacientes só recebem lembretes por e-mail.

O envio síncrono dentro do comando é o mecanismo de entrega de 2019; a troca para fila está na ADR-005. Esta ADR trata do canal: e-mail.

## Opções Consideradas

Needs Input: as fontes de 2019 não registram alternativas ao e-mail no kickoff. SMS e WhatsApp só aparecem como pedido das clínicas em 2020-03-10.

O que está registrado em 2019:

- canal: e-mail;
- transporte: SMTP do provedor da VPS, provisório;
- disparo: comando no cron.

## Decisão

Enviar ao paciente um lembrete por e-mail, com até 24 horas de antecedência, por meio do comando agendado `lembretes:enviar` e do mailer `LembreteConsulta`.

Em 2019-06-03 Juliana Prado anunciou no Slack `#arquitetura` que o lembrete por e-mail estava pronto. Rafael Lima respondeu: "por enquanto síncrono mesmo, são 3 clínicas".

## Consequências Positivas

- O MVP cumpriu o combinado com as clínicas parceiras: o paciente recebia aviso do atendimento sem acessar o sistema.
- O canal usava a infraestrutura de e-mail já prevista (SMTP / Mailhog no compose de desenvolvimento).

## Consequências Negativas

- Dependia de o paciente ler e-mail. Em 2020-03-10 Helena Duarte relatou que seis clínicas diziam a mesma coisa: paciente não lê e-mail; a Odonto Vila Mariana mediu faltas de 22% em fevereiro.
- `docs/ARQUITETURA.md` permaneceu descrevendo lembrete só por e-mail depois de o canal padrão ter mudado.
- O envio síncrono, aceitável com 3 clínicas, gerou lembretes duplicados em 2020 quando o comando passou a levar mais tempo que o intervalo do cron (ADR-005).

O canal padrão passou a ser SMS em março de 2020 (ADR-007). A classe `EmailCanal` permaneceu no código até 2023-12-05 (`5b4aca3`), depois de o WhatsApp já ser o canal principal.

## Evidências

- Commits: `2187466d07265a1f018c23af82235832e0d99297` (2019-06-04, lembrete de consulta por email); `850b301b9730bc3157ab30506e9cbb5809d42bc2` (2020-03-10, e-mail vira `EmailCanal`); `5b4aca3d6165cd03e1c2420f945091cd2bd2686f` (2023-12-05, remove canal de e-mail).
- Arquivos: `app/Console/Commands/EnviarLembretes.php`; `app/Mail/LembreteConsulta.php`; `app/Lembretes/Canais/EmailCanal.php`; `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`; `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2); `contexto/slack/arquitetura.md` (2019-06-03 e 2020-03-10).
