# Fluxos de Negócio

Três fluxos principais da plataforma, do clique do usuário até o banco de dados.

## Fluxo 1 — Autenticação

```mermaid
sequenceDiagram
    actor U as Usuário
    participant F as Frontend (React)
    participant B as Backend (Spring Security)
    participant D as PostgreSQL

    U->>F: Abre o sistema
    F->>B: GET /api/auth/sessao
    B-->>F: 401 (sem sessão)
    F-->>U: Exibe tela de login
    U->>F: Informa login e senha
    F->>B: POST /api/auth/login
    B->>D: Busca usuário e confere hash BCrypt
    D-->>B: Usuário
    B-->>F: 200 + cookie de sessão (HttpOnly, SameSite Lax)
    F-->>U: Abre o editor
    Note over F,B: Toda chamada seguinte leva o cookie<br/>e o cabeçalho CSRF
    U->>F: Clica em Sair
    F->>B: POST /api/auth/logout
    B-->>F: Sessão encerrada
```

**Regras:** sessão expira em 2 h; resposta 401 em qualquer chamada leva o frontend de volta ao login; o primeiro usuário é criado na subida se a tabela estiver vazia.

## Fluxo 2 — Montar prancha com pictogramas

```mermaid
sequenceDiagram
    actor U as Usuário
    participant F as Frontend
    participant B as Backend
    participant A as API ARASAAC

    U->>F: Clica em uma célula e digita "casa"
    F->>B: GET /api/pictogramas?busca=casa
    B->>A: GET /v1/pictograms/br/search/casa
    A-->>B: Lista de pictogramas
    B-->>F: Até 40 itens (id, palavra, URL)
    F-->>U: Mostra resultados
    U->>F: Escolhe um pictograma
    F->>B: GET /api/pictogramas/{id}/imagem
    B->>A: Baixa PNG (500 px, ou 300 px se não houver)
    A-->>B: Imagem
    B-->>F: PNG com cache de 30 dias
    F-->>U: Célula preenchida (editável e arrastável)
```

**Variações:** imagem própria (`POST /api/imagens`, só PNG até 3 MB); edição de texto, alinhamento e cores; arrastar e soltar para reorganizar.

## Fluxo 3 — Salvar, reabrir e exportar

```mermaid
sequenceDiagram
    actor U as Usuário
    participant F as Frontend
    participant B as Backend
    participant D as PostgreSQL

    U->>F: Clica em Salvar
    F->>B: POST /api/pranchas (ou PUT /api/pranchas/{id})
    B->>B: Valida o DTO (Bean Validation)
    B->>D: Grava prancha e células
    D-->>B: OK
    B-->>F: 201/200 com a prancha salva
    U->>F: Abre uma prancha salva
    F->>B: GET /api/pranchas/{id}
    B->>D: Lê prancha e células
    B-->>F: PranchaDTO
    U->>F: Clica em Exportar PDF
    F->>F: jsPDF monta o arquivo no navegador
    F-->>U: Download do PDF para imprimir
```

**Regras:** posição `(prancha, linha, coluna)` única; excluir a prancha apaga as células (`ON DELETE CASCADE`).

## Resumo dos endpoints

| Método | Rota | Função |
|---|---|---|
| GET | `/api/health` | Saúde (pública) |
| GET | `/api/auth/sessao` | Informa se há sessão (pública) |
| POST | `/api/auth/login` · `/api/auth/logout` | Entrar / sair |
| GET | `/api/pranchas` | Lista resumida |
| GET | `/api/pranchas/{id}` | Prancha completa |
| POST | `/api/pranchas` | Cria |
| PUT | `/api/pranchas/{id}` | Atualiza |
| DELETE | `/api/pranchas/{id}` | Exclui |
| GET | `/api/pictogramas?busca=` | Busca no ARASAAC |
| GET | `/api/pictogramas/{id}/imagem` | PNG do pictograma |
| POST | `/api/imagens` | Envia PNG próprio |
| GET | `/api/imagens/{id}` | Lê PNG próprio |
