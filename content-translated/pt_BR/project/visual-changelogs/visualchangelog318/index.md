---
HasBanner: false
draft: false
releaseDate: '2021-02-19'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.18
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.18{#changelog318 }
![image1](images/projects/606afcefcc3f5fd4ff00db9b4cb04b22485044db.png)

Data de lançamento: 2021-02-19

Dando continuidade aos lançamentos repletos de recursos do [QGIS 3.14](https://qgis.org/en/site/forusers/visualchangelog314/) e [QGIS 3.16](https://qgis.org/en/site/forusers/visualchangelog316/), o QGIS 3.18 introduz uma série de melhorias e novos recursos, juntamente com um recurso muito aguardado: suporte nativo a nuvem de pontos no QGIS! Graças aos esforços de [Lutra](https://www.lutraconsulting.co.uk/), [North Road](https://north-road.com/) e [Hobu](https://hobu.co/), o QGIS agora é capaz de importar e renderizar dados de nuvem de pontos em vários formatos, aproveitando a biblioteca de Código Aberto PDAL. Esta funcionalidade foi introduzida devido ao sucesso de uma [campanha de financiamento coletivo](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-qgis/) e não teria sido possível sem o apoio da comunidade e dos colaboradores do QGIS. Obrigado a todos os envolvidos na realização deste marco incrível!

Enquanto o QGIS Desktop 3.18 se despede do provedor de banco de dados DB2, ele introduz suporte para usuários do sistema de banco de dados SAP HANA.

O ecossistema QGIS também viu algumas mudanças empolgantes na forma do [QGIS HUB](https://plugins.qgis.org/), que é uma extensão do site de complementos que agora oferece suporte à distribuição de [estilos](https://plugins.qgis.org/styles/), [projetos](https://plugins.qgis.org/geopackages/) e até [modelos de processamento](https://plugins.qgis.org/models/) desenvolvidos pela comunidade.

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/Yeo6sXVpXvA" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Gostaríamos também de estender um grande agradecimento aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas que voluntariam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://www.qgis.org/) e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" >}}

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - na verdade, queremos encorajar pessoas a usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Interfaçe de usuário
### Recurso: Ocultar atributos derivados dos resultados da Identificação
Anteriormente, o utilitário *Identificar* do QGIS Desktop expunha um grande número de atributos derivados, como informações de geometria. Embora incrivelmente valiosos, para muitos casos de uso esta informação é prolixa. Os usuários agora terão a opção de alternar a exibição de atributos derivados para criar uma visualização mais concisa dos resultados da identificação.

![image2](images/entries/96178054-1aa78d80-0f2f-11eb-8d75-299bfd6aa73e.webp)

![image3](images/entries/c9eea14d2c01670795967bd1e42fcb8777330718.webp)

Este recurso foi desenvolvido por [Richard Duivenvoorde](https://api.github.com/users/rduivenvoorde)
### Recurso: Fechar todas as abas de uma só vez a partir da interface de logs de mensagem
O QgsMessageLogViewer agora inclui **\"Esvaziar aba e fechar outras\"** no menu de contexto do painel do visualizador de log, permitindo uma ação mais rápida para obter uma interface limpa durante a depuração.

![image4](images/entries/5adbd9ce0bfeb73ec308ed003603aacceab728d4.webp)

Este recurso foi desenvolvido por [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Recurso: API para elementos de fonte de camada
Uma API foi adicionada na GUI do provedor para permitir que um provedor crie um elemento personalizado, o qual expõe opções para personalizar e alterar a fonte da camada. Por exemplo, um provedor de camada baseado em arquivo pode expor um elemento para selecionar um novo caminho de arquivo, ou um provedor online pode expor elementos para alterar o host ou as informações de autenticação.

Duas implementações foram adicionadas para isso:
1. Um elemento seletor de arquivos para camadas baseadas em arquivos GDAL.
2. Um elemento para personalizar as propriedades da camada XYZ.

![image5](images/entries/24c8af6d1314e7a22f8f70a7628f3aeae9b3ce1a-1.webp)

![image6](images/entries/14df1b85a3e3ada3024a39499a245bbdd7e2ca64-1.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: GUI para SVGs dinâmicos
O QGIS agora oferece suporte a elementos gráficos vetoriais padrão dinâmicos, conforme descrito no [QEP #199](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/199). Isso permite que o QGIS substitua dinamicamente atributos ou valores de nós no XML do SVG e aplique valores orientados por dados aos elementos SVG. O QGIS Desktop também adicionou um editor de GUI para garantir que os usuários possam aproveitar adequadamente esta nova funcionalidade.

![image7](images/entries/c6d55ffc6be5f0e4962d9b971cac6e54ab316717.webp)

Este recurso foi desenvolvido por [Denis Rouzaud](https://api.github.com/users/3nids)
### Recurso: Aproximar para múltiplas camadas
A função \"Aproximar para a Camada\", disponível no menu de contexto, no menu Exibir e na barra de ferramentas Navegação do Mapa, agora pode aproximar para a extensão de todas as camadas selecionadas na árvore de camadas.

![image8](images/entries/101234295-f1cc8a80-368b-11eb-9b52-8f42a4f994a2.gif)

Este recurso foi desenvolvido por [Patrice Pineault](https://api.github.com/users/TurboGraphxBeige)
### Recurso: Aproximar e deslocar para a seleção para múltiplas camadas
As funções \"Aproximar para a Seleção\" e \"Deslocar Mapa para a Seleção\", disponíveis no menu de contexto, no menu Exibir ou na caixa de ferramentas Navegação do Mapa, agora oferecem a capacidade de navegar para a extensão da seleção a partir das camadas selecionadas na árvore de camadas.

![image9](images/entries/a76fca5cfc367779584da0655cd18474e4518329-1.gif)

Este recurso foi desenvolvido por [Patrice Pineault](https://api.github.com/users/TurboGraphxBeige)
### Recurso: Aproximar/Afastar rolando a roda do mouse sobre o painel de visão geral do mapa
Os usuários agora podem aproximar e afastar a imagem a partir do painel Visão Geral do Mapa usando a rolagem do mouse.

![image10](images/entries/77b55b4c85c9c4f5076b1a735f7971819cc2a2ee.gif)

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Acessibilidade
### Recurso: Simulação de deficiência de visão de cores aprimorada
Isso modifica o suporte anterior para escala de cinza e simulação baseada em LMS para protanopia e deuteranopia, alinhando-o com a metodologia atualmente utilizada no Chromium e Firefox. O QGIS agora usa cálculos atualizados de luminância em escala de cinza (renomeados para acromatopsia), uma matriz de protanopia pré-calculada (renomeada de protanope), uma matriz de deuteranopia pré-calculada (renomeada de deuteranope) e um modo adicional para tritanopia usando uma matriz pré-calculada semelhante.

Este recurso foi desenvolvido por [Will Cohen](https://api.github.com/users/willcohen)
### Recurso: Elemento de rotação para o Georreferenciador
A tela do georreferenciador agora pode ser rotacionada para facilitar o posicionamento de pontos de referência. Isso é especialmente útil para imagens digitalizadas que podem não ter orientações uniformes.

![image11](images/entries/aba35ba4bb5ff0f2a8c1afcb55673e496efea18a.gif)

Este recurso foi desenvolvido por [uclaros](https://api.github.com/users/uclaros)
## Simbologia
### Recurso: Opacidade geral de símbolo definida por dados
Embora anteriormente fosse possível definir a opacidade para cores individuais de camadas de símbolos por meio de expressões definidas por dados, agora é possível definir uma expressão definida por dados para controlar a opacidade geral do símbolo.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Abrir a galeria de estilos a partir do gerenciador de estilos
A interface do Gerenciador de Estilos agora inclui um botão para abrir a [galeria de estilos](https://plugins.qgis.org/styles/) do QGIS HUB.

![image12](images/entries/0d6dd72f8089ee52196001751451d42c7107fbe8.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Malha
### Recurso: Novos algoritmos de exportação de malha
Novas opções de exportação foram adicionadas para camadas de malha. Elas permitem as seguintes opções ao exportar uma malha para uma camada vetorial:
- Exportar faces
- Exportar arestas (malha 1D)
- Exportar como grade

![image13](images/entries/4738ffe8180f8fc320cf464121ec10fc27bd4c33.webp)

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
### Recurso: Exportação nativa para camadas de malha
Versões anteriores do QGIS exigiam a utilização do complemento crayfish; no entanto, essa funcionalidade foi incorporada ao núcleo do QGIS e permite aos usuários exportar camadas de malha para vetores e adicionar o valor do conjunto de dados como um atributo.

![image14](images/entries/41bdfc3d3c6afabc0e3e23986e42dbc22eb794df.gif)

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
### Recurso: Simplificação de malha para 3D
Os dados de malha agora podem ser simplificados definindo um nível de detalhe para renderização em 3D. Isso ajuda no desempenho para conjuntos de dados complexos e garante uma experiência mais suave quando a navegação 3D é necessária.

![image15](images/entries/6461d329ef7d4936ddbc932b0bf96edcb071b398.gif)

Este recurso foi desenvolvido por [Vincent Cloarec](https://api.github.com/users/vcloarec)
### Recurso: Múltiplos algoritmos de processamento de malha nativos
Vários novos algoritmos de processamento foram portados do complemento crayfish, incluindo:
- Converter camada de malha para raster
- Exportar contorno para camadas vetoriais
- Exportar seção transversal para arquivo de texto (csv)
- Exportar série temporal para arquivo de texto (csv)

![image16](images/entries/3acf2cfe05dc7550f16e183026350914d028a6da.webp)

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/projects/mdal/)
## Renderização
### Recurso: Renderizador de "Feição mesclada" para camadas de polígonos e linhas
Uma nova opção de renderização permite que feições de área e linha sejam "dissolvidas" em um único objeto antes da renderização para garantir que símbolos complexos ou feições sobrepostas sejam representados por um símbolo cartográfico uniforme e contíguo.

![image17](images/entries/4f1a29b4c0552c362d0bd87f3034af0ef07b642c.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Redesenhos de mapas mais inteligentes
Anteriormente, os redesenhos do mapa tentavam redesenhar todos os elementos na moldura. A renderização do mapa foi significativamente melhorada e agora os elementos existentes da moldura do mapa são usados durante o processo de redesenho. Este trabalho foi concluído como parte da [QEP #181](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/181) e financiado pelo programa de subsídios do QGIS para 2020.

A exibição a seguir descreve o comportamento de redesenho antes da melhoria:

![image18](images/entries/7d0a503ab9ae05427e42e2987335ef569c761a3e-1.gif)

Este recurso foi financiado pelo [subsídio do QGIS 2020](https://qgis.org/)

Este recurso foi desenvolvido por [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
## Feições 3D
### Recurso: Iluminação de cúpula ocular (Eye Dome Lighting)
A iluminação de cúpula ocular (EDL) é um efeito de pós-processamento que compara a profundidade de cada pixel (distância da câmera) com as profundidades dos pixels vizinhos e destaca as bordas de acordo com as diferenças calculadas.

Um elemento de configuração EDL foi adicionado à aba de configurações avançadas do diálogo de configuração da visualização 3D. A intensidade do EDL tem o efeito de aumentar o contraste, permitindo uma melhor percepção de profundidade (o que pode precisar ser ajustado ao ampliar). A distância do EDL é a distância dos pixels usados a partir do pixel central e tem o efeito de tornar as bordas mais espessas.

A iluminação de cúpula ocular é, por princípio, uma solução de renderização baseada em imagem semelhante ao SSAO (oclusão de ambiente de espaço de tela) e, portanto, funciona em toda a cena e não difere entre nuvens de pontos ou objetos 3D regulares.

![image19](images/entries/4e7b365e9e991bf06f15a3ad15ff50a0ac9692e2.webp)

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk)

Este recurso foi desenvolvido por [Lutra Consulting (Nedjima Belgacem)](https://www.lutraconsulting.co.uk)
### Recurso: Cores de material 3D definidas por dados
As cores de material 3D agora podem ser definidas por dados, permitindo que as cores das feições sejam determinadas usando o valor de um atributo ou expressão.

A renderização de polígonos pode ser feita atualmente com vários tipos de materiais, cada um com aparência distinta e configuração de cores:
- Material realista (Phong) - calculado usando 3 cores (difusa, ambiente, especular), que utiliza a configuração de iluminação da visualização 3D
- Material CAD (Gooch) - calculado usando 4 cores (difusa, quente, fria, especular), que ignora a configuração de iluminação da visualização 3D

Materiais com textura não são suportados no momento.

![image20](images/entries/97449982-9da1ee00-1908-11eb-9276-32c863c3f6e1.webp)

![image21](images/entries/504010202dcff6a9b78450fedfa493b6e726b5c0.webp)

Este recurso foi financiado por [Kristianstad](https://www.kristianstad.se)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Recurso: Suporte a projeção ortográfica 3D
O QGIS agora oferece suporte a projeção ortográfica para cenas 3D, um recurso frequentemente desejado no contexto de arquitetura, arqueologia e muito mais.

![image22](images/entries/7e43323cea578f6f50e83de6307c22bdef948f8d.gif)

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Nuvens de pontos
### Recurso: Suporte a nuvens de pontos
Após a bem-sucedida [campanha de financiamento coletivo](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-qgis/) para suporte a nuvem de pontos no QGIS, os engenheiros da Lutra, North Road e Hobu puderam introduzir a capacidade do QGIS de importar e renderizar dados de nuvem de pontos.

Isso inclui a capacidade de adicionar camadas de nuvem de pontos a projetos do QGIS, com suporte ao formato EPT, e renderizá-las em contextos 2D e 3D.

![image23](images/entries/3d87d5647d363b53b1a19ffd67de7406632df572.webp)

Este recurso foi financiado por [Suporte a dados de nuvem de pontos no QGIS](https://www.lutraconsulting.co.uk/blog/2021/02/18/qgis-3-18-point-cloud/)

Este recurso foi desenvolvido por [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk)
### Recurso: Adicionar nuvens de pontos ao navegador
O navegador QGIS e a interface de gerenciamento de fonte de dados agora suportam a estrutura básica de camadas de nuvem de pontos suportadas pelo PDAL.

![image24](images/entries/96aca5c2d2f428f0aa7fee0d11b5c8600c5c523c.webp)

Este recurso foi financiado pela [campanha de financiamento coletivo de suporte a dados de nuvem de pontos no QGIS](https://www.lutraconsulting.co.uk/blog/2021/02/18/qgis-3-18-point-cloud/)

Este recurso foi desenvolvido por [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk/)
### Recurso: Integração do provedor PDAL Untwine
Capacidade de gerar o índice EPT para arquivos laz (menores) diretamente no QGIS via biblioteca [untwine](https://github.com/hobu/untwine)

Este recurso foi financiado pela [campanha de financiamento coletivo de suporte a dados de nuvem de pontos no QGIS](https://www.lutraconsulting.co.uk).

Este recurso foi desenvolvido por [Lutra Consulting (Peter Petrik)](https://www.lutraconsulting.co.uk)
## Layouts de Impressão
### Recurso: Legendas baseadas em gradiente de cores
Uma nova classe QgsColorRampLegendNode foi adicionada, a qual permite a criação de nós de legenda baseados em gradiente de cores. Agora ela é usada para camadas raster ao usar um renderizador pseudocolor com o tipo de interpolação linear ou para o renderizador cinza de banda única, bem como para nuvens de pontos usando um renderizador baseado em gradiente.

Em uma legenda de layout, o item de gradiente herda a largura e a altura padrão do símbolo de legenda, mas é possível sobrescrever opcionalmente esse comportamento.

Há etiquetas incluídas para o valor mínimo e máximo do gradiente, que são renderizadas usando as mesmas configurações de fonte que o texto de outros itens de legenda:

![image25](images/entries/86e6d57200857c701d9438eabe246289e74f5194-1.gif)

O alinhamento das etiquetas seguirá as configurações da legenda:

![image26](images/entries/7c80cc107b0e3fb1098d416834463478367b555e-1.gif)

E, naturalmente, os itens funcionarão perfeitamente com legendas de várias colunas:

![image27](images/entries/145e2d7f00d3a2b33f383e3cbd808a6b21a792c4-1.gif)

![image28](images/entries/0dad8d8307a3c3fe1f5b28aa56790b307c090f33-1.gif)

Este recurso foi financiado por [Hans van der Kwast](https://www.youtube.com/c/HansvanderKwast)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Melhorias na legenda do gradiente de cores
Os itens de legenda do gradiente de cores agora suportam as seguintes opções configuráveis:
- Um prefixo e sufixo para o texto do gradiente
- Formatação numérica
- Direção do gradiente
- Personalização da formatação de texto
- A capacidade de criar barras horizontais.

Os usuários também podem optar por refinar essas configurações para um item específico de legenda de layout. Esta funcionalidade está disponível para todos os itens de gradiente, incluindo camadas raster, de nuvem de pontos ou de malha.

![image29](images/entries/9a48f9d2970e50c7d4f70358b6cfd870033427a5-1.gif)

![image30](images/entries/fb52826e81fd08763c269aaab50ea0c25b7af9b8-1.gif)

Este recurso foi financiado por [Hans van der Kwast](https://www.youtube.com/c/HansvanderKwast)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Predefinições de texto dinâmico
O novo menu *Adicionar item -\> Texto dinâmico* contém expressões de texto dinâmico predefinidas que os usuários podem usar para inserir uma etiqueta contendo automaticamente a expressão correspondente.

Por exemplo, o uso do elemento de texto dinâmico **Nome do Layout** inserirá uma etiqueta contendo a expressão \[% \@layout_name %\]. Isso melhora a percepção de recursos, a descoberta e fornece um método fácil para os usuários acessarem atributos dinâmicos.

![image31](images/entries/c41a7d2a5ec018bfba237429aa5d125d11ad9310.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Expressões
### Recurso: Formatação opcional de resultados UUID
Há agora um parâmetro de formato de string disponível para a função `uuid()` nas expressões do QGIS. Os usuários agora têm várias opções que podem usar para estipular o formato do valor UUID retornado, incluindo as seguintes opções:
- `uuid()`: **{0bd2f60f-f157-4a6d-96af-d4ba4cb366a1}**
- `uuid('WithoutBraces')`: **0bd2f60f-f157-4a6d-96af-d4ba4cb366a1**
- `uuid('Id128')`: **0bd2f60ff1574a6d96afd4ba4cb366a1**

![image32](images/entries/3f0471353b72cffc4b69defb87cea2d7a1c44017.webp)

Este recurso foi desenvolvido por [signedav](https://api.github.com/users/signedav)
### Recurso: Variável SRC da camada para expressões
As expressões do QGIS agora suportam uma variável *layer_crs* que retornará o AuthID para o sistema de referência de coordenadas de uma determinada camada. Isso permite que as expressões identifiquem o SRC da camada dinamicamente e realizem transformações sem precisar especificar manualmente o SRC.

Este recurso foi desenvolvido por [Alex](https://api.github.com/users/roya0045)
### Recurso: Suporte para funções min, max, majority, sum, mean e median em arrays numéricos
As expressões do QGIS agora incluem funções agregadas para arrays, que permitem a fácil recuperação de valores específicos de um array que podem ser usados em elementos do QGIS, como simbologias. As seguintes funções foram introduzidas:
- matriz_mínima
- matriz_máxima
- maioria_matriz
- array_sum
- matriz_média
- matriz_mediana

Este recurso foi desenvolvido por [uclaros](https://api.github.com/users/uclaros)
### Feição: Índice negativo para a função array_get
A função array_get agora suporta o uso de posições de índice negativo.

Este recurso foi desenvolvido por [Alex](https://api.github.com/users/roya0045)
### Feição: Adição da função map_credits
Uma função *map_credits* foi adicionada para compilar uma lista de todas as strings de atribuição de metadados de camada para as camadas exibidas dentro de um item de mapa especificado.

Por exemplo:

    array_to_string( map_credits( 'Main Map' ) )
    
Retorna uma lista separada por vírgulas de créditos de camada para as camadas exibidas no item de layout \'Main Map\', p.ex. \'CC-BY-NC, CC-BY-SA\'

Há um argumento opcional *include_layer_names* que você pode usar para incluir nomes de camada antes de suas atribuições:

    array_to_string( map_credits( 'Main Map',
       include_layer_names := true,
       layer_name_separator := ': ' ) )
    
Isso retornará uma lista separada por vírgulas de nomes de camadas e seus créditos para as camadas exibidas no item de layout \'Main Map\', p.ex. \'Railway lines: CC-BY-NC, Basemap: CC-BY-SA\'

Este recurso foi financiado por [SLYR](https://north-road.com/slyr/)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Digitalização
### Recurso: Menu de contexto para selecionar feições
Agora é possível selecionar feições usando um menu de contexto na tela do mapa. Clicar com o botão direito no mapa identificará de forma inteligente as feições abaixo do cursor do mouse e permitirá que as feições disponíveis sejam adicionadas ou removidas da seleção atual. Onde várias feições estiverem disponíveis, um pequeno atraso pode persistir enquanto o sistema tenta pesquisar as feições disponíveis que aparecerão em um item de menu aninhado para seleção, ou os usuários podem simplesmente usar a função *selecionar tudo* para selecionar todas as feições disponíveis na posição fornecida.

![image33](images/entries/edec99086412445b929c0926f69600279e56d4fb.gif)

Este recurso foi financiado por [Kristianstad](https://www.kristianstad.se)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk)
### Recurso: Configurações de rastreamento de curvas adicionadas à interface do usuário
As configurações existentes de rastreamento de curvas [foram introduzidas anteriormente](https://github.com/qgis/QGIS/pull/37826) e agora foram expostas na interface do usuário para permitir que os usuários modifiquem incrementalmente as configurações para otimizar seus resultados ao capturar dados de curvas.

![image34](images/entries/29b75d5574181d5b7570090b9801ede92bec2fcd.webp)

Este recurso foi desenvolvido por [Olivier Dalang](https://api.github.com/users/olivierdalang)
### Recurso: Ferramenta de escala de feições
Uma nova ferramenta de digitalização permite redimensionar as feições selecionadas quando no modo de edição. Esta implementação foi baseada no trabalho de [\@roya0045](https://github.com/roya0045) com [#40650](https://github.com/qgis/QGIS/pull/40650).

![image35](images/entries/16ac8bca1e78da740dc8ea8b6b46a916f8f0b83d.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Gestão de dados
### Recurso: Novo algoritmo de exportação para planilha
Os usuários podem exportar uma seleção de camadas vetoriais como planilhas em uma nova planilha ou anexá-las como planilhas adicionais a uma planilha existente

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Reprojetar coordenadas no Georreferenciador
O georreferenciador agora reprojeta pontos de dados em uma projeção de saída desejada, em vez de usar o SRC da tela do mapa para determinar as posições dos pontos de dados. Isso permite aos usuários mais flexibilidade e controle ao capturar pontos de controle.

![image36](images/entries/50d4d1d6353ebfa251c53ea29c28821bf4c5ac18.gif)

Este recurso foi desenvolvido por [Alex](https://api.github.com/users/roya0045)
### Recurso: Relações polimórficas / Sistema de gerenciamento de documentos
Uma nova GUI está disponível para gerenciar relações polimórficas, implementada como parte das relações dinâmicas descritas na [QEP #79](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/79).

O botão \"Adicionar relação\" na tela do gerenciador de relações agora possui opções adicionais para adicionar e editar relações polimórficas:

Os botões \"Adicionar relação polimórfica\" e \"Editar relação polimórfica\" abrem o mesmo diálogo, embora no último caso ele seja preenchido automaticamente com os valores existentes.

Uma vez salvas, a lista de relações aparece como um elemento de árvore, onde os objetos de relação gerados para uma relação polimórfica aparecem como filhos. Os nomes das relações geradas não podem ser alterados.

As relações polimórficas são armazenadas em um projeto e atualmente não podem ser exportadas.

![image37](images/entries/6628cd483a00a52f51cd963febd883d2756eb299.webp)

Este recurso foi desenvolvido por [Ivan Ivanov](https://api.github.com/users/suricactus)
## Formulários e Widgets
### Recurso: Restrições flexíveis e rígidas em formulários
Historicamente, os campos obrigatórios impediam que um formulário fosse salvo completamente. O uso de restrições flexíveis permite que os formulários notifiquem os usuários de que informações esperadas foram omitidas, sem impedir o envio do formulário. Restrições rígidas, por outro lado, funcionam de forma idêntica à funcionalidade anterior de \"campos obrigatórios\" e impedirão o envio de formulários, a menos que os dados sejam capturados corretamente para o campo.

Este recurso foi financiado por [Lutra Consulting](https://www.lutraconsulting.co.uk)

Este recurso foi desenvolvido por [Lutra Consulting (Viktor Sklencar)](https://www.lutraconsulting.co.uk)
## Ferramenta de anáilise
### Recurso: API de geocodificador Nominatim
Embora não esteja exposto através do localizador ou como um algoritmo, o QGIS agora inclui uma classe de geocodificador da API Nominatim. A implementação da classe de geocodificador garante que ela respeite os Termos de Uso da Fundação OpenStreetMap armazenando os resultados em cache e limitando as solicitações por padrão.

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
## Processamento
### Recurso: Permitir expressão para campos de ordenação no algoritmo PointsToPath
`$id` pode ser usado como uma expressão para um csv com valores ordenados, e o parâmetro `ORDER_EXPRESSION` foi adicionado ao algoritmo PointsToPath.

Este recurso foi desenvolvido por [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Recurso: Substituir SRC para a saída do algoritmo Recortar raster pela extensão
Em alguns casos, o algoritmo **Recortar raster pela extensão** pode gerar feições sem um SRC especificado, o que agora pode ser modificado forçando explicitamente a saída a herdar seu SRC da camada de entrada.

Este recurso foi desenvolvido por [rldhont](https://api.github.com/users/rldhont)
### Recurso: Adicionar algoritmo \"reter campos\"
Permite aos usuários selecionar uma lista de campos para manter, e todos os outros campos serão descartados da camada. Ajuda na criação de modelos flexíveis onde os conjuntos de dados de entrada podem ter uma variedade de campos diferentes e apenas um determinado subconjunto deles precisa ser retido. Este trabalho foi inspirado em [#39114](https://github.com/qgis/QGIS/pull/39114)

![image38](images/entries/c02ae93517a537925c870d3a9d477cc26af5f9e7.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Referenciar parâmetro de campo comum para várias camadas
Os parâmetros de campo das ferramentas de processamento podem suportar o processamento de um campo comum para várias camadas vetoriais, em uma implementação inspirada no comportamento de alguns algoritmos de processamento no Orfeo ToolBox.

Este recurso foi desenvolvido por [Julien Cabieces](https://api.github.com/users/troopa81)
### Recurso: Estender a importação de fotos com geolocalização para incluir exif_orientation
A ferramenta \"Importar fotos com geolocalização\" foi atualizada para que o valor do parâmetro exif_orientation seja extraído para a tabela de saída. Isso garante que as dicas de mapa e outros elementos HTML possam ser configurados para transformar corretamente as fotos para exibição adequada com base no valor de orientação.

Este recurso foi desenvolvido por [Pelle Rosenbeck Gøeg](https://api.github.com/users/pellegoeg)
### Feição: Algoritmo de exportação de informações da camada
Um novo algoritmo na caixa de ferramentas de Processamento chamado de exportação de informações de camadas foi adicionado para suportar a criação de uma camada de polígono correspondente à extensão da(s) camada(s) definida(s) pelo usuário com detalhes adicionais da camada que são anexados como atributos a cada feição de polígono. A informação coletada atualmente suporta os seguintes elementos:
- SRC
- Nome do provedor
- Caminho do arquivo
- Nome da camada
- Filtro de subgrupo
- Resumo
- Atribuição

Esse recurso foi desenvolvido por [Mathieu Pellerin](https://api.github.com/users/nirvn)
### Feição: Algoritmos percentil e classificação percentual de pilha de células
As características da ferramenta de processamento **Estatísticas de Célula** foram replicadas e modificadas para permitir três novos algoritmos de processamento, que permitem ao QGIS calcular estatísticas de células de maneira semelhante a funções de porcentagem comuns usadas em programas de planilha. Os novos algoritmos de processamento são:
- **Percentil de pilha de células**
- **Classificação percentual de pilha de células a partir do valor**
- **Classificação percentual de pilha de células a partir da camada raster**

Enquanto o algoritmo de percentil oferece apenas a possibilidade de calcular percentis com base em um valor de fração de entrada (variando entre 0 e 1), um raster de classificação percentual também pode ser calculado com base em um raster de valor de entrada. Isso dá ao usuário a oportunidade de calcular classificações percentuais por célula com base em entradas de valores orientadas por conjuntos de dados (por exemplo, camadas de amostra).

Todos os algoritmos fornecem diferentes métodos para calcular percentis e classificações percentuais:

**Percentil:** - Classificação mais próxima - Interpolação linear inclusiva (consulte a função *PERCENTILE.INC* do LibreOffice e do Microsoft Excel) - Interpolação linear exclusiva (consulte a função *PERCENTILE.EXC* do LibreOffice e do Microsoft Excel)

**Classificação percentual:** - Interpolação linear inclusiva (consulte a função *PERCENTRANK.INC* do LibreOffice e do Microsoft Excel) - Interpolação linear exclusiva (consulte a função *PERCENTRANK.EXC* do LibreOffice e do Microsoft Excel)

![image39](images/entries/febde74bab33bb165971509e90fb112c4b643001.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://api.github.com/users/root676)
### Feição: Algoritmo de processamento de pontos para linhas
Um algoritmo de processamento nativo foi adicionado em C++ que cria camadas de linha a partir de camadas de pontos, de forma semelhante ao *Pontos para caminho* existente em Python, mas com funcionalidade estendida:
- Adicionado suporte para *ordenação natural* ( \'10\' \> \'9\' )
- Evitar a criação de linhas inválidas com um único vértice
- Evitar a criação de linhas fechadas com dois vértices

Este recurso foi desenvolvido por [uclaros](https://api.github.com/users/uclaros)
## Opções de aplicativo e projeto
### Feição: Camadas ocultas
Os projetos do QGIS agora oferecem suporte à inclusão de camadas ocultas, que podem ser incluídas em um projeto, mas não ficam visíveis na Tabela de Conteúdos.

A propriedade da camada é configurável na aba **Fontes de dados** das propriedades do projeto e inclui suporte de API para filtragem de texto.

![image40](images/entries/95af3e621abc52bc04d94eca629279df2b987961.gif)

Este recurso foi financiado por **ARPA Piemonte**

Este recurso foi desenvolvido por [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Feição: Definição personalizada de "Extensão Completa"
Uma nova aba "Configurações de Visualização" foi adicionada às propriedades do projeto, com a opção de definir manualmente a extensão total de um projeto. A extensão definida aqui será a extensão usada ao aplicar zoom para a extensão total do mapa, em vez da extensão calculada ou máxima de todas as camadas. Isso é útil para definir uma área de interesse específica para um projeto e não limita a capacidade do usuário de "afastar" mais do que a extensão definida.

![image41](images/entries/d0109e9db23e15765f201c3b292f23fa4230b608.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Feição: Alternar o cache de rede para QgsNetworkAccessManager
Uma caixa de seleção no painel de registro de rede agora permite aos usuários desativar temporariamente o cache de rede, o que é útil ao depurar a atividade de rede do QGIS ou ao usar o QGIS para testar alterações no lado do servidor.

Esta é uma configuração transitória por design e é esquecida assim que o QGIS é fechado.

![image42](images/entries/0115a38666f35166fa9e6fd53791a7bc8f73b6dc.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Navegador
### Feição: Unificar conexões do Serviço de Feição ArcGIS e Serviço de Mapa ArcGIS no navegador
As conexões de navegador separadas "Serviço de Feição ArcGIS" e "Serviço de Mapa ArcGIS" foram substituídas por uma única conexão e nó de navegador unificados **"Servidores REST do ArcGIS"**, que mostra uma visão definitiva do servidor e expõe ambos os tipos de serviço.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Feição: Permitir a navegação no ArcGIS REST por grupos de conteúdo
As conexões do Serviço de Feição do ArcGIS que possuem URLs de endpoint do Portal correspondentes definidas podem ser exploradas por grupos de conteúdo no painel de navegação.

Se uma conexão tiver os endpoints do Portal definidos, a expansão da conexão no navegador mostrará uma pasta "Grupos" e "Serviços", em vez da lista completa de serviços normalmente exibida. A expansão da pasta de grupos mostrará uma lista de todos os grupos de conteúdo dos quais o usuário é membro, cada um dos quais pode ser expandido para mostrar os itens de serviço pertencentes a esse grupo.

Este recurso foi financiado por [SRK Consulting](https://www.srk.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Provedores de dados
### Feição: Algoritmo de exportação DXF nativo
Permite exportar camadas individuais ou múltiplas em um único arquivo DXF. Para cada camada de entrada, os usuários podem selecionar qual atributo usar para dividir uma única camada em várias camadas de saída.

Implementa um algoritmo de exportação DXF nativo usando a funcionalidade `QgsDxfExport`, que também é usada por `Projeto -> Importar/Exportar -> Exportar Projeto para DXF`.

![image43](images/entries/7800af6d2597ad04650532f201c8d4ee005c8e53.gif)

Este recurso foi desenvolvido por [Alexander Bruy](https://api.github.com/users/alexbruy)
### Feição: Tipos de geometria adicionais para Exportação PostGIS
Alguns tipos de geometria disponíveis da operação GDAL ogr2ogr usada para exportar dados para bancos de dados PostGIS foram adicionados à interface da ferramenta. Esta funcionalidade também inclui a opção de especificar dimensões vetoriais para dados exportados e resolve o problema [39003](https://github.com/qgis/QGIS/issues/39003).

![image44](images/entries/48415fefe669fa93d5c7e13959c4a35e6dab60e2.gif)

Este recurso foi desenvolvido por [mazano](https://api.github.com/users/NyakudyaA)
### Feição: Requisições de rede melhoradas com GDAL
Uma classe utilitária QgsCPLHTTPFetchOverrider foi adicionada e usada no provedor OGR, que redireciona as chamadas CPL HTTP do GDAL através de QgsBlockingNetworkRequest. Isso garante que o GDAL possa usar o provedor de rede do QGIS em vez de redirecionar requisições através do cURL. Métodos head(), put() e deleteResource() adicionais foram adicionados a QgsBlockingNetworkRequest.

Este recurso foi desenvolvido por [Even Rouault](https://api.github.com/users/rouault)
### Feição: Campos gerados somente leitura
Um método de API foi adicionado para garantir que colunas geradas somente leitura não sejam expostas em editores.

Este recurso foi desenvolvido por [Julien Cabieces](https://api.github.com/users/troopa81)
### Feição: Melhorar o carregamento do MSSQL com parâmetros predefinidos
Para reduzir os tempos de carregamento da camada, a extensão da camada de mapa pode ser pré-calculada e as chaves primárias podem ser especificadas, eliminando a necessidade de o QGIS calcular essas características e melhorando o desempenho.

Isso é feito estendendo as tabelas dbo.geometry_columns e adicionando as seguintes colunas extras, que podem ser preenchidas adequadamente pelos administradores do banco de dados:
- Extensão: qgis_xmin, qgis_xmax, qgis_ymin, qgis_ymax
- Chave primária: qgis_pkey

No elemento de configuração de conexão de banco de dados, agora existem duas caixas de seleção extras que fazem uso desses parâmetros:
- Usar extensão da camada a partir das colunas extras
- Usar a chave primária a partir da coluna extra

![image45](images/entries/3d77459436d542190afa88f6d927be7f8245dbf0.gif)

Este recurso foi financiado por [ms.GIS](http://msgis.com/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Filtrar esquemas para MS SQL
Os usuários agora podem filtrar os esquemas disponíveis para conexões MS SQL. O elemento de conexão com o banco de dados agora contém opções para filtrar os esquemas disponíveis, de modo que apenas os esquemas esperados estejam disponíveis no navegador QGIS.

![image46](images/entries/1e2fe1a94747c9aa2fbbaab3053bfc6631cfbb22.gif)

Este recurso foi financiado por [ms.GIS](http://msgis.com/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](https://www.lutraconsulting.co.uk/)
### Recurso: Suporte ao banco de dados SAP HANA
O QGIS agora oferece suporte a bancos de dados SAP HANA. O SAP HANA é um banco de dados em memória com um mecanismo espacial compatível com OGC e com uma edição express gratuita disponível em www.sap.com

Este recurso foi desenvolvido por [Maxim Rylov](https://api.github.com/users/mrylov)
### Recurso: Descontinuar o suporte para DB2
**O provedor de dados DB2 foi marcado como descontinuado** e fica oculto na interface do QGIS por padrão.

O QGIS adotou uma abordagem suave para remover provedores principais sem manutenção, e os usuários de provedores desativados podem habilitar o suporte a eles definindo a chave de configuração oculta \"providers/showDeprecated\" como *true*.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: API de conexão Oracle
A API do QGIS agora inclui *QgsAbstractDatabaseProviderConnection* para o provedor Oracle.

Este recurso foi financiado pela Metrópole de Lille

Este recurso foi desenvolvido por [Julien Cabieces](https://api.github.com/users/troopa81)
### Recurso: Adicionar opções avançadas para importações de dados raster
Foi introduzida uma nova funcionalidade que permite especificar parâmetros avançados ao importar camadas usando o provedor de dados GDAL, abrindo um vasto leque de novas possibilidades, especialmente ao contornar problemas e limitações esperados em conjuntos de dados.

![image47](images/entries/5d7ccf71a162d927706fd6e6517a67452ec653e1.webp)

Esse recurso foi desenvolvido por Mathieu Pellerin
## QGIS Server
### Recurso: Escala de símbolos do GetLegendGraphics
A requisição WMS GetLegendGraphics do QGIS Server agora oferece suporte à inclusão de denominadores de escala mínima/máxima nas exportações de símbolos em JSON

Este recurso foi desenvolvido por [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Recurso: Arrastar e soltar para a resposta do WMS GetFeatureInfo
Com o formulário do editor de arrastar e soltar, é possível reordenar os atributos e adicionar grupos ou subgrupos a partir do formulário de edição. Essa funcionalidade foi estendida para que a resposta do WMS GetFeatureInfo possa ser modificada para incluir grupos e subgrupos, bem como permitir que o conteúdo da resposta seja modificado e reordenado usando o formulário do editor, com suporte à funcionalidade de arrastar e soltar.

Este recurso foi desenvolvido por [mhugent](https://api.github.com/users/mhugent)
## Programabilidade
### Recurso: Executar múltiplos itens do diálogo de histórico de comandos
O console Python do QGIS agora oferece suporte à execução de múltiplos comandos selecionados a partir do diálogo de histórico através da adição de um novo botão **Colar**.

![image48](images/entries/1de42c7dc35c2b73dce1605a3c36b97166d81850.webp)

Este recurso foi desenvolvido por [Salvatore Larosa](https://api.github.com/users/slarosa)
### Recurso: Ativar ou desativar complementos a partir da linha de comando
Novos comandos foram adicionados à ferramenta de linha de comando qgis_process, permitindo aos usuários ativar ou desativar complementos usando os comandos descritos abaixo:
- `qgis_process plugins enable plugin_name`: ativa o complemento especificado
- `qgis_process plugins disable plugin_name`: desativa o complemento especificado

Isso melhora os recursos de automação do QGIS e permite o uso de complementos em ambientes sem interface gráfica (headless) com a ferramenta qgis_process.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Correções Importantes
### Função: Correção de bugs por Alessandro Pasotti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| Interrupção com camadas VRT usando funções de pixel em Python | [#41048](https://github.com/qgis/QGIS/issues/41048) | Funciona para mim |  |
| Não é possível inserir atributos e salvar edições em tabela PostGIS quando o usuário possui apenas o privilégio INSERT | [#40922](https://github.com/qgis/QGIS/issues/40922) | [PR #41059](https://github.com/qgis/QGIS/pull/41059) | não |
| Nome da camada GeoPackage truncado quando o nome do arquivo contém mais de um ponto | [#40864](https://github.com/qgis/QGIS/issues/40864) | [PR #41061](https://github.com/qgis/QGIS/pull/41061) | não |
| Não é possível clicar com o botão direito na tabela GeoPackage a partir do navegador | [#40856](https://github.com/qgis/QGIS/issues/40856) | Funciona para mim |  |
| Camada temporária de rascunho vazia tornada permanente não é editável | [#38834](https://github.com/qgis/QGIS/issues/38834) | [PR #41075](https://github.com/qgis/QGIS/pull/41075) | não |
| Atualização da compilação do MXE, vários problemas | vários problemas | [Commit afff8ba7be2794fe521a462feaf83b1a5d7cce63](https://github.com/qgis/QGIS/commit/afff8ba7be2794fe521a462feaf83b1a5d7cce63) [PR #40923](https://github.com/qgis/QGIS/pull/40923) | sim (CI) |
| não é possível alterar o valor no editor de vértices se as configurações de \"localidade\" usarem vírgulas como separador decimal | [#29682](https://github.com/qgis/QGIS/issues/29682) | [PR #41082](https://github.com/qgis/QGIS/pull/41082) | [PR #41607](https://github.com/qgis/QGIS/pull/41607) |
| String vazia \'\' é exibida como NULL com uma camada SpatiaLite usando o provedor OGR | [#41076](https://github.com/qgis/QGIS/issues/41076) | [PR #41109](https://github.com/qgis/QGIS/pull/41109) | [PR #41123](https://github.com/qgis/QGIS/pull/41123) |
| Requisição WFS 2.0.0 incorreta retorna feições duplicadas | [#41087](https://github.com/qgis/QGIS/issues/41087) | [PR #41169](https://github.com/qgis/QGIS/pull/41169) | não |
| Inconsistências no ID de feição do GetFeatureInfo no WMS Server | [#41124](https://github.com/qgis/QGIS/issues/41124) | [PR #41137](https://github.com/qgis/QGIS/pull/41137) | [PR #41148](https://github.com/qgis/QGIS/pull/41148) |
| WMS gera LayerNotDefined quando o nome da camada contém sinal de mais (+) | [#41116](https://github.com/qgis/QGIS/issues/41116) | [PR #41211](https://github.com/qgis/QGIS/pull/41211) | [PR #41331](https://github.com/qgis/QGIS/pull/41331) |
| QGIS Server WFS 1.1: problema com a ordem dos eixos | [#36584](https://github.com/qgis/QGIS/issues/36584) | [PR #41242](https://github.com/qgis/QGIS/pull/41242) | [PR #41608](https://github.com/qgis/QGIS/pull/41608) |
| exportação de raster (salvar como\...) não funciona se a localidade do QGIS usar vírgulas como separador decimal | [#41284](https://github.com/qgis/QGIS/issues/41284) | [PR #41316](https://github.com/qgis/QGIS/pull/41316) | [PR #41330](https://github.com/qgis/QGIS/pull/41330) |
| QGIS Server WFS retorna GML inválido em caso de WFS em cascata | [#41292](https://github.com/qgis/QGIS/issues/41292) | [PR #41335](https://github.com/qgis/QGIS/pull/41335) | [PR #41387](https://github.com/qgis/QGIS/pull/41387) |
| Melhor tratamento de FIDs duplicados em GPKGs | [#41156](https://github.com/qgis/QGIS/issues/41156) | Funciona para mim |  |
| Não é possível criar novas tabelas em um GeoPackage (navegador) | [#41342](https://github.com/qgis/QGIS/issues/41342) | [PR #41355](https://github.com/qgis/QGIS/pull/41355) | [PR #41403](https://github.com/qgis/QGIS/pull/41403) |
| O QGIS sofre uma interrupção ao cancelar o formulário de adição de filho | [#41295](https://github.com/qgis/QGIS/issues/41295) | [PR #41375](https://github.com/qgis/QGIS/pull/41375) | N/A |
| O grupo fica sem nome ao importar subcamadas do painel de navegação | [#41343](https://github.com/qgis/QGIS/issues/41343) | [PR #41379](https://github.com/qgis/QGIS/pull/41379) | [PR #41402](https://github.com/qgis/QGIS/pull/41402) |
| A ferramenta de identificação não funciona mais em camadas de serviços de mapas do ArcGIS | [#41311](https://github.com/qgis/QGIS/issues/41311) | [PR #41427](https://github.com/qgis/QGIS/pull/41427) | [PR #41430](https://github.com/qgis/QGIS/pull/41430) |
| O sinal committedAttributeValuesChanges não é emitido quando o projeto está no modo de transação automática | [#41477](https://github.com/qgis/QGIS/issues/41477) | [PR #41539](https://github.com/qgis/QGIS/pull/41539) | arriscado |
| O arquivo do projeto não armazena variáveis com texto formatado | [#41541](https://github.com/qgis/QGIS/issues/41541) | Erro no código principal (upstream) no QT |  |
| Nova tabela espacial em um geopackage com índice sempre gera um aviso | [#41436](https://github.com/qgis/QGIS/issues/41436) | [PR #41556](https://github.com/qgis/QGIS/pull/41556) | [PR #41609](https://github.com/qgis/QGIS/pull/41609) |
| Lista de seleção "Excluir camadas" vazia no diálogo de configurações do Server ao usar projetos salvos em arquivos GPKG ou bancos de dados PGSQL | [#40552](https://github.com/qgis/QGIS/issues/40552) | [PR #41605](https://github.com/qgis/QGIS/pull/41605) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.qcooperative.net/)
### Recurso: Correção de bugs por Peter Petrik
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| Ignorando o tipo de camada desconhecido circle em tiles vetoriais | [#41529](https://github.com/qgis/QGIS/issues/41529) | [PR #41584](https://github.com/qgis/QGIS/pull/41584) | a fazer |
| Senhas não podem ser salvas no chaveiro (keychain) no macOS com o QGIS 3.16 | [#40541](https://github.com/qgis/QGIS/issues/40541) | [QGIS-Mac-Packager PR #112](https://github.com/qgis/QGIS-Mac-Packager/pull/112) | automático |
| Símbolo não encontrado: \_curl_mime_addpart com a mesclagem do GDAL | [QGIS-Mac-Packager Issue #111](https://github.com/qgis/QGIS-Mac-Packager/issues/111) | [QGIS-Mac-Packager PR #112](https://github.com/qgis/QGIS-Mac-Packager/pull/112) | automático |
| initGUI() resulta em falha de segmentação (Segmentation fault) no macOS em PyQgis autônomo | [#40378](https://github.com/qgis/QGIS/issues/40378) | respondido com a correção para o script |  |
| Interrupção na instância de QgsCompoundColorWidget quando QgsApplication::colorSchemeRegistry() está vazio \\ | [#28208](https://github.com/qgis/QGIS/issues/28208) | Inválido |  |
| Incluir fontes ausentes na compilação | [QGIS-Mac-Packager Issue #105](https://github.com/qgis/QGIS-Mac-Packager/issues/105) | [PR #41412](https://github.com/qgis/QGIS/pull/41412) | não necessário? |
| Manipulação incorreta de valores de dados Grib | [#37504](https://github.com/qgis/QGIS/issues/37504) | incapaz de replicar no qgis 3.16 macos |  |
| Erro ao abrir dados de malha (mesh) .2dm e .xmdf | [#40385](https://github.com/qgis/QGIS/issues/40385) | [PR libspatialindex #221](https://github.com/libspatialindex/libspatialindex/pull/221) | automático |
| erro de r.watershed no macOS | [#40996](https://github.com/qgis/QGIS/issues/40996) | [QGIS-Mac-Packager Commit 7238782](https://github.com/qgis/QGIS-Mac-Packager/commit/7238782f4b3408f1d69b2adbafe52d9698c4f20c) | [QGIS-Mac-Packager Commit 7238782](https://github.com/qgis/QGIS-Mac-Packager/commit/7238782f4b3408f1d69b2adbafe52d9698c4f20c) |
| Aceleração OpenCL não encontrada no macOS | [#41182](https://github.com/qgis/QGIS/issues/41182) | [PR #41374](https://github.com/qgis/QGIS/pull/41374) | [Commit do Github](https://github.com/nyalldawson/QGIS/commit/997d3c1ab8386a5035b70a65e9843ec64feaa377) |
| Proj.db não encontrado para ferramentas SAGA no QGIS 3.17 Mac nightly | [#41606](https://github.com/qgis/QGIS/issues/41606) | [QGIS-Mac-Packager Commit 7a71390](https://github.com/qgis/QGIS-Mac-Packager/commit/7a713903cf001a9e156eac60e25e84789e1e534a) | automático |
| \[mesh\]\[ui\] Alterar configurações para o sombreador de gradiente de cores de contorno 2D exibe widgets confusos | \"[#39571](https://github.com/qgis/QGIS/issues/39571) | [PR #41442](https://github.com/qgis/QGIS/pull/41442) | não necessário? |
| O QGIS trava quando \"abrir diretório\" é selecionado no menu contextual de projetos recentes | [PR #41591](https://github.com/qgis/QGIS/pull/41591) | [PR #41591](https://github.com/qgis/QGIS/pull/41591) | a fazer |
| Configuração com dados definidos na moldura html não funciona | [#41590](https://github.com/qgis/QGIS/issues/41590) | investigação concluída |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Função: Correção de bugs por Even Rouault
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| O provedor PostgreSQL não oferece suporte a caracteres especiais para autenticação no Windows | [#41132](https://github.com/qgis/QGIS/issues/41132) | [PR #41144](https://github.com/qgis/QGIS/pull/41144) | [PR #41179](https://github.com/qgis/QGIS/pull/41179) |
| A importação XML de conexões WMS/WFS falha silenciosamente se houver duas conexões com o mesmo nome | [#39758](https://github.com/qgis/QGIS/issues/39758) | [PR #41145](https://github.com/qgis/QGIS/pull/41145) | [PR #41195](https://github.com/qgis/QGIS/pull/41195) |
| QgsAttributeWidgetRelationEditWidget::setRelationEditorConfiguration(): evitar interrupção em relação corrompida | [#40495](https://github.com/qgis/QGIS/issues/40495) | [PR #41147](https://github.com/qgis/QGIS/pull/41147) | [PR #41175](https://github.com/qgis/QGIS/pull/41175) |
| \[Processamento\] Reamoscar raster (Rescale Raster) fornece resultados ruins | [#41084](https://github.com/qgis/QGIS/issues/41084) | [PR #41155](https://github.com/qgis/QGIS/pull/41155) | [PR #41194](https://github.com/qgis/QGIS/pull/41194) |
| O QGIS não está usando o índice espacial do PostGIS na coluna de geografia | [#39453](https://github.com/qgis/QGIS/issues/39453) | [PR #41296](https://github.com/qgis/QGIS/pull/41296) | [PR #41301](https://github.com/qgis/QGIS/pull/41301) |
| Geopackage com campo DateTime (seleção temporal) se comporta de maneira diferente para renderização e tabela de atributos | [#41074](https://github.com/qgis/QGIS/issues/41074) | Análise do problema |  |
| Interrupção com camadas VRT usando funções de pixel em Python | [#41048](https://github.com/qgis/QGIS/issues/41048) | [GDAL PR 3424](https://github.com/OSGeo/gdal/pull/3424) | [GDAL Commit a2ed089](https://github.com/OSGeo/gdal/commit/a2ed0894b83e023e21a6dfa19fa399d0784b339a) |
| Nomes de camadas vazios ao adicionar camada raster do driver GDAL / OGCAPI | [#41428](https://github.com/qgis/QGIS/issues/41428) | [PR #41452](https://github.com/qgis/QGIS/pull/41452) | inadequado |
| GeoTIFF importado não está usando a extensão de dados para selecionar o SRC - NAD83 vs NAD83(CSRS) | [#41456](https://github.com/qgis/QGIS/issues/41456) | Inválido |  |
| Georreferenciador: corrigir interrupção em arquivos .points gerados por versões mais antigas do QGIS | não reportado | [PR #41480](https://github.com/qgis/QGIS/pull/41480) | N/A |
| Interrupção ao tentar carregar tiles vetoriais do mapa da comunidade ArcGIS | [#41401](https://github.com/qgis/QGIS/issues/41401) | [PR #41481](https://github.com/qgis/QGIS/pull/41481) | [PR #41516](https://github.com/qgis/QGIS/pull/41516) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Esta feição foi desenvolvida por [Even Rouault](http://www.spatialys.com/)
### Função: Correção de bugs por Julien Cabieces
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| Regressão na contagem de registros em visões | [#41188](https://github.com/qgis/QGIS/issues/41188) | Não será corrigido |  |
| Erros de estस्टोन (estouro) de inteiro criando e salvando camadas virtuais | [#40503](https://github.com/qgis/QGIS/issues/40503) | [PR #41332](https://github.com/qgis/QGIS/pull/41332) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| A Ferramenta de Vértice usa dados antigos em cache, resultando em dados corrompidos no banco de dados | [#40720](https://github.com/qgis/QGIS/issues/40720) | [PR #41357](https://github.com/qgis/QGIS/pull/41357) | [PR #41509](https://github.com/qgis/QGIS/pull/41509) |
| Metadados da camada WMS - a contagem para SRCs disponíveis não está correta | [#40318](https://github.com/qgis/QGIS/issues/40318) | [PR #41363](https://github.com/qgis/QGIS/pull/41363) |  |
| Variáveis de camada ausentes do algoritmo da Calculadora de campo no QGIS 3.16.1 | [#40255](https://github.com/qgis/QGIS/issues/40255) | [PR #41417](https://github.com/qgis/QGIS/pull/41417) | [PR #41510](https://github.com/qgis/QGIS/pull/41510)/ |
| O filtro não é aplicado em camadas duplicadas | [#40349](https://github.com/qgis/QGIS/issues/40349) | Comentários |  |
| Incapaz de salvar os resultados no banco de dados PostgreSQL ao iterar feições em algoritmos de processamento | [#39620](https://github.com/qgis/QGIS/issues/39620) | [PR #41446](https://github.com/qgis/QGIS/pull/41446) |  |
| Chamada Python fechada para \--processing.run(\'qgis:fieldcalculator\'\-- falha ao capturar divisão por zero | [#37737](https://github.com/qgis/QGIS/issues/37737) | Já fixo |  |
| O elemento de expressão não lista campos quando Apenas feições selecionadas está verificado | [#40055](https://github.com/qgis/QGIS/issues/40055) | [PR #41457](https://github.com/qgis/QGIS/pull/41457) | [PR #41511](https://github.com/qgis/QGIS/pull/41511) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces](https://oslandia.com/en/)
### Função: Correção de bugs por Nyall Dawson
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de backport para 3.16 (GitHub) |
| --- | --- | --- | --- |
| Corrigir o wrapper do elemento de edição de texto que exibe incorretamente a string \"NULL\" para o estado indeterminado | não reportado | [Commit fa91357](https://github.com/qgis/QGIS/commit/fa9135792574ff5dbbd1ab53d15faec3d190e3db) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| \[layouts\] Expor o contexto de expressão correto para elementos de formato de texto de tabela manual e de atributo | não reportado | [Commit f337271](https://github.com/qgis/QGIS/commit/f3372716060f2c1eecff46c99c999b66505504fc) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Corrigir erro incorreto ao salvar modificações de atributos em camadas com junções | não reportado | [Commit 01889d9](https://github.com/qgis/QGIS/commit/01889d96b22757028e62c156a945ae8b86e69a68) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Corrigir mensagem de erro JSON enganosa quando um formulário de atributo falha ao salvar as alterações | não reportado | [Commit fd657be](https://github.com/qgis/QGIS/commit/fd657bee96c2b58c035a69a71fd58d1cb409770e) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Corrigir configuração de projeto \"evitar artefatos de mosaico\" que não tem efeito no servidor | [#37679](https://github.com/qgis/QGIS/issues/37679) | [Commit 04d6ea9](https://github.com/qgis/QGIS/commit/04d6ea99b43fb8e426dc1cb31b2b7e913aca203c) | Não apropriado |
| Não interromper quando uma relação é criada onde os nomes de campo definidos na relação diferem em maiúsculas/minúsculas dos nomes de campo da camada | não reportado | [Commit 0f49cb9](https://github.com/qgis/QGIS/commit/0f49cb909732882e4c0b3ba26a6987fff95e29ea) | [Commit c708ca58](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Corrigir botões de adicionar/remover sem ícones em diálogos de criação de relacionamento | não reportado | [Commit 2e81dbc](https://github.com/qgis/QGIS/commit/2e81dbcc50e510afc9033be9a99bfcb2512f6fd9) | N/A |
| Corrigir a restauração de opções anteriores de criação de raster de algoritmo GDAL ao executar um algoritmo a partir do histórico de processamento | não reportado | [Commit 645397e](https://github.com/qgis/QGIS/commit/645397e83d88c124e8ca8faa46b304c2e74ec3e9) | [Commit c708ca5](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Corrigir a definição de que as opções atuais de perfil GDAL sobrescrevem temporariamente a definição de um dos perfis GDAL armazenados | [#41378](https://github.com/qgis/QGIS/issues/41378) | [Commit 7ff0187](https://github.com/qgis/QGIS/commit/7ff01871d0c72b92070aed3b66f95f7f268ce6e0) | [Commit c708ca58e](https://github.com/qgis/QGIS/commit/c708ca58e81734abed0193d596a451609edd295a) |
| Corrigir interrupção ao executar um modelo de arquivo através de qgis_process com a chave \--json | não reportado | [Commit ccd4fb6](https://github.com/qgis/QGIS/commit/ccd4fb67eb309a077e959df60c0d3556321453da) | [Commit 8bda37c](https://github.com/qgis/QGIS/commit/8bda37ca0f2b914fa5fe9916398a2d08c1ef774d) |
| Quando a tarefa de rotulagem leva muito tempo para renderizar, não limpe a tela do mapa entre o estado de renderização da camada concluída e o estado final | não reportado | [Commit 1beb1bd](https://github.com/qgis/QGIS/commit/1beb1bdc788ba64f826c54d3ab587fcc5289afb4) | N/A |
| Não realizar loop em todas as feições selecionadas várias vezes (uma vez por campo) quando o formulário de atributo for aberto | [#41366](https://github.com/qgis/QGIS/issues/41366) | [Commit c661359](https://github.com/qgis/QGIS/commit/c6613593c72ac0411417d5a9aacf0335d52c4e66) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Corrigir expressão de filtro de solicitação de feição incorreta gerada quando o renderizador baseado em regras usa uma regra NOT IN | não reportado | [Commit a895598](https://github.com/qgis/QGIS/commit/a89559879743242d2b7138c2d3d73179c380af97) | [Commit 5eec9e4](https://github.com/qgis/QGIS/commit/5eec9e42f3e4ddeb17f63a194df7a1f9ccb2e5e5) |
| Solicitar aos usuários campos de destino existentes para os campos de resultado Somar Comprimento de Linha e Contar Pontos em Polígonos ao executar no modo in-loco | [#39807](https://github.com/qgis/QGIS/issues/39807) | [Commit 12e8130](https://github.com/qgis/QGIS/commit/12e8130beb0836fe18bf741f5ad26bf599feb84f) | Não apropriado |
| Corrigir interrupção quando não houver camadas no projeto | não reportado | [Commit 039bc20](https://github.com/qgis/QGIS/commit/039bc202733d57e5daaa13d417eb78b2c072851d) | N/A |
| \[processing\] Corrigir exceção no filtro do localizador de algoritmos se um algoritmo não tiver um grupo definido | não reportado | [Commit 46dbd8b](https://github.com/qgis/QGIS/commit/46dbd8b2d6275256779c14938de7424ab1053d7a) | [Commit 7ef7b17](https://github.com/qgis/QGIS/commit/7ef7b17f2601bd8ee8f31dc5be7a69b90c89550f) |
| Expor métodos de reamostragem adicionais suportados pelo GDAL como opções para a reamostragem raster \"antecipada\" | [#40746](https://github.com/qgis/QGIS/issues/40746) | [Commit 13fbcd1c](https://github.com/qgis/QGIS/commit/13fbcd1cff3dfa31a7c592566de9d2f5be1cf965) | Não apropriado |
| \[processing\] Adicionar comandos à ferramenta qgis_process para habilitar ou desabilitar complementos a partir da linha de comando | [#41218](https://github.com/qgis/QGIS/issues/41218) | [Commit d140970](https://github.com/qgis/QGIS/commit/d1409703fbc1eff1c80cc0895e53e2764f332e92) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Corrigir transparência para camadas ImageServer adicionadas via navegador | [#41126](https://github.com/qgis/QGIS/issues/41126) | [Commit 9fb554f](https://github.com/qgis/QGIS/commit/9fb554fde0348c3a78aad6070c6c83986e5470ab) | Não apropriado |
| \[server\] Apenas ignorar quaisquer projetos corrompidos na página inicial, em vez de bloquear toda a página inicial | não reportado | [Commit e4a4b83](https://github.com/qgis/QGIS/commit/e4a4b832dff47e552271c8b024eb8105b88483cb) | Não apropriado |
| Atualizar automaticamente a tela do mapa e layouts se definido para um CRS de usuário e o usuário alterar essa definição de CRS | não reportado | [Commit ea57cfe](https://github.com/qgis/QGIS/commit/ea57cfea1ff4320b2bd6b7e6be5aea699bdeabe3) | Não apropriado |
| Não exibir linhas duplicadas de \"origem\"/\"caminho\" para arquivos locais | não reportado | [Commit 8aa9c6a](https://github.com/qgis/QGIS/commit/8aa9c6a142523aed85ce74d70b93c04553e13dc0) | N/A |
| Corrigir recuperação de resultados SQL de geopackages | [#40856](https://github.com/qgis/QGIS/issues/40856) | [Commit f65fe3d](https://github.com/qgis/QGIS/commit/f65fe3dbc95a7f38b24271e9fb979eed68823cff) |  |
| Não usar o campo de entrada como padrão para parâmetros de expressão opcionais | [#41063](https://github.com/qgis/QGIS/issues/41063) | [Commit 1fed902](https://github.com/qgis/QGIS/commit/1fed9020a21a3f3deb9cece03ebb533aeae8c6a2) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| \[layouts\] Sempre atualizar a etiqueta após alterações de texto | [#40203](https://github.com/qgis/QGIS/issues/40203) | [Commit 5d14c61](https://github.com/qgis/QGIS/commit/5d14c61f224e0f3621f701f96aa499ab355e1888) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Corrigir propriedades relacionadas apenas a símbolos de preenchimento (como filtros de anel) exibidas para símbolos de linha em alguns contextos. | [#33398](https://github.com/qgis/QGIS/issues/33398) | [Commit 9cba248](https://github.com/qgis/QGIS/commit/9cba2489bcde55ee6e072dc7690ff2401928c507) | Não apropriado |
| Garantir que o painel de estilo da camada seja atualizado ao alternar itens da legenda através do menu da árvore de camadas | [#40630](https://github.com/qgis/QGIS/issues/40630) | [Commit 457d661](https://github.com/qgis/QGIS/commit/457d6618ad6e9843b785854cf85ab5a0b815cd8c) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Corrigir renderização da camada de símbolo de marcador de Campo Vetorial quando o mapa estiver rotacionado | [#40916](https://github.com/qgis/QGIS/issues/40916) | [Commit 157bdca](https://github.com/qgis/QGIS/commit/157bdcab884dde6523e78897ec1a8618a26b6d06) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Corrigir camada de símbolo de linha de marcador que renderiza vértices para versões segmentadas de geometrias curvas em vez dos vértices reais | [#39750](https://github.com/qgis/QGIS/issues/39750) | [Commit 71090b0](https://github.com/qgis/QGIS/commit/71090b077f6968eef2c428d2de74c63c78f3f3a1) | [PR #41054](https://github.com/qgis/QGIS/pull/41054) |
| Corrigir a decoração da barra de escala que usa extensão de mapa incorreta ao restaurar um projeto | [#40748](https://github.com/qgis/QGIS/issues/40748) | [Commit f1ea5a9](https://github.com/qgis/QGIS/commit/f1ea5a9c560eaba6f3947cc8447d6f25226c2b5d) | [Commit 6b1e67d](https://github.com/qgis/QGIS/commit/6b1e67dd947e41359a7ad3d1a8f44ef1ec20b442) |
| Corrigir itens de menu de contexto de clique com o botão direito ausentes nos resultados de identificação para tipos de camada não vetoriais | não reportado | [Commit 176e972](https://github.com/qgis/QGIS/commit/176e9728c5ebb24f309369878664c2c49dc6eb16) | Não apropriado |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
