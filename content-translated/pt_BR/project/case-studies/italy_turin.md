---
HasBanner: false
archived: true
date: 2013-01-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/italy_turin1.jpg
title: O Instituto de Pesquisa para Proteção Geo-hidrológica de Turim —— Gerenciamento
  de arquivo de fotos aéreas
type: case-study

---
{{<content-start >}}
# O Instituto de Pesquisa para Proteção Geo-hidrológica de Turim —— Gerenciamento de arquivo de fotos aéreas
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de janeiro de 2013</span>
</p>

O Instituto de Investigação para a Protecção Geo-hidrológica de Turin (IRPI), membro do Conselho Nacional de Investigação Italiano (CNR), começou a sua actividade em 1970. As suas habilidades estão juntas deste a sua fundação com interesse em vários sectores de investigação, ex.: o estudo de características geológicas e hidro-geológicas do sistema de rio Alpine-Po (Norte de Itália) ou a monitorização, previsão e prevenção de catástrofes naturais. Estas tarefas são tomadas pela aplicação de uma abordagem multidisciplinar que inclui ciências da terra, engenharia e geomática.

Para realizar pesquisas e estudos exaustivos, além de levantamentos de campo, modelagem e análise de registros históricos, são empregados fotogramas aéreos. Seu uso varia, desde análises visuais "simples" até processamentos complexos, como restituição estereoscópica ou segmentação de imagens.

O instituto, para os fins explicados, mantém em seu arquivo cerca de 170.000 fotogramas recentes e históricos —— o mais antigo datando da década de 1920 (Figura 1) —— cobrindo, em diferentes anos, a bacia do Pó ou parte dela. Alguns fotogramas cobrem outras bacias no norte da Itália. Além disso, os arquivos mantêm planos de voo dos fotogramas descritos (Figura 1).

<figure>
<img src="../images/italy_turin1.jpg" class="align-left" alt="italy_turin1.jpg" />
<figcaption>Fotograma de 1929 (esquerda) e plano de voo de 1954 (direita).</figcaption>
</figure>

## Gestão do arquivo
Para lidar com tal quantidade de dados, foi adotada uma abordagem SIG. Primeiro, cada plano de voo, mostrando as pegadas dos fotogramas, foi digitalizado, georreferenciado e vetorizado no formato shapefile. Em seguida, os fotogramas foram digitalizados a 600 DpI e os arquivos foram nomeados de acordo com um código incluindo folha de mapa, ano de aquisição, número da faixa, número de série do fotograma e código de propriedade (do IRPI ou externo).

Cada pegada no plano de voo digitalizado recebeu, em seus atributos, os códigos anteriores para vincular o shapefile aos fotogramas digitalizados, por meio do uso do complemento eVis (Horning et al, 2009), e para permitir uma interface amigável para pesquisa e referência (Figura 2). Os dados referentes ao código do fotograma foram armazenados em campos da tabela de atributos e, em seguida, por meio da Calculadora de campos, um campo "Link" foi criado armazenando os caminhos dos arquivos dos fotogramas.

<figure>
<img src="../images/italy_turin2.jpg" class="align-left" alt="italy_turin2.jpg" />
<figcaption>Exibição de fotograma (complemento eVis)</figcaption>
</figure>

Além disso, devido à quantidade de dados pesquisáveis, foi desenvolvida uma interface de pesquisa geográfica. Graças aos recursos do construtor de modelos gráfico (no complemento Processing, anteriormente SEXTANTE), a ferramenta desenvolvida, por meio de diferentes máscaras de seleção e caixas de entrada, permite ao usuário selecionar entre três camadas (limites administrativos, folhas de mapa e rios), encontrar uma feição consultando sua tabela e usá-la para consultar espacialmente um plano de voo digitalizado com o objetivo de selecionar pegadas de fotogramas que interceptam a feição selecionada (Figura 3). Com este procedimento, é possível apontar o fotograma selecionado e simplesmente exibi-lo com a ferramenta descrita anteriormente ou extrair, por seus nomes de arquivo e caminho, os arquivos dos fotogramas para processamento posterior.

<figure>
<img src="../images/italy_turin3.jpg" class="align-left" alt="italy_turin3.jpg" />
<figcaption>Esquema do construtor de modelos gráfico usado na ferramenta de seleção (ao fundo: polígonos roxos - folhas de mapa; polígonos laranjas rotulados - pegadas de fotogramas; polígonos marrons - limites administrativos dos municípios)</figcaption>
</figure>

A colecção de fotogramas é de grande interesse para a investigação (ex.: Godone et al, 2014) e em ambientes profissionais (Figura 4). Agora devido aos procedimentos descritos e as ferramentas, a colecção está completamente acessível desde 2009, e os fotogramas são usados em vários projectos, seja internamente e externamente ao Instituto. as características do QGIS e os seus módulos permitiram desenvolver ferramentas e procedimentos que optimizaram o arquivo de fotogramas quer na implementação quer na sua gestão e a sua exploração.

<figure>
<img src="../images/italy_turin4.jpg" class="align-left" alt="italy_turin4.jpg" />
<figcaption>Gráfico de pizza mostrando diferentes áreas de interesse empregando fotogramas no ano de 2013</figcaption>
</figure>

## Referências
- Godone D., Garbarino M., Sibona E., Garnero G., Godone F. (2014) "Progressive fragmentation of a traditional Mediterranean landscape by hazelnut plantations: The impact of CAP over time in the Langhe region (NW Italy)", Land use policy, ISSN: 0264-8377
- Horning N., Koy K., Ersts P. (2009) "eVis (v1.1.0) User\'s Guide. American Museum of Natural History, Center for Biodiversity and Conservation" Disponível em <http://biodiversityinformatics.amnh.org/>

## Links
- Website do arquivo de fotos aéreas: <http://www.irpi.to.cnr.it/index_en.php?page=aerofototeca_en>

## Autores
<figure>
<img src="../images/italy_turinaut1.jpg" class="align-left" height="120" alt="italy_turinaut1.jpg" />
<figcaption>Danilo Godone</figcaption>
</figure>

Danilo Godone é bolsista de pós-doutorado na Universidade de Turim, estudando a contribuição geomática no monitoramento de deslizamentos de terra, geleiras e, mais genericamente, de desastres naturais. É membro do NATRISK —— Centro de Pesquisa sobre Riscos Naturais em Ambientes Montanhosos e de Colinas, na mesma universidade. Ele também atua como consultor freelancer nos mesmos tópicos.

<figure>
<img src="../images/italy_turinaut2.jpg" class="align-left" width="120" alt="italy_turinaut2.jpg" />
<figcaption>Franco Godone</figcaption>
</figure>

Franco Godone é um técnico especializado no Instituto de Investigação para Protecção Geo-Hidrológica de Turin (IRPI-CNR) desde 1972. Ele está envolvido nos levantamentos topográficos e aéreo-fotogramétricos e análise de dados nas regiões alpinas.

{{<content-end >}}
