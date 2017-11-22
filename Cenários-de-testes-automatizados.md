**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
20/11/2017 | 0.1      | Adicionando cenários | Gabriel Clímaco e Harrison Pedro

# Sumário

1. [Introdução](https://github.com/fga-verival/2017-2Grupo4/wiki/Cen%C3%A1rios-de-testes-automatizados#1-introdu%C3%A7%C3%A3o)
2. [Cenários](https://github.com/fga-verival/2017-2Grupo4/wiki/Cen%C3%A1rios-de-testes-automatizados/#2-cen%C3%A1rios)

# 1. Introdução
<p align="justify"> Esse documento abrange todos os cenários criados pela equipe de desenvolvimento que serão utilizados como insumos para a realização da comparação entre Testes Automatizados e Testes Orientados a Usuário. Foi utilizado a ferramenta Cucumber para o auxílio na montagem dos cenários.

# 2. Cenários

## 2.1. Cenário 01: Cadastro de Usuário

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

```

## 2.2. Cenário 02: Adição de item ao carrinho

```rb
Feature: User wants to add an item on cart

Scenario: User adds an italian food
	Given I am on the root page
	When I press "Culinária"
	And I press "Italiana"
	And I press "Adicionar ao carrinho"
	And I press "Itens no carrinho"
	Then I should see "Preço Total:"
```

## 2.3. Cenario 03: Visualização de pedidos pendentes

```rb
Feature: Admin wants to see pending requests

Scenario: Admin checks pending requests
	Given I am on the root page
	And I press Entrar
	And I press Log in link
	And I will be redirect to Log in page
	And I fill in E-mail admin@admin.com
	And I fill in Senha 123456
	And I press Entrar
	Then I should see “Minha Conta”
	When I press admin
	And I press “Pedidos Pendentes” link
	Then I should see “Atualizar”
```