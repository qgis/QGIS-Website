---
HasBanner: false
archived: false
date: '2025-06-08'
draft: false
featured: true
section: projeto
sidebar: true
thumbnail: images/portugal_trees_inventory3.webp
title: Usando QGIS e Mergin Maps para criar inventários de árvores urbanas em Portugal
type: case-study

---
{{<content-start >}}
# Usando QGIS e Mergin Maps para criar inventários de árvores urbanas em Portugal
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>08 de junho de 2025</span>
</p>

A NaturalGIS \[<https://www.naturalgis.pt>\] é uma empresa portuguesa especializada em Sistemas de Informação Geográfica (SIG), com foco particular nas tecnologias QGIS e PostGIS. Sua atividade principal abrange a prestação de suporte técnico, treinamento e desenvolvimento de soluções SIG personalizadas, incluindo plataformas WebGIS e complementos do QGIS.

O Mergin Maps \[<https://merginmaps.com>\] é uma plataforma de dados geoespaciais que permite a coleta e sincronização de dados em campo usando o QGIS. Sua atividade principal é fornecer ferramentas para mapeamento móvel offline e fluxos de trabalho SIG colaborativos. O serviço é amplamente utilizado em monitoramento ambiental, telecomunicações, agricultura ou gerenciamento de ativos.

Em 2021, o governo português aprovou uma lei que rege a gestão de árvores em áreas urbanas, exigindo que os municípios publiquem um inventário de todas as árvores em terras públicas urbanas. A NaturalGIS está usando o QGIS e o Mergin Maps para realizar levantamentos a fim de criar inventários de árvores urbanas em vários municípios portugueses (p.ex., Mação, Palmela, Lourinhã e Soure). A combinação do QGIS e do Mergin Maps permite a criação de uma estrutura de dados personalizada para atender aos requisitos dos regulamentos, ao mesmo tempo em que fornece uma interface móvel simplificada para usuários não técnicos coletarem dados de levantamento precisos.

<figure>
  <img src="../images/portugal_trees_inventory1.webp" class="align-right" alt="Simple user interface makes Mergin Maps easy to use for non-technical users" />
  <figcaption>A interface de usuário simples torna o Mergin Maps fácil de usar para usuários não técnicos</figcaption>
</figure>

## Elaborando um levantamento arbóreo em conformidade com as regulamentações usando o QGIS
O regulamento determina que as seguintes informações devem ser coletadas para cada árvore localizada em terrenos municipais:
- Espécie ou outra classe especial
- Dimensões (altura total, diâmetro, etc.)
- Idade aproximada
- Estado de saúde
- Geolocalização
- Motivos do status de proteção (se houver)

Para confirmar a identificação correta das árvores, fotografias também são tiradas do tronco, galhos, folhas e de quaisquer frutos/pinhas. Detalhes adicionais, como o tipo de solo onde a árvore está plantada, sistema de irrigação, tamanho do dossel, sinais de doença/estresse ou defeitos e outras informações também são coletados.

O projeto foi desenhado usando o QGIS e os dados foram hospedados em seu próprio servidor com uma implantação do Mergin Maps Community Edition (CE), uma versão do Mergin Maps publicada sob a licença GNU AGPL-3.

A configuração do projeto usou alguma visibilidade condicional e widgets de anexo de foto. Devido ao grande número de fotos necessárias para a coleta do projeto, foi usada um recurso no Mergin Maps que restringe o download de fotos para cada dispositivo. Para economizar ainda mais o armazenamento do dispositivo, todos os dias um script era executado usando as ferramentas CLI do Mergin Maps para remover as fotos do projeto e armazená-las em um servidor web. Em seguida, um link para a foto era armazenado em um campo dedicado na camada de levantamento, o que permitia a pré-visualização da foto no aplicativo.

<figure>
  <img src="../images/portugal_trees_inventory2.webp" class="align-right" alt="Mobile forms were set up in QGIS project and transferred to Mergin Maps" />
  <figcaption>Formulários móveis foram configurados no projeto do QGIS e transferidos para o Mergin Maps</figcaption>
</figure>

## Coleta de dados otimizada para uso móvel
Os dados foram coletados por equipes de 2 a 4 inspetores em cada município. Normalmente, eles conseguiam coletar dados a um ritmo de cerca de 150 árvores por dia, em média. A interface otimizada para dispositivos móveis do Mergin Maps facilitou o aprendizado rápido dos métodos de coleta de dados por usuários não técnicos.

Assim que o inventário inicial foi coletado pela equipe, eles realizavam um processo de transição para treinar a equipe da prefeitura local sobre como gerenciar o projeto no QGIS e atualizar os dados no aplicativo conforme necessário. O uso do QGIS e do Mergin Maps para este projeto garantiu que o inventário de árvores pudesse ser coletado com precisão e em tempo hábil.

<figure>
  <img src="../images/portugal_trees_inventory3.webp" class="align-right" alt="The QGIS project used for the inventory" />
  <figcaption>O projeto QGIS usado para o inventário</figcaption>
</figure>

## Autor
Giovanni Manghi, bacharel em Biologia, é sócio-proprietário e diretor de tecnologia (CTO) na NaturalGIS localizada em Évora, Portugal.

{{<content-end >}}
