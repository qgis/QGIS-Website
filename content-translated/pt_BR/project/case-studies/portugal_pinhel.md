---
HasBanner: false
archived: false
date: 2015-01-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/portugal_pinhel1.jpg
title: QGIS e Cartografia de Perigosidade e Risco de Incêndio Florestal em Portugal
type: case-study

---
{{<content-start >}}
# QGIS e Cartografia de Perigosidade e Risco de Incêndio Florestal em Portugal
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de janeiro de 2015</span>
</p>

Todos os anos, centenas de incêndios consomem vastas áreas de floresta e mato em Portugal, traduzindo-se esta realidade em enormes perdas económicas, sociais e ambientais. Para fazer face a este risco, o governo português, através da Autoridade Florestal Nacional (AFN), decidiu criar gabinetes técnicos nas autarquias locais com a finalidade de, entre outras atribuições, elaborar Planos Municipais de Defesa da Floresta Contra Incêndios e Planos Operacionais Municipais.

De modo a apoiar a elaboração destes documentos, a AFN disponibilizou guias técnicos com uma metodologia para o cálculo e mapeamento do Perigo e Risco de Incêndio Florestal. Além disso, foram oferecidos tutoriais para acompanhar esta metodologia, utilizando Software Proprietário. Contudo, os custos de aquisição e licenciamento desse software são inacessíveis para a maioria das administrações locais mais pequenas e, por isso, decidiu-se criar e disponibilizar um guia com uma metodologia para o desenvolvimento da cartografia de Perigo e Risco utilizando apenas Software Livre e de Código Aberto \[<http://goo.gl/TSv2E>\].

Assim, decidiu criar-se e disponibilizar-se um guia com uma metodologia para a produção de cartografia de Perigosidade e Risco de Incêndio Florestal com recurso, em exclusivo, a software livre e de código aberto, nomeadamente: QGIS, GRASS GIS, gvSIG e bibliotecas GDAL/OGR. O guia descreve todas as tarefas de geoprocessamento necessárias à elaboração do Plano Operacional Municipal, segundo a metodologia da AFN. Grande parte das tarefas foram levadas a efeito com o QGIS, tendo-se utilizado o GRASS para as rotinas de análise espacial no modelo raster. O gvSIG foi utilizado essencialmente para o cálculo de tempos de deslocação e análise de redes, por intermédio da sua extensão Network Analysis, e as bibliotecas GDAL/OGR permitiram fazer transformações entre diversos sistemas de referência.

Após um vasto conjunto de testes à metodologia, e de três anos de aplicação real à elaboração do Plano Operacional Municipal do concelho de Pinhel, pode dizer-se que as alternativas propostas permitem substituir, com muitas vantagens, os softwares proprietários que geralmente são utilizados para essa tarefa. A validação dos resultados tem permitido concluir que, apesar da relativa simplicidade do modelo conceptual, a metodologia possui uma capacidade preditiva bastante boa, e que a sua implementação em software Open Source não interfere de forma negativa com os resultados obtidos, bem pelo contrário.
> ![](../images/portugal_pinhel1.jpg)

<figure>
<img src="../images/portugal_pinhel2.jpg" class="align-right" alt="portugal_pinhel2.jpg" />
<figcaption>Mapas de Perigo e Risco de Incêndio Florestal de Pinhel, implementados com Software de Código Aberto.</figcaption>
</figure>

Numa segunda fase, procurou agilizar-se este processo, através da sua automatização, com recurso a modelos que estabelecem um fluxo de trabalho e que executam um vasto conjunto de tarefas, praticamente sem necessidade de intervenção humana. Esta segunda fase consistiu, essencialmente, na automatização de todo o processo descrito no guia prático que resultou da primeira fase. Esta automatização poderá significar a redução de várias horas de intenso trabalho por parte do técnico que pretende elaborar anualmente o Plano Operacional Municipal, para apenas alguns minutos, nos quais a intervenção humana se resume à selecção dos dados de entrada e à indicação do local onde se pretendem guardar os dados de saída.

<figure>
<img src="../images/portugal_pinhel3.png" class="align-right" alt="portugal_pinhel3.png" />
<figcaption>Interface do Modelo Sextante para calcular a Probabilidade do Perigo de Incêndio Florestal.</figcaption>
</figure>

No seguimento desta segunda fase, utilizámos a versão em Python do software Sextante, que funciona integrado no QGIS e adiciona um amplo conjunto de aplicações independentes (GRASS GIS, SAGA GIS, OTB, R, GDAL/OGR, Pymorph, LASTools, scripts Python, etc..) numa única interface, fornecendo uma enorme caixa de ferramentas de geoprocessamento para os usuários do QGIS. Para além da integração destas aplicações no QGIS, o Sextante possui uma ferramenta para criar modelos, tirando partido dos módulos oferecidos por qualquer um desses softwares que agrega. Assim, criámos um modelo para automatizar o processo de produção de mapas de Perigo e Risco de Incêndio Florestal, utilizando ferramentas do GRASS, SAGA, fTools e MMQGIS.

<figure>
<img src="../images/portugal_pinhel4.png" class="align-right" alt="portugal_pinhel4.png" />
<figcaption>Parte do modelo desenvolvido para automatização da produção de cartografia de Perigo e Risco de Incêndio Florestal.</figcaption>
</figure>

Os resultados obtidos até ao momento são muito promissores, uma vez que já é possível conseguir automaticamente a criação dos Mapas de Perigo e Risco \[2\]. Tendo em conta que a versão em Python do Sextante ainda é muito recente e está em forte construção, existem alguns problemas que devem ser corrigidos para que os modelos possam ser concluídos, o que certamente acontecerá muito em breve, dado o dinamismo que o projeto Sextante apresenta. Como trabalho futuro, pretendemos aplicar, também de forma automática, a simbologia aos resultados, bem como fornecer os layouts finais no Compositor do QGIS, prontos a exportar e/ou imprimir. Após a conclusão da segunda fase e a realização de um conjunto suficiente de testes que permitam validar os resultados obtidos, é nossa intenção disponibilizar o modelo de forma livre e aberta.
## Conclusões
As alternativas estudadas revelaram-se de enorme qualidade, permitindo realizar todas as operações recomendadas nos Guias Técnicos da AFN, em muitos pontos, de forma até mais eficiente do que com softwares proprietários. Em termos de facilidade de utilização constatou-se, também, que este tipo de software não é, de forma nenhuma, mais complexo que o proprietário, exigindo apenas mais conhecimentos técnicos dos modelos e algoritmos implementados que, contudo, permitem um grau de liberdade muito superior, possibilitando explorar e afinar os modelos a cada situação em particular. O processo de produção de cartografia de Perigosidade e Risco de Incêndio Florestal com recurso, em exclusivo, a software Open Source está perfeitamente consolidado, após vários anos de testes e aplicação na elaboração do Plano Operacional Municipal de Pinhel.

O facto do software Código Aberto se basear em standards e de suportar a maioria dos formatos de dados, permite uma completa interoperabilidade entre softwares, possibilitando optar pelo que mais convier ao usuário em cada momento. Apesar da proposta apontar um conjunto específico de softwares, nada impede que sejam substituídos por quaisquer alternativas existentes no vasto leque de propostas de software de código aberto para Sistemas de Informação Geográfica. Contudo, o QGIS apresenta-se cada vez mais como a solução FOSS4G de código aberto para SIG mais completa, estável e fácil de usar, e cujo projeto é mais dinâmico, com uma rápida correção de erros e uma implementação quase diária de novos plugins que adicionam funcionalidades específicas para as mais diversas áreas de atuação.
## Autor
<figure>
<img src="../images/portugal_pinhelaut.png" class="align-left" height="200" alt="portugal_pinhelaut.png" />
<figcaption>Pedro Venâncio</figcaption>
</figure>

Pedro Venâncio, Licenciado em Geologia, Pós-graduado em Software Livre e Mestre em Sistemas de Informação Geográfica. Foi investigador no Centro de Geofísica da Universidade de Coimbra, no Laboratório Nacional de Engenharia Civil e é actualmente responsável pelo Serviço de Cartografia e Sistemas de Informação Geográfica do Município de Pinhel.

{{<content-end >}}
