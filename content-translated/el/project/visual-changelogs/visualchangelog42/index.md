---
HasBanner: false
draft: false
releaseDate: '2026-07-03'
section: έργο
sidebar: true
title: Changelog για QGIS 4.2
type: visual-changelog

---
{{<content-start >}}
# Changelog για QGIS 4.2{#changelog42 }
<img src="images/projects/b7fa0af07e61fe7036f463d15cbba685c11baae2.png" class="img-responsive img-rounded center-block" />

Ημερομηνία κυκλοφορίας: 2026-07-03

Το [QGIS](https://qgis.org) (<https://qgis.org>) είναι το πιο δημοφιλές (ανοιχτού κώδικα) επιτραπέζιο Σύστημα Γεωγραφικών Πληροφοριών (GIS) στον κόσμο. Χρησιμοποιείται από ανθρώπους σε όλο τον κόσμο για προβολή, επεξεργασία, ανάλυση και κοινή χρήση χωρικών δεδομένων. Μπορεί να παραγάγει προϊόντα χαρτογραφίας επαγγελματικού επιπέδου και υποστηρίζει εκατοντάδες μορφές χωρικών δεδομένων. Το QGIS είναι μέλος έργου του OSGEO, του Open Source Geospatial Foundation που δημοκρατικοποιεί την πρόσβαση σε χωρικές πλατφόρμες (<https://osgeo.org>).

Είμαστε στην ευχάριστη θέση να ανακοινώσουμε τη νέα μεγάλη έκδοση QGIS 4.2, η οποία βασίζεται στο σταθερό θεμέλιο της ενημέρωσης Major Version 4.0 που μετέφερε τον πυρήνα του QGIS στο σύγχρονο framework Qt6. Αυτή η έκδοση περιλαμβάνει επίσης πλήθος βελτιστοποιήσεων απόδοσης και νέων λειτουργιών, μεταξύ άλλων πολλαπλές βελτιώσεις στις δυνατότητες 3D και στα εργαλεία processing.

Για μια περιήγηση-αστραπή σε όλες τις νέες λειτουργίες αυτής της έκδοσης, μπορείτε να δείτε το [βίντεο με τα κυριότερα σημεία στο YouTube](https://www.youtube.com/watch?v=5X1JKx7CXZY).

[![](https://img.youtube.com/vi/5X1JKx7CXZY/0.jpg)](https://www.youtube.com/watch?v=5X1JKx7CXZY)

Το QGIS είναι μια προσπάθεια της κοινότητας και θα θέλαμε να απευθύνουμε ένα μεγάλο ευχαριστώ στους προγραμματιστές, τους τεκμηριωτές, τους ελεγκτές και τους πολλούς ανθρώπους εκεί έξω που αφιερώνουν εθελοντικά τον χρόνο και την προσπάθειά τους (ή χρηματοδοτούν άλλους να το κάνουν) για να γίνουν δυνατές αυτές οι εκδόσεις. Από την κοινότητα του QGIS, ελπίζουμε να απολαύσετε αυτή την έκδοση!

Αν επιθυμείτε να δωρίσετε χρόνο, χρήματα ή με άλλον τρόπο να συνεισφέρετε για να κάνετε το QGIS πιο υπέροχο, παρακαλούμε περάστε από το [QGIS.ORG](https://qgis.org/) και δώστε ένα χέρι!

Το QGIS υποστηρίζεται από δωρητές και sustaining members. Μια τρέχουσα λίστα δωρητών που έχουν κάνει οικονομικές συνεισφορές, μεγάλες ή μικρές, στο έργο μπορεί να προβληθεί στη [λίστα δωρητών](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Αν θέλετε να γίνετε επίσημο sustaining member του έργου, παρακαλούμε επισκεφθείτε τη [σελίδα sustaining member](https://qgis.org/en/site/about/sustaining_members.html) για περισσότερες λεπτομέρειες. Η χορηγία του QGIS μας βοηθά να χρηματοδοτούμε τις τακτικές συναντήσεις προγραμματιστών, να συντηρούμε την υποδομή του έργου και να χρηματοδοτούμε προσπάθειες διόρθωσης σφαλμάτων. Μια πλήρης λίστα των τρεχόντων χορηγών παρέχεται παρακάτω - ένα πολύ μεγάλο ευχαριστώ σε όλους τους χορηγούς μας!

{{<fund type="active" level="flagship" >}}

[Κάντε κλικ εδώ για να δείτε όλα τα sustaining members μας]({{< ref "/funding/membership/members.md" >}})

Το QGIS είναι ελεύθερο λογισμικό και δεν έχετε καμία υποχρέωση να πληρώσετε οτιδήποτε για να το χρησιμοποιήσετε - στην πραγματικότητα, θέλουμε να ενθαρρύνουμε ανθρώπους παντού να το χρησιμοποιούν ανεξάρτητα από την οικονομική ή κοινωνική τους κατάσταση - πιστεύουμε ότι η ενδυνάμωση των ανθρώπων με εργαλεία λήψης χωρικών αποφάσεων θα έχει ως αποτέλεσμα μια καλύτερη κοινωνία για όλη την ανθρωπότητα.
## Αλλαγές που προκαλούν ασυμβατότητα
### Λειτουργία: Μετακίνηση της θέσης αποθήκευσης ρυθμίσεων QGIS4 με αυτοματοποιημένη μετανάστευση από QGIS3
Προκειμένου να αποτραπεί η καταστροφή του αρχείου διαμόρφωσης μεταξύ αλλαγών στις ρυθμίσεις χρήστη και στα δύο QGIS3 και QGIS4 στο ίδιο σύστημα, οι ρυθμίσεις QGIS 4 απομονώνονται πλέον πλήρως σε έναν ξεχωριστό κατάλογο.<br />**ΠΡΟΣΟΧΗ: Αυτό θα επηρεάσει τα αυτοματοποιημένα σενάρια εγκατάστασης, τη διαχείριση προφίλ και τις enterprise αναπτύξεις.**<br />Κατά την αρχική εκκίνηση, το QGIS4 θα πραγματοποιήσει αντιγραφή δεδομένων προφίλ χρήστη από την υπάρχουσα διαδρομή QGIS3 και θα κλωνοποιήσει τις ρυθμίσεις σε νέα διαδρομή QGIS4. Τα αυτοματοποιημένα σενάρια ανάπτυξης και διαχείρισης προφίλ πρέπει να ενημερωθούν για να στοχεύουν αυτή τη νέα θέση. Αυτό επιλύει τα αναφερόμενα προβλήματα [\#61636](https://github.com/qgis/QGIS/issues/61636) και [\#60088](https://github.com/qgis/QGIS/issues/60088).<br />Σημειώστε:
- Αυτή είναι μια μετανάστευση ΜΙΑΣ ΚΑΙ ΜΟΝΑΔΙΚΗΣ ΦΟΡΑΣ
- Η μετανάστευση διατηρεί χωρίς απώλειες τις υπάρχουσες ρυθμίσεις του ΦΟΡΤΩΜΕΝΟΥ ΠΡΟΦΙΛ ΧΡΗΣΤΗ
- Οι μετέπειτα αλλαγές προφίλ δεν θα συγχρονίζονται μεταξύ QGIS3 και QGIS4

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
## Διεπαφή Χρήστη
### Λειτουργία: Προσθήκη μενού επιπέδου για φόρτωση και αποθήκευση στυλ
Αυτή προσθέτει τις επιλογές **Load Style...** και **Save Style...** απευθείας στο μενού επιπέδου, στον υπομενού **Styles**. Αυτό θα παρέχει στους χρήστες έναν γρήγορο τρόπο φόρτωσης/αποθήκευσης στυλ σε ένα επίπεδο, χωρίς την ανάγκη ανοίγματος άλλου interface ή μενού.

<img src="images/entries/3649f31a4a1358779fd933bddce5e20161257fd9.png" class="img-responsive img-rounded" />

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
### Λειτουργία: Επεξεργασία ετικετών υπομνήματος απευθείας από το πάνελ Layers
Οι ετικέτες στοιχείων υπομνήματος (π.χ. για categorized, graduated και rule-based renderers) μπορούν πλέον να μετονομαστούν απευθείας στο πάνελ **Layers**. Το πάτημα του **F2** σε ένα στοιχείο υπομνήματος ξεκινά την επεξεργασία της ετικέτας του.

<img src="images/entries/35e66a67e68cb36039b4407ed01f1efe75c5445d.gif" class="img-responsive img-rounded" />

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ocean Winds

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
## Σύμβολα
### Λειτουργία: Προσθήκη categorized renderer για 3D Symbols
Η categorized και rule-based απόδοση είναι πλέον διαθέσιμη για τη QGIS 3D Symbology.<br />Και οι δύο υλοποιήσεις είναι παρόμοιες με τους υπάρχοντες vector renderers για στυλ 2D, ώστε οι χρήστες να έχουν οικείους ελέγχους για σκηνές 3D, ενώ έχουν εφαρμοστεί πολλαπλές βελτιώσεις API για την υποστήριξη αυτού του ισχυρού συνόλου λειτουργιών.

<img src="images/entries/c5fb95c208d6bc03a05ac923f019475a50310cb6.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από την Stadt Frankfurt am Main

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jean Felder](https://github.com/ptitjano)
### Λειτουργία: Προσθήκη physically based υλικού με υποστήριξη υφής
Προστέθηκε ένας νέος τύπος 3d υλικού για την έκθεση του physically based υλικού με πλήρη υποστήριξη texture map.<br />Οι υφές μπορούν να οριστούν για:
- βασικό χρώμα
- μεταλλικότητα
- τραχύτητα
- ambient occlusion

<img src="images/entries/ee3d3005794174302de3f65232c8cace82357987.png" class="img-responsive img-rounded" />

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Προσθήκη αρχής και τέλους trim distance στο Hashes/Markers line symbol layer
Αυτή επεκτείνει τις δυνατότητες που ήδη υπάρχουν για απλή γραμμή στα hashes και markers line symbol layers.

<img src="images/entries/bb0088d635bc91e52e14fec777c191861410d687" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από την Stadt Frankfurt am Main και την Oslandia

Αυτή η λειτουργία αναπτύχθηκε από [Julien Cabieces](https://github.com/troopa81)
### Λειτουργία: Προσθήκη data-defined ελέγχου για metal rough base, emission color
Προστέθηκε data-defined έλεγχος για metal rough base και emission color, κλείνοντας ένα από τα λίγα εναπομείναντα κενά λειτουργικότητας μεταξύ των legacy phong υλικών και του physically based υλικού.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Data defined έλεγχος κλίμακας, περιστροφής και μετατόπισης υφής phong/metal rough
Προστέθηκε data-defined έλεγχος για τον έλεγχο κλίμακας υφής, περιστροφής και μετατόπισης για πολύγωνα 3D κατά τη χρήση είτε των metal rough είτε των phong textured υλικών.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Προσθήκη προαιρετικού solid emission color στο metal rough υλικό
Ένα νέο, μη προεπιλεγμένο solid emission color setting έχει προστεθεί στο metal rough υλικό, μαζί με ένα spin box για τον έλεγχο και της έντασης της εκπομπής. Πρακτικά, αυτό επιτρέπει στους χρήστες να δημιουργούν υλικά που δεν επηρεάζονται από τον φωτισμό της σκηνής.<br />Η συνημμένη εικόνα δείχνει μια σύγκριση σκοτεινού φωτισμού σκηνής χωρίς εκπομπή, κίτρινης εκπομπής στο 100%, και κίτρινης εκπομπής στο 1000% για να επιδείξει την επίδραση αυτής της λειτουργίας.

<img src="images/entries/260c863c37dddb6f738615df50851b8eb06185bf.png" class="img-responsive img-rounded" />

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Προσθήκη υποστήριξης αδιαφάνειας στα metal rough υλικά
Τα physically based rendering υλικά υποστηρίζουν πλέον αδιαφάνεια, φέρνοντας τις δυνατότητές τους πιο κοντά στις δυνατότητες του παλαιότερου phong υλικού.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Προσθήκη ρυθμίσεων 3d υλικού στη βάση στυλ
Το QGIS περιλαμβάνει πλέον υποστήριξη διαχείρισης ρυθμίσεων 3d υλικού στη βάση στυλ (και στο διάλογο style manager).<br />Οι χρήστες μπορούν να δημιουργήσουν presets 3d υλικών και να τα διαχειρίζονται παράλληλα με άλλα αντικείμενα στυλ (π.χ. επιτρέποντας μεταδεδομένα όπως tagging, favourites κ.λπ.).

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Επιλογή άξονα up/forward για σύμβολα μοντέλου σημείου 3d
Αντί να υποθέτετε πάντα ότι το αρχείο μοντέλου έχει δημιουργηθεί με convention άξονα z up, y forward, εκτίθενται ρυθμίσεις που επιτρέπουν στους χρήστες να ορίσουν μη αυτόματα τους άξονες forward και up.<br />Αυτό διευκολύνει τη χρήση τυχαίων αρχείων obj που κατεβαίνουν από το διαδίκτυο ως σύμβολα σημείου 3d στο QGIS. Προηγούμενες λύσεις απαιτούσαν μη αυτόματη περιστροφή του συμβόλου, αλλά αυτό εμπόδιζε την επαναχρησιμοποίηση τιμών περιστροφής/κλίμακας και data-defined εκφράσεων που χρησιμοποιούνται από άλλα σύμβολα σημείου 3d.

<img src="images/entries/70b6d2509f1fb98c8a582a95c7abe3d58c22066a.png" class="img-responsive img-rounded" />

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Προσθήκη επιπλέον στοιχείων για templated line symbol layer
Παρέχονται πλέον εργαλεία για δημιουργία, μετακίνηση, περιστροφή και διαγραφή νέων markers/hashes για marker/hash line symbol layer.<br />Αυτοί οι νέοι markers θα μοιράζονται το ίδιο στυλ με τους αρχικούς markers, την ίδια selected ή ορατή κατάσταση.<br />Αυτή είναι η υλοποίηση του [QEP \#406](https://github.com/qgis/QGIS-Enhancement-Proposals/pull/356).

<img src="images/entries/ab98e9fb9b4fd3111e4329ec44cf60c777761fd6" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από την Stadt Frankfurt am Main και την Oslandia\*\*

Αυτή η λειτουργία αναπτύχθηκε από [Julien Cabieces](https://github.com/troopa81)
## Δυνατότητες 3D
### Λειτουργία: Δημιουργία περιβαλλοντικού φωτισμού από skybox
Νέα εφέ περιβαλλοντικού φωτισμού έχουν προστεθεί στα physically based υλικά όταν είναι τοποθετημένο ένα cube map skybox. Τα περιβαλλοντικά φώτα υπολογίζονται δυναμικά από τις υφές του skybox.<br />Αυτά τα εφέ χρησιμοποιούν την προσέγγιση σφαιρικών αρμονικών για την irradiance για να αποφευχθεί η ανάγκη προκατασκευασμένων υφών irradiance και να απλοποιηθεί η εμπειρία χρήστη.<br />Αυτό ενεργοποιείται μόνο όταν χρησιμοποιείται skybox (όχι το fixed gradient) και μπορεί να απενεργοποιηθεί αν επιθυμείται.

<img src="images/entries/80ed241c2adbea51749cc1d0d5d892ef17f7f6d6.png" class="img-responsive img-rounded" />

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Υποστήριξη 3D model instancing
Προστέθηκε υποστήριξη instancing για σύμβολα 3d.<br />Αυτό εισάγει μια νέα βιβλιοθήκη, tinyobjloader: https://github.com/tinyobjloader/tinyobjloader<br />Δημιουργείται το qgsobj3dutils (παρόμοιο με το qgsgltf3dutils), το οποίο φορτώνει δεδομένα OBJ σε γεωμετρία, διαβάζοντας και δημιουργώντας textured υλικό, αν υπάρχει.<br />Άλλες αλλαγές:
- Το PhongTexturedMaterial υποστηρίζει πλέον instancing υλοποιώντας το setInstancingEnabled() όπως το phong και το gooch.
- Το HighlightMaterial έχει refactoring για να αφαιρεθεί το technique από την κλήση constructor, και επίσης υλοποιεί το setInstacingEnabled() με flags. Αυτό διορθώνει επίσης ένα σφάλμα όπου προηγουμένως τα μοντέλα 3d δεν επισημαίνονταν στην προβολή 3d όταν ήταν επιλεγμένα σε 2d.

"Και αν κοιτάξεις για πολύ στην άβυσσο, η άβυσσος σε κοιτάζει κι αυτή".

<img src="images/entries/71e571c0902c1d2a576fe09198e69dc0cb7d479f.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από τον [Dominik Cindric](https://github.com/ViperMiniQ)
### Λειτουργία: Επιτρέπεται ο έλεγχος εφέ color grading χάρτη 3d
Νέες ρυθμίσεις εκτίθενται για tone mapping, προσαρμογή έκθεσης και gamma για σκηνές 3D.<br />Μια νέα ενότητα "Color Grading" στην καρτέλα "Effects" του χάρτη 3d επιτρέπει στους χρήστες να ελέγχουν αυτές τις επιλογές. Αυτό επιτρέπει στους χρήστες να τροποποιούν μια σκηνή ώστε να αποδίδεται με χρώματα πιο δραματικά και υψηλότερη αντίθεση, ή να χρησιμοποιούν εφέ bloom που μπορούν να κάνουν το πολύ έντονο εκπεμπόμενο φως να εμφανίζεται ως overexposed φως σε νυχτερινή σκηνή.

<img src="images/entries/460ceb890c6261ddc51ce3659dde777121d649e5.png" class="img-responsive img-rounded" />

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Προαιρετικά εφέ light bloom
Προστέθηκε ένα νέο physically-based εφέ light bloom, που δίνει στις φωτεινές περιοχές του χάρτη 3d ένα ρεαλιστικό bloom. Αυτό βοηθά αυτές τις περιοχές να φαίνονται πραγματικά σαν να εκπέμπουν φως, σε αντίθεση με το απλώς να έχουν φωτεινά χρώματα, και μπορεί να βοηθήσει οι σκηνές 3d να φαίνονται πολύ πιο δραματικές.

<img src="images/entries/0c981146a38a83d08ffff1f8c49193662e5cf725.png" class="img-responsive img-rounded" />

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Προσθήκη multisample anti aliasing (MSAA)
Παρέχεται μια νέα global 3D ρύθμιση που εναλλάσσει τη χρήση multisample anti-aliasing στους χάρτες 3D.

<img src="images/entries/ca69a2e049f207e2a0a57f5c5d57b3420207605c.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από τον [Dominik Cindric](https://github.com/ViperMiniQ)
### Λειτουργία: Προσθήκη gradient background σε σκηνή 3D
Το QGIS υποστηρίζει πλέον διαμορφώσιμα gradients ως εφέ background στις προβολές χάρτη 3D, παρέχοντας στους χρήστες ένα αποτελεσματικό custom skybox εφέ χωρίς υφές.

<img src="images/entries/139a726cacbde4fdffaee78e66c974efbef509c3.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από τον [Dominik Cindric](https://github.com/ViperMiniQ)
### Λειτουργία: 3D Tiles: προσθήκη υποστήριξης instancing
Προστέθηκε υποστήριξη για instanced meshes στα 3D Tiles, επιτρέποντας στους χρήστες να εμφανίζουν αποδοτικά επαναλαμβανόμενα αντικείμενα 3D όπως δέντρα ή φανάρια σε μεταβαλλόμενες θέσεις, περιστροφές και κλίμακες. Αυτή η υλοποίηση αφαιρεί τις σύνθετες δομικές διαφορές μεταξύ 3D Tiles 1.0 και 1.1 για να παρέχει seamless απόδοση.
- Υποστηρίζεται και στις προβολές χάρτη 2D και 3D.
- Οι προβολές 3D χρησιμοποιούν highly efficient GPU instanced απόδοση.
- Υποστηρίζει 3D Tiles 1.0 χρησιμοποιώντας τη μορφή i3dm.
- Υποστηρίζει 3D Tiles 1.1 μέσω glTF GPU instancing.
- Διορθώνει αυτόματα τις περιστροφές tiles για projected coordinate systems.
- Οι quantized θέσεις και οι oct-encoded περιστροφές παραμένουν μη υποστηριζόμενες.
- Τα Feature IDs δεν διαβάζονται σε αυτή την υλοποίηση.

<img src="images/entries/adb08002b421eee278c571fd52325e7e93251b69.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από το Natural Resources Canada

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Martin Dobias](https://github.com/wonder-sk)
### Λειτουργία: Προσθήκη implicit tiling για 3D Tiles
Προστέθηκε υποστήριξη για implicit tiles όπως ορίζεται στο πρότυπο 3D Tiles 1.1. Αυτή η λειτουργία βελτιώνει την απόδοση φόρτωσης και ανάλυσης μαζικών 3D datasets χρησιμοποιώντας structured subdivision schemes.<br />Η λογική εκτελείται μέσω της νέας core κλάσης `QgsCesiumImplicitTiling`, και το quadtree subdivision scheme υποστηρίζεται επί του παρόντος (με υποστήριξη octree πιθανή σε μελλοντική ενημέρωση).

<img src="images/entries/3031b5c8facbd4e11ddd450b7314d92f9684c083.png" class="img-responsive img-rounded" />

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Martin Dobias](https://github.com/wonder-sk)
### Λειτουργία: Προσθήκη διαλόγου camera controls για έλεγχο της κάμερας 3D στις συντεταγμένες χάρτη
Παρέχεται ένας νέος διάλογος για τον έλεγχο της κάμερας που κοιτάζει το XYZ στις συντεταγμένες CRS χάρτη 3D, καθώς και για τον ορισμό γωνιών pitch και heading και απόστασης από το κεντρικό σημείο.<br />Ο διάλογος αποκτά ένα κουμπί `Live update` που μιμείται τη συμπεριφορά του πάνελ Layer Styling. Όταν είναι ενεργό, οι αλλαγές ρυθμίσεων του χρήστη αντικατοπτρίζονται αυτόματα στον χάρτη 3D.<br />Αυτό δεν επηρεάζει τις τιμές που ενημερώνονται από τον χάρτη 3D. Όταν ο χρήστης μετακινεί την κάμερα, οι τιμές ενημερώνονται σε πραγματικό χρόνο, ανεξάρτητα από το checkbox `Live update`.

<img src="images/entries/1f896ef8c6f67e8a925e31712a4c543525d8987c.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από τον [Dominik Cindric](https://github.com/ViperMiniQ)
### Λειτουργία: Προσθήκη υποστήριξης για 3D composite tiles ("cmpt")
Το QGIS περιλαμβάνει πλέον υποστήριξη για το πρότυπο 3D Tiles 1.0 [Composite Tiles](https://github.com/CesiumGS/3d-tiles/blob/main/specification/TileFormats/Composite/README.adoc#tileformats-composite-composite), που συνδυάζουν πολλαπλά tiles (π.χ., b3dm ή i3dm) σε ένα αρχείο. Αυτή η υποστήριξη περιλαμβάνεται και για την απόδοση 2D και 3D.

<img src="images/entries/7196a54d0d5835b1cefa9efd8b4143c67130d5ab.png" class="img-responsive img-rounded" />

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Martin Dobias](https://github.com/wonder-sk)
### Λειτουργία: Βελτίωση ρύθμισης προβολής χάρτη 3D "Invert vertical axis".
Η ρύθμιση αντιστροφής Y για τις προβολές 3D έχει refactoring σε διαμόρφωση βασισμένη σε QFlag, αναθέτοντας ανεξάρτητο bit για κάθε σενάριο πλοήγησης (walk mode dragging, walk mode mouse captured και terrain mode).
- Οι ρυθμίσεις είναι παγκοσμίως επεξεργάσιμες μέσω combobox βασισμένου σε checkbox.
- Το C++ interface για τις προτιμήσεις αντεστραμμένου Y ενημερώνεται.
- Το Python interface παραμένει συμβατό μέσω duck-typing.

<img src="images/entries/9ae04d9318d5c9662a84821de7c113ed1f48eb66.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από [David Koňařík](https://github.com/dvdkon)
### Λειτουργία: 3d export stl
Το QGIS υποστηρίζει πλέον εξαγωγή σκηνής 3D στη μορφή [STL](https://en.wikipedia.org/wiki/STL_(file_format)), επιπλέον της υπάρχουσας functionality εξαγωγής `OBJ`. Η μορφή `STL` είναι πολύ απλούστερη από την `OBJ` και δεν χειρίζεται υφές.

<img src="images/entries/e0e80d41fe495959ba786ad4261a947b766ac321.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από την Stadt Frankfurt am Main

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jean Felder](https://github.com/ptitjano)
## Νέφη σημείων
### Λειτουργία: Προσθήκη προαιρετικής παραμέτρου overview-length στον αλγόριθμο build vpc
Προστέθηκε μια νέα προαιρετική παράμετρος `--overview-length` στον αλγόριθμο build VPC

Αυτή η λειτουργία αναπτύχθηκε από τον [Stefanos Natsis](https://github.com/uclaros)
### Λειτουργία: Προσθήκη υποστήριξης ανάγνωσης για VPC αρχεία multi-overview
Αντί για ανάλυση overview assets με το "overview" id, τώρα αναλύονται με βάση τον ρόλο "overview".<br />Τα VPC αρχεία μπορεί να περιέχουν πολλαπλά overviews ανά asset με αυθαίρετα ids. Όλα τα assets με ρόλο "overview" θεωρούνται πλέον overviews, φορτώνονται και αποδίδονται όταν γίνονται zoom out.<br />Τα `QgsPointCloudLayer` και `QgsVirtualPointCloudProvider` έχουν τώρα μια μέθοδο `overviews()` που επιστρέφει μια λίστα με όλα τα overviews, αντί για ένα μόνο.

Αυτή η λειτουργία αναπτύχθηκε από τον [Stefanos Natsis](https://github.com/uclaros)
### Λειτουργία: Προσθήκη υποστήριξης για μορφή εικονικού νέφους σημείων vpc-in-zip (.vpz)
Τα αρχεία Virtual Point Cloud (VPC) μπορούν να γίνουν αρκετά μεγάλα, και η μορφή JSON βασισμένη σε ASCII δεν βοηθά πραγματικά στο να διατηρείται το μέγεθος μικρό.<br />Αξιοποιώντας τη νέα υποστήριξη του QGIS για ανάγνωση απομακρυσμένων αρχείων `.vpc`, η ανάγκη για μικρότερο μέγεθος αρχείου είναι πιο εμφανής, και προστέθηκε υποστήριξη για τη μορφή `.vpz` που κατασκευάζεται από ένα zipped `.vpc` (παρόμοια με τα αρχεία έργου `.qgz` του QGIS που παρέχουν ένα zipped `.qgs`).

Αυτή η λειτουργία αναπτύχθηκε από τον [Stefanos Natsis](https://github.com/uclaros)
### Λειτουργία: Προσθήκη elevation shading ανά επίπεδο
Το QGIS υποστηρίζει πλέον elevation shading ανά επίπεδο συγκεκριμένα για layers νεφών σημείων. Αυτή η λειτουργία παρέχει πιο λεπτομερή οπτικό έλεγχο, αποφεύγοντας τα blending και rendering artifacts που μπορούν να συμβούν όταν το global elevation shading εφαρμόζεται σε ολόκληρη τη σκηνή χάρτη.
- Ελέγχεται μέσω extended GUI στη 2D symbology.
- Παρακάμπτει εντελώς τα artifacts global elevation shading.
- Αποτρέπει το ανεπιθύμητο blending διακριτών στοιχείων χάρτη.

<img src="images/entries/41a69a819d5d1446c2bcf2ddfcc4319bdb3b9f39.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από τον [Dominik Cindric](https://github.com/ViperMiniQ)
### Λειτουργία: Υποστήριξη arithmetic operators σε color objects στις εκφράσεις
Το QGIS υποστηρίζει πλέον τροποποίηση color objects στα δεδομένα Point Cloud απευθείας μέσα στις εκφράσεις, χρησιμοποιώντας βασικές αριθμητικές πράξεις. Αυτό απλοποιεί τον δυναμικό χειρισμό χρώματος διαχωρίζοντας αυτόματα το χρώμα στα βασικά συστατικά του και εφαρμόζοντας την μαθηματική πράξη σε κάθε κανάλι, εξαλείφοντας την ανάγκη για σύνθετους τύπους εξαγωγής συστατικών.
- Οι αριθμητικές πράξεις εφαρμόζονται απευθείας στα υποκείμενα κανάλια RGBA.
- Ο πολλαπλασιασμός λειτουργεί με το χρώμα σε οποιαδήποτε πλευρά.
- Οι άλλες πράξεις απαιτούν το χρώμα στα αριστερά.
- Αυτή η λειτουργία αποφεύγει σύνθετους τύπους εξαγωγής συστατικών χρώματος.
- Το dynamic shading βασισμένο σε attributes απλοποιείται σημαντικά.

Για παράδειγμα:

`@point_color * scale_linear( @NumberOfReturns, 0, 8, 0.5, 1 )`

<img src="images/entries/d215e96ce1bf086ec558dbf3587894a22cc75af1.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από τον [Dominik Cindric](https://github.com/ViperMiniQ)
### Λειτουργία: Τροποποίηση χρώματος renderer με έκφραση
Προστέθηκε ένας επιπλέον modifier στο point cloud renderer που καθιστά δυνατή τη χρήση εκφράσεων για την προσαρμογή χρωμάτων.<br />Όλα τα attributes του point cloud μπορούν να χρησιμοποιηθούν στην έκφραση, καθώς και το βασικό χρώμα του renderer. Οι χρήστες μπορούν να συνδυάσουν την τιμή βασικού χρώματος με ένα άλλο attribute του σημείου, όπως intensity, για να παραγάγουν καλύτερο αποτέλεσμα για point classification και styling.<br />Για παράδειγμα:<br />`@point_color * (@intensity / 65535)`

Αυτή η λειτουργία αναπτύχθηκε από τον [Dominik Cindric](https://github.com/ViperMiniQ)
## Διατάξεις Εκτύπωσης
### Λειτουργία: Προσθήκη νέας λειτουργικότητας layout chart item για εξαγωγή plot data και styling από τον renderer του source vector layer
Προστέθηκαν νέες ρυθμίσεις στα layout chart items:
- ένα toggle 'generate categories from the layer symbology' για να ταιριάζει ο X άξονας των plot series με τις κατηγορίες από τον renderer του source vector layer
- ένα toggle 'apply layer symbology colors' για να αποκτούν τα rendered charts τα χρώματα του symbol που είναι συνδεδεμένο με τον renderer του vector layer

Ο χρήστης μπορεί είτε να βασιστεί σε μια κενή series για να *count* τον αριθμό των ταιριαστών χαρακτηριστικών, είτε σε μια custom Y expression (ένα απλό πεδίο ή μια πλήρης έκφραση) για να προκύψει ένα customized sum (π.χ. μήκος γραμμών, ή ένα attribute που αναφέρεται σε τιμή που μπορεί να αθροιστεί, κ.λπ.)

<img src="images/entries/ba82a958973bddc5c128c2b24c7cd249a81d737c.png" class="img-responsive img-rounded" />

Αυτή η δυνατότητα αναπτύχθηκε από [Mathieu Pellerin](https://github.com/nirvn)
### Λειτουργία: Προσθήκη νέας επιλογής για clip ενός picture item από ένα shape-based item
Το QGIS παρέχει πλέον τη δυνατότητα clip ενός layout picture item από ένα shape-typed item.<br />Αυτό παρέχει έναν φανταστικό τρόπο να πλαισιώνετε cool shapes και να κάνετε masking elements με εικόνες (είτε δυναμικά driven από ένα atlas feature attribute είτε από static image source).<br />Το clipping ενεργοποιείται και διαμορφώνεται μέσα σε μια νέα ενότητα του πάνελ ιδιοτήτων picture item.

<img src="images/entries/08cbd88117433df3beb02050b1e690886b7ee27b.png" class="img-responsive img-rounded" />

Αυτή η δυνατότητα αναπτύχθηκε από [Mathieu Pellerin](https://github.com/nirvn)
### Λειτουργία: Βελτίωση διαχείρισης layer Geospatial PDF
Προστέθηκαν νέες επιλογές για να επιτρέπουν τα Geospatial PDF Exports να ακολουθούν τη διαμόρφωση layer tree του QGIS (ομάδες, σειρά, ονόματα, ορατότητα, group layers). Αυτό επιτρέπει στους χρήστες να διατηρούν τη δομή των επιπέδων, συμπεριλαμβανομένων των nested ομάδων, κατά την εξαγωγή σε Geospatial PDF. Αυτή η λειτουργικότητα υποστηρίζεται στα print layouts, αλλά όχι στις standard map rendering εργασίες.
- Η λειτουργία απαιτεί χάρτη χωρίς κλειδωμένα επίπεδα.
- Εξάγονται και τα ορατά και τα αόρατα project layers.
- Τα PDFs αποδίδουν custom σειρές διατηρώντας τις standard tree δομές.
- Τα feature attributes εξάγονται για όλα τα επίπεδα ή για κανένα.
- Τα group layers υποστηρίζονται ως single map layers.
- Οι ταιριαστές PDF ομάδες χειρίζονται την ορατότητα layout item απευθείας.
- Οι μη ταιριαστές PDF ομάδες εμφανίζονται στο κάτω μέρος του tree.
- Οι αμοιβαία αποκλειόμενες ομάδες επί του παρόντος δεν υποστηρίζονται.

<img src="images/entries/c4c92f09dc1381fac13768b1b52a192c9ed64eb8.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από την πόλη της Βέρνης

Αυτή η λειτουργία αναπτύχθηκε από [Germap](https://github.com/gacarrillor)
### Λειτουργία: Αλλαγή συμπεριφοράς επεξεργασίας θέσης layout guide
Προηγουμένως, η λίστα των guides στο πάνελ **Guides** της διάταξης αναταξινομούταν κάθε φορά που άλλαζε μια τιμή θέσης guide, κάνοντας την επεξεργασία άβολη. Η λίστα ταξινομείται πλέον μόνο όταν ολοκληρωθεί η επεξεργασία της τιμής. Τα guides στον layout canvas εξακολουθούν να κινούνται live καθώς αλλάζει η τιμή.

<img src="images/entries/094356e9888560e7c8219f78961d49b95c317543.gif" class="img-responsive img-rounded" />

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ocean Winds

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
## Εκφράσεις
### Λειτουργία: Προσθήκη συνάρτησης έκφρασης scale_cubic_bezier, χειρισμός bezier-cubic interpolation κατά τη μετατροπή MapBox styles
Συμπληρώνει τις υπάρχουσες scale_linear, scale_exponential συναρτήσεις και προσθέτει μια νέα bezier-cubic based μέθοδο interpolation. Αυτή χρησιμοποιείται στη συνέχεια κατά τη μετατροπή MapBox styles με τύπο interpolation "cubic-bezier".

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Προσθήκη συνάρτησης έκφρασης concat_ws
Συγχώνευση όλων των ορισμάτων εκτός του πρώτου με separators. Το πρώτο όρισμα χρησιμοποιείται ως separator.<br />Τα NULL ορίσματα αγνοούνται.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
## Διαχείριση Δεδομένων
### Λειτουργία: Προσθήκη στοιχείου μενού "Field Calculator" στην κεφαλίδα του πίνακα χαρακτηριστικών
Παρέχεται ένα νέο στοιχείο μενού "Field Calculator" στο context menu των κεφαλίδων στηλών στον πίνακα χαρακτηριστικών ενός vector layer.<br />Το παράθυρο Field Calculator θα ανοίξει με το checkbox "Update existing field" αυτόματα επιλεγμένο και το αντίστοιχο πεδίο ήδη επιλεγμένο στο combo box.<br />Η ενέργεια είναι ενεργή μόνο σε επεξεργάσιμα πεδία.

<img src="images/entries/8ade61ae18cd9ec8014958f35d175ed4e5d0ed4f.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από [Patrice Pineault](https://github.com/TurboGraphxBeige)
### Λειτουργία: Προσθήκη στήλης domain στα Fields στις ιδιότητες vector layer
Προστέθηκε μια νέα στήλη **Domain** στην καρτέλα **Fields** των vector **Layer Properties**, που δείχνει το όνομα του field domain που συνδέεται με κάθε πεδίο. Η στήλη είναι κρυφή αν ο data provider δεν υποστηρίζει field domains.

<img src="images/entries/1c3f00498dcdc50cfe69639e956828fbc74f0195.png" class="img-responsive img-rounded" />

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ocean Winds

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
## Επεξεργασία
### Λειτουργία: Δυναμική εμφάνιση feature counts child step καθώς προχωρά το model
Καθώς το model εκτελείται μέσω του designer dialog, το QGIS θα εμφανίζει πλέον ενημερωμένο count features που ρέουν μέσω των model links. Για να επιτευχθεί αυτό, εισήχθη ένα νέο flexible "badge" item που συνδέεται με βέλη.<br />Σημείωση:
- Τώρα εμφανίζουμε επίσης non-feature count outputs στα badges για βέλη, οπότε, π.χ., η τιμή numeric outputs που είναι συνδεδεμένα με έναν άλλο αλγόριθμο θα εμφανίζεται. ( Για να αποφευχθεί ακανόνιστο UI, οι συμβολοσειρές κόβονται.)
- Τα badges κληρονομούν πλέον το midpoint color των σχετιζόμενων arrow lines.
- Για λόγους απόδοσης, οι ενημερώσεις feature count περιορίζονται σε μία κάθε 100 χαρακτηριστικά.
- Επειδή δεν αναφέρουν όλοι οι αλγόριθμοι δυναμική πρόοδο feature count (π.χ., αυτοί βασισμένοι σε third-party plugin δεν το κάνουν, τουλάχιστον μέχρι ο δημιουργός του plugin να αξιοποιήσει το upgraded API για αυτό), το QGIS θα ενημερώνει πάντα τα feature counts με τις ακριβείς τελικές τιμές όταν ολοκληρωθεί η εκτέλεση ολόκληρου του model. Για αυτά τα models, ο χρήστης θα δει το count του βέλους να ενημερώνεται σε μία κίνηση στο τέλος του model, όχι καθώς εκτελείται αυτό το child.

<img src="images/entries/e78e514a83f210185705a81bc6e1a8311bc025c0.png" class="img-responsive img-rounded" />

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από το City of Canning

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Προσθήκη παραμέτρου area threshold
Το check holes processing tool περιλαμβάνει πλέον ένα threshold size που επιτρέπει στους χρήστες να φιλτράρουν τα επιστρεφόμενα αποτελέσματα. Αν το hole area είναι υψηλότερο από το παρεχόμενο threshold, τότε το hole δεν θεωρείται σφάλμα.

Αυτή η δυνατότητα αναπτύχθηκε από [Jacky Volpes](https://github.com/Djedouas)
### Λειτουργία: Προσθήκη υποστήριξης για την παράμετρο SFCGAL extend to edges στον αλγόριθμο medial axis
Με το SFCGAL 2.3, ο αλγόριθμος approximate media axis έχει μια νέα παράμετρο `extendToEdges`. Αν αυτή η παράμετρος ενεργοποιηθεί, τα endpoints του medial axis επεκτείνονται στο boundary του input polygon. Η συνημμένη εικόνα απεικονίζει τη διαφορά μεταξύ εκτέλεσης του αλγορίθμου medial axis με αυτή την επιλογή false (κόκκινο) και true (πράσινο), αντίστοιχα.

<img src="images/entries/d1cf8c4c5dd1ef1d172745817db02a6e2628191e.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από την Stadt Frankfurt am Main

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jean Felder](https://github.com/ptitjano)
### Λειτουργία: Προσθήκη processing σε user defined μενού ή toolbar
Οι χρήστες μπορούν πλέον να προσθέσουν μια processing algorithm action σε user-defined μενού ή toolbar. Όταν ενεργοποιούνται, αυτές οι ενέργειες θα ανοίγουν διάλογο για παραμετροποίηση και εκτέλεση του σχετιζόμενου processing algorithm.

<img src="images/entries/5ae9ce29dd7d2e8a7b094e3f7c129171af8a6d8f" class="img-responsive img-rounded" />

Αυτή η λειτουργία χρηματοδοτήθηκε από την Stadt Frankfurt am Main και την Oslandia

Αυτή η λειτουργία αναπτύχθηκε από [Julien Cabieces](https://github.com/troopa81)
### Λειτουργία: Random subset αλγόριθμοι ported σε C++
Οι Processing αλγόριθμοι Random extract within subsets και Random selection within subsets μεταφέρθηκαν από Python σε C++, παρέχοντας enhanced απόδοση.

Αυτή η λειτουργία αναπτύχθηκε από [Alexander Bruy](https://github.com/alexbruy)
## Επιλογές εφαρμογής και έργου
### Λειτουργία: Topocentric προβολή
Προστέθηκε υποστήριξη Topocentric CRS στο QGIS, με ένα νέο widget για τον ορισμό του σημείου αρχής της προβολής, το οποίο ενεργοποιείται όταν οι χρήστες επιλέγουν ρητά μια Topocentric CRS επιλογή από το μενού επιλογής CRS.

<img src="images/entries/405bc086bd84189e5113544155ac4ef7d85ed836.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από τον [Dominik Cindric](https://github.com/ViperMiniQ)
## Αισθητήρες
### Λειτουργία: Προσθήκη υποστήριξης για SensorThings 2.0, συμπεριλαμβανομένων των επεκτάσεων Sensing, Sampling και Relations
Το QGIS περιλαμβάνει πλέον υποστήριξη για layers που χρησιμοποιούν προδιαγραφές SensorThings 2.0, συμπεριλαμβανομένων των νέων επεκτάσεων Sensing, Sampling και Relations.<br />Αυτό εκθέτει επίσης αυτές τις επιλογές για υπηρεσίες με υποστήριξη SensorThings 2.0. Η έκδοση υπηρεσίας και οι επεκτάσεις προσδιορίζονται δυναμικά κατά τη σύνδεση σε υπηρεσία μέσω του browser ή του data source manager.

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
## Γραφήματα προφίλ
### Λειτουργία: Εμφάνιση elevation profile curve σε 3D
Το QGIS παρέχει πλέον μια επιλογή "Show Profile in 3D Views" στο μενού ρυθμίσεων profile plot, που επιτρέπει την εμφάνιση της elevation profile curve σε 3D.<br />Η καμπύλη ανακτάται από το elevation profile, και οι τιμές Z ορίζονται από τις υπολογισμένες min και max τιμές Z των δεδομένων που ταιριάζουν μέσα στην καμπύλη.<br />Polygon και line rubberbands ακολουθούν τον κέρσορα για να εμφανίσουν σε ποια θέση του elevation profile αιωρείται ο χρήστης.

<img src="images/entries/51b9332232c56ecf122b5d6205744c01a2371e42.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από τον [Dominik Cindric](https://github.com/ViperMiniQ)
## Εξερεύνηση
### Λειτουργία: Rework του τρόπου έκθεσης ESRI REST υπηρεσιών στο browser
Έγιναν αλλαγές για να βοηθήσουν στην αποσυμφόρηση του περιεχομένου ESRI REST service στο browser:
- Τα duplicate items για την ίδια υπηρεσία που εκτίθενται και ως mapserver (raster) και ως featureserver (vector) είναι πλέον κρυμμένα. Αντί αυτού, εμφανίζεται μόνο το feature server item, και η δυνατότητα φόρτωσης ως raster μετακινείται στο right-click context menu του item. Αυτό μιμείται τον τρόπο που το ArcPro εκθέτει αυτές τις υπηρεσίες, με την εξαίρεση ότι επιτρέπει τη φόρτωσή τους ΜΟΝΟ ως vectors. Δεν υπάρχει δυνατότητα φόρτωσης ως raster όταν η υπηρεσία εκθέτει τη δυνατότητα query.
- Δεν εμφανίζουμε πλέον το "All layers" pseudo layer για mapserver items. Αντί αυτού, αυτή η λειτουργικότητα μετακινήθηκε στο right-click context menu για το map service item. Αυτό αποφεύγει τη συμφόρηση του περιεχομένου υπηρεσίας στο browser με σπάνια χρησιμοποιούμενα items που δεν αντιστοιχούν στο πραγματικό περιεχόμενο της υπηρεσίας.

Χρηματοδότηση: République et canton de Genève

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Προσθήκη Refresh στο Cloud Browser item
Προστέθηκε ένα στοιχείο μενού **Refresh** στο context menu του **Cloud** item στον Browser, επιτρέποντας στους χρήστες να ανανεώνουν το item και όλα τα sub-items του.

Αυτό το χαρακτηριστικό χρηματοδοτήθηκε από την Ocean Winds

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Jan Caha](https://github.com/JanCaha)
## Πάροχοι δεδομένων
### Λειτουργία: Σημαντική επιτάχυνση του FeatureServer provider για προβολή χάρτη
Το QGIS έχει μια σημαντικά πιο performant refactored προσέγγιση για fetching δεδομένων χρησιμοποιώντας τον FeatureServer Provider, που μειώνει τον αριθμό αιτημάτων που απαιτούνται για ανάκτηση υποσυνόλου features εντός μιας δοθείσας map extent.<br />Σημειώστε ότι ο πραγματικός TOTAL αριθμός αιτημάτων για ανάκτηση ΚΑΘΕ feature από την υπηρεσία δεν αλλάζει, οπότε, για παράδειγμα, το άνοιγμα του πίνακα χαρακτηριστικών θα είχε τον ίδιο συνολικό αριθμό αιτημάτων.

<img src="images/entries/e3ea1f5568a403cb6c293d963c0b04351df8ea21.png" class="img-responsive img-rounded" />

Χρηματοδότηση: République et canton de Genève

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Ενεργοποίηση parallel provider load για AFS, AMS providers, και ορισμένες σχετικές διορθώσεις
Το QGIS έχει ενεργοποιήσει parallel provider loading για τους ArcGIS FeatureServer/MapServer providers, δίνοντας πολύ ταχύτερους χρόνους φόρτωσης έργου όταν ένα έργο περιέχει πολλαπλά FeatureServer/MapServer layers.

Χρηματοδότηση: République et canton de Genève

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
### Λειτουργία: Υποστήριξη STAC assets από άλλους cloud optimized data types και blob stores
Το QGIS έχει προσθέσει υποστήριξη για STAC assets από άλλους cloud object-store providers, συμπεριλαμβανομένων Azure και Google.<br />Αυτό επεκτείνει επιπλέον την υποστήριξη σε άλλους cloud-optimized data types πέρα από GeoTiff, όπως JPEG2000, TileDB, Point Clouds, και άλλους, εφόσον δημοσιεύονται με κατάλληλο `cloud-optimized` labelled mimetype ή δήλωση supported asset type.

Αυτή η λειτουργία αναπτύχθηκε από τον [Norman Barker](https://github.com/normanb)
## QGIS Εξυπηρετητής
### Λειτουργία: Προσθήκη υποστήριξης για HIGHLIGHT_LABELFRAME options WMS params
Νέες παράμετροι για WMS υπηρεσίες επιτρέπουν τη διαμόρφωση ιδιοτήτων frame style στις ετικέτες, μεταξύ άλλων:
- `HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR`
- `HIGHLIGHT_LABELFRAMEOUTLINECOLOR`
- `HIGHLIGHT_LABELFRAMEOUTLINEWIDTH`
- `HIGHLIGHT_LABELFRAMESIZE`

Για παράδειγμα:

`&MAP0:HIGHLIGHT_LABELFRAMEBACKGROUNDCOLOR=%23FF0000`<br />`&MAP0:HIGHLIGHT_LABELFRAMEOUTLINECOLOR=%230000FF`<br />`&MAP0:HIGHLIGHT_LABELFRAMESIZE=5`<br />`&MAP0:HIGHLIGHT_LABELFRAMEOUTLINEWIDTH=2`

<img src="images/entries/e2ce00c7b18b3fbb012ee8e08e0def43db4959c5.png" class="img-responsive img-rounded" />

Αυτή η λειτουργία αναπτύχθηκε από [Sandro Mani](https://github.com/manisandro)
### Λειτουργία: FlatGeobuf OAPIF export και διάφορες διορθώσεις
Η μορφή εξαγωγής FlatGeobuf προστέθηκε στην QGIS Server OAPIF υπηρεσία, υλοποιημένη σε συμφωνία με [QEP 414](https://github.com/qgis/QGIS-Enhancement-Proposals/blob/master/qep-414-server-oapif-jsonfg-flatgeobuf.md)

Αυτή η λειτουργία χρηματοδοτήθηκε από την [QGIS user group Germany (QGIS Anwendergruppe Deutschland e.V.)](https://www.qgis.de/)

Αυτή η λειτουργία αναπτύχθηκε από τον [Alessandro Pasotti](https://github.com/elpaso)
## Προγραμματιστικότητα
### Λειτουργία: Έκθεση λειτουργικότητας concave hull πολυγώνων
Το QGIS υποστηρίζει πλέον τον αλγόριθμο Concave Hull of Polygons από τη GEOS, ο οποίος έχει εκτεθεί στο PyQGIS.
1. Επιτρέπει polygon (και line) feature input για τον αλγόριθμο Concave Hull by Feature. Προηγουμένως, ο χρήστης έπρεπε πρώτα να εξαγάγει vertices από το polygon για να υπολογίσει το concave hull από τα σημεία, αλλά αυτή η προσέγγιση αγνοεί το εσωτερικό του polygon.
2. Προσθέτει έναν dedicated "Fill gaps between polygons" αλγόριθμο:

Σε αντίθεση με τον standard Concave Hull αλγόριθμο, ένα Concave Hull of Polygons είναι ένα (πιθανώς) μη κυρτό polygon που περιέχει όλα τα input polygons. Το υπολογιζόμενο hull γεμίζει τα κενά μεταξύ των πολυγώνων χωρίς να τέμνει τα εσωτερικά τους. Ακολουθεί αυστηρά τα εξωτερικά όρια των input πολυγώνων, επιτρέποντάς σας να γεμίζετε κενά μεταξύ τους χωρίς να παραμορφώνετε τα αρχικά σχήματά τους. Είναι ιδιαίτερα χρήσιμο για περιπτώσεις όπως γενίκευση ομάδων περιγραμμάτων κτιρίων, δημιουργία 'district' πολυγώνων γύρω από blocks, ή αφαίρεση κενών και ένωση disjoint συνόλων πολυγώνων.<br />Δείτε https://lin-ear-th-inking.blogspot.com/2022/05/concave-hulls-of-polygons.html?m=1 για περισσότερες λεπτομέρειες

Αυτή η δυνατότητα αναπτύχθηκε από [Nyall Dawson](https://github.com/nyalldawson)
## Αξιοσημείωτες διορθώσεις
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Even Rouault (Spatialys)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Το .ASC λείπει από την Raster Extraction | [\#66319](https://github.com/qgis/QGIS/issues/66319) | [PR \#66368](https://github.com/qgis/QGIS/pull/66368) | N/A |
| \[OAPIF\] Το ζουμ ενεργοποιεί λήψη ήδη φορτωμένων δεδομένων | [\#66358](https://github.com/qgis/QGIS/issues/66358) | Δεν είναι σφάλμα |  |
| Η μορφή Gdb στο QGIS θα εμφανίζει επίσης .gdbtable .gdbtablex όχι μόνο ως .gdb | [\#66279](https://github.com/qgis/QGIS/issues/66279) | Όχι σφάλμα / μη επιθυμητό |  |
| Έκθεση επιλογής διαμόρφωσης AZURE_STORAGE_SAS_TOKEN στο Browser Cloud Storage Connection | [\#66274](https://github.com/qgis/QGIS/issues/66274) | [PR \#14731](https://github.com/OSGeo/gdal/pull/14731) | N/A |
| Το φιλτράρισμα WFS προκαλεί συνολική αποτυχία εμφάνισης layer | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) | [PR \#66373](https://github.com/qgis/QGIS/pull/66373) |
| \[OAPIF\]\[server\] Το paging δεν λειτουργεί με μορφή FlatGeobuf από QGIS Server | [\#66365](https://github.com/qgis/QGIS/issues/66365) | [PR \#66399](https://github.com/qgis/QGIS/pull/66399) | N/A |
| Η μετατροπή Gml to Gml- επιτυχής, αλλά input και output δεν είναι τα ίδια στο QGIS | [\#66413](https://github.com/qgis/QGIS/issues/66413) | Δεν είναι σφάλμα |  |
| Κανένα timeout για vsicurl layers κατά τη φόρτωση έργου | [\#66496](https://github.com/qgis/QGIS/issues/66496) | [PR \#66510](https://github.com/qgis/QGIS/pull/66510) | [PR \#66539](https://github.com/qgis/QGIS/pull/66539) |
| Πίνακας χαρακτηριστικών πλέγματος: μετατροπή κενών τιμών DateTime σε συμβολοσειρές από το GDAL σε NULL | [\#66544](https://github.com/qgis/QGIS/issues/66544) | [PR \#66547](https://github.com/qgis/QGIS/pull/66547) | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η λειτουργία αναπτύχθηκε από [Even Rouault (Spatialys)](https://www.spatialys.com/en/home/)
### Λειτουργία: Διορθώσεις σφαλμάτων από τον Denis Rouzaud (OPENGIS.ch)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| QgsSettings + QGIS4.ini + πάροχος XYZ Tile = κατάρρευση | [\#66424](https://github.com/qgis/QGIS/issues/66424) | [PR \#66450](https://github.com/qgis/QGIS/pull/66450) | N/A |
| Δεν είναι δυνατή η φόρτωση επιπέδου VT μόνο από το στυλ στο παράθυρο διαλόγου (λειτουργεί στο πρόγραμμα περιήγησης) | δεν αναφέρθηκε | [PR \#66500](https://github.com/qgis/QGIS/pull/66500) | TODO |
| Κάθε εγγραφή στο widget αναφοράς σχέσεων εμφανίζεται πλάγια με τη λέξη "fix" | δεν αναφέρθηκε | [PR \#66649](https://github.com/qgis/QGIS/pull/66649) |  |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η λειτουργία αναπτύχθηκε από [Denis Rouzaud (OPENGIS.ch)](http://opengis.ch/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Alessandro Pasotti (QCooperative)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| \[OAPIF\] Το QGIS Server OGC API αναγνωρίζεται ως WFS 1.1 | [\#66362](https://github.com/qgis/QGIS/issues/66362) | [PR \#66369](https://github.com/qgis/QGIS/pull/66369) | N/A |
| \[OAPIF\] Η αλλαγή μορφής χαρακτηριστικού δεν έχει αποτέλεσμα | [\#66359](https://github.com/qgis/QGIS/issues/66359) | [PR \#66386](https://github.com/qgis/QGIS/pull/66386) | N/A |
| Το represent_value δεν λειτουργεί | [\#66339](https://github.com/qgis/QGIS/issues/66339) | [PR \#66392](https://github.com/qgis/QGIS/pull/66392) | [PR \#66436](https://github.com/qgis/QGIS/pull/66436) |
| Αφαίρεση &key=pk από τις δοκιμές memory layers | [\#66350](https://github.com/qgis/QGIS/issues/66350) | [PR \#66397](https://github.com/qgis/QGIS/pull/66397) | N/A |
| \[server\] Διόρθωση ανάγνωσης ρυθμίσεων δικτυακής cache από το περιβάλλον | [\#59613](https://github.com/qgis/QGIS/issues/59613) | [PR \#66425](https://github.com/qgis/QGIS/pull/66425) | N/A |
| \[postgres\] Διόρθωση προσθήκης χαρακτηριστικού json/b bytea σε ομάδα συναλλαγών | [\#65323](https://github.com/qgis/QGIS/issues/65323) | [PR \#66478](https://github.com/qgis/QGIS/pull/66478) | N/A |
| Δεν είναι δυνατή η φόρτωση στυλ από τη βάση δεδομένων datasource για επίπεδα χωρίς γεωμετρία. | [\#66341](https://github.com/qgis/QGIS/issues/66341) | [PR \#66486](https://github.com/qgis/QGIS/pull/66486) | N/A |
| \[expressions\] Διόρθωση του τελεστή IN nodes() | [\#66313](https://github.com/qgis/QGIS/issues/66313) | [PR \#66485](https://github.com/qgis/QGIS/pull/66485) | [PR \#66499](https://github.com/qgis/QGIS/pull/66499) |
| Κανένα timeout για vsicurl layers κατά τη φόρτωση έργου | [\#66496](https://github.com/qgis/QGIS/issues/66496) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Η αριθμομηχανή πεδίων επέτρεψε λειτουργία συμβολοσειράς \* float και το πρόγραμμα κατέρρευσε | [\#66507](https://github.com/qgis/QGIS/issues/66507) | [PR \#66508](https://github.com/qgis/QGIS/pull/66508) | N/A |
| Ο υπολογισμός ακέραιου πεδίου με "id"=@row_number προκάλεσε κατάρρευση του QGIS κατά την αποθήκευση | [\#66268](https://github.com/qgis/QGIS/issues/66268) | [PR \#66508](https://github.com/qgis/QGIS/pull/66508) | N/A |
| Κατάρρευση κατά την προσπάθεια φόρτωσης vector tiles του OpenHistoricalMap | [\#66466](https://github.com/qgis/QGIS/issues/66466) | [PR \#66533](https://github.com/qgis/QGIS/pull/66533) | N/A |
| Η έκφραση override που ορίζεται από δεδομένα σε ένα πεδίο δεν αξιολογείται μέχρι να επεξεργαστεί οποιοδήποτε πεδίο της φόρμας | [\#66504](https://github.com/qgis/QGIS/issues/66504) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Η εξαγωγή σε PostgreSQL (διαθέσιμη σύνδεση) διαγράφει τον πίνακα προέλευσης | [\#66228](https://github.com/qgis/QGIS/issues/66228) | [PR \#66536](https://github.com/qgis/QGIS/pull/66536) | [PR \#66570](https://github.com/qgis/QGIS/pull/66570) |
| Οι τύποι δεδομένων SpatiaLite δεν αναγνωρίζονται σωστά κατά τη δημιουργία query layers με SQL | [\#66329](https://github.com/qgis/QGIS/issues/66329) | [PR \#66538](https://github.com/qgis/QGIS/pull/66538) | N/A |
| Η επεξεργασία ιδιοτήτων επιπέδου για μη έγκυρο επίπεδο (κατεστραμμένη προέλευση) δεν λειτουργεί | [\#66324](https://github.com/qgis/QGIS/issues/66324) | [PR \#66607](https://github.com/qgis/QGIS/pull/66607) | Δεν συνιστάται |
| Το Qgis έχει πρόβλημα απόδοσης GeometryCollection για Gml· άλλα προγράμματα προβολής, όπως η ιστοσελίδα mygeodata, το αποδίδουν σωστά | [\#66225](https://github.com/qgis/QGIS/issues/66225) | Διπλότυπο |  |
| 3.44.7-Solothurn: Κατάρρευση κατά τη δημιουργία νέου Shapefile | [\#66220](https://github.com/qgis/QGIS/issues/66220) | [PR \#66609](https://github.com/qgis/QGIS/pull/66609) | [PR \#66648](https://github.com/qgis/QGIS/pull/66648) |
| Προσθήκη συνάρτησης inja escape() για απόδοση τιμών σε HTML | [GHSA-cr49-pm9v-m788](https://github.com/qgis/QGIS/security/advisories/GHSA-cr49-pm9v-m788) | [PR \#66616](https://github.com/qgis/QGIS/pull/66616) | [PR \#66670](https://github.com/qgis/QGIS/pull/66670) |
| Παλινδρόμηση με δεκαδικές τιμές και αρνητικό αριθμό στη βαθμίδα χρώματος στο πάνελ στυλ επιπέδου | [\#65566](https://github.com/qgis/QGIS/issues/65566) | [PR \#66619](https://github.com/qgis/QGIS/pull/66619) | [PR \#66671](https://github.com/qgis/QGIS/pull/66671) |
| QGIS Server: Η GetProjectSettings επιστρέφει το μήνυμα σφάλματος "Layer(s) not valid" με δύο επίπεδα WMS | [\#65872](https://github.com/qgis/QGIS/issues/65872) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Το ιστόγραμμα πλέγματος δεν λειτουργεί για πλέγμα με συντελεστή κλίμακας | [\#65920](https://github.com/qgis/QGIS/issues/65920) | [PR \#66640](https://github.com/qgis/QGIS/pull/66640) | TODO |
| Το Advanced Digitizing Floater δεν είναι αρκετά φαρδύ για να εμφανίσει ολόκληρη την τιμή | [\#65171](https://github.com/qgis/QGIS/issues/65171) | [PR \#66663](https://github.com/qgis/QGIS/pull/66663) | TODO |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Alessandro Pasotti (QCooperative)](https://www.qcooperative.net/)
### Λειτουργία: διορθώσεις σφαλμάτων από τον Julien Cabieces (Oslandia)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Απώλεια θέσης προσαρμοσμένης γραμμής εργαλείων | [\#65862](https://github.com/qgis/QGIS/issues/65862) | [PR \#66483](https://github.com/qgis/QGIS/pull/66483) | N/A |
| Η εξαγωγή σε PDF από τη διάταξη αλλάζει τα χρώματα | [\#42935](https://github.com/qgis/QGIS/issues/42935) | Δεν πρόκειται για σφάλμα (Ήταν ζήτημα της Adobe κατά τη γνώμη μου) |  |
| Η διάταξη εκτείνεται μέχρι την άκρη έξω από το παράθυρο του χάρτη | [\#49638](https://github.com/qgis/QGIS/issues/49638) | Διορθωμένο |  |
| Διόρθωση ασταθούς δοκιμής test_gui_fileuploader | Μη αναφερόμενο | [PR \#66543](https://github.com/qgis/QGIS/pull/66543) |  |
| Κρυφές ενέργειες από προσαρμοσμένη γραμμή εργαλείων του χρήστη εξακολουθούν να είναι ορατές. | Μη αναφερόμενο | [PR \#66620](https://github.com/qgis/QGIS/pull/66620) |  |
| Το QGIS δεν πρέπει ποτέ να poll PostGIS/WMS/WFS/etc connections εκτός αν ζητηθεί συγκεκριμένα | [\#58303](https://github.com/qgis/QGIS/issues/58303) | [PR \#66621](https://github.com/qgis/QGIS/pull/66621) | TODO |
| Ο κωδικός πρόσβασης δεν αφαιρείται όταν βρίσκεται στο τέλος του uri | Μη αναφερόμενο | [PR \#66625](https://github.com/qgis/QGIS/pull/66625) | TODO |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η λειτουργία αναπτύχθηκε από τον [Julien Cabieces (Oslandia)](https://oslandia.com/en/)
### Λειτουργία: Διορθώσεις σφαλμάτων από τον Germán Carrillo (OPENGIS.ch)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Επιτρέπεται στο QGIS η πρόσβαση σε καμπύλες από τον πάροχο OGC API | Μη αναφερόμενο | [PR \#66452](https://github.com/qgis/QGIS/pull/66452) | N/A |
| Προφίλ υψομέτρου - η αλλαγή symbology επιπέδου προκαλεί κατάρρευση του QGIS / Λάθος σειρά απόδοσης στοιχείων προφίλ υψομέτρου μετά την αλλαγή χρώματος στοιχείου προφίλ / Το προφίλ υψομέτρου παύει να σέβεται τη σειρά επιπέδων μετά την αλλαγή ιδιοτήτων επιπέδου | [\#64952](https://github.com/qgis/QGIS/issues/64952), [\#62677](https://github.com/qgis/QGIS/issues/62677), [\#64806](https://github.com/qgis/QGIS/issues/64806) | [PR \#66360](https://github.com/qgis/QGIS/pull/66360) | N/A |
| Το QGIS καταρρέει κατά την καταχώριση Custom Profile Source με ενεργή την επιλογή 'Sync Layers to Project' | [\#65056](https://github.com/qgis/QGIS/issues/65056) | [PR \#66455](https://github.com/qgis/QGIS/pull/66455) | N/A |
| Το QGIS παγώνει κατά το άνοιγμα της αριθμομηχανής πλέγματος (Το QGIS μου παγώνει όταν προσπαθώ να ανοίξω την αριθμομηχανή πλέγματος) | [\#66327](https://github.com/qgis/QGIS/issues/66327) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Διασφάλιση συνέπειας στα MultiCurves: μη επιτρέπονται NurbsCurves | Μη αναφερόμενο | [PR \#66676](https://github.com/qgis/QGIS/pull/66676) | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η λειτουργία αναπτύχθηκε από [Germán Carrillo (OPENGIS.ch)](https://opengis.ch/)
### Λειτουργία: Διορθώσεις σφαλμάτων από τον David Signer (OPENGIS.ch)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Διόρθωση displayString πεδίου για πρωτογενείς τιμές JSON | Μη αναφερόμενο | [PR \#66575](https://github.com/qgis/QGIS/pull/66575) | N/A |
| Διόρθωση λανθασμένης συμπεριφοράς ανίχνευσης widget για πεδία JSON | [\#62377](https://github.com/qgis/QGIS/issues/62377) | [PR \#66494](https://github.com/qgis/QGIS/pull/66494) | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η λειτουργία αναπτύχθηκε από [David Signer (OPENGIS.ch)](https://opengis.ch/)
### Λειτουργία: Διορθώσεις σφαλμάτων από τον Stefanos Natsis (Lutra Consulting)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Οι εγκαταστάσεις QGIS 4 στα Windows εγκαθιστούν πρόσθετο με ACL που δεν περιλαμβάνουν SYSTEM ή Administrators | [\#66515](https://github.com/qgis/QGIS/issues/66515) | [PR \#66576](https://github.com/qgis/QGIS/pull/66576) | N/A |
| Κατάρρευση κατά το κλικ σε μη διαθέσιμο επίπεδο στο πάνελ Layers | [\#65913](https://github.com/qgis/QGIS/issues/65913) | [PR \#66578](https://github.com/qgis/QGIS/pull/66578) | TODO |
| QGIS server OGC API: Οι παράμετροι Limits και offset αγνοούνται όταν αλλάζουν παράμετροι από το πρόσθετο | [\#65858](https://github.com/qgis/QGIS/issues/65858) | Διορθωμένο | [PR \#66480](https://github.com/qgis/QGIS/pull/66480) |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η δυνατότητα αναπτύχθηκε από [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Λειτουργία: Διορθώσεις σφαλμάτων από τον Loïc Bartoletti (Oslandia)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Επαναφορά της λειτουργίας του QGIS με GDAL \>= 3.13 | [commit ffdb8e3](https://github.com/qgis/QGIS/commit/ffdb8e3b27035478c533f37087505e749cc15b9b) | [PR \#66615](https://github.com/qgis/QGIS/pull/66615) | N/A |
| Το concat() επιστρέφει NULL όταν όλα τα ορίσματα είναι NULL: πρέπει να επιστρέφει κενή συμβολοσειρά | [\#65808](https://github.com/qgis/QGIS/issues/65808) | [PR \#66618](https://github.com/qgis/QGIS/pull/66618) | TODO |
| Η αφαίρεση όλων των τμημάτων μιας γεωμετρίας δημιουργεί κενή γεωμετρία αντί για NULL | [\#65453](https://github.com/qgis/QGIS/issues/65453) | Σε εξέλιξη | TODO / Δεν συνιστάται; |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Loïc Bartoletti (Oslandia)](https://oslandia.com/en/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Alexander Bruy (QCooperative)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Η διαγραμμένη τελευταία σειρά εξακολουθεί να είναι ορατή στο διάγραμμα | [\#63466](https://github.com/qgis/QGIS/issues/63466) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Απενεργοποίηση του "Χρήση μόνο χαρακτηριστικών που τέμνουν χαρακτηριστικά atlas" για layout chart item όταν δεν είναι ενεργό atlas | [\#65612](https://github.com/qgis/QGIS/issues/65612) | [PR \#66283](https://github.com/qgis/QGIS/pull/66283) | N/A |
| Διαχείριση Βάσεων Δεδομένων | [\#59470](https://github.com/qgis/QGIS/issues/59470) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Ο αλγόριθμος "Δημιουργία εικόνας προφίλ υψομέτρου" δεν προτείνει μορφές εικόνας για το αρχείο εξόδου | [\#64915](https://github.com/qgis/QGIS/issues/64915) | [PR \#66286](https://github.com/qgis/QGIS/pull/66286) | [PR \#66445](https://github.com/qgis/QGIS/pull/66445) |
| Ubuntu 23.04: η βιβλιοθήκη /usr/lib/qgis/plugins/libplugin_grass8.so δεν είναι φορτώσιμη | [\#55159](https://github.com/qgis/QGIS/issues/55159) | Δεν πρόκειται για σφάλμα/σχόλιο |  |
| Το αποτέλεσμα επιστροφής του layer_property (layer, 'type') εξαρτάται από τη γλώσσα του UI | [\#65009](https://github.com/qgis/QGIS/issues/65009) | [PR \#66300](https://github.com/qgis/QGIS/pull/66300) | [PR \#66446](https://github.com/qgis/QGIS/pull/66446) |
| Το Advanced digitizing floater δεν πρέπει να επιτρέπει την επεξεργασία όλων των πεδίων | [\#65173](https://github.com/qgis/QGIS/issues/65173) | [PR \#66303](https://github.com/qgis/QGIS/pull/66303) | [PR \#66447](https://github.com/qgis/QGIS/pull/66447) |
| Ο υπολογισμός count του Join attributes by location (summary) επιστρέφει Null | [\#40108](https://github.com/qgis/QGIS/issues/40108) | [PR \#66322](https://github.com/qgis/QGIS/pull/66322) | [PR \#66448](https://github.com/qgis/QGIS/pull/66448) |
| Μεταφορά Qt6: χρήση size_t για την τιμή επιστροφής του qHash() | [\#44351](https://github.com/qgis/QGIS/issues/44351) | [PR \#66477](https://github.com/qgis/QGIS/pull/66477) | N/A |
| Ο επιλογέας αρχείου προέλευσης εικόνας δεν ξεκινά στον φάκελο βιβλιοθήκης συμβόλων του προγράμματος (Windows) | [\#37308](https://github.com/qgis/QGIS/issues/37308) | [PR \#66342](https://github.com/qgis/QGIS/pull/66342) | [PR \#66449](https://github.com/qgis/QGIS/pull/66449) |
| TestQgsProcessingAlgsPt2::exportMeshOnGrid() | [\#48605](https://github.com/qgis/QGIS/issues/48605) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Η TestQgsProcessingAlgs::convertGpsData() αποτυγχάνει | [\#45588](https://github.com/qgis/QGIS/issues/45588) | Δεν είναι δυνατή η αναπαραγωγή/Δεν πρόκειται για σφάλμα |  |
| Η παράμετρος OPTIONS του gdal:merge δεν εμφανίζεται με execAlgorithmDialog | [\#66396](https://github.com/qgis/QGIS/issues/66396) | Δεν είναι σφάλμα |  |
| Το projects/anonymize_saved_projects δεν φαίνεται να είναι διαθέσιμο στο νέο δέντρο ρυθμίσεων | [\#65844](https://github.com/qgis/QGIS/issues/65844) | Δεν είναι σφάλμα |  |
| Σφάλμα για το αρχείο .Shp namefile | [\#62655](https://github.com/qgis/QGIS/issues/62655) | Δεν είναι σφάλμα |  |
| Δημιουργία virtual point cloud (VPC): το παράθυρο διαλόγου προσθέτει κατάληξη .las στην έξοδο | [\#61934](https://github.com/qgis/QGIS/issues/61934) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Το QGIS ισχυρίζεται ότι μπορεί να ανοίξει όλα τα αρχεία .jpg (στο Lubuntu) | [\#60911](https://github.com/qgis/QGIS/issues/60911) | [PR \#66472](https://github.com/qgis/QGIS/pull/66472) |  |
| Το QGIS θέλει να ανοίξει όλα τα αρχεία .json, συμπεριλαμβανομένων αυτών που δεν σχετίζονται με γεωδεδομένα | [\#61215](https://github.com/qgis/QGIS/issues/61215) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Η απόσταση Matrix δεν εξάγει σωστά πεδία όταν χρησιμοποιείται τύπος πίνακα N x T | [\#29165](https://github.com/qgis/QGIS/issues/29165) | [PR \#66101](https://github.com/qgis/QGIS/pull/66101) |  |
| Distance Matrix επιστρέφει λάθος εγγραφή/αποτέλεσμα όταν χρησιμοποιείται Linear Distance Matrix με k=1 | [\#45493](https://github.com/qgis/QGIS/issues/45493) | [PR \#66101](https://github.com/qgis/QGIS/pull/66101) |  |
| Τα αρχεία QLR δεν συσχετίζονται με το QGIS | [\#56844](https://github.com/qgis/QGIS/issues/56844) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Η TestQgsDatumTransformDialog αποτυγχάνει | [\#48883](https://github.com/qgis/QGIS/issues/48883) | Δεν είναι δυνατή η αναπαραγωγή |  |
| TestProcessingGui::testDatabaseSchemaWrapper() Πιάστηκε μη χειριζόμενη εξαίρεση | [\#48885](https://github.com/qgis/QGIS/issues/48885) | Δεν είναι δυνατή η αναπαραγωγή |  |
| Το στοιχείο βέλους στη διάταξη έχει αρχικό δείκτη με λάθος κατεύθυνση | [\#59078](https://github.com/qgis/QGIS/issues/59078) | [PR \#66558](https://github.com/qgis/QGIS/pull/66558) |  |
| Το User Defined CRS χάνεται | [\#57806](https://github.com/qgis/QGIS/issues/57806) | [PR \#66572](https://github.com/qgis/QGIS/pull/66572) |  |
| Raster Tools - Generate XYZ Tiles (Directory) δημιουργεί πάντα 0 tiles | [\#60069](https://github.com/qgis/QGIS/issues/60069) | Δεν είναι σφάλμα |  |
| Σφάλμα στον υπολογισμό tiles σε κάθε επίπεδο στο Generate XYZ tiles (Directory) | [\#62157](https://github.com/qgis/QGIS/issues/62157) | [PR \#66606](https://github.com/qgis/QGIS/pull/66606) | N/A |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτό το χαρακτηριστικό αναπτύχθηκε από τον [Alexander Bruy (QCooperative)](https://www.qcooperative.net/)
### Χαρακτηριστικό: Διορθώσεις σφαλμάτων από τον Nyall Dawson (North Road)
| Τίτλος Σφάλματος | URL issues.qgis.org (αν αναφέρθηκε) | URL commit (Github) | 3.44 backport commit (GitHub) |
| --- | --- | --- | --- |
| Διόρθωση deadlock κατά την απόδοση annotation layers | Μη αναφερόμενο | [PR \#66712](https://github.com/qgis/QGIS/pull/66712) | [PR \#66742](https://github.com/qgis/QGIS/pull/66742) |
| Διόρθωση καταρρεύσεων στο QgsFeatureListComboBox αν το επίπεδο έχει αποφορτωθεί | Μη αναφερόμενο | [PR \#66697](https://github.com/qgis/QGIS/pull/66697) | [PR \#66708](https://github.com/qgis/QGIS/pull/66708) |
| Κάθε εγγραφή στο widget αναφοράς σχέσεων εμφανίζεται πλάγια | Μη αναφερόμενο | [PR \#66649](https://github.com/qgis/QGIS/pull/66649) | Μη κατάλληλο |
| Διόρθωση προβληματικού widget χρωμάτων relief στο processing | Μη αναφερόμενο | [PR \#66602](https://github.com/qgis/QGIS/pull/66602) | Μη κατάλληλο |
| Διόρθωση lossy μετατροπής εικόνων από το QgsImageCache | Μη αναφερόμενο | [PR \#66585](https://github.com/qgis/QGIS/pull/66585) | Μη κατάλληλο |
| Διόρθωση κατάρρευσης κατά τον ορισμό 3d skybox με μη τετράγωνες υφές | [\#66560](https://github.com/qgis/QGIS/issues/66560) | [PR \#66580](https://github.com/qgis/QGIS/pull/66580) | N/A |
| Διόρθωση διαλείπουσας αποτυχίας δοκιμών GRASS raster | Μη αναφερόμενο | [PR \#66546](https://github.com/qgis/QGIS/pull/66546) | N/A |
| Διόρθωση προβλημάτων μεγέθους symbology σε οθόνες hidpi | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66531](https://github.com/qgis/QGIS/pull/66531) | Μη κατάλληλο |
| Διόρθωση προβλημάτων μεγέθους symbology σε οθόνες hidpi | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66530](https://github.com/qgis/QGIS/pull/66530) | Μη κατάλληλο |
| Διόρθωση προβληματικού color wheel widget σε συσκευές με pixel ratios | [\#55349](https://github.com/qgis/QGIS/issues/55349) | [PR \#66529](https://github.com/qgis/QGIS/pull/66529) | Μη κατάλληλο |
| Χρήση σωστής without loss μεθόδου αποθήκευσης χρωμάτων metal rough | Μη αναφερόμενο | [PR \#66521](https://github.com/qgis/QGIS/pull/66521) | N/A |
| Διασφάλιση ότι ο color picker ανοίγει inline για ρυθμίσεις 3d στο style dock | Μη αναφερόμενο | [PR \#66520](https://github.com/qgis/QGIS/pull/66520) | Μη κατάλληλο |
| Διόρθωση κακής ευθυγράμμισης spin boxes στο παράθυρο διαλόγου χρώματος | Μη αναφερόμενο | [PR \#66498](https://github.com/qgis/QGIS/pull/66498) | Μη κατάλληλο |
| Χρήση unlit material αντί για phong material όταν είναι πιο κατάλληλο | Μη αναφερόμενο | [PR \#66490](https://github.com/qgis/QGIS/pull/66490) | Μη κατάλληλο |
| Χαλάρωση του μέγιστου αριθμού grid ticks προς σχεδίαση | [\#45113](https://github.com/qgis/QGIS/issues/45113) | [PR \#66403](https://github.com/qgis/QGIS/pull/66403) | Μη κατάλληλο |
| Διορθώσεις εσφαλμένου μορφής HTML metadata για επίπεδα postgres | Αναφέρθηκε σε mailing list | [PR \#66402](https://github.com/qgis/QGIS/pull/66402) | Μη διαθέσιμο - μόνο qt 6 |
| Διόρθωση αργού υπολογισμού χαρακτηριστικών για φιλτραρισμένα SQL server layers | [\#64894](https://github.com/qgis/QGIS/issues/64894) | [PR \#66401](https://github.com/qgis/QGIS/pull/66401) | Μη κατάλληλο |
| Μερική διόρθωση αργών χρόνων κατασκευής widget expression builder | Μη αναφερόμενο | [PR \#66385](https://github.com/qgis/QGIS/pull/66385) | Μη κατάλληλο |
| Χρήση σωστής προεπιλεγμένης γραμματοσειράς για κείμενο legend σε σύμβολο | Σχετικό με [\#63431](https://github.com/qgis/QGIS/issues/63431) | [PR \#66384](https://github.com/qgis/QGIS/pull/66384) | Μη κατάλληλο |
| Μην εμφανίζονται προειδοποιήσεις για missing font για τη γραμματοσειρά MS Shell Dlg | [\#63431](https://github.com/qgis/QGIS/issues/63431) | [PR \#66383](https://github.com/qgis/QGIS/pull/66383) | Μη κατάλληλο |
| Προσθήκη ρητού bool operator για QgsLayerTreeNode | [\#65755](https://github.com/qgis/QGIS/issues/65755) | [PR \#66381](https://github.com/qgis/QGIS/pull/66381) | Μόνο QGIS 4 |
| WMS Διασφάλιση αποθήκευσης του συμπερασμένου CRS στις πηγές provider/layer | Μη αναφερόμενο | [PR \#66379](https://github.com/qgis/QGIS/pull/66379) | Μη κατάλληλο |
| Διόρθωση μέγιστου word wrap για κείμενο τίτλου/ομάδας/υποομάδας legend | [\#66281](https://github.com/qgis/QGIS/issues/66281) | [PR \#66338](https://github.com/qgis/QGIS/pull/66338) |  |
| Διόρθωση σφάλματος: το model είναι πολύ zoomed out κατά το άνοιγμα model designer | Μη αναφερόμενο | [PR \#66335](https://github.com/qgis/QGIS/pull/66335) | Μόνο QGIS 4 |

Αυτή η λειτουργία χρηματοδοτήθηκε από [QGIS.ORG (μέσω δωρεών και μόνιμων μελών)](https://qgis.org/)

Αυτή η δυνατότητα αναπτύχθηκε από τον [Nyall Dawson (North Road)](https://north-road.com/)

{{<content-end >}}
