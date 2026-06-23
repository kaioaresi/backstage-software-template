# Golang Template

Template para criação de serviço em Go, com Makefile pronto para desenvolvimento local e CI.

## Comportamento do Template

- Publicação no GitLab: sempre cria repositório com visibilidade "private".
- Pré-checagem: antes de publicar, o template consulta a API do GitLab. Se o repositório já existir, a etapa de publish é ignorada e o serviço é registrado no catálogo utilizando o repo existente.
- Registro no catálogo: após a publicação (ou reutilização), o `catalog-info.yaml` é registrado automaticamente no Backstage.

Requisito: a instância do Backstage deve possuir `GITLAB_TOKEN` com escopo `api` configurado no backend.

## Requisitos

- Go 1.20+ (ou versão compatível com seu ambiente)
- Make

## Makefile (principais alvos)

- run: executa a aplicação localmente
- build: compila binário em `bin/${{ values.name }}` com `version/commit/date` via `-ldflags`
- test: roda testes com saída verbosa
- cover: gera `coverage.out`
- coverhtml: abre relatório HTML de cobertura
- fmt: formata código (`go fmt`)
- vet: análise estática (`go vet`)
- lint: roda `golangci-lint` (se instalado)
- tidy: baixa e organiza dependências (`go mod download/tidy`)
- deps: verifica dependências (`go mod download/verify`)
- verify: encadeia `fmt`, `vet` e `test` (ideal para CI)
- clean: limpa binários e cobertura

Execute `make help` para ver o resumo no terminal.

## Como usar

1. make deps
2. make run
3. make test
4. make build

O binário será gerado em `./bin/${{ values.name }}`.

## TechDocs

Este projeto já contém `mkdocs.yml` e `docs/`. A entidade gerada inclui `backstage.io/techdocs-ref: dir:.`, permitindo visualização das docs no Backstage.
