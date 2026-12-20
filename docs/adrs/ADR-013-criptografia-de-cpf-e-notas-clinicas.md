# ADR-013: Criptografia de CPF e notas clínicas, com hash para busca

- Status: Accepted
- Date: 2022-05-04

## Contexto

Depois do incidente de migration por schema (2022-04-12), o time consultou a DPO sobre unificar os dados das clínicas. Paula Mendes respondeu por e-mail em 2022-05-03: unificar não é proibido pela LGPD, mas muda a proteção que a separação física dava de graça.

A criptografia de disco do banco gerenciado na AWS já existia. A DPO escreveu que isso protege contra outro risco (levar o disco ou um backup) e não protege contra acesso pela aplicação nem contra consulta que traga registro de outra clínica em texto claro.

A ata de 2022-05-20 trata essa criptografia como condição: a unificação só começaria depois de a criptografia estar em produção e os dados existentes convertidos.

`notas_clinicas` está na tabela `agendamentos`, não em `pacientes`. O e-mail e a ata falam em "notas clínicas" sem nomear a tabela; o código e os testes mostram o campo no agendamento.

## Opções Consideradas

A DPO registrou:

1. Criptografia em nível de campo para notas clínicas e CPF, feita pela aplicação.
2. Confiar só na criptografia em repouso do banco gerenciado. A DPO rejeitou essa opção como insuficiente para o cenário de unificação.
3. Busca por CPF: como o CPF criptografado não pode ser pesquisado diretamente, guardar ao lado um HMAC com chave própria; a busca compara essa impressão digital. A chave fica separada do banco, como a chave de criptografia.
4. Unificar só depois da criptografia pronta e dos dados convertidos. A DPO não recomendou fazer as duas coisas ao mesmo tempo nem criptografar depois.

Rafael Lima respondeu em 2022-05-04: fariam a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para busca do jeito descrito, e só depois mexeriam na estrutura do banco.

Needs Input: as fontes não registram outros algoritmos ou bibliotecas avaliados além do cast `encrypted` do Laravel e do HMAC-SHA256 descritos depois na ata.

## Decisão

Criptografar `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel. Guardar `cpf_hash` (HMAC-SHA256 com chave própria) para a busca e a unicidade por CPF. Converter os dados existentes com comando próprio. Só então unificar o banco.

Implementação:

- 2022-05-10: casts e `cpf` como `text` (`1be1d22`);
- 2022-05-12: `cpf_hash` e busca por CPF (`98ff77d`);
- 2022-05-17: comando `pacientes:criptografar` (`1896d92`);
- 2022-05-24: testes de criptografia e busca (`0b019de`).

A ata de 2022-05-20 afirma que casts e `cpf_hash` já estavam em produção desde 2022-05-17; faltava confirmar a conversão em todos os schemas até 2022-05-27.

## Consequências Positivas

- Quem lê a tabela vê texto cifrado; a aplicação, com a chave, lê o valor.
- A recepção continua buscando paciente por CPF, via `cpf_hash`.
- A unificação de 2022 pôde seguir a ordem pedida pela DPO.

## Consequências Negativas

- CPF deixa de ser pesquisável por igualdade direta ou `LIKE` no valor claro.
- Perder `APP_KEY` ou `CPF_HASH_KEY` impede leitura ou busca.
- A conversão dos dados antigos foi um passo operacional extra, schema a schema enquanto o isolamento antigo ainda existia.
- O comando `pacientes:criptografar` permanece no HEAD.

## Evidências

- Commits: `1be1d2263713a962e87f4fadc2d13e584cc94b6c` (2022-05-10); `98ff77d5258c648f8b977eb64405bfd9fa09739f` (2022-05-12); `1896d92d18c9b63f4c8b6fec23fa66b33cc26f59` (2022-05-17); `0b019dedcf2340e775915175c5a0a1acc6f916c3` (2022-05-24).
- Arquivos: `app/Models/Paciente.php`; `app/Models/Agendamento.php`; `app/Criptografia/HashCpf.php`; `app/Console/Commands/CriptografarDadosPacientes.php`; `app/Http/Controllers/PacienteController.php`; `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`; `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`; `tests/Feature/CriptografiaTest.php`; `config/app.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção Condição para a migração).
