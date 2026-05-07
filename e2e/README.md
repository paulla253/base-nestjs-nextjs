# E2E Tests - Controle Financeiro

Este diretório contém os testes de ponta a ponta (End-to-End) do projeto **Controle Financeiro**, utilizando o [Playwright](https://playwright.dev/).

## Estrutura da Pasta `tests/`

A pasta `tests/` é o local onde todos os arquivos de especificação de teste devem ser armazenados.

- `tests/`: Contém os arquivos de teste `.spec.ts`.
  - `example.spec.ts`: Testes de exemplo demonstrando o uso básico do Playwright.

## Pré-requisitos

Certifique-se de que as dependências do projeto foram instaladas:

```bash
npm install
```

E que os navegadores do Playwright foram baixados:

```bash
npx playwright install
```

## Como executar os testes

Você pode executar os testes utilizando os seguintes comandos:

### Executar todos os testes
```bash
npx playwright test
```

### Abrir a Interface Visual do Playwright (UI Mode)
```bash
npx playwright test --ui
```

### Executar em modo de Debug
```bash
npx playwright test --debug
```

### Ver o relatório de testes
Após a execução, um relatório HTML é gerado. Para visualizá-lo, execute:
```bash
npx playwright show-report
```

## Configuração

A configuração do Playwright está localizada no arquivo `playwright.config.ts` na raiz deste diretório. Ele define os navegadores (Chromium, Firefox, Webkit), diretório de testes e outras opções de execução.
