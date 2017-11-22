**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
21/11/2017 | 0.1      | Tópico de processo | Gustavo Lopes e Guilherme Sant'Ana
21/11/2017 | 0.2      | Tópico de análise comparativa do processo | Harrison Pedro, Gustavo Lopes e Guilherme Sant'Ana
21/11/2017 | 0.3      | Tópico de Problema | Harrison Pedro
21/11/2017 | 0.4      | Tópico de Referências | Felipe Osório
21/11/2017 | 0.5      | Tópico de Objetivos | Felipe Osório
21/11/2017 | 0.6      | Adição de tabelas nos resultados | Felipe Osório

# Sumário

1. [Introdução](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-2#1-introdu%C3%A7%C3%A3o)
2. [Processo](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-2#2-introdu%C3%A7%C3%A3o)   
2.1. [Elaborar plano de testes](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-2#21-elaborar-plano-de-testes)   
2.2. [Realizar teste de aceitação automatizado](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-2#22-realizar-teste-de-aceitação-automatizado)   
2.3. [Realizar teste de aceitação orientado a usuário](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-2#23-realizar-teste-de-aceitação-orientado-a-usuário)   
2.4. [Realizar análise comparativa dos testes](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-2#24-realizar-análise-comparativa-dos-testes)
3. [Resultados](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-2#3-resultados)
4. [Conclusão](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-2#4-conclusão)
5. [Referências Bibliográficas](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-2#5-referências-bibliográficas)

# 1. Introdução

## 1.1. Problema

<p align = "justify">No desenvolvimento de um software em ambiente de Universidade e de graduação, os estudantes, em geral, trabalham mais orientados a funcionalidades e a entrega do produto à qualidade do software e completude do mesmo. Neste caso particular, em que o software que escolhemos foi desenvolvido em uma matéria que tem como requisito ter uma boa qualidade de código e uma arquitetura bem definida, muitas vezes esses projetos carecem de qualidade e foco no âmbito de interação do usuário com a aplicação. Tendo isso em vista, a problemática central é checar se testes de aceitação automatizados elaborados para o produto se diferem muito do comportamento humano que será avaliado através de testes de aceitação orientados a usuário (User Acceptance Test), a fim de verificar confiabilidade dos mesmos.

## 1.2. Objetivos

<p align = "justify"> O objetivo desse relatório é comparar os testes de aceitação automatizados e testes de aceitação orientados a usuário seguindo o processo que irá ser detalhado mais à frente. Esse documento também irá ter registrado os resultados obtidos após essa comparação de modo que facilite a visualização dos dados. <p>

# 2. Processo

![Processo](https://github.com/SiGI-Op/imagens/blob/master/Processo.png)
 
<p align = "justify"> O processo acima descreve como o processo foi realizado de forma que são detalhadas suas atividades e micro-processos, e os respectivos artefatos de saída. Os próximos tópicos têm o objetivo de detalhar cada etapa do mesmo. </p>

## 2.1. Elaborar plano de testes

<p align = "justify"> Essa atividade consistiu na elaboração do plano de testes que foi utilizado como base para elaboração dos testes de aceitação automatizados e forneceu os cenários propostos para execução por parte do usuário na etapa de realização dos testes de aceitação orientados a usuário. </p>  

Este plano está detalhado [aqui](https://github.com/fga-verival/2017-2Grupo4/wiki/Plano-de-testes).

## 2.2. Realizar teste de aceitação automatizado

![Processo1](https://i.imgur.com/XhFIaaU.png)

### 2.2.1. Escolher ferramenta

<p align = "justify"> Essa etapa consiste na escolha da ferramenta a ser utilizada para realização dos testes de aceitação automatizados. Alguns critérios para escolha da ferramenta foram a linguagem utilizada e experiência dos integrantes do grupo com as mesmas, ao levar em conta tais aspectos foi escolhida a ferramenta Cucumber que é um pacote para o framework Ruby on Rails no qual foi desenvolvido o software. </p>

### 2.2.2. Escrever cenários na linguagem da ferramenta

<p align = "justify"> Essa etapa consiste na transição dos cenários presentes no plano de teste para a linguagem da ferramenta adotada, de forma a gerar os arquivos necessários para execução dos testes automatizados. </p>

### 2.2.2. Executar testes

<p align = "justify"> Essa etapa consiste em rodar os testes utilizando a ferramenta adotada de forma que um relatório seja gerado em relação aos cenários elaborados aplicados à aplicação utilizada para realização da pesquisa. </p>


## 2.3. Realizar teste de aceitação orientado a usuário

![Processo2](https://i.imgur.com/QlTjsGU.png)

### 2.3.1. Definir perfil do usuário

<p align = "justify">  Essa etapa consiste em estabelecer os tipos de usuário que utilizarão o software após o lançamento. Estes perfis nos auxiliaram a selecionar os usuário corretos para realização dos testes de aceitação orientados a usuário no produto escolhido. Para o trabalho analisado foi necessário encontrar usuários que realizam compras online, não sendo importante a frequência em que ocorrem tais compras. </p>

### 2.3.2. Preparar ambiente

<p align = "justify"> A etapa de preparação do ambiente consiste em organizar os insumos necessários para realização de tais testes, como: equipe responsável por conduzir o teste junto ao usuário, equipamentos necessários, atividades que devem ser executadas, tempo de execução do teste e de cada atividade. </p>

### 2.3.3. Recrutar usuário

<p align = "justify"> Esta etapa refere-se ao processo de escolha dos usuários que iriam executar os testes baseados no perfil estabelecido nas etapas anteriores. </p>

### 2.3.4. Realizar Testes

<p align = "justify">  Esta etapa consiste em apresentar ao usuário o sistema desenvolvido e atribuir tarefas para que este as execute. Durante esse processo os membros da equipe responsáveis por guiar a execução dos testes devem tomar notas sobre as dificuldades enfrentadas pelos usuários durante cada atividade. Os membros da equipe devem ser divididos em papéis onde cada um deve ser responsável por analisar um aspecto diferente da execução dos testes, como expressões do usuário, se o usuário seguiu o melhor caminho e caso ele não tenha completado a atividade em qual ponto o usuário desviou o caminho. </p>
<p align = "justify">  Ao final da atividade é gerado o relatório de teste de aceitação executado pelo usuário. </p>


## 2.4. Realizar análise comparativa dos testes
<p align = "justify">  Essa etapa consiste na análise dos resultados obtidos através da realização dos testes automatizados e testes orientado ao usuário.</p>
<p align = "justify">    A partir dos relatórios dos cenários executados dos testes automatizados, e dos passos realizados pelos testes orientados ao usuário, será confeccionado um outro relatório de cunho comparativo, onde a equipe será responsável por identificar as discrepâncias e registrar de forma que seja possível analisar e apontar tais diferenças e suas possíveis justificativas de ocorrência. </p>

# 3. Resultados

<p align="justify">Foram elaborados três propostas de cenários para execução dos testes de aceitação de ambas formas, onde envolviam funcionalidades simples de um software de vendas, estes foram:

* Criar uma conta
* Adicionar produto ao carrinho
* Administrador visualizar produtos pendentes

Esses casos de testes estão descritos no [plano de testes](https://github.com/fga-verival/2017-2Grupo4/wiki/Plano-de-testes).

Após a elaboração do plano de testes e execução das outras etapas foram gerados os [cenários automatizados](https://github.com/fga-verival/2017-2Grupo4/wiki/Cen%C3%A1rios-de-testes-automatizados) e [relatório de testes de usuário](https://github.com/fga-verival/2017-2Grupo4/wiki/Relat%C3%B3rio-de-Testes-de-aceita%C3%A7%C3%A3o-orientados-a-usu%C3%A1rio), abaixo está descrito o estudo comparativo para cada cenário.

## 3.1. Resultados para cenário "Cadastrar uma conta"

| Automatizado        | Orientado a usuário           |
| ------------- | ------------- |
| <ul><li>Given I am on the root page</li><li>When I press "Entrar"</li><li>And I press "Cadastrar"</li><li>And I will be redirect to Cadastro page</li><li>And I fill in Nome with teste</li><li>And I fill in E-mail with teste@teste.com</li><li>And I fill in Senha with testeteste</li><li>And I fill in "Confirme sua senha" with testeteste</li><li>When I press "Criar Conta"</li><li>Then I should see "Minha Conta"</li></ul>| <ul><li>Usuário clicou em entrar</li><li>Usuário clicou em cadastrar</li><li>Usuário preencheu seus dados</li><li>Usuário confirmou cadastro</li></ul> |

<p align="justify">Por se tratar de um passo comum nas aplicações atuais e devido ao software apresentar de forma clara e objetiva os campos a serem preenchidos, esse teste dentre os usuários testados foi o que mais coincidiu com o cenário elaborado para o teste automatizado.

## 3.2. Resultados para cenário "Adicionar um produto ao carrinho"

| Automatizado        | Orientado a usuário           |
| ------------- | ------------- |
| <ul><li>Given I am on the root page</li><li>When I press "Culinária"</li><li>And I press "Italiana"</li><li>And I press "Adicionar ao carrinho"</li><li>And I press "Itens no carrinho"</li><li>Then I should see "Preço Total:"</li></ul>| <ul><li>Usuário clicou em “Culinária”</li><li>Usuário clicou em “Italiana”</li><li>Usuário adicionou um produto ao carrinho</li><li>Usuário clicou de novo em “Adicionar ao carrinho”</li><li>Usuário percebeu que nada acontecia e clicou em “Itens no Carrinho”</li><li>Usuário viu os itens no carrinho</li><li>Usuário viu o preço total da compra</li></ul> |

<p align="justify">Durante a execução do teste com o usuário notou-se a falta de feedback relacionado à adição de novos produtos ao carrinho, pois só é demonstrado que novos produtos foram adicionados após atualizar a página, de forma que os usuários ficavam sem entender o que estava acontecendo com o software.

## 3.3. Resultados para cenário "Administrador verificar pedidos pendentes"

| Automatizado        | Orientado a usuário           |
| ------------- | ------------- |
| <ul><li>Given I am on the root page</li><li>And I press Entrar</li><li>And I press Log in link</li><li>And I will be redirect to Log in page</li><li>And I fill in E-mail admin@admin.com</li><li>And I fill in Senha 123456</li><li>And I press Entrar</li><li>Then I should see “Minha Conta”</li><li>When I press admin</li><li>And I press “Pedidos Pendentes” link</li><li>Then I should see “Atualizar”</li></ul>| <ul><li>Usuário clica em entrar</li><li>Usuário clica em login</li><li>Usuário digita seus dados e entro</li><li>Usuário clica em carrinho, mas não acha o que ele quer</li><li>Usuário clica em culinária mas não vê o que ele quer</li><li>Usuário clica em admin e vê produtos pendentes</li><li>Usuário então clica em produtos pendentes</li></ul> |

<p align="justify"> Esse cenário apresentou grandes dificuldades em relação ao teste de aceitação orientado ao usuário, pois os usuários que foram testados não conseguiram identificar onde os itens necessários para cumprir o objetivo estavam posicionados na tela, o que fez com que os mesmos não realizassem o caminho ideal ou demorassem para encontrar o mesmo.

# 4. Conclusão

<p align="justify"> Após a realização de todo o processo, foi possível responder as questões de pesquisas levantadas no relatório 1, essas respostas estão descritas abaixo. </p>

* __Testes de aceitação orientadas a usuário apontam um número similar de falhas e defeitos em comparação com o número de falhas e defeitos apontados pelos testes de aceitação__? 

<p align="justify"> Não. Foi possível observar após a comparação de ambos os testes que os testes automatizados, em sua maioria, não foram capazes de prever os erros encontrados pelos usuários. </p>

* __Utilizar apenas uma das técnicas de teste(aceitação automatizada ou orientada a usuário) é suficiente para garantir a qualidade do software__? 

<p align="justify"> Não. Como dito anteriormente, em vários casos os testes de aceitação guiados pelo usuário foram capazes de apontar erros, que por sua vez apontaram melhorias para os testes automatizados. Tendo isso em mãos, é possível ver que a utilização de ambas as técnicas contribuem para uma validação mais completa do software.</p>

* __Qual das duas técnicas de teste tem um impacto maior sobre a qualidade final do produto de software__? 

<p align="justify"> De acordo com os dados mostrados acima é possível inferir que os testes de aceitação executados pelos usuários possuem uma eficiência muito maior na qualidade do produto do que os teste automatizados, tendo em vista que, os testes criados pelos desenvolvedores não levam em consideração fatores como, qualidade de interação e design da interface, fatores que se mostraram de muita importância na execução das atividades. </p>


# 5. Referências Bibliográficas

* <p align = "justify"> BERNARDO, P. C., KON, F. A importância dos Testes Automatizados. 2008. Engenharia de Software Magazine.

* <p align = "justify"> HUMBLE, J., FARLEY, D. Continuous Delivery - Reliable Software Releases through Build, Test and Deployment Automation. Pearson Education, 2011.

* <p align = "justify"> PRESSMAN, R. S. Engenharia de Software. São Paulo: Makron Books, 1995. 

* <p align = "justify"> SOMMERVILLE, I. Engenharia de Software. 2003. 

* [Conceito: Teste de aceitação](http://www.funpar.ufpr.br:8080/rup/process/workflow/test/co_accte.htm), Acessado dia 15 de Outubro de 2016
