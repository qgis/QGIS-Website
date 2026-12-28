---
HasBanner: false
archived: true
date: 2012-05-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/italy_vicenza1.png
title: Usando QGIS para o planejamento urbano no município de Montecchio Maggiore,
  Vicenza, Itália
type: case-study

---
{{<content-start >}}
# Usando QGIS para o planejamento urbano no município de Montecchio Maggiore, Vicenza, Itália
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de maio de 2012</span>
</p>

Monteccio Maggiore é uma pequena cidade localizada no centro-oeste de Vicenza (com cerca de 24.000 habitantes). E, como muitos outros municípios italianos, gerencia o planejamento urbano; em particular, o planejamento urbano e o que chamamos de "plano de recuperação", também conhecido como PDR —— Piani Di Recupero. Esta ferramenta urbanística é dedicada à área histórica no centro da cidade e requer um estudo específico: estado de conservação do edifício, uso pretendido, nota histórica particular por meio de levantamento e restituição para produzir gráficos planimétricos e de perspectivas. Para esse propósito, utilizou-se o QGIS em adição ao banco de dados Postgresql/Postgis, código PHP, suíte LibreOffice e QCAD (LibreCAD).
## A tarefa
<figure>
<img src="../images/italy_vicenza1.png" class="align-right" alt="italy_vicenza1.png" />
<figcaption>Esquema do Fluxo de Trabalho</figcaption>
</figure>

O esquema irá clarificar o fluxo de trabalho:

Toda a informação dos edifícios foi recuperado através de levantamento e escrita numa agenda. Uma vez no escritório, os dados foram intriduzidos para a base de dados Postgresql/Postgis através uma um formulário PHP usando um navegador de internet (Firefox e também o Iceweasel). NUm segundo momento a shapefile de cada efifício foi desenhada com o QGIS e ligada à tabela de levantamento através da chave de campo id (vista PostgreSQL/Postgis)

Ao mesmo tempo as fachadas dos edifícios foram projectadas usando o QCAD (LibreCAD).

O PDR (plano de recuperação) deve seguir regras restritas para adquirir gráficos específicos:
- Estado Actual
- Estado do Projecto
- Utilização pretendida (presente)
- Utilização pretendida (projecto)
- Tipo de intervenção admitida

Para cada gráfico mapas temáticos foram produzidas usando o atributo e dados recuperados durante a pesquisa (para o estado atual) e os dados modificados durante a fase de estudo e concepção.

Assim, uma foto foi vinculada a cada edifício, facilitando o projeto e a análise no projeto SIG (usando o recurso de "ação"). As ferramentas SQL (pgquery, postgis manager, dbmanager e outros) permitiram obter consultas muito sofisticadas imediatamente visualizáveis na tela do mapa, tais como: cálculo de volume dividido pelo uso pretendido do edifício, cálculo da área de padrões em porcentagem da área total de planejamento e outras consultas menores. Todos os itens úteis para o estudo de projeto e planejamento que não seriam possíveis de outra forma sem uma ferramenta muito robusta como o SIG (e o QGIS em particular).

<figure>
<img src="../images/italy_vicenza2.png" class="align-right" alt="italy_vicenza2.png" />
<figcaption>Projeto QGIS com visualização de dados de edifícios</figcaption>
</figure>

Finalmente um relatório sintetizado para cada edifício foi produzido usando a ferramenta de produtividade libreoffice. O relatório consiste no sumário da tarefa com fotografia, extracto da cartografia que está localizada no edifício em concurso e a data do seu actual estado.

<figure>
<img src="../images/italy_vicenza3.png" class="align-right" alt="italy_vicenza3.png" />
<figcaption>Compositor de impressão do QGIS para o layout gráfico final</figcaption>
</figure>

## Conclusão
A força do QGIS é a interface muito amigável combinada com as várias ferramentas que ele oferece. A conexão com vários formatos de dados (arquivos shape, banco de dados SpatiaLite, banco de dados PostgreSQL/PostGIS, \...) facilita e aumenta a interoperabilidade entre diferentes mundos. E, portanto, a liberdade oferecida pelo software livre (QGIS, PHP, LibreOffice, QCAD) estimula e abre novos horizontes.

E por último mas não menos importante: nós trabalhamos em diferentes plataformas (Windows 7 de 64 bits, o Windows XP de 32 bits, servidor e cliente  Debian), mas nós nunca encontramos problemas insuperáveis.
## Autor
<figure>
<img src="../images/italy_vicenzaaut.png" class="align-left" height="200" alt="italy_vicenzaaut.png" />
<figcaption>Flavio Rigolon</figcaption>
</figure>

Este artigo foi contribuído em maio de 2012 por Flavio Rigolon. Ele vive em Vicenza (Itália) e trabalha no município de Montecchio Maggiore como gerente de SIT. Ele migrou quase todos os dados de SIG de plataformas proprietárias para livres (QGIS, PostgreSQL/PostGIS, SpatiaLite). É membro da GFOSS.it (Associazione Italiana per l\'Informazione Geografica Libera) desde 2007 e foi membro da diretoria da GFOSS.it de 2010 a 2012.

{{<content-end >}}
