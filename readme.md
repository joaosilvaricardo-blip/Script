# Sistema de Gestao de Hotelaria (SQL)

Este repositorio contem a resolucao da atividade pratica desenvolvida durante as aulas de Programacao de Banco de Dados, ministradas pelo Professor Lucas.

## Sobre a Atividade

O objetivo deste trabalho e aplicar os conceitos aprendidos em sala de aula utilizando a linguagem SQL em um cenario de gestao de hotelaria e hospedagens. O arquivo `hotelaria.sql` reune comandos de consulta (DQL) e manipulacao de estrutura (DDL).

## O que foi desenvolvido

Na primeira parte do script, foram criadas consultas para filtrar e organizar dados da tabela de enderecos, utilizando condicoes especificas de estado, bairro e numeracao, alem de ordenacoes e limites de exibicao.

Em seguida, foram aplicadas funcoes de agregacao como AVG e COUNT, junto com agrupamentos (GROUP BY) e calculos de datas (DATEDIFF), para obter metricas importantes como o ticket medio por cliente, a media de dias de estadia e o levantamento dos meses com maior e menor demanda de alugueis.

Tambem foi utilizado o recurso de INNER JOIN para cruzar informacoes entre proprietarios, hospedagens e enderecos, permitindo listar o ranking dos proprietarios com mais imoveis ativos e inativos.

Por fim, atendendo as solicitacoes propostas no exercicio, foram realizados comandos de alteracao de estrutura no banco de dados (ALTER TABLE) para adicionar a coluna de quantidade de hospedagens na tabela de proprietarios, renomear a tabela de alugueis para reservas e atualizar o nome da sua coluna identificadora.

## Como executar

Para testar o codigo, basta abrir o arquivo `hotelaria.sql` em um Sistema Gerenciador de Banco de Dados relacional, como o MySQL Workbench, garantindo que as tabelas originais do exercicio ja estejam criadas no banco selecionado, e executar os comandos.