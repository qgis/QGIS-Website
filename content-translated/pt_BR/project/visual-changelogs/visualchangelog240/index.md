---
HasBanner: false
draft: false
releaseDate: '2014-06-27'
section: projeto
sidebar: true
title: Registro de Alterações no QGIS 2.4
type: visual-changelog

---
{{<content-start >}}
# Registro de Alterações no QGIS 2.4{#changelog24 }
Data de lançamento: 2014-06-27

Registo de alterações para o próximo lançamento do QGIS 2.4.0. A ênfase deste lançamento foi dada essencialmente no aperfeiçoamento e no desempenho - adicionamos várias novas funções, pormenores e melhorias de modo a tornar a interface mais congruente e visualmente mais profissional (esperamos que de mais fácil uso também). O Editor (usado na criação de mapas prontos a imprimir) foi um dos pontos mais focados para torná-lo numa plataforma mais viável na criação de cartografia de qualidade superior.

Sempre que novos recursos são adicionados ao software, eles introduzem a possibilidade de novos bugs - se você encontrar algum problema com este lançamento, registre um chamado [no Rastreador de Bugs do QGIS](http://hub.qgis.org).

Gostaríamos de agradecer aos desenvolvedores, testadores e documentadores, todas as pessoas lá fora que oferecem seu tempo e esforço.

Da comunidade do QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, por favor, visite [qgis.org](https://qgis.org) e dê uma ajuda!

Finalmente, gostaríamos de agradecer aos nossos patrocinadores oficiais pelo apoio financeiro de valor inestimável que prestam a este projeto:
- Patrocinador GOLD: [Asia Air Survey, Japan](http://www.asiaairsurvey.com/)
- Patrocinador SILVER: [G.A.I.A. mbH, Germany](http://www.gaia-mbh.de/)
- Patrocinador PRATA: [Estado de Vorarlberg, Áustria](http://www.vorarlberg.at/)
- Patrocinador BRONZE: [www.molitec.it, Itália](http://www.molitec.it/)
- Patrocinador BRONZE: [www.argusoft.de, Alemanha](http://www.argusoft.de)
- Patrocinador BRONZE: [www.openrunner.com, França](http://www.openrunner.com)
- Patrocinador BRONZE: [www.eschenlaub.de, Germany](http://www.eschenlaub.de)

Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sponsorship.html#list-of-donors).

Se você gostaria de fazer uma doação ou patrocinar nosso projeto, visite [nossa página de patrocínio](https://qgis.org/en/site/about/sponsorship.html#sponsorship) para mais detalhes. O QGIS é um software livre e você não tem obrigação de fazê-lo. Patrocinar o QGIS nos ajuda a financiar nossas reuniões de desenvolvedores semestrais, manter a infraestrutura do projeto e financiar os esforços de correção de bugs.

{{<table-of-contents >}}
## Geral
### Novidade: Gerar nome de banda com NetCDF EXTRA_DIM
O NetCDF fornece informações dimensionais extra. Essas informações fornecem metadados em cada faixa. Estes metadados podem ser usados para explicar o nome de cada banda. Por exemplo, as faixas de um arquivo NetCDF representa a temperatura a uma dada profundidade. Para o usuário, é mais fácil para selecionar uma banda com informação de profundidade, em vez de apenas o número banda.

![image1](images/entries/becafd815f152b53503b33048beb8bc95cdfdaf6.webp)
### Novidade: Aplicando escala e diferença a dados raster
Em algumas fontes de dados raster os dados são armazenados como números inteiros com uma escala e um deslocamento nos metadados, que podem ser utilizados para obter os dados corretos. QGIS aplica uma varredura nesses dados para fornecer ao usuário informações corretas na legenda, histograma e identificação.

![image2](images/entries/9ec1681e4318f92a886405cf8215ec98068cf8ba.webp)
### Novidade: Barra de cálculo rápido do campo na tabela de atributos
Para aqueles que trabalham com campos calculados na tabela de atributos do vetor, o novo barra permite o cálculo rápido para atualizar os valores em uma coluna de forma rápida e fácil.

![image3](images/entries/386f372e4b7be45426a62005813c8d58a9a2cb43.webp)
### Novidade: Pré-visualização com cores diferentes no compositor e da área do mapa.
Um recurso verdadeiramente inovador que foi adicionado ao 2.4 é o suporte para pré-visualizações em escala de cinza e daltonismo. Isso permite que você visualize como pessoas com daltonismo perceberão sua cartografia e layout de mapa, ou como seu mapa ficará se for impresso em escala de cinza. Você pode ler mais sobre este novo recurso [aqui](http://nyalldawson.net/2014/05/colour-blindness-and-grayscale-previews-in-qgis-2-4/).

![image4](images/entries/d3d6193f1a37c8201c9be786ef798c5419eb4c79.webp)
### Novidade: Arquivos de camada QLR QGIS
Adicionado suporte para arquivos de Definição de Camada do QGIS ou simplesmente QLR (veja <http://nathanw.net/2014/03/12/qgis-qlr/>). Um arquivo QLR é um arquivo que aponta para os dados, contém toda a estilização e outras informações. Você pode simplesmente adicionar este arquivo e ele fará toda a outra mágica para você. O QLR facilita a adição da mesma camada a vários documentos de mapa, herdando todas as propriedades que foram definidas e funciona com qualquer camada suportada no QGIS, exceto camadas de complementos especiais.
### Expressões
Temos algumas novas funções disponíveis no construtor de expressão.
- perímetro da geometria (limites)
- largura e altura da caixa delimitadora (bounds_width/bounds_height)
- min/max x/y coordenadas (xmin/xmax/ymin/ymax)
- nova função de mudança de linha que retorna um corte de string para um número mínimo ou máximo de caracteres

![image5](images/entries/b8f4b0adf2c8f7ba8303f5aa6df8d2294a0b4c7b.webp)
### Novidade:Copiar, colar e arrastar e soltar cores
Agora você pode copiar, colar, arrastar e soltar cores entre qualquer elemento de entrada de cor no QGIS. Veja este [artigo](http://nyalldawson.net/2014/05/colour-shortcuts-in-qgis-2-4/) para mais informações sobre como este novo recurso funciona. Códigos de cores hexadecimais e strings RGB também podem ser colados em botões de cor para permitir a importação de cores de fora do QGIS.

![image6](images/entries/d2e1cdce5ed643c88f1630fa36b667e53ec8e4de.webp)
### Novidade: Renderização multi-threaded
Este é um recurso ao qual simplesmente não conseguimos fazer justiça com uma captura de tela - o QGIS agora suporta renderização multithread! O que isso significa é que ao desenhar o mapa, o QGIS dividirá o trabalho de desenho entre todos os núcleos da sua CPU, tornando o processo mais eficiente e responsivo. Por **responsivo**, queremos dizer que você não precisa mais esperar que a vista do mapa seja atualizada antes de poder deslocar ou ampliar novamente. Além disso, a exibição do mapa é atualizada incrementalmente, permitindo que você veja se o mapa está posicionado corretamente logo no início do processo de desenho. Dê uma olhada em [este artigo](http://www.lutraconsulting.co.uk/casestudies/qgis-multi-threaded-rendering) para uma visão geral mais detalhada do sistema de renderização multithread. Você encontrará algumas opções no diálogo de configurações do QGIS que permitem gerenciar o comportamento da renderização multithread.

![image7](images/entries/ebcacf7c2623f7ea3e87c929d77bfe4113c75549.webp)
## Rótulo
### Novidade: Rotular feições várias vezes
Linhas longas (como linhas de contorno ou estradas) agora podem receber rótulos repetidamente em intervalos regulares. Pode-se escolher entre milímetros e unidades do mapa para especificar o intervalo de repetição. No momento do lançamento, ainda há um problema com a configuração \"mesclar linhas conectadas para evitar duplicatas\".

![image8](images/entries/4b996cdf33f0d18a5266e6b6053ab88d4dca9372.webp)
## Compositor de mapas
### Novidade: Melhorias para os itens de imagem no compositor
O item de imagem no compositor agora é compatível com atlas - você pode usar uma **expressão para definir qual imagem** deve ser exibida para cada página do atlas. Agora você também pode definir o **modo de redimensionamento** (zoom, recorte, esticar, etc.) para a imagem em relação ao tamanho e às dimensões de sua moldura. Você também pode especificar o posicionamento da imagem em relação à sua moldura usando a nova propriedade de item **posicionamento**.

![image9](images/entries/59c029be33ba4cbdf7fb48879350e699cf5f9897.webp)
### Novidade:Modo de escalas pré-definidas para os mapas do Atlas
Ao trabalhar com itens de mapa de atlas, agora você pode especificar um modo de escala predefinido para o mapa. Ele usará a opção de melhor ajuste da lista de escalas predefinidas nas configurações de propriedades do seu projeto (consulte Projeto -> Propriedades do Projeto -> Geral -> Escalas do Projeto para configurar essas escalas predefinidas).

![image10](images/entries/45aa708b7c1ba7dd42bd71e3ee293349262853f7.webp)
### Novidade: Tabelas de atributos aprimorados no compositor
Fizemos uma série de melhorias para a capacidade de exibir as tabelas em seus layouts compositor:
- Foi adicionado suporte para reordenar colunas dentro de uma tabela
- Adicionado suporte para expressão baseada em colunas
- Agora você pode definir o alinhamento de colunas de tabela individuais e também especificar o alinhamento para as células de cabeçalho da tabela
- O conteúdo da tabela pode ser filtrada por uma expressão

![image11](images/entries/e39937a4b6533c14856b12d4a1064425eac52a31.webp)
### Novidade: Melhorias gerais compositor
Há uma série de adições ao compositor mapa para facilitar a vida ao trabalhar em modo de composição mapa:
- Adicionado botão para ver medida item de mapa atual no mapa principal canvas
- Capacidade de exportar imagens SVG do compositor com camadas
- Capacidade de definir um estilo para a barra de escala
- Capacidade de definir um estilo para as molduras dos elementos

![image12](images/entries/cff24f3259e286e405ca13c94fcf5e19dbe98c64.webp)
### Novidade: Melhorias para quadros HTML
Melhorias foram feitas em quadros compositor HTML. Há um novo botão **adicionar estrutura**  para criar vários quadros vinculados. Também melhoramos o algoritmo para as interrupções das páginas, para gerenciar os quadros em mais paginas.

![image13](images/entries/792d6c3cfc682d2132caec8b6be0ce30c855e39f.webp)
## Complementos
### Novidade: Plugin Meta pesquisa
MetaBusca é um plugin QGIS que é usado para consultar os serviços de catálogo de metadados, que são compatíveis com o padrão "OGC Catálogo de Serviços da Web" (CSW). Este plugin fornece uma interface amigável para realizar essas pesquisas no QGIS.

![image14](images/entries/a80155cfd652a9e83c5f2564e371357a92ae115f.webp)
## Simbologia
### Novidade: Preenchimento Shapeburst
Temos um novo e excelente renderizador no QGIS 2.4. O renderizador de preenchimento por irradiação de forma permitirá que você preencha polígonos com um gradiente estendendo-se a partir da borda da linha em direção ao interior do polígono. Você pode ler mais sobre **preenchimento por irradiação de forma** [aqui](http://nyalldawson.net/2014/06/shapeburst-fill-styles-in-qgis-2-4/?utm_source=rss&utm_medium=rss&utm_campaign=shapeburst-fill-styles-in-qgis-2-4).

![image15](images/entries/1d85daf70119e7a58d5ef18ae5a0ac2daf18ff4f.webp)
### Novidade: Indicador de distância para a linha
Ao usar uma linha de marcador ao longo de uma linha ou borda de polígono, agora você pode especificar um **deslocamento** para que a linha de marcador comece a uma distância definida a partir do início da linha. Se uma linha de marcador estiver definida para o modo \"primeiro vértice\" ou \"último vértice\", esse deslocamento controlará a distância ao longo da linha a partir do vértice em que o marcador é colocado.

![image16](images/entries/884f1735cee30abc7024f6fc21756b8609770173.webp)
### Novidade: Renderizador de polígono invertido
Um novo processador foi adicionado para os recursos de polígonos, o que lhe permite estilizar tudo ** fora ** de polígonos. Isto pode ser útil para destacar as áreas, ou para criar máscaras cartográficas. Quando usado com o novo estilo shapeburst, agora você pode produzir uma saída, como mostra a imagem para esta entrada.

** Nota: ** A nova versão do plugin de máscara ajuda a criar facilmente camadas de máscara da seleção atual, etiqueta caracteriza somente naquelas áreas, além de gerar uma máscara automática no Atlas geração mapa.

![image17](images/entries/b58dd06d363524d112de7a40748f599730c4276e.webp)
### Funcionalidade: Salvar e recuperar estilos com camadas SpatiaLite
Na versão anterior era possível salvar o estilo com camadas do postgres, agora também será possível para camadas do SpatiaLite. Esta função permite incorporar diferentes estilos dentro de um contêiner SpatiaLite, simplificando o compartilhamento de dados e sua apresentação. Um tutorial em vídeo sobre esta funcionalidade pode ser encontrado aqui <http://pvanb.wordpress.com/2014/05/15/saving-layer-styles-to-your-spatialite-database/>

![image18](images/entries/b52c9d3fab8a6281c0e8869702328521a2445994.webp)

{{<content-end >}}
