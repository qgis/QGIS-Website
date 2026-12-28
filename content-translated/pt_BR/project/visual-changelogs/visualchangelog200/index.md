---
HasBanner: false
draft: false
releaseDate: '2013-09-09'
section: projeto
sidebar: true
title: Alterações no QGIS 2.0
type: visual-changelog

---
{{<content-start >}}
# Alterações no QGIS 2.0{#changelog20 }
Data de lançamento: 09-09-2013

{{<table-of-contents >}}
## Ferramentas de análise
### Novidade: Comando de processamento
Para um rápido acesso às funcionalidades de geoprocessamento, apenas pressione o atalho de processamento (Ctrl + Alt + M) e inicie digitando o nome da ferramenta que você está procurando. O comando mostrará as opções disponíveis e as iniciará para vocês. Sem mais pesquisas para achar as ferramentas. Elas estão agora na ponta dos seus dedos.

![image1](images/processing_commander_2.png)
### Novidade: Aprimoramentos para o Complemento do Mapa de Calor
O complemento de Mapa de calor teve inúmeros aprimoramentos e optimizações, resultando em criações mais rápidas destes tipos de mapas. Adicionalmente, você agora tem a escolha de qual função kernel é utilizada para criar os mapas de calor.

![image2](images/Selection_027.png)
### Novidade: Suporte de processamento
O projeto SEXTANTE foi portado e incorporado ao QGIS como funcionalidade principal. O SEXTANTE foi renomeado para \'Processamento\' e introduz um novo menu no QGIS a partir do qual você pode acessar uma rica caixa de ferramentas de análise espacial. A caixa de ferramentas de processamento possui uma funcionalidade incrivelmente rica - com uma API de programação Python permitindo que você adicione facilmente novas ferramentas, e ganchos para fornecer acesso aos recursos de análise de muitas ferramentas populares de código aberto, como GRASS, OTB, SAGA etc.

![image3](images/Selection_028.png)
### Novidade: Modelador do Processamento
Uma das grandes novidades do novo Processing é a capacidade de combinar as ferramentas graficamente. Usando o **modelador gráfico**, é possível construir uma análise complexa de uma série de pequenos módulos. Você pode salvar esses modelos e, em seguida, usá-los como tijolos para construir modelos mais complexos. Tudo isso é integrado diretamente no QGIS e muito fácil de usar!

![image4](images/Processing_modeler_029.png)
## Opções de aplicativo e projeto
### Novidade: Definir projeto de inicialização padrão e modelos de projeto
Com o QGIS 2.0, você pode especificar o que o QGIS deve fazer quando iniciar: `Novo projeto` (comportamento legado, inicia com um projeto em branco), `Mais recente` (quando você iniciar o QGIS, ele carregará o último projeto em que trabalhou), `Específico` (sempre carregar um projeto específico quando o QGIS iniciar). Você pode usar o diretório de modelos de projeto para especificar onde seus projetos de modelo devem ser armazenados. Qualquer projeto que você armazenar nesse diretório estará disponível para uso como modelo ao acionar o menu `Projeto --> Novo a partir do modelo`.

![image5](images/Screen_Shot_2013-09-12_at_11.23.02_PM.png)
### Novidade: Variáveis ​​de ambiente do sistema
As variáveis de ambiente do sistema atual agora podem ser visualizadas e muitas configuradas no diálogo Opções da aplicação. Útil para plataformas, como Mac, onde uma aplicação GUI não herda necessariamente o ambiente de shell do usuário. Também é útil para definir/visualizar variáveis de ambiente para os conjuntos de ferramentas externas controladas pela caixa de ferramentas de processamento, p.ex. SAGA, GRASS; e para ativar a saída de depuração para seções específicas do código-fonte.

![image6](images/changelog-2.0_sys-env-options.png)
### Novo: escalas de zoom definido
Uma lista de escalas de zoom agora pode ser configurada para a aplicação e, opcionalmente, substituída por projeto. A lista aparecerá na caixa de combinação suspensa `Escala` na barra de status da janela principal, permitindo acesso rápido a escalas conhecidas para visualizar e trabalhar de forma eficiente com as fontes de dados atuais. As escalas definidas podem ser exportadas para um arquivo XML que pode ser importado para outros projetos ou outra aplicação QGIS.

![image7](images/changelog-2.0_predefined-scales.png)
## Navegador
### Característica: Melhorias no painel do browser in-app
- Os diretórios podem ser filtrados por expressões curinga ou regex
- Nova `Pasta raiz do projeto` (diretório pai do projeto atual)
- Ver as `Propriedades` do diretório selecionado em um diálogo
- Escolher quais diretórios devem sofrer `Varredura rápida`
- Escolher `Adicionar um diretório` diretamente aos `Favoritos` por meio do diálogo de navegação do sistema de arquivos
- Novos `/Volumes` no Mac (diretório oculto para acesso a unidades externas)
- Novo grupo `OWS` (agrupamento de conexões de servidores de mapas disponíveis)
- Abra um segundo navegador (`View -> Panels -> Browser (2)`) para interações de arrastar e soltar entre painéis do navegador
- Agora os ícones estão classificados por tipo de grupos de cada item (sistema de arquivos, banco de dados, serviços de mapas)
- As `Propriedades` da camada agora possuem melhor layout visual

![image8](images/changelog-2.0_browser.png)
## Provedores de dados
### Novidade: Fornecedor de dados  raster revisado
O sistema de provedor de dados raster foi completamente reformulado. Uma das melhores novas vantagens originadas deste trabalho é a capacidade de ir em \'Camada -\> Salvar Como\...\' para salvar qualquer camada raster como uma nova camada. No processo, você pode recortar, reamostrar e reprojetar a camada para um novo Sistema de Referência de Coordenadas. Você também pode salvar uma camada raster como uma imagem renderizada; portanto, se você tiver, por exemplo, um raster de banda única ao qual aplicou uma paleta de cores, você poderá salvar a camada renderizada em uma camada RGB georreferenciada.

![image9](images/Selection_017.png)
### Funcionalidade: Suporte ao Oracle Spatial
QGIS 2.0 agora inclui suporte Oracle Spatial.

![image10](images/oracle.png)
### Novidade: Provedor Web Coverage Service adicionado
QGIS agora oferece suporte nativo para as camadas de cobertura do serviço da Web - o processo de adição de WCS é semelhante a adicionar uma camada WMS ou camada WFS.
### Novidade: Raster corte de 2% acumulada por padrão
Muitos produtos de imagens de varredura têm um grande número de valores extremos, que resultam em imagens que têm uma aparência desbotada. QGIS 2.0 apresenta controle de grão muito mais detalhado sobre o comportamento de processamento de rasters, incluindo o uso de 2% - 98% por cento corte cumulativo, por padrão, ao determinar o espaço de cor para a imagem. A imagem aqui mostra QGIS 1.8 (esquerda) versus QGIS 2.0 (à direita) ao renderizar a mesma imagem com as configurações padrão.

![image11](images/Selection_023.png)
### Novidade: Identificador para o formato WMS
Agora é possível utilizar a ferramenta identificar para camadas WMS se vários formatos conhecidos são suportados pelo servidor. Os formatos suportados são HTML, feição (GML) e textos simples. Se o formato de feição (GML) estiver selecionado, o resultado estará da mesma forma das camadas vetoriais, a geometria poderá ser destacada e a feição, incluindo atributos e geometria podem ser copiados para a área de transferência e colado e alguma outra camada.

![image12](images/wms-identify.png)
### Novidade: Suporte WMTS
O cliente WMS no QGIS suporta agora WMTS (Web Mapping Serviço Tile), incluindo a seleção de sub-conjuntos de dados, tais como fatias de tempo. Ao adicionar uma camada WMS de um servidor compatível, você será solicitado a selecionar o intervalo de tempo para exibir.

![image13](images/Selection_035.png)
## Geral
### Recurso: Quantum GIS agora é conhecido apenas como \'QGIS\'
O termo \'Quantum\' em \'Quantum GIS\' nunca teve nenhum significado particular e a dualidade de referir-se ao nosso projeto como ambos `Quantum GIS` e `QGIS` causava alguma confusão. Estamos otimizando o nosso projeto e, como parte desse processo, estamos abandonando oficialmente o uso da palavra `Quantum` — a partir de agora seremos conhecidos apenas como `QGIS` (escrito com todas as letras em maiúsculo). Atualizaremos todo o nosso código e material publicitário para refletir isso.

![image14](images/qgis.png)
## Rótulo
### Novidade: Novo sistema de rotulagem
O sistema de rotulagem foi totalmente reformulado - agora inclui muitas novas funcionalidades, tais como sombras projetadas, \'escudos de rodovias\', muitas mais opções vinculadas a dados e várias melhorias de desempenho. Estamos eliminando gradualmente o sistema de \'rótulos antigos\', embora você ainda encontre essa funcionalidade disponível nesta versão, deve esperar que ela desapareça em uma versão futura.

![image15](images/Layer_labeling_settings_003_1.png)
### Novidade: Expressão baseada propriedades de rótulo
Toda a potência de expressões normais de rótulos e regras agora pode ser usada para propriedades de rótulos. Quase todas as propriedades podem ser definidas com uma expressão ou valor de campo, dando a você mais controle sobre o resultado do rótulo. As expressões podem fazer referência a um campo (p.ex., definir o tamanho da fonte para o valor do campo \'fonte\') ou podem incluir lógica mais complexa.

Exemplo:
- Fonte
- Tamanho
- Estilo
- Tamanho do buffer

![image16](images/2013-09-05_09_44_59-qgis-dev-bin.png)
### Novidade: Antigo motor de rotulagem obseleto
O uso do motor de rotulagem mais antigo disponível no QGIS \<= 1.8 agora é desencorajado (ou seja, obsoleto), mas não foi removido. Isso serve para permitir que os usuários migrem projetos existentes do motor antigo para o novo.

As diretrizes a seguir para trabalhar com o motor mais velho em QGIS 2.0 se por:
- A aba de rotulagem obsoleta foi removida do diálogo de propriedades da camada vetorial para novos projetos ou projetos antigos abertos que não usam esse motor de rotulagem.
- As guias depreciadas permanecem ativas para projetos antigos abertos, se houver camada usa-los, e não vai embora, mesmo que salvar o projeto sem camadas com o motor de rotulagem mais velhos habilitado.

Guia de rotulagem depreciadas pode ser ativado / desativado para o projeto atual, através de comandos de console Python, por exemplo:

    >>> QgsProject.instance().writeEntry('DeprecatedLabels', '/Enabled', True | False)
    # or
    >>> QgsProject.instance().removeEntry('DeprecatedLabels', '/')
    
**NOTE**: Há uma  *probabilidade muito elevada* o motor rotulagem depreciado será completamente removido antes da próxima versão estável do QGIS. Por favor migrar projetos mais antigos.

![image17](images/changelog-2.0_labels-deprecated.png)
## Camada legenda
### Novidade: Legenda e opções visuais
- Contagem total por feições de camadas, bem como por símbolo
- Camadas vetoriais em modo de edição agora têm um lápis vermelho para indicar edições inconclusas (não salvas)
- Camadas ativas são agora sublinhadas para indicar se estão em uma seleção multi-camadas ou quando não há seleção
- Clicando em um espaço vazio limpa a seleção
- Os `cliques com o botão direito` agora são tratados como `cliques com o botão esquerdo` antes de exibir o menu de contexto, permitindo um clique em vez de dois
- Grupos e camadas podem, opcionalmente, estar com estilo de fonte em negrito
- Ícones de visualização para camadas matriciais agora podem ser desabilitados para projetos nos quais a renderização pode ser lenta

![image18](images/changelog-2.0_visual-options.png)
### Novidade: Duplicar camada de mapa existente
Duplicar camadas selecionadas vetoriais e raster na legenda camada do mapa. Semelhante ao importar a mesma fonte de dados novamente, como uma camada separada, em seguida, copiar os atributos / estilo colar e simbologia.

![image19](images/changelog-2.0_dup-layer_1.png)
### Novidade: Multi-camada de comandos de edição de alternância
O usuário agora pode selecionar várias camadas e, se qualquer uma dessas operadoras estão em modo de edição, escolher salvar ou cancelar as alterações não salvas. O usuário também pode optar por aplicar essas medidas a partir de todos os níveis, independentemente da seleção.

![image20](images/changelog-2.0_current-edits.png)
## Compositor de mapas
### Novidade: Itens HTML nos Mapas
Agora você pode colocar elementos em HTML nos mapas.

![image21](images/Composer_1_006.png)
### Novidade: Suporte multi página
A janela de composição única agora pode conter mais de uma página.

![image22](images/2013-09-08_22_31_33-Composer_1.png)
### Novidade: Expressões no compositor de rótulos
O item de rótulo do compositor no 1.8 era bastante limitado e permitia apenas que um único token \$CURRENT_DATE fosse usado. No 2.0, suporte completo a expressões foi adicionado para maior poder e controle dos rótulos finais.

Uma etiqueta com uma expressão como:

    This was printed on: [% format_date( $now, 'dd.MM.yyyy')%]
    
será avaliada no momento da impressão (e tempo de exibição) para gerar:

    This was printed on: 06.09.2013
    
Quando a geração de atlas está ativada, os valores de atributo das feições atualmente ativas também estarão acessíveis nas expressões, permitindo coisas como:

    Asset ID [% "ID" %] and the Tree Type is [% "TreeType" %]
    
![image23](images/2013-09-06_09_53_30-Composer_1.png)
### Novidade: Linhas de auto-ajuste
Ter um bom alinhamento dos itens do mapa é fundamental para obter bons mapas. As linhas de auto-ajuste têm sido adicionadas para permitir mais facilidade ao alinhamento de objetos apenas arrastando-os para próximos de outros.

![image24](images/2013-09-05_10_05_01-Composer_1.png)
### Novidade: Linhas de ajuste manual
Em determinados momentos é necessário alinhar objetos que estão a curta distância um do outro no compositor. Com a nova linha de ajuste manual, você é capaz de adicionar linhas que permitirão um melhor alinhamento entre os objetos. Apenas arraste na régua, na porção superior ou lateral, para criar uma nova linha guia.

![image25](images/2013-09-05_10_09_41-Composer_1.png)
### Novidade: Geração de séries de mapas
Nunca precisou gerar uma série de mapas? Claro que sim. O compositor agora inclui a geração de séries de mapas usando a ferramenta Atlas. As camadas cobertas podem ser de pontos, linhas, polígonos e o atual atributo da feição está disponível nos rótulos para substituição do valor real.

![image26](images/Picture1.png)
### Novidade: Suporte automático de visão geral no mapa
Agora você pode mostrar a área atual do mapa principal numa pequena janela de visão geral. O quadro do mapa agora contém a funcionalidade para visualizar as extensões de outro e ele será atualizado quando movido. Utilizando isto com a ferramenta de geração de atlas nativo no compositor permite mais agilidade na criação de mapas. O estilo da visão geral é a mesma utilizada nos objetos do tipo polígono, por isso sua criatividade nunca será restringida.

![image27](images/Picture1_1.png)
### Novidade: camada de mistura
A mistura de camadas torna possível combinar camadas de maneiras novas e empolgantes. Enquanto nas versões antigas tudo o que você podia fazer era tornar a camada transparente, agora você pode escolher entre opções muito mais avançadas como \"multiplicar\", \"apenas escurecer\" e muitas outras.

A mistura pode ser usada na vista do mapa normal, bem como no compositor de impressão. Para um breve tutorial sobre como usar a mistura no compositor de impressão para aproveitar ao máximo as imagens de fundo, consulte [\"Design de mapa vintage usando QGIS\"](http://anitagraser.com/2013/07/29/vintage-map-design-using-qgis/).

![image28](images/printcomposer_blending_1.png)
### Novidade: Suporte para rótulo HTML
Suporte para HTLM tem sido acrescentado como item de rótulo do compositor de mapa para dar-lhes ainda mais controle sobre os mapas finais. Rótulos em HTML suportam planilhas completas em estilo css, html, e até mesmo javascript, se assim for o caso.

![image29](images/html.png)
### Novidade: Criação de legendas em multicolunas
A criação de legendas agora suportam colunas múltiplas. Dividindo um única camada com muitas classes em múltiplas colunas é opcional. Camadas com símbolos únicos são adicionadas por padrão item de linha simples. Três diferentes estilos podem ser atribuídos ao título da camada/grupo: Grupo, Subgrupo ou Oculto. Os estilos dos títulos permitem um agrupamento visual dos itens. Por exemplo, um camada de símbolo único pode ser exibida como um item de linha simples ou com o título da camada (como no 1.8), símbolos de múltipilas camadas em sequência podem ser agrupadas em um único grupo (ocultando os títulos), etc. A contagem de feições pode ser adicionadas aos rótulos.

![image30](images/multicolumn-legend.png)
### Novidade: Atualizações para a gerenciamento do compositor de mapas
Os seguintes aperfeiçoamentos foram introduzidos para o gerenciamento do compositor:
- O nome do compositor pode agora ser definido após a criação, opcionalmente escolhendo iniciar um a partir de outros já criados
- Compositores podem agora ser duplicados
- `Novo a partir do modelo` e a partir de `Específico` (no Gerenciador do Compositor) cria um compositor a partir de um modelo localizado em qualquer lugar no sistema de arquivos
- Projetos podem agora ser salvos diretamente do espaço de trabalho do compositor
- Todas as ações do Gerenciador do compositor agora estão acessíveis diretamente do espaço de trabalho do compositor

![image31](images/changelog-2.0_composer-mngmnt.png)
## Complementos
### Novidade: Gerenciador de plugins renovado
No QGIS gestão plugins 1.x foi um pouco "confuso com duas interfaces - uma para lidar com o plugin instalado e um plugin python para a recuperação de um único repositório. No QGIS 2.0 introduzimos um novo unificado, gerente, plugin que fornece um local para o download, ativação / desativação e, geralmente, para a gestão de plugins.

![image32](images/Plugin_Manager_024.png)
## Programabilidade
### Novidade: Novo console Python
O novo console da Python lhe dá ainda mais poder. Agora apoiar autocompletar, destaque de sintaxe, configurações de fonte ajustável. O código do lado do editor permite a escrita de grandes blocos de código mais fácil com a capacidade de abrir e executar qualquer arquivo Python em sessão QGIS.

![image33](images/pyconsole.png)
### Novidade: novas funções para expressões
Com o mecanismo de expressões sendo cada vez mais utilizado em todo o QGIS para recursos como rótulos e símbolos baseados em expressões, muitas novas funções foram adicionadas ao Construtor de Expressões e estão acessíveis por meio dele. Todas as funções incluem ajuda completa e guias de uso para facilitar a utilização.

![image34](images/2013-09-06_09_10_49-Expression_based_label.png)
### Novidade: Funções de expressão personalizada
Se o motor de expressão não tiver a função que você precisa, não se preocupe. Novas funções podem ser adicionadas através de um complemento usando uma API Python simples.

![image35](images/2013-09-06_09_14_58-untitled__routing_-_Sublime_Text_UNREGISTERED.png)
### Funcionalidade: Nova API Python mais limpa
A API do Python foi renovado para permitir uma programação mais organizada e limpa. A API QGIS 2.0 utiliza SIP V2 que elimina a toString confuso (), Toint () que eram necessários quando se trabalha com valores. Os tipos agora são convertidos para tipos Python nativas. Os atributos podem agora ser acessados ​​usando uma chave de busca simples, não mais do que o índice de pesquisa e mapas de atributos.

    >>> feature['mycolumn'] = 10
    >>> feature['mycolumn']
    10
    
Melhoria da leitura da geometria de uma camada, a fim de permitir multithreading no futuro.

    for feature in layer.getFeatures():
           print feature['mycolumn']
    
![image36](images/2013-09-06_09_28_08-untitled__routing_-_Sublime_Text_UNREGISTERED.png)
### Novidade: Código de compatibilidade com os lançamentos de versões 1.x
Como este é um lançamento principal, ele não é totalmente compatível com a API de versões 1.x anteriores. Na maioria dos casos, a adaptação do seu código deve ser bastante direta - você pode usar [este guia](https://github.com/qgis/QGIS/wiki/Python_plugin_API_changes_from_18_to_20) para começar. Utilize a lista de discussão de desenvolvedores se precisar de mais ajuda.

![image37](images/Selection_021.png)
### Novidade: macros Python neste projeto
Um módulo Python, salvo em um arquivo project.qgs, podem ser carregados e têm funções específicas executadas nos seguintes eventos do projeto:
- `openProject()`
- `saveProject()`
- `closeProject()`

Se as macros são executadas pode ser configurado nas opções de aplicação.

![image38](images/changelog-2.0_project-macros_w-setttings.png)
## Simbologia
### Novidade: Propriedades definidas para dados
Com as novas propriedades de dados definidos, é possível controlar o tipo, tamanho, cor, rotação e muitas outras propriedades dos símbolos através dos atributos das feições.

![image39](images/datadefinedproperties2.png)
### Novidade: Aperfeiçoamento da gestão da simbologia
A nova visão geral da simbologia das camadas utiliza um modelo limpo e estruturado em árvoce que permite acesso rápido e fácil a todos as opções de simbologia.

![image40](images/symbollayertree.png)
### Novidade: O suporte para a transparência na definição de cores
Na maioria dos locais onde você seleciona cores, o QGIS agora permite que você especifique o canal alfa (que determina quão transparente a cor deve ser). Isso permite que você crie mapas com ótima aparência e oculte facilmente dados que você não deseja que os usuários vejam.

![image41](images/Layer_Properties_-_nat_026_1.png)
### Novidade: Controle de cores para camadas raster
O QGIS 2.0 permite controlar com precisão a aparência exata das camadas raster. Agora você tem controle total sobre o brilho, o contraste e a saturação das camadas raster. Há até opções para permitir a exibição de rasters em escala de cinza ou colorindo com uma cor especificada.

![image42](images/Layer_Properties_-_blue_marble_032.png)
### Novidade: Cópia de simbologia entre camadas
Agora é super fácil copiar a simbologia de uma camada para outra. Se você estiver trabalhando com várias camadas semelhantes, basta `clicar com o botão direito` em uma camada, escolher `Copiar Estilo` no menu de contexto e, em seguida, `clicar com o botão direito` em outra camada e escolher `Colar Estilo`.

![image43](images/Selection_034.png)
### Novidade: Salvar estilos no seu banco de dados
Se você está armazenando os dados em um banco de dados vetoriais, você pode fornecer as definições de estilo diretamente no banco de dados. Isto facilita o compartilhamento dos estilos das camadas numa organização ou num ambiente multi-usuário.

![image44](images/Selection_037.png)
### Novidade: Suporte a Rampa de cores
Os gradientes de cores agora estão disponíveis em muitos lugares nas configurações de simbologia do QGIS e o QGIS é fornecido com um conjunto rico e extensível de gradientes de cores. Você também pode projetar os seus próprios e muitos temas do [cpt-city](http://soliton.vm.bytemark.co.uk/pub/cpt-city/) estão incluídos no QGIS prontos para uso. Os gradientes de cores têm suporte total à transparência!

![image45](images/Selection_038.png)
### Novidade: Definir estilos padrão personalizados para todos os tipos de camada
Agora o QGIS permite controlar como novas camadas serão desenhadas quando elas não tiverem um estilo `.qml` existente definido. Você também pode definir o nível de transparência padrão para novas camadas e se os símbolos devem receber cores aleatórias.

![image46](images/Screen_Shot_2013-09-12_at_11.18.52_PM.png)
## Interfaçe de usuário
### Novidade: Novo tema de ícones
Atualizamos o nosso tema de ícones para usar o tema \'GIS\', que introduz um nível aprimorado de consistência e profissionalismo na interface de usuário do QGIS.

![image47](images/Selection_001_1.png)
### Novidade: Abas laterais, grupos retraíveis
Nós padronizamos o layout das abas e introduzimos caixas de grupos retraíveis em vários de nossos diálogos para facilitar a navegação e aprimorar o uso.

![image48](images/Selection_005.png)
### Novidade: ligeiras modificações
Em muitos casos, queremos lhe informar algo, mas não queremos interromper o seu trabalho ou entrar no seu caminho. Com o novo sistema de notificação, o QGIS pode informá-lo sobre informações importantes por meio de uma barra de mensagem amarela que aparece na parte superior da tela do mapa, mas não força você a lidar com isso se estiver ocupado fazendo outra coisa. Os programadores também podem criar essas notificações (p.ex., a partir de um complemento) usando nossa API Python.

![image49](images/Selection_030.png)
### Novidade: fonte padrão para o aplicativo e QT estilo
A fonte do sistema usada para a interface de usuário da aplicação agora pode ser definida. Qualquer complemento em C++ ou Python que seja filho da aplicação GUI do QGIS ou tenha copiado/aplicado a folha de estilos da GUI da aplicação pode herdar sua estilização, o que é útil para correções de GUI entre plataformas e ao usar widgets Qt personalizados do QGIS, como `QgsCollapsibleGroupBox`.

A folha de estilo gerada da aplicação GUI do QGIS para a plataforma atual pode ser acessada após a inicialização com (em PyQGIS):

    qgis.utils.iface.mainWindow().styleSheet()
    
![image50](images/changelog-2.0_app-font.png)
### Novidade: diálogos do seletor de cores
Cada botão de seleção de cores em toda a interface foi atualizado para fornecer feedback visual sobre se a cor atual possui um componente transparente ou \'alfa\'. O seletor de cores aberto pelos novos botões de cores agora será sempre o padrão para o sistema operacional. Se o usuário tiver a opção `Usar diálogos de seletor de cores com atualização dinâmica` marcada em `Opções -> Geral -> Aplicação`, qualquer alteração no seletor de cores será imediatamente exibida no botão de cor e para qualquer item sendo editado no momento, quando aplicável.

![image51](images/changelog-2.0_live-color-dlgs.png)
### Novidade: Anotações SVG
Com QGIS 2.0 agora é possível adicionar anotações ao SVG mapa - está preso a um lugar específico ou em uma posição relativa no mapa.

![image52](images/Screen_Shot_2013-09-14_at_9.39.11_AM.png)
### Novidade: Arraste e forma de gota construtor
QGIS 2.0 suporta um novo sistema para a criação de formas de entrada de dados. Com o designer do formulário para arrastar e soltar você pode criar formulários inteligentes com guias para agrupar campos comuns juntos. Agora é muito mais fácil de controlar a experiência de entrada de dados para os usuários.

![image53](images/Screen_Shot_2013-09-14_at_2.17.27_PM.png)
### Novidade: Ferramenta de ação padrão
Se você é um usuário de ações camada vetorial (pequenas tarefas que podem ser executados quando você clica em um recurso), você vai adorar a nova ferramenta de ação na barra de ferramentas. Com ele você pode selecionar uma ação ativa e, em seguida, clique em seus recursos para chamar essa ação.

![image54](images/Screen_Shot_2013-09-14_at_2.27.03_PM.png)

{{<content-end >}}
