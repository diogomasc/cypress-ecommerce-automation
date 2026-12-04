# Testes E2E da Sauce Demo · Cypress

![Cypress 15](https://img.shields.io/badge/Cypress-15-17202C?logo=cypress)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?logo=javascript&logoColor=black)
![Node.js 22](https://img.shields.io/badge/Node.js-22-339933?logo=node.js&logoColor=white)

## Sobre

Projeto prático do Bootcamp de QA da Avanti. A automação testa pelo navegador as principais jornadas da [loja demonstrativa Sauce Demo no Shopify](https://sauce-demo.myshopify.com/), incluindo cadastro, login, catálogo e carrinho. A execução depende da disponibilidade e do comportamento da loja externa.

## Cobertura de testes

**16 casos declarados em 5 specs.** São **14 implementados** e **2 pendentes** de implementação no checkout. Entre os implementados, há **9 positivos**, **3 negativos** e **2 de limite**.

| Funcionalidade | Spec | Implementados | Pendentes |
| --- | --- | ---: | ---: |
| Login | [login.cy.js](cypress/e2e/login.cy.js) | 3 | 0 |
| Cadastro | [signup.cy.js](cypress/e2e/signup.cy.js) | 3 | 0 |
| Catálogo | [catalog.cy.js](cypress/e2e/catalog.cy.js) | 3 | 0 |
| Carrinho | [cart.cy.js](cypress/e2e/cart.cy.js) | 5 | 0 |
| Checkout | [checkout.cy.js](cypress/e2e/checkout.cy.js) | 0 | 2 |
| **Total** | **5 specs** | **14** | **2** |

### Cenários de teste

| ID | Funcionalidade | Cenário | Tipo | Resultado esperado |
| --- | --- | --- | --- | --- |
| CT01 | Login | Entrar com credenciais válidas | Positivo | A área da conta exibe o nome completo do cliente |
| CT02 | Login | Entrar com credenciais incorretas | Negativo | A loja exibe uma mensagem de e-mail ou senha incorretos |
| CT03 | Login | Encerrar a sessão | Positivo | A loja volta à página inicial e exibe o link de login |
| CT04 | Cadastro | Criar uma conta com dados válidos | Positivo | A área da conta exibe o nome cadastrado |
| CT05 | Cadastro | Enviar o formulário sem nome | Negativo | A loja exibe a mensagem de que o nome é obrigatório |
| CT06 | Cadastro | Usar um e-mail já cadastrado | Negativo | A loja informa que o e-mail já pertence a uma conta e sugere redefinir a senha |
| CT07 | Catálogo | Abrir o catálogo pelo menu | Positivo | O caminho de navegação exibe “Products” |
| CT08 | Catálogo | Buscar produtos por “Black” | Positivo | Os títulos exibidos contêm o termo buscado |
| CT09 | Catálogo | Buscar produtos por um único caractere | Limite | Os títulos exibidos contêm a letra “D” |
| CT10 | Carrinho | Adicionar uma Grey jacket | Positivo | O contador exibe 1 item e o resumo mostra o produto, a quantidade e o total de £55.00 |
| CT11 | Carrinho | Alterar a quantidade para 2 | Positivo | O total passa para £110.00 |
| CT12 | Carrinho | Atualizar a quantidade para 1.000.000 e 1.000.001 | Limite | A spec verifica os totais de £55,000,000.00 e £55,000,055.00 |
| CT13 | Carrinho | Remover o único produto | Positivo | O produto desaparece e a loja exibe a mensagem de carrinho vazio |
| CT14 | Carrinho | Clicar em “Continue Shopping” | Positivo | A loja abre o catálogo em `/collections/all` |
| CT15 | Checkout | Prosseguir como convidado com dados válidos | Positivo · Pendente | O fluxo avança sem login |
| CT16 | Checkout | Prosseguir com um campo obrigatório vazio | Negativo · Pendente | O fluxo impede o avanço e sinaliza o campo obrigatório |

Os IDs são referências desta tabela. Os casos CT15 e CT16 têm o corpo vazio na spec, então a execução pode listá-los como aprovados mesmo sem validar o checkout. As specs registram ocorrências de CAPTCHA no login e sinalizam CT09 e CT12 como `BUG`.

## Tecnologias e decisões de projeto

- **Cypress 15.11 e JavaScript** para testar as jornadas pela interface da loja.
- **Node.js 22.22.0 e npm** para instalar as dependências e executar os scripts.
- **Faker 10.3** para gerar nomes, e-mails e senhas durante os testes de cadastro.
- **Comandos customizados** como `cy.createAccount()`, `cy.searchProduct()` e `cy.addToCart()` reaproveitam ações entre cenários.
- **Preparação por suíte.** A configuração usa `testIsolation: false`. Login, cadastro e checkout limpam os cookies antes de cada caso, e a suíte de carrinho limpa o carrinho.

## Estrutura do projeto

```text
cypress/
├── e2e/                  # Specs de login, cadastro, catálogo, carrinho e checkout
└── support/
    ├── e2e.js             # Carrega os comandos de suporte
    ├── commands.js        # Navegação e preparação compartilhadas
    ├── cart/              # Comandos de carrinho
    ├── catalog/           # Comandos de busca e catálogo
    ├── login/             # Comandos de autenticação e formulário
    └── signup/            # Criação de conta para os testes
cypress.config.js          # URL da loja e configuração E2E
package.json               # Dependências e scripts
```

## Como rodar

Com Node.js 22.22.0 instalado, clone o repositório e instale as dependências:

```bash
git clone https://github.com/diogomasc/cypress-ecommerce-automation.git
cd cypress-ecommerce-automation
npm ci
```

Para acompanhar a execução no navegador, abra o Cypress e selecione **E2E Testing**, um navegador e a spec desejada.

```bash
npm run cypress:web
```

Para rodar todas as specs pelo terminal no Electron:

```bash
npm run cypress:headless
```

Para executar apenas a spec do carrinho:

```bash
npm run cypress:headless -- --spec "cypress/e2e/cart.cy.js"
```

## Imagens do projeto

![Captura do projeto Sauce Demo](/src/imgs/image.png)

![Segunda captura do projeto Sauce Demo](/src/imgs/image-1.png)

## Autor

Diogo Mascarenhas Ferreira Santos · [LinkedIn](https://www.linkedin.com/in/diogomasc/)
