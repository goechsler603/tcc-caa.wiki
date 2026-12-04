# Deploy

## Visão geral

| Item | Valor |
|---|---|
| Hospedagem | VPS Hostinger (Ubuntu + Docker) |
| Endereço público | https://caaama.duckdns.org |
| Orquestração | `docker-compose.prod.yml` |
| Proxy / HTTPS | Caddy 2 (certificado Let's Encrypt automático) |
| Banco | PostgreSQL 16 com volume `pgdata` |

```mermaid
flowchart LR
    Dev["Desenvolvedor<br/>git push"] --> GH["GitHub<br/>Actions: build, testes, Sonar"]
    GH -.->|"verde"| M["master"]
    M -->|"SSH + git pull"| VPS["VPS<br/>docker compose up -d --build"]
    VPS --> W["Caddy :443"] --> B["Spring Boot"] --> P[("PostgreSQL")]
```

> O CI é automático; a entrega (CD) ainda é **manual** (passos abaixo).

## Primeira instalação

1. Aponte o subdomínio (DuckDNS) para o IP da VPS.
2. No servidor:
   ```bash
   git clone https://github.com/goechsler603/tcc-caa && cd tcc-caa
   cp .env.prod.example .env.prod   # edite: DOMINIO e senhas fortes
   docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build
   ```
3. Acesse `https://SEU_DOMINIO` e entre com `APP_ADMIN_LOGIN` / `APP_ADMIN_SENHA`.

## Variáveis de ambiente (`.env.prod`)

| Variável | Uso |
|---|---|
| `DOMINIO` | Domínio servido pelo Caddy |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Banco de dados |
| `APP_ADMIN_LOGIN` | Login do primeiro usuário (padrão `admin`) |
| `APP_ADMIN_SENHA` | Senha do primeiro usuário (mínimo 8 caracteres; se vazia, é gerada e registrada no log) |

As senhas ficam **somente** no `.env.prod`, que não vai para o Git.

## Atualizar a versão em produção

```bash
cd tcc-caa
git pull
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build
```

## Operação

| Tarefa | Comando |
|---|---|
| Ver contêineres | `docker compose -f docker-compose.prod.yml ps` |
| Logs do backend | `docker compose -f docker-compose.prod.yml logs -f backend` |
| Saúde da API | `curl https://SEU_DOMINIO/api/health` |
| Backup do banco | `docker compose -f docker-compose.prod.yml exec db pg_dump -U $POSTGRES_USER $POSTGRES_DB > backup.sql` |

## Segurança da implantação

- Apenas as portas 80 e 443 são publicadas; banco e backend ficam na rede interna do Docker.
- Cookie de sessão marcado como `Secure` (`SERVER_SERVLET_SESSION_COOKIE_SECURE=true`) e cabeçalhos `X-Forwarded-*` confiáveis atrás do Caddy.
- Credenciais fora do repositório.

## Problemas conhecidos

- **Traefik do template Hostinger** ocupa as portas 80/443. Solução: `docker stop traefik-traefik-1 && docker update --restart=no traefik-traefik-1`.
- **DNS dentro dos contêineres:** o `127.0.0.53` do servidor não funciona; por isso `web` e `backend` usam `dns: 1.1.1.1 / 8.8.8.8`.
- **Rede da faculdade:** o firewall (FortiGate) bloqueia a categoria "Dynamic DNS", que inclui `duckdns.org`. O sistema está no ar; use dados móveis ou outra rede para acessar de dentro da faculdade.
