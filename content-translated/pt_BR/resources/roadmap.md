---
HasBanner: false
draft: false
sidebar: true
title: Roteiro
type: page

---
{{<content-start >}}
# Roteiro
{{<rich-box-start id="binary-availability" >}}

{{<rich-content-start themeClass="coloring-2" >}}
#### Sobre estas datas e disponibilidade de binários
As datas abaixo são datas de lançamento do **código-fonte**. Os instaladores binários são criados pelos mantenedores da plataforma e normalmente são disponibilizados logo em seguida, geralmente em poucos dias.

Binários disponíveis atualmente: **LTR {{< param "ltrrelease" >}}** e **Mais recente {{< param "release" >}}**. Consulte a [página de download]({{< ref "download" >}}).

{{<rich-content-end >}}

{{<rich-box-end >}}

{{<roadmap >}}

{{<button class="is-primary1 is-rounded" link="https://qgis.org/schedule.ics" text="Inscreva-se no iCalendar do roteiro" >}}

Os lançamentos e o desenvolvimento do QGIS seguem um cronograma baseado em tempo (roteiro).
- Os números pares da versão (2.18, 3.2 etc) são versões de lançamento.
- Os números ímpares da versão (2.99, 3.1 etc) são versões de desenvolvimento.

Um novo lançamento acontecerá a cada quatro meses. Nos primeiros três meses, novos desenvolvimentos estão ocorrendo. No último mês antes de um lançamento, um congelamento de recursos é invocado e o último mês é usado para testes, correção de bugs, tradução e preparações de lançamento. Quando o lançamento acontece, uma ramificação com um número de liberação par é criada e a ramificação mestre avança para a próxima versão ímpar. Após o lançamento, é feito um chamado para empacotamento.

Sempre a cada terceiro lançamento (iniciando na versão 2.8), teremos uma versão de longo tempo de lançamento (LTR) que será mantida até a próxima edição LTR.
## Fase de desenvolvimento
Na fase de desenvolvimento, os desenvolvedores trabalham para adicionar novos recursos para o próximo lançamento. Os primeiros usuários podem usar as compilações noturnas que temos para todas as principais plataformas para ver o progresso do desenvolvimento, fazer testes preliminares e fornecer relatórios de bugs e suas opiniões para ajudar no desenvolvimento.
## Congelamento de atualizações
Na fase de congelamento de recursos, novos recursos não são mais permitidos e o foco de todos muda de aprimorar o QGIS para estabilizá-lo. Isso também transforma efetivamente as compilações noturnas em [pré-lançamentos](#qgis-prereleases).

Os **usuários** devem iniciar testes extensivos desses pré-lançamentos em seu ambiente para verificar se não há problemas que eles não gostariam de ver no próximo lançamento. Todos esses problemas devem ser relatados (consulte [Bugs, Recursos e Problemas]({{< ref "resources/support/bug-reporting" >}})). Tudo o que passar despercebido também acabará no próximo lançamento. Apenas em caso de problemas graves, correções retroativas (backports) para um lançamento mais recente ocorrerão. Portanto, testar os pré-lançamentos e relatar problemas é muito importante.

No congelamento de recursos, os **desenvolvedores** monitoram o rastreador de bugs e começam a trabalhar na correção dos problemas relatados e atualizam o **registro de alterações visual** com os recursos que adicionaram.

Com o início do congelamento de recursos, os arquivos de tradução serão atualizados para que os **tradutores** possam iniciar seu trabalho. Observe que este pode ser um processo incremental, pois, embora os recursos estejam congelados, correções de bugs ainda podem introduzir alterações nas strings de tradução.

Duas semanas antes do lançamento, um congelamento rígido é iniciado, após o qual apenas correções para problemas graves e regressões introduzidas após o congelamento de recursos são permitidas.

O gerente de lançamento anuncia isso em paralisar feição.
## Lançamento
Nas datas de lançamento principal e secundário, a ramificação de lançamento é criada, o lançamento é rotulado e os arquivos compactados são preparados. Lançamentos pontuais são apenas rotulados e arquivos compactados são criados.

Os empacotadores são notificados de que a embalagem pode começar.

Uma vez que alguns pacotes estejam disponíveis, o lançamento pode ser anunciado e o site é atualizado de acordo.
## Calendário de lançamento
O cronograma é alinhado para produzir aproximadamente as mesmas datas para cada ano, considerando nossos lançamentos quadrimestrais, com os LTRs entrando no repositório LTR no final de fevereiro.

A partir da versão 2.12, a fase de desenvolvimento é sempre de 12 semanas e a fase de congelamento é de pelo menos 5 semanas. As semanas restantes são usadas para estender a fase de congelamento dos lançamentos LTR.

Os lançamentos pontuais ocorrerão todos os meses na ramificação de lançamento mais recente, se houver correções retroativas (backports). A partir do lançamento 3.28, os lançamentos pontuais são feitos apenas com novos lançamentos mais recentes.

Nos primeiros quatro meses após o seu lançamento, um novo LTR também é o LR atual. Nesta fase, o novo LTR não substitui o LTR anterior nos repositórios LTR. Isso acontece assim que um novo LR é lançado.

Este cronograma também está disponível como [“iCalendar”](https://qgis.org/schedule.ics).
### Agenda
{{< csv-table file="csv/schedule.csv" />}}
### Legenda do evento
| Abreviação | Descrição |
| --- | --- |
| LTR | Lançamento a longo prazo, começo da nova fase de desenvolvimento |
| LR | Lançamento regular, começar de novo fase de desenvolvimento |
| FF | Congelamento de recursos, o fim da fase de desenvolvimento |
| PR | Lançamento pontual da versão mais recente e ramo LTR |
| EPR | Lançamento de ponto extra |
| <span class="rm-current"> atual </span> | <span class="rm-current"> lançamentos atualmente suportados: {{< param "ltrrelease" >}} e {{< param "release" >}} </span> |
| <span class="rm-next"> próximo </span> | <span class="rm-next"> próximos lançamentos </span> |

## Localização de pré-lançamentos /nightly builds{#qgis-prereleases }
| Plataforma | Localização |
| --- | --- |
| Windows | [OSGeo4W]({{< ref "resources/installation-guide#online-osgeo4w-installer" >}}) |
| Linux | [Debian/Ubuntu]({{< ref "resources/installation-guide#repositories" >}}) |

{{<content-end >}}
