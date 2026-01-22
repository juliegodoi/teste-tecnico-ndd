# Teste Técnico QA

Repositório contendo as respostas do teste técnico para a vaga de QA na NDD. Os testes foram desenvolvidos utilizando Cypress, Cucumber e Gherkin.

---

## Questão 1: Recuperação de Senha

### Enunciado

Na tela de login há um link "Esqueci minha senha". Ao clicar nesse link, o usuário é levado para a página "/recuperar-senha" onde deve informar seu e-mail. Após informar um e-mail válido e clicar em "Recuperar", o sistema exibe a mensagem "Um link de recuperação foi enviado para seu e-mail."

**Considere:**
- A URL da página de recuperação como "/recuperar-senha"
- O campo de e-mail com ID `#email-recuperacao`
- O botão com texto visível "Recuperar"

**Tarefas:**
1. Escreva o cenário em Gherkin
2. Implemente o teste usando Cypress

### Resolução

#### 1.1 Cenário em Gherkin
```gherkin
Feature: Recuperação de senha

  Scenario: Recuperar senha com e-mail válido
    Given que o usuário está na tela de login
    When ele clica no link "Esqueci minha senha"
    Then ele deve ser redirecionado para a página de recuperação de senha
    When ele preenche o e-mail com "usuario@exemplo.com"
    And clica no botão "Recuperar"
    Then ele deve ver a mensagem "Um link de recuperação foi enviado para seu e-mail."
```

#### 1.2 Implementação do teste usando Cypress
```javascript
describe('Recuperação de senha', () => {
  it('Recuperar senha com e-mail válido', () => {
    // Given que o usuário está na tela de login
    cy.visit('/login')
    
    // When ele clica no link "Esqueci minha senha"
    cy.contains('Esqueci minha senha').click()
    
    // Then ele deve ser redirecionado para a página de recuperação de senha
    cy.url().should('include', '/recuperar-senha')
    
    // When ele preenche o e-mail com "usuario@exemplo.com"
    cy.get('#email-recuperacao').type('usuario@exemplo.com')
    
    // And clica no botão "Recuperar"
    cy.contains('Recuperar').click()
    
    // Then ele deve ver a mensagem "Um link de recuperação foi enviado para seu e-mail."
    cy.contains('Um link de recuperação foi enviado para seu e-mail.').should('be.visible')
  })
})
```
---

## Questão 2: Cadastro de Novo Usuário

### Enunciado

Na tela de cadastro, há os campos "Nome", "Email", "Senha" e um botão "Cadastrar". Ao preencher corretamente todos os campos e clicar em "Cadastrar", o sistema exibe a mensagem "Cadastro realizado com sucesso."

**Considere:**
- A URL da página de cadastro como "/cadastro"
- Os IDs dos campos como: `#nome`, `#email`, `#senha`
- O botão "Cadastrar" com o texto visível "Cadastrar"

**Tarefas:**
1. Escreva o cenário em Gherkin
2. Implemente o teste com Cypress

### Resolução

#### 2.1 Cenário em Gherkin
```gherkin
Feature: Cadastro de novo usuário

  Scenario: Cadastrar novo usuário com dados válidos
    Given que o usuário está na tela de cadastro
    When ele preenche o nome com "João Silva"
    And preenche o email com "joao.silva@exemplo.com"
    And preenche a senha com "Senha@123"
    And clica no botão "Cadastrar"
    Then ele deve ver a mensagem "Cadastro realizado com sucesso."
```

#### 2.2 Implementação do teste usando Cypress
```javascript
describe('Cadastro de novo usuário', () => {
  it('Cadastrar novo usuário com dados válidos', () => {
    // Given que o usuário está na tela de cadastro
    cy.visit('/cadastro')
    
    // When ele preenche o nome com "João Silva"
    cy.get('#nome').type('João Silva')
    
    // And preenche o email com "joao.silva@exemplo.com"
    cy.get('#email').type('joao.silva@exemplo.com')
    
    // And preenche a senha com "Senha@123"
    cy.get('#senha').type('Senha@123')
    
    // And clica no botão "Cadastrar"
    cy.contains('Cadastrar').click()
    
    // Then ele deve ver a mensagem "Cadastro realizado com sucesso."
    cy.contains('Cadastro realizado com sucesso.').should('be.visible')
  })
})
```
---

## Questão 3: Exclusão de Item na Lista

### Enunciado

No sistema, existe uma lista de tarefas. Cada tarefa possui um botão "Excluir". Ao clicar em "Excluir" e confirmar, a tarefa é removida da lista e a mensagem "Tarefa excluída" é exibida.

**Considere:**
- A URL da tela de tarefas como "/tarefas"
- Cada tarefa contém um botão com o texto "Excluir"

**Tarefas:**
1. Escreva o cenário em Gherkin
2. Implemente o teste com Cypress

### Resolução

#### 3.1 Cenário em Gherkin
```gherkin
Feature: Exclusão de item na lista

  Scenario: Excluir uma tarefa da lista
    Given que o usuário está na tela de tarefas
    And existe ao menos uma tarefa na lista
    When ele clica no botão "Excluir" de uma tarefa
    And confirma a exclusão
    Then a tarefa deve ser removida da lista
    And ele deve ver a mensagem "Tarefa excluída"
```

#### 3.2 Implementação do teste usando Cypress
```javascript
describe('Exclusão de item na lista', () => {
  it('Excluir uma tarefa da lista', () => {
    // Given que o usuário está na tela de tarefas
    cy.visit('/tarefas')
    
    // And existe ao menos uma tarefa na lista
    cy.contains('Excluir').should('exist')
    
    // When ele clica no botão "Excluir" de uma tarefa
    cy.contains('Excluir').first().click()
    
    // And confirma a exclusão
    cy.contains('Confirmar').click()
    
    // Then ele deve ver a mensagem "Tarefa excluída"
    cy.contains('Tarefa excluída').should('be.visible')
  })
})
```
---

## Questão 4: Filtro de Busca

### Enunciado

Existe uma barra de busca no topo da tela de "Usuários". Quando um nome é digitado e o usuário pressiona "Enter", o sistema deve exibir apenas os usuários cujo nome contenha o texto buscado.

**Considere:**
- A URL da tela de usuários como "/usuarios"
- O campo de busca com ID `#filtro-nome`

**Tarefas:**
1. Escreva o cenário em Gherkin
2. Implemente o teste com Cypress

### Resolução

#### 4.1 Cenário em Gherkin
```gherkin
Feature: Filtro de busca

  Scenario: Filtrar usuários por nome
    Given que o usuário está na tela de usuários
    When ele digita "Maria" no campo de busca
    And pressiona "Enter"
    Then apenas os usuários cujo nome contém "Maria" devem ser exibidos
```

#### 4.2 Implementação do teste usando Cypress
```javascript
describe('Filtro de busca', () => {
  it('Filtrar usuários por nome', () => {
    // Given que o usuário está na tela de usuários
    cy.visit('/usuarios')
    
    // When ele digita "Maria" no campo de busca
    cy.get('#filtro-nome').type('Maria')
    
    // And pressiona "Enter"
    cy.get('#filtro-nome').type('{enter}')
    
    // Then apenas os usuários cujo nome contém "Maria" devem ser exibidos
    cy.get('body').should('contain', 'Maria')
    
    // Verificar que os resultados filtrados contêm o texto buscado
    cy.contains('Maria').should('be.visible')
  })
})
```
---

## Questão 5: Remoção de Produto do Carrinho (Usando Cucumber + Cypress)

### Enunciado

Na página do carrinho, cada produto listado possui um botão "Remover". Ao clicar nesse botão, o item deve ser removido e o contador do carrinho atualizado.

**Considere:**
- A URL da página do carrinho como "/carrinho"
- Cada produto possui um botão "Remover"
- O contador do carrinho com ID `#contador-carrinho`

**Tarefas:**
1. Escreva o cenário no formato Gherkin (arquivo .feature)
2. Escreva o step definition correspondente usando Cucumber + Cypress

### Resolução

#### 5.1 Cenário em Gherkin

**Arquivo: carrinho-remocao.feature**
```gherkin
Feature: Remoção de produto do carrinho

  Scenario: Remover um produto do carrinho
    Given que o usuário está na página do carrinho
    And o carrinho possui "2" itens
    When ele clica em "Remover" no produto "Mouse Gamer"
    Then o produto "Mouse Gamer" deve ser removido do carrinho
    And o contador de itens do carrinho deve mostrar "1"
```

#### 5.2 Step Definition usando Cucumber + Cypress

**Arquivo: carrinho-remocao.steps.js**
```javascript
import { Given, When, Then, And } from '@badeball/cypress-cucumber-preprocessor'
import CarrinhoRemocaoPage from '../../support/pages/carrinhoRemocao.page'

const carrinhoRemocao = new CarrinhoRemocaoPage()

Given('que o usuário está na página do carrinho', () => {
  carrinhoRemocao.visitarPaginaDoCarrinho()
})

And('o carrinho possui {string} itens', (quantidade) => {
  carrinhoRemocao.verificarContadorDoCarrinho(quantidade)
})

When('ele clica em {string} no produto {string}', (botao, produto) => {
  carrinhoRemocao.removerProdutoDoCarrinho(produto, botao)
})

Then('o produto {string} deve ser removido do carrinho', (nomeProduto) => {
  carrinhoRemocao.verificarProdutoRemovido(nomeProduto)
})

And('o contador de itens do carrinho deve mostrar {string}', (quantidade) => {
  carrinhoRemocao.verificarContadorDoCarrinho(quantidade)
})
```

**Arquivo: carrinhoRemocao.page.js**
```javascript
class CarrinhoRemocaoPage {
  visitarPaginaDoCarrinho() {
    cy.visit('/carrinho')
  }

  verificarContadorDoCarrinho(valorEsperado) {
    cy.get('#contador-carrinho').should('have.text', valorEsperado)
  }

  removerProdutoDoCarrinho(nomeProduto, textoBotao) {
    cy.contains(nomeProduto).parent().contains(textoBotao).click()
  }

  verificarProdutoRemovido(nomeProduto) {
    cy.contains(nomeProduto).should('not.exist')
  }
}

export default CarrinhoRemocaoPage
```


