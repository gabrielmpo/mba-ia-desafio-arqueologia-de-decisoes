# ADR-004: Anexos de agendamento no disco local do servidor

- Status: Superseded
- Date: 2019-06-07
- superseded by: [ADR-011](./ADR-011-anexos-no-s3-com-url-temporaria.md)

## Contexto

Em 2019-06-07 a recepção passou a enviar exames e documentos no agendamento. O sistema ainda rodava numa única VPS, descrita em `docs/ARQUITETURA.md`: nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor.

O upload gravava o arquivo no disco local e o download passava pelo Laravel, que conferia o login antes de entregar o arquivo.

## Opções Consideradas

Needs Input: nem o commit `33e9bfb`, nem `docs/ARQUITETURA.md`, nem o Slack registram alternativas consideradas em 2019 (disco local versus object storage ou outro meio). A documentação de 2019 apenas descreve o disco `anexos` em `config/filesystems.php`.

## Decisão

Guardar anexos no disco local do servidor, no disco Laravel `anexos` configurado em `config/filesystems.php`, separados por agendamento. O download autenticado ficava em GET /anexos/{id}, entregue pela aplicação.

## Consequências Positivas

- Implementação simples no MVP, coerente com uma única VPS e um único processo de aplicação.
- O arquivo não ficava público: o download exigia login.

## Consequências Negativas

- O arquivo ficava preso à máquina que recebeu o upload.
- Com sessão também em arquivo (`SESSION_DRIVER=file` no `.env.example` inicial), o desenho assumia uma instância só. Isso está registrado como problema em 2021, não em 2019.

Em 2021-08-10, depois da segunda instância atrás do balanceador, anexos enviados numa instância davam 404 na outra. A decisão de disco local foi substituída pelo S3 (ADR-011).

## Evidências

- Commit: `33e9bfbf232e493b626f3cb807611058848d71d4` (2019-06-07, upload de anexos no agendamento).
- Arquivos: `config/filesystems.php` (o disco `anexos` local foi acrescentado nesse commit); `app/Http/Controllers/AnexoController.php`; `database/migrations/2019_06_07_110000_create_anexos_table.php`; `docs/ARQUITETURA.md`.
- Rastros: `docs/ARQUITETURA.md` (seção Anexos); `contexto/slack/arquitetura.md` (2021-08-10, anexo no disco local do servidor).
