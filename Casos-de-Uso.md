# Casos de Uso

## Diagrama

```mermaid
flowchart LR
    U([Usuário autenticado])
    A([ARASAAC<br/>sistema externo])

    subgraph Sistema[CAA AMA]
        UC1((UC01<br/>Entrar))
        UC2((UC02<br/>Sair))
        UC3((UC03<br/>Criar prancha))
        UC4((UC04<br/>Buscar e inserir<br/>pictograma))
        UC5((UC05<br/>Enviar imagem<br/>própria))
        UC6((UC06<br/>Editar célula))
        UC7((UC07<br/>Reorganizar células))
        UC8((UC08<br/>Salvar / abrir /<br/>excluir prancha))
        UC9((UC09<br/>Exportar PDF))
    end

    U --- UC1 & UC2 & UC3 & UC4 & UC5 & UC6 & UC7 & UC8 & UC9
    UC4 --- A
```

## Descrição dos casos de uso

### UC01 — Entrar
- **Ator:** usuário.
- **Pré-condição:** usuário cadastrado.
- **Fluxo principal:** 1) informa login e senha; 2) o sistema valida; 3) cria a sessão (cookie) e abre o editor.
- **Fluxo alternativo:** credenciais inválidas → mensagem de erro, permanece na tela de login.
- **Pós-condição:** sessão ativa por até 2 h.

### UC02 — Sair
- **Fluxo principal:** o usuário clica em *Sair*; o sistema encerra a sessão e volta à tela de login.
- **Alternativo:** sessão expirada (401) → o frontend volta à tela de login automaticamente.

### UC03 — Criar prancha
- **Pré-condição:** autenticado.
- **Fluxo principal:** 1) define título, colunas e linhas; 2) o editor exibe a grade vazia; 3) o usuário ajusta colunas/linhas quando quiser.
- **Regra:** RN01 (posição única por célula).

### UC04 — Buscar e inserir pictograma
- **Fluxo principal:** 1) clica em uma célula; 2) digita uma palavra; 3) o sistema consulta o ARASAAC e lista até 40 pictogramas; 4) o usuário escolhe um; 5) a célula recebe a imagem e a palavra.
- **Alternativo:** nenhum resultado (404 do ARASAAC) → lista vazia; ARASAAC indisponível → erro de busca.

### UC05 — Enviar imagem própria
- **Fluxo principal:** 1) escolhe um arquivo PNG; 2) o frontend reduz a imagem (máx. 800 px); 3) o servidor valida tamanho (≤ 3 MB) e assinatura PNG; 4) guarda no banco; 5) a célula passa a usar `/api/imagens/{id}`.
- **Alternativo:** arquivo vazio, grande demais ou que não seja PNG → erro 400.

### UC06 — Editar célula
- **Fluxo principal:** o usuário abre a célula e altera texto, alinhamento horizontal/vertical, cor de borda, fundo e texto; confirma e a prancha é atualizada na tela.

### UC07 — Reorganizar células
- **Fluxo principal:** o usuário arrasta o pictograma de uma célula e solta em outra; o conteúdo troca de posição.

### UC08 — Salvar, abrir e excluir prancha
- **Salvar:** envia a prancha (título, grade e células) ao backend; novo registro (POST) ou atualização (PUT).
- **Abrir:** escolhe na lista de pranchas salvas; o backend devolve a prancha com as células.
- **Excluir:** remove a prancha e suas células.

### UC09 — Exportar PDF
- **Fluxo principal:** o usuário clica em *Exportar PDF*; o navegador gera o arquivo (jsPDF) com a grade e as imagens, pronto para imprimir.

## Casos de uso planejados
Área de arquivos digitais por usuário, cor de borda automática por classe gramatical, múltiplos usuários com Keycloak e alteração de senha. Veja o status em [Requisitos](Requisitos).
