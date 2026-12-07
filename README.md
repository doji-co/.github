# .github

Este repositório guarda os arquivos padrão do GitHub para a org `doji-co`.

## Template de pull request

O template em [`.github/pull_request_template.md`](.github/pull_request_template.md) preenche a descrição de toda PR,
em qualquer repositório da org, que não tenha um template próprio.

Um template do próprio repositório (em `.github/`, na raiz ou em `docs/`) substitui este por inteiro: o GitHub não
junta os dois. Por isso o `doji-front-workspace` mantém o seu, já que o CI dele lê a seção `## Release notes`.

## Este repositório é público

O GitHub só aplica os arquivos padrão de um repositório `.github` público e ignora um privado. Então nada interno
entra aqui: nem segredos, nem endereços internos, nem links de ferramentas internas, nem nomes de pessoas.

## Como mudar

Abra uma PR neste repositório. A mudança vale para toda a org assim que entra na `main`.
