---
HasBanner: false
archived: true
date: 2015-02-01
draft: false
featured: false
section: projeto
sidebar: true
thumbnail: images/europe_lynx1.png
title: Análise de habitat do lince nos Cárpatos do Sul
type: case-study

---
{{<content-start >}}
# Análise de habitat do lince nos Cárpatos do Sul
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>01 de fevereiro de 2015</span>
</p>

Um estudo de caso para promover a compreensão básica da modelagem de habitat de animais selvagens para estudantes com base em dados abertos.
## Introdução
Desafiados com a tarefa de modelagem baseada em SIG pela primeira vez, um grupo de trabalho de estudantes universitários de silvicultura da Universidade de Desenvolvimento Sustentável de Eberswalde (HNEE) conduziu pesquisas bibliográficas sobre a adequação do habitat e o comportamento do lince-euroasiático (*Lynx lynx*). No módulo 'SIG Aplicado no Gerenciamento de Recursos Naturais', sob a orientação do Prof. Mund, os alunos descobriram rapidamente a complexidade do assunto, especialmente no que diz respeito à adaptabilidade das espécies a ambientes em mudança. Com pouca pesquisa publicada em inglês sobre o habitat do lince no lado romeno, continuamos o projeto com base apenas em conjuntos de dados disponíveis gratuitamente e software de código aberto, com o objetivo de estabelecer conhecimento conceitual de modelagem de habitat, fortalecer habilidades em ferramentas do QGIS amplamente aplicadas e criar um **modelo especialista básico** no processo.
## Metodologia
Todos os dados coletados foram processados no QGIS 2.6 e 2.8, projetados em ETRS89 / ETRS-LAEA e armazenados de acordo com as diretivas do INSPIRE para atender aos padrões da UE. E no geral foi definido um **índice discreto de pesos** que foi aplicado a todos os dados de entrada.

<figure>
<img src="../images/europe_lynx1.png" alt="europe_lynx1.png" />
<figcaption>Figure 1: Workflow - Lynx habitat expert model</figcaption>
</figure>

**Descrição do fluxo de trabalho**
- *Nota: as classes de cobertura do solo foram agrupadas pela possível ocorrência de lince e atividade humana. Embora tecnicamente de origem mais antiga, informações relacionadas aos valores de cobertura florestal foram integradas para indicar a melhoria do habitat e como um exemplo geral para a junção de conjuntos de dados espaciais*
- Modelo de Adequação de Habitat \[Passo X\]: \[δ\] Um Índice de Adequação de Elevação foi derivado do AsterDEM 2.0 \[VI\] e, junto com um Índice de Densidade Populacional \[V\] foi integrado ao modelo final de adequação de habitat (Figura 3) usando a calculadora de #Raster

*Nota: as classes de cobertura do solo foram agrupadas pela possível ocorrência de lince e atividades humanas. Embora tecnicamente de origem antiga, a informação relacionada aos valores de cobertura florestal foram integradas na ordem de indicar a melhoria do habitat e formar um exemplo de junção de um conjunto de dados espaciais*
- *Nota: Definir a floresta (\>= 75% de cobertura) como a mais adequada e usar os dados de elevação para reduzir os valores do índice acima da linha de árvores assumida está conceitualmente relacionado ao habitat do veado como a principal presa*

```
    Cover Suitability Model * Population Density Index * Elevation Suitability Index
```
*Nota: Definir a floresta (\>= 75% de cobertura) como a mais adequada e usar os dados de elevação para reduzir os valores de índice acima da linha de árvores presumida está conceitualmente relacionado ao habitat do veado como a principal presa*
- Modelo de Acessibilidade Potencial de Caçadores \[Passo XI\]: Aplicando a ferramenta de #Análise de terreno \[ε\], uma camada de declividade foi extraída dos dados do MDE e combinada \[η\] com uma camada de distância de estradas, que foi produzida processando dados de estradas do OSM rasterizados na função de #Proximidade e com valores de índice atribuídos usando #Reclassificar valores de grade

```
                          Slopelayer
    Road distance * ( 1 + ----------- )
                             100
```
- Modelo de Valor de Conservação \[Passo XII\]: É o resultado da função da #Calculadora raster: (Figura 4)

```
    (Habitat Suitability Model * Hunter Accessibility Model)
    --------------------------------------------------------
                           2
```
*Nota: O Modelo de Acessibilidade Hunter deve indicar a diminuição da probabilidade dos hunters acessarem a área pela maior distância das estradas e aumento da declividade*

<figure>
<img src="../images/europe_lynx2.png" alt="europe_lynx2.png" />
<figcaption>Figuras 2, 3 e 4</figcaption>
</figure>

## Conclusão
Com o resultado final (Figura 3), a primeira análise plausível do habitat potencial parece ser bem sucedida. Ainda mais importante, a modelagem básica em si se mostrou menos difícil do que inicialmente esperado. Nossa escolha de adicionar um submodelo de acessibilidade hunter nos permitiu implementar outra dimensão em termos da avaliação de riscos do habitat, na qual pode ser simplesmente aninhada no cenário existente e usada para determinar necessidades de proteção de aspectos, por exemplo, no desenvolvimento da infraestrutura. No entanto, algumas informações cruciais sobre o habitat, tais como estrutura da floresta (nossa mais alta adequação ao habitat), não podem ser derivadas de um conjunto de dados disponíveis e nem na combinação de comportamentos de espécies complexas, em que o resultado deve ser entendido como básico ou incompleto. Fatores adicionais não implementados nesse estágio são de mortalidade nas rodovias, sobre a rugosidade do terreno e ocorrência de detalhadas presas.

Além de ser código aberto, livre de caracteres disponíveis, o QGIS têm sido objeto de grande desenvolvimento nos últimos anos. Nós fizemos uma experiência positiva com a integração da caixa de ferramentas, permitindo o uso de variadas ferramentas do GRASS e SAGA GIS, mesmo para usuários inexperientes. Nenhum problema de compatibilidade ocorreu, apesar de frequentes alterações entre diferentes versões e ausência geral de restrições administrativas, no que pode ser uma grande vantagem quando trabalhando intuitivamente com conjuntos de dados. Nós estamos ansiosos para ver melhorias adicionais, especialmente na construção de um modelo integrado.
## Referências
- Kaczensky, P., Chapron, G.,von Avrx, M., Huber, D., Andrén, H. & Linnell, J. (December 2012): Status, management and distribution of large carnivores in Europe. Document European Commission.
- Schadt, S., Revilla, E., Wiegand, T., Knauer, F., Kaczensky, P., Breitenmoser, U., Bufka, L., Cerveny, J., Koubek, P., Huber, T., Stanisa, C. & Trepl, L. (2002): Assessing the suitability of central European landscapes for the reintroduction of Eurasian lynx. Article Journal of Applied Ecology.
- Salvatori, V. (2004): Conservation areas for large carnivores in the Carpathian Mountains. PhD Thesis.
- Podgórski, T., Schmidt, K., Kowalczyk, R. & Gulczyñska, A. (2008): Seleção de micro-habitat pelo lince eurasiático e suas implicações para a conservação de espécies. Acta Theriologica 53: 97--110.
- Boutros, D. (March 2002): Characterization and assessment of suitability of Eurasian lynx (Lynx lynx) den sites. KORA Report No. 12e, Diploma thesis.

### Autores
Angela Dichte, Luca Ehrminger, Silvana Garcia Travesi Reyes, Tobias Hoppe e David Winger são estudantes do 4º semestre do Programa de Estudos de Gestão de Florestas e Ecosistemas Internacionais; respectivamente, Anne Gnilke é silvicultor alemão e Henri Hiltunen é estudante de intercâmbio da Universidade de Mikkeli de Ciências Aplicadas, Finlândia. O prof. Mund está dando palestras de SIG e Sensoriamento Remoto na HNE Eberswalde desde 2010 e fornece guias e suporte técnico ao projeto.

Por favor, entre em contato com Luca.Ehrminger(at)hnee.de, David.Winger(at)hnee.de, ou Prof.Dr.Jan-Peter Mund: Jan-Peter.Mund(at)hnee.de para mais informações.

{{<content-end >}}
