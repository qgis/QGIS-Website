---
HasBanner: false
archived: true
date: 2017-12-31
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/usa_polczynski_table1.png
title: Gazetteer histórico da Crimeia
type: case-study

---
{{<content-start >}}
# Gazetteer histórico da Crimeia
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31 de dezembro de 2017</span>
</p>

Todos os dias, os ottomanistas ao redor do mundo geram materiais valiosos como componentes de sua pesquisa acadêmica, mas esses materiais podem não estar prontamente disponíveis para acadêmicos com interesses semelhantes. O objetivo do OpenOttoman (Amy Singer, OpenOttoman: A Collaborative Platform for Digital Scholarship, https://networks.hnet.org/node/11419/discussions/166360/openottoman-collaborative-platform-digital-scholarship, 2017) é estimular a geração de tais materiais e fornecer acesso aberto e conveniente a esses materiais. O Portal OpenOttoman (http://www.openottoman.org) (OOP) é um veículo para acessar esses materiais. Os materiais disponibilizados através do OOP incluem bancos de dados, com um excelente exemplo sendo gazetteers de lugares do mundo otomano. Aqui, descrevemos o Gazetteer Histórico da Crimeia (HGC), um gazetteer protótipo do OOP que inclui lugares habitados, distritos e províncias da Crimeia existentes no final do Canato da Crimeia.

A fonte primária de dados para os bancos de dados do HGC é o dicionário de lugares pré-russos na Crimeia de Jankowski (Henryk Jankowski, Historical-Etymological Dictionary of Pre-Russian Habitation Names of the Crimea, Brill, Leiden, 2006). Esta fonte contém um mapa mostrando as localizações de 137 lugares habitados, dos quais 99 foram associados a lugares existentes contidos no banco de dados GeoNames. Estas são as entradas de lugares habitados no HGC, com latitude e longitude para essas entradas sendo tiradas do banco de dados GeoNames.

O mapa de Jankowski também mostra limites para seis províncias e 43 distritos. As localizações do HGC para esses recursos são centroides de região aproximados usando limites mostrados no mapa de Jankowski. O HGC contém entradas para 14 dos 16 rios mostrados no mapa de Jankowski mais 61 rios adicionais incluídos para ajudar na localização de lugares habitados e limites de distritos e províncias.

Dados de elevação do terreno (dados da Shuttle Radar Topography Mission (SRTM), disponíveis em <https://lta.cr.usgs.gov/SRTM1Arc>) foram incorporados a um mapa base da região coberta pelo mapa de Jankowski. Os limites de distritos e províncias foram aproximados usando o mapa de Jankowski mais feições de terreno, como rios, linhas de crista e vales onde os limites no mapa de Jankowski eram difíceis de rastrear. As localizações do gazetteer para rios são a latitude e a longitude da foz do rio extraídas do banco de dados GeoNames. Conforme a Tabela 1, o HGC inclui três conjuntos separados de bancos de dados que podem ser acessados em <http://epublications.marquette.edu/ottoman_crimea/>. Este website também fornece acesso a um projeto chamado HGC-QGIS-Project.qgs. Abrir o projeto no QGIS produz o resultado mostrado na Figura 1. Para os bancos de dados de rios em KML e arquivo shape, os rios foram rastreados no QGIS usando o mapa físico do Google Maps.

<figure>
<img src="../images/usa_polczynski_table1.png" class="align-right" alt="usa_polczynski_table1.png" />
<figcaption>Tabela 1: Bancos de dados de gazetteer</figcaption>
</figure>

Abrir o projeto no QGIS produz o resultado mostrado na Figura 1. Para os bancos de dados de rios em KML e arquivo shape, os rios foram rastreados no QGIS usando o mapa físico do Google Maps.

<figure>
<img src="../images/usa_polczynski_figure1.png" class="align-right" alt="usa_polczynski_figure1.png" />
<figcaption>Figura 1: HGC-QGIS-Project.qgs aberto no QGIS.</figcaption>
</figure>

A Tabela 2 mostra os campos do banco de dados HGC. Observe a maneira como um ID único é atribuído a cada lugar no banco de dados. Uma vez que cada lugar de Jankowski está associado a um lugar no banco de dados GeoNames, e uma vez que cada lugar no banco de dados GeoNames tem um ID único fornecido como uma URL, a URL do GeoNames para o lugar serve como um identificador único para o lugar do HGC.

<figure>
<img src="../images/usa_polczynski_table2.png" class="align-right" alt="usa_polczynski_table2.png" />
<figcaption>Tabela 2: Campos do banco de dados HGC.</figcaption>
</figure>

Observe que o ID pode ser aberto em um navegador da web, exibindo automaticamente um mapa GeoNames com o local populado em seu centro, conforme mostrado na Figura 2.

<figure>
<img src="../images/usa_polczynski_figure2.png" class="align-right" alt="usa_polczynski_figure2.png" />
<figcaption>Figura 2: Abrindo o ID da URL para Qarağy em um navegador da web.</figcaption>
</figure>

Conforme a Tabela 2, os campos para os bancos de dados de distrito, província e rio são os mesmos que os campos para lugares habitados, exceto que o campo Página é deixado em branco, uma vez que distritos, províncias e rios não aparecem como entradas no dicionário de Jankowski. A distritos, províncias e rios são atribuídos IDs de URL da mesma forma que são atribuídos para lugares habitados. Assim, na Tabela 2, o campo Parte de para o lugar habitado Qarağy é a URL do GeoNames para Tarɣan, o distrito em que este lugar está localizado. Os campos Código e Classe usam a nomenclatura empregada no banco de dados GeoNames. Conforme o exemplo, o código P aplica-se geralmente a lugares habitados, e a classe PPLH (subcódigo) aplica-se a lugares habitados históricos que não existem mais.

O campo Confiança reflete o nível de confiança dos dados capturados em uma entrada de banco de dados específica. Como todos os lugares habitados no HGC podem ser associados a lugares existentes no banco de dados GeoNames, é atribuído a eles um nível de confiança de 1. Aos rios também é atribuído um nível de confiança de 1, uma vez que foram rastreados diretamente do Google Maps.

Embora fornecesse um gazetteer útil, o propósito principal do HGC era servir como um ambiente de teste e caso de uso para como outros gazetteers do mundo otomano poderiam ser incorporados ao OOP. Com base na experiência adquirida através deste projeto, um novo projeto foi iniciado para geolocalizar aproximadamente 3.000 lugares habitados, rios, vaus de rios, corredeiras, ilhas, florestas, montanhas e vales encontrados em um conjunto de mapas do século XVII da Ucrânia produzidos por Guillaume Le Vasseur, sieur de Beauplan. Este projeto apoia diretamente a pesquisa de um dos investigadores principais sobre a fronteira da Comunidade Polaco-Lituana / Império Otomano. Mais geralmente, este trabalho responde à necessidade de gazetteers do mundo otomano conforme expresso pela iniciativa OpenOttoman (<http://openottoman.org>).
## Autores
Figura 3: Michael e Mark Polczynski

<figure>
<img src="../images/usa_polczynski_authors.jpg" class="align-left" alt="usa_polczynski_authors.jpg" />
<figcaption>Michael e Mark Polczynski</figcaption>
</figure>

Michael Polczynski (<Michael.Polczynski@georgetown.edu>) leciona na Universidade de Georgetown, onde seu trabalho se concentra na história otomana moderna inicial e da Europa Oriental/Central, história de fronteira, geografia histórica, diplomacia e história intelectual. Michael também estuda a história da Eurásia do final da Idade Média e os emigrados europeus do século XIX no Império Otomano, trabalhando extensivamente com SIG histórico e gerenciando várias comunidades acadêmicas online.

Mark Polczynski (<mark.polczynski@marquette.edu>) está aposentado da Faculdade de Engenharia da Universidade Marquette e atualmente fornece assistência técnica ao OpenOttoman (openottoman.org), uma colaboração digital transnacional em desenvolvimento para bolsas de estudo e história pública focada no mundo otomano.

{{<content-end >}}
