# Java Lab

> Ambiente web de estudo para explorar exercícios Java, editar uma cópia do código e acompanhar o resultado da execução.

<sub>HTML · CSS · JavaScript · Node.js · Vite · Vitest · Judge0 CE</sub>

**Repositório de exercícios:** [ETEC-Desenvolvimento-de-Sistemas](https://github.com/Lvc4br/ETEC-Desenvolvimento-de-Sistemas)

O Java Lab transforma o catálogo de exercícios em uma experiência de consulta e prática no navegador. O código original permanece preservado: as alterações feitas no editor são locais à sessão e a execução depende do serviço externo Judge0 CE. Não há contas, terminal interativo nem histórico persistente de submissões.

## Arquitetura

```mermaid
flowchart TD
    A[index.html] --> B[assets/js/app.js]
    B --> C[assets/js/catalog.js]
    C --> D[data/exercises.json]
    B --> E[editor.js]
    E --> F[runner.js]
    F --> G[api-client.js]
    G --> H[Judge0 CE external]
    H --> I[console.js: output and errors]
    J[scripts/build-catalog.mjs] --> D
    K[ETEC-Desenvolvimento-de-Sistemas] --> J
```

### Modelo de domínio

```mermaid
flowchart TD
    A[Catálogo gerado] --> B[Exercício]
    B --> C[Metadados: lista, caminho, classe principal]
    B --> D[Código original remoto]
    D --> E[Cópia editável no navegador]
    E --> F[Pedido de execução: código + stdin]
    F --> G[Judge0 CE]
    G --> H[Resultado transitório: stdout, stderr, compilação, status]
```

O ator é um visitante anônimo; não há conta, inventário, banco de dados de submissões ou histórico persistente. A lista/categoria vem do caminho do arquivo. O código editado e o resultado pertencem à sessão da interface e não alteram o repositório de exercícios.


`index.html` carrega os módulos em `assets/js/`: `app.js` coordena a interface; `catalog.js` lê e filtra os exercícios; `editor.js` permite alterar uma cópia do código; `runner.js` adapta o código e aplica limites; `api-client.js` chama o executor; `console.js` apresenta a saída e os erros; `router.js` controla a navegação. `data/exercises.json` é gerado por `scripts/build-catalog.mjs`.

Fluxo: catálogo → código original carregado do GitHub → edição local → adaptação → envio ao Judge0 CE → resultado no painel. O código editado não altera o arquivo original.

## Executar

Requisitos: Node.js, npm e internet.

```bash
npm install
npm run catalog
npm run dev
npm test
```

Execute os comandos na raiz. Abra o endereço mostrado pelo Vite, normalmente `http://127.0.0.1:5173`. Os módulos precisam ser servidos por HTTP.

## Executor

A configuração da raiz usa `https://ce.judge0.com`, language ID `91` (Java JDK 17), timeout de 20 segundos, limite de 50.000 bytes de código, limite de 5.000 bytes de stdin e intervalo mínimo de 3 segundos entre execuções. O serviço público pode impor limites ou ficar indisponível. A entrada é pré-enviada; não há terminal interativo.

## Consolidação da aplicação

A aplicação da raiz é a única versão canônica. A cópia antiga `java-lab/` tinha interface e cliente HTTP mais simples, endpoint vazio, sem lockfile próprio e testes duplicados. As funcionalidades mais completas da raiz — layout, tratamento de erros e codificação UTF-8/base64 para o Judge0 — foram preservadas. A cópia redundante foi removida para evitar divergência de configuração e manutenção dupla.

## Testes e limites

O workflow `.github/workflows/ci.yml` instala dependências, gera o catálogo e executa os testes da aplicação da raiz em pushes e pull requests. O resultado só pode ser considerado validado depois que o GitHub Actions concluir uma execução.

Os testes cobrem validação/filtro do catálogo, adaptação e interpretação do runner e comportamento do cliente Judge0 (codificação UTF-8/base64, endpoint ausente e erros HTTP). Eles não garantem a disponibilidade do serviço remoto nem substituem testes de integração com uma instância controlada. Não envie código sensível ao executor público. A pasta `backend/` contém apenas documentação de uma possível camada intermediária, não um servidor implementado.

**Autor:** Luca Toniolo — [@Lvc4br](https://github.com/Lvc4br)
