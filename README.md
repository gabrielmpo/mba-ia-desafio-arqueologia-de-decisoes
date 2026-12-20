# Horalis — arqueologia de decisões

Este repositório reconstrói o porquê da Horalis a partir do código, do histórico do git e dos rastros em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. O enunciado original está no repositório base: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

A entrega tem três camadas: as decisões (ADRs), o retrato de hoje (HLD e C4) e este relato de como a IA foi conduzida.

## Ferramentas de IA e o papel de cada uma

Foi usado um agente de código com acesso a terminal, git e ao sistema de arquivos do repositório. O papel dele foi:

- ler `contexto/LEIA-ME.md`, atas, e-mail, Slack, postmortem e `docs/ARQUITETURA.md`;
- percorrer `git log` completo (o clone não era raso) e abrir o código no HEAD;
- redigir rascunhos das ADRs, do índice, do HLD, dos diagramas C4 e deste README.

A validação não ficou a cargo do texto gerado. Hashes foram conferidos com `git cat-file -e`. Caminhos foram conferidos com `git log main --oneline -- <caminho>`. Datas foram cruzadas com a data do commit ou do rastro citado. Os diagramas PlantUML foram compilados com o `plantuml.jar` oficial (`-checkonly`). Afirmação sem fonte virou `Needs Input` ou foi retirada.

Não houve segundo modelo em paralelo. O controle foi cruzar cada frase com git, código ou rastro antes de aceitar.

## Como o trabalho foi organizado

### Ordem de investigação das fontes

1. `contexto/LEIA-ME.md` — o material é incompleto e as pessoas falam de memória.
2. Rastros: ata de 2019-04-02, e-mail da DPO de 2022-05-03, ata de tenancy de 2022-05-20, Slack `#arquitetura` e `#geral`, postmortem de 2022-04-12, `docs/ARQUITETURA.md`.
3. `git log` completo, do skeleton de 2019-04-01 até os commits de 2025, para datar o que mudou.
4. Código no HEAD: `docker-compose.yml`, `routes/`, `app/`, `config/`, `database/migrations/`, `resources/views/`, `composer.json`, `.env.example`.

O histórico mostrou o que mudou e quando. Os rastros, quando existiam, disseram o porquê. O HEAD mostrou o que ainda está de pé. Onde as três fontes não fechavam, a ADR registrou divergência ou `Needs Input`.

### Ordem da entrega

1. Etapa 1: ADRs em `docs/adrs/ADR-*.md` e índice em `docs/adrs/README.md` (linha do tempo, Mermaid, candidatos que não pediam ADR).
2. Auditoria automática das ADRs (quantidade, numeração, datas, seções, hashes, caminhos, relações bidirecionais, Mermaid 1-para-1).
3. HLD em `docs/HLD.md`, escrito contra o código do HEAD, não contra o documento de 2019.
4. C4 em `docs/c4/horalis-c1.puml`, `horalis-c2.puml` e `horalis-c3.puml`, compilados com PlantUML.
5. Este README.

## Prompts usados

Prompt para separar o que o histórico prova do que o rastro explica:

```
Liste no git log --reverse os commits que mudam tenancy, lembrete, anexo, API, auth, hospedagem, sessão ou busca.
Para cada grupo, abra o diff e diga só o que o commit prova.
Depois cruze com contexto/ e docs/postmortems/.
Se o porquê não estiver escrito numa fonte, marque Needs Input.
Não use docs/ARQUITETURA.md como retrato atual: ele é de julho de 2019.
```

Prompt para o HLD e o C4 do HEAD:

```
Inspecione docker-compose.yml, routes/web.php, routes/api.php, app/, config/, database/migrations/ e .env.example no HEAD.
Escreva o HLD com as 10 seções pedidas.
Não descreva como atual: schema por clínica, disco local de anexos, e-mail de lembrete, Meilisearch/Scout, Mailhog, MinIO ou VPS.
Inclua todos os serviços do compose: nginx, app, worker, scheduler, postgres, redis e s3.
No C2, cada relação precisa da tecnologia ou protocolo.
No C1, só sistemas externos que o código chama hoje: WhatsApp Cloud API, Twilio, S3 e Sentry, mais o app mobile fora deste repositório.
```

## Erros da IA pegos no caminho

### 1. Tratar `docs/ARQUITETURA.md` como arquitetura vigente

Um rascunho inicial do retrato atual repetiu o documento de 2019: um schema por clínica, lembrete por e-mail via SMTP, anexos em disco local e produção numa VPS com `scripts/deploy.sh`.

Evidência que derrubou o rascunho:

- schema por clínica removido em `827b1b71a4f067c7df7db0d2d6683b90d9a07422`; o HEAD usa `tenant_id` e `IdentificarTenant`;
- anexos no S3 em `1eec607b7224b31120340e53d9a06d750b6213fa`; `ArmazenamentoAnexos` usa o disco `s3`;
- WhatsApp + fallback SMS em `16d93d2f5ca9cd398f70e06a17c8811a35c29fab`; `config/lembretes.php` tem `'canais' => ['whatsapp', 'sms']`;
- script da VPS removido em `cad4e262aea79e3908d6ed40c086e6c8707fd116`; o Slack de 2021-06-07 registra RDS e ElastiCache.

Correção: o HLD e o C4 foram reescritos a partir do HEAD. O documento de 2019 ficou só como fonte histórica e como risco de documentação desatualizada.

### 2. Citar `storage/app/anexos` como caminho de evidência

Na auditoria da Etapa 2, `ADR-004` e `ADR-011` citavam o diretório `storage/app/anexos`. O critério de evidência pede `git log main --oneline -- <caminho>` não vazio. Esse diretório nunca entrou no git (`storage/app/.gitignore` existe desde `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39`), então o comando voltava vazio.

O disco local existiu: o Slack de 2021-08-10 diz “anexo vai pra storage/app/anexos”, e o commit `33e9bfbf232e493b626f3cb807611058848d71d4` alterou `config/filesystems.php`.

Correção: as duas ADRs passaram a citar `config/filesystems.php`, caminho com histórico, e o diretório deixou de ser usado como evidência verificável.

### 3. Completar motivo onde a fonte só registra o fato

Na migração para a AWS, o Slack de 2021-06-07 só registra que a migração terminou (RDS, ElastiCache, aplicação e worker). Um rascunho tendia a explicar a escolha por “escala” ou “sair da VPS porque o disco local não aguentava”. Isso não está escrito. A segunda instância e o problema de anexo/sessão são de agosto de 2021, depois da migração.

Correção: a [ADR-010](./docs/adrs/ADR-010-migracao-da-vps-para-aws.md) ficou com `Needs Input` nas alternativas e no momento da decisão. A data adotada é a do registro de término, não uma data inventada de deliberação.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/adrs/README.md`](./docs/adrs/README.md) — linha do tempo, diagrama de relações e o que não virou ADR.
2. [`docs/adrs/ADR-001-monolito-laravel-com-blade.md`](./docs/adrs/ADR-001-monolito-laravel-com-blade.md) até [`ADR-016`](./docs/adrs/ADR-016-whatsapp-como-canal-principal-com-fallback-sms.md) — uma decisão por arquivo, com evidências.
3. [`docs/HLD.md`](./docs/HLD.md) — a Horalis como está no HEAD, com links para as ADRs vigentes.
4. [`docs/c4/horalis-c1.puml`](./docs/c4/horalis-c1.puml) — contexto (pessoas e sistemas externos).
5. [`docs/c4/horalis-c2.puml`](./docs/c4/horalis-c2.puml) — containers e protocolos.
6. [`docs/c4/horalis-c3.puml`](./docs/c4/horalis-c3.puml) — componentes da aplicação Laravel.

Os rastros originais continuam em `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`. Eles não foram editados.
