# Requisitos

## Atores

| Ator | Descrição |
|---|---|
| **Usuário autenticado** | Profissional, familiar ou voluntário da AMA que cria e gerencia pranchas. |
| **Administrador inicial** | Primeiro usuário, criado automaticamente na primeira subida do sistema. |
| **ARASAAC (sistema externo)** | API pública de pictogramas (CC BY-NC-SA). |

## Requisitos funcionais

| ID | Requisito | Prioridade | Status |
|---|---|---|---|
| RF01 | O sistema deve autenticar o usuário por login e senha, mantendo sessão. | Alta | Implementado |
| RF02 | O sistema deve permitir encerrar a sessão (sair). | Alta | Implementado |
| RF03 | O usuário deve poder criar uma prancha com título, número de colunas e de linhas. | Alta | Implementado |
| RF04 | O usuário deve poder alterar a quantidade de colunas e linhas de uma prancha. | Alta | Implementado |
| RF05 | O usuário deve poder buscar pictogramas do ARASAAC por palavra em português. | Alta | Implementado |
| RF06 | O usuário deve poder inserir um pictograma em uma célula da prancha. | Alta | Implementado |
| RF07 | O usuário deve poder enviar uma imagem PNG própria e usá-la em uma célula. | Média | Implementado |
| RF08 | O usuário deve poder editar uma célula: texto, alinhamento, cor de borda, de fundo e do texto. | Média | Implementado |
| RF09 | O usuário deve poder reorganizar pictogramas arrastando e soltando entre células. | Média | Implementado |
| RF10 | O usuário deve poder salvar, listar, abrir, atualizar e excluir pranchas. | Alta | Implementado |
| RF11 | O usuário deve poder exportar a prancha em PDF para impressão. | Alta | Implementado |
| RF12 | Cada usuário deve ter uma área de arquivos digitais própria. | Média | Planejado |
| RF13 | O sistema deve preencher automaticamente a cor de borda conforme a classe gramatical do pictograma. | Baixa | Planejado |
| RF14 | O sistema deve permitir vários usuários (Keycloak). | Média | Planejado |
| RF15 | O usuário deve poder alterar a própria senha. | Média | Planejado |

## Requisitos não funcionais

| ID | Requisito | Como é atendido |
|---|---|---|
| RNF01 | **Segurança de sessão:** cookie HttpOnly, SameSite Lax, expiração em 2 h. | `SecurityConfig` + `application.yml` |
| RNF02 | **Proteção CSRF** em API consumida por SPA. | `csrf.spa()`; o frontend envia o cabeçalho em toda chamada (`apiFetch`) |
| RNF03 | **Senhas armazenadas com hash** (BCrypt). | `Usuario.senha_hash` |
| RNF04 | **Validação de entrada** no servidor. | Bean Validation nos DTOs |
| RNF05 | **Upload seguro:** apenas PNG (checagem da assinatura binária), máx. 3 MB. | `ImagemController` |
| RNF06 | **HTTPS** em produção. | Caddy com certificado automático |
| RNF07 | **Banco versionado e reprodutível.** | Flyway V1–V4, `ddl-auto: validate` |
| RNF08 | **Qualidade de código:** cobertura backend ≥ 75% (JaCoCo, falha o build), Quality Gate do SonarCloud. | CI no GitHub Actions |
| RNF09 | **Portabilidade:** subir tudo com um comando. | Docker Compose |
| RNF10 | **Banco e backend não expostos** na internet. | Só as portas 80/443 (Caddy) publicadas |
| RNF11 | **Acessibilidade e simplicidade de uso** para pessoas sem perfil técnico. | Interface visual e arrastar-e-soltar; validada com a AMA |
| RNF12 | **Observabilidade** (métricas e saúde). | Endpoint `/api/health`; Actuator/Prometheus/Grafana planejados ([Monitoramento](Monitoramento)) |

## Regras de negócio

- **RN01** — A célula é única por posição: `(prancha, linha, coluna)` não se repete.
- **RN02** — Excluir uma prancha exclui suas células (cascata).
- **RN03** — O primeiro usuário só é criado se a tabela de usuários estiver vazia.
- **RN04** — Uma célula pode ter um pictograma ARASAAC **ou** uma imagem própria.
- **RN05** — A busca de pictogramas retorna no máximo 40 resultados.

## Restrições

- Os pictogramas pertencem ao Governo de Aragão (autor Sergio Palao) e usam licença **CC BY-NC-SA**: uso não comercial, com atribuição.
- O acesso por redes que bloqueiam DNS dinâmico (ex.: a rede da faculdade) pode falhar com o domínio DuckDNS.
