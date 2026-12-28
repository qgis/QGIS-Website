---
draft: 'true'

---
# QGIS e GRASS aplicados à gestão paleontológica na costa Oeste de Portugal
A Associação Leonel Trindade -- Sociedade de História Natural (ALT-SHN) é uma instituição sem fins lucrativos sediada em Torres Vedras, Portugal, especializada em paleontologia. A instituição gere uma vasta coleção de fósseis, principalmente do Jurássico Superior. Uma das questões fundamentais na gestão paleontológica é avaliar o contexto espacial dos locais de onde os fósseis são extraídos -- centenas de sítios que representam milhares de espécimes diferentes.
## O Projeto
![](./images/portugal_torres1.jpg){.align-right}

Em 2008, surgiu a ideia de explorar as tecnologias SIG para apoiar a investigação e obter uma perspetiva mais holística sobre o património com que lidávamos. Esta ideia impulsionou o Projeto SIGAP (SIG aplicado à paleontologia) \[2\]. O projeto, apoiado por entidades públicas e privadas -- principalmente o Município, a Digiterra.hu e o Instituto Geográfico do Exército (IGeoE), teve três objetivos:
- Levantamentos de campo com recurso a GPS diferencial de modo a recolher as coordenadas dos sítios;
- Construir um modelo de risco para identificar ameaças ao património paleontológico;
- Montar uma base de dados para gerir toda esta informação e posteriormente iniciar a inventariação da colecção.

## Software utilizado
O QGIS foi a plataforma central de todo projecto. Os dados de campo eram descarregados directamente no QGIS e posteriormente editados e manipulados de modo a obter a informação final. A interface GRASS providenciada pelo QGIS permitiu-nos levar a cabo análises espaciais complexas sobre rasters e assim obter o modelo de risco que necessitávamos para planear futuramente o trabalho de campo. Além disso, QGIS também nos permitiu importar dados de uma base de dados PostGIS e visualizá-los no QGIS.

![Edição e visualização de dados vetoriais de pontos](./images/portugal_torres2.jpg){.align-right}

A escolha do QGIS também foi incentivada pelo suporte multiplataforma. A instituição possui três instalações distintas, e cada uma dessas instalações possui sistemas diferentes \---- temos Mac, PC Windows e PC Linux, portanto, é de extrema importância termos a liberdade de instalar o software em qualquer máquina que quisermos para não ficarmos presos a um computador específico.

![Mapa de Risco Paleontológico](./images/portugal_torres3.jpg){.align-right}
## Conclusão
A experiência geral com o QGIS só pode ser classificada como muito boa e recomendável. Do nosso ponto de vista, a principal vantagem do QGIS é que ele não é apenas um software de SIG --\-- ele é um pacote de produtividade para dados espaciais. Ele nos permitiu aproveitar outras ferramentas poderosas em um único ambiente de trabalho. A partir do QGIS, você pode trabalhar com o GRASS, com o PostGIS, com dados de GPS, com web services e com dezenas de complementos úteis desenvolvidos por usuários em todo o mundo. A interface amigável também é uma grande vantagem, especialmente se você precisar treinar usuários iniciantes como fizemos. A facilidade da interface torna a produção de mapas uma tarefa diária e aproximou as pessoas de abordagens espaciais \[3\].
## Referências
- [1] www.alt-shn.org (somente em português)
- [2] MANO, André. (2009) -- Sistema de Informação Geográfica Aplicado à Paleontologia. Paleolusitana: Revista de Paleontologia e Paleoecologia, Torres Vedras: Alt-Sociedade de História Natural. ISSN 1647-2756, n.º 1, p. 245-250.
- [3] Mano, André. (2010) -- Projecto SIGAP, Trabalho de Projecto apresentado como requisito parcial para a obtenção do grau de Mestre em Ciência e Sistemas de Informação Geográfica. ISEGI -- UNL, Lisboa, 2010

## Autor
![André Mano](./images/portugal_torresaut.png){.align-left height="200px"}

Este artigo foi contribuído em novembro de 2010 por André Mano. Ele é responsável pelo Departamento Geográfico da Associação Leonel Trindade -- Sociedade de História Natural. Sua área de interesse concentra-se em aplicações de geotecnologia nos campos da paleontologia, arqueologia e patrimônio cultural.
