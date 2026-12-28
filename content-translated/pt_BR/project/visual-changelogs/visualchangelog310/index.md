---
HasBanner: false
draft: false
releaseDate: '2019-10-25'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 3.10
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 3.10{#changelog310 }
![image1](images/projects/ce6ba8fc893e51ec721c9dded4dd98d11806a223.png)

Data de lançamento: 2019-10-25

O QGIS 3.10 traz uma extensa lista de novas alterações e muito refinamento de recursos existentes — cujos destaques tentaremos cobrir aqui. Como sempre, lembramos que o QGIS é um projeto de código aberto e, se puder, considere apoiar nosso trabalho por meio de doações ou contribuições para a documentação de código, website e assim por diante.

**Agradecimentos**

Gostaríamos de agradecer aos desenvolvedores, documentadores, testadores e todo o pessoal que voluntariou seu tempo e esforço (ou financiou pessoas para fazê-lo). Nós da comunidade QGIS esperamos que você aprecie esse lançamento. Se você deseja doar tempo, dinheiro ou se envolver em tornar o QGIS mais impressionante, por favor, vá até qgis.org e dê uma mãozinha!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras grandes e pequenas para o projeto pode ser vista em nossa [lista de doadores]({{< ref "/funding/donate.md" >}}). Se você gostaria de se tornar um membro mantenedor oficial, visite [nossa página de membros mantenedores]({{< ref "/funding/membership.md" >}}) para obter detalhes. Apoiar o QGIS nos ajuda a financiar nossas reuniões de desenvolvedores semestrais, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa dos membros mantenedores atuais é fornecida abaixo — nosso muito obrigado a todos os nossos apoiadores!

{{<fund type="active" >}}

QGIS é um software livre e você não tem obrigação de pagar nada para usa-ló - de fato queremos encorajar pessoas de todo o lado para usá-lo independentemente do seu status financeiro ou social - acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.

{{<table-of-contents >}}
## Ferramentas de mapa
### Recurso: Comprimentos de linha 3D exibidos nos resultados da ferramenta de identificação
Usar a ferramenta Identificar feições em uma polilinha 3D agora inclui o comprimento cartesiano 3D da linha nos resultados (juntamente com os comprimentos cartesiano 2D e elipsoidal 2D existentes).

![image2](images/entries/b1aba6e9334ee1d862bde8f66f9ae4d30d945703.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Simbologia
### Recurso: Configuração de reamostragem padrão para camadas raster recém-adicionadas
No QGIS 3.10, adicionamos uma nova configuração para o modo de reamostragem padrão a ser usado em conjuntos de dados raster recém-adicionados. (Essa configuração pode ser encontrada no painel de renderização do diálogo de opções).

![image3](images/entries/07ae51e244cc5b1d6a971e386ea98f1314a3dfb1.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Cópia/cola de símbolos melhorada
Somos apaixonados por tornar o QGIS uma ferramenta cartográfica amigável e prazerosa de trabalhar, por isso adicionamos vários novos atalhos em toda a interface que permitem copiar e colar símbolos de uma parte do QGIS para outra. P.ex., você pode copiar um símbolo de uma categoria e colá-lo diretamente em outra categoria, em um item de forma de layout ou dentro do diálogo do gerenciador de estilos!

![image4](images/entries/79f8365571da7b6c60f001f388d9c02d9e8920b2.webp)

Este recurso foi financiado por [SMEC/SJ](https://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Modo de posicionamento "Centro do segmento" para camadas de símbolos de linha tracejada e de marcador
Adicionamos um modo totalmente novo "Centro do segmento" para o posicionamento de símbolos de linhas de marcadores ou linhas tracejadas. Isso permite colocar marcadores ou linhas tracejadas sobre o ponto central de segmentos de linha individuais, expondo efeitos cartográficos que não eram possíveis antes (e melhorando a qualidade de camadas convertidas do ArcMap usando a ferramenta [SLYR](https://north-road.com/slyr/)).

![image5](images/entries/c1f50067d50b909e38b7333ad5d8d415e763801d.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Expressões de deslocamento definidas por dados mais flexíveis
Em lançamentos anteriores do QGIS, apenas valores de string no formato 'x,y' eram permitidos para deslocamentos de símbolos e rótulos definidos por dados. Ouvimos o feedback dos usuários de que isso era confuso e, no QGIS 3.10, agora permitimos matrizes (arrays) de números como um resultado de expressão válido para deslocamentos. P.ex. "array(3,5)".

![image6](images/entries/1ccab8f4328238f5275e41c3d466bf27a5d097a2.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Rótulo
### Recurso: Criar e gerenciar formatos de texto e configurações de rotulagem em estilos do QGIS
No QGIS 3.10, finalmente implementamos um recurso muito aguardado, permitindo que os usuários gerenciem suas próprias bibliotecas de formatos de texto personalizados e configurações de rotulagem juntamente com suas bibliotecas de símbolos existentes!

Agora, o diálogo do Gerenciador de Estilos pode ser usado para gerenciar formatos de texto (que armazenam a fonte, cor, buffers, sombras e planos de fundo dos formatos de texto) e configurações de rotulagem de toda a camada. (Um "formato de texto" inclui apenas configurações de fonte e outras configurações relacionadas à aparência, enquanto uma "configuração de rotulagem" também inclui configurações específicas do tipo de camada, como posicionamento, prioridade e configurações de renderização de rótulos).

Formatos de Texto e Configurações de Rotulagem oferecem toda a mesma funcionalidade a que você está acostumado para gerenciar símbolos e gradientes de cores dentro de estilos, incluindo importação e exportação para arquivos XML, marcação (tagging), grupos inteligentes, favoritos, etc...

![image7](images/entries/bf657c21ba6deaff10ff80611a77b435e12155e5.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [North Road](http://north-road.com)
### Recurso: Símbolos de marcador como planos de fundo de rótulos
Junto com todas as outras melhorias empolgantes de rotulagem que introduzimos no 3.10, agora permitimos o uso de símbolos de marcador como plano de fundo para rótulos. Isso permite que você use toda a rica funcionalidade disponível para símbolos de marcador como plano de fundo para rótulos, complementando as opções existentes de formas e planos de fundo SVG!

![image8](images/entries/3a9fd11192cdbdaa2f139a28d63cc33e1d10c3bc.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [North Road](http://north-road.com)
### Recurso: Linhas chamadas (callouts) de rótulo!
Uma prática comum ao posicionar rótulos em um mapa lotado é usar 'linhas chamadas' (callouts) — rótulos posicionados do lado de fora (ou deslocados de) sua feição associada, com uma linha conectando o rótulo e a feição. No QGIS 3.10, adicionamos suporte nativo para criar de forma rápida e fácil belas linhas chamadas de rótulo (chega de manipulação de expressões ou desenho à mão!).

Adicionamos muitas configurações para controlar exatamente como essas linhas chamadas de rótulo são desenhadas e, naturalmente, você pode aproveitar ao máximo a riqueza do suporte a símbolos de linha do QGIS em suas linhas chamadas! Isso inclui todos os estilos de símbolos de linha existentes, efeitos de camada e até suporte a configurações definidas por dados!

No 3.10, expomos opções para estilos de linha chamada "simples" (linha direta) ou "Manhattan" (linhas retas). Se você estiver interessado em patrocinar estilos adicionais de linhas chamadas em um lançamento futuro, entre em contato com a equipe do QGIS para descobrir como você pode tornar isso realidade!

![image9](images/entries/7bcc02d06eb7030a289e129b9bed2656d6c6fefb.webp)

Este recurso foi financiado por [SMEC/SJ](https://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Alterar o alinhamento de rótulos de várias linhas para rótulos individuais
Adicionamos uma opção adicional para permitir que você controle o alinhamento multilinha com base rotulo a rótulo. Basta ativar a ferramenta Propriedades do Rótulo e clicar nos rótulos do seu mapa, e uma nova configuração para o alinhamento de texto estará disponível.

![image10](images/entries/14b307efef5de1085e4c402d3e06e5dd10a64ae2.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Mostrar rótulos não colocados
Se você já se preocupou com o posicionamento automático de rótulos ocultando rótulos importantes no seu mapa -- este recurso é para você! No QGIS 3.10, adicionamos uma opção para mostrar "Rótulos não colocados" no seu mapa, para que você possa ver imediatamente exatamente o que foi ocultado da vista (também conhecido como "veja o que os outros não conseguem ver")!

Esta nova configuração (acessada através da barra de ferramentas Rotulagem) renderizará esses Rótulos não colocados na cor vermelha (mas a cor pode ser alterada no diálogo Configurações de Rotulagem do projeto). Após identificar quaisquer rótulos ausentes no seu mapa, sugerimos que você use as ferramentas de rotulagem existentes, como a ferramenta "mover rótulo" ou "mostrar/ocultar rótulo" para reorganizar seu mapa e tornar esses rótulos visíveis novamente.

![image11](images/entries/4e53a6482dacb6e2d6d1ff2a8c4592d98f82430a.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Distância de estouro (overrun distance) para rótulos de linha
Entendemos que criar uma obra-prima cartográfica é uma tarefa exigente, portanto, no QGIS 3.10, estendemos os recursos de rótulos curvos adicionando uma nova configuração de "distância de estouro". Essa configuração permite controlar exatamente a distância que um rótulo curvo pode se estender além das extremidades de uma feição de linha. Aumentar a distância resultará em dar ao motor de rotulagem mais flexibilidade para posicionar seus rótulos, resultando em mais rótulos sendo posicionados em melhores locais no seu mapa! Vitória! A configuração funciona para os modos de rótulo curvo e paralelo, e suporta distâncias em mm/unidades de mapa/pixels/etc., bem como distâncias definidas por dados.

![image12](images/entries/0b830e5ea769aacfd9c5bf9d8028ed278590d803.gif)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Controle definido por dados para a configuração "rotular todas as partes de feições multipartes"
A opção "rotular todas as partes" era uma das poucas configurações que não podiam ser definidas por dados anteriormente para rótulos. Corrigimos essa omissão no QGIS 3.10, e agora você pode controlar se deseja todas as partes rotuladas com base em feição por feição!

![image13](images/entries/9db2c54c0d65bc61da8c0c46cfefcbab96c833df.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Controlar \"rotular todas as partes\" através da ferramenta de propriedades de etiqueta
Não estamos mentindo quando dizemos que o QGIS 3.10 é uma declaração de amor à rotulagem de mapas! Outra nova opção que adicionamos nesta versão é o controle interativo sobre se todas as partes de uma feição devem ser rotuladas através da ferramenta Propriedades da Etiqueta.

![image14](images/entries/737cd2f8bc569ee9ad7df9aee02eec83b4e6facd.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Orientação de texto vertical
A partir da versão 3.10, o QGIS está totalmente equipado para renderizar rótulos orientados verticalmente. Para os nossos usuários chineses, japoneses e coreanos: espalhem a notícia! :)

Você pode escolher entre dois modos de orientação vertical: um que sempre renderiza os rótulos na vertical, ou um modo alternativo que seleciona dinamicamente a orientação com base na rotação do rótulo.

![image15](images/entries/e49baccdb83da1b88433e2c7718642ae4a78810d.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Controle sobre o espaçamento entre caracteres (kerning) da fonte
Outra opção que adicionamos para melhorar a conversão da simbologia do ArcMap para o QGIS (via [SLYR](https://north-road.com/slyr/)) é uma nova configuração para controlar se as fontes dos rótulos têm o espaçamento entre caracteres (kerning) ativado ou não.

![image16](images/entries/b2a650a874e263173a56d93b046df7f031eb8d6e.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Renderização
### Recurso: Renderização de camadas raster fora da extensão relatada
Dependendo da tecnologia de servidor utilizada, às vezes a extensão do mapa relatada pelas camadas raster pode ser menor do que a área real que pode ser renderizada (especialmente notável para servidores WMS com simbologia que ocupa mais espaço do que a extensão dos dados). Versões anteriores do QGIS cortavam as camadas raster para as extensões relatadas, resultando em símbolos truncados nas bordas dessas camadas. Agora, há uma nova opção para permitir que você substitua esse comportamento e ignore a extensão relatada para os servidores afetados.

Este recurso foi desenvolvido por `Matthias Kuhn (Opengis.ch)
### Recurso: Georreferenciar PDFs e TIFs ao salvar a tela do mapa como imagem/PDF
No QGIS 3.10, implementamos o suporte para georreferenciamento embutido em PDFs e TIFs ao usar a ferramenta salvar \[tela do mapa\] como imagem ou PDF.

![image17](images/entries/1030adf0c9c0c46ff5a38a09ae16a735bdff3684.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Nova decoração de imagem na tela do mapa
Adicionamos uma nova decoração para a tela principal do QGIS, permitindo que você adicione uma sobreposição de imagem bitmap e SVG (logotipo, legenda, etc.) à sua janela do mapa.

Assim como em outras partes do QGIS, a decoração de imagem suporta cores de preenchimento e contorno personalizáveis para SVGs habilitados para parâmetros.

![image18](images/entries/41ab256b477b0baf0971b398f882a6633cd12615.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Classificação em escala logarítmica
Agora você pode usar uma técnica de classificação baseada em logaritmo ao criar intervalos para o renderizador graduado.

![image19](images/entries/bb6303d9589972781988549283ef150700ba5863.webp)

Este recurso foi desenvolvido por [OPENGIS.ch](https://www.opengis.ch)
## Feições 3D
### Recurso: Ferramenta de medição na vista do mapa 3D
Agora você pode medir distâncias em vistas do mapa 3D! Esta nova ferramenta está disponível na barra de ferramentas da vista do mapa 3D e possui o mesmo fluxo de trabalho da ferramenta de medição 2D (com as mesmas configurações de cor da linha elástica (rubber band), unidades, casas decimais, etc.). Ela também possui o mesmo comportamento (clicar com o botão esquerdo para adicionar um novo ponto, clicar com o botão do meio para excluir o último ponto e clicar com o botão direito para reiniciar a medição). Isso permite medir distâncias em 3D, p.ex., a distância entre dois telhados de edifícios ou o comprimento de um rio descendo uma montanha. Veja a ferramenta de medição 3D em ação:

Este recurso foi financiado pelo [Google Summer of Code Program](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Este recurso foi desenvolvido por [Ismail Sunni](http://ismailsunni.id)
### Recurso: Renderização de cartaz (Billboard) para pontos
Adicionamos um novo tipo de estilo de renderização para camadas de pontos. Ele permite exibir o ponto com um símbolo do QGIS (p.ex., marcador, SVG, etc.) que está sempre voltado para o usuário e sempre tem o mesmo tamanho. Você pode ver um exemplo de uso no vídeo.

Este recurso foi financiado pelo [Google Summer of Code Program](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Este recurso foi desenvolvido por [Ismail Sunni](http://ismailsunni.id)
### Recurso: Navegação na tela em 3D
Em versões anteriores do QGIS, você já podia navegar pelo mundo 3D usando um mouse e um teclado. Infelizmente, para um novo usuário, não é fácil começar a usá-los! A navegação na tela em 3D ajudará a navegar pelo mundo 3D. Há botões para aproximar/afastar o zoom, inclinar para cima/para baixo, deslocar para cima/para baixo/para a esquerda/para a direita e rotacionar a vista do mapa 3D. Este recurso pode ser ativado na barra de ferramentas da vista do mapa 3D. Veja como usá-lo neste vídeo:

![image20](images/entries/570ff6f8c365a78d05bb56cfdbd8647f83aac331.webp)

Este recurso foi financiado pelo [Google Summer of Code Program](https://summerofcode.withgoogle.com/projects/#5265985207009280)

Este recurso foi desenvolvido por [Ismail Sunni](http://ismailsunni.id)
## Layouts de Impressão
### Recurso: Alinhamento da direita para a esquerda para legendas
Graças ao financiamento dos nossos usuários de localidades da direita para a esquerda, adicionamos uma nova escolha para o alinhamento de elementos da legenda. Estes incluem símbolos à esquerda OU símbolos à direita do texto da legenda e opções de alinhamento para grupos, subgrupos e texto de itens.

Este recurso permite a criação de legendas amigáveis para localidades da direita para a esquerda. Para tornar as coisas fáceis para o usuário, nós até definimos esse alinhamento de estilo da direita para a esquerda por padrão ao criar novas legendas em uma localidade baseada em RTL.

![image21](images/entries/420b784c4fc79a09358201c8814cfe48b82dbbca.webp)

Este recurso foi financiado por [Kaplan Open Source](https://kaplanopensource.co.il/)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Controle de margem sob títulos de grupos e subgrupos de legendas
Se você busca um controle perfeito em nível de pixel sobre a aparência da sua legenda -- isto é para você! O QGIS 3.10 agora permite ajustar o espaçamento aplicado sob os títulos de grupos ou subgrupos.

![image22](images/entries/78263d3350afd05147928378f81dddba13961acc.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Configurações definidas por dados em formatos de texto
Como grande parte do poder cartográfico do QGIS vem da flexibilidade das configurações de símbolos definidos por dados, agora permitimos que elas também sejam usadas em formatos de texto! Isso significa que agora você pode usar propriedades definidas por dados onde quer que os formatos de texto sejam usados, p.ex., dentro do texto da barra de escala do layout.

![image23](images/entries/69961f6faa732b683ccfb1ab539250b21ea5bd26.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Variável \@scale_value
Para complementar o novo suporte para configurações definidas por dados em formatos de texto, adicionamos uma nova variável de expressão \@scale_value. Ela pode ser usada ao avaliar propriedades de formato de texto definidas por dados durante a renderização do texto da barra de escala e, em última análise, permite que você tenha personalização por rótulo do formato do texto dentro das barras de escala (p.ex., mostrando determinados rótulos de distância em negrito).

![image24](images/entries/ec2940b4222b8172403b20b0f70af0588c38f0cc.gif)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Opções de posicionamento de rótulos da barra de escala
Estendemos as barras de escala de layout com opções de estilização adicionais, adicionando um par de configurações para refinar o posicionamento dos rótulos da barra de escala. Agora você pode definir se os rótulos são exibidos acima ou abaixo da própria barra de escala, bem como definir se os rótulos estão centralizados no meio de um segmento ou posicionados em sua extremidade.

![image25](images/entries/e571fc1811ccf58e007a7913600b65377e31ed41.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Simplificar exportações em PDF ou SVG
Versões anteriores do QGIS frequentemente geravam saídas em PDF (ou SVG) ENORMES, pois essas saídas incluíam muitos vértices redundantes que não eram perceptivelmente diferentes no DPI de exportação. Agora, por padrão, aplicamos uma simplificação ao gravar arquivos PDF ou SVG, fazendo com que as geometrias sejam simplificadas e removendo automaticamente quaisquer vértices redundantes (p.ex., se o DPI de exportação for 300 dpi, os vértices com diferença menor que 1/600 de polegada entre si serão removidos).

Esta nova configuração, \"Simplificar geometrias para reduzir o tamanho do arquivo de saída\", está exposta nas caixas de diálogo de configurações de exportação de SVG ou PDF exibidas ao exportar um layout/atlas/relatório para PDF ou SVG.

Chega de tamanhos de arquivos de exportação absurdamente complexos e grandes para seus layouts de impressão do QGIS! Além dos problemas de tamanho de arquivo, eles também causam problemas ao tentar carregar em outros aplicativos, p.ex., Inkscape, que engasga com o enorme número de vértices e fica extremamente lento... caramba!

![image26](images/entries/7eea84e316a148c6872369d3df5fb63a6bc2f043.webp)

Este recurso foi financiado pelo grupo de exportação GeoPDF: Land Vorarlberg; Cantons of Zug, Thurgovia e Neuchâtel; Cidades de Vienna e Dornbirn; Biodiversity Information Service for Powys & Brecon Beacons National Park

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Exportações em camadas SVG aprimoradas
O feedback dos usuários nos disse que a forma como criávamos arquivos SVG em camadas em lançamentos anteriores era frustrante de usar. Portanto, no QGIS 3.10, remodelamos este recurso e agora os nomes das camadas SVG corresponderão aos nomes das camadas do QGIS, tornando muito mais fácil para os designers entenderem o conteúdo do documento! Leia mais sobre este e recursos relacionados [aqui](https://north-road.com/2019/09/03/qgis-3-10-loves-geopdf/).

![image27](images/entries/dac35ad47f56dd24456df6d318359a0d70efeb15.webp)

Este recurso foi financiado pelo grupo de exportação GeoPDF

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Indicador de atualização do mapa de layout
Em lançamentos anteriores do QGIS, não havia como saber se a atualização de um mapa havia terminado dentro de uma janela de designer de layout de impressão do QGIS. Portanto, adicionamos um novo indicador na barra de status que mostra sempre que há uma atualização ocorrendo em segundo plano. Chega de confusão para o usuário!

![image28](images/entries/8c6426a723b9fdc1cead1949f3304db4763ecb9c.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Exportação GeoPDF
Se você exportar PDFs do QGIS agora, há uma opção para exportá-lo como GeoPDF. Se você abrir este PDF com um visualizador de PDF compatível, poderá alternar camadas entre ligadas e desligadas, deslocar e aplicar zoom ao redor do PDF e interrogar feições de forma interativa! Além disso, você pode reimportar esses documentos GeoPDF de volta para o QGIS como camadas vetoriais e ver todas as feições em suas localizações originais e com seus valores de atributos originais.

A exportação GeoPDF está disponível para layouts de impressão ou exportações da tela do mapa. Adicionamos muita flexibilidade a esta nova opção, p.ex., com opções para controlar quais camadas serão exportadas como camadas interativas. Você pode até escolher exportar vários temas de mapa em um único documento GeoPDF, para que seus leitores possam alternar interativamente entre esses temas! (Uau!)

Observe que a exportação GeoPDF requer uma compilação do QGIS baseada no GDAL 3.0 ou posterior.

Leia mais em [QGIS 3.10 Loves GeoPdf](https://north-road.com/2019/09/03/qgis-3-10-loves-geopdf/)

![image29](images/entries/9f73cce9c3f3ff81c6b66adab654ff4e23524ae1.webp)

Este recurso foi financiado pelo grupo de exportação GeoPDF: Land Vorarlberg; Cantons of Zug, Thurgovia e Neuchâtel; Cidades de Vienna e Dornbirn; Biodiversity Information Service for Powys & Brecon Beacons National Park

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Propriedades de grade de controle definidas por dados
Adicionamos controle definido por dados sobre as grades de mapa do layout, para fornecer flexibilidade extra na aparência e no comportamento dessas grades, e para permitir que você crie modelos de layout e atlas com grades que respondam dinamicamente a alterações na escala do mapa.

Agora, você pode definir o controle definido por dados para:
- estado de ativação da grade
- intervalos x/y da grade
- deslocamentos x/y da grade
- tamanho e margem da moldura da grade
- distâncias da anotação em relação à moldura da grade
- tamanho da cruz da grade
- espessura da linha da moldura da grade

![image30](images/entries/e219a18e997a6506314c1777c94050bf4a69cf9b.webp)

Este recurso foi financiado por  Andreas Neumann

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Tamanhos dinâmicos de segmentos de grade
Assim como a configuração existente da barra de escala com o mesmo nome, esta nova configuração permite que você defina um intervalo baseado no tamanho da página para os intervalos da grade do mapa. O intervalo da grade será calculado dinamicamente com base na extensão e na escala do mapa para escolher o maior intervalo "agradável" possível, resultando em tamanhos de grade dentro do intervalo desejado.

Essa alteração torna possível criar layouts e modelos de layout com grades que respondem elegantemente a uma ampla gama de escalas de mapas!

![image31](images/entries/245ada907ba2e14ad291dae54b93adb327b64225.webp)

Este recurso foi financiado por  Andreas Neumann

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Favoritos espaciais para mapas de layout
Outro recurso muito solicitado que implementamos para o QGIS 3.10 é um novo botão na barra de ferramentas de propriedades do item de mapa de layout, que permite definir diretamente um item de mapa para a extensão de um favorito espacial!

![image32](images/entries/4b8ed681a38435a2f0bf299fd28f299e2873848c.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Expressões
### Expressões
- **attributes()**: retorna um mapa contendo todos os atributos de uma feição, com os nomes dos campos como chaves do mapa. Agora temos suporte flexível e robusto para trabalhar com valores de mapa em expressões, permitindo a conversão rápida de todos os atributos de feição em um mapa para uso com essas funções úteis!
- Novos parâmetros opcionais "format" foram adicionados às funções **to_date**, **to_datetime** e **to_time**
- | **collect_geometries**: esta nova função coleta um conjunto de geometrias em um objeto de geometria de multi-partes. As partes da geometria podem ser especificadas como argumentos separados para a função ou (de forma mais flexível), como uma matriz de partes da geometria. Esta função permite que as geometrias sejam geradas usando abordagens baseadas em iteradores, como a transformação de uma matriz gerada usando generate_series, por exemplo: | `collect_geometries( array_foreach( generate_series( 0, 330, 30), project($geometry, .2, radians(@element)) ) )` | Produz um belo efeito radial de pontos ao redor da feição de ponto central quando usado como um gerador de geometria MultiPoint
- Uma nova variante da função de expressão **make_line** que aceita uma matriz de pontos. Isso permite a criação de linhas a partir de números variáveis de pontos e a partir de sequências de agregações/sequências geradas dinamicamente.

## Digitalização
### Recurso: Suporte a carimbo de data/hora de GPS
Reformulamos a funcionalidade existente baseada em GPS no QGIS 3.10, adicionando novas opções para recuperar e armazenar automaticamente carimbos de data/hora de GPS junto com feições baseadas em GPS.

Este recurso foi financiado por [NIWA](https://niwa.co.nz/)

Este recurso foi desenvolvido por [Alessandro Pasotti (North Road)](http://north-road.com)
### Recurso: Exceções de buracos permitidos
No QGIS 3.4 introduzimos a capacidade de configurar camadas do QGIS para executar verificações topológicas em cada operação de salvamento. Para o 3.10, adicionamos uma nova opção à verificação de "buracos" que permite marcar ativamente alguns buracos como permitidos. Essas exceções serão salvas em uma camada separada e configurável. Sempre que um buraco for detectado, você terá a possibilidade de corrigi-lo ou adicioná-lo às exceções permitidas com o pressionar de um botão.

![image33](images/entries/4a7b306942755ac96cfa9bc97abbfd7815d17ad4.webp)

Este recurso foi financiado por [Kanton Solothurn](https://so.ch/verwaltung/bau-und-justizdepartement/amt-fuer-geoinformation/)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Gestão de dados
### Recurso: Chaves estrangeiras compostas
No QGIS 3.10, adicionamos a possibilidade de criar relacionamentos de camada que utilizam chaves estrangeiras compostas. O QGIS agora oferece suporte total à edição de feições pai e filho que estão vinculadas a mais de um atributo. Essa funcionalidade é acessada na aba Propriedades do Projeto -\> Relações.

![image34](images/entries/6b2177a5781bc2d5cdfb63f121501a734897e4a1.webp)

Este recurso foi financiado por [California Geological Survey](https://www.conservation.ca.gov/cgs)

Este recurso foi desenvolvido por [OPENGIS.ch](https://www.opengis.ch)
### Recurso: Adicionar dependências de dados circulares
Já teve problemas com a aderência ao editar uma feição que é modificada por outra pessoa (ou um gatilho de banco de dados indesejado)? As dependências de dados permitem atualizar o conteúdo das camadas dependentes quando os dados são alterados. Melhoramos o suporte a dependências no QGIS permitindo atualizar a própria camada modificada, o que é uma espécie de dependência circular (uma camada de pontos e uma camada de linhas dependendo uma da outra, por exemplo). Chega de aderência em feições fantasmas!

Mais informações no [pull request](https://github.com/qgis/QGIS/pull/30947)

![image35](images/entries/3b93e7b25eef3e3f149ba8db022e467258a74116.webp)

Este recurso foi financiado por [QGIS.org](https://qgis.org)

Este recurso foi desenvolvido por [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
## Formulários e Widgets
### Recurso: Atualizar elementos dependentes em tempo real
Atualiza os valores dos elementos em tempo real ao editar os campos referenciados. Quando o elemento A contém um valor padrão dependendo do elemento B, ele é atualizado assim que o elemento B é editado.

![image36](images/entries/0f24e8e2746cb4b7890d015c2ae476f1f1bf96ef.webp)

Este recurso foi financiado por [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Este recurso foi desenvolvido por [David Signer (OPENGIS.ch)](http://www.opengis.ch)
## Ferramenta de anáilise
### Recurso: Expressões de filtro armazenadas para tabelas de atributos
Embora versões anteriores do QGIS permitissem filtrar tabelas de atributos usando uma expressão personalizada, essas expressões eram perdidas sempre que a tabela de atributos era fechada. Agora, adicionamos a capacidade de armazenar e gerenciar seus filtros de expressão personalizados no diálogo da tabela de atributos. Agora você pode criar sua própria coleção pessoal de filtros úteis, que estarão sempre disponíveis para reutilização com alguns cliques simples do mouse!

![image37](images/entries/d6791d32d649fdc3b2e86aa257a33796391e13e0.webp)

Este recurso foi financiado por [Kanton Schaffhausen](https://sh.ch/CMS/Webseite/Kanton-Schaffhausen/Beh-rde/Verwaltung/Volkswirtschaftsdepartement/Amt-f-r-Geoinformation-3854-DE.html)

Este recurso foi desenvolvido por [David Signer (OPENGIS.ch)](https://www.opengis.ch)
### Recurso: Novos operadores para a Calculadora Raster
Você pede, nós ouvimos: `abs`, `min` e `max` agora estão disponíveis na interface de usuário da Calculadora Raster!

![image38](images/entries/8a0081e087a6f9ff9180615f34bb56ea6dccc649.webp)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.qcooperative.net)
## Processamento
### Recurso: Novo algoritmo "Ponto para camada"
Este algoritmo cria uma nova camada vetorial que contém uma única feição com geometria correspondente a um parâmetro de ponto. Ele pode ser usado em modelos para converter uma entrada de ponto em uma camada, que pode então ser usada por outros algoritmos que exigem uma entrada baseada em camada.

![image39](images/entries/9f61759f0b8d6a61ea070a5328c4f641c582778e.webp)

Este recurso foi desenvolvido por Olivier Dalang
### Recurso: Parâmetros de modelo avançados
Ao criar entradas para um modelo do Processamento, agora você pode marcar esses parâmetros de entrada como opções "Avançadas". (Os parâmetros avançados são ocultados por padrão quando os usuários executam seu modelo por meio da caixa de ferramentas de Processamento)

![image40](images/entries/d9224e26da62b092d56fd091195942d4142e9bd7.webp)

Este recurso foi desenvolvido por Alex Bruy
### Recurso: Todos os algoritmos baseados em GDAL agora oferecem suporte a "parâmetros adicionais" de forma livre
Adicionamos um parâmetro opcional "Parâmetros adicionais de linha de comando" a todos os algoritmos GDAL, útil para casos em que você precisa passar argumento(s) de linha de comando específico(s) que não está(ão) exposto(s) na interface de usuário do algoritmo.

![image41](images/entries/18f42d184246ed167be10dee72f5000671d7ac01.webp)

Este recurso foi desenvolvido por Alex Bruy
### Recurso: Tamanho do metatela para blocos XYZ
Agora você pode especificar um tamanho personalizado de metatela ao gerar blocos XYZ. Valores maiores podem acelerar a renderização dos blocos e fornecer melhor rotulagem (menos lacunas sem rótulos), ao custo de usar mais memória.

![image42](images/entries/471f15d2616ffc1531c8eef95d4d8ed87d161998.webp)

Esta funcionalidade foi desenvolvida por Martin Dobias
### Recurso: Novo tipo de parâmetro para cores
O QGIS 3.10 traz um novo tipo de parâmetro para uso em modelos e scripts de Processamento, o que permite aos usuários escolher um valor de cor. Útil para quaisquer modelos e algoritmos que exijam um valor de cor como entrada!

![image43](images/entries/87cae0401b93aa308c156a615e63a71e98d25980.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Novo algoritmo "Criar banco de dados de estilo a partir do projeto"
Este algoritmo extrai todos os objetos de estilo (símbolos, gradientes de cores, formatos de texto e configurações de etiquetas) de um projeto do QGIS e os armazena em um novo banco de dados XML de estilo, que pode então ser gerenciado e importado por meio do diálogo Gerenciador de Estilos.

![image44](images/entries/8d6075eb1c4fc38b76f9761836048e940be408f8.webp)

Este recurso foi financiado por [SMEC/SJ](https://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Filtro de arquivo e valores padrão para entradas de arquivo e pasta em modelos
Para entradas de arquivo ou pasta nos modelos de Processamento, adicionamos uma nova configuração de filtro de arquivo (com alguns formatos de arquivo padrão disponíveis como uma predefinição opcional) e agora permitimos que você defina um valor padrão para essas entradas.

![image45](images/entries/94fe90f54308a81c5f031066c132e1ad5e8e6ac2.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Novo algoritmo "Combinar bancos de dados de estilo"
O novo algoritmo "Combinar bancos de dados de estilo" combina vários bancos de dados de estilo do QGIS em um único banco de dados de estilo de saída. Se algum símbolo existir com nomes duplicados entre os diferentes bancos de dados de origem, eles serão renomeados para ter nomes únicos no banco de dados combinado de saída. Ele foi projetado para oferecer aos usuários uma maneira fácil de condensar vários bancos de dados de estilo separados em um único banco de dados unificado.

Funciona brilhantemente com resultados gerados pela execução de "Criar banco de dados de estilo a partir do projeto" em modo em lote!

![image46](images/entries/479f2a711f8c4b254e72348eda3c79187d4117f2.webp)

Este recurso foi financiado por [SMEC/SJ](https://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Gerar blocos XYZ usando múltiplos threads
O algoritmo existente Gerar blocos XYZ foi otimizado e agora pode gerar blocos usando múltiplos threads de processamento.

![image47](images/entries/60aac076d447f244dd232a8e8766a109032a9540.webp)

Este recurso foi desenvolvido por Isghj5
### Recurso: Novos algoritmos para exportar e importar favoritos para/de camadas de mapa
Para complementar a reformulação dos favoritos espaciais no QGIS 3.10, adicionamos novos algoritmos de Processamento que permitem criar vários novos favoritos correspondentes às feições de uma camada, ou exportar extensões de favoritos espaciais existentes para uma nova Camada de polígono.

![image48](images/entries/d0471bc7ea65e476537c8828a7850a64ca9120ef.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Novo algoritmo "Dividir feições por caractere"
Este novo algoritmo divide feições em várias feições de saída, dividindo o valor de um campo com um caractere especificado.

Por exemplo, se uma camada contiver feições com vários valores separados por vírgula contidos em um único campo, este algoritmo pode ser usado para dividir esses valores em várias feições de saída. As geometrias e outros atributos permanecem inalterados na saída.

Opcionalmente, a string separadora pode ser uma expressão regular para maior flexibilidade.

Este algoritmo foi projetado para uso em modelos que precisam processar arquivos de entrada com múltiplos valores concatenados em um único atributo, p.ex. geocodificação de uma tabela com strings de formato "endereço1,endereço2,endereço3".

![image49](images/entries/a0adf902641c8ace142d9749e632e114262342cd.webp)

Este recurso foi financiado por [SMEC/SJ](https://www.smec.com/en_au)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Novo algoritmo Subir ao longo da linha
Anteriormente disponível como um complemento, o algoritmo "Subir ao longo da linha" foi adicionado ao conjunto de ferramentas padrão do QGIS. Este algoritmo calcula as diferenças de altura acumuladas para linhas em uma Camada de linhas de entrada, calculadas usando os valores Z dos vértices da linha. Uma cópia da Camada de linhas de entrada é retornada com atributos adicionais para subida e descida acumuladas, bem como os valores Z mínimo e máximo para cada linha.

![image50](images/entries/1b68212fa4a991c79f7d352b5ee3798d0e9a10a3.webp)

Este recurso foi desenvolvido por [Håvard Tveite (NMBU) e Matteo Ghetta (Faunalia)](https://www.faunalia.eu)
### Recurso: Portar algoritmo Criar grade para C++
Portamos o algoritmo Criar grade de Python para C++ para acelerar o algoritmo. O algoritmo agora tem um desempenho muito mais rápido para você e também é capaz de criar grades vetoriais regulares de ponto\|linha\|retângulo\|losango\|hexágono em alta resolução em extensões enormes (p.ex. nações inteiras) em um tempo razoável.

![image51](images/entries/6ef35bc88e69aaf92f5f223249bf792ffd4d28d5.webp)

Este recurso foi financiado por [Clemens Raffler](https://twitter.com/root676)

Este recurso foi desenvolvido por [Clemens Raffler](https://github.com/root676)
## Navegador
### Recurso: Extrair símbolos de projetos do QGIS dentro do navegador
O painel de navegação do QGIS continua ficando cada vez mais poderoso! No 3.10, adicionamos uma nova opção ao clicar com o botão direito em um projeto do QGIS dentro do navegador: "Extrair símbolos". Selecionar esta opção abre um diálogo de gerenciador de estilos mostrando todos os símbolos, gradientes de cores, formatos de texto e configurações de etiquetas do projeto selecionado, permitindo que você navegue e exporte facilmente estes símbolos.

![image52](images/entries/4c9dd54203cbce44f91e85ed1ff01f1cbb4a40c5.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
## Geral
### Recurso: Mostrar itens de notícias na página de boas-vindas
Um feed de notícias curadas do QGIS agora é exibido na página de boas-vindas. Isso finalmente nos dá um canal direto para enviar notícias do projeto para TODOS os nossos usuários! Espere ver muitas notícias, dicas e eventos interessantes do QGIS chegando até você!

![image53](images/entries/d3822539302bcd15ae05ef697abafaa1aa5c3ae4.webp)

Este recurso foi financiado por QGIS.org

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Unidades de milirradiadores (definição do SI) e mil (OTAN)
O QGIS 3.10 permite que você meça ângulos em duas novas unidades, milirradiadores (definição do SI) e unidades mil (OTAN).

![image54](images/entries/f208b7c32bfe608a448dc2e9359de20e3e4397dd.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Filtragem do diálogo de Personalização da Interface
Adicionamos uma nova caixa de "pesquisa" ao diálogo Personalização da Interface, o que permite filtrar os elementos e encontrar facilmente o elemento que você está tentando personalizar...

![image55](images/entries/57f395b303ba963e67242e0f2cfe7104e61f2ad0.webp)

Este recurso foi desenvolvido por DelazJ
### Recurso: Correção automática aprimorada de camadas quebradas
Quando o caminho de uma camada é corrigido em um projeto, o QGIS 3.10 varrerá automaticamente todos os outros caminhos quebrados e tentará corrigir automaticamente quaisquer outros que também estivessem apontando para o mesmo caminho de arquivo quebrado original. Qualquer alteração que acelere a correção de caminhos de camadas quebradas é bem-vinda em nossa opinião!

![image56](images/entries/0119e6f0b3d950d613d224d7bbd53a38575b3579.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Favoritos espaciais turbinados!
Reformulamos totalmente como os favoritos espaciais são expostos e gerenciados no QGIS 3.10. Os favoritos espaciais agora são mostrados no painel de navegação e podem ser reagrupados em pastas personalizadas e categorizadas. Isso oferece uma maneira muito mais fácil de navegar e gerenciar seus favoritos.

Também adicionamos um novo diálogo de editor de favoritos, que possui um elemento de extensão que facilita muito a edição de favoritos.

Os favoritos agora também podem ser arrastados e soltos nas telas, permitindo que telas secundárias deem zoom em um favorito específico. Isso permite que os favoritos funcionem bem em projetos com várias telas, já que você pode soltá-los em uma tela específica para aplicar o zoom.

![image57](images/entries/8329961bfa04631c5a970888f9a21bad66ddc6fa.webp)

Este recurso foi desenvolvido por Mathieu Pellerin, Nyall Dawson
### Recurso: Ação "Resselecionar feições" no menu Edição -> Selecionar
Já passou 10 minutos criando meticulosamente uma seleção interativa de feições, apenas para cancelar a seleção de todas elas acidentalmente por meio de um clique de mouse perdido? Se sim, este recurso foi feito sob medida para você! Agora, você pode restaurar a seleção de uma camada após uma operação de limpeza de seleção por meio da nova opção "Resselecionar feições" no menu Edição.

![image58](images/entries/e1234a3ca30866b91f64f97b83fdf0fb90838cb6.webp)

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Paralelizar a construção do índice de aderência
A ideia foi paralelizar para cada camada o cálculo do cache de aderência (sequencial no momento) e torná-lo não bloqueante. Como consequência, ainda é possível usar o QGIS mesmo se o cache de aderência estiver sendo construído no momento. O usuário pode, por exemplo, começar a editar o nó enquanto a construção do cache de aderência estiver em andamento.

Este recurso foi desenvolvido por Oslandia
### Recurso: Modelos para projetos do QGIS
O QGIS 3.10 inclui a capacidade de usar diretamente modelos de projeto a partir da página de boas-vindas. Além disso, agora você pode distribuir modelos de projeto para toda a sua organização colocando-os em uma pasta do sistema, ao lado da possibilidade já existente de colocá-los em uma pasta de perfil de usuário.

![image59](images/entries/5adaa5a973e0b232bae3a8dbab8739c8887ac70e.webp)

Este recurso foi financiado por [O Projeto QGIS](https://www.qgis.org)

Este recurso foi desenvolvido por [Matthias Kuhn (OPENGIS.ch)](https://www.opengis.ch)
## Provedores de dados
### Recurso: Suporte de leitura e escrita para .shz e .shp.zip
Para compilações do QGIS baseadas no GDAL 3.1, agora você pode abrir e editar shapefiles compactados em ZIP de camada única (.shz) ou de várias camadas (.shp.zip). Independentemente de onde você esteja na batalha entre Shapefile e GeoPackage, você receberá de braços abertos esta capacidade de organizar suas pastas e armazenar shapefiles como um único arquivo!

Este recurso foi desenvolvido pela Even Rouault
### Recurso: Autenticação do provedor Oracle
Atualizamos o provedor de banco de dados Oracle para adicionar suporte total ao sistema de autenticação integrado do QGIS.

Este recurso foi desenvolvido por Jürgen Fischer
### Recurso: Suporte a raster PostGIS aprimorado
As camadas raster do PostGIS agora são mostradas no painel de navegação e no diálogo Gerenciador de Fonte de Dados, permitindo que você gerencie e adicione facilmente essas camadas aos seus projetos. Atualmente, apenas o suporte a leitura pelo navegador é compatível — você não pode arrastar rasters para um banco de dados PostGIS usando o navegador.

Este recurso foi desenvolvido por Alessandro Pasotti
### Recurso: Oracle - Suporte a transações de banco de dados
Para a versão 3.10, aprimoramos o provedor de banco de dados Oracle e adicionamos suporte para editar camadas por meio de transações.

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Recurso: Dimensões Z/M em camadas de texto delimitado
Adicionamos suporte opcional para campos Z e M ao provedor de texto delimitado do QGIS, permitindo criar camadas habilitadas para Z ou M diretamente de arquivos CSV.

![image60](images/entries/bfaa5fc4c03d27e5345475172f5e7bdb20a4f6ff.webp)

Esta funcionalidade foi desenvolvida por [Mathieu Pellerin](http://www.imhere-asia.com/)
### Recurso: Provedores de dados estáticos
Um enorme trabalho nos bastidores que concluímos para o QGIS 3.10 é a refatoração da infraestrutura do provedor. Agora, os provedores permitem links dinâmicos e estáticos. Este foi um pré-requisito para poder construir bibliotecas do QGIS em plataformas que não suportam links dinâmicos (iOS), e permite que ferramentas baseadas no QGIS, como o aplicativo de coleta de dados Input, sejam distribuídas para dispositivos baseados em iOS!

Este recurso foi financiado por [Lutra Consulting Ltd.](http://www.lutraconsulting.co.uk)

Este recurso foi desenvolvido por [Peter Petrik, Martin Dobias](http://www.lutraconsulting.co.uk/about)
## QGIS Server
### Recurso: Usando SVG no QGIS Server
Versões anteriores do QGIS Server tinham problemas de renderização quando arquivos SVG remotos eram usados em um projeto (p.ex., aqueles hospedados via servidores http externos). Melhoramos a forma como o QGIS Server busca esses recursos, e agora é possível usar caminhos SVG remotos em suas camadas e publicá-los como WMS sem problemas de renderização no QGIS Server.

![image61](images/entries/71d731c71f864fcb542f2f7ec52c68e4c03068d3.webp)

Este recurso foi financiado por [Ifremer](https://sextant.ifremer.fr/)

Este recurso foi desenvolvido por [René-Luc D\'Hont (3Liz)](https://www.3liz.com/)
### Recurso: Dimensão WMS
No QGIS 3.10, um servidor WMS pode fornecer suporte a vários tipos de dimensões, como tempo, elevação ou outros tipos de dimensões. A dimensão deve ser definida no nível da camada e pode ser usada pelo cliente WMS para filtrar as informações solicitadas. O WMS Time faz parte da dimensão WMS.

![image62](images/entries/45744c5a4a4c94e1c71a91bcfa7b672333002e75.webp)

Este recurso foi financiado por [Ifremer](https://sextant.ifremer.fr/)

Este recurso foi desenvolvido por [René-Luc D\'Hont (3Liz)](https://www.3liz.com/)
### Recurso: Suporte ao Server OAPIF (também conhecido como WFS3)
O QGIS 3.10 Server é um dos primeiros servidores geoespaciais que suporta o novo padrão [OGC API - Features - Part 1: Core](http://docs.opengeospatial.org/is/17-069r3/17-069r3.html) (também conhecido como WFS3)!

Esta é uma implementação completamente nova que fornece um serviço baseado em HTML e JSON para seus desenvolvimentos de mapeamento web, incluindo uma interface WebGIS simples que está disponível pronta para uso e é facilmente personalizável por meio de um sistema de modelo HTML.

Mais informações estão disponíveis na [documentação](https://docs.qgis.org/testing/en/docs/user_manual/working_with_ogc/server/services.html#wfs3-ogc-api-features)

![image63](images/entries/81af9beefcd8522ecc0f953b2a6b9b4895e35675.webp)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.qcooperative.net)
## Programabilidade
### Recurso: Nova classe QgsBookmarkManager
Vinculada a QgsProject e QgsApplication, esta nova classe fornece um método estável e suportado de gerenciamento de favoritos de projeto e globais (em vez da abordagem antiga não documentada e instável de manipular diretamente chaves de projeto ou um banco de dados SQLite). Agora seus complementos e scripts são capazes de ler, modificar e gerenciar favoritos espaciais!

Este recurso foi financiado por [North Road](http://north-road.com)

Este recurso foi desenvolvido por [Nyall Dawson (North Road)](http://north-road.com)
### Feição: Novo API para provedor de conexões do banco de dados
Graças ao financiamento do programa de subsídios do QGIS, agora você pode usar uma [nova API](https://github.com/qgis/QGIS/pull/31190) destinada a gerenciar conexões de banco de dados de maneira unificada. A nova API de conexão também fornece um conjunto de métodos úteis que podem ser usados por autores de complementos para acessar informações sobre tabelas, esquemas, etc., e para executar consultas SQL arbitrárias e retornar os resultados em uma matriz Python útil.

Este recurso foi financiado por QGIS

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.qcooperative.net)
## Correções Importantes
### Função: Correção de bugs por Alessandro Pasotti
| Título do bug | Problemas de URL (se relatados) | URL PR ou commit | PR de backport ou commit 3.4 |
| --- | --- | --- | --- |
| Interrupção ao excluir itens do layout de impressão | [#31549](https://github.com/qgis/QGIS/issues/31549) |  |  |
| Erro em Python no DB Manager | [#31457](https://github.com/qgis/QGIS/issues/31457) |  |  |
| QGIS 3.4.11: Clicar em uma URL de PDF na resposta de GetFeatureInfo gera erro | [#31542](https://github.com/qgis/QGIS/issues/31542) | Já corrigido (por mim) no 3.8 e Master |  |
| Arquivo de monitoramento não adiciona novas colunas | [#31452](https://github.com/qgis/QGIS/issues/31452) |  |  |
| Perda do fundo de rótulos de projeto/estilo mais antigo | [#31427](https://github.com/qgis/QGIS/issues/31427) | [PR #3164](https://github.com/qgis/QGIS/pull/31647) |  |
| O diálogo \"Formatos de texto\" exibe propriedades de buffer modificáveis enquanto o \"desenhar buffer de texto\" está desmarcado | [#31428](https://github.com/qgis/QGIS/issues/31428) | [PR #3173](https://github.com/qgis/QGIS/pull/31734) |  |
| O elemento da aba simbologia não expande horizontalmente na extensão do diálogo de propriedades da camada | [#31449](https://github.com/qgis/QGIS/issues/31449) | [PR #3166](https://github.com/qgis/QGIS/pull/31665) |  |
| Arquivo de monitoramento não adiciona novas colunas | [#31452](https://github.com/qgis/QGIS/issues/31452) |  |  |
| Não relatado, mas relacionado a #31452 | [PR #3168](https://github.com/qgis/QGIS/pull/31688) |  |  |
| Incapaz de adicionar serviço WMS no QGIS, a mesma URL funciona em outros clientes | [#31661](https://github.com/qgis/QGIS/issues/31661) |  |  |
| QGIS Server - Download de recursos falhou: Falha no handshake SSL | [#31675](https://github.com/qgis/QGIS/issues/31675) |  |  |
| aparente regressão na calculadora raster multiplicando condicionais | [#31193](https://github.com/qgis/QGIS/issues/31193) | [PR #3169](https://github.com/qgis/QGIS/pull/31690) |  |
| Ações de navegador GPKG corrompidas | [#31730](https://github.com/qgis/QGIS/issues/31730) | [PR #3173](https://github.com/qgis/QGIS/pull/31731) |  |
| Redimensionar o diálogo do gerenciador de fontes de dados falha ao redimensionar painéis sem foco | [#31732](https://github.com/qgis/QGIS/issues/31732) | [PR #3174](https://github.com/qgis/QGIS/pull/31741) |  |
| Processamento in-place de multipartes para partes simples não lida com restrições únicas | [#31634](https://github.com/qgis/QGIS/issues/31634) | [PR #3175](https://github.com/qgis/QGIS/pull/31750) | [PR #3181](https://github.com/qgis/QGIS/pull/31810) |
| interrupção ao adicionar legenda via python | [#31713](https://github.com/qgis/QGIS/issues/31713) |  |  |
| Interface: A legenda não é atualizada após a atualização dos limites de classificação | [#31643](https://github.com/qgis/QGIS/issues/31643) | Não afetado | [PR #3183](https://github.com/qgis/QGIS/pull/31834) |
| Interface: Mensagem de erro da camada PostGIS não é útil, desaparece e não deveria acontecer | [#31799](https://github.com/qgis/QGIS/issues/31799) | [PR #3184](https://github.com/qgis/QGIS/pull/31841) |  |
| Server GetLegendGraphics contextual (BBOX) falha se nenhuma LARGURA e ALTURA forem fornecidas | [#31846](https://github.com/qgis/QGIS/issues/31846) | [PR #3186](https://github.com/qgis/QGIS/pull/31865) | [PR #3188](https://github.com/qgis/QGIS/pull/31882) |
| interrupção em estender/aparar | [#31864](https://github.com/qgis/QGIS/issues/31864) |  |  |
| Interface: qualquer clique no controle de número de classes aciona duas vezes | [#31635](https://github.com/qgis/QGIS/issues/31635) | [PR #3187](https://github.com/qgis/QGIS/pull/31871) |  |
| O projeto GPKG não é marcado como modificado após ser excluído do armazenamento | [#30550](https://github.com/qgis/QGIS/issues/30550) | [PR #3187](https://github.com/qgis/QGIS/pull/31876) |  |
| Corrigir problema não relatado com a conversão de QVariantList para JSON em QgsJsonUtils | não relatado | [PR #3192](https://github.com/qgis/QGIS/pull/31920) |  |
| Interrupção ao adicionar WMS | [#31927](https://github.com/qgis/QGIS/issues/31927) | [#31927](https://github.com/qgis/QGIS/issues/31927) | [PR #3197](https://github.com/qgis/QGIS/pull/31979) |
| Mudança de sinal na calculadora raster não funciona quando o OpenCL está ativado | [#32023](https://github.com/qgis/QGIS/issues/32023) | [PR #3202](https://github.com/qgis/QGIS/pull/32026) |  |
| Unidades de mapa de aderência sempre mostram \"metros\" mesmo quando o projeto está em unidades diferentes | [#31961](https://github.com/qgis/QGIS/issues/31961) | [PR #3201](https://github.com/qgis/QGIS/pull/32018) |  |
| Calculadora Raster do QGIS gera saídas de rasters contendo apenas nodata | [#32025](https://github.com/qgis/QGIS/issues/32025) | [PR #3202](https://github.com/qgis/QGIS/pull/32026) |  |
| Problema ao abrir projetos do PostgreSQL | [#32050](https://github.com/qgis/QGIS/issues/32050) | [PR #3206](https://github.com/qgis/QGIS/pull/32062) |  |
| GetLegendGraphic mostra todos os símbolos idênticos para legenda baseada em conteúdo | [#32020](https://github.com/qgis/QGIS/issues/32020) |  |  |
| O WFS não reconhece a string outputFormat GeoJSON anunciada | [#32065](https://github.com/qgis/QGIS/issues/32065) | [PR #3210](https://github.com/qgis/QGIS/pull/32106) |  |
| falha ao criar índices no geopackage (QGIS 3.8.3) | [#32094](https://github.com/qgis/QGIS/issues/32094) |  |  |
| A opção de importação do DB Manager \"Criar geometrias de parte única em vez de multi-partes\" está quebrada | [#32089](https://github.com/qgis/QGIS/issues/32089) | [PR #3210](https://github.com/qgis/QGIS/pull/32108) |  |
| GetLegendGraphic mostra todos os símbolos idênticos para legenda baseada em conteúdo | [#32020](https://github.com/qgis/QGIS/issues/32020) | [PR #3212](https://github.com/qgis/QGIS/pull/32120) |  |
| Problema na legenda contextual do WFS quando o SRC da tela é diferente do SRC da camada | não relatado | [PR #3212](https://github.com/qgis/QGIS/pull/32120) |  |
| PostGIS/geojson: Não é possível inserir números negativos em campos int | [#32149](https://github.com/qgis/QGIS/issues/32149) | [PR #3216](https://github.com/qgis/QGIS/pull/32161) |  |
| A aba de informações nas propriedades da camada WMS não responde se um serviço WMS contém muitas camadas | [#32213](https://github.com/qgis/QGIS/issues/32213) | [PR #3226](https://github.com/qgis/QGIS/pull/32269) |  |
| IU de fonte de dados - Comentários multilinha da tabela do PostgreSQL tornam a tabela da grade difícil de ler | [#32257](https://github.com/qgis/QGIS/issues/32257) | [PR #3233](https://github.com/qgis/QGIS/pull/32336) |  |
| Mais desreferências de ponteiro nulo quando os complementos estão desativados | [#32347](https://github.com/qgis/QGIS/issues/32347) | [PR #3235](https://github.com/qgis/QGIS/pull/32351) |  |
| desreferências de ponteiro nulo quando os complementos estão desativados | [#32338](https://github.com/qgis/QGIS/issues/32338) | [PR #3234](https://github.com/qgis/QGIS/pull/32345) |  |
| \"Mesclar feições\" e \"mesclar atributos de feição\" estão com funções numéricas quebradas | [PR #3236](https://github.com/qgis/QGIS/pull/32360) | [PR #3236](https://github.com/qgis/QGIS/pull/32360) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://www.itopen.it/)
### Recurso: Correção de bugs por Alexander Bruy
| Título do bug | Problemas de URL (se relatados) | URL PR ou commit | PR de backport ou commit 3.4 |
| --- | --- | --- | --- |
| Scripts GDAL no Processamento precisam de aspas nos nomes dos atributos | [#30878](https://github.com/qgis/QGIS/issues/30878) | [PR #3171](https://github.com/qgis/QGIS/pull/31712) | [PR #3171](https://github.com/qgis/QGIS/pull/31717) |
| Algoritmos GDAL de Processamento não manipulam corretamente as camadas de entrada WFS | [#29663](https://github.com/qgis/QGIS/issues/29663) | [PR #3173](https://github.com/qgis/QGIS/pull/31735) |  |
| Arquivos shp em arquivos zip não podem ser usados no Processamento com provedores de terceiros (SAGA, GRASS\...) | [#29001](https://github.com/qgis/QGIS/issues/29001) | [PR #3174](https://github.com/qgis/QGIS/pull/31744) | [PR #3178](https://github.com/qgis/QGIS/pull/31787) |
| Não é possível alternar o uso de feições selecionadas na caixa combinada de camadas do Processamento | [#30636](https://github.com/qgis/QGIS/issues/30636) | [PR #3173](https://github.com/qgis/QGIS/pull/31739) |  |
| A conexão com o banco de dados postgis falha em \"Camada - Adicionar camada Postgis\" em bancos de dados com nomes de tabela estranhos | [#27040](https://github.com/qgis/QGIS/issues/27040) | [PR #3176](https://github.com/qgis/QGIS/pull/31763) |  |
| GRASS v.build.polylines não funciona no Qgis 3.4.10 | [#31037](https://github.com/qgis/QGIS/issues/31037) |  |  |
| Algoritmos de Processamento escritos com o decorador \@alg não recebem o ícone de engrenagem | [#31252](https://github.com/qgis/QGIS/issues/31252) | [PR #3188](https://github.com/qgis/QGIS/pull/31887) |  |
| v.drape - sem exportação 25D com formato SpatiaLite | [#30066](https://github.com/qgis/QGIS/issues/30066) |  |  |
| A URL do serviço não pode incluir parâmetros de consulta personalizados | [#26761](https://github.com/qgis/QGIS/issues/26761) |  |  |
| Processamento: erro do python na inicialização | [#29535](https://github.com/qgis/QGIS/issues/29535) |  |  |
| Salvar a saída do algoritmo Empacotar Camadas do Processamento para a saída temporária padrão não deixa nenhum resultado | [#30535](https://github.com/qgis/QGIS/issues/30535) |  |  |
| \[Georreferenciador\] O script GDAL não define o SR de destino | [#31353](https://github.com/qgis/QGIS/issues/31353) | [PR #3189](https://github.com/qgis/QGIS/pull/31898) |  |
| O Processamento \"Construir vetor virtual\" agora falha em determinados casos | [#29336](https://github.com/qgis/QGIS/issues/29336) | [PR #3190](https://github.com/qgis/QGIS/pull/31901) |  |
| Problema não relatado com importação perdida no diálogo de algoritmos de Processamento | não relatado | [PR #3190](https://github.com/qgis/QGIS/pull/31902) |  |
| db manager: erro do python ao clicar em \"editar tabela\" se a tabela for um raster do postgis | [#30214](https://github.com/qgis/QGIS/issues/30214) | [PR #3190](https://github.com/qgis/QGIS/pull/31904) |  |
| DB Manager: Renomear uma coluna de geometria do PostGIS faz com que ela perca seu tipo de geometria e SRS | [#27613](https://github.com/qgis/QGIS/issues/27613) | [PR #3192](https://github.com/qgis/QGIS/pull/31929) |  |
| O Georreferenciador exibe incorretamente a última imagem quando reaberto | [#26700](https://github.com/qgis/QGIS/issues/26700) | [PR #3193](https://github.com/qgis/QGIS/pull/31932) |  |
| DB Manager: O diálogo Criar Camada deve ser fechado ou limpo assim que a nova camada for gerada | [#25535](https://github.com/qgis/QGIS/issues/25535) | [PR #3195](https://github.com/qgis/QGIS/pull/31956) |  |
| \[Vetor Salvar Como\...\] A extensão não é substituída no nome do arquivo ao alternar o formato | [#26054](https://github.com/qgis/QGIS/issues/26054) | [PR #3196](https://github.com/qgis/QGIS/pull/31960) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Esse recurso foi desenvolvido por Alexander Bruy
### Recurso: Correção de bugs por Peter Petrik
| Título do bug | Problemas de URL (se relatados) | URL PR ou commit | PR de backport ou commit 3.4 |
| --- | --- | --- | --- |
| Interrupção reproduzível: recuperando a instância QgsHighlight armazenada como uma propriedade de elemento | [#30766](https://github.com/qgis/QGIS/issues/30766) | [PR #3173](https://github.com/qgis/QGIS/pull/31733) | [PR #3197](https://github.com/qgis/QGIS/pull/31977) |
| Estilização de camada Camada de malha não responde à alteração do Gradiente de cores (pela primeira vez) | [#29188](https://github.com/qgis/QGIS/issues/29188) | [PR #3198](https://github.com/qgis/QGIS/pull/31981) |  |
| qgis interrompido ao fechar em QSortFilterProxyModel | [#31721](https://github.com/qgis/QGIS/issues/31721) |  |  |
| QGIS congela | [#29742](https://github.com/qgis/QGIS/issues/29742) |  |  |
| Interrupção ao tentar salvar um projeto | [#29896](https://github.com/qgis/QGIS/issues/29896) |  |  |
| Interrupção ao sair com a digitalização avançada ativa | [#29143](https://github.com/qgis/QGIS/issues/29143) |  |  |
| Renomear o aplicativo macOS causa erro de autenticação | [#32163](https://github.com/qgis/QGIS/issues/32163) |  |  |
| O QGIS não pode ser aberto após a atualização para o Mac OS Catalina | [#32167](https://github.com/qgis/QGIS/issues/32167) |  |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Peter Petrik](https://www.lutraconsulting.co.uk/)
### Função: Correção de bugs por Even Rouault
| Título do bug | Problemas de URL (se relatados) | URL PR ou commit | PR de backport ou commit 3.4 |
| --- | --- | --- | --- |
| Interrupção do QGIS master ao sair @ QgsCoordinateTransformPrivate::freeProj na plataforma Windows | [#31762](https://github.com/qgis/QGIS/issues/31762) | [PR #3176](https://github.com/qgis/QGIS/pull/31764) | [Commit 08bb3fe](https://github.com/qgis/QGIS/commit/08bb3fea3fc3f574755ecc0a7dc8381a9822e4cd) |
| Interrupção do QGIS master ao sair @ QgsCoordinateTransformPrivate::freeProj na plataforma Windows | [#31762](https://github.com/qgis/QGIS/issues/31762) | [PR #3184](https://github.com/qgis/QGIS/pull/31848) | [PR #3185](https://github.com/qgis/QGIS/pull/31850) |
| Remoção de viewparam KVP pelo QGIS WFS de Solicitações de Feição WFS | [#31026](https://github.com/qgis/QGIS/issues/31026) | [PR #3176](https://github.com/qgis/QGIS/pull/31765) | [PR #3188](https://github.com/qgis/QGIS/pull/31883) |
| Interrupção: clique com o botão direito na imagem -\>exportar -\>salvar como-\>\"salvar camada raster como\" | [#30937](https://github.com/qgis/QGIS/issues/30937) | [PR #3176](https://github.com/qgis/QGIS/pull/31766) | [PR #3178](https://github.com/qgis/QGIS/pull/31780) |
| interrupção na descoberta de relações para camadas do postgresql | [#31213](https://github.com/qgis/QGIS/issues/31213) | [PR #3176](https://github.com/qgis/QGIS/pull/31768) | [PR #3177](https://github.com/qgis/QGIS/pull/31779) |
| A exportação de raster como dados brutos para GeoPackage falha silenciosamente | [#30644](https://github.com/qgis/QGIS/issues/30644) | [PR #3177](https://github.com/qgis/QGIS/pull/31771) | [PR #3178](https://github.com/qgis/QGIS/pull/31781) |
| QGIS trava após desativar um driver GDAL em uso no projeto | [#29212](https://github.com/qgis/QGIS/issues/29212) | [PR #3177](https://github.com/qgis/QGIS/pull/31772) | [PR #3180](https://github.com/qgis/QGIS/pull/31802) |
| Interrupção ao exportar para o formato GS7BG | [#31775](https://github.com/qgis/QGIS/issues/31775) | [PR #3178](https://github.com/qgis/QGIS/pull/31785) | [PR #3183](https://github.com/qgis/QGIS/pull/31836) |
| pgdump não é mais um formato reconhecido para o algoritmo de conversão de formato GDAL/OGR | [#31421](https://github.com/qgis/QGIS/issues/31421) | [PR #3181](https://github.com/qgis/QGIS/pull/31811) | não vale a pena |
| Arquivos PBF não estão carregando corretamente | [#31062](https://github.com/qgis/QGIS/issues/31062) | [PR #3181](https://github.com/qgis/QGIS/pull/31812) | [PR #31835](https://github.com/qgis/QGIS/pull/31835) |
| Erro ao importar cobertura do serviço WFS do Geoserver | [#29844](https://github.com/qgis/QGIS/issues/29844) | [PR #31813](https://github.com/qgis/QGIS/pull/31813) | [PR #31867](https://github.com/qgis/QGIS/pull/31867) |
| Contagem de feições do GeoJSON online não atualizada após a atualização | [#30518](https://github.com/qgis/QGIS/issues/30518) | [PR #31860](https://github.com/qgis/QGIS/pull/31860) | não vale a pena |
| Edições em fontes de dados GeoJSON não são mais salvas | [#28580](https://github.com/qgis/QGIS/issues/28580) | GDAL <https://github.com/OSGeo/gdal/pull/1846> | Portado para os ramos de manutenção do GDAL 3.0 e 2.4 |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Esta feição foi desenvolvida por [Even Rouault](http://www.spatialys.com/)
### Função: Correção de bugs por Sandro Santilli
| Título do bug | Problemas de URL (se relatados) | URL PR ou commit | PR de backport ou commit 3.4 |
| --- | --- | --- | --- |
| A adição de rasters do PostGIS a partir do DB Manager solicita senha para cada adição | [#31162](https://github.com/qgis/QGIS/issues/31162) |  |  |
| \[processing\] segmentizebymaxdistance coloca o QGIS em loop infinito de CPU | [#31832](https://github.com/qgis/QGIS/issues/31832) | [Commit 6942b4b9](https://github.com/qgis/QGIS/commit/6942b4b93d252bc3a031db08a34f378d8d3c726d) | [Commit 3225f491](https://github.com/qgis/QGIS/commit/3225f4911a1199fc217aeca9fa63d9bf3d1b82c0) |
| arquivo INSTALL não consegue encontrar doc/api/html | [#31842](https://github.com/qgis/QGIS/issues/31842) | [Commit 3225f491](https://github.com/qgis/QGIS/commit/3225f4911a1199fc217aeca9fa63d9bf3d1b82c0) | n/a |
| QGIS morreu com o sinal 11 \# na inicialização | [#31350](https://github.com/qgis/QGIS/issues/31350) |  |  |
| arquivos de repositório modificados por `make check` | [#25830](https://github.com/qgis/QGIS/issues/25830) | [PR #31980](https://github.com/qgis/QGIS/pull/31980) |  |
| Erro CMake em cmake/FindGEOS.cmake:162 | [#32170](https://github.com/qgis/QGIS/issues/32170) | [Commit bc9bb888](https://github.com/qgis/QGIS/commit/bc9bb8880a3db5a05c697f5d56708757a2ce999d) | [Commit 27f13936](https://github.com/qgis/QGIS/commit/27f13936afd970d766f398584a1ea509dc15b907) |
| Falso sucesso em committChanges do provedor ogr | [#32144](https://github.com/qgis/QGIS/issues/32144) | [Commit f421dc4f](https://github.com/qgis/QGIS/commit/f421dc4f92cfc019eec9823556d3c8f3e9589d95) | [Commit 136cec24](https://github.com/qgis/QGIS/commit/136cec244111748627c59db151002fddfc5f1708) |
| TestSagaAlgorithms: linha 139, em check_algorithm: o objeto \'NoneType\' não possui o atributo \'checkParameterValues\' | [#32143](https://github.com/qgis/QGIS/issues/32143) | [Commit 76b39de1](https://github.com/qgis/QGIS/commit/76b39de1b85375f48d7a5d35ebe39a52224d1809) | n/a |
| Dados do PostGIS carregam extremamente devagar | [#26186](https://github.com/qgis/QGIS/issues/26186) | [PR #31858](https://github.com/qgis/QGIS/pull/31858) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Sandro Santilli](http://strk.kbt.io/)
### Recurso: Correções de bugs por Matthias Kuhn
| Título do bug | Problemas de URL (se relatados) | URL PR ou commit | PR de backport ou commit 3.4 |
| --- | --- | --- | --- |
| Interrupção ao abrir a aba simbologia de camada inválida | [#32041](https://github.com/qgis/QGIS/issues/32041) | [#32041](https://github.com/qgis/QGIS/issues/32041) | n/a |
| Revisões de PR | Muitas :D |  |  |
| qgz são marcados como temporários no windows | [#32118](https://github.com/qgis/QGIS/issues/32118) |  |  |
| Permitir selecionar o tipo de geometria no contexto | [#32121](https://github.com/qgis/QGIS/issues/32121) | [PR #32125](https://github.com/qgis/QGIS/pull/32125) | n/a |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Matthias Kuhn](https://www.opengis.ch/)
### Recurso: Correção de bugs por Paul Blottiere
| Título do bug | Problemas de URL (se relatados) | URL PR ou commit | PR de backport ou commit 3.4 |
| --- | --- | --- | --- |
| Corrige schemaLocation inválido no documento GetCapabilities | [#32085](https://github.com/qgis/QGIS/issues/32085) | [PR #32352](https://github.com/qgis/QGIS/pull/32352) |  |
| Resposta WMS GetFeatureInfo inválida com info_format json | [#32326](https://github.com/qgis/QGIS/issues/32326) | [PR #32386](https://github.com/qgis/QGIS/pull/32386)/files |  |
| SELECTION do QGIS Server não funciona com IDs do Postgres do tipo bigint ou text | [#29779](https://github.com/qgis/QGIS/issues/29779) |  |  |
| Regressão com opacidades para a requisição WMS GetPrint | [#29317](https://github.com/qgis/QGIS/issues/29317) |  |  |
| Regressão não relatada: Tipo de renderizador inválido após carregar um arquivo de estilo QML | regressão não relatada | [PR #32388](https://github.com/qgis/QGIS/pull/32388) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por Paul Blottiere
### Função: Correção de bugs por Nyall Dawson
| Título do bug | Problemas de URL (se relatados) | URL PR ou commit | PR de backport ou commit 3.4 |
| --- | --- | --- | --- |
| Corrigir interrupção ao excluir leiautes da janela do designer | [#32465](https://github.com/qgis/QGIS/issues/32465) | [Commit e643e7f6](https://github.com/qgis/QGIS/commit/e643e7f6abe63aff123e07a0137afdda3987d4e6) | n/a |
| Corrigir modelo para python quando o modelo não possui parâmetros de entrada | [Commit 6f1c42e7](https://github.com/qgis/QGIS/commit/6f1c42e7bc9fa6ddfae3bbc1304ebeb53fe6a014) | n/a |  |
| Corrigir escape de strings ao converter modelos em código python | [#32451](https://github.com/qgis/QGIS/issues/32451) | [Commit e3eb4f54](https://github.com/qgis/QGIS/commit/e3eb4f54abdd8c6d4f4de443e3517775e9e565e1) | n/a |
| Corrigir vazamento de memória | [Commit 5be31915](https://github.com/qgis/QGIS/commit/5be319157f112a2fdbab7f03d0010d69f1e79157) | n/a |  |
| Corrigir estouro potencial no renderizador raster | [Commit 1ba8db41](https://github.com/qgis/QGIS/commit/1ba8db41b67c7c481affd5271864cc2318ce06e4) | n/a |  |
| Restaurar variáveis do projeto no início do ciclo de leitura do projeto | [#32382](https://github.com/qgis/QGIS/issues/32382) | [Commit d76835fe](https://github.com/qgis/QGIS/commit/d76835fec5a9217a5ea1996374d142f7319f8d08) | n/a |
| Melhorar documentação para Juntar por Mais Próximo, emitir aviso no registro | [#32317](https://github.com/qgis/QGIS/issues/32317) | [Commit 670c81f9](https://github.com/qgis/QGIS/commit/670c81f9212ada60f56c1c70ee9d37280052622c) | n/a |
| Capturar algumas exceções de reprojeção durante a renderização raster | [#32301](https://github.com/qgis/QGIS/issues/32301) | [Commit 1dfc0c1e](https://github.com/qgis/QGIS/commit/1dfc0c1e4eb8be26bb7214e3978aa6d80974c221) | n/a |
| \[labeling\] Corrigir configurações de formatação numérica quebradas, adicionar testes | [#32393](https://github.com/qgis/QGIS/issues/32393) | [Commit b58dd674](https://github.com/qgis/QGIS/commit/b58dd6745fabf8bccd6dbeb684b37393d5953cb7) | n/a |
| Corrigir exceção de transformação não capturada ao determinar limites de camada AFS | não relatado | [Commit 857697dd](https://github.com/qgis/QGIS/commit/857697dd9919e80fc03e0c2059e56ce7311e9b49) | n/a |
| Corrigir aviso do qt emitido ao converter um projeto 2.18 | não relatado | [Commit 12ad9fca](https://github.com/qgis/QGIS/commit/12ad9fca1ed5027129161ee5b5c764b8374d0b51) | n/a |
| Adicionar opção para não tomar nenhuma ação (\"Deixar como um SRC desconhecido\") quando uma camada é carregada sem SRC | #19762, #27634, #24815 (e provavelmente outros) | [Commit ffe66bff](https://github.com/qgis/QGIS/commit/ffe66bff82be16dd90cd95f13331e5be7ca2c628) | n/a |
| Não forçar retorno ao WGS84 para SRCs de camada desconhecidos | não relatado | [Commit 93741566](https://github.com/qgis/QGIS/commit/937415663f609fa7e41056aeb1176a0a145accc1) | n/a |
| Corrigir camadas de memória que não podem usar códigos SRC não EPSG | não relatado, mas provavelmente causa de muitos bugs | [Commit 2dad68f7](https://github.com/qgis/QGIS/commit/2dad68f76396a419b25fa8dad2b7b16552086740) | n/a |
| Corrigir interrupção após excluir seções de relatório | [#31302](https://github.com/qgis/QGIS/issues/31302) | [Commit 3356460c](https://github.com/qgis/QGIS/commit/3356460ce70af15105880d135271595dccfc397c) | [Commit d3230ac0](https://github.com/qgis/QGIS/commit/d3230ac0c545604a97fa3028ca3e846bff65004c) |
| Garantir que os anéis de polígonos gerados para renderização estejam sempre fechados | não relatado | [Commit a69e38d9](https://github.com/qgis/QGIS/commit/a69e38d9c358faea5ae4a8628add1e6721cc23e8) | n/a |
| Não interromper o QgsTessellator quando um polígono vazio for adicionado | não relatado | [Commit 761b2e77](https://github.com/qgis/QGIS/commit/761b2e778594f4051a72d02b898354f501e336fe) | n/a |
| Corrigir interrupção no complemento verificador de topologia após o cancelamento de uma verificação | não relatado | [Commit 606bcd35](https://github.com/qgis/QGIS/commit/606bcd35143d09cca5b1ec45bdb5b13236e4376b) | n/a |
| Corrigir verificação multipartes no verificador de topologia | [#28361](https://github.com/qgis/QGIS/issues/28361) | [Commit 5101386b](https://github.com/qgis/QGIS/commit/5101386b37fb4d180d32d31663404e3bcc647cec) | n/a |
| Corrigir interrupção ao sair quando o painel acoplável do verificador de topologia estiver aberto com resultados visíveis | não relatado | [Commit 64375ad4](https://github.com/qgis/QGIS/commit/64375ad4d28597eb97808f64e1481915df7a676c) | n/a |
| Não carregar layouts de impressão ao abrir itens do navegador de projetos | via e-mail | [Commit 9f1ce084](https://github.com/qgis/QGIS/commit/9f1ce08418db9545ed18d6711c472833f9889e1d) | n/a |
| Adicionar sinalizador QgsProject para evitar o carregamento de layouts de impressão ao ler um arquivo de projeto, evitando interrupções quando o projeto é carregado em segundo plano | via e-mail | [Commit d0ed3746](https://github.com/qgis/QGIS/commit/d0ed3746629ae9c9349fe2e9c75550679120026d) | n/a |
| Não tentar carregar conteúdo HTML quando um layout for criado em uma thread em segundo plano | via e-mail | [Commit 53252496](https://github.com/qgis/QGIS/commit/532524961c0880b33e1d7ed4a3ce0805d7f0bc71) | [Commit 5fcab0e7](https://github.com/qgis/QGIS/commit/5fcab0e713a1e9ffde8b049f620d4a5cd6a81ff3) |
| Aceleração enorme no QgsTessellator | [Commit 577e1e96](https://github.com/qgis/QGIS/commit/577e1e962d4004f9cd11a169860e0b099216c963) | n/a |  |
| \[processing\] Garantir que todos os objetos usados pelo modelo sejam importados corretamente | [#32004](https://github.com/qgis/QGIS/issues/32004) | [Commit e5e3fe47](https://github.com/qgis/QGIS/commit/e5e3fe473e8e6764f528b4a40095a7a047e9c357) | n/a |
| \[processing\] Evitar o uso confuso do tipo de parâmetro de expressão no algoritmo Pontos aleatórios em polígono | [#27640](https://github.com/qgis/QGIS/issues/27640) | [Commit 196e15a0](https://github.com/qgis/QGIS/commit/196e15a0ff974622bfa1e7dfdeb9fe8567a7f3b7) | n/a |
| \[layouts\] Atualizar variáveis de configurações de mapa na interface gráfica quando a extensão/rotação do mapa mudar | [#24136](https://github.com/qgis/QGIS/issues/24136) | [Commit 86c83537](https://github.com/qgis/QGIS/commit/86c83537f9b03816ba5b8f90c8cf8a2820077441) | n/a |
| \[layouts\] Corrigir variáveis de layout definidas programaticamente que não aparecem na GUI | [#28837](https://github.com/qgis/QGIS/issues/28837) | [Commit 1afdd935](https://github.com/qgis/QGIS/commit/1afdd935cf84cbd702093935a676672d1e349da1) | n/a |
| \[layouts\] Garantir que os painéis de variáveis sejam atualizados quando as propriedades do layout ou do atlas mudarem | [#26402](https://github.com/qgis/QGIS/issues/26402) | [Commit 2b31e03a](https://github.com/qgis/QGIS/commit/2b31e03ad0659500a733d71c10c54e17e6817c10) | n/a |
| \[layouts\] Mover a configuração de plano de fundo da página para uma opção por página | [#25695](https://github.com/qgis/QGIS/issues/25695) | [Commit 45e847ef](https://github.com/qgis/QGIS/commit/45e847ef69b56b4c12774363e20a7a05f49e8618) | n/a |
| Otimizar QgsContrastEnhancementFunction | [Commit f5c21a0f](https://github.com/qgis/QGIS/commit/f5c21a0fbd72fe840900e0ad35c4af285fbd8a79) | n/a |  |
| \[layouts\] Evitar a remoção da última página restante em um layout | via e-mail | [Commit e6ecfdd3](https://github.com/qgis/QGIS/commit/e6ecfdd39bc2ae842c437700508899a9e1aa9dcd) | [Commit b65f23f8](https://github.com/qgis/QGIS/commit/b65f23f86b4630b4b5157400a713c36081bd56b9) |
| \[layouts\] Corrigir interrupção ao exportar layout sem páginas | via e-mail | [Commit b784d698](https://github.com/qgis/QGIS/commit/b784d6982826039bd9fa35b7ecd1a362e29c0b04) | [Commit f8355cbb](https://github.com/qgis/QGIS/commit/f8355cbbbe4bdbbae9c3f1b135ed59bbc51226a2) |
| Corrigir problemas de DPI alto no painel de formatação condicional | [Commit 1f033fe8](https://github.com/qgis/QGIS/commit/1f033fe83d63a2edb6ddc2b6d90169e3b814764e) | n/a |  |
| Corrigir a perda de configuração de fonte ao editar formatação condicional | [Commit 72efc1ed](https://github.com/qgis/QGIS/commit/72efc1edde693800b6604e8ec3afcc892ea5239e) | n/a |  |
| Evitar estouro em QgsImageOperation | [Commit aefbf662](https://github.com/qgis/QGIS/commit/aefbf6627256637cf455b2df409b3a4bf8171b33) | [Commit 9f4d3a87](https://github.com/qgis/QGIS/commit/9f4d3a8745b2d89faeb6a9272369eaa772e3638c) |  |
| \[processing\] Estender a API para recuperar uma camada em um formato compatível | via rastreador de erros de complemento de terceiros | [Commit 651c5071](https://github.com/qgis/QGIS/commit/651c5071806d6f4f4dafc800e6b0d67f043a9ef0) | n/a |
| Corrigir estilos condicionais na visualização em lista de feições que não são atualizados quando os estilos condicionais da camada são alterados | [Commit bccd5a46](https://github.com/qgis/QGIS/commit/bccd5a46106d7c5a63b3bd8c64ad1491a60205af) | n/a |  |
| Corrigir exibição corrompida de estilos condicionais na visualização em lista de feições | [Commit 5f7264d4](https://github.com/qgis/QGIS/commit/5f7264d4d18d6894c4d33017439dc517a932fd75) | n/a |  |
| Corrigir estilo condicional incorreto aplicado a linhas em alguns casos | [Commit c15c7271](https://github.com/qgis/QGIS/commit/c15c72718909f4bce2d172b819c74ec7d8d4d9b3) | n/a |  |
| Usar cores inválidas, e não cores transparentes, para indicar cores não definidas em formatos condicionais, corrige cores incorretas usadas para linhas com estilo condicional | [Commit bc82cffd](https://github.com/qgis/QGIS/commit/bc82cffd85342d92435600547c220eb1eaf90257) | n/a |  |
| \"\[labeling\] Quando um número extremo de feições estiver recebendo rótulos de uma única camada, definir limites adicionais no número máximo de |  |  |  |
| candidatos a rotulagem a serem gerados para feições nesta camada\" | [Commit 61bfced6](https://github.com/qgis/QGIS/commit/61bfced6a7ae109bc97a0924eae108c0e51916d5) | n/a |  |
| \[layouts\] Corrigir alinhamento incorreto de itens quando as ferramentas de alinhamento ou distribuição forem usadas com itens que possuem um ponto de referência diferente do superior esquerdo | [#31900](https://github.com/qgis/QGIS/issues/31900) | [Commit b4550dc4](https://github.com/qgis/QGIS/commit/b4550dc4c06eec23ace4cbc5c6f1f8b23c8ee14f) | n/a |
| \[processing\] Respeitar o formato de saída vetorial padrão definido pelo usuário no algoritmo de divisão de vetor | [Commit 90bac82f](https://github.com/qgis/QGIS/commit/90bac82f124ccb53e43bb99f5d483105bea1c967) | n/a |  |
| Corrigir que a GUI não é atualizada quando o atlas do layout é definido para usar a expressão de nome de arquivo padrão | [#20786](https://github.com/qgis/QGIS/issues/20786) | [Commit a4da849e](https://github.com/qgis/QGIS/commit/a4da849e9d190ece1b748303cc8f68333f1e0e78) | n/a |
| \[reports\] Remover conjunto extra inútil de ações de exportação | [#26384](https://github.com/qgis/QGIS/issues/26384) | [Commit d6b41813](https://github.com/qgis/QGIS/commit/d6b4181349a274e8d34196a340f4b806403af06b) | n/a |
| \[reports\] Corrigir interrupção quando o botão de impressão for clicado antes que uma seção de relatório seja aberta | não relatado | [Commit c93fd0a4](https://github.com/qgis/QGIS/commit/c93fd0a4350ea14db9728ad17ada06e70eb9ffd6) | n/a |
| \[reports\] Reduzir a largura mínima do painel acoplável do organizador de relatórios | [#25916](https://github.com/qgis/QGIS/issues/25916) | [Commit 7c490848](https://github.com/qgis/QGIS/commit/7c4908481269f38e1b96c730542d5299903963fb) | n/a |
| \[layouts\] Adicionar uma caixa de combinação de seleção de número de página na parte superior do painel acoplável do gerenciador de guias | [#25700](https://github.com/qgis/QGIS/issues/25700) | [Commit 2f22aeaf](https://github.com/qgis/QGIS/commit/2f22aeaf276785867ed850f54c691a0a5b7c0aeb) | n/a |
| Mostrar o estilo do botão de cor \"Escolher cor\" e \"Escolher Cor\" e o menu do botão de símbolo | [#25696](https://github.com/qgis/QGIS/issues/25696) | [Commit 39cfd0f9](https://github.com/qgis/QGIS/commit/39cfd0f935bb8c6669237bc7abe6ca89c6a82a32) | n/a |
| Corrigir limites de layout dessincronizados após a remoção de páginas | [#26665](https://github.com/qgis/QGIS/issues/26665) | [Commit d498eed0](https://github.com/qgis/QGIS/commit/d498eed0a5caf01b914a2c25f0c1d255d955b4a9) | n/a |
| \[layouts\] Corrigir comportamento estranho de seleção quando modificadores de teclado são pressionados ao finalizar a seleção retangular | [Commit 37b5af54](https://github.com/qgis/QGIS/commit/37b5af54d9423563d17422f5b90d6a7dbdfe0299) | n/a |  |
| Corrigir interação com membros de grupo no painel de itens | [#26674](https://github.com/qgis/QGIS/issues/26674) | [Commit 5154240f](https://github.com/qgis/QGIS/commit/5154240fa94401952329138300dd2035e5519d5e) | n/a |
| \[layout\] Corrigir exportações SVG inválidas ao incluir metadados | [#28130](https://github.com/qgis/QGIS/issues/28130) | [Commit cc94aebc](https://github.com/qgis/QGIS/commit/cc94aebc6fa2e53adc99902b7f7ac4f87e0361db) | n/a |
| \[legends\] Corrigir símbolos ausentes para camadas de polígonos invertidos ao usar o filtro por conteúdo do mapa | [#22718](https://github.com/qgis/QGIS/issues/22718) | [Commit abc9f47c](https://github.com/qgis/QGIS/commit/abc9f47ca471540c9b0f9dd6159d3ac7f9791a3c) | n/a |
| Usar um tamanho de fonte ligeramente maior nos detalhes do SRC no Windows | [#31297](https://github.com/qgis/QGIS/issues/31297) | [Commit 757017c2](https://github.com/qgis/QGIS/commit/757017c2c29a0ea4b72527e4cd98e700c720022c) | n/a |
| \[processing\] Adicionar aviso ao empacotar um GeoPackage sem camadas | [#31888](https://github.com/qgis/QGIS/issues/31888) | [Commit f11e6603](https://github.com/qgis/QGIS/commit/f11e6603957f69a34ad7aa9893aa144cc5020ca4) | n/a |
| \[layouts\] Corrigir interrupção ao abrir layout com imagem dinâmica em rótulo HTML | [#28996](https://github.com/qgis/QGIS/issues/28996) | [Commit 5db6165f](https://github.com/qgis/QGIS/commit/5db6165fb597c2db278e678953578992789fa38b) | [Commit e29865cd](https://github.com/qgis/QGIS/commit/e29865cd485c3576db27aab4cad86614f3eff2f3) |
| Expor configurações de feição de relatório quando uma tabela de atributos for usada em um atlas | [#28441](https://github.com/qgis/QGIS/issues/28441) | [Commit 9fd17c8f](https://github.com/qgis/QGIS/commit/9fd17c8f3cce8fb5864db137da71c3cb61b44510) | n/a |
| \[layouts\] Corrigir tabela de atributos que ignora a margem da célula para texto alinhado na parte superior/inferior | [#31259](https://github.com/qgis/QGIS/issues/31259) | [Commit 7b356fe4](https://github.com/qgis/QGIS/commit/7b356fe4cde1b030ddfb589a22cb59229311074e) | n/a |
| Corrigir bordas de símbolos de legenda truncadas quando a camada possui opacidade definida | [Commit 30e14938](https://github.com/qgis/QGIS/commit/30e149387bcccbd14f057a16cb27729c57c9a210) | n/a |  |
| Corrigir lentidão excessiva ao adicionar/mover legenda com projetos grandes | [#29058](https://github.com/qgis/QGIS/issues/29058) | [Commit 758ac909](https://github.com/qgis/QGIS/commit/758ac9092f9fac3f7533766f329f17832b2dcd35) | n/a |
| \[relatórios\] Corrigir modo de escala predefinido incompatível com saídas de relatório | [#29196](https://github.com/qgis/QGIS/issues/29196) | [Commit fcd21e48](https://github.com/qgis/QGIS/commit/fcd21e485068d8082bdef0a5a7393b57fe5bf3c1) | n/a |
| Garantir que a avaliação da expressão do atlas tenha acesso ao escopo da camada de cobertura | [#31807](https://github.com/qgis/QGIS/issues/31807) | [Commit 3de05939](https://github.com/qgis/QGIS/commit/3de059395706a225ca137b3d4a7a34b27d3cc9ae) | n/a |
| Redimensionar páginas para o conteúdo não deve criar um tamanho de página vazio se nenhum elemento estiver presente | [#29034](https://github.com/qgis/QGIS/issues/29034) | [Commit 421e68cf](https://github.com/qgis/QGIS/commit/421e68cf5ae5637001765842e257caf6becdb876) | n/a |
| Corrigir rotação de mapa que não é restaurada imediatamente em relatórios | [#31217](https://github.com/qgis/QGIS/issues/31217) | [Commit f5afebe5](https://github.com/qgis/QGIS/commit/f5afebe5dd0228ceb612a9823a80c77ccd51a1e6) | n/a |
| Não retornar valores nan quando um assistente for usado com valor mín == valor máx | [#31242](https://github.com/qgis/QGIS/issues/31242) | [Commit 97923751](https://github.com/qgis/QGIS/commit/979237515ce2921b9552a99eda071e9e9a14297a) | n/a |
| \[layouts\] Corrigir itens de etiqueta que não são atualizados quando sua opacidade \< 100 | [#29079](https://github.com/qgis/QGIS/issues/29079) | [Commit f9a47738](https://github.com/qgis/QGIS/commit/f9a47738aaaec7504f912b2442195662a216b9e3) | n/a |
| Corrigir o indicador de status de carregamento do projeto que pode ficar \"preso\" após o carregamento do projeto | não relatado | [Commit 40d95b69](https://github.com/qgis/QGIS/commit/40d95b69d91ade71473f5ea0182040d8398cc668) | n/a |
| Corrigir expressões corrompidas em dicas de ferramentas do indicador de filtro | [Commit 393e623b](https://github.com/qgis/QGIS/commit/393e623ba7d278eabc4f09aeaabb92f56fa269c9) | [Commit 8e0e368f](https://github.com/qgis/QGIS/commit/8e0e368f255ba10c530afd445ecd1ab53bf266bb) |  |
| Corrigir a impossibilidade de usar o painel de GPS para desenhar feições em múltiplos polígonos/linhas | [#29144](https://github.com/qgis/QGIS/issues/29144) | [Commit dc2b209d](https://github.com/qgis/QGIS/commit/dc2b209da3609a47b1457c0cb12417afbcb36344) | n/a |
| Corrigir perda de configurações de fundo da etiqueta ao restaurar projetos. | [#31427](https://github.com/qgis/QGIS/issues/31427) | [Commit aa4a8da3](https://github.com/qgis/QGIS/commit/aa4a8da3a713b6961fccce019c5e9b5778f68b23) | n/a |
| Corrigir interrupção no renderizador de deslocamento de pontos | [Commit 7043933f](https://github.com/qgis/QGIS/commit/7043933ff2bed42df5ae3439867330e39fe60f53) | n/a |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e assinaturas de sustentação)](https://www.qgis.org/)

Este recurso foi desenvolvido por [Nyall Dawson](https://north-road.com/)

{{<content-end >}}
