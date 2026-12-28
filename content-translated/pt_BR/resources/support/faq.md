---
draft: false
sidebar: true
subtitle: ''
title: FAQ
type: page

---
{{<content-start >}}
# FAQ
Aqui coletamos respostas para perguntas que surgem com muita frequência.
## Dúvidas do usuário
### Problemas de download
Se você está tentando baixar o QGIS e nada parece acontecer, consulte o gerenciador de downloads do seu navegador. Geralmente, ele pode ser encontrado como um ícone (baseado em seta, cronômetro ou gráfico de pizza) no canto superior direito da janela do seu navegador. Clique no ícone para ver o progresso do download ou cancelar o download. O procedimento normal com downloads no navegador é que ele primeiro pergunta onde salvar o arquivo (com uma caixa de diálogo de navegador de arquivos) e, em seguida, você deve esperar até que o download seja concluído. Como os pacotes de instalação do QGIS podem ser bastante grandes, dependendo do sistema operacional, você precisa ter paciência. O tamanho do download pode variar de várias centenas de megabytes a mais de um gigabyte (no caso de pacotes MSI do MS Windows). Dependendo da sua velocidade de download e da carga do QGIS Server, os downloads podem levar de vários minutos a várias horas.
### Eu preciso fazer uma doação para baixar o QGIS?
Este é um equívoco que ouvimos de vez em quando, mas não é verdade. Doar para o QGIS é opcional. Após baixar o QGIS, aparece uma mensagem lembrando que você pode opcionalmente doar para o QGIS. No entanto, você pode pressionar "Fechar esta mensagem" e continuar baixando sem nenhum problema. Queremos que o QGIS seja acessível a qualquer pessoa, independentemente da sua situação financeira. Se você é um usuário iniciante do QGIS, recomendamos que baixe, instale e teste o QGIS primeiro e descubra se o software é útil para as tarefas que deseja resolver. Somente se você gostar do QGIS e ele ajudar substancialmente em seus negócios, tarefas ou processos, você deve pensar em fazer uma doação para o QGIS ou apoiá-lo como um membro mantenedor.
### Como fazer uma questão sobre o QGIS?
Se você for fazer uma pergunta relacionada ao QGIS através das [listas de discussão]({{< ref "community/organisation/mailinglists" >}}), forneça informações suficientes para ajudar outras pessoas a entenderem facilmente qual é o seu problema. Sem uma pergunta clara e precisa, é muito difícil para qualquer pessoa responder, ou simplesmente leva muito tempo porque a resposta será uma pergunta para você, etc., etc. Você pode fornecer informações como:
- de preferência um título descritivo para o seu email
- que versão QGIS usa neste momento (exato)
- o que você está esperando para começar
- se for o caso, o que você já tentou e o resultado você tem
- se a sua pergunta é sobre alguma falha, você também pode fornecer:
  - o que exatamente é o erro (se possível: uma captura de tela, stacktrace, cópia de texto do erro).
  - qual o Sistema Operacional e versão
  - como instalou (osgeo4w? instalador standalone? compilação própria?)
  - em que momento é que ele falhou (reinstalar, nova instalação, atualização do sistema, mundanças no projeto)

Lembre-se de que quanto mais precisa for a sua pergunta, mais rápida e precisa poderá ser a resposta.

{{<rich-box-start icon="💁" layoutClass="tips" mode="html" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
No caso de uma função quebrada (com falha), você pode dar uma olhada no [rastreador de problemas do QGIS](https://github.com/qgis/QGIS/issues) antes de enviar um e-mail para a lista. Mais informações em [bug-reporting]({{< ref "resources/support/bug-reporting" >}}).

{{<rich-content-end >}}

{{<rich-box-end >}}
### Como os nomes de lançamento do QGIS são selecionados?
Após uma reunião de desenvolvedores bem-sucedida em Zurique (Suíça), decidimos que o próximo lançamento deveria estar relacionado a ela. Desde então, todos os lançamentos receberam nomes de locais de nossas reuniões de desenvolvedores.
### Pode abrir arquivos ECW com o QGIS?
O ECW é um formato de arquivo proprietário - consulte a [Página de Licenciamento](https://supportsi.hexagon.com/s/article/License-for-reading-or-writing-ECW-in-third-party-software) deles para entender como você pode usá-lo. Além disso, consulte a [documentação do GDAL](https://gdal.org/en/stable/drivers/raster/ecw.html#creation-options-1) para obter notas sobre como habilitar recursos licenciados se você tiver uma versão paga do ECW. O suporte ao ECW não está incluído em todas as versões binárias do QGIS e para todas as plataformas por padrão.

**Notas específicas da plataforma:**

***Windows***: Se você estiver usando o Windows e tiver baixado os **instaladores offline** (fornecidos pelos botões de download rotulados como **Versão de Longo Prazo para Windows ({{< param "ltrversion" >}} {{< param "ltrnote" >}})** e **Versão Mais Recente para Windows ({{< param "version" >}})**), o suporte à leitura de ECW é incluído por padrão.

Se você estiver usando o **Instalador de Rede OSGeo4W**, o suporte a ECW é instalado por padrão se você usar o fluxo de trabalho de instalação expressa. Se selecionar os componentes manualmente, você precisará habilitar explicitamente o pacote `gdal-ecw` para garantir que o suporte a ECW seja incluído na sua instalação.

***macOS***: Se você estiver usando o macOS, você pode baixar o arquivo DMG em [QGIS Downloads](https://qgis.org/download/). Isso inclui o suporte a ECW por padrão.

***Linux***: Por padrão, os binários do QGIS para a maioria das distribuições Linux *não* incluem suporte padrão a ECW. No entanto, você pode encontrar discussões e soluções para adicionar esse suporte em vários recursos de orientação.

Para o Ubuntu, por exemplo, você pode verificar os seguintes recursos:
- [Github - GDAL: How to open ECW Maps in QGIS 3.22](https://github.com/OSGeo/gdal/issues/8239)
- [Reddit - QGIS: Problem loading ECW file in Ubuntu (Linux)](https://www.reddit.com/r/QGIS/comments/icw98f/problem_loading_ecw_file_in_ubuntu_linux/?rdt=54968)
- [GIS Stack Exchange: Installing QGIS with ECW support on ubuntu 20.04](https://gis.stackexchange.com/questions/429214/installing-qgis-with-ecw-support-on-ubuntu-20-04/434980#434980).

### Como posso obter um formulário ou informação de conformidade VPAT / HECVAT / outra dos EUA?
Entre em contato com o grupo de usuários dos EUA. Eles estão analisando esses tópicos. Mais informações e detalhes de contato: https://www.qgis-us.org
## Dúvidas de desenvolvedores
### Posso compilar QGIS eu mesmo?
Sim, compilar o QGIS a partir do código-fonte é possível independentemente do SO que você usa (Windows, macOS, Linux). Leia [Building QGIS from source](https://github.com/qgis/QGIS/blob/master/INSTALL.md)
## Informações de citação
### Como citar o QGIS?
Se precisar citar o QGIS em seu trabalho ou para uma tarefa, use o estilo de citação que for mais útil:

Aqui estão algumas opções para citar o projeto de software QGIS em geral, uma versão específica do QGIS em uso ou a documentação do QGIS para permitir a reprodutibilidade:

**O projeto QGIS como um projeto de software em evolução, independente de um lançamento específico de software, por Identificador de Objeto Digital (DOI de conceito)**

Use o DOI de conceito [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.6139224.svg)](https://doi.org/10.5281/zenodo.6139224) quando
- referir-se ao software QGIS em geral (p.ex., em introduções ou seções de contexto)
- descrever fluxos de trabalho onde a versão exata não é crítica
- citar o QGIS como uma ferramenta de pesquisa de longo prazo ou infraestrutura

O DOI de conceito sempre apontará para a versão mais recente do QGIS e fornecerá uma referência estável para o projeto de software ao longo do tempo.

**Lançamentos específicos de software QGIS por Identificador de Objeto Digital (DOI de versão)**

Cada lançamento do QGIS desde a versão 3.22.4 (2022) tem seu próprio DOI de versão identificando um instantâneo preciso e arquivado do software (p.ex., um lançamento de software específico). Todos os DOI de versão estão vinculados ao DOI de conceito do projeto QGIS.

Consulte a Página Inicial do QGIS no Zenodo ([QGIS Zenodo Landing Page](https://zenodo.org/search?q=parent.id%3A6139224&f=allversions%3Atrue&l=list&p=1&s=10&sort=version)) para todos os DOI de versão específicos.
- QGIS 4.0.0 [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18889261.svg)](https://doi.org/10.5281/zenodo.18889261)
- QGIS 3.44 LTR [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15705458.svg)](https://doi.org/10.5281/zenodo.15705458)

**Citar o projeto QGIS em geral**

QGIS.org, {{< yeartag >}}. QGIS Geographic Information System. QGIS Association. http://www.qgis.org

**Citar o Manual do Programador do QGIS**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System Developers Manual. QGIS Association. Electronic document: {{< param-link "devcite" >}}

**Citar o Guia de Instalação do QGIS**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System Installation Guide. QGIS Association. Electronic document: https://github.com/qgis/QGIS/blob/master/INSTALL.md

**Citar o Guia do Usuário do QGIS**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System User Guide. QGIS Association. Electronic document: {{< param-link "userguidecite" >}}

**Citar a Documentação do QGIS Server**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System API Documentation. QGIS Association. Electronic document: {{< param-link "servercite" >}}

**Citar a Documentação da API do QGIS**

QGIS.org, {{< yeartag >}}. QGIS {{< param "ltrversion" >}}. Geographic Information System API Documentation. QGIS Association. Electronic document: {{< param-link "apicite" >}}

**Formato preferido:** [BibTeX](https://en.wikipedia.org/wiki/BibTeX)

Exemplo de entrada BibTeX:
```
@Manual{QGIS_software,
  title = {QGIS Geographic Information System},
  author = {{QGIS Development Team}},
  organization = {QGIS Association},
  year = {{{< yeartag >}}},
  url = {https://www.qgis.org},
}
```
**Citar o artigo do QGIS em Patterns**
```
@article{graser2025,
  title = {The QGIS project: Spatial without compromise},
  journal = {Patterns},
  volume = {6},
  number = {7},
  pages = {101265},
  year = {2025},
  issn = {2666-3899},
  doi = {https://doi.org/10.1016/j.patter.2025.101265},
  url = {https://www.sciencedirect.com/science/article/pii/S2666389925001138},
  author = {Anita Graser and Tim Sutton and Marco Bernasocchi}
}
```
### Eu criei um mapa com o QGIS, eu tenho que mencionar o QGIS?
Não há exigência de mencionar o QGIS para mapas produzidos com ele. É claro que é muito bem-vindo se você quiser adicionar uma nota dizendo que o mapa foi produzido com o QGIS. "Feito com QGIS" ou "Mapa criado usando o QGIS Livre e de Código Aberto" são bons exemplos de tal nota.

{{<rich-box-start icon="✋" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Nota
Não diga ©QGIS, pois o QGIS não detém direitos autorais sobre o seu trabalho.

{{<rich-content-end >}}

{{<rich-box-end >}}

{{<content-end >}}
