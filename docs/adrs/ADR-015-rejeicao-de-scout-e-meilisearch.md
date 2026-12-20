# ADR-015: Rejeição da busca de pacientes com Laravel Scout e Meilisearch

- Status: Rejected
- Date: 2023-06-06

## Contexto

Em 2023-05-09 Marcos Teixeira registrou reclamação das clínicas grandes: se a recepção digita o nome com erro ou sem acento, a busca de pacientes não acha. A busca vigente era no próprio banco.

Marcos e Thiago Fonseca propuseram um teste com Laravel Scout e Meilisearch. Rafael Lima autorizou como teste de duas semanas, com decisão depois dos números. Helena Duarte aprovou o efeito desejado (achar "João Souza" quando se digita "Joao Sauza").

## Opções Consideradas

1. Manter a busca no banco e, se preciso, melhorar o filtro por nome. Thiago, no encerramento do teste: a maior clínica tinha uns 30 mil pacientes; a busca no banco dava conta.
2. Laravel Scout + Meilisearch, com Meilisearch num container ao lado do worker.

Não há registro de outros motores de busca avaliados. Needs Input: as fontes não dizem se Elasticsearch, trigram do Postgres ou outra extensão foram considerados.

## Decisão

Não adotar Scout nem Meilisearch. O teste de duas semanas foi encerrado em 2023-06-06: Marcos concluiu que não compensou; Rafael autorizou reverter.

Motivos registrados no Slack `#geral` em 2023-06-06:

- mais um serviço para manter (índice, reindexação quando falha, backup, alerta);
- para o volume atual, a diferença foi pequena;
- a busca no banco dava conta do volume da maior clínica.

Durante o teste houve falha operacional: em 2023-05-24 o índice da Serra Azul ficou desatualizado depois de o Meilisearch reiniciar de madrugada; Thiago reindexou e falou em colocar alerta.

A POC entrou em 2023-05-16/18 e foi revertida em 2023-06-06 com três reverts na `main`. Em 2023-06-07 Thiago desligou o container.

No HEAD a busca por nome do painel usa `ilike` em `PacienteController`. Não há Scout nem Meilisearch no `composer.json` nem no `docker-compose.yml`.

## Consequências Positivas

- A busca de pacientes permanece no PostgreSQL, sem índice externo para operar.
- O episódio deixou registro explícito de uma opção estrutural avaliada e recusada.

## Consequências Negativas

- A limitação original permanece: nome digitado com erro ou sem acento pode não achar o paciente, salvo o que o `ilike` atual cobrir. As fontes de 2023-06-06 não registram uma melhoria posterior do filtro por nome.
- A busca por CPF, essa sim, segue o `cpf_hash` da ADR-013, que é outro fluxo.

## Evidências

- Commits: `a08461fc0cb50af41cc54b34c174871369376799` (2023-05-16, Scout POC); `0494bd3dd45e5b63bbc1907479ce7c6f4a39c626` (2023-05-16, Meilisearch no compose); `8629f57bfac93805951caaa655e00a959f5058b8` (2023-05-18, indexação); `a9de541185860b5e164fdb14b2c329185673d6e7`, `307e5646c83b09b9c5473f5ad69b03268945080b`, `c99efbbac1a1724a64b197d73d141070b8cf849b` (2023-06-06, reverts).
- Arquivos: `config/scout.php`; `app/Http/Controllers/PacienteController.php`; `composer.json`; `docker-compose.yml`; `routes/web.php`.
- Rastros: `contexto/slack/geral.md` (2023-05-09 a 2023-06-07).
