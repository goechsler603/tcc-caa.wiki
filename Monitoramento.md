# Monitoramento

## Situação atual

| Recurso | Status |
|---|---|
| Endpoint de saúde `/api/health` (público) | Implementado |
| Logs dos contêineres (`docker compose logs`) | Disponível |
| Reinício automático (`restart: unless-stopped`) | Configurado |
| Healthcheck do PostgreSQL no Compose | Configurado |
| Spring Boot Actuator + Prometheus + Grafana | **Planejado** (esta página descreve o desenho) |

## Desenho planejado

```mermaid
flowchart LR
    B["backend<br/>Actuator /actuator/prometheus"] -->|"scrape 15s"| P["Prometheus"]
    P --> G["Grafana<br/>dashboards e alertas"]
    N["node_exporter / cAdvisor<br/>(opcional)"] --> P
```

Os serviços de monitoramento ficam apenas na rede interna; o Grafana é publicado atrás do Caddy com autenticação.

### 1. Backend (Actuator + Micrometer)

Dependências no `pom.xml`: `spring-boot-starter-actuator` e `micrometer-registry-prometheus`.

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      probes:
        enabled: true
```

No `SecurityConfig`, liberar `/actuator/health/**` e restringir `/actuator/prometheus` à rede interna (o Caddy não deve encaminhá-lo; ele só atende `/api/*`).

### 2. Prometheus (`monitoramento/prometheus.yml`)

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: caa-backend
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["backend:8080"]
```

### 3. Compose (trecho a adicionar)

```yaml
  prometheus:
    image: prom/prometheus
    restart: unless-stopped
    volumes:
      - ./monitoramento/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prom_data:/prometheus
  grafana:
    image: grafana/grafana
    restart: unless-stopped
    depends_on: [prometheus]
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_SENHA}
    volumes:
      - grafana_data:/var/lib/grafana
```

### 4. Métricas e alertas sugeridos

| Métrica | Para quê |
|---|---|
| `http_server_requests_seconds` | Latência e taxa de erros por rota |
| `jvm_memory_used_bytes` | Consumo de memória da JVM |
| `hikaricp_connections_active` | Conexões com o banco |
| `process_uptime_seconds` | Tempo no ar |
| Alerta | API fora do ar > 2 min; erros 5xx > 5% |

> Dashboard sugerido no Grafana: importe o painel "JVM (Micrometer)" (ID 4701).
