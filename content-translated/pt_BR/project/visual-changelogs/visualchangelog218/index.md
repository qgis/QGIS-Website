---
HasBanner: false
draft: false
releaseDate: '2016-10-21'
section: projeto
sidebar: true
title: Histórico de alterações do QGIS 2.18
type: visual-changelog

---
{{<content-start >}}
# Histórico de alterações do QGIS 2.18{#changelog218 }
![image1](images/projects/ac3b0a08203e87505a823b0d8a0895d44489f916.png)

Data de lançamento: 2016-10-21

Esse é o último lançamento da série 2.x. A versão de longa duração  (LTR) atual permanece sendo a versão 2.14.x. Esta versão fornece melhorias incrementais em relação à nossa versão anterior. A maior parte das atividades estão atualmente focadas no desenvolvimento do QGIS 3.0, que é a nova geração do QGIS com lançamento planejado para o final do primeiro trimestre de 2017.

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas que doam seu tempo e esforço (ou financiam pessoas para fazê-lo). Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [qgis.org](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e patrocinadores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes e pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Se você gostaria de se tornar um patrocinador oficial do projeto, visite [nossa página de patrocínio](https://qgis.org/en/site/about/sponsorship.html#sponsorship) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões semestrais de desenvolvedores, manter a infraestrutura do projeto e financiar os esforços de correção de bugs. Uma lista completa dos patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - de fato queremos encorajar pessoas de todo o lado para usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Patrocinadores da versão 2.18.0 do QGIS
Anualmentre também recebemos apoio de várias organizações que valorizam o trabalho que fazemos e que gostariam de facilitar o esforço sustentado de desenvolvimento que vai para o projeto. Estes patrocinadores estão listados abaixo com o nosso agradecimento!

{{<fund type="changelog" relativeImgPath=true >}}
## Geral
### Recurso: Links automáticos em identificar resultados
Quaisquer links `http` ou `mailto` dentro de valores de atributos agora serão convertidos automaticamente em links clicáveis dentro do painel de resultados de identificação.

![image58](images/entries/eab95eb0acb92a68edeee71a13ea23d77b88d307.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Sandro Mani (Sourcepole)](https://sourcepole.ch/)
### Recurso: Roda do mouse sobre controles deslizantes de cor
No QGIS 2.18, agora você pode rolar a roda do mouse sobre qualquer um dos controles deslizantes dentro da caixa de diálogo do selecionador de cores para incrementar o valor em pequenas quantidades. Este é um atalho acessível para ajustes pequenos aos componentes da cor.

![image59](images/entries/ab472e2c8270ba64bee64bbbf8c9f5104edc79de.gif)

Este recurso foi financiado por [Nyall Dawson (North Road)](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Adicionar esquemas de cores personalizados ao botão de cores no menu suspenso
O QGIS 2.18 adiciona a capacidade para os usuários definirem se um esquema de cores criado pelo usuário deve aparecer nos menus suspensos do botão de cor. Essa configuração é controlada através do diálogo do selecionador de cores, na aba de listas. Basta adicionar um novo esquema de cores e, em seguida, no menu de esquemas, marcar a nova opção \"mostrar nos botões\". É um atalho prático se você tiver conjuntos de paletas comuns e quiser que elas fiquem disponíveis instantaneamente através do menu de cores.

![image60](images/entries/9453954d199c4950d7aecf153b6d5e53f820ff19.PNG.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Simbologia
### Recurso: selecionador de cores agora é incorporado no painel de estilo de camada
No QGIS 2.18, clicar em um botão de cor dentro do painel de estilo da camada faz com que o diálogo do selecionador de cores seja aberto dentro do próprio painel de estilo, em vez de como um diálogo separado. Isso permite a modificação interativa de cores com pré-visualização imediata do resultado.

![image42](images/entries/3af7533f5148810d0c26a221d7acdccaf1d7a835.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Rótulo
### Recurso: Suporte de lista de substituição para rotulagem
Adiciona a capacidade de especificar uma lista de substituições de texto para aplicar ao texto do rótulo. P.ex., abreviar tipos de ruas.

Os usuários podem exportar e importar listas de substitutos para facilitar a reutilização e o compartilhamento.

![image43](images/entries/a73aec5fad4c5e39800e462bbac6dd2597f98cba.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Algoritmo melhorado de posicionamento de rótulo de linha
O modo de rotulagem paralela para camadas de linha foi bastante melhorado, com um novo algoritmo que evita posicionar rótulos sobre partes irregulares das geometrias das feições.

![image44](images/entries/5b77d12263e0dabfb0649f27d92188613796f409.png.400x300_q85_crop.webp)

Este recurso foi financiado por  Andreas Neumann

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Rotular polígonos usando etiquetas curvas ao longo do perímetro
Isso adiciona um novo modo para rotular polígonos onde o perímetro do polígono é rotulado usando rótulos curvados.

![image45](images/entries/c7a28cf09a0f1646210faaae85a56c2209ee15e9.PNG.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Renderização
### Recurso: visualização de raster tiles (WMTS e camadas XYZ)
Nas versões anteriores do QGIS, os usuários tinham que esperar até que o download de todos os mosaicos de uma camada terminasse para visualizar o mapa resultante. Isso agora foi corrigido e os mosaicos aparecem na tela do mapa imediatamente conforme são baixados, melhorando a experiência do usuário ao reduzir drasticamente o tempo até que algo seja exibido. Além disso, mosaicos baixados anteriormente de resoluções inferiores ou superiores podem ser usados para a funcionalidade de pré-visualização nas áreas onde os mosaicos com a resolução correta ainda não foram baixados.

![image46](images/entries/007bf6d09a1f67e0c0c4ee71d48081185c0c5c84.gif)

Este recurso foi financiado por [Land Information New Zealand](http://www.linz.govt.nz/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
### Recurso: Cancelar a renderização de rasters (WMS, WMTS, WCS e camadas XYZ)
Esta melhoria aprimora a experiência do usuário ao trabalhar com camadas raster vindas de servidores remotos. Anteriormente, era necessário esperar até que os downloads estivessem totalmente concluídos para poder aplicar zoom ou deslocar o mapa novamente, pois a interface de usuário permanecia congelada nesse meio tempo. Isso agora foi corrigido pelo fato de que a renderização de camadas raster pode ser cancelada a qualquer momento.

Este recurso foi financiado por [Land Information New Zealand](http://www.linz.govt.nz/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
## Gestão de dados
### Recurso: Adicionar sinalizador para copiar apenas as feições selecionadas
Os complementos de edição offline são um complemento padrão fornecido com o QGIS e permitem que você leve um conjunto de dados remoto offline (p.ex., de um banco de dados), edite-o em campo e, em seguida, ressincronize-o quando retornar ao escritório. Isso estende as possibilidades de edição offline para funcionar apenas em um subconjunto de camadas grandes.

![image47](images/entries/ec977674f356d5376d19be49534818a4cc830c64.png.400x300_q85_crop.webp)

Esta funcionalidade foi financiada por DB Fahrwegdienste GmbH

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
## Formulários e Widgets
### Recurso: Permitir rótulos de controle para ferramentas de edições individuais
Permite controlar rótulos para elementos de edição individuais em um formulário. No designer de arrastar e soltar, um clique duplo em um item permitirá controlar se o rótulo deve ser exibido para cada item individualmente.

Além disso, é possível configurar se os botões vincular/desvincular são exibidos no elemento de referência de relação, o que é útil para ocultar em relações 1:n onde um filho não pode existir sem seus pais.

![image48](images/entries/6d827c6b286f137ec9de1d97a15c745764494d0a.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Kanton Zug, GIS-Fachstelle](http://geo.zg.ch/)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Recurso: Visibilidade condicional para abas e caixas de grupo
Isso adiciona uma nova opção de configuração para mostrar ou ocultar condicionalmente abas e caixas de grupo em formulários do designer de arrastar e soltar.

A configuração é feita através de um clique duplo na árvore do designer na interface de configuração de campos.

Uma expressão pode ser inserida para controlar a visibilidade. A expressão será reavaliada sempre que os valores no formulário mudarem e a aba ou caixa de grupo será mostrada/ocultada de acordo.

![image49](images/entries/8adda1d639ba9b46b15f8a70b38c6cfd407d2515.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Recurso: Valores de campo padrão no lado do cliente
Permite que uma expressão seja definida para um campo de camada vetorial que é usada para avaliar um valor padrão para este campo. Expressões de valor padrão podem utilizar propriedades da feição que existem no momento da chamada, como geometrias digitalizadas. Variáveis de expressão também podem ser usadas em expressões de valor padrão, facilitando, p.ex., inserir o nome de um usuário, a data e hora atuais, o caminho do projeto, etc.

![image50](images/entries/49a9d8a5c38f04d96cf37ad190a97dd4dc4b5025.png.400x300_q85_crop.webp)

Esta funcionalidade foi financiada por DB Fahrwegdienste GmbH

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Compositor de mapas
### Recurso: Setas orientadas ao Norte Verdadeiro
O QGIS 2.18 adiciona suporte para orientar setas norte no compositor para o Norte Verdadeiro. Anteriormente, todas as setas eram alinhadas ao norte da grade, o que é inadequado para regiões polares ou projeções que não apontam para o norte (como alguns sistemas de projeção sul-africanos). Agora, você pode escolher orientar as setas para o norte da grade ou para o norte verdadeiro. Há também um ângulo de deslocamento opcional, que pode ser usado para especificar uma convergência de grade para fazer suas setas se orientarem para o norte magnético!

![image51](images/entries/b36b83066c2361e4a9647ee830b55b01a04ce4c5.png.400x300_q85_crop.webp)

Este recurso foi financiado pelo [projeto Quantarctica do Instituto Polar Norueguês](http://quantarctica.npolar.no)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Processamento
### Recurso: Algoritimo Ponto dentro da superfície
Este novo algoritmo é semelhante ao algoritmo de centroides, mas onde um centroide pode cair fora de sua feição correspondente, o algoritmo 'Ponto na superfície' garante a criação de um ponto que está dentro da feição de polígono correspondente (ou tocando a feição de linha correspondente para camadas de linha).

![image52](images/entries/133a854441e2ade7bec91a48e9a1f1d4b1d012ac.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Processamento do algoritmo dissolver agora aceita vários campos
O algoritmo de dissolução agora permite dissolver com base em mais de um valor de campo. Nas versões anteriores do QGIS, uma dissolução só podia agrupar feições por um único valor de campo.

![image53](images/entries/a75b372f431c98592bdaccbc0bf4e90654969fa2.PNG.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Processamento otimizado do algoritimo Cortar
O algoritmo  de processamento  de corte foi otimizado para cenários de uso comum, resultando em acelerações dramáticas para operações de recorte. Por exemplo:

** Cortando uma camada de estradas com 1 milhão de linhas contra 2 polígonos **

| **Versões anteriores:** 5 min e 30 seg | **QGIS 2.18:** 10 seg

** Cortar uma camada de endereço de 5 milhões de pontos contra 2 polígonos **

| **Versões anteriores:** 50 minutos | **QGIS 2.18:** 30 segundos

![image54](images/entries/f975cb641b319e952264dc1e706deafdfd2b7496.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Algoritmo de caixas de limite
Este novo algoritmo calcula a caixa delimitadora (envelope) de cada feição na camada de entrada.

![image55](images/entries/398557f0cfe897a227fea70ceef700f9ab048e2d.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Algoritmo para combinar linhas conectadas
Este algoritmo une todas as partes conectadas de geometrias MultiLineString em geometrias LineString únicas. Se alguma parte das geometrias MultiLineString de entrada não estiver conectada, a geometria resultante será uma MultiLineString contendo quaisquer linhas que puderam ser mescladas e quaisquer partes de linha não conectadas.

![image56](images/entries/7ebf10a71a1c3f28d48a2c19f7ad1f08ca75bf80.PNG.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Algoritmo de limite de geometria
Este novo algoritmo retorna o fecho da fronteira combinatória das geometrias de entrada (ou seja, a fronteira topológica da geometria). Por exemplo, uma geometria de polígono terá uma fronteira consistindo nas polilinhas de cada anel no polígono, e uma geometria de linha terá uma fronteira consistindo nos pontos inicial e final da linha. Este algoritmo é válido apenas para camadas de polígono ou linha.

![image57](images/entries/907b7b5c36af36547f10f33f65e9655a5cbe5a67.png.400x300_q85_crop.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Provedores de dados
### Recurso: Suporte nativo a camadas de mosaico XYZ
Mosaicos raster no formato XYZ agora são suportados nativamente dentro dos provedores de dados WMS, permitindo que os usuários exibam mapas base de outras fontes sem exigir mais complementos de terceiros como QuickMapServices ou OpenLayers.

Para adicionar conexões a camadas XYZ, basta abrir a doca do navegador, procurar pelo item chamado "Tile Server (XYZ)" e clicar com o botão direito nele para obter um menu de contexto com a ação "Nova conexão". Será solicitada uma URL, na qual `{x}`, `{y}`, `{z}` serão substituídos pelos números reais dos mosaicos de acordo com a vista do mapa atual. Por exemplo, para adicionar o mapa base do OpenStreetMap, pode-se usar esta URL: `http://c.tile.openstreetmap.org/{z}/{x}/{y}.png`

O provedor de dados também suporta a codificação de números de mosaico XYZ em "quadkeys" usados pelo Bing. Simplesmente use `{q}` em vez de `{x}`, `{y}` e `{z}` na URL.

![image61](images/entries/f69a3601e9201e38f9a561d40807512035da2298.gif)

Este recurso foi financiado pela [Lutra Consulting](http://www.lutraconsulting.co.uk/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk/)
## QGIS Server
### Feição: Possibilidade de segmentar informações de geometria da feição em servidor
Necessário para geometrias que contêm curvas (CircularArc, CompoundCurve, CurvePolygon), mas o cliente web (p.ex., QGIS Web Client) não consegue lidar com a exibição desses tipos de geometria.

Este recurso pode ser habilitado na aba "Servidor OWS" no diálogo de "Propriedades do Projeto".

![image62](images/entries/f4b9cf3ba10669b933eb3f3a5c401f675ad76533.png.400x300_q85_crop.webp)

Este recurso foi financiado por  Andreas Neumann

Este recurso foi desenvolvido por [Marco Hugentobler (Sourcepole)](http://www.sourcepole.ch/)
## Complementos
### Recurso: DB Manager: Adicionar a capacidade de atualização de camada SQL
Com esse recurso o usuário pode atualizar a fonte de dados da camada se ela for baseada em uma consulta SQL.

Este recurso foi financiado pelo [Ifremer](http://wwz.ifremer.fr)

Este recurso foi desenvolvido por [3Liz](http://3liz.com)
## Programabilidade
### Recurso: Expor a feição de referenciação linear do GEOS para QgsGeometry
Uma nova função `QgsGeometry::lineLocatePoint()` foi adicionada para recuperar a distância ao longo de uma polilinha até a posição mais próxima na polilinha em relação a um ponto fornecido.

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Funcionalidade: Novas classes PyQGIS na versão 2.18
### Novas classes do núcleo
- [QgsAnnotation](https://qgis.org/api/classQgsAnnotation.html) - uma interface para itens de anotação que são desenhados sobre um mapa
- [QgsFeedback](https://qgis.org/api/classQgsFeedback.html) - uma classe base para objetos de feedback a serem usados para o cancelamento de algo em execução em uma thread secundária
- [QgsOptionalExpression](https://qgis.org/api/classQgsOptionalExpression.html) - uma expressão com um sinalizador de habilitação adicional

### Novas classes de GUI, elementos reutilizáveis
- [QgsExpressionLineEdit](https://qgis.org/api/classQgsExpressionLineEdit.html) - inclui uma caixa de texto para inserção de expressões junto com um botão para abrir o diálogo de criação de expressão. Este elemento é projetado para uso em contextos onde nenhum campo de camada está disponível para uso em uma expressão e o espaço é restrito.
- [QgsTabWidget](https://qgis.org/api/classQgsTabWidget.html) - semelhante a QTabWidget, mas com métodos adicionais para ocultar/mostrar abas temporariamente

## Expressões
O QGIS 2.18 adiciona várias novas funções de expressão, incluindo funções para interpolação de ângulo/distância.
- `line_merge`: mescla uma geometria MultiLineString em LineStrings conectadas
- `boundary`: retorna a fronteira topológica de uma geometria, ou seja, para polígonos, esta é uma MultiLineString representando os anéis do polígono
- `angle_at_vertex`: retorna o ângulo médio (da bissetriz) para uma geometria em um índice de vértice especificado
- `distance_to_vertex`: retorna a distância ao longo da geometria até um índice de vértice especificado
- `line_interpolate_angle`: calcula o ângulo paralelo a uma geometria na distância especificada ao longo da geometria
- `line_interpolate_point`: retorna um ponto na linha a uma distância
- `line_locate_point`: retorna a distância ao longo da linha até a localização da linha mais próxima do ponto especificado

Este recurso foi financiado por  Andreas Neumann

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)

{{<content-end >}}
