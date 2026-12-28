---
HasBanner: false
draft: false
releaseDate: '2026-03-06'
section: projeto
sidebar: true
title: Registro de alterações para o QGIS 4.0
type: visual-changelog

---
{{<content-start >}}
# Registro de alterações para o QGIS 4.0{#changelog40 }
<img src="images/projects/388120cc4ef54e6b606481e3c2b08ba3738b5c17.png" class="img-responsive img-rounded center-block" />

Data de lançamento: 2026-03-06

A espera acabou! O QGIS 4.0 chegou!

[QGIS](https://qgis.org) (<https://qgis.org>) é o Sistema de Informação Geográfica (SIG) de Área de trabalho mais popular do mundo (de Código Aberto). Ele é usado por pessoas em todo o mundo para visualizar, editar, analisar e compartilhar dados espaciais. Ele pode produzir produtos de cartografia de nível profissional e suporta centenas de formatos de dados espaciais. O QGIS é um projeto membro da OSGEO, a Fundação Geoespacial de Código Aberto que está democratizando o acesso a plataformas espaciais (<https://osgeo.org>).

Desde os nossos humildes começos, há mais de 20 anos, nosso projeto continua a crescer mais forte — tanto em termos da oferta de software quanto em termos da nossa comunidade forte, diversa e vibrante que apoia e se beneficia do QGIS ao redor do mundo.

Estamos muito satisfeitos em anunciar o novo lançamento principal do QGIS 4.0, que representa a culminação bem-sucedida de uma migração técnica planejada há muito tempo, fazendo a transição do núcleo do QGIS para o framework Qt6.

Na superfície, os usuários existentes devem esperar interagir com uma experiência SIG familiar àquela que aprenderam a conhecer e amar nas versões anteriores do QGIS. Sob o capô, no entanto, introduz mudanças significativas na manutenibilidade e usabilidade. Essas mudanças garantem que o QGIS 4.0 possa desbloquear acesso adicional a bibliotecas modernas, trazendo melhorias de desempenho e segurança muito necessárias para a base de código.

Para garantir uma transição suave para o nosso ecossistema vibrante, mantivemos APIs obsoletas sempre que possível, minimizando o esforço necessário para os desenvolvedores de complementos atualizarem suas ferramentas. Embora algumas APIs legadas (como a API de Processamento do QGIS 2.x) não tenham suporte futuro garantido e retrocompatibilidade durante toda a vida útil da série QGIS 4.x, os desenvolvedores que apoiam complementos existentes podem facilmente garantir que seus complementos sejam compatíveis com a nova versão usando o [guia de compatibilidade do Qt6](https://github.com/qgis/QGIS/wiki/Plugin-migration-to-be-compatible-with-Qt5-and-Qt6).

Enquanto a preparação para a migração do QGIS 4.0 estava em andamento, a comunidade de desenvolvedores adicionou mais de 100 novos recursos em toda a aplicação, tornando o QGIS mais poderoso, mais flexível, mais seguro e geralmente ainda mais incrível. Paralelamente aos desenvolvimentos associados à base de código, a comunidade iniciante de usuários do QGIS continuou a compartilhar recursos, incluindo projetos, estilos, scripts e muito mais, levando a um período emocionante de crescimento para o reformulado [QGIS Hub](https://hub.qgis.org/) e sites comunitários associados.

Se você quiser ver mais sobre o nosso lançamento, confira nossa [comunidade compartilhando o anúncio](https://youtu.be/SQJZm5Y0EKs)!

[![](https://img.youtube.com/vi/SQJZm5Y0EKs/0.jpg)](https://www.youtube.com/watch?v=SQJZm5Y0EKs)

Para um tour rápido por todas as novas funcionalidades introduzidas nesta versão, você pode ver o [vídeo de destaque no YouTube](https://youtu.be/wTK1exokBA8), e para uma visão detalhada dos novos recursos e melhorias, consulte o [registro de alterações visual](https://qgis.org/project/visual-changelogs/visualchangelog40/) para esta versão.

[![](https://img.youtube.com/vi/wTK1exokBA8/0.jpg)](https://www.youtube.com/watch?v=wTK1exokBA8)

O QGIS é um esforço comunitário, e gostaríamos de estender um agradecimento especial aos desenvolvedores, documentadores, testadores e às muitas pessoas que voluntariam seu tempo e esforço (ou financiam outros para fazê-lo) para tornar estes lançamentos possíveis. Da comunidade QGIS, esperamos que você aproveite este lançamento!

Se você deseja doar tempo, dinheiro ou contribuir de outra forma para tornar o QGIS ainda mais incrível, por favor, visite [QGIS.ORG](https://qgis.org/) e dê uma mão!

O QGIS é apoiado por doadores e membros mantenedores. Uma lista atual de doadores que fizeram contribuições financeiras, grandes ou pequenas, para o projeto pode ser vista em nossa [lista de doadores](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Se você gostaria de se tornar um membro mantenedor oficial do projeto, visite nossa [página de membros mantenedores](https://qgis.org/en/site/about/sustaining_members.html) para obter mais detalhes. Patrocinar o QGIS nos ajuda a financiar nossas reuniões regulares de desenvolvedores, manter a infraestrutura do projeto e financiar esforços de correção de bugs. Uma lista completa dos patrocinadores atuais é fornecida abaixo — nosso muito obrigado a todos os nossos patrocinadores!

{{<fund type="active" level="flagship" >}}

[Clique aqui para ver todos os nossos membros mantenedores]({{< ref "/funding/membership/members.md" >}})

O QGIS é um software livre e você não tem nenhuma obrigação de pagar nada para usá-lo — na verdade, queremos encorajar pessoas de todos os lugares a usá-lo, independentemente de seu status financeiro ou social — acreditamos que capacitar as pessoas com ferramentas de tomada de decisão espacial resultará em uma sociedade melhor para toda a humanidade.
## Temporal
### Recurso: Adicionar nova configuração de acumulação de pixels ao modo de representação de valores temporais
Uma nova opção de acumulação de pixels foi adicionada, estando disponível quando o modo temporal de uma camada raster está definido para representar valores temporais. Isso imita a contraparte da camada vetorial, onde as feições podem se acumular ao longo do tempo quando o estado temporal de uma feição é representado por um único campo de data/hora.<br />Isso é especialmente útil na navegação temporal animada ao entrelaçar camadas vetoriais e raster.

<img src="images/entries/bcb3022b31756fa9b9bb2a161bdc74633e53c515.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Ferramentas de mapa
### Recurso: Adicionar ferramenta de mapa para editar segmentos em branco
Uma nova ferramenta de mapa para editar segmentos em branco foi adicionada, conforme descrito na [QEP \#345](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/345)<br />Ela permite que os usuários definam segmentos em branco por feição, com base em uma simbologia de linha baseada em modelo, e evita que hachuras ou marcadores sejam desenhados dentro desses segmentos.<br />Os segmentos em branco são armazenados em uma propriedade definida por dados (campo de dados ou campo de armazenamento auxiliar). Esta ferramenta permite aos usuários:
- Clicar na vizinhança da linha para começar a criar um segmento, clicar novamente para finalizar a edição
- Selecionar um segmento e pressionar a tecla Del para removê-lo
- Arrastar o início/fim de um segmento já existente e movê-lo ao longo da linha para reduzi-lo/ampliá-lo

<img src="images/entries/05d17bd62aaa441e7756a5bf5970d4ddc90760da" class="img-responsive img-rounded" />

Esta funcionalidade foi financiada por [City of Frankfurt – Stadtplanungsamt e Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Copiar feições em uma matriz ao longo de uma linha
Uma nova ferramenta de mapa permite que usuárioscopiem feições em uma matriz ao longo de uma linha, estando disponível para os tipos de geometria de polígono/polilinha/ponto.

<img src="images/entries/60adf287a322741a4f92f851fcfc369b068ed097.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Jacky Volpes](https://github.com/Djedouas)
## Interfaçe de usuário
### Recurso: Novo Design para a Página de Boas-vindas
O QGIS 4.0 apresenta uma nova página de boas-vindas brilhante, com um design extensível para uma experiência de usuário aprimorada, em conformidade com a [QEP 347](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/351).

<img src="images/entries/26a97dc32083858218bfe1bfd34d00af243b6bef.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Desbloquear temas de envio por meio de complementos
Adicionar novos temas enviados dentro do núcleo do QGIS (como Night Mapping e Blend of Gray) traz altos custos de manutenção e limita a quantidade de criatividade que os autores podem exercer, pois geralmente precisam ser neutros, genéricos e acessíveis.<br />O QGIS agora foi estendido para suportar temas através da API de complementos, para que a comunidade possa aplicar temas e estilos de aplicação personalizados sem alterações na Aplicação Principal do QGIS, desbloqueando uma dimensão inteiramente nova para a experiência do usuário (UX) do QGIS.

Este recurso foi financiado por [tempo livre, inspirado por :)](https://github.com/qgis/QGIS/pull/64495)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Criar barra de ferramentas e menu definidos pelo usuário
O QGIS agora permite que os usuários criem menus e barras de ferramentas definidos pelo usuário para fornecer opções de personalização poderosas.<br />Isso implementa a [QEP \#343](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-343-customized-toolbars-and-menus.md).

<img src="images/entries/553f1a2b5712a2f02d6a5a038197c1baefe6c012" class="img-responsive img-rounded" />

Esta funcionalidade foi financiada por [City of Frankfurt – Stadtplanungsamt e Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Zoom por duplo-clique na tabela de atributos
Os usuários agora podem dar um duplo-clique em um item na tabela de atributos para selecionar instantaneamente uma feição e aplicar o zoom à feição selecionada.

<img src="images/entries/50fa542fa614721b36cac2efce700c9800a33c59.gif" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Nass](https://github.com/lanckmann)
## Simbologia
### Recurso: Permitir copiar/colar todos os estilos de uma camada para outra
Quando uma camada possui vários estilos, o menu de contexto da árvore de camadas agora contém uma nova ação "Copiar Todos os Estilos". Acionar isso copiará a definição de TODOS os estilos da camada para a área de transferência.<br />Os usuários podem abrir o menu de contexto em outra camada e usar o novo recurso "Colar Todos os Estilos" para colar cópias de TODOS os estilos da camada original no destino, eliminando a necessidade de iterar manualmente pelos estilos existentes na camada original e colar os estilos um por um.

<img src="images/entries/76ce4e014c2eb3e29ac33b4b5708834c66961430.png" class="img-responsive img-rounded" />

Este recurso foi financiado por City of Canning

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Introduzir categorias de estilo agrupadas adicionais na interface de cópia/colagem
Novos atalhos de categorias agrupadas foram adicionados ao submenu de cópia/colagem de estilo do menu da árvore de camadas. Isso permite que os usuários copiem/colem rapidamente um conjunto de categorias agrupadas entre camadas.

<img src="images/entries/86c35bb07f30070746cfeed9bd533c786bba0df4.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Anotações
### Recurso: Nova ferramenta de seleção de anotações
Como parte da implementação da [QEP \#344](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/344), que visa introduzir a funcionalidade de copiar, mover e rotacionar camadas de anotação, a nova ferramenta de seleção fornece operações interativas para itens de anotação, incluindo:
- seleção de item(ns) de anotação, com o modificador Shift para alternar a seleção de item(ns) adicional(is)
- movimentação por mouse e teclado do(s) item(ns) selecionado(s)
- exclusão de item(ns) selecionado(s)
- redimensionamento de item(ns) selecionado(s) usando as alças do mouse
- rotação de item(ns) selecionado(s) usando as alças do mouse

<img src="images/entries/db55791d9e7c92428f8165d661bc264fd09ae61c.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://opengis.ch)
### Recurso: Mostrar anotações de texto em visualizações de mapa 3D
Quando uma camada de anotação está definida para renderizar como outdoors 3D, ela também renderiza anotações de texto como outdoors.<br />Para anotações de texto de linha/retângulo, o outdoor é colocado no centro da linha/retângulo. Os usuários podem controlar o formato de texto usado para o outdoor 3D. O formato de texto de anotação 2D original é ignorado, permitindo que os usuários<br />projetem um formato de texto legível e mais adequado apenas para o texto 3D.

<img src="images/entries/ce930ee001993bd8bd7ecf0477aac6e5e9436da1.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Suportar a renderização de marcadores de camada de anotação como outdoors 3D
Uma nova opção para exibir camadas de anotação em mapas 3D foi adicionada. A partir das propriedades da camada de anotação, na aba 3D, os usuários podem definir a camada para renderizar como outdoors 3D. Quando ativado, todos os MARCADORES da camada serão mostrados como símbolos de outdoor flutuantes acima do mapa 3D (linhas e polígonos da camada são ignorados).<br />Os usuários têm controle sobre o grampeamento e deslocamento do terreno para os outdoors, e se as linhas de "chamada" devem ser mostradas ou não (linhas verticais unindo o outdoor à localização correspondente na superfície do terreno).

<img src="images/entries/a74b316080040084674f70ed22492ad06da3c5be.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
## Rótulo
### Recurso: Adicionar opção para ignorar espaços em branco ao detectar colisões de etiquetas
Esta nova opção (disponível APENAS para modos de posicionamento de etiqueta curva) controla como o QGIS trata os espaços em branco (ou seja, espaços ou tabulações) no texto da etiqueta ao determinar se duas etiquetas colidem (ou quando uma etiqueta colide com uma feição de obstáculo). O comportamento existente (e padrão) é que os espaços são tratados da mesma forma que os caracteres de texto, e não é permitido que uma etiqueta sobreponha espaços em outra etiqueta.<br />Quando a nova opção "Ignorar espaço em branco da etiqueta ao detectar colisões" estiver marcada, os espaços em branco no texto serão ignorados ao verificar se há sobreposição de etiquetas (ou etiquetas colidindo com obstáculos).<br />Isso é útil ao rotular feições de linha longa, quando o espaçamento entre palavras é grande, e é desejável permitir que o texto ou outras feições fiquem dentro dos espaços da etiqueta (p.ex., ao rotular rios ou estradas). A configuração pode ser definida por dados, habilitando funcionalidade avançada orientada a expressões, como permitir que seja habilitada apenas para feições de comprimento suficiente, etc.

<img src="images/entries/25ba4e122bd28db3d8cbf57717e1b4576dc790a5.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [LINZ](https://www.linz.govt.nz/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Reformular a rotulagem de geometria multipartes
A caixa de seleção existente para "Rotular cada parte de feições multipartes" foi reformulada para usar uma caixa combinada para expor a escolha de opções de manuseio de multipartes.<br />As opções disponíveis são:
- **Rotular apenas a maior parte**: Isso corresponde ao comportamento padrão atual, ou seja, quando o usuário deixa a caixa de seleção "rotular cada parte" desmarcada.
- **Rotular cada parte com o mesmo texto**: Isso corresponde ao comportamento atual que é ativado quando o usuário marca manualmente a caixa de seleção "rotular cada parte".
- **Dividir linhas de texto da etiqueta sobre as partes**: Este é um comportamento totalmente novo, que divide o texto da etiqueta sobre as partes de uma feição de multigeometria. O texto da etiqueta será dividido em caracteres de nova linha, e cada linha será colocada separadamente sobre as partes correspondentes da geometria da feição de entrada. Observe que a divisão ocorrerá APÓS a aplicação da configuração existente para "Quebrar no caractere", de modo que qualquer caractere de nova linha personalizado que o usuário tenha configurado para essa configuração será respeitado ao posicionar etiquetas para geometrias multipartes. Se a geometria multiparte não contiver partes suficientes para o texto da etiqueta, as linhas excedentes serão ignoradas.

<img src="images/entries/69d0f632877a1a7380e957dd0b4d7321906d7005.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [LINZ](https://www.linz.govt.nz/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Modos de posicionamento para rotulagem de etiqueta curva
"Modos" de posicionamento recém-adicionados estão agora disponíveis para uso com etiquetas curvas, permitindo um controle muito mais refinado sobre como o texto é posicionado ao usar etiquetas curvas, em linha com a [QEP 404](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-404-curved-placement-modes.md).<br />Esses modos adicionais são expostos como opções que ficam visíveis e habilitadas sempre que uma camada do tipo de geometria de linha é definida para posicionamento de etiqueta curva. Uma substituição definida por dados está disponível para os novos modos de posicionamento curvo, permitindo o uso misto de diferentes modos para feições dentro de uma única camada.<br />Os novos modos incluem:
- **Padrão**: Comportamento existente, sem alterações. Os glifos são colocados em espaçamento regular de caracteres e palavras ao longo da geometria da linha curva.
- **Colocar caracteres nos vértices**: Quando este modo é selecionado, cada caractere individual do texto da etiqueta é posicionado de forma que sua posição de linha de base esquerda esteja localizada em um vértice correspondente da geometria da linha curva, ou seja, o primeiro caractere será colocado no início da linha, o segundo no segundo vértice, o terceiro no terceiro vértice, etc. Se a geometria da linha curva não contiver vértices suficientes para os caracteres presentes no texto da etiqueta, os caracteres excedentes serão ignorados e não serão renderizados. Se a configuração de "distância" da etiqueta for diferente de zero, o caractere será deslocado verticalmente da posição do vértice por essa distância. Os caracteres são rotacionados para seguir o ângulo da linha no vértice.
- **Esticar o espaçamento entre caracteres para ajustar à linha**: Quando selecionado, este modo aumenta (ou diminui) o espaçamento entre caracteres usado para cada etiqueta, a fim de ajustar todo o texto ao comprimento real da geometria da linha curva.
- **Esticar o espaçamento entre palavras para ajustar à linha**: Quando selecionado, este modo aumenta (ou diminui) o espaçamento entre palavras usado para cada etiqueta, a fim de ajustar todo o texto ao comprimento real da geometria da linha curva.

<img src="images/entries/1c0ce144f536089eabaaf9066453d60a5ae2ca01.gif" class="img-responsive img-rounded" />

Este recurso foi financiado por [LINZ](https://www.linz.govt.nz/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
## Renderização
### Recurso: Introduzir predefinições de mascaramento seletivo
Os usuários agora podem usar um menu suspenso em Fontes de máscara ao configurar a máscara de uma camada e selecionar a partir de várias predefinições para aplicar o mascaramento com eficiência, sem gerenciamento complexo. Isso é especialmente útil para projetos grandes quando muitas camadas diferentes precisam referenciar o mesmo conjunto complexo de fontes de máscara, tal como quando muitas camadas são mascaradas pelo mesmo conjunto de camadas rotuladas distintas.<br />O valor padrão é "personalizado", que replica a configuração existente ad-hoc por camada, mas os usuários podem criar, renomear ou remover conjuntos de mascaramento seletivo conforme necessário, e quaisquer alterações nas fontes marcadas de uma predefinição aplicarão automaticamente as alterações a TODAS as camadas vinculadas à predefinição.

<img src="images/entries/a73331ff4395c78b8152d289d1759a55aeafd04d.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [LINZ](https://www.linz.govt.nz/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
## Feições 3D
### Recurso: Adicionar uma opção para desativar a exportação de terreno em exportações de cena 3D
Uma nova opção para ativar ou desativar a exportação de terreno é fornecida no diálogo para exportações de cena 3D. As opções de terreno são sempre ativadas, mesmo quando a renderização de terreno está desativada. A opção `resolução do terreno` só é relevante para MDT ou terreno online - ela deve ser desativada para outros tipos de terreno.

<img src="images/entries/45d755c8e01bb45c2b728dd1dc59dc6afabe8856.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
### Recurso: Destacar feições identificadas em visões 3D
O QGIS agora oferece suporte ao destaque de feições vetoriais em Visões 3D. As feições de polígono identificadas são destacadas em visões 3D usando uma sobreposição semitransparente e uma linha de silhueta espessa, semelhante ao efeito de destaque na tela do mapa 2D, com cor e transparência correspondentes. O efeito de destaque é sempre renderizado no topo de outras entidades. Quando feições destacadas se sobrepõem no ponto de vista atual, uma silhueta agregada é renderizada no perímetro percebido.

<img src="images/entries/49c5a902146f5890162179a952c10a44757a8437.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [QGIS 3D para Gêmeos Digitais de Código Aberto (campanha de financiamento coletivo)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Recurso: Seções transversais: usar tolerância fixa (largura) e ajustar para a esquerda/direita
Ao definir uma seção transversal, o usuário normalmente escolhe dois pontos finais e, em seguida, com o terceiro clique do mouse, a largura da seção transversal (tolerância) é escolhida. A nova versão permite bloquear a tolerância, de modo que o usuário escolha apenas dois pontos finais, sem precisar escolher a largura (tolerância) todas as vezes. Além disso, é possível modificar a tolerância da seção transversal ativa editando o valor de tolerância na GUI.<br />As visões de mapa 3D agora também permitem ajustar a seção transversal ativa para a esquerda ou para a direita da mesma maneira que o elemento de perfil de elevação faz (seja por meio de botões de menu ou usando atalhos de teclado).

<img src="images/entries/d6998552d0292c6f65ef77d8ad881abdd252e88f.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [Agência Dinamarquesa de Dados Climáticos](https://www.klimadatastyrelsen.dk/)

Este recurso foi desenvolvido por [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Recurso: Divisão em blocos vetoriais dinâmica
Nas versões anteriores do QGIS, as camadas vetoriais eram divididas em blocos em visões 3D usando níveis de zoom fixos. Esse comportamento foi modificado para ajustar dinamicamente a profundidade da árvore quaternária (quadtree), e cada nível de zoom carregará apenas um número máximo de feições restrito pelo valor "Máximo de feições por bloco" especificado pelo usuário. Isso permite renderizar camadas maiores sem a necessidade de carregar todas as suas feições quando estiver com zoom afastado.

<img src="images/entries/7d0ed17befd3fb5d351c9d3ea603ae1ea4741fdd.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [QGIS 3D para Gêmeos Digitais de Código Aberto (campanha de financiamento coletivo)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Recurso: Renderizar pisos de polígonos extrudados
Os símbolos 3D de polígonos agora podem opcionalmente incluir pisos ao renderizar feições. Estes anteriormente não eram incluídos, e a renderização de dados volumétricos como caixas perdia a parte inferior.

<img src="images/entries/74053b5b39cc9e15d7175643786aa48edb459486.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [QGIS 3D para Gêmeos Digitais de Código Aberto (campanha de financiamento coletivo)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Este recurso foi desenvolvido por [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Recurso: Adicionar suporte para uma sobreposição de mapa 2D
Um novo recurso para visões de mapa 3D permite aos usuários exibir uma sobreposição do mapa 2D, centralizada ao redor da posição da câmera 3D, e opcionalmente exibir o tronco de visão (frustum) da câmera.

<img src="images/entries/0c322a45de5780379e95e0f0d7467482e1d6661a.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
### Recurso: Camadas de Cena Esri
Um novo provedor de dados para camadas de cena em mosaico foi adicionado para o ESRI I3S (também conhecido como "camadas de cena" / "servidores de cena"). A renderização de dados está disponível em visões de mapa 2D e 3D.<br />Como carregar dados I3S:
- de servidores ArcGIS REST - via gerenciador de fontes de dados ou doca do navegador (anteriormente as camadas de cena não apareciam, agora elas aparecem)
- abrir um arquivo SLPK local - via arrastar e soltar do navegador de arquivos, ou usando a doca do navegador, ou o gerenciador de fontes de dados (Aba Cena)<br />Notas:
- suporte a I3S \>= 1.7
- suporte a tipos de camada 3DObject e IntegratedMesh
- suporte a conjuntos de dados tanto no modo "global" (ou seja, EPSG:4326) quanto no modo "local" (ou seja, qualquer SRC projetado)

<img src="images/entries/b7a22f419d8b99a1cdf1fcbeacf768021b3afe33.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [QGIS 3D para Gêmeos Digitais de Código Aberto (campanha de financiamento coletivo)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Este recurso foi desenvolvido por [Martin Dobias (Lutra Consulting)](https://github.com/wonder-sk)
### Recurso: Fazer a câmera ortográfica funcionar
As visões 3D já tinham uma opção para usar a câmera ortográfica em vez da câmera em perspectiva, mas essa opção estava quebrada há muitas versões. O suporte para câmera ortográfica agora está utilizável, e pode ser muito prático ao usar seções transversais.

<img src="images/entries/9caebdb681257fd8ef96886833d26f278da61ae8.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [QGIS 3D para Gêmeos Digitais de Código Aberto (campanha de financiamento coletivo)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Este recurso foi desenvolvido por [David Konarik (Lutra Consulting)](https://github.com/dvdkon)
## Nuvens de pontos
### Recurso: Aprimoramentos do algoritmo de construção de nuvem de pontos virtual (VPC)
O algoritmo de construção de nuvem de pontos virtual (VPC) avisará os usuários quando arquivos LAS ou LAZ forem incluídos como entradas para um VPC (esse VPC não pode ser totalmente exibido no QGIS sem a conversão dos arquivos de entrada para o formato COPC). O algoritmo também fornece a opção **Converter arquivos de entrada para o formato COPC** - ele converterá automaticamente todos os arquivos de entrada (p.ex. LAS/LAZ) em COPCs, tornando o VPC adequado para renderização 2D/3D no QGIS.

Este recurso foi financiado por [Agência Dinamarquesa de Dados Climáticos](https://www.klimadatastyrelsen.dk/)

Este recurso foi desenvolvido por [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Recurso: Novo algoritmo de processamento: Comparar nuvens de pontos (M3C2)
Um novo algoritmo para comparação de duas camadas de nuvem de pontos está disponível.<br />O algoritmo M3C2 (Multiscale Model to Model Cloud Comparison) avalia distâncias entre duas nuvens de pontos 3D ao longo de normais de superfície estimadas localmente, em vez de usar uma direção de projeção fixa. Ele opera em múltiplas escalas para estimar de forma robusta tanto a orientação da superfície quanto a distância com sinal, tornando-o bem adequado para detectar alterações em superfícies 3D complexas, como faces rochosas ou margens de rios.<br />Nota: o algoritmo usa `filters.m3c2` do PDAL - e só funcionará se a instalação do QGIS vier acompanhada da versão do PDAL \>2.10.

<img src="images/entries/d9a6459aac43a28b79857ac0c6a48870abbe1681.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [Agência Dinamarquesa de Dados Climáticos](https://www.klimadatastyrelsen.dk/)

Este recurso foi desenvolvido por [Jan Caha (Lutra Consulting) + implementação PDAL por Hobu Inc.](https://github.com/JanCaha)
### Recurso: Escolher em qual nível de zoom o VPC mostrará os pontos reais
Uma nova caixa de combinação é fornecida nas propriedades de estilo 2D/3D para VPCs, a qual controla o nível de zoom em que o QGIS mudará da renderização da extensão do mosaico ou nuvem de pontos de visão geral para a renderização de pontos dos arquivos de dados vinculados do VPC. Isso fornece aos usuários um controle mais granular sobre as compensações de desempenho e detalhes para renderizar nuvens de pontos, e fornece opções para:
- Mais tarde
- Normal
- Mais cedo
- Muito mais cedo

<img src="images/entries/a0c145b876b64361435d38986cdf8cef786d7857.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [Agência Dinamarquesa de Dados Climáticos](https://www.klimadatastyrelsen.dk/)

Este recurso foi desenvolvido por [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Recurso: Adicionar suporte a conjunto de dados remoto de nuvem de pontos virtual
O QGIS agora é capaz de carregar nuvens de pontos virtuais hospedadas em um servidor remoto. Isso reduz o atrito ao distribuir grandes conjuntos de dados de nuvem de pontos - os usuários não precisam baixar o arquivo .vpc antecipadamente, pois o QGIS cuidará disso automaticamente.

Este recurso foi financiado por [QGIS 3D para Gêmeos Digitais de Código Aberto (campanha de financiamento coletivo)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Este recurso foi desenvolvido por [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Recurso: Edição de nuvens de pontos virtuais
Agora é possível editar dados de nuvem de pontos dentro de nuvens de pontos virtuais (VPC). O requisito é que o VPC e seus arquivos de dados vinculados estejam disponíveis como arquivos COPC locais (não hospedados em um servidor remoto).

Este recurso foi financiado por [Agência Dinamarquesa de Dados Climáticos](https://www.klimadatastyrelsen.dk/)

Este recurso foi desenvolvido por [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Recurso: Novo algoritmo de Processamento: Altura acima do solo
O algoritmo "Altura acima do solo" Avalia a distância vertical de cada ponto a partir de uma superfície de solo estimada, o que é essencial para normalizar dados de elevação em terrenos variados. Isso é útil para tarefas como extração de altura de edifícios ou estimativa de altura de vegetação.<br />O algoritmo gera a mesma nuvem de pontos, com um novo atributo adicionado ("HeightAboveGround") com a altitude calculada. Opcionalmente, o usuário pode escolher substituir os valores Z dos pontos pela altura calculada acima do solo - o que às vezes é útil para visualização 3D ou processamento posterior.<br />Existem duas variantes do algoritmo - a básica estima a superfície do solo a partir de um número de pontos do solo próximos, a outra variante cria triangulação de pontos do solo e Avalia a altura a partir dela.<br />A nuvem de pontos de entrada precisa ter alguns dos pontos classificados como solo (classification=2).

Este recurso foi financiado por [QGIS 3D para Gêmeos Digitais de Código Aberto (campanha de financiamento coletivo)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Este recurso foi desenvolvido por [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Recurso: Novo algoritmo de Processamento: Classificar pontos do solo
Este algoritmo classifica pontos do solo usando o algoritmo de Filtro Morfológico Simples (SMRF).<br />O SMRF é um algoritmo de filtragem de solo que usa operações morfológicas progressivas para separar pontos do suelo de pontos não pertencentes ao solo (como vegetação e edifícios) em nuvens de pontos lidar. Ele aplica iterativamente operações de abertura em tamanhos de janela crescentes combinados com um limite de elevação, tornando-o computacionalmente eficiente e eficaz para gerar modelos digitais de terreno de terra nua.

Este recurso foi financiado por [QGIS 3D para Gêmeos Digitais de Código Aberto (campanha de financiamento coletivo)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Este recurso foi desenvolvido por [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Recurso: Novo algoritmo de Processamento: Filtrar ruído
Existem dois novos algoritmos para filtragem de ruído de nuvens de pontos (usando método estatístico ou usando raio).<br />Os algoritmos de filtragem de ruído identificam e removem pontos discrepantes (outliers) em uma nuvem de pontos que resultam de erros do sensor, reflexões de múltiplos caminhos ou interferência atmosférica. Eles analisaram a vizinhança local de cada ponto e sinalizam pontos que se desviam significativamente de seus arredores.

Este recurso foi financiado por [QGIS 3D para Gêmeos Digitais de Código Aberto (campanha de financiamento coletivo)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Este recurso foi desenvolvido por [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
### Recurso: Novo algoritmo de Processamento: Transformar nuvem de pontos
O algoritmo de transformação aplica translação, rotação e escala para alinhar uma camada de nuvem de pontos, sem alterar sua forma.<br />Isso é comumente usado para corrigir deslocamentos sistemáticos entre levantamentos, usando pontos de controle conhecidos ou correspondências.

Este recurso foi financiado por [QGIS 3D para Gêmeos Digitais de Código Aberto (campanha de financiamento coletivo)](https://www.lutraconsulting.co.uk/crowdfunding/qgis-3d-for-open-source-digital-twins)

Este recurso foi desenvolvido por [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)
## Layouts de Impressão
### Recurso: Adicionar controle de alinhamento horizontal para anotações de grade de mapa de layout
Em vez de sempre alinhar à esquerda as anotações de grade em mapas de layout, um novo controle permite que os usuários escolham o alinhamento. Isso é especialmente útil para anotações de várias linhas, que podem ser pouco atraentes quando alinhadas à esquerda no lado esquerdo do mapa.

Este recurso foi financiado por [LINZ](https://www.linz.govt.nz/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Refazer o tratamento do conjunto de camadas iniciais e sincronização em legendas de layout
O QGIS introduziu modos de sincronização de camadas para as legendas em layouts de impressão, em linha com o [QEP 253](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/253).<br />Isso remove a caixa de seleção "Atualização automática" existente para legendas de layout e, em vez disso, introduz uma caixa de combinação amigável que mostra os modos de população de legenda, incluindo:
- **Sincronizar com todas as camadas do projeto**: Esta opção corresponde ao comportamento atual da caixa de seleção "Sincronização automática". Se selecionada, todas as novas camadas adicionadas ao projeto aparecerão imediatamente na legenda, e quaisquer alterações feitas nessas camadas serão aplicadas imediatamente à legenda.
- **Sincronizar com camadas visíveis**: Esta opção considerará quais camadas estão visíveis atualmente no mapa vinculado ao item de legenda (ou árvore de camadas principal do projeto, se nenhum mapa estiver vinculado à legenda). Quando este modo estiver ativo, quaisquer alterações no conjunto de camadas visíveis no mapa farão com que as camadas da legenda sejam correspondidas a este conjunto de camadas visíveis. Observe que este modo difere da opção existente "Mostrar apenas itens no mapa vinculado" porque o modo "Sincronizar com camadas visíveis" não considera a extensão do mapa vinculado - se uma camada estiver marcada e visível para o mapa, ela será exibida na legenda, independentemente de todas as feições da camada caírem ou não fora da extensão visível do mapa. Como a opção "Sincronizar com todas as camadas do projeto", quaisquer alterações feitas nos nomes ou outras configurações relacionadas à legenda na árvore de camadas principal do projeto serão propagadas automaticamente para a legenda de layout.
- **Seleção manual de camadas**: Todo o conteúdo da legenda pode ser controlado manualmente pelo usuário, e nenhuma sincronização automática de quais camadas estão incluídas será aplicada. Este é o mesmo comportamento que ocorre atualmente no QGIS se a opção "atualização automática" estiver desmarcada.

A operação anterior "Atualizar tudo" nas legendas foi alterada para uma nova função "Redefinir", que restaurará a configuração da legenda respeitando o modo selecionado.<br />Esta alteração inclui uma nova configuração global que foi adicionada à página Opções - Layout, permitindo que os usuários контроle o modo padrão para legendas recém-criadas. Por padrão, o QGIS usará o modo "Sincronizar com camadas visíveis" para fornecer uma melhor experiência pronta para uso para usuários com grandes projetos; no entanto, os usuários podem restaurar o comportamento padrão anterior alterando esta configuração de acordo.

<img src="images/entries/3b47cf11887bdd0717b6cef55fdcb5f7b7ac0c13.gif" class="img-responsive img-rounded" />

Este recurso foi financiado pelo QGIS Danish User Group

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Adicionar controle definido por dados sobre a visibilidade da anotação de grade de mapa de layout e variáveis de expressão adicionais para grades
Isso permite o controle POR ANOTAÇÃO sobre a visibilidade do texto da grade do mapa. ex.: permite que anotações de grade individuais sejam ocultadas ou mostradas seletivamente. As variáveis de expressão `@grid_axis` e `@grid_number` estão disponíveis para uso na expressão. Novas variáveis de expressão também foram introduzidas, facilitando a realização de tarefas como ocultar seletivamente a primeira/última anotações de grade:
- @grid_count: Número total de linhas de grade visíveis para o eixo de grade atual.
- @grid_index: O índice da linha de grade sendo desenhada no momento (começando em 1 para a primeira linha de grade). O índice é específico para o eixo de grade atual.

Este recurso foi financiado por [LINZ](https://www.linz.govt.nz/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Permitir que geometrias de atlas redimensionem a moldura de itens de mapa
Uma nova moldura de recorte foi adicionada que, quando ativada, remodela as molduras dos itens de mapa de layout para corresponder à geometria (poligonal) da feição de atlas atual. Isso permite recorte e mascaramento flexíveis em itens de atlas, especialmente onde a cor de fundo da tela é parte integrante da renderização (p.ex., mapas base de mosaicos vetoriais).

<img src="images/entries/6cadd40d1ebfa64b6190c75334df0340c00a4d93.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://opengis.ch)
### Recurso: Novo tipo de gráfico de pizza
Um novo gráfico de pizza foi adicionado aos tipos de plotagem disponíveis no QGIS e em seu designer de layout.

<img src="images/entries/ae30dae66281636965dbff50915b96b6ecbabacc.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://opengis.ch)
### Recurso: Implementação de gráficos de layout de impressão
Um novo item de gráfico de layout foi adicionado, permitindo que os usuários aproveitem a renderização de gráficos em seus layouts de impressão e atlas. As configurações de gráfico são definidas usando um conjunto extensivo de propriedades fornecidas no painel de propriedades e vários subpainéis.<br />O item de gráfico cria visualizações a partir de séries de dados de valores X e Y, que são derivados de uma camada de origem que é configurada através do grupo de fonte de dados das propriedades do item. Cada série é definida usando expressões para avaliar os valores X e Y, bem como a possibilidade de filtrar a camada de origem, com cada propriedade configurada através de um subpainel. A iteração através da camada de origem pode ser ordenada, o que será levado em consideração pelos gráficos de barras/linhas.

<img src="images/entries/65b7cdfcb7c7595f007a1911e51894e3cfab80dc.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://opengis.ch)
### Recurso: Adicionar uma opção de atlas para limitar a renderização da camada de cobertura apenas à feição atual
Uma nova opção de atlas foi adicionada para limitar a renderização de feições na camada de cobertura apenas à feição atual, permitindo a exclusão dinâmica de outras feições sem exigir expressões complexas usando a feição de atlas ativa.

<img src="images/entries/7f1b58c91bf273f63b125dc5fe30327ae18068ed.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://opengis.ch)
### Recurso: Adicionar definir extensão para o item de camada no menu da barra de ferramentas do item de mapa
Uma nova ação de menu foi adicionada à barra de ferramentas para mapas de layout que permite aos usuários definir rapidamente a extensão de um determinado item de mapa para corresponder à extensão de uma camada espacial no projeto.

<img src="images/entries/e4ba1fa83ed9a5601b434666eb8952eb270b970e" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Mathieu Pellerin](https://opengis.ch)
### Recurso: Alças de rotação de item de layout totalmente novas
Alças de rotação foram adicionadas para o(s) item(ns) de layout selecionado(s), permitindo que os usuários ajustem a rotação do item e aperfeiçoem seus layouts.

<img src="images/entries/eaed49778b763c98749a2d37a9e4654602911616.png" class="img-responsive img-rounded" />

Este recurso foi financiado pela Cidade de Frankfurt – Stadtplanungsamt

Este recurso foi desenvolvido por [Mathieu Pellerin](https://opengis.ch)
## Expressões
### Feição: Adicionar função de geometria "equals"
Uma nova função de geometria `equals(geometry1, geometry2)` foi adicionada, a qual testará a igualdade de duas geometrias (da mesma maneira que `overlay_equals`).

<img src="images/entries/8bd21615869e1defb47183b43aa131ecb2dbab17.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Recurso: Adicionar funções de expressão para trabalhar com modelos magnéticos
Novas expressões para manipulação de detalhes de modelos magnéticos estão agora disponíveis, incluindo::
- magnetic_declination: Retorna a declinação de um campo magnético em um ponto, em graus a leste do norte
- magnetic_inclination: Retorna a inclinação de um campo magnético em um ponto, em graus para baixo a partir do horizontal
- magnetic_declination_rate_of_change: Retorna a taxa de variação da declinação de um campo magnético em um ponto, em graus por ano
- magnetic_inclination_rate_of_change: Retorna a taxa de variação da inclinação de um campo magnético em um ponto, em graus por ano

Isto é altamente útil para metadados em leiautes de impressão e

<img src="images/entries/54affd11032e735eee18b4ef94d8f654a8d7acf8.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [LINZ](https://www.linz.govt.nz/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Adicionar as funções extract_degrees, extract_minutes, extract_seconds
Essas funções são projetadas para facilitar a personalização da exibição de uma anotação de grade baseada em grau, permitindo a extração fácil dos componentes individuais do valor de grau decimal para formatação individual (p.ex., exibir os graus em negrito)
- extract_minutes: Extrai o número inteiro de minutos de um valor em graus decimais. Os componentes de graus e segundos são ignorados. Os valores de minutos extraídos serão truncados em direção a zero (não arredondados), e serão sempre um valor positivo.
- Extrai o número decimal de segundos de um valor em graus decimais. Os componentes de graus e minutos são ignorados. O valor de segundos extraído será sempre um valor positivo.
- Extracts the decimal number of seconds from a decimal degrees value. The degrees and minutes components are ignored. The extracted seconds value will always be a positive value.

<img src="images/entries/afca4fe52738eae1b242ae2720e0bbbb97f119fe.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [LINZ](https://www.linz.govt.nz/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Feature: Add unaccent function based on PostgreSQL unaccent
A new unaccent method is provided that removes accents (diacritic signs) from lexemes, e.g `unaccent( "ï" )`.

<img src="images/entries/1d59428a063df21c5d83676b45e83771e56f5aca.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Tudor Barascu](https://github.com/tudorbarascu)
### Recurso: Adicionar expressão substr_count
A nova expressão `substr_count` simplesmente permite que os usuários contem as ocorrências de uma substring dentro de uma string.

<img src="images/entries/09cbb9e54d4b4326ced2b4bdcf8c93736960af0a.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Tudor Barascu](https://github.com/tudorbarascu)
### Feature: Add some timezone related expression functions
Adds some functions for working with timezones in expressions:
- `timezone_id`: Retorna a string de ID para um objeto de fuso horário, usando IDs do banco de dados de fuso horário IANA.
- `get_timezone`: Retorna o objeto de fuso horário associado a um valor de data e hora.
- `convert_timezone`: Converte um objeto de data e hora para um fuso horário diferente.
- `set_timezone`: Define o objeto de fuso horário associado a um valor de data e hora, sem alterar os componentes de data ou hora. Esta função pode ser usada para substituir o fuso horário de uma data e hora.
- `set_timezone`: Sets the timezone object associated with a datetime value, without changing the date or time components. This function can be used to replace the timezone for a datetime.

<img src="images/entries/67fe7d4aa19caa1698e52c9d27e2dd954b809bb9.png" class="img-responsive img-rounded" />

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
## Digitalização
### Recurso: Ferramenta de mapa Bézier
Novos controles de GUI para digitalização de partes usando curvas NURBS são fornecidos pela adição do modo de curva "polibézier" / "forma livre", que usa âncoras e alças para controlar a forma da curva de maneira semelhante a muitas ferramentas de design gráfico.<br />Os usuários podem clicar e arrastar para adicionar um ponto com alças, e redefinir alças em um ponto usando `alt+click`.

<img src="images/entries/584c6a12ea7a79081fa1fce9f86d9c7d80ecf31c.png" class="img-responsive img-rounded" />

Esta funcionalidade foi financiada por [City of Frankfurt – Stadtplanungsamt e Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Loïc Bartoletti](https://github.com/lbartoletti)
### Recurso: Adicionar valores flutuantes de área e comprimento total/perímetro na janela acoplável de CAD
Novos valores flutuantes são fornecidos na interface de ferramentas CAD de digitalização avançada, fornecendo a opção de mostrar valores de área e comprimento total/perímetro usando cálculos cartesianos ou elipsoidais com base na seleção do usuário (observe que as ferramentas CAD usam coordenadas cartesianas para digitalização, o que pode resultar em diferenças entre os valores elipsoidais exibidos).

<img src="images/entries/03e5d6b7b5c5ad9449f6abcb73c3dc21706b5ec5.png" class="img-responsive img-rounded" />

Este recurso foi financiado pelo [QGIS Danish User Group](https://qgis.dk/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Adicionar ferramenta de mapa para manipular chanfro e filete de polígonos
Uma nova ferramenta de mapa de digitalização permite aos usuários aplicar chanfro ou filete em polígonos.

<img src="images/entries/58ace0c2995032999b366d0171a78857e687d3c4.png" class="img-responsive img-rounded" />

Esta funcionalidade foi financiada por [City of Frankfurt – Stadtplanungsamt e Oslandia](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Benoit D.-M. - oslandia](https://github.com/benoitdm-oslandia)
## Gestão de dados
### Feature: Enhanced COG support for raster exports
The Raster Exports and Save dialogs now support explicit options to specify that the output should be exported with Cloud Optimized GeoTIFF optimization, with additional COG-specific pyramid features, including improvements for:
- tratamento de erros
- operações de geração de pirâmide
- Note que isso requer GDAL \>= 3.13.0

Note that this requires GDAL \>= 3.13.0

<img src="images/entries/60cec0aa212eb189e7749c242ba1ca49423ca845.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Este recurso foi desenvolvido por [Even Rouault](https://github.com/rouault)
### Recurso: Copiar valores de atributos brutos
O QGIS agora torna os valores de atributos brutos (originais) visíveis e copiáveis tanto nas tabelas de atributos quanto na interface de Identificar Resultados.<br />Em versões anteriores, os valores de dados eram copiados apenas em sua forma "representada", ex.: os valores que são avaliados por configurações de localidade, expressões ou valores de exibição (ex.: valores de chave estrangeira).<br />A nova opção "Copiar Conteúdo de Célula Bruto", disponível no menu de contexto, copiará valores literais dos dados de origem para a área de transferência.

<img src="images/entries/cbc449f46c49440ac88d7f89a36e490d4d1deb20.png" class="img-responsive img-rounded" />

Este recurso foi financiado pelo Cantão de Solothurn

Este recurso foi desenvolvido por [signedav](https://github.com/signedav)
### Recurso: Permitir o armazenamento de comentários em projetos QGIS armazenados no PostgreSQL
Os projetos do QGIS armazenados no PostgreSQL agora podem incluir comentários com informações adicionais, que são exibidos no navegador usando uma dica de ferramenta.

<img src="images/entries/fa9f5d8b4ba7be7475799d104df2c4e96cc26f71.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Permitir camadas nomeadas como saída temporária
Esta funcionalidade permite ao usuário nomear uma camada de saída temporária que é o resultado de um algoritmo de processamento. O fato de a camada ser temporária é identificável pelo ícone temporário (chip de memória) exibido antes do nome da camada definido pelo usuário.

<img src="images/entries/3fec097dc50545f03ab62e3cff5688b719d23916" class="img-responsive img-rounded" />

Este recurso foi financiado pelo grupo de usuários QGIS DK

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Possibilidade de alterar o nome da camada no painel de camadas ao salvar uma camada rascunho
Ao salvar uma camada de rascunho como uma camada permanente com um novo nome (um nome de arquivo diferente do nome no painel de camadas), uma barra de mensagem é exibida. Nesta barra de mensagem, o usuário pode escolher alterar automaticamente o nome no painel de camadas para o novo nome da camada.<br />Esta barra de mensagem só é exibida se a camada for salva com um novo nome e, atualmente, isso funciona apenas para alguns tipos de arquivo (funciona para GeoPackages, mas não para arquivos shapefile).

<img src="images/entries/f4d0c0c524eed26129c8c59c406018085e071220" class="img-responsive img-rounded" />

Este recurso foi financiado pelo grupo de usuários QGIS DK

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Sugerir um nome de arquivo ao exportar uma camada ou grupo como arquivo de definição de camada
Ao salvar uma camada ou um grupo de camadas como um arquivo de definição de camada (.qlr), o campo de nome de arquivo era deixado vazio por padrão. O QGIS agora preenche o nome da camada ou grupo como uma sugestão para o nome do arquivo para reduzir o esforço nas exportações de estilo.

Este recurso foi desenvolvido por [pgipper](https://github.com/pgipper)
## Formulários e Widgets
### Recurso: Adicionar a capacidade de pré-visualizar o formulário de atributos dentro do diálogo de propriedades da camada vetorial
O QGIS agora oferece a capacidade de pré-visualizar um formulário de atributos ao configurá-lo dentro do diálogo de propriedades da camada vetorial.

<img src="images/entries/c0bb362e1f57600a820c2d185f77993abbd48318.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Refinar a reutilização do último valor e introduzir alternância de lembrança
Os formulários de atributos do QGIS agora incluem uma experiência de usuário aprimorada para lidar com a reutilização de valores "último capturado" em formulários. Um ícone de alfinete nos formulários fornecerá aos usuários feedback visual sobre se o valor de um campo será lembrado e reutilizado, e fornecerá um botão de alternância ativo para controlar se ele deve continuar sendo reutilizado. Aprimoramentos adicionais na configuração do formulário permitem definir políticas de reutilização em nível de sessão, o comportamento padrão para políticas de reutilização (ativado/desativado) e a capacidade de desativar políticas de reutilização em todos os campos de uma camada.

<img src="images/entries/b06e53bc63de8ea4643beb74c69781076b613d07.png" class="img-responsive img-rounded" />

Este recurso foi financiado por DB Fahrwegdienste GmbH

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
## Camada legenda
### Recurso: Adicionar controle sobre se as camadas são incluídas nas legendas automáticas do layout de impressão
Uma nova configuração foi adicionada na aba de legenda das propriedades da camada (para camadas raster, vetoriais, de malha e de nuvem de pontos) para "Incluir automaticamente nos itens da legenda do layout de impressão". Esta configuração está marcada por padrão. Os usuários devem desmarcá-la para excluir essa camada das legendas do layout de impressão.<br />Isso também foi adicionado à página de legenda para camadas de malha e de nuvem de pontos, com a configuração genérica para controlar widgets de legenda incorporados.

<img src="images/entries/798344535f33fdaf2047bfbd3070def6d28bb6fb.png" class="img-responsive img-rounded" />

Este recurso foi financiado pelo [QGIS Danish User Group](https://qgis.dk/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Fontes de perfil de elevação personalizadas
O QGIS agora inclui comportamentos interativos mais poderosos para Perfis de Elevação, incluindo a alteração da visibilidade da camada e da ordem de renderização nas telas relacionadas e a vinculação da árvore de camadas do projeto às fontes do gráfico de perfil.<br />Esta funcionalidade é habilitada pela introdução da classe `QgsLayerTreeCustomNode`, que permite a representação de objetos de aplicação (diferentes de camadas e grupos) nas árvores de camadas do QGIS.

<img src="images/entries/8218225f95e403fe8e543f34b0427561371265b6.png" class="img-responsive img-rounded" />

Este recurso foi financiado pelo [grupo de usuários do QGIS da Suíça](https://qgis.ch/)

Este recurso foi desenvolvido por [Germap](https://github.com/gacarrillor)
## Processamento
### Recurso: Algoritmos nativos de orientação de polígonos
Novos algoritmos para **Forçar polígonos no sentido horário** (`native:forcecw`) e **Forçar polígonos no sentido anti-horário** (`native:forceccw`) foram adicionados aos algoritmos de processamento.<br />Forçar polígonos no sentido horário replica a operação existente "Forçar regra da mão direita" e força geometrias de polígonos a respeitarem a convenção em que o anel externo é orientado no sentido horário e os anéis internos no sentido anti-horário.<br />Forçar polígonos no sentido anti-horário executa o inverso e força geometrias de polígonos a respeitarem a convenção em que o anel externo é orientado no sentido anti-horário e os anéis internos no sentido horário.

<img src="images/entries/a0c4136c269a5cd474bdc29e15c26831baa8706f.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Recurso: Configurar componentes do modelo usando um painel embutido em vez de diálogos modais
Um novo painel de configuração foi adicionado, acoplado ao lado direito do designer de modelos do Processamento, o que permite a edição de componentes do modelo sem diálogos modais, replicando a experiência do usuário do Painel de Estilização de Camadas. Isso melhora a experiência do usuário para a edição de modelos e evita que os modais de configuração do modelo bloqueiem a interação do usuário com outros elementos do QGIS enquanto os componentes do modelo estão sendo editados. Os usuários ainda podem acessar os diálogos ao clicar duas vezes em um item.

<img src="images/entries/c6368e5609a680adf719ca6cd1a95739278db0d2.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Canning](https://www.canning.wa.gov.au/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Adicionar algoritmos de validação de análise de rede
Dois novos algoritmos úteis para validar redes foram adicionados:
- Validar rede
- Extrair pontos finais da rede

**Validar rede**<br />Este algoritmo analisa uma camada vetorial de rede para identificar erros de dados e topologia que possam afetar as ferramentas de análise de rede (como o caminho mais curto). As verificações opcionais incluem:
1. Validando o campo 'Direção' para garantir que todos os valores do campo de direção na camada de entrada correspondam aos valores configurados de avanço/retrocesso/ambos. Erros serão relatados se o valor do campo de direção não for nulo e não corresponder a um dos valores configurados.
2. Verificando a separação entre nós. Esta verificação identifica nós do grafo da rede que estão mais próximos de outros nós do que a distância de tolerância especificada. Isso geralmente indica falhas de encaixe ou segmentos curtos na camada de entrada. No caso de um nó violar esta condição com vários outros nós, apenas a violação mais próxima será relatada.
3. Verificando a separação entre nó e segmento: Esta verificação identifica nós que estão mais próximos de um segmento de linha (p.ex., uma aresta do grafo) do que a distância de tolerância especificada, sem estar conectados a ele. No caso de um nó violar esta condição com várias outras arestas, apenas a violação mais próxima será relatada.

Duas camadas são geradas como saída por este algoritmo:
1. Uma saída contendo feições da camada de rede original que falharam nas verificações de validação de direção.
2. Uma saída representando as localizações de nós problemáticos com um campo 'error' explicando o erro. Esta é uma camada de linhas, onde as feições de saída unem o nó problemático ao nó ou segmento que falhou nas verificações de tolerância.

**Extrair pontos finais da rede**<br />Este algoritmo extrai os pontos finais (nós) de uma camada de linhas de rede. Duas definições estão disponíveis para identificar pontos finais:
1. Nós com apenas todas as arestas de entrada ou todas de saída: Identifica nós 'Fonte' ou 'Sumidouro' com base na direção do fluxo. Estes são nós onde o fluxo pode começar (apenas saída) ou parar (apenas entrada).
2. Nós conectados a uma única aresta: Identifica 'becos sem saída' ou 'pêndulos' topológicos, independentemente da direcionalidade. Isso verifica se o nó está conectado a apenas um outro nó distinto.

<img src="images/entries/a26779141bcb3e43adeea67400b4666419f3a17f.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Canning](https://www.canning.wa.gov.au/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Adicionar algoritmo de suavização de raster preservador de feições
Esta é uma portabilidade do algoritmo equivalente da ferramenta Whitebox, implementando a lógica descrita em Lindsay, John et al (2019): LiDAR DEM Smoothing and the Preservation of Drainage Features.<br />É eficaz na remoção da rugosidade da superfície de MDE sem alterar significativamente feições acentuadas como quebras de declive, margens de riachos ou taludes de terraço.<br />Isso o torna superior aos filtros passa-baixa padrão (p.ex., média, mediana, Gaussiana) ou reamostragem, que frequentemente borram feições topográficas distintas.<br />O algoritmo funciona em três etapas:
1. Calculando vetores 3D normais de superfície para cada célula de grade.
2. Suavizando o campo vetorial normal usando um filtro que aplica mais peso a vizinhos com normais de superfície semelhantes (preservando arestas).
3. Atualizando iterativamente as elevações no MDE para corresponder ao campo normal suavizado.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Adicionar algoritmo nativo de desfoque gaussiano raster
Permite aplicar um desfoque gaussiano a uma camada raster

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Adicionar algoritmo nativo de curvatura total da biblioteca de análise de terreno
Adiciona o algoritmo de Curvatura total ao Processamento. O filtro de curvatura total já existe na biblioteca de análise de terreno há anos, mas nunca foi exposto na GUI. Agora ele está exposto na estrutura de Processamento junto aos filtros de análise de terreno existentes.

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Expor NODATA e opções de criação raster para saídas nas ferramentas de análise de terreno
Expõe NODATA de saída e opções de criação raster nas ferramentas nativas de análise de terreno raster (declividade, aspecto, relevo sombreado, índice de rugosidade).

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Adicionar algoritmo de Processamento GDAL de identificação de conjunto de dados
Um novo algoritmo de Identificação de dados permite a extração automatizada de metadados usando GDAL.<br />Este algoritmo requer GDAL \>= 3.13.0, pois utiliza os novos recursos de [gdal dataset identify](https://gdal.org/en/stable/programs/gdal_dataset_identify.html).

<img src="images/entries/76dfc1189b899bedaa208692766fc765ccb76175.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Este recurso foi desenvolvido por [Even Rouault](https://github.com/rouault)
### Recurso: Adicionar uma forma de especificar o formato raster em saídas de algoritmos de processamento
Este recurso permite especificar o formato de saída para rasters usando sinalizadores de configuração do GDAL, principalmente para impor saídas do tipo Cloud Optimized GeoTiff.<br />Nas versões anteriores, o formato de saída era baseado na extensão do formato de arquivo, o que falha para COG, já que os drivers GDAL GTiff e COG usam a extensão `.tif/.tiff`. Os usuários agora podem especificar explicitamente `-of COG` para forçar exportações COG.

Este recurso foi financiado por [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Este recurso foi desenvolvido por [Even Rouault](https://github.com/rouault)
### Recurso: Mostrar a contagem de feições fluindo através de um modelo dentro do designer de modelos
A capacidade tão solicitada de mostrar o número de feições fluindo através do modelo foi adicionada. O número de feições está anexado ao link que entra e sai entre os algoritmos, e aplica-se apenas a camadas vetoriais. A exibição da contagem de feições pode ser desativada usando a opção "Mostrar contagem de feições" no menu de visualização.<br />Nota: Para poder exibir a contagem de feições, o modelo precisa ser executado pelo menos uma vez primeiro.

<img src="images/entries/468164c721e2407abaf86e0629d35377741dc2a6.png" class="img-responsive img-rounded" />

Este recurso foi financiado pelo grupo de usuários do QGIS Suíça

Este recurso foi desenvolvido por [Celia Buira](https://github.com/CeliaBuira)
### Recurso: suporte a max-triangle-edge-length no algoritmo PDAL Exportar para raster (TIN)
O suporte para o parâmetro max-triangle-edge-length foi adicionado ao algoritmo PDAL Exportar para raster (TIN), para que triângulos onde o comprimento da borda seja maior que o limite especificado possam ser ignorados.<br />Este recurso requer PDAL \>= 2.6.0 e wrench \>=1.2.2.

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Atualização do Modelador de modelos
O Modelador de Modelos do QGIS passou por uma atualização significativa na forma como lida com os valores de entrada e saída entre nós para fornecer feedback visual de maneiras muito mais significativas.<br />Os parâmetros individuais para configuração de nós agora estão expostos, e as conexões entre valores de ferramentas e variáveis são conectadas aos nós nos parâmetros específicos onde são inseridos e saídos correspondentemente.<br />Os valores dos parâmetros são codificados por cores por tipo de dado (incluindo tipos de dados genéricos como inteiro e string, mas também tipos complexos específicos do QGIS, como camadas vetoriais e raster), permitindo indexação visual aprimorada e rastreabilidade das operações de dados à medida que fluem pelo modelo.

<img src="images/entries/92bf8916e1ddc8d0e44b31f130d2029ac93b438f.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [Géo2France](https://www.geo2france.fr/portal/public/overview)

Este recurso foi desenvolvido por [Jonathan Lurie](https://github.com/jonathanlurie)
### Recurso: Permitir que o algoritmo Reprojetar Camada transforme coordenadas Z
Um parâmetro booleano opcional foi adicionado ao algoritmo *Reprojetar camada*, o qual permite a transformação de coordenadas Z.

<img src="images/entries/b93161af43e09fc6189680f8f8b323b86555d499.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Adicionar algoritmo para criar GeoTIFFs Otimizados para Nuvem a partir de fonte de diretório
Um novo algoritmo para Criar GeoTIFF Otimizado para Nuvem foi adicionado, permitindo a criação de COGs para um conjunto de arquivos raster de entrada fornecidos em uma pasta dedicada e usando o GDAL para realizar uma conversão em lote dos arquivos de entrada.

<img src="images/entries/7a822b6086fbf156b8f3528499f78a5d83eb7b29.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Adicionar algoritmo de processamento de eixo medial aproximado SFCGAL
Um novo algoritmo de processamento para aproximar o eixo medial foi adicionado, baseado no backend SFCGAL recém-integrado.<br />O algoritmo de eixo medial aproximado gera um esqueleto simplificado de uma forma aproximando seu eixo medial. A saída é uma coleção de linhas que seguem a estrutura central da forma. O resultado é um conjunto de curvas fino e estável que captura a principal topologia ignorando ruídos. Este algoritmo ignora as dimensões Z. Se a geometria for 3D, o eixo medial aproximado será calculado a partir de sua projeção 2D.

<img src="images/entries/0804299923000a846f55b0b8fb0b50e19e3893d5.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
### Recurso: Configurações de Escala e Resolução para extração WMS
O QGIS agora permite que os algoritmos de Extração Raster funcionem com WMS solicitados em uma dada escala, de modo que a renderização dependente de escala (simbologia/rotulagem) seja preservada no raster de saída.<br />Os algoritmos melhorados são `Recortar raster por extensão` e `Recortar raster por camada de máscara`.<br />Um novo painel de opções avançadas é fornecido em camadas WMS quando usadas como fonte nestes algoritmos, o qual fornece opções para:
- **Escala de referência**: A escala na qual o raster WMS deve ser solicitado/renderizado.
- **Resolução do serviço**: A resolução (em DPI) usada pelo servidor para renderizar o raster WMS (por padrão, 96 dpi).<br />Essas alterações foram habilitadas pela introdução das classes `QgsProcessingRasterLayerDefinition` e `QgsWmsUtils`.

<img src="images/entries/532bbcaddf65f8d815ecdddd48ed71b067cdb855.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Germap](https://opengis.ch)
### Recurso: Adicionar parâmetro de camada de saída de feições duplicadas ao algoritmo Excluir geometrias duplicadas
Este recurso estende o algoritmo de processamento "Excluir geometrias duplicadas" para que as feições duplicadas identificadas que são excluídas possam ser extraídas e salvas como um arquivo distinto para análises posteriores.

<img src="images/entries/85ee1e8469a32c107d2bfc08ec468915399689a7.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Recurso: Adicionar algoritmos para filtrar partes por comprimento/área
Estes novos algoritmos, "Remover partes por comprimento" e "Remover partes por área", filtram partes de geometrias de uma camada vetorial verificando sua área ou comprimento em relação a um parâmetro de tamanho mínimo.<br />Se a geometria de entrada for uma geometria multipartes, as partes serão filtradas por seus tamanhos individuais. Se nenhuma parte corresponder ao tamanho mínimo exigido, a feição será ignorada e omitida da camada de saída. Se a geometria de entrada for uma geometria de parte simples, a feição será ignorada se o tamanho da geometria estiver abaixo do tamanho exigido e omitida da camada de saída. Os atributos não são modificados.

<img src="images/entries/a3a539941a16aa0765fd05436e4e7228e3864553.png" class="img-responsive img-rounded" />

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Adicionar SRC de destino opcional para o algoritmo Empacotar Camadas
Permite que as camadas sejam transformadas em um SRC de saída específico, se definido.

Esta funcionalidade foi financiada por [North Road](https://north-road.com/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Algoritmo Empacotar Camadas - exportar apenas feições que intersectam uma extensão dada
Um parâmetro opcional para `Extensão` foi adicionado ao algoritmo Empacotar Camadas, permitindo que os usuários exportem apenas feições que intersectam uma extensão dada de todas as camadas selecionadas. Se nenhuma das feições de uma camada selecionada específica intersectar a extensão dada, a camada ainda será criada e estará vazia no GeoPackage de saída.

<img src="images/entries/33644c3a135003c6e8df79e9eda8878004b6ea28" class="img-responsive img-rounded" />

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Germap](https://github.com/gacarrillor)
### Recurso: Tamanho ilimitado da tela do modelo no designer de modelos
Versões anteriores do designer de modelos do QGIS tinham um tamanho de tela fixo de 4000 x 4000, e novos modelos começavam no canto superior esquerdo da tela, o que podia causar frustração quando os elementos saíam dos limites. O construtor de modelos do QGIS agora gerenciará dinamicamente a área de rolagem e proporcionará uma experiência de usuário muito mais suave.

<img src="images/entries/6347778c8c50b9fa330e4985d19b980c2c8b676f.png" class="img-responsive img-rounded" />

Este recurso foi financiado pela região de Hauts-de-France

Este recurso foi desenvolvido por [Celia Buira](https://github.com/CeliaBuira)
## Opções de aplicativo e projeto
### Recurso: Atualização automática do OAuth2
O QGIS agora inclui um mecanismo de atualização automática para conexões OAuth2.<br />Uma limpeza de cache para interromper a atualização automática é acionada periodicamente e quando uma camada é removida do projeto. Isso é necessário para evitar a atualização desnecessária e interminável de tokens não utilizados.

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
### Recurso: Aprimoramento de confiabilidade de projeto para código embarcado
O QGIS agora inclui um mecanismo de "confiabilidade" em nível de projeto que concede ou nega a execução de código Python embarcado dentro dos projetos. Isso é implementado em alinhamento com a [QEP de Projetos e Pastas Confiáveis](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-336-trusted-projects-and-folders.md).<br />Conforme estabelecido na QEP, os tipos de código embarcado cobertos são:
- macros;
- funções de expressão;
- ações; e
- código de inicialização do formulário de atributos

Isso dá aos usuários a capacidade de permitir a execução de código granular no nível do projeto, em vez de configurações globais limitadas apenas pela configuração do perfil do usuário.<br />O QGIS fornecerá aos usuários um diálogo de confiabilidade do projeto para oferecer informações genéricas sobre quais recursos permitir, bem como pré-visualizar o código de acordo. Configurações globais são fornecidas para permitir ou negar a execução de recursos nos níveis de projeto e caminho.

<img src="images/entries/8325ef4b8268626c5af3c9699370dbeb6faedcd4.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Gerenciador de Perfil de Elevação
O QGIS agora vincula o tratamento de perfis de elevação do aplicativo a um novo gerenciador de perfis de elevação em nível de projeto. Agora, os perfis de elevação armazenados no projeto podem ser reabertos após a abertura de um projeto, e as alterações feitas no perfil serão armazenadas no projeto.<br />Há também um diálogo de gerenciador de perfil de elevação totalmente funcional, capaz de exibir, renomear e remover perfis de elevação do projeto.

Este recurso foi financiado pelo [Erftverband](https://www.erftverband.eu/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Suporte à localização de metadados de projeto/camada
O suporte à tradução foi adicionado para alguns valores-chave de metadados de projeto e camada ao sistema de tradução de projetos do QGIS. Este aprimoramento garante que a tradução do projeto possa usar os valores de metadados relevantes para itens de layout, como rótulos, decorações da tela do mapa, etc.<br />*Isso é financiado por meio de um esforço contínuo para adicionar suporte a projetos localizados/traduzidos no QField*

Este recurso foi desenvolvido por [Mathieu Pellerin](https://github.com/nirvn)
### Recurso: Adicionar configuração de projeto para habilitar o modo exclusivo de dica de mapa HTML GetFeatureInfo
Uma nova configuração de projeto para o QGIS Server é fornecida para habilitar o modo exclusivo de dica de mapa HTML GetFeatureInfo.<br />[Isso permite que o QGIS Server use o parâmetro de fornecedor WMS](https://docs.qgis.org/3.40/en/docs/server_manual/services/wms.html#with-maptip) `WITH_MAPTIP=HTML_FI_ONLY_MAPTIP` e use apenas a dica de mapa para a resposta HTML GetFeatureInfo.

<img src="images/entries/5cefab81d09c5bf0e1b757238d74940a2c9d9c55" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Björn Hinkeldey](https://github.com/pathmapper)
## Gráficos de Perfil
### Recurso: Adicionar opção para sincronizar camadas de perfil de elevação com camadas do projeto
Esta nova opção está disponível no menu de configurações de um perfil de elevação como "Sincronizar Camadas com o Projeto". Ela vem desmarcada por padrão, mas quando marcada, as camadas do perfil de elevação corresponderão exatamente à estrutura de camadas da tela principal do projeto, incluindo grupos e ordens de camadas.<br />Grupos não podem ser criados no perfil de elevação. Quaisquer alterações feitas na árvore de camadas do projeto principal serão refletidas imediatamente na configuração de camadas do perfil de elevação.

Este recurso foi financiado pela [Lutra](https://www.lutraconsulting.co.uk/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
### Recurso: Renderizar nuvem de pontos como uma linha de elevação contínua
Os gráficos de perfil do QGIS agora incluem a capacidade de exibir o perfil de elevação de uma camada de nuvem de pontos como uma linha de elevação contínua em vez de pontos individuais, permitindo que nuvens de pontos sejam renderizadas de forma semelhante a camadas vetoriais ou raster. Os usuários podem ajustar a configuração de tolerância para melhorar os resultados quando há poucos pontos presentes na vista, sem triangular a camada inteira

<img src="images/entries/ab52589956629cc34cb09bef22e63478a65a96bf.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [Agência Dinamarquesa de Dados Climáticos](https://www.klimadatastyrelsen.dk/)

Este recurso foi desenvolvido por [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)
### Recurso: Mostrar proporção de escala distância:elevação no menu de configurações do perfil
Um novo elemento foi adicionado para exibir a proporção atual de escala distância:elevação para gráficos de perfil de elevação. O elemento também pode ser usado para definir uma proporção específica. Se a opção "bloquear" estiver habilitada para o gráfico, essa proporção de escala será usada em vez da proporção padrão 1:1 ao aplicar zoom e navegar pelo gráfico.

<img src="images/entries/a4300b20ef89e4ad71f70a114af7438e4eff9cfb" class="img-responsive img-rounded" />

Este recurso foi financiado pelo [Erftverband](https://www.erftverband.eu/)

Este recurso foi desenvolvido por [North Road](https://north-road.com/)
## Navegador
### Recurso: Mover várias tabelas no banco de dados para outro esquema
Permitir que várias tabelas sejam movidas para o esquema especificado de uma só vez.

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Comentário de tabela de DB no navegador
O navegador do QGIS agora inclui a opção de editar diretamente o **Comentário da tabela** para bancos de dados que suportam esta funcionalidade.

<img src="images/entries/84b05ee5021e434fc16c6bc60bb1695584de7ecb.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Adicionar a criação ou exclusão de índice espacial ao menu Gerenciar no navegador
Uma nova opção de menu de contexto foi adicionada para **criar** ou **excluir** índices espaciais em provedores que o suportam.

<img src="images/entries/797d36c2dd01a3e0120c3835d360861033d5b516.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
## Provedores de dados
### Recurso: Adicionar suporte para GML como formato de feição para OAPIF
A configuração da fonte OGC API for Features agora inclui suporte para saídas GML. Os usuários podem selecioná-lo na caixa de combinação no diálogo "Modificar Conexão WFS" se o servidor o expuser como um formato de feição.<br />Vários cenários são suportados:
- As fontes podem ser acessadas com ou sem um esquema XML disponível (através de um link rel=describedby). Assim como no WFS, o esquema XML pode ser examinado com o analisador de esquema simples do QGIS ou com o do GDAL GMLAS, dependendo do "Modo de feição" selecionado.
- As feições podem ser recuperadas com ou sem um link de download em massa disponível (fornecido através de um link rel=enclosure)

Este recurso foi desenvolvido por [Even Rouault](https://github.com/rouault)
### Recurso: Permitir que usuários do OAPIF selecionem um formato alternativo ao GeoJSON para baixar feições
Os serviços de feição servidos de fontes OGC API for Features que respeitam o parâmetro `outputFormat` em URIs de conexão devem suportar formatos de saída adicionais para recuperar feições (p.ex., FlatGeoBuf, GeoJSON, etc.). Isso permite que os usuários selecionem opções de recuperação de feições diferentes do GeoJSON de fontes que o suportam para melhorar o desempenho, compatibilidade ou extensibilidade de acordo com suas necessidades.<br />No diálogo de conexão de serviço, os usuários podem usar a nova caixa de combinação para selecionar seu formato de saída preferido. Além disso, uma nova configuração global para configurar "lastFeatureFormatEncoding" permite que o valor definido anteriormente seja o padrão para novas conexões.

<img src="images/entries/3f0add13c921416314030ca3f9ff12118dd288b2.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Este recurso foi desenvolvido por [Even Rouault](https://github.com/rouault)
### Recurso: Permitir atualização e exclusão de domínios de campo no GPKG
Novos itens de menu permitem aos usuários atualizar e excluir domínios de campo em fontes de dados GPKG. Requer GDAL \>= 3.12

<img src="images/entries/3e5c8b252b192ecd9022ac7a0a638307c46bc52f.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Salvar e importar projetos do QGIS para o PostgreSQL via navegador
O QGIS agora suporta nativamente a capacidade de salvar o projeto atual do QGIS em um banco de dados PostgreSQL, bem como importar projetos do QGIS de uma pasta para um banco de dados PostgreSQL.<br />Foram adicionadas duas novas entradas de menu para conexões PostgreSQL:
- Uma para salvar o projeto do QGIS aberto atualmente diretamente no esquema.
- O segundo item permite a importação em lote de projetos do QGIS para o esquema. Os nomes dos projetos são verificados quanto a colisões de nomes, e valores de sufixo de incremento automático (p.ex., `_1`, `_2`, etc.) são adicionados se o nome do projeto já existir no esquema.

<img src="images/entries/b139e1711b8d62c9064db1df0e8bce5b242cea96.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Adicionar informações de Propriedades da camada ao provedor PostgreSQL
O QGIS inclui informações adicionais nas **Propriedades da camada** para camadas do PostgreSQL, incluindo:
- Privilégios do usuário em relação à tabela
- Estimativa de linhas
- Informações sobre índices espaciais

<img src="images/entries/37e33067b2665adbfd5202b1825df30a71b1ce37.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Adicionar método de autenticação para o Planetary Computer
Um novo método de autenticação é fornecido para uso com o catálogo STAC do Microsoft Planetary Computer. O planetary computer requer o uso de tokens de assinatura SAS para acessar os dados da maioria dos ativos, algo que foi implementado no complemento STAC antigo, mas que estava faltando na implementação principal do STAC.<br />Existem dois modos para o novo método de autenticação:
- Um é para a versão aberta do Planetary Computer, realizando a assinatura SAS para ativos
- O segundo é para o Planetary Computer Pro GeoCatalogs, onde, além da assinatura SAS de ativos, também é necessária uma autenticação OAuth2<br />O novo método de autenticação pode ser usado com conexões STAC ou aplicado diretamente a camadas individuais de gdal ou nuvem de pontos cuja fonte de dados está no planetary computer. Quando uma camada é adicionada a partir de um catálogo STAC ou diretamente usando o gerenciador de fonte de dados, o `authcfg` será anexado ao seu URI para que o QGIS use essa configuração para as solicitações de rede. A codificação/decodificação do Authcfg também foi adicionada a camadas de nuvem de pontos.

<img src="images/entries/0ed79ce1c54933c720853f364cdd505ea4292261.png" class="img-responsive img-rounded" />

Este recurso foi financiado pela Microsoft

Este recurso foi desenvolvido por [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)
### Recurso: Versionamento de projeto QGIS no PostgreSQL
Para projetos do QGIS que aproveitam a funcionalidade de serem armazenados diretamente no PostgreSQL, o controle de versão automático pode ser ativado, o que permite aos usuários salvar, carregar, editar e restaurar cópias históricas de seu projeto. O processo é tratado principalmente por uma função e uma operação de gatilho no banco de dados PostgreSQL, e vários novos itens de menu e diálogos foram fornecidos para permitir aos usuários controle granular sobre o processo de gerenciamento de versão.

<img src="images/entries/e6362175a8d1662e590efecd2b1e48f62ec79c51.png" class="img-responsive img-rounded" />

Este recurso foi financiado por Ocean Winds

Este recurso foi desenvolvido por [Jan Caha](https://github.com/JanCaha)
### Recurso: Armazenar conexões disponíveis e formato de imagem padrão
Armazena nas configurações o formato preferido para uma conexão WMS.

Permite detectar os formatos efetivamente anunciados pelo servidor e os armazena nas configurações para uso futuro.

<img src="images/entries/9736fdc6bcb34c3bbdf6d85cf3d9eaa567176313.png" class="img-responsive img-rounded" />

Este recurso foi financiado por [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## QGIS Server
### Recurso: Tentar recarregar camadas de projeto inválidas
No QGIS Server, há uma opção para ignorar camadas ruins; no entanto, camadas identificadas como ruins podem ficar disponíveis mais tarde, como um serviço de rede com falha que se recupera (servidor Web/banco de dados, etc.).<br />Portanto, o QGIS Server possui uma nova opção para `QGIS_SERVER_RETRY_BAD_LAYERS`. Se esta opção estiver definida como verdadeira, o servidor verifica em cada solicitação se as camadas ruins estão disponíveis novamente. Se uma camada estiver disponível, ela será marcada como válida e será usada pelo servidor.

Este recurso foi financiado por Stadtwerke München (SWM)

Este recurso foi desenvolvido por [mhugent](https://github.com/mhugent)
### Recurso: Implementar GetFeatureInfo para camadas de malha
O QGIS Server agora fornece respostas para solicitações GetFeatureInfo em camadas de malha.

<img src="images/entries/fd8d94bd934381d9c5670b78bba29159ddcfcf93.png" class="img-responsive img-rounded" />

Este recurso foi desenvolvido por [Jorge Gustavo Rocha](https://github.com/jgrocha)
### Recurso: Opção de configuração do caminho raiz da URL OAPIF
Torna o caminho raiz do serviço OAPIF configurável através de uma nova configuração de servidor<br />QGIS_SERVER_API_WFS3_ROOT_PATH

Altera o padrão de "/wfs3" para "/ogcapi".

Este recurso foi financiado por [QGIS-DE - Anwendergruppe Deutschland e.V.](https://qgis.de/)

Este recurso foi desenvolvido por [Alessandro Pasotti](https://github.com/elpaso)
## Programabilidade
### Recurso: Adicionar suporte para area3D ao QgsGeometry
A classe QgsGeometry é estendida para incluir `area3D`, que é a área de superfície tridimensional da geometria.
- Para um ponto ou uma polilinha, é sempre igual a 0.
- Para um polígono, é igual à área 3D do anel externo menos a área 3D dos anéis internos.
- Para um poliedro e um TIN, é igual à soma das áreas 3D de todos os seus remendos.
- Para uma GeometryCollection, é igual à soma das áreas 3D de todas as suas geometrias.

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
### Recurso: Adicionar suporte para pontos 3D no método pointsAreCollinear de QgsGeometryutils
As versões anteriores do método `QgsGeometryUtilsBase::pointsAreCollinear` funcionavam apenas para pontos 2D; agora ele foi estendido para suportar pontos 2D e 3D e chama a função correspondente de `QgsGeometryUtilsBase`. Um novo `QgsGeometryUtilsBase::points3DAreCollinear` também foi introduzido, que funciona para pontos 3D.

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Jean Felder](https://github.com/ptitjano)
### Recurso: Implementar QgsVectorLayer.as_geopandas()
A API do PyQgis agora fornece um método para converter nativamente objetos QgsVectorLayer em dataframes do Geopandas, incluindo os atributos. Observe que isso requer a biblioteca GeoPandas como dependência no ambiente do QGIS.

<img src="images/entries/cf6f4588f8da7d899a519e10117847b68fcbe292.png" class="img-responsive img-rounded" />

Esta funcionalidade foi desenvolvida por [Till Frankenbach](https://github.com/merydian)
### Recurso: Expor ferramentas de mapa 3D para a API do PyQgis
Os usuários agora podem criar ferramentas de mapa personalizadas para interagir com a tela do mapa 3D usando a classe base `Qgs3DMapTool`.

Este recurso foi financiado por [SIGNON Deutschland GmbH](https://signon-group.com/en)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Expor o modo de seção transversal da tela do mapa 3D para a API do PyQgis
A funcionalidade da *Ferramenta de seção transversal* 3D agora está exposta à API do PyQgis. Agora é possível criar e aplicar facilmente os quatro planos de corte em uma vista de mapa 3D usando Python e as coordenadas de mapa de uma vista 3D.

Este recurso foi financiado por [SIGNON Deutschland GmbH](https://signon-group.com/en)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: Refatorar o lançamento de raios (ray casting) e expor à API do PyQgis
A classe duplicada `Ray3D` foi removida em favor de `QgsRay3D`, que teve os métodos ausentes adicionados de acordo. A exposição de `Qgs3DMapCanvas::castRay()` à API do PyQgis permitirá efetivamente que os complementos Python realizem o lançamento de raios em telas de mapas 3D e gerenciem os acidentes resultantes.

Este recurso foi financiado por [SIGNON Deutschland GmbH](https://signon-group.com/en)

Este recurso foi desenvolvido por [Stefanos Natsis](https://github.com/uclaros)
### Recurso: TemplatedLineSymbolLayer para permitir a implementação de áreas em branco
A API do QGIS foi estendida para suportar a implementação de operações de área em branco em alinhamento com a [QEP \#345](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/345).

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Julien Cabieces](https://github.com/troopa81)
### Recurso: Portar o algoritmo de distância do Hub para C++
O algoritmo de distância do Hub do Processamento foi portado de Python para C++.<br />Este algoritmo substitui os algoritmos Distância até o hub mais próximo (pontos) e Distância até o hub mais próximo (linha até o hub), pois produz duas saídas opcionais assim como esses dois algoritmos. Os algoritmos originais estão marcados como obsoletos.

Este recurso foi desenvolvido por [Alexander Bruy](https://github.com/alexbruy)
### Recurso: Adicionar suporte para a biblioteca SFCGAL
O suporte nativo ao SFCGAL, uma biblioteca avançada de computações geométricas, foi adicionado ao QGIS em alinhamento com a [QEP \#340](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/340).<br />Este recurso adiciona duas classes adicionais principais à API do QGIS:
- QgsSfcgalEngine: Expe a API C do SFCGAL para o QGIS. Também adiciona gerenciamento de memória e de erros.
- QgsSfcgalGeometry: Mantém uma manipulação da representação da geometria do SFCGAL para reduzir a conversão de geometria entre o QGIS e o SFCGAL<br />Desenvolvido com o apoio de:
- CEA/DAM
- CP4SC/France Relance/União Europeia
- Stadt Frankfurt am Main
- Oslandia
- OPENGIS.ch

Este recurso foi financiado por [City of Frankfurt – Stadtplanungsamt](https://www.stadtplanungsamt-frankfurt.de/about_us_5645.html)

Este recurso foi desenvolvido por [Benoit D.-M. - oslandia](https://github.com/benoitdm-oslandia)
## Correções Importantes
### Recurso: Correções de erros por Alessandro Pasotti (QCooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| O QGIS Server não renderizará VRT em requisições WMS | [\#64733](https://github.com/qgis/QGIS/issues/64733) | Não é um erro: problema local com a configuração do ambiente |  |
| O QGIS Server ignora a substituição MAP quando QGIS_PROJECT_FILE está definido | [\#64723](https://github.com/qgis/QGIS/issues/64723) | Não será corrigido (não é um bug) |  |
| Servidor: o aplicativo web da página inicial só funciona se compilado com suporte a complementos Python do servidor | [\#64556](https://github.com/qgis/QGIS/issues/64556) | [PR \#64763](https://github.com/qgis/QGIS/pull/64763) | Não |
| A calculadora raster falha quando a aceleração OpenCL está ativada | [\#64574](https://github.com/qgis/QGIS/issues/64574) | [PR \#64779](https://github.com/qgis/QGIS/pull/64779) | Não |
| O Sombreador Cinza de Banda Única deve criar valores de 32 bits e não apenas de 16 bits | [\#64560](https://github.com/qgis/QGIS/issues/64560) | Não será corrigido (não é um bug) |  |
| Vazamento de memória no provedor raster virtual - a memória não é liberada até que o QGIS seja fechado | [\#64559](https://github.com/qgis/QGIS/issues/64559) | [PR \#64785](https://github.com/qgis/QGIS/pull/64785) | A Fazer |
| \[gdal\] Considerar bandas de máscara como uma banda alfa normal | [\#64642](https://github.com/qgis/QGIS/issues/64642) | [PR \#64795](https://github.com/qgis/QGIS/pull/64795) |  |
| A Tabela de Atributos Raster para S-102 não é exibida corretamente | [\#64797](https://github.com/qgis/QGIS/issues/64797) | [PR \#64811](https://github.com/qgis/QGIS/pull/64811) | A Fazer |
| Propriedades definidas por dados da camada de símbolos de seta não usam os padrões para NULL |  | [PR \#64680](https://github.com/qgis/QGIS/pull/64680), [PR \#64828](https://github.com/qgis/QGIS/pull/64828) |  |
| "Reutilizar último valor inserido" não é aplicado ao usar o PyQGIS | [\#64655](https://github.com/qgis/QGIS/issues/64655) | Não será corrigido (não é um bug) |  |
| O provedor SpatiaLite retorna o esquema incorreto para visões (faz cache de colunas das tabelas unidas subjacentes em vez da definição da visão) | [\#64742](https://github.com/qgis/QGIS/issues/64742) | [PR \#64902](https://github.com/qgis/QGIS/pull/64902) | A Fazer |
| A tela atualizada fornece valores Mín / Máx inconsistentes e intervalos de cores para um raster local versus o mesmo raster no postgres | [\#64917](https://github.com/qgis/QGIS/issues/64917) | [PR \#64953](https://github.com/qgis/QGIS/pull/64953) | [PR \#64998](https://github.com/qgis/QGIS/pull/64998) |
| As bandas são limpas após a falha na criação da tabela de atributos, causando problemas de renderização e travamentos | [\#65040](https://github.com/qgis/QGIS/issues/65040) | [PR \#65052](https://github.com/qgis/QGIS/pull/65052) |  |
| \[ogr\]\[gpkg\] Corrigir contagem de linhas incorreta ao usar filtro de atributos | [\#65067](https://github.com/qgis/QGIS/issues/65067) | [PR \#65097](https://github.com/qgis/QGIS/pull/65097) | Não |
| \[ogr\] Adicionar OGR_L_GetAttributeFilter | [\#65067](https://github.com/qgis/QGIS/issues/65067) | [PR \#14005](https://github.com/OSGeo/gdal/pull/14005) | N/A |
| visualizar raster GDAL com valores de escala e deslocamento de banda introduzirá histogramas muito grandes no raster | [\#59461](https://github.com/qgis/QGIS/issues/59461) | [PR \#63294](https://github.com/qgis/QGIS/pull/63294) |  |
| A renderização de rasters do PostGIS ignora a configuração de valor SemDado de Transparência | [\#63171](https://github.com/qgis/QGIS/issues/63171) | [PR \#63258](https://github.com/qgis/QGIS/pull/63258) | Sim |
| Adicionar entradas QStringLiteral adicionais às utilidades do SQLite | [\#50553](https://github.com/qgis/QGIS/issues/50553) | [PR \#63105](https://github.com/qgis/QGIS/pull/63105) |  |
| Os renderizadores Graduados 'Intervalo Fixo' e 'Quebras Agradáveis' não funcionam quando o campo possui todos os mesmos valores | [\#63277](https://github.com/qgis/QGIS/issues/63277) | [PR \#63298](https://github.com/qgis/QGIS/pull/63298) |  |
| A ferramenta Identificar Feições ignora a configuração de valor SemDado de Transparência em rasters do PostGIS | [\#63133](https://github.com/qgis/QGIS/issues/63133) | [PR \#63321](https://github.com/qgis/QGIS/pull/63321) |  |
| Emitir aviso ao tentar modificar camada somente leitura com a calculadora de campo | [\#63111](https://github.com/qgis/QGIS/issues/63111) | [PR \#63337](https://github.com/qgis/QGIS/pull/63337) |  |
| O QGIS Server não lista uma camada no WMS GetCapabilities se a transformação de datum for usada | [\#61293](https://github.com/qgis/QGIS/issues/61293) | Não é possível reproduzir (novamente) |  |
| Exceção de camada(s) inválida(s) no QGIS Server com vários projetos usando a mesma camada WMS | [\#62608](https://github.com/qgis/QGIS/issues/62608) | Não é possível reproduzir |  |
| Ajustando cortes de contagem cumulativa min/max para rasters no painel de estilo de camada | [\#63075](https://github.com/qgis/QGIS/issues/63075) | Não é possível reproduzir (com feedback) |  |
| Atualizar camada no intervalo não tem efeito após carregar o projeto | [\#63007](https://github.com/qgis/QGIS/issues/63007) | [PR \#63389](https://github.com/qgis/QGIS/pull/63389) |  |
| O navegador não exibe CurvePolygons em LTR ou Mais Recente |  | [PR \#63404](https://github.com/qgis/QGIS/pull/63404) |  |
| Copiar uma categoria de estilo e colá-la coletivamente em várias camadas remove as configurações das outras categorias de estilo | [\#63167](https://github.com/qgis/QGIS/issues/63167) | [PR \#63408](https://github.com/qgis/QGIS/pull/63408) |  |
| O elemento de relação de valor faz chamadas excessivas ao banco de dados PostGIS | [\#63410](https://github.com/qgis/QGIS/issues/63410) | [PR \#63418](https://github.com/qgis/QGIS/pull/63418) |  |
| Adicionar uma camada vetorial de arquivo de rede termina com muitas chamadas de servidor para os mesmos dados | [\#63407](https://github.com/qgis/QGIS/issues/63407) | Não é possível reproduzir (com feedback) |  |
| Erro de exportação SLD com rótulos baseados em expressão | [\#63402](https://github.com/qgis/QGIS/issues/63402) | [PR \#63419](https://github.com/qgis/QGIS/pull/63419) |  |
| A colagem seletiva de estilo não altera a configuração 'Inserir automaticamente nos elementos de legenda do layout de impressão' em camadas raster | [\#63346](https://github.com/qgis/QGIS/issues/63346) | [PR \#63430](https://github.com/qgis/QGIS/pull/63430) |  |
| Relação de valores com current_value() não é atualizada quando alterações são feitas fora do formulário de atributos | [\#63448](https://github.com/qgis/QGIS/issues/63448) | [PR \#63468](https://github.com/qgis/QGIS/pull/63468) |  |
| @current_feature VS @feature | [\#63488](https://github.com/qgis/QGIS/issues/63488) | Não é um erro de código (talvez documentação) |  |
| O QGIS Desktop não respeita a ordem da camada em get capabilities em WMS externo | [\#62918](https://github.com/qgis/QGIS/issues/62918) | [PR \#63492](https://github.com/qgis/QGIS/pull/63492) |  |
| Uso de "Filtro de subconjunto" a partir do diálogo "Executar SQL" não é aplicado | [\#62542](https://github.com/qgis/QGIS/issues/62542) | [PR \#63605](https://github.com/qgis/QGIS/pull/63605) |  |
| Editor SQL permite desfazer após limpar | [tópico de e-mail](https://lists.osgeo.org/pipermail/qgis-developer/2025-October/067839.html) | [PR \#63621](https://github.com/qgis/QGIS/pull/63621) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Recurso: Correções de bugs por Even Rouault (Spatialys)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Coleta de lixo do qgis/gdal causa falha de segmentação (segfault) | [\#58724](https://github.com/qgis/QGIS/issues/58724) | [PR \#64766](https://github.com/qgis/QGIS/pull/64766) | Não |
| NetCDF com EPSG:3416 desalinhado na versão mais recente do QGIS LTR | [\#64873](https://github.com/qgis/QGIS/issues/64873) | [PR \#13886](https://github.com/OSGeo/gdal/pull/13886) | N/A |
| Erro no QgsVectorFileWriter ao fornecer o nome do campo FID | [\#63320](https://github.com/qgis/QGIS/issues/63320) | [PR \#64878](https://github.com/qgis/QGIS/pull/64878) | [PR \#64903](https://github.com/qgis/QGIS/pull/64903) |
| QgsVectorFileWriter: corrigir escrita de NurbsCurve para OGR convertendo-as para LineString | Não relatados | [PR \#64906](https://github.com/qgis/QGIS/pull/64906) | N/A |
| Problema de compilação no NixOS | [\#64937](https://github.com/qgis/QGIS/issues/64937) | Inválido |  |
| Rasters Float16 não são renderizados corretamente | [\#64923](https://github.com/qgis/QGIS/issues/64923) | [PR \#64990](https://github.com/qgis/QGIS/pull/64990) | [PR \#65024](https://github.com/qgis/QGIS/pull/65024) |
| compilando master no pkgsrc; quase tudo OK! | [tópico de e-mail](https://lists.osgeo.org/pipermail/qgis-developer/2026-February/068072.html) | Não é um bug |  |
| Rasters com GCPs e visões gerais são renderizados incorretamente quando afastados (zoom out) | [\#65011](https://github.com/qgis/QGIS/issues/65011) | [PR \#13968](https://github.com/OSGeo/gdal/pull/13968) | N/A |
| Enorme regressão de desempenho usando VRTs nas versões > 3.40.6 | [\#63293](https://github.com/qgis/QGIS/issues/63293) | [PR \#13116](https://github.com/OSGeo/gdal/pull/13116) | N/A (correção do GDAL) |
| Problema de leitura de shapefile | [\#63787](https://github.com/qgis/QGIS/issues/63787) | [PR \#4599](https://github.com/OSGeo/PROJ/pull/4599) | N/A (correção do PROJ) |
| Problema relacionado a USE_PRECOMPILED_HEADERS | [tópico de e-mail](https://lists.osgeo.org/pipermail/qgis-developer/2025-November/067871.html) | [PR \#63794](https://github.com/qgis/QGIS/pull/63794) | [PR \#63811](https://github.com/qgis/QGIS/pull/63811) |
| Interrupção ao tentar abrir um shapefile | [\#63826](https://github.com/qgis/QGIS/issues/63826) | [PR \#13350](https://github.com/OSGeo/gdal/pull/13350) | N/A (correção do GDAL) |
| Substituir todos os usos restantes de connect(,SIGNAL,,SLOT) em src/ | Não relatados | [PR \#63832](https://github.com/qgis/QGIS/pull/63832) | N/A |
| Interrupção com fonte WMS/WMTS inválida | [\#62372](https://github.com/qgis/QGIS/issues/62372) | [PR \#63833](https://github.com/qgis/QGIS/pull/63833) | [PR \#64016](https://github.com/qgis/QGIS/pull/64016) |
| Coluna JSON do GeoPackage não é lida corretamente | [\#62377](https://github.com/qgis/QGIS/issues/62377) | Não reproduzível / provavelmente corrigido |  |
| Corrigir avisos de compilação no Fedora | Não relatados | [PR \#63910](https://github.com/qgis/QGIS/pull/63910) | N/A |
| Corrigir avisos missingOverride e functionConst do cppcheck | Não relatados | [PR \#63913](https://github.com/qgis/QGIS/pull/63913) | N/A |
| [CI] Portar testes OGC para ubuntu:25.10 Qt6 | Não relatados | [PR \#64135](https://github.com/qgis/QGIS/pull/64135) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Recurso: Correções de bugs por Julien Cabieces (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| pyqt5_to_pyqt6.py: Algumas incompatibilidades conhecidas não levam a código de saída de erro | [\#62559](https://github.com/qgis/QGIS/issues/62559) | [PR \#63526](https://github.com/qgis/QGIS/pull/63526) | Não |
| [PyQt5_to_PyQt6] Corrigir todas as importações vindas do módulo Qt | Não relatados | [PR \#63565](https://github.com/qgis/QGIS/pull/63565) |  |
| QgsLayoutExporter.exportToPdf() não tem o mesmo tipo de valor de retorno se um iterador for passado ou não | [\#62501](https://github.com/qgis/QGIS/issues/62501) | Não será corrigido? |  |
| Temas quebrados em PDF geoespacial | [\#62014](https://github.com/qgis/QGIS/issues/62014) | [PR \#63580](https://github.com/qgis/QGIS/pull/63580) | A Fazer |
| pyqt5_to_pyqt6.py produz sintaxe quebrada para importações | [\#64185](https://github.com/qgis/QGIS/issues/64185) | [PR \#64926](https://github.com/qgis/QGIS/pull/64926) | [PR \#64941](https://github.com/qgis/QGIS/pull/64941) |
| pyqt5_to_pyqt6.py não captura "from PyQt5 import QtWidgets" etc | [\#63711](https://github.com/qgis/QGIS/issues/63711) | [PR \#64930](https://github.com/qgis/QGIS/pull/64930) | [PR \#64939](https://github.com/qgis/QGIS/pull/64939) |
| A função "Papel de sessão" não é aplicada às camadas carregadas | [\#62930](https://github.com/qgis/QGIS/issues/62930) | Já corrigido |  |
| definir papel de sessão não funciona na criação de tabelas e esquemas | [\#63866](https://github.com/qgis/QGIS/issues/63866) | Falha ao reproduzir |  |
| Exportação de layout para GeoPDF: ordem incorreta das camadas quando um "Grupo PDF" é definido | [\#63475](https://github.com/qgis/QGIS/issues/63475) | [PR \#64983](https://github.com/qgis/QGIS/pull/64983) | A Fazer |
| pyqt5_to_pyqt6.py: Algumas sugestões fazem referência à classe incorreta | [\#64462](https://github.com/qgis/QGIS/issues/64462) | [PR \#64989](https://github.com/qgis/QGIS/pull/64989) | A Fazer |
| [GeoPdfExport] Evitar que o tema do mapa contamine itens que não são do tema do mapa | Relatado diretamente sem issue | [PR \#65008](https://github.com/qgis/QGIS/pull/65008) | [PR \#65108](https://github.com/qgis/QGIS/pull/65108) |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Recurso: Correções de bugs por Denis Rouzaud (OPENGIS)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Tabela de atributos forçada a ser acoplável e não modal - Interrupções frequentes | [\#62416](https://github.com/qgis/QGIS/issues/62416) | [PR \#64954](https://github.com/qgis/QGIS/pull/64954) | [PR \#64954](https://github.com/qgis/QGIS/pull/64954) |
| \- | \- | [PR \#65055](https://github.com/qgis/QGIS/pull/65055) | ? |
| Com chaves estrangeiras compostas, todos os widgets são configurados por padrão | [\#32048](https://github.com/qgis/QGIS/issues/32048) | [PR \#65059](https://github.com/qgis/QGIS/pull/65059) | não |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Denis Rouzaud (OPENGIS)](https://opengis.ch/)
### Recurso: Correções de bugs por Germán Carrillo (OPENGIS)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Funções de projeto no editor, salvar não salva de verdade...? | [\#62752](https://github.com/qgis/QGIS/issues/62752) | [PR \#63425](https://github.com/qgis/QGIS/pull/63425) |  |
| Propriedades de diagramas relacionadas a variáveis e expressões não são salvas | [\#62936](https://github.com/qgis/QGIS/issues/62936) | [PR \#63479](https://github.com/qgis/QGIS/pull/63479) |  |
| Interrupção no painel de estilização de camadas ao fechar um projeto se o Assistente de Propriedades DD estiver aberto | Não relatados | [PR \#63549](https://github.com/qgis/QGIS/pull/63549) |  |
| O QGIS apresenta interrupção ao abrir o layout de impressão | [\#64218](https://github.com/qgis/QGIS/issues/64218) | [PR \#64813](https://github.com/qgis/QGIS/pull/64813) | N/A |
| Corrigir a inicialização de nós personalizados para perfis de elevação personalizados | [\#65058](https://github.com/qgis/QGIS/issues/65058) | [PR \#64762](https://github.com/qgis/QGIS/pull/64762) | N/A |
| Diagramas: histogramas com apenas valores negativos não são renderizados | [\#63980](https://github.com/qgis/QGIS/issues/63980) | [PR \#64992](https://github.com/qgis/QGIS/pull/64992) | [PR \#65211](https://github.com/qgis/QGIS/pull/65211) |
| O formulário de atributos não é o mesmo quando chamado via GUI ou quando chamado via PyQGIS | [\#65010](https://github.com/qgis/QGIS/issues/65010) | Não é um bug |  |
| Camadas adicionadas usando um arquivo .qlr não podem ser adicionadas a uma vista de perfil de elevação aberta | [\#58533](https://github.com/qgis/QGIS/issues/58533) | Já corrigido |  |
| Título do grupo não atualizado em .qgs | [\#65085](https://github.com/qgis/QGIS/issues/65085) | Bug inválido, problema relacionado a um complemento |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta feição foi desenvolvida por [Germán Carrillo (OPENGIS)](https://opengis.ch/)
### Recurso: Correções de bugs por Till Frankenbach (OPENGIS)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Navegação por tecla Tab para o início de um campo de Data/Hora com formato personalizado no formulário de atributos não está funcionando | [\#65022](https://github.com/qgis/QGIS/issues/65022) | [PR \#65023](https://github.com/qgis/QGIS/pull/65023) |  |
| O gerenciador de complementos mostra o registro de alterações da versão atual, mesmo para complementos atualizáveis | [\#64792](https://github.com/qgis/QGIS/issues/64792) | a definir |  |
| O QGIS não solicita o estilo padrão para camada WMS quando em um grupo/contêiner | [\#63754](https://github.com/qgis/QGIS/issues/63754) | [PR \#65081](https://github.com/qgis/QGIS/pull/65081) |  |
| Vários problemas com um WMS temporal (apenas uma imagem é exibida usando o controlador temporal) I | [\#64099](https://github.com/qgis/QGIS/issues/64099) | [PR \#64925](https://github.com/qgis/QGIS/pull/64925) |  |
| Vários problemas com um WMS temporal (apenas uma imagem é exibida usando o controlador temporal) II | [\#64099](https://github.com/qgis/QGIS/issues/64099) | [PR \#64863](https://github.com/qgis/QGIS/pull/64863) |  |
| \[mvt\] Fontes raster WMS não estão funcionando | [\#61040](https://github.com/qgis/QGIS/issues/61040) | [PR \#65087](https://github.com/qgis/QGIS/pull/65087) |  |
| Adicionar testes unitários para a função de descompactação no instalador de complementos em Python | Solicitado no [PR \#65051](https://github.com/qgis/QGIS/pull/65051) | [PR \#65119](https://github.com/qgis/QGIS/pull/65119) |  |
| Corrigir a seleção de resourceURL de capacidades temporais de camadas WMTS-T | [\#54043](https://github.com/qgis/QGIS/issues/54043) | [PR \#65190](https://github.com/qgis/QGIS/pull/65190) |  |
| Definir a seção selecionada como a primeira seção ao focar em QgsDateTimeEdit | [\#65022](https://github.com/qgis/QGIS/issues/65022) | [PR \#65023](https://github.com/qgis/QGIS/pull/65023) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Till Frankenbach (OPENGIS)](https://opengis.ch/)
### Recurso: Correções de bugs por Stefanos Natsis (LutraConsulting)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| A função 'Identify' em um descendente de 'QgsMapToolIdentify' causa interrupção | [\#61372](https://github.com/qgis/QGIS/issues/61372) |  |  |
| VPC Nuvem de Pontos Virtual - Não exibir a nuvem de pontos ou exibi-la com muita demora no Vue2D | [\#59793](https://github.com/qgis/QGIS/issues/59793) |  |  |
| Erro SSL do Curl | [\#33](https://github.com/PDAL/wrench/issues/33) |  |  |
| VPC Nuvem de Pontos Virtual - Erro ao criar VPC a partir de fontes HTTPS/URI | [\#59802](https://github.com/qgis/QGIS/issues/59802) | [PR \#66](https://github.com/PDAL/wrench/pull/66) |  |
| Falha ao carregar arquivo LAS/LAZ sem SRC | [\#50438](https://github.com/qgis/QGIS/issues/50438) |  |  |
| O PDAL impede a abertura de LAS/LAZ 1.4 se global_encoding for definido como 1 | [\#51862](https://github.com/qgis/QGIS/issues/51862) |  |  |
| Corrigir atalhos da vista 3D | Não relatados | [PR \#63523](https://github.com/qgis/QGIS/pull/63523) |  |
| Corrigir o zoom com o botão direito do mouse em vistas 3D | Não relatados | [PR \#63537](https://github.com/qgis/QGIS/pull/63537) |  |
| Corrigir luzes pontuais 3D | Não relatados | [PR \#63525](https://github.com/qgis/QGIS/pull/63525) |  |
| A vista do mapa em 3D não é atualizada em alterações de filtro de camada | [\#62925](https://github.com/qgis/QGIS/issues/62925) | [PR \#63477](https://github.com/qgis/QGIS/pull/63477) | [PR \#63511](https://github.com/qgis/QGIS/pull/63511) |
| Corrigir renderização 2D de arquivos COPC remotos em nuvens de pontos virtuais | [comentário](https://github.com/qgis/QGIS/issues/59793#issuecomment-3351352812) | [PR \#63471](https://github.com/qgis/QGIS/pull/63471) |  |
| Blocos 3D na vista 3D: Carregando 2 blocos | [\#63340](https://github.com/qgis/QGIS/issues/63340) | [PR \#63469](https://github.com/qgis/QGIS/pull/63469) |  |
| Versão 3.44.1 trava após exportar 256 imagens de animação 3D | [\#62959](https://github.com/qgis/QGIS/issues/62959) | [PR \#63469](https://github.com/qgis/QGIS/pull/63469) |  |
| Atualizar untwine para 1.5.1 |  | [PR \#63543](https://github.com/qgis/QGIS/pull/63543) |  |
| Atualizar pdal_wrench para 1.2.2 a partir do repositório principal |  | [PR \#63544](https://github.com/qgis/QGIS/pull/63544) |  |
| Atualizar MDAL para 1.3.2 a partir do repositório principal |  | [PR \#63546](https://github.com/qgis/QGIS/pull/63546) |  |
| \[3D\] Evitar fixar vértices ao valor real de sem dados (nodata) | Não relatados | [PR \#64845](https://github.com/qgis/QGIS/pull/64845) |  |
| Corrupção de dados ao usar "Dividir Feições" em uma LineStringZ em GeoJSON | [\#63581](https://github.com/qgis/QGIS/issues/63581) | [PR \#64986](https://github.com/qgis/QGIS/pull/64986) | Pendente |
| Alterar a estilização de uma camada VPC redefine a estilização anterior | [\#59419](https://github.com/qgis/QGIS/issues/59419) | [PR \#64988](https://github.com/qgis/QGIS/pull/64988) | [PR \#65020](https://github.com/qgis/QGIS/pull/65020) |
| Corrigir sip_include.sh após a remoção do pyqt5 | Não relatados | [PR \#64974](https://github.com/qgis/QGIS/pull/64974) | N/A |
| Fazer com que o elemento de extensão mantenha a precisão total da extensão escolhida | Não relatados | [PR \#64919](https://github.com/qgis/QGIS/pull/64919) |  |
| Corrigir geração interminável de níveis de terreno | Não relatados | [PR \#64875](https://github.com/qgis/QGIS/pull/64875) |  |
| Sempre verificar se o ponteiro foi inicializado dentro do inicializador do if | Não relatados | [PR \#64871](https://github.com/qgis/QGIS/pull/64871) |  |
| Nenhuma aba "Gerenciador de estilos" para nuvens de pontos no painel Estilização de camadas | [\#64789](https://github.com/qgis/QGIS/issues/64789) | [PR \#64868](https://github.com/qgis/QGIS/pull/64868) |  |
| Organizar inclusões (includes) em nuvens de pontos e código 3D | Não relatados | [PR \#64820](https://github.com/qgis/QGIS/pull/64820) |  |
| Remover código para a versão do Qt \< 6.6 | Não relatados | [PR \#64809](https://github.com/qgis/QGIS/pull/64809) |  |
| O instalador de complementos pode deixar um complemento em um estado corrompido em caso de falha na atualização | [\#64790](https://github.com/qgis/QGIS/issues/64790) | [PR \#64807](https://github.com/qgis/QGIS/pull/64807) | A Fazer |
| Evitar importações de QtConcurrent em todo o módulo | Não relatados | [PR \#64775](https://github.com/qgis/QGIS/pull/64775) |  |
| Evitar interrupção quando a camada com edição in-loco é removida | Não relatados | [PR \#65107](https://github.com/qgis/QGIS/pull/65107) | Topo |
| A Vista do mapa em 3D causa interrupção no QGIS quando o projeto usa projeção UTM | [\#41171](https://github.com/qgis/QGIS/issues/41171) | Não é mais reproduzível |  |
| Linhas simples renderizadas incorretamente em 3D | [\#51286](https://github.com/qgis/QGIS/issues/51286) | Não é mais reproduzível |  |
| Algumas feições não são renderizadas em uma vista do mapa em 3D ao usar o renderizador baseado em regras | [\#47581](https://github.com/qgis/QGIS/issues/47581) | Já corrigido |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Funcionalidade: Correções de bugs por Jean Felder (Oslandia)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| qgs3daxis: Corrigir a visibilidade do rótulo do eixo no qt6 | Não relatados | [PR \#63585](https://github.com/qgis/QGIS/pull/63585) |  |
| qgs3daxis: Corrigir a seleção de cubo no qt6 ao clicar em um rótulo | Não relatados | [PR \#63585](https://github.com/qgis/QGIS/pull/63585) |  |
| \[3D\] corrigir exportação de obj de terreno | Não relatados | [PR \#63173](https://github.com/qgis/QGIS/pull/63173) |  |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Recurso: Correções de bugs por Alexander Bruy (QCooperative)
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| O processamento PDAL não é exposto se o QGIS for compilado sem suporte a PDAL | [\#63106](https://github.com/qgis/QGIS/issues/63106) | [PR \#63181](https://github.com/qgis/QGIS/pull/63181) |  |
| Georreferenciador: a janela "Configurações de Transformação" é muito alta e desaparece ao tentar redimensioná-la | [\#63157](https://github.com/qgis/QGIS/issues/63157) | [PR \#63192](https://github.com/qgis/QGIS/pull/63192) |  |
| A janela "Propriedades da Camada -\> Legenda" do vetor é muito alta e desaparece ao tentar redimensioná-la | [\#63159](https://github.com/qgis/QGIS/issues/63159) | [PR \#63204](https://github.com/qgis/QGIS/pull/63204) | [PR \#63290](https://github.com/qgis/QGIS/pull/63290) |
| Mensagem pouco clara para complementos incompatíveis no Gerenciador de Complementos | [\#62606](https://github.com/qgis/QGIS/issues/62606) | [PR \#63205](https://github.com/qgis/QGIS/pull/63205) |  |
| O algoritmo ExecuteSQL não permite camadas de entrada sem geometria | [\#63218](https://github.com/qgis/QGIS/issues/63218) | [PR \#63229](https://github.com/qgis/QGIS/pull/63229) | [PR \#63237](https://github.com/qgis/QGIS/pull/63237) |
| A ferramenta Importar Fotos Georreferenciadas não lê dados EXIF HEIC | [\#60853](https://github.com/qgis/QGIS/issues/60853) |  |  |
| A conversão da geometria de ponto de uma feição para QgsPointXY causa interrupção no Qgis 3.40 | [\#60963](https://github.com/qgis/QGIS/issues/60963) |  |  |
| o qgis renderiza imagem paletizada de banda única com máscara de dados válida como multibanda | [\#61283](https://github.com/qgis/QGIS/issues/61283) | [PR \#63254](https://github.com/qgis/QGIS/pull/63254) | [PR \#63363](https://github.com/qgis/QGIS/pull/63363) |
| Nenhuma notificação ao ativar o "Provedor de Processamento do GRASS GIS" sem o GRASS instalado | [\#61672](https://github.com/qgis/QGIS/issues/61672) | [PR \#63303](https://github.com/qgis/QGIS/pull/63303) |  |
| Corrigir o tratamento de cena em mosaico e camadas de mosaico vetorial no Processamento | Não relatados | [PR \#63323](https://github.com/qgis/QGIS/pull/63323) | [PR \#63343](https://github.com/qgis/QGIS/pull/63343) |
| O parâmetro "Pasta de saída" do Processamento parece pouco confiável se deixado com o valor padrão | [\#61965](https://github.com/qgis/QGIS/issues/61965) | [PR \#63328](https://github.com/qgis/QGIS/pull/63328) | [PR \#63396](https://github.com/qgis/QGIS/pull/63396) |
| Nenhum nome de camada no menu contextual "forçar por geometrias selecionadas" se houver sobreposição de feições vetoriais | [\#50049](https://github.com/qgis/QGIS/issues/50049) | [PR \#63342](https://github.com/qgis/QGIS/pull/63342) |  |
| Camadas temporárias ficam invisíveis na tela do mapa no QGIS 3.28+ | [\#52149](https://github.com/qgis/QGIS/issues/52149) |  |  |
| A GUI do QGIS não exibe os códigos IAU na interface de usuário quando estão no PROJ.db | [\#54514](https://github.com/qgis/QGIS/issues/54514) |  |  |
| Controlar melhor o escopo da ação "Run sipify" | [\#62313](https://github.com/qgis/QGIS/issues/62313) | [PR \#63403](https://github.com/qgis/QGIS/pull/63403) |  |
| A lista "Fontes recentes" está sempre vazia | [\#52169](https://github.com/qgis/QGIS/issues/52169) | [PR \#63423](https://github.com/qgis/QGIS/pull/63423) | [PR \#63485](https://github.com/qgis/QGIS/pull/63485) |
| Copiar e colar um item de "configurações de rótulo" o transforma em um item de "formato de texto" | [\#40217](https://github.com/qgis/QGIS/issues/40217) | [PR \#63440](https://github.com/qgis/QGIS/pull/63440) | [PR \#63490](https://github.com/qgis/QGIS/pull/63490) |
| Painel de Configurações do Projeto - Não é possível alcançar os botões do diálogo para tamanhos de fonte grandes | [\#58290](https://github.com/qgis/QGIS/issues/58290) |  |  |
| A lista suspensa "Codificação da fonte de dados" não é exibida nas propriedades da camada para camada de texto delimitado | [\#55443](https://github.com/qgis/QGIS/issues/55443) | [PR \#63478](https://github.com/qgis/QGIS/pull/63478) | [PR \#63552](https://github.com/qgis/QGIS/pull/63552) |
| Adição de uma opção para selecionar ferramentas favoritas no menu de processamento | [\#56806](https://github.com/qgis/QGIS/issues/56806) |  |  |
| Desfazer/refazer no painel Estilização não atualiza a tela do mapa com a alteração de rotulagem | [\#60250](https://github.com/qgis/QGIS/issues/60250) | [PR \#63493](https://github.com/qgis/QGIS/pull/63493) | [PR \#63506](https://github.com/qgis/QGIS/pull/63506) |
| Verificar geometria (ângulo) não verifica se a ID da feição é única | [\#61398](https://github.com/qgis/QGIS/issues/61398) | [PR \#63304](https://github.com/qgis/QGIS/pull/63304) |  |
| A compilação da versão principal (63a8d7b) falha em "chamada de sobrecarga (... QByteArray ...) é ambígua" | [\#63560](https://github.com/qgis/QGIS/issues/63560) | [PR \#63574](https://github.com/qgis/QGIS/pull/63574) | [PR \#63606](https://github.com/qgis/QGIS/pull/63606) |
| A saída opcional "Erros de buraco" não é realmente opcional | [\#63614](https://github.com/qgis/QGIS/issues/63614) | [PR \#63616](https://github.com/qgis/QGIS/pull/63616) |  |
| Corrigir interrupção e ordem de coordenadas incorreta no elemento de origem WCS | Não relatados | [PR \#63615](https://github.com/qgis/QGIS/pull/63615) | [PR \#63632](https://github.com/qgis/QGIS/pull/63632) |
| Corrigir vários problemas com algoritmos de verificação de geometria | Não relatados | [PR \#63304](https://github.com/qgis/QGIS/pull/63304) |  |
| A solicitação WCS falha devido a BBox incorreta usando "Extensão da tela do mapa" ou "Desenhar na tela" | [\#62528](https://github.com/qgis/QGIS/issues/62528) | [PR \#63542](https://github.com/qgis/QGIS/pull/63542) | A Fazer |
| a extensão espacial wcs usa projeção incorreta | [\#50432](https://github.com/qgis/QGIS/issues/50432) |  |  |
| Funções relacionadas a agregação de strings tratam NULL e strings vazias de forma intercambiável | [\#35433](https://github.com/qgis/QGIS/issues/35433) | [PR \#63324](https://github.com/qgis/QGIS/pull/63324) | A Fazer |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Este recurso foi desenvolvido por [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Funcionalidade: Correções de bugs por Nyall Dawson (North Road)
## Nyall Dawson
| Título do bug | URL issues.qgis.org (se relatado) | URL Commit (Github) | Commit de retroportagem (backport) 3.40 (GitHub) |
| --- | --- | --- | --- |
| Corrigir o fato de nada acontecer ao aplicar zoom a uma extensão de feição de linha muito pequena | Não relatados | [PR \#65215](https://github.com/qgis/QGIS/pull/65215) | [PR \#65274](https://github.com/qgis/QGIS/pull/65274) |
| Não validar imediatamente algoritmos filhos em modelos | Não relatados | [PR \#65183](https://github.com/qgis/QGIS/pull/65183) | N/A |
| \[navegador\] Não permitir renomear tabelas que estão abertas no projeto atual | Não relatados | [PR \#65182](https://github.com/qgis/QGIS/pull/65182) | N/A |
| Estender o tempo limite para testes executáveis de processamento | Não relatados | [PR \#65161](https://github.com/qgis/QGIS/pull/65161) | [PR \#65224](https://github.com/qgis/QGIS/pull/65224) |
| Rebaixar a verificação de segurança de threads para não fatal | Não relatados | [PR \#65148](https://github.com/qgis/QGIS/pull/65148) | N/A |
| Corrigir tarefas de busca de rede acionadas pela renderização de camadas de mapa usando a camada de símbolo de marcador raster que nunca concluem | [\#65137](https://github.com/qgis/QGIS/issues/65137) | [PR \#65147](https://github.com/qgis/QGIS/pull/65147) | Muito arriscado, potencial retroportação após 3.44.10? |
| \[servidor\] Corrigir o tratamento da configuração de URL de serviço totalmente quebrado | Não relatados | [PR \#65117](https://github.com/qgis/QGIS/pull/65117) | [PR \#65226](https://github.com/qgis/QGIS/pull/65226) |
| Corrigir intervalo de valores quebrado ao chamar a variante int descontinuada setComponentValue | Não relatados | [PR \#65115](https://github.com/qgis/QGIS/pull/65115) | [PR \#65135](https://github.com/qgis/QGIS/pull/65135) |
| \[wms\] Corrigir regressão em encode/decodeUri | Não relatados | [PR \#65114](https://github.com/qgis/QGIS/pull/65114) | N/A |
| Corrigir o fato de vários testes em python não terem sido executados na IC | Não relatados | [PR \#65113](https://github.com/qgis/QGIS/pull/65113) |  |
| Corrigir assert acionado em compilações do qt6 | Não relatados | [PR \#65079](https://github.com/qgis/QGIS/pull/65079) | N/A |
| \[gdal\] Corrigir decodificação/codificação de caminho raster openfilegdb | Não relatados | [PR \#65078](https://github.com/qgis/QGIS/pull/65078) | [PR \#65096](https://github.com/qgis/QGIS/pull/65096) |
| Correção para que arquivos mdb sejam exibidos no navegador em plataformas não Windows | Não relatados | [PR \#65077](https://github.com/qgis/QGIS/pull/65077) | [PR \#65098](https://github.com/qgis/QGIS/pull/65098) |
| Corrigir falha no teste de widget de doca em versões mais recentes do Qt | Não relatados | [PR \#65073](https://github.com/qgis/QGIS/pull/65073) | N/A |
| [navegador] Impedir a exclusão ou renomeação de campos quando a tabela estiver aberta no projeto | Não relatados | [PR \#64958](https://github.com/qgis/QGIS/pull/64958) | Não adequado |
| Corrigir ancoragem estrita de rótulos curvos quando o posicionamento for na linha | Não relatados | [PR \#64736](https://github.com/qgis/QGIS/pull/64736) | [PR \#64801](https://github.com/qgis/QGIS/pull/64801) |
| Mover para o armazenamento de configurações do QGIS4, adicionar migração do QGIS3 | [\#61636](https://github.com/qgis/QGIS/issues/61636) | [PR \#64752](https://github.com/qgis/QGIS/pull/64752) | N/A |
| Garantir que o QString e o namespace Qt::StringLiterals estejam presentes quando necessário | Não relatados | [PR \#64724](https://github.com/qgis/QGIS/pull/64724) | N/A |

Este recurso foi financiado por [QGIS.ORG (por meio de doações e associações de suporte)](https://qgis.org/)

Esta funcionalidade foi desenvolvida por [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
