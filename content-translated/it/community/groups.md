---
HasBanner: false
Reviewed: 1 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
title: Gruppi Utenti
type: page

---
{{<content-start >}}
# Gruppi Utenti
I gruppi di utenti locali riuniscono gli utenti QGIS nel proprio paese e nella propria lingua. Organizzano incontri, condividono competenze e contribuiscono a dare forma a QGIS. Questa pagina spiega come funziona un gruppo e come fondarne uno.

{{<rich-box-start layoutClass="has-right rounded" >}}

{{<rich-content-start themeClass="coloring-1" >}}
## Trova un gruppo vicino a te
Cerca i gruppi per nome, paese o continente. Passa dalla vista a schede a una tabella ordinabile.

{{<button class="is-success" link="/community/groups/list/" text="Sfoglia l'elenco" >}}

{{<rich-content-end >}}

{{<rich-right-start >}}

{{<user-groups-stats "groups" "/community/groups/list/" >}}

{{<rich-right-end >}}

{{<rich-box-end >}}

{{<rich-box-start layoutClass="has-right rounded" >}}

{{<rich-content-start themeClass="coloring-1" >}}
## Guarda i gruppi su una mappa
Ogni paese evidenziato ha un gruppo locale. Seleziona un logo per conoscere il gruppo.

{{<button class="is-success" link="/community/groups/map/" text="Apri la mappa" >}}

{{<rich-content-end >}}

{{<rich-right-start >}}

{{<user-groups-stats "countries" "/community/groups/map/" >}}

{{<rich-right-end >}}

{{<rich-box-end >}}
## Obiettivi di un gruppo di utenti
* Organizzazione di incontri per gli utenti
* Coordinamento dello sviluppo, con particolare attenzione agli standard e ai requisiti regionali/nazionali
* Diffusione delle informazioni su QGIS: incontri, articoli su riviste specializzate in GIS, informazioni su QGIS nei social media, forum di discussione sul GIS, ecc.
* Raccolta di casi di studio dell'uso locale di QGIS
* Sponsorizzazione: i gruppi di utenti locali sono incoraggiati a raccogliere quote associative annuali ragionevoli (a seconda del Paese). I fondi raccolti possono essere utilizzati per finanziare lo sviluppo di funzionalità rilevanti, aiutare nella correzione di bug o come donazione al progetto internazionale QGIS.
* Costituzione di gruppi di interesse, ad esempio topografia, urbanistica, client server/web, ecc.
* Inizializzazione / coordinamento di moduli applicativi, ad esempio, topografia, urbanistica, client / server web, ecc.
* Eleggere un rappresentante che agisca come [Membro Votante QGIS]({[< ref "/community/organisation#voting-members" >]})

## Presupposti generali/raccomandazioni
* I gruppi di utenti locali dovrebbero rimanere neutrali rispetto a fornitori e aziende
* istituisce strutture democratiche per il consiglio direttivo locale, votando e prendendo decisioni importanti
* rimanere trasparenti, specialmente se avete a che fare con le quote associative e le spese di gestione
* informare di tanto in tanto il progetto internazionale sulle vostre attività locali

## Organizzazione
A seconda del vostro paese, potrebbe essere costituita un'entità giuridica più piccola, ad esempio un'associazione. A seconda della legislazione locale, una tale entità implica che vi riuniate almeno una volta all'anno (assemblea generale), pubblicate un rapporto annuale e mettete il rapporto finanziario a disposizione dei vostri membri. Spesso implica anche la creazione di statuti.

Statuti del gruppo degli utenti svizzeri QGIS come esempio:
* German (master): [https://www.qgis.ch/assets/pdf/StatutenderQGISAnwendergruppeSchweiz.pdf](https://www.qgis.ch/assets/pdf/StatutenderQGISAnwendergruppeSchweiz.pdf)
* French (traduzione): [https://www.qgis.ch/assets/pdf/StatutsdugroupedutilisateursQGISSuisse.pdf](https://www.qgis.ch/assets/pdf/StatutsdugroupedutilisateursQGISSuisse.pdf)

Moduli di domanda di adesione:
* German: [https://www.qgis.ch/assets/pdf/QGIS%20Usergruppe%20Beitrittserklaerung.pdf](https://www.qgis.ch/assets/pdf/QGIS%20Usergruppe%20Beitrittserklaerung.pdf)
* French: [https://www.qgis.ch/assets/pdf/QGIS%20groupe%20d%20utilisateurs%20Suisse%20declaration%20d%20adhesion.pdf](https://www.qgis.ch/assets/pdf/QGIS%20groupe%20d%20utilisateurs%20Suisse%20declaration%20d%20adhesion.pdf)

È possibile utilizzare questi statuti e i moduli di domanda di adesione come riferimento, adattandoli alla vostra situazione locale.
## Dominio del paese locale qgis.xx
I gruppi di utenti possono registrare i domini locali del proprio paese, per esempio qgis.ch o qgis.uk. Se il dominio è già occupato da un'altra organizzazione, azienda o persona, prova a negoziare per trasferire il ruolo di proprietario al gruppo di utenti QGIS locale. Il progetto internazionale QGIS ha registrato [QGIS come marchio](../organisation/guidelines), e questo dovrebbe aiutarti durante le trattative.
## Sito internet
Il sito web del gruppo locale dovrebbe essere utilizzato per pubblicare qualsiasi materiale relativo alle informazioni e alla gestione del gruppo utenti. Per esempio, le riunioni degli utenti, i casi di studio, materiale condiviso, forum di discussione, ecc. Il materiale pubblico dovrebbe essere reso disponibile senza requisiti di accesso (ad esempio, non richiedere alle persone interessate di essere un membro di un social network come Facebook o Google+). L'utilizzo dei social network è consigliato ma non dovrebbe essere l'unico canale di informazione. I feed RSS dovrebbero essere resi disponibili sul sito Web del gruppo di utenti QGIS.

Buona fortuna con l'organizzazione del vostro gruppo locale degli utenti. Si prega di informare il team di QGIS internazionale registrando l'elenco comunità QGIS e fornendo un rapporto sui vostri progressi. Non esitate a chiedere domande riguardanti la creazione e la manutenzione del gruppo locale degli utenti.
## Pacchetto iniziale
### Hosting di sottodominio QGIS.org
I gruppi di utenti sono invitati a usare il branding ufficiale di QGIS.org e a ospitare il sito web del gruppo su un sottodominio di QGIS.org (per esempio, `sweden.qgis.org`), puoi usare il repository modello disponibile su [https://github.com/qgis/QGIS-User-Group-Website](https://github.com/qgis/QGIS-User-Group-Website). Questa opzione garantisce la coerenza con il design del sito web principale di QGIS. Leggi con attenzione e segui le istruzioni di configurazione presenti nel repository.
### Accesso all'invio di notizie al QGIS News Feed 
I gruppi utenti locali possono richiedere l'accesso al sistema QGIS News Feed, che consente di inviare notizie (come eventi, campagne di crowdfunding, meetup o annunci) che appariranno nella sezione notizie di QGIS una volta approvate dai moderatori. Questo è un ottimo modo per condividere le attività del proprio gruppo con la comunità QGIS globale.
### Modello per il dominio nazionale locale qgis.xx 
Se non vuoi usare l'hosting sul sottodominio di QGIS.org, progetta il tuo sito web con il modello disponibile su [https://github.com/qgis/qgis-template.github.io](https://github.com/qgis/qgis-template.github.io) oppure crea il tuo da zero.

{{<content-end >}}
