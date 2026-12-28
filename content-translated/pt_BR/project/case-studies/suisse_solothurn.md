---
HasBanner: false
archived: true
date: 2009-05-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/suisse_solothurn1.png
title: QGIS na pilha FOSSGIS governamental do Cantão de Solothurn, na Suíça
type: case-study

---
{{<content-start >}}
# QGIS na pilha FOSSGIS governamental do Cantão de Solothurn, na Suíça
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de maio de 2009</span>
</p>

![](../images/suisse_solothurn1.png)

O cantão de Solothurn fornece serviços e infra-estrutura para 250.000 cidadãos Solothurn. No ano de 2001, o Parlamento do Estado decidiu migrar do Windows para o Linux. As motivações eram para ser independente de um fornecedor específico, para incentivar a livre empresa e reduzir os custos de licença. Como resultado o Departamento de SO!SIG Cantão de Solothurn começou a entregar os requisitos de SIG de mais de 3500 funcionários com uma estratégia FOSSGIS.

O primeiro passo que demos foi a introdução da UMN MapServer e da criação de um cliente SO!MAP. Que oferece um cliente WebGIS fácil de usar  para todos os 3500 funcionários. O segundo passo foi a migração de todos os nossos dados geoespaciais de Shapefiles para o banco de dados espacial no PostGIS. A introdução foi muito bem sucedida, mas faltou uma área de trabalho SIG fácil de usar.

Após avaliação de uma área de trabalho SIG diferente, decidimos usar QGIS em conjunto com a GRASS, substituindo ESRI ArcInfo e ArcView3 em 2006.

A decisão foi conduzida pelos seguintes aspectos:
- Devido ao uso de SIG de Área de trabalho num ambiente de Servidor de Terminal Linux, o Java não era uma opção.
- Organização do Projecto OSGeo
- Tradução do GUI em língua alemã
- Documentação escrita em língua alemã
- Um programador activo (Marco Hugentobler) perto de Solothurn na Suíça.
- Nós podemos contratar o  Marco Hugentobler para implementar elementos perdidos /em falta como a Digitalização e a composição de mapas.
- Desenvolvimento da Aplicação e Módulo em Python
- Crescente comunidade de usuários
- Comunidade de programadores muito activa
- Independência de um único sistema operativo

## Onde usamos o QGIS
Em contraste com os mapas interativos servidos pelo UMN MapServer, o SIG desktop precisa oferecer uma visão flexível dos dados geoespaciais de Solothurn. O QGIS Desktop é utilizado por mais de 50 usuários em seu trabalho diário. Muitos deles não são especialistas em SIG e desejam visualizar e/ou capturar dados geoespaciais com uma interface de usuário intuitiva.

Um dos problemas mais importantes do SIG de Área de trabalho é a questão: \"Como obtenho a informação do repositório de geodados PostGIS de que preciso?\". Como os nossos usuários finais não estão familiarizados com modelos de dados e as estruturas subjacentes do nosso banco de dados espacial, oferecer aos usuários uma conexão bruta com o DB PostGIS não era uma opção. Temos um banco de dados de metadados que armazena as descrições de todos os dados de produção chamado \'SO!DATA\'.

SO!DATA contém um inventário humano legível dos modelos de dados e usários Não-Experiente-SIG tem a facilidade de usar esse banco de dados para descobrir a informação de que necessitam.

<figure>
<img src="../images/suisse_solothurn2.png" class="align-right" alt="suisse_solothurn2.png" />
<figcaption>Complemento "SO!GIS Layer" desenvolvido no Cantão de Solothurn</figcaption>
</figure>

Para eliminar a necessidade de os usuários finais interagirem diretamente com conexões PostGIS e diálogos de seleção de tabelas, foi desenvolvido um complemento em python. O complemento chama-se \"SO!GIS Layer\" (ver Figura 1). O complemento conecta-se ao repositório SO!GIS PostGIS, obtém a informação de todas as camadas de dados geoespaciais publicadas do SO!DATA e oferece ao usuário uma GUI para encontrar as camadas de dados de que necessita. Com esta infraestrutura instalada, os nossos usuários estão felizes —— eles podem se preparar para o geoprocessamento, edição e composição de mapas de maneira individual.

<figure>
<img src="../images/suisse_solothurn3.png" class="align-right" alt="suisse_solothurn3.png" />
<figcaption>Complemento "SO!GIS Suche" desenvolvido no Cantão de Solothurn</figcaption>
</figure>

Outro complemento QGIS necessário que criamos chama-se \'SO!GIS Suche\'. Este oferece a possibilidade de pesquisar locais como municípios, moradias ou parcelas cadastrais (ver Figura 2). Como resultado, o usuário consegue navegar muito facilmente para uma área de interesse.

No momento, muitos outros complementos estão em desenvolvimento. Estes irão apoiar a manipulação, análise ou mapeamento de dados para diferentes projetos. Nossos complementos em desenvolvimento cobrem tópicos como reservas naturais, conservação do solo, verificação de dados cadastrais, gestão de crises, locais abandonados e assim por diante.
## Conclusão
Hoje podemos dizer que usar o QGIS foi a decisão certa para nós. O QGIS oferece a maioria das feições solicitadas pelos nossos usuários. O Cantão de Solothurn terceiriza a criação de feições que faltam no QGIS para provedores de suporte comercial. Com o PyQgis e o PyQt, existem opções excelentes para o desenvolvimento fácil de aplicativos internos baseados no QGIS. Um enorme benefício é o número ilimitado de instalações. Qualquer pessoa que precise usar o QGIS pode usá-lo sem limitações. Para impulsionar o desenvolvimento do QGIS, o Cantão de Solothurn investiu aproximadamente \$30.000 no QGIS todos os anos desde 2007. Isto é muito mais eficiente e orientado para objetivos do que o pagamento de suporte para a caixa-preta do nosso ex-provedor de software. Além de usar o FOSSGIS, o Cantão de Solothurn também fornece geodados públicos gratuitamente através do portal web SO!ONLINE.
## Autor
<figure>
<img src="../images/suisse_solothurnaut.jpg" class="align-left" height="200" alt="suisse_solothurnaut.jpg" />
<figcaption>Horst Düster</figcaption>
</figure>

Este artigo foi contribuído em Maio de 2009 pelo Dr. Horst Düster. Ele é coordenador SIG no Departamento de Geoinformação no Cantão de Solothurn, Suíça.

{{<content-end >}}
