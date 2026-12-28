---
HasBanner: false
draft: false
releaseDate: '2023-03-04'
section: projeto
sidebar: true
title: Changelog para QGIS 3.30
type: visual-changelog

---
{{<content-start >}}
# Changelog para QGIS 3.30{#changelog330 }
![image1](images/projects/af9e5405a8329d7de8959238a3d499da780c1598.png)

Data de lançamento: 2023-03-04

O lançamento 3.30 's-Hertogenbosch do inovador projeto QGIS introduz uma ampla gama de alterações e otimizações da comunidade de desenvolvedores do QGIS.

A tela inicial apresenta um fragmento do "Gemeentekaart", ou mapa do município, de 's-Hertogenbosch de 1867. Ele faz parte de uma série de 1200 mapas de todas as comunidades dos Países Baixos daquela época, que foram publicados em um atlas para cada uma das 11 regiões. Todos os mapas foram desenhados no mesmo tamanho, embora para grandes municípios um formato duplo tenha sido usado e dimensionado para corresponder à página. A série foi premiada internacionalmente por sua precisão e integridade. O mapa foi desenhado por Jacob Kuyper (1821-1908), o mais famoso geógrafo e cartógrafo de sua época nos Países Baixos. Texto e imagem do mapa da tela inicial fornecidos por [atlasandmap.com](https://atlasandmap.com)

A integração nativa do GeoNode foi também migrada para um plugin externo, aproveitando as poderosas extensões da API QGIS para plugins implementados em versões recentes.

Os usuários também podem aguardar novas funcionalidades e melhorias de UX, incluindo suporte para tabelas de atributos raster, ordenação inteligente e configurável para o carregamento de camadas, melhorias nos utilitários GPS, elementos de formulário mais dinâmicos, pré-visualizações nativas de mídia rica para anexos, melhor integração com serviços em nuvem, extensões para os padrões de metadados do QGIS e uma série de outras adições notáveis.

Para um tour rápido por todas as novas funcionalidades introduzidas, você pode assistir ao vídeo de destaques no YouTube em <https://www.youtube.com/watch?v=q7O819lFKc4>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/q7O819lFKc4" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

O QGIS é um esforço comunitário e gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e às muitas pessoas que dedicam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou contribuir para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes ou pequenas para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://qgis.org/en/site/about/sustaining_members.html) para mais detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" >}}

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - na verdade, queremos incentivar as pessoas em todo o mundo a usá-lo, independentemente de seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Mudanças Incompatíveis
### Recurso: Remover a retrocompatibilidade de projetos para simbologia com o QGIS 3.16 e anteriores
Versões anteriores do QGIS gravavam quantidades significativas de objetos de compatibilidade na estrutura XML dos arquivos de projeto para manter a compatibilidade retroativa de simbologias, a fim de permitir que os arquivos de projeto fossem abertos com o QGIS 3.16 e versões anteriores. Essa compatibilidade foi removida em lançamentos futuros.

Este recurso foi desenvolvido por [Denis Rouzaud](https://github.com/3nids)
## Ferramentas de mapa
### Recurso: Dicas de Mapa Raster
em versões anteriores, as Dicas de Mapa só estavam disponíveis para camadas vetoriais, mas novas alterações na API tornaram possível implementar Dicas de Mapa para outros tipos de camada.

As camadas raster agora suportam Dicas de Mapa, e novas funções de utilitário de expressão foram adicionadas para estender os recursos existentes de Dicas de Mapa:
- `map_to_html_table`: converte um mapa (estrutura de dados de par chave-valor) em uma tabela HTML
- `map_to_html_dl`: converte um mapa (estrutura de dados de par chave-valor) em uma lista de definição HTML
- `raster_attributes`: cria um mapa com os nomes dos campos como chaves e os valores da tabela de atributos raster como valores da entrada da tabela de atributos que corresponde ao valor raster fornecido
- um novo escopo de expressão "Posição da Camada do Mapa" que define uma variável `@layer_cursor_point` com as coordenadas da camada (no SRC da camada) sob a posição do mouse

![image3](images/entries/7cc33f0191d7461c103eef9eb792495d4b298dd6.webp)

Este recurso foi financiado por NOAA OCS Hydrography

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Identificar ao mover o mouse, sem clique do mouse
Uma nova opção permite que o uso da ferramenta de identificação seja acionado ao mover o mouse, sem precisar clicar na tela.

Esta opção se comporta de forma quase idêntica à opção de identificação padrão, com a diferença de que o usuário não precisa clicar ou usar um atalho de teclado para acionar a ação de identificação. Isso permite que a ferramenta de identificação funcione de maneira semelhante ao utilitário de Dicas de Mapa, ao mesmo tempo em que fornece aos usuários os benefícios da ferramenta de identificação, como suporte a vários tipos de camadas e informações derivadas.

O acionador padrão é um temporizador de 300 milissegundos que executará a ação de identificação, implementado para evitar problemas de desempenho ao mover o mouse.

![image4](images/entries/36bfbae2b85c46b304ea84c05ce819fd69a66d38.gif)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Interfaçe de usuário
### Recurso: Funcionalidade baseada em restrições para tabelas de atributos
Estilização condicional baseada em restrições e novos filtros de feições para restrições violadas foram disponibilizados na tabela de atributos.

Esta funcionalidade fornece opções de filtragem para visualizar ou ocultar feições que possuem restrições violadas (rígidas ou flexíveis), e introduz um novo tipo de estilização condicional que funciona junto com os tipos de linha e campo pré-existentes para destacar feições que não atendem às restrições da camada.

![image5](images/entries/4ad89600c1e78bca863927f30581319b86afe6f1.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Campos adicionais no painel de informações e na barra de ferramentas do GPS
O painel de informações do GPS agora inclui o comprimento total atual do trajeto e a distância a partir do início do trajeto. Esses recursos também estão disponíveis como uma opção (desativada por padrão) que permite que sejam exibidos no rótulo de informações da barra de ferramentas do GPS.

O painel de informações do GPS também inclui a altitude elipsoidal nos valores de informação de GPS disponíveis.

Este recurso foi financiado por NIWA

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Experiência do usuário (UX) e refatoração do painel de informações do GPS
Uma reformulação substancial do painel de informações do GPS foi realizada para simplificar a operação do usuário com o GPS no QGIS e proporcionar uma experiência de GPS mais otimizada.

Anteriormente, **toda** a funcionalidade de GPS em nível de aplicação era exposta através de uma única interface de painel \"Informações\" do GPS, que incluía configurações de conexão GPS, digitalização a partir do GPS e a exibição real das informações do GPS. Esta interface tornou-se sobrecarregada e difícil de usar

A funcionalidade de GPS foi agora dividida em partes distintas:
1. As configurações de GPS em nível de aplicação e raramente alteradas estão presentes na aba GPS do menu Opções dentro das Configurações do QGIS.
2. Uma nova \"Barra de ferramentas GPS\" flutuante foi adicionada, contendo as operações relacionadas ao GPS mais comumente usadas.
3. A ação final na barra de ferramentas GPS abre um pop-up de \"Configurações de GPS\", que contém várias configurações que devem ser modificadas no meio da sessão e que devem ser mais acessíveis.
4. O elemento de informações do GPS foi przeprojetado para mostrar apenas **informações** do GPS. Especificamente, apenas as abas \"informação\" e \"sinal\" permanecem. O elemento de informações do GPS ainda contém um atalho para a ação de conectar/desconectar, e também um botão de configurações que expõe o mesmo menu de configurações de GPS usado na barra de ferramentas de GPS.

A classe do elemento de informações do GPS agora é APENAS responsável por mostrar as informações do GPS no painel, e novas classes dedicadas foram criadas para lidar com a digitalização a partir do GPS, a nova barra de ferramentas de GPS e as configurações de GPS correspondentes.

![image6](images/entries/206ae34a728a37cae967f60887b5a7f2bbd94c0f.webp)

Este recurso foi financiado por NIWA

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Simbologia
### Recurso: Opções de exportação de SLD melhoradas
Uma nova extensão da API de exportação do Descritor de Camada Estilizada (SLD) foi desenvolvida, existindo em paralelo com as opções existentes de exportação de SLD, mas fornecendo funcionalidade adicional para o controle granular das exportações de SLD.

Este desenvolvimento inclui a exportação de estilos complexos de camada de polígono como símbolos gráficos externos que são armazenados junto com o SLD exportado.

![image7](images/entries/cce332a4adc8cc7a24ead53acd8924431f1085f2.webp)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Renderização
### Recurso: Sombreamento de terreno de mapa global
Os usuários agora podem aplicar um efeito global de sombreamento de terreno ao mapa, que é baseado na elevação de *todas* as camadas ativas que suportam elevação, incluindo:
- Camadas raster (se \"Representar superfície de elevação\" estiver marcado nas propriedades da camada)
- Camadas de malha
- Camadas de nuvem de pontos.

O valor de elevação em qualquer posição específica para todas as camadas relevantes é combinado, e a elevação considerada é escolhida dependendo de um dos dois métodos definidos pelo usuário:
- A maior elevação é considerada
- A elevação na camada mais superior da árvore de camadas é considerada

A implementação dos métodos de sombreamento atualmente é a Iluminação Eye Dome (Eye Dome Lighting) e o efeito de sombreamento de relevo (hill-shade).

As configurações de sombreamento de elevação são expostas na interface do usuário nos seguintes controles:
- Nas propriedades do projeto, na mesma aba das configurações de elevação do projeto
- No painel de estilização de camadas, uma nova aba foi criada para definir as configurações globais de sombreamento do terreno

![image8](images/entries/e75c69fb42f1916ceaf4b30f589154dc47881c6f.webp)

Este recurso foi financiado pelos [Esforços de Financiamento Coletivo da Comunidade QGIS](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Este recurso foi desenvolvido por [Vincent Cloarec](https://github.com/vcloarec)
### Recurso: Adicionar suporte a sobrescrito e subscrito para o renderizador de texto
Itens de texto no QGIS agora suportam sobrescrito e subscrito.

Isso permite:
- Componentes `<sup>sobrescrito</sup>` / `<sub>subscrito</sub>` no texto, onde o texto será alinhado verticalmente como sobrescrito ou subscrito e dimensionado automaticamente para 2/3 do tamanho da fonte pai. Os usuários também podem definir um tamanho de fonte fixo para o sobrescrito/subscrito incluindo as regras CSS relevantes em seu HTML, p.ex. `<sup style="font-size:33pt">super</sup>`
- Regras de formatação CSS `vertical-align: super` ou `vertical-align: sub` em qualquer outro elemento HTML

![image9](images/entries/24e510e32b919b373d09e5fe8536cfc0dfd0d66e.webp)

Este recurso foi financiado pela OSGEO UK

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Feições 3D
### Recurso: Limitar extensão 2D da cena 3D
A extensão renderizada de uma cena 3D agora pode ser restrita a feições que interceptam uma extensão 2D especificada pelo usuário.

A maneira como as feições renderizadas são limitadas depende do tipo de camada de dados de origem:
- Plano, MDE e Terreno Online são *recortados* na extensão especificada
- Camadas de nuvem de pontos *carregam apenas pontos dentro* da extensão especificada
- Camadas vetoriais *carregam apenas feições que interceptam* a extensão especificada

A filtragem de feições baseada em extensão em camadas de malha ainda está atualmente em desenvolvimento.

![image10](images/entries/a8135c9cfcaa91fdc540512f36cf276a2cdb4f02.webp)

Este recurso foi financiado pelos [Esforços de Financiamento Coletivo da Comunidade QGIS](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Controle de câmera aprimorado
Há algumas melhorias que melhoram a experiência do usuário:
- O intervalo de elevação é levado em consideração quando "Zoom total" é usado (os usuários não devem mais acabar "atrás" de sua cena)
- Mover a câmera verticalmente usando Ctrl + Shift + Botão esquerdo do mouse
- Permitir zoom com a roda do mouse enquanto move o mouse
- Continuar o zoom com o botão direito do mouse quando o ponteiro sai da janela de visualização

Este recurso foi financiado pelos [Esforços de Financiamento Coletivo da Comunidade QGIS](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Layouts de Impressão
### Recurso: Gerenciador de atalhos em layouts de impressão
O gerenciador de atalhos, acessível a partir do menu de configurações da interface principal do QGIS, permite que os usuários configurem e substituam atalhos de teclado existentes e suporta métodos definidos pelo usuário para executar Ações do QGIS.

Um diálogo de configuração do gerenciador de teclado semelhante foi adicionado à interface do Layout de Impressão para maior produtividade.

![image11](images/entries/ce065abd5dfe0a678e461a12e0efef92c5acaae3.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Usar renderizador de texto em legendas de layout
Esta alteração permite o uso dos recursos completos do renderizador de texto para títulos de legenda, subtítulos e texto de itens.

Permite a configuração de desfoques, sombras, controle de espaçamento de fontes e outras opções disponíveis (incluindo formatação HTML mista) que têm o uso permitido em formatos de texto.

Este recurso foi financiado por NIBIO

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Expressões
### Feição: Adicionar função feature_id()
Uma nova função de expressão `feature_id($feature)` agora permite recuperar o ID de feição de um objeto de feição.

A função aceita um argumento que deve ser um objeto de feição. Consequentemente, esta função pode ser usada com os resultados de qualquer outra função que retorne objetos de feição, como \"get_feature\", \"overlay\_\*\", etc.

![image12](images/entries/6536913b10d68dded9a54bc58ba003b821b100f6.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Novas funções is_feature_valid() e is_attribute_valid()
Novas funções `is_feature_valid()` e `is_attribute_valid()` são fornecidas nas expressões do QGIS. Ambas as funções validam uma feição ou atributo, com base nas restrições associadas aos campos para uma dada camada vetorial. Isso permite que os usuários aproveitem o utilitário de seleção por expressão para localizar feições que possuem restrições não atendidas. Além disso, os usuários agora podem usar o renderizador baseado em regras para fornecer feedback visual por meio da simbologia, indicando o estado de validade da restrição das feições renderizadas.

![image13](images/entries/f6a73012edcc84033d40e91bc6216365fd4f5ae6.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Adicionar funções de expressão x_at, y_at, z_at, m_at
As \$funções disponíveis são consideradas obsoletas (\$x_at`e`\$y_at\`), e em vez de operarem na geometria da feição atual, as funções agora aceitam uma geometria de feição como argumentos.

As alterações para essas expressões incluem a criação de funções similares para outras medidas de geometria. Essas novas funções incluem:
- x_at(geometry, i)
- y_at(geometry, i)
- z_at(geometry, i)
- m_at(geometry, i)

Este recurso foi financiado por [Métropole Européenne de Lille](https://www.lillemetropole.fr/)

Este recurso foi desenvolvido por [Antoine Facchini](https://github.com/Koyaani)
## Gestão de dados
### Recurso: Edição de campo de data e hora: segregação do formato de exibição e do formato do valor do campo
Os esforços para melhorar o gerenciamento de informações de campos de data e hora incluem a definição explícita de formatação de localização para a *exibição* de campos de data e hora, garantindo que a edição, captura e armazenamento dos valores dos campos estejam em conformidade com os padrões internacionais de formatação de tempo.

Este recurso foi financiado por [3liz](https://3liz.com)

Este recurso foi desenvolvido por [rldhont](https://github.com/rldhont)
### Recurso: Adicionar opção para registrar diretamente pontos e trajetos de GPS em um banco de dados GeoPackage ou SpatiaLite
Quando ativado nas configurações da barra de ferramentas do GPS, a ação \"Registrar no Geopackage/Spatialite\" solicitará que o usuário selecione um arquivo GPKG ou SpatiaLite existente ou insira um novo nome de arquivo. As tabelas \"gps_points\" e \"gps_tracks\" serão criadas no arquivo com uma estrutura predefinida.

Quando o GPS for desconectado (ou o QGIS for fechado), todo o trajeto de GPS gravado será adicionado à tabela gps_tracks, juntamente com algumas informações calculadas, como comprimento do trajeto e horários de início e término)

Quando o GPS for desconectado (ou o QGIS for fechado), todo o trajeto de GPS gravado será adicionado à tabela gps_tracks, juntamente com algumas informações calculadas, como o comprimento do trajeto e os horários de início e término)

Este recurso foi financiado por NIWA

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar uma opção explícita \"Deslocamento do UTC\" para armazenar carimbos de data/hora de feições de GPS
Esta opção permite que os usuários insiram manualmente um deslocamento desejado a partir do UTC para armazenar carimbos de data/hora de GPS. Isso proporciona total flexibilidade para usuários que precisam contabilizar deslocamentos de horário de verão ou outros problemas complexos de fuso horário.

Este recurso foi financiado por NIWA

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suporte a Tabelas de Atributos Raster (RAT)
O QGIS agora inclui amplo suporte para Tabelas de Atributos Raster (RATs).

Estas atualizações fornecem uma nova interface de RAT dentro da API do QGIS, e o suporte é fornecido para RATs gerenciadas por provedores de dados raster (GDAL), bem como para arquivos de tabela de atributos de valor (VAT) genéricos, desde que sejam armazenados em um arquivo DBF auxiliar associado.

Boa parte da funcionalidade do [Python RAT Plugin](https://github.com/noaa-ocs-hydrography/qgis-raster-attribute-table-plugin) foi portada para o QGIS para fornecer suporte nativo a RATs, e um novo conjunto de operações de GUI oferece aos usuários as seguintes funcionalidades avançadas:
- **Estilização raster automática**: Se uma RAT estiver disponível ao adicionar um raster ao projeto e incluir informações de estilo, o QGIS aplicará os estilos relevantes à camada raster por padrão. O carregamento automático funciona tanto para RATs embutidas quanto para arquivos VAT.DBF auxiliares com o mesmo nome base do raster.
- **Identificação por RAT**: Os valores da linha RAT correspondentes ao valor de pixel relevante são mostrados na ferramenta de mapa Identificar
- **Propriedades da RAT**: Uma nova aba \"Tabela de Atributos\" está disponível na janela de propriedades das camadas raster
- **Edição de RAT**: As RATs oferecem recursos básicos de edição
- **Criação de RAT a partir da classificação atual**: As RATs podem ser criadas a partir de estilos paletizados ou de banda única de pseudocolor existentes
- Uma galeria dessas funcionalidades em ação está [disponível no GitHub](https://github.com/qgis/QGIS/pull/50687)

Uma galeria dessas funcionalidades em ação está [disponível no GitHub](https://github.com/qgis/QGIS/pull/50687)

![image14](images/entries/4406611cee132d2bfae92d9ba01681464f333928.gif)

Este recurso foi financiado por NOAA OCS Hydrography

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Metadados e Metapesquisa
### Recurso: Adicionar datas-chave aos metadados da camada e do projeto
Os seguintes campos foram adicionados ao padrão de metadados de camada/projeto do QGIS:
- Data de criação
- Data de publicação
- Data de revisão
- Data de substituição

Nas versões anteriores, os metadados da camada não tinham campos de data, enquanto os metadados do projeto incluíam apenas o campo de data de criação

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Formulários e Widgets
### Recurso: Suporte a anexos de atributos multimídia audiovisual
A nova funcionalidade introduz suporte multimídia para o elemento de recursos externos, permitindo que os usuários reproduzam arquivos de mídia de áudio e vídeo no visualizador de anexos.

Esta alteração inclui opções de configuração adicionais para recursos externos, com dois novos itens na caixa de combinação do tipo de visualizador integrado. O tipo de vídeo levará em consideração a altura definida pelo usuário. Se for deixada em automático, o elemento de vídeo aumentará para preencher o espaço disponível.

Esta funcionalidade inclui o desenvolvimento do objeto `QgsMediaWidget` na API do QGIS para suporte multimídia estendido.

![image15](images/entries/75fcba5750d9ce4bb1b7ad41089dd39fd11ae827.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Estado editável definido por dados para elementos de formulário
O status da caixa de seleção \"Editável\" agora pode ser controlado por meio de uma expressão. A expressão suporta o contexto \"form\", o que significa que ela pode usar `current_value( '<field_name>' )` para alterar dinamicamente o status editável de acordo com as alterações em outros campos do formulário.

![image16](images/entries/ce2bc7938c4c5f28d3f0d872e9045c856ef79ef1.gif)

Este recurso foi financiado por [Kanton Solothurn](https://geo.so.ch/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Elemento espaçador para formulários de atributos de arrastar e soltar
Um novo elemento espaçador é fornecido, com a opção de desenhar uma linha horizontal, oferecendo aos usuários um maior grau de controle sobre como os formulários são renderizados para os usuários finais e estendendo a funcionalidade para uma UX aprimorada com quebras temáticas e alinhamento aprimorado.

O elemento é renderizado como um espaço em branco no formulário, o que cria uma separação manual entre outros objetos de formulário.

Quando a opção \"Desenhar linha\" estiver definida na configuração, ela preencherá o espaço vazio com uma linha de maneira semelhante à régua horizontal, ou à tag `<hr>` em html.

![image17](images/entries/72c262227fb339abd30833edc712ead25d943044.webp)

Este recurso foi financiado por [Kanton Solothurn](https://geo.so.ch/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Elementos de texto dinâmicos com suporte a current_value
Os elementos de texto agora oferecem suporte à configuração dinâmica com base nos valores dos campos presentes no contexto atual do formulário, fornecendo uma função `current_value()` que pode ser avaliada dentro de um objeto `QLabel`.

Usar a expressão `current_value( '<field_name>' )` avaliará e atualizará o formulário quando o valor do campo do formulário for alterado.

![image18](images/entries/6de3cc5d5a6d002fd014717e57f251ec9b0147d9.gif)

Este recurso foi financiado por [Kanton Solothurn](https://geo.so.ch/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Elementos HTML dinâmicos com suporte a current_value
Os elementos HTML agora oferecem suporte à configuração dinâmica com base nos valores dos campos presentes no contexto atual do formulário, fornecendo uma função `current_value`.

Usar a expressão `current_value( '<field_name>' )` avaliará e atualizará o formulário quando o valor do campo do formulário for alterado.

![image19](images/entries/f04157ac77cf00862595f8b75707c8126e121ce4.gif)

Este recurso foi financiado por [Kanton Solothurn](https://geo.so.ch/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Seleções múltiplas com filtragem no elemento de relação de valores
O elemento Relação de Valores ignorava anteriormente a opção \"Usar completador\" quando \"Permitir seleções múltiplas\" estava habilitada. Agora essas duas opções funcionam juntas e há uma caixa de pesquisa presente na parte superior da tabela, permitindo a filtragem de valores. Quando a opção \"Usar completador\" não está habilitada, a caixa de pesquisa não é exibida como antes.

![image20](images/entries/3ec355e558ca705d17be8f21c79c613d1022630a.gif)

Este recurso foi financiado pelo [QGIS Norway](http://www.qgis.no/)

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Camada legenda
### Recurso: Novas melhorias na ordenação de camadas
Novas opções para métodos configuráveis de inserção na árvore de camadas, e a ordenação automatizada de camadas adicionadas através de funções de arrastar e soltar, estão agora disponíveis no QGIS.

O comportamento anterior era o QGIS sempre carregar novas camadas acima da camada ativa atual.

Novas opções foram fornecidas para permitir maior controle sobre como novas camadas são adicionadas aos projetos:
- (Sempre) No topo da árvore de camadas
- Índice/posição ideal dentro do grupo da camada atualmente ativa

O índice ideal tentará ordenar inteligentemente as camadas por tipo (p.ex. pontos no topo de áreas, etc.) e fornecerá uma experiência significativamente aprimorada para novos usuários.

Além disso, as camadas adicionadas por arrastar e soltar serão adicionadas à árvore de índices de camadas no local do cursor quando soltas, para garantir que a camada seja renderizada de maneira previsível e intuitiva.

![image21](images/entries/a2f44bdf5df6e8b33dc71c975cbb9c01cfa4845c.webp)

Este recurso foi financiado pelo [Financiado pelo grupo de usuários do QGIS na Suíça](https://www.qgis.ch/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Processamento
### Recurso: Opções adicionais para exportações de Mosaicos XYZ ao usar a saída HTML do Leaflet
Três novos parâmetros avançados opcionais foram expostos para o algoritmo de geração de Mosaicos XYZ:
- Título da saída HTML do Leaflet
- Atribuição da saída HTML do Leaflet
- Incluir o mapa base OpenStreetMap na saída HTML do Leaflet

![image22](images/entries/a96f4972c9664c8887220b0a218103c053050e71.webp)

Este recurso foi desenvolvido por [Björn Hinkeldey](https://github.com/pathmapper)
### Recurso: Suporte a valores de parâmetros definidos por dados ao usar a ferramenta qgis_process
Embora muitos algoritmos de processamento suportassem valores de parâmetros definidos por dados, estes não podiam ser especificados ao usar a ferramenta qgis_process (ou ao representar configurações de algoritmo como comandos JSON e qgis_process), introduzindo limitações para a utilização do QGIS em operações de processamento via linha de comando.

Uma nova sintaxe agora é fornecida para permitir a especificação de valores de parâmetros definidos por dados ao executar operações do qgis_process, e a cópia das configurações de algoritmo do QGIS agora tratará corretamente os valores definidos por dados.

Os argumentos de linha de comando são especificados com o prefixo `expression:` dentro de uma string encapsulada, enquanto a definição JSON é implementada usando um objeto de expressão com uma definição de tipo `data_defined`. Note que caracteres especiais dentro da expressão precisarão usar os caracteres de escape apropriados relevantes para o contexto em que são usados.

Considerando a expressão `@variable*"field_name"*to_int('2')/100` para os exemplos seguintes, a sintaxe da linha de comando seria:

    --PARAMETER='expression:@variable*"field_name"*to_int('\''2'\'')/100'
    
Enquanto a representação JSON seria:

    "inputs": {
      "PARAMETER": {
        "expression": "@variable*\"field_name\"*to_int('2')/100",
        "type": "data_defined"
      },
      "OUTPUT": "TEMPORARY_OUTPUT"
    }
    
Este recurso foi financiado pelo Instituto de Pesquisa para a Natureza e Floresta, Governo Flamengo

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Feição: Nova função \"load_layer\"
Uma nova função de expressão `load_layer` foi disponibilizada (exclusivamente para expressões de Processamento por enquanto), o que permite o carregamento de uma camada de mapa usando uma string de origem e o nome do provedor.

Ela foi projetada para permitir o uso de funções de expressão que fazem referência direta a camadas de mapa (como as funções agregadas) com um caminho de camada codificado no código (hardcoded).

Isso permite que o uso dessas funções seja feito fora de um projeto (como através da ferramenta qgis_process) e execute operações como a utilização de funções agregadas complexas no algoritmo refatorar campos através do utilitário qgis_process sem criar um projeto temporário para manipulação de dados.

Este recurso foi financiado pelo Instituto de Pesquisa para a Natureza e Floresta, Governo Flamengo

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Adicionar interface de usuário para definição de extensão na Calculadora Raster GDAL
A Calculadora Raster GDAL agora inclui uma interface para definição de extensão especificada pelo usuário, para que os usuários não precisem mais especificar o critério `--extent` nas opções avançadas.

Este recurso foi desenvolvido por [Nicolas Godet](https://github.com/nicogodet)
## Opções de aplicativo e projeto
### Recurso: Adicionar opção para armazenar componente de GPS selecionado nos valores M da geometria
Esta nova configuração, disponível no painel de configurações de GPS, permite que os usuários optem por criar geometrias com valores M a partir das ferramentas de registro de GPS embutidas. Isso se aplica tanto a feições digitalizadas a partir de rastreios de GPS quanto à nova funcionalidade \"Registrar no GeoPackage/SpatiaLite\".

As opções incluem o armazenamento de carimbos de data/hora (como milissegundos desde a época), velocidade no solo, altitudes, azimutes e componentes de precisão como valores m.

Este recurso foi financiado por NIWA

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Tornar a camada de destino do rastreio de GPS uma escolha explícita do usuário, lembrando no projeto
Em versões anteriores, a camada de destino para feições digitalizadas por GPS recém-criadas sempre seguia a seleção de camada atual. Isso tornava muito complicado projetar projetos em torno da digitalização por GPS, pois sempre que um usuário começava a interagir com o projeto, as feições de GPS capturadas eram colocadas de forma imprevisível nas camadas disponíveis.

A camada de destino de feição de GPS agora é uma escolha explícita feita pelo usuário. Um usuário pode definir esta camada e, em seguida, prosseguir e interagir com o resto das camadas de seu projeto com a garantia de que sempre que acionar as ações para criar feições de GPS, essas feições serão colocadas na camada correta. A camada de destino é armazenada no projeto atual, portanto, reabrir um projeto anterior restaurará automaticamente a camada de destino de GPS (tornando mais fácil também para a equipe ou scripts criar projetos de digitalização de GPS com antecedência para outros usuários e ter certeza de que estes funcionarão corretamente em campo).

Melhorias adicionais incluem:
- A camada de destino de GPS agora é tornada automaticamente editável quando uma feição é criada, e o usuário é notificado adequadamente. Isso segue a abordagem que usamos para as ferramentas de rotulagem interativa e evita a frustração do usuário onde as feições anteriormente não eram salvas sem qualquer orientação sobre o motivo.
- As ações da barra de ferramentas de GPS agora seguem de forma mais inteligente o estado do projeto, do GPS e do rastreio de GPS atual, para que as ações só sejam habilitadas quando fizerem sentido
- Melhorias na interface e dicas de ferramentas melhores

![image23](images/entries/9563911d7eeb4412cd32f237969579aa1ed6aa90.gif)

Este recurso foi financiado por NIWA

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Gráficos de Perfil
### Recurso: Novo item de tela de perfil de elevação para o QGIS Quick
Um novo item de tela de perfil de elevação está disponível para o [QGIS Quick](https://api.qgis.org/api/qgsquick.html), permitindo que as ferramentas de perfil de elevação sejam usadas em outros aplicativos QGIS multiplataforma e móveis.

![image24](images/entries/f870a9112a3577742c6f8c6a98b142b23145d525.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Gráficos de perfil de elevação em leiautes de impressão
Agora é possível incluir gráficos de perfil em leiautes de impressão! Há um novo botão \"Adicionar Perfil de Elevação\" na barra de ferramentas que inicialmente criará um gráfico vazio. Um gráfico pode ser inicializado clicando no botão \"Copiar do Perfil\" nas propriedades do item de perfil de elevação - isso usará o perfil de elevação ativo da janela principal do QGIS.

O perfil de elevação possui amplas opções de configuração - você pode especificar:
- quais camadas incluir
- tolerância da curva de perfil
- intervalos do gráfico (distância/elevação mínima e máxima)
- bordas e cores da área do gráfico
- propriedades dos eixos de distância e elevação - intervalos de rótulos, aparência das linhas de grade, fontes e muito mais

![image25](images/entries/ca6f01c1c76d7cff23ff8d27492734c74b8c3973.webp)

Este recurso foi financiado pelos [Esforços de Financiamento Coletivo da Comunidade QGIS](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Navegador
### Recurso: Adicionar recursos de edição e criação de relacionamentos de conjuntos de dados no navegador
Esta funcionalidade permite a criação de novas definições de relacionamento embutidas em arquivos de banco de dados para ESRI FileGeodatabases, GeoPackage e bancos de dados sqlite.

A exclusão e modificação de relacionamentos existentes também são suportadas, no entanto, a funcionalidade disponível pode depender das restrições do formato real do banco de dados.

![image26](images/entries/2e902df01faff7f71bdfe3854c5b1a38e013e8d8.gif)

Este recurso foi financiado por Provincie Zuid-Holland

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Provedores de dados
### Recurso: Remoção do provedor GeoNode nativo
O provedor GeoNode nativo foi removido do QGIS e agora está disponível como um [complemento](https://geonode.org/QGISGeoNodePlugin/).

Esta alteração se deve à extensão das APIs de complementos para suportar as funcionalidades necessárias, como o gerenciador de fonte de dados, e foi executada em alinhamento com a [QEP 262](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/262).

Este recurso foi desenvolvido por [Giovanni Allegri](https://github.com/giohappy)
### Recurso: No gerenciador de fonte de dados, permitir que os usuários adicionem diretamente uma camada de mosaico XYZ sem precisar criar uma conexão primeiro
Os usuários agora podem adicionar diretamente uma camada de mosaico XYZ no gerenciador de fonte de dados, sem precisar primeiro criar uma nova conexão.

Isso permite que os usuários adicionem facilmente camadas XYZ ad-hoc ao seu mapa sem poluir suas listas de conexões salvas.

![image27](images/entries/1e5a07f058db3b16265d94f6e535ac7c79664bcd.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Log de SQL para provedor OGR
Como a GDAL agora suporta retornos de chamada de log de consultas para camadas baseadas em SQLite, o QGIS aproveita essa funcionalidade para permitir o registro de consultas nas ferramentas de depuração do QGIS.

Isso está disponível para fontes de dados SQLite baseadas em OGR (SpatiaLite/GPKG).

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Suporte a armazenamento em nuvem S3
O armazenamento em nuvem compatível com S3, como AWS S3 e MinIO, agora é suportado como um método para acessar e armazenar arquivos externos, disponibilizado pelo uso da interface de usuário de armazenamento em nuvem para armazenamento em nuvem de anexos.

Um novo método de autenticação do QGIS chamado \"AWS S3\" foi fornecido para suportar a conexão a serviços usando o protocolo S3.

Este recurso foi financiado por Métropole Grand Lyon\*\*

Este recurso foi desenvolvido por [Jacky Volpes](https://github.com/Djedouas)
### Recurso: Camadas WMTS com reconhecimento de resolução e ampliação automática
O QGIS agora permite que as camadas WMTS levem em consideração a resolução da tela do dispositivo, ou pontos por polegada (DPI), e ampliem a resolução dos mosaicos em telas de alto DPI.

Uma nova caixa de combinação foi adicionada no novo diálogo de servidores WMS e WMTS para configuração da proporção de pixels dos mosaicos WMTS. Isso permite que o QGIS gerencie automaticamente a ampliação e redução dos mosaicos recuperados do serviço com base no DPI renderizado.

Observe que habilitar a transformação suave de pixmaps é recomendado quando a ampliação automática está ativa

![image28](images/entries/a921de87af46b4774b94bd632e704527f840ea55.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Remover o provedor SAGA sem manutenção das instalações do QGIS
Este provedor não tem sido mantido e não funciona com versões mais recentes do SAGA. Os usuários são encorajados a usar o complemento de terceiros \"Processing Saga NextGen\" em vez disso.

Após muitos e muitos anos de discussão, é hora do provedor embutido ir embora!

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Melhorar o suporte a camadas com tipo de geometria desconhecido para o provedor WFS
O provedor WFS do QGIS foi aprimorado para verificar na resposta à requisição GetCapabilities (se estiver usando WFS 2.0) se as funções de filtro estendido `IsPoint`, `IsCurve`, `IsSurface` estão presentes.

Quando tal camada é adicionada ao projeto, uma caixa de diálogo \"Select Items to Add\" é exibida.

Este recurso foi financiado pelo [grupo de usuários QGIS-DE](https://qgis.de)

![image32](images/entries/2068734219e240ca90b22435ca1381f3c8e4b9ef.webp)

Este recurso foi financiado pelo [grupo de usuários QGIS-DE](https://qgis.de)

Este recurso foi desenvolvido por [Even Rouault](https://github.com/rouault)
## QGIS Server
### Recurso: variável de ambiente QGIS_APPLICATION_FULL_NAME
Esta alteração define o método `QgsApplication::applicationFullName()` para uso com o `application_name` do PostgreSQL e o registro de logs do QGIS Server.

Para o QGIS Server, o `QGIS_SERVER_APPLICATION_NAME` pode ser especificado em vez disso e terá precedência sobre a configuração `QGIS_APPLICATION_FULL_NAME`.

O valor também pode ser especificado na variável `/qgis/application_full_name` no arquivo de configuração do QGIS Server.

Por padrão, este valor será definido pelo valor de `QgsApplication::applicationName()+' '+QgsApplication::platform()`.

Este recurso foi financiado por [3liz](https://3liz.com)

Este recurso foi desenvolvido por [rldhont](https://github.com/rldhont)
### Recurso: Suporte a GeoJSON para WFS DescribeFeatureType
O suporte a JSON foi adicionado como um formato de saída para requisições DescribeFeatureType no WFS do QGIS Server. Embora não seja uma estipulação explícita pelas especificações do WFS, esta funcionalidade permite respostas que correspondem a outros provedores de serviço WFS, como o GeoServer.

Este recurso foi financiado por [Kristianstads kommun](https://www.kristianstad.se/)

Este recurso foi desenvolvido por [David Marteau](https://github.com/dmarteau)
## Complementos
### Recurso: Ativação/desativação e filtragem de regras do verificador de topologia
O complemento do verificador de topologia foi aprimorado para fornecer funcionalidade para melhor gerenciamento de regras, bem como filtragem em grandes conjuntos de erros. Aprimoramentos adicionais alinham a experiência do usuário (UX) com lançamentos posteriores do QGIS e permitem melhorias de produtividade, como exclusões em massa e desativação de regras.

O diálogo de regras do verificador de topologia agora possui caixas de seleção associadas a regras individuais, que permitem habilitar/desabilitar regras ao executar verificações de validade *sem precisar removê-las*. Isso evita cenários embaixos dos quais os usuários não querem perder regras, mas estão interessados apenas em validar um subconjunto.

O painel do verificador de topologia também possui uma nova caixa de combinação abaixo da barra de ferramentas para permitir a filtragem rápida de erros, permitindo que os usuários foquem em um tipo específico de erro, embora continue exibindo todos os tipos de erro por padrão.

![image29](images/entries/52e54d9f31a12f024d3c452ecbc77fb3278c18e4.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Programabilidade
### Recurso: Melhorias no QgsExifTools
Nova funcionalidade foi adicionada à classe QgsExifTools, incluindo:
- As funções `readTag()` e `readTags()` agora suportam tags de metadados Xmp
- Uma nova função `tagImage()` pode ser usada para adicionar tags de metadados individuais a uma imagem fornecida, o que pode ser usado além da função pré-existente `geoTagImage()`

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Atualizações de autocompletar com colchetes inteligentes para editores de código
Versões anteriores do QGIS incluíam uma configuração `autoCloseBracket` para o console Python, que tinha várias limitações em seu comportamento, incluindo ser limitada ao uso dentro das interfaces do console Python e do editor de scripts.

Atualizações nas configurações de autocompletar estendem essa funcionalidade a outras interfaces de editor de código, como o editor de expressões, o editor de macros de projeto e o editor de scripts. O comportamento de `autoCloseBracket` também foi ajustado para imitar melhor o comportamento de IDEs modernos, e uma configuração `autoSurround` foi adicionada para envolver texto selecionado ao usar os seguintes conjuntos de caracteres:
- chaves/chaves curvadas: `{}`
- colchetes/colchetes quadrados: `[]`
- parênteses/colchetes redondos: `()`
- aspas duplas: `"`
- aspas simples: `'`
- crases: ``\`
- asterisco: `*`

Com exceção dos caracteres crase e asterisco, a funcionalidade `autoCloseBracket` está disponível ao encapsular novos dados sem uma seleção de texto ativa.

A configuração de autocompletar é habilitada por padrão para novas versões, mas uma nova interface de configurações é fornecida para controle granular pelos usuários.

![image30](images/entries/2ed531d2789b12d258d1503c8fb74e396f06e63d.webp)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Recurso: Adicionar ação \"alternar comentário\" ao console Python integrado
As ações de comentar e descomentar do editor Python incorporado foram substituídas por uma ação de alternar comentário, que agora também está disponível no editor de scripts de Processamento.

Isso alinha a experiência do usuário do editor com outros IDEs, como o VSCode, que permitem a capacidade de alternar comentários.

O atalho padrão para esta ação está definido como `Ctrl+:`

A ação de alternar comentário também está disponível nos **Editores de Macro de Projeto** e **Expressão**, no entanto, isso só está disponível usando o atalho `Ctrl+:` e não inclui o botão de ação na interface.

![image31](images/entries/fb255d60095471377459f1c6907df83e6f54bea4.gif)

Este recurso foi desenvolvido por [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Correções Importantes
### Função: Correção de bugs por Even Rouault
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| Tarefa: levar em conta GDT_Int8 | [#50907](https://github.com/qgis/QGIS/issues/50907) | [PR #51586](https://github.com/qgis/QGIS/pull/51586) | [PR #51602](https://github.com/qgis/QGIS/pull/51602) |
| Tarefa: levar em conta GDT_Int8 | [#50907](https://github.com/qgis/QGIS/issues/50907) | [PR #51587](https://github.com/qgis/QGIS/pull/51587) | N/A |
| MultiLineString do OpenFileGDB desaparece ao aplicar zoom | [#32534](https://github.com/qgis/QGIS/issues/32534) | [GDAL PR 7137](https://github.com/OSGeo/gdal/pull/7137) |  |
| DATETIME: Fuso horário incorreto para UTC na tabela de atributos | [#48393](https://github.com/qgis/QGIS/issues/48393) | [PR #51625](https://github.com/qgis/QGIS/pull/51625) | [PR #51645](https://github.com/qgis/QGIS/pull/51645) |
| distutils foi descontinuado, mas ainda é usado | [#51532](https://github.com/qgis/QGIS/issues/51532) | [PR #51630](https://github.com/qgis/QGIS/pull/51630) | [PR #51644](https://github.com/qgis/QGIS/pull/51644) |
| Importando dados para um GeoPackage baseado em arquivo criado pelo QGIS | [#51435](https://github.com/qgis/QGIS/issues/51435) | <https://github.com/nyalldawson/QGIS/pull/36> | N/A |
| Importando dados para um GeoPackage baseado em arquivo criado pelo QGIS | [#51435](https://github.com/qgis/QGIS/issues/51435) | [GDAL PR 7147](https://github.com/OSGeo/gdal/pull/7147) | [GDAL PR 7176](https://github.com/OSGeo/gdal/pull/7176) |
| URL de feições OGCAPI de coleção com ponto | [#51663](https://github.com/qgis/QGIS/issues/51663) | [PR #51671](https://github.com/qgis/QGIS/pull/51671) | [PR #51987](https://github.com/qgis/QGIS/pull/51987) |
| Importação CityGML não funciona com arquivos LoD2 | [#51647](https://github.com/qgis/QGIS/issues/51647) | [GDAL PR 7168](https://github.com/OSGeo/gdal/pull/7168) | N/A |
| Camadas corrompidas ao criar nova tabela em GPKG criado por terceiros | [#51721](https://github.com/qgis/QGIS/issues/51721) | [GDAL PR 7174](https://github.com/OSGeo/gdal/pull/7174) | N/A |
| \"Salvar edições de camada\" após \"Adicionar feição de polígono\" exclui polígonos adicionados quando os objetos não têm atributos | [#51247](https://github.com/qgis/QGIS/issues/51247) | [GDAL PR 7184](https://github.com/OSGeo/gdal/pull/7184) | [GDAL PR 7188](https://github.com/OSGeo/gdal/pull/7188) |
| gis transformando coordenadas incorretamente | [#51792](https://github.com/qgis/QGIS/issues/51792) | [proj PR 3621](https://github.com/OSGeo/PROJ/pull/3621) | N/A |
| Algumas versões do QGIS não conseguem analisar colunas de tipos de dados mistos em GeoJSON | [#51911](https://github.com/qgis/QGIS/issues/51911) | Nenhum: apenas investigação e tentativa preliminar de correção |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Even Rouault](https://www.spatialys.com/)
### Função: Correção de bugs por Alessandro Pasotti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| Adicionar linha não funciona com colunas de identidade do postgres que possuem muitos caracteres | [#51563](https://github.com/qgis/QGIS/issues/51563) | [PR #51641](https://github.com/qgis/QGIS/pull/51641) | [PR #52059](https://github.com/qgis/QGIS/pull/52059) |
| Se algumas camadas não forem identificáveis, o QGIS Server WMS \"GetFeatureInfo\" retorna LayerNotQueryable | [#51613](https://github.com/qgis/QGIS/issues/51613) | [PR #51646](https://github.com/qgis/QGIS/pull/51646) (apenas testes, não é possível reproduzir) | N/A |
| Pesquisa e diagnóstico sobre: Bug ou novo comportamento em valores de campos padrão no QGIS 3.28.X | [#51543](https://github.com/qgis/QGIS/issues/51543) | Solicitado feedback ao desenvolvedor original da \"feição\" |  |
| \[provedor ogr\] Salvar edição grande de CSV é muito lento quando todo o arquivo precisa ser atualizado (como adicionar um novo campo) | [#51668](https://github.com/qgis/QGIS/issues/51668) | [PR #51686](https://github.com/qgis/QGIS/pull/51686) | [PR #51700](https://github.com/qgis/QGIS/pull/51700) |
| Dados vetoriais - Simbologia graduada - Formato da legenda - Usar apenas o limite superior | [#51691](https://github.com/qgis/QGIS/issues/51691) | [PR #51692](https://github.com/qgis/QGIS/pull/51692) | [PR #51696](https://github.com/qgis/QGIS/pull/51696) |
| Comportamento estranho do intervalo QgsDoubleSpinbox na simbologia graduada com intervalo fixo | [#51687](https://github.com/qgis/QGIS/issues/51687) | [PR #51714](https://github.com/qgis/QGIS/pull/51714) | Não |
| As escalas predefinidas do projeto são cortadas no separador de milhares após reiniciar o projeto / reabrir propriedades | [#51735](https://github.com/qgis/QGIS/issues/51735) | [PR #51749](https://github.com/qgis/QGIS/pull/51749) | [PR #51766](https://github.com/qgis/QGIS/pull/51766) |
| wms getLegendGraphic chama o grupo e não a camada quando várias camadas de estilo são adicionadas a partir do navegador | [#51759](https://github.com/qgis/QGIS/issues/51759) | [PR #51765](https://github.com/qgis/QGIS/pull/51765) | Não |
| overlay_intersects\' não funciona com camada WFS | [#51492](https://github.com/qgis/QGIS/issues/51492) | [PR #51773](https://github.com/qgis/QGIS/pull/51773) | [PR #51793](https://github.com/qgis/QGIS/pull/51793) |
| edição múltipla na tabela de atributos não funciona corretamente na versão \>=3.22 | [#48077](https://github.com/qgis/QGIS/issues/48077) | [PR #51801](https://github.com/qgis/QGIS/pull/51801) | Arriscado? |
| A restrição de expressão Chave/Valor não é atualizada | [#51791](https://github.com/qgis/QGIS/issues/51791) | [PR #51804](https://github.com/qgis/QGIS/pull/51804) | [PR #51811](https://github.com/qgis/QGIS/pull/51811) |
| Campos de ponto flutuante criados no ArcGIS são convertidos para Real 12, 11 - A precisão é muito alta | [#51849](https://github.com/qgis/QGIS/issues/51849) | Não será corrigido |  |
| Fonte de dados CSV não convertida corretamente da versão 3.16 para 3.22 - projetos não podem mais ser usados | [#48587](https://github.com/qgis/QGIS/issues/48587) | [PR #51881](https://github.com/qgis/QGIS/pull/51881) | [PR #51950](https://github.com/qgis/QGIS/pull/51950) |
| As alterações na geometria são descartadas ao salvar a edição quando o filtro de camada está ativado (camada gpkg) | [#51934](https://github.com/qgis/QGIS/issues/51934) | Funciona para mim |  |
| Se o valor padrão de um elemento for definido como NULL, ele não funcionará, pois será substituído pelo padrão da coluna do banco de dados | [#51818](https://github.com/qgis/QGIS/issues/51818) | Não será corrigido (provavelmente: ainda em debate) |  |
| Não é possível usar a simbologia de valores únicos raster para rasters inteiros com um valor único de 1 | [#51822](https://github.com/qgis/QGIS/issues/51822) | [PR #51975](https://github.com/qgis/QGIS/pull/51975) | [PR #51979](https://github.com/qgis/QGIS/pull/51979) |
| Falha na criação do QgsPolygon no PyQGIS | [#51978](https://github.com/qgis/QGIS/issues/51978) | [PR #52004](https://github.com/qgis/QGIS/pull/52004) | A Fazer |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.qcooperative.net/)
### Função: Correção de bugs por Julien Cabieces
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| A simplificação de área descarta os valores Z e M | [#50742](https://github.com/qgis/QGIS/issues/50742) | [PR #51695](https://github.com/qgis/QGIS/pull/51695) | [PR #51742](https://github.com/qgis/QGIS/pull/51742) |
| O valor NULL é exibido como link html NULL no elemento de arquivo | [#50892](https://github.com/qgis/QGIS/issues/50892) | [PR #51770](https://github.com/qgis/QGIS/pull/51770) | [PR #51775](https://github.com/qgis/QGIS/pull/51775) |
| A tabela do Editor de Vértices exibe colunas incorretas no QGIS 3.28 | [#51433](https://github.com/qgis/QGIS/issues/51433) | [PR #51774](https://github.com/qgis/QGIS/pull/51774) | [PR #51986](https://github.com/qgis/QGIS/pull/51986) |
| A cópia de feições para a camada PostgreSQL não copia o valor de atributo de mesmo nome | [#51121](https://github.com/qgis/QGIS/issues/51121) | Não será corrigido |  |
| Interrupção ao alternar o estilo para deslocamento de ponto a partir do gerador de geometria | [#51070](https://github.com/qgis/QGIS/issues/51070) | [PR #51784](https://github.com/qgis/QGIS/pull/51784) | A Fazer |
| Correção: o parâmetro de confiança não é salvo nem lido | não reportado | [PR #51854](https://github.com/qgis/QGIS/pull/51854) | A Fazer |
| Decoração de Seta para o Norte: o seletor de arquivos para SVG personalizado não funciona corretamente | [#51850](https://github.com/qgis/QGIS/issues/51850) | [PR #51882](https://github.com/qgis/QGIS/pull/51882) | [PR #51949](https://github.com/qgis/QGIS/pull/51949) |
| O diálogo de filtro para camadas vetoriais em estado de edição ainda pode ser aberto através do ícone de filtro no menu de camadas | [#51816](https://github.com/qgis/QGIS/issues/51816) | [PR #51884](https://github.com/qgis/QGIS/pull/51884) | [PR #51990](https://github.com/qgis/QGIS/pull/51990) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces](https://oslandia.com/)
### Função: Correção de bugs por Sandro Santilli
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| CI falha ao tocar em src/test/qgistest.h | [#51917](https://github.com/qgis/QGIS/issues/51917) |  |  |
| TestQgsTileDownloadManager::testIdleThread está instável | [#48927](https://github.com/qgis/QGIS/issues/48927) | [PR #51916](https://github.com/qgis/QGIS/pull/51916) |  |
| Interrupção ao sair com `QgsCoordinateReferenceSystem` estático | [#51893](https://github.com/qgis/QGIS/issues/51893) | [PR #51891](https://github.com/qgis/QGIS/pull/51891) | [PR #51954](https://github.com/qgis/QGIS/pull/51954) |
| Permitir ignorar testes dependentes do backend PostgreSQL em tempo de execução | [Discussão no PR #51891](https://github.com/qgis/QGIS/pull/51891#discussion_r1109132667) | [PR #51910](https://github.com/qgis/QGIS/pull/51910) | N/A |
| Não descartar atributos de geometria que não possuem SRID | [#49380](https://github.com/qgis/QGIS/issues/49380#issuecomment-1282913470) | [PR #51885](https://github.com/qgis/QGIS/pull/51885) | [PR #51997](https://github.com/qgis/QGIS/pull/51997) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Sandro Santilli (strk)](https://strk.kbt.io/)
### Recurso: Correções de bugs por Jean Felder
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| wms getcapabilities causa interrupção em dados dimensionais se não houver valores | não relatado | [PR #51930](https://github.com/qgis/QGIS/pull/51930) | [PR #51933](https://github.com/qgis/QGIS/pull/51933) |
| \[3D\] Corrigir inversão Y-Z no ponto3dsymbolwidget | não relatado | [PR #51855](https://github.com/qgis/QGIS/pull/51855) | [PR #51938](https://github.com/qgis/QGIS/pull/51938) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Jean Felder](https://oslandia.com/)
### Recurso: Correções de bugs por Jacky Volpes
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| Ícone \"Salvar estilo\...\" ausente no Painel de Estilo de Camada | [#51515](https://github.com/qgis/QGIS/issues/51515) | [PR #52037](https://github.com/qgis/QGIS/pull/52037) | Arriscado? |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Jacky Volpes](https://oslandia.com/)
### Recurso: Correções de bugs por Stefanos Natsis
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| Arrastar e soltar nuvens de pontos do navegador adiciona a camada duas vezes | não relatado | [PR #51685](https://github.com/qgis/QGIS/pull/51685) |  |
| Abrir mais de 16 camadas vetoriais de uma vez causa interrupção | não relatado | [PR #51782](https://github.com/qgis/QGIS/pull/51782) |  |
| Interrupção ao tentar dividir linha por ponto | [#51501](https://github.com/qgis/QGIS/issues/51501) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| O QGIS 3.26 sofre interrupção ao executar \"dividir com linha\". | [#50948](https://github.com/qgis/QGIS/issues/50948) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| Não é possível dividir a geometria da linha no vértice se a geometria tiver dimensão Z | [#49403](https://github.com/qgis/QGIS/issues/49403) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| A implementação atual de colar estilo de várias camadas não funciona para o menu de comandos \"Layer / Paste Style\". | [#25214](https://github.com/qgis/QGIS/issues/25214) | [PR #51799](https://github.com/qgis/QGIS/pull/51799) |  |
| Copiar atributo / Copiar atributos da feição não retorna valor se o valor for uma URI | [#26899](https://github.com/qgis/QGIS/issues/26899) | [PR #51803](https://github.com/qgis/QGIS/pull/51803) |  |
| A ferramenta Dividir tenta dividir mesmo sem nenhum ponto digitalizado | não reportado | [PR #51831](https://github.com/qgis/QGIS/pull/51831) | [PR #51955](https://github.com/qgis/QGIS/pull/51955) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Stefanos Natsis](https://www.lutraconsulting.co.uk/)
### Função: Correção de bugs por Nyall Dawson
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| Corrigir o uso da camada de símbolo de linha interpolada para contornos de polígonos | Não relatados | [PR #52030](https://github.com/qgis/QGIS/pull/52030) | [PR #52032](https://github.com/qgis/QGIS/pull/52032) |
| \[processamento\] Não gerar exceções não capturadas ao tentar gerar comandos GDAL para camadas inválidas | [#51958](https://github.com/qgis/QGIS/issues/51958) | [PR #51994](https://github.com/qgis/QGIS/pull/51994) | [PR #52001](https://github.com/qgis/QGIS/pull/52001) |
| Não usar notação científica ao gerar o comando gdal_translate a partir do Georreferenciador | [#51813](https://github.com/qgis/QGIS/issues/51813) | [PR #51993](https://github.com/qgis/QGIS/pull/51993) | [PR #52071](https://github.com/qgis/QGIS/pull/52071) |
| Aplicar imediatamente as alterações de precisão e sufixo de etiquetas do gradiente de cores quando a aplicação automática estiver marcada | Não relatados | [PR #51989](https://github.com/qgis/QGIS/pull/51989) | Não apropriado |
| [processing] Corrigir exceção ao definir arquivos de saída no processamento em lote após remover linhas | [#51664](https://github.com/qgis/QGIS/issues/51664) | [PR #51988](https://github.com/qgis/QGIS/pull/51988) | [PR #51998](https://github.com/qgis/QGIS/pull/51998) |
| [processing] Tratar adequadamente algoritmos sem provedor definido | [#51971](https://github.com/qgis/QGIS/issues/51971) | [PR #51985](https://github.com/qgis/QGIS/pull/51985) | [PR #51999](https://github.com/qgis/QGIS/pull/51999) |
| Valores z NaN não devem ser recortados de geometrias renderizadas | [#51796](https://github.com/qgis/QGIS/issues/51796) | [PR #51984](https://github.com/qgis/QGIS/pull/51984) | [PR #51996](https://github.com/qgis/QGIS/pull/51996) |
| Não tentar baixar o COG inteiro localmente para determinar as opções de abertura | Não relatados | [PR #51982](https://github.com/qgis/QGIS/pull/51982) | Não apropriado |
| Corrigir a perda da primeira cor para camadas de símbolos de preenchimento de linha na GUI | [#51942](https://github.com/qgis/QGIS/issues/51942) | [PR #51952](https://github.com/qgis/QGIS/pull/51952) | [PR #51968](https://github.com/qgis/QGIS/pull/51968) |
| Corrigir iteração vetorial ineficiente quando nenhuma regra baseada em regras corresponder à escala do mapa atual | Não relatados | [PR #51904](https://github.com/qgis/QGIS/pull/51904) | Não apropriado |
| Corrigir lógica para acionar um redefinido completo de modelo na tabela de atributos após alterar atributos | Não relatados | [PR #51890](https://github.com/qgis/QGIS/pull/51890) | [PR #51892](https://github.com/qgis/QGIS/pull/51892) |
| Corrigir o posicionamento de rótulos de perímetro com a formatação HTML ativada | [#51829](https://github.com/qgis/QGIS/issues/51829) | [PR #51840](https://github.com/qgis/QGIS/pull/51840) | [PR #51868](https://github.com/qgis/QGIS/pull/51868) |
| Corrigir perda de dados em colunas de geometria secundária ao exibir no formulário de atributos | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51863](https://github.com/qgis/QGIS/pull/51863) | Não apropriado |
| Corrigir perda de dados quando camadas com colunas de geometria secundária são usadas em ferramentas de processamento | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51846](https://github.com/qgis/QGIS/pull/51846) | Não apropriado |
| Tratar corretamente a conversão de valores de geometria para campos de geometria | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51845](https://github.com/qgis/QGIS/pull/51845) | [PR #51859](https://github.com/qgis/QGIS/pull/51859) |
| Mostrar um ícone para campos de geometria | Não relatados | [PR #51844](https://github.com/qgis/QGIS/pull/51844) | Não apropriado |
| Corrigir campos de geometria exibidos incorretamente como tipos "intervalo" na lista de campos | Não relatados | [PR #51842](https://github.com/qgis/QGIS/pull/51842) | [PR #51860](https://github.com/qgis/QGIS/pull/51860) |
| Garantir que o SRC correto esteja disponível para QgsMapCanvas para conexões de sinal (slots) conectadas a extentsChanged quando o SRC da tela for alterado | [#51833](https://github.com/qgis/QGIS/issues/51833) | [PR #51841](https://github.com/qgis/QGIS/pull/51841) | [PR #51873](https://github.com/qgis/QGIS/pull/51873) |
| Corrigir o comportamento de array_remove_all ao remover valores nulos do array | [#51820](https://github.com/qgis/QGIS/issues/51820) | [PR #51838](https://github.com/qgis/QGIS/pull/51838) | [PR #51869](https://github.com/qgis/QGIS/pull/51869) |
| Usar uma abordagem melhor para atualizar consultas de camadas virtuais que não perca todas as propriedades da camada | [#51118](https://github.com/qgis/QGIS/issues/51118) | [PR #51780](https://github.com/qgis/QGIS/pull/51780) | [PR #51872](https://github.com/qgis/QGIS/pull/51872) |
| [layouts] Usar formatação de número melhor para rótulos de escala de mapa dinâmica | [#51764](https://github.com/qgis/QGIS/issues/51764) | [PR #51768](https://github.com/qgis/QGIS/pull/51768) | Não é possível |
| Permitir novamente que format_number omita separadores de grupo | Não relatados | [PR #51761](https://github.com/qgis/QGIS/pull/51761) | [PR #51763](https://github.com/qgis/QGIS/pull/51763) |
| Lembrar o estado recolhido da caixa de grupo do renderizador de camada vetorial | Não relatados | [PR #51719](https://github.com/qgis/QGIS/pull/51719) | Não apropriado |
| Ao desmarcar renderizar camadas como um grupo, garantir que as camadas filhas não tenham modos de mistura de recorte | [#51358](https://github.com/qgis/QGIS/issues/51358) | [PR #51707](https://github.com/qgis/QGIS/pull/51707) | Muito intrusivo |
| Corrigir georreferenciamento incorreto de imagens | [#51699](https://github.com/qgis/QGIS/issues/51699) | [PR #51705](https://github.com/qgis/QGIS/pull/51705) | [PR #51736](https://github.com/qgis/QGIS/pull/51736) |
| Corrigir interrupção ao exibir dicas de ferramentas para camadas inválidas | Não relatados | [PR #51703](https://github.com/qgis/QGIS/pull/51703) | [PR #51708](https://github.com/qgis/QGIS/pull/51708) |
| Corrigir dicas de mapa que não aparecem para camadas vetoriais onde a opção de dica de mapa HTML não é usada | Não relatados | [PR #51702](https://github.com/qgis/QGIS/pull/51702) | Não afetado |
| Corrigir a criação de GeoPDF com temas exportados contendo barras | [#51480](https://github.com/qgis/QGIS/issues/51480) | [PR #51633](https://github.com/qgis/QGIS/pull/51633) | [PR #51677](https://github.com/qgis/QGIS/pull/51677) |
| Evitar refazer o teste de clique de símbolo da legenda para edições de legenda que não afetam os símbolos de legenda visíveis em um mapa | [#51455](https://github.com/qgis/QGIS/issues/51455) | [PR #51681](https://github.com/qgis/QGIS/pull/51681) | [PR #51738](https://github.com/qgis/QGIS/pull/51738) |
| Otimizar o filtro de legenda por cálculos de mapa/expressão | [#51233](https://github.com/qgis/QGIS/issues/51233) | [PR #51675](https://github.com/qgis/QGIS/pull/51675) | Muito arriscado |
| [georreferenciador] Corrigir aviso sobre nome de arquivo de saída ausente que não é exibido em todas as circunstâncias | Não relatados | [PR #51673](https://github.com/qgis/QGIS/pull/51673) | [PR #51739](https://github.com/qgis/QGIS/pull/51739) |
| Garantir que o uso de variáveis @geometry/@feature acione a obtenção de geometria no cálculo de expressão | [#50791](https://github.com/qgis/QGIS/issues/50791) | [PR #51655](https://github.com/qgis/QGIS/pull/51655) | [PR #51678](https://github.com/qgis/QGIS/pull/51678) |
| Corrigir a geração de perfis de elevação raster para linhas exatamente horizontais/verticais | [#51196](https://github.com/qgis/QGIS/issues/51196) | [PR #51637](https://github.com/qgis/QGIS/pull/51637) | [PR #52072](https://github.com/qgis/QGIS/pull/52072) |
| Codificar valores de texto em porcentagem ao criar/atualizar campos em serviços de feições do ArcGIS | [#51509](https://github.com/qgis/QGIS/issues/51509) | [PR #51636](https://github.com/qgis/QGIS/pull/51636) | [PR #51654](https://github.com/qgis/QGIS/pull/51654) |
| Corrigir arrastar e soltar para GDB resultando em colunas deslocadas por um | [#51435](https://github.com/qgis/QGIS/issues/51435) | [PR #51634](https://github.com/qgis/QGIS/pull/51634) | [PR #51969](https://github.com/qgis/QGIS/pull/51969) |
| Expor opção para passos de tempo irregulares ao exportar animações de mapa | [#51546](https://github.com/qgis/QGIS/issues/51546) | [PR #51632](https://github.com/qgis/QGIS/pull/51632) | [PR #51638](https://github.com/qgis/QGIS/pull/51638) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Nyall Dawson](https://north-road.com/)
### Recurso: Correções de bugs por David Signer
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | commit de retroportagem (backport) para 3.28 (GitHub) |
| --- | --- | --- | --- |
| Símbolo de legenda WMS ausente para a simbologia "Metros na Escala" e SRC projetado | [#50366](https://github.com/qgis/QGIS/issues/50366) | [PR #52015](https://github.com/qgis/QGIS/pull/52015) |  |
| A visualização de formulário da tabela de atributos perde o índice quando uma camada dependente é alterada | [#43902](https://github.com/qgis/QGIS/issues/43902) | [PR #52046](https://github.com/qgis/QGIS/pull/52046) |  |
| A visualização de formulário da tabela de atributos perde o índice quando a seleção "amarela" é alterada | não relatado | [PR #52045](https://github.com/qgis/QGIS/pull/52045) |  |
| As feições no Editor de Relações não podem mais ser selecionadas | não relatado | [PR #51914](https://github.com/qgis/QGIS/pull/51914) | Não afetado |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [David Signer](https://opengis.ch/)

{{<content-end >}}
