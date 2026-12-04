# Modelo de Dados

Banco PostgreSQL 16 versionado com Flyway (`backend/src/main/resources/db/migration`).

```mermaid
erDiagram
    PRANCHA ||--o{ CELULA_PRANCHA : possui
    PRANCHA {
        bigserial id PK
        varchar titulo
        int colunas
        int linhas
        varchar cor_borda
        varchar cor_fundo
        timestamp criada_em
    }
    CELULA_PRANCHA {
        bigserial id PK
        bigint prancha_id FK
        int linha
        int coluna
        bigint arasaac_id
        varchar imagem_url
        varchar texto
        varchar alinh_horizontal
        varchar alinh_vertical
        varchar cor_borda
        varchar cor_fundo
        varchar cor_texto
    }
    IMAGEM {
        bigserial id PK
        bytea dados
        timestamp criada_em
    }
    USUARIO {
        bigserial id PK
        varchar login UK
        varchar senha_hash
        timestamp criado_em
    }
```

| Migração | O que faz |
|---|---|
| V1 | Cria `prancha` e `celula_prancha` (`UNIQUE (prancha_id, linha, coluna)`, `ON DELETE CASCADE`) |
| V2 | Cria `imagem` (PNG em `BYTEA`) |
| V3 | Cria `usuario` (login único, hash BCrypt) |
| V4 | Adiciona `cor_texto` à célula |

**Observações**
- `celula_prancha.imagem_url` guarda a URL do pictograma ARASAAC ou `/api/imagens/{id}` para imagem própria; não há chave estrangeira para `imagem`.
- As pranchas ainda não têm dono (`usuario_id`). A área de arquivos por usuário está planejada.
