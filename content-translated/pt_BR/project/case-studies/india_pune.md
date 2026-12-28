---
HasBanner: false
archived: true
date: 2014-05-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/india_pune1.png
title: O uso da consola python para preparar um mapa offline a partir de um WMS (transferência
  de mosaicos)
type: case-study

---
{{<content-start >}}
# O uso da consola python para preparar um mapa offline a partir de um WMS (transferência de mosaicos)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de maio de 2014</span>
</p>

Este estudo explica como preparar mapas off-line a partir de WMS / WFS ou qualquer mapa carregado na vista do mapa do QGIS  baixando os tiles com a ajuda de um script no console de python. O script também gera um mosaico de todas as peças para posterior utilização.

Acessar mapas raster / vetor através do serviço de mapeamento Web service (WMS) é muito comum e eficiente. Ele tem várias vantagens, tais como segurança, estilos centralizados e flexíveis mapa. Um exemplo são os mapas do Google, Yahoo, Bing, MODIS, Landsat, mapas publicados pela NASA, NRSC (Índia). A desvantagem / limitação de WMS é que funciona via internet ou intranet. Pode não ser possível obter conexão com a internet sempre, especialmente no campo durante o levantamento. Também WMS funciona lento, em comparação com qualquer formato de imagem off-line, como GeoTiff, jpg, img etc.
## Utilização do QGIS
O QGIS fornece uma ferramenta para conectar/acessar qualquer serviço WMS. A conexão WMS é baseada em uma URL simples e, uma vez estabelecida a conexão, o mapa pode ser visto na vista de mapa do QGIS. Se salvarmos o mapa da extensão visível da vista de mapa do QGIS como jpg (Arquivo \> Salvar como imagem), ele cria um arquivo de mundo (world file) que possui as informações de coordenadas geográficas da região específica, p.ex., sample.jpg é o mapa e sample.jpgw contém as coordenadas. Isso significa que a imagem baixada está georreferenciada. Podemos baixar tiles em formato de grade manualmente e usá-los posteriormente offline. O download manual é possível se a área for muito pequena ou se imagens de baixa resolução forem suficientes.

<figure>
<img src="../images/india_pune1.png" class="align-left" alt="india_pune1.png" />
<figcaption>QGIS com tiles WMS</figcaption>
</figure>

## Terminal Python
Um pequeno script foi escrito no console Python com ajuda disponível no site oficial do QGIS no PyQGIS Developer Cookbook. O script consiste basicamente em 4 componentes, conforme a seguir,
1. Coordenadas X,Y (canto superior esquerdo e canto inferior direito) do primeiro mosaico
2. Tamanho do mosaico a ser transferido (ex.: 0.001 X 0.001 graus)
3. Número de mosaicos a transferir (cálculo baseado na extensão total do mapa e no tamanho do mosaico)
4. Caminho de saída para armazenar os ficheiros/mosaicos de saída

O script funciona em dois loops simples: o primeiro define a extensão do mapa na vista do mapa do QGIS e executa as linhas/colunas. Uma vez definida a extensão do mapa, o mapa é carregado no QGIS. Um atraso de 3 segundos (dependendo da conexão com a internet) foi introduzido antes de salvar o mapa como jpg no diretório definido pelo usuário. Uma vez que o script é executado, todos os tiles criados no diretório podem ser carregados diretamente no QGIS ou um único mosaico é preparado em Raster \> Diversos \> Mesclar ou Construir raster virtual (Catálogo). Ambas as ferramentas geram um mosaico, mas a diferença básica é que a opção Mesclar cria uma imagem independente dos tiles, enquanto o raster virtual gera um link em todos os tiles individuais (os tiles são necessários).

<figure>
<img src="../images/india_pune2.png" class="align-left" alt="india_pune2.png" />
<figcaption>Script Python e diretório onde os tiles são armazenados</figcaption>
</figure>

O método tem uma limitação, quando altera o mapa no servidor acabará por se refletir offline (mapa transferido). Neste caso o usuário tem de repetir o processo e gerar um novo mapa offline. A segunda limitação é a que o mapa criado será um formato de imagem; não pode ser usado para mapas temáticos ou classificação de imagens. Com alguns esforços extra alguns mapas de uso do solo podem ser convertidos em vector sem perda de dados.
## Âmbito
O mosaico gerado é uma imagem pura mesmo se for transferida a partir de uma mapa temático (7-8 cores). Usando uma ferramenta avançada como a reclassificação, camada/banda guardada no raster pode ser convertida num vector poligonal. O WMS tem vários pedidos tais como, getcapabilities, getmap, getfeatureinfo, etc. Os polígonos podem ser recuperados usando a informação do atributo getfeatureinfo. O script pode ser convertido num módulo para que qualquer pessoa sem conhecimentos de programação possam usar o script.
## Conclusão
A experiência em cima mostra que o QGIS pode ser usado num nível avançado. Com conhecimentos básicos de programação qualquer um pode escrever pequenos scripts ou um módulo para melhorar a qualidade do trabalho e poupar tempo. Dentro do QGIS, aceda a um repositório de módulos que é desenvolvido pelo mundo é o melhor para o QGIS. O Livro de Programador PyQGIS é um recurso muito bom para escrever um script e para processar dados raster mais facilmente com ajuda das ferramentas GDAL.
## Autores
Este artigo foi contribuído em Maio 2014 pelo Prashant Kadgi, que vive em Pune (Índia) e actualmente trabalha como consultor na GIS APP Consultancy Services. Desde 2009, ele usa SIG & DR em projectos NRM, floresta, e-governance e software em diferentes regiões da Índia e do mundo.
- Contato: <kadgiprashant@gmail.com>
- Website www.gisappco.com (em construção)

{{<content-end >}}
