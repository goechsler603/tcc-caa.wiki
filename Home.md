# CAA AMA — Plataforma web de Comunicação Aumentativa e Alternativa

Plataforma web para criar e usar **pranchas de comunicação (PECS)** com pictogramas do ARASAAC e um editor de pranchas no estilo Picto4Me. Foi desenvolvida como TCC / PAC extensionista (Engenharia de Software, Católica SC) para a **AMA – Associação de Amigos do Autista, Jaraguá do Sul**.

| | |
|---|---|
| Aplicação | https://caaama.duckdns.org |
| Código | https://github.com/goechsler603/tcc-caa |
| Vídeo de demonstração | https://youtu.be/uhNEMlx3Phg |
| Autor | Guilherme Oechsler |
| Instituição parceira | AMA – Associação de Amigos do Autista (Jaraguá do Sul) |

## Índice

1. [Requisitos](Requisitos)
2. [Casos de Uso](Casos-de-Uso)
3. [Fluxos de Negócio](Fluxos-de-Negocio)
4. [Arquitetura (C4)](Arquitetura-C4)
5. [Modelo de Dados](Modelo-de-Dados)
6. [Deploy](Deploy)
7. [CI/CD e Qualidade](CI-CD-e-Qualidade)
8. [Monitoramento](Monitoramento)

## Resumo da solução

- **Problema:** profissionais e famílias da AMA precisam montar pranchas de comunicação personalizadas para pessoas autistas não verbais ou com pouca fala, hoje feitas à mão ou em ferramentas fragmentadas.
- **Solução:** editor web em que o usuário busca pictogramas, monta a grade (linhas × colunas), personaliza cores, texto e imagens próprias, salva as pranchas e exporta em PDF para imprimir.
- **Stack:** React 19 + TypeScript + Vite, Spring Boot 4 (Java 17), PostgreSQL 16, Docker Compose, Caddy (HTTPS), GitHub Actions, SonarCloud.
