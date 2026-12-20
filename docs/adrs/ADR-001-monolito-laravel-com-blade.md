# ADR-001: Monólito Laravel com telas em Blade

- Status: Accepted
- Date: 2019-04-01

## Contexto

O Horalis nasceu como MVP de três meses para três clínicas parceiras, com produção prevista para o início de julho de 2019 e primeira mensalidade a contar nesse mês. O prazo foi tratado como inegociável. O escopo do MVP era agenda por profissional, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório simples. Ficaram de fora app do paciente, pagamento online, prontuário completo e integração com convênios.

O time técnico do kickoff era Rafael Lima (CTO) e Juliana Prado (desenvolvedora). As telas previstas eram formulários e listagens.

O repositório começa em 2019-04-01 com o skeleton Laravel 5.8 e, no mesmo dia, remove o frontend do skeleton. A ata do kickoff técnico é de 2019-04-02 e registra a mesma escolha.

## Opções Consideradas

1. Monólito em PHP com Laravel e telas renderizadas no servidor em Blade, sem front-end separado.
2. Back-end em Node com SPA em React.

A ata registra que a opção 2 foi descartada porque ninguém do time tinha experiência real com essa combinação e o prazo do MVP não comportava a curva de aprendizado. Rafael comentou que poderia fazer sentido rever no futuro se houvesse app ou front mais rico, mas não naquele momento.

Needs Input: as fontes não registram outras stacks avaliadas além de Laravel+Blade e Node+React. Também não registram por que Laravel 5.8 especificamente, além do domínio prévio do time em PHP e Laravel.

## Decisão

Construir o Horalis como monólito PHP com Laravel e telas em Blade, sem front-end separado e sem build de JavaScript.

Motivos registrados na ata de 2019-04-02:

- o time dominava PHP e Laravel e já havia entregado projetos assim;
- com três meses de prazo, não havia espaço para aprender stack nova nem para manter dois projetos (API + front);
- as telas do MVP eram formulários e listagens, sem necessidade de interface muito dinâmica.

O commit `92b00f0` remove `package.json`, assets JS/Sass e o exemplo Vue do skeleton, com a mensagem "remove frontend do skeleton, vamos de blade puro".

PostgreSQL, VPS única e SMTP do provedor aparecem na mesma ata como pontos de stack. Esta ADR registra só a forma da aplicação (monólito Laravel + Blade). A hospedagem em VPS foi depois substituída; ver observações na ADR-010.

## Consequências Positivas

- Um único projeto para o prazo do MVP, alinhado à experiência do time.
- Telas do painel entregues como views Blade, sem pipeline de front-end.
- A API do app do paciente, quando surgiu em 2021, pôde morar no mesmo monólito (`routes/api.php`), conforme a conversa de 2021-02-17 no Slack `#arquitetura`.

## Consequências Negativas

- Qualquer evolução de interface rica ficou limitada ao modelo de views no servidor.
- `docs/ARQUITETURA.md` (última atualização julho de 2019) ainda descreve Laravel 5.8 e "não existe front-end separado nem build de JavaScript". O HEAD usa Laravel 10 e PHP 8.2; o monólito e o Blade do painel continuam. Os upgrades de framework estão listados no índice como casos que não pedem ADR.
- A mesma documentação de 2019 previa app em React Native consumindo API GraphQL e separar a agenda em microsserviço em 2020. Nenhuma dessas duas ideias aparece no código.

## Evidências

- Commits: `c5c258bd3a316b8e48b29a39dea2534a5dbe3a39` (2019-04-01, projeto inicial Laravel 5.8); `92b00f0e34422d1bbdec3530c7f7677bfaa929cc` (2019-04-01, remove frontend do skeleton).
- Arquivos: `composer.json`; `resources/views/agenda/index.blade.php`; `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2); `contexto/slack/arquitetura.md` (2021-02-17, "a api mora no mesmo monolito").
