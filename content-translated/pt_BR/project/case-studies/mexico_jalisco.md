---
HasBanner: false
archived: true
date: 2010-07-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/mexico_jalisco1.jpg
title: Trabalhar com o QGIS na infraestrutura de dados espaciais em Jalisco no México
type: case-study

---
{{<content-start >}}
# Trabalhar com o QGIS na infraestrutura de dados espaciais em Jalisco no México
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de julho de 2010</span>
</p>

O Instituto de Informação Territorial do Estado de Jalisco é uma organização governamental que foi fundada em 1998 para partilhar informação geográfica entre agências de governo de Jalisco no México.

<figure>
<img src="../images/mexico_jalisco1.jpg" class="align-right" alt="mexico_jalisco1.jpg" />
<figcaption>Explorando os dados com seu visualizador online</figcaption>
</figure>

Durante anos, a instituição reuniu um conjunto de informações em diversos formatos, tais como SHP, DWG, DXF, GeoTIFF e ECW, entre outros. Portanto, o que nós queríamos era ter toda esta informação disponível, organizado e num formato comum, com o objectivo de ser capaz de fornecer e exibi-lo através da Internet.

<figure>
<img src="../images/mexico_jalisco2.jpg" class="align-right" alt="mexico_jalisco2.jpg" />
<figcaption>Conectando-se à Infraestrutura de Dados Espaciais com WMS</figcaption>
</figure>

Foi assim que o Sistema de Información Territorial Estatal en Línea foi desenvolvido, com o objetivo principal de construir uma infraestrutura de dados espaciais que permita às nossas agências governamentais compartilhar esse tipo de informação para ser incluída em seus próprios projetos, como saúde, segurança ou mobilidade.
## Decisão para o QGIS
Decidi usar MapServer e PostgreSQL com a extensão PostGIS para poder entregar nossas imagens de satélite, ortofotos, Modelos Digitais de Elevação e informações vetoriais com Web Map Services, pensando que qualquer aplicação consumiria nossos serviços. Mas o problema era que muitas das aplicações comerciais e gratuitas não funcionam com os padrões do OGC, especialmente com o WFS. Após explorar vários sistemas de informação geográfica, percebi que o QGIS era o único capaz de se conectar com sucesso a WMS, WCS e WFS.
## Para que usamos o QGIS
Internamente, usamos o QGIS para verificar os dados raster e vetoriais das agências antes de publicá-los e, após sua integração, usamos novamente para testar os serviços web que criamos. Além disso, fizemos muitas análises espaciais com o QGIS extraindo os dados diretamente do nosso banco de dados espacial PostgreSQL e, em seguida, exportamos os resultados como arquivos shapefile.

<figure>
<img src="../images/mexico_jalisco3.jpg" class="align-right" alt="mexico_jalisco3.jpg" />
<figcaption>Conectando-se à Infraestrutura de Dados Espaciais com WFS</figcaption>
</figure>

Estamos incentivando nossos usuários a baixar o QGIS e se conectar diretamente ao nosso Sistema de Información Territorial Estatal en Línea, principalmente porque ele suporta totalmente os padrões do OGC e possui muitos recursos interessantes, como ferramentas de geoprocessamento, que permitem realizar análises de seu interesse, tudo isso absolutamente de graça.
## Conclusão
Este projeto, entendido como o componente tecnológico de uma Infraestrutura de Dados Espaciais, foi considerado um estudo de caso do PostGIS, e devo dizer que trabalhar com código aberto em todo o ciclo do nosso sistema tem sido satisfatório e confiável, a melhor escolha que encontramos para compartilhar nossa informação geográfica.
## Autor
<figure>
<img src="../images/mexico_jaliscoaut.jpg" class="align-left" height="200" alt="mexico_jaliscoaut.jpg" />
<figcaption>Carlos Ruiz</figcaption>
</figure>

Este artigo foi contribuído em julho de 2010 por IC Carlos Ruiz. Ele trabalha como coordenador de projetos no Instituto de Información Territorial del Estado de Jalisco, México.

{{<content-end >}}
