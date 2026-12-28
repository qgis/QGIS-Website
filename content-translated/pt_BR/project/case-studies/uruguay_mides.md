---
HasBanner: false
archived: true
date: 2016-03-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/uruguay_mides1.png
title: Uso do QGIS no Ministério do Desenvolvimento Social do Uruguai (MIDES)
type: case-study

---
{{<content-start >}}
# Uso do QGIS no Ministério do Desenvolvimento Social do Uruguai (MIDES)
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de março de 2016</span>
</p>

## Introdução
O Ministério do Desenvolvimento Social do Uruguai ([MIDES,](http://www.mides.gub.uy/innovaportal/v/4376/3/innova.front/mision) , pela sua sigla em espanhol) é responsável pelas políticas sociais nacionais. O MIDES também é responsável pela coordenação - tanto a nível setorial quanto territorial -, articulação, monitoramento, supervisão e avaliação de planos, programas e projetos, dentro das áreas de sua competência, visando à consolidação de uma política social redistributiva progressiva.

A Divisão Nacional de Avaliação e Monitoramento ([DINEM](http://dinem.mides.gub.uy/innovaportal/v/25948/11/innova.front/mision-y-cometidos) ) é uma seção do MIDES que supervisiona o monitoramento e a avaliação de planos, programas, ações, dispositivos e projetos sociais em todo o território nacional. A DINEM também produz e gerencia as informações necessárias para melhorar sua concepção e implementação.

O [Departamento de Geografia da DINEM](http://dinem.mides.gub.uy/innovaportal/v/25507/11/innova.front/departamento-de-geografia) é responsável pela produção, gerenciamento e análise de informações geográficas,
## QGIS no Departamento de Geografia do DINEM
Desde a consolidação do Departamento de Geografia em 2012, temos tentado incorporar software de código aberto para cumprir nossos deveres. Em particular, a gestão de um extenso trabalho de campo, consistindo na implementação anual de aproximadamente 40.000 visitas a domicílios socialmente vulneráveis em todo o país. O objetivo foi conformar uma base de dados georreferenciada completa de domicílios-alvo, a fim de melhorar a implementação de políticas sociais. Particularmente, os dados foram coletados para ampliar o escopo dos programas de transferência monetária ([\"Asignaciones Familiares -- Plan de Equidad\"](https://www.bps.gub.uy/3540/plan-de-equidad.html) e [\"Tarjeta Uruguay Social\"](http://www.mides.gub.uy/innovaportal/v/55480/3/innova.front/tarjeta-uruguay-social-tus)). O formulário de pesquisa aplicado contempla aspectos sociais, de habitação e ambientais.

Logística para viabilizar tal trabalho de campo envolvendo o uso de pacotes estatísticos para gerenciar o banco de dados gerado, juntamente com um uso intensivo de GIS para organizar viagens de campo e georeferenciamento de dados aliviados.

<figure>
<img src="../images/uruguay_mides1.png" class="align-center" alt="uruguay_mides1.png" />
<figcaption>QGIS em ação: identificando casas em assentamentos informais para implementar o trabalho de campo</figcaption>
</figure>

Embora o software proprietário tenha sido implementado quando o processo de trabalho foi iniciado, o desenvolvimento das próprias tarefas gradualmente exigiu que ele fosse convertido em software de código aberto. À medida que o processo como um todo se tornou mais computadorizado - incorporando um mecanismo de fluxo de trabalho e um banco de dados geoespacial PostGIS -, os requisitos de licença e os benefícios oferecidos pelas opções de software livre e de código aberto (FOSS) nos incentivaram a fazer a mudança. Dessa forma, como o projeto QGIS foi refinado (menos bugs e mais funcionalidades), conseguimos satisfazer nossas necessidades usando o QGIS. As ferramentas associadas ao PostGIS permitiram ao grupo de trabalho coordenar rapidamente as tarefas necessárias para viabilizar viagens de campo diárias, juntamente com as tarefas de análise subsequentes no mesmo campo de dados gerado, pouco depois de ter sido aliviado e digitalizado.

<figure>
<img src="../images/uruguay_mides2.png" class="align-center" alt="uruguay_mides2.png" />
<figcaption>QGIS em ação: Montevidéu, capital do Uruguai e cidade mais populosa, sobreposta com camada PostGIS mostrando visitas a fazer (compostas principalmente por domicílios socialmente vulneráveis, na periferia da cidade)</figcaption>
</figure>

Além da gestão de informações e da implementação de trabalhos de campo, usamos constantemente as ferramentas geoespaciais típicas do QGIS para produzir cartografia temática e em tarefas de análise espacial. Esta última, tanto sobre os dados que o trabalho de campo gera, quanto com outras informações de programas do ministério, e frequentemente até para auxiliar projetos interinstitucionais. Com o [\"qgis2web\"](https://plugins.qgis.org/plugins/qgis2web/) conseguimos produzir mapas interativos, que se tornaram a principal forma de comunicar os resultados dessas investigações. Eles permitem que os recursos humanos dentro de outros programas e agências gerenciem de forma fácil e eficaz maiores quantidades de informação do que com uma coleção de mapas estáticos, mesmo quando esses recursos não estão acostumados a ler dados espaciais.
## Conclusão
O QGIS tornou-se um software fundamental para o Departamento de Geografia do DINEM. Apresenta um excelente desempenho para trabalhar com arquivos pesados e interagir com o PostGIS e com o nosso mecanismo de fluxo de trabalho. Isso nos permite ter uma excelente gestão de dados geográficos, o que também contribui para a produção de mapas base e cartografias temáticas de qualidade superior.

Ao mesmo tempo, recursos extras que são incorporados através de complementos são de grande valor para nós. Por exemplo, a possibilidade de exportar visualizadores de mapas \"leaflet\", bem como incorporar imagens de satélite de alta resolução diretamente na área de trabalho do SIG através do "OpenLayers" para vetorizar manualmente informações, entre outros.

Esta variedade de opções é precisamente o que nos permitiu desenvolver as soluções técnicas específicas e ao mesmo tempo muito diferentes que os programas e agências vêm precisando ao longo dos últimos anos. Como mencionado neste artigo, podemos afirmar que o QGIS atende aos requisitos necessários para ser usado na administração pública como software SIG desktop. Além disso, tem sido uma pedra angular para ajudar esta instituição a configurar um mapa web, oferecendo à população em geral muita informação sobre questões sociais ([SIG MIDES](https://mapas.mides.gub.uy/), SIG WEB baseado em OpenLayers desenvolvido pela divisão de TI).
## Autores
Guillermo D\'Angelo - Chefe do Departamento de Geografia (DINEM-MIDES, Uruguai). Graduado em Geografia.

Richard Detomasi - Assessor da Seção de Análise Espacial do Departamento de Geografia (DINEM-MIDES, Uruguai). Ph.D. estudante em Ciências Sociais, Estudos da População. Magister em Estudos Contemporâneos da América Latina. Licenciatura em Ciências Antropológicas.

Martín Hahn - Assessor da Seção de Análise Espacial do Departamento de Geografia (DINEM-MIDES, Uruguai). Bach. atualmente cursando Geografia.

Apesar de o presente artigo ter sido escrito pelos três acima mencionados, há mais de cem pessoas envolvidas no processo descrito nele, então este trabalho pertence principalmente a eles.

Contato: <mapas@mides.gub.uy>

{{<content-end >}}
