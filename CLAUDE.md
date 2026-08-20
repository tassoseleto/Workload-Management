# CLAUDE.md

Orientações para assistentes de IA (e para pessoas) que forem trabalhar neste repositório.

## Situação atual: repositório vazio (início do projeto)

Até a última atualização deste arquivo, **este repositório ainda está no começo, sem código.** Ele contém apenas:

- `README.md` — um arquivo com o título do projeto.
- `CLAUDE.md` — este arquivo.

**Ainda não existe** código da aplicação, ferramentas de build, lista de dependências, testes ou configuração de CI. Portanto, não assuma uma linguagem, framework, organização de pastas ou comandos — nada disso foi escolhido ainda. Qualquer afirmação sobre "a arquitetura" ou "como rodar/testar" seria inventada até que exista código de verdade.

> **Quando o primeiro código de verdade for adicionado, atualize este arquivo.** Substitua as seções abaixo pela estrutura real do projeto, pelos passos de instalação, pelos comandos de build/teste/lint e pelas convenções. Mantenha o CLAUDE.md fiel ao que realmente existe no repositório — um CLAUDE.md desatualizado ou inventado é pior do que nenhum.

## O que é este projeto

`Workload-Management` (Gestão de Carga de Trabalho) — o nome sugere um sistema para acompanhar, distribuir ou planejar trabalho/capacidade. Mas o escopo concreto, o modelo de dados e a tecnologia **ainda não estão definidos no repositório.** Confirme a direção pretendida com o responsável antes de começar a montar a estrutura, em vez de adivinhar.

## Fluxo de trabalho com Git e convenções

Isto reflete as convenções observáveis hoje no repositório.

- **Remoto:** `origin` → `https://github.com/tassoseleto/Workload-Management`
- **Branch principal:** `main`
- **Trabalho novo é feito em branches dedicadas**, nunca direto na `main`. Crie uma branch com nome descritivo, faça os commits nela e abra um pull request para a `main`.
- **Commits:** use mensagens claras e descritivas (ex.: `Adiciona API de atribuição de tarefas`, e não `wip`).
- **Pull requests:** só crie um PR se for pedido explicitamente. Quando criar, descreva as mudanças reais do diff.
- **Enviar código (push):** `git push -u origin <nome-da-branch>`.

## Orientações para assistentes de IA

- **Não invente estrutura.** O repositório está vazio; se pedirem para documentar, construir ou testar "o código", primeiro verifique o que realmente existe (`git ls-files`) em vez de supor.
- **Mantenha este arquivo verdadeiro.** Sempre que o repositório ganhar código, configuração ou ferramentas de verdade, atualize as seções acima para refletir a realidade — incluindo um mapa da estrutura do projeto, passos de instalação e os comandos exatos para construir, rodar, testar e verificar (lint).
- **Monte a estrutura com cuidado.** Antes de introduzir uma linguagem, framework ou dependência importante, confirme a escolha com o responsável, já que nada foi definido ainda.
- **Prefira as convenções do próprio repositório** (quando existirem) em vez de padrões genéricos.

## Modelo a preencher quando existir código

Quando código de verdade for adicionado, amplie este arquivo com seções como:

- **Visão geral** — o que o projeto faz e sua arquitetura em alto nível.
- **Estrutura do projeto** — as pastas principais e o que fica em cada uma.
- **Configuração** — pré-requisitos e como instalar as dependências.
- **Comandos comuns** — build, rodar (servidor de desenvolvimento), testar, lint, formatar, checar tipos.
- **Convenções** — estilo de código, nomes, limites entre módulos, tratamento de erros, expectativas de teste.
- **Conceitos principais / modelo de domínio** — as entidades centrais e como se relacionam.
