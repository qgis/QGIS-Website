---
HasBanner: false
draft: false
releaseDate: '2025-02-21'
section: έργο
sidebar: true
title: Ημερολόγιο αλλαγών για το QGIS 3.42
type: visual-changelog

---
{{<content-start >}}
# Ημερολόγιο αλλαγών για το QGIS 3.42{#changelog342 }
![](images/projects/b5beabaeef257557086b43ccdceffed3c78d8676.png)

Ημερομηνία κυκλοφορίας: 2025-02-21

Το Έργο QGIS ανακοινώνει με υπερηφάνεια την κυκλοφορία του QGIS 3.42, ένα σημαντικό βήμα μπροστά στην ανάπτυξη Συστημάτων Πληροφοριών Γεωχωρικών Δεδομένων Ελεύθερου και Ανοιχτού Κώδικα. Αυτή η κυκλοφορία βασίζεται στα στερεά θεμέλια των προηγούμενων εκδόσεων, εισάγοντας παράλληλα συναρπαστικά νέα χαρακτηριστικά και βελτιώσεις που θα εξορθολογίσουν τις ροές εργασίας και θα δώσουν τη δυνατότητα στους χρήστες στις προσπάθειές τους για χωρική ανάλυση.

Εισήχθησαν σημαντικές βελτιώσεις για χαρακτηριστικά που ξεπερνούν το παραδοσιακό πλαίσιο χάρτη, όπως διάφορες πτυχές των Προβολών Χάρτη 3D, γραφημάτων και προφίλ, καθώς και ένα νέο γραφικό στοιχείο επισκόπησης Εικονικού Νέφους Σημείων για βελτιωμένη πλοήγηση σε περίπλοκα σύνολα δεδομένων. Παρέχεται μεγαλύτερος έλεγχος για χαρτογραφικές λειτουργίες, όπως ιδιότητες επισήμανσης βασισμένες σε CSS και επεκτάσεις στο Python API, ενώ προηγμένοι τύποι δεδομένων όπως Mesh και Point Clouds είδαν επίσης το μερίδιό τους σε βελτιώσεις.

Ένα νέο σύνολο Εργαλείων Μεταδεδομένων προστέθηκε στο πλαίσιο Επεξεργασίας (μαζί με διάφορες άλλες νέες προσθήκες και βελτιώσεις), ενώ ένα νέο χαρακτηριστικό θα επιτρέπει στους χρήστες να επισημαίνουν Pixel σε δεδομένα πλέγματος. Τα εργαλεία διάταξης δεν ξεχάστηκαν, και η κονσόλα Python του QGIS έχει επίσης ένα νέο διαδραστικό χαρακτηριστικό βοήθειας με άμεση ενσωμάτωση με πηγές τεκμηρίωσης έργου για βελτιωμένη εμπειρία προγραμματιστή.

Για μια σαρωτική περιήγηση σε όλες τις νέες λειτουργίες που εισήχθησαν, μπορείτε να δείτε το [βίντεο highlight στο YouTube](https://www.youtube.com/watch?v=v6Ejov4u7xk).

[![](https://img.youtube.com/vi/v6Ejov4u7xk/0.jpg)](https://www.youtube.com/watch?v=v6Ejov4u7xk)

Το QGIS είναι μια προσπάθεια της κοινότητας και θα θέλαμε να εκφράσουμε ένα τεράστιο ευχαριστώ στους προγραμματιστές, στους τεκμηριωτές, στους ελεγκτές και στους πολλούς ανθρώπους εκεί έξω που αφιερώνουν εθελοντικά τον χρόνο και την προσπάθειά τους (ή χρηματοδοτούν ανθρώπους για να το κάνουν) για να γίνουν δυνατές αυτές οι εκδόσεις. Από την κοινότητα του QGIS, ελπίζουμε να απολαύσετε αυτή την έκδοση! Αν θέλετε να δωρίσετε χρόνο, χρήματα ή με οποιονδήποτε άλλο τρόπο να συνεισφέρετε για να καταστεί το QGIS πιο υπέροχο, περάστε από το [QGIS.ORG](https://qgis.org) και δώστε ένα χέρι βοήθειας!

Το QGIS υποστηρίζεται από δωρητές και μόνιμα μέλη. Μια τρέχουσα λίστα των δωρητών που έχουν συνεισφέρει οικονομικά στο έργο, μεγάλη ή μικρή, μπορεί να δει κανείς στη [λίστα δωρητών](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Αν θέλετε να γίνετε επίσημο μόνιμο μέλος του έργου, επισκεφτείτε τη [σελίδα μόνιμων μελών](https://qgis.org/en/site/about/sustaining_members.html) για περισσότερες λεπτομέρειες. Η χορηγία του QGIS μας βοηθά να χρηματοδοτούμε τις τακτικές συναντήσεις προγραμματιστών, να συντηρούμε την υποδομή του έργου και να χρηματοδοτούμε προσπάθειες διόρθωσης σφαλμάτων. Μια πλήρης λίστα των τρεχόντων χορηγών παρέχεται παρακάτω - ένα πολύ μεγάλο ευχαριστώ σε όλους τους χορηγούς μας!

{{<fund type="active" level="flagship" >}}

[Κάντε κλικ εδώ για να δείτε όλα τα sustaining members μας]({{< ref "/funding/membership/members.md" >}})

Το QGIS είναι ελεύθερο λογισμικό και δεν έχετε καμία υποχρέωση να πληρώσετε οτιδήποτε για να το χρησιμοποιήσετε - στην πραγματικότητα, θέλουμε να ενθαρρύνουμε ανθρώπους σε όλο τον κόσμο να το χρησιμοποιούν ανεξάρτητα από την οικονομική ή κοινωνική τους κατάσταση - πιστεύουμε ότι η ενδυνάμωση των ανθρώπων με εργαλεία χωρικής λήψης αποφάσεων θα έχει ως αποτέλεσμα μια καλύτερη κοινωνία για όλη την ανθρωπότητα.
## Σύμβολα
### Χαρακτηριστικό: Προσθήκη διαμορφώσιμου buffer έκτασης σε σύμβολα
Σε προηγούμενες εκδόσεις του QGIS, μόνο τα χαρακτηριστικά που bulun trong την έκταση του καμβά λαμβάνονταν υπόψη για απόδοση υπό ορισμένες συνθήκες.

Αυτό θα προκαλούσε ζητήματα με ορισμένες συμبوλογίες, ειδικά κατά τη χρήση περίπλοκων γεννητόρων γεωμετρίας, καθώς οι χρήστες δεν θα έβλεπαν χαρακτηριστικά όπου το αποδοθέν σύμβολο μπορεί να εμφανιζόταν εντός του καμβά αλλά το υποκείμενο χαρακτηριστικό δεν bulun trong.

Για παράδειγμα, αν χρησιμοποιείτε ένα χαρακτηριστικό σημείου για να δημιουργήσετε ένα πολύγωνο buffer όπως `buffer(@geometry, 7)`, το buffer δεν θα αποδιδόταν αν το σημείο δεν bulun trong στην έκταση του καμβά.

Μια νέα επιλογή διαμόρφωσης για σύμβολα επιτρέπει ένα buffer της έκτασης του καμβά να περιβάλλει αυτά τα επιπλέον χαρακτηριστικά εντός των ορισμένων από τον χρήστη περιορισμών και να ισορροπεί την απόδοση με τις απαιτήσεις περίπλοκης οπτικοποίησης δεδομένων.

![](images/entries/bf954ba6632135c099f5e5d7f8db594e19dc01a2.png)

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Εθνική Υπηρεσία Γεωδεσίας της Φινλανδίας.

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Juho Ervasti](https://github.com/JuhoErvasti)
## Ετικετοποίηση
### Χαρακτηριστικό: Επισήμανση πλέγματος
Το QGIS επιτρέπει τώρα την επισήμανση pixel πλέγματος με την τιμή που λαμβάνεται από μια ζώνη πλέγματος. Οι ετικέτες καταχωρούνται με την μηχανή επισήμανσης, και έτσι θα συμμετάσχουν στην επίλυση συγκρούσεων επισήμανσης και την αποφυγή επικάλυψης. Οι επιλογές περιλαμβάνουν:
- Επιλογή ζώνης από την οποία λαμβάνονται οι τιμές
- Χρήση QgsNumericFormat για προσαρμογή της μορφής αριθμού για τις ετικέτες
- Χρησιμοποιεί renderer κειμένου, οπότε υποστηρίζει buffers, σκιές κ.λπ.
- Προτεραιότητα ετικέτας
- Ορατότητα εξαρτώμενη από κλίμακα
- Προαιρετική ορατότητα εξαρτώμενη από το μέγεθος pixel, π.χ. εμφάνιση μόνο όταν τα pixels είναι &gt; 4mm σε μέγεθος
- Έλεγχος δείκτη Z, λειτουργία αποφυγής επικάλυψης
- Επιλογή εμφάνισης τιμών επανδειγματοληψίας σε γειτονικά pixels

![](images/entries/0ac302054a6a0e64bc140f4e7ebd403f0894a634.png)

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από το Canton de Neuchâtel

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Προσαρμοσμένες αποστάσεις tab για ετικέτες
Επιτρέπει τον ορισμό μιας λίστας προσαρμοσμένων αποστάσεων tab stop σε ετικέτες, αντί για μια ενιαία απόσταση. Αυτό επιτρέπει τη χρήση διαφορετικών κατωφλίων μεταξύ διακοπών.

![](images/entries/fb24a7593018d5732f9e3b64a68912e38d431dd3.png)

Αυτή η δυνατότητα χρηματοδοτήθηκε από City of Freiburg im Breisgau

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Υποστήριξη CSS background property σε ετικέτες/text renderer
Το QGIS υποστηρίζει τώρα τις ιδιότητες CSS background-color και background-image όταν χρησιμοποιούνται με HTML ετικέτες.
- Τα παρασκήνια υποστηρίζονται για block στοιχεία (π.χ. `<div>`) ή inline στοιχεία (π.χ. `<span>`)
- Για εικόνες, το CSS πρέπει να μορφοποιηθεί ως background-image: url(xx). Υποστηρίζει τοπικές διαδρομές αρχείων, συνδέσμους http ή ενσωματωμένο περιεχόμενο base64
- Τα παρασκήνια δεν υποστηρίζονται για καμπύλο κείμενο
- Τα HTML παρασκήνια αποδίδονται πάντα πάνω από οποιοδήποτε σχήμα παρασκηνίου για την ετικέτα, και κάτω από drop shadows/buffers

Αυτή η δυνατότητα χρηματοδοτήθηκε από City of Freiburg im Breisgau

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Υποστήριξη CSS margins για block στοιχεία σε HTML ετικέτες
Το QGIS έχει προσθέσει υποστήριξη για ιδιότητες CSS margin σε block στοιχεία στο text renderer. Συγκεκριμένα:
- Αυτό είναι διαθέσιμο μόνο για block-type στοιχεία, π.χ. DIV, P, H1-H6.
- Τα Margins ΔΕΝ είναι διαθέσιμα για spans ή άλλο μη-block περιεχόμενο (λόγω περιορισμών Qt)
- Τα Margins μπορούν να οριστούν μόνο σε μονάδες pt
- Τα Margins μπορούν να οριστούν είτε μέσω "margin-left: 5pt; margin-right: 10pt" κ.λπ., ή "margin: 5pt 0pt 10pt 0pt"
- Αρνητικά margins υποστηρίζονται για το κάτω margin ΜΟΝΟ (λόγω περιορισμών Qt)

Αυτή η δυνατότητα χρηματοδοτήθηκε από City of Freiburg im Breisgau

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Υποστήριξη CSS line-height σε HTML ετικέτες
Το QGIS έχει προσθέσει υποστήριξη για την ιδιότητα CSS line-height σε HTML μορφοποιημένες ετικέτες.

Υποστηρίζει line-height είτε σε points είτε σε percent, π.χ. "line-height: 40pt" ή "line-height: 40%"

Αυτή η δυνατότητα χρηματοδοτήθηκε από City of Freiburg im Breisgau

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
## Πλέγμα
### Χαρακτηριστικό: Mesh Render Extent Settings
Η ρύθμιση renderer για το Mesh περιλαμβάνει τώρα μια επιλογή για τον ορισμό των ορίων Min/Max του renderer Color Ramp με βάση την τρέχουσα έκταση του καμβά. Αυτό μπορεί να κλειδωθεί σε μια συγκεκριμένη περίπτωση καμβά ή να αλλάξει με βάση τον ενεργό καμβά χρησιμοποιώντας τις ίδιες συμπεριφορές απόδοσης όπως τα στρώματα πλέγματος.

![](images/entries/36f92b26c173dbaddf798eb572e795a1759b2b5e)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
### Χαρακτηριστικό: Βελτίωση Delaunay στην επεξεργασία Mesh
Η επεξεργασία Mesh περιλαμβάνει τώρα μια νέα επιλογή βελτίωσης Delaunay. Όταν προσθέτετε μια κορυφή σε μια έδρα mesh, αυτό το χαρακτηριστικό επιτρέπει την αυτόματη βελτίωση των γειτονικών τριγωνικών εδρών. Ο αλγόριθμος ελέγχει αν οι ακμές αυτών των γειτονικών εδρών πληρούν την συνθήκη Delaunay, και αν όχι, αναστρέφει αυτόματα τις ακμές για να βελτιώσει την ποιότητα του mesh.

![](images/entries/80bfb4d962708d894f5ae8735a8cf19d5de14dad.gif)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
### Χαρακτηριστικό: Έλεγχοι ομάδας συνόλου δεδομένων για στρώματα mesh
Τα στρώματα mesh προσφέρουν τώρα πιο ευέλικτη διαχείριση ομάδων συνόλων δεδομένων. Οι χρήστες μπορούν να προσθέσουν ομάδες συνόλων δεδομένων με το ίδιο όνομα (αν και όχι από το ίδιο URI) σε ένα στρώμα mesh. Για να αποφευχθεί σύγχυση, αυτά τα διπλά ονόματα θα προστεθούν αυτόματα με έναν αριθμό (π.χ., "Original Name\_1").

Επιπλέον, οι χρήστες μπορούν τώρα να αφαιρέσουν ομάδες συνόλων δεδομένων από ένα στρώμα mesh, ωστόσο, μόνο οι προστεθείσες ομάδες συνόλων δεδομένων (αυτές που δεν σχετίζονται με το αρχικό αρχείο πηγής mesh) μπορούν να αφαιρεθούν, αποτρέποντας την τυχαία διαγραφή βασικών δεδομένων.

![](images/entries/dc92e7714bf34361837b67c23cd3faf1ea5bb797)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
### Χαρακτηριστικό: Ενέργειες επιλογής mesh
Δύο νέες ενέργειες έχουν προστεθεί για την επιλογή κορυφών σε στρώματα Mesh, συγκεκριμένα:
- επιλογή απομονωμένων κορυφών που δεν αποτελούν μέρος καμίας έδρας
- επιλογή όλων των κορυφών από στρώμα mesh

Αυτό δίνει στους χρήστες περισσότερο έλεγχο στα κριτήρια επιλογής συγκεκριμένων κορυφών.

![](images/entries/537402aa2d62c6db821d0f6eea457785adfbfc86)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
### Χαρακτηριστικό: Λειτουργίες ανάθεσης υψομέτρου για προστεθείσες κορυφές mesh
Το εργαλείο "Digitize Mesh Element" έχει ένα επιπλέον μενού που επιτρέπει στους χρήστες να επιλέξουν ποια μέθοδο να χρησιμοποιήσουν για την ανάθεση τιμών Z σε νεοδημιουργημένες κορυφές. Οι νέες επιλογές περιλαμβάνουν:
- Προτίμηση Mesh, μετά Z Widget (παρεμβάλλει την τιμή z από το mesh αν μια κορυφή είναι μέσα σε έδρα mesh, διαφορετικά χρησιμοποιεί την τιμή Z widget)
- Προτίμηση Mesh, μετά Terrain (παρεμβάλλει την τιμή z από το mesh αν μια κορυφή είναι μέσα σε έδρα mesh, διαφορετικά χρησιμοποιεί την τιμή terrain)
- Project Terrain (χρησιμοποιεί πάντα την τιμή Z terrain του έργου)
- Z Widget (πάντα λαμβάνει τιμές Z από το widget)

Το πάνελ "Transform Mesh Vertices" έχει επίσης ένα νέο κουμπί που επιτρέπει στους χρήστες να ορίσουν την τιμή Z των επιλεγμένων κορυφών από συμπερασμένες τιμές με βάση τις ρυθμίσεις terrain του έργου.

![](images/entries/134e4b88cb478ff8c1d72fc1eb35cf873e416ab4.png)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
## Δυνατότητες 3D
### Χαρακτηριστικό: Debug widget για προβολές 3D
 Ένα νέο debug side panel για Προβολές Χάρτη 3D μετακινεί όλες τις σχετικές ρυθμίσεις debug σε μια ενιαία τοποθεσία.

![](images/entries/b676f80f03eeac81a44dd5d95c21a1dd1d968d42)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Matej Bagar](https://github.com/Withalion)
## Νέφη σημείων
### Χαρακτηριστικό: Επισκοπήσεις εικονικού νέφους σημείων σε 2D
Η προεπιλεγμένη συμπεριφορά απόδοσης VPC έχει αλλάξει ώστε να αποδίδεται μια επισκόπηση όταν υπάρχει και εναλλακτικά εκτάσεις όταν ζουμάρετε έξω. Η διαμόρφωση στρώματος μέσω του πάνελ στυλ παρέχει προηγμένο έλεγχο στην προτιμώμενη συμπεριφορά του χρήστη, επιτρέποντας στους χρήστες να εναλλάσσονται απρόσκοπτα μεταξύ απόδοσης μόνο εκτάσεων, μόνο επισκόπησης, ή ενός συνδυασμού των δύο.

![](images/entries/76df45b4beff919f1428f39e13370c5bd48facb1.png)

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Klimadatastyrelsen

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Matej Bagar](https://github.com/Withalion)
## Διατάξεις Εκτύπωσης
### Χαρακτηριστικό: Διπλό κlick σε χερούλι mouse για ετικέτα διάταξης αλλάζει μέγεθος για να ταιριάζει στο κείμενο
Το διπλό κlick σε ένα χερούλι θα αυτό-μεγεθύνει την ετικέτα για να ταιριάζει ακριβώς μέσα στο περιεχόμενο κείμενο (μεγαλώνοντας ή μικραίνοντας όπως χρειάζεται). Η αντίθετη πλευρά της ετικέτας θα παραμείνει σταθερή στη θέση της ώστε, για παράδειγμα, το διπλό κlick στο χερούλι κάτω δεξιά να προκαλέσει την μετακίνηση της γωνίας κάτω δεξιά της ετικέτας.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Ενέργεια στο διπλό κlick στοιχείου διάταξης
Το QGIS API έχει επεκταθεί για να προσθέσει ένα event στα στοιχεία Διάταξης Εκτύπωσης που κάνουν διπλό κlick, επιτρέποντας πιο προηγμένες λειτουργίες να εισαχθούν στο μέλλον (π.χ. διπλό κlick για επεξεργασία ενός στοιχείου).

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Χαρακτηριστικό: Διάταξη καλύτερη δημιουργία στοιχείου node
Όταν ψηφιοποιείτε σχήματα με εργαλεία διάταξης, η συμπεριφορά έχει τροποποιηθεί για να ευθυγραμμίζεται καλύτερα με την υπάρχουσα εμπειρία χρήστη στα εργαλεία ψηφιοποίησης, η οποία επιτρέπει στους χρήστες τη δυνατότητα να αφαιρούν λανθασμένα καταγεγραμμένες κορυφές στα σχήματά τους.

![](images/entries/65a754c47bc5d678e9716fc168d3802a96b04a2e.gif)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Χαρακτηριστικό: Εφαρμογή μεγέθους σελίδας διάταξης σε όλες τις σελίδες
Ένα νέο κουμπί "Εφαρμογή σε όλες τις σελίδες" έχει προστεθεί στο πάνελ Ιδιοτήτων Σελίδας για πολυ-σέλιδες διατάξεις ώστε οι χρήστες να μπορούν να κάνουν αλλαγές σε περίπλοκες ιδιότητες διάταξης πιο αποδοτικά.

![](images/entries/17edee9a6187866ed824fe92134f088e32327056)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Χαρακτηριστικό: Νέα παράμετρος ποιότητας για εξαγωγές JPG διάταξης
Μια νέα παράμετρος ποιότητας έχει προστεθεί στις επιλογές εξαγωγής εικόνας JPEG/JPG εντός διατάξεων εκτύπωσης για να δοθεί στους χρήστες περισσότερος έλεγχος των επιλογών εξαγωγής τους.

![](images/entries/ddc1fa979771c938ec22dabcadefda2cd79aa96b)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Ψηφιοποίηση
### Χαρακτηριστικό: Επισημάνση επιπέδου Trim/Extend τομής
Το στυλ και η συμπεριφορά για τη λειτουργία Trim/Extend έχουν τροποποιηθεί για να ευθυγραμμίζονται πιο στενά με το UX των εργαλείων Προηγμένης Ψηφιοποίησης ώστε τα όρια γεωμετρίας να απεικονίζονται πιο καθαρά οπτικά στους χρήστες.

![](images/entries/afff864bb555fcfba93b700cf4f63c7e2eb65390)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Διαχείριση Δεδομένων
### Χαρακτηριστικό: Ενεργοποίηση snapping στο Georeferencer
Το πάνελ προηγμένης ψηφιοποίησης και οι επιλογές snapping έχουν προστεθεί στο interface του georeferencer για να δοθεί στους χρήστες περισσότερος έλεγχος στα σημεία αναφοράς κατά την ευθυγράμμιση συνόλων δεδομένων.

![](images/entries/5d2403406b6bf2644f6ba0d60a77364dc80b4c7b.png)

Αυτή η δυνατότητα αναπτύχθηκε από [Denis Rouzaud](https://github.com/3nids)
### Χαρακτηριστικό: Βελτιώσεις Data Source Manager STAC
Βασιζόμενοι στις δυνατότητες STAC Client που εισήχθησαν στο QGIS 3.40 ως μέρος του [QEP\#300](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/300), ο πελάτης QGIS STAC υποστηρίζει τώρα επιπλέον λειτουργίες περιλαμβανομένων:
- Λειτουργία αναζήτησης STAC Catalog εντός του Data Source Manager
- Προηγμένο φιλτράρισμα για τα επιστρεφόμενα αποτελέσματα
- Εμφάνιση ή απόκρυψη footprints των αντικειμένων αποτελεσμάτων αναζήτησης στον καμβά χάρτη
- Επισημάνση του footprint του επιλεγμένου αντικειμένου

![](images/entries/86d59b6e6bbcafcd505cc6301d26f55b295566db)

Αυτή η λειτουργία αναπτύχθηκε από τον [Stefanos Natsis](https://github.com/uclaros)
## Φόρμες και widgets
### Χαρακτηριστικό: Πρόσθετες επιλογές ταξινόμησης στο widget value relation
Το widget value relation περιλαμβάνει τώρα μερικές νέες επιλογές ταξινόμησης, περιλαμβανομένων:
- αντίστροφη σειρά
- ταξινόμηση κατά συγκεκριμένο πεδίο

![](images/entries/ea40b733da3f998b83590ce985986cf8438fe2d7)

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από το Consorzio della Bonifica Renana

Αυτή η λειτουργία αναπτύχθηκε από τον [Alessandro Pasotti](https://github.com/elpaso)
### Χαρακτηριστικό: Αντιγραφή και επικόλληση διαμόρφωσης widget κατά το σχεδιασμό φορμών
Ένα context menu έχει προστεθεί στο πάνελ `Available Widgets` στο διάλογο ιδιοτήτων vector layer, επιτρέποντας στους χρήστες να αντιγράψουν & να επικολλήσουν διαμορφώσεις widget μεταξύ πεδίων του ίδιου στρώματος, μεταξύ πεδίων από διαφορετικά στρώματα στο έργο QGIS, ή μεταξύ πεδίων από στρώματα σε διαφορετικές περιπτώσεις QGIS.

![Αντιγραφή και επικόλληση context menu](images/entries/copy_paste_widget_configuration)

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ville de Pully (Ελβετία)

Αυτή η δυνατότητα αναπτύχθηκε από [Germán Carrillo](https://github.com/gacarrillor)
## Επεξεργασία
### Χαρακτηριστικό: Εργαλεία μεταδεδομένων Processing
Νέοι εγγενείς αλγόριθμοι έχουν προστεθεί στο processing toolbox για καλύτερο χειρισμό των μεταδεδομένων στρώματος.
- Αντιγραφή μεταδεδομένων στρώματος για αντιγραφή μεταδεδομένων από ένα εισερχόμενο στρώμα σε ένα στόχο στρώμα
- Εφαρμογή μεταδεδομένων στρώματος για ορισμό μεταδεδομένων στρώματος από ένα αρχείο QMD
- Εξαγωγή μεταδεδομένων στρώματος για εξαγωγή μεταδεδομένων στρώματος σε ένα αρχείο QMD
- Προσθήκη ιστορικού μεταδεδομένων για προσθήκη μιας νέας εγγραφής ιστορικού στις υπάρχουσες εγγραφές που ορίστηκαν για ένα στρώμα
- Ενημέρωση μεταδεδομένων στρώματος για αντιγραφή μη-κενών πεδίων μεταδεδομένων από το εισερχόμενο στρώμα σε ένα στόχο στρώμα και διατήρηση κενών πεδίων από το εισερχόμενο αμετάβλητα στον στόχο
- Ορισμός πεδίων μεταδεδομένων για ορισμό απλών πεδίων μεταδεδομένων (identifier, parent identifier, title, type, encoding, language, CRS, abstract, fees)

![](images/entries/a61da0150028588dafa6e2fb98c0f71d628bdd29.png)

Αυτή η λειτουργία αναπτύχθηκε από [Alexander Bruy](https://github.com/alexbruy)
### Χαρακτηριστικό: Περιεχόμενο hover βασισμένο σε έκφραση σε Scatterplots
Νέες επιλογές για τον αλγόριθμο processing scatterplot του Vector layer επιτρέπουν στους χρήστες να προσθέσουν προαιρετικά κείμενο που εμφανίζεται στο hover χρησιμοποιώντας εκφράσεις QGIS.

![](images/entries/43b93ee8f5a7632654207f5d31345ea9a66ec538)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Florian Neukirchen](https://github.com/florianneukirchen)
### Χαρακτηριστικό: Προσθήκη επιλογής για inclusion των ιδιοτήτων 'layer' και 'path' στο εργαλείο Merge Vector Layers
Ένα νέο checkbox option έχει προστεθεί στο εργαλείο processing Merge Vector Layers. Αυτή η επιλογή επιτρέπει στους χρήστες να επιλέξουν αν θα inclusion τις ιδιότητες layer και path από τα μεμονωμένα εισερχόμενα vector layers στο resulting merged layer. Από προεπιλογή, αυτή η επιλογή είναι ενεργοποιημένη για διατήρηση backward compatibility.

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Nass](https://github.com/lanckmann)
### Χαρακτηριστικό: Μετακίνηση Geometry Checker στα εργαλεία processing
Ευθυγραμμιζόμενοι με τους στόχους του [QEP\#236](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/236), ο οποίος επιδιώκει να ευθυγραμμίσει και να ενοποιήσει όλες τις μεθόδους επαλήθευσης/επικύρωσης γεωμετρίας και τοπολογίας, ο Geometry Checker έχει τώρα ενσωματωθεί στο QGIS Processing Toolbox.

Αυτοί οι αλγόριθμοι έχουν προστεθεί αντίστοιχα στις κατηγορίες "Check Geometry" και "Fix Geometry", και κάθε αλγόριθμος διατηρεί μια συνεπή εμπειρία έχοντας ένα εισερχόμενο στρώμα και δύο εξαγόμενα στρώματα.

Για αλγόριθμους check processing, τα αποτελέσματα είναι:
- ένα στρώμα του ίδιου τύπου με το εισερχόμενο στρώμα με μόνο λανθασμένες γεωμετρίες
- ένα point layer με τις θέσεις σφαλμάτων και τις πληροφορίες (feature id, part, και vertex number, κ.λπ.)

Για αλγόριθμους fix processing, τα αποτελέσματα είναι:
- ένα διορθωμένο στρώμα του ίδιου τύπου με το εισερχόμενο στρώμα με διορθωμένα χαρακτηριστικά σύμφωνα με την επιλεγμένη μέθοδο
- ένα point layer με τις θέσεις σφαλμάτων και μια αναφορά για τη διόρθωση (διορθώθηκε ή όχι, και ένα μήνυμα για το επεξεργασμένο χαρακτηριστικό)

![](images/entries/f1b235d2feb5b4fe396603fc0f0bbc039f9321fd.png)

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από το QGIS (Grant OpenSource 2023) και την Oslandia

Αυτή η δυνατότητα αναπτύχθηκε από [Jacky Volpes](https://github.com/Djedouas)
### Χαρακτηριστικό: Προσθήκη τίτλου, τίτλων αξόνων, και λογαριθμικών αξόνων στα γραφήματα
Οι αλγόριθμοι γραφημάτων στην ενότητα "Plots" των Processing Tools έχουν επεκταθεί με νέες λειτουργίες.

Οι αλγόριθμοι Scatterplot, Barplot, και Boxplot επιτρέπουν τώρα τον ορισμό τίτλων γραφημάτων καθώς και τίτλων αξόνων ως προαιρετικές παραμέτρους, Αν οι τίτλοι αξόνων είναι κενοί, το όνομα του πεδίου χρησιμοποιείται ως τίτλος άξονα από προεπιλογή.

Αν εισαχθεί ένα ενιαίο κενό διάστημα, ο τίτλος άξονα δεν εμφανίζεται (αποκαθιστώντας την τρέχουσα συμπεριφορά).

Τα Scatterplots υποστηρίζουν τώρα επίσης τη χρήση λογαριθμικών κλιμάκων σε οποιονδήποτε άξονα.

![](images/entries/5c84aa9c7e5fc0f4dcf6ba72b6f721a10380777a)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Florian Neukirchen](https://github.com/florianneukirchen)
### Χαρακτηριστικό: Αλγόριθμος raster zonal min/max
Ένας νέος αλγόριθμος έχει προστεθεί που εξάγει point features που αντιστοιχούν στις ελάχιστες και μέγιστες τιμές pixel που περιέχονται εντός ζωνών πολυγώνων.

Η έξοδος θα περιέχει ένα point feature για το ελάχιστο και ένα για το μέγιστο raster value για κάθε μεμονωμένο zonal feature από ένα polygon layer.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Αλγόριθμος εξαγωγής min/max pixel από raster
Ένας νέος αλγόριθμος έχει προστεθεί που εξάγει extrema (ελάχιστες και μέγιστες) τιμές από μια δοθείσα ζώνη του εισερχόμενου raster layer.

Η έξοδος είναι ένα vector layer που περιέχει point features για τα επιλεγμένα extrema, στο κέντρο του συσχετισμένου pixel.

Αν πολλαπλά pixels στο raster μοιράζονται την ελάχιστη ή μέγιστη τιμή, τότε μόνο ένα από αυτά τα pixels θα inclusion στην έξοδο.

Ο αλγόριθμος χρησιμοποιεί raster iterator για να παραμείνει αποδοτικός σε τεράστια rasters, και δεν απαιτεί την ανάγνωση ολόκληρου του raster στη μνήμη

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Νέος αλγόριθμος για δημιουργία εικόνων προφίλ υψομέτρου
Ένας νέος processing αλγόριθμος έχει δημιουργηθεί που επιτρέπει στους χρήστες να δημιουργήσουν εικόνες προφίλ υψομέτρου. Αυτό μπορεί να χρησιμοποιηθεί αποτελεσματικά εντός μοντέλων και θα επιτρέπει στους χρήστες να εξάγουν αποδοτικά προφίλ υψομέτρου για πολλαπλές καμπύλες.

![](images/entries/e1ed046394798d715f1f08a00bc0233668b860b9)

Αυτή η δυνατότητα αναπτύχθηκε από [Mathieu Pellerin](https://github.com/nirvn)
### Χαρακτηριστικό: Νέο Mesh: Surface to Polygon Algorithm
Ένας νέος processing αλγόριθμος έχει προστεθεί για datasets Mesh που εξάγει μια επιφάνεια του mesh σε ένα MultiPolygon output.

![](images/entries/9c057e645861d7ac5f6e83128845095e60c9cf35)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
## Γραφήματα προφίλ
### Χαρακτηριστικό: Εισαγωγή προσαρμοσμένης ανοχής για vector layers
Οι χρήστες μπορούν να ορίσουν μια προσαρμοσμένη ανοχή προσθέτοντας μια ιδιότητα `custom tolerance` στις ιδιότητες elevation του layer. Όταν οριστεί, αυτό θα παρακάμψει την глобальную παράμετρο ανοχής που ορίζεται στο elevation profile widget.

![](images/entries/235450d3d9a4e73de42c567c3fc7120b31b5185f)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jean Felder](https://github.com/ptitjano)
## Πάροχοι δεδομένων
### Χαρακτηριστικό: Εκτέλεση SQL από context menu layer
Οι χρήστες μπορούν τώρα να εκτελέσουν SQL απευθείας σε υποστηριζόμενα layers από μέσα στο projects table of contents.

![](images/entries/17dd1deefc986be713c4c6b007ed345dbde449d2)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jürgen Fischer](https://github.com/jef-n)
### Χαρακτηριστικό: Postgres raster provider - αποθήκευση raster style db
Αυτό το PR επιτρέπει την αποθήκευση raster styles σε PostGIS database.

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ocean Winds.

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
### Χαρακτηριστικό: PostgreSQL/PostGIS data provider - απόκρυψη raster overviews
Προσθέτει επιλογή στο PostGIS Connection να μην απαριθμεί raster overview tables από τον Browser. Η λίστα των raster overviews tables λαμβάνεται από την PostGIS view raster_overviews.

![](images/entries/401532722-4fab3810-07d9-453e-beb0-9efe1e397bfd)

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ocean Winds.

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
## Πρόσθετα
### Db manager table comment multiline
Κάνει table comments στο DB Manager multiline (μετατρέποντας το αρχικό QLineEdit σε QTextEdit)). Διορθώνει επίσης ένα μικρό σφάλμα, όπου το comment δεν ενημερώθηκε σωστά στο δεύτερο άνοιγμα του παραθύρου "Table properties".

![](images/entries/395182951-bffa7117-bc19-41a6-952a-adc0ed6187ae)

![](images/entries/395182959-9b082901-56a7-4465-ba46-d1c6c10b896a)

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ocean Winds.

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
## Προγραμματιστικότητα
### Χαρακτηριστικό: Εμφάνιση της κλάσης QgsGeos στο PyQGIS
GEOS-ειδική functionality που δεν εμφανίζεται μέσω της base QgsGeometryEngine κλάσης είναι τώρα άμεσα προσβάσιμη μέσω της νέας κλάσης QgsGeos.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Κάντε τιμές Z και M προσβάσιμες μέσω QgsGeometry.as\_numpy()
Σε προηγούμενες εκδόσεις του QGIS, η μέθοδος `QgsGeometry.as_numpy()` θα επέστρεφε συντεταγμένες με τιμές XY only.

Σε αυτή την έκδοση `as_numpy` έχει τροποποιηθεί ώστε οι συντεταγμένες για γεωμετρίες με τιμές z και/ή m θα επέστρεφονταν ως xyz, xym, ή xyzm αντίστοιχα.

Αυτή η λειτουργία αναπτύχθηκε από [Till Frankenbach](https://github.com/merydian)
### Χαρακτηριστικό: Python console interactive help
Όταν πατάτε F1 εντός της Python Console, το QGIS θα ανοίξει αυτόματα τη σελίδα API που ταιριάζει με:
- επιλεγμένο κείμενο αν υπάρχει Ή
- λέξη στη θέση του ποντικιού (αν είναι ενεργοποιημένο στις ρυθμίσεις, δείτε παρακάτω) Ή
- λέξη στη θέση του δρομέα κειμένου

Η τεκμηρίωση θα ανοίξει εντός της νέας ενότητας τεκμηρίωσης που έχει προστεθεί στο πάνελ Debugging and Development tools ώστε οι προγραμματιστές να έχουν εύκολη πρόσβαση στην τεκμηρίωση API για τρέχοντα code objects απευθείας εντός της εφαρμογής.

Επιπλέον ρυθμίσεις QGIS έχουν επίσης προστεθεί ώστε οι προγραμματιστές να μπορούν να τροποποιήσουν πιο εύκολα αυτή τη συμπεριφορά για να ταιριάζει στη ροή εργασίας τους.

![](images/entries/e5590d57719aa11a7cdefd0014fa56ea830c535c.png)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Αξιοσημείωτες διορθώσεις
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Even Rouault (Spatialys)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.40 backport commit (GitHub) |
| --- | --- | --- | --- |
| Να inclusion επιπλέον πεδία στα credentials Cloud Storage Connection (ή ίσως gdal credentials ευρύτερα) | [#60174](https://github.com/qgis/QGIS/issues/60174) | [GDAL PR 11699](https://github.com/OSGeo/gdal/pull/11699) | N/A |
| Προσθήκη μεθόδου geometryColumnName() για WFS και OAPIF providers | [#60055](https://github.com/qgis/QGIS/issues/60055) | [PR #60191](https://github.com/qgis/QGIS/pull/60191) | N/A |
| OAPIF: CQL layer filter expression is not used in request | [#60092](https://github.com/qgis/QGIS/issues/60092) | Δεν είναι σφάλμα |  |
| Προσθήκη υποστήριξης για export to/convert to .gpkg.zip files | [#59959](https://github.com/qgis/QGIS/issues/59959) | [PR #60202](https://github.com/qgis/QGIS/pull/60202) | N/A |
| WMS-T με τιμή χρόνου YYYY | [#60264](https://github.com/qgis/QGIS/issues/60264) | [PR #60290](https://github.com/qgis/QGIS/pull/60290) | [PR #60307](https://github.com/qgis/QGIS/pull/60307) |
| GDAL Clip Raster by Layer Mask αποτυγχάνει όταν δίνεται GeoPackage layer με διακριτικά (τόνους) στο όνομα | [#59573](https://github.com/qgis/QGIS/issues/59573) | Επιφανειακή έρευνα |  |
| webconnections xml είναι άκυρο λόγω έλλειψης namespace prefix | [#60242](https://github.com/qgis/QGIS/issues/60242) | [PR #60293](https://github.com/qgis/QGIS/pull/60293) | [PR #60353](https://github.com/qgis/QGIS/pull/60353) |
| Μη υποστηριζόμενη Data Source ' προσθήκη GDAL AWS S3 raster layers με επιλογές credentials | [#60288](https://github.com/qgis/QGIS/issues/60288) | [GDAL Commit 4d2e65347ee0207328b14753ee2ea5628ced7d17](https://github.com/OSGeo/gdal/commit/4d2e65347ee0207328b14753ee2ea5628ced7d17) | N/A |
| Δημιουργία shapefile layer: επιτρέψτε τη δημιουργία Bool πεδίων | [#60324](https://github.com/qgis/QGIS/issues/60324) | [PR #60327](https://github.com/qgis/QGIS/pull/60327) | [PR #60332](https://github.com/qgis/QGIS/pull/60332) |
| [cleanup] Περιορίστε τον αριθμό των hardcoded strings για τον τύπο layer αξιοποιώντας το QgsMapLayerFactory::typeToString() | Κανένα | [PR #60360](https://github.com/qgis/QGIS/pull/60360) | N/A |
| Προσθήκη Raster Layer: μην inclusion credentials στο όνομα layer | [#60292](https://github.com/qgis/QGIS/issues/60292) | [PR #60380](https://github.com/qgis/QGIS/pull/60380) | [PR #60387](https://github.com/qgis/QGIS/pull/60387) |
| QgsMapLayer::publicSource(): κάντε το να redact/remove GDAL credentials | [#60292](https://github.com/qgis/QGIS/issues/60292) | [PR #60384](https://github.com/qgis/QGIS/pull/60384) | [PR #60400](https://github.com/qgis/QGIS/pull/60400) |
| QgsLayoutExporter: αποφύγετε να εκτυπώσετε το μήνυμα σφάλματος GDAL "ERROR 6: The PNG driver does not support update access to existing datasets." | [PR #60208](https://github.com/qgis/QGIS/pull/60208) | [GDAL PR 11708](https://github.com/OSGeo/gdal/pull/11708) | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Alessandro Pasotti (QCooperative)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.40 backport commit (GitHub) |
| --- | --- | --- | --- |
| Ένα semicolon μετά από ένα custom SQL query κάνει το QGIS να δημιουργήσει ένα σπασμένο layer | [#56993](https://github.com/qgis/QGIS/issues/56993) | [PR #60209](https://github.com/qgis/QGIS/pull/60209) | [PR #60230](https://github.com/qgis/QGIS/pull/60230) |
| Ο QGIS Server δεν σέβεται το datum transformation | [#60216](https://github.com/qgis/QGIS/issues/60216) | [PR #60239](https://github.com/qgis/QGIS/pull/60239) | [PR #60302](https://github.com/qgis/QGIS/pull/60302) |
| [OGR] Διόρθωση transactional editing για GPKG/SQLite | [PR #60198](https://github.com/qgis/QGIS/pull/60198) | [PR #60198](https://github.com/qgis/QGIS/pull/60198) | Όχι |
| QGIS Server: GetFeatureInfo default tolerance μπορεί να είναι πολύ μικρή για line και point features | [#59818](https://github.com/qgis/QGIS/issues/59818) | [PR #60243](https://github.com/qgis/QGIS/pull/60243) | [PR #60259](https://github.com/qgis/QGIS/pull/60259) |
| Λείπει η Update operation για WFS layers χωρίς γεωμετρία | [#60185](https://github.com/qgis/QGIS/issues/60185) | [PR #60266](https://github.com/qgis/QGIS/pull/60266) | [PR #60271](https://github.com/qgis/QGIS/pull/60271) |
| QGIS Server OGC: Αγνοεί το "Use attribute form settings in GetFeatureInfo response" στην έξοδο GML | [#59355](https://github.com/qgis/QGIS/issues/59355) | [PR #60281](https://github.com/qgis/QGIS/pull/60281) | Όχι |
| Το πρώτο πεδίο στον attribute table καθαρίζεται στην επιλογή όταν ορίζεται Widget Type Date/Time | [#60223](https://github.com/qgis/QGIS/issues/60223) | Δεν είναι δυνατή η αναπαραγωγή | Όχι |
| Ο Data Source Manager συνδέεται σε όλες τις PostgreSQL connections κατά την εκκίνηση | [#60018](https://github.com/qgis/QGIS/issues/60018) | [PR #60319](https://github.com/qgis/QGIS/pull/60319) | [PR #60326](https://github.com/qgis/QGIS/pull/60326) |
| Virtual layer με JOIN σε PostGIS layers δεν λειτουργεί πια | [#60104](https://github.com/qgis/QGIS/issues/60104) | Δεν είναι δυνατή η αναπαραγωγή | Όχι |
| Η ενεργοποίηση OpenCL acceleration προκαλεί erratic behavior σε raster operations | [#60077](https://github.com/qgis/QGIS/issues/60077) | [PR #60339](https://github.com/qgis/QGIS/pull/60339) | [PR #60347](https://github.com/qgis/QGIS/pull/60347) |
| QGIS Server OGC: Display name δεν παρέχεται στην GetFeatureInfo json/gml response | [#59353](https://github.com/qgis/QGIS/issues/59353) | [PR #60343](https://github.com/qgis/QGIS/pull/60343) | Όχι |
| Source Multipolygon-geometry διαβάζεται ως Polygon-geometry στη μορφή MapInfo TAB | [#60396](https://github.com/qgis/QGIS/issues/60396) | [PR #60410](https://github.com/qgis/QGIS/pull/60410) | Όχι |
| Ο geometry checker δέχεται άκυρο polygon | [#60464](https://github.com/qgis/QGIS/issues/60464) | Δεν είναι δυνατή η αναπαραγωγή | Όχι |
| Labels με δεκαδικές τιμές δεν χρησιμοποιούν Locale όταν χρησιμοποιείται δεκαδικό σε text expression | [#60440](https://github.com/qgis/QGIS/issues/60440) | Δεν είμαι σίγουρος αν αυτό είναι bug, ανοιχτό για συζήτηση [PR #60479](https://github.com/qgis/QGIS/pull/60479) | Όχι |
| Νέες Connections σε OGC Services Hang σε Profiles με PostGIS Connections | [#60335](https://github.com/qgis/QGIS/issues/60335) | [PR #60495](https://github.com/qgis/QGIS/pull/60495) | TODO |
| [Regression] OGC-Features API requests δεν στέλνουν Authorization header στο v3.40.3 | [#60473](https://github.com/qgis/QGIS/issues/60473) | [PR #60511](https://github.com/qgis/QGIS/pull/60511) | TODO |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Λειτουργία: διορθώσεις σφαλμάτων από τον Julien Cabieces (Oslandia)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.40 backport commit (GitHub) |
| --- | --- | --- | --- |
| Qt6: migration script forces Qt modules που δεν καλύπτονται από qgis.PyQt | [#59351](https://github.com/qgis/QGIS/issues/59351) | [PR #60280](https://github.com/qgis/QGIS/pull/60280) | [PR #60298](https://github.com/qgis/QGIS/pull/60298) |
| Αδυναμία εκτέλεσης zip ή export σε PDF/image | [#59911](https://github.com/qgis/QGIS/issues/59911) | Δεν είναι σφάλμα | N/A |
| QgisVectorLayerEditUtils addTopologicalPoints προκαλεί overlaps | [#58350](https://github.com/qgis/QGIS/issues/58350) | Δεν είναι σφάλμα | N/A |
| Το QGIS δεν πρέπει ποτέ να poll PostGIS/WMS/WFS/etc connections εκτός αν ζητηθεί συγκεκριμένα | [#58303](https://github.com/qgis/QGIS/issues/58303) | Δεν είναι δυνατή η αναπαραγωγή | N/A |
| Το masking labels δεν λειτουργεί με rule-based labeling | [#46402](https://github.com/qgis/QGIS/issues/46402) | [PR #60325](https://github.com/qgis/QGIS/pull/60325) | [PR #60458](https://github.com/qgis/QGIS/pull/60458) |
| [Clang] Αφαιρέστε κάποια deprecated warnings | Μη αναφερόμενο | [PR #60428](https://github.com/qgis/QGIS/pull/60428) | N/A |
| Label mask σε Geopackage | [#59245](https://github.com/qgis/QGIS/issues/59245) | Δεν είναι δυνατή η αναπαραγωγή | N/A |
| Το QMS plugin crashes στο master | [#60286](https://github.com/qgis/QGIS/issues/60286) | [PR #60363](https://github.com/qgis/QGIS/pull/60363) | N/A |
| Sip deprecated annotation κάνει το QGIS να crashes | Μη αναφερθέν ζήτημα SIP | [SIP PR #67](https://github.com/Python-SIP/sip/pull/67) | N/A |
| Το masking labels δεν λειτουργεί με rule-based labeling | [#46402](https://github.com/qgis/QGIS/issues/46402) | [PR #60490](https://github.com/qgis/QGIS/pull/60490) | [PR #60509](https://github.com/qgis/QGIS/pull/60509) |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η λειτουργία αναπτύχθηκε από τον [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από την Jacky Volpes (Oslandia)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.40 backport commit (GitHub) |
| --- | --- | --- | --- |
| Rule based symbology sorting με όλα τα πεδία στο legend όταν είναι τσεκαρισμένο μόνο linked maps | [#60383](https://github.com/qgis/QGIS/issues/60383) | [PR #60536](https://github.com/qgis/QGIS/pull/60536) |  |
| Διόρθωση κακών αποτελεσμάτων overlaps με QgsRange objects και derivatives (int range, date range...) | μη αναφερόμενο | [PR #60139](https://github.com/qgis/QGIS/pull/60139) | [PR #60532](https://github.com/qgis/QGIS/pull/60532) |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από την [Jacky Volpes (Oslandia)](https://oslandia.com/en/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Nyall Dawson (North Road)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.40 backport commit (GitHub) |
| --- | --- | --- | --- |
| Διόρθωση leaks στον κώδικα φόρτωσης layer definition | μη αναφερόμενο | [PR #60650](https://github.com/qgis/QGIS/pull/60650) | σε εκκρεμότητα |
| Διόρθωση data-defined overrides που αγνοούνται στο legend text format | [#60628](https://github.com/qgis/QGIS/issues/60628) | [PR #60632](https://github.com/qgis/QGIS/pull/60632) | σε εκκρεμότητα |
| Διόρθωση normalising constant στο quartic kernel | [#60616](https://github.com/qgis/QGIS/issues/60616) | [PR #60631](https://github.com/qgis/QGIS/pull/60631) | [PR #60633](https://github.com/qgis/QGIS/pull/60633) |
| Διόρθωση λανθασμένης compilation του "field IN (...) or field NOT IN (...)" | μη αναφερόμενο | [PR #60630](https://github.com/qgis/QGIS/pull/60630) | N/A |
| Πολλές διορθώσεις memory leak | μη αναφερόμενο | [PR #60629](https://github.com/qgis/QGIS/pull/60629) | [PR #60651](https://github.com/qgis/QGIS/pull/60651) |
| [stac] Port more API to use unique_ptr | μη αναφερόμενο | [PR #60627](https://github.com/qgis/QGIS/pull/60627) | N/A |
| Διόρθωση αργής απόδοσης raster image marker | [#51273](https://github.com/qgis/QGIS/issues/51273) | [PR #60604](https://github.com/qgis/QGIS/pull/60604) | πολύ επικίνδυνο |
| Διόρθωση hang όταν project με μεγάλο αριθμό layers έχει joins σε ίδια layers | [#55026](https://github.com/qgis/QGIS/issues/55026) | [PR #60577](https://github.com/qgis/QGIS/pull/60577) | σε εκκρεμότητα |
| Διόρθωση κάποιας επιβράδυνσης app όταν πολλές queries είναι ορατές στο network/db log panel | μη αναφερόμενο | [PR #60576](https://github.com/qgis/QGIS/pull/60576) | [PR #60583](https://github.com/qgis/QGIS/pull/60583) |
| Διόρθωση render order των symbol layers για filled marker/filled line/arrow subsymbol | μη αναφερόμενο | [PR #60575](https://github.com/qgis/QGIS/pull/60575) | [PR #60613](https://github.com/qgis/QGIS/pull/60613) |
| Το σχήμα Diamond star marker δεν είναι κλειστό | μη αναφερόμενο | [PR #60574](https://github.com/qgis/QGIS/pull/60574) | [PR #60579](https://github.com/qgis/QGIS/pull/60579) |
| Διόρθωση artifacts κατά την απόδοση filled line symbol | [#59689](https://github.com/qgis/QGIS/issues/59689) | [PR #60554](https://github.com/qgis/QGIS/pull/60554) | [PR #60578](https://github.com/qgis/QGIS/pull/60578) |
| Διόρθωση checkbox search widget wrapper για boolean field types | [#60152](https://github.com/qgis/QGIS/issues/60152) | [PR #60552](https://github.com/qgis/QGIS/pull/60552) | [PR #60558](https://github.com/qgis/QGIS/pull/60558) |
| [processing] Χρησιμοποιήστε την τιμή matrix editor panel αν είναι ανοιχτό | [#60442](https://github.com/qgis/QGIS/issues/60442) | [PR #60551](https://github.com/qgis/QGIS/pull/60551) | [PR #60556](https://github.com/qgis/QGIS/pull/60556) |
| [processing] Διόρθωση exception όταν algorithm δεν έχει output layers | μη αναφερόμενο | [PR #60550](https://github.com/qgis/QGIS/pull/60550) | [PR #60560](https://github.com/qgis/QGIS/pull/60560) |
| Διόρθωση εμφάνισης συντεταγμένων status bar όταν project δεν έχει CRS | [#56954](https://github.com/qgis/QGIS/issues/56954) | [PR #60549](https://github.com/qgis/QGIS/pull/60549) | [PR #60561](https://github.com/qgis/QGIS/pull/60561) |
| Διορθώσεις για layers με compound crs | [#55173](https://github.com/qgis/QGIS/issues/55173) | [PR #60548](https://github.com/qgis/QGIS/pull/60548) | [PR #60557](https://github.com/qgis/QGIS/pull/60557) |
| [oracle] Διόρθωση προσθήκης features με null attributes | μη αναφερόμενο | [PR #60540](https://github.com/qgis/QGIS/pull/60540) | [PR #60566](https://github.com/qgis/QGIS/pull/60566) |
| [ams] Διόρθωση crash όταν layer ids δεν είναι sequential | [#60483](https://github.com/qgis/QGIS/issues/60483) | [PR #60520](https://github.com/qgis/QGIS/pull/60520) | [PR #60538](https://github.com/qgis/QGIS/pull/60538) |
| Διόρθωση επικόλλησης unsaved changes ως temporary scratch layers | [#38913](https://github.com/qgis/QGIS/issues/38913) | [PR #60474](https://github.com/qgis/QGIS/pull/60474) | πολύ επικίνδυνο |
| Πιο περιγραφικά expression parsing errors όταν function δεν βρέθηκε | μη αναφερόμενο | [PR #60472](https://github.com/qgis/QGIS/pull/60472) | [PR #60475](https://github.com/qgis/QGIS/pull/60475) |
| Fix paint effects sometimes result in aliased rendering | μη αναφερόμενο | [PR #60453](https://github.com/qgis/QGIS/pull/60453) | [PR #60468](https://github.com/qgis/QGIS/pull/60468) |
| Περισσότερες διορθώσεις για χρήση inline data για SVG content | [#60427](https://github.com/qgis/QGIS/issues/60427) | [PR #60448](https://github.com/qgis/QGIS/pull/60448) | [PR #60452](https://github.com/qgis/QGIS/pull/60452) |
| Διόρθωση potential crashes όταν layer tree insertion target group διαγράφεται | μη αναφερόμενο | [PR #60446](https://github.com/qgis/QGIS/pull/60446) | [PR #60449](https://github.com/qgis/QGIS/pull/60449) |
| Όταν αλλάζετε rect text annotation σε fixed size mode, χρησιμοποιήστε το τρέχον μέγεθος | [#59189](https://github.com/qgis/QGIS/issues/59189) | [PR #60424](https://github.com/qgis/QGIS/pull/60424) | [PR #60451](https://github.com/qgis/QGIS/pull/60451) |
| Διόρθωση crash στο text renderer κατά το wrapping με μία λέξη + μικρό rect | [#60256](https://github.com/qgis/QGIS/issues/60256) | [PR #60423](https://github.com/qgis/QGIS/pull/60423) | [PR #60450](https://github.com/qgis/QGIS/pull/60450) |
| [sensorthings] Προσφορά MultiDatastreams ως valid expansion targets | [#59531](https://github.com/qgis/QGIS/issues/59531) | [PR #60420](https://github.com/qgis/QGIS/pull/60420) | [PR #60426](https://github.com/qgis/QGIS/pull/60426) |
| [sensorthings] Διόρθωση provider δεν λειτουργεί με oauth2 config method | [#60407](https://github.com/qgis/QGIS/issues/60407) | [PR #60419](https://github.com/qgis/QGIS/pull/60419) | [PR #60425](https://github.com/qgis/QGIS/pull/60425) |
| [sensorthings] μόνο allow expansion removal από το τέλος του table | [#59532](https://github.com/qgis/QGIS/issues/59532) | [PR #60403](https://github.com/qgis/QGIS/pull/60403) | [PR #60405](https://github.com/qgis/QGIS/pull/60405) |
| [sensorthings] Αφαίρεση επιλογής για basic authentication | [#59721](https://github.com/qgis/QGIS/issues/59721) | [PR #60376](https://github.com/qgis/QGIS/pull/60376) | [PR #60421](https://github.com/qgis/QGIS/pull/60421) |
| [sensorthings] Προσφορά geometry για Datastream entities | [#59525](https://github.com/qgis/QGIS/issues/59525) | [PR #60375](https://github.com/qgis/QGIS/pull/60375) | πολύ επικίνδυνο |
| [sensorthings] Απόκρυψη proxy fields για interval fields στο filter builder | [#59528](https://github.com/qgis/QGIS/issues/59528) | [PR #60374](https://github.com/qgis/QGIS/pull/60374) | [PR #60457](https://github.com/qgis/QGIS/pull/60457) |
| [sensorthings] Προσφορά επιλογών για non-polygon geometry types για multidatastreams | [#59719](https://github.com/qgis/QGIS/issues/59719) | [PR #60373](https://github.com/qgis/QGIS/pull/60373) | πολύ επικίνδυνο |
| [sensorthings] Don't allow expansion back to base entity type | [#59722](https://github.com/qgis/QGIS/issues/59722) | [PR #60372](https://github.com/qgis/QGIS/pull/60372) | [PR #60398](https://github.com/qgis/QGIS/pull/60398) |
| Όταν ένα layer αλλάζει από non-spatial σε spatial, ενημερώστε canvas layers | [#59723](https://github.com/qgis/QGIS/issues/59723) | [PR #60371](https://github.com/qgis/QGIS/pull/60371) | πολύ επικίνδυνο |
| Βεβαιωθείτε ότι labeling solutions είναι deterministic | μη αναφερόμενο | [PR #60369](https://github.com/qgis/QGIS/pull/60369) | [PR #60388](https://github.com/qgis/QGIS/pull/60388) |
| Αφαιρέστε ένα extraneous setting του layer scope για vectors | [#60112](https://github.com/qgis/QGIS/issues/60112) | [PR #60367](https://github.com/qgis/QGIS/pull/60367) | πολύ επικίνδυνο |
| Χρησιμοποιήστε font button στα annotation widgets αντί για full text format widget | μη αναφερόμενο | [PR #60354](https://github.com/qgis/QGIS/pull/60354) | [PR #60368](https://github.com/qgis/QGIS/pull/60368) |
| Διόρθωση incorrect annotation HTML που εμφανίζεται όταν κάνετε κlick μεταξύ annotations | μη αναφερόμενο | [PR #60333](https://github.com/qgis/QGIS/pull/60333) | [PR #60365](https://github.com/qgis/QGIS/pull/60365) |
| Delegate bounding box transformation στο proj | [#59821](https://github.com/qgis/QGIS/issues/59821) | [PR #60331](https://github.com/qgis/QGIS/pull/60331) | [PR #60439](https://github.com/qgis/QGIS/pull/60439) |
| Διόρθωση logic στο pdal indexing task που σχετίζεται με progress updates | μη αναφερόμενο | [PR #60312](https://github.com/qgis/QGIS/pull/60312) | [PR #60315](https://github.com/qgis/QGIS/pull/60315) |
| Διόρθωση handling πολλαπλών consecutive tabs με HTML text rendering | [#60098](https://github.com/qgis/QGIS/issues/60098) | [PR #60299](https://github.com/qgis/QGIS/pull/60299) | [PR #60422](https://github.com/qgis/QGIS/pull/60422) |
| Explicitly block initQgis, exitQgis από το εσωτερικό της εφαρμογής | [#60025](https://github.com/qgis/QGIS/issues/60025) | [PR #60297](https://github.com/qgis/QGIS/pull/60297) | πολύ επικίνδυνο |
| Διόρθωση potential (unlikely) crash στο concave hull algorithm | [#59778](https://github.com/qgis/QGIS/issues/59778) | [PR #60296](https://github.com/qgis/QGIS/pull/60296) |  |
| Catch transform errors στο QgsWFSProvider::getCapabilities | [#60622](https://github.com/qgis/QGIS/issues/60622) | [PR #60653](https://github.com/qgis/QGIS/pull/60653) | σε εκκρεμότητα |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η δυνατότητα αναπτύχθηκε από τον [Nyall Dawson (North Road)](https://north-road.com/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Alexander Bruy (QCooperative)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.40 backport commit (GitHub) |
| --- | --- | --- | --- |
| Zonal histogram unusable results αν input raster έχει πολλά decimal places | [#30822](https://github.com/qgis/QGIS/issues/30822) | [PR#60212](https://github.com/qgis/QGIS/pull/60212) | [PR#60234](https://github.com/qgis/QGIS/pull/60234) |
| PyQGIS / Processing: QgsProcessingParameterMapLayer doesn't respect QgsProcessing.TypeVector | [#56344](https://github.com/qgis/QGIS/issues/56344) | [PR#60213](https://github.com/qgis/QGIS/pull/60213) | [PR#60305](https://github.com/qgis/QGIS/pull/60305) |
| "Layer name" είναι στην πραγματικότητα layer title | [#28857](https://github.com/qgis/QGIS/issues/28857) | [PR#60215](https://github.com/qgis/QGIS/pull/60215) | όχι |
| WMS layers added με το browser panel αγνοούν image format preferences και default σε PNG | [#57666](https://github.com/qgis/QGIS/issues/57666) | [PR#60221](https://github.com/qgis/QGIS/pull/60221) | [PR#60309](https://github.com/qgis/QGIS/pull/60309) |
| Φαίνεται να υπάρχει ζήτημα με τον τρόπο που λειτουργεί ο αλγόριθμος για merging pointclouds στο model builder | [#57550](https://github.com/qgis/QGIS/issues/57550) | [PR#60236](https://github.com/qgis/QGIS/pull/60236) | [PR#60304](https://github.com/qgis/QGIS/pull/60304) |
| TypeError: unsupported operand type(s) for +: 'Modifier' and 'Key' | [#60063](https://github.com/qgis/QGIS/issues/60063) | [PR#60289](https://github.com/qgis/QGIS/pull/60289) | [PR#60294](https://github.com/qgis/QGIS/pull/60294) |
| "TIN interpolation" και "IDW interpolation" algs πάντα output ASCII grid (AAIGrid) raster ανεξάρτητα από το output file extension | [#56653](https://github.com/qgis/QGIS/issues/56653) | [PR#60320](https://github.com/qgis/QGIS/pull/60320) | [PR#60351](https://github.com/qgis/QGIS/pull/60351) |
| Όταν editing μια Scene connection, δημιουργείται νέα Scene connection αντί | [#57570](https://github.com/qgis/QGIS/issues/57570) | [PR#60321](https://github.com/qgis/QGIS/pull/60321) | [PR#60329](https://github.com/qgis/QGIS/pull/60329) |
| Θέματα εκτέλεσης SQL στο Spatialite | [#53904](https://github.com/qgis/QGIS/issues/53904) | [PR#60337](https://github.com/qgis/QGIS/pull/60337) | [PR#60348](https://github.com/qgis/QGIS/pull/60348) |
| Το επιλεγμένο υποστοιχείο του Join δεν λαμβάνεται υπόψη κατά την επεξεργασία | [#29709](https://github.com/qgis/QGIS/issues/29709) | [PR#60338](https://github.com/qgis/QGIS/pull/60338) | [PR#60356](https://github.com/qgis/QGIS/pull/60356) |
| Το εργαλείο επεξεργασίας "Export Layer(s) Information" προτείνει μη υποστηριζόμενο επίπεδο Annotations ως είσοδο | [#49010](https://github.com/qgis/QGIS/issues/49010) | [PR#60341](https://github.com/qgis/QGIS/pull/60341) | [PR#60460](https://github.com/qgis/QGIS/pull/60460) |
| Προσθήκη επιλογής εγγραφής BIGTIFF στο georeferencer | [#47362](https://github.com/qgis/QGIS/issues/47362) | [PR#60344](https://github.com/qgis/QGIS/pull/60344) | όχι |
| Οι ρυθμίσεις επαναδειγματοληψίας raster δεν εφαρμόζονται κατά την εισαγωγή στυλ | [#56771](https://github.com/qgis/QGIS/issues/56771) | [PR#60358](https://github.com/qgis/QGIS/pull/60358) | [PR#60377](https://github.com/qgis/QGIS/pull/60377) |
| Η επιστροφή στη γραμμική κλίμακα στυλ "Box" μετά από εναλλαγή στο "Hollow" δεν επαναφέρει το πινέλο γεμίσματος | [#37413](https://github.com/qgis/QGIS/issues/37413) | [PR#60430](https://github.com/qgis/QGIS/pull/60430) | [PR#60471](https://github.com/qgis/QGIS/pull/60471) |
| Αποτυχία κατά την εγγραφή σε διανυσματικό αρχείο: δεν εμφανίζεται η διαδρομή του αντίστοιχου διανυσματικού αρχείου | [#49567](https://github.com/qgis/QGIS/issues/49567) | [PR#60433](https://github.com/qgis/QGIS/pull/60433) | [PR#60444](https://github.com/qgis/QGIS/pull/60444) |
| Το αίτημα WFS GetFeature δεν χρησιμοποιεί το CRS του έργου, παρότι προσφέρεται από το WFS | [#44325](https://github.com/qgis/QGIS/issues/44325) | [PR#60476](https://github.com/qgis/QGIS/pull/60476) | [PR#60505](https://github.com/qgis/QGIS/pull/60505) |
| Διόρθωση παραλειφθείσας εισαγωγής και λανθασμένης κλήσης getThemeIcon() | μη αναφερόμενο | [PR#60480](https://github.com/qgis/QGIS/pull/60480) | [PR#60484](https://github.com/qgis/QGIS/pull/60484) |
| Η μεταβλητή "CRS" δεν λειτουργεί στην Processing/υπολογιστή εκφράσεων κατά τον ορισμό ονόματος εξόδου σε κατάσταση δέσμης | [#58313](https://github.com/qgis/QGIS/issues/58313) | [PR#60485](https://github.com/qgis/QGIS/pull/60485) | όχι |
| [WMS] Δεν είναι δυνατή η "αγνόηση των αναφερόμενων ορίων επιπέδου" | [#60496](https://github.com/qgis/QGIS/issues/60496) | [PR#60513](https://github.com/qgis/QGIS/pull/60513) | [PR#60529](https://github.com/qgis/QGIS/pull/60529) |
| Το ψευδώνυμο δεν εξάγεται με τον αλγόριθμο "Export to spreadsheet" με το widget "Value Relation" | [#59403](https://github.com/qgis/QGIS/issues/59403) | [PR#60542](https://github.com/qgis/QGIS/pull/60542) | [PR#60544](https://github.com/qgis/QGIS/pull/60544) |
| Το μέγεθος εικόνας του "Constant Raster" διαφέρει σε σύγκριση με το "Rasterize" | [#43547](https://github.com/qgis/QGIS/issues/43547) | [PR#60587](https://github.com/qgis/QGIS/pull/60587) | [PR#60608](https://github.com/qgis/QGIS/pull/60608) |
| [browser] "Επεξεργασία" πολλαπλών συνδέσεων ταυτόχρονα; | [#31928](https://github.com/qgis/QGIS/issues/31928) | [PR#60639](https://github.com/qgis/QGIS/pull/60639) | [PR#60648](https://github.com/qgis/QGIS/pull/60648) |
| Κατάργηση ΟΛΩΝ των αναφορών στο plugin | [#56808](https://github.com/qgis/QGIS/issues/56808) | Δεν είναι σφάλμα |  |
| Το native:savefeatures δεν επιτρέπει τον ορισμό επιπέδου εξόδου | [#56517](https://github.com/qgis/QGIS/issues/56517) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Ο Raster Calculator της Processing δεν λειτουργεί στο Processing Graphical Modeler | [#37831](https://github.com/qgis/QGIS/issues/37831) | Δεν είναι δυνατό να αναπαραχθεί· διορθώθηκε στον εγγενή αλγόριθμο |  |
| [processing] Ο υπολογιστής raster στο ενσωματωμένο μοντέλο δεν μπορεί να αναφερθεί στην είσοδο του ενσωματωμένου μοντέλου | [#42825](https://github.com/qgis/QGIS/issues/42825) | Δεν είναι δυνατό να αναπαραχθεί· διορθώθηκε στον εγγενή αλγόριθμο |  |
| Ο υπολογιστής raster στο γραφικό μοντελοποιητή αντιστρέφει τους ορισμούς επιπέδων κάθε φορά που ανοίγει το πρόγραμμα | [#33338](https://github.com/qgis/QGIS/issues/33338) | Δεν είναι δυνατό να αναπαραχθεί· διορθώθηκε στον εγγενή αλγόριθμο |  |
| Ο Modeler και ο Raster Calculator αποτυγχάνουν στον υπολογισμό | [#32753](https://github.com/qgis/QGIS/issues/32753) | Δεν είναι δυνατό να αναπαραχθεί· διορθώθηκε στον εγγενή αλγόριθμο |  |
| Η σκίαση Hillshade δεν δημιουργείται όταν χρησιμοποιείται το "Save File As" | [#57247](https://github.com/qgis/QGIS/issues/57247) | Δεν είναι σφάλμα |  |
| Προσαρμογή: Τα εργαλεία που επιλέγονται με το widget catcher παραμένουν επιλεγμένα ακόμη και αν ο διάλογος ακυρωθεί | [#23199](https://github.com/qgis/QGIS/issues/23199) | [PR#60643](https://github.com/qgis/QGIS/pull/60643) | [PR#60678](https://github.com/qgis/QGIS/pull/60678) |
| Απενεργοποίηση προεπιλεγμένων ενεργειών για μη χωρικούς πίνακες | [#57916](https://github.com/qgis/QGIS/issues/57916) | [PR#60657](https://github.com/qgis/QGIS/pull/60657) | [PR#60670](https://github.com/qgis/QGIS/pull/60670) |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Mathieu Pellerin (OPENGIS)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.40 backport commit (GitHub) |
| --- | --- | --- | --- |
| Παλινδρόμηση στην μετα-επεξεργασία αλγορίθμου: αποτυχία προσθήκης όλων των εξόδων εκτός από μία στο έργο | Μη αναφερόμενο | [PR #60624](https://github.com/qgis/QGIS/pull/60624) | [PR #60626](https://github.com/qgis/QGIS/pull/60626) |
| Η τιμή `$id` της έκφρασης μπορεί να υπερχειλίσει λόγω λανθασμένης μετατροπής int | Μη αναφερόμενο | [PR #60521](https://github.com/qgis/QGIS/pull/60521) | - |
| Ο διάλογος επιλογής συμβόλου δεν προωθεί το περιβάλλον του στο widget του | [#58985](https://github.com/qgis/QGIS/issues/58985) | [PR #60482](https://github.com/qgis/QGIS/pull/60482) | [PR #60667](https://github.com/qgis/QGIS/pull/60667) |
| Λείπει η μεταβλητή `cluster_size` στον διάλογο δημιουργίας έκφρασης για σύμβολο συστάδας | [#58985](https://github.com/qgis/QGIS/issues/58985) | [#58985](https://github.com/qgis/QGIS/issues/58985) | [Commit 068e27c](https://github.com/qgis/QGIS/commit/068e27c0d30babc6582e2db511cd848ec6f0095c) |
| Οι μονάδες σταθερού μεγέθους της επισήμειωσης δεν ορίζονται σωστά στο UI | [#59188](https://github.com/qgis/QGIS/issues/59188) | [PR #60392](https://github.com/qgis/QGIS/pull/60392) | [PR #60397](https://github.com/qgis/QGIS/pull/60397) |
| Τα MBtiles δεν φορτώνουν ζουμ μεγαλύτερα του 14 | [#59309](https://github.com/qgis/QGIS/issues/59309) | [PR #60391](https://github.com/qgis/QGIS/pull/60391) | [PR #60395](https://github.com/qgis/QGIS/pull/60395) |
| Ο αγκυροβολημένος Georeferencer δεν ξανανοίγει αν κλείσει | [#60382](https://github.com/qgis/QGIS/issues/60382) | [PR #60390](https://github.com/qgis/QGIS/pull/60390) | [PR #60401](https://github.com/qgis/QGIS/pull/60401) |
| Αδυναμία αναδιάταξης υποδιαγραμμάτων στον διάλογο στοίβαξης διαγραμμάτων | [#59505](https://github.com/qgis/QGIS/issues/59505) | [PR #60278](https://github.com/qgis/QGIS/pull/60278) | [PR #60519](https://github.com/qgis/QGIS/pull/60519) |
| Αδυναμία αποθήκευσης μετά από σφάλμα στον έλεγχο γεωμετρίας | [#59688](https://github.com/qgis/QGIS/issues/59688) | [PR #60263](https://github.com/qgis/QGIS/pull/60263) | [PR #60303](https://github.com/qgis/QGIS/pull/60303) |
| Σχεδόν αόρατο εικονίδιο στον Python editor σε γκρι θέμα | [#59772](https://github.com/qgis/QGIS/issues/59772) | [PR #60261](https://github.com/qgis/QGIS/pull/60261) | [PR #60352](https://github.com/qgis/QGIS/pull/60352) |
| Το παράθυρο Help->About εμφανίζει μη ενημερωμένη λίστα ενεργών Python plugins μετά την ενεργοποίηση/απενεργοποίηση ή την εγκατάσταση/αφαίρεση plugins | [#59779](https://github.com/qgis/QGIS/issues/59779) | [PR #60257](https://github.com/qgis/QGIS/pull/60257) | [PR #60270](https://github.com/qgis/QGIS/pull/60270) |
| Η διαχείριση ανακατευθύνσεων αιτημάτων δικτύου από το QGIS δεν λειτουργεί σωστά στο Qt6 | [#60235](https://github.com/qgis/QGIS/issues/60235) | [PR #60238](https://github.com/qgis/QGIS/pull/60238) | [PR #60269](https://github.com/qgis/QGIS/pull/60269) |
| Απώλεια δεδομένων για νέες γραμμές αν προστεθεί στήλη μετά τη γραμμή στον πίνακα χαρακτηριστικών | [#59783](https://github.com/qgis/QGIS/issues/59783) | [PR #60226](https://github.com/qgis/QGIS/pull/60226) | [PR #60310](https://github.com/qgis/QGIS/pull/60310) |
| Οι επισημειώσεις μη HTML μορφής χάνουν το κείμενό τους κάθε φορά που αλλάζει μια ρύθμιση | [#59804](https://github.com/qgis/QGIS/issues/59804) | [PR #60222](https://github.com/qgis/QGIS/pull/60222) | [PR #60334](https://github.com/qgis/QGIS/pull/60334) |
| Το `outputCrs` είναι άγνωστο όρισμα-κλειδί στο QgsRasterCalculator | [#59890](https://github.com/qgis/QGIS/issues/59890) | [PR #60218](https://github.com/qgis/QGIS/pull/60218) | - |
| Άκυρο CRS μετά την εγγραφή στο QgsRasterCalculator | [#59898](https://github.com/qgis/QGIS/issues/59898) | [PR #60214](https://github.com/qgis/QGIS/pull/60214) | [PR #60253](https://github.com/qgis/QGIS/pull/60253) |
| Η έκφραση που ορίζεται από δεδομένα για τις ετικέτες "tab distance" δεν φαίνεται να λειτουργεί | [#60004](https://github.com/qgis/QGIS/issues/60004) | [PR #60211](https://github.com/qgis/QGIS/pull/60211) | Δεν απαιτείται |
| Το QGIS καταρρέει λόγω εσφαλμένου extent / άκυρου CRS στους αλγόριθμους δημιουργίας XYZ | [#60069](https://github.com/qgis/QGIS/issues/60069) | [PR #60199](https://github.com/qgis/QGIS/pull/60199) | [PR #60220](https://github.com/qgis/QGIS/pull/60220) |
| Το πλαίσιο ελέγχου "Selected features only" απενεργοποιείται/ενεργοποιείται εσφαλμένα ενώ το επίπεδο έχει / δεν έχει επιλεγμένα χαρακτηριστικά | [#60108](https://github.com/qgis/QGIS/issues/60108) | [PR #60197](https://github.com/qgis/QGIS/pull/60197) | [PR #60306](https://github.com/qgis/QGIS/pull/60306) |
| Modeler - Η επανάληψη χαρακτηριστικών δεν λειτουργεί | [#60131](https://github.com/qgis/QGIS/issues/60131) | [PR #60194](https://github.com/qgis/QGIS/pull/60194) | [PR #60300](https://github.com/qgis/QGIS/pull/60300) |
| Οι αλλαγές στη φόρμα δεν εφαρμόζονται από προεπιλογή | [#60181](https://github.com/qgis/QGIS/issues/60181) | [PR #60192](https://github.com/qgis/QGIS/pull/60192) | [PR #60591](https://github.com/qgis/QGIS/pull/60591) |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Mathieu Pellerin (OPENGIS)](https://opengis.ch/)
### Λειτουργία: Διορθώσεις σφαλμάτων από τον Stefanos Natsis (LutraConsulting)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.40 backport commit (GitHub) |
| --- | --- | --- | --- |
| PointCloud - Μετατροπή LAZ σε COPC.LAZ: οι πληροφορίες CRS χάνονται στο αρχείο COPC.LAZ | [#59662](https://github.com/qgis/QGIS/issues/59662) | [hobuinc/untwine PR #189](https://github.com/hobuinc/untwine/pull/189) | - |
| Απώλεια του CRS στο .copc.laz που δημιουργείται από .laz με μεταφορά και απόθεση | [#57983](https://github.com/qgis/QGIS/issues/57983) | [hobuinc/untwine PR #189](https://github.com/hobuinc/untwine/pull/189) | - |
| Το Untwine αποτυγχάνει αν η διαδρομή περιέχει σουηδικούς χαρακτήρες | [#57913](https://github.com/qgis/QGIS/issues/57913) | [hobuinc/untwine PR #191](https://github.com/hobuinc/untwine/pull/191) | - |
| Μετά τη φόρτωση ενός Mesh στο τρέχον master, ο πίνακας στυλ επιπέδου είναι άχρηστος | [#60083](https://github.com/qgis/QGIS/issues/60083) | Διορθώθηκε ήδη | - |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Stefanos Natsis (LutraConsulting)](https://www.lutraconsulting.co.uk/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Loïc Bartoletti (Oslandia)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.40 backport commit (GitHub) |
| --- | --- | --- | --- |
| Προσθήκη επιλογής CMAKE για πλήρη απενεργοποίηση της Python | security@ | [PR #60463](https://github.com/qgis/QGIS/pull/60463) | - |
| Επιτρέπεται το snapping σημείου με διαφορετικό CRS | [#59792](https://github.com/qgis/QGIS/issues/59792) | [PR #60456](https://github.com/qgis/QGIS/pull/60456) | [PR #60478](https://github.com/qgis/QGIS/pull/60478) |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Germán Carrillo (OPENGIS)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.40 backport commit (GitHub) |
| --- | --- | --- | --- |
| Η μεταφορά και απόθεση κατηγοριών σύμβολολογίας είναι επιρρεπής σε σφάλματα <br> Δεν είναι δυνατή η μετακίνηση στοιχείων του legend κατά την ταξινόμηση <br> Η μεταφορά και απόθεση στην ταξινόμηση point cloud είναι μπερδεμένη | [#50823](https://github.com/qgis/QGIS/issues/50823) <br> [#55267](https://github.com/qgis/QGIS/issues/55267) <br> [#60559](https://github.com/qgis/QGIS/issues/60559) | [PR #60546](https://github.com/qgis/QGIS/pull/60546) | [PR #60750](https://github.com/qgis/QGIS/pull/60750) |
| (Ακόμη) Αδυναμία αναδιάταξης υποδιαγραμμάτων στον διάλογο στοίβαξης διαγραμμάτων | [#60596](https://github.com/qgis/QGIS/issues/60596) | [PR #60600](https://github.com/qgis/QGIS/pull/60600) | [PR #61126](https://github.com/qgis/QGIS/pull/61126) |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Germán Carrillo (OPENGIS)](https://opengis.ch/)

{{<content-end >}}
