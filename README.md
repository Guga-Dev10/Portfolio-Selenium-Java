# 🚀 Portfólio de Automação de Testes — Java

Monorepo Maven com meus estudos práticos de Quality Assurance em Java: testes de API, automação web, BDD, mobile e testes unitários, cada contexto isolado em um módulo próprio.

## 🎯 Objetivo
Demonstrar a aplicação de frameworks de automação com boas práticas de engenharia de software (requisições reutilizáveis, serialização com *records*, testes *data-driven*, validação de contrato e de SLA) e servir de base para integrar novas ferramentas ao longo do tempo.

## 🛠️ Stack Tecnológica
| Área | Ferramentas |
|---|---|
| Linguagem / Build | Java 21, Apache Maven (multi-module pai-filho) |
| Testes de API | REST Assured 5.5, Jackson, JSON Schema Validator |
| Web | Selenium WebDriver 4.23 |
| BDD | Cucumber 7.18 + JUnit Platform Suite |
| Mobile | Appium Java Client 9.2 |
| Unitários / Mocks | JUnit 5.11, Mockito 5.12 |
| Relatórios | Allure Report 2.28 (Allure JUnit5 + Allure Maven Plugin) |

## 📁 Módulos e Status

| Módulo | Conteúdo | Status |
|---|---|:---:|
| [`api-rest-assured/`](api-rest-assured) | Testes da API pública [JSONPlaceholder](https://jsonplaceholder.typicode.com) | ✅ Implementado |
| [`selenium-puro/`](selenium-puro) | Selenium WebDriver + JUnit 5 | 🟡 Primeiro teste |
| [`selenium-cucumber/`](selenium-cucumber) | BDD com Cucumber e Gherkin | ⏳ Dependências configuradas |
| [`mobile-appium/`](mobile-appium) | Automação mobile com Appium | ⏳ Dependências configuradas |
| [`unit-tests-mockito/`](unit-tests-mockito) | Testes unitários isolados com Mockito | ⏳ Dependências configuradas |

### 🔌 api-rest-assured
- **`UsuarioApiTest`**: `RequestSpecification` reutilizável e cenários de `GET /users`, `GET /users/{id}` e `POST /users`, com payloads estáticos e dinâmicos (timestamp), extração da resposta com `jsonPath()`, cenário negativo (404 com corpo vazio) e validação dos tipos de dados.
  - O teste `deveRetornarFalhaAoBuscarUsuarioInexistente` **falha de propósito**, para mostrar como uma falha aparece no relatório do Allure.
- **`UsuarioAvancadoTest`**:
  - serialização e deserialização com o *record* `models.User` (Jackson);
  - validação de **SLA** (tempo de resposta < 2000 ms);
  - teste **parametrizado** com `@CsvSource` (vários IDs e usernames);
  - **teste de contrato** com JSON Schema (`src/test/resources/user-schema.json`).

### 🌐 selenium-puro
- **`PrimeiroTesteSelenium`**: abre o Chrome (o driver é gerenciado pelo Selenium Manager), acessa o Google e valida o título da página.

## ▶️ Como Executar

**Pré-requisitos:** JDK 21+, Maven 3.9+ e Google Chrome (para os testes web).

```bash
# Rodar todos os módulos
mvn clean test

# Rodar só os testes de API
mvn clean test -pl api-rest-assured

# Gerar e abrir o relatório Allure dos testes de API
mvn -pl api-rest-assured allure:serve
```

## 📁 Estrutura
```text
Portfolio-Selenium-Java/
├── pom.xml                 # POM pai (Java 21, lista de módulos)
├── api-rest-assured/       # Testes de API, contrato e SLA + Allure
│   └── src/test/
│       ├── java/models/User.java
│       ├── java/tests/UsuarioApiTest.java
│       ├── java/tests/UsuarioAvancadoTest.java
│       └── resources/user-schema.json
├── selenium-puro/          # Automação web com Selenium + JUnit 5
├── selenium-cucumber/      # BDD com Cucumber (em construção)
├── mobile-appium/          # Automação mobile (em construção)
└── unit-tests-mockito/     # Testes unitários com Mockito (em construção)
```

---
*Desenvolvido e mantido por Gustavo Pereira de Moraes Souza.*
