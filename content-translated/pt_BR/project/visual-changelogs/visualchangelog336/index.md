---
HasBanner: false
draft: false
releaseDate: '2024-02-23'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.36
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.36{#changelog336 }
![](images/projects/fc93f461b927dd4960936f3391cf00321f9552cc.png)

Data de lançamento: 2024-02-23

O projeto QGIS continua a expandir os limites da tecnologia geoespacial de código aberto, conforme destacado pelo lançamento do QGIS 3.36. O projeto continua a capacitar os usuários a tomar decisões espaciais ainda melhores com novos recursos e melhorias, e introduz um novo provedor de dados principal para fontes de dados da OGC SensorThings API.

Sobre o nome do nosso lançamento: o conselho do distrito de Windsor e Maidenhead foi uma das primeiras autoridades locais do Reino Unido a migrar para o QGIS (na versão 1.8!) em 2010/11. Foi em Windsor e Maidenhead que Simon Miles e Matt Travis iniciaram o grupo de usuários do QGIS no Reino Unido. A localidade até sediou a primeira reunião de um grupo de usuários. Windsor e Maidenhead também contribuíram financeiramente para vários complementos do QGIS e foram um patrocinador bronze.

Entre os novos recursos empolgantes adicionados a esta versão está um novo "Modo de Filme" para o controlador temporal que facilita a produção de mapas animados. Esta versão também traz novas funcionalidades para dicas de mapa (na Área de trabalho e no Servidor) e melhorias para a crescente coleção de funcionalidades 3D, dando aos usuários o poder de aproveitar tipos de dados avançados, como malhas, nuvens de pontos e 3D Tiles.

Para um tour rápido por todas as novas funcionalidades introduzidas, você pode assistir ao [vídeo de destaques no YouTube](https://www.youtube.com/watch?v=WS9W1fo9Aso).

[![](https://img.youtube.com/vi/WS9W1fo9Aso/0.jpg)](https://www.youtube.com/watch?v=WS9W1fo9Aso)

O QGIS é um esforço comunitário e gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e às muitas pessoas que dedicam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou contribuir para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes ou pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://qgis.org/en/site/about/sustaining_members.html) para mais detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - nosso muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" level="flagship" >}}

[Clique aqui para ver todos os nossos membros mantenedores]({{< ref "/funding/membership/members.md" >}})

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - na verdade, queremos incentivar as pessoas em todo o mundo a usá-lo, independentemente de seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.
## Mudanças Incompatíveis
### Recurso: Provedor de Processamento OTB removido
**Devido à falta de manutenção contínua, tomamos a difícil decisão de remover o provedor de Processamento Orfeo ToolBox (OTB) do QGIS. Quaisquer usuários, complementos ou scripts que exijam esta funcionalidade precisarão ser modificados de acordo.**

Membros motivados da comunidade do QGIS são encorajados a criar um complemento mantido pela comunidade de terceiros para restaurar o suporte ao OTB.
## Temporal
### Recurso: "Modo de Filme" para o controlador temporal
Adicionamos um modo "Filme" totalmente novo ao controlador temporal. Este modo foi projetado para facilitar a criação de filmes animados a partir de mapas. Ao contrário dos outros modos do controlador temporal, enquanto o modo de filme está ativado, nenhum filtragem de dados baseada no tempo é realizada.

No modo filme, você pode definir o número total de quadros para o seu filme e a animação progredirá quadro a quadro para esse número de quadros, avançando o quadro de configurações do mapa atual (e a variável de expressão @frame\_number) em cada etapa. Você pode então usar símbolos animados ou alterar sua simbologia usando a variável de expressão @frame\_number para criar mapas dinâmicos e animados.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Interfaçe de usuário
### Recurso: Propriedades de camada personalizadas nas propriedades da camada do mapa
Adicionamos a exibição de propriedades de camada personalizadas para camadas de mapa dentro da aba de informações de propriedades da camada, facilitando para os usuários visualizarem quaisquer metadados e propriedades adicionais associados às suas camadas de mapa.

![](images/entries/393384efc22e1add7f41288a80b6e4bbd681b68d.webp)

Este recurso foi desenvolvido por [Jorge Alexandre Delesderrier da Silva](https://github.com/jadsilva)
### Recurso: Salvamento mais fácil de projetos e imagens
Na versão 3.36, tornamos o QGIS um pouco mais inteligente na forma como ele lida com o salvamento de projetos e imagens. O tipo de projeto (.qgz, .qgs) ou formato de imagem (.png, .jpg, .tif, etc.) é agora (por padrão) determinado por qualquer extensão de arquivo que você tenha digitado no diálogo de salvamento. Isso permite uma experiência de usuário mais rápida ao mudar de um formato para outro, já que você não precisa definir manualmente um formato explícito com antecedência através da caixa de combinação de formatos!

![](images/entries/6585d31ab7870351c8b58c9bec57e36df50f3018.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin (OPENGIS.ch)](https://www.opengis.ch/)
## Simbologia
### Recurso: Controlar a altura da imagem para camadas de símbolo de preenchimento raster
Introduzimos uma nova configuração para o tipo de símbolo "preenchimento raster", que permite controlar a largura e a altura do padrão de preenchimento de forma independente. (Anteriormente, essas configurações estavam vinculadas entre si). Agora você é capaz de criar preenchimentos raster esticados nas direções horizontal ou vertical, oferecendo mais flexibilidade para a criação de seus símbolos personalizados.

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Novo tipo de camada de símbolo "Linha preenchida"
Adicionamos um novo tipo de símbolo de linha para "linhas preenchidas". Assim como o antigo tipo de símbolo "Marcador preenchido" oferece para símbolos de marcador, esta opção renderizará linhas usando **qualquer** símbolo de preenchimento do QGIS. Isso significa que agora você pode renderizar linhas preenchidas com gradientes, hachuras de linha, preenchimentos raster e muito mais!

![](images/entries/5117e44fbe7ec55216b8fd1242c2721a78032dc0.gif)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Malha
### Recurso: Rotulagem de malha
Na versão 3.36, adicionamos suporte a rotulagem para camadas de malha. Os rótulos podem ser aplicados a vértices de malha ou a faces de malha, e podem aproveitar todas as opções avançadas de formatação e configurações de aparência que você obtém para rótulos vetoriais. As configurações de rotulagem estão disponíveis através do diálogo de propriedades da camada e do painel de estilização da camada. A ativação e desativação dos rótulos de malha também pode ser feita convenientemente através do menu de contexto do painel de camadas.

![](images/entries/42674b6a42180aa567bf76ec53db917e191f4595.webp)

Este recurso foi financiado por GÖTEBORGS STAD

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Feições 3D
### Recurso: Controle de cor definido por dados para renderização simples de linhas 3D
Agora você pode definir uma cor dinâmica e definida por dados para linhas 3D renderizadas usando a opção "Renderizar como linhas 3D simples". Isso é extremamente útil para visualizar feições de linha em 3D, por exemplo, exibir dutos subterrâneos em cores diferentes com base em suas classificações.

![](images/entries/609eca4c0ebaa0b4dbf12d0dc4f4fae3fab5dc29.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Iluminação e material "Phong" aprimorados
O shader Phong é usado como o material padrão para exibir feições vetoriais nas vistas 3D do QGIS. Para a versão 3.36, este shader foi aprimorado para lidar melhor com parâmetros de ambiente e brilho. Além disso, tomamos o cuidado de garantir que exatamente o mesmo sombreamento seja aplicado, independentemente do tipo de geometria subjacente (pontos, linhas ou polígonos) e independentemente de as cores de símbolos definidas por dados estarem em uso ou não. Isso oferece aos usuários um material muito mais previsível e fácil de configurar para suas vistas 3D.

Para facilitar a configuração de materiais mais bonitos, também adicionamos novos controles para modificar a intensidade das contribuições de iluminação ambiente, difusa e especular.

![](images/entries/267232fa32fc1510a5c27c0364451699c1f415a1.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Material metálico rugoso "baseado em física"
Para mapas 3D ainda mais bonitos, adicionamos uma nova escolha de material para um material de "renderização baseada em física" (PBR). Este material permite definir a cor base da superfície e quão "metálica" e "rugosa" ela deve parecer. Este material é simples de configurar e obter ótimos resultados, sendo esperado que se torne o material padrão em um futuro lançamento do QGIS.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Definir extensões de cena 3D em mapas 2D
Adicionamos uma ação de Atalho à barra de ferramentas do mapa 3D que permite aos usuários desenhar rapidamente um limite de extensão para a cena em um mapa 2D.

![](images/entries/41d95a9ad7be81ca3c8dd95a47674b356d625f1b.gif)

Este recurso foi financiado por Natural Resources Canada

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Nuvens de pontos
### Recurso: Substituições de tamanho para classificação de nuvem de pontos
No QGIS 3.36, agora você pode substituir o tamanho de ponto padrão para categorias discretas em vistas 2D e 3D.

Uma nova coluna "Tamanho" foi adicionada ao elemento de categorias, que aparecerá em branco quando uma categoria herdar o tamanho de ponto padrão, mas permite especificar manualmente o tamanho com entrada numérica. Definir o valor de Tamanho como 0 para uma categoria fará com que ela volte a usar o tamanho de ponto padrão da camada.

Você também pode usar o menu de contexto do botão direito para definir o tamanho do ponto para várias categorias selecionadas de uma só vez.

![](images/entries/1be03fcdc04fd2f382222b9de4c41a8528090b0d.webp)

Este recurso foi financiado por Natural Resources Canada

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Renderizar nuvens de pontos como uma superfície em mapas 2D
Adicionamos uma nova opção para a estilização 2D de nuvens de pontos que corresponde a "Renderizar como uma superfície (triangundada)".

Quando ativado, o QGIS realizará uma triangulação de Delaunay em tempo real dos pontos na vista de mapa atual e renderizará a camada como triângulos preenchidos em vez de pontos individuais. A cor de cada ponto é mantida e interpolada dentro de cada triângulo.

O sombreamento global do mapa também é suportado com a nova opção, de modo que, quando ativado, a elevação dos pontos seja retida e uma instância rasterizada dos triângulos com elevações interpoladas possa ser fornecida ao mapa de elevação.

Quando "Renderizar como uma superfície" está ativado, a ordem de desenho é ignorada e todos os pontos de entrada participam da triangulação.

Também adicionamos uma opção para filtrar triângulos grandes (com base no comprimento máximo de uma aresta de um triângulo), o que permite visualizar lacunas de dados, mas a renderização 2D fornece apenas filtragem com base no comprimento horizontal dos triângulos.

Certifique-se de conferir a [Pull Request](https://github.com/qgis/QGIS/pull/55332) do recurso no GitHub para ver uma demonstração da nova funcionalidade em diferentes modos e contextos.

![](images/entries/cc7d5061c43b895106162fc314cbd6712ee8256c.webp)

Este recurso foi financiado por Natural Resources Canada

Esta funcionalidade foi desenvolvida por [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Renderização de nuvem de pontos mais rápida pelo cache de blocos de dados decodificados
Quer uma renderização de nuvem de pontos ainda mais rápida? Bem, o QGIS agora suporta a renderização de nuvens de pontos de forma mais rápida usando um cache para armazenar nós que já foram decodificados.

Essa otimização evita descomprimir os mesmos nós várias vezes ao mover (pan) ou ampliar/reduzir (zoom), especialmente ao usar fontes de dados compactadas, como arquivos formatados em LAZ.

(Um cache de tamanho fixo de 200 MB é usado e compartilhado em todas as camadas de nuvem de pontos e telas (2D, 3D e Perfis de Elevação).)

Este recurso foi financiado por Natural Resources Canada

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Preservação de metadados durante a conversão COPC
A ferramenta Untwine (responsável pelas conversões de nuvens de pontos para o formato COPC dentro do QGIS) foi atualizada para a versão 1.3. Isso inclui várias correções e pequenas melhorias. Entre as melhorias, a conversão para COPC agora preserva os seguintes metadados dos arquivos LAS/LAZ:
- Codificação global
- Hora de criação (ano + dia)
- Deslocamento XYZ

Este recurso foi financiado por Natural Resources Canada

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Melhor tratamento de sinalizadores de classificação
Os arquivos LAS/LAZ podem incluir quatro sinalizadores para cada ponto (sintético, ponto-chave, retido, sobreposição). Nas versões anteriores do QGIS, todos eles eram expostos em `ClassificationFlags` como um único valor combinado. Isso tem sido impraticável quando um usuário precisa usar um desses sinalizadores para filtragem ou visualização.

Para a versão 3.36, reformulamos as coisas para que esses sinalizadores estejam disponíveis como atributos separados tanto para visualização (por exemplo, usando o renderizador de Classificação) quanto para filtragem em expressões. Consequentemente, removemos o atributo antigo `ClassificationFlags`.

Este recurso foi financiado por Natural Resources Canada

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Expressões
### Recurso: Apelido de mínimo/máximo para min/max em agregações
Adicionamos alguns novos apelidos para argumentos nas funções de expressão agregada, de modo que "minimum" e "maximum" possam ser usados em vez de "min" e "max" para essas funções.

![](images/entries/7f06f7f34b8a3fb756e8a982bb734d0439eadbdd.webp)

Este recurso foi desenvolvido por [Harrissou Sant-anna](https://github.com/DelazJ)
### Recurso: Variável @counter para array\_foreach
Adicionamos uma nova variável "@counter" à função `array_foreach` nas expressões. Entre outras coisas, isto permite combinar valores em múltiplos campos de matriz.

Exemplo:

`array_foreach( "field_1", @element || ' ' || "field_2"[@counter] )`

Este recurso foi desenvolvido por [Björn Hinkeldey](https://github.com/pathmapper)
### Recurso: Inserção de expressão melhorada
Para tornar o QGIS 3.36 ainda mais amigável ao usuário, ajustamos o comportamento de "Inserir/Editar Expressão". Agora,
- Se algum texto estiver selecionado e sua seleção estiver dentro de uma expressão (ou seja, entre "\[%" e "%\]"), o editor de expressão selecionará a expressão inteira
- Se nenhum texto estiver selecionado e o cursor estiver dentro de uma expressão, a expressão inteira será selecionada
- Caso contrário, o editor de expressão será aberto com a sua seleção existente.

Além disso, adicionamos um novo botão "Inserir/Editar Expressão" à aba Dica de Mapa (MapTip) nas propriedades da camada vetorial.

Este novo comportamento de edição de expressões também se aplica a rótulos de layout de impressão, títulos e decorações de direitos autorais, bem como a itens de anotação.

![](images/entries/47a92c468b14da4ef7fc15ad131e52bb3ee4e477.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Gestão de dados
### Recurso: Alternar Seleção na janela Organizar colunas
Adicionamos um botão Alternar Seleção ao diálogo Organizar Colunas para melhorar a sua capacidade de gerenciar conjuntos de dados com um grande número de campos.

O novo botão Alternar Seleção (assim como os botões Desselecionar ou Selecionar Tudo) só aparecerá quando houver mais de 5 campos em uma camada.

![](images/entries/d42005a9561cdc035cfa20f034b7a33fc9829522.gif)

Este recurso foi desenvolvido por [Celia Buira](https://github.com/CeliaBuira)
## Processamento
### Recurso: argumento --skip-loading-plugins para qgis\_process
A ferramenta de interface de linha de comando `qgis_process` beneficia-se de um novo argumento `--skip-loading-plugins`. Se especificado, isso pode resultar em tempos de execução mais rápidos para comandos como `qgis_process plugins`, que agora podem listar os complementos instalados \*\*sem\*\* carregá-los.

Este recurso foi financiado pelo [Instituto de Pesquisa para a Natureza e Floresta (INBO)](http://www.inbo.be/en)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Clique para abrir caminhos de saída nos logs de processamento
Um novo atalho super útil que adicionamos ao 3.36 é que quaisquer caminhos de saída (como arquivos, pastas ou saídas HTML) no log de processamento agora são clicáveis, permitindo que você abra diretamente a pasta contendo o arquivo e pré-selecione o arquivo gerado!

![](images/entries/52699edf93f7fb8710fe715ccc5482ac2f299c9c.webp)

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmos de cobertura vetorial
O QGIS 3.36 introduz uma série de novas ferramentas para trabalhar com camadas de cobertura vetorial. "Coberturas vetoriais" são camadas de polígonos onde espera-se que as feições sejam vizinhas umas das outras, sem sobreposições ou lacunas, como camadas de limites administrativos. Esses novos algoritmos de processamento expõem ferramentas para trabalhar com coberturas, incluindo:
- **Validar cobertura**: Este algoritmo analisa uma cobertura para encontrar locais onde a premissa de arestas correspondentes exatas não é atendida.
- **Simplificar cobertura**: Este algoritmo aplica uma simplificação de Visvalingam–Whyatt às arestas em uma cobertura, mantendo uma cobertura válida (ou seja, nenhuma aresta se cruzará ou se tocará após a simplificação)
- **Dissolver cobertura**: Este algoritmo fornece uma abordagem altamente otimizada para união de polígonos a partir de uma camada de cobertura, quando comparado com as ferramentas padrão de Dissolver.

Essas novas ferramentas dependem da funcionalidade da biblioteca de manipulação de geometria GEOS. Nossos agradecimentos aos mantenedores do GEOS por tornar este trabalho possível!

![](images/entries/c9fa268bf003676d082860bdc8f8bfe53bee66d8.webp)

<div class="col-lg-8 col-md-offset-1">

</div>

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Algoritmo "Exportar Camadas para DXF" melhorado
Introduzimos uma série de novos parâmetros para o algoritmo "Exportar Camadas para DXF", para corresponder à funcionalidade de sua contraparte fora do processamento:
- Um parâmetro de extensão para filtrar as feições a serem exportadas
- Um parâmetro de tema de mapa para substituir a simbologia das camadas ao exportar

Também corrigimos várias deficiências no algoritmo, incluindo a omissão de camadas nas quais nenhuma feição foi exportada.

![](images/entries/c151ba5e35152faf79d23401181bf21da3f46bca.webp)

Este recurso foi financiado pelo [Grupo de Usuários Suíços do QGIS (QGIS-CH)](https://www.qgis.ch/)

Este recurso foi desenvolvido por [Mathieu Pellerin (OPENGIS.ch)](https://www.opengis.ch/)
### Recurso: Inicialização mais rápida do Provedor GRASS
Reformulamos o backend do Provedor GRASS de Processamento, o que ajuda a reduzir os tempos de inicialização para este complemento (especialmente em instalações do Windows!). Isso é especialmente benéfico para usuários da ferramenta `qgis_process`, que experimentarão tempos de execução visivelmente mais rápidos para esta ferramenta.

Este recurso foi financiado pelo [Instituto de Pesquisa para a Natureza e Floresta (INBO)](http://www.inbo.be/en)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Inicialização mais rápida do qgis\_process
Para a versão 3.36, melhoramos substancialmente a velocidade de inicialização do comando `qgis_process`. Isso foi feito aplicando uma variedade de otimizações dentro do QGIS, como o carregamento tardio (lazy loading) das estruturas de bibliotecas de autenticação e estilo para que essas estruturas sejam inicializadas apenas quando necessário, e reformulando a lógica de migração de configurações de usuário entre diferentes versões do QGIS para evitar trabalho desnecessário.

Juntas, essas melhorias reduziram os tempos de inicialização do `qgis_process` de vários segundos para menos de um segundo!

Este recurso foi financiado pelo [Instituto de Pesquisa para a Natureza e Floresta (INBO)](http://www.inbo.be/en)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
## Opções de aplicativo e projeto
### Recurso: opção "localhost" para redirecionamentos OAuth2
Alguns provedores OAuth2, como o Microsoft Sharepoint, requerem hosts de redirecionamento específicos por motivos de segurança. Eles podem não aceitar o redirecionamento padrão "http://127.0.0.1", permitindo em vez disso apenas "https://127.0.0.1" ou "http://localhost".

Para garantir a compatibilidade com esses provedores sem a complexidade de configurar o HTTPS, adicionamos uma nova opção para usar "localhost" como o host de redirecionamento para autenticação OAuth2.

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: seleção da taxa de transmissão (baud rate) do sensor de porta serial
Para a versão 3.36, agora você pode personalizar a velocidade de conexão (taxa de transmissão ou baud rate) a ser usada para sensores de porta serial. Anteriormente, esse parâmetro era fixo em 9600 baud, limitando a compatibilidade com vários tipos de sensores, como sensores NMEA que exigem 4800 baud. Agora você pode se conectar a uma variedade maior de sensores ajustando a taxa de transmissão para atender a requisitos específicos.

![](images/entries/5c594b33da01255f2c3b2b126ee2221ff484fc6f.webp)

Este recurso foi desenvolvido por [Jorge Tornero](https://github.com/jtornero)
## Navegador
### Recurso: Abrir camadas com o Gerenciador de Fonte de Dados a partir do navegador
Introduzimos uma nova opção no menu de contexto do navegador do QGIS para "Abrir com o Gerenciador de Fonte de Dados...". Esta opção está disponível para camadas que usam o provedor OGR (incluindo fontes GPKG), provedor GDAL (camadas raster) e camadas SpatiaLite. Quando ativado, um diálogo será aberto na aba de fonte de dados das propriedades da camada, com os valores de campo relevantes preenchidos previamente para abrir a camada diretamente no QGIS, o que permite definir opções de abertura de arquivo mais abrangentes diretamente a partir do navegador.

Esta funcionalidade traz consigo o método `ConfigureFromUri`, que foi desenvolvido para as APIs Python e C++. Este método permitirá que os widgets de seleção de fonte abram e configurem o gerenciador de fonte de dados diretamente a partir de um URI de fonte de dados, permitindo o desenvolvimento de opções de carregamento de dados mais sofisticadas, como dentro de complementos e ao usar o utilitário Alterar Fonte de Dados.

![](images/entries/b4ae363066776c62fe90d2dd926089f7a764d37f.gif)

Este recurso foi financiado pela NOAA

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Provedores de dados
### Recurso: Provedor de Dados SensorThings
Para a versão 3.36, introduzimos um novo provedor de dados principal para fontes de dados da API OGC SensorThings.

A [API SensorThings](https://docs.ogc.org/is/15-078r6/15-078r6.html) é uma especificação OGC para sensores da Internet das Coisas (IoT) que complementa os protocolos de comunicação existentes dentro do ecossistema de IoT.

Esta funcionalidade foi desenvolvida em conformidade com a [QEP 257](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/257) e introduz novos painéis no Navegador do QGIS, no Gerenciador de Fonte de Dados e na aba Fonte das Propriedades da Camada para que os usuários configurem conexões com fontes de dados SensorThings.

Tivemos o cuidado de garantir que as fontes de dados SensorThings sejam carregadas da maneira mais otimizada possível, fornecendo uma maneira simplificada e amigável para carregar dados SensorThings em seus projetos do QGIS. No entanto, isto é apenas o começo, e temos mais funcionalidades e melhorias planejadas para o acesso a fontes SensorThings no QGIS 3.38!

![](images/entries/3802b455a5bdad53b1c7b8e9a7877b3c5988106f.webp)

Este recurso foi financiado por [BRGM](https://www.brgm.fr/en), PEPR OneWater - Eau Bien Commun da França ([https://www.onewater.fr/en](https://www.onewater.fr/en), ANR-22-PEXO-0009, sob o Programa Future France 2030) e [Water4All Partnership](https://www.water4all-partnership.eu/)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Suporte a documentos WFS com esquemas de feições complexas
Aprimoramos o provedor WFS para adicionar suporte a esquemas de feições complexas. A implementação expõe propriedades de tipos WFS complexos como conteúdo JSON, convertido de suas representações XML originais.

Para mais detalhes, consulte a [Proposta de Melhoria do QGIS](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/277).

![](images/entries/587b31f23c77cdbd1589932f716759d3c2d3c015.webp)

Este recurso foi financiado pelo [grupo de usuários do QGIS da Alemanha](https://qgis.de/)

Este recurso foi desenvolvido por [Even Rouault](https://github.com/rouault)
## QGIS Server
### Recurso: WMS GetMap em formato PDF
O QGIS Server agora oferecerá suporte a respostas em formato PDF para solicitações GetMap.

Este recurso foi desenvolvido por [mhugent](https://github.com/mhugent)
### Recurso: aba de propriedades do QGIS Server para camadas de mosaico vetorial
O Diálogo de Propriedades da Camada para camadas de mosaico vetorial agora incluirá uma seção para editar as configurações de camada do QGIS Server, fornecendo a capacidade de configurar definições específicas da camada, como nome curto, resumo e outros metadados.

![](images/entries/4dd2ce2af31695f8e917b037c7dfcaaa798dd575.webp)

Este recurso foi desenvolvido por [Sandro Mani](https://github.com/manisandro)
### Recurso: Regra JSON para GetLegendGraphics
Adicionamos um novo parâmetro `SHOWRULEDETAILS` para serviços WMS, que anexará um item de **regra** na entrada da legenda. A regra descreve a expressão de filtro usada na respectiva camada ao realizar uma solicitação `GetLegendGraphic` usando a opção de formato JSON.

Por exemplo, a solicitação:

`text GET /?SERVICE=WMS&VERSION=1.30&REQUEST=GetLegendGraphic&LAYERS=layer1&FORMAT=application/json&SHOWRULEDETAILS=1`

Retornará a resposta JSON que inclui um campo `rule` quando apropriado:

`json `

Este recurso foi financiado por Kristianstadt

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Adicionar dica de mapa (maptip) para GetFeatureInfo de camada raster
O suporte a dicas de mapa foi adicionado para respostas GetFeatureInfo de camadas raster, ao solicitar com o parâmetro `WITH_MAPTIP=TRUE`. Isso corresponde ao comportamento existente que estava em vigor para camadas vetoriais.

Neste contexto, a variável `layer_cursor_point` armazena a posição do GetFeatureInfo, de modo que as dicas de mapa que funcionam no QGIS Desktop também funcionem com o GetFeatureInfo do QGIS Server.

Este recurso foi desenvolvido por [Björn Hinkeldey](https://github.com/pathmapper)
### Recurso: Parâmetro WMS para solicitar apenas a dica de mapa para respostas de informações de feições em HTML
Adicionamos um novo valor `HTML_FI_ONLY_MAPTIP` para o parâmetro de fornecedor WMS existente `WITH_MAPTIP`.

Se definido, a resposta HTML de informações de feição inclui apenas a dica de mapa (maptip), o que dá controle total sobre a resposta HTML usando, p.ex., o editor de dicas de mapa integrado que possui uma bela pré-visualização.

Este recurso foi desenvolvido por [Björn Hinkeldey](https://github.com/pathmapper)
### Recurso: Opção para ignorar o atributo "name" para grupos no WMS GetCapabilities
Adicionamos uma nova configuração em nível de projeto para **Ignorar atributo de nome para grupos**. Isso é desativado por padrão, mas habilitá-lo permite excluir nomes de grupos de uma resposta GetCapabilities em uma requisição WMS. Isso evita a duplicação de nomes em instâncias onde uma camada e um grupo compartilham o mesmo nome, preservando o elemento de grupo e alinhando melhor as capacidades do QGIS Server com a Especificação WMS da OGC.

Por exemplo:

`text <Layer queryable="1"> <Name>layer_name</Name> <--- this will be skipped when option is enabled <Title>Human readable name</Title>`

Este recurso foi desenvolvido por [Tomas Straupis](https://github.com/tomass)
## Complementos
### Recurso: Usar a camada ativa ao importar dados vetoriais com o DB Manager
Ao importar dados vetoriais no complemento principal DB Manager, a caixa de combinação "Entrada" ("Input"), que é populada com todos os dados vetoriais na árvore de camadas, agora é definida automaticamente para a camada ativa sempre que possível. Esta pequena alteração torna-o muito mais amigável ao usuário, especialmente ao trabalhar com projetos grandes e complexos!

![](images/entries/1c69e30e80b5ef71d5dec8a3c6b4854f191f22cc.webp)

Este recurso foi desenvolvido por [Patrice Pineault](https://github.com/TurboGraphxBeige)
## Programabilidade
### Recurso: Expor visualizações 3D para o PyQGIS
Agora você tem a capacidade de criar, listar e fechar visualizações 3D a partir do Python, correspondendo à funcionalidade de suas contrapartes 2D.

Reformulamos várias classes de aplicativos para introduzir suporte aos seguintes métodos de `iface`:
- `createNewMapCanvas3D`: Cria uma instância de visualização 3D nomeada
- `closeMapCanvas3D`: Fecha uma visualização 3D pelo nome
- `mapCanvases3D`: Lista as visualizações 3D existentes no contexto do projeto

Exemplo:

\`\`\`
> > > iface.createNewMapCanvas3D('my new 3d view') iface.mapCanvases3D() \[\] iface.closeMapCanvas3D('my new 3d view') iface.mapCanvases3D() \[\] \`\`\`
> > 
> 

Este recurso foi financiado por Natural Resources Canada

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Métodos otimizados para converter geometrias GeoJSON em QgsGeometry
Adicionamos alguns métodos altamente otimizados que permitem a construção direta de geometrias (QgsGeometry) a partir de objetos JSON brutos, em vez de exigir tradução através de estruturas de geometria de outra biblioteca. Esses métodos são expostos através da nova chamada de API `QgsJsonUtils.geometryFromGeoJson`.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: As classes do Qt WebEngine agora podem ser usadas por complementos
Nas versões anteriores do QGIS, uma incompatibilidade entre as classes modernas "WebEngine" do Qt e a estrutura 3D do QGIS impedia que os complementos do QGIS usassem quaisquer widgets do WebEngine. Esta foi uma deficiência significativa, pois os widgets "WebKit" mais antigos do Qt eram muito limitados, lentos e não ofereciam suporte a muitos recursos essenciais do JavaScript moderno.

Na versão 3.36, reformulamos a forma como o QGIS 3D é inicializado para remover essa incompatibilidade. Scripts e complementos agora podem usar com segurança as classes WebEngine do Qt sem problemas!

Este recurso foi financiado por <https://qgis.org>

Este recurso foi desenvolvido por QGIS.org
### Recurso: Suporte a Sistema de Referência de Coordenadas vertical e composto em widgets de SRC
Como parte do projeto de subsídio do QGIS em andamento para o manuseio de SRC vertical (consulte [QEP 267](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/267)), todos os sistemas de referência de coordenadas do QGIS agora podem ser definidos para mostrar apenas SRC vertical ou composto. Isso permite que complementos e scripts apresentem aos usuários opções de SRC vertical, prontas para uso em objetos QgsCoordinateTransform para transformações de SRC vertical.

Consulte QgsCoordinateReferenceSystemProxyModel.Filter para ver as opções de filtragem de SRC disponíveis para uso nesses widgets.

Este recurso foi financiado por [QGIS.org](https://qgis.org)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](https://north-road.com)
### Recurso: Suporte ao Python em compilações do Qt6
Embora a versão 5.15 continue sendo a versão recomendada do Qt para compilar o QGIS, temos trabalhado arduamente para adicionar suporte total às compilações do QGIS com o Qt 6. Isso é necessário para atender aos requisitos modernos da Área de trabalho, como total compatibilidade com ambientes Linux baseados em Wayland e para compilações otimizadas para Apple Silicon.

O QGIS 3.36 traz suporte para a execução do Python em compilações do Qt 6 e habilita o uso da biblioteca PyQGIS dentro do Qt 6. Este é um marco significativo em nossa jornada contínua rumo ao suporte total ao Qt 6!

Este recurso foi financiado por [QGIS.org](https://qgis.org)
### Recurso: Adicionar meshMenu à interface do QGIS
`meshMenu` foi adicionado ao objeto `iface`, oferecendo aos complementos e scripts uma maneira fácil de estender o menu de malha.

Este recurso foi desenvolvido por [Loïc Bartoletti](https://oslandia.com/)
### Recurso: Servidor: método onProjectReady para complementos de filtro
O novo método `onProjectReady` é chamado após a instância `QgsProject` estar pronta para uma solicitação do servidor e antes de entrar na lógica principal para serviços principais.

O método `onRequestReady` é chamado após o `QgsRequestHandler` estar pronto e preenchido com parâmetros, mas antes de a instância de `QgsProject` estar pronta.

Você pode usar `onProjectReady` para realizar operações no nível do projeto, como adicionar variáveis, verificar categorias de camada vetorial, etc.

Este recurso foi financiado por 3Liz

Este recurso foi desenvolvido por [rldhont](https://github.com/rldhont)
### Recurso: Adicionar métodos de comparações difusas
Adicionamos novos métodos para `fuzzyEquals` e `fuzzyDistanceEquals` às classes de geometria do QGIS. Esses métodos comparam objetos geométricos com uma tolerância para pequenas variações, aprimorando a precisão dos cálculos de igualdade e distância. Eles serão particularmente úteis em cenários onde correspondências exatas podem não ser viáveis ou necessárias.

\`\`\`python epsilon = 0.001 geom1 = QgsLineString(QgsPoint(0.0, 0.0), QgsPoint(0.001, 0.001)) geom2 = QgsLineString(QgsPoint(0.0, 0.0), QgsPoint(0.002, 0.002))

self.assertNotEqual(geom1, geom2) \# epsilon = 1e-8 aqui

self.assertTrue(geom1.fuzzyEqual(geom2, epsilon)) self.assertFalse(geom1.fuzzyDistanceEqual(geom2, epsilon)) \`\`\`

Este recurso foi financiado por [QGIS.ORG (através de GRANT)](https://qgis.org/)

Este recurso foi desenvolvido por [Loïc Bartoletti](https://oslandia.com/)
### Recurso: Métodos de linha medida
No QGIS 3.36 introduzimos o método `measuredLine` dentro de `Qgs(Multi)LineString`. Este método baseia-se no código do PostGIS por trás de ST\_AddMeasure.

Este recurso foi desenvolvido por [Loïc Bartoletti](https://oslandia.com/)
## Correções Importantes
### Recurso: Correções de bugs por Alessandro Pasotti (itOpen / qcooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Fronteira de mosaico incorreta no QGIS Server WMS | [#55747](https://github.com/qgis/QGIS/issues/55747) | Funciona para mim (aguardando feedback) |  |
| SLD: Travamento ao salvar SLD com orientação de padrão de linha maior que 90 | [#55920](https://github.com/qgis/QGIS/issues/55920) | [PR #55928](https://github.com/qgis/QGIS/pull/55928) | [PR #55933](https://github.com/qgis/QGIS/pull/55933) |
| O salvamento de SLD ignora a configuração para exportar preenchimentos de polígonos como mosaicos png | [#55921](https://github.com/qgis/QGIS/issues/55921) | [PR #55928](https://github.com/qgis/QGIS/pull/55928) | [PR #55933](https://github.com/qgis/QGIS/pull/55933) |
| O elemento (widget) de detalhamento (drill down) não funciona quando o campo pai tem a opção de preenchimento automático ativada | [#55922](https://github.com/qgis/QGIS/issues/55922) | [PR #55940](https://github.com/qgis/QGIS/pull/55940) | [PR #55951](https://github.com/qgis/QGIS/pull/55951) |
| Interrupção ao abrir a Calculadora de Campo | [#55898](https://github.com/qgis/QGIS/issues/55898) | comentários |  |
| Regressão de WMS seguro no 3.28 / 3.34?; o serviço não carrega, mas carrega em versões anteriores do QGIS / outros clientes WMS. | [#55984](https://github.com/qgis/QGIS/issues/55984) | Funciona para mim |  |
| [QGIS Server][WMS] getLegend - Valores de camadas raster não exibidos na legenda | [#55651](https://github.com/qgis/QGIS/issues/55651) | [PR #56026](https://github.com/qgis/QGIS/pull/56026) | [PR #56257](https://github.com/qgis/QGIS/pull/56257) |
| A moldura da tabela de atributos, com "permitir que a URL seja lida como formato HTML", não tem o resultado esperado como hiperlink quando o arquivo PDF de saída é gerado a partir da solicitação "GetPrint" do QGIS Server | [#52370](https://github.com/qgis/QGIS/issues/52370) | Não é um bug |  |
| Erro "Não é possível calcular a extensão" do provedor WMS ao adicionar uma camada WMTS a partir do QGIS Server | [#47349](https://github.com/qgis/QGIS/issues/47349) | Funciona para mim |  |
| Calculadora Raster no Menu Raster - o nome da camada em tempo real ("on the fly") causa problemas | [#55890](https://github.com/qgis/QGIS/issues/55890) | [PR #56067](https://github.com/qgis/QGIS/pull/56067) | A Fazer |
| Expandir tabela/esquema PostGIS no painel de navegação aciona a inspeção lenta de todas as tabelas no esquema | [#56069](https://github.com/qgis/QGIS/issues/56069) | [PR #56090](https://github.com/qgis/QGIS/pull/56090) | [PR #56385](https://github.com/qgis/QGIS/pull/56385) |
| Regressão de WMS seguro no 3.28 / 3.34?; o serviço não carrega, mas carrega em versões anteriores do QGIS | [#55984](https://github.com/qgis/QGIS/issues/55984) | Convertido em uma solicitação de recurso após depuração |  |
| O QGIS sofre interrupção ao digitalizar com aderência (snapping) | [#53956](https://github.com/qgis/QGIS/issues/53956) | [PR #56131](https://github.com/qgis/QGIS/pull/56131) | [PR #56204](https://github.com/qgis/QGIS/pull/56204) |
| As unidades de tamanho do símbolo de elipse são perdidas ao fechar o diálogo | [#56236](https://github.com/qgis/QGIS/issues/56236) | [PR #56237](https://github.com/qgis/QGIS/pull/56237) | [PR #56248](https://github.com/qgis/QGIS/pull/56248) |
| `QgsFields` são vistos como iguais, apesar de terem diferentes configurações de elementos de edição (`QgsEditorWidgetSetup`) | [#55873](https://github.com/qgis/QGIS/issues/55873) | [PR #56264](https://github.com/qgis/QGIS/pull/56264) | [PR #56272](https://github.com/qgis/QGIS/pull/56272) |
| Expressão com quebra de linha e aspas em comentário multilinha leva a erro de sintaxe | [#55518](https://github.com/qgis/QGIS/issues/55518) | [PR #56315](https://github.com/qgis/QGIS/pull/56315) | [PR #56339](https://github.com/qgis/QGIS/pull/56339) |
| Quebra de linha e texto desaparecem na etiqueta HTML | [#55532](https://github.com/qgis/QGIS/issues/55532) | [PR #56334](https://github.com/qgis/QGIS/pull/56334) | não (arriscado) |
| Raster do Postgres: valores esparsos de rasters não são exibidos corretamente | [#55784](https://github.com/qgis/QGIS/issues/55784) | [PR #56363](https://github.com/qgis/QGIS/pull/56363) | Falhou com erro não relacionado |
| A execução de VACUUM via navegador exibe uma mensagem de erro sem identificadores | [#56377](https://github.com/qgis/QGIS/issues/56377) | [PR #56380](https://github.com/qgis/QGIS/pull/56380) | A Fazer |
| SHP: Corrigir problema não relatado com índice espacial (spatialindex) | não relatado | [PR #56366](https://github.com/qgis/QGIS/pull/56366) | [PR #56399](https://github.com/qgis/QGIS/pull/56399) |
| A subcamada WFS está ausente quando o FeatureType é adicionado a partir do navegador QGIS | [#56403](https://github.com/qgis/QGIS/issues/56403) | [PR #56404](https://github.com/qgis/QGIS/pull/56404) | A Fazer |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Recurso: Correções de bugs por Even Rouault (Spatialys)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Organizar camadas WFS em ordem ascendente (ASC) por padrão (e não descendente - DESC) | [#55693](https://github.com/qgis/QGIS/issues/55693) | [PR #55947](https://github.com/qgis/QGIS/pull/55947) | [PR #55953](https://github.com/qgis/QGIS/pull/55953) |
| O elemento (widget) Relação de Valores com Expressão de Filtro faz o QGIS sofrer interrupção no modo de edição | [#55854](https://github.com/qgis/QGIS/issues/55854) | [PR #55948](https://github.com/qgis/QGIS/pull/55948) | [PR #55952](https://github.com/qgis/QGIS/pull/55952) |
| Travamento/Interrupção ao tentar arrastar e soltar várias camadas no gpkg | [#29510](https://github.com/qgis/QGIS/issues/29510) | [PR #55950](https://github.com/qgis/QGIS/pull/55950) | A Fazer |
| Interrupção ao carregar KML | [#55963](https://github.com/qgis/QGIS/issues/55963) | [GDAL PR 9131](https://github.com/OSGeo/gdal/pull/9131) | [GDAL PR 9204](https://github.com/OSGeo/gdal/pull/9204) |
| O elemento (widget) Relação de Valores com Expressão de Filtro faz o QGIS sofrer interrupção no modo de edição | [#55854](https://github.com/qgis/QGIS/issues/55854) | [PR #55980](https://github.com/qgis/QGIS/pull/55980) | [PR #55986](https://github.com/qgis/QGIS/pull/55986) |
| O QGIS sofre interrupção quando a ferramenta de movimentação está ativa e uma camada não vetorial é selecionada | [#55492](https://github.com/qgis/QGIS/issues/55492) | [PR #55981](https://github.com/qgis/QGIS/pull/55981) | [PR #55985](https://github.com/qgis/QGIS/pull/55985) |
| Barras invertidas no final (trailing slashes) são removidas silenciosamente de strings de filtro | [#55975](https://github.com/qgis/QGIS/issues/55975) | [PR #55988](https://github.com/qgis/QGIS/pull/55988) | [PR #55993](https://github.com/qgis/QGIS/pull/55993) |
| Os pontos da camada vetorial não estão sendo importados/exibidos da fonte de dados MySQL | [#55463](https://github.com/qgis/QGIS/issues/55463) | [GDAL PR 9152](https://github.com/OSGeo/gdal/pull/9152) | [GDAL PR 9180](https://github.com/OSGeo/gdal/pull/9180) |
| OAPIF: Adicionar camada com muitos vértices congela o QGIS | [#56059](https://github.com/qgis/QGIS/issues/56059) | [PR #56066](https://github.com/qgis/QGIS/pull/56066) | [PR #56095](https://github.com/qgis/QGIS/pull/56095) |
| [Provedor PostgreSQL] Adicionar escape de namespace ausente em requisições SQL | não relatado | [PR #56173](https://github.com/qgis/QGIS/pull/56173) | [PR #56186](https://github.com/qgis/QGIS/pull/56186) |
| Exportar/Salvar feições para gpkg não mantém domínios de campo, mas o uso de Converter Formato mantém | [#56184](https://github.com/qgis/QGIS/issues/56184) | [PR #56209](https://github.com/qgis/QGIS/pull/56209) | Não apropriado |
| O QGIS trava após estabelecer uma conexão com um GeoPackage | [#56203](https://github.com/qgis/QGIS/issues/56203) | [PR #56210](https://github.com/qgis/QGIS/pull/56210) | [PR #56214](https://github.com/qgis/QGIS/pull/56214) |
| Capturar potencial QgsCsException em vários lugares; melhorar a documentação de qgscoordinatetransform.h | não relatado | [PR #56212](https://github.com/qgis/QGIS/pull/56212) | [PR #56244](https://github.com/qgis/QGIS/pull/56244) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Funcionalidade: Correções de bugs por Jacky Volpes (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Conexão com banco de dados Oracle lista a tabela várias vezes | [#55961](https://github.com/qgis/QGIS/issues/55961) | A Fazer |  |
| Discrepância booleana entre o editor de expressões e a propriedade da camada | [#55923](https://github.com/qgis/QGIS/issues/55923) | [PR #56369](https://github.com/qgis/QGIS/pull/56369) | Não |
| Usar TypeVectorAnyGeometry em múltiplos parâmetros de entrada não filtra camadas não espaciais | [#55636](https://github.com/qgis/QGIS/issues/55636) | [PR #56453](https://github.com/qgis/QGIS/pull/56453) | [PR #56459](https://github.com/qgis/QGIS/pull/56459) |
| Remover avaliação de expressão no elemento de legenda do layout | [#53442](https://github.com/qgis/QGIS/issues/53442) | [PR #56372](https://github.com/qgis/QGIS/pull/56372) | Não |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Jacky Volpes (Oslandia)](https://oslandia.com/)
### Recurso: Correção de bugs por Alexander Bruy
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| As descrições das bandas raster são exibidas duas vezes | [#55156](https://github.com/qgis/QGIS/issues/55156) | [PR #55971](https://github.com/qgis/QGIS/pull/55971) |  |
| Bad_alloc ao usar Contorno: Linha Simples com Alinhar padrão de tracejado ao comprimento da linha | [#45432](https://github.com/qgis/QGIS/issues/45432) | [PR #55969](https://github.com/qgis/QGIS/pull/55969) | [PR #55991](https://github.com/qgis/QGIS/pull/55991) |
| DB Manager usa construtor obsoleto para QgsCoordinateReferenceSystem | [#54916](https://github.com/qgis/QGIS/issues/54916) | [PR #55968](https://github.com/qgis/QGIS/pull/55968) |  |
| Harmonizar o uso de campo de texto de senha em editores de método de autenticação | não reportado | [PR #55970](https://github.com/qgis/QGIS/pull/55970) |  |
| [Assistente de dados definidos] A pré-visualização de símbolos não atualiza se a caixa de seleção "Aplicar curva de transformação" estiver desmarcada | [#24961](https://github.com/qgis/QGIS/issues/24961) | [PR #55967](https://github.com/qgis/QGIS/pull/55967) |  |
| Os diálogos do assistente de dados definidos não usam as maiúsculas/minúsculas corretas em seu nome | [#26925](https://github.com/qgis/QGIS/issues/26925) | [PR #55967](https://github.com/qgis/QGIS/pull/55967) |  |
| A ferramenta de identificação de feições não exibe as unidades do elipsoide quando "Unidades do mapa" é escolhido | [#26995](https://github.com/qgis/QGIS/issues/26995) | [PR #56003](https://github.com/qgis/QGIS/pull/56003) |  |
| (api) O uso de None em QgsMeshRendererScalarSettings gera problemas no Python | [#51033](https://github.com/qgis/QGIS/issues/51033) | [PR #55999](https://github.com/qgis/QGIS/pull/55999) |  |
| Interrupção/congelamento durante a análise de Voronoi com grande conjunto de dados de entrada | [#37263](https://github.com/qgis/QGIS/issues/37263) | funciona para mim (corrigido no QEP #217) |  |
| Preencher a aba de tabelas de atributos raster com botões não deve ser sistemático no painel Estilização de Camada | [#55501](https://github.com/qgis/QGIS/issues/55501) | funciona para mim |  |
| A lista de escalas predefinidas na vista do mapa 2D não é atualizada | [#51327](https://github.com/qgis/QGIS/issues/51327) | funciona para mim |  |
| Assistente de dados definidos: fechar o diálogo sem definir uma expressão invalida o elemento | [#24665](https://github.com/qgis/QGIS/issues/24665) | funciona para mim |  |
| Harmonizar o comportamento da camada de pontos em relação aos algoritmos de extração/filtragem de vértices | [#33502](https://github.com/qgis/QGIS/issues/33502) | [PR #55996](https://github.com/qgis/QGIS/pull/55996) |  |
| A exportação de imagem é truncada em 32768 pixels | [#41045](https://github.com/qgis/QGIS/issues/41045) | [PR #56054](https://github.com/qgis/QGIS/pull/56054) |  |
| Usar o assistente para cores definidas por dados exibe incorretamente 'gradiente personalizado' em vez do nome correto do gradiente de cores | [#48889](https://github.com/qgis/QGIS/issues/48889) | [PR #56057](https://github.com/qgis/QGIS/pull/56057) |  |
| Escalas predefinidas do projeto não substituem as escalas globais nos rótulos e elementos da vista do mapa 2D | [#51326](https://github.com/qgis/QGIS/issues/51326) | [PR #55998](https://github.com/qgis/QGIS/pull/55998) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Correções de bugs por Loïc Bartoletti (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Selecionar por Localização - O ponto que está aderido ao longo de uma polilinha só é selecionado ao usar o predicado 'Disjunto' | [#53826](https://github.com/qgis/QGIS/issues/53826) | Não é um bug (problema de tolerância e aderência) |  |
| [Topology Checker] Permitir verificar se não há pêndulos em uma segunda camada | [#52881](https://github.com/qgis/QGIS/issues/52881) | Não é um bug. Marcado como solicitação de recurso |  |
| Estilo padrão de camada de polilinha da ferramenta de importação DWG - símbolo espesso aplicado quando o campo "width" é NULL | [#55512](https://github.com/qgis/QGIS/issues/55512) | [PR #56187](https://github.com/qgis/QGIS/pull/56187) | [PR #56228](https://github.com/qgis/QGIS/pull/56228) |
| Pontos Aleatórios em Polígonos - Interrupção | [#55445](https://github.com/qgis/QGIS/issues/55445) | Não é possível reproduzir |  |
| Validação com defeito de QgsLineString fechada | [#54022](https://github.com/qgis/QGIS/issues/54022) | [PR #56130](https://github.com/qgis/QGIS/pull/56130) | [PR #56229](https://github.com/qgis/QGIS/pull/56229) |
| TIN: Ativar fromWkb/fromWkt | não relatado | [PR #56071](https://github.com/qgis/QGIS/pull/56071) | não |
| [OGC] Polígono: corrigir ordem dos anéis | não relatado | [PR #55306](https://github.com/qgis/QGIS/pull/55306) | não |
| Incapaz de adicionar camadas com geometrias M (medida) do PostGIS | [#55223](https://github.com/qgis/QGIS/issues/55223) | [PR #56199](https://github.com/qgis/QGIS/pull/56199) | [PR #56211](https://github.com/qgis/QGIS/pull/56211) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://oslandia.com/)
### Funcionalidade: Correções de bugs por Jean Felder (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| [3D] desativar vinculação de altitude se a fixação de altitude for absoluta | não relatado | [PR #56154](https://github.com/qgis/QGIS/pull/56154) | [PR #56198](https://github.com/qgis/QGIS/pull/56198) |
| Conversão inadequada de chave primária textual durante a importação com o DB Manager | [#55856](https://github.com/qgis/QGIS/issues/55856) | [PR #56243](https://github.com/qgis/QGIS/pull/56243) | [PR #56259](https://github.com/qgis/QGIS/pull/56259) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Jean Felder (Oslandia)](https://oslandia.com/)
### Recurso: Correções de bugs por Stefanos Natsis (LutraConsulting)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| [Processamento] O algoritmo "Pontos para caminho" calcula valores de atributos incorretos | [#55860](https://github.com/qgis/QGIS/issues/55860) | [PR #55917](https://github.com/qgis/QGIS/pull/55917) | [PR #55932](https://github.com/qgis/QGIS/pull/55932) |
| Corrigir congelamento da GUI ao alterar o renderizador raster | não relatado | [PR #56000](https://github.com/qgis/QGIS/pull/56000) | [PR #56077](https://github.com/qgis/QGIS/pull/56077) |
| Problema de redimensionamento da janela de propriedades da nuvem de pontos | [#43276](https://github.com/qgis/QGIS/issues/43276) | [PR #55976](https://github.com/qgis/QGIS/pull/55976) | [PR #56253](https://github.com/qgis/QGIS/pull/56253) |
| As janelas de diálogo são muito altas para algumas telas, tornando-as inutilizáveis | [#32021](https://github.com/qgis/QGIS/issues/32021) | [PR #55978](https://github.com/qgis/QGIS/pull/55978) |  |
| O renderizador de nuvem de pontos trata dados Unsigned8 como Signed8 | [#55236](https://github.com/qgis/QGIS/issues/55236) | [PR #56159](https://github.com/qgis/QGIS/pull/56159) | [PR #56252](https://github.com/qgis/QGIS/pull/56252) |
| Duplicar uma camada pressionando a tecla Ctrl enquanto arrasta resulta em uma camada que não pode ser renomeada individualmente | [#28674](https://github.com/qgis/QGIS/issues/28674) | [PR #56188](https://github.com/qgis/QGIS/pull/56188) | [PR #56193](https://github.com/qgis/QGIS/pull/56193) |
| Impedir a abertura de Propriedades da Camada ao clicar duas vezes na caixa de seleção de visibilidade no painel de camadas | [#38179](https://github.com/qgis/QGIS/issues/38179) | [PR #56190](https://github.com/qgis/QGIS/pull/56190) | [PR #56231](https://github.com/qgis/QGIS/pull/56231) |
| Após a medição de ângulo/atitude, o QGIS sofre uma interrupção | [#54773](https://github.com/qgis/QGIS/issues/54773) | [PR #56202](https://github.com/qgis/QGIS/pull/56202) | [PR #56216](https://github.com/qgis/QGIS/pull/56216) |
| Fechar o diálogo de resultado de "Medir Atitude" ou "Medir Ângulo" causa interrupção | [#46151](https://github.com/qgis/QGIS/issues/46151) | [PR #56202](https://github.com/qgis/QGIS/pull/56202) | [PR #56216](https://github.com/qgis/QGIS/pull/56216) |
| O diálogo para medir ângulo pode aparecer fora da tela | [#56192](https://github.com/qgis/QGIS/issues/56192) | [PR #56205](https://github.com/qgis/QGIS/pull/56205) | [PR #56217](https://github.com/qgis/QGIS/pull/56217) |
| O carregamento de um COPC remoto trava ao calcular estatísticas e na vista 3D | [#55210](https://github.com/qgis/QGIS/issues/55210) | [PR #56265](https://github.com/qgis/QGIS/pull/56265) | [PR #56278](https://github.com/qgis/QGIS/pull/56278) |
| Interrupção após clique com o botão direito durante o desenho de anotações de formas | [#56106](https://github.com/qgis/QGIS/issues/56106) | [PR #56157](https://github.com/qgis/QGIS/pull/56157) |  |
| Permitir excluir parte de geometria de feições de parte simples | não relatado | [PR #56279](https://github.com/qgis/QGIS/pull/56279) |  |
| O diálogo Configurações->Opções não abre mais na página específica de opções de Processamento e de opções de GPS | [#56381](https://github.com/qgis/QGIS/issues/56381) | [PR #56384](https://github.com/qgis/QGIS/pull/56384) | apenas master |
| vista do mapa 3D - alterações na simbologia de classificação de nuvens de pontos (marcar/desmarcar classes) não são aplicadas | [#56109](https://github.com/qgis/QGIS/issues/56109) | [PR #56391](https://github.com/qgis/QGIS/pull/56391) | [PR #56398](https://github.com/qgis/QGIS/pull/56398) |
| Problema com a ferramenta de georreferenciamento - QGIS 3.28.12 Firenze | [#55167](https://github.com/qgis/QGIS/issues/55167) | Não é um bug |  |
| Não é possível abrir arquivo LAS com escala X/Y/Z muito pequena | [#49317](https://github.com/qgis/QGIS/issues/49317) | Corrigido na origem |  |
| Nenhum erro é exibido ao indexar e o untwine apresentar interrupção | [#48307](https://github.com/qgis/QGIS/issues/48307) | [Untwine PR #159](https://github.com/hobuinc/untwine/pull/159) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Stefanos Natsis (LutraConsulting)](https://lutraconsulting.co.uk/)
### Recurso: Correções de bugs por Mathieu Pellerin
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| O texto na barra de mensagem de nova versão disponível está pouco visível no tema de mapeamento Noturno | [#56091](https://github.com/qgis/QGIS/issues/56091) | [PR #56455](https://github.com/qgis/QGIS/pull/56455) | [PR #56469](https://github.com/qgis/QGIS/pull/56469) |
| O texto das barras de título no gerenciador de banco de dados fica pouco visível com o tema Mapeamento Noturno | [#56105](https://github.com/qgis/QGIS/issues/56105) | [PR #56448](https://github.com/qgis/QGIS/pull/56448) | [PR #56474](https://github.com/qgis/QGIS/pull/56474) |
| Interrupção após clique com o botão direito durante o desenho de anotações de formas | [#56106](https://github.com/qgis/QGIS/issues/56106) | [PR #56447](https://github.com/qgis/QGIS/pull/56447) | [PR #56470](https://github.com/qgis/QGIS/pull/56470) |
| A caixa combinada de interpretação da seleção de fonte WMS não define o índice adequado em string de interpretação vazia | [#56418](https://github.com/qgis/QGIS/pull/56418#issuecomment-1954156134) | [PR #56441](https://github.com/qgis/QGIS/pull/56441) | [PR #56473](https://github.com/qgis/QGIS/pull/56473) |
| QGIS: Aderir geometrias à camada - nem todos os pontos estão aderindo | [#56424](https://github.com/qgis/QGIS/issues/56424) | [PR #56426](https://github.com/qgis/QGIS/pull/56426) | [PR #56449](https://github.com/qgis/QGIS/pull/56449) |
| Não é possível excluir vértices quando a tabela de atributos estiver acoplada | [#56262](https://github.com/qgis/QGIS/issues/56262) | [PR #56423](https://github.com/qgis/QGIS/pull/56423) | [PR #56439](https://github.com/qgis/QGIS/pull/56439) |
| Adicionar dica de ferramenta ausente para a categoria de estilo "Propriedades Personalizadas" | [#56362](https://github.com/qgis/QGIS/issues/56362) | [PR #56421](https://github.com/qgis/QGIS/pull/56421) | [PR #56440](https://github.com/qgis/QGIS/pull/56440) |
| Garantir que ao salvar a tela do mapa como imagem/PDF leve em consideração o fator de escala de DPI alto | não relatado | [PR #56400](https://github.com/qgis/QGIS/pull/56400) |  |
| Camadas MBTiles são válidas quando o conjunto de dados está ausente | não relatado | [PR #56296](https://github.com/qgis/QGIS/pull/56296) | [PR #56298](https://github.com/qgis/QGIS/pull/56298) |
| O resultado da verificação de restrições às vezes difere na visualização do formulário e da tabela de atributos | [#55390](https://github.com/qgis/QGIS/issues/55390) | [PR #56287](https://github.com/qgis/QGIS/pull/56287) | [PR #56318](https://github.com/qgis/QGIS/pull/56318) |
| As restrições não se comportam corretamente no elemento de intervalo quando um campo é exibido duas vezes em um formulário | [#55607](https://github.com/qgis/QGIS/issues/55607) | [PR #56163](https://github.com/qgis/QGIS/pull/56163) | [PR #56254](https://github.com/qgis/QGIS/pull/56254) |
| A sobreposição de estilo do tema de mapa DXF não é respeitada | não relatado | [PR #56162](https://github.com/qgis/QGIS/pull/56162) | [PR #56164](https://github.com/qgis/QGIS/pull/56164) |
| Servidores de blocos sempre borrados | [#55644](https://github.com/qgis/QGIS/issues/55644) | [PR #56047](https://github.com/qgis/QGIS/pull/56047) | [PR #56088](https://github.com/qgis/QGIS/pull/56088) |
| Layouts borrados na v3.32.2, não após a v3.28.2 | [#54579](https://github.com/qgis/QGIS/issues/54579) | [PR #56085](https://github.com/qgis/QGIS/pull/56085) | [PR #56101](https://github.com/qgis/QGIS/pull/56101) |
| Logotipo do QGIS pixelado no diálogo seletor de perfil de usuário em telas de DPI alto | não relatado | [PR #56053](https://github.com/qgis/QGIS/pull/56053) | [PR #56065](https://github.com/qgis/QGIS/pull/56065) |
| Renderização do painel de visão geral pixelada em telas de DPI alto | não relatado | [PR #56050](https://github.com/qgis/QGIS/pull/56050) | [PR #56087](https://github.com/qgis/QGIS/pull/56087) |
| Problemas na tela de boas-vindas em telas de DPI alto | não relatado | [PR #56048](https://github.com/qgis/QGIS/pull/56048) | [PR #56084](https://github.com/qgis/QGIS/pull/56084) |
| Mesclar camadas vetoriais também adiciona arquivos dbf usando Adicionar Diretório | [#56010](https://github.com/qgis/QGIS/issues/56010) | [PR #56020](https://github.com/qgis/QGIS/pull/56020) | [PR #56056](https://github.com/qgis/QGIS/pull/56056) |
| Relações de composição: apenas a primeira relação é levada em consideração | [#55892](https://github.com/qgis/QGIS/issues/55892) | [PR #55944](https://github.com/qgis/QGIS/pull/55944) | [PR #56038](https://github.com/qgis/QGIS/pull/56038) |
| Erros no qgis_process com 'native:dissolve' se SEPARATE_DISJOINT=true e se OUTPUT for um arquivo explícito | [#55587](https://github.com/qgis/QGIS/issues/55587) | [PR #55966](https://github.com/qgis/QGIS/pull/55966) | [PR #55982](https://github.com/qgis/QGIS/pull/55982) |
| Botão "Excluir Selecionados" não funciona corretamente em uma camada não geométrica | [#55618](https://github.com/qgis/QGIS/issues/55618) | [PR #55965](https://github.com/qgis/QGIS/pull/55965) | [PR #56006](https://github.com/qgis/QGIS/pull/56006) |
| Formulários baseados em arquivos de interface (contendo caixa combinada) não funcionam mais no QGIS 3.34 | [#55621](https://github.com/qgis/QGIS/issues/55621) | [PR #55964](https://github.com/qgis/QGIS/pull/55964) | [PR #55987](https://github.com/qgis/QGIS/pull/55987) |
| Não é possível alterar o armazenamento de favoritos espaciais ou grupo por arrastar e soltar | [#55819](https://github.com/qgis/QGIS/issues/55819) | [PR #55957](https://github.com/qgis/QGIS/pull/55957) |  |
| Layout de impressão: o cursor salta ao alterar o tamanho da célula da tabela fixa | [#50257](https://github.com/qgis/QGIS/issues/50257) | [PR #55941](https://github.com/qgis/QGIS/pull/55941) | [PR #55992](https://github.com/qgis/QGIS/pull/55992) |
| Necessidade de fechar o diálogo de propriedades da camada antes que um campo recém-criado apareça no formulário de Atributos | [#26350](https://github.com/qgis/QGIS/issues/26350) | [PR #55938](https://github.com/qgis/QGIS/pull/55938) | muito arriscado |
| Estilização de estado parcialmente marcado de caixa de seleção ausente para temas não padrão | não relatado | [PR #56290](https://github.com/qgis/QGIS/pull/56290) | [PR #56306](https://github.com/qgis/QGIS/pull/56306) |
| Incapaz de ler MBTiles em caminhos contendo multibytes | [#56023](https://github.com/qgis/QGIS/issues/56023) | [PR #56462](https://github.com/qgis/QGIS/pull/56462) |  |
| [Gerenciador de Fonte de Dados] Adicionar um diretório local de Tiles XYZ raster como camada não é mais possível | [#56371](https://github.com/qgis/QGIS/issues/56371) | [PR #56418](https://github.com/qgis/QGIS/pull/56418) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esse recurso foi desenvolvido por Mathieu Pellerin
### Funcionalidade: Correções de bugs por Nyall Dawson (North Road)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Corrigir transformações de coordenadas quebradas em compilações do qt6 | não relatado | [PR #55914](https://github.com/qgis/QGIS/pull/55914) | [PR #55935](https://github.com/qgis/QGIS/pull/55935) |
| Corrigir interrupção no QgsRasterPipe ao remover papéis | não relatado | [PR #55955](https://github.com/qgis/QGIS/pull/55955) | [PR #56008](https://github.com/qgis/QGIS/pull/56008) |
| Corrigir botões de sobreposição definidos por dados corrompidos no elemento de formato de texto quando nenhuma camada estiver associada | não relatado | [PR #55989](https://github.com/qgis/QGIS/pull/55989) | N/A |
| Evitar o uso de pygments na metapesquisa | não relatado | [PR #56160](https://github.com/qgis/QGIS/pull/56160) | N/A |
| Correções para filtros aplicados a uma camada AFS duplicada que também se aplicam incorretamente à camada original | não relatado | [PR #56195](https://github.com/qgis/QGIS/pull/56195) | [PR #56221](https://github.com/qgis/QGIS/pull/56221) |
| [processamento] Não tentar interpretar o valor do elemento de distância como SRC | não relatado | [PR #56292](https://github.com/qgis/QGIS/pull/56292) | [PR #56297](https://github.com/qgis/QGIS/pull/56297) |
| [3dtiles] Ignorar primitivas completamente transparentes | [#55579](https://github.com/qgis/QGIS/issues/55579) | [PR #56303](https://github.com/qgis/QGIS/pull/56303) | [PR #56323](https://github.com/qgis/QGIS/pull/56323) |
| Corrigir o cálculo de estatísticas de strings quando valores nulos estiverem presentes | não relatado | [PR #56305](https://github.com/qgis/QGIS/pull/56305) | [PR #56322](https://github.com/qgis/QGIS/pull/56322) |
| Não usar o método (quebrado) QgsCoordinateReferenceSystem::createFromSrsId para nuvens de pontos virtuais | não relatado | [PR #56325](https://github.com/qgis/QGIS/pull/56325) | [PR #56333](https://github.com/qgis/QGIS/pull/56333) |
| Tornar o tipo de intervalo de estatísticas de data e hora consistente entre as versões do Qt | não relatado | [PR #56355](https://github.com/qgis/QGIS/pull/56355) | [PR #56437](https://github.com/qgis/QGIS/pull/56437) |
| Corrigir interrupção em QgsStringUtils::truncateMiddleOfString no Qt 6 | não relatado | [PR #56356](https://github.com/qgis/QGIS/pull/56356) | N/A |
| Corrigir o tratamento da família de fontes do HTML em compilações do Qt 6 | não relatado | [PR #56358](https://github.com/qgis/QGIS/pull/56358) | [PR #56436](https://github.com/qgis/QGIS/pull/56436) |
| Escopo de expressão ausente no Construtor de Expressões de processamento em lote | [#56132](https://github.com/qgis/QGIS/issues/56132) | [PR #56411](https://github.com/qgis/QGIS/pull/56411) | [PR #56435](https://github.com/qgis/QGIS/pull/56435) |
| Corrigir interrupção ao aplicar o diálogo de propriedades vetoriais | não relatado | [PR #56412](https://github.com/qgis/QGIS/pull/56412) | N/A |
| Não forçar o cálculo das extensões da camada ao salvar camadas | não relatado | [PR #56433](https://github.com/qgis/QGIS/pull/56433) | [PR #56444](https://github.com/qgis/QGIS/pull/56444) |
| Não forçar o cálculo completo da extensão da camada ao clonar camadas | não relatado | [PR #56434](https://github.com/qgis/QGIS/pull/56434) | N/A |
| Corrigir complemento em execução que não é reiniciado após a atualização | [#56277](https://github.com/qgis/QGIS/issues/56277) | [PR #56443](https://github.com/qgis/QGIS/pull/56443) | [PR #56475](https://github.com/qgis/QGIS/pull/56475) |
| Regenerar chaves primárias para saídas de Dividir Linhas por Comprimento | [#56486](https://github.com/qgis/QGIS/issues/56486) | [PR #56490](https://github.com/qgis/QGIS/pull/56490) | [PR #56494](https://github.com/qgis/QGIS/pull/56494) |
| Corrigir o salvamento de " e \\ em origens ArcGIS REST | [#55946](https://github.com/qgis/QGIS/issues/55946) | [PR #56492](https://github.com/qgis/QGIS/pull/56492) |  |
| Centenas de correções no PyQGIS para compatibilidade com o Qt 6 | N/A |  |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Correções de bugs por Martin Dobias (LutraConsulting)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.34 (GitHub) |
| --- | --- | --- | --- |
| Conjunto de dados 3D Tiles sem texturas não renderizado corretamente | [#55752](https://github.com/qgis/QGIS/issues/55752) | [PR #56185](https://github.com/qgis/QGIS/pull/56185) | N/A |
| Interrupção ao criar visualização 3D | [#53941](https://github.com/qgis/QGIS/issues/53941) | [PR #56320](https://github.com/qgis/QGIS/pull/56320) | [PR #56330](https://github.com/qgis/QGIS/pull/56330) |
| Corrigir um deadlock no tratamento de COPC remoto (visualizações 3D) | não relatado | [PR #56388](https://github.com/qgis/QGIS/pull/56388) | [PR #56419](https://github.com/qgis/QGIS/pull/56419) |
| Corrigir uma interrupção no renderizador de nuvem de pontos ao limpar o pintor de pré-visualização | não relatado | [PR #56409](https://github.com/qgis/QGIS/pull/56409) | N/A |
| Corrigir um deadlock com arquivos COPC locais na renderização 2D | não relatado | [PR #56432](https://github.com/qgis/QGIS/pull/56432) | [PR #56458](https://github.com/qgis/QGIS/pull/56458) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por Martin Dobias (LutraConsulting)

{{<content-end >}}
