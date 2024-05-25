Esta seção explica o fluxo do processo de publicação, bem como as convenções para a criação de branches e commits. Seguir estas diretrizes é essencial para manter o repositório organizado e facilitar a colaboração entre os membros da equipe.


![Fluxograma do processo de publicação](https://github.com/Painel-Solidario-RS/Painel-Solidario-RS/blob/main/.github/wiki/flowchart.png?raw=true)

## Branches

Para organizar e padronizar o desenvolvimento do projeto, as branches devem ser criadas com um tipo específico e uma breve descrição da alteração em inglês. Isso facilita a identificação e o gerenciamento das diferentes contribuições.

### Estrutura de Branch

A estrutura das branches deve seguir este formato:
```bash
<Branch Type>/<brief-description-of-the-change>

```

##### Exemplos de Branches
 - **feat**: Utilizado para novas funcionalidades.
   Exemplo: `feat/add-user-authentication`

 - **fix**: Utilizado para correções de bugs.
   Exemplo: `fix/correct-login-error`

 - **chore**: Utilizado para tarefas de manutenção ou pequenas melhorias que não alteram o funcionamento do código.
   Exemplo: `chore/update-dependencies`

 - **docs**: Utilizado para alterações na documentação.
   Exemplo: `docs/update-readme`

 - **refactor**: Utilizado para mudanças no código que não alteram a funcionalidade, mas melhoram a estrutura ou a legibilidade.
   Exemplo: `refactor/improve-api-structure`

 - **test**: Utilizado para adição ou modificação de testes.
   Exemplo: `test/add-unit-tests`

 - **perf**: Utilizado para melhorias de desempenho.
   Exemplo: `perf/optimize-database-queries`

 - **style**: Utilizado para alterações de formatação que não afetam a lógica do código (espaços em branco, formatação, ponto e vírgula, etc.).
   Exemplo: `style/fix-indentation`

## Commits

Utilizaremos commits com o tipo, o número do ticket seguido por sua descrição em inglês. A estrutura deve seguir este formato:
```bash
<Commit Type>: <brief-description-of-the-change> (#<Ticket Number>)

```
#### Tipo de Commit:

Indica o tipo de alteração que está sendo feita. Pode ser os seguintes tipos:

- feat: Para novas funcionalidades;
- chore: para alterações que não implicam em alteração de código;
- fix: para correções de bugs;
- docs: para alterações na documentação;
- style: para melhorias de estilo;
- refactor: para refatorações de código;
- test: para adições ou modificações de testes;

Exemplo:

```
feat: Add funcionalities of login (#123)
```
