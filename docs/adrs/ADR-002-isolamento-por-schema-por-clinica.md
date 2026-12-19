# ADR-002: Isolamento multi-tenant por um schema por clínica

- Status: Superseded
- Date: 2019-04-02
- superseded by: [ADR-014](./ADR-014-schema-unico-com-tenant-id.md)

## Contexto

O sistema guardaria dados de saúde de pacientes, tratados pela LGPD como dados sensíveis. No kickoff de 2019-04-02, Helena Duarte trouxe a orientação do advogado da empresa (Dr. Otávio): isolar os dados de cada clínica da forma mais forte que fosse viável, para que um erro de programação não expusesse pacientes de uma clínica para outra.

Naquele momento o banco já era PostgreSQL, configurado no primeiro commit. Schemas nomeados são um recurso desse banco; esta ADR trata do modelo de isolamento, não da escolha do SGBD.

## Opções Consideradas

1. Um schema por clínica no mesmo banco (`clinica_<slug>`), com as mesmas tabelas em cada schema. A aplicação identificaria a clínica pelo usuário logado e apontaria o `search_path` em cada requisição.
2. Banco único com coluna `clinica_id` em cada tabela, filtrando nas consultas.

A ata registra que a opção 2 foi descartada pelo risco de vazamento: bastaria uma consulta sem o filtro para mostrar dados de outra clínica. Com schemas separados, uma consulta esquecida não enxergaria outra clínica.

`docs/ARQUITETURA.md` (2019) repete o mesmo motivo: isolamento por schema por causa da LGPD, orientação do advogado, para que um filtro esquecido não mostre paciente de outra clínica.

## Decisão

Isolar cada clínica em seu próprio schema PostgreSQL. O schema `public` guardaria o que é comum (`tenants`, `users`). Cada clínica teria `clinica_<slug>` com as tabelas do dia a dia.

Implementação registrada no git:

- 2019-05-06: início (`wip tenancy`), tabela `tenants` com coluna `schema`;
- 2019-05-08: migrations da clínica em `database/migrations/tenant` e middleware `DefinirSchemaTenant` ajustando o `search_path`;
- 2019-05-10: comando `tenants:migrate`;
- 2019-05-17: comando `tenants:criar`.

Rafael ficou responsável por migrations em todos os schemas e pela criação de schema de clínica nova.

## Consequências Positivas

- Separação física dos dados de saúde entre clínicas, alinhada à orientação jurídica registrada em 2019.
- Uma consulta sem filtro de clínica, dentro de um schema, não alcançava tabelas de outra clínica.

## Consequências Negativas

- Toda migration de tabela da clínica precisava rodar schema a schema (`tenants:migrate`). O tempo crescia com o número de clínicas.
- O deploy podia ficar em estado misto: parte das clínicas no schema novo e parte no antigo.
- Em 2022-04-12 isso se materializou: 380 schemas, cerca de 5h30 de migration, clínicas com erro 500 até o próprio schema ser migrado (`docs/postmortems/2022-04-12-deploy-travado.md`).
- A API do paciente precisou resolver o schema antes do login: o app enviava o slug no header `X-Clinica` (Slack `#arquitetura`, 2021-02-18; código em `DefinirSchemaTenant` a partir de `e75f608`).

Esta decisão foi substituída em 2022 pelo schema único com `tenant_id`. Ver [ADR-014](./ADR-014-schema-unico-com-tenant-id.md).

## Evidências

- Commits: `3b304c1a01f4dba5675b32b48d00447244bb0ad6` (2019-05-06); `7a4da6ad5a62eb8a38caf923518d32ca734cfd84` (2019-05-08); `797ec444b306458bb6173a1cbd97143ba98c6a5b` (2019-05-10, `tenants:migrate`); `47031f49b5fb8c2cf8b915da8a0f3ad6a994fb21` (2019-05-17, `tenants:criar`); `827b1b71a4f067c7df7db0d2d6683b90d9a07422` (2022-06-28, remove schema por clínica).
- Arquivos: `database/migrations/2019_05_06_140000_create_tenants_table.php` (a coluna `schema` existiu até `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`); `database/migrations/tenant`; `app/Http/Middleware/DefinirSchemaTenant.php`; `app/Tenancy/GerenciadorSchemas.php`; `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3); `contexto/slack/arquitetura.md` (2019-05-14); `docs/postmortems/2022-04-12-deploy-travado.md`.
