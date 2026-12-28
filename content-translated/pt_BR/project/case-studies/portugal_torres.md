---
HasBanner: false
archived: true
date: 2010-11-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/portugal_torres1.jpg
title: QGIS e GRASS aplicados à gestão paleontológica na costa Oeste de Portugal
type: case-study

---
{{<content-start >}}
# QGIS e GRASS aplicados à gestão paleontológica na costa Oeste de Portugal
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de novembro de 2010</span>
</p>

A Associação Leonel Trindade -- Sociedade de História Natural (ALT-SHN) é uma instituição sem fins lucrativos sediada em Torres Vedras, Portugal, especializada em paleontologia. A instituição gere uma vasta coleção de fósseis, principalmente do Jurássico Superior. Uma das questões fundamentais na gestão paleontológica é avaliar o contexto espacial dos locais de onde os fósseis são extraídos -- centenas de sítios que representam milhares de espécimes diferentes.
## O Projeto
![](../images/portugal_torres1.jpg)

Em 2008, surgiu a ideia de explorar as tecnologias SIG para apoiar a investigação e obter uma perspetiva mais holística sobre o património com que lidávamos. Esta ideia impulsionou o Projeto SIGAP (SIG aplicado à paleontologia) \[2\]. O projeto, apoiado por entidades públicas e privadas -- principalmente o Município, a Digiterra.hu e o Instituto Geográfico do Exército (IGeoE), teve três objetivos:
- Levantamentos de campo com recurso a GPS diferencial de modo a recolher as coordenadas dos sítios;
- Construir um modelo de risco para identificar ameaças ao património paleontológico;
- Montar uma base de dados para gerir toda esta informação e posteriormente iniciar a inventariação da colecção.

## Software utilizado
O QGIS foi a plataforma central de todo projecto. Os dados de campo eram descarregados directamente no QGIS e posteriormente editados e manipulados de modo a obter a informação final. A interface GRASS providenciada pelo QGIS permitiu-nos levar a cabo análises espaciais complexas sobre rasters e assim obter o modelo de risco que necessitávamos para planear futuramente o trabalho de campo. Além disso, QGIS também nos permitiu importar dados de uma base de dados PostGIS e visualizá-los no QGIS.

<figure>
<img src="../images/portugal_torres2.jpg" class="align-right" alt="portugal_torres2.jpg" />
<figcaption>Edição e visualização de dados de pontos vetoriais</figcaption>
</figure>

A escolha pelo QGIS também foi incentivada pelo suporte multiplataforma. A instituição possui três instalações distintas, e cada uma dessas instalações possui sistemas diferentes — temos Mac, Windows PC e Linux PC, portanto é de extrema importância que tenhamos a liberdade de instalar o software em qualquer máquina que quisermos para não ficarmos presos a um computador específico.

<figure>
<img src="../images/portugal_torres3.jpg" class="align-right" alt="portugal_torres3.jpg" />
<figcaption>Mapa de Risco Paleontológico</figcaption>
</figure>

## Conclusão
A experiência geral com o QGIS só pode ser classificada como muito boa e recomendável. Do nosso ponto de vista, a principal vantagem do QGIS é que ele não é apenas um software SIG — é um pacote de produtividade para dados espaciais. Ele nos permitiu aproveitar outras ferramentas poderosas dentro de um único ambiente de trabalho. A partir do QGIS, você pode trabalhar com GRASS, com PostGIS, com dados de GPS, com serviços web e com dezenas de complementos úteis desenvolvidos por usuários em todo o mundo. A interface amigável também é uma grande vantagem, especialmente se você tiver que treinar usuários iniciantes, como fizemos. A facilidade da interface torna a produção de mapas uma tarefa cotidiana e aproximou as pessoas de abordagens espaciais \[3\].
## Referências
- [1] www.alt-shn.org (somente em português)
- [2] MANO, André. (2009) -- Sistema de Informação Geográfica Aplicado à Paleontologia. Paleolusitana: Revista de Paleontologia e Paleoecologia, Torres Vedras: Alt-Sociedade de História Natural. ISSN 1647-2756, n.º 1, p. 245-250.
- [3] Mano, André. (2010) -- Projecto SIGAP, Trabalho de Projecto apresentado como requisito parcial para a obtenção do grau de Mestre em Ciência e Sistemas de Informação Geográfica. ISEGI -- UNL, Lisboa, 2010

## Autor
<figure>
<img src="../images/portugal_torresaut.png" class="align-left" height="200" alt="portugal_torresaut.png" />
<figcaption>André Mano</figcaption>
</figure>

Este artigo foi contribuído em novembro de 2010 por André Mano. Ele é responsável pelo Departamento Geográfico da Associação Leonel Trindade -- Sociedade de História Natural. Sua área de interesse concentra-se em aplicações de geotecnologia nos campos da paleontologia, arqueologia e patrimônio cultural.

{{<content-end >}}
