# Monitoramento

## Visão geral

```mermaid
flowchart LR
    B["backend<br/>Spring Boot Actuator<br/>/actuator/prometheus"] -->|"coleta a cada 15 s"| P["Prometheus<br/>retenção 15 dias"]
    P -->|"consulta"| G["Grafana<br/>dashboard CAA AMA"]
    U["Administrador"] -->|"https://DOMINIO/grafana<br/>(login próprio)"| C["Caddy"] --> G
```

| Componente | Função | Exposição |
|---|---|---|
| Actuator + Micrometer | Expõe métricas da aplicação | Só rede interna do Docker (o Caddy repassa apenas `/api/*`) |
| Prometheus | Coleta e guarda as métricas | Só rede interna |
| Grafana | Dashboards | Público em `/grafana`, protegido por usuário e senha |

## Situação

| Recurso | Status |
|---|---|
| Endpoint `/api/health` | Implementado |
| Spring Boot Actuator (`health`, `info`, `prometheus`) | Implementado |
| Prometheus (coleta a cada 15 s, retenção de 15 dias) | Implementado |
| Grafana com datasource e dashboard provisionados | Implementado |
| Logs (`docker compose logs`), reinício automático e healthcheck do PostgreSQL | Implementado |
| Alertas (Alertmanager / alertas do Grafana) | Planejado |

## Dashboard "CAA AMA – Backend"

- API no ar, tempo no ar, requisições por segundo e erros 5xx por segundo.
- Requisições por status HTTP e latência média por rota.
- Memória heap da JVM, uso de CPU e conexões ativas com o banco (HikariCP).

<img width="1597" height="793" alt="image" src="https://github.com/user-attachments/assets/700c5827-aa02-4748-9569-55ffcbe324bf" />

## Segurança

- `/actuator/**` não passa pelo Caddy: só o Prometheus, dentro da rede do Docker, alcança as métricas. Apenas `health` e `prometheus` estão habilitados; `env`, `beans` e os demais não são expostos.
- O Grafana exige login (`admin` + `GRAFANA_SENHA` do `.env.prod`), sem cadastro nem acesso anônimo.
- Prometheus e Grafana têm limite de memória (384 MB cada).

## Operação

| Tarefa | Como |
|---|---|
| Abrir o painel | `https://SEU_DOMINIO/grafana` |
| Ver se o Prometheus coleta | no Grafana: *Connections → Data sources → Prometheus → Test* |
| Ver as métricas cruas (dentro do servidor) | `docker compose -f docker-compose.prod.yml exec backend wget -qO- localhost:8080/actuator/prometheus \| head` |
| Logs | `docker compose -f docker-compose.prod.yml logs -f backend` |
