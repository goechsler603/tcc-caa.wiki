# Arquitetura (modelo C4)

Os diagramas seguem os níveis do modelo C4 (Contexto, Contêineres, Componentes), desenhados em Mermaid.

## Nível 1 — Contexto

```mermaid
flowchart TB
    U["👤 Usuário<br/>Profissional ou familiar da AMA"]
    S["CAA AMA<br/>Plataforma web de criação de<br/>pranchas de comunicação (PECS)"]
    A["API ARASAAC<br/>Pictogramas (sistema externo)"]
    D["DuckDNS<br/>DNS dinâmico (sistema externo)"]
    L["Let's Encrypt<br/>Certificados HTTPS (sistema externo)"]

    U -->|"Usa pelo navegador (HTTPS)"| S
    S -->|"Busca pictogramas e imagens"| A
    U -.->|"Resolve caaama.duckdns.org"| D
    S -.->|"Obtém certificado"| L
```

## Nível 2 — Contêineres

```mermaid
flowchart TB
    U["👤 Usuário<br/>(navegador)"]

    subgraph VPS["VPS Hostinger — Docker Compose"]
        W["web<br/>Caddy 2 + React (estático)<br/>HTTPS, gzip, proxy /api"]
        B["backend<br/>Spring Boot 4 · Java 17<br/>API REST + segurança"]
        P[("db<br/>PostgreSQL 16<br/>volume pgdata")]
    end

    A["API ARASAAC"]

    U -->|"HTTPS 443"| W
    W -->|"/api/* → :8080"| B
    B -->|"JDBC"| P
    B -->|"HTTPS (RestClient)"| A
```

| Contêiner | Tecnologia | Responsabilidade | Exposição |
|---|---|---|---|
| web | Caddy 2 | Serve o React, termina HTTPS, encaminha `/api` | Portas 80 e 443 |
| backend | Spring Boot 4.1 | Regras de negócio, autenticação, acesso ao banco, integração ARASAAC | Só rede interna |
| db | PostgreSQL 16 | Persistência (pranchas, células, imagens, usuários) | Só rede interna |

## Nível 3 — Componentes do backend

```mermaid
flowchart LR
    subgraph Backend["backend (pacote com.tcc.caa)"]
        direction TB
        subgraph seg["seguranca"]
            SC[SecurityConfig]
            AC[AuthController]
            UD[UsuarioDetailsService]
            UI[UsuarioInicial]
        end
        subgraph pr["prancha"]
            PC[PranchaController]
            PS[PranchaService]
            PRp[PranchaRepository]
        end
        subgraph pi["pictograma"]
            PIC[PictogramaController]
            PIS[PictogramaService]
        end
        subgraph im["imagem"]
            IC[ImagemController]
            IR[ImagemRepository]
        end
        HC[HealthController]
    end

    DB[(PostgreSQL)]
    AR[API ARASAAC]

    SC --> UD --> DB
    UI --> DB
    PC --> PS --> PRp --> DB
    PIC --> PIS --> AR
    IC --> IR --> DB
```

| Componente | Função |
|---|---|
| `SecurityConfig` | Sessão por cookie, CSRF para SPA, BCrypt, rotas públicas |
| `AuthController` | Login, logout e consulta de sessão |
| `UsuarioInicial` | Cria o primeiro usuário se a tabela estiver vazia |
| `PranchaController` / `PranchaService` | CRUD de pranchas e conversão entidade ↔ DTO |
| `PictogramaService` | Consulta o ARASAAC (idioma `br`, limite 40) e baixa a imagem |
| `ImagemController` | Upload (PNG, ≤ 3 MB) e leitura de imagens próprias |
| `HealthController` | Verificação de saúde (`/api/health`) |

## Nível 3 — Componentes do frontend

```mermaid
flowchart LR
    App["App.tsx<br/>estado, sessão e layout"]
    LP[LoginPage]
    PR["Prancha<br/>grade e drag-and-drop"]
    EC[EditarCelulaModal]
    PS[PictogramaSearchModal]
    CN[CampoNumero]
    API["api.ts / apiAuth.ts / http.ts<br/>apiFetch + CSRF + 401"]
    IMG[imagem.ts]
    PDF[exportarPdf.ts]

    App --> LP & PR & PS & CN
    PR --> EC
    App --> API
    PS --> API
    EC --> IMG --> API
    App --> PDF
```

## Decisões de arquitetura

| Decisão | Motivo |
|---|---|
| Monorepo (backend + frontend) | Um único repositório simplifica CI, entrega e a avaliação acadêmica |
| Sessão por cookie em vez de JWT | Mais simples e seguro para uma SPA no mesmo domínio (HttpOnly, SameSite) |
| Proxy do ARASAAC no backend | Evita CORS, permite cache e isola a dependência externa |
| Imagens próprias no banco (`BYTEA`) | Backup único e sem volume de arquivos; adequado ao volume esperado |
| Flyway com `ddl-auto: validate` | Esquema versionado; o Hibernate só confere, nunca altera |
| Caddy como proxy único | HTTPS automático e configuração mínima (Caddyfile de 10 linhas) |
| DTOs como `record` | Imutáveis e desacoplam a API das entidades JPA |
