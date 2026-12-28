---
HasBanner: false
draft: false
releaseDate: '2016-07-08'
section: projeto
sidebar: true
title: Alterações no QGIS 2.16
type: visual-changelog

---
{{<content-start >}}
# Alterações no QGIS 2.16{#changelog216 }
![image1](images/projects/b4bbe21d5002a4b73ba27f5abf4e4aaea61d161f.png)

Data de lançamento: 08-07-2016

Este é o registro de alterações para a próxima versão do QGIS - versão 2.16.0 \'Nødebo\'. O Departamento de Geociência e Gerenciamento de Recursos Naturais, Faculdade de Florestas e Paisagem em Nødebo, sediou a Primeira Conferência Internacional do QGIS e o encontro de desenvolvedores em maio de 2015.

**Este não é um lançamento de Longa Duração**

Esse lançamento não é designado como uma versão Long Term Release (LTR). Os usuários que desejam ter uma versão do QGIS que não muda e recebe correções de bugs durante pelo menos 1 ano são convidados a utilizar a atual versão LTR 2.14 (que agora se torna a nossa LTR oficial com o lançamento do QGIS 2.16).

**Novos recursos no QGIS 2.16 \'Nødebo\'**

Se você estiver atualizando a partir do QGIS 2.14, você encontrará muitos novos recursos nesta versão. Encorajamos você a examinar os registros de alterações para [versões anteriores](https://www.qgis.org/en/site/forusers/visualchangelogs.html), pois esta versão do QGIS 2.16 inclui todos os recursos publicados nessas versões também.

Sempre que novos recursos são adicionados ao software, eles introduzem a possibilidade de novos bugs - se você encontrar algum problema com este lançamento, registre um chamado [no Rastreador de Bugs do QGIS](http://hub.qgis.org).

[![Apresentando Nødebo](images/pronouncingnodebo.png)](http://www.youtube.com/watch?v=GKg2SHmBExs)

Pronunciando Nødebo\...

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas que doam seu tempo e esforço (ou financiam pessoas para fazê-lo). Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [qgis.org](https://qgis.org) e dê uma mãozinha!

O QGIS é apoiado por doadores e patrocinadores. Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Se você gostaria de se tornar um patrocinador oficial do projeto, por favor visite [nossa página de patrocínio](https://qgis.org/en/site/about/sponsorship.html#sponsorship) para detalhes. Patrocinar o QGIS nos ajuda a financiar nossos encontros semestrais de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - nosso agradecimento muito especial a todos os nossos patrocinadores!

O QGIS é um software livre e você não tem obrigação de pagar nada para usá-lo - de fato, queremos encorajar pessoas de todos os lugares a usá-lo, independentemente do seu status financeiro ou social - acreditamos que capacitar pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade. Se você puder apoiar o QGIS, você pode [![doar aqui](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://qgis.org/en/site/getinvolved/donations.html).

{{<table-of-contents >}}
## Patrocinadores do QGIS versão 2.16.0
Anualmentre também recebemos apoio de várias organizações que valorizam o trabalho que fazemos e que gostariam de facilitar o esforço sustentado de desenvolvimento que vai para o projeto. Estes patrocinadores estão listados abaixo com o nosso agradecimento!

{{<fund type="changelog" >}}
## Geral
### Recurso: Copiando feições no formato GeoJSON
A configuração anterior para incluir WKT ao copiar feições foi substituída por uma escolha de copiar feições como \"Texto simples, apenas atributos\", \"Texto simples, geometria WKT\" e uma nova opção \"GeoJSON\". Quando definido como \"GeoJSON\", copiar feições no QGIS colocará uma representação em texto GeoJSON das feições na área de transferência para fácil colagem em outros aplicativos/Código JavaScript. Essas configurações podem ser encontradas em `Configuração -> Opções -> Fontes de dados -> Copiar feições como`.

![image95](images/entries/826068a22b7e7d472720f2404e293fc81de32850.gif)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Armazene marcadores espaciais no arquivo de projeto
Se você estiver criando um marcador espacial, agora pode escolher armazenar o marcador no arquivo de projeto ativo. Percorra o painel de marcadores para encontrar a caixa de seleção que habilita esse recurso.

![image96](images/entries/fe01b36ab39b8cc21e6ec875c4baadc890cf6519.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Stéphane Brunner](http://www.camptocamp.com/)
### Recurso: Suporte para mensagens GNSS GNRMC
O QGIS agora pode lidar com dados de satélite GLONASS (linhas \$GN\*) para obter uma posição mais precisa de receptores GPS/GNSS externos.

![image97](images/entries/9d13c0c632da1e70199f035ce5a186c018da2cef.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por Ondřej Fibich
### Funcionalidade: Cole feições GeoJSON diretamente no QGIS
O manipulador de área de transferência do QGIS agora pode analisar muitos formatos de texto adicionais, incluindo suporte nativo para coleções de recursos do GeoJSON. Isso permite que você copie e cole strings GeoJSON diretamente no QGIS e as converta automaticamente em recursos e geometrias do QGIS.

![image98](images/entries/b649df59dc031b26896e9bba2e20c8380081b741.gif)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Funcionalidade: Melhorias nas dicas de mapa
- A visibilidade do Maptip agora é preservada nas sessões
- Maptips agora pode mostrar conteúdo HTML, incluindo imagens, vídeos e links de URL

![image99](images/entries/96467c2c86ede6392190f021d266ee0e7ed6cbb5.png.400x300_q85_crop.webp)

Este recurso foi financiado por [OPENGIS.ch GmbH](http://www.opengis.ch)

Este recurso foi desenvolvido por [Marco Bernasocchi (OpenGIS.ch)](http://www.opengis.ch)
### Recurso: ícones MIME de desktop para tipos de arquivo QGIS
Agora é mais fácil reconhecer e diferenciar os tipos de arquivo do QGIS no gerenciador de arquivos do seu sistema operacional. Agora existem ícones MIME de área de trabalho para os seguintes tipos de arquivo:
- \ *. qgs - arquivo do projeto QGIS
- \ *. qml - arquivo de configurações da camada
- \ *. qlr - arquivo de definições de camada
- \ *. qpt - Arquivo de modelo do Composer

![image100](images/entries/9161a4c36a0149b32cd18119954ac32ce42788a6.PNG.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Alexandre Neto](https://gisunchained.wordpress.com/)
## Interfaçe de usuário
### Recurso: Ampliador da tela do mapa
Uma ferramenta de ampliação foi adicionada ao QGIS, que permite ampliar o mapa em uma determinada escala. Isso permite aumentar o zoom em um mapa sem alterar a escala do mapa, facilitando o ajuste preciso das posições de rótulos e símbolos. Além disso, um valor de ampliação padrão pode ser definido nas configurações, o que é muito útil para telas de alta resolução!

![image41](images/entries/4991ffccebf8da94cd01acc1139f52d389731549.gif)

Este recurso foi financiado por [the QWAT project](https://github.com/qwat)

Este recurso foi desenvolvido por [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Funcionalidades: Melhorias nas ferramentas de aproximar/afastar
QGIS 2.16 traz melhorias na forma como você pode ampliar e reduzir a tela do mapa.
- Manter pressionado `Ctrl` enquanto usa a roda do mouse para aproximar ou afastar agora resulta em um zoom mais refinado. Esse comportamento alinha a tela com o compositor.
- Pressionar `Ctrl++` ou `Ctrl+-` executa uma aproximação/afastamento imediata na tela do mapa
- Quando determinadas ferramentas de mapa estão ativas, você pode executar uma aproximação no estilo de mapa web mantendo pressionada a tecla `Shift` e arrastando um retângulo no mapa para aproximar nessa área. Isso está habilitado para as ferramentas de mapa que não são ferramentas de seleção (já que elas usam shift para adicionar à seleção) e ferramentas de edição.

![image42](images/entries/5817785cf3d18db78669c2eb2c2be0cf606c3783.gif)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Editor de gradiente interativo reprojetado
O editor gradiente de rampa foi reformulado com controles interativos para facilitar a manipulação de gradientes. A caixa de diálogo agora também inclui um gráfico interativo para modificar as paradas de gradiente por meio dos valores de cor HSV ou RGB. O novo editor apresenta:
- arraste para mover as paradas de cor
- clique duplo para adicionar um novo nó
- pressionar delete irá remover o nó selecionado
- pressionando as teclas de seta irá mover a parada selecionada, e segurando shift enquanto pressionar uma tecla do cursor resulta em um movimento maior
- arraste e solte uma cor no widget para adicionar uma nova parada

![image43](images/entries/dca557436392cf51e05a0c77fa915b5e94013d2c.gif)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Funcionalidade: Escolha da visualização padrão para o diálogo de atributos
DiálogoNas versões anteriores do QGIS, o diálogo de atributos sempre seria aberto na exibição de tabela. Agora, você tem a opção de sempre padronizar a caixa de diálogo para a visualização de tabela, a visualização de formulário ou para lembrar a última visualização usada.

![image44](images/entries/53f72a9cf1bf32d73eb5174c37e54c60002b9707.gif)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Funcionalidade: Melhorias nas janelas de calendário
A data de hoje agora está destacada nos elementos pop-up do calendário, facilitando a seleção de uma data em relação ao dia atual.

![image45](images/entries/83b0414698c309c7afacb9da1b01370cff94497d.gif)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Colhedores de cores aprimorados
Os menus suspensos dos botões coloridos agora mostram uma roda de cores, permitindo ajustes muito rápidos às cores.

![image46](images/entries/1f485fa58f218aa481acf0c118907a1cd60fd682.gif)

Este recurso foi desenvolvido por [Nathan Woodrow](http://nathanw.net)
### Funcionalidade: Copia o conteúdo da célula da tabela de atributos
Um novo item de menu de contexto chamado `Copiar conteúdo da célula` agora está disponível no menu aberto por um clique com o botão direito em uma célula dentro da tabela de atributos. Quando este botão é clicado, o conteúdo da célula é copiado para a área de transferência, independentemente do tipo de elemento.

![image47](images/entries/968170742ce1d075c6ab1c462e682ea4fd8c5225.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Recurso: Suporte aprimorado ao HiDPI
Os usuários da tela HiDPI perceberão uma interface de usuário aprimorada à medida que mais trabalho for feito para atualizar ícones de imagens SVG. A partir do QGIS 2.16, todas as barras de ferramentas agora são compatíveis com HiDPI.

![image48](images/entries/e60e55de87e8d2558134f9c9552ef41295642217.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Funcionalidade: Melhorias no comportamento da ferramenta de seleção do mapa
O comportamento das ferramentas de seleção baseadas em mapas foi refinado, com as seguintes alterações:

Para seleções de clicar e arrastar:
- manter `Shift` = adicionar à seleção
- manter `Ctrl` = subtrair da seleção
- manter `Ctrl+Shift` = interceptar com a seleção atual
- manter `Alt` (pode ser usado com `Shift`/`Ctrl` também) = alterar do modo de seleção "intercepta" para "contém totalmente"

Para seleções com um clique:
- manter `Shift` ou `Ctrl` = alternar se a feição está selecionada (ou seja, adicionar à seleção atual ou remover da seleção atual)

Essa alteração alinha o comportamento da tela com outros aplicativos de design e também com o comportamento do compositor.

![image49](images/entries/4688ab87c97f9c773a62e3c1d5ceaa615cab8b0e.gif)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Atualizações na Documentação
### Funcionalidade: Documentação QGIS 2.14
Tendo agora uma maneira automática de criar um ticket no repositório de documentação para cada novo recurso no QGIS, temos certeza de que todos os novos recursos estão agora na documentação.

A equipe de documentação trabalhou intensamente em três versões do QGIS: 2.10, 2.12 e 2.14, de modo que a documentação agora está atualizada para a liberação de longo prazo atual do QGIS. São cerca de 180 novos recursos documentados em 4 meses.

Se você acha que há alguns recursos ausentes na documentação, sinta-se à vontade para adicionar um novo ticket, escrever um pequeno texto para descrevê-lo ou enviar uma contribuição melhor.

A equipe de documentação também trabalhou na melhoria das diretrizes de documentação para facilitar o processo de contribuição para novos redatores de documentação e ajudar os tradutores.

A equipe de documentação agora trabalhará duro nos próximos meses para documentar a versão estável atual (2.16) do QGIS.

![image51](images/entries/3d6aea22a76278945fcbaebcb6e959c6f4f8790e.png.400x300_q85_crop.webp)

Verifique o marco 2.10, 2.12 e 2.14 para ver todo o trabalho de documentação que ocorreu:
- <https://github.com/qgis/QGIS-Documentation/milestone/5>
- <https://github.com/qgis/QGIS-Documentation/milestone/4>
- <https://github.com/qgis/QGIS-Documentation/milestone/3>

### Recurso: Documentação do sistema de autenticação no manual do usuário
Os recursos do sistema de autenticação introduzidos em versões anteriores do QGIS (2.12 e 2.14) agora estão totalmente documentados no manual do usuário, e serão uma grande contribuição para a compreensão e adoção do sistema.

![image50](images/entries/2408c7661583ab3114123624225f8f8422c634a3.png.400x300_q85_crop.webp)

Este recurso foi financiado por [Boundless](http://boundlessgeo.com/)

Esta funcionalidade foi desenvolvida por Larry Shaffer
## Simbologia
### Funcionalidade: Camada de símbolos de seta
A camada de símbolos "seta" é uma camada de símbolos que permite desenhar setas retas ou curvas a partir de uma camada de linhas.

No modo curvado, os nós da camada de linha à qual essa camada de símbolo é aplicada são usados como pontos de controle para arcos de círculo. As setas podem ser preenchidas com qualquer estilo de preenchimento existente que o QGIS suporte. As opções também permitem selecionar o tipo de seta (com uma ou duas cabeças, simples ou metade), sua largura (que pode ser variável) e tamanho das cabeças.

![image52](images/entries/000cc7827fe96aa72aedb646e6497cc69a050396.png.400x300_q85_crop.webp)

Este recurso foi financiado por [MEEM (French Ministry of Sustainable Development)](http://www.developpement-durable.gouv.fr/) e Andreas Neumann

Este recurso foi desenvolvido por [Hugo Mercier](http://oslandia.com/)
### Recurso: Novo tipo de camada de símbolo \"Marcador preenchido\"
Um \"marcador preenchido\" é semelhante à camada de símbolo de marcador simples, exceto que ele usa um subsímbolo de preenchimento para renderizar o marcador. Isso permite o uso de todos os estilos de preenchimento (e contorno) existentes do QGIS para renderizar marcadores, p.ex., preenchimentos em gradiente ou de dispersão de formas.

![image53](images/entries/6107e2a6192e6d459fce2f0a1d9da99680dc53b0.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Funcionalidade: Nova acessibilidade e símbolos de baixa visão
Símbolos adicionais de acessibilidade e baixa visão agora estão disponíveis na coleção de símbolos SVG do QGIS.

![image54](images/entries/7f6fc338b6f85fb59cd6e5e79b27899724e1c33e.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Funcionalidade: Novos símbolos de marcadores simples
- semicírculo, terceiro, círculos de um quarto
- marcadores de meio triângulo
- preenchido marcadores de cruz e hexágono
- marcador de elipse de diamante

![image55](images/entries/e5f7ea942c155a0a8dff05c60aca0f299907ee02.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Recurso: Renderizador "Sem símbolo"
Usando o novo renderizador \"Sem símbolo\" no QGIS 2.16, nenhum símbolo será desenhado para as feições, mas rótulos, diagramas e outras partes que não são símbolos ainda serão exibidos.

As seleções ainda podem ser feitas na camada na tela e os recursos selecionados serão renderizados com um símbolo padrão. Os recursos que estão sendo editados também serão exibidos.

Isso se destina a ser um atalho útil para camadas para as quais você deseja mostrar apenas rótulos ou diagramas, e evita a necessidade de renderizar símbolos com preenchimento/borda totalmente transparentes para conseguir isso. Pode não parecer útil pelo título - mas é um atalho bastante útil!

![image56](images/entries/4e02691b64446f5a36f4faf3cc4906726cf57aad.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Funcionalidade: Maior controle sobre a renderização do ponto de preenchimento do centróide
Uma opção foi adicionada para controlar se o marcador é desenhado em todas as partes ou em uma única parte de vários recursos.

![image57](images/entries/1a5e1daeefff5beb028c3230fffd86624974acea.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Recurso: configuração de contorno para símbolo de marcadores de fonte
O símbolo de marcadores de fonte agora pode ter contorno, o que pode ajudar a aumentar a visibilidade desses símbolos, adicionando uma cor de buffer de contorno. Caracteres de fonte habilitados para Emoji podem servir como marcadores agradáveis quando usados com um contorno espesso.

![image58](images/entries/be266e3dace9cc7011bfea6bab34ee8e4ade414e.jpeg.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Funcionalidade: estilo de junção de contorno de controle para marcadores simples, de elipse e de fonte
Os usuários agora podem alterar o estilo de junção de contornos para marcadores simples, de elipse e de fonte, a fim de ajustar sua simbologia.

![image59](images/entries/c6b3a2f051a8c4e3f82c5cb6a995ae150acccb4b.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Funcionalidade: Nova ferramenta de mapas para o ajuste interativo de símbolos de pontos
Permite definir o deslocamento de um ponto se ele estiver vinculado a um campo usando substituições definidas por dados. O campo de deslocamento deve ser um campo de texto. A ferramenta de mapa para definir interativamente o deslocamento está na barra de ferramentas `Digitalização avançada` no grupo de ícones com a ferramenta `Rotacionar símbolos de ponto`. Veja a animação em anexo para um exemplo. Observe que, ao fazer ajustes subsequentes no deslocamento, você deve arrastar a partir do marcador de vértice do ponto original, e não da posição atual do símbolo renderizado no mapa.

![image60](images/entries/56a9953a6923d6b9b481b099a5a9dfec0146ba90.gif)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Dock Estilo
O painel de estilo é uma nova maneira muito mais eficiente de gerenciar estilos de camada no QGIS. Ele suporta uma pré-visualização ao vivo das alterações de estilo conforme são feitas, suporte completo a desfazer/refazer e um fluxo de trabalho com menos distrações enquanto você prepara a cartografia do seu mapa. Para uma visão geral abrangente dos recursos do painel de estilo, consulte [painel de estilo parte 1](https://nathanw.net/2016/06/25/improving-you-styling-with-the-qgis-style-dock-part-1/) e [painel de estilo parte 2](https://nathanw.net/2016/06/29/qgis-style-dock-part-2-plugin-panels/).

![image61](images/entries/92389e4750d63c3842286fa43fe5ef2214f7c6dd.gif)

Este recurso foi desenvolvido por [Nathan Woodrow](https://nathanw.net/)
## Rótulo
### Funcionalidade: as ferramentas de mapa de rotulagem agora funcionam com rotulagem baseada em regras
Nas versões anteriores do QGIS, quando a rotulagem baseada em regras estava em vigor, não era possível usar as ferramentas do mapa de rotulagem para posicionar e rotacionar interativamente posições de rótulos. Isso agora é suportado.

![image62](images/entries/fffc27648a04732d7d051734705ccef544b24fba.gif)

Esta funcionalidade foi desenvolvida por Martin Dobias
## Diagramas
### Recurso: entradas de legenda para o tamanho do diagrama
Uma nova aba "legenda" foi adicionada às propriedades do diagrama, permitindo que tanto a legenda de atributos existente quanto uma nova legenda de tamanho sejam ativadas/desativadas. A legenda de tamanho possui um símbolo de marcador configurável.

![image63](images/entries/eb51ab12f096acf0422786510fc15324060fe9e1.png.400x300_q85_crop.webp)

Este recurso foi financiado por [ADUGA](http://www.aduga.org/)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Seleção de unidade para largura de contorno
A seleção da unidade de largura de contorno agora está disponível. Isso permite que um diagrama de tamanho de unidade de mapa aumente e diminua com base na escala do mapa, mantendo uma largura fixa de contorno milimetrado.

![image64](images/entries/932c792c43a94b8236ea803ae334c1a3d9f447ef.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](http://imhere-asia.com/)
### Funcionalidade: Diagramas comportam-se como rótulos e podem ser gerenciados pela barra de ferramentas
Originalmente, havia uma barra de ferramentas para os rótulos, onde podia-se:
- ajustar as opções de rotulagem para a camada atual
- realce os rótulos fixados. O realce é verde na camada editável, em azul caso contrário.
- fixar ou soltar etiquetas
- mover, mostrar e esconder rótulos

Com esta nova funcionalidade, uma nova ferramenta está disponível na barra de ferramentas de rótulos que permite ajustar as propriedades de diagramas para a camada atual. Além disso, cada ferramenta mencionada acima pode ser totalmente utilizada para diagramas também.

![image65](images/entries/eb337b7d02cd7ecb923134de80a63aa62c3e8bb8.png.400x300_q85_crop.webp)

Este recurso foi financiado pelo [MEEM (Ministério Francês do Desenvolvimento Sustentável)](http://www.developpement-durable.gouv.fr/)

Este recurso foi desenvolvido por [Paul Blottiere (Oslandia)](http://oslandia.com/)
## Renderização
### Funcionalidade: Novas opções para simplificação imediata
O usuário pode selecionar o algoritmo a ser usado quando a simplificação do lado local é executada para desenhar geometrias mais rapidamente. Agora, o QGIS fornece três algoritmos:
- Distância (algoritmo padrão e a única opção disponível em versões anteriores do QGIS)
- SnapToGrid
- Visvalingam

Esta alteração também move a simplificação local "em tempo real" das classes de provedor e iterador para o código de renderização. Isso evita casos em que a simplificação altera a geometria obtida de provedores de dados vetoriais, afetando possivelmente a simbologia baseada em regras e outras baseadas em expressões. Isso é importante quando você tem expressões que usam a geometria da feição (p.ex., cálculo de área) - queremos ter certeza de que esses cálculos sejam feitos na geometria original, e não nas simplificadas.

![image66](images/entries/9460e7d5f10a8c89697cef1f80674ca30d1c3aef.jpg.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Alvaro Huarte](https://es.linkedin.com/in/alvarohuarte)
### Funcionalidade: Classificação por quantis para camadas raster
Esta opção pode ser encontrada para rasters pseudocoloridos de banda única no diálogo de `modo` de classificação.

![image67](images/entries/844d12273c1d3d42e5f1b20367e92bc1144b77fe.png.400x300_q85_crop.webp)

Esta funcionalidade foi desenvolvida por Piers Titus van der Torren
### Recurso: Renderizador de sombreamento ao vivo
O QGIS 2.16 possui um novo renderizador raster que criará dinamicamente um modelo de relevo sombreado a partir de um Modelo Digital de Elevação.

![image68](images/entries/62f9492d1949677e316625b415ec732e63fcd3ec.gif)

Este recurso foi desenvolvido por Asger Skovbo Petersen e Nathan Woodrow
## Digitalização
### Recurso: Modo de bloqueio \"Repetitivo\" para restrições
Quando habilitados, os bloqueios repetitivos não são limpos automaticamente quando um novo ponto é adicionado. Eles são úteis quando a mesma restrição deve ser repetida para vários pontos (p.ex., adicionar vértices que estejam sempre a 50 metros de distância). Esta funcionalidade está disponível no `Painel de Digitalização Avançada`.

![image69](images/entries/f7dced55540bf500c4d9ca5a0efa9bef617c86e5.gif)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Estender geometrias de polilinhas com a ferramenta de reformulação
A ferramenta de reformulação agora permite estender polilinhas, iniciando uma reformulação no ponto inicial ou final de uma linha.

![image70](images/entries/52726f3b8cd8b62d63a32b9628dd8d3cef53172c.gif)

Esta funcionalidade foi desenvolvida por Martin Dobias
### Funcionalidade: Tolerância de segmentação
O suporte foi adicionado para definir a tolerância de segmentação (ângulo máximo ou diferença máxima). Esta configuração controla a forma como os arcos circulares são renderizados. Quanto menor o ângulo máximo (em graus) ou a diferença máxima (em unidades do mapa), mais segmentos de linha reta serão usados durante a renderização. Você pode encontrar esta opção em `Configurações -> Opções -> Renderização -> Segmentação de Curva`.

![image71](images/entries/c86e3cd9ebab19e1581568eb5804c69ba279787d.png.400x300_q85_crop.webp)

Esse recurso foi desenvolvido por Marco Hugentobler
## Gestão de dados
### Funcionalidade: Novas opções de configuração para a tabela de atributos
- Permitir reordenar as colunas da tabela de atributos (via clique direito no cabeçalho do nome do campo \--\> diálogo \"Organizar Colunas\"; arraste e solte para reordenar)
- Permitir adicionar uma nova coluna à tabela de atributos para manter botões para acionar uma ação com base no recurso escolhido
- Colunas podem ser escondidas na tabela de atributos (clicando com o botão direito no nome do campo)
- QGIS agora lembra a largura de qualquer coluna redimensionada

![image72](images/entries/4ac86473163c0b1e322343de1e4013262c2492ce.gif)

Este recurso foi financiado por [Cantão de Zug, Suíça](http://geo.zg.ch/) e [MEEM (Ministério Francês do Desenvolvimento Sustentável)](http://www.developpement-durable.gouv.fr/)

Este recurso foi desenvolvido por [Stéphane Brunner (Camptocamp)](http://www.camptocamp.com/) e [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch/)
### Funcionalidade: Várias colunas em formulários de atributo
Ao usar o designer de arrastar e soltar, um usuário pode especificar quantas colunas os campos devem ser distribuídos.

Para habilitar várias colunas na aba \"Campos\" das propriedades da camada:
- Certifique-se de que está utilizando o modo de formulário do desenhador de arrastar e soltar
- Clique duas vezes em contêineres de grupos, como guias ou grupos
- Uma pequena caixa de diálogo aparecerá onde você pode selecionar o número de colunas

A ordem será a primeira coluna, a segunda coluna, a nª coluna, a próxima linha, etc.

![image73](images/entries/f8297ba9ee600c3d41114db96f56b00bb278ba4e.gif)

A ordem será a primeira coluna, a segunda coluna, a n-ésima coluna, a próxima linha, etc.

Recurso: Controle sobre os atributos a exportar ao salvar uma camada vetorial
### Recurso: controle sobre atributos para exportar ao salvar uma camada vetorial
Caixas de seleção foram adicionadas para que você possa selecionar quais atributos deseja incluir na exportação, e agora você também tem a opção de gravar valores \"exibidos\" em vez de valores brutos. Esta opção é útil para camadas com relações, onde você gostaria que um valor literal fosse incluído em vez de um identificador numérico.

Dependendo do formato dos dados, o \"valor exibido\" é ativado por padrão, p.ex., para exportação para formatos de planilha (ODF, XLSX, CSV/Texto).

![image74](images/entries/1c9b2b234c1ccb7a1b92af1f5856817f65dc70f1.png.400x300_q85_crop.webp)

Este recurso foi parcialmente financiado pelo [Cantão de Zug, Suíça](http://geo.zg.ch/)

Esta funcionalidade foi fundada por Jürgen Fischer, Even Rouault
### Funcionalidade: Visualização de formulários: coluna lateral agora classificável
No modo de formulários da tabela de atributos do QGIS, há uma coluna lateral que pode ser usada para saltar diretamente para um recurso específico. Até esta versão, essa visão lateral não era classificável. Para classificar, era preciso pular para o modo de tabela e depois voltar para o modo de formulário. Agora é possível classificar diretamente o recurso pela visualização do atributo do recurso no painel lateral, escolhendo a função de classificação no botão suspenso de expressão acima da coluna lateral.

![image75](images/entries/3d6b97523db9d4389e5dbac8f0befb10d9d8f020.png.400x300_q85_crop.webp)

A ordem será a primeira coluna, a segunda coluna, a n-ésima coluna, a próxima linha, etc.

Recurso: Widget de referência de relação: atalho para adicionar novos valores
### Recurso: widget de referência de referência: atalho para adicionar novos valores
O widget de referência de relação foi aprimorado para permitir extensões mais rápidas de listas de valores relacionados. Se a caixa de seleção \"Permitir adicionar novos recursos\" estiver habilitada nas propriedades do widget (acessada através da aba \"Campos\" nas propriedades da camada), um botão de adição verde aparecerá à direita do widget. Após pressionar o botão \"Mais\", o diálogo da tabela relacionada abrirá no modo \"novo registro\"; onde é possível adicionar uma entrada adicional.

![image76](images/entries/5788b370bc8535629699d8b69656335974ca6feb.png.400x300_q85_crop.webp)

A ordem será a primeira coluna, a segunda coluna, a n-ésima coluna, a próxima linha, etc.

Recurso: Widget de referência de relação: atalho para adicionar novos valores
### Funcionalidade: Melhorias na exportação de DXF
O suporte foi adicionado para rotulagem baseada em regras e símbolos rotacionados e para a saída de geometrias 3D.

![image77](images/entries/8a21b400f4e417df6e25f32c8b23191f1ff83628.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Jürgen Fischer
### Recurso: widgets de nível superior no designer de arrastar e soltar
Agora é possível colocar widgets diretamente no formulário com o criador de arrastar e soltar. Um formulário de designer de arrastar e soltar pode, portanto, existir sem nenhuma aba.

![image78](images/entries/720df275d40a2d527f2492bde7db4dcdc94fc3da.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Matthias Kuhn](http://www.opengis.ch)
### Recurso: selecione com base em formulário e filtre
No QGIS 2.16, um novo modo foi adicionado ao diálogo da tabela de atributos para pesquisar e filtrar feições. Quando ativado (usando um botão na barra de ferramentas ou pressionando `CTRL+F`), o diálogo mudará para a vista de formulário e todos os elementos serão substituídos por sua variante de empacotamento de elemento de pesquisa.

Ao lado de cada widget há um botão de ferramenta com opções para controlar o comportamento de pesquisa/filtro para esse campo, p.ex., \"igual a\", \"diferente de\", \"é nulo\", \"maior que\", etc., com as opções apresentadas correspondendo ao campo e ao tipo de widget correspondentes.

Novos botões aparecem na parte inferior do formulário para selecionar recursos correspondentes (com opções para adicionar / selecionar seleção / selecionar na seleção atual) ou filtrar recursos na tabela (com opções para adicionar recursos a um filtro atual ou restringir ainda mais um filtro atual).

Você também pode acessar este modo com a nova opção \"Selecionar por Valor\", ou pressionando F3 com uma camada selecionada.

![image79](images/entries/481596921dd3e432cb4414b42e17fce6e7d9e84c.gif)

Este recurso foi financiado pelo SIGE, Cidade de Uster, Morges

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Funcionalidade: Cria camadas GeoPackage
O formato [GeoPackage](http://www.geopackage.org) é um padrão aberto para dados geoespaciais que deve estar no seu radar como um substituto para o formato ESRI Shapefile. Ele resolve muitas deficiências do formato de arquivo shape, incluindo limitações no número e na largura dos campos. No QGIS 2.16, agora é fácil criar um novo GeoPackage, pois ele foi integrado à barra de ferramentas `Camada` e ao menu `Camada -> Criar Camada`.

![image80](images/entries/34cfb4a4532464ab1983e561228a9a16d16dfd54.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido pela Even Rouault
### Recurso: restrições em widgets
Nas versões anteriores do QGIS, não havia como verificar a validade dos valores inseridos por um usuário para os atributos de uma feição. Agora, um usuário pode especificar uma restrição em cada widget no formulário de atributos de uma camada. As restrições são criadas usando expressões do QGIS, p.ex., `"min_population" > 50000`. Uma caixa de seleção \"Não Nulo\" também está disponível para indicar que um valor deve ser inserido para o campo. Além disso, texto descritivo pode ser adicionado para fornecer ao usuário um feedback útil quando uma restrição falhar.

As restrições são avaliadas em tempo real enquanto o usuário modifica uma feição. Uma dica de ferramenta está disponível em qualquer campo que possua uma restrição, mostrando a expressão da restrição, o resultado da avaliação e uma descrição da restrição. Uma barra de mensagem também será exibida na parte superior do formulário resumindo quaisquer campos que não atendam aos critérios de restrição.

![image81](images/entries/ab562b71015b29b17a6b86e8e3c5f71838e25d50.png.400x300_q85_crop.webp)

Este recurso foi financiado pelo [projeto QWAT](https://github.com/qwat) e pelo [Cantão de Zug, Suíça](http://geo.zg.ch/)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](http://www.opengis.ch) e [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Feição: Editar atributos de várias feições simultaneamente
Esta alteração permite que os atributos de várias feições sejam editados simultaneamente. Ela é ativada quando o diálogo da tabela de atributos está no \"modo de formulário\", através de um novo botão \"edição múltipla\" na barra de ferramentas. Há também um atalho para editar várias feições selecionadas usando `Editar -> Modificar Atributos das Feições Selecionadas`.

Neste modo, as alterações de valor de atributo serão aplicadas a todas as feições selecionadas. Novos widgets aparecem ao lado de cada widget de editor, permitindo exibir o estado atual de edição múltipla e reverter alterações campo a campo.

As alterações são feitas como um único comando de edição, portanto, pressionar desfazer reverterá as alterações de atributos para todas as feições selecionadas de uma vez.

O modo de edição múltipla está disponível apenas para formulários gerados automaticamente e de arrastar e soltar - ele não é suportado por formulários de interface personalizada.

![image82](images/entries/d0d864bec8d2ec5bd1fa12e48ad7268a30455c82.gif)

Este recurso foi financiado por [Kanton Basel Stadt](http://www.geo.bs.ch/)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Camada legenda
### Recurso: Nova opção para dar zoom no intervalo de escala visível de uma camada
Para camadas com um intervalo de escala visível definido, selecionar esta opção definirá automaticamente a escala para a escala mais próxima em que a camada está visível. Além disso, a interface foi ajustada para que as camadas que estão fora de seu intervalo de escala e ocultas sejam mostradas esmaecidas na árvore de camadas.

![image83](images/entries/e15880a6d0d095c8be69eec510f8563b569e5342.gif)

Este recurso foi financiado pelo [MEEM (Ministério Francês do Desenvolvimento Sustentável)](http://www.developpement-durable.gouv.fr/)

Este recurso foi desenvolvido por [Patrick Valsecchi (Camptocamp)](http://www.camptocamp.com/)
## Compositor de mapas
### Feição: Ferramenta nova para desenhar polígonos e polilinhas
Recurso: Novas ferramentas para desenhar polígonos e polilinhas.

Novas ferramentas também foram adicionadas para permitir a edição de nós (ou seja, mover ou remover nós) e também para adicionar novos nós a uma forma existente. Os itens de polígono e polilinha do compositor também podem ser estilizados usando todos os estilos de símbolos disponíveis para camadas de linha e polígono!

![image84](images/entries/52e5ebd093c119ee882b1c354fefc97f5e823ffc.png.400x300_q85_crop.webp)

Este recurso foi financiado pelo [MEEM (Ministério Francês do Desenvolvimento Sustentável)](http://www.developpement-durable.gouv.fr/)

Este recurso foi desenvolvido por [Paul Blottiere (Oslandia)](http://oslandia.com/)
### Recurso: Links relativos em rótulos do compositor
Agora, rótulos e caixas HTML podem conter URLs relativos. Se não tivermos uma URL base, o arquivo de projeto será usado como URL base.

![image85](images/entries/5efabc11a312d90df04591a62cbafbb85b0ffc4d.png.400x300_q85_crop.webp)

Este recurso foi financiado pelo [MEEM (Ministério Francês do Desenvolvimento Sustentável)](http://www.developpement-durable.gouv.fr/)

Este recurso foi desenvolvido por [Patrick Valsecchi (Camptocamp)](http://www.camptocamp.com/)
### Recurso: Incorporar feições do atlas na fonte HTML do compositor como GeoJSON
Esta alteração torna a feição atual do atlas (e adicionalmente todos os atributos de feições filhas relacionadas) disponíveis para a fonte de um item HTML do compositor, permitindo que o item ajuste dinamicamente seu HTML renderizado em resposta às propriedades da feição. Um caso de uso de exemplo é preencher dinamicamente uma tabela HTML com todos os atributos de feições filhas relacionadas para a feição do atlas.

Para usar isso, a fonte HTML deve implementar uma função JavaScript \"setFeature(feature)\". Esta função é chamada sempre que a feição do atlas muda, e recebe a feição do atlas (e todos os atributos relacionados) como uma feição GeoJSON.

![image86](images/entries/15b7c338bb2fa76444929f3c7ae6fd6614018032.png.400x300_q85_crop.webp)

A ordem será a primeira coluna, a segunda coluna, a n-ésima coluna, a próxima linha, etc.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com/)
### Recurso: Suporte a SVG parametrizado para imagens SVG do compositor
Esta alteração torna possível alterar as cores de preenchimento e contorno de um arquivo SVG, e a largura do contorno ao usar arquivos SVG parametrizados, como aqueles incluídos no QGIS. Para mais detalhes sobre arquivos SVG parametrizados, consulte [este artigo](http://blog.sourcepole.ch/2011/06/30/svg-symbols-in-qgis-with-modifiable-colors/).

![image87](images/entries/f9766e2ad952c9a3d4a7fe2ddbdfa20d63b2aff4.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Uso mais fácil de HTML em rótulos
No QGIS 2.16, a folha de estilos base dos rótulos do compositor definirá automaticamente a fonte e as margens do rótulo para corresponder às configurações do rótulo. Isso permite a escolha interativa de fonte, margens e cores e evita a necessidade de defini-las manualmente com CSS dentro do código HTML do rótulo.

![image88](images/entries/d078efbe63f71e8bdf28d476f9da0396f4b7dc0a.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Georreferenciar saídas (p.ex., PDF) do compositor
No QGIS 2.16, o compositor de mapas georreferencia automaticamente as saídas (quando o formato de saída torna isso possível, p.ex., TIF e PDF).

A opção existente para criar um arquivo world foi separada da seleção do mapa para georreferenciamento. O novo comportamento é sempre georreferenciar as saídas, e criar o arquivo world separado apenas se essa opção estiver marcada.

![image89](images/entries/e05ee773025d69f028f01ffa15521578be7d3dc3.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Mapas do compositor agora são atualizados automaticamente com predefinições
Quando um mapa do compositor for definido para seguir uma predefinição de estilo, ele será atualizado automaticamente sempre que o estilo for alterado.

Uma nova opção foi adicionada nas propriedades do mapa do compositor: \"Seguir predefinição de visibilidade\" com uma caixa de combinação para escolher a predefinição ativa. Esta é uma alternativa à funcionalidade \"bloquear camadas\" (e \"bloquear estilos de camada\"), que apenas copia a configuração de uma predefinição, enquanto esta nova opção cria um link para a predefinição.

A diferença é que, quando uma predefinição é atualizada, o mapa do compositor aplicará automaticamente a nova configuração ao seguir a predefinição, enquanto nenhuma atualização ocorre se a opção \"bloquear camadas\" (e \"bloquear estilos de camada\") for utilizada.

![image90](images/entries/6ef5520185d80b38adcbba6c54e4fbdb6c2584fc.gif)

Esta funcionalidade foi desenvolvida por Martin Dobias
## Ferramenta de anáilise
### Funcionalidade: Parâmetros nomeados em expressões
No QGIS 2.16, o motor de expressão agora suporta o uso de parâmetros nomeados. Isso significa que, em vez de escrever a expressão enigmática: `clamp(1,2,3)`, você pode usar: `clamp( min:=1, value:=2, max:=3)`. Essa alteração também permite inverter a ordem dos argumentos, por exemplo: `clamp( value:=2, max:=3, min:=1)`.

O uso de parâmetros nomeados ajuda a esclarecer a que se referem os argumentos de uma função de expressão, o que é útil quando você tenta interpretar uma expressão posteriormente!

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Funcionalidade: Mais unidades de distância
A seleção de unidades de distância foi ampliada, com novas opções incluindo quilômetros, jardas e milhas. O uso dessas unidades evita a necessidade de conversão manual de distâncias (por exemplo, de pés para milhas).

![image91](images/entries/a550363f123d3bf08bd53fef79dc92559ae8965d.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Alterações nas expressões
- Suporte a cálculos do tipo `date + time` = datetime
- Suporte a cálculos dos tipos `date - date`, `time - time` e `datetime - datetime`, que retornam um intervalo.
- Nova função `char()` para retornar um caractere correspondente pelo valor unicode

### Recurso: Estatísticas para campos de texto e data
O painel de resumo estatístico agora pode calcular estatísticas agregadas para campos de texto e data.

![image92](images/entries/819559c98282bcf044fae47ddcc00908be3adf69.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Mostrar raio do ponto de curva na ferramenta de informação
Se você clicar em uma linha curva usando a ferramenta de informação, o QGIS exibirá agora o raio na ferramenta de informação.

![image93](images/entries/70f085e8494b3f65fd801b79fe6e15fe4ec7f012.png.400x300_q85_crop.webp)

Esse recurso foi desenvolvido por Marco Hugentobler
### Funcionalidade: Suporte agregado para expressões
O QGIS 2.16 adiciona suporte para vários tipos de agregações ao motor de expressão. Estes incluem:
1. Agregações dentro da camada atual, por exemplo `sum("passengers")`. Suporta subexpressões (ou seja, `sum("passengers"/2)` ), agrupamento por ( `sum("passengers", group_by:="line_segment")` ) e filtros opcionais ( `sum("passengers", filter:= "station_class" > 3 )` )
2. Agregações relacionais, que calculam uma agregação sobre todas as feições filhas correspondentes de uma relação, por exemplo `relation_aggregate( 'my_relation', 'mean', "some_child_field" )`
3. Uma função de agregação de resumo, para calcular agregações em outras camadas. Por exemplo, `aggregate('rail_station_layer','sum',"passengers")`. A função de agregação de resumo suporta um filtro opcional, tornando possível calcular coisas como: `aggregate('rail_stations','sum',"passengers", intersects(@atlas_geometry, $geometry ) )` para calcular o número total de passageiros para as estações dentro da feição de atlas atual

Em todos os casos, os cálculos são armazenados em cache dentro do contexto de expressão, de modo que só precisam ser calculados uma vez para cada conjunto de avaliações de expressão.

A ordem será a primeira coluna, a segunda coluna, a n-ésima coluna, a próxima linha, etc.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Funcionalidade: Plugin fTools foi substituído por Algoritmos de Processamento
O fTools é um complemento principal que por muitos anos forneceu as ferramentas encontradas no menu `Vetorial` no QGIS. Com o advento da estrutura de processamento do QGIS, o fTools passou a representar uma duplicação de esforços, e muitas das ferramentas foram aprimoradas em seus equivalentes de Processamento. Para resolver isso, o complemento fTools foi removido do QGIS e entradas de menu equivalentes foram adicionadas ao menu vetorial, apontando para as ferramentas da estrutura de Processamento que realizam a mesma tarefa.

![image94](images/entries/99f9e994013dd63cdbba44a765ae5b5a0595d533.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Alex Bruy
## Processamento
### Recurso: Definir locais de pontos clicando na tela
Parâmetros de processamento que esperam uma localização de ponto agora podem ser definidos clicando em um local na tela do mapa. Anteriormente, as coordenadas precisavam ser inseridas manualmente.

Este recurso foi desenvolvido por Alex Bruy
### Funcionalidade: Suporte para expressões e variáveis
Entradas e saídas em diálogos de algoritmos agora suportam expressões e variáveis do QGIS.

Esse recurso foi desenvolvido por Victor Olaya
### Funcionalidade: Algoritmos pré-configurados
Algoritmos com parâmetros pré-configurados podem agora ser adicionados à caixa de ferramentas de processamento, como um atalho para o dado processo.

Esse recurso foi desenvolvido por Victor Olaya
### Recurso: Criar um complemento com algoritmos baseados em script a partir da caixa de ferramentas
Anteriormente, a única maneira de criar um complemento do QGIS que adicionasse novos algoritmos ao Processamento era desenvolver manualmente esses algoritmos e criar um novo provedor de algoritmos. Agora, os algoritmos podem ser escritos como simples scripts de Processamento, e um complemento contendo-os pode ser criado diretamente a partir da Caixa de ferramentas de processamento. Esse complemento pode então ser distribuído como um complemento regular e estenderá o Processamento quando estiver ativo.

Esse recurso foi desenvolvido por Victor Olaya
### Recurso: Uso do gerenciador de autenticação em algoritmos relacionados ao PostGIS
Algoritmos relacionados ao PostGIS agora usam o gerente de autenticação QGIS para obter credenciais para o banco de dados PostGIS.
- Caso um método de autenticação tenha sido definido na conexão PostGIS, o usuário será solicitado a informar sua senha mestre.
- Caso nenhum método de autenticação tenha sido definido na conexão, as credenciais serão obtidas do cache de credenciais ou, se não forem encontradas lá, solicitadas ao usuário e armazenadas no cache de credenciais para uso posterior.

Com isso, não é mais necessário armazenar senhas em texto plano nas configurações de conexão para usar algoritmos relacionados ao PostGIS.

Este recurso foi financiado pelo [MEEM (Ministério Francês do Desenvolvimento Sustentável)](http://www.developpement-durable.gouv.fr/)

Este recurso foi desenvolvido por [Arnaud Morvan (Camptocamp)](http://www.camptocamp.com/)
### Funcionalidade: Suporte para tabelas escritas sem geometria
O algoritmo OutputVector agora suporta a gravação de tabelas sem geometria.

Por enquanto, isso foi aplicado apenas ao algoritmo Refatorar campos, mas pode ser facilmente estendido a outros algoritmos relacionados a atributos.

Este recurso foi financiado pelo [MEEM (Ministério Francês do Desenvolvimento Sustentável)](http://www.developpement-durable.gouv.fr/)

Este recurso foi desenvolvido por [Arnaud Morvan (Camptocamp)](http://www.camptocamp.com/)
### Funcionalidade: Algoritmos adicionais GRASS em processamento
Para esta versão, o Processamento do QGIS agora inclui todos os algoritmos [vetoriais](https://grass.osgeo.org/grass70/manuals/vector.html), [raster](https://grass.osgeo.org/grass70/manuals/raster.html) e de [imagens](https://grass.osgeo.org/grass70/manuals/imagery.html) do GRASS7. Agora, existem mais de 300 algoritmos para você usar diretamente a partir da interface do QGIS. Você tem todo o poder do GRASS7 incorporado diretamente ao QGIS e pode misturar algoritmos do GRASS7 com todos os outros algoritmos de Processamento sem precisar usar um banco de dados GRASS7.

Note que, no momento, os algoritmos de Processamento do GRASS7 só podem usar e produzir camadas vetoriais shapefile e rasters GeoTIFF. Há também um limite para alguns algoritmos raster do GRASS7 (todos os algoritmos que manipulam tabelas de cores) que duplicam camadas raster para diretórios temporários. Dependendo do tamanho de seus rasters de origem, você provavelmente precisará de algum espaço em disco para gerenciá-los.

Observe que, por enquanto, os algoritmos de Processamento do GRASS7 só podem usar e produzir camadas vetoriais Shapefile e rasters GeoTIFF. Há também um limite para alguns algoritmos raster do GRASS7 (todos os algoritmos que estão manipulando tabelas de cores) que duplicam camadas raster para diretórios temporários. Dependendo do tamanho dos seus rasters de origem, você provavelmente precisará de algum espaço em disco para manipulá-los.

Este recurso foi desenvolvido por [Médéric Ribreux](https://medspx.fr)
## Provedores de dados
### Recurso: Os conjuntos de dados OGR são abertos no modo somente leitura por padrão
Permite a edição concorrente de Shapefiles e Tabfiles no QGIS & MapInfo.

Este recurso foi financiado pelo [MEEM (Ministério Francês do Desenvolvimento Sustentável)](http://www.developpement-durable.gouv.fr/)

Este recurso foi desenvolvido pela Even Rouault
### Recurso: Tratamento aprimorado de campos do tipo DOMAIN do Postgres
O QGIS agora mostra o tipo de domínio correto como nome do tipo de campo e é capaz de determinar corretamente o comprimento e a precisão dos tipos de domínio. Consulte a [documentação](https://www.postgresql.org/docs/9.1/static/sql-createdomain.html) do PostgreSQL para encontrar mais informações sobre os tipos DOMAIN.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Funcionalidade: Crie o modo de apenas leitura para camadas de vetores configuráveis no projeto
Usando esta opção, você pode impedir que os usuários editem camadas inadvertidamente. Vá para `Project properties -> Identify layers` para configurar quais camadas devem ser apresentadas como somente leitura.

![image101](images/entries/9fce381bdf92bd039a26282a93579d5d5ef22e92.png.400x300_q85_crop.webp)

Recurso: Controle sobre os atributos a exportar ao salvar uma camada vetorial
### Funcionalidade: Suporte para base de dados DB2
Essa funcionalidade foi desenvolvida por David Adler
### Recurso: Atualização de visões materializadas do Postgres no DB Manager
### Recurso: Atributo OGR FID exibido
O QGIS agora expõe o OGR FID como o primeiro atributo quando for significativo, por exemplo, para GPKG e outros drivers baseados em banco de dados.

Este recurso foi desenvolvido pela Even Rouault
### Recurso: Serviços REST de Mapas e Feições do ArcGIS
QGIS está agora apto a conectar aos serviços ArcGIS REST.

Você pode se conectar a serviços de feições do ArcGIS (o equivalente ao WFS no mundo ESRI) e a serviços de mapas do ArcGIS (equivalente ao WMS). O provedor permite ler mapas e camadas vetoriais desses serviços.

Este recurso é bastante conveniente para usuários que desejam migrar de uma pilha GIS da ESRI sem perder nada do que já construíram em serviços de mapas públicos ou privados. Você também pode se conectar a serviços públicos fornecidos pela ESRI.

Este recurso foi financiado por [Sourcepole QGIS Enterprise](http://qgisenterprise.com/)

Este recurso foi desenvolvido por [Sandro Mani, Sourcepole](https://www.sourcepole.com/)
### Funcionalidade: Salve estilos em MS SQL e base de dados Oracle
Essa funcionalidade foi desenvolvida por Jürgen Fischer e Christian Frugard
### Funcionalidade: Renomear campos em camadas
No QGIS 2.16, agora você pode renomear campos em camadas Postgres, Oracle, OGR e de memória, clicando duas vezes no nome do campo na janela de propriedades da camada.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Funcionalidade: Suporte básico para Oracle Workspace Manager
Suporte adicionado para Oracle Workspace Manager quando utilizando o Oracle Provider.

Veja <https://github.com/qgis/QGIS/commit/d161612bd216d36dc23ab2307636cf1bc0a36192>

Esta feição foi financiada por [ENEL](https://www.enel.com)

Esta feição foi desenvolvida por [Jürgen Fischer para Faunalia](http://faunalia.it)
### Funcionalidade: Melhorias massivas no Provedor WFS
O QGIS 2.16 traz uma reformulação do provedor WFS, incluindo
- Autodetecção de versão
- Cache em disco de feições baixadas
- Download em segundo plano e renderização progressiva
- Suporte para WFS 1.1 e 2.0
- Paginação GetFeature do WFS 2.0
- Adicionar testes de provedor
- Suporte a junções (joins) do WFS 2.0
- Parâmetro URI com sql com cláusulas SELECT / FROM / JOIN / WHERE / ORDER BY
- Manipular campos de Data e Hora (DateTime)
- Habilitar \"Apenas solicitar feições que sobrepõem a extensão da visualização\" por padrão (e memorizar as configurações)
- Suporte a tipos de geometria adicionais/mistos (CurvePolygon, CompoundCurve)
- Mais tolerância para servidores WFS não conformes

![image102](images/entries/d69f2cc2fcc59b26d830bb84c82d5e6c9d89beae.png.400x300_q85_crop.webp)

Esta feição foi financiada por [Land Information New Zealand e Canton de Zug, Suíça](http://www.linz.govt.nz/)

Esta feição foi desenvolvida por [Even Rouault](http://www.spatialys.com/)
### Recurso: Geração de valores padrão em camadas Postgres \"just in time\"
A expressão usada para gerar valores padrão para um campo no banco de dados postgres está sendo impressa atualmente no formulário de feição.

    nextval('serial')
    
Uma nova opção nas \"propriedades do projeto\" (aba \"Fontes de dados\") permite avaliar a expressão antes de abrir o formulário e imprimirá diretamente o novo valor no formulário de feição.

    23
    
A principal vantagem dessa melhoria é que agora é possível criar e vincular diretamente registros de tabelas relacionadas antes de ter que salvar os dados primeiro, porque a chave primária já está presente antes de a feição ser salva.

![image103](images/entries/6d4b378f46ee1338b7aa80f15adf2ea8e510909e.png.400x300_q85_crop.webp)

A ordem será a primeira coluna, a segunda coluna, a n-ésima coluna, a próxima linha, etc.

Recurso: Controle sobre os atributos a exportar ao salvar uma camada vetorial
## QGIS Server
### Recurso: Suporte a Redlining em GetMap e GetPrint
Este recurso foi financiado por Canton of Solothurn

Esta feição foi desenvolvida por [Marco Hugentobler, Sourcepole](https://www.sourcepole.com/)
### Recurso: Transformação de datum padrão para o servidor
Terá que pesquisar em <https://github.com/qgis/QGIS/commit/70863ecaf0ccfcb538e3892af4b528304b21a0a2> para encontrar detalhes

Esta feição foi desenvolvida por [Marco Hugentobler (Sourcepole)](https://www.sourcepole.com/)
## Complementos
### Recurso: Complemento globe atualizado
- Atualize para OsgEarth 2.8
- Reescrita do driver de mosaico globe do QGIS
- Reescrita da lógica de sincronização entre 2D e 3D
- Migração para novo kernel de geometria
- Suporte a múltiplas camadas de plano de fundo
- Menus embutidos na janela do globo
- Seleção de camada independente para o globo
- Portabilidade do trabalho de tese de mestrado de Mathias Kuhn a partir do QGIS 2.1/OsgEarth 2.4

![image104](images/entries/f709cc02852b833f459f30431f38f868d69ebfad.jpg.400x300_q85_crop.webp)

Este recurso foi financiado por [Sourcepole QGIS Enterprise](http://qgisenterprise.com/)

Este recurso foi desenvolvido por [Sandro Mani, Sourcepole](https://www.sourcepole.com/)
### Recurso: Globo: Extrudar objetos
Permite extrudar objetos na 3ª dimensão.

Seja por um valor fixo, por um atributo ou por uma expressão.

Este recurso foi desenvolvido por [Matthias Kuhn](http://www.opengis.ch)
### Feição: API: Inclui páginas às propriedades da camada vetorial
Permite a inclusão de páginas adicionais ao diálogo das propriedades da camada vetorial.

Isso permite colocar a configuração para opções relacionadas a camadas fornecidas por um complemento diretamente onde elas pertencem para uma melhor experiência do usuário.

Este recurso foi desenvolvido por [Matthias Kuhn](http://www.opengis.ch)
### Recurso: Globo: Suporte vetorial
Ao exibir camadas no globo, preservar dados vetoriais.

Este recurso foi financiado por Master Thesis UZH

Este recurso foi desenvolvido por [Matthias Kuhn](http://www.opengis.ch)
### Recurso: Globo: Exagero vertical para DTM
Porque às vezes é simplesmente legal exagerar no tamanho.

Este recurso foi desenvolvido por [Matthias Kuhn](http://www.opengis.ch)
## Programabilidade
### Recurso: Elementos embutidos na árvore de camadas
Isso permite a definição de elementos embutidos na árvore de camadas para camadas individuais no diálogo de propriedades da camada (na nova aba Legenda). A ideia é ter uma maneira de acessar rapidamente algumas ações que são frequentemente usadas com uma camada.

A implementação vem com um elemento de transparência; no futuro, poderão vir mais elementos padrão, p.ex. para configurar filtragem, seleção, estilo ou outras coisas. A API permite que os complementos registrem seus próprios elementos, o que será útil para vários complementos específicos de domínio para atribuir elementos personalizados às camadas que eles gerenciam.

![image105](images/entries/f6cd05f9d927a47543b0c3b1fba740d86a226076.png.400x300_q85_crop.webp)

Este recurso foi desenvolvido por Martian Dobias
### Recurso: Complementos podem adicionar páginas às propriedades da camada vetorial
Esta feição foi desenvolvida por [Sandro Mani (Sourcepole)](https://www.sourcepole.com/)
### Funcionalidade: Novas classes PyQGIS no QGIS 2.16
### Novas classes do núcleo
- [QgsComposerNodesItem](https://qgis.org/api/classQgsComposerNodesItem.html) - uma classe base abstrata para itens do compositor que fornece métodos genéricos para formas baseadas em nós, tais como polígonos ou polilinhas
- [QgsComposerPolygon](https://qgis.org/api/classQgsComposerPolygon.html) - um item do compositor para formas de polígono
- [QgsComposerPolyline](https://qgis.org/api/classQgsComposerPolyline.html) - um item do compositor para formas de polilinha
- [QgsGroupUngroupItemsCommand](https://qgis.org/api/classQgsGroupUngroupItemsCommand.htmll) - uma classe de comando de desfazer do compositor para agrupar / desagrupar itens do compositor
- [QgsConstWkbSimplifierPtr](https://qgis.org/api/classQgsConstWkbSimplifierPtr.html) - Leitor WKB que simplifica geometrias em tempo real
- [QgsAction](https://qgis.org/api/classQgsAction.html) - uma classe utilitária que encapsula uma ação baseada em atributos vetoriais
- [QgsActionManager](https://qgis.org/api/classQgsActionManager.html) - armazena e gerencia ações associadas a uma camada
- [QgsAggregateCalculator](https://qgis.org/api/classQgsAggregateCalculator.html) - uma classe utilitária para calcular agregados para um campo (ou expressão) sobre as feições de uma camada vetorial
- [QgsAttributeTableConfig](https://qgis.org/api/classQgsAttributeTableConfig.html) - um contêiner para configuração da tabela de atributos para uma camada vetorial
- [QgsDateTimeStatisticalSummary](https://qgis.org/api/classQgsDateTimeStatisticalSummary.html) - calculadora para estatísticas resumidas e agregados para uma lista de datas e horas
- [QgsInterval](https://qgis.org/api/classQgsInterval.html) - uma representação do intervalo entre dois valores de data e hora
- [QgsJSONExporter](https://qgis.org/api/classQgsJSONExporter.html) - lida com a exportação de feições QgsFeature para feições GeoJSON
- [QgsJSONUtils](https://qgis.org/api/classQgsJSONUtils.html) - utilitários auxiliares para trabalhar com conversões JSON e GeoJSON
- [QgsRuntimeProfiler](https://qgis.org/api/classQgsRuntimeProfiler.html) - perfilador simples para cronometrar caminhos de código durante a execução
- [QgsSQLStatement](https://qgis.org/api/classQgsSQLStatement.html) - classe utilitária para análise de declarações SQL
- [QgsStringStatisticalSummary](https://qgis.org/api/classQgsStringStatisticalSummary.html) - calculadora para estatísticas resumidas e agregados para uma lista de strings
- [QgsHillshadeRenderer](https://qgis.org/api/classQgsHillshadeRenderer.html) - um renderizador para gerar modelos de relevo sombreado em tempo real
- [QgsArrowSymbolLayer](https://qgis.org/api/classQgsArrowSymbolLayer.html) - camada de símbolo de linha usada para representar linhas como setas
- [QgsNullSymbolRenderer](https://qgis.org/api/classQgsNullSymbolRenderer.html) - um renderizador que não desenha símbolos para feições por padrão, mas permite rotulagem e diagramas para a camada
- [QgsSimpleMarkerSymbolLayerBase](https://qgis.org/api/classQgsSimpleMarkerSymbolLayerBase.html) - classe base abstrata para camadas de símbolos de marcador simples. Lida com a criação das formas de símbolos, mas deixa o desenho real dos símbolos para as subclasses.
- [QgsFilledMarkerSymbolLayer](https://qgis.org/api/classQgsFilledMarkerSymbolLayer.html) - camada de símbolo de marcador preenchido, consistindo em uma forma que é renderizada usando um QgsFillSymbolV2

### Novas classes da GUI
#### Widgets reutilizáveis:
- [QgsMultiEditToolButton](https://qgis.org/api/classQgsMultiEditToolButton.html) - um elemento de botão de ferramenta que é exibido próximo aos elementos de edição em formulários de atributos e permite controlar como o elemento se comporta e interage com o formulário enquanto estiver no modo de edição
- [QgsSearchWidgetToolButton](https://qgis.org/api/classQgsSearchWidgetToolButton.html) - um elemento de botão de ferramenta que é exibido próximo aos elementos de pesquisa em formulários e permite controlar como o elemento se comporta e como a filtragem/pesquisa opera
- [QgsLayerTreeEmbeddedConfigWidget](https://qgis.org/api/classQgsLayerTreeEmbeddedConfigWidget.html) - um elemento para configurar elementos embutidos na árvore de camadas para uma camada de mapa específica
- [QgsLayerTreeEmbeddedWidgetProvider](https://qgis.org/api/classQgsLayerTreeEmbeddedWidgetProvider.html) - interface de provedor a ser implementada para introduzir novos tipos de elementos embutidos para uso na árvore de camadas
- [QgsLayerTreeEmbeddedWidgetRegistry](https://qgis.org/api/classQgsLayerTreeEmbeddedWidgetRegistry.html) - registro de elementos que podem ser embutidos na vista de árvore de camadas
- [QgsAttributeFormEditorWidget](https://qgis.org/api/classQgsAttributeFormEditorWidget.html) - um elemento consistindo tanto de um elemento de edição quanto de elementos adicionais para controlar o comportamento do elemento de edição dependendo de vários modos possíveis
- [QgsComposerItemComboBox](https://qgis.org/api/classQgsComposerItemComboBox.html) - uma caixa de combinação que exibe itens de um tipo correspondente de uma composição
- [QgsCompoundColorWidget](https://qgis.org/api/classQgsCompoundColorWidget.html) - um elemento personalizado do QGIS para selecionar uma cor, incluindo Opções para selecionar cores via
- roda de matiz, amostras de cor e um amostrador de cores
- [QgsDockWidget](https://qgis.org/api/classQgsDockWidget.html) - Subclasse QDockWidget com controle mais refinado sobre como o elemento é fechado ou aberto
- [QgsFocusWatcher](https://qgis.org/api/classQgsFocusWatcher.html) - um filtro de eventos para monitorar eventos de foco em um objeto pai
- [QgsGradientStopEditor](https://qgis.org/api/classQgsGradientStopEditor.html) - um editor interativo para visualizar um gradiente de cores e modificar a posição das paradas de cor ao longo do gradiente
- [QgsMapLayerConfigWidget](https://qgis.org/api/classQgsMapLayerConfigWidget.html) - um elemento de painel que pode ser exibido na janela acoplável de estilo de mapa
- [QgsMapLayerConfigWidgetFactory](https://qgis.org/api/classQgsMapLayerConfigWidgetFactory.html) - classe de fábrica para criar páginas de propriedades de camada de mapa personalizadas
- [QgsPanelWidget](https://qgis.org/api/classQgsPanelWidget.html) - classe base para qualquer elemento que possa ser exibido como um painel embutido
- [QgsPanelWidgetWrapper](https://qgis.org/api/classQgsPanelWidgetWrapper.html) - elemento wrapper de painel embutido para elementos existentes que não podem ter a árvore de herança alterada, ex. diálogos
- [QgsPanelWidgetStack](https://qgis.org/api/classQgsPanelWidgetStack.html) - um elemento de pilha para gerenciar painéis na interface
- [QgsShortcutsManager](https://qgis.org/api/classQgsShortcutsManager.html) - uma classe que contém uma lista de QActions e QShortcuts que foram registrados e permite que seus atalhos sejam alterados
- [QgsTableWidgetItem](https://qgis.org/api/classQgsTableWidgetItem.html) - isso pode ser usado como um QTableWidgetItem regular com a diferença de que um papel específico pode ser definido para organizar
- [QgsHillshadeRendererWidget](https://qgis.org/api/classQgsHillshadeRendererWidget.html) - elemento de renderização para configurar o renderizador de relevo sombreado
- [QgsRasterTransparencyWidget](https://qgis.org/api/classQgsRasterTransparencyWidget.html) - elemento para controlar a transparência de uma camada raster e Opções relacionadas
- [QgsArrowSymbolLayerWidget](https://qgis.org/api/classQgsArrowSymbolLayerWidget.html) - elemento de renderização para configurar camadas de símbolos de seta

#### Janelas reutilizáveis:
- [QgsOrganizeTableColumnsDialog](https://qgis.org/api/classQgsOrganizeTableColumnsDialog.html) - diálogo para organizar (ocultar e reordenar) colunas na tabela de atributos
- [QgsConfigureShortcutsDialog](https://qgis.org/api/classQgsConfigureShortcutsDialog.html) - diálogo para permitir que os usuários configurem atalhos contidos em um QgsShortcutsManager
- [QgsNewGeoPackageLayerDialog](https://qgis.org/api/classQgsNewGeoPackageLayerDialog.html) - diálogo para configurar parâmetros para criar uma nova camada GeoPackage
- [QgsSourceSelectDialog](https://qgis.org/api/classQgsSourceSelectDialog.html) - classe de elemento genérica para listar camadas disponíveis de um serviço remoto

## Correções Importantes
### Recurso: Programa de Correção de Bugs Remunerada do QGIS
Fizemos outra rodada de correção de bugs remunerada (graças aos nossos patrocinadores e doadores!). Seguem os resumos do trabalho dos desenvolvedores que participaram:
### Nyall Dawson
Aqui está a lista completa (organizada por prioridade):
- Corrigir a transformação projetiva quebrada no georreferenciador (#14551 - grave)
- Corrigir falha na seleção de feições por raio (#14748 - grave)
- Corrigir cálculo incorreto de área para polígono (#14675 - grave, embora muito improvável de ocorrer. Testes unitários adicionados para cobrir este caso limite)
- Corrigir o layout do elemento acoplável (#15011 - grave)
- Corrigir interrupção na camada de símbolo de seta (não relatado)
- Corrigir interrupção ao criar junção inválida (não relatado)
- Corrigir SVGs parametrizados não exibidos para itens de seta do compositor (#14997 - alto)
- Classificações em campos associados devem considerar apenas os valores correspondentes às feições da camada (#9051 - alto)
- Sempre usar comparação de strings em expressões para campos de string (#13204 - alto)
- Corrigir diretório inicial sendo adicionado como caminho padrão de svg e modelo (#14662, #14652, #14883 - alto)
- Corrigir interrupção ao usar polígonos invertidos com renderizador de mapa de calor (#14968 - alto)
- Salvar valores de simbologia raster com precisão total (#14950 - normal)
- Ações não estão habilitadas ao carregar camada com estilo padrão (#13910 - normal)
- Remover o texto \"tabela de atributos\" do título do diálogo (#14959 - normal)
- Corrigir impossibilidade de desativar o capturador de elementos de personalização (#9732 - normal)
- Corrigir largura/altura invertidas da cabeça da camada de símbolo de seta (#15002 - normal)
- Corrigir junções que não são recriadas ao carregar projeto com camadas ruins (#10500 - normal)
- Invalidar cache de junção quando a camada for modificada (#11140 - normal)
- Suportar corretamente junções usando campos virtuais (#14820 - normal)
- Corrigir campos virtuais que dependem de outros campos virtuais que podem não ser calculados em algumas circunstâncias (#14939 - normal)
- Corrigir rótulos baseados em regras não exibidos ao usar funções de expressão em Python (#14985 - normal)
- Atualização automática quando os níveis de símbolos são alterados no painel de estilo (#14861 - normal)
- Corrigir botão do painel de estilo não sincronizado com o estado do painel (#14862 - normal)
- Corrigir problemas de renderização de SVG com texto (#14644, #14794 - normal)
- Garantir que os campos exibidos do botão definido por dados estejam sempre atualizados (#14809 - normal)
- A correção não pode definir atalho para aumento do zoom (#14958 - normal)
- Corrigir polígonos invertidos e renderizador de deslocamento que não permitem clique com o botão direito em itens da legenda (#14966 - normal)
- Corrigir polígono invertido e renderizador de deslocamento que não mostram a roda de cores no menu da legenda (#14967 - normal)
- Adicionar proxies ausentes para o comportamento de verificação de legenda para sub-renderizadores para polígonos invertidos e renderizadores de deslocamento (não relatado)
- Corrigir atributos associados que não podem ser usados em expressões de filtro (#13176 - baixo)
- Mostrar o tipo WKB nos metadados da camada vetorial (não relatado)
- Adicionar strings de recursos ausentes aos metadados da camada (não relatado)
- Corrigir ruído de depuração ao usar camadas de geometria 25D (não relatado)
- Corrigir alguns elementos da barra de status que não podiam ser ocultados por personalização (não relatado)
- Fazer com que a aplicação ao vivo do elemento de estilo lembre a configuração (não relatado)
- Não mostrar mensagens de restrição quando o formulário estiver no modo de pesquisa (não relatado)
- Mostrar barras de rolagem para o formulário de atributos como resultados de identificação (não relatado)
- Tornar o botão Aplicar do painel de estilo sempre habilitado (não relatado)
- Corrigir algumas atualizações automáticas ausentes do painel de estilo (não relatado)

Eu também fiz o porte para frente de várias correções do fork de Sourcepole.
### Even Rouault
Aqui estão os tickets que ele tratou durante seu tempo alocado para a correção de bugs do QGIS 2.16.

**Severo/Alto:**
- <https://issues.qgis.org/issues/15006>: Interrupções no navegador autônomo
- <https://issues.qgis.org/issues/14876>: Cliente WFS quebrado no QGIS master
- <https://issues.qgis.org/issues/13762>: Erro ao acessar o servidor WMS externo \--Provedor WMS: Não é possível calcular a extensão
- <https://issues.qgis.org/issues/14927>: Problema de ordenação na tabela de atributos com qgis-rel-dev (regressão 2.14.X)
- <https://issues.qgis.org/issues/15064>: QGIS sofre interrupção em camadas OGR com tipo de geometria wkbUnknown25D, wkbUnknownM/Z/ZM
- <https://issues.qgis.org/issues/14844>: Projeção Mercator oblíqua travando ao renderizar o mapa
- <https://issues.qgis.org/issues/15047>: Falha de ASSERT em QVector\[HTML_REMOVED\]::at: \"index out of range\" em qgis_attributetabletest (TestQgsAttributeTable)
- <https://issues.qgis.org/issues/15087>: Interrupção ao excluir o último segmento de uma curva composta

**Normal**
- <https://issues.qgis.org/issues/14965>: Provedor WFS copia feições ao ampliar e reduzir
- <https://issues.qgis.org/issues/14928>: Requisição WMS sem BBOX
- <https://issues.qgis.org/issues/14999>: Provedor Spatialite não suporta chaves primárias alfanuméricas (backport em 2.14)
- <http://hub.qgis.org/issues/15061>: Não é possível adicionar camada WFS
- <https://issues.qgis.org/issues/15065>: Falha na detecção do tipo de geometria em algumas condições
- <https://issues.qgis.org/issues/15066>: OGR: Subcamadas detectadas às vezes quando não relevantes (Polygon/CurvePolygon)
- <https://issues.qgis.org/issues/15067>: Exportação DXF cria arquivo inválido
- <https://issues.qgis.org/issues/15081>: Impossível limpar a geometria da feição de um shapefile
- não relatado [Geometria] Corrigir vários problemas relacionados à importação Wkb/Wkt

**Outro:**
- <https://issues.qgis.org/issues/14981>: Importação de shapefile para banco de dados GeoPackage no Gerenciador de DB falha (análise)
- <https://issues.qgis.org/issues/15011>: Painel de navegação está inutilizável (bisseção e análise)
- <https://issues.qgis.org/issues/14909>: regressão: O QGIS apresenta interrupção ao fechar a tabela de atributos acoplada (análise)
- <https://issues.qgis.org/issues/13353>: QGIS e gdal 2.0.0 (fechado: nenhuma ação adicional necessária)
- <https://issues.qgis.org/issues/15053>: WMS com EPSG:31255 está deslocado (datum=hermannskogel) (análise. versão do proj.4 provavelmente desatualizada)

### Sandro Santilli
- <http://hub.qgis.org/issues/14262>: Estouro na chave primária com valores negativos; não é possível salvar edições
- <http://hub.qgis.org/issues/12228>: Impasse (deadlock) a partir da renderização paralela
- <http://hub.qgis.org/issues/11371>: Compositor de Mapas: agrupar + mover + desagrupar + desfazer = interrupção
- <http://hub.qgis.org/issues/14976>: Arquivos do repositório modificados por \"make check\"
- <http://hub.qgis.org/issues/13635>: Tratamento diferente de geometrias inválidas entre a LTR e a versão master
- <http://hub.qgis.org/issues/13952>: Ferramenta de nó do QGIS faz com que outra feição faça o snap aleatoriamente

### Martin Dobias
- Digitalização: \"Simplificar feição\" não deve abrir um diálogo quando nenhuma feição for clicada
- Digitalização: como abortar a ferramenta \"Simplificar feição\" ou \"Rotacionar feição\" não é tão óbvio
- Uma estrada faltando ao adicionar camada vetorial!
- O rastreamento automático falha com arcos circulares em geometrias
- WMS não está funcionando no master a625eeb (2.15.0-80)
- Erro em Python nos algoritmos pré-configurados do Processamento
- GPS não grava ponto de geometria, mas apenas valores de atributos\...
- painel de estilo: painel de transparência (transparência global, pixel transparente, etc.) não está funcionando para o renderizador de relevo sombreado
- painel de estilo: botão voltar e trilha de navegação (breadcrumb) faltando quando uma regra de rotulagem baseada em regras está sendo editada
- Corrigir desfazer/refazer para o renderizador/rotulagem baseado em regras no painel de estilização
- Corrigir atualizações do elemento de desfazer no painel de estilização
- painel de estilo: o valor de transparência global do renderizador de relevo sombreado é redefinido após alterar as configurações de simbologia
- painel de estilo: os valores das opções de renderização da camada raster não foram restaurados adequadamente

### Matthias Kuhn
- Melhorar a estabilidade de QgsMapLayerRegistry
- Processamento: Algoritmo de diferença: não ignorar geometrias inválidas por padrão
- Corrigidos alguns erros de compatibilidade com o Python 3
- Trabalhar na reativação dos testes osx (mesclado após o lançamento do 2.16)
- Documentação API
- startup.py é executado duas vezes
- Correções UX:
  - Tabela de atributos: sempre mostra os números dos cabeçalhos das colunas em sequência
  - Elemento de Referência de Relação: Habilitar o botão de formulário apenas quando uma feição estiver definida
  - Mostrar o ID da feição na dica de ferramenta da tabela de atributos
  - Foco inicial do elemento no diálogo de credenciais
  - Tempo limite padrão para itens da barra de mensagens
  - Estado do botão \"Adicionar\" no diálogo de seleção de fonte PostGIS
- Instalar arquivos de cabeçalho ausentes
- Interrupção ao sair
- Diretório de cache de rede
- Formulário de feição oculto atrás da janela principal no Windows
- Edição offline: Respeitar caminhos relativos
- Edição offline: atributos alterados acabam na feição incorreta
- Edição offline: Não apresentar interrupção com camadas raster
- Formulário relação crescem infinitamente
- Correção dos travamentos durante o carregamento de estilo em propriedades da camada
- Corrigir interrupção ao fechar a tabela de atributos acoplada
- Corrigir caminho do gpsbabel configurado incorretamente por padrão
- Mostrar contagem correta de feições com a regra que exige a geometria
- Corrigir acidente ao usar 2.5D renderização com camada incompatíveis

{{<content-end >}}
