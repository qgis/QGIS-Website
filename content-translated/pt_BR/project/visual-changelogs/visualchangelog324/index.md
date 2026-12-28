---
HasBanner: false
draft: false
releaseDate: '2022-02-18'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.24
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.24{#changelog324 }
![image1](images/projects/dce49bc182a307d8b4d60cfa0ba8caede109cf69.png)

Data de lançamento: 2022-02-18

In Memoriam: Esta versão chama-se \'Tisler\' em homenagem a uma pequena ilha norueguesa que era um local de visita favorito de Håvard Tveite, falecido em maio de 2021. Håvard foi um membro muito ativo da comunidade do QGIS, fornecendo valiosas contribuições para a documentação, desenvolvendo inúmeros complementos e cuidando do Repositório de Compartilhamento de Recursos do QGIS, para citar apenas algumas de suas contribuições. O mapa na tela inicial do QGIS 3.24 é um mapa de orientação criado por Håvard. Ele gostava de passar algum tempo todos os anos fazendo mapas em Tisler.

Gostaríamos também de estender um grande agradecimento aos desenvolvedores, documentadores, testadores e a todas as muitas pessoas que voluntariam seu tempo e esforço (ou financiam pessoas para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento! Se você deseja doar tempo, dinheiro ou se envolver de outra forma para tornar o QGIS ainda mais incrível, visite [QGIS.ORG](https://www.qgis.org/) e dê uma mãozinha!

Para um tour rápido por todas as novas funcionalidades introduzidas, você pode ver o vídeo de melhores momentos no youtube em <https://youtu.be/gVgR4Oxqtkk>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/gVgR4Oxqtkk" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores](https://www.qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://www.qgis.org/en/site/getinvolved/governance/sustaining_members/sustaining_members.html#qgis-sustaining-memberships) para obter detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa de patrocinadores atuais é fornecida abaixo - muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" >}}

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - na verdade, queremos encorajar pessoas a usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Interfaçe de usuário
### Recurso: Recuperar extensões de mapa diretamente de mapas de layout e favoritos
Isto economiza tempo! O elemento de extensão no QGIS agora permite recuperar diretamente e corresponder a extensão de mapas a partir de favoritos e leiautes no seu projeto.

![image3](images/entries/2dc42086879501e4645c8f6b7bbaba0f90fa4164.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Criação mais fácil de sistemas de referência de coordenadas personalizados
Adicionamos uma nova opção ao selecionar um Sistema de Referência de Coordenadas (SRC) que permite inserir diretamente uma definição de SRC personalizada (a partir de strings proj ou WKT), em vez de exigir que você adicione especificamente esses SRCs personalizados ao banco de dados de projeções primeiro.

É muito mais amigável quando você quer apenas definir uma projeção personalizada para um uso de propósito único, p.ex. um mapa de visão geral com uma projeção projetada para um local específico de latitude e longitude.

![image4](images/entries/c0053c5fd55a77bc13f8e92bbf9d27ecd57535e4.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Simbologia
### Recurso: Linha de marcador/haste: deslocamentos ao longo da linha por \"percentual\" do comprimento da linha (e deslocamentos negativos!)
Agora você pode especificar o *deslocamento ao longo da linha* em porcentagem para ambos os tipos de camada de símbolo de linha de marcador e de haste. (Esses deslocamentos são tratados como porcentagens do comprimento total da linha).

Além disso, quando a configuração *deslocamento ao longo da linha* para uma camada de símbolo de linha de marcador ou haste for maior que o tamanho de um anel **fechado**, o QGIS agora tratará o deslocamento como continuando a repetir em loop ao redor do anel. Por exemplo, definir o deslocamento para 150% faz com que o deslocamento seja tratado como 50% do comprimento do anel fechado.

Por fim, também tornamos possível especificar um *deslocamento ao longo da linha* negativo para um anel fechado. Deslocamentos negativos são calculados para trás ao longo do anel.

![image5](images/entries/78402d91402744c434c0501a4fa078b686f31251.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Controlar se os posicionamentos de primeiro/último vértice se aplicam a todas as partes de geometrias de multi-partes
Esta nova opção de simbologia para os tipos de símbolo de linha de Marcador e Haste permite controlar se as opções de posicionamento do Primeiro e Último Vértice devem ser aplicadas a cada parte de uma linha multi-partes (ou polígono) individualmente, ou apenas ao primeiro e último vértice de toda a geometria de multi-partes.

![image6](images/entries/49ea4f5c6e67426b41fefcdcb38cb3625e03bd34.gif)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Opção de posicionamento \"nos vértices\" da linha de marcador/haste substituída por \"nos vértices internos\"
O novo modo *Nos vértices internos* coloca os símbolos apenas em todos os vértices **internos** (ex.: todos os vértices exceto o primeiro ou o último vértice).

Anteriormente, o antigo modo \"Vértice\" colocava símbolos no primeiro e no último vértice, bem como em todos os vértices internos, tornando praticamente impossível estilizar uma linha com um marcador **diferente** no primeiro ou no último vértice em relação ao restante dos vértices da linha. Com a nova opção *Nos vértices internos*, é fácil criar um estilo onde uma linha tem um marcador diferente no primeiro ou no último vértice versus o restante dos vértices!

(Esta alteração combina muito bem com a mudança para o uso de caixas de seleção para as opções de posicionamento \-- para exibir um marcador em todos os vértices, basta garantir que as opções de primeiro, último e vértices internos estejam marcadas).

![image7](images/entries/4eaf67cc6d084f5f22f2dea6bdac9b62ab0ae25a.webp)

Este recurso foi financiado por North Road, graças ao SLYR

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: As opções de posicionamento em camadas de símbolos de linha de marcador e haste agora são caixas de seleção em vez de botões mutuamente exclusivos
Esta melhoria torna consideravelmente mais fácil criar linhas de marcador (ou haste) com os marcadores tanto no primeiro **quanto** no último vértice (entre outras combinações úteis!)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Controlar o modelo de cor usado ao interpolar rampas de gradiente
Ao renderizar um gradiente, algumas combinações de cores do gradiente farão com que ele passe por tons médios cinzentos opacos se a interpolação for realizada usando os canais vermelho/verde/azul de forma independente. Uma abordagem alternativa é interpolar as cores por meio de seus canais de matiz/saturação/luminosidade ou valor. Esta abordagem pode evitar esses tons médios dessaturados, resultando em gradientes mais visualmente agradáveis.

Agora permitimos que a especificação de cor seja definida por parada em um gradiente de cores de várias paradas para dar ao usuário controle sobre qual técnica de interpolação usar. Há também uma opção para controlar a direção que a interpolação deve seguir para o componente Matiz de uma interpolação de especificação de cor HSL/HSV, o que pode ajudar a evitar interpolação indesejada em todo o espectro de matiz do arco-íris em algumas circunstâncias!

Este [vídeo](https://user-images.githubusercontent.com/1829991/140872101-b6d7dd66-3595-4584-8e1a-0a384f5ec82d.mp4) mostra a diferença nos tons médios de um gradiente de cores, onde a interpolação RGB resulta em cores opacas, enquanto a interpolação HSL/HSV permanece agradável e vibrante.

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Miniaturas redimensionáveis no diálogo do gerenciador de estilos
Adicionamos um novo controle deslizante para controlar o tamanho das miniaturas mostradas no diálogo do gerenciador de estilos, porque às vezes esses tamanhos de miniatura são muito pequenos para obter uma boa representação de um símbolo!

![image8](images/entries/48ee80e3b2307562c724664ce3d59fa8ac7cf477.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Símbolos \"Lineburst\"
Adicionamos um tipo de camada de símbolo \"Lineburst\" totalmente novo, que renderiza um gradiente ao longo da **largura** de uma linha (ao contrário do renderizador de Linha Interpolada, que renderiza um gradiente ao longo do **comprimento** de uma linha). É exatamente como o tipo de símbolo de preenchimento Shapeburst, mas para linhas!

![image9](images/entries/e205aa8113a089b9911726a45b0c198e79af0b6b.webp)

Este recurso foi financiado por [North Road, graças ao SLYR!](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Símbolos \"Raster Line\"
Estamos super empolgados em trazer este novo tipo de símbolo de linha, que permite renderizar uma imagem raster seguindo a forma de uma feição de linha. Este tipo de símbolo abre um novo leque de possibilidades para a simbologia do QGIS e é especialmente útil ao criar mapas em um estilo desenhado à mão ou pintado.

As opções estão disponíveis para controlar:
- o caminho da imagem (incluindo caminho definido por dados)
- largura da linha
- opacidade
- estilos de junção e extremidade de linha

![image10](images/entries/fa66229ff4db5e654b673579cde7d58dff4cc85d.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Escolha do comportamento de recorte para preenchimentos de padrão de linha
Agora você pode controlar como as linhas em um símbolo de preenchimento de padrão de linha são recortadas para formas de polígono. As opções disponíveis incluem:
- **Recortar apenas durante a renderização**: as linhas são criadas cobrindo todo o *retângulo envolvente* da feição que são então recortadas durante o desenho. As extremidades da linha (início e fim) não ficarão visíveis (este é o mesmo comportamento das versões anteriores do QGIS).
- **Recortar linhas antes da renderização**: as linhas são recortadas para a *forma exata* do polígono antes da renderização. As extremidades da linha (incluindo estilos de extremidade, símbolos de linha de marcador inicial/final, etc.) ficarão visíveis e às vezes podem se estender para fora do polígono (dependendo das configurações do símbolo de linha).
- **Sem recorte**: nenhum recorte é feito - as linhas cobrirão todo o retângulo envolvente da feição

![image11](images/entries/d6195c4a0b58fd7a1f076e7d74dc82d85f453fcc.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Renderização melhorada de preenchimentos de padrão de linha
Ao exportar para um formato vetorial (p.ex., PDF ou SVG) ou quando um subsímbolo de linha possui propriedades dinâmicas (definidas por dados), agora mudamos automaticamente para uma abordagem baseada linha por linha para renderizar o preenchimento. (Anteriormente, uma abordagem de padrão em mosaico era sempre usada, o que frequentemente resultava em artefatos indesejáveis e emendas visíveis no padrão).

Alguns dos muitos benefícios desta mudança incluem:
- Tamanhos de arquivo de saída PDF/SVG menores \-- os preenchimentos de padrão de linha não são armazenados como imagens raster na saída, portanto, o tamanho geral do arquivo geralmente será muito menor
- Arquivos exportados em PDF/SVG são mais fáceis de modificar em aplicativos externos (como Inkscape ou Adobe Illustrator) para pós-produção, pois cada linha individual no padrão pode ser modificada.
- Saídas PDF/SVG de melhor qualidade, já que o preenchimento não depende de DPI e parece perfeito em pixels, independentemente do nível de zoom
- Sem artefatos visíveis em determinados ângulos, distâncias ou com determinados estilos de símbolo de linha

E o que é ainda mais emocionante, abre caminho para uma variedade de novos estilos de símbolos, por exemplo:
- padrões de linha onde as linhas individuais mudam de cor/largura/traço/ etc.
- padrões de linha com símbolos de linha de marcador no ponto central/etc
- efeitos de gerador de geometria por linha, p.ex., padrões de linha ondulada, estilos de linha desenhados à mão, etc

![image12](images/entries/ddab2e2d054c9535c86e7a94c2045e9ffa2b0b48.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Ângulo de rotação para preenchimentos de padrão de pontos
Agora você pode especificar um ângulo de rotação opcional para preenchimentos de padrão de pontos, o que faz com que todo o padrão de pontos fique inclinado. Isso pode ser extremamente útil ao sobrepor vários preenchimentos de padrão de pontos!

![image13](images/entries/f43cb7d8a69d6765a0873888cbe6cc7f17bb8c51.gif)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Deslocamentos de pontos aleatórios para preenchimentos de padrão de pontos
Esta configuração (opcional) permite que cada ponto em um preenchimento de padrão de pontos seja deslocado aleatoriamente até a distância máxima especificada na direção x ou y. Você pode especificar o deslocamento máximo em milímetros, pontos, unidades de mapa ou até mesmo unidades de \"porcentagem\" (onde a porcentagem é relativa à largura ou altura do padrão).

Você pode definir uma semente de número aleatório opcional para evitar que os padrões de símbolos \"saltem\" entre as atualizações do mapa. Substituições definidas por dados também são suportadas.

A principal diferença entre esta nova configuração e o tipo de símbolo de *preenchimento de marcador aleatório* existente é que o deslocamento aleatório com um padrão de pontos permite o posicionamento quase \"regular\" de marcadores \-- porque os pontos no padrão são efetivamente restritos a uma grade, isso permite a criação de preenchimentos semialeatórios que não possuem áreas vazias ou marcadores sobrepostos. (Ao contrário do preenchimento de marcador aleatório, que sempre posicionará os pontos de forma completamente aleatória\... às vezes resultando em aglomerados visuais de pontos ou áreas vazias indesejadas).

![image14](images/entries/1ccd4651fd333335c687c1195322df4b49f59b6f.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Configuração do modo de referência de coordenadas para camadas de símbolos de preenchimento de padrão de linha e padrão de pontos
As camadas de símbolos de preenchimento de padrão de linha e padrão de pontos têm uma nova configuração de modo de referência de coordenadas para ajustar a ancoragem dos padrões. Praticamente falando, isso permite que os padrões se alinhem perfeitamente em feições adjacentes e sobrepostas.

![relief](https://changelog.qgis.orgimages/entries/e36d0e51676a76cf1655adc1453fd2a2e8a449b6.gif)

![image16](images/entries/afd8b9d9b32f494472a3787323764d9266f6f6ff.gif)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Controlar o recorte de marcadores para preenchimentos de padrão de pontos
Esta nova opção oferece controle sobre como os marcadores são recortados em um preenchimento de padrão de pontos. As opções disponíveis incluem:
- **Recortar à forma**: os marcadores serão recortados pelo limite da forma, portanto, marcadores \"cortados\" podem ficar visíveis (mesmo comportamento das versões anteriores do QGIS)
- **Centróide do marcador dentro da forma**: os marcadores serão desenhados apenas se o seu centróide estiver dentro da forma, e os marcadores **não** serão recortados no limite da forma
- **Marcador completamente dentro da forma**: os marcadores só serão desenhados se couberem completamente dentro da forma
- **Sem recorte**: símbolos de marcador inteiros serão desenhados se **qualquer** parte do marcador estiver dentro da forma

![image17](images/entries/4fcff106088f49e8828b8dfcbaa0867c7735aa71.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Funções de expressão para criar ondas triangulares/quadradas/curvadas
Adicionamos algumas novas funções de expressão que produzem \"linhas onduladas\" ao longo dos limites da geometria. Várias formas de onda estão disponíveis, incluindo:
- Onda (tipo seno)
- Triangular
- Quadrado

Além disso, funções de expressão também foram adicionadas para criar ondas de maneira regular ou com aleatoriedade.

Quando usadas com geradores de geometria, essas expressões podem ser utilizadas para alguns efeitos cartográficos muito avançados!

![image18](images/entries/fc0f7dd38a16926620e0d1d62cce022b9d2618e5.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Rótulo
### Recurso: Unidades de \"Porcentagem\" para tamanho do buffer de texto, deslocamento de sombra e raio de desfoque
Agora permitimos que os tamanhos para o buffer de texto, deslocamento de sombra e raio de desfoque de sombra sejam definidos como uma porcentagem do tamanho da fonte. Isso é desejável, pois permite a criação de formatos de texto onde os componentes são dimensionados adequadamente à medida que o tamanho do texto é alterado, em vez de ter tamanhos fixos de buffer/sombra que precisam ser ajustados independentemente quando o tamanho do texto muda.

![image19](images/entries/4e05a38133304694f05b0c70e73750436581f3ef.gif)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Posições de etiqueta definidas por dados por geometrias de ponto
Agora você pode definir o posicionamento definido por dados de etiquetas para ser vinculado a um campo de geometria de ponto ou expressão. (Versões anteriores do QGIS permitiam apenas que o posicionamento definido por dados fosse definido por meio de dois campos numéricos separados x e y).

Essa alteração também permite que você use a ferramenta *Mover Etiqueta* para alterar a posição de uma etiqueta que está vinculada a um campo de geometria de ponto, fazendo com que a nova posição da etiqueta seja armazenada como uma geometria de ponto nesse atributo.

![image20](images/entries/0d4347d53e5b2383aab0b5207dcc9dd6317faf3f.webp)

Este recurso foi financiado pelo grupo de usuários suíço do QGIS

Este recurso foi desenvolvido por [Damiano Lombardi](http://OPENGIS.ch)
### Recurso: Texto esticado para etiquetas e formatos de texto
Esta melhoria permite que seu texto seja esticado ou condensado horizontalmente por um fator percentual. É frequentemente útil para ajustar as larguras de fontes para encaixar um pouco de texto extra em etiquetas (quando usado com moderação, é claro... você certamente pode abusar do estiramento de fontes com alguns resultados horrendos!)

**Nota:** Esta melhoria requer Qt 6.3+ ou o fork 5.15 do KDE. (Em outras compilações, as opções de estiramento ficam ocultas e não podem ser definidas)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Renderização
### Recurso: Renderizando camadas como grupos
Esta é outra melhoria cartográfica emocionante que abre uma nova arena de simbologia e visualização de mapas no QGIS!

Antes desta melhoria, o QGIS suportava o agrupamento de camadas dentro da árvore de camadas como um meio de estruturar projetos, mas esses grupos não tinham impacto sobre como as camadas componentes eram renderizadas. No QGIS 3.24 introduzimos uma nova opção permitindo que esses grupos de camadas \"*Renderizem como Grupo*\", o que faz com que todas as camadas componentes sejam renderizadas como um único objeto achatado durante a renderização do mapa.

Esta opção está disponível no painel de estilização de camadas sempre que um grupo de camadas for selecionado. Este painel também permite que você controle a aparência do grupo como um todo, com opções para a opacidade geral do grupo, modo de mistura e efeitos de camada!

Além disso, quando uma camada está contida em um grupo que possui a nova opção *Renderizar como Grupo* ativada, novos modos de mistura estarão disponíveis que realizam operações no estilo \"recorte\" durante a renderização. Eles permitem alcançar resultados muito poderosos, como recortar a renderização do conteúdo de uma camada pelo conteúdo em uma segunda camada de \"máscara\"!

![image21](images/entries/aa14990a802d70d0302c5441ea955248bc1dd40d.webp)

Este recurso foi financiado por Andrew Fletcher.

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suporte para \"Padrão de linha\" ao converter estilos de camada de mosaico vetorial Mapbox GL
Fazendo uso da novíssima camada de símbolo de linha raster, o QGIS 3.24 agora renderiza adequadamente a estilização de padrão de linha Mapbox GL para camadas de mosaico vetorial recém-adicionadas.

![image22](images/entries/8a1550b27e8d8252b4b79267b0cef1c72ff10659.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Suporte a estilos de plano de fundo para camadas de mosaico vetorial estilizadas com Mapbox GL
Agora renderizamos corretamente qualquer estilo de plano de fundo predefinido presente em camadas de mosaico vetorial estilizadas com Mapbox GL. Isso melhora drasticamente a aparência de camadas de mosaico vetorial com estilos escuros!

![image23](images/entries/38d362b08812fcb3d9129f2f8881d3bf02e77703.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Feições 3D
### Recurso: Respeitar ordenação Z ao renderizar nuvens de pontos em 2D
Adicionamos uma opção para renderizar nuvens de pontos de acordo com sua ordem Z em vistas de mapa 2D. Com a nova opção de ordenação *de baixo para cima* ativada, pontos com maiores valores Z cobrirão pontos inferiores -- resultando na aparência de uma verdadeira foto ortográfica. Há também uma opção para ordenação reversa (*de cima para baixo*), onde a cena aparece como se vista de baixo.

![image24](images/entries/7edd9bfb77f56b17d2c74c43a8ca1a8ab7456298.webp)

Este recurso foi financiado por [Financiamento Coletivo: Aprimorando dados de elevação e nuvens de pontos no QGIS](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Acoplar/Desacoplar vistas 3D
Estávamos cientes de que usar elementos acopláveis para mapas 3D pode ser inconveniente e, em muitas situações, estes são frustrantes de redimensionar e mover, pois tendem a se reacoplar conforme você ajusta seus tamanhos! Com o QGIS 3.24, adicionamos a capacidade de alternar mapas 3D de um elemento acoplável para uma janela de nível superior (e de volta para um elemento acoplável), para que essas vistas de mapa possam ser gerenciadas, redimensionadas e movidas exatamente como uma janela de aplicação padrão.

![image25](images/entries/0ee88178c41fb6f57e0cc9ebe92256c58cfd9f55.gif)

Este recurso foi financiado por [Financiamento Coletivo: Aprimorando dados de elevação e nuvens de pontos no QGIS](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Este recurso foi desenvolvido por [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Gerenciador de vista de mapa 3D
Anteriormente, se você fechasse uma vista de mapa 3D e salvasse seu projeto, a vista de mapa 3D e todas as suas configurações seriam perdidas quando você reabrisse esse projeto. Então, no QGIS 3.24, adicionamos um \"*gerenciador de vista de mapa 3D*\" que cuida de listar, remover, renomear e duplicar vistas de mapa 3D em seus projetos!

Também adicionamos um novo menu \"*Vistas de Mapa 3D*\", que contém todas as suas vistas de mapa 3D criadas para fácil acesso!

![image26](images/entries/4a38d45cc87a5068e3729f2d0091067178975164.webp)

Este recurso foi financiado por [Financiamento Coletivo: Aprimorando dados de elevação e nuvens de pontos no QGIS](https://www.lutraconsulting.co.uk/crowdfunding/elevation-pointcloud-enhancements-qgis/)

Este recurso foi desenvolvido por [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Recurso: Navegação de câmera melhorada
O modo de navegação padrão em versões anteriores do QGIS às vezes se comportava de maneira estranha ao se deslocar, rotacionar ou aproximar/afastar. Muito esforço foi dedicado a melhorias no controle da câmera, portanto, desde o QGIS 3.24, o comportamento da navegação da câmera deve parecer mais natural e semelhante a outros softwares de mapeamento 3D.

Para mais detalhes, consulte [Corrigindo problemas de terreno e câmera em 3D](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/215)

Este recurso foi financiado por uma concessão da QGIS.org (2021)

Este recurso foi desenvolvido por [Nedjima Belgacem (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Layouts de Impressão
### Recurso: Recursos de renderização de texto completo para rótulos de texto de leiaute
Nas versões anteriores do QGIS, você precisava recorrer a truques improvisados como usar HTML e CSS para adicionar efeitos como sombras projetadas ao texto em seus leiautes de mapa. Chega de gambiarras! No 3.24, agora permitimos que você use as propriedades familiares das opções de texto de rotulagem para o texto nos leiautes também! Isso significa que agora você pode adicionar sombras, buffers de texto, planos de fundo, espaçamento de letras e palavras, etc., tudo nos itens de texto em seus leiautes.

![image27](images/entries/42e4f30b9e1adc647a7b7ef774186d8b90374a9f.gif)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Expressões
### Feição: função geometry_type
A nova função `geometry_type` retorna o tipo de alto nível de uma geometria (ex.: \'Point\', \'Line\' ou \'Polygon\').

![image28](images/entries/503ad2cbcbf9b3ac0b46a624fe4d501dbf2db89d.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Sobreposição de interseções ordenada pelo tamanho da interseção
Adicionamos mais melhorias à função `overlay_intersects`. A alteração adiciona dois novos argumentos opcionais à função existente:
- **return_details**: válido apenas quando usado com uma expressão, defina isso como true para retornar uma lista de mapas contendo (nomes de chaves entre aspas) o \'id\' da feição, o \'result\' da expressão e o valor de \'overlap\', o \'radius\' do círculo inscrito máximo também é retornado quando a camada de destino for um polígono.
- **sort_by_intersection_size**: válido apenas quando usado com uma expressão, defina isso como true para retornar os resultados ordenados pelo valor de sobreposição em ordem decrescente.

![image29](images/entries/74ef8569e9142ace7235302fd562a6729821ee7e.webp)

Este recurso foi financiado por [Kanton Solothurn, Amt für Geoinformation](https://geo.so.ch/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Mostrar todos os nomes de campos de camadas ao construir expressões
Como um prático recurso de economia de tempo, agora disponibilizamos uma lista de todos os nomes de campos de todas as camadas em seu projeto diretamente no construtor de expressões. Se você der um duplo-clique em qualquer um desses nomes de campo, eles serão adicionados à sua expressão como valores de string (`'field_name'`).

![image30](images/entries/e08ee30c934aa44f05b3037531e9502fd0d1feee.webp)

Este recurso foi financiado por ARPA Piemonte

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Feição: função represent_attributes
Esta nova função retorna um mapa com todos os nomes de atributos (campos) como as chaves e os valores de representação configurados como valores. O valor de representação para os atributos depende do tipo de elemento configurado para cada atributo.

A função pode ser usada com zero, um ou mais argumentos:
- Se chamada sem parâmetros, a função retornará a representação dos atributos da **feição atual** na camada atual.
- Se chamada apenas com um parâmetro \'feature\', a função retornará a representação dos atributos da feição especificada da camada atual.
- Se chamada com os parâmetros 'layer' e 'feature', a função retornará a representação dos atributos da feição especificada a partir da camada especificada.

![image31](images/entries/2d81dc010346379fa47fb7f2e301f41d0b7f42fb.webp)

Este recurso foi financiado por Kanton Solothurn

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Área de sobreposição mínima opcional e raio do círculo para overlay_intersection
Adicionamos dois argumentos opcionais à função de expressão `overlay_intersection()`:
- `min_overlap`: para polígonos, uma área mínima opcional em unidades quadradas da feição atual para a interseção (se a interseção resultar em múltiplos polígonos, a interseção será retornada se pelo menos um dos polígonos tiver uma área maior ou igual ao valor); para linhas, um comprimento mínimo opcional em unidades da feição atual (se a interseção resultar em múltiplas linhas, a interseção será retornada se pelo menos uma das linhas tiver um comprimento maior ou igual ao valor)
- `min_inscribed_circle_radius`: apenas para polígonos, um raio mínimo opcional em unidades da feição atual para o círculo máximo inscrito da interseção (se a interseção resultar em múltiplos polígonos, a interseção será retornada se pelo menos um dos polígonos tiver um raio para o círculo máximo inscrito maior ou igual ao valor). Leia mais sobre o predicado GEOS subjacente, conforme descrito na função PostGIS ST_MaximumInscribedCircle.

![image32](images/entries/c94c8c8c3879b90c6c0a602d8d932c505a9a6868.webp)

Este recurso foi financiado por Kanton Solothurn

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Novo recurso: função map_prefix_keys
No QGIS 3.24, adicionamos uma nova função `map_prefix_keys` que recebe um mapa e um prefixo; a função retorna um mapa com todas as chaves prefixadas pelo prefixo.

Exemplo: `map_prefix_keys(map('1','one','2','two'), 'prefix-')`

retorna: `{ 'prefix-1': 'one', 'prefix-2': 'two' }`

![image33](images/entries/f8f2becdcaaa40fb07b3bb875928b3edcbdedcfc.webp)

Este recurso foi financiado por Kanton Solothurn

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: funções densify_by_count e densify_by_distance
Esta funcionalidade, que antes estava disponível apenas através da caixa de ferramentas de Processamento, agora está disponível para uso em expressões!

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Novo recurso: Rotacionar partes de geometrias multi-partes independentemente com a função de expressão "rotate"
A nova opção "per_part" para a função de expressão "rotate" permite rotacionar cada parte de uma geometria multi-partes em torno do centro de cada parte (em vez do centro da geometria como um todo). Este aprimoramento foi concebido para auxiliar a simbologia quando a função rotate é usada como uma ferramenta cartográfica como parte de uma camada de símbolo geradora de geometria.

![image34](images/entries/c70899168f010b55fedad4b28e90aab687158a80.gif)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Novo recurso: função apply_dash_pattern
Esta nova e empolgante função de expressão aplica um padrão tracejado a uma geometria, retornando uma geometria MultiLineString que é a geometria de entrada traçada ao longo de cada linha (ou anel) usando um padrão de linha tracejada.

Regras podem ser definidas para controlar como o padrão tracejado é ajustado nos finais de linha. Se você especificar uma regra de início ou regra de fim, a opção "adjustment" definirá se tanto os traços quanto os espaços, ou apenas os tamanhos dos traços ou espaços, serão ajustados para aplicar essas regras.

Você também pode definir um deslocamento de padrão opcional para especificar a partir de que ponto ao longo do padrão o resultado deve começar.

![image35](images/entries/ba54e83091593860e9e61425565b085ad082f5ff.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Novo recurso: função scale
Esta nova função de expressão permite dimensionar (redimensionar) uma geometria. Assim como a função 'rotate', a função aceita uma posição de ponto opcional a partir da qual o dimensionamento será aplicado. Se nenhum ponto de ancoragem for especificado, o dimensionamento será feito a partir do centro da caixa delimitadora da geometria.

![image36](images/entries/6dd5dd5783c501d294a289cfbdabf9ce58b4c481.webp)

Este recurso foi financiado por [North Road, graças ao SLYR](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Novo recurso: Filtrar por múltiplos atributos para a função get_feature
Estendemos a função `get_feature` para permitir filtragem por múltiplos atributos, adicionando a opção de passar uma matriz (array) de valores de filtro para a entrada.

Este recurso foi desenvolvido por [Alex](https://github.com/roya0045)
## Gestão de dados
### Recurso: Suporte a edição múltipla para o editor de relações
Adicionamos um novo modo de edição múltipla para o editor de relações, que permite a adição rápida de feições filhas a múltiplas feições pai. Isso melhora a eficiência para operações de gerenciamento de dados, como a capacidade de selecionar várias árvores e adicionar um item de manutenção a todas elas com um clique.

![image37](images/entries/c610c679ea1906d12ca9d4893e60796fd8a3ecab.gif)

Este recurso foi financiado por [QGIS Model Baker](https://opengisch.github.io/QgisModelBaker)

Este recurso foi desenvolvido por [Damiano Lombardi, OPENGIS.ch](https://github.com/domi4484)
## Metadados e Metapesquisa
### Recurso: Suporte para OGC API - Records no MetaSearch
Atualizamos a ferramenta MetaSearch para fornecer suporte ao padrão [OGC API - Records](https://ogcapi.ogc.org/records) (OARec). Como parte da evolução da OGC API, a OGC API - Records é a sucessora da OGC:CSW (assim como a OGC API - Features é para WFS, etc.).

O padrão OGC API - Records está atualmente em desenvolvimento e o cronograma atual para um RFC público pela OGC é o primeiro trimestre de 2022. Pedimos que observe o status de rascunho da especificação para estar ciente de que ela pode mudar um pouco mais nos próximos meses. Ainda precisamos definir como os links acionáveis serão tratados nos próximos meses (o que deve ser uma melhoria significativa em comparação com o fluxo de trabalho de publicação/localização/vinculação do CSW).

Adicionar esse recurso ao QGIS é uma grande vitória para facilitar a pesquisa e ajudará tanto os usuários quanto os provedores a longo prazo.

![image38](images/entries/5422b5fd0f6fce0bff486b0268a425f7498b1efc.webp)

Este recurso foi desenvolvido por [Tom Kralidis](https://github.com/tomkralidis)
## Formulários e Widgets
### Recurso: Ações de envio de formulário com HTTP POST
No QGIS 3.24, adicionamos duas novas ações HTTP POST, semelhantes à ação `Open` existente que usa uma requisição HTTP GET.

As duas ações diferem na forma como os dados do formulário são codificados:
1. application/x-www-form-urlencoded
2. multipart/form-data

Em ambos os casos, os dados são passados para a ação em uma URL codificada por URL.

Uma nova função `url_encode(<map>)` é fornecida para converter um dicionário (um mapa) para o formato codificado.

A resposta da URL enviada é aberta por delegação ao sistema operacional `QDesktopServices::openUrl()` após o payload ter sido armazenado em um arquivo temporário.

![image39](images/entries/7d4d7ec8aa1eb9c16be7e2e8dad3af8c6fc900a1.webp)

Este recurso foi financiado por Kanton Solothurn

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Novo botão para abrir a tabela de atributos em feições filtradas
Adicionamos um novo botão ao formulário de atributos (quando no modo de pesquisa) que permite abrir uma tabela de atributos filtrada para mostrar apenas as feições correspondentes.

![image40](images/entries/1dfb86fa1bec6a73056c703ae49504cc2b61fb7a.gif)

Este recurso foi financiado por ARPA Piemonte

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Ferramenta de anáilise
### Recurso: Adicionar método de arredondamento a polígono de curva
Adicionamos um método "roundness" a `QgsCurvePolygon`, permitindo o cálculo do "arredondamento" de uma feição de área com base na fórmula `Roundness = (4 * pi * Area) / Perimeter^2`.

Isso inclui a adição de uma nova expressão e de uma ferramenta de processamento para calcular o arredondamento. A ferramenta de processamento cria uma nova camada com o arredondamento de cada feição em um novo campo.

![image41](images/entries/0ebc31c2437a3f5595257edd778d3f2fcbca9486.webp)

Este recurso foi desenvolvido por [Antoine Facchini](https://github.com/Koyaani)
## Processamento
### Recurso: Algoritmo Extrair rótulos
Para o 3.24, adicionamos uma nova ferramenta à caixa de ferramentas de Processamento do QGIS: "Extrair rótulos". Como o próprio nome sugere, este algoritmo extrai informações de rótulos de um mapa renderizado em uma extensão e escala específicas.

As informações de rótulo extraídas incluem sua posição (como geometrias de ponto), o nome da camada associada e o ID da feição, bem como propriedades de aparência do rótulo, tais como rotação, texto, alinhamento, família da fonte, tamanho, peso, etc.

O algoritmo também gera um estilo padrão rotulado e sem símbolos para a camada de saída, o que permite que essas camadas salvas sejam arrastadas e soltas em projetos e tenham o rótulo desenhado exatamente como foram exportadas.

Se um tema de mapa for especificado ao extrair rótulos, os rótulos exportados corresponderão à visibilidade e à simbologia desse tema. Se deixado em branco, as camadas visíveis atuais do projeto serão usadas.

![image42](images/entries/b2149ac307c233bac0cfcb25166a573c8d55d200.webp)

Este recurso foi financiado por [TEKSI](https://www.teksi.ch/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Parâmetro opcional de extensão de saída para o algoritmo da Calculadora Raster do GDAL
Ao executar com o GDAL 3.3 ou mais recente, o algoritmo da Calculadora Raster do GDAL na caixa de ferramentas de Processamento do QGIS agora permite especificar um parâmetro opcional de \"extensão de saída\". Isso pode ser bastante útil ao trabalhar com grandes conjuntos de dados, evitando frequentemente a necessidade de criar um raster recortado intermediário antes de executar o algoritmo da calculadora.

![image43](images/entries/7ebbfa145decc6a81678410d53e4d96709d6b2c7.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Parâmetro opcional de extensão para o algoritmo do GDAL de recortar raster por máscara
Adicionamos um parâmetro opcional de extensão ao algoritmo do GDAL \"recortar raster por máscara\", o que pode ser útil ao trabalhar com grandes conjuntos de dados raster.

![image44](images/entries/08731bc9d93110cb048f5ac8c9256c9b7556694d.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: reformulação do histórico de processamento
O QGIS 3.24 inclui uma implementação parcial da estrutura descrita no [QEP 130](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/130), e migra o registro do histórico de Processamento para essa estrutura.

Esta é uma abordagem muito mais flexível para armazenar o histórico de Processamento, pois nos permite armazenar informações adicionais ilimitadas sobre a ferramenta executada (incluindo todos os parâmetros de entrada, resultados de saída e também o log de texto completo!). O registro do histórico agora é armazenado em um banco de dados sqlite em vez do arquivo de texto usado anteriormente, o que permite um armazenamento, recuperação e filtragem mais eficientes.

A nova estrutura estende-se potencialmente para além do Processamento — ela também pode ser usada para armazenar o histórico de outras operações do usuário, como edições de projetos, exportações de layouts, etc.!

Usaremos essa estrutura no futuro para estender ainda mais o diálogo de histórico de Processamento. Para a versão 3.24, estamos usando-a para expor uma série de adições úteis ao diálogo de histórico:
- Clicar com o botão direito em uma entrada no log tem uma nova opção para copiar os parâmetros de execução como um equivalente de linha de comando \"qgis_process\", fornecendo uma maneira super fácil de gerar comandos qgis_process para execução em uma CLI.
- Clicar com o botão direito em uma entrada também exibe uma nova opção \"Copiar como JSON\", que copia uma string JSON dos parâmetros de entrada e configurações do algoritmo

![image45](images/entries/d20797cd802b8ecea77a8e1e1d96bf5fcc075f86.webp)

Este recurso foi financiado pelo [Instituto de Pesquisa para a Natureza e Floresta](https://www.inbo.be/en), Governo Flamengo

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Ações avançadas nos diálogos de Processamento
Adicionamos novas ações no diálogo de processamento, incluindo **copiar como comando qgis_process** e **copiar/colar como JSON**. Juntas, essas ações:
- Permitem a cópia fácil do comando PyQGIS equivalente para executar a ferramenta usando os parâmetros definidos no diálogo
- Permitem a geração fácil de comandos qgis_process através da GUI do QGIS, incluindo quaisquer valores de parâmetros difíceis, como saídas GeoPackage com camadas específicas
- Fornecem uma maneira para você copiar as configurações definidas no diálogo em um formato de texto, para que você possa armazená-las facilmente e depois restaurá-las colando os valores.
- Fornecem uma maneira fácil para você copiar as configurações no formato JSON consumido pelo qgis_process, facilitando a visualização do formato esperado mesmo para parâmetros complexos (como parâmetros de interpolação TIN).

![image46](images/entries/d372e3463624cffbf522dd16d72d17570a7c511b.webp)

Este recurso foi financiado pelo [Instituto de Pesquisa para a Natureza e Floresta](https://www.inbo.be/en), Governo Flamengo

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Exportações de arquivo único do algoritmo de Atlas para PDF
Agora você pode exportar um layout de atlas para um único arquivo PDF (organizado) usando o algoritmo de processamento \"Exportar layout do atlas como PDF\".

![image47](images/entries/ced24ad63c3ff2bf6d47b975a965e6a0b9b28466.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Modelos de projeto são exibidos no menu Projeto
Adicionamos um novo submenu ao menu \"Projeto\", que listará quaisquer modelos de Processamento armazenados no projeto atual. Isso oferece uma maneira rápida de iniciar esses modelos específicos do projeto, seja no modo único ou em lote!

![image48](images/entries/46c8c42ecd96ab046c3e8fcf944607621f43b2f8.webp)

Este recurso foi financiado por Kanton Solothurn

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Adicionar parâmetro de destino e saída de nuvem de pontos ao Processamento
Estendemos e melhoramos o suporte a nuvem de pontos no Processamento, nomeadamente através de:
- Correção da filtragem de camadas de nuvem de pontos no elemento baseado em `QgsProcessingMapLayerComboBox` usado para parâmetros
- Adição de um tipo de parâmetro de destino de nuvem de pontos e tipos de saída de nuvem de pontos com os elementos correspondentes. (Atualmente, estes são úteis para provedores terceirizados e complementos que criam saídas de nuvem de pontos.)
- Exposição dos parâmetros de saída e destino de nuvem de pontos recém-adicionados para o wrapper `algfactory`

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Suporte a campo de matriz
No QGIS 3.24, tornamos os tipos de campos de matriz cidadãos de primeira classe na caixa de ferramentas de Processamento! Os seguintes algoritmos foram todos atualizados para suportar campos de matriz:
- Algoritmo de refatoração;
- Algoritmo de agregação;
- Algoritmo de adicionar campo à tabela de atributos;
- Algoritmo da calculadora de campo; e
- Algoritmo de calculadora de campo avançada (ou seja, python)

Este recurso foi financiado por [SwissTierras Colombia](https://www.swisstierrascolombia.com/)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
## Opções de aplicativo e projeto
### Recurso: argumento \--no-python do qgis_process
Este novo parâmetro de linha de comando opcional para a ferramenta de linha de comando qgis_process permite ignorar a inicialização do Processamento com suporte a Python quando não for necessário. Isso pode resultar em uma melhoria significativa nos tempos de inicialização do qgis_process!

Este recurso foi financiado por [North Road](https://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Suprimir o manipulador de \"camadas inválidas\" na inicialização
Adicionamos suporte para um novo sinalizador de linha de comando para o executável `qgis`, que permite desativar o diálogo padrão exibido ao abrir um projeto com camadas ausentes/corrompidas:

    [--skipbadlayers]       don't prompt for missing layers
    
Exemplo de invocação: `./qgis --skipbadlayers` ou `./qgis -B`

O caso de uso para isso é que, às vezes, os usuários possuem automação ou outros processos pós-inicialização e não desejam que o processo de inicialização seja interrompido se houver camadas inválidas presentes no projeto. Após a inicialização, o QGIS ignorará quaisquer camadas ausentes, mas elas ainda serão marcadas como corrompidas na lista de camadas.

Este recurso foi sugerido por Giuseppe Baiamonte durante, e programado ao vivo no, QGIS Open Day, 17 de dez de 2021.

![image49](images/entries/3b60790eb1b2f970940e9280d3eccee6a6f2b8f9.webp)

Este recurso foi desenvolvido por [Tim Sutton](https://github.com/timlinux)
### Recurso: Valores de parâmetros para qgis_process podem ser especificados como um objeto JSON via stdin
Agora fornecemos um mecanismo para suportar parâmetros de entrada complexos para algoritmos ao executar a ferramenta de linha de comando qgis_process.

Para indicar que os parâmetros serão especificados via stdin, o comando qgis_process deve seguir o formato
``` 
qgis_process run algid -
```
(com um `-` no final no lugar da lista de argumentos usual).

O objeto JSON deve conter uma chave \"inputs\", que é um mapa dos valores dos parâmetros de entrada.
``` 
echo "{"inputs": {\"INPUT\": \"my_shape.shp\", DISTANCE: 5}}" | qgis_process run native:buffer -
```
Além disso, configurações extras como unidades de distância, unidades de área, elipsóide e caminho do projeto podem ser incluídas neste objeto JSON:
``` 
{
    'ellipsoid': 'EPSG:7019',
    'distance_units': 'feet',
    'area_units': 'ha',
    'project_path': 'c:/temp/my_project.qgs'
    'inputs': {'DISTANCE': 5, ..... }
}
```
(Especificar parâmetros de entrada via stdin implica automaticamente no formato de saída \--json para os resultados.)

Uma grande motivação por trás desta melhoria é fornecer uma maneira para as bibliotecas R do qgis_process suportarem tipos de parâmetros como agregados!

Este recurso foi financiado pelo [Instituto de Pesquisa para a Natureza e Floresta](https://www.inbo.be/en), Governo Flamengo

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Executar algoritmos de script Python diretamente via qgis_process
A ferramenta de linha de comando qgis_process agora suporta a execução direta de um algoritmo de script Python especificando o caminho para o arquivo .py, em vez de um ID de algoritmo ou caminho de arquivo de modelo!

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
## Provedores de dados
### Recurso: Erros mais amigáveis de blocos raster XYZ, WMS e blocos vetoriais
Os erros do Servidor que ocorrem durante requisições de rede XYZ, de blocos vetoriais ou WMS agora são mostrados diretamente na janela do QGIS através da barra de mensagens. Tornamos essas mensagens de erro muito mais descritivas e úteis, incluindo o texto original do erro de resposta sempre que possível!

![image50](images/entries/006a532d89422cfe5ddb6638ae635384e4f8b8f2.gif)

Este recurso foi financiado por [MapTiler](https://www.maptiler.com/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Recurso: Adicionar conexão nativa a mosaicos do terreno global Mapzen
O QGIS agora possui suporte integrado para o formato MDE Terrarium para camadas WMS/XYZ. Além disso, agora temos a capacidade nativa de adicionar Mosaicos de Terreno Global do Mapzen hospedados na AWS. Você pode encontrar a nova opção MapZen na seção XYZ do painel de navegação. Os usuários agora têm uma fonte de MDE global imediatamente acessível para seus projetos!! Veja também <https://registry.opendata.aws/terrain-tiles/>

![image51](images/entries/68cfde8b146eb42d4e75fd089adb2fbe8e7e5012.webp)

Este recurso foi desenvolvido por [Nyall Dawson](https://github.com/nyalldawson)
### Recurso: Método de autenticação HMAC SHA256 para o MapTiler
Adicionamos um novo método de autenticação específico para o MapTiler que permite usar um token criptografado com HMAC-SHA256.

![image52](images/entries/3f4f8ef8eef605c25bf84e0e86420c6493e02729.webp)

Este recurso foi financiado por [MapTiler](https://www.maptiler.com/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Recurso: Parâmetro de modelo {usage} para rasters XYZ e blocos vetoriais
Para camadas raster baseadas em mosaico XYZ e para camadas de blocos vetoriais, agora permitimos a possibilidade de inserir parâmetros de modelo {usage} (além de {x}, {y}, {z}). Se presente, este parâmetro será substituído pelo contexto no qual a requisição está sendo feita.

Os valores de contexto possíveis são:
- **view** - quando a requisição vem da tela do mapa 2D ou 3D
- **export** - quando a requisição vem da exportação de uma camada ou da exportação de um layout de impressão para saída de alta qualidade (as pré-visualizações de mapa no designer de layout de impressão são classificadas como "view")
- **unknown** - quando vier de algum outro contexto, mas a origem for desconhecida

Esta funcionalidade é útil para clientes do MapTiler, onde eles precisam reconhecer o contexto em que os mosaicos são usados para faturar os usuários de acordo.

Este recurso foi financiado por [MapTiler](https://www.maptiler.com/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Recurso: Converter mosaicos raster WMTS/XYZ em terreno (MDE)
No QGIS 3.24 introduzimos a possibilidade de converter conjuntos de dados raster WMTS/XYZ em uma camada raster de banda única do tipo ponto flutuante seguindo um esquema de codificação predefinido.

Você pode ativar esta opção e escolher um esquema de codificação (por enquanto, "MapTiler Terrain RGB" ou "Terrarium Terrain RGB" estão disponíveis) nas configurações de fonte da conexão XYZ ou no Gerenciador de Fonte de Dados ao adicionar uma camada WMST.

O conversor selecionado traduzirá os valores de origem RGB para valores de ponto flutuante para cada pixel. Após o carregamento, a camada será apresentada como uma camada raster de ponto flutuante de banda única, pronta para estilização usando um renderizador pseudocolor ou de sombreamento!

![image53](images/entries/6010ce9b5ad8a9d4bc3130b537c74a567be6df23.webp)

Este recurso foi financiado por [MapTiler](https://www.maptiler.com/)

Este recurso foi desenvolvido por [Lutra Consulting (Vincent Cloarec)](http://www.lutraconsulting.co.uk)
### Recurso: Tipos de campos de matriz para camadas temporárias
Agora você pode adicionar tipos de campos de matriz diretamente a camadas temporárias recém-criadas. (Embora os tipos de campos de matriz tenham sido suportados anteriormente por camadas temporárias, não havia como os usuários os adicionarem ao criar uma nova camada temporária.)

![image54](images/entries/57bd4059d12ad5ef94acb42989824a746de92582.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Tipos de campos JSON para novas camadas GeoPackage
Adicionamos suporte para criar campos JSON diretamente em camadas GeoPackage recém-criadas. (Embora os tipos de campos JSON tenham sido suportados anteriormente por camadas GeoPackage, não havia maneira dos usuários os adicionarem ao criar uma nova camada.)

![image55](images/entries/a96a3edb24bb7e7132fdb353b77ea1a1c98ed9ef.webp)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://www.opengis.ch/)
### Recurso: Substituições de tipo de texto delimitado e outras melhorias
Demos alguma atenção ao provedor de dados de texto delimitado no 3.24, com várias melhorias que incluem:

**Suporte ao tipo booleano e detecção automática**

Os tipos de dados booleanos agora são cidadãos de primeira classe, que são reconhecidos automaticamente quando todos os registros em uma coluna contêm um dos seguintes valores (maiúsculas e minúsculas não diferem):
- t/f
- true/false
- yes/no
- 0/1

Campos booleanos também são detectados a partir de um arquivo CSVT, um formato GDAL/GeoCSV p.ex.

`Integer(Boolean)`

Você também pode adicionar representações de string personalizadas para TRUE/FALSE (por exemplo, um valor "yes"/"no" localizado).

**Substituição do tipo de coluna**

Os tipos de coluna são determinados automaticamente (por uma varredura inicial limitada do arquivo para feedback imediato seguida por uma varredura completa do arquivo que ocorre em uma thread separada para não bloquear a GUI e é interrompível pelo usuário), os tipos são expostos à GUI como caixas combinadas e o usuário pode substituir os tipos determinados automaticamente.

**Suporte a CSVT aprimorado**.

CoordX, CoordY, Point(X/Y), WKT agora são reconhecidos conforme especificado em <https://giswiki.hsr.ch/GeoCSV>

![image56](images/entries/998275eaa241752a63c889c4c428948f6702d7ed.webp)

Este recurso foi financiado por Stadt Freiburg im Breisgau

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Novo método de autenticação para autenticação baseada em cabeçalho HTTP
Um novo método de autenticação está disponível para solicitações de rede que suporta autenticação de cabeçalho HTTP definida pelo usuário. Vários cabeçalhos personalizados podem ser incluídos nessas solicitações.

Isso é útil em vários cenários, como quando um WMS requer uma chave de API a ser usada em um cabeçalho HTTP com a chave de cabeçalho sendo `X-API-KEY`, que agora pode ser incluída em solicitações do QGIS para se autenticar no endpoint WMS.

![image57](images/entries/72f6e13c97be1a5e3e4d3aafdee9eef6d77a5bfe.webp)

Este recurso foi desenvolvido por [Tom C](https://github.com/Cumminsc9)
### Recurso: Expor colunas de geometria secundárias do PostGIS como geometrias referenciadas
Conforme discutido [nesta issue](https://github.com/qgis/QGIS/pull/45007), adicionamos suporte para expor colunas de geometria adicionais do provedor Postgres como QgsReferencedGeometry. Isso permite uma interação mais eficiente com colunas de geometria adicionais através da API. Por exemplo, no posicionamento de etiquetas, a coluna de geometria adicional pode ser usada em vez da geometria da feição. Os campos serão representados como `WKT [Identificador Amigável do SRC]` na tabela de atributos.

Isso pode ser usado em expressões e na aba de propriedades de posicionamento de etiquetas, onde você pode vincular o posicionamento de etiquetas à segunda coluna de geometria usando a propriedade Ponto. No caso de você estar usando para rotulagem, a segunda coluna de geometria será atualizada automaticamente se você usar a ferramenta de mover e o tipo de coluna for Geometria. Se o tipo de coluna for texto, você também poderá usá-la como uma segunda geometria fazendo p.ex.

    geom_from_wkt("my wkt string field")
    
Nesse caso, no entanto, a coluna será somente leitura.

Portanto, p.ex. agora em expressões, se você tiver uma coluna de geometria secundária, você pode fazer:

    buffer("my_second_geom_column", 10)
    
Isso altera o comportamento de projetos existentes.

{{<rich-box-start icon="⚠️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-6" >}}
##### Atenção
Este recurso foi desenvolvido por [Matthias Kuhn, OPENGIS.ch](https://github.com/m-kuhn)

{{<rich-content-end >}}

{{<rich-box-end >}}

![image58](images/entries/2f2169f6a9927916d3841b63333982a5417a3a0c.webp)

Este recurso foi financiado por [OPENGIS.ch](https://www.opengis.ch)

Este recurso foi desenvolvido por [Matthias Kuhn, OPENGIS.ch](https://github.com/m-kuhn)
## QGIS Server
### Recurso: Permitir melhor controle da cadeia de fluxo de resposta de filtros de servidor
Novos filtros permitem o controle da cadeia de chamadas implementando novos retornos de chamada (callbacks) de filtro que permitem retornar um valor de controle para interromper a propagação. Isso permite um melhor controle de dados transmitidos (streamed) e do fluxo de resposta.
- Descontinuar `bool QgsFilter::onRequestReady()`, `bool QgsFilter::onSendResponse()`, `bool QgsFilter::onResponseComplete()`
- Adicionar novos métodos `bool QgsFilter::onRequestReady()`, `bool QgsFilter::onSendResponse()`, `bool QgsFilter::onResponseComplete()` que retornam valores booleanos para controlar o fluxo de dados
- Manipular o controle de fluxo em `QgsFilterResponseDecorator::flush()`

Este recurso foi desenvolvido por [David Marteau](https://github.com/dmarteau)
## Correções Importantes
### Correções de bugs por Alessandro Pasotti
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Projeção incorreta de raster em telas HIDPI | [#46882](https://github.com/qgis/QGIS/issues/46882) | [PR #46931](https://github.com/qgis/QGIS/pull/46931) | A Fazer |
| Título do Gerenciador de Fonte de Dados não traduzível | [#46929](https://github.com/qgis/QGIS/issues/46929) | [PR #46932](https://github.com/qgis/QGIS/pull/46932) | A Fazer |
| QGIS 3.22 - Nomes de mapas idênticos no compositor de impressão | [#46927](https://github.com/qgis/QGIS/issues/46927) | Funciona para mim |  |
| Atributos em negrito e itálico de rótulos que reinicializam | [#46896](https://github.com/qgis/QGIS/issues/46896) | Funciona para mim |  |
| NameError: nome \'QGISAPP\' não está definido ao usar stop_app() | [#46883](https://github.com/qgis/QGIS/issues/46883) | Funciona para mim no Linux/master, pode ser específico do Windows |  |
| Camada virtual não carregada corretamente após reabrir um projeto | [#46834](https://github.com/qgis/QGIS/issues/46834) | [PR #46938](https://github.com/qgis/QGIS/pull/46938) | A Fazer |
| O QGIS trava ao chamar readLayerXml() | [#46741](https://github.com/qgis/QGIS/issues/46741) | Funciona para mim |  |
| Interrupção ao alterar a orientação da página no layout | [#46575](https://github.com/qgis/QGIS/issues/46575) | [PR #46972](https://github.com/qgis/QGIS/pull/46972) | A Fazer |
| A funcionalidade \"Organizar\" da tabela de atributos organiza campos numéricos como texto | [#34935](https://github.com/qgis/QGIS/issues/34935) | [PR #47035](https://github.com/qgis/QGIS/pull/47035) | A Fazer |
| OAPIF: chave de API não incluída ao requisitar o endpoint /collections | [#46535](https://github.com/qgis/QGIS/issues/46535) | [PR #47145](https://github.com/qgis/QGIS/pull/47145) | A Fazer |
| Notação XML ausente em dicas de ferramenta no diálogo do gravador de arquivos vetoriais | [#46508](https://github.com/qgis/QGIS/issues/46508) | [PR #47148](https://github.com/qgis/QGIS/pull/47148) | A Fazer |
| A opção Ignorar fora do intervalo no renderizador de símbolos interpolados cria artefatos se o valor inicial estiver fora do intervalo | [#46362](https://github.com/qgis/QGIS/issues/46362) | [PR #47174](https://github.com/qgis/QGIS/pull/47174) | A Fazer |
| largura inicial \> largura final é ignorada ao usar o método de interpolação de cor \"exato\" | [#46371](https://github.com/qgis/QGIS/issues/46371) | [PR #47195](https://github.com/qgis/QGIS/pull/47195) | A Fazer |
| Layouts do QGIS: o uso de \"Sobreposição definida por dados\" para a URL de origem HTML não funciona | [#34395](https://github.com/qgis/QGIS/issues/34395) | funciona para mim (fechado - não é um erro) |  |
| (Des)forçar ocultar formulário no elemento de relação | [#47226](https://github.com/qgis/QGIS/issues/47226) | [PR #47245](https://github.com/qgis/QGIS/pull/47245) | A Fazer |
| O protocolo de autenticação Oauth2 não respeita o número de porta definido na URL de redirecionamento no QGIS 3.22.1 | [#46354](https://github.com/qgis/QGIS/issues/46354) | funciona para mim (deixado em aberto) |  |
| QByteArray HTML/semelhante a string como resultado de função de expressão corrompe a exibição da pré-visualização de expressão | [#46174](https://github.com/qgis/QGIS/issues/46174) | [PR #47229](https://github.com/qgis/QGIS/pull/47229) | A Fazer |
| Camada raster exportada para GeoPackage com o caractere \'ß\' no nome não é carregada imediatamente no projeto | [#45965](https://github.com/qgis/QGIS/issues/45965) | funciona para mim (fechado) |  |
| A organização da Tabela de Atributos do Layout não funciona nos Layouts de Impressão quando o nome da coluna possui espaços | [#43744](https://github.com/qgis/QGIS/issues/43744) | [PR #47249](https://github.com/qgis/QGIS/pull/47249) | A Fazer |
| Legenda de intervalo de escala incorreta após aplicar simbologia graduada logarítmica a uma camada vetorial | [#45454](https://github.com/qgis/QGIS/issues/45454) | [PR #47259](https://github.com/qgis/QGIS/pull/47259) | Arriscado? |
| corrigir interrupção do servidor | não relatado | [PR #47271](https://github.com/qgis/QGIS/pull/47271) | A Fazer |
| Carregar projeto do QGIS a partir da linha de comando a partir de um projeto PostgreSQL | [#47270](https://github.com/qgis/QGIS/issues/47270) | [PR #47272](https://github.com/qgis/QGIS/pull/47272) | A Fazer |
| Função de agregação com filtro não funciona no gerenciador de layout | [#45552](https://github.com/qgis/QGIS/issues/45552) | Funciona para mim (fechado) |  |
| Elemento de mapa de valores: inconsistência entre \"valor\"/\"descrição\" quando a tabela é adicionada aos layouts de impressão | [#41798](https://github.com/qgis/QGIS/issues/41798) | [PR #47300](https://github.com/qgis/QGIS/pull/47300) | A Fazer |
| Entradas ausentes na tabela de atributos no layout com atlas na quebra de página | [#44086](https://github.com/qgis/QGIS/issues/44086) | [PR #47303](https://github.com/qgis/QGIS/pull/47303) | A Fazer |
| OAPIF do servidor: o filtro bbox não funciona se o SRC da fonte de dados não for EPSG:4326/WGS84 | [#47302](https://github.com/qgis/QGIS/issues/47302) | [PR #47318](https://github.com/qgis/QGIS/pull/47318) | A Fazer |
| O controle de visibilidade do designer de arrastar e soltar (Drag & Drop) por expressão com campo IS NOT NULL não funciona se o campo estiver configurado com html | [#47363](https://github.com/qgis/QGIS/issues/47363) | [PR #47432](https://github.com/qgis/QGIS/pull/47432) | Arriscado? |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Alessandro Pasotti](https://www.qcooperative.net/)
### Correção de bugs por Sandro Santilli
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Algoritmo DistanceWithin falhando com o provedor PostgreSQL | [#45352](https://github.com/qgis/QGIS/issues/45352) | [PR #46971](https://github.com/qgis/QGIS/pull/46971) | [PR #47076](https://github.com/qgis/QGIS/pull/47076) |
| GH_WORKSPACE -\> QGIS_WORKSPACE | [PR #47060](https://github.com/qgis/QGIS/pull/47060) |  |  |
| Melhorar a documentação sobre a execução de testes | [PR #47057](https://github.com/qgis/QGIS/pull/47057) |  |  |
| Usar variáveis para definir a configuração de conexão do postgresql no teste do gerenciador de autenticação | [PR #47059](https://github.com/qgis/QGIS/pull/47059) |  |  |
| Reutilizar o postgis_version possivelmente em cache do método de descrição pgsql | [PR #47393](https://github.com/qgis/QGIS/pull/47393) | [PR #47401](https://github.com/qgis/QGIS/pull/47401) |  |
| Confiar na chave primária de camadas configuradas pelo complemento DBManager TopoViewer | [#47389](https://github.com/qgis/QGIS/issues/47389) | [PR #47390](https://github.com/qgis/QGIS/pull/47390) | [PR #47403](https://github.com/qgis/QGIS/pull/47403) |
| Saída de depuração melhorada na classe QgsPostgresConn | [PR #47396](https://github.com/qgis/QGIS/pull/47396) |  |  |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Sandro Santilli](https://strk.kbt.io/)
### Correções de bugs por Even Rouault
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| QGIS 3.21.0: transformação predefinida exigia \"nehpgn.gsb\", mas baixa \"nehpgn.tif\", o que não funciona | [#45470](https://github.com/qgis/QGIS/issues/45470) | [PR #46918](https://github.com/qgis/QGIS/pull/46918) | [PR #46952](https://github.com/qgis/QGIS/pull/46952) |
| Camada raster desalinhada quando a bbox é maior que a camada raster projetada | [#34518](https://github.com/qgis/QGIS/issues/34518) | [PR #46939](https://github.com/qgis/QGIS/pull/46939) | [PR #46956](https://github.com/qgis/QGIS/pull/46956) |
| Filtro para camada WFS: O botão \"Tabelas\" está faltando | [#46887](https://github.com/qgis/QGIS/issues/46887) | Não é um bug |  |
| Algo mais simples do que SQL para filtrar uma camada WFS | [#46888](https://github.com/qgis/QGIS/issues/46888) | [PR #47056](https://github.com/qgis/QGIS/pull/47056) | [PR #47132](https://github.com/qgis/QGIS/pull/47132) |
| renomear/excluir colunas leva muito tempo em vetores grandes | [#47012](https://github.com/qgis/QGIS/issues/47012) | [GDAL PR 5193](https://github.com/OSGeo/gdal/pull/5193) | [GDAL PR 5204](https://github.com/OSGeo/gdal/pull/5204) |
| Abrir um GeoPackage vetorial no QGIS altera o seu arquivo mesmo quando nenhuma alteração é feita pelo usuário | [#23991](https://github.com/qgis/QGIS/issues/23991) | [PR #47098](https://github.com/qgis/QGIS/pull/47098) | [PR #47301](https://github.com/qgis/QGIS/pull/47301) |
| SRC do MapInfo não reconhecido corretamente | [GDAL issue #5217](https://github.com/OSGeo/gdal/issues/5217) | [PR #47149](https://github.com/qgis/QGIS/pull/47149) | [PR #47157](https://github.com/qgis/QGIS/pull/47157) |
| Interrupção ao exportar dxf usando \"Simbologia da camada de símbolo\" | [#46245](https://github.com/qgis/QGIS/issues/46245) | [PR #47277](https://github.com/qgis/QGIS/pull/47277) | [PR #47297](https://github.com/qgis/QGIS/pull/47297) |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Even Rouault](https://www.spatialys.com/)
### Correções de bugs por Denis Rouzaud
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Tentar adicionar GPKG a partir do gerenciador de fonte de dados causa interrupção no QGIS master | [#46463](https://github.com/qgis/QGIS/issues/46463) | [PR #46928](https://github.com/qgis/QGIS/pull/46928) | não relevante |
| Nome de exibição nas propriedades da camada não é preenchido automaticamente | [#28353](https://github.com/qgis/QGIS/issues/28353) | [PR #47016](https://github.com/qgis/QGIS/pull/47016) |  |
| Correções para QgsGeometry::addPart + novos casos de teste | não relatado | [PR #47009](https://github.com/qgis/QGIS/pull/47009) |  |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Denis Rouzaud](http://www.opengis.ch/)
### Correções de bugs por Alex Bruy
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Imagem do layout: parâmetros svg definidos por dados devem ser desativados para imagens incompatíveis | [#26524](https://github.com/qgis/QGIS/issues/26524) | [PR #46976](https://github.com/qgis/QGIS/pull/46976) |  |
| TypeError no MetaSearch ao adicionar dados WFS | [#46135](https://github.com/qgis/QGIS/issues/46135) | [PR #46993](https://github.com/qgis/QGIS/pull/46993) | [PR #47003](https://github.com/qgis/QGIS/pull/47003) |
| O algoritmo Dividir Camada Vetorial não exporta valores nulos e vazios | [#38105](https://github.com/qgis/QGIS/issues/38105) | [PR #46997](https://github.com/qgis/QGIS/pull/46997) | [PR #47030](https://github.com/qgis/QGIS/pull/47030) |
| gerenciador de fonte de dados não abre com o submenu correto para fontes de dados de nuvem de pontos | [#42881](https://github.com/qgis/QGIS/issues/42881) | [PR #46998](https://github.com/qgis/QGIS/pull/46998) | [PR #47002](https://github.com/qgis/QGIS/pull/47002) |
| A importação de SLD não reconhece a codificação html em referências de fonte ttf | [#27263](https://github.com/qgis/QGIS/issues/27263) | [PR #46975](https://github.com/qgis/QGIS/pull/46975) | [PR #47040](https://github.com/qgis/QGIS/pull/47040) |
| Erro ao abrir o diálogo do carregador de dados do MetaSearch | [#40490](https://github.com/qgis/QGIS/issues/40490) | Funciona para mim |  |
| Nome de exibição nas propriedades da camada não é preenchido automaticamente | [#28353](https://github.com/qgis/QGIS/issues/28353) | [PR #46978](https://github.com/qgis/QGIS/pull/46978) |  |
| Nenhuma maneira de adicionar pacote MVT baseado em arquivo mbtiles exceto por arrastar e soltar | [#36449](https://github.com/qgis/QGIS/issues/36449) | [PR #47028](https://github.com/qgis/QGIS/pull/47028) | [PR #47068](https://github.com/qgis/QGIS/pull/47068) |
| \"GDAL rasterize overwrite with attribute\" não atualiza/recarrega a saída | [#45729](https://github.com/qgis/QGIS/issues/45729) | [PR #47055](https://github.com/qgis/QGIS/pull/47055) | [PR #47105](https://github.com/qgis/QGIS/pull/47105) |
| Excluir coluna no parâmetro de matriz no Modelador Gráfico não está funcionando | [#45694](https://github.com/qgis/QGIS/issues/45694) | [PR #47064](https://github.com/qgis/QGIS/pull/47064) | [PR #47067](https://github.com/qgis/QGIS/pull/47067) |
| Assinatura incorreta do QgsProcessingParameterMeshDatasetGroups ao exportar para Python | não relatado | [PR #47152](https://github.com/qgis/QGIS/pull/47152) | [PR #47156](https://github.com/qgis/QGIS/pull/47156) |
| A mensagem de erro quando as ferramentas GRASS não podem ser executadas está (agora) incorreta | [#46052](https://github.com/qgis/QGIS/issues/46052) | [PR #47163](https://github.com/qgis/QGIS/pull/47163) |  |
| A localização da configuração de processamento \"Ignorar feições de entrada inválidas\" é ambígua | [#42557](https://github.com/qgis/QGIS/issues/42557) | [PR #47163](https://github.com/qgis/QGIS/pull/47163) |  |
| Número inconsistente de casas decimais na ferramenta Identificar | [#27929](https://github.com/qgis/QGIS/issues/27929) | [PR #47173](https://github.com/qgis/QGIS/pull/47173) |  |
| qgis_process não está mostrando provedores de algoritmo instalados via complemento python | [#41120](https://github.com/qgis/QGIS/issues/41120) | [PR #47258](https://github.com/qgis/QGIS/pull/47258) | [PR #47263](https://github.com/qgis/QGIS/pull/47263) |
| Incapaz de excluir arquivos .shp e .dbf usando código python (removeMapLayers, deleteShapeFile) | [#39428](https://github.com/qgis/QGIS/issues/39428) | Funciona para mim |  |
| Opção de extensão QgsProcessingParameterFile | [#45633](https://github.com/qgis/QGIS/issues/45633) | Não é um bug |  |
| Tornar o elemento \"editar regra\" de rótulos um diálogo real com botões | [#36761](https://github.com/qgis/QGIS/issues/36761) | [PR #47305](https://github.com/qgis/QGIS/pull/47305) |  |
| Confusão de abas/espaços no editor python do formulário de edição | [#46988](https://github.com/qgis/QGIS/issues/46988) | [PR #47345](https://github.com/qgis/QGIS/pull/47345) | [PR #47352](https://github.com/qgis/QGIS/pull/47352) |
| Erro ao criar buffer de camada vazia com a opção \'Dissolver resultado\' verificada | [#46396](https://github.com/qgis/QGIS/issues/46396) | [PR #47348](https://github.com/qgis/QGIS/pull/47348) | [PR #47384](https://github.com/qgis/QGIS/pull/47384) |
| O QGIS não substitui vírgulas em nomes de camadas ao exportar para DXF (portanto, é incompatível com o AutoCAD) | [#47381](https://github.com/qgis/QGIS/issues/47381) | [PR #47418](https://github.com/qgis/QGIS/pull/47418) | [PR #47430](https://github.com/qgis/QGIS/pull/47430) |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por Alex Bruy
### Correção de bugs por Paul Blottiere
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Corrige a análise de WFS EXP_FILTER na requisição GetFeature | [lista de discussão](https://www.mail-archive.com/qgis-user@lists.osgeo.org/msg50029.html) | [PR #47029](https://github.com/qgis/QGIS/pull/47029) | Muito arriscado |
| Corrigir o nome do arquivo de saída quando um raster é salvo em um formato sem extensão | não relatado | [PR #46992](https://github.com/qgis/QGIS/pull/46992) | A Fazer |
| Documento e exceções do WFS GetFeature | não relatado | [PR #47198](https://github.com/qgis/QGIS/pull/47198) | A Fazer |
| Excluir um layout de impressão nas propriedades do projeto -\> servidor não evita que uma requisição GetPrint possa ser feita para esse layout | [#46140](https://github.com/qgis/QGIS/issues/46140) | [PR #47199](https://github.com/qgis/QGIS/pull/47199) | A Fazer |
| Servidor: Não é possível habilitar o endpoint de atualização da API WFS3 (PUT/PATCH) em camadas sem geometria | [#46119](https://github.com/qgis/QGIS/issues/46119) | Funciona para mim |  |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Pau Blottiere](https://hytech-imaging.fr/)
### Correções de bugs por Matthias Kuhn
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Corrigir HTTP Post com MultiPart | [#46989](https://github.com/qgis/QGIS/issues/46989) | [PR #47006](https://github.com/qgis/QGIS/pull/47006) | não necessário |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Matthias Kuhn](https://www.opengis.ch/)
### Correções de bugs por Nyall Dawson
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Adicionar extensão .tsv ao filtro de arquivos suportados de texto delimitado | relatado no screencast do youtube | [PR #47181](https://github.com/qgis/QGIS/pull/47181) | pendente |
| Corrigir posicionamentos de âncora de linha invertidos para rótulos que ficam abaixo das linhas | não relatado | [PR #47181](https://github.com/qgis/QGIS/pull/47181) | [PR #47181](https://github.com/qgis/QGIS/pull/47181) |
| Corrigir código de retorno incorreto de QgsProcessingModelAlgorithm::fromFile quando o arquivo não existe | não relatado | [PR #47161](https://github.com/qgis/QGIS/pull/47161) | [PR #47162](https://github.com/qgis/QGIS/pull/47162) |
| Correções de várias regressões no georreferenciador | múltiplos | não relatado | pendente |
| Evitar algumas caixas de mensagem indesejadas de \"exceção não tratada\" que podem aparecer ao mover o mouse | relatado no screencast do youtube | [PR #47138](https://github.com/qgis/QGIS/pull/47138) | [PR #47154](https://github.com/qgis/QGIS/pull/47154) |
| Não usar paleta personalizada no diálogo do manipulador de interrupção, isso resulta em texto ilegível em temas escuros | [#47065](https://github.com/qgis/QGIS/issues/47065) | [PR #47110](https://github.com/qgis/QGIS/pull/47110) | [PR #47136](https://github.com/qgis/QGIS/pull/47136) |
| Não colorir levemente os ícones para itens selecionados em listas | [#47065](https://github.com/qgis/QGIS/issues/47065) | [PR #47133](https://github.com/qgis/QGIS/pull/47133) | não adequado |
| Corrigir exceção em python gerada após executar algoritmo in-loco que não requer parâmetros | relatado no screencast do youtube | [PR #47108](https://github.com/qgis/QGIS/pull/47108) | [PR #47130](https://github.com/qgis/QGIS/pull/47130) |
| Corrigir etiquetagem exibida para feições fora do intervalo de datas do controlador temporal | [#45160](https://github.com/qgis/QGIS/issues/45160) | [PR #47119](https://github.com/qgis/QGIS/pull/47119) | [PR #47126](https://github.com/qgis/QGIS/pull/47126) |
| Corrigir renderização de orientação dependente da linha de etiquetas curvas | [#45051](https://github.com/qgis/QGIS/issues/45051) | [PR #47118](https://github.com/qgis/QGIS/pull/47118) | [PR #47137](https://github.com/qgis/QGIS/pull/47137) |
| Quando o Processamento for inicializado em scripts externos, garantir que os provedores GRASS, SAGA e OTB sejam incluídos por padrão | [#45935](https://github.com/qgis/QGIS/issues/45935) | [PR #47114](https://github.com/qgis/QGIS/pull/47114) | [PR #47121](https://github.com/qgis/QGIS/pull/47121) |
| Mostrar erro descritivo quando a ferramenta de rotação de etiqueta não puder ser usada devido a expressões inválidas | [#47091](https://github.com/qgis/QGIS/issues/47091) | [PR #47112](https://github.com/qgis/QGIS/pull/47112) | não adequado |
| QgsRasterDataProvider.block() retorna QgsRasterBlock inválido se o tamanho do bloco solicitado exceder um determinado limite | [#47097](https://github.com/qgis/QGIS/issues/47097) | [PR #47106](https://github.com/qgis/QGIS/pull/47106) | [PR #47129](https://github.com/qgis/QGIS/pull/47129) |
| Corrigir ícones ausentes para tipos de campo de matriz | [#47078](https://github.com/qgis/QGIS/issues/47078) | [PR #47086](https://github.com/qgis/QGIS/pull/47086) | não adequado |
| Usar a abordagem correta para desdefinir o campo definido por dados para a posição da etiqueta quando a coluna auxiliar for removida | [#46403](https://github.com/qgis/QGIS/issues/46403) | [PR #47085](https://github.com/qgis/QGIS/pull/47085) | [PR #47088](https://github.com/qgis/QGIS/pull/47088) |
| Corrigir ordenação de atlas com nomes de campos complexos | [#40332](https://github.com/qgis/QGIS/issues/40332) | [PR #47083](https://github.com/qgis/QGIS/pull/47083) | [PR #47103](https://github.com/qgis/QGIS/pull/47103) |
| melhorar o tratamento de campos ao converter para baseado em regras | [#46459](https://github.com/qgis/QGIS/issues/46459) | [PR #47081](https://github.com/qgis/QGIS/pull/47081) | [PR #47104](https://github.com/qgis/QGIS/pull/47104) |
| Corrigir '\'Salvar todos os estilos/Salvar estilo atual\' aparecendo apenas após fechar/reabrir a janela de propriedades da camada | [#46596](https://github.com/qgis/QGIS/issues/46596) | [PR #47080](https://github.com/qgis/QGIS/pull/47080) | não adequado |
| Corrigir legibilidade do texto ao usar temas escuros | [#47065](https://github.com/qgis/QGIS/issues/47065) | [PR #47071](https://github.com/qgis/QGIS/pull/47071) | [PR #47074](https://github.com/qgis/QGIS/pull/47074) |
| Corrigir erros do sqlite na inicialização causados pela lógica de importação do banco de dados de estilo padrão | não relatado | [PR #47070](https://github.com/qgis/QGIS/pull/47070) | não adequado |
| Corrigir elementos de cor que alteram incorretamente as cores quando o mouse passa sobre o elemento | não relatado | [PR #47069](https://github.com/qgis/QGIS/pull/47069) | [PR #47077](https://github.com/qgis/QGIS/pull/47077) |
| Evitar erros de definição de SRC ao fechar o diálogo de opções | [#47014](https://github.com/qgis/QGIS/issues/47014) | [PR #47061](https://github.com/qgis/QGIS/pull/47061) | n/a |
| Corrigir aviso de atalho duplicado registrado na inicialização | não relatado | [PR #46983](https://github.com/qgis/QGIS/pull/46983) | não adequado |
| Corrigir eventos da roda de rolagem que ficam \"presos\" ao rolar até o final das áreas | não relatado | [PR #46958](https://github.com/qgis/QGIS/pull/46958) | [PR #46987](https://github.com/qgis/QGIS/pull/46987) |
| Sinalizar várias situações em que transformações aproximadas são apropriadas para que os avisos não sejam exibidos | [#45621](https://github.com/qgis/QGIS/issues/45621) | [PR #46957](https://github.com/qgis/QGIS/pull/46957) | [PR #46961](https://github.com/qgis/QGIS/pull/46961) |
| Corrigir travamentos ao salvar estilos de camada | [#46954](https://github.com/qgis/QGIS/issues/46954) | [PR #46955](https://github.com/qgis/QGIS/pull/46955) | não adequado |
| Corrigir ferramenta de mesclagem de feições quebrada | não relatado | [PR #46924](https://github.com/qgis/QGIS/pull/46924) | n/a |
| \[mssql\] Corrigir provedor em locais de banco de dados sensíveis a maiúsculas e minúsculas | [#46907](https://github.com/qgis/QGIS/issues/46907) | [PR #46923](https://github.com/qgis/QGIS/pull/46923) | [PR #46949](https://github.com/qgis/QGIS/pull/46949) |
| \[mssql\] Corrigir inserção de feições quando o nome do atributo de chave primária contém caracteres especiais | [#42290](https://github.com/qgis/QGIS/issues/42290) | [PR #46876](https://github.com/qgis/QGIS/pull/46876) | [PR #46903](https://github.com/qgis/QGIS/pull/46903) |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Nyall Dawson](https://north-road.com/)
### Correções de bugs por Damiano Lombardi
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) para 3.22 (GitHub) |
| --- | --- | --- | --- |
| Corrigir #47089 ponto de rotação incorreto para pré-visualização da ferramenta de rotação de etiqueta | [#47089](https://github.com/qgis/QGIS/issues/47089) | [PR #47124](https://github.com/qgis/QGIS/pull/47124) |  |

Estas correções de erros foram financiadas pelo [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://qgis.org/)

Bugs corrigidos por [Damiano Lombardi](https://www.opengis.ch/)

{{<content-end >}}
