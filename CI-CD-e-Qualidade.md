# CI/CD e Qualidade

## Pipeline (GitHub Actions)

Arquivo: `.github/workflows/ci.yml`. Roda em todo *push* e *pull request* para `master`.

```mermaid
flowchart LR
    T["push / pull request"] --> BJ & FJ
    subgraph BJ["Job backend"]
        B1["Java 17 + cache Maven"] --> B2["mvnw verify<br/>testes + JaCoCo ≥ 75%"] --> B3["Análise SonarCloud"] --> B4["Relatório JaCoCo<br/>(artefato)"]
    end
    subgraph FJ["Job frontend"]
        F1["Node 22 + npm ci"] --> F2["Lint (oxlint)"] --> F3["Testes + cobertura (Vitest)"] --> F4["Build (Vite)"]
    end
```

| Verificação | Ferramenta | Critério |
|---|---|---|
| Testes backend | JUnit 5, Mockito, MockMvc, Testcontainers | Todos passam |
| Cobertura backend | JaCoCo | Linhas ≥ 75% (o build falha abaixo disso); atual ≈ 95% |
| Testes frontend | Vitest + Testing Library | Cobertura de linhas ≥ 25% (atual ≈ 57%) |
| Lint frontend | oxlint | Sem erros |
| Análise estática | SonarCloud | Quality Gate aprovado |
| Build | Maven e Vite | Compila |

## SonarCloud

- Projeto: `goechsler603_tcc-caa` (organização `goechsler603`).
- Resultado atual: **Quality Gate aprovado**, segurança nota A, 0,0% de duplicação.
- O token fica no segredo `SONAR_TOKEN` do repositório (nunca no código).

## Fluxo de contribuição

1. Criar branch a partir da `master`.
2. Abrir *pull request*; o CI roda automaticamente.
3. Revisão por outro desenvolvedor (PAC VIII).
4. Merge com CI verde.

## Entrega contínua (CD)

Hoje manual (`git pull` + `docker compose up -d --build` na VPS, veja [Deploy](Deploy)). Evolução prevista: um job de deploy por SSH ao final do CI.
