---
HasBanner: false
draft: false
releaseDate: '2023-10-29'
section: έργο
sidebar: true
title: Changelog για το QGIS 3.34
type: visual-changelog

---
{{<content-start >}}
# Changelog για το QGIS 3.34{#changelog334 }
![image0](images/entries/334splash.webp)

Ημερομηνία κυκλοφορίας: 2023-10-29

Παρουσιάζουμε το QGIS 3.34, μια μείζονα έκδοση του QGIS Project που φέρνει σημαντικές βελτιώσεις στις δυνατότητες του QGIS open-source λογισμικού ανάλυσης και οπτικοποίησης γεωχωρικών δεδομένων.

Αυτή η έκδοση περιλαμβάνει ποικιλία βελτιώσεων στις υπάρχουσες APIs, εκφράσεις και εργαλεία, τροποποιήσεις print layout και βελτιώσεις στις επιλογές απόδοσης (rendering) τόσο για 2D όσο και για 3D contexts.

Για μια περιήγηση-αστραπή σε όλες τις νέες λειτουργίες που εισήχθησαν, μπορείτε να δείτε το βίντεο με τα highlights στο YouTube στη διεύθυνση <https://www.youtube.com/watch?v=LHFVo0edaXE>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/LHFVo0edaXE" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Το QGIS είναι μια προσπάθεια της κοινότητας και θα θέλαμε να εκφράσουμε ένα τεράστιο ευχαριστώ στους προγραμματιστές, στους τεκμηριωτές, στους ελεγκτές και στους πολλούς ανθρώπους εκεί έξω που αφιερώνουν εθελοντικά τον χρόνο και την προσπάθειά τους (ή χρηματοδοτούν ανθρώπους για να το κάνουν) για να γίνουν δυνατές αυτές οι εκδόσεις. Από την κοινότητα του QGIS, ελπίζουμε να απολαύσετε αυτή την έκδοση! Αν θέλετε να δωρίσετε χρόνο, χρήματα ή με οποιονδήποτε άλλο τρόπο να συνεισφέρετε για να καταστεί το QGIS πιο υπέροχο, περάστε από το [QGIS.ORG](https://qgis.org) και δώστε ένα χέρι βοήθειας!

Το QGIS υποστηρίζεται από δωρητές και μόνιμα μέλη. Μια τρέχουσα λίστα δωρητών που έχουν συνεισφέρει οικονομικά στο έργο, μεγάλη ή μικρή, μπορεί να δει κανείς στη [λίστα δωρητών](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Αν θέλετε να γίνετε επίσημο μόνιμο μέλος του έργου, επισκεφθείτε τη [σελίδα μόνιμων μελών](https://qgis.org/en/site/about/sustaining_members.html) για περισσότερες λεπτομέρειες. Η χορηγία του QGIS μας βοηθά να χρηματοδοτούμε τις τακτικές συναντήσεις προγραμματιστών, να διατηρούμε την υποδομή του έργου και να χρηματοδοτούμε προσπάθειες διόρθωσης σφαλμάτων. Μια πλήρης λίστα των τρεχόντων χορηγών παρέχεται παρακάτω - τεράστιο ευχαριστώ σε όλους τους χορηγούς μας!

{{<fund type="active" level="flagship" >}}

[Κάντε κλικ εδώ για να δείτε όλα τα sustaining members μας]({{< ref "/funding/membership/members.md" >}})

Το QGIS είναι ελεύθερο λογισμικό και δεν έχετε καμία υποχρέωση να πληρώσετε οτιδήποτε για να το χρησιμοποιήσετε - στην πραγματικότητα, θέλουμε να ενθαρρύνουμε ανθρώπους σε όλο τον κόσμο να το χρησιμοποιούν ανεξάρτητα από την οικονομική ή κοινωνική τους κατάσταση - πιστεύουμε ότι η ενδυνάμωση των ανθρώπων με εργαλεία χωρικής λήψης αποφάσεων θα έχει ως αποτέλεσμα μια καλύτερη κοινωνία για όλη την ανθρωπότητα.
## Cesium 3D Tiles
Χάρη σε ένα ecosystem grant από το έργο [Cesium](https://www.cesium.com/), το QGIS υποστηρίζει πλέον τη φόρτωση 3D περιεχομένου στη μορφή Cesium 3D Tiles! Τα tiles μπορούν να φορτωθούν από τοπικές ή απομακρυσμένες πηγές δεδομένων (συμπεριλαμβανομένης της πλατφόρμας Cesium ion και των photorealistic tiles του Google Earth), και είναι ορατά τόσο στις 2D όσο και στις 3D προβολές χάρτη. Στις 2D προβολές οι χρήστες μπορούν να ελέγξουν την εμφάνιση του περιεχομένου των tiles με στυλ είτε στις αρχικές τους υφές (textures) είτε σε wireframe προβολή των γεωμετριών των tiles, ενώ οι χρήστες έχουν επίσης έλεγχο στο επιθυμητό επίπεδο λεπτομέρειας τόσο στις 3D όσο και στις 2D προβολές.

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/lvl8zVZ8glY" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

Αυτό το χαρακτηριστικό αναπτύχθηκε από τους [Martin Dobias](https://github.com/wonder-sk) και [Nyall Dawson](https://github.com/nyalldawson)
## Εργαλεία Χάρτη
### Χαρακτηριστικό: Προαιρετική επιβολή του \"dot\" ως δεκαδικού διαχωριστικού για το measure tool
Μια νέα επιλογή checkbox `Always use decimal point` έχει προστεθεί στο Measure Tool. Αυτή η επιλογή θα διασφαλίζει ότι οι μετρήσεις και οι συντεταγμένες αντιγράφονται στο clipboard χρησιμοποιώντας δεκαδική τελεία (dot) ως διαχωριστικό, ακόμα κι αν η τρέχουσα locale χρησιμοποιεί κόμμα.

Αυτό ενεργοποιεί τη δυνατότητα αντιγραφής δεδομένων separated με κόμμα (csv) ακόμη και σε περιπτώσεις όπου η locale του χρήστη χρησιμοποιεί κόμμα ως δεκαδικό διαχωριστικό.

![image1](images/entries/ec6084247b2b698045a783e2b007b0e0dde90ddd.webp)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Χαρακτηριστικό: Εμφάνιση επισήμανσης (highlight) σε identified raster pixels κατά τη χρήση του identify tool
Το QGIS εμφανίζει πλέον τη γεωμετρία του αποτελέσματος identified feature για raster pixels στον καμβά χάρτη. Αυτό ταιριάζει με την υπάρχουσα συμπεριφορά του identify tool για vector, vector tile και point cloud τύπους χαρακτηριστικών.

Αυτό είναι χρήσιμο κατά την αναγνώριση (identifying) ενός raster που έχει τμήματα με παρόμοια χρωματισμένα pixels και είναι δύσκολο να προσδιοριστεί οπτικά η ακριβής έκταση ενός pixel.

![image2](images/entries/dc219caa150c9bbcb15aece90744f63e54ec25a1.webp)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Εμφάνιση raster row/column του clicked point στα identify αποτελέσματα
Όταν χρησιμοποιείται το identify tool σε raster επίπεδα, τα παραγόμενα αποτελέσματα θα περιλαμβάνουν πλέον τον αριθμό row και column του identified pixel.

![image3](images/entries/0889d275dfefea4c7c7d13ebc5dc6fd237573076.webp)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τους [Hannes & Nyall Dawson](https://github.com/kannes)
## Σύμβολα
### Χαρακτηριστικό: Ρυθμίσεις για παράκαμψη (override) του χρώματος επιλογής και του συμβόλου επιλογής για vector επίπεδα
Οι νέες ρυθμίσεις απόδοσης (rendering) επιπέδων επιτρέπουν στους χρήστες να ελέγχουν το χρώμα και το σύμβολο που θα χρησιμοποιούνται αντί για τις προεπιλογές του συστήματος ή του έργου κατά την επισήμανση επιλεγμένων χαρακτηριστικών.

Αυτή η ρύθμιση ορίζεται για κάθε επίπεδο και είναι χρήσιμη για τη βελτίωση της ορατότητας των επιλεγμένων χαρακτηριστικών μέσω της εφαρμογής ρητά ορισμένης symbology.

Αυτό είναι χρήσιμο σε διάφορα σενάρια, συμπεριλαμβανομένων περιπτώσεων όπου:
- Το επίπεδο χρησιμοποιεί χρώμα ή στυλ συμβόλου που ταιριάζει με τη selection symbology, με αποτέλεσμα η επιλογή των χαρακτηριστικών να μην είναι ορατή
- Ένα επίπεδο γραμμών χρησιμοποιεί λεπτό σύμβολο και το χρωμάτισμα των επιλεγμένων γραμμών δεν τις καθιστά αρκετά ορατές
- Τα επίπεδα με σύνθετη symbology (όπως raster/ gradient fills/ lines/ shapeburst με color ramp) δεν θα είχαν εφαρμοσμένο προεπιλεγμένο χρώμα επιλογής. Σε αυτά τα σενάρια, ο χρήστης μπορεί πλέον να καθορίσει ένα απλούστερο σύμβολο για χρήση σε επιλεγμένα χαρακτηριστικά εντός του επιπέδου.

![image4](images/entries/c648e5905c6c69e7a1e7c1dc91e3a15de1c8d523.webp)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
## Ετικετοποίηση
### Χαρακτηριστικό: Εναλλαγή (toggle) ετικετών για Vector Tile Layers
Οι χρήστες μπορούν πλέον να εναλλάσσουν τις ετικέτες για vector tile επίπεδα χρησιμοποιώντας το πάνελ styling του vector tile επιπέδου και το context menu του επιπέδου στον πίνακα περιεχομένων του πάνελ επιπέδων, αναπαράγοντας ουσιαστικά τις δυνατότητες εναλλαγής ετικετών για vector επίπεδα.

Αυτή η functionality ενεργοποιείται με την προσθήκη νέων συναρτήσεων στο `QgsVectorTileLayer` API, αναπαράγοντας την υπάρχουσα functionality στο `QgsVectorLayer`.

![image5](images/entries/9e04c9c98886edf1d34eeb9750dc8f5c94946b51.gif)

Αυτή η δυνατότητα αναπτύχθηκε από [Mathieu Pellerin](https://github.com/nirvn)
## Απόδοση
### Χαρακτηριστικό: \"Sticky\" Map Decorations
Οι δυναμικές map decorations αποδίδονται πλέον σε μια διαφανή επικάλυψη (overlay), αποτρέποντας την εκ νέου απόδοση (re-rendering) των αντικειμένων διακόσμησης (όπως τίτλος ή scale bar) κατά την πλοήγηση. Το `QgsMapDecoration` περιλαμβάνει πλέον επίσης το `hasFixedMapPosition` για να στερεώνει μια διακόσμηση σε μια γεωγραφική θέση.

![image6](images/entries/00e6bc11fa3025317740f955962ef50cc1b95336.gif)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Χαρακτηριστικό: Προσθήκη map render profiler
Τα εργαλεία debugging/development profiling έχουν επεκταθεί με ένα νέο προφίλ \"map render\" (που συνοδεύει τα υπάρχοντα Startup και Project Load profiles).

Μέσω αυτού του εργαλείου, οι χρήστες μπορούν να εντοπίσουν τα σημεία πόνου (pain points) στην απόδοση (rendering) του χάρτη και να εντοπίσουν ακριβώς ποια επίπεδα προκαλούν μεγάλες επανασχεδιάσεις (redraws) του χάρτη.

![image7](images/entries/50fd809522d42944942ca7a059807f59fdcec5d2.webp)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Προσθήκη επιλογής δύο διαφορετικών λειτουργιών για \"Refresh Layer at Interval\"
Όταν χρησιμοποιείται το \"Refresh Layer at Interval\" σε vector επίπεδα, οι προηγούμενες εκδόσεις του QGIS απλώς ξανασχεδίαζαν (redraw) το επίπεδο (για animations κ.λπ.), χωρίς να ανανεώνουν δεδομένα από την πηγή δεδομένων.

Παρέχεται ένα νέο widget που επιτρέπει στους χρήστες να επιλέξουν τις επιλογές ανανέωσης (refresh) του επιπέδου σύμφωνα με την προτιμώμενη περίπτωση χρήσης τους:
- \"Reload Data\": Το επίπεδο θα ανανεωθεί πλήρως. Οποιαδήποτε δεδομένα στην cache θα απορριφθούν και θα επανακτηθούν από τον πάροχο. Αυτή η λειτουργία μπορεί να έχει ως αποτέλεσμα πιο αργές ανανεώσεις (refreshes) του χάρτη.
- \"Redraw Layer Only\": Αυτή η functionality είναι χρήσιμη για animations ή όταν το στυλ του επιπέδου πρέπει να ενημερώνεται σε τακτά διαστήματα. Οι ενημερώσεις του καμβά αναβάλλονται προκειμένου να αποφευχθούν πολλαπλές ανανεώσεις αν περισσότερο από ένα επίπεδο έχει ορισμένο αυτόματο διάστημα ενημέρωσης.

![image8](images/entries/e0b0d4561cf7963d9a16bef9f77ea8214fe15f7b.webp)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
## Δυνατότητες 3D
### Χαρακτηριστικό: Επιτρέπεται η διαμόρφωση ορίου μνήμης GPU
Οι χρήστες μπορούν πλέον να διαμορφώνουν το όριο μνήμης GPU σε κάθε επίπεδο (προηγουμένως σταθερό στα 500MB ανά entity/ επίπεδο)

Εμφανίζεται επίσης μια προειδοποίηση όταν επιτευχθεί ένα όριο, η οποία πρέπει να βοηθά στην αντιμετώπιση προβλημάτων μεγάλων σκηνών.

Αυτή η functionality είναι χρήσιμη για χρήστες που χρησιμοποιούν μεγάλες 3D σκηνές οι οποίες εξαντλούν τους διαθέσιμους πόρους μνήμης GPU.

![image9](images/entries/161c61a6ec3ca078e4483279c54f25319bed2c20.webp)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Martin Dobias](https://github.com/wonder-sk)
### Χαρακτηριστικό: Προσθήκη υποστήριξης για boundingbox3d
Πρόσθετες μέθοδοι API για τις σχετικές κλάσεις γεωμετρίας είναι πλέον διαθέσιμες για `boundingBox3D` και `calculateBoundingBox3D`, καθώς και επεκτάσεις στις μεθόδους `boundingBoxIntersects` οι οποίες θα υποστηρίζουν πλέον τον έλεγχο τομών μεταξύ 3D bounding boxes.

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jean Felder](https://github.com/ptitjano)
## Διατάξεις Εκτύπωσης
### Χαρακτηριστικό: Επιλογή πολλαπλών στοιχείων διάταξης (layout)
Παρέχεται νέα functionality για τη διαχείριση της επιλογής πολλαπλών στοιχείων ταυτόχρονα από τη λίστα στοιχείων εντός print layouts.

Αυτό βελτιώνει επίσης την εμπειρία χρήστη της υπάρχουσας functionality πολλαπλής επιλογής (multi-select) που είναι διαθέσιμη με οπτικές επιλογές, διατηρώντας την επιλογή των στοιχείων συγχρονισμένη με τη λίστα στοιχείων.

![image10](images/entries/85d915ba102341669b4ccccab308a987b0927d68.gif)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Χαρακτηριστικό: Ο αριθμός σελίδας του layout αντικατοπτρίζεται στις ιδιότητες της σελίδας
Όταν μια διάταξη έχει περισσότερες από μία σελίδες, ο τρέχων αριθμός σελίδας θα εμφανίζεται στο τμήμα κεφαλίδας των ιδιοτήτων του στοιχείου χρησιμοποιώντας τη μορφή `page_number`/`pagecount`.

![image11](images/entries/367986f087f878b47fe1296fcd8143ef677b3430.webp)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Χαρακτηριστικό: Αυτόματο άνοιγμα των εξαγόμενων διατάξεων
Μια νέα επιλογή checkbox \"Open file after exporting\" έχει προστεθεί στις επιλογές εξαγωγής για PDF, SVG και Image τύπους εξόδου. Όταν είναι επιλεγμένη, αυτή η επιλογή θα προσπαθήσει να ανοίξει αυτόματα το αρχείο εξόδου μόλις ολοκληρωθεί η εξαγωγή.

Η εφαρμογή που χρησιμοποιείται για το άνοιγμα του αρχείου θα χρησιμοποιήσει την διαμορφωμένη προεπιλεγμένη εφαρμογή του συστήματος με βάση τον τύπο (χρησιμοποιώντας `QDesktopServices::openUrl`). Αυτό το χαρακτηριστικό θα αξιοποιήσει το user settings API για να θυμάται την επιλογή για το ενεργό προφίλ χρήστη.

![image12](images/entries/502d122401e26d6dca10146dbdb9ccd1b01e8bd3.webp)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Εκφράσεις
### Χαρακτηριστικό: Προσθήκη συνάρτησης έκφρασης bearing
Μια νέα συνάρτηση `bearing` έχει προστεθεί η οποία υπολογίζει τη γωνία bearing (σε radians) μεταξύ δύο σημείων.

Το bearing προσδιορίζεται στο δοθέν CRS και μετράται δεξιόστροφα στην δοθείσα ellipsoid.

![image13](images/entries/a1d3176b8434f43bb248926df46c406f4b5f2625.webp)

Αυτή η δυνατότητα αναπτύχθηκε από [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
### Χαρακτηριστικό: Προσθήκη \"layer_crs_ellipsoid\"
Οι εκφράσεις του QGIS περιλαμβάνουν πλέον μια layer variable `layer_crs_ellipsoid`, καθώς και την ιδιότητα `crs_ellipsoid` που είναι διαθέσιμη από τη συνάρτηση `layer_property`. Η επιστρεφόμενη τιμή θα είναι το ellipsoid acronym του CRS του επιπέδου.

![image14](images/entries/25fa0e9a64d6d1ea6b22e0e9b29ced356bbc96c8.webp)

Αυτή η δυνατότητα αναπτύχθηκε από [Andrea Giudiceandrea](https://github.com/agiudiceandrea)
## Ψηφιοποίηση
### Χαρακτηριστικό: Βελτίωση επίγνωσης (awareness) τύπου \"avoid overlap\"
Όταν ψηφιοποιούνται (digitizing) χαρακτηριστικά με την επιλογή \"avoid overlap\", το QGIS έχει βελτιώσει τη συμπεριφορά του αυτόματης coercing του τύπου χαρακτηριστικού και περιλαμβάνει πιο ουσιαστικά μηνύματα για την ενημέρωση των χρηστών για τις αυτοματοποιημένες behaviours.

Μια περίπτωση χρήσης θα ήταν η ψηφιοποίηση ενός multipart polygon σε ένα singlepart polygon target επίπεδο, το οποίο δεν μπορεί να αποθηκευτεί. Το QGIS θα διατηρεί πλέον αυτόματα μόνο το μεγαλύτερο τμήμα γεωμετρίας και θα προτρέπει τους χρήστες να επαναφέρουν προαιρετικά τα πρόσθετα χαρακτηριστικά ως singlepart polygons.

Αυτό αποτρέπει την ψηφιοποίηση \"sliver\" polygons και τις απογοητεύσεις με ακατάλληλους τύπους χαρακτηριστικών.

![image15](images/entries/e86392da95484a83eb7edbfd554526865d4195ff.gif)

Αυτή η λειτουργία αναπτύχθηκε από [Matthias Kuhn](https://github.com/m-kuhn)
## Διαχείριση Δεδομένων
### Χαρακτηριστικό: Βελτίωση διαχείρισης αποθήκευσης vector χαρακτηριστικών για προϋπάρχοντα αρχεία
Όταν χρησιμοποιείται ο αλγόριθμος save vector features to file, το QGIS θα ενημερώνει τους χρήστες για την προεπιλεγμένη συμπεριφορά χειρισμού προϋπαρχόντων αρχείων (file overwrite) και θα παρέχει τη δυνατότητα επιλογής από μια σειρά εναλλακτικών συμπεριφορών (όπως overwrite layer ή append new features to existing layer)

Αυτό βελτιώνει σημαντικά τη δυνατότητα των χρηστών να διαχειρίζονται δεδομένα χρησιμοποιώντας μορφές αποθήκευσης δεδομένων flat file, όπως το geopackage, ελαχιστοποιώντας τον κίνδυνο απώλειας δεδομένων ή ανεπιθύμητων παρενεργειών.

![image16](images/entries/2eaef470fbd823689e50cfd9fde3a747b888bc83.webp)

Αυτή η δυνατότητα αναπτύχθηκε από [Mathieu Pellerin](https://github.com/nirvn)
### Χαρακτηριστικό: Διατήρηση σχέσεων (relations) για αντιγραμμένα χαρακτηριστικά
Νέα functionality διασφαλίζει ότι τα αντιγραμμένα χαρακτηριστικά εντός του ίδιου επιπέδου θα συνεχίσουν να σέβονται την ισχύ της(ων) σχέσης(εων) του έργου.

Όταν αντιγράφονται χαρακτηριστικά εντός του ίδιου vector επιπέδου χρησιμοποιώντας τον χάρτη, τον πίνακα ιδιοτήτων ή το εργαλείο copy/move feature(s), το QGIS θα παρακολουθεί πλέον οποιαδήποτε σχέση εντός του ανοιχτού έργου και θα αντιγράφει χαρακτηριστικά με τις σχέσεις άθικτες.

Αυτή η δυνατότητα αναπτύχθηκε από [Mathieu Pellerin](https://github.com/nirvn)
## Εργαλεία ανάλυσης
### Χαρακτηριστικό: Υποστήριξη περιγραφής raster band
Το QGIS θα εμφανίζει πλέον τις περιγραφές band στην καρτέλα symbology για raster επίπεδα, εκτός από τον αριθμό band.

![image17](images/entries/5a45eb1db489ef62f677a745efcca6c07935c4e8.webp)

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από το "Summer is getting warmer and warmer".

Αυτή η λειτουργία αναπτύχθηκε από τον [Alessandro Pasotti](https://github.com/elpaso)
## Επεξεργασία
### Χαρακτηριστικό: Ρύθμιση antialias για raster tile processing plugin
Μια νέα παράμετρος \"Enable antialiasing\" έχει προστεθεί στο processing tool \"Generate XYZ Tiles\".

Αυτή η επιλογή θα είναι ενεργοποιημένη από προεπιλογή (αναπαράγοντας την τρέχουσα συμπεριφορά) αλλά θα επιτρέπει στους χρήστες να απενεργοποιούν το antialiasing του map περιεχομένου.

![image18](images/entries/9c9b07222673e23caf2dcc73ff1db8a8f9257106.webp)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [ASAI Hitoshi](https://github.com/hito-asa)
### Χαρακτηριστικό: Create Grid row_index και col_index fields
Τα πεδία για τα `row_index` και `col_index` έχουν προστεθεί στην έξοδο του processing αλγορίθμου \"Create Grid\". Τα πεδία προστίθενται σε όλες τις εξόδους τύπου point, rectangle και hexagon.

Οι τιμές των πεδίων είναι ακέραιοι για τους οποίους η καταμέτρηση ξεκινά από το 0 και αυξάνεται από αριστερά προς δεξιά (column index) και από πάνω προς τα κάτω (row index).

![image19](images/entries/54157595e9bf9c58b4b906ea28b3c335a737696b.webp)

Αυτό το χαρακτηριστικό αναπτύχθηκε από την [Celia Buira](https://github.com/CeliaBuira)
### Χαρακτηριστικό: Νέος αλγόριθμος \'Calculate expression\' για χρήση σε models
Ο νέος αλγόριθμος \"Calculate expression\" θα υπολογίζει τα αποτελέσματα μιας έκφρασης QGIS και θα κάνει το αποτέλεσμα διαθέσιμο για χρήση σε άλλα σημεία του μοντέλου.

Αποφεύγει την ανάγκη χρήσης της ίδιας έκφρασης επανειλημμένα σε όλο ένα μοντέλο αν το ίδιο αποτέλεσμα χρειάζεται να χρησιμοποιηθεί περισσότερες από μία φορά και παρέχει πρόσθετες περιπτώσεις χρήσης (όπως η δημιουργία μιας στατικής τιμής timestamp για χρήση σε όλο ένα μοντέλο).

![image20](images/entries/90b9d8da0ec1f13c638525cedd360a5c65d89c1a.webp)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Προσθήκη αλγορίθμου για μετατροπή περιεχομένου από αρχείο GLTF/GLB σε τυπικά vector layer χαρακτηριστικά
Το QGIS επιτρέπει πλέον τη μετατροπή 3D tile περιεχομένου σε μορφές GLTF και GLB σε επεξεργάσιμες μορφές vector χαρακτηριστικών.

![image21](images/entries/6c95d6382b9e6abe72607df57dfefb8a4d9e8442.webp)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Χαρακτηριστικό: Port του SAGA \"DTM Filter (slope-based)\" tool σε native QGIS αλγόριθμο
Το SAGA [DTM Filter tool](https://saga-gis.sourceforge.io/saga_tool_doc/8.1.0/grid_filter_7.html) έχει μεταφερθεί (port) σε native QGIS αλγόριθμο.

![image22](images/entries/740fdd036b19e5e0d2c13493d66e785fca89b46a.webp)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
## Επιλογές εφαρμογής και έργου
### Χαρακτηριστικό: Εκκαθάριση λίστας πρόσφατα ανοιχτών έργων
Μια ενέργεια \"Clear Recently Opened\" αναγράφεται πλέον στο κάτω μέρος του μενού `Project → Open Recent`, η οποία θα αφαιρεί κάθε μη καρφιτσωμένο (unpinned) έργο από το μενού.

Είναι επίσης διαθέσιμο ένα πρόσθετο context menu που ενεργοποιεί τη δυνατότητα αφαίρεσης μεμονωμένων έργων από τη λίστα πρόσφατων έργων, καθώς και \"pin\" και \"unpin\" στοιχείων.

Η κατάσταση θα συγχρονίζεται μεταξύ του μενού πρόσφατων έργων και της QGIS Welcome Page.

![image23](images/entries/4ff4dd8614e4857810fc1b636d8700b143ec98b6.gif)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Χαρακτηριστικό: OAUTH2 PKCE Authorization Code
Μια υλοποίηση του Proof Key for Code Exchange (PKCE, [RFC 7636](http://tools.ietf.org/html/rfc7636)) έχει προστεθεί για τις ροές (flows) OAUTH2 [Authorization Code](https://oauth.net/2/grant-types/authorization-code/), βελτιώνοντας την ανθεκτικότητα σε επιθέσεις CSRF και code injection.

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από τον Comune di Roma

Αυτή η λειτουργία αναπτύχθηκε από τον [Alessandro Pasotti](https://github.com/elpaso)
### Χαρακτηριστικό: Ορισμός processing defaults από το αρχείο διαμόρφωσης του QGIS
Το QGIS υποστηρίζει πλέον τη δυνατότητα διαμόρφωσης των προεπιλεγμένων τιμών για GUI tools εντός του QGIS Processing framework χρησιμοποιώντας παραμέτρους που καθορίζονται στο αρχείο ρυθμίσεων QGIS.ini.

Αυτό επιτρέπει τη διαμόρφωση user-specific ή organization-wide προεπιλεγμένων τιμών για ορισμένους αλγορίθμους. Για παράδειγμα, για να οριστεί η προεπιλεγμένη τιμή της παραμέτρου GRID_SIZE (precision) στον αλγόριθμο intersection, η ακόλουθη διαμόρφωση μπορεί να προστεθεί στο `QGIS/QGIS3.ini` στην root του φακέλου του ενεργού προφίλ χρήστη:

    [Processing]
    DefaultGuiParam\native%3Aintersection\GRID_SIZE=0.01
    
Όταν ένας χρήστης με αυτή τη διαμόρφωση ανοίξει το σχετικό toolbox για να εκτελέσει έναν αλγόριθμο, η προεπιλεγμένη τιμή θα καθοριστεί αυτόματα για αυτόν.

Αυτή η λειτουργία αναπτύχθηκε από τον [mhugent](https://github.com/mhugent)
## Γραφήματα προφίλ
### Χαρακτηριστικό: Προσθήκη ρύθμισης ελέγχου του χρώματος φόντου για γραφήματα προφίλ υψομέτρου
Αυτή η επιλογή (διαθέσιμη από την νέα καρτέλα Settings → Options → Elevation) επιτρέπει στους χρήστες να ορίσουν ένα συγκεκριμένο χρώμα για χρήση ως χρώμα φόντου για τα προφίλ υψομέτρου.

Αυτό μπορεί να κάνει το γράφημα πιο ευανάγνωστο για ορισμένα datasets, π.χ. point clouds με RGB χρωματισμό, όπου το προεπιλεγμένο χρώμα φόντου είναι πολύ παρόμοιο με τα χρώματα των σημείων για να διακρίνονται εύκολα.

Αυτή είναι μια opt-in ρύθμιση και από προεπιλογή τα προφίλ υψομέτρου θα συνεχίσουν να εμφανίζονται χρησιμοποιώντας το τυπικό χρώμα φόντου του συστήματος.

![image24](images/entries/e3bae5cc601894eca9775d5603cc3af6bd03c747.webp)

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
## Πάροχοι δεδομένων
### Χαρακτηριστικό: Ανακάλυψη (discovery) σχέσεων για τον Oracle provider
Το QGIS υποστηρίζει πλέον την αυτόματη ανακάλυψη σχέσεων για τον Oracle data provider.

![image25](images/entries/951d7ccce5b34532595a21373d721f581938c65b.webp)

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από τη Métropole de Lille

Αυτή η δυνατότητα αναπτύχθηκε από [Jacky Volpes](https://github.com/Djedouas)
## Πρόσθετα
### Χαρακτηριστικό: Αφαίρεση interactive shell από το GRASS C++ Plugin
Για λόγους συντήρησης, το interactive shell για το GRASS C++ Plugin, καθώς και το ενσωματωμένο QTermWidget, έχουν αφαιρεθεί από τις μελλοντικές εκδόσεις.

Αναμένεται ότι το GRASS Processing Plugin θα λαμβάνει προτεραιότητα στην ανάπτυξη και υποστήριξη συντήρησης στο εξής, και η παροχή ενός interactive GRASS shell δεν είναι κρίσιμη functionality για το QGIS ίδιο αλλά μάλλον κάτι που οι χρήστες μπορεί να διαχειρίζονται εξωτερικά.

Περισσότερες λεπτομέρειες για τα συγκεκριμένα σημεία αυτού του feature cleanup μπορούν να βρεθούν στο [Pull Request](https://github.com/qgis/QGIS/pull/53597).

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
## Προγραμματιστικότητα
### Χαρακτηριστικό: Συνάρτηση εξαγωγής runtime profiler model περιεχομένου ως κείμενο
Μια νέα συνάρτηση έχει προστεθεί για να επιτρέπει την εξαγωγή του τρέχοντος runtime profiler (`QgsRuntimeProfiler`) model περιεχομένου ως multi-line text string.

Αυτή η δυνατότητα αναπτύχθηκε από [Mathieu Pellerin](https://github.com/nirvn)
## Αξιοσημείωτες διορθώσεις
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Alessandro Pasotti (itOpen / qcooperative)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.28 backport commit (GitHub) |
| --- | --- | --- | --- |
| Το QGIS δεν μπορεί να συνδεθεί σε MySQL αν ο κωδικός (password) του user περιέχει κόμματα. | [#54493](https://github.com/qgis/QGIS/issues/54493) | [PR #54573](https://github.com/qgis/QGIS/pull/54573) | Όχι |
| Ο QGIS WFS server θα ψάχνει για .qgz file σε λάθος θέση αν το \"map\" είναι στη διαδρομή (path) | [#54533](https://github.com/qgis/QGIS/issues/54533) | [PR #54639](https://github.com/qgis/QGIS/pull/54639) | [PR #54855](https://github.com/qgis/QGIS/pull/54855) |
| Η διαφάνεια/opacity raster επιπέδου δεν αποθηκεύεται στο αποθηκευμένο στυλ | [#54496](https://github.com/qgis/QGIS/issues/54496) | [PR #54644](https://github.com/qgis/QGIS/pull/54644) | [PR #54854](https://github.com/qgis/QGIS/pull/54854) |
| WMS GetPrint with ATLAS_PK έχει εσφαλμένη ορατότητα επιπέδων στις εκδόσεις \>= 3.22 | [#54475](https://github.com/qgis/QGIS/issues/54475) | [PR #54651](https://github.com/qgis/QGIS/pull/54651) | [PR #54663](https://github.com/qgis/QGIS/pull/54663) |
| Σφάλμα αποθήκευσης επεξεργασίας σε PostGIS γεωμετρία όταν ο πίνακας περιέχει επίσης geography | [#54572](https://github.com/qgis/QGIS/issues/54572) | [PR #54664](https://github.com/qgis/QGIS/pull/54664) | [PR #54714](https://github.com/qgis/QGIS/pull/54714) |
| Δεν είναι δυνατή η αφαίρεση ή η προσθήκη γωνιών από τη στιγμή που έχει προστεθεί το σύμβολο μοιρών (degrees) | [#54501](https://github.com/qgis/QGIS/issues/54501) | [PR #54687](https://github.com/qgis/QGIS/pull/54687) | N/A |
| WCS: Διατήρηση μη διαθέσιμων επιπέδων | [#54702](https://github.com/qgis/QGIS/issues/54702) | [PR #54707](https://github.com/qgis/QGIS/pull/54707) | N/A |
| Λεζάντα (legend) taxon από map whis atlas | [#54654](https://github.com/qgis/QGIS/issues/54654) | [PR #54692](https://github.com/qgis/QGIS/pull/54692) | N/A |
| Το Spinbox για το colum space στα legends δεν επιτρέπει τον ορισμό τιμών πάνω από 99.99 μονάδες | [#54682](https://github.com/qgis/QGIS/issues/54682) | [PR #54709](https://github.com/qgis/QGIS/pull/54709) | N/A |
| Σφάλμα γεωμετρίας στη βάση δεδομένων SpatiaLite | [#54662](https://github.com/qgis/QGIS/issues/54662) | [PR #54734](https://github.com/qgis/QGIS/pull/54734) | N/A |
| Η διάσπαση MultiLineStrings δίνει άβολα αποτελέσματα | [#54155](https://github.com/qgis/QGIS/issues/54155) | [PR #54744](https://github.com/qgis/QGIS/pull/54744) | [PR #54851](https://github.com/qgis/QGIS/pull/54851) |
| Άνοιγμα έργου, μετά ιδιότητες στρώματος, κλείσιμο, κλείσιμο έργου: το QGIS νομίζει ότι κάτι έχει αλλάξει | [#54741](https://github.com/qgis/QGIS/issues/54741) | [PR #54757](https://github.com/qgis/QGIS/pull/54757) | N/A |
| Το πεδίο πλάτους των πινάκων χαρακτηριστικών στις διατάξεις εκτύπωσης χρησιμοποιεί τις τοπικές ρυθμίσεις μόνο κατά την επεξεργασία | [#54204](https://github.com/qgis/QGIS/issues/54204) | [PR #54769](https://github.com/qgis/QGIS/pull/54769) | [PR #54781](https://github.com/qgis/QGIS/pull/54781) |
| Data Source Manger - Browser: λείπουν τα κουμπιά «Κλείσιμο» και «Βοήθεια» | [#54171](https://github.com/qgis/QGIS/issues/54171) | [PR #54770](https://github.com/qgis/QGIS/pull/54770) | N/A |
| Θύρα 0 στο URI κλήσης επιστροφής OAuth2 | [#54562](https://github.com/qgis/QGIS/issues/54562) | Δεν είναι δυνατή η αναπαραγωγή | N/A |
| Το QGIS καταρρέει κατά την ταυτόχρονη επεξεργασία πολλαπλών στοιχείων που έχουν πεδίο Value Relation | [#54164](https://github.com/qgis/QGIS/issues/54164) | [PR #54889](https://github.com/qgis/QGIS/pull/54889) | TODO |
| Κατάρρευση κατά τη δοκιμή με διπλότυπους θρύλους στη διάταξη | [#52268](https://github.com/qgis/QGIS/issues/52268) | [PR #54947](https://github.com/qgis/QGIS/pull/54947) |  |
| Το QGIS αποτυγχάνει να αιτηθεί περισσότερα από ένα επίπεδα WMS | [#55042](https://github.com/qgis/QGIS/issues/55042) | [PR #55064](https://github.com/qgis/QGIS/pull/55064) | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Alessandro Pasotti (itOpen / qcooperative)](https://www.qcooperative.net/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Even Rouault (Spatialys)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.28 backport commit (GitHub) |
| --- | --- | --- | --- |
| qgsgeos.cpp: διόρθωση προειδοποίησης -Wunused-variable | μη αναφερόμενο | [PR #54612](https://github.com/qgis/QGIS/pull/54612) | N/A |
| qgsvirtualpointcloudprovider.cpp: προσθήκη παραλειπόμενης αρχικοποίησης μεταβλητής | μη αναφερόμενο | [PR #54613](https://github.com/qgis/QGIS/pull/54613) | N/A |
| Το OAPIF δεν τηρεί το εύρος προβολής | [Λίστα αλληλογραφίας χρηστών QGIS](https://lists.osgeo.org/pipermail/qgis-user/2023-September/053400.html) | [PR #54617](https://github.com/qgis/QGIS/pull/54617) | [PR #54792](https://github.com/qgis/QGIS/pull/54792) |
| Να απαιτεί το QGIS μονάδες \"m\" για τις μεταβλητές συντεταγμένων προβολής σε αρχείο netCDF/CF; | [Λίστα αλληλογραφίας χρηστών QGIS](https://lists.osgeo.org/pipermail/qgis-user/2023-September/053413.html) | [GDAL PR 8407](https://github.com/OSGeo/gdal/pull/8407) | N/A |
| Συντακτικό σφάλμα από τη χρήση του == αντί του = για σύγκριση στην πρόταση WHERE | [#54608](https://github.com/qgis/QGIS/issues/54608) | Διορθώθηκε ήδη | Αδυναμία εγγραφής οποιουδήποτε πρόσθετου επιπέδου σε υπάρχουσα FGDB |
| Προσθήκη ελάχιστων πληροφοριών CRS στις εξαγωγές sqlite | [#54560](https://github.com/qgis/QGIS/issues/54560) | [PR #54630](https://github.com/qgis/QGIS/pull/54630) | [PR #54715](https://github.com/qgis/QGIS/pull/54715) |
| Σύνθετα χαρακτηριστικά στα OGC API Feature-Items έχουν κενό περιεχόμενο | [#54275](https://github.com/qgis/QGIS/issues/54275) | [PR #54631](https://github.com/qgis/QGIS/pull/54631) | [PR #54679](https://github.com/qgis/QGIS/pull/54679) |
| Πάροχος GPX: λείπει στοιχείο κατά την εισαγωγή αρχείου gpx | [#54119](https://github.com/qgis/QGIS/issues/54119) | [PR #54632](https://github.com/qgis/QGIS/pull/54632) | N/A |
| Η αποθήκευση επεξεργασιών σε μεγάλα διανυσματικά επίπεδα είναι αργή | [#53043](https://github.com/qgis/QGIS/issues/53043) | [PR #54633](https://github.com/qgis/QGIS/pull/54633) | N/A |
| QgsVectorLayerSaveAsDialog: αποεπιλογή του \'Add saved filed to map\' κατά την επιλογή προγράμματος οδήγησης PGDump (refs #54548) | [PR #54647](https://github.com/qgis/QGIS/pull/54647) | [PR #54647](https://github.com/qgis/QGIS/pull/54647) | Δεν αξίζει τον κόπο |
| Το χωρικό φιλτράρισμα πολύτμηρων πολυγώνων σε σύνολο δεδομένων shapefile είναι κατεστραμμένο | [GDAL issue 8481](https://github.com/OSGeo/gdal/issues/8481) | Δεν είναι σφάλμα |  |
| Το qgis δεν μπορεί να βρει/ταυτοποιήσει ένα πολυγωνικό στοιχείο κάνοντας κλικ σε ένα νεοδημιουργημένο (πολύ)τμήμα πολυγώνου | [#54537](https://github.com/qgis/QGIS/issues/54537) | [PR #54761](https://github.com/qgis/QGIS/pull/54761) | [PR #54782](https://github.com/qgis/QGIS/pull/54782) |
| Το qgis δεν μπορεί να βρει/ταυτοποιήσει ένα πολυγωνικό στοιχείο κάνοντας κλικ σε ένα νεοδημιουργημένο (πολύ)τμήμα πολυγώνου | [#54537](https://github.com/qgis/QGIS/issues/54537) | [GDAL PR 8483](https://github.com/OSGeo/gdal/pull/8483) | [GDAL PR 8503](https://github.com/OSGeo/gdal/pull/8503) |
| Η εξαγωγή σε υπολογιστικό φύλλο δημιουργεί αρχείο xlsx με σφάλματα κατά την εξαγωγή κενών πινάκων/επιπέδων | [#42945](https://github.com/qgis/QGIS/issues/42945) | [GDAL PR 8484](https://github.com/OSGeo/gdal/pull/8484) | [GDAL PR 8515](https://github.com/OSGeo/gdal/pull/8515) |
| Λανθασμένο bbox εξαγωγής όταν το στοιχείο διασχίζει τον αντι-μεσημβρινό (180 deg) | [#42827](https://github.com/qgis/QGIS/issues/42827) | [GDAL PR 8485](https://github.com/OSGeo/gdal/pull/8485) | Δεν αξίζει τον κόπο |
| Η QgsVectorDataProvider.changeAttributeValues() επιστρέφει True ακόμη και όταν αποτυγχάνει | [#54816](https://github.com/qgis/QGIS/issues/54816) | [PR #54905](https://github.com/qgis/QGIS/pull/54905) | [PR #54909](https://github.com/qgis/QGIS/pull/54909) |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Even Rouault (Spatialys)](https://www.spatialys.com/)
### Λειτουργία: διορθώσεις σφαλμάτων από τον Paul Blottiere (Hytech-imaging)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.28 backport commit (GitHub) |
| --- | --- | --- | --- |
| Διόρθωση κατάρρευσης (segfault) στον μετασχηματισμό συντεταγμένων | μη αναφερόμενο | [PR #54609](https://github.com/qgis/QGIS/pull/54609) | N/A |
| Λανθασμένη απόδοση για HIGHLIGHT_LABEL_ROTATION πάνω από 89° | [#54598](https://github.com/qgis/QGIS/issues/54598) | [PR #54667](https://github.com/qgis/QGIS/pull/54667) | N/A |
| Η συμβολοσειρά σύνδεσης βάσης δεδομένων είναι ορατή στη γραμμή μηνυμάτων/στα αρχεία καταγραφής QGIS | [#54437](https://github.com/qgis/QGIS/issues/54437) | [PR #54650](https://github.com/qgis/QGIS/pull/54650) | N/A |
| PostGIS Connection\'s \"Session ROLE\" δεν διατηρείται | [#54638](https://github.com/qgis/QGIS/issues/54638) | [PR #54681](https://github.com/qgis/QGIS/pull/54681) | N/A |
| Τα αρχεία παραδειγμάτων εγκαθίστανται από την κατασκευή server και επιπλέον βρίσκονται σε λάθος θέση | [#54423](https://github.com/qgis/QGIS/issues/54423) | [PR #54708](https://github.com/qgis/QGIS/pull/54708) | N/A |
| Το εργαλείο Point to Path προκαλεί κατάρρευση του QGIS | [#54686](https://github.com/qgis/QGIS/issues/54686) | [PR #54710](https://github.com/qgis/QGIS/pull/54710) | [PR #54784](https://github.com/qgis/QGIS/pull/54784) |
| Το έργο qgs/qgz δεν αποθηκεύει σωστά τη συμβολογία πλέγματος | [#54384](https://github.com/qgis/QGIS/issues/54384) | [PR #54711](https://github.com/qgis/QGIS/pull/54711) | N/A |
| Άπειρος βρόχος αν το προφίλ σχεδιάζεται εκτός του εύρους του επιπέδου | [#54349](https://github.com/qgis/QGIS/issues/54349) | [PR #54745](https://github.com/qgis/QGIS/pull/54745) | N/A |
| Διακομιστής: Δεν είναι δυνατή η ενεργοποίηση του τελικού σημείου ενημέρωσης API WFS3 (PUT/PATCH) σε επίπεδα χωρίς γεωμετρία | [#46119](https://github.com/qgis/QGIS/issues/46119) | [PR #54789](https://github.com/qgis/QGIS/pull/54789) | N/A |
| Προσθήκη προστασίας γύρω από το -of στην εντολή gdal για μαζική επεξεργασία | [#54122](https://github.com/qgis/QGIS/issues/54122) | [PR #54800](https://github.com/qgis/QGIS/pull/54800) | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η λειτουργία αναπτύχθηκε από [Paul Blottiere (Hytech-imaging)](https://hytech-imaging.fr/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Sandro Santilli (strk)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.28 backport commit (GitHub) |
| --- | --- | --- | --- |
| Να εκτυπώνεται η κενή ορθογώνια QgsRectangle ως EMPTY σε wkt | μη αναφερόμενο | [PR #54831](https://github.com/qgis/QGIS/pull/54831) | N/A |
| Διόρθωση υπολογισμού αναλογίας διαστάσεων στο QgsLayoutItemMap::zoomToExtent | μη αναφερόμενο | [PR #54827](https://github.com/qgis/QGIS/pull/54827) | N/A |
| Να μην περιλαμβάνεται ετικέτα BoundingBox στις αποκρίσεις GetFeatureInfo, όταν είναι κενή | μη αναφερόμενο | [PR #54858](https://github.com/qgis/QGIS/pull/54858) | N/A |
| Να εκτελούνται πάντα οι έλεγχοι ορθογραφίας και κελύφους αν είναι δυνατό, να τυπώνεται προειδοποίηση όταν δεν είναι | μη αναφερόμενο | [PR #54847](https://github.com/qgis/QGIS/pull/54847) | N/A |
| Βελτίωση του χειρισμού κενών ορθογωνίων | μη αναφερόμενο | [PR #54872](https://github.com/qgis/QGIS/pull/54872) | N/A |
| Εκτέλεση ορθογραφικού ελέγχου μόνο στα αλλαγμένα αρχεία στο prepare_commit.sh | μη αναφερόμενο | [PR #54893](https://github.com/qgis/QGIS/pull/54893) | N/A |
| Διόρθωση prepare_commit.sh | μη αναφερόμενο | [PR #54918](https://github.com/qgis/QGIS/pull/54918) | N/A |
| Διόρθωση υπολογισμού εύρους στο QgsSpatiaLiteProvider | μη αναφερόμενο | [PR #54917](https://github.com/qgis/QGIS/pull/54917) | N/A |
| Μη επιβολή αναλυτικής (verbose) κατασκευής στο mingw build | [#54932](https://github.com/qgis/QGIS/issues/54932) | [PR #54924](https://github.com/qgis/QGIS/pull/54924) | N/A |
| Να γίνεται πιο ρητή η έξοδος συμβολοσειράς QgsBookmark όσον αφορά το ότι είναι EMPTY | μη αναφερόμενο | [PR #54923](https://github.com/qgis/QGIS/pull/54923) | N/A |
| Διόρθωση υπολογισμού εύρους στο QgsAFSProvider | μη αναφερόμενο | [PR #54944](https://github.com/qgis/QGIS/pull/54944) | N/A |
| Προσθήκη στόχου `tags` στο make | μη αναφερόμενο | [PR #54948](https://github.com/qgis/QGIS/pull/54948) | N/A |
| Χειρισμός κενών ορθογωνίων στο QgsExtentWidget::outputExtent | μη αναφερόμενο | [PR #54953](https://github.com/qgis/QGIS/pull/54953) | N/A |
| Χειρισμός κενής τιμής στις μεθόδους QgsRectangle grow() και include() | μη αναφερόμενο | [PR #54955](https://github.com/qgis/QGIS/pull/54955) | N/A |
| Προσθήκη QgsRectangle::setNull(), με απόσυρση του setMinimal() | μη αναφερόμενο | [PR #54934](https://github.com/qgis/QGIS/pull/54934) | N/A |
| Χειρισμός κενής ορθογώνιας στο QgsRectangle::buffered | μη αναφερόμενο | [PR #54967](https://github.com/qgis/QGIS/pull/54967) | N/A |
| Διόρθωση υπολογισμού εύρους στο QgsVirtualLayerProvider | μη αναφερόμενο | [PR #54976](https://github.com/qgis/QGIS/pull/54976) | N/A |
| Προσθήκη προσωρινής στατικής μεθόδου QgsRectangle::createNull() | μη αναφερόμενο | [PR #55008](https://github.com/qgis/QGIS/pull/55008) | N/A |
| Διόρθωση testRegisterFeatureUnprojectible - Χρήση έγκυρου εύρους στο testRegisterFeatureUnprojectible | μη αναφερόμενο | [PR #55011](https://github.com/qgis/QGIS/pull/55011) | N/A |
| Να επιστρέφει η QgsGeometry::boundingBox κενό ορθογώνιο για κενή γεωμετρία | μη αναφερόμενο | [PR #55012](https://github.com/qgis/QGIS/pull/55012) | N/A |
| Να επιστρέφει η QgsGeometry::fromRect(NULL RECT) κενή γεωμετρία | μη αναφερόμενο | [PR #54954](https://github.com/qgis/QGIS/pull/54954) | N/A |
| Να μην θεωρείται null το Rectangle(0,0,0,0) - ενώ το Rectangle(1,1,1,1) δεν είναι null | [#45563](https://github.com/qgis/QGIS/issues/45563) | [PR #54646](https://github.com/qgis/QGIS/pull/54646) | N/A |
| Εκτέλεση ελέγχου διάταξης doxygen στο σενάριο prepare-commit, όταν είναι δυνατό | μη αναφερόμενο | [PR #54936](https://github.com/qgis/QGIS/pull/54936) | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Sandro Santilli (strk)](http://strk.kbt.io/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Jean Felder (Oslandia)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.28 backport commit (GitHub) |
| --- | --- | --- | --- |
| qgs3daxissettings: Σωστή ανάγνωση της αναλογίας παράθυρου προβολής σε αποθηκευμένο έργο | μη αναφερόμενο | [PR #54870](https://github.com/qgis/QGIS/pull/54870) |  |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jean Felder (Oslandia)](https://oslandia.com/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Nyall Dawson (North Road)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.28 backport commit (GitHub) |
| --- | --- | --- | --- |
| Μην εμφανίζεται βοήθεια για αλγορίθμους που δεν μπορούν να εκτελεστούν στο qgis_process | [#54914](https://github.com/qgis/QGIS/issues/54914) | [PR #54920](https://github.com/qgis/QGIS/pull/54920) | σε εκκρεμότητα |
| Διόρθωση καταρρεύσεων στον σχεδιαστή διατάξεων | [#52079](https://github.com/qgis/QGIS/issues/52079) | [PR #54907](https://github.com/qgis/QGIS/pull/54907) | Πάρα πολύ επεμβατικό |
| Διόρθωση της λογικής αυτόματης προσαρμογής μεγέθους ετικέτας διάταξης στο κείμενο | μη αναφερόμενο | [PR #54896](https://github.com/qgis/QGIS/pull/54896) | σε εκκρεμότητα |
| Διόρθωση: η εναλλαγή ορατότητας ομαδοποιημένων επιπέδων επαναφέρει τις λειτουργίες συγχώνευσης μάσκας των θυγατρικών επιπέδων | [#53088](https://github.com/qgis/QGIS/issues/53088) | [PR #54897](https://github.com/qgis/QGIS/pull/54897) | N/A |
| Να διασφαλιστεί ότι ο τονισμός ταυτοποίησης λειτουργεί για πολύ διαφανή σύμβολα | [#54830](https://github.com/qgis/QGIS/issues/54830) | [PR #54864](https://github.com/qgis/QGIS/pull/54864) | [PR #54883](https://github.com/qgis/QGIS/pull/54883) |
| Διόρθωση: οι χάρτες διάταξης αναγκάζουν σε ραστοποίηση ολόκληρης της διάταξης όταν το στοιχείο χάρτη έχει οριστεί διαφάνεια | μη αναφερόμενο | [PR #54882](https://github.com/qgis/QGIS/pull/54882) | Πάρα πολύ επεμβατικό |
| Διόρθωση κατάρρευσης στο παράθυρο συγχώνευσης στοιχείων όταν ένα πεδίο έχει οριστεί μοναδικός περιορισμός | [#54856](https://github.com/qgis/QGIS/issues/54856) | [PR #54862](https://github.com/qgis/QGIS/pull/54862) | [PR #54878](https://github.com/qgis/QGIS/pull/54878) |
| Διόρθωση αρχικού επιπέδου ζουμ κατά το άνοιγμα παραθύρων του σχεδιαστή διατάξεων | [#44421](https://github.com/qgis/QGIS/issues/44421) | [PR #54849](https://github.com/qgis/QGIS/pull/54849) | [PR #54880](https://github.com/qgis/QGIS/pull/54880) |
| Διόρθωση παγώματος κατά την εξαγωγή χαρτών 3D | [#50067](https://github.com/qgis/QGIS/issues/50067) | [PR #54845](https://github.com/qgis/QGIS/pull/54845) | Πάρα πολύ επικίνδυνο |
| Διόρθωση: οι ετικέτες διάταξης δεν αντιδρούν άμεσα σε αλλαγές όταν είναι ημιδιαφανείς | μη αναφερόμενο | [PR #54839](https://github.com/qgis/QGIS/pull/54839) | [PR #54863](https://github.com/qgis/QGIS/pull/54863) |
| Διόρθωση κατάρρευσης κατά το άνοιγμα των ιδιοτήτων ραστερ στρώματος με κατεστραμμένη πηγή δεδομένων | [#49176](https://github.com/qgis/QGIS/issues/49176) | [PR #54812](https://github.com/qgis/QGIS/pull/54812) | [PR #54838](https://github.com/qgis/QGIS/pull/54838) |
| Διόρθωση εξαίρεσης Execute SQL | [#54833](https://github.com/qgis/QGIS/issues/54833) | [PR #54837](https://github.com/qgis/QGIS/pull/54837) | [PR #54842](https://github.com/qgis/QGIS/pull/54842) |
| Καθαρισμός όλων των διαλόγων ιδιοτήτων στρωμάτων του πανέλου Browser πριν την έξοδο | [#39094](https://github.com/qgis/QGIS/issues/39094) | [PR #54808](https://github.com/qgis/QGIS/pull/54808) | [PR #54822](https://github.com/qgis/QGIS/pull/54822) |
| Αποφυγή απώλειας χαρακτηριστικών κατά τον υπολογισμό πεδίων | [#47385](https://github.com/qgis/QGIS/issues/47385) | [PR #54815](https://github.com/qgis/QGIS/pull/54815) | [PR #54879](https://github.com/qgis/QGIS/pull/54879) |
| Διόρθωση κατάρρευσης κατά την εναλλαγή μεταξύ επεξεργάσιμων/μη επεξεργάσιμων επιπέδων | [#54802](https://github.com/qgis/QGIS/issues/54802) | [PR #54813](https://github.com/qgis/QGIS/pull/54813) | N/A |
| Διόρθωση: το QgsField::ConfigurationFlag::None προκαλεί συντακτικό σφάλμα κατά την εκκίνηση της PyQGIS | μη αναφερόμενο | [PR #54809](https://github.com/qgis/QGIS/pull/54809) | N/A |
| Χειρισμός sql=\'\' ή sql=\"\" ως κενών συμβολοσειρών sql αντί για literals \'\' / \"\" | [#53736](https://github.com/qgis/QGIS/issues/53736) | [PR #54806](https://github.com/qgis/QGIS/pull/54806) | [PR #54826](https://github.com/qgis/QGIS/pull/54826) |
| Διόρθωση κατάρρευσης όταν ορισμένες σελίδες συμβόλων είναι ανοιχτές στο dock στυλ και το QGIS κλείνει ή ανοίγει νέο έργο | μη αναφερόμενο | [PR #54749](https://github.com/qgis/QGIS/pull/54749) | Πάρα πολύ επεμβατικό |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η δυνατότητα αναπτύχθηκε από τον [Nyall Dawson (North Road)](https://north-road.com/)
### Λειτουργία: διορθώσεις σφαλμάτων από τον Julien Cabieces (Oslandia)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.28 backport commit (GitHub) |
| --- | --- | --- | --- |
| Η μάσκα με σύμβολο SVG δεν λειτουργεί | [#54926](https://github.com/qgis/QGIS/issues/54926) | [PR #54927](https://github.com/qgis/QGIS/pull/54927) |  |
| Σφάλμα στη βαθμωτή συμβολογία στη γαλλική QGis 3.28.10 | [#54549](https://github.com/qgis/QGIS/issues/54549) | [PR #54943](https://github.com/qgis/QGIS/pull/54943) | [PR #54963](https://github.com/qgis/QGIS/pull/54963) |
| Το QGIS καταρρέει κατά την αναίρεση μετακίνησης στοιχείων στη διάταξη χάρτη | [#52740](https://github.com/qgis/QGIS/issues/52740) | [PR #54959](https://github.com/qgis/QGIS/pull/54959) | [PR #54969](https://github.com/qgis/QGIS/pull/54969) |
| Το QGIS καταρρέει κατά την εξαγωγή διάταξης σε PDF όταν χρησιμοποιείται συμβολογία τυχαίας γέμισης σημείων | [#54065](https://github.com/qgis/QGIS/issues/54065) | Ζήτημα poly2tri <https://github.com/jhasse/poly2tri/issues/55> |  |
| Η έκφραση ετικέτας με περισσότερους από 32767 χαρακτήρες γίνεται άκυρη κατά την εναλλαγή από το διάλογο εκφράσεων στις ιδιότητες στρώματος | [#54141](https://github.com/qgis/QGIS/issues/54141) | [PR #55051](https://github.com/qgis/QGIS/pull/55051) | [PR #55052](https://github.com/qgis/QGIS/pull/55052) |
| Η ενεργοποίηση της λειτουργίας notify/listen προκαλεί κατάρρευση του QGIS | [#54260](https://github.com/qgis/QGIS/issues/54260) | [PR #55062](https://github.com/qgis/QGIS/pull/55062) |  |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Julien Cabieces (Oslandia)](https://oslandia.com/)

{{<content-end >}}
