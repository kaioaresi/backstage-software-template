.PHONY: help run build test cover coverhtml fmt vet lint tidy deps verify clean

# Variáveis
APP ?= ${{ values.name }}
BIN_DIR ?= bin
PKG ?= ./...
MAIN_PKG ?= cmd/$(APP)/main.go

# Versão/commit (injetados no binário)
VERSION ?= $(shell git describe --tags --always --dirty 2>/dev/null || echo "dev")
COMMIT  ?= $(shell git rev-parse --short HEAD 2>/dev/null || echo "none")
DATE    ?= $(shell date -u +%Y-%m-%dT%H:%M:%SZ)

GOFLAGS ?=
LDFLAGS ?= -X 'main.version=$(VERSION)' -X 'main.commit=$(COMMIT)' -X 'main.date=$(DATE)'

help:
	@echo "Targets:"
	@echo "  run         - Executa a aplicação"
	@echo "  build       - Compila binário em $(BIN_DIR)/$(APP)"
	@echo "  test        - Roda testes verbosos"
	@echo "  cover       - Gera cobertura em coverage.out"
	@echo "  coverhtml   - Abre relatório HTML de cobertura (local)"
	@echo "  fmt         - Formata código"
	@echo "  vet         - Vet estático padrão"
	@echo "  lint        - Lint com golangci-lint (opcional)"
	@echo "  tidy        - go mod download + tidy"
	@echo "  deps        - Verifica dependências (download/verify)"
	@echo "  verify      - fmt + vet + test (para CI)"
	@echo "  clean       - Remove binários e cobertura"

run:
	go run $(GOFLAGS) $(MAIN_PKG)

build:
	@mkdir -p $(BIN_DIR)
	go build -ldflags "$(LDFLAGS)" -o $(BIN_DIR)/$(APP) $(MAIN_PKG)

test:
	go test $(PKG) -v

cover:
	go test -coverprofile=coverage.out $(PKG)

coverhtml: cover
	go tool cover -html=coverage.out

fmt:
	go fmt $(PKG)

vet:
	go vet $(PKG)

# Requer golangci-lint instalado (opcional)
lint:
	golangci-lint run

tidy:
	go mod download
	go mod tidy

deps:
	go mod download
	go mod verify

verify: fmt vet test

clean:
	rm -rf $(BIN_DIR) coverage.out
