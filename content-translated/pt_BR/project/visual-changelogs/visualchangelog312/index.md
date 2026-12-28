---
HasBanner: false
draft: false
releaseDate: '2020-02-21'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.12
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.12{#changelog312 }
![image1](images/projects/dbf38cfe3b603e7e0b840336d39b399a1a46e52d.png)

Data de lançamento: 2020-02-21

Se você está em busca de novos recursos e de uma tonelada de correções de bugs, esta versão fará você sorrir de orelha a orelha! O QGIS 3.12 adiciona novos e ricos recursos a quase todas as partes do QGIS. Desde máscaras de etiquetas até um provedor nativo PG Raster, passando por novas e incríveis capacidades de camada de malha e muito, muito mais, esta versão tem algo para todos. Como sempre, gostaríamos de lembrar que o QGIS é um projeto de código aberto e, se puder, considere apoiar nosso trabalho por meio de doações, patrocínio ou contribuições para a documentação de código, website e assim por diante.

**Agradecimentos**

Nós gostaríamos de agradecer aos desenvolvedores, aos responsáveis pela documentação e pelos testes e a todos que doaram seu tempo e esforço (ou financiaram pessoas para fazer isso). Da comunidade QGIS nós esperamos que você goste deste lançamento! Se você desejar doar seu tempo, dinheiro ou se envolver para fazer o QGIS ainda mais incrível, por favor dê uma olhada em `qgis.org <https://qgis.org>`__ e dê uma mão!

QGIS é suportado por doadores e participadores. Uma lista atual de doadores que tem feito largas contribuições financeiras e pequenas para o projeto pode ser visto em outra lista de doadores. Se você gostaria de começar um projeto oficial de patrocinador, por favor visite nossa página de patrocínio para mais detalhes. Patrocinando QGIS nos ajuda a financiar nossas seis reuniões mensais de desenvolvedores, mantém a infraestrutura do projeto e financiar esforços de correção de bug. Uma lista completa atual de patrocinadores é fornecido abaixo - nosso grande obrigado para todos os nossos patrocinadores!

{{<fund type="active" >}}

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - na verdade, queremos encorajar pessoas a usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Ferramentas de mapa
### Recurso: QgsMapLayerAction: adicionar entrada no menu de contexto da legenda para ação na seleção
Uma nova entrada de menu (Ações na seleção) é adicionada ao menu de contexto da árvore de camadas. Ela é exibida apenas quando necessário (a camada possui seleção e as ações podem ser executadas na camada fornecida).

![imageQ1](https://user-images.githubusercontent.com/127259/74035907-7f334580-49bb-11ea-8d2d-b99eaa10aa89.png)

Este recurso foi desenvolvido por [Denis Rouzaud](https://api.github.com/users/3nids)
### Recurso: Mostrar distância da posição de bloqueio do GPS até o cursor atual
Quando um dispositivo GPS estiver conectado, sempre que o usuário mover o cursor sobre a tela, uma mensagem de status ao vivo exibirá a distância e a atitude do cursor até a posição de correção do GPS.

As configurações de distância e atitude do projeto são respeitadas nesta exibição.

![Peek 2020-01-14 16-06](https://user-images.githubusercontent.com/1829991/72318360-cd6c6600-36e7-11ea-9f2d-9a47d8772623.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar configuração de formato para exibir atitudes angulares em projetos
A aba Configuração - Opções - Ferramentas de Mapa contém uma nova configuração para controlar o formato padrão a ser usado para exibir atitudes angulares para projetos recém-criados. Sempre que um novo projeto for criado, ele herdará essa configuração padrão.

O diálogo de Propriedades do Projeto também possui uma nova configuração para o formato de atitude específico do projeto.

A intenção é que, sempre que as atitudes angulares forem exibidas no QGIS, elas sejam formatadas usando as configurações de formato de atitude do projeto atual.

Também inclui muitas adições legais à API, fornecendo um local estável e fácil de descobrir para definir e recuperar configurações como o formato de atitude.

![Peek 2020-01-09 11-08](https://user-images.githubusercontent.com/1829991/72029046-5fcbce80-32d0-11ea-8571-0ae8fa8e3bb0.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
## Interfaçe de usuário
### Recurso: Desmarcar tabelas ao adicionar dados do PostgreSQL após o botão de adicionar ser clicado.
Ao adicionar dados do PostgreSQL no Gerenciador de Fonte de Dados após pressionar o botão de adicionar, o QGIS deve desmarcar as tabelas selecionadas anteriormente.

Este recurso foi financiado por [Kartoza](http://kartoza.com/)

Este recurso foi desenvolvido por [Samweli Mwakisambwe](http://samweli.github.io/)
### Recurso: Mostrar a distância total de deslocamento e a atitude na barra de status
Adicionamos a distância total de deslocamento e a atitude na barra de status durante as operações de deslocamento da tela. Permite que os usuários saibam exatamente quão longe (e em qual direção) arrastaram o mapa.

![image5](images/entries/48c75d20d3805af3dad8c7faae3c3786a8f6fed0.gif)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Nova opção para definir o formato de arquivo de projeto padrão (qgs/qgz)
Isto adiciona uma nova opção global para definir o formato de arquivo de projeto preferido

![imageQ2](https://user-images.githubusercontent.com/127259/72597971-2bc75d80-390f-11ea-84af-7f2c25d5568a.png)

Esta feição foi financiada por fundação GEM

Este recurso foi desenvolvido por [Denis Rouzaud](https://api.github.com/users/3nids)
### Recurso: Corrigir diálogo de atributos inválidos ao copiar para outra camada
É possível copiar feições de uma camada para outra. Se houver os mesmos campos na camada de destino, os atributos para eles serão obtidos da feição original. Caso contrário, o valor padrão é obtido. Caso contrário, o novo atributo será nulo.

Se a camada de destino possuir restrições nos campos, elas devem ser atendidas agora ou desconsideradas propositalmente. Mas não apenas copiadas como inválidas, como acontecia antigamente.

É por isso que agora os atributos são verificados em relação às restrições. E para todas as feições inválidas, um diálogo aparece.

![copydialog2](https://user-images.githubusercontent.com/28384354/72243171-7e410b00-35eb-11ea-8903-11bd56cd9da6.gif)

E ao colar apenas uma feição, as opções são reduzidas:

![copypastesingle](https://user-images.githubusercontent.com/28384354/72243125-5ce01f00-35eb-11ea-897e-0bccdcf083d7.png)

Este recurso foi desenvolvido por [signedav](https://api.github.com/users/signedav)
### Recurso: Permitir soltar uma camada de mapa da árvore de camadas em um elemento de seleção de projeção
\...para definir a projeção para corresponder àquela camada. Apenas um pequeno atalho para economizar tempo!

![Peek 2019-12-20 11-27](https://user-images.githubusercontent.com/1829991/71222288-b7070080-231b-11ea-89f4-af856dece4c3.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Calculadora raster do Processamento: adicionar botões ausentes e validar
Adicionar botões ausentes para ABS/MIN/MAX e validar expressão.

![image10](https://user-images.githubusercontent.com/142164/68952420-1bd0b780-07c0-11ea-88d1-2ad0a8b5591e.gif)

Este recurso foi desenvolvido por Alessandro Pasotti
## Simbologia
### Recurso: Animação de rastreamento vetorial e linhas de fluxo para camada de malha
O renderizador vetorial de malha agora pode visualizar linhas de fluxo e partículas sobre o modo \"seta\" existente.

![image11](images/entries/5b772e74d433e766b50023cd107aad9cb1d68de6.webp)

Este recurso foi financiado por [TUFLOW](http://www.tuflow.com)

Este recurso foi desenvolvido por [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Recurso: Mascaramento seletivo
Um novo recurso de renderização avançada foi adicionado: mascaramento seletivo. Ele permite a definição de áreas de \'máscaras\' ao redor de etiquetas ou marcadores de pontos. Essas máscaras irão \"desenhar-menos\" apenas algumas camadas de símbolos de outras camadas abaixo, escolhidas pelo usuário.

![image12](https://user-images.githubusercontent.com/1618556/62111873-d68c8680-b2b1-11e9-8cd4-19077f99a8ff.gif)

Este recurso foi financiado por [QGIS.CH e outros através de uma campanha de cofinanciamento](https://oslandia.com/en/offre-qgis/selective-masking/)

Este recurso foi desenvolvido por [Hugo Mercier (Oslandia)](https://www.oslandia.com)
### Recurso: Quando a rotação em graus decimais falhar ao avaliar, recorrer ao valor estático
A legenda finalmente também funciona bem com rotação definida por dados. O QGIS já podia aplicar rotação definida por dados a símbolos e camadas de símbolos individuais, mas isso resultava em uma legenda quebrada. A rotação de símbolos (e partes de símbolos definidas em camadas de símbolos) na legenda agora pode ser controlada alterando os valores padrão ao lado das propriedades definidas por dados.

O comportamento antigo era sempre retornar a 0 em caso de falha na expressão. O que tornava difícil criar uma legenda adequada em alguns casos.

p.ex., se você tivesse duas camadas de símbolos com as seguintes expressões para sua rotação

    "orientation"
    
And

    90 + "orientation"
    
que seriam duas camadas de símbolos ortogonais (p.ex., denotando um ângulo reto), rotacionadas por um campo de orientação.

Agora na legenda (e pré-visualização do símbolo), ambas as camadas seriam mostradas com uma rotação de 0, porque não há feição associada a uma orientação de campo.

O novo comportamento é recorrer aos valores estáticos configurados, o que torna muito intuitivo configurar a legenda para esses casos.

**Antes**

![Peek 2019-12-08 09-18](https://user-images.githubusercontent.com/588407/70386652-acec1600-199b-11ea-8457-f9dd54c84272.gif)

**Depois**

![Peek 2019-12-08 09-16](https://user-images.githubusercontent.com/588407/70386651-acec1600-199b-11ea-8ce2-27798aec38a7.gif)

Este recurso foi desenvolvido por [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Recurso: Adicionar contagem de pontos baseada em densidade para o preenchimento de marcador aleatório
Este recurso adiciona um método de contagem de pontos baseado em densidade ao novo preenchimento de marcador aleatório.

![image15](https://user-images.githubusercontent.com/1728657/67672096-c2881c00-f9a9-11e9-8394-d73505d05309.gif)

Esse recurso foi desenvolvido por Mathieu Pellerin
### Recurso: Tipo de camada de símbolo de preenchimento de marcador aleatório
Este recurso adiciona um novo tipo de camada de símbolo de preenchimento \"Preenchimento de marcador aleatório\". Ele permite que feições poligonais sejam renderizadas usando um símbolo de marcador colocado em locais aleatórios dentro da fronteira do polígono.

As opções incluem:
- número de símbolos de marcador a serem renderizados para o polígono
- se os marcadores renderizados perto das bordas dos polígonos devem ser recortados para a fronteira do polígono ou não
- uma semente de número aleatório opcional, para fornecer posicionamento consistente de marcadores sempre que os mapas forem atualizados (também permite que o posicionamento aleatório funcione bem com o QGIS Server e renderização baseada em mosaico)

![image16](https://user-images.githubusercontent.com/1829991/66734145-51267480-eea5-11e9-9e0a-3bfeee15f976.png)

Este recurso foi financiado por [SLYR](https://north-road.com/slyr/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Adicionar opção para definir a cor para renderizar pixels nodata em camadas raster
Permite que pixels nodata raster sejam coloridos em uma cor específica (não transparente). Projetado para corresponder à opção \"Exibir valor de fundo\" do ArcMap.

![image17](https://user-images.githubusercontent.com/1728657/64846100-f4c9fe00-d635-11e9-8acb-367ad2dd2915.png)

Este recurso foi financiado por [SLYR](https://north-road.com/slyr/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
## Rótulo
### Recurso: Permitir excluir posição de etiqueta personalizada
Adicionamos uma nova opção para excluir a posição da etiqueta personalizada pressionando a tecla DEL ao mover a etiqueta.

![image18](images/entries/e8064c56705b7a74befa85e8a34e7b7311626f0a.gif)

Este recurso foi desenvolvido por [Denis Rouzaud](https://www.opengis.ch)
## Diagramas
### Recurso: Suporte a efeito de pintura para renderizador de diagrama
este novo recurso permite que diagramas usem efeitos de pintura, incluindo sombras projetadas, desfoques externos, etc\...

![image19](images/entries/37d0a22707eca463e5aba7c0a349b2d8029fb823.gif)

Este recurso foi financiado por [SLYR](https://north-road.com/slyr/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Novo tipo de diagrama \"barras empilhadas\"
Com este novo recurso, os usuários terão a possibilidade de criar barras empilhadas de cores variadas para cada atributo umas sobre as outras, vertical ou horizontalmente. Projetado para corresponder à opção de renderizador de gráfico \"Empilhado\" disponível no ArcGIS.

![image20](images/entries/933c25cf0cd8997e177eee809b4fa26462b6d8c2.webp)

Este recurso foi financiado por [SLYR](https://north-road.com/slyr/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Opção de espaçamento para diagramas de gráficos de barras de camada vetorial
Permite o espaçamento controlado pelo usuário entre cada barra no gráfico.

![image21](images/entries/7906ea6467d1d5ea19550ce1711fcc277df709a0.webp)

Este recurso foi financiado por [SLYR](https://north-road.com/slyr/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Nova opção para controlar a direção angular do diagrama de pizza
Este recurso permite controlar se as seções são renderizadas em sentido horário ou anti-horário.

![image22](images/entries/c2484d36648c335d16d1e3a45ac1a132ca2baafe.webp)

Este recurso foi financiado por [SLYR](https://north-road.com/slyr/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
## Renderização
### Recurso: Botões Reproduzir/Parar para reprodução da camada de malha
É possível alternar os quadros de tempo dos conjuntos de dados da camada de malha pelo botão reproduzir/parar. A configuração de reprodução pode ser ajustada no diálogo de configuração de tempo.

![image23](images/entries/4799685965addef6ca2c788d82eea77e67e2f1f3.webp)

Este recurso foi financiado por [Lutra Consulting](http://www.lutraconsulting.co.uk)

Este recurso foi desenvolvido por [Lutra Consulting](http://www.lutraconsulting.co.uk)
### Recurso: Amostragem em tempo real de dados definidos em faces para vértices (Camada de malha)
Para conjuntos de dados definidos em faces, pode-se escolher interpolar dados para vértices com o método de média de vizinhos. Quando nenhum método de interpolação de dados é escolhido, cada pixel em uma única face tem um único valor/cor. Com dados em vértices, a renderização de cada pixel é interpolada a partir dos valores nos vértices, tornando as figuras mais suaves.

Use o painel de estilização de contornos de malha para alternar entre os métodos de interpolação de dados.

![image24](images/entries/c9c38ee8c59693b2971ab6269db22681a61002a1.webp)

Este recurso foi financiado pelo [Ministério Austríaco de Agricultura, Silvicultura, Meio Ambiente e Gestão de Água](https://www.bmlfuw.gv.at)

Este recurso foi desenvolvido por [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Recurso: Suporte ao Tempo de Referência de Malha
Para vários tipos de conjuntos de dados, por exemplo, GRIB e NetCDF, o tempo de referência no diálogo de configurações de tempo do QGIS é pré-preenchido a partir dos dados brutos e não precisa ser definido manualmente. Também corrigimos vários bugs relacionados à análise de tempo, portanto no QGIS 3.12 deve ser possível formatar e exibir seu tempo em gráficos/animações da maneira correta:
- Se houver uma referência de tempo válida fornecida com os grupos de conjuntos de dados, essa referência de tempo será usada para exibir o tempo (usando o tempo absoluto).
- Se nenhuma referência de tempo for fornecida, o tempo será exibido usando o tempo relativo, e uma referência de tempo poderá ser definida pelo usuário para exibir o tempo absoluto.
- Quando nenhuma referência de tempo é fornecida, a padrão é a data atual + hora definida como 00:00:00.

Um botão é adicionado para recarregar a referência de tempo fornecida com os grupos de conjuntos de dados, se necessário.

Também adiciona um novo recurso para permitir que o usuário defina a unidade de tempo do provedor com uma caixa de combinação se essa unidade de tempo for diferente de horas.

![imageQ3](https://user-images.githubusercontent.com/7416892/70955568-bb939680-2047-11ea-9857-8aba122e43dd.png)

Este recurso foi financiado por [TUFLOW](http://www.tuflow.com)

Este recurso foi desenvolvido por [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
## Feições 3D
### Recurso: Renderizador de Terreno de Camada de Malha 3D
É possível renderizar a camada de malha na visão 3D como terreno.

O usuário pode escolher ativar/desativar triângulos suaves e malha de aramado. É possível escolher a largura da linha e a cor da linha da malha de aramado, alterar a escala vertical e escolher o estilo da renderização (cor única ou sombreamento de gradiente de cores).

Existem duas entradas para renderizar a camada de malha na visão 3D :
- escolher a malha como o terreno no elemento de configuração
- ativar a visão 3D nas propriedades da camada.

O usuário pode escolher estas configurações:
- ativar/desativar triângulos suaves
- ativar/desativar malha de aramado
- escolher a largura da linha e a cor da linha da malha de aramado
- alterar a escala vertical
- escolher o estilo da renderização: cor única ou sombreamento de gradiente de cores
- definir o sombreamento de gradiente de cores como para a camada raster

Por enquanto, a malha pode ser renderizada como TIN, mas a renderização de conjuntos de dados não é suportada. No entanto, a infraestrutura está adaptada para uma futura rodada de trabalho.

![mesh3dsettings](https://user-images.githubusercontent.com/7416892/72482783-41d10300-37d5-11ea-9a21-8f906abcb14a.gif)

![image27](images/entries/f19c25acbd1eb462cdc0365d3af3f706c1b4d2fe.gif)

Este recurso foi financiado por [TUFLOW](http://www.tuflow.com)

Este recurso foi desenvolvido por [Vincent Cloarec (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Recurso: Carregar dados de camada vetorial 3D em segundo plano + mosaico
Isso adiciona suporte para carregamento em segundo plano de dados de camadas vetoriais em visões de mapa 3D. Até agora, o carregamento (e tesselação) congelava a GUI completamente - isso podia levar muitos segundos dependendo da complexidade dos dados de entrada.

O renderizador de camada vetorial básico e o renderizador baseado em regras foram convertidos para usar QgsChunkedEntity, que já é usado para renderização de terreno. Existem mais duas melhorias além do desbloqueio da GUI:
- o processo de carregamento é multi-thread em vez de usar apenas um único núcleo
- o carregamento é feito em mosaicos - portanto, é possível ver os mosaicos com dados 3D aparecendo enquanto outros dados ainda estão sendo carregados

Há uma nova opção de configuração na aba 3D de camadas vetoriais - ela determina quão profundo será a árvore quadrática (quadtree). Por exemplo, um nível de zoom significa que haverá um único mosaico para toda a camada. Três níveis de zoom significam que haverá 16 mosaicos no nível da folha (cada nível de zoom extra multiplica isso por 4, então limitei a GUI a no máximo 8 níveis, o que fornece ~16 mil mosaicos, o que já é muito).

Como a árvore quadrática de mosaicos de uma camada vetorial é preenchida: todos os nós internos da árvore estão vazios e, portanto, a cena de mapa 3D tenta substituí-los imediatamente por seus filhos - isso continua até que os nós folhas sejam alcançados. Apenas os nós no nível da folha contêm dados atualmente. Isso pode mudar no futuro quando introduzirmos estratégias mais elaboradas - por exemplo, os nós internos podem conter uma pequena porcentagem de feições dos nós filhos (isso nos permitiria mostrar algo enquanto ampliamos muito para fora, sem exigir o carregamento de todos os dados).

Para fins de depuração, há também uma nova opção de configuração "mostrar caixas delimitadoras". Isso permite que você veja a caixa delimitadora de cada mosaico (especialmente útil se houver algum problema com mosaicos não aparecendo quando deveriam).

Esta feição foi financiada por subsídio QGIS.org.

Este recurso foi desenvolvido por [Martin Dobias](https://api.github.com/users/wonder-sk)
## Layouts de Impressão
### Recurso: Permitir arrastar e soltar imagens em layouts de mapa
Este novo recurso permite ao usuário, p.ex., arrastar um svg de um explorador de arquivos para o layout para criar um novo item de imagem contendo essa imagem svg.

![image28](images/entries/21b9f2fba7bf1576f794410fd238ef7553154d53.gif)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Novo tipo de item de layout: tabelas fixas criadas manualmente
Este novo tipo de item permite a criação de tabelas com conteúdos inseridos manualmente pelos usuários (ou seja, no estilo de planilha) para que os usuários possam criar tabelas totalmente personalizadas. Suporta controle de conteúdos de células personalizados, cores de primeiro plano e de fundo (e em breve, alturas predefinidas de linhas e colunas). Um novo diálogo de design de tabela foi adicionado, o qual permite a personalização dessas tabelas.

![image29](images/entries/95cfa9a8c44fb0141474d80e4b3a5e7f98352e70.webp)

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar controle do usuário sobre formatos numéricos da barra de escala
Agora você tem a opção de controlar o formato numérico usado por uma barra de escala de layout.

Você pode gerenciar todas as propriedades de formatação para os números nas barras de escala, incluindo se deseja um separador de milhares, casas decimais, notação científica, etc. Muito útil no caso de fazer mapas para públicos fora da localidade atual do QGIS, ou quando você simplesmente prefere variar o estilo dos padrões locais (p.ex., adicionar separadores de milhares quando o padrão local for ocultá-los).

![image30](images/entries/99c97baaee3e5930bca0cb63db1391b6fd49b34f.gif)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Permitir que tabelas de atributos de layout sejam estilizadas usando as cores de primeiro plano e de fundo de estilos condicionais correspondentes
Quando a nova opção "Aplicar cores de estilo condicional da camada" estiver habilitada nas configurações da tabela de atributos do layout, quaisquer regras de estilo condicional presentes na camada serão aplicadas dentro da tabela de atributos do layout (apenas cores de primeiro plano e de fundo, por enquanto!).

![image31](images/entries/baded0d05539439d58e6df5a8f24157293cf8022.gif)

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar caixa de pesquisa ao gerenciador de layout
Permite filtrar a lista de layouts em um projeto por nome, prático quando um projeto tem muitos layouts..!

![image32](images/entries/fb510c6c079d55dab2dd22f02c7c5355b317ac47.webp)

Esta funcionalidade foi desenvolvida por Nyall Dawson
## Expressões
### Recurso: Tags de pesquisa para funções
Tags em funções de expressão estática para torná-las mais recuperáveis. Funções como array_to_string são listadas quando o usuário insere "split" ou "convert" ou - como antes - parte do nome da função.

![image33](images/entries/689a669fe84721d7574aba7e595e019a9936f0b9.gif)

Este recurso foi financiado por [SwissTierras-Colombia](https://www.proadmintierra.info)

Este recurso foi desenvolvido por [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Recurso: Listar valores de camada referenciada
Quando um campo é RelationReference, ValueRelation e ValueMap, há a possibilidade não apenas de mostrar os valores da camada atual, mas também os valores possíveis na camada referenciada / possibilidades configuradas.

![image34](images/entries/394c762c41e71764d9be397b718252eddb2dbd3e.gif)

Este recurso foi financiado por [SwissTierras-Colombia](https://www.proadmintierra.info)

Este recurso foi desenvolvido por [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Recurso: Novas expressões
- `is_empty(geom)`, verificar se uma geometria é vazia (geometria que não contém coordenadas)
- `is_empty_or_null(geom)`, verificar se uma geometria é vazia ou NUL[A/O] (não possui geometria)
- `hash`, funções de hash criptográficas usando [QCryptographicHash](https://doc.qt.io/qt-5/qcryptographichash.html). O caso de uso é o mesmo que o PgCrypto, mas no lado do cliente para todos os formatos suportados.

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
### Recurso: Novo Algoritmo \"Renomear campo da tabela\"
Aceita uma camada de entrada, um campo existente e um novo nome para o campo, e gera uma nova camada com o campo selecionado renomeado.

Embora esse resultado também possa ser alcançado com o Algoritmo Refatorar Campos, o Refatorar Campos não é particularmente amigável a modelos. Ele depende de uma estrutura de tabela constante e fixa, e não pode se adaptar a tabelas de entrada com diferentes estruturas de campos.

Em contraste, este simples Algoritmo Renomear Campo se adapta perfeitamente ao uso em modelos, pois ele opera em um único campo e deixa todos os outros campos intactos.

![image35](images/entries/c01edc8ee51dff2b4df8f825e0dcaf27940e4aba.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Expressões armazenadas
- Armazenar expressões de usuário
- Limpar ícone/ação do editor

![expression-storage-opt](https://user-images.githubusercontent.com/142164/70983414-faae0000-20b8-11ea-9f25-14b338d4c680.gif)

Veja também o QEP <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/135>

Este recurso foi financiado por [Salvatore Fiandaca](https://pigrecoinfinito.com/2019/12/14/field-calc-di-qgis-save-expressions-crowdfunding/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Recurso: Listar valores de camadas referenciadas no Construtor de Expressões
Quando um campo é RelationReference, ValueRelation e ValueMap, há a possibilidade não apenas de mostrar os valores da camada atual, mas também os valores possíveis na camada referenciada / possibilidades configuradas.

*age* é um ValueMap, *species* é um ValueRelation e *island_id* é um RelationReference

![uniquevalues](https://user-images.githubusercontent.com/28384354/70978774-ab63d180-20b0-11ea-901b-d51d44fa8fa4.gif)

No exemplo temos as pessoas:
- *George (em Cuba, na faixa dos vinte anos, humano) Paul (no Vietnã, na faixa dos trinta anos, humano) Ringo (na Venezuela, na faixa dos quarenta anos, gato) John (no Vietnã também, na faixa dos quarenta anos, tabela)*
- E as entradas na camada de país são *URSS, Cuba, Vietnã, Birmânia, Venezuela, Coreia do Norte*

Este recurso foi desenvolvido por [signedav](https://api.github.com/users/signedav)
### Recurso: Adicionar funções de expressão para conversão para/de wkb
- `geom_from_wkb( geom_to_wkb( make_point(4,5) ) ) → um objeto de geometria de ponto` Retorna uma geometria criada a partir de uma representação Well-Known Binary (WKB).
- `geom_to_wkb( $geometry ) → blob binário contendo um objeto de geometria` Retorna a representação Well-Known Binary (WKB) de uma geometria como um blob binário.

Adiciona geom_from_wkb e geom_to_wkb, que espelham as funções existentes geom_from_wkt/geom_to_wkt, mas para representações WKB de geometrias.

Desde o QGIS 3.6, temos bom suporte para valores de blob binários em expressões e valores de campos, então adicionar essas funções permite que os usuários trabalhem com campos de blob binários contendo representações WKB de geometrias (p.ex. com um gerador de geometria mostrando as geometrias codificadas)

Este recurso foi financiado por [SLYR](https://north-road.com/slyr/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: expressão is_valid
`is_valid(geom_from_wkt('LINESTRING(0 0, 1 1, 2 2, 0 0)')) → true` Retorna verdadeiro se uma geometria for válida; se estiver bem formada em 2D de acordo com as regras do OGC

Adiciona uma função is_valid às expressões, que reutiliza o is_valid do GEOS e retorna verdadeiro se uma geometria for válida; se estiver bem formada em 2D de acordo com as regras do OGC.

Este recurso foi desenvolvido por Pete King
### Feição: Adicionar função de expressão datetime_from_epoch (ms desde a época)
`datetime_from_epoch(1483225200000) → 2017-01-01T00:00:00` Retorna uma data e hora cuja data e hora são o número de milissegundos, msecs, que se passaram desde 1970-01-01T00:00:00.000, Tempo Universal Coordenado (Qt.UTC), e convertido para Qt.LocalTime.

Este recurso foi desenvolvido por Richard Duivenvoorde
### Recurso: rotacionar() expressão da função
`rotate($geometry, 45, make_point(4, 5)) → geometria rotacionada em 45 graus no sentido horário em torno do ponto (4, 5)` Retorna uma versão rotacionada de uma geometria. Os cálculos estão no Sistema de Referência Espacial desta geometria.

Este recurso foi desenvolvido por Raymond Nijssen, Nyall Dawson
### Recurso: permitir definir semente (seed) em funções aleatórias
- `rand(10, 80, 1) → 30` Retorna um inteiro aleatório dentro do intervalo especificado pelo argumento de mínimo e máximo (inclusivo). Se uma semente for fornecida, o valor retornado será sempre o mesmo, dependendo da semente.
- `randf(10, 80, 1) → 19.37136508087729` Retorna um ponto flutuante aleatório dentro do intervalo especificado pelo argumento de mínimo e máximo (inclusivo). Se uma semente for fornecida, o valor retornado será sempre o mesmo, dependendo da semente.

Este recurso adiciona um parâmetro opcional de semente às funções rand() e randf(). Isso é muito útil se você deseja que o resultado seja determinístico, por exemplo, para atribuir cores aleatórias, mas fixas, às feições. Usar color_hsb(rand(0,360,\$id),50,50), por exemplo, produz sempre a mesma cor para a mesma feição. Também melhoramos a função rand(), que não funcionava para valores altos (acima de 32000), usando o QRandomGenerator do Qt em vez de qrand (que parece ter sido descontinuado no Qt 5.11).

Este recurso foi desenvolvido por olivierdalang
### Recurso: Suporte a idioma para format_date() e to\_{date,datetime,time}()
- `format_date('2012-05-15','d MMMM yyyy','fr') → '15 mai 2012'`
- `format_date('2012-05-15','d MMMM yyyy','it') → '15 maggio 2012'`
- `format_date('2012-05-15','d MMMM yyyy','en') → '15 May 2012'` Formata um tipo de data ou string em um formato de string personalizado. Usa strings de formato de data/hora do Qt. Consulte QDateTime::toString.

Por padrão, essas expressões usam a localidade da aplicação. A adição de um parâmetro de idioma opcional permite o manuseio de datas que não corresponderiam a essa localidade padrão (digamos, p.ex., um sistema em inglês executando o QGIS tentando transformar uma string formatada em francês em um objeto de data).

Esse recurso foi desenvolvido por Mathieu Pellerin
## Digitalização
### Recurso: Editar atributos inválidos ao copiar/colar para outra camada
Ao copiar e colar feições de uma camada para outra, caso haja restrições (p.ex. não nulo) na camada de destino que não possam ser cumpridas automaticamente por valores padrão, um diálogo aparece para corrigir os atributos inválidos ou desconsiderar as restrições intencionalmente.

![image38](images/entries/5bd43dd39955e37ace130038b968550c6fa260c5.gif)

Este recurso foi financiado por [Amt für Wald und Wild Zug](https://www.zg.ch/behoerden/direktion-des-innern/wald-und-wild)

Este recurso foi desenvolvido por [David Signer (OPENGIS.ch)](http://www.opengis.ch)
### Recurso: Paralelização de cache de aderência (snapping)
Na versão anterior do QGIS, o cache do índice de aderência era construído sequencialmente e você tinha que esperar todas as suas camadas serem indexadas antes de iniciar a edição. Graças ao programa de subsídios QGIS.org, o QGIS agora constrói o cache do índice de aderência em paralelo para cada camada, acelerando todo o processo. A aderência também foi flexibilizada, o que significa que você não precisa esperar o cache estar completo, você pode começar a editar e as informações de aderência aparecerão assim que estiverem prontas.

![image39](images/entries/d77958db7175267448d9b94950532dee8b90145c.webp)

Este recurso foi financiado por [QGIS.org](https://qgis.org)

Este recurso foi desenvolvido por [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
## Gestão de dados
### Funcionalidade: Melhorias no exportador DXF
Fizemos uma reformulação do processo de exportação DXF. Isso consolida o processo de exportação e oferece novos recursos.
- Os estilos de geometrias são exportados e blocos são usados
- A coordenada Z de geometrias 3D é preservada
- Os rótulos são exportados respeitando seus pontos de ancoragem e configurações de alinhamento horizontal e vertical ou quadrante

Todo o processo de exportação DXF também foi preparado para ser executado em uma thread. Com isso em vigor, está agora a apenas um passo de ser enviado para segundo plano, permitir o cancelamento de um processo de exportação em andamento ou ser exposto como um algoritmo de processamento.

Este recurso foi financiado por [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-1262910-DE.html)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Formulários e Widgets
### Recurso: Criar feição geométrica a partir do editor de relação
Adicionamos a capacidade de adicionar uma nova feição e digitalizar sua geometria diretamente de dentro do elemento do editor de relações. Agora é mais fácil adicionar uma feição geométrica relacionada à sua feição pai exibida no momento.

![image40](images/entries/fe03aefab87464e54b70569e6d05ad09a1b8fae5.gif)

Este recurso foi financiado pelo [grupo de usuários QWAT](http://qwat.org/about/)

Este recurso foi desenvolvido por [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Recurso: Melhorar o diálogo de seleção de feições
A partir do elemento editor de relações, você pode vincular sua feição exibida atualmente com feições existentes. O diálogo de seleção de feições permite que você escolha essas feições. Graças ao grupo de usuários QWAT, a seleção de feições agora é compartilhada com a da tela, facilitando a localização e escolha da feição que você deseja vincular. Também adicionamos a capacidade de filtrar as feições exibidas (selecionadas, visíveis no mapa, correspondentes a uma expressão...) reutilizando os mesmos elementos já existentes no formulário de atributos.

![image41](images/entries/a65364e6a48857a8720643c41a3cb17461d9e16a.gif)

Este recurso foi financiado pelo [grupo de usuários QWAT](http://qwat.org/about/)

Este recurso foi desenvolvido por [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Recurso: Melhorias de UX no designer de formulários de arrastar e soltar
O designer de formulários de arrastar e soltar recebeu algumas melhorias legais de UX
- As duas listas (campos disponíveis e árvore de layout) agora estão sincronizadas: sempre que você seleciona uma entrada em uma lista, o item correspondente é selecionado na outra.
- Diálogos de configuração ocultos (sob duplo-clique) foram trazidos para o painel direito

![image42](images/entries/5f47cb6311a9bffef94128a703719d709deb995a.gif)

Esta feição foi financiada por QGIS.org bugfixing

Este recurso foi desenvolvido por [Denis Rouzaud, OPENGIS.ch](https://opengis.ch)
## Camada legenda
### Recurso: Suporte para exibir gráficos de legenda WMTS na árvore de camadas
Adicionamos suporte para exibir gráficos de legenda WMTS diretamente na árvore de camadas, como já é o caso com gráficos de legenda WMS.

Exemplo:

![imageQ4](https://user-images.githubusercontent.com/1298852/72462785-33351c80-37d2-11ea-98f2-ce0d5221e1f5.png)

Exemplo de caso de uso: <https://wmts10.geo.admin.ch/EPSG/2056/1.0.0/WMTSCapabilities.xml>

Este recurso foi desenvolvido por [Sandro Mani](https://api.github.com/users/manisandro)
## Ferramenta de anáilise
### Recurso: Exportação suave de contornos de camada de malha
Um novo algoritmo na API da biblioteca de análise do QGIS para exportar diretamente linhas de contorno e polígonos é adicionado. O método não se baseia em algoritmos GDAL, mas usa diretamente métodos de interpolação de malha triangular da camada de malha. Ele é rápido e possui formas suaves, correspondendo às imagens renderizadas do QGIS. Você pode testar o novo algoritmo de processamento na caixa de ferramentas de processamento Crayfish.

![image44](images/entries/044ad55bfb4287026b4e002c46c8687093488d22.webp)

Este recurso foi financiado pelo [Ministério Austríaco de Agricultura, Silvicultura, Meio Ambiente e Gestão de Água](https://www.bmlfuw.gv.at)

Este recurso foi desenvolvido por [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Recurso: Suporte a conjuntos de dados definidos em faces na Calculadora de malha do QGIS
Você pode usar a calculadora de malha para todos os tipos de conjuntos de dados, definidos em faces e vértices. Além disso, permite que os usuários armazenem o resultado da calculadora de malha sob um nome ou formato diferente. Isso permite, por exemplo, trabalhar com dados FLO-2D ou HEC-RAS na calculadora de malha do QGIS

![image45](images/entries/044d52fe937887854583ecfdc551e73eafb94a41.webp)

Este recurso foi financiado pelo [Ministério Austríaco de Agricultura, Silvicultura, Meio Ambiente e Gestão de Água](https://www.bmlfuw.gv.at)

Este recurso foi desenvolvido por [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
## Processamento
### Recurso: Empacotar novas camadas em um GeoPackage existente
Melhoramos o algoritmo de processamento *empacotar camadas* existente para poder adicionar novas camadas a GeoPackages existentes. Tudo o que você precisa fazer para aproveitar isso é desativar o parâmetro SOBRESCREVER e especificar um GeoPackage existente.

![image46](images/entries/35d87f4826aad132de4a0b99ac7c775f6aa9b029.webp)

Este recurso foi financiado por [BikePlan](https://www.bikeplan.ch/)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
### Recurso: Lógica difusa - Raster difuso (pertinência linear)
O algoritmo Raster difuso (pertinência linear) é uma implementação nativa de um algoritmo de lógica difusa. Ele transforma um raster de entrada em um raster difuso e, assim, atribui valores entre 0 e 1 seguindo uma função de pertinência difusa linear. O valor 0 implica nenhuma pertinência com o conjunto difuso definido, um valor de 1 retrata pertinência total. No meio, o grau de pertinência dos valores raster segue uma função de pertinência linear.

![image47](images/entries/bfb37d710293c252dae11b67b25bdc1431f13815.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Recurso: Lógica difusa - Raster difuso (pertinência de potência)
O algoritmo Raster difuso (pertinência de potência) é uma implementação nativa de um algoritmo de lógica difusa. Ele transforma um raster de entrada em um raster difuso e, assim, atribui valores entre 0 e 1 seguindo uma função de pertinência difusa de potência. O valor 0 implica nenhuma pertinência com o conjunto difuso definido, um valor de 1 retrata pertinência total. No meio, o grau de pertinência dos valores raster segue uma função de pertinência de potência.

![image48](images/entries/7a81ecd4414ee39b37e575863687615c88e9a856.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Recurso: Lógica difusa - Raster difuso (pertinência pequena)
O algoritmo Raster difuso (pertinência pequena) é uma implementação nativa de um algoritmo de lógica difusa. Ele transforma um raster de entrada em um raster difuso e, assim, atribui valores entre 0 e 1 seguindo a função de pertinência difusa 'pequena'. O valor 0 implica nenhuma pertinência com o conjunto difuso definido, um valor de 1 retrata pertinência total. No meio, o grau de pertinência dos valores raster segue a função de pertinência 'pequena'. A função 'pequena' é construída usando dois valores raster de entrada definidos pelo usuário que definem o ponto de meia pertinência (ponto médio, resultados para 0,5) e uma propagação de função predefinida que controla a captação da função.

![image49](images/entries/2bef948a7b02bd26208ca98e9ddb243d46d104a6.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Recurso: Lógica difusa - Raster difuso (pertinência grande)
O algoritmo Raster difuso (pertinência grande) é uma implementação nativa de um algoritmo de lógica difusa. Ele transforma um raster de entrada em um raster difuso e, assim, atribui valores entre 0 e 1 seguindo a função de pertinência difusa 'grande'. O valor 0 implica nenhuma pertinência com o conjunto difuso definido, um valor de 1 retrata pertinência total. No meio, o grau de pertinência dos valores raster segue a função de pertinência 'grande'. A função 'grande' é construída usando dois valores raster de entrada definidos pelo usuário que definem o ponto de meia pertinência (ponto médio, resultados para 0,5) e uma propagação de função predefinida que controla a captação da função.

![image50](images/entries/10963d11812664a76d4fc3fac72777c34a08c767.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Recurso: Lógica difusa - Raster difuso (pertinência gaussiana)
O algoritmo Raster difuso (pertinência gaussiana) é uma implementação nativa de um algoritmo de lógica difusa. Ele transforma um raster de entrada em um raster difuso e, assim, atribui valores entre 0 e 1 seguindo a função de pertinência difusa 'gaussiana'. O valor 0 implica nenhuma pertinência com o conjunto difuso definido, um valor de 1 retrata pertinência total. No meio, o grau de pertinência dos valores raster segue a função de pertinência 'gaussiana'. A função gaussiana é construída usando dois valores de entrada definidos pelo usuário que definem o ponto médio da função gaussiana (ponto médio, resultados para 1) e uma propagação de função predefinida que controla a dispersão da função.

![image51](images/entries/58068dc6518a0df20a39df69ea4175f7b196b049.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Recurso: Lógica difusa - Raster difuso (pertinência próxima)
O algoritmo Raster difuso (pertinência próxima) é uma implementação nativa de um algoritmo de lógica difusa. Ele transforma um raster de entrada em um raster difuso e, assim, atribui valores entre 0 e 1 seguindo a função de pertinência difusa 'próxima'. O valor 0 implica nenhuma pertinência com o conjunto difuso definido, um valor de 1 retrata pertinência total. No meio, o grau de pertinência dos valores raster segue a função de pertinência 'próxima'. A função próxima é construída usando dois valores de entrada definidos pelo usuário que definem o ponto médio da função próxima (ponto médio, resultados para 1) e uma propagação de função predefinida que controla a dispersão da função.

![image52](images/entries/a4873da4c5e782a14caaa02f279ef92ba5bf5a38.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Recurso: Portar algoritmo Adensar por contagem para C++
Portamos o algoritmo Adensar por contagem para C++ a fim de melhorar sua velocidade quando comparado à implementação anterior em Python. O novo algoritmo também expõe o parâmetro de contagem como um parâmetro dinâmico para que possa ser controlado por expressões ou valores de campo.

![image53](images/entries/680eb97f65d08de5541f4b1f5ac4425f45988cc2.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Recurso: Portar algoritmo Pontos aleatórios na extensão para C++
Portamos o algoritmo Pontos aleatórios na extensão para C++. Isso aumenta sua velocidade quando comparado à implementação anterior em Python. O novo algoritmo também expõe um parâmetro avançado de número máximo de novas tentativas para o algoritmo ao procurar por pontos posicionados aleatoriamente que respeitem uma certa distância entre todos os pontos.

![image54](images/entries/c452431d9a2cd9f9f76869cf98e09e18bf2a81a4.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Recurso: Algoritmo de densidade de linhas
Nesta versão, adicionamos um algoritmo nativo para calcular a densidade de linhas baseada em raster. Este algoritmo calcula a densidade de linhas com base em um raio de busca e pesos das linhas dentro do raio de busca. O algoritmo foi portado para fornecer mais funcionalidade da extensão ArcGIS Spatial Analyst no QGIS.

![image55](images/entries/b28bbe3d5129ccc5dd61585dc1a9e31383a59c6f.webp)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
### Recurso: Novo algoritmo \"Reparar Shapefile\"
Adicionamos um novo algoritmo que usa o GDAL para reparar shapefiles que possuem um arquivo .SHX corrompido ou ausente.

![image56](images/entries/c3a6a174187284126ea0af289614505ab8c0c593.webp)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Adicionar novo algoritmo \"Detectar alterações em conjuntos de dados\"
Este algoritmo compara duas camadas vetoriais e determina quais feições estão inalteradas, adicionadas ou excluídas entre as duas. Ele foi projetado para comparar duas versões diferentes do mesmo conjunto de dados.

Ao comparar feições, as geometrias das feições original e revisada serão comparadas entre si. Dependendo da configuração Comportamento de Comparação de Geometria, a comparação será feita usando uma comparação exata (onde as geometrias devem corresponder exatamente entre si, incluindo a ordem e a contagem de vértices) ou apenas uma comparação topológica (onde as áreas de geometria são consideradas iguais se todas as suas arestas componentes se sobrepõem. P.ex., linhas com os mesmos locais de vértices, mas direção oposta, serão consideradas iguais por este método). Se a comparação topológica for selecionada, quaisquer valores z ou m presentes nas geometrias não serão comparados.

Por padrão, o algoritmo compara todos os atributos das feições original e revisada. Se o parâmetro Atributos a Considerar para Coincidência for alterado, então apenas os atributos selecionados serão comparados (e.g. permitindo aos usuários ignorar um campo de horário ou ID, o que é esperado que mude entre as revisões).

Se alguma feição nas camadas original ou revisada não tiver uma geometria associada, deve-se tomar cuidado para garantir que essas feições tenham um conjunto exclusivo de atributos selecionados para comparação. Se esta condição não for atendida, avisos serão gerados e os resultados resultantes podem ser enganosos.

O algoritmo gera três camadas, uma contendo todas as feições consideradas inalteradas entre as revisões, uma contendo feições excluídas da camada original que não estão presentes na camada revisada, e uma contendo feições adicionadas à camada revisada que não estão presentes na camada original.

![image57](images/entries/e38dcea12e1198341eb9f0bd45a33ebf7eda390b.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Novo modo em \"Unir Atributos por Localização\" para obter atributos apenas da feição correspondente com a maior área de sobreposição
Isso permite uniões fáceis de polígono-\>polígono, onde você espera que haja apenas uma única feição correspondente e não deseja incluir feições que estão apenas se tocando ou têm sobreposições de polígonos minúsculas.

![image58](images/entries/27b8e5e11deca93ffade31b86edc712ce918d179.webp)

Este recurso foi financiado pela SMEC / SJ

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Adicionar algoritmo de transformação afim nativo para vetores
Oferece os seguintes benefícios em relação às versões do GRASS/SAGA:
- Suporte completo para valores z/m e manipulação de geometrias curvas sem perda de curvas
- Funciona com todos os tipos de dados nativos, sem necessidade de transformação de formato
- Suporta parâmetros de translação/escala/rotação dinâmicos (definidos por dados, por feição)
- Permite a transformação e alteração de tamanho dos valores Z e M (se presente)
- Suporta o modo de edição in-loco

![image59](images/entries/1bfee3c2e208ecca6c235d96f83966ec808a0b1c.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: adicionar o algoritmo gdal_viewshed
Expõe a nova ferramenta gdal_viewshed através da caixa de ferramentas de Processamento. Nota: isto requer GDAL \>= 3.1.

Esse recurso foi desenvolvido por Alexander Bruy
## Navegador
### Recurso: Personalização dos itens mostrados no navegador
Adiciona a personalização dos itens mostrados no navegador ao diálogo de Personalização de Interface. O usuário pode ocultar alguns dos itens raiz no painel de navegação (p.ex. Favoritos, provedor PostGIS, MSSQL, Oracle, Volumes, \...)

![image60](images/entries/5e8e9037420b83cd44d4e1994d4119e4ae92c8aa.webp)

Este recurso foi financiado por [Limerick City and County Council](https://www.limerick.ie/council)

Este recurso foi desenvolvido por [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Recurso: Mostrar arquivos html no painel de navegação
Este recurso permite que arquivos .htm(l) sejam mostrados e abertos a partir do painel de navegação. Eles são frequentemente usados para documentar arquivos de dados ou projetos de mapeamento.

![image61](images/entries/0db8930d20ca6f2fbf5b29593afdcf59e1af8d1e.webp)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Mostrar a ação \"Abrir documento\...\" no navegador
Ao clicar com o botão direito em determinados arquivos no navegador, permitindo que sejam abertos com a aplicação externa padrão para esse tipo de arquivo

P.ex. PDFs serão abertos com o visualizador de PDF externo padrão.

Funciona com PDF, ODS, XLS(X), CSV, TXT, PNG, JPEG, TIFF, SVG (outros tipos provavelmente precisarão de mais trabalho, já que não são exibidos atualmente no navegador).

![image62](images/entries/447f201d2342a64912bbef1e1d0aa3ebb8963ae4.gif)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)
### Recurso: Permitir a personalização dos itens exibidos no navegador
Agora você pode personalizar os itens exibidos no navegador. O usuário pode decidir (no diálogo de Personalização de Interface) ocultar alguns dos itens raiz no painel de navegação (p.ex. Favoritos, ou provedor POSTGIS, \...)

![Screenshot 2020-01-09 at 09 17 05](https://user-images.githubusercontent.com/804608/72050388-466f5600-32c1-11ea-94f5-092cc8471243.png)

Este recurso foi financiado por Limerick City e County Council

Este recurso foi desenvolvido por [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Recurso: Adicionar a ação Atualizar aos serviços OGC
Agora você pode atualizar os serviços OGC no navegador. Abaixo está uma captura de tela mostrando um exemplo de como esta função funciona em conexões WMS/WMTS:

![OGCrefreshonaction](https://user-images.githubusercontent.com/2663775/71974919-cfd04b00-3223-11ea-834d-ff016c70a8c6.gif)

Este recurso foi desenvolvido por [Samweli Mwakisambwe](https://api.github.com/users/Samweli)
## Provedores de dados
### Recurso: Ícone alterado da coleção de camadas WMTS
Esta foi uma alteração do ícone usado para o item de coleção de camadas WMTS, um esquema de banco de dados foi usado em vez de um ícone relacionado ao WMTS. Um ícone WMS geral é usado agora.

Este recurso foi financiado por [Kartoza](http://kartoza.com/)

Este recurso foi desenvolvido por [Samweli Mwakisambwe](http://samweli.github.io/)
### Recurso: Adicionada a propriedade URL de metadados na aba de metadados da camada para serviços WMS / WMTS e WCS
Este recurso foi financiado por [Kartoza](http://kartoza.com/)

Este recurso foi desenvolvido por [Samweli Mwakisambwe](http://samweli.github.io/)
### Recurso: Buscar e mostrar metadados de dimensões para os metadados de uma camada WMS
![image65](images/entries/d058ac6b89a8d06169b06580843967ad26e1ef54.webp)

Este recurso foi financiado por [Kartoza](http://kartoza.com/)

Este recurso foi desenvolvido por [Samweli Mwakisambwe](http://samweli.github.io/)
### Recurso: Adicionada a ação de atualização às entradas de serviços OGC
![image66](images/entries/7ce331ee78be7f8b0693c653ecc58916d70a1a92.gif)

Este recurso foi financiado por [Kartoza](http://kartoza.com/)

Este recurso foi desenvolvido por [Samweli Mwakisambwe](http://samweli.github.io/)
### Recurso: Malhas 3D empilhadas
O MDAL e o QGIS agora suportam malhas 3D empilhadas, particularmente para o formato TUFLOW-FV. Para esta versão, você precisa escolher o método de cálculo de média apropriado na interface do QGIS e poderá navegar pelos dados de maneira semelhante a qualquer outro conjunto de dados 2D.

![image67](images/entries/dc3d85153d9bcecdf7ebbc6433c7cb40319e00dd.webp)

Este recurso foi financiado por [TUFLOW](http://www.tuflow.com)

Este recurso foi desenvolvido por [Peter Petrik (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Recurso: Corrigir vários problemas de codificação de Shapefile
Isso corrige o tratamento (quebrado por design?) da codificação de Shapefile, que tem sido um problema recorrente por anos no QGIS.

Veja a discussão em
- [#21264](https://github.com/qgis/QGIS/issues/21264)
- <http://osgeo-org.1560.x6.nabble.com/Shapefile-with-file-cpg-codepage-td5275106.html>
- <http://osgeo-org.1560.x6.nabble.com/QGIS-ignore-the-cpg-files-when-loading-shapefiles-td5348021.html>

(+ outros!)

A situação era que tínhamos dois caminhos de código diferentes para lidar com a decodificação de atributos do lado do GDAL OU do lado do QGIS. Infelizmente, eles são incompatíveis entre si e, devido à API do GDAL para isso, não podemos unificar as duas abordagens. (Mais detalhes técnicos na mensagem de envio do commit!)

Então, agora nós:
- sempre fazemos a decodificação do lado do QGIS. Isso permite que os usuários substituam manualmente a codificação declarada de um shapefile porque elas geralmente estão incorretas!
- usar uma adaptação da lógica de detecção de Shapefile do GDAL (ela não está exposta na API do GDAL, então tive que reimplementá-la aqui) para que o padrão seja ler shapefiles respeitando as informações de codificação embutidas (via arquivos CPG ou informações LDID do DBF)
- removemos completamente a opção confusa/quebrada \"Ignorar declaração de codificação do shapefile\", pois ela não é mais necessária \-- os usuários SEMPRE podem alterar manualmente a codificação das camadas de shapefile, se necessário
- sempre mostramos aos usuários a codificação embutida detectada nas propriedades da camada, em vez de sempre mostrar \"UTF-8\" quando a informação de codificação embutida é usada

Isso deve proporcionar o melhor dos dois mundos \-- um comportamento padrão agradável resultando na leitura de shapefiles com a codificação correta, ao mesmo tempo em que permite que os usuários substituam isso camada por camada conforme necessário.

Este recurso foi desenvolvido por [Nyall Dawson](https://api.github.com/users/nyalldawson)
### Recurso: Suporte à edição de tipos de curvas do Oracle
Em versões anteriores do QGIS, não era possível editar alguns tipos de geometria do banco de dados Oracle. Então, nós incluímos suporte para edição dos seguintes tipos de geometria:
- CircularString(Z)
- CompoundCurve(Z)
- MultiCurve(Z)
- CurvePolygon(Z)
- MultiSurface(Z)

Este recurso foi financiado por Lille Metropole

Este recurso foi desenvolvido por [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Recurso: Suporte a raster MBTiles no provedor WMS
Este recurso adiciona suporte a mapas raster em blocos MBTiles ao provedor WMS para que ele use os mesmos caminhos de código que WMTS ou blocos XYZ. Aqui estão as vantagens da abordagem através do provedor WMS:
- dimensionamento correto de mosaicos em telas de alta DPI
- melhor aparência quando não aplicado zoom na resolução nativa dos mosaicos. O provedor WMS usa escala suave enquanto o GDAL usa o vizinho mais próximo por padrão.
- mosaico do mapa aparecendo durante a renderização (com o GDAL é um mapa em branco até que tudo seja carregado)
- possível usar o elemento acoplável do controle deslizante de escala de mosaico
- mais rápido - principalmente um efeito colateral do carregamento de menos mosaicos em telas de alta DPI

Este recurso foi desenvolvido por [Martin Dobias](https://api.github.com/users/wonder-sk)
### Recurso: Provedor de dados raster nativo do PostGIS
Esta é uma implementação de um provedor de dados raster do PostGIS no núcleo do QGIS. Os mosaicos são armazenados em cache na memória RAM.

Este recurso foi financiado por Christmas Holidays Inc.

Este recurso foi desenvolvido por [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Recurso: Exibir metadados de dimensões nos metadados da camada WMS
![wms-ttimelayermetadataqgis](https://user-images.githubusercontent.com/2663775/71542497-37f77500-2978-11ea-854b-d9a9ca2d6c77.png)

Este recurso foi desenvolvido por [Samweli Mwakisambwe](https://api.github.com/users/Samweli)
### Recurso: Outros métodos de média para malha 3D
O QGIS agora inclui vários métodos para calcular a média de camadas de malha (veja a [QEP relacionada](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/158), e para uma descrição dos métodos veja a [documentação do TUFLOW](https://fvwiki.tuflow.com/index.php?title=Depth_Averaging_Results).
- SingleLevelAverageMethod (topo)
- SingleLevelAverageMethod (base)
- MultiLevelsFromTopAveragingMethod
- MultiLevelsFromBottomAveragingMethod
- SigmaAveragingMethod
- DepthAveragingMethod
- HeightAveragingMethod
- ElevationAveragingMethod

![Screenshot 2019-12-19 at 13 59 47](https://user-images.githubusercontent.com/804608/71175509-068bf480-2268-11ea-9d60-adad896912e2.png)

Este recurso foi desenvolvido por [Peter Petrik](https://api.github.com/users/PeterPetrik)
### Recurso: Provedor OGC API - Features
Este novo provedor é uma implementação no lado do cliente da especificação recentemente adotada [OGC API - Features - Part 1: Core](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html), anteriormente conhecida como WFS3. Ele está integrado na interface gráfica de usuário do provedor WFS e aproveita seus mecanismos centrais para oferecer o download em segundo plano de feições, usando paginação e um cache local de feições já baixadas para um uso interativo mais suave dos conjuntos de dados.

![image70](images/entries/d74a13f520336e0c2e44469ee4e527188e2466de.webp)

Este recurso foi financiado por [Planet](https://planet.com)

Este recurso foi desenvolvido por [Even Rouault (Spatialys)](https://www.spatialys.com)
## QGIS Server
### Recurso: Aplicação Servidor de Desenvolvimento do QGIS
**Servidor HTTP de Desenvolvimento do QGIS**

Esta é uma pequena aplicação de linha de comando independente que implementa um servidor de desenvolvimento HTTP mínimo para o QGIS Server.

Pode ser útil ao desenvolver e testar projetos, módulos e complementos do QGIS Server sem exigir uma pilha completa de servidor web/FCGI.

![qgismapserver](https://user-images.githubusercontent.com/142164/73081781-84c36280-3ec8-11ea-9285-ab4c41e3082c.gif)
``` bash
Usage: qgis\_mapserver [options] [address:port]
QGIS Development Server

Options:
-h, --help Displays this help.
-v, --version Displays version information.
-l Sets log level (default: 0)
0: INFO
1: WARNING
2: CRITICAL
-p Path to a QGIS project file (*.qgs or* .qgz),
if specified it will override the query string MAP argument
and the QGIS\_PROJECT\_FILE environment variable

Arguments:
addressAndPort Listen to address and port (default: "localhost:8000")
address and port can also be specified with the environment
variables QGIS\_SERVER\_ADDRESS and QGIS\_SERVER\_PORT
```
Exemplo de saída:

`bash QGIS Development Server listening on http://localhost:8000 CTRL+C to exit 127.0.0.1 [lun gen 20 15:16:41 2020] 5140 103ms "GET /wfs3/?MAP=/home/ale/dev/QGIS/tests/testdata/qgis_server/test_project.qgs HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 3298 2ms "GET /wfs3/static/jsonFormatter.min.js HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 1678 3ms "GET /wfs3/static/jsonFormatter.min.css HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:41 2020] 1310 5ms "GET /wfs3/static/style.css HTTP/1.1" 200 127.0.0.1 [lun gen 20 15:16:43 2020] 4285 13ms "GET /wfs3/collections?MAP=/home/ale/dev/QGIS/tests/testdata/qgis_server/test_project.qgs HTTP/1.1" 200`

Este recurso foi desenvolvido por [Alessandro Pasotti](https://api.github.com/users/elpaso)
### Recurso: Adicionar parâmetros de exportação do servidor DXF NO_MTEXT e FORCE_2D
O QGIS server agora suporta os novos parâmetros `NO_MTEXT` e `FORCE_2D` para controlar a simbologia de texto e linha para arquivos DXF gerados. Adiciona parâmetros ausentes à requisição GetDxf

Este recurso foi desenvolvido por [Matthias Kuhn](https://api.github.com/users/m-kuhn)
### Feição: Adiciona suporte json a WMS GetLegendGraphic
Este recurso adiciona suporte para respostas GetLegendGraphic codificadas como JSON. Ele se baseia no trabalho anterior de \@pblottiere, que adicionou QgsLegendRenderer::exportLegendToJson para exatamente essa finalidade.

Por exemplo, uma requisição GetLegendGraphic com FORMAT=image/png produzindo a imagem

![image72](https://user-images.githubusercontent.com/76594/64876231-fbb13a80-d64e-11e9-83e5-120fb1bc0ea8.png)

produzirá o seguinte com FORMAT=application/json

A imagem do ícone é codificada em base64 e pode ser exibida diretamente em uma página web.

Este recurso foi desenvolvido por Éric Lemoine
## Programabilidade
### Recurso: Expõe métodos de vetorização de formas ao QgisInterface
As ações para acionar as ferramentas de desenho não estavam expostas na API; se você quisesse realizar uma ação para uma dessas ferramentas, tinha que recriar classes. Portanto, uma chamada do tipo `qgis.utils.iface.actionCircleCenterPoint().trigger()` simplifica a programabilidade.

Este recurso foi financiado pelo grupo QWAT/QGEP

Este recurso foi desenvolvido por [Loïc Bartoletti (Oslandia)](https://www.oslandia.com)
## Correções Importantes
### Recurso: Correções de bugs por Stephen Knox
| Bug Title | URL issues (if reported) | URL PR or commit |----|----|----|----| | Allow editing of postgres JSON fields from Text Edit Widget | [#29361](https://github.com/qgis/QGIS/issues/29361) | [#30758](https://github.com/qgis/QGIS/pull/30758)

Este recurso foi desenvolvido por Stephen Knox
### Função: Correção de bugs por Alessandro Pasotti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| O grupo \"Recente\" não aparece ao abrir o diálogo \"Selecionar por expressão\" | [#33791](https://github.com/qgis/QGIS/issues/33791) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) |
| O QGISserver não consegue encontrar o shp; tenta abrir o caminho absoluto em vez do relativo | [#33200](https://github.com/qgis/QGIS/issues/33200) | [PR #33925](https://github.com/qgis/QGIS/pull/33925) | arriscado |
| não relatado: link incorreto na página de itens do WFS3 do servidor (muitas barras) | não relatado | [PR #33926](https://github.com/qgis/QGIS/pull/33926) | arriscado |
| O Qgis examina tabelas raster na conexão com o postgis | [#33885](https://github.com/qgis/QGIS/issues/33885) | [PR #33922](https://github.com/qgis/QGIS/pull/33922) | [PR #34288](https://github.com/qgis/QGIS/pull/34288) |
| Aba Informação das Propriedades da Camada - problemas de formatação | [#33862](https://github.com/qgis/QGIS/issues/33862) | [PR #33955](https://github.com/qgis/QGIS/pull/33955) | [PR #34289](https://github.com/qgis/QGIS/pull/34289) |
| Não é possível definir valores mínimo/máximo para decimal na simbologia raster com versões do QGis Linux | [#33859](https://github.com/qgis/QGIS/issues/33859) | funciona para mim no master atual |  |
| QgsVectorLayer readStyle não lê a visibilidade baseada em escala | [#33840](https://github.com/qgis/QGIS/issues/33840) | [PR #33987](https://github.com/qgis/QGIS/pull/33987) | [PR #34289](https://github.com/qgis/QGIS/pull/34289) |
| A simbolização categorizada não funciona em colunas bigint no QGIS | [#33585](https://github.com/qgis/QGIS/issues/33585) | [PR #33992](https://github.com/qgis/QGIS/pull/33992) | [PR #34290](https://github.com/qgis/QGIS/pull/34290) |
| O QGIS falha ao aplicar arquivo de estilo aos rasters | [#29427](https://github.com/qgis/QGIS/issues/29427) | nenhuma alteração necessária, mas ainda investigando |  |
| copiar / colar feição não funciona corretamente para MultilinestringZ | [#33977](https://github.com/qgis/QGIS/issues/33977) | funciona para mim no master atual |  |
| O formulário de edição mostra e salva valores padrão brutos do geopackage, spatialite ou sqlite | [#33383](https://github.com/qgis/QGIS/issues/33383) | [PR #34012](https://github.com/qgis/QGIS/pull/34012) | [PR #34298](https://github.com/qgis/QGIS/pull/34298) |
| Não é possível desmarcar camadas no Painel de Ordem | [#33854](https://github.com/qgis/QGIS/issues/33854) | [PR #34015](https://github.com/qgis/QGIS/pull/34015) | [PR #34288](https://github.com/qgis/QGIS/pull/34288) |
| Coluna de identidade do PostgreSQL não reconhecida corretamente | [#29560](https://github.com/qgis/QGIS/issues/29560) | [PR #34017](https://github.com/qgis/QGIS/pull/34017) | [PR #34291](https://github.com/qgis/QGIS/pull/34291) |
| O provedor Spatialite não reconhece chaves primárias (PK) autoincrementais quando a definição da tabela usa acentos graves (backticks) | [#34085](https://github.com/qgis/QGIS/issues/34085) | [PR #34012](https://github.com/qgis/QGIS/pull/34012) | [PR #34298](https://github.com/qgis/QGIS/pull/34298) |
| Interrupção do QGIS ao clicar no botão \"Gerenciar Temas do Mapa\" | [#33295](https://github.com/qgis/QGIS/issues/33295) | [PR #34090](https://github.com/qgis/QGIS/pull/34090) | [PR #34098](https://github.com/qgis/QGIS/pull/34098) |
| QGIS Server - A requisição WMS GetPrint falha com ATLAS_PK | [#30817](https://github.com/qgis/QGIS/issues/30817) | funciona para mim no master atual |  |
| QGIS 3.10.2 substitui 0 por NULL | [#34118](https://github.com/qgis/QGIS/issues/34118) | [PR #34152](https://github.com/qgis/QGIS/pull/34152) | [PR #34292](https://github.com/qgis/QGIS/pull/34292) |
| Uso/exibição inconsistente de representação para valores NULL | [#28643](https://github.com/qgis/QGIS/issues/28643) | [PR #34157](https://github.com/qgis/QGIS/pull/34157) | [PR #34293](https://github.com/qgis/QGIS/pull/34293) |
| O DB Manager no 3.11 Master não consegue se conectar ao banco de dados habilitado para PostGIS | [#34132](https://github.com/qgis/QGIS/issues/34132) | [PR #34171](https://github.com/qgis/QGIS/pull/34171) | N/A |
| O QGIS não respeita as diretrizes OGC para parâmetros KVP | [#34148](https://github.com/qgis/QGIS/issues/34148) | [PR #34175](https://github.com/qgis/QGIS/pull/34175) | [PR #34294](https://github.com/qgis/QGIS/pull/34294) |
| O QGIS 3.10 não consegue encontrar a chave primária (pkey) de visões do postgres | [#34167](https://github.com/qgis/QGIS/issues/34167) | [PR #34179](https://github.com/qgis/QGIS/pull/34179) | [PR #34295](https://github.com/qgis/QGIS/pull/34295) |
| Duplicar uma camada rascunho ignora os campos adicionados | [#34134](https://github.com/qgis/QGIS/issues/34134) | [PR #34199](https://github.com/qgis/QGIS/pull/34199) | [PR #34203](https://github.com/qgis/QGIS/pull/34203) |
| O XML do projeto mestre do QGIS é inválido | [#34218](https://github.com/qgis/QGIS/issues/34218) | [PR #34219](https://github.com/qgis/QGIS/pull/34219) | [PR #34297](https://github.com/qgis/QGIS/pull/34297) |
| Formatação condicional de linha inteira formata linhas inteiras incorretas | [#34122](https://github.com/qgis/QGIS/issues/34122) | [PR #34305](https://github.com/qgis/QGIS/pull/34305) | [PR #34315](https://github.com/qgis/QGIS/pull/34315) |
| Erro de expressão de filtro retorna verdadeiro | [#34259](https://github.com/qgis/QGIS/issues/34259) | [PR #34309](https://github.com/qgis/QGIS/pull/34309) | [PR #34512](https://github.com/qgis/QGIS/pull/34512) |
| Os campos são deslocados ao importar uma camada com um atributo FID para o GeoPackage | [#32927](https://github.com/qgis/QGIS/issues/32927) | [PR #32934](https://github.com/qgis/QGIS/pull/32934) | N/A |
| \"dividir feições\" de camadas PostGIS tornam-se lentas desde a versão 3.6 | [#34326](https://github.com/qgis/QGIS/issues/34326) | fechado: não é possível reproduzir com nenhum dos (vários) conjuntos de dados fornecidos |  |
| Não é possível adicionar/salvar mais de 1 registro/feição em uma camada/tabela Spatialite | [#34379](https://github.com/qgis/QGIS/issues/34379) | [PR #34423](https://github.com/qgis/QGIS/pull/34423) | [PR #34513](https://github.com/qgis/QGIS/pull/34513) |
| O QGIS sofre interrupção ao alterar o \"valor padrão\" na propriedade da camada em uma camada rascunho de pontos, após editar a feição | [#34404](https://github.com/qgis/QGIS/issues/34404) | [PR #34428](https://github.com/qgis/QGIS/pull/34428) | [PR #34514](https://github.com/qgis/QGIS/pull/34514) |
| A Calculadora raster transforma uma linha de pixels em nodata | [#34435](https://github.com/qgis/QGIS/issues/34435) | [PR #34460](https://github.com/qgis/QGIS/pull/34460) | [PR #34511](https://github.com/qgis/QGIS/pull/34511) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it/)
### Função: Correção de bugs por Sandro Santilli
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| arquivos de repositório modificados por \'make check\' | [#25830](https://github.com/qgis/QGIS/issues/25830) |  |  |
| A execução da suíte de testes deixa centenas de diretórios em \~/.local/share | [#34185](https://github.com/qgis/QGIS/issues/34185) | [Commit 96a7fb8](https://github.com/qgis/QGIS/commit/96a7fb8f5acf3a278919f88c7c5abc4d20b8b6c2) | N/A |
| Remover o uso do construtor QgsCoordinateReferenceSystem depreciado | [PR #34186](https://github.com/qgis/QGIS/pull/34186) | [Commit b4fa419](https://github.com/qgis/QGIS/commit/b4fa419f7654ea7d1bce666b99f0534c415d8634) | N/A |
| Procurar por nuvem de pontos apenas em seu esquema de extensão instalado | [#33509](https://github.com/qgis/QGIS/issues/33509) | [Commit 1f44b29](https://github.com/qgis/QGIS/commit/1f44b29933bff3b8806bba75b761dd47b6c349c8) | N/A |
| O QGIS 3.10 não consegue carregar tabela PostGIS no MacOS Catalina | [#32558](https://github.com/qgis/QGIS/issues/32558) | [Commit d15ce6b](https://github.com/qgis/QGIS/commit/d15ce6b4c30f9faed8b818c575d6b729192fa064) | [Commit a06b164](https://github.com/qgis/QGIS/commit/a06b164b5465ee7a0f8509e737d7c71ea7c166db) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por Sandro Santilli
### Função: Correção de bugs por Even Rouault
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Interrupção ao aplicar filtro incorreto à camada OAFeat | [#33878](https://github.com/qgis/QGIS/issues/33878) | [PR #33927](https://github.com/qgis/QGIS/pull/33927) | [PR #33958](https://github.com/qgis/QGIS/pull/33958) |
| Provedor Oracle: avisos para correção do compilador | - | [PR #33930](https://github.com/qgis/QGIS/pull/33930) | - |
| Não é possível importar vetor 3D para fonte de dados Spatialite (funciona para GPKG) | [#33883](https://github.com/qgis/QGIS/issues/33883) | [PR #33938](https://github.com/qgis/QGIS/pull/33938) | [PR #33945](https://github.com/qgis/QGIS/pull/33945) |
| \[Oracle\] Corrigir MultiSurface com polígono reto | - | [PR #33959](https://github.com/qgis/QGIS/pull/33959) | não realizável |
| Geometrias armazenadas na tabela Oracle falham na verificação sdo_geom.validate_geometry_with_context(..) | [#29085](https://github.com/qgis/QGIS/issues/29085) | [PR #33959](https://github.com/qgis/QGIS/pull/33959) | não realizável |
| QGIS WFS / API OGC -- Feições não exibindo atributos do tipo lista corretamente | [#33758](https://github.com/qgis/QGIS/issues/33758) | [PR #33983](https://github.com/qgis/QGIS/pull/33983) | N/A |
| Legenda causando uma interrupção | [#32913](https://github.com/qgis/QGIS/issues/32913) | [PR #34004](https://github.com/qgis/QGIS/pull/34004) | [PR #34063](https://github.com/qgis/QGIS/pull/34063) |
| A configuração de unidades dos efeitos de desenho não persiste | [#34089](https://github.com/qgis/QGIS/issues/34089) | [PR #34135](https://github.com/qgis/QGIS/pull/34135) | [PR #34151](https://github.com/qgis/QGIS/pull/34151) |
| Georreferenciamento incorreto de .map OZI | [#34299](https://github.com/qgis/QGIS/issues/34299) | [Commit do GDAL](https://github.com/OSGeo/gdal/commit/7bedf61bbb8d8c331642b44f30c083abb43f4085) | - |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Esta feição foi desenvolvida por [Even Rouault](http://www.spatialys.com/)
### Recurso: Correção de bugs por Alexander Bruy
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Remove o detalhamento dos botões da barra de ferramentas layout | [#30161](https://github.com/qgis/QGIS/issues/30161) | [PR #33912](https://github.com/qgis/QGIS/pull/33912) |  |
| Incapaz de colar uma camada em um projeto vazio | [#26710](https://github.com/qgis/QGIS/issues/26710) | [PR #33961](https://github.com/qgis/QGIS/pull/33961) | [PR #33965](https://github.com/qgis/QGIS/pull/33965) |
| DB Manager: O diálogo Criar Camada deve ser fechado ou limpo assim que a nova camada for gerada | [#25535](https://github.com/qgis/QGIS/issues/25535) | [PR #33910](https://github.com/qgis/QGIS/pull/33910) |  |
| Dois atalhos padrão diferentes para o painel Estilização de camada (F7 vs Ctrl+3) | [#26696](https://github.com/qgis/QGIS/issues/26696) | [PR #33984](https://github.com/qgis/QGIS/pull/33984) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Correção de bugs por Paul Blottiere
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Correções de compilação no Arch Linux | Não relatados | [PR #34110](https://github.com/qgis/QGIS/pull/34110) | [PR #34146](https://github.com/qgis/QGIS/pull/34146) |

| Mover rótulos não funciona com GPKG QGIS 3.4 | [#30408](https://github.com/qgis/QGIS/issues/30408) | Fechado (funciona no master e 3.10) | - |

| Armazenamento auxiliar não utilizável em camada não editável | [#30376](https://github.com/qgis/QGIS/issues/30376) | Feedback (funciona no master e 3.10) | - |

| Opções de DD de buffer de rótulos não têm campos definidos e não renderizam na tela do mapa | [#28544](https://github.com/qgis/QGIS/issues/28544) | [PR #34153](https://github.com/qgis/QGIS/pull/34153) | risky |

| O QGIS não carrega camadas embutidas ao abrir projetos | [#34060](https://github.com/qgis/QGIS/issues/34060) | [PR #34311](https://github.com/qgis/QGIS/pull/34311) | [PR #34706](https://github.com/qgis/QGIS/pull/34706) |

| Camadas embutidas são duplicadas após a abertura | Não reportado | [PR #34311](https://github.com/qgis/QGIS/pull/34311) | [PR #34706](https://github.com/qgis/QGIS/pull/34706) |

| Elevar nível de log de exceção do servidor | [Discussed on qgis-developers list](https://lists.osgeo.org/pipermail/qgis-developer/2020-February/060108.html) | [PR #34256](https://github.com/qgis/QGIS/pull/34256) | [PR #34539](https://github.com/qgis/QGIS/pull/34539) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Paul Blottiere](https://hytech-imaging.fr/)
### Recurso: Correções de problemas por Denis Rouzaud
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Interrupção com relações | [#33120](https://github.com/qgis/QGIS/issues/33120) | [PR #34255](https://github.com/qgis/QGIS/pull/34255) | - |
| Interrupção com relações V2 | [#33120](https://github.com/qgis/QGIS/issues/33120) | [PR #34403](https://github.com/qgis/QGIS/pull/34403) | concluído |
| Corrigir a renderização de ações de camada de mapa na tabela de atributos | Não relatados | [PR #34266](https://github.com/qgis/QGIS/pull/34266) | concluído |
| Melhorias de DnD (sincronizar seleções) | [#28570](https://github.com/qgis/QGIS/issues/28570) | [PR #34411](https://github.com/qgis/QGIS/pull/34411) | TODO? |
| Melhorias de DnD (configuração de contêiner) | [#29063](https://github.com/qgis/QGIS/issues/29063) | [PR #34433](https://github.com/qgis/QGIS/pull/34433) |  |
| Melhorias de DnD (não ocultar atrás do clique duplo) | [#29063](https://github.com/qgis/QGIS/issues/29063) | [PR #34479](https://github.com/qgis/QGIS/pull/34479) |  |
| desativar o deslocamento/escala automática de navegação na tabela de atributos ao mostrar apenas feições visíveis | [#34486](https://github.com/qgis/QGIS/issues/34486) | [PR #34493](https://github.com/qgis/QGIS/pull/34493) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Denis Rouzaud](https://www.opengis.ch/)
### Função: Correção de bugs por Julien Cabieces
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| A ferramenta de vértices e de aderência não funciona com algumas camadas se a aderência estivesse ativada ao carregar | [#33449](https://github.com/qgis/QGIS/issues/33449) | [PR #33757](https://github.com/qgis/QGIS/pull/33757) | N/A |
| Aderência impossível em um novo projeto com uma nova camada | [#32969](https://github.com/qgis/QGIS/issues/32969) | Duplicata | - |
| O cache da ferramenta de vértices não é atualizado após alterações em feições de linha | [#33947](https://github.com/qgis/QGIS/issues/33947) | Não será corrigido | - |
| "preencher anel" não aciona o cálculo correto da área na expressão de "valor padrão" | [#32377](https://github.com/qgis/QGIS/issues/32377) | Fechado (corrigido no 3.10 e master) | - |
| "ver formulário de feição" abre a feição/registro incorreto | [#33880](https://github.com/qgis/QGIS/issues/33880) | [PR #34009](https://github.com/qgis/QGIS/pull/34009) | A Fazer |
| setFilterExpression e o Filtro do QGIS produzem resultados diferentes | [#33454](https://github.com/qgis/QGIS/issues/33454) | Fechado (não é um problema do QGIS) | - |
| Interrupção ao usar visões do Oracle com chave primária definida como número sem precisão | [#31626](https://github.com/qgis/QGIS/issues/31626) | [PR #34312](https://github.com/qgis/QGIS/pull/34312) | A Fazer |
| O cliente WCS parou de funcionar em um serviço específico da versão 2.18 para a 3.x | [#33339](https://github.com/qgis/QGIS/issues/33339) | [PR #34300](https://github.com/qgis/QGIS/pull/34300) | A Fazer |
| Interrupção no teste de referência de relação | [#34779](https://github.com/qgis/QGIS/issues/34779) | [PR #34822](https://github.com/qgis/QGIS/pull/34822) | A Fazer |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces](https://www.oslandia.com/)
### Recurso: Correção de bugs por Bertrand Rix
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| A ferramenta de vértices e de aderência não funciona com algumas camadas se a aderência estivesse ativada ao carregar | [#33449](https://github.com/qgis/QGIS/issues/33449) | [PR #33757](https://github.com/qgis/QGIS/pull/33757) | N/A |
| Aderência impossível em um novo projeto com uma nova camada | [#32969](https://github.com/qgis/QGIS/issues/32969) | Duplicata | - |
| O cache da ferramenta de vértices não é atualizado após alterações em feições de linha | [#33947](https://github.com/qgis/QGIS/issues/33947) | Não será corrigido | - |
| "preencher anel" não aciona o cálculo correto da área na expressão de "valor padrão" | [#32377](https://github.com/qgis/QGIS/issues/32377) | Fechado (corrigido no 3.10 e master) | - |
| "ver formulário de feição" abre a feição/registro incorreto | [#33880](https://github.com/qgis/QGIS/issues/33880) | [PR #34009](https://github.com/qgis/QGIS/pull/34009) | A Fazer |
| setFilterExpression e o Filtro do QGIS produzem resultados diferentes | [#33454](https://github.com/qgis/QGIS/issues/33454) | Fechado (não é um problema do QGIS) | - |
| Interrupção ao usar visões do Oracle com chave primária definida como número sem precisão | [#31626](https://github.com/qgis/QGIS/issues/31626) | [PR #34312](https://github.com/qgis/QGIS/pull/34312) | A Fazer |
| O cliente WCS parou de funcionar em um serviço específico da versão 2.18 para a 3.x | [#33339](https://github.com/qgis/QGIS/issues/33339) | [PR #34300](https://github.com/qgis/QGIS/pull/34300) | A Fazer |
| Interrupção no teste de referência de relação | [#34779](https://github.com/qgis/QGIS/issues/34779) | [PR #34822](https://github.com/qgis/QGIS/pull/34822) | A Fazer |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Bertrand Rix](https://www.oslandia.com/)
### Recurso: Correção de bugs por Loïc Bartoletti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Fechar vértice para linha durante a edição | [#32359](https://github.com/qgis/QGIS/issues/32359) | [PR #34217](https://github.com/qgis/QGIS/pull/34217) | [PR #34285](https://github.com/qgis/QGIS/pull/34285) |
| Corrigir a vinculação do Grass no FreeBSD | relatado na lista de discussão do FreeBSD | [PR #34088](https://github.com/qgis/QGIS/pull/34088) | [PR #34238](https://github.com/qgis/QGIS/pull/34238) |
| \[Forma Regular\] Permitir desfazer clique ao digitalizar novas feições | [#25597](https://github.com/qgis/QGIS/issues/25597) | [PR #34080](https://github.com/qgis/QGIS/pull/34080) | [PR #34302](https://github.com/qgis/QGIS/pull/34302) |
| Remover Vértice Adicionado com Adicionar Corda Circular | [#29688](https://github.com/qgis/QGIS/issues/29688) | [PR #34058](https://github.com/qgis/QGIS/pull/34058) | [PR #34301](https://github.com/qgis/QGIS/pull/34301) |
| A faixa elástica (rubberband) não funciona corretamente com a digitalização de "Formas" em uma janela de mapa rotacionada | [#33287](https://github.com/qgis/QGIS/issues/33287) | Duplicata |  |
| Digitalização: LineStringZ não herda coordenadas Z de pontos se a linha começar por aderência a um ponto sem coordenada Z | [#33201](https://github.com/qgis/QGIS/issues/33201) | [PR #33642](https://github.com/qgis/QGIS/pull/33642) | [PR #33951](https://github.com/qgis/QGIS/pull/33951) |
| Dividir feição causa a interrupção do QGIS 3.4.6 | [#33408](https://github.com/qgis/QGIS/issues/33408) | Já corrigido |  |
| Corrigir o algoritmo de retângulo envolvente mínimo orientado | [#33532](https://github.com/qgis/QGIS/issues/33532) | [PR #34334](https://github.com/qgis/QGIS/pull/34334) | [PR #34338](https://github.com/qgis/QGIS/pull/34338) |
| erro com o ângulo retornado por orientedMinimumBoundingBox() | [#31371](https://github.com/qgis/QGIS/issues/31371) | Fechado. Falta de feedback |  |
| Corrigir a compilação com txt2tags \>= 3.5 | relatado diretamente pelo mantenedor do qgis no FreeBSD | [PR #34377](https://github.com/qgis/QGIS/pull/34377) | [PR #34389](https://github.com/qgis/QGIS/pull/34389) |
| Corrigir o menu de identificação quando uma expressão é usada como nome de exibição | não relatado | [PR #34361](https://github.com/qgis/QGIS/pull/34361) | [PR #34402](https://github.com/qgis/QGIS/pull/34402) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Loïc Bartoletti](https://www.oslandia.com/)
### Recurso: Correção de bugs por Sebastien Peillet
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Estender linha não funciona na camada compoundCurvedZ | [#32080](https://github.com/qgis/QGIS/issues/32080) | [PR #34055](https://github.com/qgis/QGIS/pull/34055) |  |
| Bug de design na seleção de atributos de feição | [#29542](https://github.com/qgis/QGIS/issues/29542) | [PR #34359](https://github.com/qgis/QGIS/pull/34359) |  |
| Incapaz de adicionar uma nova feição ao unir duas tabelas PostGIS | [#33148](https://github.com/qgis/QGIS/issues/33148) | [PR #34216](https://github.com/qgis/QGIS/pull/34216) |  |
| Copiar/Colar falha de uma camada para outra quando a camada tem restrições NOT NULL e os grupos de transação estão ativados | [#29603](https://github.com/qgis/QGIS/issues/29603) | Já corrigido por [PR #33688](https://github.com/qgis/QGIS/pull/33688) |  |
| O QGIS congela ao criar novos shapefiles | [#32069](https://github.com/qgis/QGIS/issues/32069) | Já corrigido |  |
| Oracle: as tabelas são listadas uma vez para Polígonos e outra para MultiPolígonos, mas ambas mostram todas as geometrias | [#32521](https://github.com/qgis/QGIS/issues/32521) | [PR #34358](https://github.com/qgis/QGIS/pull/34358) |  |
| BUG: corrigir resultado de camada inválida quando a versão do Oracle é inferior a 12 | não relatado | [PR #34546](https://github.com/qgis/QGIS/pull/34546) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Sebastien Peillet](https://www.oslandia.com/)
### Função: Correção de bugs por Nyall Dawson
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | 3.10 backport commit (GitHub) |
| --- | --- | --- | --- |
| Corrigir a avaliação de IN/NOT IN com strings semelhantes a números muito longos | [#34314](https://github.com/qgis/QGIS/issues/34314) | [Commit 167e0de](https://github.com/qgis/QGIS/commit/167e0de65b0106a3c19181a2c415c2b0ba0da117) | [Commit aca059a](https://github.com/qgis/QGIS/commit/aca059a82021cb05b58664d3b0f2db751b8f37df) |
| \[processamento\] A ferramenta Definir projeção da camada deve gravar arquivos .prj usando o formato ESRI WKT1 | [#34007](https://github.com/qgis/QGIS/issues/34007) | [Commit f41dd11e](https://github.com/qgis/QGIS/commit/f41dd11e9214b4d6ca5dcc31c6612a65d134ce83) | Enviado |
| Mostrar 'SRC desconhecido' na barra de status em vez de texto em branco quando o projeto estiver definido para um SRC desconhecido | [#33458](https://github.com/qgis/QGIS/issues/33458) | [Commit c6319b2](https://github.com/qgis/QGIS/commit/c6319b263992c9d52646096d851cab6c674125ff) | Enviado |
| Não forçar os usuários a fazerem uma escolha no diálogo de transformação de datum | [#34234](https://github.com/qgis/QGIS/issues/34234) | [Commit 644a552](https://github.com/qgis/QGIS/commit/644a5525ec08a77b4c703a7066c94802bbfa1036) | Enviado |
| Corrigir interrupção ao alterar a fonte de dados raster | [#34231](https://github.com/qgis/QGIS/issues/34231) | [Commit caf334e6](https://github.com/qgis/QGIS/commit/caf334e65b11f9ee1590f74fe395e97d92bbe699) | [Commit b4142c3](https://github.com/qgis/QGIS/commit/b4142c3832b9f14de97df08caf20a06dee12c02f) |
| Manipular o tipo de unidade \"m\" em strings WKT personalizadas em compilações do proj 6 | [#34196](https://github.com/qgis/QGIS/issues/34196) | [Commit bb20cee](https://github.com/qgis/QGIS/commit/bb20cee00a931da46b830f0d1e9565d9863f9ba3) | [Commit 97c50f9](https://github.com/qgis/QGIS/commit/97c50f929fbbdd9b3eaef8f8bdf423f9daa3a163) |
| Mostrar WKT de SRC completo para SRC personalizado nas propriedades da camada | [#33862](https://github.com/qgis/QGIS/issues/33862) | [Commit 19d58bda](https://github.com/qgis/QGIS/commit/19d58bda08c202b29020a3e9c485fac80350fc79) | [Commit 2908227](https://github.com/qgis/QGIS/commit/2908227f91ccfde245a0a608b50b7758b3eba8dd) |
| \[processing\] Corrigir o modelador desenhando linhas para a saída incorreta ao conectar caixas de saída verdes | Não relatados | [Commit 5ae9807](https://github.com/qgis/QGIS/commit/5ae9807303e909a504288d97a2efc4cc04a62670) | [Commit 528a45d](https://github.com/qgis/QGIS/commit/528a45d7453b7cbeb44450d5c81de80c8dd66611) |
| \[processing\] Corrigir a manipulação de geometrias multipartes em Pontos ao Longo da Geometria | [#34022](https://github.com/qgis/QGIS/issues/34022) | [Commit 3fb18a2](https://github.com/qgis/QGIS/commit/3fb18a2260cbc432e892a4dacbae0092a775ec9d) | [Commit ac3b446](https://github.com/qgis/QGIS/commit/ac3b446aead90d5ea5cab101807859e5ce6f1b44) |
| \[processing\] Corrigir valores QStringList que não são aceitos como valores válidos para parâmetros de múltiplos campos | Não relatados | [Commit abcb8d2](https://github.com/qgis/QGIS/commit/abcb8d20c66b3c235802b10e68d6abc34736e2c5) | [Commit d421313](https://github.com/qgis/QGIS/commit/d421313f05fd0e5a6974568eccd36c4213f41f8f) |
| \[processing\] Corrigir alguns nomes de campo que são rejeitados no modelador para parâmetros de campo único | Não relatados | [Commit 9bcd980](https://github.com/qgis/QGIS/commit/9bcd98094c015265e7e94c55f248248e56c24e51) | N/D - apenas 3.12 |
| Corrigir interrupção nas informações de feição do servidor | Não relatados | [Commit b3f37fde](https://github.com/qgis/QGIS/commit/b3f37fde9bc4785aebca29e6553d6c1de715f523) | Enviado |
| Corrigir estouro atribuindo double max para float, invalid min | Não relatados | [Commit 2b15e255](https://github.com/qgis/QGIS/commit/2b15e255eaf63f1d45b8e963fca7f9f9e4bf8d40) | N/D - apenas 3.12 |
| Corrigir interrupção em QgsGeometryDuplicateCheck devido a uso de heap após liberação (use after free) | Não relatados | [Commit 195576e](https://github.com/qgis/QGIS/commit/195576e57f0aff064e962ce16b37533ab4924dce) | [Commit dc647bc](https://github.com/qgis/QGIS/commit/dc647bc56fb37207a75d55638926e7a2db75a8be) |
| Corrigir interrupção na destruição de QgsPointLocator, se o objeto for destruído enquanto a indexação estiver ocorrendo em segundo plano | Não relatados | [Commit 08adb23](https://github.com/qgis/QGIS/commit/08adb23a7ec284a2f84ecf7ac469fbe9004ab57e) | N/D - apenas 3.12 |
| Corrigir interrupções ao ler determinados arquivos raster reamostrados | [#33711](https://github.com/qgis/QGIS/issues/33711) | [Commit b2c5a45](https://github.com/qgis/QGIS/commit/b2c5a456fa4e9613ac33b8aaaed774ad3b7293a1) | [Commit 388277e](https://github.com/qgis/QGIS/commit/388277e642d99b93bd7f25197d6418b5dfb888bd) |
| Corrigir uso após liberação (use after free) no símbolo de ponto 3D | Não relatados | [Commit df7979c](https://github.com/qgis/QGIS/commit/df7979cf94c43352cd10db97c16075b8816ec6c4) | [Commit 7204de2](https://github.com/qgis/QGIS/commit/7204de27f3305146fbd6f8e32355c365030afc31) |
| Corrigir vazamentos na camada de símbolos do gerador de geometria | Não relatados | [Commit 1610fb8](https://github.com/qgis/QGIS/commit/1610fb8766a13351bb303ee3bfd6301dbdc6648b) | [Commit 3944db4](https://github.com/qgis/QGIS/commit/3944db47dda6b08ea4b22f61c5e72d97597362b1) |
| Corrigir interrupção na renderização em compilações do proj 6 | [#33902](https://github.com/qgis/QGIS/issues/33902) | [Commit 8a71091](https://github.com/qgis/QGIS/commit/8a7109163a9362af2a5e0187cf2b57fc0219fe59) | [Commit f41076d](https://github.com/qgis/QGIS/commit/f41076d45f5f259c50e3ead2cac4d664be11bbfb) |
| Não tentar rotular geometrias vazias | [#33931](https://github.com/qgis/QGIS/issues/33931) | [Commit 1144974](https://github.com/qgis/QGIS/commit/11449743788f3fd346c01c46cff01bcf3f84edf0) | N/D - apenas 3.12 |
| Corrigir interrupções ao tentar exportar camadas raster reprojetadas | [#33801](https://github.com/qgis/QGIS/issues/33801) | [Commit bbd055c](https://github.com/qgis/QGIS/commit/bbd055ca13a3d6ee150251222d73e3b9e76d94c5) | [Commit 2fff8e1](https://github.com/qgis/QGIS/commit/2fff8e1205daffafa257b9312cc2c005b5e3017e) |
| Corrigir problemas de codificação de Shapefile | [#21264](https://github.com/qgis/QGIS/issues/21264) | Enviado | Adiado para 3.10.4 |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
