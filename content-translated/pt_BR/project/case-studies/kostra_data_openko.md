---
HasBanner: false
archived: false
date: 2026-03-23
draft: false
featured: true
section: projeto
sidebar: true
thumbnail: images/thumbnail_openko.webp
title: Dados KOSTRA Gratuitos em openko.de
type: case-study

---
{{<content-start >}}
# Dados KOSTRA Gratuitos em openko.de
Este artigo apresenta o projeto [openko.de](https://www.openko.de/), que fornece **dados KOSTRA de forma estruturada e amigável, gratuitamente**. O conteúdo da plataforma foi implementado em grande parte usando o QGIS.
## Sobre o KOSTRA
O KOSTRA (também conhecido como KOSTRA-DWD) é um catálogo de chuvas intensas publicado pelo Serviço Meteorológico Alemão ("Deutscher Wetterdienst" em alemão, DWD). O acrônimo significa *Regionalização e Avaliação Coordenadas de Precipitações Intensas* ("Koordinierte Starkniederschlagsregionalisierung und -auswertung" em alemão).

O catálogo contém dados raster sobre alturas e intensidades de precipitação dependendo da duração da chuva e do período de retorno. O conjunto de dados cobre todo o território da Alemanha.

Durante décadas, os dados do KOSTRA só estavam disponíveis mediante pagamento junto ao DWD. Após uma alteração na Lei do DWD em 2017, esses conjuntos de dados tornaram-se acessíveis gratuitamente.

Embora os dados estejam disponíveis com e sem referência espacial, sua estrutura não é particularmente amigável e exige usuários experientes. Tabelas PDF bem estruturadas resumindo os valores de precipitação ainda estão disponíveis apenas mediante pagamento, atualmente 70€ (líquido) por célula de grade.
## O que é o openko.de?
Desde 2022, o site openko.de oferece mais de **21.000 tabelas e mapas PDF alternativos** para download gratuito. Além dos dados tabulares, cada PDF inclui um mapa mostrando a localização da célula de grade correspondente.

![Exemplo de trecho de uma tabela PDF do KOSTRA incluindo um mapa](../images/screenshot_pdf_example_table_and_map.webp)

A navegação para a célula de grade KOSTRA apropriada é fornecida por meio de um mapa web ([Mapa Interativo KOSTRA-DWD-2020](https://www.openko.de/kostra-dwd-2020-tabellen-kostenlos-herunterladen/)) com pesquisa de endereço integrada (Clique em "Interaktive Karte KOSTRA-DWD-2020" para acessar o mapa).

![Seleção de células de grade via mapa web](../images/screenshot_qgis2web_raster_selection.webp)

O projeto foi muito bem recebido. Seus usuários incluem principalmente consultorias de engenharia, empresas de construção e autoridades públicas que exigem dados do KOSTRA para o projeto e verificação de infraestrutura hidráulica. As universidades também usam o openko.de para fornecer aos estudantes acesso fácil aos dados do KOSTRA.

O sucesso do projeto também pode ser expresso quantitativamente: desde o seu lançamento em julho de 2022 até março de 2026, mais de **200.000 tabelas foram baixadas**. A 70€ por tabela (o preço do DWD), isso corresponde a um **valor total de mais de 14.000.000 de euros**!
## Como o openko.de foi criado e o papel do QGIS
As tabelas foram criadas usando o **Layout de Impressão do QGIS** e demonstram como a funcionalidade padrão do QGIS pode transformar dados brutos em saídas bem estruturadas e visualmente atraentes.

Para facilitar o processamento no QGIS, as tabelas de precipitação foram primeiro mescladas em um único arquivo CSV usando um script Python. O resultado é um conjunto de dados de mais de 45 MB, **contendo 351.759 linhas e mais de 10,2 milhões de entradas de dados**.

Cada linha contém um ID de célula de grade, permitindo que os dados sejam atribuídos de acordo. No layout, os valores de precipitação e as informações de incerteza são combinados em tabelas.

Embora essa abordagem tenha funcionado bem para o conjunto de dados menor KOSTRA-DWD-2010, surgiram problemas de desempenho com o KOSTRA-DWD-2020. A geração do **atlas** exigiu tempo de processamento excessivo, pois os dados precisavam ser recarregados para cada célula de grade. Uma estimativa preliminar indicava que a criação de aproximadamente 16.000 tabelas levaria cerca de 11 dias.

A solução foi simples: o conjunto de dados foi dividido em quatro partes e as tabelas foram geradas simultaneamente usando quatro instâncias paralelas do QGIS. Isso reduziu o tempo total de processamento para cerca de um dia.

Scripts Python adicionais foram desenvolvidos para:
- Gerar páginas de download formatadas em HTML, incluindo metadados como municípios, estados federados e códigos postais
- Enviar imagens de pré-visualização e arquivos PDF via API do WordPress

O mapa web foi criado usando o [complemento qgis2web](https://plugins.qgis.org/plugins/qgis2web/). Ele contém apenas duas camadas: um mapa base topográfico e a grade raster.

Os links de download são gerados sistematicamente com base nos IDs das células de grade, permitindo que cada feição inclua um link direto para sua página de download correspondente. Clicar em uma célula de grade abre um pop-up com o link correto que leva à página de download.
## Fontes de dados
As seguintes fontes de dados abertas foram usadas:
- Dados KOSTRA do DWD:<br />https://opendata.dwd.de/climate_environment/CDC/grids_germany/return_periods/precipitation/KOSTRA/
- Mapa base topográfico TopPlusOpen da Agência Federal de Cartografia e Geodesia ("Bundesamt für Kartographie und Geodäsie" em alemão):<br />https://sgx.geodatenzentrum.de/web_public/gdz/datenquellen/Datenquellen_TopPlusOpen.html

## Perspectivas
Uma API REST ([API REST](https://www.openko.de/rest-api-kostra-dwd-2020/)) foi recentemente desenvolvida para fornecer acesso aos dados KOSTRA. Atualmente, ela está disponível como versão beta e opera de forma confiável.

O lançamento oficial está planejado para julho de 2026, coincidindo com o quarto aniversário do openko.de. Este lançamento fará parte de um redesign completo do site, que também **introduzirá formatos de dados adicionais** juntamente com as saídas PDF existentes.
## Autor
![Alexander Altnöder](../images/alexander_altnoeder.webp)

Alexander Altnöder é um geólogo de engenharia baseado na Região do Ruhr, Alemanha. Ele trabalha extensivamente com SIG e programação, tanto profissional quanto particularmente.

{{<content-end >}}
