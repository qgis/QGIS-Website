---
author: Edward Crowther
categories:
- Estudos de caso
date: '2015-04-01'
description: O Grupo Dinamarquês de Desminagem (DDG), a unidade especializada em ação
  contra minas do Conselho Dinamarquês para Refugiados, atua no Afeganistão desde
  1999, realizando desminagem humanitária, remoção de munições não explodidas (UXO)
  e educação sobre o risco de minas.
draft: 'true'
heroImage: ''
tags:
- humanitária
- afeganistão
- estudo-de-caso
- mostruário
thumbnail: afeganistao3.jpg
title: Grupo Dinamarquês de Desminagem usando o QGIS no Afeganistão
type: showcase/case-studies

---
{{<content-start classes="notification is-light" >}}

O Danish Demining Group (DDG), a unidade especializada em ação contra minas do Conselho Dinamarquês para Refugiados, atua no Afeganistão desde 1999, realizando desminagem humanitária, eliminação de munições não explodidas (MNE) e educação sobre o risco de minas. O DDG Afeganistão fornece ação humanitária contra minas para salvar vidas, fortalecer a sensação de segurança por meio da educação de risco e ajudar a remover obstáculos ao uso produtivo de recursos, ajudando a realizar o potencial de desenvolvimento do Afeganistão. Desde o início das operações no Afeganistão, o DDG removeu mais de 24.000 minas terrestres e mais de 940.000 peças de MNE. Atualmente, o DDG atua nas províncias nortenhas de Balkh e Samangan, e nas províncias centrais de Cabul, Parwan e Panjshir.

No Afeganistão, as atividades de desminagem são coordenadas através do Centro de Coordenação de Ação contra Minas para o Afeganistão (MACCA), que coleta e dissemina informações geoespaciais sobre perigos conhecidos (campos minados, campos de batalha, tarefas de MNE 'pontuais') e atualiza essas informações à medida que a desminagem progride. Novos shapefiles desses 'polígonos de perigo' são emitidos pelo MACCA regularmente, e as organizações de desminagem podem usá-los para avaliar a situação de desminagem em suas áreas de operação. O DDG está testando o uso do QGIS dentro da organização para substituir os softwares comerciais caros que utilizava no passado.

![Modelos digitais de elevação permitem que o DDG obtenha uma ideia da localização de um campo minado](afghanistan1.png)

O uso de dados geoespaciais é extremamente útil nas fases de planejamento e levantamento. No Afeganistão, problemas de segurança e terreno acidentado significam que o novo levantamento físico de locais conhecidos nem sempre é fácil. Em vez disso, o uso de uma mistura de dados de suporte de fotografia de satélite ou aérea, mapas topográficos digitalizados da era soviética, shapefiles de perigo e modelos digitais de elevação permite que o DDG obtenha uma ideia da localização de um campo minado em relação ao terreno e às feições naturais e físicas ao redor antes de enviar uma equipe de levantamento. Os complementos do QGIS adicionam capacidades úteis, como a capacidade de visualizar o terreno em 3D. A captura de tela anexada acima, feita usando o complemento Qgis2threejs, mostra uma área logo ao sul do Palácio Darulaman em Cabul, com campos minados ativos (ao longo das cristas à esquerda) mostrados em vermelho sobre uma camada raster topográfica soviética combinada com dados SRTM. Os campos minados já limpos aparecem em verde claro.

![Áreas perigosas ativas mostradas em vermelho. Áreas perigosas já limpas aparecem em verde claro.](afghanistan2.jpg)

O campus da Universidade de Cabul ainda está contaminado com áreas suspeitas de perigo que se acredita compreenderem bombas lançadas por ar ou munições semelhantes. Embora não representem nenhuma ameaça imediata para estudantes ou funcionários, esses perigos exigirão limpeza eventual para permitir a futura construção dentro de uma instituição educacional vital para o desenvolvimento futuro do Afeganistão. Os perigos também são notáveis por estarem entre as últimas áreas perigosas significativas restantes na área metropolitana de Cabul. Usando o QGIS para combinar os polígonos de perigo de levantamentos anteriores com fotografia aérea de alta precisão fornecida pelo USGS, discrepâncias podem ser observadas, p.ex., onde os polígonos não correspondem à forma dos edifícios, como evidente na parte noroeste do campus, o que pode direcionar as equipes de levantamento para locais onde devem primeiro conduzir um novo levantamento mais preciso.

O QGIS também sincroniza bem com os dados coletados nas operações de campo usando o Garmin GPS portátil, permitindo que os mapas de apuramento sejam feitos com os locais das minas encontradas e destruídas.

O uso do QGIS, juntamente com um interesse renovado na análise de dados, estimulou novas maneiras de olhar para os dados disponíveis e combiná-los com outras fontes de dados para direcionar melhor as atividades de desminagem. Ele também está impulsionando melhores capacidades de mapeamento dentro da organização e a capacidade de comunicar melhor o impacto de seu trabalho aos doadores internacionais. Em uma parte do mundo onde o treinamento 'formal' de GIS é difícil de adquirir, a natureza colaborativa da comunidade de usuários do QGIS é muito apreciada, pois os problemas técnicos muitas vezes podem ser resolvidos consultando fóruns online. Em suma, o QGIS está desempenhando um papel na busca para livrar o Afeganistão de minas terrestres e MNE.
## Ligação
- Danish Demining Group <http://www.danishdemininggroup.dk/>

## Autor
![Edward Crowther](afghanistan3.jpg)

Edward Crowther é Diretor Adjunto de País no Danish Demining Group Afeganistão. Antes de entrar para o DDG no Afeganistão, Edward trabalhou com a agência humanitária de desminagem The HALO Trust em Angola e Sri Lanka. Ele possui mestrado em Estudos de Desenvolvimento pela Escola de Estudos Orientais e Africanos da Universidade de Londres.

{{<content-end >}}
