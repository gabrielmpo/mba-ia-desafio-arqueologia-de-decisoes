# ADR-009: Autenticação da API do paciente com Laravel Sanctum

- Status: Accepted
- Date: 2021-02-17
- depends on: [ADR-008](./ADR-008-api-rest-versionada-v1.md)

## Contexto

A API /api/v1 precisava autenticar o paciente no app. O painel da clínica já usava sessão Laravel para a equipe. O paciente passaria a ter senha própria e um token por dispositivo.

Na época o isolamento ainda era por schema. Beatriz Nogueira perguntou em 2021-02-18 em qual schema ficaria `personal_access_tokens`, porque o paciente loga antes de a aplicação saber a clínica. Rafael Lima respondeu: no schema da clínica; o app manda o slug no login e no header `X-Clinica`, e o middleware ajusta o `search_path` antes do Sanctum.

## Opções Consideradas

1. JWT com tymon/jwt-auth, que Beatriz usava no emprego anterior.
2. JWT com blacklist no cache, ou token curto com refresh. Beatriz ofereceu isso depois da objeção de Juliana.
3. Laravel Sanctum: token opaco guardado no banco; revogar é apagar a linha.

Juliana Prado objetou que JWT stateless é difícil de revogar: paciente perde o celular, clínica bloqueia o paciente, como derrubar o token? Rafael: blacklist ou refresh seria reinventar sessão em cima de JWT; o Sanctum resolve e é oficial do Laravel, menos uma dependência de terceiro. Beatriz aceitou Sanctum.

## Decisão

Autenticar a API com Laravel Sanctum, um token por dispositivo. Rafael fechou em 2021-02-17: "REST, /api/v1, Sanctum com um token por dispositivo".

O pacote laravel/sanctum entrou em 2021-03-02. O login do paciente por token entrou em 2021-03-04, com coluna `senha` em `pacientes`.

No HEAD, `Paciente` usa `HasApiTokens`; POST /api/v1/auth/token emite o token; as rotas autenticadas usam `auth:sanctum`. Depois do schema único, o tenant da API autenticada passou a ser o do dono do token (`9356b12`, 2022-07-12); o login ainda recebe o slug da clínica no corpo.

## Consequências Positivas

- Revogação por remoção da linha do token, sem blacklist paralela.
- Dependência oficial do Laravel, em vez de tymon/jwt-auth.

## Consequências Negativas

- O token deixa de ser stateless: cada request autenticado consulta o armazenamento de tokens.
- Enquanto existiu schema por clínica, o login precisava resolver a clínica antes de achar o paciente e o token. Esse acoplamento mudou com a ADR-014, mas o login continua pedindo o slug da clínica.

## Evidências

- Commits: `4381c6bdf5612e4cd1f7d14a301e9133456816bc` (2021-03-02, instala Sanctum); `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` (2021-03-04, login do paciente por token); `9356b121db7b7a40b395f9a8108f1ccced9e6bb0` (2022-07-12, tenant pelo dono do token).
- Arquivos: `composer.json`; `config/sanctum.php`; `routes/api.php`; `app/Http/Controllers/Api/V1/AuthController.php`; `app/Models/Paciente.php`; `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`; `database/migrations/2021_03_04_111500_add_senha_to_pacientes_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
