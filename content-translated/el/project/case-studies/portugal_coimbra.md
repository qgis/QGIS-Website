---
HasBanner: false
archived: true
date: 2014-07-01
draft: false
featured: false
section: έργο
sidebar: true
thumbnail: images/portugal_coimbra1.png
title: Χρήση εργαλείων ανοικτού κώδικα για τον χαρακτηρισμό ενός τοπίου. Το πρόσθετο
  LecosS
type: case-study

---
{{<content-start >}}
# Χρήση εργαλείων ανοικτού κώδικα για τον χαρακτηρισμό ενός τοπίου. Το πρόσθετο LecosS
<p class="is-size-6 is-italic has-text-weight-medium">
  <span class="icon">
    <i class="fas fa-calendar-alt"></i>
  </span>
  <span>1 Ιουλίου 2014</span>
</p>

Αυτή η μελέτη περίπτωσης προκύπτει από το τελικό προσχέδιο του Μεταπτυχιακού Γεωγραφικών Συστημάτων Πληροφοριών που διδάσκεται από τη GeoPoint. Προτείναμε να μελετήσουμε ένα τοπίο χρησιμοποιώντας το πρόσθετο Landscape Ecology (LecoS) στο QGIS 2.01 Dufour. Η μελέτη διεξήχθη σε μια περιοχή της κεντρικής Πορτογαλίας, Δήμος της Coimbra, με συνολική έκταση 31940ha και έχει γεωγραφικές συντεταγμένες 40°12\'11.84\" North, 8°24\'37.15\" West. Λόγω της νέας διοικητικής αναδιοργάνωσης αυτός ο δήμος διαιρείται σε 18 ενορίες, οι οποίες είναι κυρίως αστικές περιοχές (Εικόνα 1).

<figure>
<img src="../images/portugal_coimbra1.png" class="align-left" alt="portugal_coimbra1.png" />
<figcaption>Γεωγραφική θέση του δήμου της Coimbra.</figcaption>
</figure>

Ο χαρακτηρισμός ενός τοπίου διεξάγεται χρησιμοποιώντας ποσοτικούς δείκτες σχεδιασμένους από μετρικές τοπίου. Αυτοί οι δείκτες χρησιμοποιούνται στη συνέχεια για την περιγραφή των δομικών χαρακτηριστικών του τοπίου, για την τεκμηρίωση της αλλαγής και της σχέσης τους με την εμφάνιση διαφόρων ειδών ή ομάδων ειδών (Turner et al, 2001;. Olsen et al, 2007;. Fidalgo et al. , 2009). Ο αριθμός των μετρικών είναι εξαιρετικά μεγάλος και μπορούν να υπολογιστούν στο επίπεδο τοπίου, κλάσης και κηλίδας (Turner et al, 2001;. Fidalgo et al, 2009.). Οι μετρικές μπορούν να υπολογιστούν από το Corine Land Cover, τις Χρήσεις Γης (COS 90 και COS2006) ή χάρτες κάλυψης γης που παράγουμε εμείς. Σύμφωνα με τον Martin Jung (2012), τα Landscape Ecology Stistics (Lecos) είναι ένα module του QGIS που χρησιμοποιείται για τον υπολογισμό μετρικών τοπίου σε επίπεδα raster. Το αποτέλεσμα μπορεί να είναι διαθέσιμο σε μορφή CSV.
## Μέθοδοι
Οι μετρικές τοπίου υπολογίστηκαν χρησιμοποιώντας το Corine Land Cover (CLC) των ετών 1990 και 2006. Για αυτόν τον σκοπό ήταν απαραίτητο να μετατραπούν οι καλύψεις σε μορφή raster με μέγεθος κελιού 50x50 μέτρα. Χρησιμοποιούμε το εργαλείο r.to.raster του module Grass Gis που ήταν παρόντα στην εργαλειοθήκη processing και το επίπεδο ταξινόμησης CLC που χρησιμοποιήθηκε είναι το πρώτο. Μετά τη μετατροπή των καλύψεων υπολογίζουμε τις μετρικές στο πρόσθετο Landscape Ecology (LecoS) χρησιμοποιώντας τον graphical modeler (Εικόνα 2).

<figure>
<img src="../images/portugal_coimbra3.png" class="align-left" alt="portugal_coimbra3.png" />
<figcaption>Μετρικές τοπίου υπολογισμένες για διαφορετικά έτη (1990 και 2006).</figcaption>
</figure>

Υπολογίζουμε την έκταση κάλυψης γης, την Αναλογία Τοπίου, την πυκνότητα άκρων, τον Αριθμό κηλίδων, τη Μεγαλύτερη έκταση κηλίδας, τη Μικρότερη έκταση κηλίδας, τη Μέση απόσταση κηλίδων και το Ενεργό μέγεθος πλέγματος (Πίνακας 1). Μέτρα ποικιλότητας του τοπίου υπολογίστηκαν: ο δείκτης Shannon, η Ομοιομορφία και ο δείκτης Simpson.
## Αποτελέσματα
Από την ανάλυση των υπολογισμένων μετρικών τοπίου διαπιστώθηκε ότι υπήρξε αύξηση του βαθμού ανθρώπινης διαταραχής και επομένως μεγαλύτερη κατάτμηση των χρήσεων μεταξύ 1990 και 2006. Ο αριθμός των κηλίδων των "Forest Semi Natural areas" και "Agricultural areas" μειώθηκε μεταξύ 1990 και 2006 (Πίνακας 1). Αυτή η μετρική μπορεί να μας δώσει κάποια ένδειξη οικολογικών διεργασιών που αυξάνουν ή μειώνουν τις σχέσεις μεταξύ πληθυσμών και ενδιαιτημάτων (Viana and Aranha, 2008). Αξιοσημείωτη είναι επίσης η μέση απόσταση μεταξύ κηλίδων, ένα μέτρο που μας επιτρέπει να κατανοήσουμε τον βαθμό κατάτμησης του τοπίου, η μείωση των "Forest and Semi Natural areas" από το 1990 έως το 2006 εις βάρος της αύξησης των "Artificial areas" (Πίνακας 1).

<figure>
<img src="../images/portugal_coimbra2.png" class="align-left" alt="portugal_coimbra2.png" />
<figcaption>Μοντέλο για τον υπολογισμό μετρικών τοπίου το 1990.</figcaption>
</figure>

Από το 1990 έως το 2006 η ποικιλότητα αυξήθηκε, ωστόσο είναι γνωστό ότι αυτό το αποτέλεσμα σχετίζεται άμεσα με τη μεταφορά μεταξύ κάλυψης γης, συγκεκριμένα απώλεια των "Agricultural areas" και "Forest and Semi Natural areas". Το ίδιο συνέβη με την ομοιομορφία.
## Συμπέρασμα
Ήταν δυνατό να προσδιοριστούν οι μετρικές τοπίου χρησιμοποιώντας το πρόσθετο LecoS σημειώνοντας ότι η περιοχή μελέτης παρουσιάζει προβλήματα κατάτμησης λόγω του υψηλού βαθμού ανθρώπινης διαταραχής. Το QGIS αποδείχθηκε αρκετά διαισθητικό και πολύ πρακτικό στον υπολογισμό μετρικών τοπίου χωρίς κανέναν περιορισμό. Πρόκειται πράγματι για μια ισχυρή και βιώσιμη λύση σε σύγκριση με το ιδιόκτητο λογισμικό. Στο μέλλον σκοπεύουμε να εφαρμόσουμε αυτή τη μέθοδο σε περιοχές που έχουν προβλήματα με χωροκατακτητικά είδη για να μελετήσουμε τη συμπεριφορά τους στο τοπίο.
## Αναφορές
- Fidalgo, B., R. Salas, et al. (2009). \"Estimation of plant diversity in a forested mosaic landscape: the role of landscape, habitat and patch features.\" Revista Latinoamericana de Recursos Naturales 5 (2): 65-73.
- Viana, Hélder; Aranha, José (2008) - Estudo da alteração da cobertura do solo no Parque Nacional da Peneda Gerês (1995 e 2007). Análise temporal dos padrões espaciais e avaliação quantitativa da estrutura da paisagem. X Encontro de Utilizadores de Sistemas de Informação Geográfica, 14 a 16 de Maio de 2008 -- Oeiras.
- Martin Jung (2012) LecoS - Ένα πρόσθετο QGIS για τη διεξαγωγή στατιστικών οικολογίας τοπίου, <http://plugins.qgis.org/plugins/LecoS>.
- Olsen, L., V. Dale, et al. (2007). \"Landscape patterns as indicators of ecological change at Fort Benning, Georgia, USA.\" Landscape and urban planning 79: 137-149.
- Turner, M. G., R. Gardner, et al. (2001). Landscape ecology in theory and practice: pattern and process. New York.

## Συγγραφείς
<figure>
<img src="../images/portugal_coimbra4.png" class="align-left" alt="portugal_coimbra4.png" />
<figcaption>André Duarte</figcaption>
</figure>

Το άρθρο αυτό συνεισφέρθηκε τον Ιούλιο του 2014 από τον André Duarte. Κατέχει πτυχίο Μηχανικού σε Δασικούς Πόρους και Μεταπτυχιακό Δασικών Πόρων από την Escola Superior Agrária de Coimbra. Μεταπτυχιακό στα Γεωγραφικά Συστήματα Πληροφοριών από τη Geopoint. Συνεργάζεται σήμερα με τον Grupo Portucel Soporcel.

{{<content-end >}}
