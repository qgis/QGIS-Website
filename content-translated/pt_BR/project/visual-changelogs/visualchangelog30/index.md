---
HasBanner: false
draft: false
releaseDate: '2018-02-23'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.0
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.0{#changelog30 }
![image1](images/projects/8c7c6c5ded71fa7284d9e31144e2c0cdb02059ee.png)

Data de lançamento: 2018-02-23

O maior lançamento do QGIS de todos os tempos! O QGIS 3.0 é uma grande reformulação e limpeza do nosso amado SIG de Código Aberto. O QGIS 3.0 traz uma lista massiva de novas alterações - cujos destaques tentaremos cobrir aqui. Como sempre, podemos lembrá-lo de que o QGIS é um projeto de código aberto e, se puder, considere apoiar nosso trabalho por meio de [doações](http://www.qgis.org/en/site/getinvolved/donations.html?highlight=donate), [patrocínio](http://www.qgis.org/en/site/getinvolved/governance/sponsorship/sponsorship.html) ou contribuições para a documentação do código, website e assim por diante.

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas que doam seu tempo e esforço (ou financiam pessoas para fazê-lo). Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [qgis.org](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e patrocinadores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes e pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Se você gostaria de se tornar um patrocinador oficial do projeto, visite [nossa página de patrocínio](https://qgis.org/en/site/about/sponsorship.html#sponsorship) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões semestrais de desenvolvedores, manter a infraestrutura do projeto e financiar os esforços de correção de bugs. Uma lista completa dos patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - de fato queremos encorajar pessoas de todo o lado para usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Patrocinadores da versão 3.0 do QGIS
{{<fund type="changelog" relativeImgPath=true >}}
### Recurso: Remover o complemento de conversor dxf2shp
Esta funcionalidade está disponível em OGR e não há mais a necessidade de um complemento QGIS  para fazer esta tarefa
### Recurso: Remova o raster complemento oracle orfão
### Recurso: Remover provedor TauDEM do núcleo de processamento
O TauDEM é um conjunto de ferramentas bastante específico e requer a instalação de algumas ferramentas adicionais. Por isso, decidimos transformá-lo em um provedor separado, reduzindo o tamanho da base de código e os esforços para a sua manutenção.
### Funcionalidade: Mais ajuda e possibilidade de configurar a localização dos arquivos de ajuda do QGIS
Mais botões de Ajuda para algoritmos e diálogos são adicionados e direcionados para a Documentação on-line do QGIS.

A configuração permite acessar a ajuda armazenada on-line, na rede da organização ou no computador local. Também é possível combinar diferentes fontes de ajuda.

![image112](images/entries/7c17e43c0c6738c9588f3bef149ca7f3d8a13948.png.400x300_q85_crop.webp)

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Migrar fotos, WebView e arquivo por nome Anexo
![image113](images/entries/d2e949a9804de76d196af6e58996165d01350fec.jpeg.400x300_q85_crop.webp)
### Funcionalidade: Provedores otb e lidartools removidos do processamento
A nova lógica será o desenvolvimento de provedores de complementos capazes de acompanhar o ciclo de vida do software externo.
## Interfaçe de usuário
### Recurso: Ativas docas flutuante com abas
Para compilações qt \> 5.6, é possível soltar várias janelas flutuantes na mesma janela flutuante, onde elas aparecem como abas <https://woboq.com/blog/qdockwidget-changes-in-56.html>

![image66](images/entries/02137f3073c3f8a32bc505bd4916a8df751db79f.gif)
### Recurso: Adicionar suporte para zoom de roda de mouse de resolução fina
Alguns dispositivos de mouse / ponteiro (notadamente no Mac) têm resoluções mais refinadas. Eles enviam eventos de roda do mouse em alta freqüência, mas com valores delta menores. O zoom com esses dispositivos era inutilizável para ações rápidas de zoom. Isso foi corrigido no 3.0.

Esse recurso foi desenvolvido por Matthias Kuhn
### Recurso: adicionar barra de pesquisa à caixa de diálogo Configurar atalhos
Suporte para pesquisa por nome de ação e por atalho

![image67](images/entries/5f9439417546fff26fe410b5a860a7680b07c53e.png.400x300_q85_crop.webp)

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Barra de localização
A barra de localização é um recurso de pesquisa rápido, sempre pronto, genérico e conectável no canto inferior esquerdo do QGIS.

Atualmente ele é capaz de procurar algoritmos, ações e nomes de camadas, mas também para selecionar uma função na camada ativa atual, digitando um valor de atributo.

Ele é facilmente extensível, de modo que qualquer pessoa pode criar um QgsLocatorFilter para seu serviço nacional de geocodificação ou outra pesquisa online ou facilidade de pesquisa em banco de dados.

![image68](images/entries/c5eba5f5e5a6745d1a81df88eb55f01a68fcc1ad.gif)

Esta funcionalidade foi desenvolvida por Nyall Dawson
### Recurso: mais edição sem bloqueio online
- dimensionamento da unidade de mapa
- rampa de edição de cores aleatória limitada
- edição de cores em uma linha lista de cores no painel de estilo
- edição em linhas de cores e símbolos no compositor

agora mostrando em linha no painel de estilo
### Recurso: Adicionar uma opção para mostrar menus de cor para usuários
Isso adiciona a capacidade dos usuários para definir se um esquema de cores do usuário criado deve aparecer no botão de cor menus drop-down.

Ele é acessado através do diálogo do selecionador de cores, na aba de listas. Basta adicionar um novo esquema de cores e, em seguida, no menu do esquema, marcar a nova opção \"mostrar em botões\".

Isso é útil se você tiver conjuntos de paletas comuns e quer que eles sejam imediatamente disponíveis através do menu de cores.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Configuração de cores para a decoração da seta norte da tela do mapa
A configuração de cor foi adicionada para toda a decoração da seta norte da tela do mapa.

![image69](images/entries/6a3fa6fb065a02defaa42440f301847e8fbbeb75.jpg.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Funcionalidade: Salvar como imagem da tela do mapa melhorado
A função de salvar como imagem da tela do mapa foi expandida e agora oferece aos usuários a possibilidade de ajustar a escala, a resolução e a extensão em tempo real. As extensões podem ser restritas a uma proporção de altura-largura. Uma função de salvar como PDF também foi adicionada para exportar rapidamente a tela do mapa para um PDF independente de resolução.

![image70](images/entries/a2adf1e9930f23fa739e68a6e2c55e1b553867b9.png.400x300_q85_crop.webp)

Esse recurso foi financiado por Andreas Neumann (financiamento parcial)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Alternar a visibilidade dos painéis abertos na janela principal
Acessível via: - Menu Exibir \> Alternar visibilidade dos painéis - Atalho de teclado **Ctrl+Tab**

![image71](images/entries/68249b50c2813f4b204cb0305587b2850e7cd61e.gif)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Melhor consistência na interface do usuário
Este trabalho patrocinado pelo programa de subsídios do QGIS sobre \"adicionar consistência aos controles de IU\" agora está concluído e mesclado ao ramo principal (master). As seguintes tarefas foram realizadas como parte deste trabalho:
- Toda a API referente a ** transparência / opacidade / alfa ** foi padronizada para ** setOpacity () ** e ** opacidade () **. Os métodos recebem um valor duplo entre 0 (transparente) e 1 (opaco), mantendo a consistência com a API do Qt.
- Um ** novo widget QgsOpacityWidget ** foi criado e agora é usado em todos os lugares por meio da interface do usuário em que a opacidade é configurada. Isso garante um comportamento consistente e procura controles de opacidade em todos os lugares.
- ** A rotação ** foi padronizada na API e na interface do usuário, portanto, a rotação é sempre aplicada no sentido horário. Todos os widgets de rotação foram atualizados para aceitar valores de -360 a 360.
- 2.x Os projetos com rotulagem usando rotação e rotação definida por dados são ** atualizados ** de forma transparente ao abrir em 3.0
- As APIs de escala foram feitas de forma consistente em toda a API do QGIS. ** A mistura confusa de denominadores de escala vs escalas reais foi removida **, com tudo agora operando em denominadores de escala. O comportamento de todas as chamadas de escala de escala é padronizado com um significado comum para escalas min / max (e documentação explícita de api referente a isto)
- Todos os controles de escala agora usam os widgets de escala padrão para consistência na interface do usuário
- Rotulagem agora utiliza a mesma definição para escala min / max como o resto da interface do usuário, e projetos existentes são atualizados de forma transparente na abertura em 3,0.
- Corrigidos os erros mais notáveis relacionados ao uso da escala, incluindo erros que quebram os limites de escala baseados em regras

Obrigado ao QGIS PSC e aos doadores do projeto por patrocinar este trabalho e permitir que ele continue!

Esse recurso foi financiado por patrocinadores e doadores do QGIS

Esta funcionalidade foi desenvolvida por [Nyall Dawson](https://north-road.com)
### Recurso: Abra camadas em um grupo único
Se você tentar abrir mais subcamadas, você pode agora abrir todos eles dentro de um grupo na legenda.

![image72](images/entries/a64155774fee81370dfb5a786cf7386bffb7a089.png.400x300_q85_crop.webp)

Esta funcionalidade foi financiada por [Kartoza](http://www.kartoza.com)

Esta funcionalidade foi desenvolvida por [Etienne Trimaille](https://github.com/Gustry)
## Feições 3D
### Feição: Vista do mapa 3D e geração de terreno
Temos uma nova visualização do mapa 3D nativa no QGIS! A visualização do mapa 3D exibe mapa 2D (renderizado a partir de camadas de projetos) no topo do terreno. Por padrão o terreno é uma superfície plana, mas isso é possível para usar camada raster com modelo de elevação digital como a fonte de dados de altura.

Use o menu Exibir \> Nova vista do mapa 3D para adicionar uma vista 3D do projeto. Isso criará um novo elemento encaixável com tela de mapa 3D. A vista 3D usa os mesmos controles que as vistas de mapa 2D para navegar pelo mapa usando o mouse (arrastar o mapa para movê-lo, roda do mouse para aplicar zoom) ou as teclas de seta do teclado. Além disso, existem controles de câmera específicos para vistas 3D: é possível rotacionar e inclinar a câmera de uma das seguintes maneiras:
- arrastando o mouse com o botão do meio do mouse pressionado
- pressionando Shift e arrastando o mouse com o botão esquerdo do mouse pressionado
- pressionando Shift e usando as teclas para cima / baixo / esquerda / direita

![image121](images/entries/86e6303419d84812266eada5327e74dbc6d507a4.jpg.400x300_q85_crop.webp)

Esta funcionalidade foi financiada por [QGIS.ORG](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: renderizadores 3D para camadas de mapa
Na configuração padrão, as camadas do mapa são renderizadas em imagens de mapas 2D no topo do terreno. No entanto, é possível fazer melhor uso do mundo 3D configurando renderizadores 3D para algumas camadas do mapa. Com renderizadores 3D, os dados podem ser exibidos em vistas 3D como verdadeiros objetos 3D - isso é atualmente suportado por camadas vetoriais (todos os tipos de geometria - ponto, linha ou polígono). Isso permite uma visualização muito melhor, por exemplo:
- polígonos com bases de construção pode ser extrudida (possivelmente com altura definida-dados) para atingir 3D olhar
- pontos com localizações de pontos de árvores podem ser renderizados com símbolos 3D de árvores (formas geométricas simples ou modelos 3D existentes carregados de um formato de arquivo suportado)

Para configurar renderizadores 3D, use o widget de encaixe de estilo de camada ou a caixa de diálogo de propriedades da camada vetorial - há uma nova guia para configuração de renderizadores 3D.

![image122](images/entries/311f1b52d068ccca9ef74f9ea1dcba259c7ed674.png.400x300_q85_crop.webp)

Esta funcionalidade foi financiada por [QGIS.ORG](https://qgis.org/)

Este recurso foi desenvolvido por [Martin Dobias, Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Expressões
### Recurso: Novo expressão de variáveis
Adiciona as variáveis `@project_crs` e `@project_crs_definition` para recuperar o SRC do projeto atual
### Recurso: nova variável de expressão global \@qgis_locale
Retorna a localidade atual usada pelo QGIS. Por padrão, essa é a localidade do sistema atual. Se a substituição de localidade ativada pelo usuário nas configurações do QGIS for substituída, o local será retornado.

![image63](images/entries/23e0bd2bc2cd560dad2d2a873e7d9ab98c532fb0.png.400x300_q85_crop.webp)

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Novas variáveis de expressão para configuração do mapa
    - map_crs, map_crs_definition: retrieves crs details for map
    - map_units: retrieves units for map (eg 'meters','degrees')
    
Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Expressões
**Atlas de expressões**
- **atlas_layerid** e **atlas_layername**: Retorna o ID da camada e o nome da camada da camada atual no atlas.

**Expressões agregadas**
- **array_agg(expression, group_by, filter)**: Retorna uma matriz de valores agregados de um campo ou expressão.

Expressões de matrizes

Novo grupo que contém funções de expressão para a criação e manipulação de matrizes (também conhecidas como estruturas de dados de lista). A ordem dos valores dentro da matriz importa, ao contrário da estrutura de dados \'map\', onde a ordem dos pares chave-valor é irrelevante e os valores são identificados por suas chaves.
- **array(value1, value2, ...)** : Retorna uma matriz contendo todos os valores passados como parâmetro.
- **array_append(array, value)**: Retorna uma matriz com o valor fornecido adicionado ao final.
- **array_cat(array1, array2, ...)**: Retorna uma matriz contendo todas as matrizes fornecidas concatenadas.
- **array_contains(array, value)**: Retorna verdadeiro se uma matriz contiver o valor fornecido.
- **array_distinct(array)**: Retorna uma matriz contendo valores distintos da matriz fornecida.
- **array_find(array, value)**: Retorna o índice (0 para o primeiro) de um valor dentro de uma matriz. Retorna -1 se o valor não for encontrado.
- **array_first(array)**: Retorna o primeiro valor de uma matriz.
- **array_get(array, index)**: Retorna o N-ésimo valor (0 para o primeiro) de uma matriz.
- **array_insert(array, pos, value)**: Retorna uma matriz com o valor fornecido adicionado na posição informada.
- **array_intersect(array1, array2)**: Retorna verdadeiro se algum elemento de array1 existir em array2.
- **array_last(array)**: Retorna o último valor de uma matriz.
- **array_length(array)**: Retorna o número de elementos de uma matriz.
- **array_prepend(array, value)**: Retorna uma matriz com o valor fornecido adicionado no início.
- **array_remove_all(array, value)**: Retorna uma matriz com todas as entradas do valor fornecido removidas.
- **array_remove_at(array, pos)**: Retorna uma matriz com o índice fornecido removido.
- **array_reverse(array)**: Retorna a matriz fornecida com os valores da matriz em ordem inversa.
- **array_slice(array, start_pos, end_pos)**: Retorna uma porção da matriz. O corte é definido pelos argumentos start_pos e end_pos.
- **array_to_string(array, delimiter, empty_value)**: Concatena elementos da matriz em uma string separados por um delimitador usando uma string opcional para valores vazios.
- **regexp_matches(string, regex, empty_value)**: Retorna uma matriz de todas as strings capturadas por grupos de captura, na ordem em que os próprios grupos aparecem na expressão regular fornecida aplicada a uma string.
- **string_to_array(string, delimiter, empty_value)**: Divide uma string em uma matriz usando o delimitador fornecido e uma string opcional para valores vazios.

**Expressões de cor**
- **create_ramp(map, discrete)**: Retorna um gradiente de cores a partir de um mapa de strings de cores e passos.

**Dados e expressões temporais**
- ** epoch (date) **: Retorna o intervalo em milissegundos entre a época do unix e um determinado valor de data.

**Expressões gerais**
- ** env (name) **: Obtém uma variável de ambiente e retorna seu conteúdo como uma string. Se a variável não for encontrada, NULL será retornado.
- **raster_statistic(layer, band, property)**: Retorna estatísticas de uma camada raster. Propriedades: min/max/avg/range/stdev/sum
- **with_variable(name, value, node)**: Esta função define uma variável para qualquer código de expressão que será fornecido como o 3º argumento. Isso só é útil para expressões complicadas, onde o mesmo valor calculado precisa ser usado em diferentes lugares.

Expressões Geometria
- **extend(geometry, start_distance, end_distance)**: Estende polilinhas por uma quantidade especificada no início e no fim da linha
- **hausdorff_distance(geometry a, geometry b, densify_fraction)**: Retorna a distância de Hausdorff entre duas geometrias. Esta é basicamente uma medida de quão semelhantes ou diferentes 2 geometrias são, com uma distância menor indicando geometrias mais semelhantes.
- **inclination(inclination(point_a, point_b)**: Retorna a inclinação medida a partir do zênite (0) até o nadir (180) de point_a para point_b.
- **make_circle(center, radius, segment)**: Cria um polígono circular e segmentado.
- **make_ellipse(center, semi_major_axis, semi_minor_axis, azimuth, segment)**: Cria um polígono elíptico e segmentado.
- **make_regular_polygon(center, radius, number_sides, circle)**: Cria um polígono regular.
- **make_triangle()**: ajuda ainda ausente
- **minimal_circle(geometry, segment)**: Retorna o círculo envolvente mínimo de uma geometria. Representa o círculo mínimo que envolve todas as geometrias do conjunto.
- **offset_curve(geometry, distance, segments, join, miter_limit)**: Retorna uma geometria formada pelo deslocamento lateral de uma geometria de polilinha. As distâncias estão no Sistema de Referência Espacial desta geometria.
- **oriented_bbox(geom)**: Retorna uma geometria que representa o retângulo envolvente orientado mínimo de uma geometria de entrada.
- **pole_of_inaccessibility(geometry, tolerance)**: Calcula o polo de inacessibilidade aproximado para uma superfície, que é o ponto interno mais distante da fronteira da superfície. Esta função usa o algoritmo \'polylabel\' (Vladimir Agafonkin, 2016), que é uma abordagem iterativa garantida para encontrar o verdadeiro polo de inacessibilidade dentro de uma tolerância especificada.
- ** simplificar (geometria, tolerância) **: Simplifica uma geometria removendo nós usando um limite baseado em distância (isto é, o algoritmo de Douglas Peucker). O algoritmo preserva grandes desvios em geometrias e reduz o número de vértices em segmentos quase retos.
- **simplify_vw(geometry, tolerance)**: Simplifica uma geometria removendo nós usando um limite baseado em área (o algoritmo de Visvalingam-Whyatt). O algoritmo remove vértices que criam pequenas áreas em geometrias, p.ex., pontas estreitas ou segmentos quase retos.
- **smooth(geometry, iterations, offset, min_length, max_angle)**: Suaviza uma geometria adicionando nós extras que arredondam cantos na geometria.
- **single_sided_buffer(geometry, distance, segments, join, miter_limit)**: Retorna uma geometria formada aplicando um buffer a apenas um lado de uma geometria de polilinha. As distâncias estão no Sistema de Referência Espacial desta geometria.

** Propriedade de Camada **
- **crs_description** retorna a descrição do SRC da camada.

**Mapa de expressões**

Este grupo contém funções de expressão para a criação e manipulação de estruturas de dados \'map\' (também conhecidas como objetos de dicionário, pares chave-valor ou matrizes associativas). Pode-se atribuir valores a chaves dadas. A ordem dos pares chave-valor no objeto mapa não é relevante.
- **map(key1, value1, key2, value2, , ...)**: Retorna um mapa contendo todas as chaves e valores passados como pares de parâmetros.
- **map_akeys(map)**: Retorna todas as chaves de um mapa como uma matriz.
- **map_avals(map)**: Retorna todos os valores de um mapa como uma matriz.
- **map_concat(map1, map2, ...)**: Retorna um mapa contendo todas as entradas dos mapas fornecidos. Se dois mapas contêm a mesma chave, o valor do segundo mapa é considerado.
- **map_delete(map, key)**: Retorna um mapa com a chave fornecida e seu valor correspondente excluídos.
- **map_exist(map, key)**: Retorna verdadeiro se a chave fornecida existir no mapa.
- **map_get(map, key)**: Retorna o valor de um mapa, dada a sua chave.
- **map_insert(map, key, value)**: Retorna um mapa com uma chave/valor adicionada.

**Camadas de mapa**

Novo grupo que contém uma lista de camadas de mapas disponíveis no projeto atual. Retorna os IDs da camada interna do mapa. Isso é usado em muitas outras funções de expressão que fazem referência às camadas do mapa.

**Expressões matemáticas**
- **inclination(point_a, point_b)**: Retorna a inclinação medida a partir do zênite (0) até o nadir (180) em point_a para point_b.

**Operadores**
- **\~:** Executa uma correspondência de expressão regular em um valor de string.

** Gravar e Atribuir Expressões **

renomeado de apenas \"Registro\"
- **get_feature_by_id(layer, feature_id)**: Retorna a feição com um id em uma camada.
- **is_selected(feature, layer)**: Retorna se uma feição está selecionada. Se chamado sem parâmetros, verifica a feição atual.
- **num_selected(layer)**: Retorna o número de feições selecionadas em uma determinada camada. Por padrão, opera na camada em que a expressão é avaliada.
- **represent_value(value, fieldName)**: Retorna o valor de representação configurado para o valor de um campo. Depende do tipo de elemento configurado. Frequentemente, isso é útil para elementos do tipo \'Mapa de Valores\'.
- ** uuid () **: Gera um Identificador Único Universal (UUID) para cada linha usando o método Qt QUuid :: criar o método Uuid. Cada UUID tem 38 caracteres.

**Relatórios**

Novo grupo listando todas as relações de tabela disponíveis em um projeto. Útil para funções relation_aggregate.

**Desaprovado**
- **\$scale**: antiga variável para obter a escala do mapa atual. Substituída por **maps_scale**

**Alterar**
- Mudança na função **substr()**
  - suporta valor inicial negativo (p.ex., substr(\'hello\',-2) retorna \'lo\')
  - suporta valor de comprimento negativo (p.ex., substr(\'hello\',3,-1) retorna \'ll\')
  - parâmetro de comprimento agora é opcional, assumindo por padrão o final da string (p.ex., substr(\'hello world\',7) retorna \'world\')
- ** strpos () ** agora depende de uma string simples dentro de uma pesquisa de string
- **regexp_match()** agora retorna a posição de uma expressão regular correspondente

Este recurso foi desenvolvido por vários desenvolvedores
### Recurso: Expor a variável \@parent em funções de agregação
Isso torna possível acessar atributos e geometria da feição pai quando estiver no filtro da função de expressão \"aggregate\". Com isso, agregações podem ser calculadas por feição.

    E.g. max "measurement" for each point_station per polygon_research_area.
    
Ou um valor de atributo padrão ao digitalizar recursos:

`aggregate(layer:='countries', aggregate:='max', expression:=\"code\", filter:=intersects( $geometry, geometry(@parent) ) )`

![image64](images/entries/7666e6f1fd7a95ec3e099c27c6bf9ef6b145c956.jpeg.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://opengis.ch)
### Feição: Função de expressão item_variables dentro de composições
Isso adiciona uma nova função de expressão item_variables quando expressões são usadas dentro de um contexto de composição.

A função aceita um único argumento, o id de um item dentro da composição e retorna um mapa de nome de variável para o valor desse item. Isso permite que você faça coisas como inserir texto em uma etiqueta buscando propriedades de outro item na composição, por exemplo

Inserir escala do mapa em um marcador:

`map_get( item_variables( 'map'),'map_scale')`

Inserir coordenada x do centro do mapa em um rótulo:

`x(map_get( item_variables( 'map'),'map_extent_center'))`

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
## Documentação
### Recurso: Melhorias no processamento de algoritmos
Algoritmos de processamento foram revisados e documentados. Clicar no botão Ajuda abrirá o site do QGIS e mostrará a descrição do algoritmo com documentação e imagens aprimoradas.

![image65](images/entries/ca710bbcb3e67a83217d5894ccccfcb5103b1bf4.png.400x300_q85_crop.webp)

Esse recurso foi financiado por QGIS Grant Proposal

Este recurso foi desenvolvido por [Matteo Ghetta (Faunalia), Alexander Bruy](http://www.faunalia.eu/)
## Simbologia
### Recurso: Visibilidade da camada de símbolo definida pelos dados
Adiciona uma substituição definida por dados para controlar a visibilidade de uma camada de símbolo. Permite aos usuários desativar o desenho de determinadas camadas de símbolos para feições correspondentes.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: salvar e restaurar a rampa de cores usada para renderização de falsar cor de banda única
Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Adicionar Pontos e Polegadas às unidades de símbolos disponíveis
Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Nova ferramenta de botão de rampa colorido
No QGIS 3.0, o tratamento de gradientes de cores melhorou muito por meio de um elemento de botão de gradiente de cores recém-introduzido. As melhorias incluem: - configurações personalizadas de gradiente de cores são lembradas quando os projetos são reabertos - a inversão do gradiente de cores é implementada dentro do elemento, permitindo esta ação em todo o QGIS - acesso rápido a gradientes de cores \"favoritos\" dentro do menu pop-up do elemento - a interface com catálogos (cpt-city e ColorBrewer) agora é muito mais agradável

![image73](images/entries/547ffa26f79435ff28198820bb0d95dc495b4f13.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Re-trabalho de gerenciamento de estilo e atualização
O gerenciamento de estilos recebeu uma grande atualização. As melhorias incluem:
- Um novo sistema de agrupamento de favoritos foi adicionado, o qual o elemento de lista de símbolos usa por padrão
- A etiqueta / smartgroup selecionada no elemento de lista de símbolos agora persiste ao alternar camadas (e entre sessões)
- O elemento de lista de símbolos atualizará a caixa de combinação de etiqueta / smartgroup quando os usuários adicionarem / renomearem / removerem categorias
- Os usuários agora podem etiquetar diretamente, bem como adicionar aos favoritos, símbolos ao salvá-los no banco de dados de estilos
- Para simplificar o gerenciamento de estilos, os grupos foram removidos e totalmente substituídos por etiquetas
- As etiquetas foram integradas na interface de usuário de importação/exportação

![image74](images/entries/bb43cc8a048018b0f54463674ebf2d11bb0abc21.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Suporta a definição de cor e transparência em vários itens para renderizadores de raster
Agora é possível alterar a cor e a transparência de vários valores ao mesmo tempo para os renderizadores de pseudocores de banda única e paletizados. Basta selecionar os valores na lista de valores e clicar com o botão direito para exibir um menu pop-up.

![image75](images/entries/dc60a3f5fdc3a6568e8f3b9bf635066fcde9926d.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Mostrar um controle deslizante alfa no menu suspenso do botão de cor
Permite ajustes rápidos na cor alpha

![image76](images/entries/669437f416c6ef5c18dd87ecdfc52772e0b597c7.png.400x300_q85_crop.webp)

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: ações de barras de ferramentas de extensão de raster dão suporte a renderização falsa cor
Esse recurso foi desenvolvido por Mathieu Pellerin
### Recurso: suporte a transparência para o renderizador de paleta
No QGIS 3.0, agora é possível alterar o valor de transparência para valores exclusivos para o renderizador da paleta.

![image77](images/entries/603b73fbf8ad7db9cdb43689641eb70326c11bbf.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: alongamento automático de varredura ao atualizar a tela
consulte <https://lists.osgeo.org/pipermail/qgis-developer/2016-September/044393.html> continuação sobre a classificação automática de extensão atualizada para pseudocolor raster.

Este recurso foi desenvolvido pela Even Rouault
### Recurso: Controle sobre as margens do conteúdo da anotação
Permite definir margens esquerda / superior / direita / inferior para o conteúdo de uma anotação.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: as anotações podem ser estilizadas usando estilos de símbolo de preenchimento
Isso altera a renderização de quadros de anotação para usar o motor de simbologia do QGIS, o que significa que todos os estilos de preenchimento existentes agora podem ser usados para estilizar quadros de anotação.

Também pinte os efeitos e os parâmetros de símbolo definidos pelos dados.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Renderizador de cluster de pontos
Novo renderizador de símbolo que agrupa pontos próximos em um único símbolo de marcador renderizado. Opcionalmente, um rótulo exibe o número de recursos que foram agregados no único símbolo.

Além disso, algumas melhorias foram feitas no renderizador de deslocamento de ponto, especificamente:
- os pontos agora são atribuídos ao grupo que está mais \"próximo\" deles, em vez de apenas atribuí-los ao primeiro grupo dentro da distância de pesquisa. Em alguns casos, isso estava atribuindo feições a um grupo mais distante, resultando em padrões de grupos menos previsíveis
- pontos individuais agora são mostrados corretamente em seu próprio estado de seleção
- muita limpeza de código + documentação também.

Para desenvolvedores: QgsPointDisplacementRenderer foi dividido em uma nova classe base QgsPointDistanceRenderer virtual pura que lida com a detecção de grupo e agrupamento de pontos. O novo renderizador de grupo reutiliza essa classe base para evitar a duplicação de código.

Consulte o [programa de financiamento](https://north-road.com/qgis-cluster-renderer-crowdfunding/) coletivo para mais detalhes.

![image78](images/entries/a9a26b2c7154f918f8b218c2e01f3b38f599436a.png.400x300_q85_crop.webp)

Este recurso foi financiado por Andreas Neumann, Qtibia Engineering (Tudor Barascu), Karl-Magnus Jönsson, Geonésia (Nicolas Ponzo) e numerosos patrocinadores anônimos adicionais cujas generosas contribuições também são altamente valorizadas!

Este recurso foi desenvolvido por [Nyall Dawson](https://north-road.com/qgis-cluster-renderer-crowdfunding/)
### Matéria: NOVOS ALGORITMOS DE COLORAÇÃO DE MAPAS NO QGIS 3.0
consulte <http://nyalldawson.net/2017/02/new-map-coloring-algorithms-in-qgis-3-0/>

![image79](images/entries/1a507363f0c35065d8c2751e167531b96600d700.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por Nyall Dawson
### Recurso: Nova opção de gradiente de cores de cores \"predefinidas\"
Permite o uso de um gradiente de cores consistindo em uma lista de cores selecionadas. Atualmente, não há como no QGIS classificar um renderizador usando alguma lista de cores selecionada anteriormente. Portanto, você pode modificar as cores manualmente após a classificação, mas isso é difícil se você estiver usando regularmente o mesmo esquema de cores. Basicamente, é como as opções de gradiente de cores do color brewer, mas permitindo que os usuários escolham sua própria lista predefinida de cores para usar (porque Cynthia Brewer não é a única especialista em cores cartográficas!)

![image80](images/entries/ea1e2fe7215ea888b9de00329e230f6b665610a6.png.400x300_q85_crop.webp)

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Permitir que as camadas de símbolos sejam temporariamente desativadas
Adiciona uma nova caixa de seleção na parte inferior das propriedades de cada camada de símbolo que permite controlar se a camada está ativada ou não. Camadas desativadas não são desenhadas, mas são salvas e podem ser ativadas posteriormente. Isso facilita o ajuste da aparência dos símbolos sem precisar excluir totalmente uma camada de símbolo.

![image81](images/entries/555204a38e13852e4717179a9981cb522244613a.png.400x300_q85_crop.webp)

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: estilo fácil de rasters discretos
No QGIS 3.0, o Renderizador Paletizado raster existente foi adaptado para permitir a fácil estilização de camadas raster discretas, como cobertura do solo ou rasters booleanos. Agora, os usuários podem selecionar o renderizador renomeado \"Paletizado/Valores Únicos\" e clicar no botão \"Adicionar Valores Únicos\" para carregar todos os valores raster exclusivos da camada. A estes é atribuída automaticamente uma cor usando o gradiente de cores selecionado.

O cálculo de valor exclusivo é executado em uma linha de segundo plano para manter a interface do usuário responsiva para camadas de varredura grandes (ou remotas). Além disso, os usuários podem adicionar manualmente novas classes conforme desejado e editar o valor de pixel associado para qualquer classe existente. Também é possível excluir várias classes de uma só vez, além de alterar a cor, a transparência e os rótulos de várias classes de uma só vez.

As paletas de cores podem ser carregadas a partir de um arquivo de texto, com suporte aos formatos de tabela de cores ESR clr / GDAL / GRASS. As paletas de cores podem ser salvas em um arquivo de texto clr para compartilhamento.

![image82](images/entries/536a7bce4d526e2d5fbeeb3189de6f60b2d79256.png.400x300_q85_crop.webp)

Este recurso foi financiado por Stéphane Henriod, Satelligence (<http://satelligence.com/>), Bird\'s Eye View (<https://www.birdseyeviewgis.com/>), outros apoiadores anônimos

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Rótulo
### Recurso: Permitir tamanho de letra do marcador em mm / pixels
Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: a barra de ferramentas de etiquetagem personalizada está agora sempre ativada
Graças ao incrível **armazenamento de dados auxiliares** e à tabela unida editável, a personalização manual de etiquetas agora está sempre ativada. Você não precisa mais adicionar campos dedicados em sua fonte de dados para alterar a posição da etiqueta, rotação ou qualquer uma das configurações possíveis para as etiquetas para ativar a barra de ferramentas. **Chega de cópias de fontes de dados somente leitura e rotulagem muito mais rápida!** **Esteja avisado**, as etiquetas são **salvas apenas junto com o seu arquivo de projeto** em um banco de dados sqlite .qgd, ou dentro do arquivo de projeto compactado .qgz se você escolheu esse formato. Não se esqueça de compartilhar esse arquivo .qgd se você quiser compartilhar seu arquivo de projeto.

E para usuários avançados, a maneira antiga de ter campos definidos por dados em sua fonte de dados ainda está lá. Basta defini-los nas propriedades da camada como antes!

![image83](images/entries/546a77b230bf9b0b28bf61bb231b78cbb6bd5b5f.png.400x300_q85_crop.webp)

Este recurso foi financiado pelo [Ministério da Ecologia e Desenvolvimento Sustentável da França](https://www.ecologique-solidaire.gouv.fr/)

Este recurso foi desenvolvido por [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
## Diagramas
### Recurso: propriedades definíveis pelos dados
Adicione suporte para mais propriedades definíveis por dados em diagramas:
- Distância
- Prioridade
- ZIndex
- É um obstáculo
- Mostrar
- Sempre aparece
- Diagrama Inciar Ângulo

Este recurso foi financiado pelo Programa de Subsídio do QGIS

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
## Renderização
### Recurso: suporte a camada ao vivo
O QGIS 3.0 agora suporta camadas ao vivo. Essas camadas são renderizadas novamente em um intervalo de tempo determinado por você, de maneira limpa e sem tremores. As camadas ao vivo são ótimas para rastrear dados em constante mudança, como uma frota de carros, um bando de pássaros para os quais você tem dados de telemetria e assim por diante.

![image84](images/entries/5a9cd3df6f804b903fee30a08f7018887c1d8710.gif)

Este recurso foi desenvolvido pela Kartoza & North Road
### Recurso: Acionar ações de atualização ou camada de camada do sinal NOTIFY do PostgreSQL
Após os efeitos da camada ao vivo, isso permite desencadear ações ou atualização de camada no QGIS somente quando o banco de dados notifica o QGIS que deve fazer alguma coisa. Isso exigirá menos recursos do que a atualização no intervalo, e você pode até codificar um aplicativo de bate-papo no QGIS com isso :)

Consulte <https://vimeo.com/236604742>

<http://oslandia.com/en/2017/10/07/refresh-your-maps-from-postgresql/>

Este recurso foi financiado pela [Aplicação de Subsídio QGIS.org](https://qgis.org)

Este recurso foi desenvolvido por [OSLANDIA - Vincent Mora](https://github.com/vmora)
### Recurso: resultado de rotulagem de cache para evitar redesenhos desnecessários ao atualizar a tela
Essa alteração permite que os resultados da rotulagem sejam armazenados em cache em uma imagem após uma renderização do mapa. Se a imagem de resultado do rótulo em cache puder ser reutilizada para a próxima renderização, ela será evitada, evitando a necessidade de redesenhar todas as camadas que participam do problema de rotulagem e resolvendo a solução de rotulagem. Basicamente, isso significa que ** as atualizações da tela, como resultado de alterações em qualquer camada NON-LABELED, são muito mais rápidas **. (Alterar uma camada que faz parte da solução de rotulagem ainda requer que todas as camadas rotuladas sejam completamente redesenhadas)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Representante de grade para deslocamento de pontos
Renderizador de grade para pontos deslocados

![image85](images/entries/0247dfa555b6a80139f399b69071a2cc9bd278b3.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Muhammad Yarjuna Rohmat (Kartoza)](http://www.kartoza.com)
## Digitalização
### Recurso: Seleção de vértice de intervalo na ferramenta de nó
Esse recurso torna possível selecionar um ** intervalo de vértice** a partir de um recurso.

Ele pode ser ativado pressionando ** Shift + R ** - depois, é necessário clicar no ponto inicial e final dentro de um recurso - isso selecionará todos os vértices entre os dois.

A seleção do intervalo pode ser cancelada a qualquer momento clicando com o botão direito ou pressionando a tecla Esc.

Para curvas fechadas (polígonos), é possível alternar para o caminho "mais longo" ao redor do anel mantendo pressionada a tecla **Ctrl** enquanto clica no ponto final.

![image86](images/entries/b44524fe2864249a334cb7d21fd1a0c1d885ff15.gif)

Este recurso foi financiado pelo [Ministério Francês encarregado da ecologia](https://www.ecologique-solidaire.gouv.fr/)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Recurso: Adicionar opção de valor Z padrão
Criar Geopackages / Shapefiles: agora com a opção de ter valores Z

![image87](images/entries/80e8c78a1b38dfde5120144fac7354e800b9daff.png.400x300_q85_crop.webp)

Esse recurso foi desenvolvido por Alexander Lisovenko / Paul Blottiere
### Recurso: o recurso Mover agora se beneficia com a digitalização avançada
Basta mover uma feição usando a nova ergonomia de "clique - clique" e utilizar o painel de digitalização avançada e o atalho para restringir ângulos, distâncias e XY exato.

Esse recurso foi desenvolvido por Denis Rouzaud
### Recurso: Adicionada funcionalidade de copiar/mover feição para a ferramenta de mapa de mover feição
Isso permite duplicar o recurso e movê-los em um movimento a partir de um recurso selecionado

![image88](images/entries/eea327329365ad80c7fc3363ad0fb455fc9d4335.png.400x300_q85_crop.webp)

Esse recurso foi desenvolvido por Denis Rouzaud
### Recurso: rastreamento com deslocamento
Agora você pode usar a ferramenta de digitalização de traços com um deslocamento, conforme mostrado na imagem anexada.

![image89](images/entries/974604dc8908668c2d727e12975707560cffb493.gif)

Este recurso foi financiado pela [d.b.g. Datenbankgesellschaft mbH](http://www.datenbankgesellschaft.de/)

Este recurso foi desenvolvido por [Martin Dobias](http://www.lutraconsulting.co.uk)
### Recurso: revisão da ferramenta Vértice
A ferramenta Nó (agora renomeada para a ferramenta Vértice) sofreu um retrabalho completo para torná-la mais flexível. Algumas das mudanças mais importantes são:
1. Em vez de exigir que os usuários selecionem primeiro um recurso e, em seguida, editem seus vértices no segundo passo, a ferramenta agora é capaz de trabalhar com vários recursos ao mesmo tempo. Portanto, é fácil selecionar vértices de vários recursos e movê-los ou excluí-los de uma só vez. Se houver necessidade de restringir a seleção de vértices a apenas um recurso específico, é possível selecionar os recursos com a ferramenta de seleção primeiro - a ferramenta de vértices só funcionará com vértices do (s) recurso (s) selecionado (s) nesses casos.
2. Em vez de trabalhar apenas com a camada atualmente selecionada, a ferramenta agora pode trabalhar com todas as camadas que estão no modo de edição ao mesmo tempo. A movimentação de recursos que logicamente pertencem, mas estão localizados em diferentes camadas, ficou muito mais fácil. Ainda assim, a camada atual é respeitada se houver várias opções ao escolher vértices.
3. Os recursos e seus vértices são destacados quando o usuário move o ponteiro do mouse sobre eles, fornecendo um melhor feedback visual.
4. No QGIS 2.x, os vértices eram movidos clicando em um vértice, arrastando-o com o botão esquerdo do mouse ainda pressionado e, finalmente, soltando-os ao liberar o botão do mouse. Esse comportamento foi alterado para a abordagem de "clique-clique", onde o usuário primeiro clica em um vértice para selecioná-lo, depois o arrasta sem ter nenhum botão do mouse pressionado e o solta clicando novamente no destino final. Os argumentos para essa alteração foram os seguintes:
5. é mais fácil posicionar os nós com precisão (não ter que aplicar força ao botão do mouse o tempo todo)
6. ninguém move os nós inadvertidamente
7. é possível cancelar a operação
8. permite deslocar o mapa pressionando a barra de espaço enquanto o nó está sendo movido

Consulte <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/69> para obter mais informações.

![image90](images/entries/c2761555d13be6b8a1893da2bd3240dd6343c9a6.gif)

Este recurso foi financiado por [QWAT](http://qwat.org/)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Ferramenta de vértice: marcadores de ponto médio para adicionar vértices
A ferramenta aprimorada de vértices agora também exibe marcadores extras no ponto médio de segmentos de linha de recursos. Clicar nesse marcador resulta em um novo vértice. A maneira existente de adicionar vértices clicando duas vezes nos segmentos foi mantida.

![image91](images/entries/b47f105d5ea3ecf5176a8296cc386c65bce21da7.gif)

Este recurso foi financiado por [QWAT](http://qwat.org/)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: ferramenta de vértice: linha continua
Ao editar geometrias de segmento de reta com a ferramenta de vértice, mover o mouse em direção ao primeiro ou último vértice exibirá um marcador extra próximo ao ponto final. Clicar no marcador adicionará um vértice no final da geometria.

![image92](images/entries/b355e0701d6b395d25a965cc7d31b9f8acce49d7.gif)

Este recurso foi financiado por [QWAT](http://qwat.org/)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Ferramenta de vértices: suporte para painel digitalizador avançado
O avançado painel de digitalização agora funciona também com a ferramenta de vértices - é possível inserir coordenadas de vértices novos ou existentes no painel, como em outras ferramentas de mapeamento de digitalização.

![image93](images/entries/297f18356a626066332b4c28e13ce4c94bb70166.gif)

Este recurso foi financiado por [QWAT](http://qwat.org/)

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Gestão de dados
### Recurso: Pan de recurso atual em tabela de atributos
![image94](images/entries/2f488f086cb64fb0394d1848b4a41f28f80a2adf.gif)

Esse recurso foi desenvolvido por Marco Hugentobler
### Recurso: Mapa da extensão do CRS nas propriedades do projeto
![image95](images/entries/d56d5d68aff5b7f10999751041490769b79e619d.png.400x300_q85_crop.webp)
### Recurso: Suporte a Armazenamento Auxiliar
Uma nova guia está disponível nas propriedades da camada vetorial para gerenciar o armazenamento auxiliar:

Uma nova ação * Armazenar dados no projeto * está disponível no menu de dados definidos, fornecendo uma maneira fácil de gerenciar dados auxiliares para uma propriedade:

Os dados auxiliares são armazenados em um banco de dados sqlite e gerenciados pelo provedor de dados OGR (em vez do provedor SpatiaLite) para manter o arquivo de banco de dados o menor possível. Esse arquivo de banco de dados (com extensão *.qgd*) é salvo ao lado do arquivo de projeto ou incorporado diretamente no novo formato *.qgz*.

Consulte a [pull request](https://github.com/qgis/QGIS/pull/5086) original e este artigo [que explica mais detalhes](http://oslandia.com/en/2017/10/17/auxiliary-storage-support-in-qgis-3/)

![image96](images/entries/f0fded6f5276d4b7e51b11834bad3d615e2b4f2d.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Paul Blottiere / Oslandia](http://oslandia.com/)
### Recurso: revisão de metadado
O sistema de metadados no QGIS foi revisado. No QGIS 3.0, introduzimos nosso próprio esquema de metadados interno e formalizado, separado do formato de arquivo do projeto QGIS. Apresentamos novos recursos de API para leitura e gravação de metadados para camadas. Separamos a exibição de meta-dados da edição e adicionamos uma nova ferramenta de edição de metadados. Os metadados estão atualmente salvos no arquivo de projeto. Ele também pode ser salvo como um arquivo XML ao lado de camadas baseadas em arquivo ou em um banco de dados sqlite local para camadas remotas (por exemplo, PostGIS).

você pode ler mais sobre as considerações de design adotadas neste trabalho consultando a Proposta de Melhoria do QGIS (QEP) - [QEP-92](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/91)

Observe que esta é a primeira fase no desenvolvimento de uma infraestrutura de metadados completa e compatível com padrões para o QGIS. Estamos buscando financiamento adicional para implementar uma versão mais completa para o sistema de metadados - consulte [este documento](https://docs.google.com/document/d/1twE8J345Sz1rk1z34672eqlEiL2mJT4bZbuF5oRTCoM/edit?usp=sharing) para obter detalhes sobre os futuros pacotes de trabalho planejados que necessitam de financiamento.

A especificação para o esquema de metadados do QGIS está [aqui](https://github.com/qgis/QGIS/blob/master/resources/qgis-resource-metadata.xsd).

O principal financiador para este trabalho foi [The WorldBank/GFDRR](https://www.gfdrr.org) com financiamento de apoio fornecido por [NINA](https://www.nina.no/english).

![image97](images/entries/a26adc99ea62733e65222769095537e3be3fb29a.png.400x300_q85_crop.webp)

Este recurso foi financiado por [WorldBank/GFDRR](http://gfdrr.org)

Este recurso foi desenvolvido por [Kartoza e colaboradores](http://kartoza.com)
### Recurso: diálogo do gerenciador de origem de dados unificado
Um único diálogo unificado para manipular o gerenciamento da origem de dados e o carregamento de camadas.

![image98](images/entries/3d6a40ee709ca4f18d8532291f3cbc97997f1932.gif)

Este recurso foi financiado pelo Boundless

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Recurso: Ferramenta OSM Downloader removida
Removemos a ferramenta de download do OSM que era fornecida nas versões 2.x do QGIS. Recomendamos que você utilize o complemento QuickOSM, que foi portado para o QGIS 3.0.
## Formulários e Widgets
### Recurso: Permitir rótulos de controle para ferramentas de edições individuais
No designer de arrastar e soltar, um clique duplo em um item permitirá controlar se o rótulo deve ser exibido para cada item individualmente.

Esse recurso foi desenvolvido por Matthias Kuhn
### Recurso: Permitir a configuração de botões de recurso de link / desconexão no ferramenta do editor de relações
Esse recurso foi desenvolvido por Matthias Kuhn
### Recurso: visibilidade condicional para guias e caixas de grupo
Isso adiciona uma nova opção de configuração para mostrar ou ocultar abas condicionais e grupos de caixas em arrastar e soltar formulários de designer. A configuração é feita através de um clique duplo na árvore de designer na interface de configuração dos campos. Uma expressão pode ser inserida para controlar a visibilidade.  A expressão  será reavaliado todos os valores na mudança de forma e a aba ou grupo de caixas mostrado / escondido em conformidade.

Esse recurso foi desenvolvido por Matthias Kuhn
### Feição: Elemento de edição padrão mais inteligentes com plugins para selecioná-los
O novo elemento pode dar um ponto sobre quão bem eles poderíamos manipular o tipo de um campo. Lendo o melhor padrão widgets.

Adicionalmente, plugins podem ser adicionadas para escolher um tipo de widget em função de informação externa. Um deles usam uma tabela e PostgreSQL, permitindo para o tipo de elemento específico e configuração a ser usada para cada campo.

Selecionar automaticamente elementos RelationReference para chaves estrangeiras.

Esse recurso foi desenvolvido por Patrick Valsecchi
### Recurso: Restrições de campo podem ser aplicadas ou não
Restrições não aplicadas apenas exibem um aviso ao usuário, mas não impedem o envio da feição. Restrições aplicadas impedem os usuários de enviar feições que não estejam em conformidade. Portanto, agora temos avisos leves! Quaisquer restrições detectadas pelo provedor são sempre aplicadas.

![image99](images/entries/da468dc209eb7e7da3696ee26850af6b9017312c.png.400x300_q85_crop.webp)

Esse recurso foi financiado por OpenGIS.ch

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Adicionar ações de escopo de camada
Na tabela de atributos, há um novo botão para disparar ações que não se baseiam em feições individuais, mas sim em toda a camada. Normalmente, elas executarão ações com base em todas as feições ou na seleção.

Esse recurso foi desenvolvido por Matthias Kuhn
### Recurso: Mostrar valores de campo no autocompletar no modo de filtro de formulário
O autocompletar é atualizado perfeitamente em segundo plano para que a interface gráfica permaneça responsiva e agradável, mesmo se houver milhões de registros na tabela associada.

Agora ele é usado como um elemento de pesquisa para campos de texto, podendo ser visto na janela do navegador se você definir o filtro para um campo de texto, ou se você iniciar a seleção/filtro baseado em formulário selecionando uma camada e pressionando F3.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Adicionar atalhos para aproximar zoom para feições e destacar feições no diálogo de seleção por formulário
Permite navegação e identificação muito rápidas de feições que correspondem aos critérios no formulário

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Adicionar entre/não entre para campos numéricos na seleção por formulário
![image100](images/entries/4bfb34794edbff35e6336c165993278e9a515644.jpeg.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
## Camada legenda
### Recurso: Ação Ocultar Camadas Não Selecionadas
Permite ocultar rapidamente todas as camadas não selecionadas. Isso é muito útil quando você tem um projeto grande e deseja ocultar rapidamente todas, exceto algumas camadas

![image101](images/entries/a8419d6027de9351afa6f8a99700509b24cc7418.png.400x300_q85_crop.webp)

Este recurso foi financiado por [SMEC (Surbana Jurong)](http://www.smec.com/en_au)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Alteração da ergonomia da visibilidade de camadas dentro de grupos
- Marcar/desmarcar um grupo não altera o estado de verificação de seus filhos. Um nó é visível se, e somente se, ele estiver verificado e todos os seus pais também.
- Não existe mais um estado parcialmente verificado para um grupo
- **Ctrl-clique** em um grupo não verificado verificará o grupo e todos os seus descendentes.
- Clicar em uma camada não verificada verificará a camada e todos os seus pais.
- Ctrl-clique em um grupo marcado desmarcará o grupo e todos os seus descendentes.
- Ctrl-clique em uma camada marcada desmarcará a camada e todos os seus pais.
- Essas ações estão disponíveis nos itens de menu de contexto na visualização em árvore.
- Camadas invisíveis porque elas ou seus pais estão desmarcados aparecem esmaecidas.

Este recurso foi desenvolvido pela Even Rouault
## Compositor de mapas
### Recurso: Controle sobre o desenho de linhas horizontais e verticais da grade da tabela do compositor
Agora é possível controlar de forma independente a renderização de linhas horizontais e verticais dos itens de tabela do compositor. Essa flexibilidade adicional expande as possibilidades de estilização deste item diretamente no QGIS.

![image102](images/entries/ac1b2079c9e6c19747322d246d666df7e3c4ac0d.jpg.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Arrastar qpt para o QGIS para criar novo compositor a partir de modelo
Este recurso foi financiado por [SMEC (Surbana Jurong)](http://www.smec.com/en_au)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Permitir personalização do espaçamento entre linhas para rótulos de itens de legenda do compositor
Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Permitir escolha de SRC para itens de mapa
Isso permite que o SRC dos itens do mapa seja diferente do SRC da tela/projeto. Também permite que diferentes itens de mapa tenham diferentes SRCs, por exemplo, um mapa de visão geral pode ser definido com um SRC diferente do mapa principal.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Manter a tecla Shift pressionada ao desenhar uma polilinha/polígono restringe os ângulos das linhas
Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Mais controles definidos por dados
Cores de **moldura** e **fundo** do item Cores **svg** definidas por dados e largura de contorno para itens de imagem do compositor (Especialmente útil quando a imagem está mostrando uma seta para norte!) Títulos de **legenda** e **contagem de colunas** definidos por dados Cores e largura de linha de **barra de escala** definidas por dados

Este recurso foi financiado pelo Programa de Subsídio do QGIS

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Feição: Revisão do Compositor de Mapas
Esta é uma grande reformulação na forma como as composições são gerenciadas no código do QGIS.

Destaques são:
- Uma nova classe QgsLayoutManager que é usada para armazenamento e serialização/desserialização de composições. Um QgsLayoutManager é anexado ao QgsProject. Isso permite que o código principal acesse as composições anexadas a um projeto. Todo o tratamento de composições foi movido do app para o core, facilitando o acesso do servidor (e outros projetos não baseados em app. QField/roam?) às composições do projeto sem recorrer a análises XML frágeis.
- As janelas do compositor são criadas sob demanda e destruídas ao fechar. Isso evita o requisito pesado de criar todas as janelas e widgets do compositor para cada item de compositor individual ao carregar projetos. **Foi o principal motivo pelo qual o carregamento de projetos com composições era tão lento anteriormente**. Agora, as janelas do compositor são criadas apenas quando a janela é aberta e destruídas quando a janela é fechada. Os widgets de configuração de itens do compositor também são criados apenas sob demanda (quando um item é selecionado) em vez de pré-criar todos os widgets.
- Um benefício colateral de destruir as janelas do compositor ao fechar é que **agora não sofremos mais com um bug do Qt** que bloqueava o uso de painéis acopláveis flutuantes nas janelas do compositor. Agora você pode flutuar os painéis de item/composição/etc.! Muito melhor para trabalhar em tela cheia com composições em configurações de vários monitores.
- **API reformulada para trabalhar com compositores através do iface**. Como as janelas do compositor não existem a menos que estejam abertas no momento, todos os métodos do iface para interagir com compositores foram refeitos para deixar claro que eles se aplicam apenas a janelas abertas. Além disso, foi adicionada uma interface de compositor simples que fornece uma API estável para complementos e scripts trabalharem com janelas do compositor. Muito básica por enquanto, mas no futuro poderemos estender com mais ganchos para permitir que os complementos interajam com as janelas do compositor.
- Muitas remoções e limpezas de códigos

Mais informações em <https://north-road.com/qgis-layout-and-reporting-engine-campaign/>

![image103](images/entries/fa298be4fea348f58b9bd2f4bea30f2e7f1c2ee5.png.400x300_q85_crop.webp)

Este recurso foi financiado pelo The Swiss QGIS User Group e muito mais!

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Ferramenta de anáilise
### Recurso: Contagem de valores únicos de raster para processamento
<http://imhere-asia.com/blog/post/qgis-raster-layer-unique-values-count>

Este recurso foi desenvolvido por <http://imhere-asia.com/>
## Processamento
### Recurso: Novo algoritmo para deslocamento de linhas
Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Novo algoritmo para buffers unilaterais
Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Funcionalidade: Adicionar escolha do método de simplificação para simplificar
Esta alteração permite que os usuários escolham qual método usar ao executar o algoritmo de simplificação de geometrias, com opções do algoritmo existente baseado em distância (Douglas Peucker), algoritmo baseado em área (Visvalingam) e aderir à grade.

O Visvalingam em particular geralmente resulta em uma simplificação mais agradável cartograficamente do que os métodos padrão baseados em distância.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: suporte para tipos de geometria de saída em modelos
As entradas de algoritmos filhos do modelo agora são filtradas apenas para aquelas que geram tipos de geometria aplicáveis para a entrada de outro algoritmo filho

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Limiar de ângulo para o algoritmo de suavização
Adicionar opção ao QgsGeometry::smooth para não suavizar segmentos mais curtos do que um determinado limiar ou cantos agudos com um ângulo excedendo um limiar

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Melhor suporte para dimensões Z/M e geometrias curvas
Muitos mais algoritmos agora respeitam os valores Z/M e não descartam essas informações, e adicionalmente muitos algoritmos agora mantêm corretamente geometrias curvas sem a segmentação forçada dessas geometrias.
### Recurso: Algoritmos de análise raster adicionados ao Processamento
Os seguintes algoritmos foram adicionados ao Processamento a partir do complemento Análise Raster:
- Aspecto
- Declividade
- Rugosidade
- Relevo sombreado
- Relevo

Agora esses algoritmos podem ser usados em scripts, modelos e para processamento em lote.

![image104](images/entries/f5980f4840b9c822e5a228ec03da59168cd9c5e9.png.400x300_q85_crop.webp)

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Novo algoritmo para extrair nós específicos
Este algoritmo permite extrair nós específicos de geometrias. Por exemplo, você pode extrair o primeiro ou o último nó na geometria.

O algoritmo aceita uma lista separada por vírgulas de índices de nós para extrair, por exemplo, 0 = primeiro nó, 1 = segundo nó, etc. Índices negativos podem ser usados para extrair nós a partir do final da geometria. Por exemplo, -1 = último nó, -2 = penúltimo nó.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Expor estatísticas zonais do complemento Estatísticas zonais na caixa de ferramentas
Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Adicionar um algoritmo de execução SQL do SpatiaLite
Esse recurso foi desenvolvido por Mathieu Pellerin
### Recurso: Novo algoritmo para estender linhas
Permite estender linestrings por uma distância definida no início e no final da linha

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Novo extrato por algoritmo de expressão
Filtra uma camada de entrada por expressão

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Adicionar importação para algoritmo do SpatiaLite
Esse recurso foi desenvolvido por Mathieu Pellerin
### Recurso: Algoritmos de interpolação
Expor interpolação IDW e TIN do complemento Interpolação na caixa de ferramentas

O complemento Interpolação foi removido como resultado

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Novo algoritmo para calcular geometria por expressão
Este algoritmo atualiza geometrias existentes (ou cria novas geometrias) para feições de entrada através do uso de uma expressão do QGIS. Isso permite modificações complexas de geometria que podem utilizar toda a flexibilidade do mecanismo de expressão do QGIS para manipular e criar geometrias para feições de saída.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Algoritmo de aderir geometrias à camada
Portar o complemento Aderência de Geometria para o processamento

O algoritmo de aderir geometrias permite aderir a outros tipos de camada, suporta camadas de ponto/linha

O algoritmo de aderir à camada aceita um parâmetro de modo. Com uma nova opção para preferir aderir ao ponto mais próximo na geometria. O comportamento antigo era preferir aderir aos nós, mesmo que um nó estivesse mais distante da geometria de entrada do que um segmento. A nova opção permite aderir geometrias ao ponto mais próximo, independentemente de ser um nó ou segmento.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Novo tipo de entrada para expressões
Isso adiciona um novo tipo de entrada para entradas de expressão. As entradas de expressão podem ser vinculadas a uma camada pai para que o construtor exiba os campos e variáveis de camada corretos.

Ele foi projetado para ser usado quando um algoritmo requer especificamente uma expressão, por exemplo, Selecionar por Expressão e Extrair por Expressão.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: SplitWithLines
Renomear o algoritmo SplitLinesWithLines para SplitWithLines Aceitar polígono como entrada também Usar apenas linhas selecionadas para dividir (se o processamento estiver configurado para usar apenas a seleção) Emitir mensagem de log se tentar dividir multigeometrias Atualizar ajuda

Este recurso foi desenvolvido por Bernhard Ströbl
### Recurso: Algoritmo do polo de inacessibilidade
Implementa um algoritmo de processamento para calcular o polo de inacessibilidade para uma superfície, que é o ponto interno mais distante da fronteira da superfície. Esta função usa o algoritmo 'polylabel' (Vladimir Agafonkin, 2016), que é uma abordagem iterativa garantida para encontrar o verdadeiro polo de inacessibilidade dentro de uma tolerância especificada. Tolerâncias mais precisas exigem mais iterações e demoram mais para calcular.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Extrair por atributo pode extrair para valores nulos/não nulos
Adiciona suporte para filtragem onde um valor de atributo é nulo ou não nulo

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Algoritmo de criação de índice de atributos
Permite a criação de um índice em um atributo em uma camada para uma filtragem baseada em atributos mais rápida

O suporte depende do provedor de dados subjacente para a camada

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Novo algoritmo \'descartar geometrias\'
Simplesmente remove quaisquer geometrias de uma camada de entrada e retorna apenas as feições com atributos

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Novo algoritmo universal \'estatísticas básicas para campo\'
Substitui os algoritmos existentes \'Estatísticas básicas para campos numéricos\' e \'Estatísticas básicas para campos de texto\' e adiciona suporte para campos de data/hora/data-hora.

Ter um único algoritmo unificado permite modelos mais flexíveis onde o tipo de campo pode não ser conhecido com antecedência.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Migrar o complemento de mapa de calor para algoritmo de Processamento
Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Novo algoritmo para ortogonalizar geometrias
Recurso: Algoritmos de análise de rede

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Algoritmos de análise de rede
adiciona algoritmos de caminho mais curto e área de atendimento ao Processamento

também permite calcular o caminho mais curto de um ponto para todos os pontos em uma camada, ou de todos os pontos em uma camada para um ponto final. E criando áreas de atendimento para todos os pontos em uma camada.

O complemento Roadgraph foi removido como resultado.

Esse recurso foi desenvolvido por Alexander Bruy
### Feição: Exportar modelos de processamento como PDF/SVG
![image105](images/entries/0ad81df99f01b91d2421263ad35fdc4430c483e0.jpg.400x300_q85_crop.webp)

![image105](images/entries/0ad81df99f01b91d2421263ad35fdc4430c483e0.jpg.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Novo algoritmo para truncar tabelas
Exclui irrevogavelmente todas as feições de uma tabela\... use com cuidado!

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Adicionada a opção 'tratamento de feições inválidas'
Esse recurso foi desenvolvido por Victor Olaya
### Recurso: Algoritmo para corrigir geometrias inválidas usando a implementação nativa makeValid()
Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Adicionar pesquisa ao diálogo Obter Scripts e Modelos
Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Algoritmo de centróide genérico
Algoritmo de centróide refeito que lida com camadas não poligonais

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Algoritmo Extrair nós aprimorado
O algoritmo Extrair nós agora salva o índice do nó, a distância ao longo da linha e o ângulo no nó

Este recurso foi financiado por  Andreas Neumann

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Novo algoritmo para transladar (mover) pontos
Permite que as geometrias sejam deslocadas por um deslocamento x/y

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Janela do modelador de processamento aprimorada
A janela do modelador de processamento recebeu muita atenção para este lançamento. As melhorias incluem: - controles de zoom na barra de ferramentas da janela - personalização da localização dos painéis de entradas e algoritmos - os painéis agora podem flutuar acima da janela de processamento

![image106](images/entries/d7d74d9113516f51289380755f1862324c83feb5.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Novo algoritmo de relatório de valores únicos raster
Um novo algoritmo foi adicionado ao processamento que retorna a contagem e a área de cada valor único dentro de uma camada raster fornecida.

![image107](images/entries/096af77b050265c85d7ee203c2ab4d974b8be126.jpg.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Remover provedor TauDEM do Processamento principal
Nós removemos o provedor TauDEM do processamento.

![image108](images/entries/c48a25965a147b866502d10771bea3e831a4d28e.jpeg.400x300_q85_crop.webp)
### Recurso: baixar um arquivo do processamento
Recurso: Baixar um arquivo do Processamento. Consultar uma API remota para obter um GeoJSON

Esta funcionalidade foi desenvolvida por [Etienne Trimaille](https://github.com/Gustry)
### Recurso: Algoritmo de pontos otimizados ao longo da geometria
Também suporta geometrias poligonais, lida com geometrias nulas e registra o ângulo da linha original junto com a distância para cada ponto.

![image109](images/entries/9b24dc337e4896a8be9b0e651e32b3dc9cb11593.png.400x300_q85_crop.webp)

Este recurso foi financiado por  Andreas Neumann

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Algoritmo de ordenação por expressão
Este recurso foi financiado por [DFAT/DMI](http://dfat.gov.au/pages/default.aspx)

Este recurso foi desenvolvido por [Etienne Trimaille (Kartoza)](http://www.kartoza.com)
## Opções de aplicativo e projeto
### Recurso: Novo formato de arquivo de projeto compactado .qgz
Há muito tempo na lista de correio dos desenvolvedores, discutimos sobre um contêiner armazenando o arquivo xml e outros recursos. Isso agora é possível, embora permaneça opcional. O recurso de armazenamento auxiliar tira proveito disso armazenando o banco de dados sqlite .qgd associado. Esperamos que nas próximas versões haja suporte para incorporar outros recursos como SVG, gradientes de cores, fontes de dados, imagens, etc\...

![image110](images/entries/b954811defffce51a7375ae24c640e0d1dcf88da.png.400x300_q85_crop.webp)

Este recurso foi financiado pelo [Ministério da Ecologia e Desenvolvimento Sustentável da França](https://www.ecologique-solidaire.gouv.fr/)

Este recurso foi desenvolvido por [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
### Recurso: Adicionar suporte para perfis de usuário
Todas as configurações/complementos do usuário, etc., agora são carregados do local de dados do aplicativo para cada plataforma e não mais de .qgis3/2. As configurações e complementos em cada perfil agora estão isolados uns dos outros.

Isso permite diferentes configurações de tempo de execução dependendo do que o usuário precisa, p.ex. teste, produção, demonstração, etc

O menu de perfil permite alternar entre perfis ou criar novos.

![image111](images/entries/82d90b2a02b84584279b5e2b75774631a0cd4a44.jpeg.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nathan Woodrow](https://github.com/NathanW2)
## Navegador
### Recurso: Arrastar e soltar camadas da vista em árvore de camadas para a doca do navegador
Torna mais fácil, p.ex., armazenar suas camadas temporárias no PostGIS

Esta funcionalidade foi desenvolvida por Martin Dobias
### Recurso: Aplicativo QGIS Browser autônomo removido
Removemos o aplicativo QGIS Browser autônomo que vinha com o QGIS 2.x. Este aplicativo tinha baixa adesão dos usuários e representava uma sobrecarga de manutenção com a qual não desejamos continuar na base de código 3.0.
## Provedores de dados
### Recurso: Novo diálogo unificado 'adicionar camada'
Agora você pode usar um único diálogo para adicionar uma enorme variedade de formatos de dados ao QGIS.

![image114](images/entries/d81a5fba0df198b53ef60293ade556125499e5e8.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it)
### Feição: GeoPackage
- o processamento usa pkg por padrão
- salvar como usa pkg por padrão
- criar nova camada usa pkg por padrão
- navegador arrastar e soltar para importar camadas

Este recurso foi desenvolvido por Alessandro Pasotti
### Recurso: Suporte a todos os formatos raster graváveis por GDAL para o diálogo 'Salvar como' em camadas raster
Esta funcionalidade foi desenvolvida por Nyall Dawson
### Recurso: Suporte a geometrias Z/M em gpkg, spatialite e provedor de camada de memória
Suporte para dimensão Z e valores M foi adicionado ao provedor de camadas gpkg, spatialite e de memória do QGIS. A opção de adicionar dimensões Z e M também foi adicionada aos diálogos "criar nova camada"

![image115](images/entries/63c518b689c749b106944c9d48826abba90887f0.jpg.400x300_q85_crop.webp)

Este recurso foi financiado por [grupo QWAT, http://www.imhere-asia.com/](http://www.qwat.org)

Este recurso foi desenvolvido por Mathieu Pellerin, Alexander Bury, Paul Blottiere
### Recurso: Manipulação de restrições únicas e não nulas
Detecção automática de restrições de unicidade e não nulas do lado do provedor implementada para os provedores postgres, spatialite, ogr

Restrições de unicidade e não nulas do lado do cliente podem ser definidas no QGIS.

Restrições de unicidade são aplicadas no formulário de atributos

Esse recurso foi financiado por OpenGIS.ch

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Integração com o GeoNode
[GeoNode](http://geonode.org) é um sistema de gerenciamento de conteúdo geoespacial de código aberto que facilita a publicação de dados geoespaciais na web. O QGIS 3.0 inclui nova funcionalidade que permitirá adicionar muito facilmente uma instância do GeoNode à árvore do navegador e adicionar quaisquer camadas desse site ao seu projeto como WMS, WFS ou XYZ. Não há necessidade de pesquisar tentando descobrir pontos de extremidade WMS/WFS, o QGIS fará tudo por você. Ao usar camadas WMS e XYZ Tiled, o estilo da camada GeoNode publicada será usado.

Se a instância do GeoNode usar o backend do QGIS Server em vez de um backend do GeoServer, você poderá copiar e colar estilos do servidor e aplicá-los à sua camada local para que sua camada WFS seja renderizada exatamente como no servidor (como mostrado no GIF animado aqui).

Há também vinculações (bindings) em Python para que você possa adicionar camadas do GeoServer ao QGIS a partir de seus complementos. Se você estiver interessado em executar seu próprio GeoNode com o backend do QGIS Server, consulte [este site](https://github.com/kartoza/kartoza-rancher-catalogue/blob/master/README.md) para obter detalhes sobre como fazer isso usando docker e rancher.

![image116](images/entries/8f23a63a25a4ad14c8a35ccf52029aa8f8c96379.gif)

Este recurso foi financiado por [WorldBank/GFDRR](https://www.gfdrr.org)

Este recurso foi desenvolvido por [Kartoza](http://kartoza.com)
### Recurso: Detectar valores padrão literais para o provedor spatialite
Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Criar suporte a índice de atributos para o provedor spatialite
Permite a criação de índices de atributos para camadas spatialite

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Funcionalidade: Adicionar suporte para matrizes
Suportado por postgres, spatialite

Esse recurso foi desenvolvido por Patrick Valsecchi
### Recurso: Suporte a HStore no provedor de dados PostGIS
### Recurso: Adicionar descoberta automática de relações para PostgreSQL
Esse recurso foi desenvolvido por Patrick Valsecchi
### Funcionalidade: Dependências de dados entre camadas
Isso permite declarar dependências de dados entre camadas. Uma dependência de dados ocorre quando uma modificação de dados em uma camada, não por manipulação direta do usuário, pode modificar dados de outras camadas. Este é o caso, por exemplo, quando a geometria de uma camada é atualizada por um gatilho (trigger) de banco de dados após a modificação da geometria de outra camada.

Esta funcionalidade foi desenvolvida por Hugo Mercier
### Recurso: exportação dxf: suporte a reprojeção
Esta funcionalidade foi desenvolvida por Juergen E. Fischer
### Recurso: Carregar/salvar estilo no banco de dados para GPKG e Spatialite
Este recurso foi desenvolvido pela Even Rouault
### Recurso: Manipulação aprimorada de valores padrão
Melhora a manipulação de padrões (incluindo cláusulas padrão do provedor, padrões literais e padrões de expressão do QGIS) e lida automaticamente com restrições de valores únicos em camadas

Quaisquer campos com restrições de valores únicos terão a garantia de ter um valor único para o campo.

Isso também significa que após determinadas operações de edição (por exemplo, copiar, colar, dividir feições, etc.), os atributos serão agora definidos para o seu valor padrão, se aplicável.

Esta funcionalidade foi financiada por Canton of Zug e pelo projeto QGEP

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
## QGIS Server
### Recurso: Reformulação do QGIS Server
Como você deve saber, o QGIS está saltando para uma nova versão principal (sim!). Isso foi necessário devido à necessidade de mudar para o Python 3, Qt5, mas também porque precisávamos quebrar a API do QGIS em vários lugares. (<http://blog.qgis.org/2016/02/10/qgis-3-0-plans/>)

Há um ano, um pequeno troll da Suíça tocou o sino sobre a forte necessidade de cuidar da base de código do servidor. De fato, a API estava bloqueada por alguns métodos antigos do QGIS Server. Em suma, o QGIS Server estava reanalisando (reparsing) o arquivo de projeto qgs à sua própria maneira e criou dependências com partes do QGIS que precisávamos descartar.

Como terceirizar a base de código do servidor não era uma opção, tivemos que refatorá-la. As partes envolvidas decidiram se engajar em um sprint de código na cidade de Lyon, França, dedicado a compartilhar sua visão, planejar o trabalho e, finalmente, fazer acontecer o seguinte:

Refatoração de alto nível

Todos os serviços (WMS GetMap, WFS GetFeature, GetLegendGraphics, WCS, GetPrint, etc.) foram reescritos. Alguns como o WMS foram totalmente reescritos. Parabéns aos desenvolvedores!

Novas feições
- Renderização multi-thread como na área de trabalho
- Uma nova opção para confiar nos metadados da camada e, assim, acelerar o carregamento do projeto
- Suporte a WFS 1.1 <https://github.com/qgis/QGIS/pull/5297>
- Ligações completas do Python para a API do servidor
- Serviços do servidor como complementos como provedores

Tarefas profundas, complexas e pouco recompensadoras
- Remover todas as chamadas únicas
- Cortar todas as dependências para o antigo analisador de arquivos do projeto QGIS
- Minimizar as dependências para a biblioteca GUI. Como as fontes são necessárias para renderizar mapas, não era viável removê-las totalmente.

Tarefas de infraestrutura
- Construa uma plataforma de conformidade OGC e integre-a a uma plataforma de integração contínua. Os relatórios de conformidade agora são enviados para tests.qgis.org
- Adicionar testes unitários... e mais testes unitários novamente
- Submeter o QGIS Server a testes de estresse contra falhas de segurança (injeções SQL e outros ataques maliciosos)
- Iniciar a criação de perfis (profiling) e benchmarking de desempenho. Este trabalho ainda precisa de um pouco de dedicação — e financiamento — para ser concluído

Uma apresentação foi realizada no FOSS4G-EU em julho.

Esta funcionalidade foi financiada por doadores do QGIS.ORG
### Feição: Possibilidade de segmentar informações de geometria da feição em servidor
Muitos clientes web não conseguem exibir arcos circulares em geometrias. Para permitir que tais clientes ainda exibam a geometria de uma feição (p.ex. para destacar a feição), foi introduzida uma nova opção do QGIS Server por projeto (Menu "Projeto" -> "Propriedades do Projeto" -> "QGIS Server") para segmentizar a geometria antes de enviá-la ao cliente em uma resposta GetFeatureInfo.

![image117](images/entries/c6e36e36b5dc6fb0f5534ef11cb773781db4bf8c.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Kanton of Zug](https://geo.zg.ch/)

Este recurso foi desenvolvido por [Marco Hugentobler](https://www.sourcepole.ch/)
## Complementos
### Recurso: Remover o status de confiável do Gerenciador de Complementos
<https://github.com/qgis/QGIS/pull/5272>
### Recurso: Edição offline: Adicionar sinalizador (flag) para copiar apenas as feições selecionadas
Isso estende as possibilidades de edição offline para trabalhar apenas em um subconjunto de camadas grandes

Esta funcionalidade foi financiada por DB Fahrwegdienste GmbH

Esse recurso foi desenvolvido por Matthias Kuhn
### Funcionalidade: GDALTools foi movido para Processamento
O complemento GDALTools foi removido.

Todas as funções disponíveis anteriormente através do complemento GDALTools foram movidas para a infraestrutura de Processamento do QGIS, permitindo o uso dessas ferramentas em scripts, modelos e sua execução em processos em lote. Adicionalmente, atualizamos os algoritmos com novos parâmetros introduzidos nas versões mais recentes do GDAL e melhoramos a interface/experiência de usuário (UI/UX) geral ao expor alguns parâmetros avançados, como opções de criação, configurações de valores NODATA, etc.

![image118](images/entries/ee1c51737225b6dac80a044f272319534fee2832.png.400x300_q85_crop.webp)

Esse recurso foi desenvolvido por Alexander Bruy
### Funcionalidade: permitir a instalação de complementos a partir de pacotes ZIP locais
Agora é mais fácil instalar complementos manualmente sem ter que descompactá-los manualmente no diretório do perfil do usuário.

![image119](images/entries/b0311613cf73564f4dc104772abfab551c391dad.jpg.400x300_q85_crop.webp)

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Complementos podem fornecer uma ajuda personalizada na janela de Expressão
Complementos que fornecem expressões podem adicionar uma ajuda personalizada feita com strings HTML.

![image120](images/entries/ef610ef1efd507e9bf0ee905d8f8d24a40c753e5.png.400x300_q85_crop.webp)

Este recurso foi financiado por [DFAT/DMI](http://dfat.gov.au)

Este recurso foi desenvolvido por [Etienne Trimaille (Kartoza)](http://www.kartoza.com)
## Programabilidade
### Recurso: Atualização de classe de geometria
Houve uma reformulação importante das classes de geometria no QGIS. As classes antigas foram renomeadas (conforme a tabela abaixo). As novas classes de geometria preservarão adequadamente os atributos Z e M, se presentes.

Referências [https://github.com/qgis/qgis3.0\_api/issues/11](https://github.com/qgis/qgis3.0\_api/issues/11)

Isso finalmente traz de volta um estado consistente de nomenclatura dentro da API de geometria
### Renomear
| QGIS 2 | QGIS 3 |
| --- | --- |
| QgsPolygon | QgsPolygonXY |
| QgsMultiPoint | QgsMultiPointXY |
| QgsMultiPolyline | QgsMultiPolylineXY |
| QgsMultiPolygon | QgsMultiPolygonXY |
| QgsPolygonV2 | QgsPolygon |
| QgsMultiPointV2 | QgsMultiPoint |
| QgsMultiPolylineV2 | QgsMultiPolyline |
| QgsMultiPolygonV2 | QgsMultiPolygon |

Veja também <https://github.com/qgis/QGIS/pull/5491>

Esse recurso foi desenvolvido por Matthias, Nyall e outros
### Recurso: Gerenciador de tarefas
Introduz uma infraestrutura para criar tarefas em segundo plano, com as quais se interage através de um gerenciador centralizado

Adiciona novas classes: - QgsTask. Uma interface para tarefas em segundo plano de longa execução - QgsTaskManager. Manipula grupos de tarefas - também disponível como um membro de QgsApplication para rastrear tarefas em toda a aplicação

Adicionar o método simples em Python QgsTask.fromFunction para criação de tarefas a partir de uma função sem precisar criar uma subclasse QgsTask

Suporte para tarefas pendentes

O cancelamento de  uma tarefa da qual os outros dependem conduz que todas essas outras tarefas também sejam canceladas.

Adicionar manipulação de camadas dependentes do gerenciador de tarefas

Se uma tarefa tiver camadas dependentes que estão prestes serem removidas, a tarefa será automaticamente cancelada

QgsTasks pode ter subtarefas

Agora, um QgsTask pode ter subtarefas QgsTasks chamado por conjunto QgsTask::addSubTask. Subtarefas podem ter seus próprios conjuntos de tarefas dependentes.

As subtarefas não são visíveis para os usuários e os usuários só vêem o progresso geral e o status da tarefa principal.

Isso permite a criação de tarefas que são construídas com muitas tarefas de componente menores. O gerenciador de tarefas ainda vai lidar de disparar e programar as subtarefas, portanto, por exemplo, as subtarefas podem ser executadas em paralelo (se suas dependências permitirem isso).

As subtarefas podem em si ter subtarefas.

Esse alteração foi designada para permitir que conceito de processamento de algorítimos e algorítimos de modelador seja traduzido diretamente para a arquitetura do gerenciador de tarefas.

Este recurso foi financiado pelo Programa de Subsídio do QGIS

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: API para permitir arrastar e soltar (drag'n'drop) de itens personalizados do navegador
As implementações de QgsDataItem podem fornecer hasDragEnabled(), mimeUri() e a implementação de QgsCustomDropHandler para lidar com o soltar (drop) de itens personalizados.

Esta funcionalidade foi desenvolvida por Martin Dobias

{{<content-end >}}
