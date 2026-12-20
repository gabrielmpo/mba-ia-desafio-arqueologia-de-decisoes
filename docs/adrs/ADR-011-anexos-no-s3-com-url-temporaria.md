# ADR-011: Anexos no S3 com URL temporária

- Status: Accepted
- Date: 2021-08-10
- supersedes: [ADR-004](./ADR-004-anexos-em-disco-local.md)
- depends on: [ADR-010](./ADR-010-migracao-da-vps-para-aws.md)

## Contexto

Em 2021-08-10 Thiago Fonseca subiu a segunda instância da aplicação atrás do balanceador. No mesmo dia a Clínica Movimento relatou anexo sumido: exame enviado de manhã dava 404. Marcos Teixeira reproduziu de forma intermitente. Juliana Prado explicou: o anexo ia para o disco local `anexos` de `config/filesystems.php`; o upload caía numa instância e o download na outra.

Rafael Lima mandou tirar a segunda instância até resolver. Em seguida decidiu o destino dos anexos. A sessão em arquivo foi tratada no mesmo incidente e está na ADR-012.

## Opções Consideradas

A única opção registrada para os anexos foi S3, com download por URL pré-assinada (`temporaryUrl`) expirando em poucos minutos, arquivo nunca público. Thiago criaria bucket com bloqueio de acesso público e criptografia, e uma role só com put/get. Juliana faria upload e download. Thiago faria o disco S3 (MinIO no compose de desenvolvimento) e um comando para copiar o que já estava no disco local `anexos` de `config/filesystems.php`.

Needs Input: as fontes não registram alternativas ao S3 (disco compartilhado, sticky session no balanceador, outro object storage). Manter uma única instância foi contenção temporária, não a solução escolhida.

## Decisão

Guardar anexos no S3. O download passa a redirecionar para URL temporária. O bucket não é público.

Implementação:

- 2021-08-10: disco S3 e MinIO no compose (`72295a3`);
- 2021-08-11: `ArmazenamentoAnexos` e URL temporária (`1eec607`);
- 2021-08-12: comando `anexos:migrar-para-s3`;
- 2021-08-18: anexos copiados (cerca de 41 mil arquivos), duas instâncias de volta;
- 2021-08-19: arquivos locais conferidos e apagados.

No HEAD o disco de anexos continua `s3`, a validade da URL é 10 minutos, e o compose de desenvolvimento usa a imagem adobe/s3mock desde 2025-07-08 (`23ac85a2d81e81e9e46ead4bfd469b35a6a0de5c`), no lugar do MinIO combinado em 2021. A troca do mock local não reabre esta decisão.

## Consequências Positivas

- Upload e download deixam de depender da instância que atendeu o request.
- O arquivo não fica público; o acesso de leitura é por URL com prazo.
- Teste de 2021-08-18 alternando instância passou, segundo Marcos no Slack.

## Consequências Negativas

- A aplicação passa a depender de S3 (e de um substituto local no compose).
- Credencial, bucket e role entram na operação.
- O download deixa de ser o Laravel entregando o arquivo depois de conferir o login: o controller autentica e redireciona para a URL temporária.

## Evidências

- Commits: `72295a38d27795c98bbb8ef6b4d4945ca217c90e` (2021-08-10); `1eec607b7224b31120340e53d9a06d750b6213fa` (2021-08-11); `220dd2ef651ee0203c975ffa143af1b53adb5748` (2021-08-12); `23ac85a2d81e81e9e46ead4bfd469b35a6a0de5c` (2025-07-08, s3mock no compose).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`; `app/Http/Controllers/AnexoController.php`; `config/filesystems.php`; `docker-compose.yml`; `composer.json`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19).
