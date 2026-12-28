---
draft: 'true'

---
# Produzindo um arcHYDRO como saída com QGIS
Trabalho para uma empresa de planejamento urbano na China. Frequentemente é difícil projetar uma proteção ambiental adequada porque as fontes comuns de dados podem ser segredo de Estado ou podem nem existir. Frequentemente, somos solicitados a fazer projetos sem dados de levantamento adequados. Além disso, geralmente não há tempo suficiente para um estudo adequado. Minha formação é em Planejamento Urbano com especialização secundária em Ciência Ambiental.

![](./images/china_hydro1.jpg){.align-center width="600px"}

A tarefa era planejar um parque de conservação no lado chinês do rio Ili, que fornece 80% da água para o Lago Balkhash. Aplicação de SIG FOSS + repositórios de dados SIG FOSS + educação em SIG FOSS foram cruciais para reconstruir e modelar os processos hidrológicos e ecológicos necessários para um planejamento de conservação autêntico. Como um não cientista sem treinamento ou experiência prévia, eu não teria conseguido sem todos os três. Minha empresa não pagou nem pagaria para comprar software de SIG para executar o padrão da indústria arcHYDRO.

![](./images/china_hydro2.jpg){.align-center}
## História
Com algumas tentativas e erros, consegui produzir uma saída semelhante ao arcHYDRO a partir do QGIS. Começando com um MDE Hydrosheds do USGS que foi convertido em um Spline Regularizado com Tensão usando as funções do GRASS dentro do QGIS e treinamento de Helena Mitsova. A superfície RST foi analisada para encontrar as bacias e caminhos de fluxo, e as topologias vetoriais resultantes foram limpas no QGIS para gerar a rede hidrológica e também para construir as tabelas de atributos.

![](./images/china_hydro3.jpg){.align-left height="220px"}

Esta rede foi classificada pela extensão r.stream no GRASS para construir a ordenação de córregos de Horton e Hack. Em seguida, uma grade de superfície de distância até o exutório foi gerada e analisada por estatísticas zonais para encontrar o ponto mais distante. Em seguida, o r.drain no GRASS foi usado para rastrear uma linha de tempo de concentração. Finalmente, o v.net no GRASS foi usado para construir uma rede de pontos de despejo, caminhos de fluxo, caminhos de tempo de concentração e HMDP para cada bacia hidrográfica. Nesse fluxo de trabalho, a ferramenta do QGIS atributo por localização foi inestimável.

![](./images/china_hydro4.jpg){.align-left height="220px"}

Depois que a rede hidrológica básica foi concluída, usei o banco de dados de solos da FAO da ONU com junções de tabelas para classificar os solos. Em seguida, usando funções de consulta no QGIS, os solos da FAO foram convertidos para solos do USDA. Uma grade USGS ETM7+ baixada anteriormente foi classificada com o i.cluser e o r.maxlik no GRASS em uma grade NLCD. Usando tabelas de reclassificação, converti a cobertura da terra em uma grade de valor n de Manning para escoamento superficial. Finalmente, escrevi uma tabela de consulta no r.mapcalc e mesclei as grades de solo e cobertura da terra em números de curva do NRCS TR-55 seguindo a metodologia do arcHYDRO.

![](./images/china_hydro5.jpg){.align-left height="220px"}

Para criar as grades de chuva, realizei uma análise estatística sobre tabelas RDGH para encontrar profundidades de chuva para desenhos de retorno de tempestades de 1,2,5,10,50,100 anos. Então eu baixei amostra grátis de PRISM grid para a China e assumindo uma relação linear, convertido valores médios de células para valores máximos de células, a fim de construir redes de intensidade máxima de precipitação.
## Conclusão
Comecei a usar o QGIS por desespero devido à falta do arcMAP, mas agora nunca mais quero voltar atrás. O investimento de tempo em FOSS vale a pena porque você pode levá-lo para qualquer trabalho. A combinação de GRASS, QGIS e PostGIS oferece todas as funcionalidades de sistemas SIG caros. Os recursos de aprendizagem online fornecidos foram tão valiosos quanto o próprio software. Consegui aprender o QGIS rápido o suficiente para produzir um ótimo projeto em um ambiente industrial do mundo real acelerado.
## Autor
![Robert Ward](./images/china_hydro6.jpg){.align-left height="220px"}

Robert Ward é um projetista urbano e analista de SIG na Parsons Brinkerhoff, trabalhando na interseção entre alta tecnologia e alta arte. Ele lecionou na Universidade de Tongji e na Autodesk University. Ele está interessado em modelagem hidrológica e hidráulica baseada em SIG, modelagem de ecologia da paisagem, avaliação de ecossistemas, modelagem de transporte e visualização de design baseada em SIG.
