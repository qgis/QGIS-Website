---
HasBanner: false
draft: false
releaseDate: '2026-11-20'
section: έργο
sidebar: true
title: Changelog για QGIS 4.4
type: visual-changelog

---
{{<content-start >}}
# Changelog για QGIS 4.4{#changelog44 }
<img src="images/projects/7a3290539a5412956dd2a6f0a0775190abf5fabe.png" class="img-responsive img-rounded center-block" />

Ημερομηνία κυκλοφορίας: 2026-11-20

Το [QGIS](https://qgis.org) (<https://qgis.org>) είναι το πιο δημοφιλές (ανοιχτού κώδικα) επιτραπέζιο Σύστημα Γεωγραφικών Πληροφοριών (GIS) στον κόσμο. Χρησιμοποιείται από ανθρώπους σε όλο τον κόσμο για προβολή, επεξεργασία, ανάλυση και κοινή χρήση χωρικών δεδομένων. Μπορεί να παραγάγει προϊόντα χαρτογραφίας επαγγελματικού επιπέδου και υποστηρίζει εκατοντάδες μορφές χωρικών δεδομένων. Το QGIS είναι μέλος έργου του OSGEO, του Open Source Geospatial Foundation που δημοκρατικοποιεί την πρόσβαση σε χωρικές πλατφόρμες (<https://osgeo.org>).

Είμαστε στην ευχάριστη θέση να ανακοινώσουμε τη νέα μεγάλη έκδοση του QGIS 4.4, που βασίζεται στο σταθερό θεμέλιο της ενημέρωσης Major Version 4.0, η οποία μετέφερε τον πυρήνα του QGIS στο σύγχρονο framework Qt6. Αυτή η έκδοση είναι υποψήφια Long Term Release (LTR) - η τελική έκδοση LTR θα πραγματοποιηθεί μετά από 4 γύρους διορθώσεων σφαλμάτων για σταθεροποίηση της έκδοσης και ετοιμασία για ακόμη ένα έτος σταθερής υποστήριξης από την κοινότητα του QGIS.

Για μια γρήγορη περιήγηση σε όλες τις νέες λειτουργίες που εισήχθησαν σε αυτή την έκδοση, μπορείτε να δείτε το [βίντεο highlight στο YouTube](https://www.youtube.com/watch?v=_bGc5CPNpNs).

<div class="tile video mb-3">
  <div class="youtube" data-video-id="_bGc5CPNpNs" style="background-image: url(&quot;https://img.youtube.com/vi/_bGc5CPNpNs/maxresdefault.jpg&quot;);">
    <iframe width="100%" height="100%" src="https://www.youtube.com/embed/_bGc5CPNpNs?autoplay=1" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen="true"></iframe>
  </div>
</div>

Το QGIS είναι μια προσπάθεια της κοινότητας και θα θέλαμε να απευθύνουμε ένα μεγάλο ευχαριστώ στους προγραμματιστές, τους τεκμηριωτές, τους ελεγκτές και τους πολλούς ανθρώπους εκεί έξω που αφιερώνουν εθελοντικά τον χρόνο και την προσπάθειά τους (ή χρηματοδοτούν άλλους να το κάνουν) για να γίνουν δυνατές αυτές οι εκδόσεις. Από την κοινότητα του QGIS, ελπίζουμε να απολαύσετε αυτή την έκδοση!

Αν επιθυμείτε να δωρίσετε χρόνο, χρήματα ή με άλλον τρόπο να συνεισφέρετε για να κάνετε το QGIS πιο υπέροχο, παρακαλούμε περάστε από το [QGIS.ORG](https://qgis.org/) και δώστε ένα χέρι!

Το QGIS υποστηρίζεται από δωρητές και sustaining members. Μια τρέχουσα λίστα δωρητών που έχουν κάνει οικονομικές συνεισφορές, μεγάλες ή μικρές, στο έργο μπορεί να προβληθεί στη [λίστα δωρητών](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Αν θέλετε να γίνετε επίσημο sustaining member του έργου, παρακαλούμε επισκεφθείτε τη [σελίδα sustaining member](https://qgis.org/en/site/about/sustaining_members.html) για περισσότερες λεπτομέρειες. Η χορηγία του QGIS μας βοηθά να χρηματοδοτούμε τις τακτικές συναντήσεις προγραμματιστών, να συντηρούμε την υποδομή του έργου και να χρηματοδοτούμε προσπάθειες διόρθωσης σφαλμάτων. Μια πλήρης λίστα των τρεχόντων χορηγών παρέχεται παρακάτω - ένα πολύ μεγάλο ευχαριστώ σε όλους τους χορηγούς μας!

{{<fund type="active" level="flagship" >}}

[Κάντε κλικ εδώ για να δείτε όλα τα sustaining members μας]({{< ref "/funding/membership/members.md" >}})

Το QGIS είναι ελεύθερο λογισμικό και δεν έχετε καμία υποχρέωση να πληρώσετε οτιδήποτε για να το χρησιμοποιήσετε - στην πραγματικότητα, θέλουμε να ενθαρρύνουμε ανθρώπους παντού να το χρησιμοποιούν ανεξάρτητα από την οικονομική ή κοινωνική τους κατάσταση - πιστεύουμε ότι η ενδυνάμωση των ανθρώπων με εργαλεία λήψης χωρικών αποφάσεων θα έχει ως αποτέλεσμα μια καλύτερη κοινωνία για όλη την ανθρωπότητα.

{{<changelog-filter >}}

{{<changelog-category-start id="category-documentation" >}}
## Τεκμηρίωση
{{<rich-box-start layoutClass="rounded" id="documentation-1" githubLink="https://github.com/qgis/QGIS/pull/67791" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Προσθήκη κουμπιού Help στον πίνακα χαρακτηριστικών
Ο πίνακας χαρακτηριστικών διαθέτει πλέον κουμπί context help!<br /><img src="https://github.com/user-attachments/assets/bb85b8c7-c68c-45b1-b88e-a4dd5d198c50" width="649" height="51" alt="Image" />

Αυτή η λειτουργία χρηματοδοτήθηκε από [Nelen & Schuurmans](https://www.nelen-schuurmans.nl)

Αυτή η λειτουργία αναπτύχθηκε από [Ben](https://github.com/benvanbasten-ns)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-user-interface" >}}
## Διεπαφή Χρήστη
{{<rich-box-start layoutClass="rounded" id="user-interface-1" githubLink="https://github.com/qgis/QGIS/pull/67745" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Αποσύνδεση ορατότητας αρχικής σελίδας κατά την εκκίνηση από τον χειρισμό του project κατά την εκκίνηση
Η ορατότητα της αρχικής σελίδας κατά την εκκίνηση της εφαρμογής είναι πλέον ανεξάρτητη από το template και τις ενέργειες επαναφόρτωσης του τελευταίου project κατά την εκκίνηση.<br /><img src="https://github.com/user-attachments/assets/d54b052c-ac49-4616-88fd-6e695489628e" width="1048" height="1012" alt="image" /><br />Μπορείτε να βρείτε επιλογές διαχείρισης σε αυτό στο παράθυρο διαλόγου ρυθμίσεων.<br /><img src="https://github.com/user-attachments/assets/7cf56256-688c-4777-b18b-cc069328a4bb" width="1876" height="1470" alt="image" />

Αυτή η δυνατότητα αναπτύχθηκε από [Mathieu Pellerin](https://github.com/nirvn)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-symbology" >}}
## Σύμβολα
{{<rich-box-start layoutClass="rounded" id="symbology-1" githubLink="https://github.com/qgis/QGIS/pull/67477" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Επιλογή "Αδιαφανές γέμισμα" στο μενού χρώματος
Πριν από αυτή την αλλαγή, η επιλογή "transparent fill" ήταν πάντα ενεργή, ακόμη και αν το χρώμα γεμίσματος ήταν ήδη διαφανές. Με αυτό το PR, αν το χρώμα είναι 100% διαφανές, μια νέα επιλογή τίθεται στη θέση της άλλης: "opaque fill". Αυτό επιτρέπει γρήγορη ενεργοποίηση/απενεργοποίηση, κάτι πιο διαισθητικό.<br /><img src="https://github.com/user-attachments/assets/67a25f27-b1f2-4333-bf90-b56b1dcea659" width="437" height="305" alt="image" /><br /><img src="https://github.com/user-attachments/assets/83fbea68-bbe1-42b4-8894-d036e9a33a09" width="437" height="305" alt="image" />

Αυτή η δυνατότητα αναπτύχθηκε από [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="symbology-2" githubLink="https://github.com/qgis/QGIS/pull/67099" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Προσθήκη πλαισίων ελέγχου για γρήγορη ενεργοποίηση ή απενεργοποίηση στρώματος συμβόλου
Προσθέτει πλαίσιο ελέγχου δίπλα στο στρώμα συμβόλου για γρήγορη ενεργοποίηση ή απενεργοποίηση, αντί για κύλιση προς τα κάτω για απενεργοποίηση.

<img src="images/entries/838842d893a18c4bbdd5a5720e613c013a3800e1.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από [ομάδα χρηστών QGIS της Ελβετίας](https://www.qgis.ch/fr/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από την [Celia Buira](https://github.com/CeliaBuira)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-annotations" >}}
## Σχόλια
{{<rich-box-start layoutClass="rounded" id="annotations-1" githubLink="https://github.com/qgis/QGIS/pull/67101" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Περιστροφή annotation (μέρος 3): εργαλεία χάρτη με επίγνωση περιστροφής
Κάνει τα annotation map tools να έχουν επίγνωση της περιστροφής του στοιχείου, ολοκληρώνοντας το work split<br />από το \#66610 (μετά τα \#67035 και \#67036).<br />`QgsMapToolSelectAnnotation` σχεδιάζει τη ζώνη επιλογής και τις λαβές ποντικιού της<br />μαζί με το στοιχείο περιστραμμένο, και `QgsMapToolModifyAnnotation` τοποθετεί τις<br />λαβές κορυφών στις περιστραμμένες γωνίες και υποστηρίζει αλλαγή μεγέθους περιστραμμένου στοιχείου με<br />σύρσιμο μίας από αυτές. Το σύρσιμο διατηρεί την αντίθετη γωνία σταθερή στην οθόνη και<br />ανακατασκευάζει τα νέα (axis aligned) όρια του στοιχείου από τη μη περιστραμμένη διαγώνιο.<br />Για εφαρμογή τέτοιας αλλαγής μεγέθους προστίθεται νέα `QgsAnnotationItemEditOperationSetItemBounds`<br />edit operation, καθώς η υπάρχουσα `MoveNode` operation μπορεί να ορίσει μόνο μια<br />γωνία των μη περιστραμμένων ορίων, που δεν είναι αυτό που παράγει μια περιστραμμένη αλλαγή μεγέθους.<br />Προστίθενται δοκιμές για μετακίνηση στοιχείου σε περιστραμμένο καμβά, περιστροφή στοιχείου και<br />αλλαγή μεγέθους περιστραμμένου στοιχείου.<br />

<img src="images/entries/f32b672f11cfcedd9397c1ebf0e4a8068055277f.png" class="img-responsive img-rounded" />

Αυτή η δυνατότητα αναπτύχθηκε από [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="annotations-2" githubLink="https://github.com/qgis/QGIS/pull/66713" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Υποστήριξη ευθυγράμμισης κειμένου για τύπους annotation item κειμένου σε γραμμή
Επιτρέπει τοποθέτηση κειμένου στο τέλος ή στο κέντρο της γραμμής για τον τύπο annotation item "text along line".

Αυτή η λειτουργία χρηματοδοτήθηκε από τη North Road, χάρη στο SLYR

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-labelling" >}}
## Ετικετοποίηση
{{<rich-box-start layoutClass="rounded" id="labelling-1" githubLink="https://github.com/qgis/QGIS/pull/67437" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Απόδοση ετικετών για επιλεγμένα χαρακτηριστικά σε ορατή κατάσταση
Κατά την απόδοση ετικετών σε επιλεγμένη κατάσταση, τις αποδίδουμε με buffer στο χρώμα επιλογής του επιπέδου. Αυτό καθιστά αμέσως σαφές πότε μια ετικέτα ανήκει σε επιλεγμένο χαρακτηριστικό.<br />Είναι ιδιαίτερα χρήσιμο όταν ένα επίπεδο είναι ρυθμισμένο να εμφανίζει μόνο ετικέτες, με τον null symbol renderer.

<img src="images/entries/bb5336507508e5e07f88a246c1f33682a7b02a34.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από LINZ

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="labelling-2" githubLink="https://github.com/qgis/QGIS/pull/66815" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Υποστήριξη περιστροφής για οριζόντιες ετικέτες γραμμής
Επιτρέπει τον ορισμό γωνίας περιστροφής για ετικέτες όταν είναι ενεργή η λειτουργία τοποθέτησης "horizontal" γραμμής.

Αυτή η λειτουργία χρηματοδοτήθηκε από τη North Road, χάρη στο SLYR

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-rendering" >}}
## Απόδοση
{{<rich-box-start layoutClass="rounded" id="rendering-1" githubLink="https://github.com/qgis/QGIS/pull/67112" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Βελτιώσεις ελεγκτή υψομέτρου
Αυτό καθιστά το widget φίλτρου υψομέτρου χρήσιμο χωρίς άνοιγμα των ιδιοτήτων του project:<br />το εύρος υψομέτρου μπορεί να οριστεί απευθείας στο widget, συμπληρώνεται από τα επίπεδα όταν<br />το project δεν ορίζει ένα, και οι τιμές που εμφανίζει είναι στρογγυλοί αριθμοί.<br /><img src="https://github.com/user-attachments/assets/f0bddbe5-8574-45b1-a803-b0df8d989e1f" width="926" height="665" alt="image" /><br />**Μενού ρυθμίσεων**<br /><img src="https://github.com/user-attachments/assets/8a75ee0a-6a30-4060-87c7-b14f78a10727" width="695" height="112" alt="image" /><br />Το μενού ρυθμίσεων του ελεγκτή υψομέτρου είναι πλέον ένα ενιαίο panel, παρόμοιο με το<br />ελεγκτή χρονοδιαγράμματος:
- **Όρια**: όπως και για τον temporal controller, ένα κουμπί επιτρέπει τον ορισμό ορίων από όλα τα επίπεδα του project ή από το τρέχον επίπεδο.
- **Εύρος**: η τιμή εμφανίζεται πλέον ακόμη και αν δεν είναι κλειδωμένη· χρησιμοποιείται κουμπί κλειδώματος (ή πάτημα enter)
- **Αντιστροφή κατεύθυνσης**.

Η εγγραφή *Disable Elevation Filter* παραμένει.<br />**Στρογγυλές τιμές**
- Τα όρια που υπολογίζονται από τα επίπεδα στρογγυλοποιούνται: `1234.5 - 3456.7` γίνεται `1200 - 3500`.
- Το slider κολλάει σε στρογγυλές τιμές κατά το σύρσιμο, ώστε ένα slider 0 - 1000 κινείται σε βήματα των 10.
- Το slider κολλάει επίσης στα υψόμετρα που είναι σημαντικά για τα επίπεδα του χάρτη όταν ένα από αυτά είναι πιο κοντά από την στρογγυλή τιμή, ώστε η λαβή να μπορεί να τοποθετηθεί ακριβώς στην επιφάνεια ενός επιπέδου.

**Αρχικές τιμές**<br />Όταν το project δεν έχει δικό του εύρος υψομέτρου, ο ελεγκτής ξεκινά με το εύρος<br />που υπολογίζεται από τα επίπεδα του καμβά, αντί για την αυθαίρετη προεπιλογή 0 - 100.<br />Το εύρος υψομέτρου ενός raster layer υπολογίζεται πλέον από τα στατιστικά της ζώνης της<br />επιφάνειας υψομέτρου της, ώστε τα raster layers συνεισφέρουν ένα πραγματικό εύρος αντί για τίποτα.<br />**Διορθώσεις**
- Κάποια περίεργα τιμές στο slider όταν τα όρια ορίζονται μετά το κλείδωμα ενός εύρους.
- Τα επίπεδα του καμβά χωρίς ιδιότητες υψομέτρου αγνοούνται· αυτό αφαιρεί προειδοποιήσεις από τη γραμμή μηνυμάτων

**API**
- `QgsMathUtils::roundingInterval()` επιστρέφει ένα στρογγυλό διάστημα που χωρίζει ένα εύρος τιμών σε δοσμένο αριθμό τμημάτων
- `QgsMathUtils::roundedRange()` επεκτείνει ένα εύρος σε στρογγυλές τιμές.
- `QgsElevationUtils::calculateZRangeForLayers()` υπολογίζει το εύρος υψομέτρου μιας λίστας επιπέδων
- `QgsElevationControllerWidget::setMapCanvas()` δίνει στο widget τον καμβά στον οποίο ανήκει. Παρέχει το επίπεδο για την εγγραφή "Current Layer", και τα επίπεδά του δίνουν τα αρχικά όρια όταν το project δεν ορίζει εύρος υψομέτρου.
- `QgsElevationControllerSettingsAction` είναι πλέον SIP_SKIP (αν και ήταν μέσα στο @cond PRIVATE)

Αυτή η δυνατότητα αναπτύχθηκε από [Denis Rouzaud](https://github.com/3nids)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="rendering-2" githubLink="https://github.com/qgis/QGIS/pull/67486" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Renderer διανυσματικού πεδίου για raster layers
Τώρα που ο κώδικας απόδοσης διανυσματικών πλεγμάτων έχει αποσυνδεθεί από τα mesh layers, μπορούμε επιτέλους να εισαγάγουμε `QgsRasterVectorFieldRenderer`, ένα raster renderer που μπορεί να σχεδιάσει βέλη, streamlines, traces και wind barbs όπως ακριβώς το counterpart του mesh layer!<br />Υπάρχουν δύο κύριοι τρόποι δημιουργίας διανυσμάτων από raster δεδομένα:<br />**1. Χρήση δύο διακριτών ζωνών για τα συστατικά X και Y των διανυσμάτων**<br /><img src="https://github.com/user-attachments/assets/88cc24cf-3791-4515-9fa0-ea343c9b1a05" height="200" alt="image" /><br />**2. Χρήση μίας ζώνης με ακέραια κωδικοποιημένες καρδιακές κατευθύνσεις**<br />(δείτε https://github.com/qgis/QGIS/issues/67108#issuecomment-5340069908)<br />Τιμές που δεν ταιριάζουν με το σχήμα κωδικοποίησης αγνοούνται.<br /><img src="https://github.com/user-attachments/assets/5706df59-1070-49d2-9483-b7db53935a95" height="200" alt="image" /><br />Μόλις επιλεγούν ένας τρόπος και οι απαραίτητες ζώνες, το υπόλοιπο UI κοινοποιείται μεταξύ του Raster και του Mesh renderer.<br />**Παρουσίαση:**<br />**Βέλη**<br /><img src="https://github.com/user-attachments/assets/26f9a85d-d7b4-4f1d-9a65-b4fedd230636" height="200" alt="image" /><br />**Wind Barbs**<br /><img src="https://github.com/user-attachments/assets/881b7a94-cd8d-40fc-b8b5-f3f26ae0d99e" height="200" alt="image" /><br />**Ίχνη**<br /><img src="https://github.com/user-attachments/assets/13145387-2d88-4961-9b66-cc962843cb98" height="200" alt="image" />

Αυτή η λειτουργία χρηματοδοτήθηκε από [Hans van der Kwast και μια καμπάνια crowdfunding](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Αυτή η λειτουργία αναπτύχθηκε από τον [Stefanos Natsis](https://github.com/uclaros)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-3d-features" >}}
## Δυνατότητες 3D
{{<rich-box-start layoutClass="rounded" id="3d-features-1" githubLink="https://github.com/qgis/QGIS/pull/66583" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Προσθήκη τύπου υλικού single color, unlit
Αυτό το υλικό δεν αλληλεπιδρά με τα φώτα στη σκηνή, με αποτέλεσμα επίπεδη απόδοση ενιαίου χρώματος

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-2" githubLink="https://github.com/qgis/QGIS/pull/67135" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Προσθήκη υποστήριξης για picture annotation items σε χάρτες 3d
Έχουμε επεκτείνει την υπάρχουσα υποστήριξη εμφάνισης marker και text annotations ως 3D billboards. Τώρα μπορείτε να εμφανίζετε picture annotation items και ως 3d billboards.<br />Υπάρχει επιλογή να εμφανίζονται είτε ως view independent, fixed size billboards (όπως markers και text), είτε με perspective correct sizes (π.χ. όπως οποιοδήποτε άλλο 3d item στο οποίο μπορείτε να κάνετε zoom in ή out).<br />Τα μεγέθη των 3d billboards ορίζονται manually, επιτρέποντας να οριστεί ένα μέγεθος που έχει νόημα στον 3d χάρτη (αντί να ακολουθεί αυστηρά το 2d μέγεθος)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-3" githubLink="https://github.com/qgis/QGIS/pull/66981" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### 3d symbology widgets: απλοποίηση κύριου πανελ και εισαγωγή advanced πανελ
Υλοποιεί τις ιδέες που συζητήθηκαν σε [PR 66112](https://github.com/qgis/QGIS/pull/66112):<br />Τα παλιά 3d symbology widgets είχαν πολύ πληροφορίες και παραμέτρους. Μειώσαμε τον αριθμό των εμφανιζόμενων επιλογών και τις μεταφέραμε στην advanced καρτέλα. Αυτό επιτυγχάνεται με 3 κύριες αλλαγές:
- οι παράμετροι 3d symbology διαθέτουν πλέον advanced κουμπί και μενού για μετάβαση σε advanced ρυθμίσεις
- παράμετροι υλικού: εμφανίζονται λιγότερες παράμετροι προεπιλεγμένα με νέο "compact" στυλ και όλες οι παράμετροι εμφανίζονται μόνο στην advanced καρτέλα. Αυτό γίνεται για γραμμές, σημεία και πολύγωνα.

**Widget σημείων**<br /><img src="https://github.com/user-attachments/assets/14f32b39-8b3a-4c89-b127-503d35e9af92" height="200" alt="points" /><br />**Widget γραμμών**<br /><img src="https://github.com/user-attachments/assets/56703ca4-e776-4af2-bab5-ad6a9d19e5c3" height="200" alt="line" /><br />**Widget πολυγώνων**<br /><img src="https://github.com/user-attachments/assets/8bc76d99-074c-4d08-a843-a18bff5ab2ff" height="200" alt="polygon" /><br />**advanced panel υλικών**<br /><img src="https://github.com/user-attachments/assets/5725c506-d63e-4398-86ab-164bf3244905" height="200" alt="polygon-advanced" /><br />**Υλικά**<br />**Gooch**<br /><img src="https://github.com/user-attachments/assets/9a9581f6-343f-487f-9800-75dce65fae4f" height="200" alt="gooch" /><br />**Metal**<br /><img src="https://github.com/user-attachments/assets/dde662b5-2bae-4c02-b9fa-7cd0e0ca38be" height="200" alt="metal" /><br />**Υφή Metal**<br /><img src="https://github.com/user-attachments/assets/b93bd4ce-b593-419c-9f0d-d60deb67bd9d" height="200" alt="metal texture" /><br />**Phong**<br /><img src="https://github.com/user-attachments/assets/3af9cb27-a06f-493e-9a73-03ff988581ee" height="200" alt="phong" /><br />**Υφή Phong**<br /><img src="https://github.com/user-attachments/assets/3823281b-a926-4cf8-8246-e7c303db1ef2" height="200" alt="phong textured" /><br />**Ενιαίο χρώμα**<br /><img src="https://github.com/user-attachments/assets/4bee6f0f-b67d-42c2-a2ef-3cd79e0c8761" height="200" alt="single color" />

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jean Felder](https://github.com/ptitjano)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="3d-features-4" githubLink="https://github.com/qgis/QGIS/pull/66112" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Προσθήκη υποστήριξης δημιουργίας 3D symbology από 2D symbology
Προσθέτει μια νέα εγγραφή "From 2D Symbology" στο combo box 3D symbology. Αυτό επιτρέπει τη δημιουργία νέας 3D symbology από την 2D. Αν υπάρχει ήδη 3d symbology, αντικαθίσταται από αυτή τη νέα 3d symbology. Μπορεί να είναι χρήσιμο για γρήγορη αναπαραγωγή 2D rules/categories ή για όμοια χρώματα μεταξύ των 2D και 3D αναπαραστάσεων.<br />Αν το τρέχον 2D symbology style δεν έχει 3D equivalent, η εγγραφή είναι απενεργοποιημένη.<br />Για παράδειγμα, αν η 2D symbology είναι "Categorized", δημιουργεί 3D "Categorized" symbology, αντιγράφει κάθε κατηγορία και προσπαθεί να δημιουργήσει 3d symbols με βάση το 3D.

Επειδή δεν υπάρχει τέλειο ταίριασμα μεταξύ των ιδιοτήτων των 2D symbols και των ιδιοτήτων των 3D symbol, μπορούν να αντιγραφούν μόνο απλές ιδιότητες:<br />\| 2D Ιδιότητα \| 3D Ισοδύναμο \|<br />\|-------------------\|-------------------------------------------------------------\|<br />\| Χρώμα γεμίσματος \| QgsMaterialSettings::setColorsFromBase(fillColor) \|<br />\| Αδιαφάνεια \| Αδιαφάνεια \|<br />\| Μέγεθος σημείου \| Ακτίνα σφαίρας \|<br />\| Μέγεθος τετραγώνου \| Μέγεθος κύβου \|<br />\| Μέγεθος τριγώνου \| Μήκος κώνου / topRadius / BottomRadius \|<br />\| Στυλ βασισμένα σε κανόνες \| Κάθε 2D rule γίνεται 3D rule με τις αντιστοιχισμένες ιδιότητες \|<br />\| κατηγοριοποιημένα στυλ \| Κάθε 2D category γίνεται 3D category με τις αντιστοιχισμένες ιδιότητες \|<br />**Categorized**<br /><img src="https://github.com/user-attachments/assets/b9e92da6-e61b-4ac3-ae42-1eac897b27f5" height="200" alt="image" /><br />**Rule-based**<br /><img src="https://github.com/user-attachments/assets/ec827505-db52-401d-8b17-ba71d78413b5" height="200" alt="image" /><br />**Ενιαίο σύμβολο**<br /><img src="https://github.com/user-attachments/assets/8ee6fe47-3ed1-4932-a316-c19b744fe3a4" height="200" alt="image" />

Αυτή η λειτουργία χρηματοδοτήθηκε από την Stadt Frankfurt am Main

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jean Felder](https://github.com/ptitjano)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-print-layouts" >}}
## Διατάξεις Εκτύπωσης
{{<rich-box-start layoutClass="rounded" id="print-layouts-1" githubLink="https://github.com/qgis/QGIS/pull/67392" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Προσθήκη ελέγχου θέσης μονάδας scale bar στη διάταξη
Αντί να αναγκάζονται οι μονάδες να τοποθετούνται πάντα μετά την τελευταία ετικέτα απόστασης, οι χρήστες έχουν πλέον τη δυνατότητα να επιλέξουν ακριβώς πού θέλουν να τοποθετηθούν.

Οι επιλογές είναι:
- Κατακόρυφα στο κέντρο της μπάρας, πριν αρχίσει η μπάρα
- Κατακόρυφα στο κέντρο της μπάρας, μετά το τέλος της μπάρας
- Κείμενο στο κέντρο της αριστερής άκρης της μπάρας, πάνω από τη μπάρα
- Οριζόντια στο κέντρο της μπάρας, πάνω από τη μπάρα
- Κείμενο στο κέντρο της δεξιάς άκρης της μπάρας, πάνω από τη μπάρα
- Κείμενο στο κέντρο της αριστερής άκρης της μπάρας, κάτω από τη μπάρα
- Οριζόντια στο κέντρο της μπάρας, κάτω από τη μπάρα
- Κείμενο στο κέντρο της δεξιάς άκρης της μπάρας, κάτω από τη μπάρα
- Τοποθετημένη πριν την πρώτη ετικέτα απόστασης
- Τοποθετημένη μετά την τελευταία ετικέτα απόστασης
- Τοποθετημένη πάνω από τη μπάρα, μετά την πρώτη διαίρεση της μπάρας
- Τοποθετημένη πριν από κάθε ετικέτα απόστασης (ως μέρος του κειμένου της ετικέτας απόστασης)
- Τοποθετημένη μετά από κάθε ετικέτα απόστασης (ως μέρος του κειμένου της ετικέτας απόστασης)

Μπορούν να επιλεγούν πολλές επιλογές, επιτρέποντας πλήρως ευέλικτη τοποθέτηση της ετικέτας μονάδας.

<img src="images/entries/6550fd668b4b0e152e475a754923f9e3f14d3a95.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από The QGIS Swiss User Group

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-expressions" >}}
## Εκφράσεις
{{<rich-box-start layoutClass="rounded" id="expressions-1" githubLink="https://github.com/qgis/QGIS/pull/66772" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Προσθήκη ορίσματος version για τη συνάρτηση uuid expression
Προεπιλεγμένα δημιουργούνται uuids έκδοσης 4. Αυτό το νέο όρισμα 'version' επιτρέπει τον ορισμό διαφορετικής έκδοσης uuid προς δημιουργία. Υποστηριζόμενες τιμές είναι 4 (τρέχουσα προεπιλογή) και 7.

<img src="images/entries/9b70f25047c670d893e11706c039858845adcfce.png" class="img-responsive img-rounded" />

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="expressions-2" githubLink="https://github.com/qgis/QGIS/pull/66714" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Προσθήκη προαιρετικών γωνιών deflection στη συνάρτηση extend expression
Όταν ορίζονται, αυτές αποκλίνουν τις αρχικές ή τελικές επεκτάσεις κατά τη δοσμένη γωνία σε μοίρες δεξιόστροφα.

<img src="images/entries/d23f87740e4c95b474779dac087339923c98e7fe.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από τη North Road, χάρη στο SLYR

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-digitising" >}}
## Ψηφιοποίηση
{{<rich-box-start layoutClass="rounded" id="digitising-1" githubLink="https://github.com/qgis/QGIS/pull/67028" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Εμφάνιση δυναμικής προεπισκόπησης ετικέτας κατά την επεξεργασία vector features
Για labeled vector layers, προσθέτει άμεση δυναμική προεπισκόπηση της τοποθέτησης της ετικέτας κατά την επεξεργασία γεωμετριών.<br />Εφαρμόζεται στα εργαλεία move, offset, rotate scale και simplify (το vertex tool ακολουθεί).<br />Κάποιες σημειώσεις:
- Δεν γίνεται αποφυγή σύγκρουσης με εμπόδια ή επικάλυψης κατά την εμφάνιση αυτής (για διατήρηση απόδοσης), οπότε θα έχετε διαφορετική τοποθέτηση κατά την εφαρμογή των αλλαγών αν μια άλλη ετικέτα βρίσκεται στο δρόμο
- Η προεπισκόπηση χρησιμοποιεί ακριβώς την ίδια λογική τοποθέτησης με την labeling engine, οπότε τα πάντα εμφανίζονται όπως πρέπει -- modes τοποθέτησης, spacing, repeats, drop shadows κ.λπ.
- Θα εξακολουθείτε να βλέπετε την τρέχουσα τοποθέτηση της ετικέτας στο παρασκήνιο (όπως εξακολουθείτε να βλέπετε την τρέχουσα γεωμετρία του χαρακτηριστικού)

<img src="images/entries/e556e99c1e7d3b4a28950c2c46cc11e46036a75f.png" class="img-responsive img-rounded" />

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-data-management" >}}
## Διαχείριση Δεδομένων
{{<rich-box-start layoutClass="rounded" id="data-management-1" githubLink="https://github.com/qgis/QGIS/pull/66462" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Υποστήριξη προφίλ GeoJSON (RFC7946, JSON-FG JSON-FG-PLUS core support)
Μερική υλοποίηση του https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md<br />Η εξαγωγή GeoJSON υλοποιεί πλέον 4 διακριτά προφίλ για:
- Legacy : προεπιλεγμένη συμπεριφορά QGIS από αυτό το PR (δηλ. υποστηρίζει διαφορετικό CRS από το CRS84)
- RFC7946: GeoJSON συμβατό με RFC7946
- JSON-FG: OGC Features and Geometries JSON Μέρος 1: core http://www.opengis.net/def/profile/OGC/0/jsonfg
- JSON-FG-PLUS: OGC Features and Geometries JSON Μέρος 1: core http://www.opengis.net/def/profile/OGC/0/jsonfg-plus

Η προεπιλεγμένη συμπεριφορά για τις υπάρχουσες εξαγωγές JSON δεν αλλάζει, αλλά τα νέα προφίλ παρέχουν τη δυνατότητα εξαγωγής `M` (measures) and `ZM` geometries<br />Αυτό το work είναι αποτέλεσμα συλλογικής χρηματοδότησης από:<br />QGIS Anwendergruppe Deutschland e.V. (QGIS-DE e.V.)<br />Gis3W<br />QTIBIA<br />Oslandia

Αυτή η λειτουργία αναπτύχθηκε από τον [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-2" githubLink="https://github.com/qgis/QGIS/pull/66545" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Κατάργηση db manager
Σύμφωνα με [QEP 426](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-426-demote_dbmanager.md) το db manager έχει πλέον αντικατασταθεί με στοιχείο message bar που ενημερώνει τους χρήστες ότι πρέπει να εγκαταστήσουν το replacement community edition plugin. Το plugin έχει μεταφερθεί σε https://github.com/qgis/db_manager_plugin/tree/main, και έχει υποβληθεί στο plugin repository στο [plugins.qgis.org](https://plugins.qgis.org/plugins/db_manager_community).

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-3" githubLink="https://github.com/qgis/QGIS/pull/68110" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Επιτρέπεται αποθήκευση στυλ στη DB κατά την εισαγωγή layer
Κατά την εισαγωγή layer σε βάση δεδομένων (PostgreSQL, Oracle ή MS SQL Server), μια νέα επιλογή επιτρέπει την αποθήκευση του τρέχοντος στυλ του layer στη βάση μαζί με το εισαγόμενο layer. Το API έχει επεκταθεί με συνάρτηση για αποθήκευση του στυλ ενός layer ως στυλ ενός άλλου layer στη βάση.

<img src="images/entries/9f44122bbbb369acbb0578216c2fddd5cb6c2263.png" class="img-responsive img-rounded" />

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ocean Winds

Αυτή η λειτουργία αναπτύχθηκε από [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-4" githubLink="https://github.com/qgis/QGIS/pull/66246" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Επισήμανση πεδίων με field domain στο Browser
Στο πάνελ **Browser**, το εικονίδιο πεδίου που έχει συσχετιστεί field domain είναι πλέον υπογραμμισμένο, καθιστώντας εύκολο να δείτε ποια πεδία ελέγχονται από domain.

<img src="images/entries/4eab3a68aa0d45a741845a2f117ccfe4f95b725d.png" class="img-responsive img-rounded" />

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ocean Winds

Αυτή η λειτουργία αναπτύχθηκε από [Jan Caha (Lutra Consulting)](https://github.com/JanCaha)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="data-management-5" githubLink="https://github.com/qgis/QGIS/pull/67601" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Κατάργηση overviews κατά την κατάργηση PostGIS raster
Όταν ένας raster πίνακας διαγράφεται από μια βάση PostgreSQL, όλοι οι συσχετιζόμενοι πίνακες overviews διαγράφονται μαζί του. Αν τα overviews δεν μπορούν να διαγραφούν, ολόκληρη η λειτουργία αναστρέφεται ώστε το raster να μην μείνει χωρίς overviews (ή το αντίστροφο).

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ocean Winds

Αυτή η λειτουργία αναπτύχθηκε από [Dominik Cindric (Lutra Consulting)](https://github.com/ViperMiniQ)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-forms-and-widgets" >}}
## Φόρμες και widgets
{{<rich-box-start layoutClass="rounded" id="forms-and-widgets-1" githubLink="https://github.com/qgis/QGIS/pull/67963" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Υλοποίηση δυνατοτήτων επεξεργασίας του attribute form QML editor widget
Ιστορικά, το QML editor widget είχε τη δυνατότητα εμφάνισης expression-driven τιμών. Ωστόσο δεν είχε δυνατότητα τροποποίησης του χαρακτηριστικού που επεξεργαζόταν.<br />Σε αυτή τη νέα έκδοση, η σκηνή του QML editor widget έχει πρόσβαση σε βασικές attribute form functionalities, καθώς και σε αντιδράσεις σε αλλαγές όπως ένα ενημερωμένο currentFormFeature και την editable κατάσταση της attribute form.

<img src="images/entries/809c3ba2ac98fc44d543cf40a5ab0ed119fdea68.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS User Group Switzerland](https://www.qgis.ch/)

Αυτή η δυνατότητα αναπτύχθηκε από [Mathieu Pellerin](https://www.opengis.ch/)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="forms-and-widgets-2" githubLink="https://github.com/qgis/QGIS/pull/66839" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Χρήση Enumeration widget για πεδία ελεγχόμενα από domain
Τα πεδία που ελέγχονται από coded values field domain διαμορφώνονται πλέον αυτόματα για χρήση του **Enumeration** widget αντί του **Value Map** widget. Αυτό διατηρεί τις τιμές στο combo box συγχρονισμένες με ό,τι επιτρέπει ο data provider να αποθηκευτεί. Προηγουμένως, οι χρήστες μπορούσαν να τροποποιήσουν το Value Map configuration χωρίς προειδοποίηση, κάτι που θα μπορούσε να κάνει commits να αποτύχουν. Επιπλέον, η NULL τιμή μπορεί πλέον να επιλεγεί στο combo box αν το πεδίο το επιτρέπει.

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ocean Winds

Αυτή η λειτουργία αναπτύχθηκε από [Stefanos Natsis (Lutra Consulting)](https://github.com/uclaros)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-processing" >}}
## Επεξεργασία
{{<rich-box-start layoutClass="rounded" id="processing-1" githubLink="https://github.com/qgis/QGIS/pull/67464" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Προαιρετικό "Maximum zoom extents" για XYZ algorithms
Επιτρέπει στους χρήστες να ορίσουν sub-extents των tiles με μεγαλύτερη λεπτομέρεια (υψηλότερο zoom level), επιτρέποντας τη δημιουργία περισσότερων tiles σε περιοχές μεγαλύτερου ενδιαφέροντος.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-2" githubLink="https://github.com/qgis/QGIS/pull/67439" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Νέος αλγόριθμος δημιουργίας XYZ raster tiles GeoPackage
Όπως οι υπάρχοντες XYZ mbtiles/directory αλγόριθμοι, αλλά υποστηρίζει εγγραφή των tiles σε GeoPackage raster tiles dataset.<br />Προσθέτει επίσης υποστήριξη δημιουργίας tileset μη προεπιλεγμένων (δηλ. non web mercator) για τους αλγόριθμους GPKG και directory tiles, επιτρέποντας δημιουργία tiles με custom tile matrices.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-3" githubLink="https://github.com/qgis/QGIS/pull/67408" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Επιτρέπεται webp ως επιλογή μορφής εικόνας για generate XYZ tiles algorithms
Επιτρέπει δημιουργία tiles στη μορφή webp.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-4" githubLink="https://github.com/qgis/QGIS/pull/67407" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Επιλογή παράλειψης κενών tiles στους xyz tile αλγόριθμους
Διορθώνει https://github.com/qgis/QGIS/issues/35174

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-5" githubLink="https://github.com/qgis/QGIS/pull/67389" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Προσθήκη native ports του SAGA 'Channel Network and Drainage Basins'
Δύο νέοι native αλγόριθμοι έχουν προστεθεί, οι οποίοι είναι direct ports του SAGA 'Channel Network and Drainage Basins' tool:
- Channel network and drainage basins from DEM: ένα all-in-one tool που απαιτεί μόνο DEM ως input
- 'Channel network and drainage basins from multiple inputs': μια πιο αποδοτική έκδοση του tool για όταν η flow direction και οι Strahler orders έχουν ήδη υπολογιστεί.

Οι έξοδοι είναι vector basins, channels και junctions.

Αυτή η λειτουργία χρηματοδοτήθηκε από [Hans van der Kwast και μια καμπάνια crowdfunding](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-6" githubLink="https://github.com/qgis/QGIS/pull/67388" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Port SAGA D8 flow direction, connectivity, και Strahler order tools σε native processing αλγόριθμους
- Προσθέτει native "flow direction" αλγόριθμο, που είναι direct port του Flow Direction calculation από το SAGA's "Channel Network and Drainage Basins" tool. Έχει εξαχθεί ως standalone tool στο Processing για βέλτιστη χρήση σε QGIS models και workflows (αντί για την all-in-one υλοποίηση στο αντίστοιχο SAGA).
- Προσθήκη native "flow connectivity" αλγόριθμου, που είναι direct port του Flow Connectivity part από το SAGA's "Channel Network and Drainage Basins" tool.
- Προσθήκη δύο αλγορίθμων υπολογισμού Strahler stream orders από DEMs. Αυτοί οι αλγόριθμοι εκθέτουν ports της Strahler calculation logic από το SAGA's "Channel Network and Drainage Basins" tool. Υπάρχουν δύο εκδόσεις του αλγορίθμου:
- "Strahler order from DEM": το μόνο απαιτούμενο input είναι DEM, όπου ο αλγόριθμος δημιουργεί εσωτερικά flow direction grid
- "Strahler order from DEM and flow direction": απαιτεί τόσο DEM όσο και pre-computed flow direction raster. Αυτή η έκδοση είναι πιο αποδοτική για σενάρια όπου το flow direction raster έχει ήδη υπολογιστεί.

Όλα έχουν εξαχθεί ως standalone tools στο Processing για βέλτιστη χρήση σε QGIS models και workflows (αντί για την all-in-one υλοποίηση στο αντίστοιχο SAGA).

Αυτή η λειτουργία χρηματοδοτήθηκε από [Hans van der Kwast και μια καμπάνια crowdfunding](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-7" githubLink="https://github.com/qgis/QGIS/pull/67352" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Port SAGA Upslope Area tool σε native processing αλγόριθμο
Προσθέτει native port του SAGA'S "upslope area" tool. Εκτίθεται σε δύο διαφορετικές εκδόσεις, βελτιωμένες για χρήση στο QGIS:
- "Upslope area (from point)": έχει point parameter input, επιτρέποντας υπολογισμό upslope area για ένα μόνο point
- "Upslope area (from layer)": έχει point layer input, υπολογίζοντας τη συνδυασμένη upslope contributing area για όλες τις target point locations από αυτό το layer

Αυτά είναι ΣΧΕΔΟΝ 1:1 ports των SAGA tools (προσαρμοσμένα για βέλτιστη απόδοση στο QGIS API), με εξαίρεση τη μέθοδο "Multiple Maximum Downslope Gradient Based Flow Direction". Η SAGA implementation αυτής της μεθόδου έχει ένα bug που έχει ως αποτέλεσμα όλα τα output cells να έχουν είτε τιμή 1 είτε 100. Αυτό διορθώνεται εδώ, ώστε η μέθοδος να σέβεται πλέον σωστά τα μαθηματικά της αρχικής εργασίας των Qin et al (2011). (Εντοπίστηκε ζητώντας από το Gemini να επικυρώσει την ποιότητα του port σε σύγκριση με τον αρχικό SAGA code, και συγκρίνοντας με τις αρχικές PDF εκδόσεις της εργασίας. Το έχω ελέγξει χειροκίνητα με την αρχική εργασία και το bug fix ΕΙΝΑΙ σωστό (και δίνει σίγουρα πιο σωστά αποτελέσματα) -- είναι προσεκτικά annotated στον QGIS port source.) Έχω αναφέρει το issue και στο SAGA, ώστε να το διορθώσουν (Δείτε https://sourceforge.net/p/saga-gis/bugs/337/)

Αυτή η λειτουργία χρηματοδοτήθηκε από [Hans van der Kwast και μια καμπάνια crowdfunding](https://www.qwast-gis.com/l/native-hydrology-tools-in-qgis-4-4/)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-8" githubLink="https://github.com/qgis/QGIS/pull/67285" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Native SAGA's thin plate spline interpolation tools
Αυτά είναι direct port του SAGA's TPS interpolation tool, χωρισμένα σε δύο ξεχωριστούς processing αλγόριθμους για καλύτερο ταίριασμα με τη συμπεριφορά του QGIS αλγορίθμου.<br />Ο αλγόριθμος "Thin Plate Spline interpolation (global)" αντιστοιχεί στις προεπιλεγμένες ρυθμίσεις του SAGA tool, όπου χρησιμοποιείται ένα μόνο<br />global thin plate spline που διέρχεται από όλα τα input points ταυτόχρονα χρησιμοποιείται για παρεμβολή. Αυτό είναι κατάλληλο<br /> μόνο για datasets με μικρότερους αριθμούς points.<br />Ο αλγόριθμος "Thin Plate Spline interpolation (local)" αντιστοιχεί στο ορισμό του SAGA tool να χρησιμοποιεί local mode με μέγιστη search distance. Ένας TPS δημιουργείται για κάθε μεμονωμένο raster pixel με βάση τα closest points εντός αυτής της search distance. Αυτή η έκδοση είναι optimised για χρήση σε πολύ μεγάλα point datasets.

Αυτή η λειτουργία χρηματοδοτήθηκε από [Hans van der Kwast και μια καμπάνια crowdfunding](https://www.qwast-gis.com/l/crowdfunding-native-qgis-tools-for-hydrology/)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-9" githubLink="https://github.com/qgis/QGIS/pull/67117" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Model designer "αυτόματη ολοκλήρωση"
Έχουμε επεκτείνει τη δυνατότητα drag and drop με ένα "autocomplete" feature. Κατά το σύρσιμο εμφανίζεται contextual toolbox που απαριθμεί μόνο τους τρέχοντες συμβατούς αλγόριθμους και παραμέτρους.<br />Αυτό κάνει τη δημιουργία models πιο γρήγορη, πιο εύκολη και λιγότερο επιρρεπή σε σφάλματα για τους χρήστες.<br />Είναι heavily inspired από το ίδιο feature στο Blender node editor και λειτουργεί επίσης αντίστροφα για αυτόματη επιλογή input parameters.<br />**Πώς λειτουργεί**<br />Ξεκινήστε να σύρετε οποιοδήποτε socket και, αντί να το συνδέσετε με άλλο socket, αφήστε το οπουδήποτε στον καμβά.<br />Σας ζητείται toolbox με μόνο τον αλγόριθμο ή την παράμετρο που είναι συμβατή με το socket που σύρατε.<br />Όταν προσθέτετε τον αλγόριθμο στον καμβά, θα συνδεθεί με το πρώτο κατάλληλο socket<br />Κατά το unlink το popup δεν εμφανίζεται.

<img src="images/entries/50b46aecff18c5c50c048a3dd465af2b65e96aa0.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από [ομάδα χρηστών QGIS της Ελβετίας](https://www.qgis.ch/fr/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από την [Celia Buira](https://github.com/CeliaBuira)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-10" githubLink="https://github.com/qgis/QGIS/pull/66851" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Προσθήκη επιλογών επιλογής profile στο qgis_process
Μπορείτε πλέον να εκτελέσετε qgis_process με συγκεκριμένο user profile, χρησιμοποιώντας τις ίδιες επιλογές με το QGIS Desktop. `--profile name` φορτώνει ένα υπάρχον named profile, και `--profiles-path path` (ή `-S`) δείχνει στον φάκελο που περιέχει το `profiles` directory. Μια προγραμματισμένη ή server-side εκτέλεση μπορεί έπειτα να χρησιμοποιήσει τα Processing plugins, scripts και settings που ρυθμίσατε στο QGIS Desktop, χωρίς αλλαγή του default profile.<br />`qgis_process` χρησιμοποιούσε πάντα το default user profile και το profiles path, οπότε ένα Processing script, plugin ή setting που βρίσκεται σε άλλο profile δεν ήταν προσβάσιμο (#44783).<br />Προσθέτει τις `--profile <name>` και `--profiles-path <path>` (`-S`) command-line options που εκθέτει ήδη το QGIS Desktop:
- `--profile` φορτώνει ένα υπάρχον named profile από το profiles folder.
- `--profiles-path` / `-S` ορίζει τον φάκελο που περιέχει το `profiles` directory, και έχει προτεραιότητα έναντι του `QGIS_CUSTOM_CONFIG_PATH`.
- Με μόνο `--profiles-path`, χρησιμοποιείται το default profile που είναι καταχωρισμένο στο `profiles.ini` της ρίζας.
- Χωρίς επιλογή profile, το default profile φορτώνεται με την ίδια `init()` κλήση.
- Ένα named `--profile` που δεν υπάρχει απορρίπτεται (σφάλμα, exit 1) και πρέπει πρώτα να δημιουργηθεί και να διαμορφωθεί στο QGIS Desktop. Το default profile δημιουργείται on demand, οπότε μια εκτέλεση χωρίς `--profile` δεν χρειάζεται προηγούμενη ρύθμιση.

Το profile επιλύεται πριν από `QgsApplication::init()` και τη φόρτωση plugins, επειδή το επιλεγμένο profile καθορίζει από πού διαβάζονται settings και plugins. Το `--help`/`--version` shortcut και ο main parser μοιράζονται τον ίδιο χειρισμό options, οπότε με έγκυρη τιμή μια informational query εξακολουθεί να λειτουργεί όταν η επιλογή profile έρχεται πρώτη, ενώ μια missing, empty ή option-like τιμή είναι πάντα σφάλμα (exit 1). Ένα profile του οποίου ο φάκελος δεν μπορεί να δημιουργηθεί, για παράδειγμα όταν το profiles path είναι unwritable ή είναι κανονικό αρχείο, αποτυγχάνει με τον λόγο αντί να εκτελείται με μισοδημιουργημένο profile.<br />Επαναχρησιμοποιεί τα command-line option names του Desktop και την path semantics του `QgsUserProfileManager`. Δεν αναπαράγει το υπόλοιπο startup του Desktop: το global `core/profilesPath` setting, η QGIS 3 to 4 profile migration και η interactive selection policy παραμένουν αμετάβλητα και είναι μόνο για Desktop.<br />Νέα executable tests (`test_qgsprocessexecutable_pt3.py`) καλύπτουν το help output, την profile-local script discovery, την per-profile plugin enabled-state isolation, το profiles-path isolation και την προτεραιότητα έναντι του `QGIS_CUSTOM_CONFIG_PATH`, το configured default profile, τη short `-S` μορφή, malformed και missing τιμές, το `--` argument boundary, την `--version`/`--help` ordering, απόρριψη unknown named profile χωρίς δημιουργία directory, on-demand δημιουργία default profile, JSON output και paths με spaces. Εκτελέστηκαν locally στο Linux· τα Windows και macOS packaging workflows χτίζουν με `ENABLE_TESTS=OFF`, οπότε δεν εκτελούν αυτό το suite.<br />Προσθέτει user-visible CLI flags, οπότε θα χρειαστεί αντίστοιχη ενημέρωση τεκμηρίωσης.<br />Διορθώνει [\#44783](https://github.com/qgis/QGIS/issues/44783)

<img src="images/entries/cec932b434ad8dfc9bcf1d29c98950cdbcb9a65b.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από [秀吉](https://github.com/thc1006)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="processing-11" githubLink="https://github.com/qgis/QGIS/pull/66514" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Εκθέτει GEOS Coverage Cleaner functionality και προσθέτει processing αλγόριθμο για αυτό
Εκθέτει coverage cleaning feature από το GEOS στο QgsGeometry και προσθέτει νέο processing αλγόριθμο "Clean coverage" που λειτουργεί σε imperfect coverage (polygon dataset) και το καθαρίζει αφαιρώντας overlapping areas και κλείνοντας μικρά κενά μεταξύ polygons για δημιουργία topologically correct coverage.<br />Απαιτεί έκδοση QGIS κατασκευασμένη με GEOS έκδοση τουλάχιστον 3.14.0.<br />Διορθώνει https://github.com/qgis/QGIS/issues/66513.

<img src="images/entries/c368d862da4b53996c70ab2744dc52da1879290a.png" class="img-responsive img-rounded" />

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Juho Ervasti](https://github.com/JuhoErvasti)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-application-and-project-options" >}}
## Επιλογές εφαρμογής και έργου
{{<rich-box-start layoutClass="rounded" id="application-and-project-options-1" githubLink="https://github.com/qgis/QGIS/pull/67476" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Διαχείριση πολλών directories για project templates
Μπορείτε πλέον να ορίσετε πολλαπλά directories για project templates. Αυτό επιτρέπει, για παράδειγμα, μια ομάδα με το σύνολο project templates της, συν κάποια templates από άλλο centralized directory μιας οργάνωσης.<br />Το sub-menu για δημιουργία project από template είναι διαθέσιμο μόνο αν υπάρχει τουλάχιστον ένα project template σε ένα template directory.<br />Προστέθηκε toolbar button για συνέπεια με το menu.<br />Προτείνεται νέο icon για project templates: <img src="https://github.com/user-attachments/assets/4e371268-1d34-494e-b0b5-c2a340ca76f5" width="33" height="33" alt="image" /><br />Η welcome screen έχει προσαρμοστεί για να εμφανίζει τα directories ως sections.

<img src="images/entries/4d462d93f23e7d7db0035cba30ad628ecbf72db2.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από [Agence de l'eau Seine Normandie](https://www.eau-seine-normandie.fr/)

Αυτή η δυνατότητα αναπτύχθηκε από [Jacky Volpes](https://github.com/Djedouas)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-profile-plots" >}}
## Γραφήματα προφίλ
{{<rich-box-start layoutClass="rounded" id="profile-plots-1" githubLink="https://github.com/qgis/QGIS/pull/67484" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### "Fixed scale" mode για layout elevation profile ranges
Το προηγούμενο mode όπου ο χρήστης όριζε ρητά τα min/max distance και elevation ranges τώρα ονομάζεται "Manual Ranges". Όταν επιλεγεί η νέα επιλογή "Fixed Scales", ο χρήστης μπορεί να ορίσει explicit scale για τον distance και τον elevation axis ξεχωριστά.<br />Η επιλογή "minimum elevation" εξακολουθεί να είναι διαθέσιμη στο "Fixed Scales" mode, ώστε να είναι ακόμη δυνατό να ξεκινήσει ο elevation axis από μια λογική minimum τιμή και να χρησιμοποιηθεί το fixed scale για τον καθορισμό του maximum elevation αυτού του axis.<br /><img src="https://github.com/user-attachments/assets/c7bfc858-9080-4d0c-9d6b-ff86f086fbba" width="367" height="174" alt="image" />

Αυτή η λειτουργία χρηματοδοτήθηκε από το QGIS Swiss User Group

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-qgis-server" >}}
## QGIS Εξυπηρετητής
{{<rich-box-start layoutClass="rounded" id="qgis-server-1" githubLink="https://github.com/qgis/QGIS/pull/66762" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Εκθέτει JSON-FG και time στο QGIS server OAPIF
Εκθέτει JSON-FG και JSON-FG-PLUS (και RFC7946) ως profiles για OGCAPI για features.<br />Εκθέτει επίσης τη "time" διάσταση όπως στις προδιαγραφές:<br />https://docs.ogc.org/is/21-045r1/21-045r1.html#time<br />https://docs.ogc.org/is/23-058r2/23-058r2.html#\_primary_temporal_information<br />Αυτό το work είναι αποτέλεσμα συλλογικής χρηματοδότησης από:<br />QGIS Anwendergruppe Deutschland e.V. (QGIS-DE e.V.)<br />Gis3W<br />QTIBIA<br />Oslandia

Αυτή η λειτουργία αναπτύχθηκε από τον [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="qgis-server-2" githubLink="https://github.com/qgis/QGIS/pull/66495" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### QEP 414 - Διάφορες βελτιώσεις, συμπεριλαμβανομένου feature schema
Σε υποστήριξη των QGIS Server OAPIF JSON-FG και FlatGeobuf format implementations από [QEP 414](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md) νέες αλλαγές στο OGC API περιλαμβάνουν:
- schema (συμπεριλαμβανομένων `x-ogc-role` , `format` και `type` για main widgets)
- references (από `RelationReference` και `ValueRelation`)
- profiles (για references)
- πλήρης crs υποστήριξη σε requests και responses (συμπεριλαμβανομένων `storageCrs` και `storageCrsCoordinateEpoch` αν είναι διαθέσιμα)
- υποστήριξη extra geometry columns (Postgres), εκτεθειμένα ως WKT (μετασχηματισμένα στο requested CRS)
- codelist για enums και `ValueMap`
- νέες conformance classes

Αυτή η λειτουργία χρηματοδοτήθηκε από [Geogirafe user group / OPENGIS.ch](http://opengis.ch/)

Αυτή η λειτουργία αναπτύχθηκε από τον [Alessandro Pasotti](https://github.com/elpaso)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="qgis-server-3" githubLink="https://github.com/qgis/QGIS/pull/67343" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Υποστήριξη "default" τιμής για Time dimension στο WMS GetCapabilities
`default` parameter είναι μέρος της Dimension GetCapabilities tag. Χρησιμοποιείται για ένδειξη default value που θα χρησιμοποιηθεί αν ένα GetMap request δεν ορίζει τιμή. Όπως και με vector layers, μπορείτε να επιλέξετε την default display να είναι είτε η minimum είτε η maximum τιμή, μια reference value προς ορισμό, ή "all values", που είναι η τρέχουσα κατάσταση όπου δεν γράφεται default value.<br /><img src="https://github.com/user-attachments/assets/d91e42a0-a036-4a5d-b28c-f206f7814780" width="626" height="918" alt="default" /><br />**Λεπτομέρεια υλοποίησης**<br />Επαναχρησιμοποιούμε το WmsDimensionInfo για group, επειδή μπορούμε να φανταστούμε αργότερα άλλη dimension configuration για group και για συνέπεια με το vector layer. Προς το παρόν, είναι δυνατό να υπάρχει μόνο μια "TIME" dimension για groups.

Αυτή η λειτουργία χρηματοδοτήθηκε από Ressources Naturelles Canada

Αυτή η λειτουργία αναπτύχθηκε από [Julien Cabieces](https://github.com/troopa81)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-programmability" >}}
## Προγραμματιστικότητα
{{<rich-box-start layoutClass="rounded" id="programmability-1" githubLink="https://github.com/qgis/QGIS/pull/67314" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Port SAGA 'Raster grid cell index' algorithm σε νέο QgsSortedRasterBlockIndex API
Δημιουργεί flat index πάνω σε QgsRasterBlock, ταξινομημένο με βάση τις cell values.<br />Βασισμένο στο SAGA'S indexed CSG_Grid, που χρησιμοποιείται εκτενώς στο SAGA's terrain analysis toolkit.<br />Περιλαμβάνει πλέον port του SAGA's "Grid Cell Index" tool ως native "Raster grid cell index" αλγόριθμο. Αυτός ο αλγόριθμος κατατάσσει valid non-NoData raster grid cells σύμφωνα με την τιμή τους, παράγοντας νέο grid όπου κάθε cell περιέχει το 0-based sorted index (rank) της.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<rich-box-start layoutClass="rounded" id="programmability-2" githubLink="https://github.com/qgis/QGIS/pull/66910" >}}

{{<rich-content-start themeClass="coloring-1" >}}
### Κατάργηση deprecated Processing WidgetWrapper subclasses
Υλοποιεί το Step 2 του https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-427-remove-deprecated-processing-gui-api.md.<br />Plugins που εξακολουθούσαν να χρησιμοποιούν αυτές τις deprecated subclasses θα χρειαστεί να προσαρμοστούν στο c++ processing gui, όπως περιγράφεται στο QEP.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)

{{< rich-content-end >}} {{< rich-box-end >}}

{{<changelog-category-end >}}

{{<changelog-category-start id="category-notable-fixes" >}}
## Αξιοσημείωτες διορθώσεις
### Διορθώσεις σφαλμάτων από τον Alessandro Pasotti (QCooperative)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Το temporary layer icon στο layer tree μπορεί να λείπει στα Windows | [\#67531](https://github.com/qgis/QGIS/issues/67531) | [PR \#67532](https://github.com/qgis/QGIS/pull/67532) | [PR \#67556](https://github.com/qgis/QGIS/pull/67556) |
| Η προσπάθεια "Set Comment..." σε postgres view στο Browser προκαλεί σφάλμα | [\#67358](https://github.com/qgis/QGIS/issues/67358) | [PR \#67528](https://github.com/qgis/QGIS/pull/67528) | Όχι |
| Transaction groups: μετά το "Save Layer Edits", layers δεν μπορούν πλέον να βγουν από edit mode με rollback ("no such savepoint") | [\#67523](https://github.com/qgis/QGIS/issues/67523) | Ζήτημα upstream GDAL [\#15294](https://github.com/OSGeo/gdal/issues/15294) | N/A |
| \[sqlite\]\[gpkg\] Savepoints δεν αφαιρούνται μετά το COMMIT | [\#15294](https://github.com/OSGeo/gdal/issues/15294) |  | N/A |
| \[REGRESSION\] Φόρτωση PostgreSQL database είναι σημαντικά πιο αργή στο QGIS 4.2 από 3.44 στο browse | [\#67454](https://github.com/qgis/QGIS/issues/67454) | [PR \#67585](https://github.com/qgis/QGIS/pull/67585) | N/A |
| Postgres "Set Comment" windows για Tables και Projects πρέπει να κάνουν word wrap αντί για οριζόντιο scroll | [\#67357](https://github.com/qgis/QGIS/issues/67357) | [PR \#67594](https://github.com/qgis/QGIS/pull/67594) | Δεν αξίζει τον κόπο |
| PostgreSQL: δεν φορτώνονται όλα τα linked styles με το layer | [\#67181](https://github.com/qgis/QGIS/issues/67181) | [PR \#67619](https://github.com/qgis/QGIS/pull/67619) | N/A |
| Ο label word wrap character λαμβάνεται υπόψη μετά την αλλαγή case | [\#67501](https://github.com/qgis/QGIS/issues/67501) | [PR \#67767](https://github.com/qgis/QGIS/pull/67767/) | σε εξέλιξη |
| Το Feature που απορρίπτεται από τη βάση θεωρείται αποθηκευμένο και χάνεται με εναλλαγή edit mode | [\#67474](https://github.com/qgis/QGIS/issues/67474) | [PR \#67792](https://github.com/qgis/QGIS/pull/67792) | TODO |
| GDAL provider: raster σε mixed raster/vector GeoPackage παίρνει το CRS των vector layers (ή κανένα) με GDAL \>= 3.12 | [\#67777](https://github.com/qgis/QGIS/issues/67777) | [PR \#67783](https://github.com/qgis/QGIS/pull/67783) | N/A |
| QGIS Server WMS GetMap request παγώνει κατά την εμφάνιση inverted polygon layer με shapeburst fill, συμπεριλαμβανομένου blur strength | [\#67142](https://github.com/qgis/QGIS/issues/67142) | Δεν είναι δυνατή η αναπαραγωγή, έκλεισε |  |
| Το Feature που απορρίπτεται από τη βάση θεωρείται αποθηκευμένο και χάνεται με εναλλαγή edit mode | [\#67474](https://github.com/qgis/QGIS/issues/67474) | [PR \#67792](https://github.com/qgis/QGIS/pull/67792) |  |
| Η προσθήκη νέας οντότητας μέσω του πίνακα χαρακτηριστικών σε άδειο επίπεδο προκαλεί κατάρρευση του QGIS | [\#65025](https://github.com/qgis/QGIS/issues/65025) | [PR \#67816](https://github.com/qgis/QGIS/pull/67816) Αντικαταστάθηκε από τη λύση του Nyall) |  |
| Το WMS GetCapabilities αποτυγχάνει με "Decompression failed" σε μεγάλα έγγραφα capabilities (Qt6 decompressedSafetyCheckThreshold) | [\#66979](https://github.com/qgis/QGIS/issues/66979) | [PR \#67831](https://github.com/qgis/QGIS/pull/67831) | N/A |
| Το WMS GetCapabilities αποτυγχάνει με gzip-encoded απόκριση (QGIS 4.0 / Qt6) | [\#65418](https://github.com/qgis/QGIS/issues/65418) | [PR \#67854](https://github.com/qgis/QGIS/pull/67854) | N/A |
| Ο χρωματικός πίνακας αγνοείται όταν σε εικόνες tiff υπάρχει συνοδευτικό αρχείο xml με πίνακα χαρακτηριστικών | [\#62579](https://github.com/qgis/QGIS/issues/62579) | [PR \#67875](https://github.com/qgis/QGIS/pull/67875) | N/A |
| Το WFS GetFeature αποτυγχάνει με "Decompression failed" σε μεγάλες gzip αποκρίσεις (Qt6 decompressedSafetyCheckThreshold), χωρίς τρόπο απενεργοποίησης του ελέγχου για συνδέσεις WFS | [\#67970](https://github.com/qgis/QGIS/issues/67970) | [PR \#68010](https://github.com/qgis/QGIS/pull/68010) | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Διορθώσεις σφαλμάτων από τον Julien Cabieces (Oslandia)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Η προσαρμογή του QGIS4 δεν λειτουργεί | [\#67530](https://github.com/qgis/QGIS/issues/67530) | [PR \#67544](https://github.com/qgis/QGIS/pull/67544) | N/A |
| Η αριθμομηχανή raster στην έκδοση 3.44LTR επιστρέφει εσφαλμένα αποτελέσματα | [\#67457](https://github.com/qgis/QGIS/issues/67457) | [PR \#67545](https://github.com/qgis/QGIS/pull/67545) | [PR \#67562](https://github.com/qgis/QGIS/pull/67562) |
| Η γραμμή κατάστασης εξαφανίζεται αν απλώς ενεργοποιηθεί η προσαρμογή διεπαφής | [\#67590](https://github.com/qgis/QGIS/issues/67590) | [PR \#67660](https://github.com/qgis/QGIS/pull/67660) | N/A |
| Λείπουν τίτλοι για το στοιχείο προσαρμογής | Μη αναφερόμενο | [PR \#67662](https://github.com/qgis/QGIS/pull/67662) | N/A |
| Οι σελιδοδείκτες χρήστη δεν μετεγκαθίστανται στο QGIS 4 | [\#67583](https://github.com/qgis/QGIS/issues/67583) | [PR \#67667](https://github.com/qgis/QGIS/pull/67667) | N/A |
| Μετεγκατάσταση QGIS 3 -\> QGIS 4: το QGIS εκκινεί για πρώτη φορά με τη διεπαφή μεταφρασμένη στη γλώσσα συστήματος αντί της προσαρμοσμένης που ορίστηκε | [\#65237](https://github.com/qgis/QGIS/issues/65237) | [PR \#67667](https://github.com/qgis/QGIS/pull/67667) | N/A |
| Μετεγκατάσταση QGIS 3 -\> QGIS 4: οι διαδρομές που είναι αποθηκευμένες μέσα στο QGIS3.ini δεν χειρίζονται σωστά κατά τη μεταφορά στο QGIS4.ini | [\#65238](https://github.com/qgis/QGIS/issues/65238) | [PR \#67776](https://github.com/qgis/QGIS/pull/67776) | N/A |
| Μετεγκατάσταση QGIS 3 -\> QGIS 4: κατά την εκκίνηση του QGIS με τις επιλογές --profiles-path και --profile, το QGIS3.ini δεν αντιγράφεται στο QGIS4.ini, αντιθέτως δημιουργείται ένα νέο QGIS4.ini | [\#65239](https://github.com/qgis/QGIS/issues/65239) | Δεν θα διορθωθεί |  |
| Διόρθωση της λειτουργίας drag'n drop στο διάλογο προσαρμογής | [\#67968](https://github.com/qgis/QGIS/issues/67968) | [PR \#67709](https://github.com/qgis/QGIS/pull/67709) | N/A |
| Το pluginManagerInterface().pluginMetadata() επιστρέφει κενό/σφάλμα αν ο Plugin Manager δεν έχει ανοίξει ποτέ | [\#67291](https://github.com/qgis/QGIS/issues/67291) | [PR \#67785](https://github.com/qgis/QGIS/pull/67785) | [PR \#67985](https://github.com/qgis/QGIS/pull/67985) |
| Η προσθήκη μιας μεταβλητής διάταξης δεν σημαδεύει το έργο ως τροποποιημένο | [\#67261](https://github.com/qgis/QGIS/issues/67261) | [PR \#67789](https://github.com/qgis/QGIS/pull/67789) | [PR \#68004](https://github.com/qgis/QGIS/pull/68004) |
| Η τροποποίηση μιας παράκαμψης που ορίζεται από δεδομένα μιας διάταξης δεν σημαδεύει το έργο ως τροποποιημένο | [\#67262](https://github.com/qgis/QGIS/issues/67262) | [PR \#67804](https://github.com/qgis/QGIS/pull/67804) | [PR \#67984](https://github.com/qgis/QGIS/pull/67984) |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η λειτουργία αναπτύχθηκε από τον [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Διορθώσεις σφαλμάτων από τον Jean Felder (Oslandia)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Το φιλτράρισμα οντοτήτων από ένα επίπεδο WFS δίνει σφάλμα στο QGIS 4.2 | [\#67715](https://github.com/qgis/QGIS/issues/67715) | [PR \#67813](https://github.com/qgis/QGIS/pull/67813) | N/A |
| Ζήτημα παρεμβολής TIN με γραμμές break/structure | [\#66429](https://github.com/qgis/QGIS/issues/66429) | [PR \#67815](https://github.com/qgis/QGIS/pull/67815) | N/A |
| Σφάλμα στο Font Marker στο παράθυρο Elevation Profile | [\#65865](https://github.com/qgis/QGIS/issues/65865) | [PR \#67818](https://github.com/qgis/QGIS/pull/67818) | N/A |
| Το DXF exporter γράφει MTEXT κωδικοποιημένο σε UTF-8 ενώ δηλώνει ANSI_949 όταν επιλέγεται κωδικοποίηση CP949 | [\#67573](https://github.com/qgis/QGIS/issues/67573) | [PR \#67827](https://github.com/qgis/QGIS/pull/67827) | N/A |
| Εσφαλμένος έλεγχος nan στο QgsBox3D::isNull | Μη αναφερόμενο | [PR \#67852](https://github.com/qgis/QGIS/pull/67852) | [PR \#67876](https://github.com/qgis/QGIS/pull/67876) |
| Το προφίλ υψομέτρου δεν αναγνωρίζει σύμβολα βάσει κανόνων | [\#56035](https://github.com/qgis/QGIS/issues/56035) | [PR \#67855](https://github.com/qgis/QGIS/pull/67855) | TODO |
| Το προφίλ υψομέτρου με raster DEM φαίνεται μετατοπισμένο | [\#58236](https://github.com/qgis/QGIS/issues/58236) | [PR \#67859](https://github.com/qgis/QGIS/pull/67859) | [PR \#67883](https://github.com/qgis/QGIS/pull/67883) |
| Elevation Profile: η ρύθμιση εμφάνισης Continuous Surface δεν λειτουργεί πλέον με διανυσματικά δεδομένα | [\#64302](https://github.com/qgis/QGIS/issues/64302) | [PR \#67864](https://github.com/qgis/QGIS/pull/67864) | N/A |
| Η επιλογή Continous Surface δεν λειτουργεί πλέον στο QGIS 3.38.1 | [\#58393](https://github.com/qgis/QGIS/issues/58393) | Δεν είναι δυνατή η αναπαραγωγή, έκλεισε |  |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από [Jean Felder (Oslandia)](https://oslandia.com/en/)
### Διορθώσεις σφαλμάτων από τον Loïc Bartoletti (Oslandia)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Διόρθωση build με LazPerf και Spatialindex | Μη αναφερθέν στο github, patches από FreeBSD | [PR \#67780](https://github.com/qgis/QGIS/pull/67780) | N/A |
| Διόρθωση chamfer/fillet | [\#67344](https://github.com/qgis/QGIS/issues/67344) | [PR \#67882](https://github.com/qgis/QGIS/pull/67882) | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Διορθώσεις σφαλμάτων από τον Germán Carrillo (OPENGIS.ch)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Προσαρμογή του test_core_expression στο GEOS 3.15 | Μη αναφερόμενο | [PR \#67592](https://github.com/qgis/QGIS/pull/67592) | N/A |
| GEOS 3.15: Το σπάσιμο συλλογών διαλύει τη συλλογή | [\#67478](https://github.com/qgis/QGIS/issues/67478) | [PR \#67650](https://github.com/qgis/QGIS/pull/67650) | N/A |
| \[geos\] Διόρθωση του 'ZM' στις μετατροπές QGIS-GEOS-QGIS | Μη αναφερόμενο | [PR \#67747](https://github.com/qgis/QGIS/pull/67747) | N/A |
| Απώλεια τιμών M κατά τον διαμελισμό οντοτήτων | [\#40796](https://github.com/qgis/QGIS/issues/40796) | [PR \#67798](https://github.com/qgis/QGIS/pull/67798) | N/A |
| Το build του master αποτυγχάνει όταν χρησιμοποιείται dev έκδοση του GEOS | [\#67886](https://github.com/qgis/QGIS/issues/67886) | [PR \#67926](https://github.com/qgis/QGIS/pull/67926) | N/A |
| Το Pie Chart δεν λειτουργεί στην έκδοση 3.34.9-Prizren | [\#62904](https://github.com/qgis/QGIS/issues/62904) | Δεν είναι σφάλμα | N/A |
| Προσθήκη υποστήριξης γεωμετριών Z/M στον WFS Client | [\#57692](https://github.com/qgis/QGIS/issues/57692) | Διορθώθηκε ήδη | N/A |
| Διαφορετικές προεπιλεγμένες τιμές M ανάλογα με τη συνάρτηση | [\#27792](https://github.com/qgis/QGIS/issues/27792) | Διορθώθηκε ήδη | N/A |
| Elevation Profile / QGIS 4: τα QgsPluginLayer δεν εμφανίζονται αν είναι ορατά άλλα επίπεδα | [\#66965](https://github.com/qgis/QGIS/issues/66965) | [PR \#67967](https://github.com/qgis/QGIS/pull/67967) | N/A |
| Μέτρηση του αριθμού των οντοτήτων που διέρχονται από το μοντέλο | [\#15085](https://github.com/qgis/QGIS/issues/15085) | Διορθώθηκε ήδη | N/A |
| Κατάρρευση κατά το σπάσιμο ενός CurvePolygon στο QGIS master | [\#68203](https://github.com/qgis/QGIS/issues/68203) | [PR \#68220](https://github.com/qgis/QGIS/pull/68220) | N/A |
| Η συγχώνευση CurvedPolygon μετατρέπει τα True Arcs σε Segments στο QGIS | [\#60961](https://github.com/qgis/QGIS/issues/60961) | Διορθώθηκε ήδη | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η λειτουργία αναπτύχθηκε από [Germán Carrillo (OPENGIS.ch)](https://opengis.ch/)
### Διορθώσεις σφαλμάτων από τον Alexander Bruy (QCooperative)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Η εξαγωγή σε GeoParquet γράφει σιωπηλά 0 οντότητες: ο διάλογος Save-As περιορίζει την προεπιλογή COMPRESSION_LEVEL (-1) στο 0, που είναι άκυρο για τον προεπιλεγμένο κωδικοποιητή SNAPPY (GDAL 3.12) | [\#66822](https://github.com/qgis/QGIS/issues/66822) | Διορθώθηκε ήδη |  |
| Σφάλμα και μέγιστος χρόνος εκτέλεσης του qgis:tilesxyzdirectory στο QGIS 3.34.15-Prizren 'Prizren' (386f2583a69) | [\#60526](https://github.com/qgis/QGIS/issues/60526) | Διορθώθηκε ήδη |  |
| Σφάλμα του ιστογράμματος raster | [\#38298](https://github.com/qgis/QGIS/issues/38298) | Δεν είναι δυνατή η αναπαραγωγή, έκλεισε |  |
| \[Processing\] Το "Distance to nearest hub" (native:distancetonearesthub) αποτυγχάνει εκτός αν οριστούν και οι δύο έξοδοι, αν και και οι δύο είναι προαιρετικές | [\#67548](https://github.com/qgis/QGIS/issues/67548) | [PR \#67549](https://github.com/qgis/QGIS/pull/67549) | [PR \#67551](https://github.com/qgis/QGIS/pull/67551) |
| Ο αλγόριθμος Concave Hull παράγει εσφαλμένο αποτέλεσμα | [\#54561](https://github.com/qgis/QGIS/issues/54561) | Διορθώθηκε ήδη |  |
| Η ζώνη ώρας αγνοείται κατά την παράθεση στυλ που είναι αποθηκευμένα στο GeoPackage | Μη αναφερόμενο | [PR \#67554](https://github.com/qgis/QGIS/pull/67554) | [PR \#67579](https://github.com/qgis/QGIS/pull/67579) |
| Επιστρέφονται διπλότυπα στυλ κατά την παράθεση στυλ στο geopackage | Μη αναφερόμενο | [PR \#67577](https://github.com/qgis/QGIS/pull/67577) | [PR \#67604](https://github.com/qgis/QGIS/pull/67604) |
| Εσφαλμένη απόδοση της σελίδας Βοήθειας στις ρυθμίσεις επιλογών δημιουργίας GDAL | [\#47433](https://github.com/qgis/QGIS/issues/47433) | [PR \#67588](https://github.com/qgis/QGIS/pull/67588) | N/A |
| Η σκιά στην περιοχή γραφήματος ιστογράμματος raster μπορεί να προκαλέσει σύγχυση | [\#41113](https://github.com/qgis/QGIS/issues/41113) | [PR \#67614](https://github.com/qgis/QGIS/pull/67614) | N/A |
| Ο πάροχος SensorThings διαβάζει τις ρυθμίσεις κεφαλίδων HTTP από λάθος ενότητα | Μη αναφερόμενο | [PR \#67639](https://github.com/qgis/QGIS/pull/67639) | [PR \#67679](https://github.com/qgis/QGIS/pull/67679) |
| Τα στυλ που είναι αποθηκευμένα σε ένα GeoPackage δεν βρίσκονται πλέον από το QGIS | [\#58467](https://github.com/qgis/QGIS/issues/58467) | [PR \#67607](https://github.com/qgis/QGIS/pull/67607) | [PR \#67846](https://github.com/qgis/QGIS/pull/67846) |
| Αδυναμία ανάλυσης XML vector tiles που δημιουργήθηκε στο QGIS 3 | [\#65477](https://github.com/qgis/QGIS/issues/65477) | [PR \#67647](https://github.com/qgis/QGIS/pull/67647) | [PR \#67680](https://github.com/qgis/QGIS/pull/67680) |
| Η ενημέρωση της μεθόδου min/max μονής ζώνης raster δεν ενημερώνει το πραγματικό min/max | [\#26593](https://github.com/qgis/QGIS/issues/26593) | [PR \#67666](https://github.com/qgis/QGIS/pull/67666) | N/A |
| Η έξοδος log του qgis.testing.start_app() είναι σιωπηλή από το QGIS 4.0: το QgsMessageLog.messageReceived(message, tag, level) δεν εκπέμπεται ποτέ | [\#67668](https://github.com/qgis/QGIS/issues/67668) | [PR \#67670](https://github.com/qgis/QGIS/pull/67670) | N/A |
| Λείπουν κουμπιά εργαλείων με αναδυόμενα παράθυρα στα μενού υπέρβασης | [\#58641](https://github.com/qgis/QGIS/issues/58641) | [PR \#67690](https://github.com/qgis/QGIS/pull/67690) | N/A |
| WCS GetCoverage - Πρόβλημα με GRIDORIGIN και GRIDOFFSETS με CRS γεωγραφικού πλάτους/μήκους (EPSG:4326 και EPSG:4617) | [\#59445](https://github.com/qgis/QGIS/issues/59445) | [PR \#67760](https://github.com/qgis/QGIS/pull/67760) | [PR \#67781](https://github.com/qgis/QGIS/pull/67781) |
| Αφαίρεση του QTEST_DISABLE_KEYPAD_NAVIGATION από τα tests (διόρθωση σπασμένου build στο Qt 6.12) | Μη αναφερόμενο | [PR \#67763](https://github.com/qgis/QGIS/pull/67763) | N/A |
| Οι ζωνικές στατιστικές λειτουργούν μόνο με shapefiles | [\#46602](https://github.com/qgis/QGIS/issues/46602) | [PR \#67765](https://github.com/qgis/QGIS/pull/67765) | [PR \#67850](https://github.com/qgis/QGIS/pull/67850) |
| Προειδοποίηση απόσυρσης στον πάροχο GPX | Μη αναφερόμενο | [PR \#67782](https://github.com/qgis/QGIS/pull/67782) | N/A |
| Τα επίπεδα WCS με query string θα χάσουν την παράμετρο query string κατά την κλήση της μεθόδου GetCoverage | [\#52842](https://github.com/qgis/QGIS/issues/52842) | [PR \#67811](https://github.com/qgis/QGIS/pull/67811) | [PR \#67851](https://github.com/qgis/QGIS/pull/67851) |
| Τα XYZ tiles από τοπικά αρχεία δεν λειτουργούν πλέον στη σειρά 4.X | [\#66518](https://github.com/qgis/QGIS/issues/66518) | [PR \#67879](https://github.com/qgis/QGIS/pull/67879) | N/A |
| Η Συμμετρική Ταξινόμηση στο βαθμωτό σύμβολο δεν μπορεί να απενεργοποιηθεί | [\#65853](https://github.com/qgis/QGIS/issues/65853) | [PR \#67902](https://github.com/qgis/QGIS/pull/67902) | [PR \#67947](https://github.com/qgis/QGIS/pull/67947) |
| Το QGIS δεν χρησιμοποιεί το TRANSPARENT=FALSE που διαφημίζεται από τις capabilities WMS | [\#42951](https://github.com/qgis/QGIS/issues/42951) | Δεν είναι δυνατή η αναπαραγωγή, έκλεισε |  |
| Layout Charts: Μόνο το πρώτο color ramp χρησιμοποιείται για όλες τις σειρές σε ένα pie chart | [\#67159](https://github.com/qgis/QGIS/issues/67159) | [PR \#67954](https://github.com/qgis/QGIS/pull/67954) | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Διορθώσεις σφαλμάτων από την Celia Buira (OPENGIS.ch)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Αποτροπή πολλαπλών παραθύρων σχεδιαστή μοντέλου να παρακάμπτουν τις αλλαγές του μοντέλου | Μη αναφερόμενο | [PR \#68000](https://github.com/qgis/QGIS/pull/68000) |  |
| Η λειτουργία View Output Layers από τον σχεδιαστή μοντέλου δεν λειτουργεί αν εφαρμοστεί spatial index σε vec. επίπεδο | [\#67743](https://github.com/qgis/QGIS/issues/67743) | [PR \#68076](https://github.com/qgis/QGIS/pull/68076) |  |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η λειτουργία αναπτύχθηκε από [Celia Buira (OPENGIS.ch)](http://opengis.ch/)
### Διορθώσεις σφαλμάτων από τον Stefanos Natsis (Lutra Consulting)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Προστασία από εγγραφή εκτός ορίων στο array_insert | Μη αναφερόμενο | [PR \#67888](https://github.com/qgis/QGIS/pull/67888) | N/A |
| Διόρθωση αναγνώρισης και επισήμανσης σημείων point cloud σε 3d προβολές με διαφορετικό crs | Μη αναφερόμενο | [PR \#67990](https://github.com/qgis/QGIS/pull/67990) | Όχι |
| Βεβαιωθείτε ότι η σελίδα διαχειριστή στυλ δεν είναι πρώτη για επίπεδα point cloud | Μη αναφερόμενο | [PR \#67991](https://github.com/qgis/QGIS/pull/67991) | N/A |
| Διόρθωση ετικετών vpc όταν το crs του επιπέδου δεν ταιριάζει με το crs του χάρτη | Μη αναφερόμενο | [PR \#68009](https://github.com/qgis/QGIS/pull/68009) | Όχι |
| Διόρθωση επεξεργασίας point cloud όταν το crs του επιπέδου και του χάρτη δεν ταιριάζουν | Μη αναφερόμενο | [PR \#68015](https://github.com/qgis/QGIS/pull/68015) | Όχι |
| Διόρθωση παγκόσμιας κατάστασης σκίασης χάρτη κατά την εκκίνηση νέου έργου | Μη αναφερόμενο | [PR \#68021](https://github.com/qgis/QGIS/pull/68021) | [PR \#68047](https://github.com/qgis/QGIS/pull/68047) |
| Αδύνατη η ακύρωση της μετακίνησης στοιχείων σημείωσης | [\#66701](https://github.com/qgis/QGIS/issues/66701) | [PR \#68028](https://github.com/qgis/QGIS/pull/68028) | N/A |
| Ενεργοποίηση πλοήγησης με πληκτρολόγιο στην οθόνη καλωσορίσματος | [\#64891](https://github.com/qgis/QGIS/issues/64891) | [PR \#68070](https://github.com/qgis/QGIS/pull/68070) | N/A |
| Απόκρυψη οθόνης καλωσορίσματος όταν κάνετε κλικ σε νέο έργο | Μη αναφερόμενο | [PR \#68071](https://github.com/qgis/QGIS/pull/68071) | N/A |
| Η προσθήκη επιπέδου με προσαρμοσμένο QgsRasterDataProvider προκαλεί κατάρρευση του QGIS | [\#59284](https://github.com/qgis/QGIS/issues/59284) | [PR \#68101](https://github.com/qgis/QGIS/pull/68101) | Όχι |
| Το δέντρο επιπέδων του Elevation Profile: το επίπεδο drag&drop εμφανίζεται δύο φορές | [\#64957](https://github.com/qgis/QGIS/issues/64957) | [PR \#68104](https://github.com/qgis/QGIS/pull/68104) | Όχι |
| Διόρθωση ανάγνωσης εκτός ορίων στην υλοποίηση levenshtein | Μη αναφερόμενο | [PR \#68130](https://github.com/qgis/QGIS/pull/68130) | [PR \#68199](https://github.com/qgis/QGIS/pull/68199) |
| Σελίδα καλωσορίσματος: Αδυναμία ανοίγματος κενού έργου όταν το QGIS εκκινείται με το πρόσφατο έργο ως προεπιλογή | [\#68121](https://github.com/qgis/QGIS/issues/68121) | [PR \#68139](https://github.com/qgis/QGIS/pull/68139) | N/A |
| Assert hit κατά την ακύρωση διαγραφής ενός χαρακτηριστικού που χρησιμοποιείται για ταξινόμηση | [\#68157](https://github.com/qgis/QGIS/issues/68157) | [PR \#68158](https://github.com/qgis/QGIS/pull/68158) | Όχι |
| Τα προεπιλεγμένα στυλ δεν είναι διαθέσιμα | [\#68160](https://github.com/qgis/QGIS/issues/68160) | [PR \#68164](https://github.com/qgis/QGIS/pull/68164) | N/A |
| Προεπιλογή http/https/ftp κατά την προσθήκη δεδομένων χρησιμοποιώντας πρωτόκολλο | Μη αναφερόμενο | [PR \#68167](https://github.com/qgis/QGIS/pull/68167) | Όχι |
| .slpk πλέγματα I3S δεν λειτουργούν με το QGIS4 | [\#66100](https://github.com/qgis/QGIS/issues/66100) | [PR \#68185](https://github.com/qgis/QGIS/pull/68185) | Όχι |
| Διόρθωση απόδοσης επιπέδων I3S όπου ορίζεται το i3s-scale_x/y | [\#66100](https://github.com/qgis/QGIS/issues/66100) | [PR \#68187](https://github.com/qgis/QGIS/pull/68187) | Όχι |
| Διόρθωση προειδοποίησης QT για τον γονέα υπομενού | Μη αναφερόμενο | [PR \#68188](https://github.com/qgis/QGIS/pull/68188) | Όχι |
| Το φίλτρο του παρόχου CVS / delimited text file επιστρέφει μηδέν οντότητες όταν υπάρχει κενό στο όνομα στήλης | [\#68189](https://github.com/qgis/QGIS/issues/68189) | [PR \#68194](https://github.com/qgis/QGIS/pull/68194) | Όχι |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η δυνατότητα αναπτύχθηκε από [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Διορθώσεις σφαλμάτων από τον Jan Caha (Lutra Consulting)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Χειρισμός QgsInterval στις εκφράσεις για τον οδηγό PG | [\#62577](https://github.com/qgis/QGIS/issues/62577) | [PR \#68066](https://github.com/qgis/QGIS/pull/68066) |  |
| Μην εκτιμάτε το extent για TopoGeometry | [\#60593](https://github.com/qgis/QGIS/issues/60593) | [PR \#68057](https://github.com/qgis/QGIS/pull/68057) |  |
| Διόρθωση ενδεχομένως μεγάλου χρόνου φόρτωσης για schemata με έργα QGIS στην Browser | [\#66990](https://github.com/qgis/QGIS/issues/66990) | [PR \#68052](https://github.com/qgis/QGIS/pull/68052) |  |
| Ζητήματα στο 3d editing Point Cloud Widget | Μη αναφερόμενο | [PR \#68020](https://github.com/qgis/QGIS/pull/68020) |  |
| "Build virtual point cloud (VPC)" ο αλγόριθμος πρέπει να υποστηρίζει μόνο VPC και VPZ | Μη αναφερόμενο | [PR \#68005](https://github.com/qgis/QGIS/pull/68005) |  |
| Μέτρηση χαρακτηριστικών ELSE Rule based renderer | [\#27893](https://github.com/qgis/QGIS/issues/27893) | [PR \#67989](https://github.com/qgis/QGIS/pull/67989) |  |
| Προσθήκη -cwhere για gdalwarp κατά το Clipping raster χρησιμοποιώντας vector επίπεδο με Feature filter | [\#67383](https://github.com/qgis/QGIS/issues/67383) | [PR \#67928](https://github.com/qgis/QGIS/pull/67928) |  |
| gdal_connection_details_from_layer() για vsiPrefix πηγές GDAL/OGR | [\#61144](https://github.com/qgis/QGIS/issues/61144) | [PR \#67823](https://github.com/qgis/QGIS/pull/67823) |  |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η λειτουργία αναπτύχθηκε από [Jan Caha (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Διορθώσεις σφαλμάτων από τον Nyall Dawson (North Road)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Διόρθωση κατάρρευσης στο labeling | [\#68210](https://github.com/qgis/QGIS/issues/68210) | [PR \#68234](https://github.com/qgis/QGIS/pull/68234) | [PR \#68247](https://github.com/qgis/QGIS/pull/68247) |
| Διορθώνει κατάρρευση κατά την προσθήκη πεδίου σε άδειο πίνακα μέσω του πίνακα χαρακτηριστικών |  | [PR \#68146](https://github.com/qgis/QGIS/pull/68146) |  |
| Αφαίρεση μη ασφαλούς λογικής ονόματος επιπέδου postgres |  | [PR \#68145](https://github.com/qgis/QGIS/pull/68145) |  |
| Διορθώνει κατάρρευση κατά την επικόλληση στοιχείων σε νέο άδειο μοντέλο | [\#68100](https://github.com/qgis/QGIS/issues/68100) | [PR \#68143](https://github.com/qgis/QGIS/pull/68143) |  |
| Διόρθωση κατάρρευσης αν το έργο κλείσει ενώ είναι ανοιχτός διάλογος νέας οντότητας |  | [PR \#68112](https://github.com/qgis/QGIS/pull/68112) |  |
| Διόρθωση επικαλυπτόμενων widgets στο διάλογο 3d config |  | [PR \#68111](https://github.com/qgis/QGIS/pull/68111) |  |
| \[afs\] Χειρισμός ασυμφωνιών πεζοκεφαλαίων μεταξύ ονομάτων χαρακτηριστικών service level και json | [\#67979](https://github.com/qgis/QGIS/issues/67979) | [PR \#67983](https://github.com/qgis/QGIS/pull/67983) |  |
| Διόρθωση αποτυχημένων tests - Μην ενημερώνετε το έργο κατά τον ορισμό της αρχικής κατάστασης του snap widget από το έργο |  | [PR \#67956](https://github.com/qgis/QGIS/pull/67956) |  |
| Αποτροπή αναδρομής κατά την επεξεργασία στηλών |  | [PR \#67949](https://github.com/qgis/QGIS/pull/67949) |  |
| Διόρθωση παγώματος κατά την απόδοση ετικετών με τεράστιες τιμές γωνίας | [\#67885](https://github.com/qgis/QGIS/issues/67885) | [PR \#67913](https://github.com/qgis/QGIS/pull/67913) | [PR \#67948](https://github.com/qgis/QGIS/pull/67948) |
| Χρήση πιο αποδοτικού τρόπου χειρισμού της φόρτωσης παλιών έργων με font marker fix- \#67914 | [\#67901](https://github.com/qgis/QGIS/issues/67901) | [PR \#67914](https://github.com/qgis/QGIS/pull/67914) |  |
| Διόρθωση της έλλειψης μέτρησης χαρακτηριστικών στο μοντέλο μετά την ολοκλήρωση της εκτέλεσης του μοντέλου | [\#67874](https://github.com/qgis/QGIS/issues/67874) | [PR \#67896](https://github.com/qgis/QGIS/pull/67896) |  |
| Διόρθωση διαρροής αντικειμένων QCompleter - \#67894 |  | [PR \#67894](https://github.com/qgis/QGIS/pull/67894) |  |
| Επιτάχυνση εκφράσεων like |  | [PR \#67871](https://github.com/qgis/QGIS/pull/67871) |  |
| Διόρθωση διαρροής στο QgsAttributesFormLayoutModel |  | [PR \#67870](https://github.com/qgis/QGIS/pull/67870) |  |
| Επιτάχυνση της συνάρτησης unaccent, επαναφορά της χρήσης στις αναζητήσεις |  | [PR \#67868](https://github.com/qgis/QGIS/pull/67868) |  |
| Διόρθωση ζητημάτων στο μοντέλο πίνακα χαρακτηριστικών | [\#65025](https://github.com/qgis/QGIS/issues/65025) | [PR \#67856](https://github.com/qgis/QGIS/pull/67856) |  |
| Εισαγωγή widgets για επιλογή ζώνης ώρας, QDateTime με ρητή ζώνη ώρας | [\#67496](https://github.com/qgis/QGIS/issues/67496) | [PR \#67820](https://github.com/qgis/QGIS/pull/67820) |  |
| Διόρθωση ζητημάτων επιλεκτικής μάσκας με opacity/blend modes | [\#49488](https://github.com/qgis/QGIS/issues/49488) | [PR \#67810](https://github.com/qgis/QGIS/pull/67810) |  |
| Διόρθωση μερικών μικρών διαρροών |  | [PR \#67808](https://github.com/qgis/QGIS/pull/67808) |  |
| Διόρθωση διαρροής στην ανάλυση εκφράσεων |  | [PR \#67806](https://github.com/qgis/QGIS/pull/67806) |  |
| Τεράστια επιτάχυνση της παράλληλης απόδοσης έργων με πολλές εκφράσεις | [\#67718](https://github.com/qgis/QGIS/issues/67718) | [PR \#67771](https://github.com/qgis/QGIS/pull/67771) |  |
| Διόρθωση διαρροής αντικειμένων χωρίς γονέα |  | [PR \#67770](https://github.com/qgis/QGIS/pull/67770) |  |
| Διόρθωση διαρροής QgsVersionInfo στην οθόνη καλωσορίσματος |  | [PR \#67677](https://github.com/qgis/QGIS/pull/67677) |  |
| Διόρθωση διαρροής thread local QSettings |  | [PR \#67676](https://github.com/qgis/QGIS/pull/67676) |  |
| Όταν αλλάζετε ένα raster σε single band psuedocolor, χρησιμοποιήστε την προεπιλεγμένη color ramp |  | [PR \#67674](https://github.com/qgis/QGIS/pull/67674) |  |
| \[mssql\] Διόρθωση χειρισμού του srid |  | [PR \#67653](https://github.com/qgis/QGIS/pull/67653) | [PR \#67673](https://github.com/qgis/QGIS/pull/67673) |
| Διόρθωση κατάρρευσης κατά την ομαδοποίηση στοιχείων διάταξης | [\#61702](https://github.com/qgis/QGIS/issues/61702) | [PR \#67661](https://github.com/qgis/QGIS/pull/67661) |  |
| Διόρθωση κατάρρευσης κατά το άνοιγμα μενού περιβάλλοντος σε μη βάση δεδομένων επίπεδα browser |  | [PR \#67658](https://github.com/qgis/QGIS/pull/67658) |  |
| Διόρθωση γονικής κατοχής παιδιών QObject map layer |  | [PR \#67656](https://github.com/qgis/QGIS/pull/67656) |  |
| \[mssql\] Διόρθωση απώλειας srid/wkbtype κατά την αρχικοποίηση | [PR \#67672](https://github.com/qgis/QGIS/pull/67672) | [PR \#67654](https://github.com/qgis/QGIS/pull/67654) |  |
| Διόρθωση έλλειψης πληροφοριών CRS στα tooltips για επίπεδα με προσαρμοσμένο CRS |  | [PR \#67652](https://github.com/qgis/QGIS/pull/67652) |  |
| Διόρθωση κατάρρευσης κατά την εναλλαγή μεταξύ raster επιπέδων που υποστηρίζουν ιστογράμματα και αυτών που δεν το υποστηρίζουν |  | [PR \#67651](https://github.com/qgis/QGIS/pull/67651) |  |
| Διόρθωση κατάρρευσης κατά την αλλαγή στυλ μέσω του style manager του dock στυλ επιπέδου |  | [PR \#67599](https://github.com/qgis/QGIS/pull/67599) |  |
| Διόρθωση καρφιτσωμένων πινάκων χαρακτηριστικών να ανοίγουν δίπλα-δίπλα, όχι με καρτέλες | [\#65633](https://github.com/qgis/QGIS/issues/65633) | [PR \#67572](https://github.com/qgis/QGIS/pull/67572) | [PR \#67644](https://github.com/qgis/QGIS/pull/67644) |
| Βεβαιωθείτε ότι τα ID επιπέδων δεν γίνονται ποτέ πολύ μεγάλα | [\#67164](https://github.com/qgis/QGIS/issues/67164) | [PR \#67570](https://github.com/qgis/QGIS/pull/67570) |  |
| Διόρθωση εξαιρέσεων κατά την εκτέλεση αλγορίθμων που παράγουν αρχεία html σε λειτουργία batch |  | [PR \#67560](https://github.com/qgis/QGIS/pull/67560) | [PR \#67567](https://github.com/qgis/QGIS/pull/67567) |
| Αφαίρεση ρύθμισης σεναρίου pre/post εκτέλεσης που δεν λειτουργεί | [\#44651](https://github.com/qgis/QGIS/issues/44651) | [PR \#67559](https://github.com/qgis/QGIS/pull/67559) | [PR \#67569](https://github.com/qgis/QGIS/pull/67569) |
| Διόρθωση εξαγωγής animation σε Movie mode από τον temporal controller |  | [PR \#67494](https://github.com/qgis/QGIS/pull/67494) |  |
| Διόρθωση χρήσης του QgsAbstractProcessingParameterWidgetWrapper μέσω PyQGIS - \#67491 | [\#67401](https://github.com/qgis/QGIS/issues/67401) | [PR \#67491](https://github.com/qgis/QGIS/pull/67491) | [PR \#67511](https://github.com/qgis/QGIS/pull/67511) |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η δυνατότητα αναπτύχθηκε από τον [Nyall Dawson (North Road)](https://north-road.com/)

{{<changelog-category-end >}}

{{<content-end >}}
