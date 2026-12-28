---
HasBanner: false
draft: false
releaseDate: '2021-10-22'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.22
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.22{#changelog322 }
![image1](images/projects/badbeb89221e014ed31e7ea07919c9e734df39b2.png)

Data de lançamento: 2021-10-22

O QGIS 3.22 Białowieża tem como objetivo celebrar o aniversário de 100 anos do [Parque Nacional de Białowieża](https://en.wikipedia.org/wiki/Bia%C5%82owie%C5%BCa_National_Park), na Polônia, que foi estabelecido em 1921. A [Floresta de Białowieża](https://en.wikipedia.org/wiki/Bia%C5%82owie%C5%BCa_Forest) é uma das últimas florestas primárias do mundo, localizada na fronteira entre a Polônia e a Bielorrússia. É uma das poucas florestas naturais antigas na planície temperada da Europa e tem sido protegida por mais de 600 anos. O valor excepcional da Floresta de Białowieża foi reconhecido com o seu reconhecimento como [Patrimônio Natural Mundial da UNESCO](https://whc.unesco.org/en/list/33).

A Floresta de Białowieża recebeu o nome da vila de Białowieża, que está localizada bem no meio desta floresta. É um dos assentamentos mais antigos da área, abrigando hoje em dia inúmeras atividades de pesquisa e turismo. Atualmente, existem três instituições de pesquisa na vila: [Estação Geobotânica de Białowieża, Universidade de Varsóvia](https://bsg.bialowieza.pl/en/), [O Instituto de Pesquisa de Mamíferos da Academia Polonesa de Ciências](https://ibs.bialowieza.pl/en/) e o [Instituto de Pesquisa Florestal, Departamento de Florestas Naturais](https://www.ibles.pl/en/web/guest/home). Além disso, um grande número de cientistas da Polônia e do exterior viaja para Białowieża para realizar seus estudos e, como tal, há também outros usuários do QGIS na área, bem como projetos adicionais que contribuem para os ecossistemas de Dados Abertos e Software de Código Aberto, como o projeto [Open Forest Data](https://openforestdata.pl/).

Você pode saber mais sobre o projeto e esta versão do QGIS no site dedicado ao projeto, <https://qgisbialowieza.pl>.

Esta versão repleta de recursos inclui um vasto número de aprimoramentos na experiência do usuário e controles adicionados a várias funcionalidades avançadas. Além de uma série de funcionalidades de malha adicionais e melhorias operacionais, o QGIS Desktop agora inclui ferramentas de anotação e suporte para camadas de anotação, entre muito, muito mais. Para um tour rápido por todas as novas funcionalidades introduzidas, você pode assistir ao vídeo de destaques em <https://youtu.be/U-RHBt6WZi8>

Gostaríamos também de estender um grande agradecimento aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas que voluntariam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://www.qgis.org/) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros sustentadores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes e pequenas, para o projeto pode ser vista em nossa [lista de doadores]({{< ref "/funding/donate/donors.md" >}}). Se você gostaria de se tornar um membro sustentador oficial do projeto, visite nossa [página de membros sustentadores]({{< ref "/funding/membership.md" >}}) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" >}}

O QGIS é um software livre e você não tem nenhuma obrigação de pagar nada para usá-lo - de fato, queremos incentivar pessoas de todos os lugares a usá-lo, independentemente do seu status financeiro ou social - acreditamos que capacitar pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Anotações
### Recurso: Propriedades e efeitos da camada de anotação
Propriedades adicionais para camadas de anotação agora incluem o seguinte:
- Uma janela de propriedades da camada de anotação, contendo algumas informações básicas sobre a camada e opções para definir intervalos de escala, opacidade, modo de mistura e efeitos de desenho para a camada
- Uma opção para visualizar as propriedades da camada de anotação principal através da barra de ferramentas de anotação (a camada de anotação principal é a camada oculta que está sempre presente acima de todas as outras camadas de mapa, por isso é impossível abrir sua janela de propriedades através da árvore de camadas)
- Opções para definir a opacidade/modo de mistura/efeito de pintura de uma camada de anotação no painel de estilização de camada para alterações interativas

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Editar nós em um item de anotação
A ferramenta de modificação de anotação agora pode ser usada para editar nós em um item de anotação clicando em cima de um nó existente e movendo-o. As interações do usuário seguem os padrões padrão do QGIS da seguinte forma:
- Clique com o botão esquerdo para iniciar o movimento
- Segundo clique com o botão esquerdo para aplicar as alterações
- Clicar com o botão direito para cancelar
- Selecionar um nó e pressionar delete removerá o nó
- Clicar duas vezes em um segmento adicionará um nó

![image2](images/entries/4510afc65b63bab4ab46e0408a6c4c4207aff40f.gif)

Este recurso foi financiado pelo grupo de usuários suíço do QGIS.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Mover anotação selecionada com as teclas do cursor
Quando um item de anotação é selecionado, ele pode ser movido pressionando as teclas do cursor.

Esta funcionalidade inclui a capacidade de usar atalhos de teclado de maneira a seguir o mesmo padrão de interação usado com itens de layout:
- `shift + cursor`: Movimento grande
- `alt + cursor`: Movimento de 1px

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Criar ferramentas de item de anotação de linha/polígono
Funções para criar novos itens de anotação de linha e polígono foram adicionadas às ferramentas de anotação.

Estes oferecem suporte às mesmas interações que o desenho de feições vetoriais, como aderência (snapping), rastreamento (tracing), painel acoplável CAD (cad dock), tecla backspace para remover vértices, modos de digitalização de curva e contínuo (stream), entre outros.

Este recurso foi financiado pelo Grupo de Usuários Suíço do QGIS

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Nova ferramenta de texto de ponto
Uma estrutura foi criada para ferramentas de mapa criarem novos itens de anotação, incluindo a capacidade de criar novos itens de anotação de texto de ponto.

![image3](images/entries/4822b0a64c8a57a049ae15acb8c77a27709172d5.gif)

Este recurso foi financiado pelo grupo de usuários suíço do QGIS

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Barra de ferramentas de anotações
Uma nova barra de ferramentas de anotações foi adicionada, a qual fornece ações para o seguinte:
- Criar uma nova camada de anotação vazia no projeto atual.
- A ferramenta \"Modificar Anotações\", que fornece uma interface para editar anotações existentes.

As operações suportadas para o recurso de modificar anotações incluem:
- Clicar em uma anotação existente para selecioná-la e exibir suas propriedades no painel de estilização de camada, incluindo símbolo, escala de referência, índice z, etc
- Clicar com o botão esquerdo em um item de anotação selecionado para começar a movê-lo. Um clique com o botão direito ou a tecla Esc cancela o movimento, enquanto um segundo clique com o botão esquerdo confirma o movimento.
- Pressionar a tecla delete enquanto uma anotação estiver selecionada excluirá essa anotação

Este recurso foi financiado pelo grupo de usuários suíços do QGIS

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Ferramentas de mapa
### Recurso: Adicionar uma ferramenta de mapa \"medir atitude\"
Esta ferramenta se comporta de maneira semelhante à ferramenta de mapa existente \"medir ângulo\", mas exige que o usuário clique apenas em dois pontos no mapa e exibe a atitude entre esses pontos.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Interfaçe de usuário
### Recurso: Alternar a edição em múltiplas camadas selecionadas
A ação *alternar edição* foi modificada para suportar a ativação em todas as camadas selecionadas, tornando fácil iniciar e encerrar sessões de edição em várias camadas simultaneamente. Embora o status da sessão de edição para todas as camadas selecionadas possa não ser o mesmo, todas as camadas selecionadas serão alternadas para um estado ativo ou inativo como o inverso do estado atual da camada atualmente ativa. Esta funcionalidade é aplicada ao item de menu *Camada > Alternar Edição*, ao botão *Alternar Edição* na barra de ferramentas de digitalização e à entrada *Alternar Edição* no menu de contexto das camadas.

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Identificar grupos de camadas e todas as camadas selecionadas
Enquanto a ferramenta de identificação de feições suportava vários modos de seleção, o modo \"camada atual\" foi estendido para suportar a seleção de grupos de camadas e identificará feições de todas as camadas selecionadas. Apenas feições de camadas visíveis dentro de um grupo de camadas serão identificadas.

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Adicionar a ação \'Mostrar em arquivos\' para todos os itens de arquivo no navegador
Abre uma janela do explorador de arquivos e seleciona diretamente o arquivo

Também corrige a ação existente \"Propriedades do Arquivo\" para que ela seja exibida independentemente do tipo de arquivo e não seja exibida incorretamente em algumas circunstâncias.

![image4](images/entries/f80090adb3c2f85fa81b5689741afd936f8d5439.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Simbologia
### Recurso: Unidades personalizadas para camadas de símbolos de gerador de geometria
Os geradores de geometria agora expõem uma opção para os usuários selecionarem quais unidades devem ser usadas para retornar geometrias, em vez de apenas suportar as unidades definidas no SRC da camada. Isso é especialmente útil em situações em que o símbolo não está associado a uma camada, como quando usado em itens de layout.

A atualização fornece as seguintes opções de unidades:
- Unidades do mapa (o comportamento padrão anterior)
- Milímetros
- Pixels
- Polegadas
- Pontos

Quando milímetros, pixels, polegadas ou pontos são selecionados, a variável \@map_geometry estará disponível para uso dentro da expressão, contendo a geometria da feição nas unidades especificadas (relativas à moldura do mapa), enquanto a variável \$geometry permanece disponível dentro da expressão nas unidades de mapa do SRC da camada.

![image5](images/entries/d1c6b0c69cf9dd8247d1dc0e370d0182b550f48a.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Escala de referência de simbologia para camadas vetoriais
Uma opção foi exposta permitindo a configuração de escalas de referência para simbologias de feições em camadas vetoriais.

Na prática, isso define a escala de mapa relevante na qual os tamanhos configurados de simbologia e etiqueta podem ser referenciados com unidades baseadas em papel, como milímetros ou pontos. Esses tamanhos de unidade serão então dimensionados automaticamente com base na proporção da escala de referência relevante e na escala da vista do mapa atual.

Por exemplo, onde uma camada de linha é configurada para usar uma linha com 2 mm de largura usando uma escala de referência de 1:2000, a feição seria renderizada usando linhas com 4 mm de largura em uma escala de mapa de 1:1000, ou 1 mm com uma escala de mapa de 1:4000.

Este recurso foi financiado por North Road, graças ao SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Opção de filtro de inversão de cores para renderização raster
Agora é possível inverter as cores de um raster sendo renderizado através de uma nova opção de inverter cores. Isso pode ser útil em várias ocasiões. Por exemplo, um mapa base raster claro pode ser transformado rapidamente em um mapa base escuro sem a necessidade de recriar um novo conjunto de dados raster.

![image6](images/entries/0fc6bce9e9240b7e354b84d7477439798fd64a59.gif)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Rótulo
### Recurso: Especificar unidade para rotação de etiqueta definida por dados
Especificar a unidade de ângulo para rotação de etiqueta definida por dados

![image](images/entries/126294292-06c91bd5-83d2-4d6f-88a2-38fa2d303c86.webp)

![Peek 2021-08-29 14-38](images/entries/131250678-52360214-31a9-4cf9-ad84-b10a4f78c431.gif)

Este recurso foi desenvolvido por [Damiano Lombardi](https://github.com/domi4484)
## Malha
### Recurso: Criar nova camada de malha
O QGIS agora suporta a criação de novas camadas de malha.

A criação de malha suporta os seguintes formatos de criação:
- Nova camada de malha vazia
- Nova moldura de malha baseada em uma malha existente dentro do projeto
- Nova moldura de malha baseada em uma malha existente a partir de um arquivo

![image9](images/entries/8ba4033bf4f8eea7e3776db420b34d6c51358859.gif)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Edição de moldura de malha
O QGIS agora suporta edição de moldura de malha, o que inclui a capacidade de garantir a consistência da malha e fornece a capacidade de desfazer e refazer operações de edição.

Isso introduz a classe `QgsMeshEditor` para a API Python do QGIS, que permite a execução de operações de edição, e a classe QgsTopologicalMesh, que não é exposta à API Python, mas é usada para garantir que os elementos de malha editados permaneçam topologicamente corretos e executem modificações de dados.

![image10](images/entries/71bed70b1ced3fef5e3b8190cc613f3cb60f0fac.gif)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Ciclo de vida de edição de moldura de malha
Este recurso foi introduzido no escopo da [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), que descreve a introdução de ferramentas de edição de malha, implementa alterações na interface do usuário e expõe novas funcionalidades para a API.

A edição da moldura da malha agora suporta um conjunto completo de funcionalidades para controlar as operações do ciclo de vida de edição, incluindo iniciar, enviar, desfazer e cancelar, de forma semelhante às camadas vetoriais.

![image11](images/entries/9463f4559796ff4808fcd05d1ffbec3aa6d6bae4.gif)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Ferramenta de mapa de edição de malha
Este recurso foi introduzido no escopo da [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), que descreve a introdução de ferramentas de edição de malha.

A ferramenta de mapa de edição de malha agora suporta as seguintes operações:
- Adicionar vértices/faces
- Selecionar vértices/faces
- Remover vértices/faces
- Alterar os valores Z dos vértices
- Mover vértices
- Interação com arestas
- Dividir faces

![image12](images/entries/ce164b754aff6438bb6db52a4d5c2eb3e103af62.gif)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Aprimoramentos avançados de edição de malha
Este recurso foi introduzido no escopo da [QEP 228](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/228), que descreve a introdução de ferramentas de edição de malha, implementa alterações na interface do usuário e expõe novas funcionalidades para a API.

A interface do usuário do QGIS fornece funções de triangulação de Delaunay e refinamento de faces, que são acessíveis a partir do menu de contexto no mapa quando vértices e/ou faces são selecionados em uma camada de malha. Essas opções podem ser migradas para botões na barra de ferramentas de malha assim que mais funcionalidades forem introduzidas.

![mapToolrefine](images/entries/125721486-055c4cc3-5309-4455-bc5c-e00d6f349bc4.gif)

A API do QGIS também foi estendida para suportar edição avançada de malhas, introduzida por uma nova classe abstrata de interface QgsMeshAdvancedEditing. Classes derivadas desta classe podem ser implementadas para realizar algumas edições avançadas em uma malha: geração de faces para adicionar à malha, operação específica em várias faces ou vértices. A edição avançada é feita passando uma instância QgsMeshAdvancedEditing para uma instância QgsmeshEditor, e a edição é aplicada como outras operações de edição.

Duas funções de edição avançada são implementadas dentro deste recurso:
- Triangulação de Delaunay
- Refinamento de faces

![image14](images/entries/a914bfb8a85bf2ab2232e8bfad6c3af3cdd751cb.gif)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Selecionar elementos editáveis da malha por polígono
Os usuários agora podem selecionar elementos de malha dentro de uma área digitalizada ao realizar a edição de malha. Cada vértice do polígono é digitalizado usando um clique esquerdo, enquanto o clique direito concluirá e validará o polígono para selecionar elementos de malha interceptados (faces e vértices). O uso da tecla backspace permitirá que o usuário remova o último vértice, e a tecla Escape permitirá que os usuários retornem ao modo de digitalização normal.

Esta função suporta dois modos de comportamento com diferentes predicados de seleção da seguinte forma:
- Elementos tocantes (padrão), ou elementos parcialmente incluídos/interceptantes serão selecionados (banda elástica verde).
- Elementos contidos ou completamente incluídos serão selecionados (banda elástica azul).

![image15](images/entries/6a687b260a4d3a41c432360336393ee2746997c8.gif)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Selecionar elementos de malha por geometrias existentes
Duas ações foram adicionadas para selecionar elementos de malha a partir de geometrias presentes em camadas vetoriais existentes.

Após selecionar as geometrias da camada vetorial, o usuário pode usar essas ferramentas para selecionar elementos de malha usando os predicados de toque ou contenção.

![image16](images/entries/4a918fc1feabd7e3c68282b1b6d052c8504d6013.gif)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Selecionar elementos de malha por expressão
Foi criada uma interface para selecionar elementos de malha por expressão durante a edição de malha. Além disso, foi adicionada uma função de expressão contextual `$face_area` que retorna a área de uma face de malha.

![image17](images/entries/141acf32014c3ce387ff61e39cabf3e04c6d3896.gif)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Transformar vértice único
Um novo modo de edição para a ferramenta de transformação de malha permite ao usuário importar as coordenadas de um único vértice selecionado.

O botão de ferramenta no canto superior direito da janela Transformar Vértices da Malha alterna este modo, e cada vez que um único vértice é selecionado, ele preencherá automaticamente os campos disponíveis para que o usuário ajuste as coordenadas do vértice adequadamente.

![image18](images/entries/2148b3024a51a218bafafbbe26f74c30692222f6.gif)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Reindexar/renumerar camada de malha
Os usuários agora podem reindexar (ou renumerar) os vértices e faces de uma camada de malha durante a edição. A renumeração é uma otimização da malha com o algoritmo de Cuthill-McKee.

![image19](images/entries/5da7e6705568488c08fbf7faaf311b2eca46c9da.gif)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Forçar malha por polilinhas
Ao editar feições de malha, os usuários agora podem transformar feições forçando-as a se conformar a uma superfície definida por polilinhas existentes ou linhas de quebra. As faces são forçadas a seguir as linhas de quebra, ou seja, as arestas das faces encontradas devem estar nessas linhas. Os usuários podem selecionar geometrias de linhas de quebra e, em seguida, usar o botão dedicado para transformar elementos de malha interceptados.

As opções fornecidas para a transformação incluem:
- Interpolando o valor Z de vértices recém-adicionados na malha ou a partir das linhas
- Configuração de tolerância para deslocar os vértices existentes para o lugar e evitar a criação de novos vértices ao longo da linha dentro da distância especificada
- ![forceByBreakLine](images/entries/132239197-096d733b-b519-4aab-9384-79724fd84331.gif)

![forceByBreakLine](images/entries/132239197-096d733b-b519-4aab-9384-79724fd84331.gif)

Embora o termo \"linhas de quebra\" seja normalmente usado para se referir a polilinhas que restringem uma superfície ou Rede Irregular Triangular (TIN) às posições definidas, essas linhas de quebra são frequentemente componentes da malha em si, e operações adicionais continuariam a restringir a superfície a essas linhas. Esta funcionalidade transforma especificamente a superfície de maneira estática, para que operações futuras não sejam restritas às linhas usadas para transformar os elementos da malha.

![image21](images/entries/704c731583ce48d963fe9878177bc40639ae3078.webp)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Transformação de malha por expressão
O usuário pode realizar transformações geométricas em uma malha usando uma expressão para alterar as coordenadas dos vértices. Todas as coordenadas (X, Y, Z) dos vértices selecionados podem ser calculadas com uma expressão, permitindo a transformação da malha enquanto a malha ainda for válida.

Com uma expressão válida, selecionar a opção "Pré-visualizar transformação" calculará as novas coordenadas de malha baseadas na expressão e identificará se a transformação é válida e pode ser aplicada.

Se a pré-visualização for verde, a malha transformada é válida e o usuário pode aplicar a transformação. Se a pré-visualização for vermelha, a malha transformada é inválida e o usuário não pode aplicar a transformação.

Uma vez aplicada, os usuários têm a opção de desfazer ou refazer a operação.

![image22](images/entries/04937a2d9bba1e27712351f52e6b6f4d5fc0be4d.gif)

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
## Renderização
### Recurso: Permitir o uso de DPI físico para a tela do mapa
Uma nova configuração foi disponibilizada para usar corretamente o DPI físico da tela em vez do DPI lógico, permitindo que os símbolos sejam renderizados igualmente em diferentes dispositivos conectados (alta DPI e baixa DPI) e em aplicativos móveis como o QField.

Esta configuração é desativada por padrão para garantir que os símbolos não sejam dimensionados de forma diferente de como eram nas versões anteriores do QGIS.

Este recurso foi desenvolvido por [Matthias Kuhn](https://github.com/m-kuhn)
### Recurso: Opacidade da camada raster definida por dados
Um novo controle foi exposto, permitindo que a opacidade de um raster seja definida por dados. Isso permite a representação variada de uma camada raster em vários contextos, como em diferentes páginas de um atlas, dependendo da visibilidade de outra camada, ou ajustada por variáveis temporais, etc.

Além disso, foi adicionado um modo temporal \"redesenhar apenas a camada\" para camadas raster, o que faz com que uma camada raster seja redesenhada a cada novo quadro de animação, assim como na funcionalidade equivalente para camadas vetoriais. Isso pode ser útil em muitos contextos, como quando a camada usa valores de expressão baseados no tempo, como a opacidade do renderizador definida por dados, para desvanecer (fade in/out) uma camada raster a partir de uma animação.

![image23](images/entries/881acd52afafba75698f1d7668794b80b594baef.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Layouts de Impressão
### Recurso: Suporte a escala predefinida para atlas baseados em pontos
Os itens do mapa de layout ganharam suporte ao modo de escala predefinido quando controlados por atlas baseados em pontos. Isso garante que o comportamento correto seja observado quando as feições do atlas forem geometrias multiponto com áreas de envelope variadas.

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Indentação de grupos e subgrupos da legenda
Duas novas entradas foram adicionadas à seção \"Espaçamento\" das propriedades da legenda:
- Recuo de itens do grupo
- Recuo de itens do subgrupo

Itens pertencentes a grupos ou subgrupos serão deslocados para a direita pela quantidade especificada. Quando patches de legenda forem adicionados à esquerda das entradas, eles também serão recuados.

![image24](images/entries/3792e9ae5124b81f1b4289cab220fdbb237851a8.webp)

Este recurso foi desenvolvido por [Jürnjakob Dugge](https://github.com/jdugge)
## Expressões
### Recurso: Funções de expressão de malha para vertex_as_point e vertex_z
Expressões foram adicionadas para interagir com camadas de malha (mesh layers), com as seguintes funções retornando valores relacionados ao vértice atual:
- `$vertex_as_point`: retorna o vértice atual como um ponto de geometria
- `$vertex_z`: retorna o valor Z do vértice atual.

Essas duas funções são contextuais e precisam ser adicionadas em um `QgsExpressionContext` com `QgsExpressionContextUtils::meshExpressionScope()` para a criação de um `QgsExpressionScope` específico.

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Feição: Função de expressão para \$z
O valor z para a feição atual em um contexto de expressão agora pode ser recuperado usando `$z`

Este recurso foi financiado por [Hydrotec](https://www.hydrotec.de/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Expressão de transformação afim
Uma função affine_transform foi adicionada às Expressões do QGIS.

Este recurso foi desenvolvido por [Antoine Facchini](https://github.com/Koyaani)
### Recurso: Expressão de distância linear straight_distance2d
Uma função straight_distance2d está agora disponível nas expressões do QGIS para recuperar a distância direta/euclidiana entre o primeiro e o último vértice de uma feição de geometria de curva.

Este recurso foi desenvolvido por [Antoine Facchini](https://github.com/Koyaani)
### Recurso: Adicionar expressão de sinuosidade
Uma função de sinuosidade foi adicionada às expressões do QGIS.

Este recurso foi desenvolvido por [Loïc Bartoletti](https://github.com/lbartoletti)
### Recurso: Novas funções exif() e exif_geotag()
Um novo par de funções foi adicionado ao mecanismo de expressão do QGIS para ler tags EXIF de arquivos de imagem. As duas funções são:
- exif(path, tag): esta função retorna o valor de uma string de etiqueta fornecida para o caminho do arquivo de imagem fornecido; quando o segundo parâmetro opcional não for fornecido, a função retornará um objeto de mapa contendo *todas* as etiquetas EXIF e seus valores.
- exif_geotag(path): esta função retorna uma geometria de ponto a partir das geotags EXIF contidas no caminho do arquivo de imagem fornecido.

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Digitalização
### Recurso: Otimização do algoritmo de ajuste de geometria (geometry snapper)
O ajuste de geometria agora está extremamente rápido após se beneficiar de mais uma rodada de trabalho de otimização. Valores pequenos de distância de ajuste que travavam o QGIS para sempre agora são coisas do passado.

Este recurso foi financiado por [SwissTierras Colombia](https://www.swisstierrascolombia.com/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Converter para curva com a ferramenta de vértice
A capacidade de converter vértices para ou de vértices curvos agora é suportada com a ferramenta Vértice, permitindo que os usuários conversem vértices usando as teclas \"C\" e \"O\".

Além disso, métodos para `convertVertex()` foram introduzidos para os objetos `QgsGeometry` e `QgsCompoundCurve` na API do QGIS.

![image25](images/entries/fcc006352c7b09e37d6d8511ecb7fe2ae6a8be50.gif)

Este recurso foi financiado pelo [Grupo de usuários suíço do QGIS](https://qgis.ch/)

Este recurso foi desenvolvido por [Olivier Dalang](https://github.com/olivierdalang)
### Recurso: Adicionar suporte a Z/M na vetorização avançada
As ferramentas de vetorização avançada do QGIS agora oferecem suporte à inserção de valores Z e M definidos pelo usuário, melhorando significativamente o controle disponível para feições recém-vetorizadas, como componentes de redes 3D.

![image26](images/entries/287d041be909700393995e3018fba76f41e09a67.gif)

Este recurso foi financiado pela Métropole Européenne de Lille \@Jean-Roc

Este recurso foi desenvolvido por [Loïc Bartoletti](https://github.com/lbartoletti)
## Gestão de dados
### Recurso: Suporte a arrastar e soltar (Drag and Drop) para o elemento de arquivo de armazenamento externo
Os usuários agora podem usar o suporte a arrastar e soltar em um elemento de recurso externo quando um armazenamento externo tiver sido definido e configurado adequadamente.

![image27](images/entries/038bb187a174a4c491f3f2db6ef03cec5b75e43d.gif)

Este recurso foi financiado por [Lille Metropole](https://www.lillemetropole.fr/)

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Tamanho de conjunto de dados baseado em arquivo e data da última modificação no diálogo de propriedades da camada
O painel de informações do diálogo de propriedades da camada agora mostra o tamanho e a data da última modificação de conjuntos de dados baseados em arquivos, eliminando a necessidade de recuperar esses detalhes de um gerenciador de arquivos. Esses detalhes adicionais também são visíveis na seção de informações do painel de navegação. Para conjuntos de dados formados por mais de um único arquivo, o tamanho refletirá a soma de todos os arquivos auxiliares/paralelos que formam o conjunto de dados.

![image28](images/entries/10c72ab958bb1e7a59f8f81afb81d33780ed0834.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Renomear arquivos no navegador do QGIS
Uma ação de renomeação foi adicionada ao submenu de gerenciamento para arquivos no navegador do QGIS. Se o arquivo renomeado corresponder a um conjunto de dados espacial com vários arquivos auxiliares/paralelos, estes serão renomeados de acordo.

Além disso, os usuários são avisados se o arquivo for uma camada que existe no projeto atual e são questionados se desejam atualizar automaticamente todos os caminhos de camada de acordo.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Mover a funcionalidade \"adicionar camada gpx\" das ferramentas GPS para o Gerenciador de Fonte de Dados
A funcionalidade do complemento de ferramentas GPS para adicionar camadas GPX foi movida para uma nova página \"Adicionar Dados GPS\" no Gerenciador de Fonte de Dados.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Carregar projetos do GPKG usando arrastar e soltar
Historicamente, ao usar a funcionalidade de arrastar e soltar com o formato GPKG, apenas as camadas de feições eram representadas para carregamento no QGIS.

O QGIS agora exibirá projetos embutidos em um GPKG quando o arquivo GPKG for adicionado à tela do QGIS usando a funcionalidade de arrastar e soltar.

![image29](images/entries/3672e8bb8d50bf1593252343da8fd8ff78a46535.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suporte a Armazenamento Externo
O QGIS agora inclui uma API de armazenamento externo, em alinhamento com a proposta descrita na [QEP 196](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/196).

A implementação inclui os seguintes recursos:
- API de armazenamento externo
- Registro que contém todos os back-ends de armazenamento externo
- Armazenamento externo SimpleCopy que armazena o recurso externo selecionado em um local específico no disco
- Suporte a WebDAV

Além disso, foi adicionado um elemento para permitir a configuração e visualização de back-ends e componentes de armazenamento externo. O elemento do modo de armazenamento (Arquivo ou Diretório) não fica visível no momento quando um armazenamento externo é selecionado, e as configurações de caminho relativo são ocultadas, pois caminhos relativos não são relevantes para dados de armazenamento externo.

![image30](images/entries/c16663cabec529b113bb73919141bf50bf142c9e.gif)

Este recurso foi financiado por [Lille Metropole](https://www.lillemetropole.fr/)

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
## Formulários e Widgets
### Recurso: Ações de formulário do designer de Arrastar e Soltar
As ações de camada agora estão disponíveis em formulários usando o designer de arrastar e soltar

![image31](images/entries/d8af279071ac38fdc63fbd3980077155db39bd0f.gif)

Este recurso foi financiado por [Kanton Solothurn, Amt für Geoinformation](https://geo.so.ch/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Camada legenda
### Recurso: Usar ícone de espaço reservado na legenda para camadas raster
Foi adicionado um novo recurso para permitir a seleção de uma imagem de espaço reservado que pode ser usada no item de legenda de uma camada raster ou vetorial. Isso é muito útil em determinadas instâncias, como ao usar camadas raster com o QGIS Server, evitando longas listas de valores com paleta em solicitações GetLegendGraphic e retornando em vez disso um resultado personalizado, entre vários outros casos de uso.

![image32](images/entries/f06524b9f422ee1ced55d9d79b816cabc5ea212d.webp)

Este recurso foi financiado pelo [Cantão de Glarus](https://www.gl.ch/verwaltung/bau-und-umwelt/hochbau/raumentwicklung-und-geoinformation/geoportal-kanton-glarus.html/808)

Este recurso foi desenvolvido por [mhugent](https://github.com/mhugent)
## Ferramenta de anáilise
### Feição: Adicionar função if() à calculadora raster
Um recurso muito aguardado era o suporte do QGIS a declarações if() simples na calculadora raster.

Embora declarações condicionais já tivessem suporte na calculadora raster havia algum tempo, a sintaxe e a estrutura das expressões costumavam ser prolixas e complexas.

A calculadora raster agora dará suporte a declarações condicionais simples com a sintaxe comum de `if ( condição , opção1 , opção2 )`, em que se a condição for avaliada como verdadeira, a primeira opção será usada; caso contrário, a segunda opção será usada.

![image33](images/entries/c5d6968380879133ddb31ab2d0f755d6d2048402.gif)

Este recurso foi desenvolvido por [Francesco Bursi](https://github.com/Franc-Brs)
### Recurso: Suporte a raster virtual na calculadora raster
O suporte ao provedor de dados raster virtual foi adicionado à calculadora raster do QGIS, o que agora permite aos usuários realizar operações na calculadora raster sem especificar um arquivo de saída ou gravar o raster resultante no disco.

Esta opção é habilitada por meio da interface gráfica marcando a caixa de seleção \"Criar raster dinâmico em vez de gravar camada no disco\" na calculadora raster, e também é suportada por meio da API PyQGIS.

As camadas raster resultantes podem ser usadas em operações de análise adicionais e permitem nomes de raster especificados pelo usuário. Onde um nome não for fornecido para o raster resultante, ele será nomeado de acordo com a fórmula usada para gerá-lo.

![image34](images/entries/844b2b463a26d035fe25d43d7221a24a570ac615.gif)

Este recurso foi desenvolvido por [Francesco Bursi](https://github.com/Franc-Brs)
## Processamento
### Recurso: Tipo de parâmetro de camada de anotação para o processamento
Um tipo de parâmetro de camada de anotação foi adicionado ao Framework de Processamento do QGIS, que inclui um novo algoritmo para converter itens principais de camada de anotação em camadas de anotação secundárias. Isso é útil para mover itens criados na camada principal para uma camada secundária, de modo que o posicionamento do item possa ser ajustado dentro do empilhamento de bandas (espectrais).

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar uma opção POST ao algoritmo de processamento FileDownloader
Adiciona uma escolha entre realizar solicitações GET ou POST ao baixar um arquivo usando a ferramenta de processamento FileDownloader.

Se o parâmetro POST for especificado, alguns DADOS podem ser adicionados na consulta.

Isso é útil em muitos contextos, como para enviar solicitações mais longas para a Overpass API usando POST para baixar dados OSM.

![image35](images/entries/89bee20177cb03e453300ae291ae879649e963ab.webp)

Este recurso foi financiado por [3Liz](https://www.3liz.com)

Este recurso foi desenvolvido por [Étienne Trimaille](https://github.com/Gustry)
### Recurso: Adicionar novos algoritmos \"Selecionar dentro da distância\" e \"Extrair dentro da distância\"
Foram fornecidos novos algoritmos que permitem aos usuários selecionar ou extrair feições de uma camada que estejam dentro de uma certa distância de feições de outra camada de referência.

A verificação de distância é altamente otimizada, usando índices espaciais para restringir o número de feições recuperadas e também delegando automaticamente a verificação para o servidor de banco de dados para camadas que usam o provedor PostGIS.

Além disso, o parâmetro de distância pode ser uma propriedade definida por dados

Este recurso foi financiado por QTIBIA Engineering

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Parâmetro de nuvem de pontos para o Processamento
Um novo parâmetro de nuvem de pontos foi adicionado ao Framework de Processamento do QGIS. Isso permite a filtragem de camadas de nuvem de pontos na camada de mapa e parâmetros de múltiplas camadas. Isso abre caminho para algoritmos nativos de nuvem de pontos e melhora o suporte a nuvem de pontos para provedores de terceiros.

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Remover o complemento importador de GPS
A última funcionalidade das ferramentas GPS foi portada para três novos algoritmos de processamento, a saber:
- Converter dados do GPS
- Carregar dados de GPS no dispositivo
- Baixar dados de um receptor GPS

Como resultado, o complemento importador de GPS tornou-se redundante e foi completamente removido do QGIS.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Algoritmo de processamento para converter tipo de feição GPX
A ferramenta Converter tipo de feição GPX foi portada das ferramentas GPS para um novo algoritmo de processamento, que usa a ferramenta GPSBabel para converter feições GPX de um tipo para outro (p.ex., converter todas as feições de waypoint em uma feição de rota).

Ela foi projetada como uma substituição direta para fluxos de trabalho que anteriormente usavam esta funcionalidade do complemento de ferramentas GPS, mas com todos os benefícios e melhorias que vêm automaticamente por fazer parte do Framework de Processamento do QGIS.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar campo incremental com opção de módulo
Este algoritmo permite ao usuário adicionar uma coluna com um número inteiro que será incrementado de INÍCIO até o limite, com a possibilidade de agrupamento para reiniciar no valor de INÍCIO após o grupo.

Uma opção chamada \"contador de módulo\" está incluída e redefinirá o contador para o valor inicial se o valor do módulo for alcançado. Usar um valor 0 para a opção de módulo irá desativá-la.

Este recurso foi desenvolvido por [Loïc Bartoletti](https://github.com/lbartoletti)
### Recurso: Parâmetro de duração
Um novo parâmetro de duração foi adicionado ao framework de processamento para facilitar a criação de algoritmos relacionados ao tempo.

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Algoritmo de agrupamento ST-DBSCAN espaçotemporal
O QGIS 3.22 vem com um novo algoritmo de agrupamento ST-DBSCAN espaçotemporal que agrupa feições de pontos com base em uma implementação 2D do algoritmo de agrupamento baseado em densidade espaçotemporal com ruído para aplicativos (ST-DBSCAN).

Para mais detalhes, consulte os seguintes artigos:
- Ester, M., H. P. Kriegel, J. Sander, and X. Xu, \"A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise\". In: Proceedings of the 2nd International Conference on Knowledge Discovery and Data Mining, Portland, OR, AAAI Press, pp. 226-231. 1996
- Birant, Derya, and Alp Kut. \"ST-DBSCAN: An algorithm for clustering spatial--temporal data.\" Data & Knowledge Engineering 60.1 (2007): 208-221.
- Peca, I., Fuchs, G., Vrotsou, K., Andrienko, N. V., & Andrienko, G. L. (2012). Scalable Cluster Analysis of Spatial Events. In EuroVA@ EuroVis.

![image36](images/entries/10136b7563df169c40e2c20a96fe75b6ed93e16f.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Mover provedores de processamento não nativos para complementos independentes
Em consonância com a discussão no [QEP 226](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/226), os provedores SAGA, GRASS e OTB foram separados em complementos independentes.

Isso deve evitar problemas com o carregamento do complemento de Processamento nos casos em que qualquer um desses provedores esteja corrompido ou com falhas. Também facilitará a conversão deles em complementos de terceiros no futuro.

Os complementos SAGA e GRASS estão ativados por padrão, deixando a experiência do usuário inalterada. O provedor OTB pode ser ativado no Gerenciador de complementos, se necessário; no entanto, a ativação ou desativação de qualquer um desses provedores agora é realizada por meio do Gerenciador de complementos como qualquer outro complemento.

Esta é principalmente uma alteração interna, sendo a única alteração visível para os usuários finais o fato de que o Gerenciador de complementos é usado para ativar ou desativar os provedores SAGA, GRASS e OTB.

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
## Opções de aplicativo e projeto
### Recurso: Exportar todos os atalhos de teclado para XML ou PDF
Historicamente, ao exportar atalhos de teclado para um arquivo XML, o QGIS exportava apenas os atalhos definidos pelo usuário. Nos casos em que nenhum atalho personalizado era encontrado, um arquivo vazio era criado.

Uma nova opção foi disponibilizada para exportar todos os atalhos de teclado disponíveis para o arquivo XML resultante ou para gerar uma saída em PDF com uma lista de todos os atalhos definidos no QGIS.

![image37](images/entries/1822a5ace82d1e8030ed3d563c07f6b9b6fc3901.webp)

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Mover o elemento de configuração de dispositivo GPSbabel das Ferramentas GPS para as configurações globais
As configurações do GPSbabel foram movidas de uma página de configurações no complemento descontinuado Ferramentas GPS para uma nova página no diálogo de configurações principais.

![image38](images/entries/d61c12a455d85b290431d5ff461de15db0afb446.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Definir estrutura de caminho padrão para novos projetos
O QGIS Desktop historicamente apoiou a definição de se um projeto específico usava uma estrutura absoluta ou relativa a partir das propriedades do projeto; no entanto, a configuração padrão para esta funcionalidade era sempre configurada para usar caminhos relativos.

Uma nova configuração foi exposta que permite aos usuários definir a estrutura de caminho padrão para usar absoluta ou relativa para novos projetos sob as opções do programa. Da mesma forma que o formato de projeto padrão pode ser configurado para usar qgz ou qgs, isso é disponibilizado como uma propriedade global específica para cada perfil de usuário.

Este recurso foi desenvolvido por [mhugent](https://github.com/mhugent)
### Recurso: Permitir configuração do tamanho máximo de cache nas configurações do QGIS
No arquivo `qgis_global_settings.ini`, é possível definir o tamanho máximo do cache de imagens em bytes.

O cache é usado para armazenar em cache imagens de simbologia e layout. Se imagens de alta resolução forem usadas para imprimir o layout, esse valor deverá ser aumentado adequadamente.

O valor padrão é 100mb.

Este recurso foi desenvolvido por [David Marteau](https://github.com/dmarteau)

Este recurso foi desenvolvido por [David Marteau](https://github.com/dmarteau)
## Navegador
### Recurso: Ação de exclusão aprimorada para arquivos do navegador
A ação de exclusão usada no navegador do QGIS foi aprimorada de várias maneiras, incluindo:
- A exclusão de vários arquivos agora é suportada selecionando vários itens de arquivo no navegador, o que inclui um prompt de confirmação
- A exclusão de vários arquivos agora é suportada selecionando vários itens de arquivo no navegador, o que inclui uma linha de comandos de confirmação
- Antes de excluir os arquivos, o projeto atual é verificado para ver se ele está usando algum dos arquivos. Se estiver, uma linha de comandos é exibida perguntando aos usuários se eles desejam cancelar a exclusão, ou excluir e remover camadas, ou excluir e reter camadas.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Elemento de resultado da API de conexões
Como parte dos esforços contínuos para portar as funcionalidades de gerenciamento de tabelas do DB Manager para o navegador do QGIS, conforme detalhado no [QEP 205](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/205), um novo diálogo SQL está disponível no painel de navegação, o qual fornece a capacidade de executar consultas e declarações SQL para os seguintes elementos:
- Itens de esquema
- Itens de tabela
- Itens de tabela

A implementação também suporta as seguintes funcionalidades avançadas:
- Uma implementação multi-thread para busca de token de API e busca de linhas resulta em operações de GUI não bloqueantes
- API totalmente interceptável
- Suporte ao carregamento progressivo de feições na visualização de resultados (API fetchMore)

![image39](images/entries/a4d260146fe4267a34d9db97495df2b244f5d7ff.gif)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Provedores de dados
### Recurso: Transações no provedor MSSQL
Adição de suporte a transações para o provedor de dados MSSQL.

Não há alterações relacionadas à GUI, pois os usuários podem habilitar a edição transacional como em outros provedores. Isso é feito acessando as Propriedades do Projeto e marcando \"Criar automaticamente grupos de transações quando possível\" na aba Fontes de dados.

Por padrão, uma transação em execução no MSSQL impedirá que outros clientes acessem os mesmos dados. Por exemplo, se um cliente iniciar uma transação e adicionar ou modificar uma feição em uma tabela, outros clientes serão bloqueados ao tentar ler quaisquer dados da tabela até que a transação seja concluída.

Há uma opção de configuração em nível de banco de dados, `READ_COMMITTED_SNAPSHOT`, que fica desativada (`OFF`) por padrão.

A ativação disso mudará o comportamento para funcionar de maneira semelhante a outros sistemas RDBMS, como o PostgreSQL, no sentido de que as transações não causam bloqueio e permitem que o banco de dados suporte várias versões de dados. Esta é uma propriedade em nível de banco de dados configurada pelo administrador e não pode ser definida automaticamente pelo QGIS ao se conectar ao banco de dados, no entanto, pode ser ativada usando a seguinte consulta:
``` sql
ALTER DATABASE my_db SET READ_COMMITTED_SNAPSHOT ON
```
Na maioria dos casos em que transações são desejadas, ativar esta opção é altamente recomendável para evitar travamentos no QGIS ou em outros clientes.

Este recurso foi financiado por [ms.GIS](http://www.msgis.com)

Este recurso foi desenvolvido por [Lutra Consulting (Martin Dobias)](https://www.lutraconsulting.co.uk/)
### Recurso: Mostrar tabelas do sistema e internas na seleção de subcamada
Uma caixa de seleção foi adicionada ao diálogo de seleção de subcamada para controlar se as tabelas do sistema e internas devem ser exibidas. Isso será desativado por padrão, mas será útil nos casos em que os usuários tenham uma necessidade específica de carregar uma tabela do sistema no QGIS para fins de visualização ou manipulação.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Ler e converter metadados automaticamente de geobancos de dados pessoais ESRI
Anteriormente, isso era suportado para File Geodatabases e metadados shp.xml, mas agora também é suportado para geobancos de dados pessoais da ESRI (arquivos .mdb)

Requer o GDAL 3.4+

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Criar um provedor de itens de dados genérico para todas as fontes de dados baseadas em arquivos
Este provedor usa a API QgsProviderRegistry::querySublayers para criar automaticamente itens de dados de navegador apropriados para todas as fontes baseadas em arquivos, independentemente do provedor subjacente, seja mdal, gdal, ogr, pdal ou ept.

Isso permite a mesclagem de fontes que podem ser tratadas por vários provedores diferentes em itens de contêiner únicos no navegador, que podem ser expandidos para exibir todos os elementos relacionados ou aninhados. É comum que muitos tipos de arquivos, como arquivos GeoPDF ou KML/KMZ, contenham camadas raster e vetoriais, ou arquivos .nc que podem ser acessados como malha ou raster, dependendo do provedor de dados.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## QGIS Server
### Recurso: Habilitar múltiplos MetadataUrls
Historicamente, o QGIS Server suportava apenas o fornecimento de uma única URL de metadados, mas agora permitirá que vários pontos de extremidade de metadados sejam especificados na definição do serviço.

![image40](images/entries/8e644bb4823b8da291e1e2b2dd1ca472d3d57246.webp)

Este recurso foi financiado por [Ifremer](https://wwz.ifremer.fr/)

Este recurso foi desenvolvido por [Étienne Trimaille](https://github.com/Gustry)
### Recurso: Adicionar versão às ferramentas de CLI do QGIS Server
É uma prática bastante comum ter argumentos como `-v` e `--version` para ferramentas acessadas por meio de interfaces de linha de comando (CLIs), portanto, o novo `--version` e seu alias `-v` foram adicionados para identificar informações da versão do QGIS para as seguintes ferramentas:
- qgis_process
- qgis_mapserv.fcgi
- qgis_mapserver

Este recurso foi desenvolvido por [David Marteau](https://github.com/dmarteau)

Este recurso foi desenvolvido por [Étienne Trimaille](https://github.com/Gustry)
## Programabilidade
### Recurso: Expor codificador de mosaico vetorial scriptável
Um método adicional `writeSingleTile` em `QgsVectorTileWriter` foi exposto para permitir a codificação de um único mosaico vetorial em um buffer de memória. Isso pode apoiar fluxos de trabalho para PyQGIS e QGIS Server que incluem suporte para mosaicos vetoriais.

Este recurso foi desenvolvido por [David Marteau](https://github.com/dmarteau)
### Recurso: Codificar e gravar mosaicos vetoriais em um SRC diferente de EPSG:3857
A API do QGIS foi estendida para suportar a codificação e gravação de mosaicos vetoriais em um SRC diferente de EPSG:3857.

Observe que, de acordo com a especificação do Mapbox Vector Tile, um mosaico vetorial representa dados com base em uma extensão quadrada dentro de uma projeção. Um mosaico vetorial deve conter informações sobre seus limites e projeção. O formato de arquivo assume que o decodificador conhece os limites e a projeção de um mosaico vetorial antes de decodificá-lo.

Este recurso foi financiado por Ifremer

Este recurso foi desenvolvido por [rldhont](https://github.com/rldhont)
### Recurso: Filtro DistanceWithin para QgsFeatureRequest
Uma opção foi adicionada ao QgsFeatureRequest para solicitar feições dentro de uma certa distância de uma geometria de referência

Isso é tornado possível pelo novo enum Qgis::SpatialFilterType, que foi adicionado para refletir se uma solicitação não usa filtro espacial, usa um filtro BoundingBox (via setFilterRect) ou o novo filtro DistanceWithin.

Por exemplo, a seguinte solicitação recuperará todas as feições dentro de 50 unidades de mapa da polilinha fornecida:
``` python
QgsFeatureRequest().setDistanceWithin(QgsGeometry.fromWkt('LineString(0 0, 10 0, 12 1)'), 50)
```
Iteradores de feições de provedor podem potencialmente delegar a pesquisa de distância interna para o backend. Assim, por exemplo, o provedor de dados PostgreSQL pode usar uma consulta `ST_DWithin` para o uso ideal de índices.

Iteradores de feição de provedor podem potencialmente delegar a pesquisa de distância interna para o backend. Assim, por exemplo, o provedor de dados PostgreSQL pode usar uma consulta `ST_DWithin` para o uso ideal de índices.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: API para valores de caixa de combinação predefinidos
Uma API foi adicionada para permitir que um parâmetro de string seja exibido como uma caixa de combinação com escolhas predefinidas nas ferramentas de GUI de Processamento.

Por exemplo, um parâmetro \"nome da impressora\", onde pode ser desejável que os usuários possam escolher um valor de nome de uma lista de impressoras instaladas no sistema, mas como os nomes das impressoras variam entre as instalações, um parâmetro de enumeração não é uma escolha adequada.

Por exemplo, um parâmetro \"nome da impressora\", onde pode ser desejável que os usuários possam escolher um valor de nome de uma lista de impressoras instaladas no sistema, mas como os nomes das impressoras variam entre as instalações, um parâmetro de enumeração não é uma escolha adequada.

Isso agora é suportado definindo a opção \"value_hints\" nos metadados do wrapper do elemento, conforme demonstrado abaixo.

Embora isso forneça um mecanismo para orientar os usuários a selecionar valores de string válidos ao executar um algoritmo de Processamento por meio da GUI, isso não impõe nenhum limite aos valores de string aceitos por códigos PyQGIS ou ao executar o algoritmo por outros meios que não utilizam a GUI. Os algoritmos devem tratar adequadamente outros valores.
``` python
param = QgsProcessingParameterString( 'PRINTER_NAME', 'Printer name')
# show only printers which are available on the current system as options
# for the string input.
param.setMetadata( {'widget_wrapper': { 'value_hints': ['Inkjet printer', 'Laser printer'] } })
```
Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suporte à classe QgsExifTools para buscar valores de etiquetas
A classe QgsExifTools agora pode recuperar etiquetas exif individuais de imagens usando a função readTag.

P.ex.: `QgsExifTools.readTag('/my/photo/0997.JPG'), 'Exif.Image.DateTime')`

As etiquetas EXIF conhecidas que representam valores de tempo são convertidas automaticamente em objetos Q{Date,Time,DateTime}. Isso torna o trabalho com essas etiquetas muito mais fácil e se integra bem com outras partes da API do QGIS.

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Correções Importantes
### Correções de bugs por Even Rouault
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) | Observação |
| --- | --- | --- | --- | --- |
| Problema de análise WFS / GML, mas o QGIS carrega o GML como arquivo perfeitamente? | [#45017](https://github.com/qgis/QGIS/issues/45017) | Não é um bug |  |  |
| A solicitação POST para modificar o carimbo de data/hora não respeita o formato definido | [#44990](https://github.com/qgis/QGIS/issues/44990) | Não será corrigido / não é um bug |  |  |
| Mensagem de aviso \'Não foi possível criar o cache SpatiaLite temporário\' ao adicionar muitas camadas WFS | [#44971](https://github.com/qgis/QGIS/issues/44971) | Duplicata |  |  |
| O QGIS cria um filtro inválido para a solicitação WFS GetFeature | [#43957](https://github.com/qgis/QGIS/issues/43957) | [PR #45043](https://github.com/qgis/QGIS/pull/45043) | [PR #45053](https://github.com/qgis/QGIS/pull/45053) |  |
| A camada WFS não é renderizada quando o SRC solicitado não corresponde ao SRC do projeto e a opção \"Solicitar apenas feições que se sobrepõem à extensão da visualização\" está definida | [#44054](https://github.com/qgis/QGIS/issues/44054) | [PR #45044](https://github.com/qgis/QGIS/pull/45044) | [PR #45047](https://github.com/qgis/QGIS/pull/45047) |  |
| A adição de uma camada WFS com filtro para atributo inexistente resulta em camada corrompida | [#43950](https://github.com/qgis/QGIS/issues/43950) | [PR #45045](https://github.com/qgis/QGIS/pull/45045) | [PR #45052](https://github.com/qgis/QGIS/pull/45052) |  |
| Nova camada shapefile substitui silenciosamente arquivos existentes | [#44299](https://github.com/qgis/QGIS/issues/44299) | [PR #45207](https://github.com/qgis/QGIS/pull/45207) | [PR #45240](https://github.com/qgis/QGIS/pull/45240) |  |
| O QGIS no Linux sofre interrupção ao abrir muitos geopackages de uma vez | [#43620](https://github.com/qgis/QGIS/issues/43620) | [PR #45211](https://github.com/qgis/QGIS/pull/45211) | Não |  |
| Interrupção em QgsPointCloudLayerRenderer ao fechar enquanto a renderização ainda está ativa | [#44144](https://github.com/qgis/QGIS/issues/44144) | [PR #45227](https://github.com/qgis/QGIS/pull/45227) | [PR #45241](https://github.com/qgis/QGIS/pull/45241) |  |
| Ferramentas de geoprocessamento fazem com que o libgeos gere SIGBUS | [#45226](https://github.com/qgis/QGIS/issues/45226) | [geos PR 481](https://github.com/libgeos/geos/pull/481) | N/A |  |
| Interrupção do QGIS após carregar a camada WMS via script e aplicar zoom in e out | [#44095](https://github.com/qgis/QGIS/issues/44095) | [PR #45254](https://github.com/qgis/QGIS/pull/45254) | Não | Principalmente um problema de uso |
| Inteiro inesperadamente grande no GeoPackage | [#45178](https://github.com/qgis/QGIS/issues/45178) | Não é um bug |  |  |
| Atributos - Botão Atualizar Todos - Cria Campos Corrompidos - arquivo GeoJSON | [#45139](https://github.com/qgis/QGIS/issues/45139) | [GDAL PR 4552](https://github.com/OSGeo/gdal/pull/4552) | N/A |  |
| Gerenciador de conexões WFS: URLs do documento GetCapabilities não estão sendo usadas consistentemente | [#45242](https://github.com/qgis/QGIS/issues/45242) | [PR #45267](https://github.com/qgis/QGIS/pull/45267) | [PR #45273](https://github.com/qgis/QGIS/pull/45273) |  |
| QGIS trava se a conexão de rede for perdida e uma camada raster for carregada | [#45293](https://github.com/qgis/QGIS/issues/45293) | [GDAL PR 4560](https://github.com/OSGeo/gdal/pull/4560) | N/A |  |

Essas correções de bugs foram financiadas por [QGIS.ORG (por meio de doações e assinaturas de suporte)](https://www.qgis.org/)

Bugs corrigidos por [Even Rouault](https://www.spatialys.com/)
### Correções de bugs por Alessandro Pasotti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) | Observação |
| --- | --- | --- | --- | --- |
| Gerenciador de Fonte de Dados - Servidor ArcGIS REST - o diálogo/janela fecha ao adicionar uma camada | [#45050](https://github.com/qgis/QGIS/issues/45050) | [PR #45059](https://github.com/qgis/QGIS/pull/45059) | n/a |  |
| A opção \"Exibir valor de sem dados como\" não está disponível nas propriedades da camada raster | [#44949](https://github.com/qgis/QGIS/issues/44949) | [PR #45063](https://github.com/qgis/QGIS/pull/45063) | Não crítico |  |
| Camada raster não renderiza após alteração da fonte de dados quando combinada com determinado elemento do layout | [#44929](https://github.com/qgis/QGIS/issues/44929) | [PR #45074](https://github.com/qgis/QGIS/pull/45074) | [PR #45083](https://github.com/qgis/QGIS/pull/45083) |  |
| Atualizar IDs de feições selecionadas antes de emitir featuresDeleted | [#44921](https://github.com/qgis/QGIS/issues/44921) | [PR #45078](https://github.com/qgis/QGIS/pull/45078) | Não crítico |  |
| sample() e identify() de QgsRasterDataProvider nem sempre fornecem o mesmo valor | [#44902](https://github.com/qgis/QGIS/issues/44902) | [PR #45086](https://github.com/qgis/QGIS/pull/45086) | [PR #45145](https://github.com/qgis/QGIS/pull/45145) |  |
| Copiar objetos contendo strings multilinha para outro projeto não funciona corretamente | [#44989](https://github.com/qgis/QGIS/issues/44989) | [PR #45129](https://github.com/qgis/QGIS/pull/45129) | Não crítico |  |
| projetar coordenadas de etiquetas para geometria multiPoint trava o QGIS | [#45148](https://github.com/qgis/QGIS/issues/45148) | [PR #45150](https://github.com/qgis/QGIS/pull/45150) | Não |  |
| Copiar/colar a categoria de estilo \"Formulário\" está faltando algumas configurações | [#45146](https://github.com/qgis/QGIS/issues/45146) | Talvez não seja corrigido, verificando com m-kuhn e 3nids |  |  |
| Adicionar um novo ponto a uma camada multiponto em memória encerra o QGIS | [#45152](https://github.com/qgis/QGIS/issues/45152) | [PR #45157](https://github.com/qgis/QGIS/pull/45157) |  |  |
| Atributos - Botão Atualizar Todos - Cria Campos Corrompidos - arquivo GeoJSON | [#45139](https://github.com/qgis/QGIS/issues/45139) | [PR #45174](https://github.com/qgis/QGIS/pull/45174) | Não |  |
| Camada pai WMS adicionada via Navegador QGIS não usa o estilo padrão | [#45192](https://github.com/qgis/QGIS/issues/45192) | [PR #45209](https://github.com/qgis/QGIS/pull/45209) | Não |  |
| O elemento de cor \"Exibir sem dados como\" não é atualizado automaticamente no painel de estilo de camada | [#45132](https://github.com/qgis/QGIS/issues/45132) | [PR #45264](https://github.com/qgis/QGIS/pull/45264) | n/a |  |
| Erro do PostGIS ao alterar atributos (valor de campo e geometria): a instrução preparada \"updatefeature\" já existe | [#45100](https://github.com/qgis/QGIS/issues/45100) | [PR #45266](https://github.com/qgis/QGIS/pull/45266) | na fila |  |
| A substituição de estilo de fonte da Tabela de Atributos no Gerenciador de Layout não mostra campos | [#45098](https://github.com/qgis/QGIS/issues/45098) | [PR #45269](https://github.com/qgis/QGIS/pull/45269) | na fila |  |
| Camada WFS do QGIS Server não é renderizada devido a um problema com a ordem dos eixos das coordenadas | [#45216](https://github.com/qgis/QGIS/issues/45216) | [PR #45270](https://github.com/qgis/QGIS/pull/45270) | Não crítico |  |
| Não está renderizando com raster de transformação de identidade criado com rasterio | [#45324](https://github.com/qgis/QGIS/issues/45324) | Verificado, provavelmente não é um bug |  |  |
| A consulta SQL do DB Manager é executada duas vezes | [#45318](https://github.com/qgis/QGIS/issues/45318) | [PR #45351](https://github.com/qgis/QGIS/pull/45351) | na fila |  |
| não é possível usar camadas cujo nome começa com número em camada virtual | [#45347](https://github.com/qgis/QGIS/issues/45347) | [PR #45354](https://github.com/qgis/QGIS/pull/45354) | na fila |  |
| Mostrar Contagem de Feições conta nulos na categoria zero | [#45280](https://github.com/qgis/QGIS/issues/45280) | [PR #45361](https://github.com/qgis/QGIS/pull/45361) | na fila |  |
| Copiar tabela por Arrastar e Soltar no Navegador (2) não copia a estrutura da tabela corretamente | [#45286](https://github.com/qgis/QGIS/issues/45286) | [PR #45375](https://github.com/qgis/QGIS/pull/45375) | Não |  |
| Gráfico de histograma incorreto se o tipo de dado raster for byte | [#45379](https://github.com/qgis/QGIS/issues/45379) | [PR #45400](https://github.com/qgis/QGIS/pull/45400) | na fila |  |
| Inconsistência em relação ao tratamento de padrões para QgsServerOgcApiHandler | [#45439](https://github.com/qgis/QGIS/issues/45439) | [PR #45450](https://github.com/qgis/QGIS/pull/45450) | na fila |  |
| QGIS Server - A requisição WMS GetPrint falha com ATLAS_PK | [#30817](https://github.com/qgis/QGIS/issues/30817) | [PR #45521](https://github.com/qgis/QGIS/pull/45521) | na fila |  |
| A chave projectsInDatabase não é armazenada em xml para conexões PostGIS | [#45508](https://github.com/qgis/QGIS/issues/45508) | [PR #45523](https://github.com/qgis/QGIS/pull/45523) | na fila |  |
| Alterar valores no modo Formulário da tabela de atributos não ativa o botão Salvar | [#45527](https://github.com/qgis/QGIS/issues/45527) | [PR #45532](https://github.com/qgis/QGIS/pull/45532) | na fila |  |
| Criar gatilho spatialite com DBManager não funciona | [#45420](https://github.com/qgis/QGIS/issues/45420) | [PR #45553](https://github.com/qgis/QGIS/pull/45553) | Não |  |

Essas correções de bugs foram financiadas por [QGIS.ORG (por meio de doações e assinaturas de suporte)](https://www.qgis.org/)

Bugs corrigidos por [Alessandro Pasotti](https://www.qcooperative.net/)
### Correções de bugs por Peter Petrik
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) | Observação |
| --- | --- | --- | --- | --- |
| QGIS 3.20 no Mac trava quando certos sinais Qt são emitidos | [#44182](https://github.com/qgis/QGIS/issues/44182) | [QGIS-Mac-Packager Commit bf925f311](https://github.com/qgis/QGIS-Mac-Packager/commit/bf925f3118a5d51080dfed46dddcb7cba3bbbc00) | n/a |  |
| Incapaz de visualizar arquivos LAS gravados em coordenadas WGS84 (EPSG:4326) | [#44755](https://github.com/qgis/QGIS/issues/44755) | duplicata de [#41765](https://github.com/qgis/QGIS/issues/41765) |  |  |
| macOS: Símbolo não encontrado: \_\_cg_jpeg_resync_to_restart ao reprojetar camada raster com o GDAL warp no macOS | [#40164](https://github.com/qgis/QGIS/issues/40164) | não | não | Não é mais um problema na versão noturna (qgis-deps-0.9) |
| O Gerenciador de Fonte de Dados identifica incorretamente a extensão raster do PostGIS no macOS | [#43042](https://github.com/qgis/QGIS/issues/43042) | [PR #45322](https://github.com/qgis/QGIS/pull/45322) | na fila |  |
| ícones não visíveis nas Notas da Camada | [#44425](https://github.com/qgis/QGIS/issues/44425) | [PR #45332](https://github.com/qgis/QGIS/pull/45332) | n/a |  |
| incapaz de abrir quaisquer arquivos ascii FLO-2D na Camada de Malha | não relatado | [PR #45349](https://github.com/qgis/QGIS/pull/45349) | n/a |  |
| problema de codificação ao usar a ferramenta de processamento GRASS no macOS | [#41870](https://github.com/qgis/QGIS/issues/41870) | [PR #45399](https://github.com/qgis/QGIS/pull/45399) | Não crítico - existe contorno |  |
| Importações do backend QT do Matplotlib não funcionam no MacOS | [#45398](https://github.com/qgis/QGIS/issues/45398) | investigação |  |  |

Essas correções de bugs foram financiadas por [QGIS.ORG (por meio de doações e assinaturas de suporte)](https://www.qgis.org/)

Bugs corrigidos por [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
### Correção de bugs por Sandro Santilli
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) | Observação |
| --- | --- | --- | --- | --- |
| Tornar QgsGeos::prepareGeometry e QgsGeos::cacheGeos idempotentes | não relatado | [PR #45147](https://github.com/qgis/QGIS/pull/45147) |  |  |
| Adicionar um método distanceWithin à classe virtual QgsGeometryEngine | não relatado | [PR #45057](https://github.com/qgis/QGIS/pull/45057) |  |  |
| Permitir chamar testdata_pg.sh de qualquer diretório | não relatado | [PR #45378](https://github.com/qgis/QGIS/pull/45378) |  |  |
| Tornar TestPyQgsPostgresProvider.testGeneratedColumns idempotente | não relatado | [PR #45415](https://github.com/qgis/QGIS/pull/45415) |  |  |
| Melhorar a documentação e o script de configuração do DB de teste do PostgreSQL | não relatado | [PR #45413](https://github.com/qgis/QGIS/pull/45413) |  |  |
| Adicionar a API GEOS DistanceWithin | [GEOS Ticket #1124](https://trac.osgeo.org/geos/ticket/1124) | [GEOS commit #ba10ba4508a](https://trac.osgeo.org/geos/changeset/ba10ba4508af887a1a78bbc632ab45d89ce3242c/git) | [GEOS Issue #472](https://github.com/libgeos/geos/issues/472) |  |
| Tornar o teste do provedor Postgres idempotente | [#45417](https://github.com/qgis/QGIS/issues/45417) | [PR #45418](https://github.com/qgis/QGIS/pull/45418) |  |  |
| Usar GEOSDistanceWithin quando disponível | não relatado | [PR #45340](https://github.com/qgis/QGIS/pull/45340) |  |  |
| Reduzir conversões GEOS e preparações de geometrias | não relatado | [PR #45195](https://github.com/qgis/QGIS/pull/45195) |  |  |
| Mais heurísticas para determinar se deve iterar sobre a fonte de destino | não relatado | [PR #45339](https://github.com/qgis/QGIS/pull/45339) |  |  |

Essas correções de bugs foram financiadas por [QGIS.ORG (por meio de doações e assinaturas de suporte)](https://www.qgis.org/)

Bugs corrigidos por [Sandro Santilli](https://strk.kbt.io/)
### Correção de bugs por Loïc Bartoletti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) | Observação |
| --- | --- | --- | --- | --- |
| Mais const na geometria | Não relatado / desempenho | [PR #45217](https://github.com/qgis/QGIS/pull/45217) |  |  |
| QgsFeature::setId melhora a documentação com um aviso | [#44898](https://github.com/qgis/QGIS/issues/44898) | [PR #45189](https://github.com/qgis/QGIS/pull/45189) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| Verificador de Geometria: Ampliar FeatureID | [#44250](https://github.com/qgis/QGIS/issues/44250) | [PR #45191](https://github.com/qgis/QGIS/pull/45191) | [PR #45229](https://github.com/qgis/QGIS/pull/45229) |  |
| VertexTool. Corrige a movimentação de vértices em camada Z se os SRC forem diferentes (com Vincent Cloarec) | Não relatado | [PR #45020](https://github.com/qgis/QGIS/pull/45020) | Não retroportado. Introduzir novos métodos. |  |
| Corrigir a URI da dimensão Z/M via DB Manager. | [#34894](https://github.com/qgis/QGIS/issues/34894) | [PR #45223](https://github.com/qgis/QGIS/pull/45223) | [PR #45304](https://github.com/qgis/QGIS/pull/45304) |  |
| \[FIX\] Suporte a curvas na inicialização do GeometryValidator | Não relatado | [PR #45272](https://github.com/qgis/QGIS/pull/45272) |  |  |
| A compilação falha, \'None\' não é um membro de \'QgsField::ConfigurationFlags\' | [#44681](https://github.com/qgis/QGIS/issues/44681) | Não será corrigido / não é um bug |  |  |
| A união falha ao usar uma camada de pontos e uma camada de polígono | [#44801](https://github.com/qgis/QGIS/issues/44801) | Diferença entre GEOS 3.8 e 3.9 |  |  |
| A ordem dos anéis na string WKT do MultiPolygon pode deixar partes sobrepostas ao excluir buracos (native:deleteholes) | [#44424](https://github.com/qgis/QGIS/issues/44424) | Não será corrigido por enquanto. Podemos usar o Geos para corrigir o problema, mas removeremos Z/M e segmentaremos o arco. |  |  |

Essas correções de bugs foram financiadas por [QGIS.ORG (por meio de doações e assinaturas de suporte)](https://www.qgis.org/)

Bugs corrigidos por [Loïc Bartoletti](https://www.oslandia.com/)
### Correções de bugs por Denis Rouzaud
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) | Observação |
| --- | --- | --- | --- | --- |
| Regressão: tentar executar o algoritmo multipartes para partes simples gera um erro do python | [#45331](https://github.com/qgis/QGIS/issues/45331) | [PR #45348](https://github.com/qgis/QGIS/pull/45348) |  |  |

Essas correções de bugs foram financiadas por [QGIS.ORG (por meio de doações e assinaturas de suporte)](https://www.qgis.org/)

Bugs corrigidos por [Denis Rouzaud](https://www.opengis.ch/)
### Correções de bugs por Julien Cabieces
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) | Observação |
| --- | --- | --- | --- | --- |
| Estilos no banco de dados não funcionam para o provedor postgres e camadas não geométricas | [#44749](https://github.com/qgis/QGIS/issues/44749) | [PR #45075](https://github.com/qgis/QGIS/pull/45075) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| O ícone \"Notas da camada\" não é exibido ao copiar e colar um estilo | [#44692](https://github.com/qgis/QGIS/issues/44692) | [PR #45302](https://github.com/qgis/QGIS/pull/45302) | não necessário |  |
| Erros JSON ambíguos | [#42832](https://github.com/qgis/QGIS/issues/42832) | Falha ao reproduzir |  |  |
| Tabela de atributos: feições ausentes ao copiar/colar de uma camada temporária | [#42798](https://github.com/qgis/QGIS/issues/42798) | Não é possível reproduzir (Fechado) |  |  |
| A visualização de formulário exibe anexos de imagem incorretos ao rolar pelas feições | [#42705](https://github.com/qgis/QGIS/issues/42705) | Já corrigido |  |  |
| A ferramenta Construir Raster Virtual cria uma camada adicional ao selecionar e reordenar camadas | [#44270](https://github.com/qgis/QGIS/issues/44270) | [PR #45092](https://github.com/qgis/QGIS/pull/45092) | [PR #45102](https://github.com/qgis/QGIS/pull/45102) |  |
| As opções do elemento de anexo são redefinidas quando você reabre as propriedades do elemento de campo | [#45089](https://github.com/qgis/QGIS/issues/45089) | Duplicata |  |  |
| Atributos de feição limpos não agem como se tivessem sido limpos e impedem o salvamento da camada | [#39146](https://github.com/qgis/QGIS/issues/39146) | [PR #45176](https://github.com/qgis/QGIS/pull/45176) | [PR #45292](https://github.com/qgis/QGIS/pull/45292) |  |
| \[Postgres\] valor padrão exibido em vez de NULL | [#45198](https://github.com/qgis/QGIS/issues/45198) | [PR #45199](https://github.com/qgis/QGIS/pull/45199) | [PR #45291](https://github.com/qgis/QGIS/pull/45291) |  |
| copiar/colar uma feição define um campo NULL para seu \"valor padrão\" em um geopackage | [#44544](https://github.com/qgis/QGIS/issues/44544) | Pergunta: Devemos avaliar o valor padrão em um campo NULL ao copiar/colar feições? |  |  |
| O construtor de expressões do QGIS não consegue resolver matrizes de texto do PostgreSQL corretamente | [#45290](https://github.com/qgis/QGIS/issues/45290) | [PR #45321](https://github.com/qgis/QGIS/pull/45321) |  |  |

Essas correções de bugs foram financiadas por [QGIS.ORG (por meio de doações e assinaturas de suporte)](https://www.qgis.org/)

Bugs corrigidos por [Julien Cabieces](https://www.oslandia.com/)
### Correções de bugs por Nyall Dawson
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) | Observação |
| --- | --- | --- | --- | --- |
| Não redefinir a estilização da camada de malha ao alterar a fonte de dados da camada | [#45391](https://github.com/qgis/QGIS/issues/45391) | [PR #45392](https://github.com/qgis/QGIS/pull/45392) | N/A |  |
| Corrigir interrupção ao renderizar feições recortadas e resultados de formas recortadas | [#45190](https://github.com/qgis/QGIS/issues/45190) | [Commit 6a4cdb36](https://github.com/qgis/QGIS/commit/6a4cdb36c91085c5bb1544fb02da1f83467a29d7) | [PR #45422](https://github.com/qgis/QGIS/pull/45422) |  |
| Corrigir interrupção ao usar ferramentas de etiqueta de mapa com projetos contendo camadas de mosaico vetorial | [#44486](https://github.com/qgis/QGIS/issues/44486) | [PR #45311](https://github.com/qgis/QGIS/pull/45311) | [PR #45390](https://github.com/qgis/QGIS/pull/45390) |  |
| Corrigir tamanhos de símbolo em Metros na Escala que não podem ser negativos | [#45298](https://github.com/qgis/QGIS/issues/45298) | [Commit 360351a](https://github.com/qgis/QGIS/commit/360351a02704c370545fb8f92c0bdafbdfa35b2e) | Não adequado para retroportagem (backport) |  |
| Corrigir a sobrescrita do estilo padrão de camadas do GeoPackage | [#42811](https://github.com/qgis/QGIS/issues/42811) | [Commit eef6939b96](https://github.com/qgis/QGIS/commit/eef6939b96407b3d050988be4a0eeb692ffc5b68) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Corrigir travamento ao renderizar linhas com padrões tracejados com todos os valores 0 | [#41994](https://github.com/qgis/QGIS/issues/41994) | [Commit f4e2e900](https://github.com/qgis/QGIS/commit/f4e2e900eed16633ef0198f7b9a9152f395e173a) | [PR #45107](https://github.com/qgis/QGIS/pull/45107) |  |
| Atualizar locais padrão da barra de ferramentas | não relatado | [Commit 77be95feac](https://github.com/qgis/QGIS/commit/77be95feac7391e58f6bd487f30e09ed8ed63651) | N/A |  |
| Não sobrescrever expressões de propriedade definidas por dados existentes quando uma ferramenta de mapa interativa for usada para mover/rotacionar/editar etiquetas | [PR #45279](https://github.com/qgis/QGIS/pull/45279) | [Commit b30c17f0](https://github.com/qgis/QGIS/commit/b30c17f07d00850597d8bb1b2cfb1f454498b391) | N/A |  |
| Corrigir interrupção ao sair com o painel CAD aberto | não relatado | [Commit 1fb21f69f](https://github.com/qgis/QGIS/commit/1fb21f69fede05cabb8f1d27a8ad24564ae16f3d) | N/A |  |
| Corrigir simbologia baseada em regras que não funciona para colunas com '-' no nome | [#44379](https://github.com/qgis/QGIS/issues/44379) | [Commit 51fa9840](https://github.com/qgis/QGIS/commit/51fa9840248135a7fe7ee181b7d645f3c591c9cc) | [Commit 797367dde](https://github.com/qgis/QGIS/commit/797367dde65d6ab06f39f5c4636c2127c67aa9d1) |  |
| Evitar travamentos ao desenhar ícones de símbolo usando tamanhos inadequados em unidades de mapa | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45233](https://github.com/qgis/QGIS/pull/45233) | Não adequado para retroportagem (backport) |  |
| Corrigir exibição inadequada de valores z/m no painel CAD quando uma camada não z/m é selecionada | não relatado | [Commit 55a76d1d](https://github.com/qgis/QGIS/commit/55a76d1d867c32f52ae4bd38ed671d44aa3ae92e) | N/A |  |
| Implementar cancelamento mais responsivo da renderização de mapas para mapas usando efeitos complexos | [#41149](https://github.com/qgis/QGIS/issues/41149) | [PR #45212](https://github.com/qgis/QGIS/pull/45212) | Não adequado para retroportagem (backport) |  |
| Permitir que o painel CAD seja usado para SRC geográficos, mas permitir apenas que as restrições x/y/z/m sejam definidas | não relatado | [PR #45185](https://github.com/qgis/QGIS/pull/45185) | Não adequado para retroportagem (backport) |  |
| Corrigir interrupção ao abrir propriedades de simbologia de uma camada definida para renderizador incorporado que não é compatível com renderizadores incorporados | [#45159](https://github.com/qgis/QGIS/issues/45159) | [PR #45193](https://github.com/qgis/QGIS/pull/45193) | N/A |  |
| Corrigir coordenadas de QgsMapToolCapture quando associadas a uma camada não vetorial onde a CRS da camada != CRS da tela | não relatado | [PR #45183](https://github.com/qgis/QGIS/pull/45183) | N/A |  |
| Corrigir renderização do gerador de geometria fora de camadas vetoriais | [#39159](https://github.com/qgis/QGIS/issues/39159) | [PR #45165](https://github.com/qgis/QGIS/pull/45165) | Não adequado para retroportagem (backport) |  |
| Corrigir perda de personalização de cor ao configurar renderizadores usando geradores de geometria | [#38377](https://github.com/qgis/QGIS/issues/38377) | [PR #45166](https://github.com/qgis/QGIS/pull/45166) | Não adequado para retroportagem (backport) |  |
| Corrigir renderização de camada de símbolo de linha interpolada fora de camadas vetoriais | [#45028](https://github.com/qgis/QGIS/issues/45028) | [PR #45164](https://github.com/qgis/QGIS/pull/45164) | N/A |  |
| Corrigir documentação de QgsGeometry.fromPolygonXY | [#45099](https://github.com/qgis/QGIS/issues/45099) | [Commit 3d599fe4](https://github.com/qgis/QGIS/commit/3d599fe4b5574e7c916133171e097163cae51e32) | N/A |  |
| Corrigir a digitalização de feições usando o painel CAD quando a CRS da camada != CRS da tela | não relatado | [PR #45108](https://github.com/qgis/QGIS/pull/45108) | N/A |  |
| Corrigir plano de fundo deslocado ao desenhar texto rotacionado | [#44907](https://github.com/qgis/QGIS/issues/44907) | [PR #45425](https://github.com/qgis/QGIS/pull/45425) | pendente |  |
| Escapar corretamente strings de origem complexas no registro do histórico de processamento | [#45403](https://github.com/qgis/QGIS/issues/45403) | [PR #45426](https://github.com/qgis/QGIS/pull/45426) | pendente |  |
| Corrigir o tratamento de arquivos ADF no navegador | não relatado | [PR #45393](https://github.com/qgis/QGIS/pull/45393) | Não adequado para retroportagem (backport) |  |

Essas correções de bugs foram financiadas por [QGIS.ORG (por meio de doações e assinaturas de suporte)](https://www.qgis.org/)

Bugs corrigidos por [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
