---
draft: 'true'

---
# Criando o Mapa de Trilhas do Fundy Footpath com QGIS
![](./images/canada_brunswick1.jpg){.align-left}

A trilha Fundy Footpath é uma trilha de caminhada na natureza localizada ao longo da costa de Fundy, em New Brunswick, Canadá. É membro fundador da [Reserva da Biosfera UNESCO de Fundy](http://fundy-biosphere.ca/en/about-us/the-reserve) e afiliada ao [NB Trails Council Inc.](http://www.sentiernbtrail.com/) e à Trilha Trans Canadá. A trilha conduz os caminhantes pela Floresta Acadiana costeira, lar das marés mais altas do mundo, florestas primárias e vários tipos raros e únicos de flora e fauna.

O trilho foi criado, e é mantido e promovido por um grupo de voluntários conhecido como a Associação Fundy de Trilhos e Caminhadas Inc. (AFTC) (1975). Como uma organização sem fins lucrativos AFTC recolhe os seus fundos para as actividades através da venda de guias que incluem um mapa do trilho. Em 2011, eu abordei a AFTC para me voluntariar na actualização do mapa oficial do trilho. Como voluntário criar um mapa para uma organização sem fins lucrativos com QGIS foi ideal tanto como uma ferramenta de edição de dados e como para a produção final do mapa. Através dos meus esforços e dos membros da AFTC o novo mapa oficial do Trilho de Fundy foi criado do início ao fim com QGIS e incluído com o guia.

![Complemento de Ferramentas de GPS do QGIS para coleta de dados](./images/canada_brunswick2.jpg){.align-right}
## O Projeto
O processo de criação do novo mapa do Fundy Footpath com o QGIS pode ser dividido em três diferentes partes:
- Coleta de dados.
- Preparação e edição de dados.
- Produção do mapa.

Os dados foram coletados tanto com unidades de GPS de mão quanto a partir de várias fontes de dados gratuitas. Os dados da trilha (p.ex., eixo da trilha, locais de acampamento e travessias de maré) foram coletados com um Garmin GPSMap 60CSX. Esses dados foram então transferidos do GPS para o formato shapefile no QGIS usando o complemento GPS. Dados gratuitos em formatos vetoriais foram obtidos no site do [Natural Resources Canada (NRCan) CanVec](http://geogratis.cgdi.gc.ca/geogratis/en/product/search.do?id=5460AA9D-54CD-8349-C95E-1A4D03172FDF) e no [Service New Brunswick (SNB) online](http://www.snb.ca/gdam-igec/e/2900e_1.asp).

![Criação do mapa de trilhas no QGIS](./images/canada_brunswick3.jpg){.align-right}

Para preparar os dados na versão final do mapa as seguintes ferramentas do QGIS foram usadas para alcançar as tarefas específicas:
- Os dados coletados com o GPS foram corrigidos usando a barra de ferramentas de edição.
- A informação vetorial através do NRCan e SNB foi junta, interrogada e cortada para o mapa final da área usando ferramentas vetoriais.
- O arquivo separado por vírgulas obtido do SNB foi importado para o QGIS como uma camada de pontos usando a extensão Adicionar Camada Delimitada por Texto, a extensão de Interpolação foi usada para criar um raster de elevação que foi usado para criar um raster de sombreamento e para criar a camada de curvas de nível  com a extensão de ferramentas raster do GDAL.

![Mapa de trilhas no Compositor de Impressão](./images/canada_brunswick4.jpg){.align-right}

Assim que os dados necessários para criar o mapa foram reunidos e estavam em um formato utilizável, iniciou-se a criação do mapa final. Para criar o mapa de caminhada, os dados foram simbolizados e rotulados usando o diálogo de propriedades de simbolização e rotulados com o mecanismo de rótulos altamente funcional do QGIS. Uma vez que os rótulos e a simbolização estavam definidos, a ferramenta compositor de mapas foi executada para criar o layout. Foi muito fácil adicionar elementos úteis ao mapa, como uma seta de norte personalizada e um perfil de elevação no compositor de impressão. Dois layouts foram criados, pois seria um mapa de dupla face. Uma vez que ambos os layouts foram criados, eles foram exportados como arquivos PDF e enviados para a gráfica.
## Conclusão
O mapa de trilhas foi impresso em papel impermeável de alta resistência, dobrado e inserido no bolso traseiro da nova edição do Guia de Trilha Fundy Footpath. O QGIS foi a melhor e mais funcional escolha para a criação deste mapa. Sendo um software livre, o preço foi adequado para um voluntário que cria um mapa para uma organização sem fins lucrativos. Mas a verdadeira vantagem do QGIS foi possuir toda a funcionalidade e ferramentas necessárias para criar um mapa de trilha altamente útil e detalhado do início ao fim. Eu recomendaria fortemente o QGIS tanto para usuários experientes quanto iniciantes de SIG.

![O mapa final da Trilha Fundy com o guia acompanhante](./images/canada_brunswick5.jpg){.align-right}
## Links
- <http://fundy-biosphere.ca/en/about-us/the-reserve>
- <http://www.sentiernbtrail.com>
- <http://www.snb.ca/gdam-igec/e/2900e_1.asp>

## Autor
![Jarrett Totton](./images/canada_brunswickaut.jpg){.align-left height="200px"}

A contribuição deste artigo foi feita por Jarrett Totton em Janeiro de 2013. O Jarrett é Técnico SIG que vive em Alberta, Canadá.
