---
HasBanner: false
archived: true
date: 2012-01-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/portugal_lisbon1.jpg
title: O Uso do QGIS para mapear Áreas Hotspot para Biodiversidade e Serviços de Ecossistema
  (HABEaS)
type: case-study

---
{{<content-start >}}
# O Uso do QGIS para mapear Áreas Hotspot para Biodiversidade e Serviços de Ecossistema (HABEaS)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de janeiro de 2012</span>
</p>

HABEaS —— Hotspot Areas for Biodiversity and Ecosystem Services é um sistema de informação geográfica online (WebGIS) que foi criado pelo [Centro de Ecologia Aplicada](http://www.isa.utl.pt/ceabn/content/2/123/homepage) ([Instituto Superior de Agronomia](http://www.isa.utl.pt/home/), Universidade Técnica de Lisboa), Fundo Mundial para a Natureza (WWF) e Faunalia.

O principal objectivo desta plataforma é proporcionar livre acesso a uma ampla variedade de dados sobre biodiversidade e serviços de ecossistemas para a Bacia do Mediterrâneo que foi espalhados por uma série de entidades públicas e privadas. Atualmente HABEaS WebGIS abrange o sul de Portugal, mas até o final de 2012 / início de 2013 ele será expandida para o norte de Portugal e também para a Tuzla Canton na Bósnia e Herzegovina. No longo prazo, nós queremos expandir essa ferramenta para toda a bacia do Mediterrâneo.

![](../images/portugal_lisbon1.jpg)

Uma vez que o principal objetivo desta ferramenta é promover o acesso livre e fácil à informação sobre biodiversidade e serviços de ecossistemas, decidimos utilizar apenas software livre e de código aberto, que qualquer pessoa ou entidade possa utilizar independentemente da sua localização ou restrições financeiras. O site onde o HABEaS WebGIS está hospedado num servidor que executa Debian Linux e foi desenvolvido com o Drupal CMS. PostgreSQL/PostGIS foi utilizado para armazenar os dados e o QGIS foi utilizado para processar e analisar o SIG que obtivemos a partir de várias entidades. Utilizamos tanto as ferramentas nativas do QGIS quanto as ferramentas do GRASS GIS e SAGA GIS através do complemento GRASS e da caixa de ferramentas SEXTANTE.

![](../images/portugal_lisbon2.jpg)

A informação geográfica contida no HABEaS também está a ser usado pela WWF para fornecer suporte na identificação de Florestas de Alto Valor de Conservação (FAVC) no sul de POrtugaç, que é um passo importante para os proprietários que querem que as suas florestas  recebam a Certificação Forest Stewardship Council (FSC).

![](../images/portugal_lisbon3.jpg)

Para determinar que valores de conservação ocorre em cada propriedade nós usámos o Modelador SEXTANTE para criar um script que intersecta todos as camadas HABEaS com os limites da propriedade. Usando a mesma ferramenta nós conseguimos também criar um script que automaticamente calcula a quantidade de carbono que actualmente é armazenada em cada propriedade.

![](../images/portugal_lisbon4.jpg)
## Conclusões
QGIS é fácil de usar e tem recursos de geoprocessamento muito poderosos. A integração de GRASS SIG e ferramentas SAGA SIG através da ferramenta SEXTANTE nos permitiu realizar uma série de análises espaciais complexas e alinhá-los usando SEXTANTE Modeler. Foi também muito fácil produzir mapas de alta qualidade com o novo Printer Composer e exportá-los em formato SVG para posterior edição com o Inkscape, que é um poderoso editor de gráficos vetoriais em código aberto.

Em geral, a nossa experiência com o QGIS tem sido muito positiva, o software funciona sem problemas e a comunidade é muito ativa e solidária. Os bugs relatados são normalmente resolvidos pouco tempo depois de serem relatados pelos usuários e os desenvolvedores do QGIS estão sempre dispostos a ouvir as necessidades e sugestões do "usuário final".
## Autor
<figure>
<img src="../images/portugal_lisbonaut.jpg" class="align-left" height="200" alt="portugal_lisbonaut.jpg" />
<figcaption>Filipe Dias</figcaption>
</figure>

Filipe Dias é um doutorando na Centro de Ecologia Aplicada (Instituto Superior de Agronomia, Universidade Técnica de Lisboa) e consultor do Programa Mediterrânico do Fundo Mundial para a Natureza (WWF).

{{<content-end >}}
