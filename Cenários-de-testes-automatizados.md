**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
20/11/2017 | 0.1      | Adicionando cenários | Gabriel Clímaco e Harrison Pedro

```rb
Feature: User wants to create an account

Scenario: User successfully creates an account
	Given I am on the root page
	When I press "Entrar"
	And I press "Cadastrar"
	And I will be redirect to Cadastro page
	And I fill in Nome with teste
	And I fill in E-mail with teste@teste.com
	And I fill in Senha with testeteste
	And I fill in "Confirme sua senha" with testeteste
	When I press "Criar Conta"
	Then I should see "Minha Conta"


Feature: User wants to add an item on cart

Scenario: User adds an italian food
	Given I am on the root page
	When I press "Culinária"
	And I press "Italiana"
	And I press "Adicionar ao carrinho"
	And I press "Itens no carrinho"
	Then I should see "Preço Total:"
```