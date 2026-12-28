---
HasBanner: false
archived: false
date: 2016-04-01
draft: false
featured: true
section: projeto
sidebar: true
thumbnail: images/ft_europe_migration_balkan-route.png
title: Uso do QGIS na equipe gráfica do Financial Times
type: case-study

---
{{<content-start >}}
# Uso do QGIS na equipe gráfica do Financial Times
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de abril de 2016</span>
</p>

## Entrevista com Steven Bernard (Editor de Design Interativo)
Steven é um Editor de Design Interativo no Financial Times. Você pode encontrá-lo no [Twitter](https://twitter.com/sdbernard). Ele também publica úteis [vídeos tutoriais de COMO FAZER no Youtube](https://t.co/6aTE6G8h0T) para certas tarefas cartográficas no QGIS.

**QGIS**: Steven, qual o nome da equipe na qual você trabalha no FT? Você poderia nos dar um panorama sobre o que a sua equipe no FT está fazendo?

**Steve**: Nossa equipe está em um período de transição no momento, nós temos um novo editor de visualização de dados, Alan Smith OBE (antigamente da ONS), que está revolucionando as coisas e criando uma equipa gráfica única. Tradicionalmente nós tínhamos uma equipe gráfica web e uma equipe gráfica impressa. A equipe gráfica impressa seria a responsável por toda a arte gráfica do jornal, assim como pela criação de versões amigáveis para web dos mesmos. Minha equipe era responsável por todo o conteúdo exclusiva paro web, bem como trabalhar de perto com os produtores/desenvolvedores interativos no desenho de artes gráficas interativas.

A recém-formada equipe permitirá uma maior troca de habilidades entre as diferentes mídias.

Alan introduziu um fluxo de trabalho digital único para nossa equipe, incluindo utilizar d3 para auxiliar a criação de um vocabulário gráfico maior e reduzir o tempo que o mesmo leva para criar os visuais.

![](../images/ft_europe_migration_balkan-route.png)

*Exemplo: Fluxos migratórios. Rota das Balcãs Ocidentais.*

**QGIS**: Há quantos colegas de trabalho na sua equipe?

**Steven**: Incluindo todos os designers, desenvolvedores, produtores e estatísticos nós temos uma equipe de 24

**QGIS**: Qual é o seu papel específico dentro da equipe?

**Steven**: Somos um departamento multidisciplinar, portanto não tenho um papel específico como tal. Meu papel inclui a produção de designs responsivos para gráficos interativos, bem como o desenvolvimento de front-end em interativos menos complexos (p.ex., [Inside Isis Inc: The journey of a barrel of oil](http://ig.ft.com/sites/2015/isis-oil/)). Também produzo os gráficos e mapas padrão relacionados a notícias diariamente. Nos últimos dois anos, tenho me concentrado em desenvolver nossas ofertas cartográficas no FT. O QGIS tem sido fundamental para mudar a forma como produzimos mapas e, em conjunto com outras ferramentas como o Blender, tem me ajudado a ser mais criativo na nossa abordagem aos mapas.

![](../images/ft_nigeria-migration_animation.gif)

*Exemplo: Animação da jornada de Dora da Nigéria para a Sicília — uma entre milhares de mulheres traficadas a cada ano.*

**QGIS**: Você pode nos contar um pouco sobre você? Qual é a sua formação educacional? O que você fazia antes de entrar para a equipe de visualização de dados do FT?

![](../images/ft_gotthard-tunnel.png)

*Exemplo: túnel ferroviário e rodoviário de Gotthard nos Alpes suíços.*

**Steven**: Minha formação tradicional é como ilustrador científico. O que é isso, você deve estar se perguntando? Envolve a produção de ilustrações para revistas médicas, publicações de história natural, qualquer coisa em que você esteja tentando transmitir informações visualmente onde uma fotografia não consegue. Pense em diagramas mostrando o sistema circulatório humano ou mostrando um procedimento para consertar um osso quebrado. Infelizmente, não havia muita demanda por esse tipo de trabalho quando saí da universidade e acabei caindo no emprego no FT. Sempre fui bom em matemática, o que acho importante ao trabalhar com visualizações de dados, e isso certamente me ajudou com a minha programação também.

**QGIS**: Como você descobriu o QGIS?

**Steven**: Eu conheci o QGIS em 2013 quando estávamos trabalhando em um [projeto mapeando a etnia do Oriente Médio](http://ig.ft.com/features/2013-07-19_middleeast_religion_map/dist/index.html)

Nós o utilizamos para georreferenciar mapas que foram criados por um professor da Universidade Columbia. No início, achei muito difícil usar a ferramenta de desenho de adicionar feição, provavelmente porque era diferente de tudo o que eu havia usado no Adobe Illustrator por 17 anos antes! Também achei frustrante ter que salvar as coisas duas vezes, uma vez quando terminada a edição do shapefile, e novamente para salvar o projeto. No entanto, isso se deveu apenas à inexperiência com o programa e, no final, ele fez exatamente o que precisávamos, que era produzir shapefiles que pudéssemos adicionar a um mapa base do Mapbox.

**QGIS**: Qual é o papel do QGIS nos seus fluxos de trabalho normais?

**Steven**: O QGIS agora é parte integrante do nosso fluxo de trabalho de mapeamento. Eu não uso nenhuma outra ferramenta SIG para criar nossos mapas. Embora alguns membros da nossa equipe também usem o Map Publisher, pois se sentem mais confortáveis permanecendo no Adobe Illustrator. Eu diria que 80% dos nossos mapas agora são produzidos no QGIS.

![](../images/ft_blm-federal-land-map.png)

*Exemplo: Terras públicas no Brasil.*

**QGIS**: Que outras ferramentas você usa além do QGIS e como você combina eles?

**Steven**: Se for apenas um mapa simples, 95% do trabalho é feito no QGIS, com o polimento final feito no Adobe Illustrator.

Se estou fazendo um mapa de relevo, o processo é muito mais complexo. Recuperarei arquivos DEM do Nasa Earth Explorer e os trarei para o QGIS para cortar o tamanho. Então, levarei o DEM recortado para o Blender para criar uma renderização 3D. Se eu estiver usando uma sobreposição de satélite no hillshading, baixarei uma imagem BlueMarble da Nasa e levarei isso para o Blender também. A renderização exportada do Blender é então trazida de volta para o QGIS para ser usada como uma camada de background. Eu posso ajustá-lo no Photoshop antes, se necessário.

Para mapas responsivos como aqueles na [história do petróleo do Isis](http://ig.ft.com/sites/2015/isis-oil/), usei todas as ferramentas acima, mas a etapa final é usar um script do Adobe Illustrator de código aberto desenvolvido por Archie Tse, do New York Times. Isso me permite criar versões responsivas dos meus mapas que funcionam em todos os dispositivos.

Outra ferramenta útil é o Meus Mapas Google, que permite que repórteres ao redor do mundo marquem locais no mapa e então podemos baixar como um arquivo kmz e importar diretamente para o QGIS.

A ferramenta final que uso é o Adobe After Effects, pois recentemente comecei a animar meus mapas para levar o usuário em uma jornada. Como usado na série Land Rush recentemente:
- [Land Rush Etiópia](https://ig.ft.com/sites/land-rush-investment/ethiopia/)
- [Land Rush Mianmar](https://ig.ft.com/sites/land-rush-investment/myanmar/)
- [Land Rush Indonésia](https://ig.ft.com/sites/land-rush-investment/indonesia/)

**QGIS**: Você utiliza outras ferramentas espaciais ou SIG além do QGIS, e se sim, quais?

**Steven**: QGIS todo o caminho para mim, mas como mencionado acima, alguns dos meus colegas também usam o Map Publisher.

![](../images/ft_isis-air-strikes_febupdate.png)

*Exemplo: Greves na Síria em Fevereiro de 2016.*

**QGIS**: Você pode descrever os prós e os contras do QGIS baseado nas tarefas que você tem que realizar?

**Steven**: Quando usei o QGIS pela primeira vez, vi-o como uma ferramenta especializada, adequada apenas para lidar com tarefas específicas. Eu realmente não o via como uma ferramenta de produção. No final de 2014, dois dos meus colegas participaram de um curso de QGIS ministrado por Alasdair Rae na Universidade de Sheffield. Ambos falaram com entusiasmo sobre quão bom era o QGIS, então decidi avaliá-lo como uma ferramenta que poderia ser usada para produzir todos os nossos mapas.

Dentro de duas semanas, estava convencido de que seria viável. O principal ponto de venda foi a capacidade de configurar guias de estilo para tudo, incluindo estilo de nível de zoom para mapas de ruas.

Eu tenho um sistema configurado onde temos conjuntos de folhas do Google com colunas para nome, lat, long, ícone de marcador, peso da fonte, tamanho da fonte e se você deseja que o marcador seja visível ou não.

O ícone do marcador é um menu suspenso conectado a uma tabela vLookUp que preenche todos os detalhes desse marcador.

Então tudo o que tenho a fazer é baixar o csv, importá-lo para o QGIS, aplicar um estilo e tenho um mapa que está 95% pronto para ser usado.

Para ser perfeitamente honesto, não consigo pensar em nenhuma fraqueza; há algumas coisas que eu gostaria de ver ou ser capaz de fazer, mas não vejo isso como uma fraqueza, apenas como um recurso ausente.

![](../images/ft_chinaMigration.png)

*Exemplo: Atração Urbana e Migração na China.*

**QGIS**: Quais são os conceitos ou recursos que você mais gosta no QGIS?

**Steven**: Existem inúmeros recursos que eu classificaria como salva-vidas! Mas principalmente o Quick OSM e o Georreferenciador me pouparam muito tempo, isso é absolutamente essencial quando os prazos estão apertados. O que, quando se trabalha para uma organização de notícias, geralmente é 90% do tempo.

![](../images/ft_china_henanGuangdong.png)

*Exemplo: Atração Urbana e Migração na China. Visualizações de detalhes.*

**QGIS**: Quais funcionalidades do QGIS que você sente falta? Você tem uma lista de funcionalidades ausentes que ajudariam muito se fossem implementadas?

**Steven**: Algumas coisas que eu gostaria de ver nas versões futuras são\...

Suporte a curvas de Bézier, o que seria particularmente útil em conjunto com o Georreferenciador. Eu sei que existe um complemento de spline, mas ele não oferece o controle total que uma curva de Bézier proporcionaria.

Ser capaz de salvar como imagem em tamanhos de arquivo maiores. Atualmente esta é a única maneira que eu posso criar uma cultura georreferenciada de um arquivo DEM para levar para o Blender. Mas é limitado ao tamanho da sua tela. Se eu tivesse um arquivo DEM de 8.000 pixels carregado no QGIS, gostaria de poder exportar a cultura em tamanho maior do que a minha tela para uso em vídeo HD, por exemplo.

**QGIS**: Se você perder alguns recursos do QGIS que o ajudariam - você consideraria melhorar o QGIS sozinho (com codificação no núcleo QGIS ou plug-ins do Python) ou consideraria contratar um desenvolvedor QGIS para implementar o recurso ausente? você? Ou você procuraria outras ferramentas para preencher essa lacuna?

**Steven**: Certamente não tenho as habilidades necessárias para fazer a programação sozinho; sou bastante proficiente em JavaScript, mas teria dificuldades com o Python. Eu adoraria contratar um desenvolvedor para implementar recursos, mas, infelizmente, não controlo nenhum orçamento, então uso outras ferramentas para contornar isso.

![](../images/ft_us_broadband_internet_subscription.png)

*Exemplo: Porcentagem de domicílios com assinatura de internet banda larga nos EUA.*

**QGIS**: Vamos falar sobre a experiência do usuário - a equipe do QGIS está ciente de que existem vários lugares na interface (diálogos, painéis, etc.) que poderiam ser muito melhorados. Você pode nos contar um pouco sobre onde na interface você vê o maior potencial para uma reformulação?

**Steven**: Acho que as ferramentas principais estão boas como estão; assim que você se familiariza com elas, são bastante óbvias. No entanto, uma coisa que acho um pouco frustrante é tentar rastrear um complemento após ele ter sido instalado. Eles criam seu próprio menu (MMQGIS), ficam sob um dos menus (Georreferenciador) ou criam seu próprio ícone (threejs). Seria útil ter uma janela de complementos que contivesse todos os complementos instalados. Novamente, isso não é impeditivo, mas tornaria mais fácil do que caçar em vários locais diferentes.

**QGIS**: Obrigada por seu tempo e pelo trabalho que você realiza promovendo e documentando fluxos de trabalho no QGIS!

![](../images/ft_potrait_steve_bernard.jpg)

*Retrato de Steve Bernard. Editor de Design Interativo no Financial Times.*

**Steven**: É um prazer, sou quase evangelista do QGIS! Daí os [31 tutoriais em vídeo](https://t.co/6aTE6G8h0T) e estou sempre feliz em espalhar a palavra.

Entrevista por A. Neumann e T. Sutton. Abril, 2016.

{{<content-end >}}
