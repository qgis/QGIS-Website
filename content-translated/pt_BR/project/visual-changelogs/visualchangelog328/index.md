---
HasBanner: false
draft: false
releaseDate: '2022-10-21'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.28
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.28{#changelog328 }
![image1](images/projects/19a3cf4af4fcad7ecec62560b72067b903097054.png)

Data de lançamento: 21-10-2022

O QGIS 3.28 Firenze apresenta várias atualizações de recursos, modificações de UX, melhorias de usabilidade e integração aprimorada com vários serviços proprietários e back-ends de dados. Ele também introduz os recursos há muito esperados fornecidos por lançamentos anteriores na versão de suporte de longo prazo, conforme descrito no [Roteiro do QGIS](https://www.qgis.org/en/site/getinvolved/development/roadmap.html).

A tela inicial apresenta um mapa raro e extraordinário de 1847 de Firenze, ou Florença, Itália, de Giuseppe Molini. Este mapa magnificamente gravado foi originalmente desenhado em 1731 pelo arquiteto florentino Ferdinando Ruggieri. Orientado para o sul, o mapa cobre o antigo centro murado de Florença, que se estende em ambos os lados do rio Arno. O quadrante superior direito apresenta o símbolo do lírio de Florença. Embora impresso em 1847, este mapa foi preparado no estilo do século XVII por gravura em chapa de cobre em papel grosso. Firenze em 1847 estava à beira da transformação política. Um ano após a produção deste mapa raro, o Grão-Duque da Toscana, respondendo às manifestações políticas em Florença, concedeu à Toscana sua primeira constituição.

Para um tour rápido por todas as novas funcionalidades introduzidas, você pode assistir ao vídeo de destaques no YouTube em <https://youtu.be/IEkOhQezQMk>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/IEkOhQezQMk" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Gostaríamos também de estender um grande agradecimento aos desenvolvedores, documentadores, testadores e às muitas pessoas que voluntariam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://qgis.org) e dê uma ajuda!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes e pequenas, para o projeto pode ser vista na nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa página de membros mantenedores para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa dos patrocinadores atuais é fornecida abaixo — muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" >}}

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - na verdade, queremos incentivar as pessoas em todo o mundo a usá-lo, independentemente de seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Mudanças Incompatíveis
### Recurso: Remover a retrocompatibilidade de projetos para simbologia com o QGIS 3.16 e anteriores
Versões anteriores do QGIS gravavam quantidades significativas de objetos de compatibilidade na estrutura XML de arquivos de projeto para manter a retrocompatibilidade de simbologias, permitindo que arquivos de projeto fossem abertos com o QGIS 3.16 e anteriores. Essa compatibilidade foi removida de versões futuras, proporcionando otimizações significativas na estrutura do arquivo de projeto.
## Temporal
### Função: Adiciona suporte a gerenciador temporal para camadas WMTS com a dimensão TIME
Este aprimoramento expõe quaisquer dimensões de \"tempo\" do WMTS para uso na estrutura temporal, incluindo permitir que essas camadas sejam animadas e controladas por meio do controlador temporal.

Quando detectamos uma dimensão temporal em uma camada WMTS, não a expomos mais da mesma forma que outras dimensões não temporais. O painel de navegação não mostra os valores das dimensões, e adicionar a camada por meio do Gerenciador de Fonte de Dados não solicita mais que o usuário escolha entre os valores de tempo disponíveis. Em vez disso, essas camadas são indicadas com um novo ícone de \"camada raster com suporte a tempo\" e são adicionadas a um projeto sem que o usuário precise especificar um valor de tempo.

Assim como uma camada WMS(T), quando uma camada WMTS com dimensão temporal habilitada é adicionada ao projeto, ela usará o modo temporal \"automático\" por padrão, o que significa que a camada seguirá o intervalo de tempo atual do controlador temporal por padrão. O usuário pode optar por mostrar um valor de tempo estático específico para a camada através da página de propriedades temporais da camada, desmarcando \"Controle Temporal Dinâmico\" e escolhendo um intervalo de tempo disponível específico na opção \"Data predefinida\".

Isso deve unificar a experiência do usuário para que o uso de camadas habilitadas para tempo WMTS seja essencialmente idêntico ao uso de camadas WMS(T).

![image3](images/entries/8f0a6c8e4850886732633ab76d5873dffd7746c4.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Ferramentas de mapa
### Função: Permite seleção em feições tile layers vetoriais
Foi adicionado suporte para selecionar feições de camadas de mosaicos vetoriais, o que permite que os usuários usem as ferramentas de seleção padrão baseadas em mapa para selecionar interativamente feições dessas fontes.

Quanto uma camada vetorial tile layer tem uma seleção, o usuário pode:
- Copiar as feições e colar elas em outras camadas, ou colar elas em uma camada de rascunho
- Usar outras ferramentas (que não sejam de edição) que operam em seleções, como \"aproximar para feições selecionadas\"/\"deslocar para feições selecionadas\"

As seleções podem ser feitas usando qualquer uma das ferramentas de seleção baseadas em mapas interativos, por exemplo. selecione por retângulo, à mão livre, polígono ou raio. Todos os atalhos que se aplicam às seleções de vetor para adicionar/subtrair/interseccionar seleções também se aplicam.

A seleção de feições é feita usando o nível de zoom de mosaico da tela, e as feições selecionadas nesse nível de zoom persistem mesmo se o usuário alterar a escala do mapa para outro nível de zoom de mosaico vetorial. Isso significa que o usuário pode aproximar e selecionar uma feição pequena/detalhada, depois afastar e ainda ver a feição selecionada no mapa.

Este recurso foi financiado por Toitū Te Whenua Land Information New Zealand

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Interfaçe de usuário
### Recurso: UX baseada em janela exclusiva para o gerenciador de fonte de dados
O diálogo do gerenciador de fonte de dados agora é SEMPRE não modal, e as opções para configurá-lo como tal foram removidas. O diálogo agora funciona exatamente como outras janelas do tipo \"gerenciador\" no QGIS, como o gerenciador de estilos ou o gerenciador de leiaute.

O gerenciador de fonte de dados passará a ser tratado como sua própria janela, que é trazida para o primeiro plano sempre que o botão Gerenciador de Fonte de Dados for pressionado.

![image4](images/entries/9bbc312e9b1362ae660a9719c910ab209d3e8a55.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar a ação Mostrar na Tabela de Atributos ao menu de contexto do botão direito dos símbolos de classe da legenda
Uma nova ação \"Mostrar na Tabela de Atributos\" foi adicionada ao menu de contexto do botão direito dos símbolos de classe da legenda na tabela de conteúdos. Isso permite que os usuários abram a tabela de atributos com um filtro aplicado para corresponder apenas às feições relevantes para um grupo de símbolos específico. Isso proporciona uma melhoria significativa de desempenho para determinados conjuntos de dados, como grandes camadas vetoriais carregadas de uma fonte remota.

![image5](images/entries/8b43481bcab479b040b0a5ac5400ddc89c77dd0a.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Adicionar configuração para ocultar valores NULL no resultado da identificação
O utilitário \"Identificar Feições\" agora oferece a capacidade de ocultar valores NULL dos resultados retornados

![image6](images/entries/f0c7217db5f0104999a3d87c2229010dcc62cb50.gif)

Este recurso foi financiado por [Camptocamp](https://www.camptocamp.com/)

Este recurso foi desenvolvido por [Ismail Sunni](https://github.com/ismailsunni)
## Simbologia
### Recurso: Permitir controle sobre o marcador de localização GPS
Uma nova página geral de opções de GPS foi introduzida, incluindo novas configurações para controlar o símbolo de marcador usado para a localização GPS atual e se esse símbolo deve ser rotacionado para corresponder à direção do GPS.

![image7](images/entries/411b2d3b0f1b180857eda6d4e0c73144f1aeee57.gif)

Este recurso foi financiado por Tiwi Resources, Bush Heritage, Australian Wildlife Conservancy

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionados novos formatos de marcadores de elipse
Os estilos de símbolo para o tipo de marcador de elipse agora incluem tipos de formas adicionais para:
- Pentágono
- Hexágono
- Octógono
- Terceiro Círculo
- Quarto de Círculo
- Estrela

![image8](images/entries/3e749b405f10a24f95665cd0ad3e1ea0f199811b.webp)

Este recurso foi financiado por North Road

Este recurso foi desenvolvido por [ZayneTomlins](https://github.com/ZayneTomlins)
## Rótulo
### Recurso: Adicionar suporte para HTML em negrito/itálico/tamanho de fonte e família de fontes à rotulagem
O suporte para tags de formatação HTML adicionais foi adicionado para uso na rotulagem (e em todos os outros lugares onde o renderizador de texto é usado).

As tags suportadas incluem especificamente:
- família da fonte
- tamanho da fonte
- negrito
- itálico

![image9](images/entries/b49f780e98b4276b76cf3022b34da26dd4ed9d1f.webp)

Este recurso foi financiado pelo grupo de usuários suíço do QGIS

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar opção para usar unidades absolutas para a altura da linha
Anteriormente, a altura da linha era sempre definida em múltiplos do espaçamento de linha do texto; no entanto, agora é possível usar unidades absolutas para a altura da linha (útil em contextos onde tamanhos de texto mistos são usados em um único documento).

![image10](images/entries/b413c593933bc197886a97919ae015880e119aa7.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Malha
### Recurso: Adicionar opção para recarregar propriedades temporais da camada de malha
Uma opção \"Sempre obter o tempo de referência da fonte de dados\" foi adicionada para camadas de malha que, quando marcada, garantirá que o tempo de referência seja recarregado da fonte de dados, e cada vez que a camada for recarregada ou o projeto reaberto, as propriedades de tempo serão atualizadas do arquivo automaticamente.

Em versões anteriores, quando um arquivo de camada de malha tinha um tempo de referência e uma extensão de tempo que mudavam, as propriedades de tempo da camada não eram atualizadas quando a camada do projeto era recarregada, e o usuário precisava navegar manualmente para o recurso \"Recarregar do provedor\" na aba temporal das propriedades da camada.

![image11](images/entries/8bf480abed6701e5535110f8069ba1f63ecf2de4.gif)

Este recurso foi desenvolvido por [Vincent Cloarec](https://github.com/vcloarec)
## Feições 3D
### Recurso: Efeito 3D de Oclusão de Ambiente
Um novo efeito de oclusão de ambiente está disponível para renderização de dados em vistas 3D, o que é útil para melhorar a percepção de profundidade dos dados em 3D. Este é um efeito de pós-processamento e pode até ser combinado com iluminação de cúpula ocular (EDL) para resultados bastante interessantes. Uma simplificação excessiva do efeito é que as feições que não são visíveis para a câmera são usadas para texturizar e escurecer elementos vizinhos, com o benefício de melhorar o contraste, a definição de feições e a diferenciação.

Há um novo item para controlar o estado da Oclusão de Ambiente no menu de configuração para vistas 3D, bem como parâmetros extras na seção avançada do diálogo de configuração para controle refinado sobre:
- Raio: O limite de distância para calcular a oclusão de ambiente
- Intensidade: A força que o efeito deve ter (valores mais altos tornam as coisas mais escuras)
- Limite de oclusão: Número de pontos vizinhos que precisam ser ocluídos para que o efeito apareça (valores inferiores a 50% tornarão a saída mais escura, mas possivelmente fornecerão uma maior faixa de oclusão)

![image12](images/entries/996b020346252bc10d87279d9e0cac766802c1d4.webp)

Este recurso foi desenvolvido por [Martin Dobias & Belgacem Nedjima](https://github.com/wonder-sk)
## Nuvens de pontos
### Recurso: Exportação de Camada de Nuvem de Pontos
As camadas de nuvem de pontos agora oferecem suporte à exportação para formatos de dados vetoriais ou de nuvem de pontos, com filtragem opcional.

Os formatos suportados incluem:
- Camada de rascunho temporária (camada de memória)
- GeoPackage
- Shapefile
- DXF
- LAZ (requer compilação WITH_PDAL)
- Arquivos LAS descompactados

As operações de exportação suportam filtragem por:
- Extensão
- Filtragem por Intervalo Z
- Limitando o número de pontos exportados
- Filtrando espacialmente por camada de polígono

Além disso, a definição de SRC de saída e a reprojeção também são suportadas.

![image13](images/entries/9b7102f1bbd9286c16285a43158904395e56c4bc.webp)

Este recurso foi financiado pelo Estado de Vorarlberg e pelo grupo de usuários suíços do QGIS

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Iluminação de Cúpula Ocular para nuvens de pontos na tela do mapa 2D
O efeito de iluminação de cúpula ocular agora está disponível para nuvens de pontos em renderizadores 2D

![image14](images/entries/99c16bf2efe3bdcf020a41ad088e29ec7437573e.webp)

Este recurso foi desenvolvido por [Nedjima Belgacem](https://github.com/NEDJIMAbelgacem)
## Layouts de Impressão
### Recurso: Adicionar parâmetros FORCE_RASTER e IMAGE_COMPRESSION aos algoritmos de PDF
Os parâmetros `FORCE_RASTER` e `IMAGE_COMPRESSION` foram adicionados aos vários algoritmos \"Exportar layout de impressão como PDF\", incluindo suporte para Atlas e exportações de vários arquivos.

`FORCE_RASTER` é mutuamente exclusivo com e tem precedência sobre o parâmetro `FORCE_VECTOR`.

![image15](images/entries/06cc045f6a69f9caaacde8f8b3ead9e89f02af22.webp)

Este recurso foi desenvolvido por [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Expressões
### Recurso: Adicionar nova forma de variável das funções de expressão de feição atual
A forma de variável de estilo mais novo foi adicionada para referenciar a feição atual e seus atributos em expressões.

As variáveis recém-introduzidas são:
- `@feature`: um substituto para \$currentfeature, contém a feição atual
- `@id`: um substituto para \$id, contém o ID da feição atual
- `@geometry`: um substituto para \$geometry, contém a geometria da feição atual

Este é um passo em direção à eventual obsolescência das funções mais antigas no estilo `$` e ao fornecimento de uma abordagem mais consistente para expressões, em vez de uma mistura imprevisível de `@`/`$`.

Funções mais antigas e referências de variáveis continuarão a funcionar (e provavelmente continuarão funcionando indefinidamente por motivos de compatibilidade com projetos mais antigos). Elas também continuarão (por enquanto) a ser exibidas na interface do usuário para evitar confusão ao usuário.

![image16](images/entries/b9666dee9322ba767162310e6958503e639d1148.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Feição: Adicionar nova função shared_paths
Uma nova função `shared_paths` foi adicionada, a qual retorna uma coleção contendo os caminhos compartilhados pelas duas geometrias de entrada. Aqueles que vão na mesma direção estão no primeiro elemento da coleção, e aqueles que vão na direção oposta estão no segundo elemento. Os caminhos em si são fornecidos na direção da primeira geometria.

![image17](images/entries/f02946a8f1e45527366c30e6d0ea5a4947c7f86a.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Funções make_valid e geom_to_array
Funções adicionais foram adicionadas para:
- `make_valid`: Repara geometrias de entrada corrompidas e retorna as geometrias corrigidas
- `geometries_to_array`: Isto converte uma coleção de geometrias em um array para facilitar a manipulação e iteração

![image18](images/entries/bc2bbd8d26e2ebb4fd7dc02f0ce7ec6460f3a3bc.webp)

Este recurso foi desenvolvido por [Alex](https://github.com/roya0045)
### Feição: Função de fronteira côncava
Uma nova função `concave_hull` está agora disponível nas expressões do QGIS (GEOS 3.11+)

![image19](images/entries/e434b7356dc93f9c43fa3142c7f8f914a4aa5615.webp)

Este recurso foi desenvolvido por [Loïc Bartoletti](https://github.com/lbartoletti)
### Recurso: Solicitar confirmação ao descartar alterações de expressão
Um novo diálogo de confirmação agora protege os usuários contra o descarte acidental de alterações não aplicadas em diálogos do editor de expressões. Essa proteção é usada no Construtor de String de Expressão, no Diálogo de Expressão (ícone Épsilon, p.ex. para Geradores de Geometria ou para Valores Pré-calculados no construtor de modelos) e no Filtro Baseado em Expressão (Tabela de Atributos -\> Expressão de filtro avançada).

![image36](images/entries/cebe844ae2c28045a8b6e2e89cb2b40cdbbd38c6.webp)

Este recurso foi financiado por [WhereGroup GmbH](https://wheregroup.com/)

Este recurso foi desenvolvido por [Johannes Kröger](https://github.com/kannes)
## Gestão de dados
### Recurso: Solicitar confirmação ao excluir feições
Um novo diálogo de confirmação aparece por padrão quando os usuários realizam uma ação que excluiria registros, como o uso da tecla DEL ou ações da barra de ferramentas, para reduzir ainda mais os riscos de exclusão acidental de feições. Além disso, a contagem de feições agora está incluída na mensagem do diálogo em si (e também continua sendo exibida na barra de título), tornando o número total de feições excluídas mais claro para os usuários.

Em versões anteriores, avisos de confirmação semelhantes eram exibidos apenas quando algumas feições saíam da extensão da tela do mapa, ou a exclusão acionava a remoção de feições de relação filha. O novo comportamento é que o aviso seja ativado por padrão e desativado usando a caixa de seleção \"Não mostrar esta mensagem novamente\".

![image20](images/entries/677952561ec24d417a74cf46842a6c52aec49587.webp)

Este recurso foi financiado pelo [grupo de usuários QGIS da Suíça](https://www.qgis.ch/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Metadados e Metapesquisa
### Recurso: Pesquisa e armazenamento de metadados de camada do provedor de dados
A implementação de elementos da iniciativa [QEP #250 \"Armazenamento de metadados de banco de dados\"](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/250) foi concluída e esta funcionalidade inclui a criação de uma nova API de metadados de camada e componentes de GUI.

Os seguintes provedores/formatos de dados são suportados para armazenar e gerenciar metadados de camada no QGIS:
- GPKG (já estava implementado, eu apenas o envolvi na nova API)
- Postgres
- Postgres Raster

Além disso, uma nova aba de pesquisa de metadados de camada está disponível no gerenciador de fonte de dados, e uma pesquisa interativa de metadados de camada está disponível usando o localizador do QGIS.

![image21](images/entries/17fc26636b3c1fe423ec8f715e69365495519add.webp)

Este recurso foi financiado por ARPA Piemonte

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Processamento
### Recurso: Suporte a precisão fixa para ferramentas de processamento selecionadas
Um novo parâmetro avançado está disponível para algumas ferramentas de processamento, o qual permite o uso do parâmetro de [precisão fixa](https://blog.cleverelephant.ca/2020/12/waiting-postgis-31-3.html#fixed-precision-overlay) fornecido pelo GEOS \>= 3.9.0. Este parâmetro é listado em parâmetros avançados como \"Tamanho da Grade\" e é atualmente suportado nas seguintes ferramentas:
- Sobreposição
- Interseção
- Diferença
- Diferença simétrica
- União

![image22](images/entries/b2ef315dc1013852d3316023c62af5ff06626e93.webp)

Este recurso foi financiado pela Orange Telecom FR

Este recurso foi desenvolvido por [Loïc Bartoletti](https://github.com/lbartoletti)
### Recurso: Algoritmos "Tornar Válido" melhorados
O QGIS agora pode usar os novos métodos refinados do GEOS 3.10+ para validar e reparar feições de geometria.

![image23](images/entries/4b320e5bad078f1a0eb23fe958d86e330b08c10e.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Opção padrão para mostrar a contagem de feições para saídas vetoriais do processamento
Uma nova configuração `Mostrar contagem de feições para camadas vetoriais de saída` está disponível (mas desativada por padrão por motivos de desempenho), a qual habilitará automaticamente a opção \"mostrar contagem de feições\" em camadas de saída carregadas a partir do processamento do QGIS. Isso é capaz de dar aos usuários um primeiro vislumbre do que esperar como saída de um algoritmo de Processamento.

![image24](images/entries/e804b2accbcf155f4db2ea4024bd89ed5883097f.webp)

Este recurso foi desenvolvido por [Germap](https://github.com/gacarrillor)
### Recurso: Adicionar opção de exportação de relações ao algoritmo empacotar camadas
A ferramenta de processamento \"Empacotar Camadas\" agora suporta opcionalmente seguir relações de projeto e exportar tabelas relacionadas seguindo a hierarquia tanto acima quanto abaixo, levando também em conta as feições selecionadas.

![image25](images/entries/26076b13de92a8ac2a1fea1511e03776c1aeae13.webp)

Este recurso foi financiado por ARPA Piemonte

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Adicionar parâmetro \"Deslocamento\" aos algoritmos \"Drapejar\"
Adiciona o parâmetro \"Deslocamento\" aos algoritmos \"Drapejar (definir valor Z a partir do raster)\" e \"Definir valor M a partir do raster\". O valor de \"Deslocamento\" é adicionado algebricamente aos valores da banda após aplicar o \"Fator de escala\".

![image26](images/entries/78e9cb5b82c872604fc3616c2c7b3772e7d26bef.webp)

Este recurso foi desenvolvido por [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Opções de aplicativo e projeto
### Recurso: Configurações modificadas de exibição de coordenada de projeto e atitude
As opções de Exibição de Coordenadas e Atitude nas configurações do projeto foram atualizadas em alinhamento com o seguinte:
- Unidades do Mapa (o comportamento é o mesmo das versões anteriores)
- Geográfico do Mapa (comportamento modificado)
- Unidades de Projeção Personalizadas (novo tipo)

A opção legada Geográfico (Latitude/Longitude) exibia valores nas coordenadas do SRC do mapa *se* o SRC fosse geográfico; caso contrário, transformava as coordenadas para um valor de SRC WGS84 codificado rigidamente.

A opção atualizada Geográfico do Mapa (graus), que substitui a abordagem legada, exibirá valores nas coordenadas do SRC do mapa *se* o SRC for geográfico; no entanto, em instâncias onde não for, a API interna `QgsCoordinateReferenceSystem::toGeographicCrs()` será usada para transformar as coordenadas no SRC geográfico associado ao SRC do mapa. Isso é útil em vários contextos, como ao analisar corpos celestes que não sejam a Terra.

O tipo Unidades de Projeção Personalizadas é uma nova adição que usa WGS84 como padrão e permite aos usuários definir qualquer SRC desejado como coordenadas de exibição.

![image27](images/entries/7af6704f72373fec3c1e9c212366fd3d8cfa0218.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Adicionar suporte para fontes de \"usuário\" e download automático de fontes licenciadas livremente
Um novo painel \"Fontes\" foi adicionado ao diálogo de configurações, o qual fornece suporte para as seguintes funcionalidades:
- A capacidade dos usuários preencherem uma lista de substituições automáticas de fontes a serem aplicadas ao carregar projetos ou estilos, permitindo melhor suporte para que projetos e estilos sejam usados em diferentes sistemas operacionais (p.ex. substituir \"Arial\" por \"Helvetica\").
- Os usuários agora podem colocar fontes TTF ou OTF na subpasta \"fonts\" do seu perfil de usuário. Essas fontes serão carregadas automaticamente no momento da inicialização do QGIS. Isso fornece uma maneira para os usuários usarem fontes sem exigir que elas sejam instaladas em nível de sistema operacional, o que geralmente é bloqueado em ambientes corporativos. O painel de configurações de Fontes lista todas as fontes de usuário instaladas e permite que os usuários gerenciem (ou seja, removam) fontes de usuário instaladas anteriormente
- Uma API é fornecida para outras ferramentas, como complementos e outros clientes, para especificar pastas adicionais de fontes do usuário que devem ser escaneadas durante a inicialização do QGIS
- O download automático de fontes ausentes agora é suportado em certas circunstâncias. Se um usuário abrir um projeto ou estilo, ou tentar carregar uma camada de mosaico vetorial que faça referência a fontes que não estão disponíveis no momento, uma lista codificada de fontes licenciadas gratuitamente para download via URL será consultada para determinar se é possível baixar automaticamente a fonte para o diretório de fontes do usuário (e notificar o usuário sobre a licença da fonte). Uma configuração para desativar este comportamento é fornecida no painel Fontes, se desejado.

![image28](images/entries/77e17395ccb70e466ad4c5a80675ad0ff8ec070e.gif)

Este recurso foi financiado por Toitū Te Whenua Land Information New Zealand

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Navegador
### Recurso: Implementar descoberta de relacionamento para camadas OGR e mostrar relacionamentos no navegador
O recurso Propriedades do Projeto → Relações → Descobrir Relações agora é capaz de suportar camadas OGR que suportam relacionamentos, como GeoPackage (via a extensão de tabelas relacionadas) e FileGeodatabases da ESRI.

O painel de navegação do QGIS agora inclui a capacidade de mostrar informações detalhadas de relacionamento para essas fontes de dados.

![image29](images/entries/11c3f493eff806b4eccbf9af27c96894ea3223a3.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: UX modificada para criação de Geopackage e File Geodatabase da ESRI
Uma ação \"Novo File Geodatabase da ESRI\" foi adicionada ao menu de contexto do botão direito do navegador do QGIS em diretórios, e uma nova ação \"vacuum\" está disponível para arquivos GDB. (requer GDAL 3.6+)

Além disso, criar um novo Geopackage a partir do mesmo menu agora criará imediatamente um GPKG vazio, em vez do comportamento legado de abrir um diálogo de criação de tabela por padrão (e exigir a criação de tabela ou que os usuários insiram dados fictícios).

<https://user-images.githubusercontent.com/1829991/178902332-0e112e73-0140-45b9-84bf-fc7875cb7b98.gif>

![image30](images/entries/7a0e8f73e24aa061244e30d6bf1b8154e5eebce4.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Permitir arrastar e soltar de camadas vetoriais para conjuntos de dados de banco de dados OGR não GPKG
O QGIS agora permite arrastar e soltar camadas vetoriais entre conjuntos de dados de banco de dados OGR que não estão armazenados no formato GPKG, por exemplo, o arrasto de uma camada para um GDB para importar esse conjunto de dados para o geodatabase

![image31](images/entries/c1c17d31db79a4beaab864daf13257e6e7ed0ba0.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Expor o gerenciamento de domínio de campo para fontes OGR não gpkg
O navegador do QGIS agora suporta funcionalidades mais avançadas para bancos de dados OGR que não estão no formato GPKG, incluindo recursos de gerenciamento de domínio de campo (criação e listagem de domínios) e criação de tabelas. Isso significa que os usuários podem gerenciar domínios de campos e criar novas tabelas em um banco de dados FileGeodatabase da ESRI existente a partir da interface do navegador do QGIS.

![image32](images/entries/cc1f815593c28352dffaad020061004db91f8ded.webp)

Este recurso foi financiado por Provincie Gelderland

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Provedores de dados
### Recurso: Definir papel de sessão para conexões PostgreSQL
Uma configuração `session_role` agora pode ser especificada para conexões PostgreSQL para definir o identificador de usuário da sessão SQL ativa. A verificação de permissões para comandos SQL é então realizada com a função nomeada associada.

Isso é altamente útil em instâncias onde é desejável dar automaticamente a propriedade de novos objetos (Tabelas/ Visões/ Funções etc.) para o grupo `session_role`, e compartilhar a propriedade e os direitos associados com todos os membros do grupo `session_role`.

O `session_role` especificado deve ser uma função da qual o usuário da sessão atual seja membro, ou se o usuário da sessão for um superusuário, qualquer função pode ser selecionada.

Este recurso foi financiado por [3liz](https://3liz.com/)

Este recurso foi desenvolvido por [rldhont](https://github.com/rldhont)
### Recurso: Adicionar automaticamente tabelas relacionadas ao adicionar camadas de conjuntos de dados GDAL com informações de relacionamento embutidas
Para formatos de dados GDAL com informações de relacionamento embutidas, sempre que uma tabela é adicionada, o QGIS agora é capaz de descobrir relacionamentos e adicionar imediatamente todas as tabelas relacionadas ao projeto atual (se elas já não existirem). Além disso, ao adicionar essas camadas relacionadas, o QGIS configurará automaticamente as relações correspondentes do QGIS.

Isso funciona para todos os formatos que suportam a API de relacionamento GDAL, que incluem:
- Geopackage (via a extensão de tabelas relacionadas)
- ESRI FileGDB/ OpenFileGDB
- ESRI Personal Geodatabase
- Formatos SQLite/ Spatialite.

Este recurso foi financiado pela Universidade de Uppsala

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar suporte a string de subconjunto (filtro) para camadas REST do arcgis
Isso pode **melhorar muito** o desempenho em camadas grandes!

Este recurso foi financiado por [Naturstyrelsen e Miljøstyrelsen, Ministério do Meio Ambiente Dinamarquês](https://eng.naturstyrelsen.dk/)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Provedor de banco de dados abstrato para renomear campos
Uma interface `QgsAbstractDatabaseProviderConnection` foi adicionada para dar suporte a renomeação de campos, e implementada para conexões OGR juntamente com a capacidade de renomear campos existentes para conexões de banco de dados suportadas através da interface do navegador do QGIS.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: WFS executando operações espaciais binárias em expressões no servidor
O QGIS costumava ser capaz de realizar os filtros de expressão de operações espaciais binárias no servidor quando a geometria era fornecida como WKT ou no formato GML. Esta alteração converte a geometria de uma variável estática na expressão para um filtro OGC. A URL do WFS é então criada combinando um retângulo de caixa delimitadora, filtro de camada e a expressão de filtragem.

Uma solicitação de feição avalia a expressão com antecedência para descobrir se ela pode ser executada no servidor, então ela é armazenada em `QgsBackgroundCachedSharedData` onde um novo download é acionado.

Quando uma solicitação de filtro não é uma operação espacial binária pura, ela não será avaliada no servidor.

Este recurso foi financiado por Kanton Schaffhausen

Este recurso foi desenvolvido por [signedav](https://github.com/signedav)
### Recurso: Editando Camadas REST do ArcGIS
O QGIS agora suporta a edição de camadas de servidores de feições do ArcGIS, como aquelas hospedadas no ArcGIS online. Assumindo que o usuário tenha permissões apropriadas concedidas para editar uma camada, isso desbloqueará a capacidade de usar as ferramentas nativas do QGIS para editar essa camada. Essas alterações incluem suporte para as seguintes operações:
- Excluindo feições
- Adicionando novas feições
- Geometrias curvas (suportadas apenas para servidor ArcGIS corporativo, pois o [ArcGIS online atualmente não possui suporte para curvas](https://support.esri.com/en/technical-article/000014684))
- Modificando feições existentes
- Modificando atributos (criando campos, excluindo campos, criando índices de atributos)

Este recurso foi financiado por [Naturstyrelsen e Miljøstyrelsen, Ministério do Meio Ambiente Dinamarquês](https://eng.naturstyrelsen.dk/)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Carregar subcamadas raster de estilos de mosaico vetorial automaticamente
Ao carregar uma nova fonte de mosaico vetorial em um projeto, se o estilo MapBox GL associado incluir quaisquer subcamadas raster, carregue-as também no projeto com estilos convertidos.

Corrige <https://github.com/qgis/QGIS/issues/46593>

![Peek 2022-06-20 12-31](https://user-images.githubusercontent.com/1829991/174514930-77887a1d-4679-49a2-9ff0-7c360bc0fc01.gif)

Este recurso foi financiado por Toitū Te Whenua Land Information New Zealand

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar camadas WMS individualmente
Em versões anteriores, a seleção de camadas de servidores WMS era carregada no QGIS como uma única camada de projeto. Esta nova funcionalidade fornece uma caixa de seleção opcional para carregar cada uma das camadas WMS selecionadas no QGIS como camadas de projeto distintas.

![image34](images/entries/2685710315d58fc03e1557e3381a41fdd8eb5a02.gif)

Este recurso foi financiado por [Camptocamp](https://www.camptocamp.com/)

Este recurso foi desenvolvido por [Ismail Sunni](https://github.com/ismailsunni)
### Recurso: Salvar projetos no provedor de banco de dados Oracle
QGIS agora oferece suporte a salvamento de projetos em bancos de dados Oracle.

![image35](images/entries/6a575714dfc905211f3518a4f5f3803c32e8afa9.webp)

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
## QGIS Server
### Recurso: Variável de configuração QGIS_SERVER_ALLOWED_EXTRA_SQL_TOKENS
Este novo recurso permite especificar tokens extras que podem ser usados para uma definição de WMS FILTER. A lista atual de tokens aceitos é bastante pequena e esta configuração permitirá que os administradores de sistema ampliem facilmente a lista de tokens permitidos.

Este recurso foi financiado por Zweckverband Grevesmühlen

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Abrir camadas em modo somente leitura com o QGIS Server
Uma nova variável de ambiente `QGIS_SERVER_FORCE_READONLY_LAYERS` para forçar o QGIS Server a abrir camadas no modo somente leitura.

Isso inclui várias alterações de API subjacentes para dar suporte à configuração somente leitura para construção de provedor de dados, estrutura de projeto e propriedades da camada.

Este recurso foi financiado por [Ifremer](https://wwz.ifremer.fr/)

Este recurso foi desenvolvido por [rldhont](https://github.com/rldhont)
## Complementos
### Recurso: Alterações no comportamento de atualizações automáticas de complementos
Essa alteração move a antiga chave de configuração `app/plugin_installer/checkOnStart` para uma nova chave `plugins/automatically-check-for-updates`, e altera o valor padrão para habilitar verificações automáticas.

Isso foi projetado para alternar todos os usuários existentes do QGIS para o novo comportamento padrão de verificação de atualizações de complementos na inicialização (no máximo uma vez a cada 3 dias).

O objetivo é oferecer uma melhor experiência no QGIS aos nossos usuários, informando proativamente a todos os usuários quando os complementos devem ser atualizados, garantindo que TODOS os usuários tenham mais probabilidade de atualizar os complementos e obter as correções de bugs para os complementos prontamente.

**Usuários corporativos que personalizaram essa configuração em suas implantações precisarão adaptar seus scripts para a nova chave de configuração.**

Além disso, a opção para controlar o número de dias entre as verificações de complementos na inicialização foi removida e está codificada em 3 dias.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Programabilidade
### Recurso: Adicionar manipulação temporal a mapas no QGIS Quick
Uma nova implementação foi adicionada para permitir que as configurações de tela e mapa no [QGIS Quick](https://api.qgis.org/api/qgsquick.html) lidem com a funcionalidade temporal.

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Adição do parâmetro de linha de comando py-args
Ao executar o QGIS a partir da linha de comando com o parâmetro `--code`, um novo utilitário `--py-args` permite a passagem de argumentos para o interpretador Python.

Os argumentos entre `--py-args` e `--` são passados para o interpretador Python e ignorados pelo QGIS, portanto, por exemplo, ao usar o seguinte comando:

    qgis --code /home/user/example.py --py-args --specialScriptArguments "arg1" 'arg2' -- layer1 layer2
    
O script `example.py` terá `--specialScriptArguments`, `arg1` e `arg2` passados como argumentos de sistema para o interpretador Python, enquanto `layer1` e `layer2` serão manipulados pelo QGIS normalmente e carregados como camadas de mapa

Este recurso foi financiado por Landesamt für Vermessung und Geoinformation Vorarlberg

Este recurso foi desenvolvido por [Damiano Lombardi](https://github.com/domi4484)
## Correções Importantes
### Função: Correção de bugs por Alessandro Pasotti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| A solicitação GetPrint do modelo do Atlas não respeita as escalas do projeto | [#49900](https://github.com/qgis/QGIS/issues/49900) | [PR #50199](https://github.com/qgis/QGIS/pull/50199) | [PR #50214](https://github.com/qgis/QGIS/pull/50214) |
| Entradas de número inteiro na tabela de atributos não aparecem devido ao tamanho da janela | [#50181](https://github.com/qgis/QGIS/issues/50181) | [PR #50201](https://github.com/qgis/QGIS/pull/50201) | Não recomendado |
| Mistura de nome de campo/displayName de coleções WFS3 na solicitação/resposta | [#49399](https://github.com/qgis/QGIS/issues/49399) | [PR #50203](https://github.com/qgis/QGIS/pull/50203) | Não recomendado |
| QGIS Server WMS GetFeatureInfo não avalia a expressão represent_value na dica de mapa | [#30719](https://github.com/qgis/QGIS/issues/30719) | [PR #50216](https://github.com/qgis/QGIS/pull/50216) | [PR #50223](https://github.com/qgis/QGIS/pull/50223) |
| \"avaliar o valor padrão no lado do provedor\" inserção de bloco na tabela no esquema com incremento automático | [#50168](https://github.com/qgis/QGIS/issues/50168) | [PR #50230](https://github.com/qgis/QGIS/pull/50230) | [PR #50333](https://github.com/qgis/QGIS/pull/50333) |
| QGIS não responde ao inserir o tamanho da página usando campos de largura ou altura personalizados | [#50104](https://github.com/qgis/QGIS/issues/50104) | Não é possível reproduzir |  |
| \"Adicionar Diretório\...\" insere arquivos do diretório selecionado anteriormente na primeira instância, depois o correto. | [#50055](https://github.com/qgis/QGIS/issues/50055) | [PR #50232](https://github.com/qgis/QGIS/pull/50232) | [PR #50241](https://github.com/qgis/QGIS/pull/50241) |
| O painel de estilo da camada e o painel de camadas não mostram as mesmas configurações de visibilidade para o estilo da camada | [#49998](https://github.com/qgis/QGIS/issues/49998) | Não é possível reproduzir |  |
| Interrupção ao abrir o diálogo Opções após alternar o local | [#50239](https://github.com/qgis/QGIS/issues/50239)9 | [PR #50263](https://github.com/qgis/QGIS/pull/50263) | Desnecessário |
| erro de API de conexões MSSQL não relatado | Não relatados | [PR #50194](https://github.com/qgis/QGIS/pull/50194) | [PR #50454](https://github.com/qgis/QGIS/pull/50454) |
| Ferramentas de identificação e seleção não funcionam com camadas de consulta baseadas em geometria | [#50242](https://github.com/qgis/QGIS/issues/50242) | Não é possível reproduzir |  |
| Problema ao recarregar o arquivo SLD no QGIS | [#50152](https://github.com/qgis/QGIS/issues/50152) | [PR #50266](https://github.com/qgis/QGIS/pull/50266) | na fila |
| Algoritmo sem fim não relatado splitwithlines | Não relatados | [PR #50279](https://github.com/qgis/QGIS/pull/50279) | Não recomendado |
| O algoritmo de processamento \"Dividir com linhas\" não divide o polígono | [#50227](https://github.com/qgis/QGIS/issues/50227) | Não é um bug |  |
| A expressão não divide a string em várias linhas | [#49666](https://github.com/qgis/QGIS/issues/49666) | [PR #50295](https://github.com/qgis/QGIS/pull/50295) | [PR #50455](https://github.com/qgis/QGIS/pull/50455) |
| Problema com a exportação de SLD complexo | [#42348](https://github.com/qgis/QGIS/issues/42348) | [PR #50342](https://github.com/qgis/QGIS/pull/50342) | [PR #50354](https://github.com/qgis/QGIS/pull/50354) |
| Interpretação incorreta da opacidade da cor do SLD | [#44657](https://github.com/qgis/QGIS/issues/44657) | Não é um bug |  |
| Tamanho de etiqueta incorreto para exportação/importação de SLD | [#35561](https://github.com/qgis/QGIS/issues/35561) | [PR #50347](https://github.com/qgis/QGIS/pull/50347) | Desnecessário |
| A exportação de SLD não inclui fill-opacity | [#33376](https://github.com/qgis/QGIS/issues/33376) | [PR #50349](https://github.com/qgis/QGIS/pull/50349) | [PR #50436](https://github.com/qgis/QGIS/pull/50436) |
| SpatiaLite - A feição adicionada desaparece, o diálogo de atributos não mostra os campos obrigatórios | [#50523](https://github.com/qgis/QGIS/issues/50523) | [PR #50573](https://github.com/qgis/QGIS/pull/50573) | na fila |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.qcooperative.net/)
### Função: Correção de bugs por Even Rouault
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| A importação GML está faltando uma feição sem geometria | [#50215](https://github.com/qgis/QGIS/issues/50215) | [PR #50231](https://github.com/qgis/QGIS/pull/50231) | Não apropriado |
| WFS/QgsOapifProvider não leva em conta o pageSize do diálogo | [#49404](https://github.com/qgis/QGIS/issues/49404) | [PR #50236](https://github.com/qgis/QGIS/pull/50236) | Desnecessário |
| \[WFS\] A camada é adicionada incorretamente como uma coleção de geometrias mistas | [#49335](https://github.com/qgis/QGIS/issues/49335) | [PR #50237](https://github.com/qgis/QGIS/pull/50237) | [PR #50353](https://github.com/qgis/QGIS/pull/50353) |
| WFS: prefixo de namespace ausente em elementos de geometria e atributos em FILTER para solicitação WFS GetFeature | [#49121](https://github.com/qgis/QGIS/issues/49121) | [PR #50249](https://github.com/qgis/QGIS/pull/50249) | [PR #50351](https://github.com/qgis/QGIS/pull/50351) |
| \[Processamento\] Corrigir erro de digitação no nome do parâmetro de suavização dos algoritmos gdal_grid | Não relatados | [PR #50261](https://github.com/qgis/QGIS/pull/50261) | [PR #50331](https://github.com/qgis/QGIS/pull/50331) |
| Cliente WFS mostra SRC incorreto | [#42627](https://github.com/qgis/QGIS/issues/42627) | [PR #50272](https://github.com/qgis/QGIS/pull/50272) | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |
| O QGIS não funciona corretamente com WFS 2.0.0 combinado com o estilo srsName de URI HTTP OGC (p.ex. <http://www.opengis.net/def/crs/EPSG/0/xxxx>) | [#29391](https://github.com/qgis/QGIS/issues/29391) | [PR #50281](https://github.com/qgis/QGIS/pull/50281) | [PR #50386](https://github.com/qgis/QGIS/pull/50386) |
| O QGIS ignora o campo herdado do tipo de feição pai em serviços WFS 2.0 | [#42660](https://github.com/qgis/QGIS/issues/42660) | [PR #50300](https://github.com/qgis/QGIS/pull/50300) | Não apropriado |
| O carregamento e exibição de dados CADRG/NITF estão mais lentos do que antes | [#49439](https://github.com/qgis/QGIS/issues/49439) | [PR #50302](https://github.com/qgis/QGIS/pull/50302) | [PR #50352](https://github.com/qgis/QGIS/pull/50352) |
| world_map.gpkg: pequena correção para evitar aviso com versões recentes do GDAL | Não relatados | [PR #50304](https://github.com/qgis/QGIS/pull/50304) | Desnecessário |
| O QGIS 3.24.1 (Windows) destrói meu mosaico raster VRT | [#48052](https://github.com/qgis/QGIS/issues/48052) | <https://github.com/OSGeo/gdal/pull/6426> | [PR #50328](https://github.com/qgis/QGIS/pull/50328)Título do Erro |
| \-- | \-- | \-- | \-- |
| A importação GML está faltando uma feição sem geometria | [#50215](https://github.com/qgis/QGIS/issues/50215) | [PR #50231](https://github.com/qgis/QGIS/pull/50231) | Não apropriado |
| WFS/QgsOapifProvider não leva em conta o pageSize do diálogo | [#49404](https://github.com/qgis/QGIS/issues/49404) | [PR #50236](https://github.com/qgis/QGIS/pull/50236) | Desnecessário |
| \[WFS\] A camada é adicionada incorretamente como uma coleção de geometrias mistas | [#49335](https://github.com/qgis/QGIS/issues/49335) | [PR #50237](https://github.com/qgis/QGIS/pull/50237) | [PR #50353](https://github.com/qgis/QGIS/pull/50353) |
| WFS: prefixo de namespace ausente em elementos de geometria e atributos em FILTER para solicitação WFS GetFeature | [#49121](https://github.com/qgis/QGIS/issues/49121) | [PR #50249](https://github.com/qgis/QGIS/pull/50249) | [PR #50351](https://github.com/qgis/QGIS/pull/50351) |
| \[Processamento\] Corrigir erro de digitação no nome do parâmetro de suavização dos algoritmos gdal_grid | Não relatados | [PR #50261](https://github.com/qgis/QGIS/pull/50261) | [PR #50331](https://github.com/qgis/QGIS/pull/50331) |
| Cliente WFS mostra SRC incorreto | [#42627](https://github.com/qgis/QGIS/issues/42627) | [PR #50272](https://github.com/qgis/QGIS/pull/50272) | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |
| O QGIS não funciona corretamente com WFS 2.0.0 combinado com o estilo srsName de URI HTTP OGC (p.ex. <http://www.opengis.net/def/crs/EPSG/0/xxxx>) | [#29391](https://github.com/qgis/QGIS/issues/29391) | [PR #50281](https://github.com/qgis/QGIS/pull/50281) | [PR #50386](https://github.com/qgis/QGIS/pull/50386) |
| O QGIS ignora o campo herdado do tipo de feição pai em serviços WFS 2.0 | [#42660](https://github.com/qgis/QGIS/issues/42660) | [PR #50300](https://github.com/qgis/QGIS/pull/50300) | Não apropriado |
| O carregamento e exibição de dados CADRG/NITF estão mais lentos do que antes | [#49439](https://github.com/qgis/QGIS/issues/49439) | [PR #50302](https://github.com/qgis/QGIS/pull/50302) | [PR #50352](https://github.com/qgis/QGIS/pull/50352) |
| world_map.gpkg: pequena correção para evitar aviso com versões recentes do GDAL | Não relatados | [PR #50304](https://github.com/qgis/QGIS/pull/50304) | Desnecessário |
| O QGIS 3.24.1 (Windows) destrói meu mosaico raster VRT | [#48052](https://github.com/qgis/QGIS/issues/48052) | <https://github.com/OSGeo/gdal/pull/6426> | [PR #50328](https://github.com/qgis/QGIS/pull/50328) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Even Rouault](https://www.spatialys.com/)
### Função: Correção de bugs por Julien Cabieces
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| O QGIS não está recuperando a sequência do postgis na versão 3.26 | [#49463](https://github.com/qgis/QGIS/issues/49463) | [PR #50247](https://github.com/qgis/QGIS/pull/50247) | sem necessidade de backport |
| O SVG não é renderizado para o símbolo de marcador SVG | [#50208](https://github.com/qgis/QGIS/issues/50208) | Não é possível corrigir, problema do Qt |  |
| Se a opção \"metadados estimados\" estiver verificada, a contagem de feições para tabelas/postgis não funciona | [#46790](https://github.com/qgis/QGIS/issues/46790) | [PR #50256](https://github.com/qgis/QGIS/pull/50256) | [PR #50425](https://github.com/qgis/QGIS/pull/50425) |
| Fonte de imagem raster variável no compositor não está funcionando | [#47981](https://github.com/qgis/QGIS/issues/47981) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| Caixa de imagem do layout de impressão revertendo para SVG | [#38031](https://github.com/qgis/QGIS/issues/38031) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| A imagem do layout não pode alterar a imagem SVG para imagem raster | [#37804](https://github.com/qgis/QGIS/issues/37804) | [PR #50277](https://github.com/qgis/QGIS/pull/50277) | [PR #50332](https://github.com/qgis/QGIS/pull/50332) |
| QgsOptionsPageWidget - helpKey e helpSearchPath não estão funcionando | [#49421](https://github.com/qgis/QGIS/issues/49421) | [PR #50282](https://github.com/qgis/QGIS/pull/50282) | [PR #50330](https://github.com/qgis/QGIS/pull/50330) |
| Congelamento ao abrir a tabela de atributos WFS a partir de um servidor HTTPS com exceção SSL | [#42615](https://github.com/qgis/QGIS/issues/42615) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) | sem backport |
| Feed de notícias não carrega ao usar o instalador MSI | [#49097](https://github.com/qgis/QGIS/issues/49097) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) | sem backport |
| .ci/run_tests.sh: test_core_networkaccessmanager (Tempo limite excedido) | [#50234](https://github.com/qgis/QGIS/issues/50234) | [PR #50443](https://github.com/qgis/QGIS/pull/50443) |  |
| Símbolo SVG em versão mais recente do QGIS (3.22.7/8/10 testado) faz o software apresentar muita lentidão (e não na versão 3.4). | [#49818](https://github.com/qgis/QGIS/issues/49818) | Feedback, não tenho certeza se é um erro |  |
| Menu suspensivo de Opções vazio na aba Registrador de Consulta | [#50403](https://github.com/qgis/QGIS/issues/50403) | [PR #50527](https://github.com/qgis/QGIS/pull/50527) | sem backport |
| A compilação falha com WITH_POSTGRESQL=OFF | [#50075](https://github.com/qgis/QGIS/issues/50075) | Comentários |  |
| A compilação falha com WITH_GSL=OFF | [#50076](https://github.com/qgis/QGIS/issues/50076) | [PR #50555](https://github.com/qgis/QGIS/pull/50555) |  |
| QGIS master exporta fora dos limites no layout | [#48624](https://github.com/qgis/QGIS/issues/48624) | Não é possível corrigir, problema do Qt |  |
| Layout vazando para a borda fora da janela do mapa | [#49638](https://github.com/qgis/QGIS/issues/49638) | Não é possível corrigir, problema do Qt |  |
| Congelamento com campo virtual em \$area usado como parâmetro na soma | [#49589](https://github.com/qgis/QGIS/issues/49589) | [PR #50533](https://github.com/qgis/QGIS/pull/50533) | [PR #50565](https://github.com/qgis/QGIS/pull/50565) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces](https://oslandia.com/)
### Recurso: Correção de bugs por Paul Blottiere
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Resposta do QGIS Server WFS 1.1.0 GetFeature - propriedades com xsi:nil=\"true\" | [#45243](https://github.com/qgis/QGIS/issues/45243) | [PR #50495](https://github.com/qgis/QGIS/pull/50495) |  |
| Não é possível mover etiquetas | [#47542](https://github.com/qgis/QGIS/issues/47542) | Não é possível reproduzir |  |
| Armazenamento auxiliar e camadas removidas | [#44667](https://github.com/qgis/QGIS/issues/44667) | [PR #50479](https://github.com/qgis/QGIS/pull/50479) | Não recomendado |
| Parâmetro OPACITIES não tratado com camada de Mosaico Vetorial em GetMap/GetPrint | [#50364](https://github.com/qgis/QGIS/issues/50364) | [PR #50374](https://github.com/qgis/QGIS/pull/50374) | [PR #50539](https://github.com/qgis/QGIS/pull/50539) |
| Corrige mensagens de log quando um erro de tarefa não está relacionado a uma camada específica | Não relatados | [PR #50372](https://github.com/qgis/QGIS/pull/50372) | Desnecessário |
| Etiquetas: A substituição definida por dados de \"Mostrar Etiqueta\" sempre requer a opção de armazenamento auxiliar | [#47993](https://github.com/qgis/QGIS/issues/47993) | [PR #50496](https://github.com/qgis/QGIS/pull/50496) | [PR #50538](https://github.com/qgis/QGIS/pull/50538) |
| Campos de rotação ou deslocamento de armazenamento auxiliar para símbolos ficam visíveis por padrão, enquanto as etiquetas não | [#28548](https://github.com/qgis/QGIS/issues/28548) | [PR #50498](https://github.com/qgis/QGIS/pull/50498) |  |
| Melhorar a seleção de visões gerais raster do PostGIS | Não relatados | [PR #50554](https://github.com/qgis/QGIS/pull/50554) | [PR #50575](https://github.com/qgis/QGIS/pull/50575) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Paul Blottiere](https://hytech-imaging.fr/)
### Função: Correção de bugs por Sandro Santilli
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Interrupção com o complemento de edição offline (offline-editing-core-plugin) ao converter para camada de projeto offline com polígono vazio | [#50466](https://github.com/qgis/QGIS/issues/50466) | [PR #50577](https://github.com/qgis/QGIS/pull/50577) |  |
| Limpar o caminho de configuração de teste python temporário quando solicitado | [#48884](https://github.com/qgis/QGIS/issues/48884) | [PR #50608](https://github.com/qgis/QGIS/pull/50608) |  |
| Incluir o nome do tipo na mensagem sobre validações do qfield não suportadas | Não relatados | [PR #50589](https://github.com/qgis/QGIS/pull/50589) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Sandro Santilli (strk)](https://strk.kbt.io/)
### Função: Correção de bugs por Nyall Dawson
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Corrigir regressão em cálculos de quebra de coluna em legendas | [#42672](https://github.com/qgis/QGIS/issues/42672) | [PR #50597](https://github.com/qgis/QGIS/pull/50597) | Inadequado \-- muito arriscado |
| Corrigir falhas de rastreamento quando o SRC da camada difere do SRC do mapa | [#49247](https://github.com/qgis/QGIS/issues/49247) | [PR #50612](https://github.com/qgis/QGIS/pull/50612) | Não necessário |
| Mostrar apenas SRCs disponíveis no elemento de seleção de camada WMS | [#45918](https://github.com/qgis/QGIS/issues/45918) | [PR #50572](https://github.com/qgis/QGIS/pull/50572) | Não necessário |
| Corrigir alguns algoritmos de sobreposição cuja saída são geometrias multiponto mas a camada de saída é de ponto único, causando erros de inserção | [#49456](https://github.com/qgis/QGIS/issues/49456) | [PR #50567](https://github.com/qgis/QGIS/pull/50567) | [PR #50641](https://github.com/qgis/QGIS/pull/50641) |
| Corrigir informações ausentes em relatórios de interrupção no Windows | [#50472](https://github.com/qgis/QGIS/issues/50472) | [PR #50595](https://github.com/qgis/QGIS/pull/50595) | Não necessário |
| Corrigir regressão onde as caixas de diálogo da tabela de atributos não abrem como janelas de nível superior adequadas com suas próprias entradas na barra de tarefas | [#49286](https://github.com/qgis/QGIS/issues/49286) | [PR #50594](https://github.com/qgis/QGIS/pull/50594) | Não necessário |
| \[georreferenciador\] Corrigir opções ignoradas quando \"criar apenas arquivo de mundo\" estiver ativo | [#49331](https://github.com/qgis/QGIS/issues/49331) | [PR #50566](https://github.com/qgis/QGIS/pull/50566) | Não necessário |
| Garantir que a ferramenta de identificação use rótulos corretos para valores x/y quando a ordem dos eixos de coordenadas para o projeto for y/x | [#50540](https://github.com/qgis/QGIS/issues/50540) | [PR #50548](https://github.com/qgis/QGIS/pull/50548) | Não necessário |
| Garantir que a exibição de coordenadas na barra de status seja atualizada imediatamente quando as configurações relacionadas forem alteradas, e atualizar a dica de ferramenta para corresponder aos valores reais exibidos no elemento | [#50540](https://github.com/qgis/QGIS/issues/50540) | [PR #50548](https://github.com/qgis/QGIS/pull/50548) | Não necessário |
| Corrigir a renderização de linestrings com valores z NaN | [#50510](https://github.com/qgis/QGIS/issues/50510) | [PR #50549](https://github.com/qgis/QGIS/pull/50549) | Não necessário |
| Corrigir lógica quebrada ao limpar o histórico do console Python | Não relatado | [PR #50504](https://github.com/qgis/QGIS/pull/50504) | [PR #50515](https://github.com/qgis/QGIS/pull/50515) |
| Corrigir o QgsFileWidget que não reativa a janela do elemento após selecionar um arquivo/pasta por meio do botão de busca no Mac | Não relatado | [PR #50501](https://github.com/qgis/QGIS/pull/50501) | [PR #50502](https://github.com/qgis/QGIS/pull/50502) |
| Corrigir dobragem de código não exibida para classes de editor de código não Python | Não relatado | [PR #50492](https://github.com/qgis/QGIS/pull/50492) |  |
| Corrigir vazamento no uso da biblioteca de geometria GEOS | Não relatado | [PR #50379](https://github.com/qgis/QGIS/pull/50379) |  |
| Corrigir o renderizador de contorno raster que ignora a configuração de opacidade | [#41663](https://github.com/qgis/QGIS/issues/41663) | [PR #50382](https://github.com/qgis/QGIS/pull/50382) | Inadequado \-- muito arriscado |
| Corrigir o truncamento da lista de projetos recentes que remove muitos itens e gera um aviso | Não relatado | [PR #50394](https://github.com/qgis/QGIS/pull/50394) | [PR #50397](https://github.com/qgis/QGIS/pull/50397) |
| Corrigir easter egg de tontura | [#50345](https://github.com/qgis/QGIS/issues/50345) | [PR #50380](https://github.com/qgis/QGIS/pull/50380) | Não necessário |
| Corrigir o preenchimento de padrão de pontos que às vezes ignora a configuração de opacidade do símbolo | [#48031](https://github.com/qgis/QGIS/issues/48031) | [PR #50384](https://github.com/qgis/QGIS/pull/50384) | Inadequado \-- muito arriscado |
| Corrigir caminho quebrado em svg que gera avisos do Qt durante a renderização | Não relatado | [PR #50383](https://github.com/qgis/QGIS/pull/50383) |  |
| Garantir que o contexto de expressão correto seja usado ao gerar ícones de pré-visualização de símbolos | [#49106](https://github.com/qgis/QGIS/issues/49106) | [PR #50393](https://github.com/qgis/QGIS/pull/50393) | Inadequado \-- muito arriscado |
| [spatialite] Corrigir valores de atributos padrão corrompidos quando os campos são carregados usando gaiaVectorLayer | Relatado em privado | [PR #50360](https://github.com/qgis/QGIS/pull/50360) | [PR #50361](https://github.com/qgis/QGIS/pull/50361) |
| Corrigir manipulação de blocos vetoriais quando o nível de zoom 0 não estiver disponível | [#47934](https://github.com/qgis/QGIS/issues/47934) | [PR #50337](https://github.com/qgis/QGIS/pull/50337) | Não necessário |
| Corrigir arrastar e soltar arquivos para a janela do georreferenciador | [#49175](https://github.com/qgis/QGIS/issues/49175) | [PR #50338](https://github.com/qgis/QGIS/pull/50338) | Não necessário |
| Nunca tentar manipular valores de tipo de parâmetro base como camadas de mapa nos métodos QgsProcessingParameterDefinition::valueAs* | [#48598](https://github.com/qgis/QGIS/issues/48598) | [PR #50327](https://github.com/qgis/QGIS/pull/50327) | Não necessário |
| Evitar um cálculo redundante da extensão da camada visível na tela de visão geral | Não relatado | [PR #50329](https://github.com/qgis/QGIS/pull/50329) | [PR #50336](https://github.com/qgis/QGIS/pull/50336) |
| Mostrar a aba padrão de Renderização nas propriedades da camada de nuvem de pontos, adicionar o elemento de intervalo de escala ausente às propriedades da camada de malha | [#50268](https://github.com/qgis/QGIS/issues/50268) | [PR #50326](https://github.com/qgis/QGIS/pull/50326) | Não adequado |
| Mostrar a aba padrão de Renderização nas propriedades da camada de nuvem de pontos, adicionar o elemento de intervalo de escala ausente às propriedades da camada de malha | [#50268](https://github.com/qgis/QGIS/issues/50268) | [PR #50326](https://github.com/qgis/QGIS/pull/50326) | Não adequado |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Nyall Dawson](https://north-road.com/)
### Recurso: Correção de bugs por Loïc Bartoletti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Corrigir a ferramenta "Adicionar Anel" que não considera todas as feições sobrepostas | [#23113](https://github.com/qgis/QGIS/issues/23113) | [#50447](https://github.com/qgis/QGIS/pull/50447) | Não adequado - adicionar novos métodos |
| Corrigir conversão de wkbType a partir do tipo OGR 25D | [#50218](https://github.com/qgis/QGIS/issues/50218) | [#50233](https://github.com/qgis/QGIS/pull/50233) | [#50251](https://github.com/qgis/QGIS/pull/50251) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Loïc Bartoletti](https://oslandia.com/)

{{<content-end >}}
