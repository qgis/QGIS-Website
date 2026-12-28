---
HasBanner: false
draft: false
releaseDate: '2016-02-26'
section: projeto
sidebar: true
title: Alterações no QGIS 2.14
type: visual-changelog

---
{{<content-start >}}
# Alterações no QGIS 2.14{#changelog214 }
![image1](images/projects/596e7e353771d2802f065352548e512b8d902d83.png)

Data de lançamento: 2016-02-26

Este é o registro de alterações do próximo lançamento do QGIS - versão 2.14 \'Essen\'. Essen foi a cidade-sede dos nossos encontros de desenvolvedores em outubro de 2012 e 2014.

**Lançamento de longa duração**

Este é um lançamento especial, pois é designado como um \'LTR\' (Lançamento de Longa Duração). Os lançamentos LTR serão suportados com correções de bugs retroportadas por **um ano** e estarão em congelamento permanente de recursos (ou seja, nenhum novo recurso será adicionado, apenas correções de bugs e atualizações triviais). Observe que estamos em discussão para estender o prazo de nossos lançamentos LTR para dois anos, mas por razões técnicas não faremos isso antes do QGIS 3.2.

O objetivo da LTR é fornecer uma plataforma estável e menos frequentemente alterada para empresas e organizações que não querem lidar com atualização das habilidades do usuário, materiais de treinamento, etc. mais de uma vez por ano. O sucesso da LTR é muito baixo para vocês, nossos queridos usuários - precisamos do seu apoio para ajudar nas correções de bugs e financiamento, certificando-se em seus contratos de suporte com provedores de suporte para especificar que quaisquer correções de erros feitas em seu nome são aplicadas ao ramo LTR bem como o nosso ramo de desenvolvimento normal.

Se uma LTR for importante para você, considere também dar suporte diretamente ao projeto QGIS ou incentive seu provedor comercial a usar o LTR como base para sua solução corporativa, de modo que todos possam se beneficiar de uma plataforma estável que está sendo aprimorada e aprimorada continuamente. Observe que, para usuários e organizações que gostam de viver na fronteira, nossos lançamentos regulares de quatro meses continuarão sem interrupção.

**Novos recursos no QGIS 2.14 \'Essen\'**

Se você estiver atualizando a partir do QGIS 2.8 (nossa versão LTR anterior), encontrará muitos recursos novos neste lançamento. Encorajamos você a ler os registros de alterações dos lançamentos intermediários não LTR [2.10](../visualchangelog210/) e [2.12](../visualchangelog212/), pois este QGIS 2.14 também inclui todos os recursos publicados nesses lançamentos. Observe que o 2.14 entra primeiro nos repositórios de pacotes regulares e não substituirá imediatamente o 2.8 nos repositórios de pacotes LTR. Isso acontecerá quando o 2.16 for lançado.

Sempre que novos recursos são adicionados ao software, eles introduzem a possibilidade de novos bugs - se você encontrar algum problema com este lançamento, registre um chamado [no Rastreador de Bugs do QGIS](http://hub.qgis.org).

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas que doam seu tempo e esforço (ou financiam pessoas para fazê-lo). Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [qgis.org](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e patrocinadores. Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Se você quiser se tornar um patrocinador oficial do projeto, visite [nossa página de patrocínio](https://qgis.org/en/site/about/sponsorship.html#sponsorship) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossos encontros semestrais de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa dos patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - na verdade, queremos incentivar pessoas de todos os lugares a usá-lo, independentemente de sua situação financeira ou social. Acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade. Se você puder apoiar o QGIS, você pode [![doar aqui](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://qgis.org/en/site/getinvolved/donations.html)

{{<table-of-contents >}}
## Patrocinadores QGIS atuais
{{<fund type="changelog" >}}
## Geral
### Funcionalidade: Mudou o comportamento da função strpos
O comportamento da função strpos foi alterado, de modo que nenhuma correspondência agora resulta em um valor \"0\" e um valor diferente de zero significa uma correspondência na posição de caractere especificada. Em versões anteriores do QGIS, um valor \"-1\" significava ausência de correspondência e outros valores de retorno representavam a posição do caractere - 1.

Arquivos de projeto de versões anteriores do QGIS terão de ser atualizados para refletir essa mudança.

![image47](images/entries/74ddb567a30e840405ca83656e76dd6476d00226.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Jürgen Fischer
### Funcionalidade: Zoom para a feição com clique com o botão direito na tabela de atributos
Agora você pode aumentar o zoom para uma feição de dentro de tabela de atributos (sem ter que selecioná-la primeiro) clicando com o botão direito e selecionando zoom para a feição.

![image48](images/entries/7a400f577a7d554f309297f8a1af05a61e448a27.png.400x300_q85_crop.webp)
### Funcionalidade: melhorias de velocidade e memória
- **Salvar um conjunto de feições selecionadas** de uma camada grande é agora muito mais rápido
- Atualizar feições selecionadas usando a **calculadora campo** é mais rápido
- **Zoom mais rápido** para feições selecionadas em camadas grandes
- Função de expressão `get_feature` muito mais rápida (especialmente quando uma coluna indexada na camada referenciada é usada)
- Os algoritmos de processamento `SelectByAttribute` e `ExtractByAttribute` são ordens de grandeza mais rápidos e podem aproveitar índices de banco de dados criados em um atributo
- O algoritmo de processamento `PointsInPolygon` é muito mais rápido em várias ordens de grandeza
- **Filtrando as categorias em um renderizador categorizado** (por exemplo, mostrando apenas algumas categorias e desmarcando outras) é muito mais rápido, como agora apenas as feições correspondentes são obtidas a partir do provedor de dados
- **Redução significativa na memória** necessário para abertura de grandes camadas vetoriais

### Funcionalidade: Mais variáveis de expressão
Durante a renderização, novas variáveis estarão disponíveis:
- `@geometry_part_count`: A contagem de partes da geometria atualmente renderizada (útil para feições multi-partes)
- `@geometry_part_num`: Índice baseado em 1 da parte da geometria atualmente renderizada

Estes são úteis para aplicar estilos diferentes para diferentes partes do feições de várias partes:
- `@map_extent_width`: A largura do mapa atualmente renderizado em unidades do mapa
- `@map_extent_height`: A altura do mapa atualmente renderizado em unidades do mapa
- `@map_extent_center`: O ponto central do mapa atualmente renderizado em unidades do mapa

Também foram acrescentadas variáveis relativas ao ambiente do sistema operacional:
- `@qgis_os_name`: ex.: \'Linux\', \'Windows\' ou \'OSX\'
- `@qgis_platform`: ex.: \'Desktop\' ou \'Server\'
- `@user_account_name`: nome da conta do sistema operacional do usuário atual
- `@user_full_name`: nome do usuário atual da conta do sistema operacional (se disponível)

![image49](images/entries/b2e29d9df21795416961b8b548f98078386eeecf.png.400x300_q85_crop.webp)

Este recurso foi financiada por Andreas Neumann (o sistema operacional e as variáveis relacionadas ao usuário)

Este recurso foi desenvolvido por Nyall Dawson, Matthias Kuhn
### Funcionalidade: Melhor controle sobre a colocação de elementos do mapa
O QGIS 2.14 ganhou um melhor controle sobre a colocação de setas de norte, barras de escala e avisos de direitos autorais, visite a página de tela do mapa. Agora você pode definir precisamente a posição desses elementos usando uma variedade de unidades (incluindo milímetros, pixels e por cento).

![image50](images/entries/e2390ce8f4bc93ebf00228e1545b192315d2cb57.png.400x300_q85_crop.webp)
### Funcionalidade: Programa pago de correção de bugs
Antes de cada lançamento, temos um programa de correção de bugs pago onde financiar desenvolvedores para limpar o máximo de erros possível. Decidimos começar incluindo um relatório de volta ao programa de correção de bugs pagos como parte do nosso relatório de registro de alterações. Note que esta lista é **não exaustiva**.
- Sandro Santilli: [Congelamento na conexão PostGIS se você pressionar \"Definir filtro\" durante o carregamento de dados](http://hub.qgis.org/issues/13141)
- Sandro Santilli: [db_manager não consegue carregar rasters de conexões sem dbname especificado](http://hub.qgis.org/issues/10600)
- Sandro Santilli: [Camadas de complemento não funcionam corretamente com rotação](http://hub.qgis.org/issues/11900)
- Sandro Santilli: Interrupção em QgsGeomColumnTypeThread ao parar a verificação de conexão [#14140](http://hub.qgis.org/issues/14140) [#13806](http://hub.qgis.org/issues/13806)
- Sandro Santilli: [Interrupção após alteração em massa do valor de atributo no shapefile](http://hub.qgis.org/issues/11422)
- Sandro Santilli: [KMZ causa interrupção no aplicativo QGIS (Mac)](http://hub.qgis.org/issues/13865)
- Sandro Santilli: [QGIS 2.8.1 interrupção ao abrir FileGDB (openGDB-Driver)](http://hub.qgis.org/issues/12416)
- Sandro Santilli: [QGIS apresenta interrupção ao remover vértice de uma geometria multipartes](http://hub.qgis.org/issues/14188)
- Sandro Santilli: [test -V -R qgis_analyzertest segmentation faults](http://hub.qgis.org/issues/14176)
- Sandro Santilli: [output/bin/qgis_diagramtest segmentation faults](http://hub.qgis.org/issues/14212)
- Sandro Santilli: Estouro em chave primária com valores negativos; causa interrupção no QGIS ao editar [#13958](http://hub.qgis.org/issues/13958) [#14262](http://hub.qgis.org/issues/14262)
- Sandro Santilli: [Teste PyQgsPostgresProvider trava na ausência de banco de dados de teste](http://hub.qgis.org/issues/14269)
- Sandro Santilli: [TestVectorLayerJoinBuffer trava se o banco de dados não estiver disponível](http://hub.qgis.org/issues/14308)
- Nyall Dawson: [BLOQUEADOR: Interrupção ao abrir o diálogo de propriedades da camada para camada vetorial sem geometria](http://hub.qgis.org/issues/14116)
- Nyall Dawson: Broken server side filtering for OGR, Oracle and Spatialite layers
- Nyall Dawson: [BLOQUEADOR: Digitalização de polígono incorreta no master](http://hub.qgis.org/issues/14117)
- Nyall Dawson: [BLOQUEADOR: Mapa de calor com expressão aciona falha de segmentação](http://hub.qgis.org/issues/14127)
- Nyall Dawson: [BLOQUEADOR: desmarcar uma subcamada de uma simbologia categorizada faz com que nenhuma feição seja desenhada](http://hub.qgis.org/issues/14118)
- Nyall Dawson: [ALTO: Uma imagem multibanda (p.ex. landsat5,7,8) não pode ser exibida no windows8](http://hub.qgis.org/issues/13155)
- Nyall Dawson: [BLOQUEADOR: CurvePolygons não desenhados](http://hub.qgis.org/issues/14028)
- Nyall Dawson: [BLOQUEADOR: A ferramenta \"Mesclar atributos\" não altera valores quando são digitados](http://hub.qgis.org/issues/14146)
- Nyall Dawson: [ALTO: Filtrar legenda por conteúdo está quebrado quando o renderizador contém símbolos duplicados](http://hub.qgis.org/issues/14131)
- Nyall Dawson: Fix issues with conversion of renderers to rule based renderer resulting in broken renderer
- Nyall Dawson: Fix categorised renderer does not store changes to the source symbol
- Nyall Dawson: [ALTO: Evitar interrupção com a calculadora raster e entradas raster enormes](http://hub.qgis.org/issues/13336)
- Nyall Dawson: [ALTO: Variável \@value da cor de preenchimento de símbolo simples é modificada incorretamente na expressão definida por dados](http://hub.qgis.org/issues/14148)
- Nyall Dawson: [ALTO: Editar a legenda do compositor enquanto filtrada não funciona](http://hub.qgis.org/issues/11459)
- Nyall Dawson: [NORMAL: Excluindo nós - comportamento inconsistente](http://hub.qgis.org/issues/14168)
- Nyall Dawson: Fix handling of time value in attributes
- Nyall Dawson: Dialog tab order fixes
- Nyall Dawson: [BLOQUEADOR: interrupção ao adicionar vários arquivos a partir do painel de navegação](http://hub.qgis.org/issues/14223)
- Nyall Dawson: [ALTO: A ferramenta mesclar feições selecionadas corrompe dados quando as colunas são definidas como \"ocultas\"](http://hub.qgis.org/issues/14235)
- Nyall Dawson: Correctly handle LongLong fields in merge attribute dialog
- Nyall Dawson: Fix misleading display of calculation details in measure tool dialog (was misleading and inaccurate for many CRS/unit combinations)
- Nyall Dawson: [NORMAL: valor máximo para a opção \"aumentar o tamanho de pequenos diagramas\" não é suficiente](http://hub.qgis.org/issues/14282)
- Nyall Dawson: [BLOQUEADOR: Área não calculada corretamente com reprojeção em tempo real ativada](http://hub.qgis.org/issues/13209)
- Nyall Dawson: [NORMAL: Coordenadas de latitude/longitude incoerentes em um projeto de sistema de coordenadas projetadas](http://hub.qgis.org/issues/9730)
- Nyall Dawson: NORMAL: fazer a Calculadora de campo computar áreas e comprimentos em unidades diferentes de unidades do mapa [#12939](http://hub.qgis.org/issues/12939) [#2402](http://hub.qgis.org/issues/2402) [#4857](http://hub.qgis.org/issues/4857)
- Nyall Dawson: [NORMAL: ferramentas integradas diferentes calculam áreas de polígonos inconsistentes](http://hub.qgis.org/issues/4252)
- Nyall Dawson: [NORMAL: Em campos virtuais, a função \$area computa sempre valores usando o elipsoide \"Nenhum/planimétrico\"](http://hub.qgis.org/issues/12622)
- Martin Dobias: raster layer drawn as garbage
- Martin Dobias: ALTO: Problemas de renderização multi-thread e reprojeção em tempo real [#11441](http://hub.qgis.org/issues/11441) [#11746](http://hub.qgis.org/issues/11746)
- Martin Dobias: [BLOQUEADOR: Regressão no diálogo \"salvar como\" para shapefiles](http://hub.qgis.org/issues/14158)
- Martin Dobias: Slow loading of attribute table in debug mode
- Martin Dobias: [BLOQUEADOR: Interrupção ao alterar o tipo de renderizador](http://hub.qgis.org/issues/14164)
- Martin Dobias: [ALTO: Problemas do renderizador Python personalizado #1](http://hub.qgis.org/issues/14025)
- Martin Dobias: [ALTO: Problemas do renderizador Python personalizado #2](http://hub.qgis.org/issues/13973)
- Martin Dobias: 2.5d renderer fixes
- Martin Dobias: [ALTO: Congelamento longo ao inicializar o ajuste](http://hub.qgis.org/issues/12578)
- Martin Dobias: [NORMAL: Carregamento de definidos por dados de xml](http://hub.qgis.org/issues/14177)
- Martin Dobias: Corrigir o DB Manager para funcionar com o SpatiaLite \< 4.2
- Martin Dobias: [NORMAL: Interrupção durante a renderização no modo de depuração](http://hub.qgis.org/issues/14369)
- Martin Dobias: BLOQUEADOR: Corrigir seleção / identificação em visões spatialite [#14232](http://hub.qgis.org/issues/14232) [#14233](http://hub.qgis.org/issues/14233)
- Martin Dobias: [BLOQUEADOR: Corrigir arrastar e soltar de tabelas spatialite](http://hub.qgis.org/issues/14237)
- Jürgen Fischer:[Zoom para a camada funciona incorretamente durante a edição da camada](http://hub.qgis.org/issues/3155)
- Jürgen Fischer:[Processo do visualizador de ajuda executando em segundo plano sem visualizador de ajuda (ou mesmo o QGIS) aberto](http://hub.qgis.org/issues/8305)
- Jürgen Fischer:[Caminho de inclusão do Spatialindex ausente em alguns componentes](http://hub.qgis.org/issues/13197)
- Jürgen Fischer:[a compilação falha ao tentar gerar qgsversion.h](http://hub.qgis.org/issues/13680)
- Jürgen Fischer:[A configuração do elemento de edição é armazenada duas vezes](http://hub.qgis.org/issues/13960)
- Jürgen Fischer:[Espaço extra no operador \"IS NOT\" faz com que a expressão retorne seleção incorreta](http://hub.qgis.org/issues/13938)
- Jürgen Fischer:[QGIS aloca memória avidamente e sofre interrupção ao editar shapefiles moderadamente grandes com a ferramenta de nós](http://hub.qgis.org/issues/13963)
- Jürgen Fischer:[Reprojeção francesa usa ntf_r93.gsb (IGNF:LAMBE etc ..)](http://hub.qgis.org/issues/14101)
- Jürgen Fischer:[Digitalização: \"Reutilizar últimos valores de atributos inseridos\" não deve sobrescrever a coluna de chave primária](http://hub.qgis.org/issues/14154)
- Jürgen Fischer:[Problemas na descrição da expressão Case](http://hub.qgis.org/issues/14189)
- Jürgen Fischer:[gravador vetorial de shapefile: campo de data e hora salvo como data resultando em perda de dados de horário](http://hub.qgis.org/issues/14190)
- Jürgen Fischer:[Adicionar ajuda para algumas funções de variáveis](http://hub.qgis.org/issues/14259)
- Jürgen Fischer:[Camadas virtuais não funcionam no Processamento](http://hub.qgis.org/issues/14313)
- Jürgen Fischer:[erro ao carregar arquivo de definição de camada](http://hub.qgis.org/issues/14340)
- Jürgen Fischer:[QgsGeometry::fromWkb falha se o WKB tiver uma representação de endian diferente](http://hub.qgis.org/issues/14204)
- Jürgen Fischer:[Falha de compilação no Debian.](http://hub.qgis.org/issues/14248)
- Jürgen Fischer:[Teste PyQgsPostgresProvider trava na ausência de banco de dados de teste](http://hub.qgis.org/issues/14269)
- Jürgen Fischer:[acesso wkb fora dos limites](http://hub.qgis.org/issues/14315)
- Jürgen Fischer:[QGIS no Windows na importação netCDF inverte o eixo Y, Linux não](http://hub.qgis.org/issues/14316) [OSGeo4W #483](https://trac.osgeo.org/osgeo4w/ticket/483)
- Jürgen Fischer:[OSGEO4W: Executar a instalação offline trava o instalador](https://trac.osgeo.org/osgeo4w/ticket/105)
- Jürgen Fischer:[OSGEO4W: Dependências não são rastreadas no Windows Server 2003 x64](https://trac.osgeo.org/osgeo4w/ticket/117)
- Jürgen Fischer:[OSGEO4W: instalação a partir de pacote local não verifica as dependências](https://trac.osgeo.org/osgeo4w/ticket/151)
- Jürgen Fischer:[OSGEO4W: A configuração começa a baixar e instalar pacotes antes de mostrar uma lista para escolha](https://trac.osgeo.org/osgeo4w/ticket/262)
- Jürgen Fischer:[OSGEO4W: O uso de -a para Avançado seleciona duas opções (instalação por linha de comando)](https://trac.osgeo.org/osgeo4w/ticket/351)
- Jürgen Fischer:[OSGEO4W: Download infinito de licença durante a instalação silenciosa do szip](https://trac.osgeo.org/osgeo4w/ticket/486)
- Jürgen Fischer:Oracle provider deadlock
- Jürgen Fischer:fix saga path setting

### Recurso: A calculadora de campo pode ser usada para atualizar a geometria da feição
A calculadora de campo agora pode ser usada para atualizar geometrias de recursos usando o resultado de uma expressão geométrica. Este é um atalho prático para fazer operações como aplicar um buffer a um grupo de recursos selecionados e, junto com todas as funções de geometria adicionadas recentemente em 2.14, é uma maneira muito prática de manipular suas geometrias!

![image51](images/entries/ba37e2e778a2349c7099e09fcf648238090d8af4.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: Novas funções de expressão no QGIS 2.14
Lotes de novas funções de expressão foram adicionados para a versão 2.14:
- `relate`: executa uma relação de geometria DE-9IM retornando a representação DE-9IM da relação entre duas geometrias ou testando se a relação DE-9IM corresponde a um padrão especificado.
- a função `make_point` agora aceita valores opcionais z e m, e uma nova função `make_point_m` foi adicionada para a criação de geometrias PointM.
- funções `m` e `z` para recuperar os valores m e z de uma geometria de ponto
- novas funções `make_line` e `make_polygon`, para criação de geometrias de linha e polígono a partir de um conjunto de pontos
- `reverse`, para inverter polilinhas
- função `eval`, que pode avaliar uma string como se fosse uma expressão própria
- função `translate`, para transladar geometrias por um deslocamento x/y
- funções `darker` e `lighter`, que aceitam um argumento de cor e a tornam mais escura ou mais clara por uma quantidade especificada
- `radians` e `degrees`: para converter ângulos entre radianos e graus
- `point_on_surface`: retorna um ponto na superfície de uma geometria
- `exterior_ring`: retorna o anel exterior para uma geometria de polígono
- `is_closed`: retorna verdadeiro se uma polilinhas estiver fechada
- novas funções de acesso a geometria: `geometry_n` (retorna uma geometria específica de dentro de uma coleção), `interior_ring_n` (retorna um anel interior de dentro de um polígono)
- `num_geometries`: retorna o número de geometrias dentro de uma coleção
- `num_rings`: retorna o número de anéis em um objeto de geometria de polígono
- `num_interior_rings`: retorna o número de anéis interiores em um polígono
- `nodes_to_points`, para converter cada nó em uma geometria em uma geometria multiponto
- `segments_to_lines`, para converter cada segmento em uma geometria em uma geometria multilinhas
- `closest_point`: retorna o ponto mais próximo em uma geometria para uma segunda geometria
- `shortest_line`: retorna a linha mais curta possível unindo duas geometrias

`nodes_to_points` e `segments_to_lines` são destinados ao uso com simbologia de gerador de geometria, por exemplo, para permitir o uso de valores m e z para nós/linhas com simbologia definida por dados.

Outras melhorias:
- geometrias e feições agora podem ser usadas em funções condicionais. Por exemplo, isso permite expressões como `case when $geometry then ... else ...` e `case when get_feature(...) then ... else ...`

![image52](images/entries/98616590f44281e09aa24f6c30d7f668c8665c31.png.400x300_q85_crop.webp)
## Ferramentas de análise
### Funcionalidade: Mais ferramentas estatísticas disponíveis para mesclar atributos
Ao usar a ferramenta de atributo de mesclagem de valores de mesclagem ou de mesclagem, há estatísticas de resumo adicionais disponíveis que podem ser usadas para definir os valores de atributo resultantes. Estes incluem Q1, Q3, intervalos interquartil, valores majoritários e minoritários e número de valores únicos, entre outros.

![image27](images/entries/3820507f3bffdaab2bafe7285a8c51791f0b1fdb.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: valores z/m são mostrados ao usar a ferramenta identificar
A ferramenta de identificação agora é capaz de mostrar qualquer valor z ou m presente nas feições identificadas. Se a feição é uma linha ou polígono, a ferramenta mostrará o número de vértices e x/y/z/m para o vértice mais próximo do ponto identificado. A ferramenta identificar também mostra o número de partes e o número de partes para coleções.

![image28](images/entries/c9813d351340f46e28e6a0cb576a4b2ca72466a9.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: movimentação das unidades de distância e área e formatos de coordenadas unificados
No QGIS 2,14 a manipulação de várias opções sobre unidades de distância, unidades de área e de apresentação de coordenadas foram unificadas, simplificadas, e mudou-se para as propriedades do projeto. Esta mudança traz inúmeros benefícios, incluindo:
- O formato de coordenadas especificado nas propriedades do projeto é constantemente usado sempre que uma coordenada é exibida para o usuário, incluindo os resultados da ferramenta identificar e a exibição na barra de status.
- A configuração para unidades de distância e área nas Propriedades do Projeto é respeitada para todos os cálculos de distância e área, incluindo a ferramenta de medição, resultados de identificação e uso das funções `$area`, `$length` e `$perimeter`.
- Unidades de área adicionais foram adicionadas, incluindo metros quadrados, acres, hectares e muito mais.
- Unidades angulares adicionais foram adicionadas à ferramenta de medição do ângulo, incluindo rotações, minutos de arco e segundos de arco.
- Agora é possível mostrar as coordenadas em latitude e longitude na barra de status mesmo ao usar um SRC projetado.

![image29](images/entries/b086f236720ecb5cac0aa8bb7383275799affff4.png.400x300_q85_crop.webp)

Este recurso foi financiado pelo programa QGIS de patrocínio de correção de bugs

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
## Navegador
### Funcionalidade: Melhorias no navegador
O Navegador QGIS é um painel de sistema de arquivos, OGC Web Services e conexão com banco de dados que permite facilmente arrastar e soltar qualquer camada a partir das fontes acima mencionadas em seu mapa na tela (ou na janela do Gerenciador do banco de dados). Duas novas melhorias úteis foram adicionadas para esta versão:
- **Os caminhos podem ser seletivamente escondidos no painel do browser** - isto é útil para reduzir sua lista de fontes e se concentrar apenas em diretórios relevantes.
- **Projetos carregam diretamente a partir do navegador** - agora você pode arrastar e soltar todo um projeto para o mapa na tela do QGIS e ele será carregado.

![image30](images/entries/8479ec7c4077c9602d6eacdb11d518bd55922074.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Nathan Woodrow
## Provedores de dados
### Funcionalidade: capacidades de cache WMS
O QGIS agora fará cache das solicitações WMS `GetCapabilities` para que, em uso subsequente, os tempos de resposta sejam mais rápidos ao usar esse serviço. Por padrão, o período de cache é de 24 horas, mas você pode ajustar isso na aba `Rede` do diálogo de Configurações do QGIS.

![image31](images/entries/743840449ddf09f45251e9710e9666cf4da86081.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Jürgen Fischer
### Funcionalidade: apoio a geometria curva expandida
O provedor de texto delimitado agora suporta strings WKT curvas, e o provedor de memória (por exemplo, camadas "rascunho temporário") ganhou suporte total para geometrias curvas. Além disso, se o QGIS foi compilado usando versões GDAL 2.0 e superiores, o QGIS dará suporte total a geometrias curvas em tipos de arquivo suportados (por exemplo, arquivos GML).

![image32](images/entries/79f4b8256ab3507b192277c4f14d3bb04423dc52.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: Melhor manipulação de campos de hora e data e hora
O QGIS 2,14 melhorou a manipulação de tempo e de campo de data e hora, incluindo:
- campos timestamp PostgreSQL são tratados corretamente
- O mecanismo de expressão agora tem suporte completo para campos de tempo
- O construtor de expressão agora mostra os resultados do cálculo de pré-visualização para a data, hora,  e cálculos de intervalo
- Os campos de hora são totalmente suportados por camadas de arquivos vetoriais (dependendo do formato do ficheiro), PostgreSQL, MS SQL Server e camadas temporárias de scratch
- Salvando camadas para arquivos vetoriais serão preservados os campos de tempo se forem suportados pelo formato de camada vetorial (por exemplo, arquivos MapInfo .tab )

![image33](images/entries/2511118cd31ca53892ef5764cf8e80d9491d131a.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Jürgen Fischer, Nyall Dawson
### Funcionalidade: suporte Z/M no provedor de texto delimitado
O provedor de texto delimitado ganhou suporte para strings WKT contendo coordenadas Z e M. Por exemplo, você pode expressar um ponto com elementos z e m assim: `POINT ZM (1 1 5 60)`.

![image34](images/entries/41d5c223ac43b4f8f392894109414e9d053c9136.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: grupos de transação para edição de postgres
Uma nova opção foi introduzida para permitir a edição transacional.

Quando esta opção está habilitada
- Todas as camadas do mesmo banco de dados são colocadas em um grupo de transações
- Quando a primeira camada de um grupo é colocada em modo de edição, todas as outras também são colocadas em modo de edição automaticamente
- Quando uma camada é editada, as alterações são enviadas para o banco de dados imediatamente, permitindo que os gatilhos e restrições a serem aplicadas imediatamente
- Quando uma camada em um grupo de transações é confirmada, todas as camadas são confirmadas (transação de banco de dados)
- Quando uma camada em um grupo de transações é revertida, todas as camadas são revertidas (transação de banco de dados)

Este recurso é atualmente **Experimental**. Se você encontrar algum problema, por favor [relate-o](https://www.qgis.org/en/site/getinvolved/development/bugreporting.html).

Isso só é implementado para bancos de dados PostgreSQL no momento.

![image35](images/entries/bb8a03f09c9675985409cf4360308509830d38d4.png.400x300_q85_crop.webp)

Este recurso foi financiado por [SIGE](http://www.sige.ch/)

Este recurso foi desenvolvido por [Matthias Kuhn, OPENGIS.ch, com base no trabalho de Sourcepole](https://opengis.ch)
### Funcionalidade: provedor postgres de autenticação PKI
A capacidade de usar o gerenciador de autenticação do QGIS introduzido na versão 2,12 foi estendida para o provedor PostGIS. Isso permite a conexão com Postgres usando autenticação básica ou PKI, com as credenciais armazenadas na configuração do QGIS. A nova autenticação do fornecedor de Postgres também pode ser usada no gestor de DB.

![image36](images/entries/6e8f65042bd5981e585812ce2d957d0c6055ba3f.jpg.400x300_q85_crop.webp)

Este recurso foi financiado por [Boundless Spatial](http://boundlessgeo.com)

Este recurso foi desenvolvido por Luigi Pirelli
### Funcionalidade: Camadas virtuais
Consultas SQL dinâmicas agora podem ser usadas em qualquer tipo de camadas vetoriais que o QGIS é capaz de carregar, mesmo que o formato de camada em si não tem suporte para consultas SQL!

Um novo tipo de camada vetorial chamada "camada virtual" está agora disponível para essa finalidade. Elas permitem criar uma camada virtual definindo uma consulta (incluindo suporte a agregações e junções) a partir de outras camadas em seu projeto. A camada resultante será uma visão dinâmica e ao vivo do resultado da consulta, de modo que quaisquer alterações nas camadas de origem serão refletidas automática e imediatamente na camada virtual!

O dialeto SQL suportado é SQLite com funções SpatiaLite. As funções QGIS de expressão também podem ser utilizadas em procedimentos. Qualquer tipo de camada vetoriais pode ser acessado na consulta, incluindo várias camadas de diferentes provedores de dados.

O suporte para camadas virtuais também foi adicionado ao DB Manager, bem como à caixa de ferramentas de Processamento, onde uma nova ferramenta 'Executar SQL' está disponível.

![image37](images/entries/58bc1a2fea31fe8d6ab70ff33c763c9ddac40ade.png.400x300_q85_crop.webp)

Este recurso foi financiado por [MEDDE (Ministério Francês do Desenvolvimento Sustentável)](http://www.developpement-durable.gouv.fr)

Este recurso foi desenvolvido por [Hugo Mercier / Oslandia](http://oslandia.com)
### Funcionalidade: Mais extensões de arquivo para osprovedores GDAL e OGR
Para arquivos vetoriais e raster, o QGIS conta com a biblioteca GDAL / OGR. Isso significa que praticamente qualquer formato de arquivo que possa ser aberto pelo GDAL ou OGR pode ser aberto diretamente no QGIS. Até agora, algumas extensões de arquivo não foram adicionadas no seletor de arquivos GDAL ou OGR, resultando em usuários que acreditavam que o QGIS não podia abrir ou manipular esses formatos de arquivo. Para minimizar esse problema, algumas novas extensões foram adicionadas aos filtros do seletor de arquivos GDAL e OGR:

**Para arquivos vetoriais:**
- .thf para o formato EDIGEO de cadastro Francês
- .ods para formato de planilhas OpenDocument LibreOffice
- .xls para o formato Microsoft Excel
- .xlsx para o formato Microsoft Excel OpenXML
- .xml para o formato NAS - Alkis
- .map para o formato WAsP
- .pic para o formato PCIDSK
- .gts e .gtm para o formato GPS TrackMaker
- .vfk para o formato VFK
- .osm e .pbf para o formato OpenStreetMap
- .sua para o formato SUA
- .txt para o formato OpenAir
- .xml para o formato de tabela Planetary Data Systems
- .htf para o formato de Transferência Hidrográfica
- .svg para o formato SVG
- .gen para ARCGEN
- .sxf para o formato de armazenamento e eXchange
- .pdf para o formato de vetor Geospatial PDF
- .sgy e .segy para o formato SEG-Y
- .seg, .seg1, .sp1, .ukog, .ukooa para o formato SEGD UKOOA
- .ovf para o formato de arquivo vetorial VRT
- .kmz para o formato KML compactado (KMZ)
- .db3, .s3db, .sqlite3, .db3, .s3db, .sqlite3 para o formato SQLite/SpatiaLite
- .sl3 para o formato SQLite Espaciais (FDO)
- CouchDB Espaciais (via URL)

**Para arquivos raster:**
- .ovr para o formato de arquivo vrt raster

![image38](images/entries/7a628a66f2f63454bd65fbedda309ff5a7d25f1e.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Médéric Ribreux](https://medspx.fr)
### Funcionalidade: Usar ST_RemoveRepeatedPoints para simplificação no lado do servidor com camadas PostGIS 2.2 (ou mais recente)
Ao usar uma instância do PostGIS 2.2, o QGIS agora usa a função ST_RemoveRepeatedPoints em vez da função ST_SnapToGrid para processar a simplificação no lado do servidor, conforme descrito por [Paul Ramsey](http://blog.cartodb.com/smaller-faster/).

Este método irá diminuir o número de vértices das geometrias que o QGIS precisa fazer o download a partir do servidor, o que aumentará a velocidade de renderização e salvar largura de banda entre o QGIS e o servidor PostgreSQL.

![image39](images/entries/bea701efeedd257314f507dfb2689fbf95403095.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Michaël Douchin \@kimaidou](http://3liz.com)
## O gerenciamento de dados
### Funcionalidade: A remoção do plug-in SPIT
O complemento \"SPIT\" não é mais fornecido junto com o QGIS, pois o complemento não era mantido e foi superado pelo DB Manager e pelos algoritmos de importação de banco de dados do Processamento.

![image40](images/entries/b496fc25b098575ece2a38ea5a601caf75bb51dc.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Nathan Woodrow
### Funcionalidade: exportação DXF: opção de usar o título em vez do nome como nome da camada DXF na aplicação e servidor
![image41](images/entries/e09652676e15a883821ca9b269c03ab0239aacb3.png.400x300_q85_crop.webp)

Este recurso foi financiado por [City of Uster](http://gis.uster.ch/)

Este recurso foi desenvolvido por Jürgen Fischer
### Funcionalidade: Tipos de geometrias podem ser substituídos na janela vetoriral Salvar como
Isso torna possível salvar uma tabela sem geometria COM um tipo de geometria, para que as geometrias possam ser adicionadas manualmente às linhas. Anteriormente, isso só era possível no QGIS recorrendo a junções fictícias ou outras soluções alternativas.

Além disso, foram adicionadas opções para forçar o arquivo de saída para ser multi tipo, ou incluir uma dimensão z.

![image42](images/entries/886630cb835b72865c5442a73a79b46cc5a7b60f.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: Associações vetoriais agora são guardadas dentro da camada de definição-em arquivos QLR
### Funcionalidade: Widget de recursos externos
Um novo elemento de formulário está agora disponível. Ele se chama \"Recurso externo\" e permite um tratamento mais completo de atributos atribuídos ao armazenamento de caminhos de arquivos. Aqui está um resumo completo dos recursos do elemento:
- Você pode definir um **filtro de extensão** para forçar o armazenamento de formatos de arquivo fixos. Se um filtro for definido, o seletor de arquivos mostrará apenas os nomes de arquivo relevantes para o filtro (ainda é possível selecionar qualquer arquivo usando o caractere \'\*\' no campo de pesquisa). A sintaxe do filtro é a mesma do [elemento Qt QFileDialog::getOpenFileName](https://doc.qt.io/qt-4.8/qfiledialog.html#getOpenFileName).
- Você pode definir um **caminho padrão**. Cada vez que um usuário acionar o elemento, um seletor de arquivos será aberto no caminho padrão (se definido). Se nenhum caminho padrão tiver sido definido, o seletor de arquivos usará o último caminho selecionado em um elemento \"Recurso externo\". Se o elemento nunca foi usado, o seletor de arquivos abre por padrão no caminho do projeto.
- Você pode definir e definir **o caminho relativo de armazenamento**. O armazenamento de caminho relativo permitirá que você salve apenas a parte do caminho que está após o caminho padrão (se o caminho padrão estiver definido) ou o caminho do projeto atual. Isso é particularmente útil quando você deseja salvar caminhos longos em atributos de tamanho limitado (como atributos de texto para Shapefiles que são limitados a 254 caracteres) ou para criar arquivos de projeto e arquivo de dados autocontidos para distribuição.
- Outro novo recurso para fazer o widget mais fácil de usar é que **caminhos de arquivos agora podem ser exibidos como hiperlinks**. Ao clicar no link irá abrir diretamente o arquivo vinculado ao QGIS. Você pode configurar essa opção para exibir o caminho completo do arquivo, ou apenas seu nome de arquivo. O arquivo será aberto usando o manipulador padrão para esse formato de arquivo de seu sistema operacional.
- Você também pode **usar uma URL em vez de um caminho de arquivo**. O widget irá interpretá-lo como um URL e você será capaz de abrir a página web ligada diretamente no seu navegador web padrão.
- Você pode optar por **caminhos de diretório de loja em vez de caminhos de arquivo**.
- Há um **visualizador de documentos integrado** neste widget. Você pode usá-lo para exibir imagens ou páginas da web diretamente no QGIS. O seletor de arquivos para o visualizador integrado irá beneficiar de todas as opções acima mencionadas.

Para mais informações sobre as opções de configuração, você pode usar as dicas de ferramentas da caixa de configuração.

O objetivo principal deste novo elemento é corrigir e melhorar os dois elementos existentes \'Nome do arquivo\' e \'Foto\', substituindo-os por um único elemento unificado. Por enquanto, você ainda pode usar os elementos antigos, mas eles serão descontinuados e removidos no QGIS 3.0. Recomendamos migrar seus projetos para usar o novo elemento \'Recurso externo\' agora.

**Este recurso foi desenvolvido por**:
- [Denis Rouzaud](https://github.com/3nids)
- Matthias Kuhn em [OPENGIS.ch](https://opengis.ch)
- [Médéric Ribreux](https://medspx.fr)

![image43](images/entries/d20edab2103d774f548a55552ca2dbe20ac39e67.png.400x300_q85_crop.webp)
### Funcionalidade: edição de relação N:M
Isso adiciona a possibilidade de gerenciar dados em um banco de dados relacional normalizado em N: M (muitas para muitas) relações. No editor de relação, as ferramentas para adicionar, excluir, vincular e desvincular também trabalham na tabela de ligação, se a relação é visualizada como uma relação N:M.

A configuração é feita através da guia campos onde a relação em uma segunda relação pode ser escolhida (se há uma relação adequada em termos de uma segunda relação de ligação na tabela).

**Limitações:**

O QGIS não é um sistema de gerenciamento de banco de dados.

Ele é baseado em suposições sobre o sistema de banco de dados subjacente. Em particular:
- espera-se uma instrução `ON DELETE CASCADE` ou medida semelhante na segunda relação
- ele não cuida de definir a chave primária ao adicionar feições. Os usuários precisam ser instruídos a defini-las manualmente ou - se for um valor derivado do banco de dados - as camadas precisam estar no modo de transação

![image44](images/entries/9f033883617b01432aae23c35be54070c1a9f5b3.png.400x300_q85_crop.webp)

Este recurso foi financiado por République et canton de Neuchâtel, Ville de Pully, Ville de Vevey

Este recurso foi desenvolvido por [Matthias Kuhn](http://opengis.ch)
## Digitalização
### Funcionalidade: cor de banda da borracha configurável
Agora você pode definir a largura da borracha e a cor utilizada para a digitalização.

![image45](images/entries/40ef6c2f93c7697133ebede324fe9dafe40f42f0.png.400x300_q85_crop.webp)
### Funcionalidade: ferramenta de digitalização de Traço
A nova ferramenta de rastreamento de digitalização é uma ferramenta de digitalização avançada, que lhe permite digitalizar feições em uma camada por recursos de rastreamento em outra camada.

A ferramenta de rastreamento:
- usa o algoritmo de caminho mais curto de Dijkstra para encontrar rotas rastreáveis
- pode traçar rotas de múltiplas feições distintas
- pode ser usado com ferramentas avançadas de digitalização (reformulação por exemplo)
- pode ser ativada e desativada pressionando **T** no teclado enquanto digitalização
- é fácil e rápida de usar

Você pode ler mais sobre este recurso [aqui](http://www.lutraconsulting.co.uk/blog/2016/02/16/qgis-trace-digitising/) e com [este tutorial](http://www.lutraconsulting.co.uk/products/autotrace/TraceDigitising).

Este recurso foi financiado por: The Royal Borough of Windsor and Maidenhead, Neath Port Talbot County Borough Council, Ujaval Gandhi, Surrey Heath Borough Council, Matias Arnold, Northumberland National Park Authority, Buccleuch Estates Limited, Countryscape

![image46](images/entries/357ff84cf7685a2686a019ebe42f0012b495f79a.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Lutra Consulting](http://www.lutraconsulting.co.uk)
## Rótulo
### Funcionalidade: Modo de posicionamento \"Cartográfico\" para etiquetas de ponto
Nesse modo de veiculação, os candidatos a marcadores de ponto são gerados seguindo as regras de posicionamento cartográfico ideais, por exemplo, as veiculações de rótulo são priorizadas na ordem:
- superior direito
- superior esquerdo
- inferior direito
- inferior esquerdo
- meio direito
- meio esquerdo
- superior, levemente à direita
- inferior, levemente à esquerda

(respeitando as orientações do Krygier e Wood (2011) e outras obras-primas cartográficas)

Prioridade de colocação também pode ser definida para uma feição individual usando uma lista definida de dados de posições priorizadas. Isso também permite que apenas determinados canais serem utilizados, assim, por exemplo, para as feições costeiras você poderia evitar que as etiquetas fossem colocadas sobre a terra.

![image53](images/entries/23cdbb38f45b05ea930fbeec8ad461e2616ef2a9.png.400x300_q85_crop.webp)

Este recurso foi financiado por  Andreas Neumann

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: Aplicando rótulo por distância de limites do símbolo
Quando essa configuração está ativa, a distância do rótulo aplica-se a partir dos limites do símbolo rendida por um ponto, em vez de o próprio ponto. É especialmente útil quando o tamanho do símbolo não é fixo, por exemplo, se ele é definido por um tamanho definido de dados ou quando utilizar símbolos diferentes em um renderizador categorizados.

Note que esta definição só está disponível com o novo modo de colocação de rótulo de ponto cartográfico.

![image54](images/entries/9469a985c317ec310e8506e27da5148cedbb93c0.png.400x300_q85_crop.webp)

Este recurso foi financiado por  Andreas Neumann

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: controle sobre a ordem de renderização rótulo
Um novo controle para definir o \"índice z\" de uma etiqueta foi adicionado ao diálogo de propriedades de rotulagem. Este controle (que também aceita substituições definidas por dados para feições individuais) determina a ordem em que as etiquetas são renderizadas. Camadas de etiquetas com um índice z mais alto são renderizadas sobre as etiquetas de uma camada com um índice z mais baixo.

Além disso, a lógica foi ajustada de modo que se 2 rótulos têm correspondência z-índices, então:
- se eles são da mesma camada, um rótulo mais pequeno irá sempre ser retirada acima de um rótulo maior
- se eles são de diferentes camadas, os rótulos serão desenhados na mesma ordem como as próprias camadas (ou seja, respeitando a ordem definida na legenda)

Os diagramas também podem ter o seu índice z ajustado (mas não de dados definidos) de modo que a ordem de rotulagem e diagramas pode ser controlada.

Note que este *NÃO* permitir que os rótulos sejam traçados abaixo as feições de outras camadas, ele só controla a ordem em que os rótulos são desenhados em cima de seu mapa.

![image55](images/entries/52f3e941b047714fbaf81adc7a226e4808a82d09.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: símbolo real agora é considerado como um obstáculo para os rótulos de feições de ponto
Anteriormente, apenas o recurso próprio de ponto era tratado como um obstáculo para os rótulos. Se um símbolo grande fosse utilizado para o ponto, em seguida, as etiquetas foram autorizadas a se sobrepor a este símbolo sem incorrer no custo de obstáculo.

Agora, o tamanho real e deslocamento do símbolo prestados são considerados quando detectar se um rótulo colide com uma feição de ponto. O resultado é que o QGIS agora evita rótulos sobre símbolos de pontos em mais circunstâncias.

![image56](images/entries/7d4d3117427f938ec3a5a4a1ed013e8e4445db60.png.400x300_q85_crop.webp)

Este recurso foi financiado por City of Uster

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
## Camada legenda
### Funcionalidade: Cole um estilo para várias camadas selecionadas ou todas as camadas em um grupo na legenda
Esse recurso adiciona a possibilidade de colar o estilo de uma camada para a camada ou grupo de camadas selecionadas.

![image57](images/entries/63fd1bfff18a108796c400edf127367f30f93c4b.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por Salvatore Larosa
### Funcionalidade: Filtro de legenda por expressão
Agora é possível filtrar elementos da legenda por uma expressão. Ele foi projetado com a filtragem da simbologia ou categorização baseado em regras.

A filtragem de legenda está disponível na legenda do aplicativo principal, bem como para componentes de legenda do compositor do QGIS.

![image59](images/entries/8c957ae820bc98f0a23a7d660abd40264af6e31d.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Agence de l\'Eau Adour-Garonne (Agência de Água Adour-Garonne)](http://www.eau-adour-garonne.fr)

Este recurso foi desenvolvido por [Hugo Mercier / Oslandia](http://oslandia.com)
## Compositor de mapas
### Funcionalidade: Novas opções para elementos de filtragem de legenda
Este apresenta duas novas opções para filtrar elementos de legenda.

O primeiro, filtrar por expressão, permite aos usuários definir uma expressão para filtragem que devem ser mostrados na legenda. Somente símbolos com uma feição de correspondência serão mostrados na legenda.

A segunda opção de filtro permite que uma legenda do compositor seja filtrada para incluir somente itens que estão contidos dentro do polígono do atlas atual.

![image58](images/entries/cf32cc889370df205de51af684c4e683c3ec2dc4.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Hugo Mercier (Oslandia)](http://oslandia.com/)
### Funcionalidade: caminhos adicionais para modelos do compositor
Agora você pode definir caminhos personalizados que devem ser usados pelo QGIS para encontrar modelos do compositor. Isso significa que você pode, por exemplo, colocar vários modelos em um compartilhamento de rede e dar aos seus usuários acesso a essa pasta, além das locais que existem no próprio sistema deles. Para gerenciar os caminhos de pesquisa de modelos do compositor, consulte `Configurações -> Opções -> Compositor`

![image60](images/entries/bd36891d76ee01ee79e516b0167f403a89fa49de.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Nathan Woodrow
### Funcionalidade: Seleção múltipla de composições no gerenciador
O Gerenciador do compositor ganhou suporte para o gerenciamento de várias composições, ao mesmo tempo. Agora você pode abrir ou excluir várias composições de uma só vez usando a tecla Ctrl e selecionando várias composições da lista.

![image61](images/entries/2603b37c6a6ccec10f56f37951d9494cb44c8d0a.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Médéric Ribreux](https://medspx.fr)
## Complementos
### Funcionalidade: suporte do sistema de autenticação para o gerenciador de complementos
Suporte para o novo sistema de autenticação foi adicionado ao gerenciador de complementos. Isto permite aos usuários aplicar configurações de autenticação para ligações a repositórios de complementos, e administradores de sistema para criar o acesso autenticado a repositórios de plugins e/ou os pacotes de download de complementos.

![image62](images/entries/7b66e68eb37b27b0ecabcab7d0656985e222e8c0.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Boundless Spatial](http://boundlessgeo.com)

Esta funcionalidade foi desenvolvida por Larry Shaffer
## Processamento
### Funcionalidade: Novos algorítimos no QGIS 2.14
#### Geoalgorítimos QGIS:
- Suave: para alisar camadas de linha ou polígono.
- Inverter direção de linha.

#### geoalgoritimos GDAL/OGR:
- gdal2tiles: constrói um diretório com mosaicos TMS, PMSL e telespectadores web simples.
- gdal_retile: retalha um conjunto de peças (tiles) e/ou constrói níveis de pirâmide ladrilhados.

### Funcionalidade: testes de unidade Q/A
Para garantir a estabilidade a longo prazo do módulo de processamento, foi introduzida uma nova estrutura de teste.

Processamento de geo-algoritmos são executados após cada mudança que atinge o código-fonte do QGIS e o resultado é comparado com um conjunto de dados de controle para garantir o comportamento correto. Isto dá um feedback imediato sobre possíveis regressões.

É possível — e desejado — que mais testes sejam adicionados. Você pode ler mais sobre [como participar](https://www.opengis.ch/2016/02/04/increasing-the-stability-of-processing-algorithms/).

![image63](images/entries/4121e58bd51cfe5c8b2c0cd14d1420eaeb1f4473.png.400x300_q85_crop.webp)

Este recurso foi financiado por [O Projeto QGIS](https://www.qgis.org)

Este recurso foi desenvolvido por [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Funcionalidade: Melhoria da caixa de ferramentas
A interface simplificada foi removida e um novo e mais amigável sistema de gerenciamento de provedores foi adicionado. A funcionalidade de pesquisa de algoritmo agora também pesquisa em provedores que não estão ativos e sugere ativá-los.

![image64](images/entries/2a135d5384f592e77938c59c0563cc2d0f6c3ebf.jpg.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Víctor Olaya

Este recurso foi desenvolvido por Víctor Olaya
### Funcionalidade: processos de lote podem ser salvos e mais tarde recuperados a partir da interface de processamento em lote
![image65](images/entries/f8dec7fbc9e74dc3f4078f9710984d44b26c4fa3.jpg.400x300_q85_crop.webp)
### Funcionalidade: janelas de algoritmo mais informativas
Uma breve descrição agora é mostrada junto com os parâmetros do algoritmo, tornando fácil de entender o propósito do algoritmo.

Além disso, processos em lote agora podem ser iniciados a partir do diálogo do algoritmo, usando o botão "Executar como processo em lote..."

![image66](images/entries/c4039a87ddc906921e5e3ce47f8c7aadc7ab2263.jpg.400x300_q85_crop.webp)
### Funcionalidade: módulos GRASS7 v.net
O Processamento do QGIS 2.14 agora incorpora módulos v.net do GRASS (somente para o GRASS7). Esses módulos são um conjunto de algoritmos executados em camadas vetoriais de linhas em grafo (redes). [Um grafo](https://en.wikipedia.org/wiki/Graph_theory#Graph) é um conjunto de vértices (ou nós ou pontos) interligados por um conjunto de arestas (ou arcos ou linhas). O conjunto de arestas é frequentemente chamado de rede.

Graças aos módulos v.net, você pode calcular facilmente o caminho mais curto entre um conjunto de nós na rede ou até mesmo calcular o [mapa de isócronas](https://en.wikipedia.org/wiki/Isochrone_map) a partir de um conjunto de pontos centrais. Você também pode resolver facilmente [o complexo problema do caixeiro-viajante](https://en.wikipedia.org/wiki/Travelling_salesman_problem) a partir de uma rede e de um conjunto de nós de viagem.

algoritmos v.net muitas vezes usam uma camada de vetor de linha (para a rede) e uma camada de pontos que representar os nós que pretende utilizar para o cálculo. Certifique-se de usar uma camada de vetor de linha do gráfico verdade para a camada da rede (arestas precisam ser conectadas em vértices sem interseção entre bordas) para evitar problemas. Você também pode usar qualquer atributo da camada da rede para o cálculo de custos (o conteúdo do atributo é usado para calcular o custo de viagem da borda).

Aqui está um rápido resumo dos diferentes algoritmos que foram incluídos no processamento:
- v.net.alloc: Aloca sub-redes dos centros mais próximos.
- v.net.allpairs: Calcula o caminho mais curto entre todos os pares de nós na rede.
- v.net.arcs: Cria arcos de um arquivo de pontos.
- v.net.articulation: Calcula os [pontos de articulação](https://en.wikipedia.org/wiki/Biconnected_component) na rede.
- v.net.bridge: Calcula as [pontes](https://en.wikipedia.org/wiki/Bridge_%28graph_theory%29) da rede.
- v.net.centrality: Calcula grau, centralidade, betweenness, proximidade e eigenvector centralidade de cada nó da rede.
- v.net.components: Calcula componentes fortemente e fracamente ligados em rede.
- v.net.connect: Conecta pontos (nós) aos arcos mais próximos da rede (e adiciona bordas, se necessário).
- v.net.connectivity: Calcula conectividade de vértices entre dois conjuntos de nós na rede.
- v.net.distance: Calcula o caminho mais curto através da rede entre dois conjuntos de nós.
- v.net.flow: Calcula o fluxo máximo entre dois conjuntos de nós na rede.
- v.net.iso: Calcula o mapa isochrone da rede a partir de um conjunto de nós.
- v.net.nodes: Extrai nós de uma camada de rede/gráfico.
- v.net.nreports: Relata informações sobre os nós.
- v.net.path: Localiza o caminho mais curto na rede entre dois nós.
- v.net.report: Relata informações sobre as bordas da rede.
- v.net.salesman: Calcula o [caminho do caixeiro-viajante](https://en.wikipedia.org/wiki/Travelling_salesman_problem) a partir de um conjunto de nós na rede.
- v.net.spanningtree: Calcula a [Árvore geradora](https://en.wikipedia.org/wiki/Spanning_tree) da rede.
- v.net.steiner: Cria [uma árvore de Steiner](https://en.wikipedia.org/wiki/Steiner_tree_problem) para a rede e os nós fornecidos.
- v.net.visibility: Executa a construção do gráfico de visibilidade.

Use a aba \"Ajuda\" em cada algoritmo de Processamento do v.net para ler [a documentação oficial do GRASS7](https://grass.osgeo.org/grass70/manuals/topic_network.html) diretamente para obter mais informações.

![image67](images/entries/655bbfccc4997a5a3e3d1f5c709da5277eef6000.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Médéric Ribreux](https://medspx.fr)
## Programabilidade
### Funcionalidade: editor de função de expressão remodelado
Com autosalvamento

![image68](images/entries/b42e959476310932713777f75f5eced4826df20a.png.400x300_q85_crop.webp)
### Funcionalidade: Armazenamentno de código python de inicialização para o projeto
Adiciona uma opção e editor de código para armazenar o código de inicialização do formulário python no projeto (e no DB, já que está na seção de estilo)

![image69](images/entries/67bad1306d40aa9b32b64f4d025b77649ae2f775.png.400x300_q85_crop.webp)
### Funcionalidade: Novas opções de filtragem e ordenação para solicitação QgsFeature
QgsFeatureRequest agora suporta a configuração de um limite máximo para o número de recursos retornados. Em muitos casos, esse limite é passado para o provedor, resultando em ganhos significativos de desempenho quando apenas um número definido de recursos é necessário.

Além disso, QgsFeatureRequest agora oferece suporte à definição de ordenação para as feições retornadas. Novamente, em muitos casos, essa ordenação é delegada ao provedor para que seja executada "no lado do servidor" para desempenho ideal.

![image70](images/entries/6e136c8a4bdf4361b9307f88175369b62d4648d6.png.400x300_q85_crop.webp)
### Funcionalidade: formulário de opções de personalizadas de feições do código Python
Este recurso adiciona mais opções para o código de recurso de formulário personalizado do Python:
- carregamento de arquivo (com widget de arquivo picker)
- carregamento no ambiente (ou seja, um plug-in ou uma função Python init)
- entrar diretamente no código em um widget de entrada (opção nova)

As opções de configuração, incluindo o código Python personalizado inserido na janela são armazenados no projeto, bem como nas definições QML e podem ser exportados/restaurados a partir de um banco de dados.

![image71](images/entries/65e82ab529ee1287c631712127e1ac75f78d05c6.png.400x300_q85_crop.webp)

Este recurso foi financiado por [ARPA Piemonte](http://www.arpa.piemonte.gov.it/)

Este recurso foi desenvolvido por [Alessandro Pasotti (ItOpen)](http://www.itopen.it)
### Funcionalidade: Novas classes PyQGIS no QGIS 2,14
### Novas classes do núcleo
- [QgsAttributeEditorElement](https://qgis.org/api/classQgsAttributeEditorElement.html)
  - classe base abstrata para quaisquer elementos de um formulário de arrastar e soltar
- [QgsAttributeEditorContainer](https://qgis.org/api/classQgsAttributeEditorContainer.html)
  
  \- contêiner para editores de atributos, usado para agrupá-los visualmente em um formulário de atributos
- [QgsAttributeEditorField](https://qgis.org/api/classQgsAttributeEditorField.html)
  - elemento para carregar o elemento de um campo em um formulário
- [QgsAttributeEditorRelation](https://qgis.org/api/classQgsAttributeEditorRelation.html)
  - elemento para carregar um elemento editor de relações em um formulário
- [QgsEditFormConfig](https://qgis.org/api/classQgsEditFormConfig.html)
  - armazena e define parâmetros de configuração para formulários do editor de atributos
- [QgsFeatureFilterProvider](https://qgis.org/api/classQgsFeatureFilterProvider.html)
  
  \- fornece uma interface para modificar um QgsFeatureRequest diretamente para aplicar filtros adicionais à solicitação
- [QgsTracer](https://qgis.org/api/classQgsTracer.html) - fornece criação de gráfico e pesquisa de caminho mais curto para camadas vetoriais
- [QgsTransactionGroup](https://qgis.org/api/classQgsTransactionGroup.html)
  - interface para agrupar camadas em transações de edição únicas
- [QgsUnitTypes](https://qgis.org/api/classQgsUnitTypes.html) - funções auxiliares para vários tipos de unidades e conversões entre unidades (por exemplo, unidades de distância e área)
- [QgsVirtualLayerDefinition](https://qgis.org/api/classQgsVirtualLayerDefinition.html)
  - classe para manipular as definições de camadas virtuais
- [QgsVirtualLayerDefinitionUtils](https://qgis.org/api/classQgsVirtualLayerDefinitionUtils.html)
  - utilitários auxiliares para trabalhar com objetos QgsVirtualLayerDefinition
- [Qgs25DRenderer](https://qgis.org/api/classQgs25DRenderer.html) - renderizador de símbolo 2.5D
- [QgsGeometryGeneratorSymbolLayerV2](https://qgis.org/api/classQgsGeometryGeneratorSymbolLayerV2.html)
  - camada de símbolo do gerador de geometria
- [QgsFeatureRequest.OrderByClause](https://qgis.org/api/classQgsFeatureRequest_1_1OrderByClause.html)
  - classe para especificar uma ordem de classificação de campo para solicitações de feições
- [QgsFeatureRequest.OrderBy](https://qgis.org/api/classQgsFeatureRequest_1_1OrderBy.html)
  - uma lista priorizada de cláusulas de ordenação para classificação

### Novas classes da GUI
#### Widgets reutilizáveis:
- [QgsExternalResourceWidget](https://qgis.org/api/classQgsExternalResourceWidget.html)
  
  \- elemento para exibir um caminho de arquivo com um botão para um diálogo \"abrir arquivo\", e exibição opcional de imagens ou arquivos HTML
- [QgsFileWidget](https://qgis.org/api/classQgsFileWidget.html) - elemento para selecionar um arquivo ou uma pasta
- [QgsLegendFilterButton](https://qgis.org/api/classQgsLegendFilterButton.html)
  
  \- elemento de botão de ferramenta que permite ativar ou desativar o filtro de legenda pelo conteúdo do mapa
- [QgsMapCanvasTracer](https://qgis.org/api/classQgsMapCanvasTracer.html)
  
  \- uma extensão de QgsTracer que fornece funcionalidade extra para interagir com telas de mapa
- [Qgs25DRendererWidget](https://qgis.org/api/classQgs25DRendererWidget.html)
  - elemento para definir propriedades para um renderizador 2.5D
- [QgsColorWidgetAction](https://qgis.org/api/classQgsColorWidgetAction.html)
  - ação de elemento para embutir um selecionador de cores dentro de um menu

#### Janelas reutilizáveis:
- [QgsStyleV2GroupSelectionDialog](https://qgis.org/api/classQgsStyleV2GroupSelectionDialog.html)
  - diálogo para agrupar seleções em um estilo
- [QgsGroupWMSDataDialog](https://qgis.org/api/classQgsGroupWMSDataDialog.html)
  - diálogo para definir propriedades para um grupo WMS
- [QgsOrderByDialog](https://qgis.org/api/classQgsOrderByDialog.html)
  - diálogo para especificar a ordem de classificação de campos

## QGIS Server
### Funcionalidade: Solicitações de parâmetros STARTINDEX em WFS GetFeature
`` `STARTINDEX `` é padrão no WFS 2.0, mas é uma extensão para o WFS 1.0 implementada no QGIS Server.

`STARTINDEX` pode ser usado para ignorar algumas feições no conjunto de resultados e, em combinação com `MAXFEATURES`, oferece a capacidade de usar WFS GetFeature para paginar através dos resultados. Observe que `STARTINDEX=0` significa começar com a primeira feição, sem ignorar nenhuma.

Este recurso foi desenvolvido por [3Liz](http://3liz.com)
### Funcionalidade: showFeatureCount em GetLegendGraphic
Adicionar o parâmetro não padrão **showFeatureCount** para adicionar a contagem de feições na legenda. Para ativá-lo, **showFeatureCount** pode ser definido como *TRUE* ou *1*.

Esse recurso precisa de um servidor X falso.

![image72](images/entries/95f13aa3a1f4cb4ca8cbf7ce30e6bb278e6b9cd8.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [3Liz](http://3liz.com)
### Funcionalidade: Opção para evitar artefatos nas bordas de mosaicos
![image73](images/entries/1ded32aa2bb962fde1b9f00b891b2a04406be621.png.400x300_q85_crop.webp)
### Funcionalidade: verificador de configuração nas propriedades do projeto
Para auxiliar na configuração de um projeto para o QGIS Server, um novo verificador de configuração foi adicionado às propriedades do projeto.

Os testes de verificador por erros como:
- nomes duplicar ou nomes abreviados usados como nomes OWS
- nomes OWS inválidos
- faltando codificações em camada vetorial

![image74](images/entries/c548fc562785f400d3000e7ae1f61705c333026c.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Ifremer](http://wwz.ifremer.fr/institut_eng/)

Este recurso foi desenvolvido por [3Liz](http://3liz.com)
### Funcionalidade: Capacidades WMS INSPIRE
Nas propriedades do projeto o usuário pode:
- ativar capacidades INSPIRE
- selecionar o idioma para o serviço, a partir de 24 línguas oficiais da UE + 5 idiomas regionais
- escolher o cenário para metadados de serviço e especificar seus parâmetros

As capacidades WMS 1.3.0 refletem a configuração INSPIRE.

![image75](images/entries/4ee445bcb5e9eab3fb9bf2eda8f9b1b81bbe21c0.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [3Liz](http://3liz.com)
### Funcionalidade: Adicionar nome curto para camadas, grupos e projeto
Um certo número de elementos tem um **Nome** e **Título**. O nome é uma cadeia de texto utilizada para comunicação de máquina-a-máquina, enquanto o título é para o benefício dos seres humanos. Por exemplo, um conjunto de dados pode ter o título descritivo *Temperatura Máxima atmosférica* e ser solicitado usando o nome abreviado *Tmáx*.

Os usuários já podem definir um título para camadas e projeto. Serviços da Web OpenGeospatial, OWS (WMS, WFS, WCS), o nome é baseado no nome usado na árvore de camadas. Este nome é mais um rótulo para humanos do que um nome para comunicação máquina-a-máquina.

Para adicionar a capacidade para os usuários definirem o Nome como uma cadeia de texto para comunicação máquina-a-máquina, esse recurso adiciona:
- edição de nome curto para propriedades da camada
- Janelas de dados WMS para a árvore do grupo camada (nome abreviado, título, resumo)
- short name line edits to project properties
- adicionar um validador de expressão regular \"\^\[A-Za-z\]\[A-Za-z0-9.\_-\]\*\" à caixa de edição de nome abreviado acessível através de um método estático
- adicionar um elemento Treename nas configurações do projeto completo

De um nome curto foi definido para camadas, grupos e projeto é usado pelo Servidor QGIS como o nome da camada.

![image76](images/entries/e2345455bda9f0ed3da5e1c2750d6e2239ab8a86.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [3Liz](http://3liz.com)
## Simbologia
### Funcionaldiade: assistente de tamanho de largura variável de linha
![image77](images/entries/1d891425b0e1b9927ced6aab3e0353aed92608de.png.400x300_q85_crop.webp)
### Funcionalidade: Suporte de transparência em parâmetros de cor SVG
SVGs não empacotados para adicionar:

`fill-opacity="param(fill-opacity)"`

e

`stroke-opacity="param(outline-opacity)"`

para ativar o suporte a transparência.

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: a duplicação fácil símbolos de camadas
Um novo botão \"duplicar\" foi adicionado ao diálogo de propriedades do símbolo, o que permite que as camadas de símbolo sejam duplicadas facilmente.

![image78](images/entries/a6e2ad682852a2fb8b635395ec75f83ef584621d.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: Rendererisador 2.5D
Isso adiciona uma interface de configuração e renderização que o torna fácil de colocar todas as partes juntas que são necessárias para obter um efeito 2.5D.

Ele permite configurar alguns dos estilos e destinir se deve criar uma instalação fácil de usar.

Como cada parte do sistema é construída em torno do mecanismo de renderização e simbologia interno do QGIS, há muito o que ajustar. Para obter todas as possibilidades, basta alterar o renderizador para um renderizador graduado, categorizado ou de símbolo único durante a criação e você encontrará acesso total para aprimorar o estilo de acordo com suas necessidades.

**Este recurso foi desenvolvido por**:
- Matthias Kuhn em [OPENGIS.ch](https://opengis.ch)

**Este recurso foi financiado por**:
- Regional Council of Picardy
- ADUGA
- Ville de Nyon
- Wetu GIT cc

![image79](images/entries/8d66f8838011e7bc8fae540d56bf9ef6db20db68.jpg.400x300_q85_crop.webp)
### Funcionalidade: Permitir definição de ordem de renderização para feições
Quando feições necessitam ser renderizadas em uma ordem particular, este recurso pode ser especificado, usando uma expressão arbitrária.

Isso pode ser configurado no diálogo de configuração de simbologia da camada e pode ser um campo simples ou uma expressão complexa.

Fornece controle sobre ordem crescente ou decrescente, bem como se nulos são primeiro ou último.

Se possível, o pedido será enviado para o banco de dados (isso depende da complexidade da expressão, bem como do fornecedor da camada). Se não for possível enviar a solicitação para o banco de dados, o pedido será realizado na máquina local.

Isso é usado pelo renderizador 2.5D para renderizar feições com base em sua distância da \"câmera\".

Isto também está disponível para complementos:

    layer.getFeatures( QgsFeatureRequest().setOrderBy( 'name' ) ) -- alphabetical by name
    
**Este recurso foi desenvolvido por**: Matthias Kuhn na [OPENGIS.ch](https://opengis.ch) **Este recurso foi financiado por**: Conselho Regional da Picardia, ADUGA, Ville de Nyon, Wetu GIT cc

![image80](images/entries/e06cf21a35e070a28ce5b3b98c92f2fb1c1b881d.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
### Funcionalidade: gerador de geometrias de símbolos
O gerador de símbolos de geometria permitir o uso do mecanismo de expressão para modificar a geometria antes de processar ou mesmo a criação de novas geometrias durante a prestação com base em atributos de feições.

Isso pode usar todos os tipos de operadores espaciais como buffer, translate, intersect ou extrude com parâmetros baseados em atributos apenas para a renderização sem realmente modificar os dados na origem.
### Exemplos
#### Traduzindo uma geometria
Usado pelo o renderizador de mosaicos 2.5D

    translate( $geometry, 10, 10 )
    
#### Estilo de preenchimento para polígono
Isto gera um polígono que representa o contorno do polígono inicial (Exemplo na imagem)

    difference( buffer( $geometry , 250 ), buffer( $geometry, -250 ) )
    
Camadas com símbolos diferente podem conter geradores de geometria diferentes, isto permite que apresentam diferentes versões de uma geometria, ao mesmo tempo. O representante 2.5D serve como um exemplo.

![image81](images/entries/b06b6bc93644c051c13de162b45d9486b7af769a.png.400x300_q85_crop.webp)

Este recurso foi financiado por Regional Council of Picardy, ADUGA, Ville de Nyon, Wetu GIT cc

Este recurso foi desenvolvido por [Matthias Kuhn, OPENGIS.ch](https://opengis.ch)
## Interfaçe de usuário
### Funcionalidade: tabela de atributos podem ser atualizadas
Uma opção para recarregar atributos dentro da tabela de atributo já está disponível.

![image82](images/entries/4623399cb1f63e2c6fa80c72a6aea17b6c63bb3e.png.400x300_q85_crop.webp)
### Funcionalidade: Renderizador diretamente definido e símbolo de classe de cores do menu de contexto na legenda
Mostra um widget de paleta de cores no menu, o que permite que você edite a cor de um símbolo de forma interativa, sem ter que abrir uma única caixa de diálogo!

![image83](images/entries/3159457a414ea61f8f40659af5c9561882a44fe1.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: Editar símbolos da legenda diretamente na árvore de camadas
Isso adiciona um novo item \"editar símbolo\" ao menu de clique com o botão direito para um item de legenda filho do renderizador (por exemplo, categorias para o renderizador categorizado). Selecioná-lo abre um diálogo editor de símbolo que permite editar diretamente o símbolo da classe. É muito mais rápido do que abrir as propriedades da camada e passar pela aba de estilo. Você também pode dar um duplo-clique em um item filho para abrir o editor de símbolo imediatamente.

![image84](images/entries/e7b2447e329507f0b27e855111ffa038b1ccc353.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)
### Funcionalidade: Mostrar/ocultar todos os itens de legenda através do menu de contexto
Permite ativar ou desativar todos os itens de símbolos para camadas categorizadas/graduadas/baseadas em regras através do menu de clique com o botão direito em um item. Anteriormente, você teria que alternar cada item manualmente, um por um.

![image85](images/entries/c526cf9c28c92dde193490a2707c1fe2e0a58ea6.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson](http://nyalldawson.net)

{{<content-end >}}
