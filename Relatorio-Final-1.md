**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
15/10/2017 | 0.1      | Início da estrutura e Introdução | Harrison Pedro e Gustavo Lopes
15/10/2017 | 0.2      | Diagrama de Fishbone | Harrison Pedro
15/10/2017 | 0.3      | Objetivos | Guilherme Sant'Ana e Gustavo Lopes
15/10/2017 | 0.4 | Artefatos | Gustavo Lopes, Guilherme Sant'Ana, Harrison Pedro, Naiara Andrade
15/10/2017 | 0.5 | Questões de pesquisa | Gabriel Clímaco

# Sumário

1. [Introdução](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-1#1-introdu%C3%A7%C3%A3o)<br>
1.1. [Tema](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-1#11-tema)<br>
1.2. [Contexto](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-1#12-contexto)<br>
1.3. [Problema](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-1#13-problema)<br>
1.3.1. [Fishbone](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-1#131-fishbone)
2. [Objetivos](#2-objetivos)  
2.1 [Objetivos Gerais](#21-objetivos-gerais)  
2.2 [Objetivos Específicos](#22-objetivos-específicos)  
3. [Questões de Pesquisa]()
4. [Referencial Teórico]()
5. [Propostas de Solução]()
6. [Artefatos](https://github.com/fga-verival/2017-2Grupo4/wiki/Relatorio-Final-1#6-artefatos)
7. [Referências Bibliográficas]()

# 1. Introdução

## 1.1. Tema

<p align = "justify">O tema proposto é o de <b>Verificação de qualidade e comparação de testes de aceitação automatizados e beta aplicado a um software de e-commerce</b>.

## 1.2. Contexto

<p align = "justify">O objeto de estudo e análise trata-se de um projeto de software desenvolvido na disciplina de <i>Desenho de Software</i>, onde os estudantes devem construir um produto englobando as principais fases de construção de software, desde a escolha de um ciclo de vida, levantamento de requisitos até o desenvolvimento de testes e possível entrega para o cliente, visando a garantia de qualidade de código através da aplicação de boas práticas de desenvolvimento de software e padrões de projetos, que sao objetos de estudo da matéria. 
<p align = "justify">Portanto, escolhemos um projeto desenvolvido no período 2017/1, que envolve uma aplicação web para comércio de massas de tipos variados. A aplicação segue o padrão de grande parte dos sites de e-commerce que estão hospedados na internet, os quais contêm um fluxo bem parecido para realização de compras.

## 1.3. Problema

<p align = "justify">No desenvolvimento de um software em ambiente de Universidade e de graduação, os estudantes, em geral, trabalham mais orientados a funcionalidades e a entrega do produto à qualidade do software e completude do mesmo. Neste caso particular, em que o software que escolhemos foi desenvolvido em uma matéria que tem como requisito ter uma boa qualidade de código e uma arquitetura bem definida, muitas vezes esses projetos carecem de qualidade e foco no âmbito de interação do usuário com a aplicação. Tendo isso em vista, a problemática central é checar se testes de aceitação automatizados elaborados para o produto se diferem muito do comportamento humano que será avaliado através de testes de aceitação orientados a usuário  (User Acceptance Test), a fim de verificar confiabilidade dos mesmos. 

## 1.3.1. Fishbone

<img src="https://i.imgur.com/V5YuikE.png" width=1000>
<p align = "center"><b>Diagrama de Fishbone</b><br>

# 2. Objetivos
## 2.1 Objetivos Gerais
* <p align = "justify">Os objetivos gerais deste trabalho visam avaliar e comparar a eficiência de duas atividades voltadas para a realização de testes de aceitação em um produto de software do nicho e-commerce com o intuito de identificar os pontos chaves de cada atividade e concluir qual produz melhores resultados nesse contexto.</p>  
* <p align = "justify">Para a efetivação do objetivo proposto as técnicas a serem avaliadas são testes de aceitação automatizados e teste de aceitação orientados a usuário, de forma a analisar se os resultados do teste beta divergem muito dos cenários montados para os testes automatizados.</p>  

## 2.2 Objetivos Específicos
* <p align = "justify">Definir ferramenta para realização dos testes automatizados  
* <p align = "justify">Definir ambiente de realização do testes de aceitação orientados a usuário 
* <p align = "justify">Elaborar cenários a serem utilizados nos dois tipos de testes  
* <p align = "justify">Elaborar um checklist para comparação dos cenários criados pelos desenvolvedores e pelos cenários executados pelos usuários.  
* <p align = "justify">Identificar quais cenários não foram identificados pelos desenvolvedores e, dessa forma, quais funcionalidades do software não foram corretamente testadas.   
* <p align = "justify">Avaliar se a técnica de teste de aceitação automatizados condiz com os cenários executados pelos usuários.

# 3. Questões de pesquisa

* <p align = "justify">Testes de aceitação orientadas a usuário apontam um número similar de falhas e defeitos em comparação com o número de falhas e defeitos apontados pelos testes de aceitação?</p>
* <p align = "justify"> Utilizar apenas uma das técnicas de teste(aceitação automatizada ou orientada a usuário) é suficiente para garantir a qualidade do software? </p>
* <p align = "justify">Qual das duas técnicas de teste tem um impacto maior sobre a qualidade final do produto de software?</p>

# 5. Proposta de Solução

<p align = "justify">Como o software já está construído, a solução proposta se baseia em adquirir os artefatos gerados a partir da execução de testes de aceitação utilizando uma ferramenta automatizada. Esta primeira etapa envolve a criação de casos de teste que simula um usuário real executando as funções implementadas pela equipe de desenvolvimento. </p>
<p align = "justify">Após a finalização desse passo, será realizado uma outra suíte de testes guiados pelo usuário. Nesta suíte de testes o usuário tentará passar por cenários parecidos com os testes de aceitação implementados na primeira etapa.</p>
<p align = "justify">Em seguida, com ambos os conjuntos de dados em mãos, será realizado uma análise dos dois conjuntos com a finalidade de descoberta de possíveis falhas dos testes implementados.</p>

# 6. Artefatos

<p align = "justify"> Os artefatos serão abordados em três partes, artefatos de ferramenta, artefatos para testes de aceitação orientados a usuário e artefato de comparação das duas técnicas. O primeiro envolve o uso de uma ferramenta que seja capaz de simular um usuário navegando pelo sistema de forma a analisar se os resultados apresentados na tela são compatíveis com os resultados esperados do cenário. O segundo envolve a interação de usuários finais reais com o software, a fim de realizar uma atividade proposta que seja baseado nos cenários montados anteriormente. O terceiro envolve a análise e relatório dos resultados coletados nas duas etapas anteriores de forma comparativa, apontando possíveis falhas nos cenários montados. </p>

## 6.1. Artefatos de ferramenta

<p align = "justify"> As ferramentas de testes automatizados de interface tem o objetivo de verificar se as etapas propostas de atividades no cenário levam aos resultados esperados para aquelas ações requisitadas. Esses cenários consistem de: </p>

* Descrição do cenário
* Atividades que compõem o cenário
* Resultados esperados para cada atividade

<p align = "justify"> Vários cenários podem ser criados, de forma a atender diversos comportamentos do usuário. Neste trabalho serão verificados cenários comuns em aplicações do ramo de e-commerce, de forma analisar quais cenários foram cumpridos ou não, e no caso negativo quais atividades falharam. </p>

## 6.2. Artefatos para testes de aceitação guiados por usuário
		
<p align = "justify"> Os testes de aceitação guiados por usuário servem para avaliar se o público-alvo da aplicação interage de forma esperada com um produto similar com o de produção através de tarefas propostas pelo avaliador. No caso, essas tarefas propostas seriam a execução dos cenários levantados nos testes automatizados, de forma que seja possível notar divergências no comportamento esperado e no executado pelo usuário.
 </p>
<p align = "justify"> Nesses testes o avaliador é responsável por gerar relatórios do comportamento do usuário para cumprir as atividades, aonde tais relatórios podem envolver: </p>

* O usuário conseguiu realizar a tarefa?
*  Número de passos para executar atividade
*  Desvio de atividades
*  Dificuldades de interação observadas

<p align = "justify">Também se utilizará de checklists com perguntas específicas para os cenários analisados.</p>
<p align = "justify"> Esse relatório será utilizado como base para elaboração do artefato seguinte. </p>

## 6.3. Artefatos da análise dos cenários envolvidos nos dois testes
		
<p align = "justify"> A análise dos artefatos levantados anteriormente de forma comparativa será efetuada e gerará um relatório no qual serão especificados: </p>

* Relatório dos cenários nos testes de aceitação
* Relatórios dos cenários nos testes de usabilidade aplicados
* Análise desses relatórios e apontamento de divergências nos cenários
* <p align = "justify"> Apontamento dos pontos problemáticos da aplicação a partir das divergências de comportamento do usuário em relação ao cenário esperado </p>

# 7. Referências Bibliográficas