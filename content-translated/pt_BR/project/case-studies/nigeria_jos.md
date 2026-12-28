---
HasBanner: false
archived: true
date: 2011-12-31
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/nigeria_jos1.jpg
title: Mapeamento com o QGIS do habitat e avifauna da Reserva Florestal de Amurum
  na Nigéria
type: case-study

---
{{<content-start >}}
# Mapeamento com o QGIS do habitat e avifauna da Reserva Florestal de Amurum na Nigéria
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>31 de dezembro de 2011</span>
</p>

A reserva florestal Amurum está localizada perto da cidade de Jos, estado de Plateau, Nigéria. Foi estabelecido conjuntamente com a iniciação do A.P Instituto de Investigação Ornitológica Leventis (APIIOL) com o propósito da conservação natural, educação e investigação. APIIOL está sediada no Departamento de Zoologia da Universidade de Jos. Anualmente um grupo de cerca de oito alunos altamente motivados de toda a Nigéria obtêm formação em biologia de conservação, estatística (com R) e a partir de 2011 também nos SIG. Durante duas semanas em dezembro de 2011 foram estudados os conceitos básicos dos SIG e aplicados com recurso ao QGIS para diversos fins de conservação. Neste artigo vamos descrever a maneira pela qual usamos QGIS para mapear os habitats e seus objectivos na reserva Amurum e como os mapas básicos de habitat foram usados para obter extractos com a finalidade de determinar de forma eficiente a distribuição espacial da avifauna, incluindo a biodiversidade.

<figure>
<img src="../images/nigeria_jos1.jpg" class="align-right" alt="nigeria_jos1.jpg" />
<figcaption>Grupo de Treinamento</figcaption>
</figure>

## Mapeamento da elevação, sombreamento, declive e habitats
1) Mapeamento de elevação e validação em campo: Baixamos (gratuitamente) dados de elevação originados da missão SRTM (Shuttle Radar Topographic Mission) da NASA para a área em que Amurum está localizada. (Informações sobre o conjunto de dados globais de elevação podem ser encontradas aqui: <http://www.cgiar-csi.org/data/elevation/item/45-srtm-90m-digital-elevation-database-v41>).
2) As Ferramentas Gdal foram usadas para juntar os conjunto de dados originais e cortar uma área menor contendo a reserva para que os conjuntos de dados raster ficassem relativamente pequenos. Com o GPS recolhemos elevações em várias localizações da reserva.
3) No geral, as elevações do conjunto de dados SRTM corresponderam bem às elevações recolhidas pelo gps. Os Modelos de terreno no GdalTools foram utilizados para calcular o ensombramento e declives para a área. Essas variáveis ​​são importantes do ponto de vista ecológico, porque eles estão fortemente associados com o tipo de habitat.

<figure>
<img src="../images/nigeria_jos2.jpg" class="align-right" alt="nigeria_jos2.jpg" />
<figcaption>Captura de tela do QGIS</figcaption>
</figure>

4) Uma vez que a intenção será desenvolver um mapa de boa aparência, nós interpolámos o mapa de elevação original (cortado) para obter um mapa de alta resolução. Nós usamos a ferramenta warp no GdalTools. Pela ferramenta de contorno obtivémos linhas de contorno suaves.
5) As coordenadas do limite da reserva foram obtidos a pé ao longo dos limites da reserva, com um GPS. Os pontos de passagem e trilhos armazenadas no GPS foram facilmente importados usando as ferramentas de GPS. Os pontos de passagem e trilhos importados foram usados para construir uma shapefile do tipo polígono. Os trilhos dentro da reserva foram mapeados numa forma semelhante.
6) Fomos capazes de construir com rapidez e precisão um mapa habitat de Amurum usando uma imagem de satélite do Google que temos na área de trabalho com o módulo OpenLayers. A reserva tem três tipos de habitat distintos: savana, floresta de galeria e afloramento rochoso. Com base na imagem de satélite foi utilizado o editor para desenhar polígonos que delimitam os três habitats. Definiu-se as opções de atracção correctamente que permitiu a construção dos polígonos sem sobreposição.

## Mapeamento da distribuição dos pássaros e a sua diversidade
Os mapas de habitats foram usados para gerar localizações aleatórias. A área de vários tipos de habitats foram usados para gerar um número de localizações proporcionais à superfície para cada tipo de habitat (estratificação).

<figure>
<img src="../images/nigeria_jos3.jpg" class="align-right" alt="nigeria_jos3.jpg" />
<figcaption>Grupo de Treinamento</figcaption>
</figure>

Os pontos aleatórios no fTools foram usados para esse propósito. Todos os locais foram visitados durante duas manhãs por quatro grupos de estudantes (2 por grupo), totalizando 38 locais aleatórios dispersos por toda a reserva. Os dados de observação foram inseridos em uma planilha e analisados usando o R. Além disso, o índice de diversidade de Shannon-Wiener foi calculado usando o R. Após mesclar o arquivo de localização com os dados de observação resultantes, ele foi exportado como um arquivo CSV, que foi carregado no QGIS usando a ferramenta "Adicionar camada de texto delimitado". Com base nas camadas mencionadas acima, um mapa foi construído apresentando algumas das características de paisagem mais importantes e a diversidade de aves da reserva Amurum.
## Conclusão
No geral, o curso foi um enorme sucesso. Nós — um grupo de estudantes sem experiência prévia em SIG — gostamos muito de trabalhar com o QGIS. Em apenas duas semanas, conseguimos desenvolver um mapa extremamente útil da reserva. Entre outras coisas, as extensões dos vários habitats foram determinadas, o que permite a estratificação e, portanto, melhores estimativas de abundâncias de vários tipos de organismos. Basicamente, agora somos capazes de fazer melhores pesquisas ecológicas usando o QGIS como uma plataforma de código aberto.

<figure>
<img src="../images/nigeria_jos4.png" class="align-right" alt="nigeria_jos4.png" />
<figcaption>Mapa QGIS: Diversidade da Reserva Florestal de Amurum</figcaption>
</figure>

## Autores
Abengowe Elmond Chiadikaobi, Adeyanju Temidayo Esther, Akiemen Nerioya, Albert Malangale Tauje, Azi Abok Joel, Echude Daniel, Eelke Folmer, Nwaogu Chima Josiah, Onoja Joseph Daniel, Yadok Biplang Godwill

{{<content-end >}}
