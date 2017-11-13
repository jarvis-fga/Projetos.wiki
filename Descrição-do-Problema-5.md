# Sobre o problema

## Descrição
O problema consiste em avaliar algumas decisões judiciais da suprema corte americana. O projeto proposto trata-se da construção de um modelo para prever o comportamento de votação do Supremo Tribunal dos Estados Unidos. O projeto já está implementado e se encontra no link: [Análise da Base de Dados dos Estados Unidos da America](https://github.com/mjbommar/scotus-predict)

## Mas o que faz o Supremo Tribunal?
<p align="justify">&emsp;&emsp;O supremo tribunal dos Estados Unidos é composto atualmente por 9 juízes sendo um deles o chefe de justiça , o qual tem cargo vitalício e também é nomeado pelo Presidente dos Estados Unidos. A Corte suprema é acionada quando um advogado apresenta um questionamento sobre a constitucionalidade de uma decisão vinda de um tribunal inferior. Quando a corte decide, um dos juízes do chamado bloco majoritário redige o texto da decisão, enquanto os juízes do bloco minoritário podem publicar uma chamada opinião de dissenso, que é a publicação de um texto abordando a desistência do acordo pré estabelecido antes que o caso se encerre. O tribunal também pode decidir anular a decisão tomada por uma jurisdição inferior e pedir uma nova análise de um caso específico e ainda examinar pedidos de urgência, como ocorre em casos de execução da pena capital. Dentre os assuntos cruciais que estiveram em jogo durante o governo de Barack Obama, estão o matrimônio homossexual, o reassentamento de refugiados e uma petição para endurecer a condição de imigrantes em situação irregular.</p>

## Implementação
O projeto é escrito em python (usando o jupyternotebook) e atualmente possui um resultado usando Random Florest que é de um total de 69,7% de acertos nas decisões do Tribunal e de 70,9% de acertos nas decisões individuais dos Juízes. Os dados analisados consistem em 7700 casos com mais de 68700 votos em todos eles.

Os dados são de épocas bem distintas já que são 60 anos de dados da suprema corte (anos de 1953-2013).
O arquivo de dados usado no projeto é o "data/input/SCDB_2015_01_justiceCentered_Citation.csv"

## Artigo de Daniel Martin Katz


