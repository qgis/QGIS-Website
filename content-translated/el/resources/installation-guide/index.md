---
Reviewed: 4 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Οδηγός εγκατάστασης
type: page

---
{{<content-start >}}
# Προγράμματα εγκατάστασης QGIS
Το QGIS είναι διαθέσιμο στα Windows, macOS, Linux, FreeBSD, OpenBSD, Android και iOS.

![Εικονίδια λειτουργικών συστημάτων](img/icons.png)

Συνιστούμε την εγκατάσταση των πακέτων Long Term Release (LTR), καθώς οι εκδόσεις LTR υπόκεινται σε πιο αυστηρές δοκιμές πριν την κυκλοφορία και λαμβάνουν τουλάχιστον έναν χρόνο ενημερώσεων διόρθωσης σφαλμάτων.

Δείτε επίσης [την κύρια σελίδα προγραμμάτων εγκατάστασης]({{< ref "download" >}}).

Για να αξιολογήσετε την επερχόμενη έκδοση και να επιτρέψετε σε μη προγραμματιστές να υποστηρίξουν την ανάπτυξη, παρέχουμε επίσης πακέτα δοκιμών (σημειώστε την [προειδοποίηση](#warning)).

Στη φάση παγώματος λειτουργιών που προηγείται μιας κυκλοφορίας (δείτε [Το χρονοδιάγραμμα κυκλοφοριών]({{< ref "roadmap#release-schedule" >}})) αυτά τα πακέτα είναι ουσιαστικά **pre-releases, τα οποία παρακαλούμε θερμά τους χρήστες να δοκιμάσουν**.
# Windows
Υπάρχουν δύο επιλογές εγκατάστασης στα Windows:
## Εκτός σύνδεσης (Standalone) προγράμματα εγκατάστασης
Τα standalone προγράμματα εγκατάστασης περιλαμβάνουν όλα όσα χρειάζεται το QGIS σε ένα ενιαίο πακέτο λήψης. Μόλις έχετε το πρόγραμμα εγκατάστασης, δεν απαιτείται internet για να ολοκληρώσετε την εγκατάσταση. Όταν είναι διαθέσιμη μια νέα κυκλοφορία, πρέπει να κατεβάσετε ξανά το πλήρες πρόγραμμα εγκατάστασης για να αναβαθμίσετε. Για αρχάριους, το standalone πρόγραμμα εγκατάστασης είναι πιθανώς ο πιο εύκολος τρόπος εγκατάστασης του QGIS:
| Έκδοση | Έκδοση | Πακέτο | Εναλλακτικό |
| --- | --- | --- | --- |
| Τελευταία Έκδοση | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | [Εγκατάσταση]({{< param "lr_msi" >}}) [Άθροισμα ελέγχου]({{< param "lr_sha" >}}) | [Torrent]({{< param "lr_msi_torrent" >}}) [Magnet]({{< param "lr_msi_magnet" >}}) [Metalink]({{< param "lr_msi_meta4" >}}) |
| Μακροχρόνια Έκδοση (LTR) | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Εγκατάσταση]({{< param "ltr_msi">}}) [Άθροισμα ελέγχου]({{< param "ltr_sha">}}) | [Torrent]({{< param "ltr_msi_torrent" >}}) [Magnet]({{< param "ltr_msi_magnet" >}}) [Metalink]({{< param "ltr_msi_meta4" >}}) |
| Ανάπτυξη | {{< param "devversion" >}} master | [Εβδομαδιαία snapshots]({{< param "weekly_msi">}}) | – |

Λόγω του μεγάλου τους μεγέθους, τα προαιρετικά πλέγματα προβολής εξαιρέθηκαν από το προεπιλεγμένο πρόγραμμα εγκατάστασης. Το QGIS θα εντοπίσει κατά την εκτέλεση πότε απαιτούνται πλέγματα για την επαναπροβολή και θα ζητήσει μη αυτόματη λήψη.

Για περιβάλλοντα όπου αυτό δεν είναι δυνατό ή είναι ασύμφορο, υπάρχουν ακόμα standalone προγράμματα εγκατάστασης που περιλαμβάνουν τα πλέγματα. Από την 4.0.1, το κανονικό πρόγραμμα εγκατάστασης είναι 0.5 GiB, ενώ το πρόγραμμα εγκατάστασης που περιλαμβάνει όλα τα πλέγματα είναι 1.2 GiB.
| Έκδοση | Έκδοση | Πακέτο | Εναλλακτικό |
| --- | --- | --- | --- |
| Τελευταία Έκδοση | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | [Εγκατάσταση]({{< param "lr_grids_msi" >}}) [Άθροισμα ελέγχου]({{< param "lr_grids_sha" >}}) | [Torrent]({{< param "lr_grids_msi_torrent" >}}) [Magnet]({{< param "lr_grids_msi_magnet" >}}) [Metalink]({{< param "lr_grids_msi_meta4" >}}) |
| Μακροχρόνια Έκδοση (LTR) | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Εγκατάσταση]({{< param "ltr_grids_msi">}}) [Άθροισμα ελέγχου]({{< param "ltr_grids_sha">}}) | [Torrent]({{< param "ltr_grids_msi_torrent" >}}) [Magnet]({{< param "ltr_grids_msi_magnet" >}}) [Metalink]({{< param "ltr_grids_msi_meta4" >}}) |

Είναι επίσης δυνατό να προσθέσετε αργότερα τα πλέγματα χρησιμοποιώντας το περιλαμβανόμενο "OSGeo4W Setup" για να εγκαταστήσετε το πακέτο `proj-data`. Ή για να χρησιμοποιήσετε το επίσης περιλαμβανόμενο εργαλείο γραμμής εντολών [projsync](https://proj.org/en/stable/apps/projsync.html) για να κατεβάσετε πλέγματα για μια συγκεκριμένη περιοχή.

Τα εβδομαδιαία στιγμιότυπα του νυχτερινού πακέτου qgis-dev του OSGeo4W προορίζονται για χρήστες που δεν μπορούν να χρησιμοποιήσουν το OSGeo4W (δείτε παρακάτω) για κάποιο λόγο ή απλώς προτιμούν αυτόνομους εγκαταστάτες. Κατά τη φάση παγώματος χαρακτηριστικών, αυτά λειτουργούν επίσης ως εγκαταστάτες **υποψήφιας έκδοσης** (release candidate).
## Πρόγραμμα εγκατάστασης μέσω διαδικτύου (OSGeo4W)
Οι πιο προχωρημένοι χρήστες του QGIS θα πρέπει να χρησιμοποιούν τα πακέτα OSGeo4W. Αυτός ο εγκαταστάτης επιτρέπει την εγκατάσταση πολλών εκδόσεων του QGIS παράλληλα και επίσης πολύ πιο αποδοτικές ενημερώσεις, καθώς με κάθε νέα έκδοση κατεβάζονται και εγκαθίστανται μόνο τα αλλαγμένα στοιχεία.

Το αποθετήριο OSGeo4W περιέχει πολλά λογισμικά από έργα OSGeo. Το QGIS και όλες οι εξαρτήσεις περιλαμβάνονται, μαζί με Python, GRASS, GDAL κ.λπ. Ο εγκαταστάτης μπορεί να εγκαταστήσει από το διαδίκτυο ή απλώς να κατεβάσει εκ των προτέρων όλα τα απαραίτητα πακέτα. Τα ληφθέντα αρχεία διατηρούνται σε τοπικό κατάλογο για μελλοντικές εγκαταστάσεις και μπορούν επίσης να χρησιμοποιηθούν για offline εγκατάσταση.

Τα βήματα εγκατάστασης είναι:
- Κατεβάστε τον [OSGeo4W Installer](https://download.osgeo.org/osgeo4w/v2/osgeo4w-setup.exe) και εκτελέστε τον.
- Επιλέξτε _Express Install_ και επιλέξτε _QGIS_ για να εγκαταστήσετε την _τελευταία έκδοση_ και/ή _QGIS LTR_ για να εγκαταστήσετε την _έκδοση μακροχρόνιας υποστήριξης_ (long term release).

Εναλλακτικά, αντί για την _Express_ εγκατάσταση, μπορείτε να χρησιμοποιήσετε την _Advanced Install_, να μεταβείτε στην ενότητα _Desktop_ και να επιλέξετε ένα ή περισσότερα από τα ακόλουθα πακέτα:
| Έκδοση | Έκδοση | Πακέτο | Περιγραφή |
| --- | --- | --- | --- |
| Τελευταία Έκδοση | {{< param "release" >}} {{< param "codename" >}} {{< param "releasenote" >}} | qgis | Έκδοση |
|  |  | qgis-rel-dev [[1]](#id1) | Νυχτερινή έκδοση (build) της επερχόμενης διορθωτικής έκδοσης |
| Μακροχρόνια Έκδοση (LTR) | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | qgis-ltr | Έκδοση |
|  |  | qgis-ltr-dev [[1]](#id1) | Νυχτερινή έκδοση της επερχόμενης διορθωτικής έκδοσης μακροχρόνιας υποστήριξης (Qt5) |
| Ανάπτυξη | {{< param "devversion" >}} master | qgis-dev [[1]](#id1) | Νυχτερινή έκδοση της αναπτυσσόμενης έκδοσης[[2]](#id2) |

{{< footnote "1" >}} Οι νυχτερινές εκδόσεις είναι debug builds (συμπεριλαμβανομένης της εξόδου αποσφαλμάτωσης που μπορεί να χρησιμοποιηθεί από τους προγραμματιστές για να κατανοήσουν καλύτερα τα προβλήματα του build).

{{< footnote "2" >}} Το 4.0 σηματοδοτεί τη μετάβαση στο Qt6. Προηγούμενες εκδόσεις του QGIS ήταν πειραματικές με Qt6. Από το 4.0 και μετά υποστηρίζεται μόνο το Qt6.

Τα πακέτα που παρατίθενται στον παραπάνω πίνακα εγκαθιστούν μόνο τις απαραίτητες εξαρτήσεις που χρειάζονται για την εκτέλεση του QGIS. Αντίστοιχα με αυτά τα πακέτα υπάρχουν επίσης meta πακέτα με το επίθημα `-full-free` και `-full`. Το `-full-free` περιέχει επιπλέον προαιρετικές εξαρτήσεις που χρησιμοποιούν ορισμένα δημοφιλή πρόσθετα (που δεν περιλαμβάνονται στην προεπιλεγμένη εγκατάσταση του QGIS). Το `-full` περιλαμβάνει όλα όσα έχει το `-full-free` και προσθέτει επίσης ιδιόκτητες επεκτάσεις όπως προγράμματα οδήγησης Oracle, ECW και MrSID.

Οι εγκαταστάσεις Express αναφέρονται στην αντίστοιχη παραλλαγή `-full` και οι αυτόνομοι εγκαταστάτες δημιουργούνται επίσης από αυτά τα σύνολα πακέτων OSGeo4W.

Οι παραλλαγές `-full-grids` περιλαμβάνουν τα προαιρετικά πλέγματα προβολής (δηλ. `-full` συν το πακέτο `proj-data`). Τα τεράστια αυτόνομα πακέτα βασίζονται σε αυτά.

Πριν από την εγκατάσταση οποιασδήποτε νυχτερινής έκδοσης, σημειώστε τις [προειδοποιήσεις](#warning) παρακάτω.
# Linux
Οι περισσότερες διανομές Linux χωρίζουν το QGIS σε αρκετά πακέτα· πιθανότατα θα χρειαστείτε τα `qgis` και `qgis-python` (για την εκτέλεση προσθέτων). Πακέτα όπως `qgis-grass` (ή `qgis-plugin-grass`), `qgis-server` μπορούν να εγκατασταθούν όταν τα χρειαστείτε.

Παρακάτω θα βρείτε συγκεκριμένες οδηγίες ανά διανομή. Για τις περισσότερες διανομές υπάρχουν οδηγίες για την εγκατάσταση της σταθερής έκδοσης του QGIS και οδηγίες για την εγκατάσταση μιας έκδοσης δοκιμής αιχμής του QGIS (σημειώστε την [προειδοποίηση](#warning)).
## Debian / Ubuntu
### Γρήγορη εκκίνηση
{{<rich-box-start icon="💁" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Στην επόμενη ενότητα θα βρείτε ΟΛΕΣ τις δυνατές επιλογές για να εγκαταστήσετε διαφορετικές εκδόσεις του QGIS σε διαφορετικές εκδόσεις Debian/Ubuntu. Αν αντιμετωπίζετε προβλήματα, επαληθεύστε αν η διανομή σας υποστηρίζεται ακόμη, καθώς τα αποθετήρια περιέχουν επίσης παλαιότερες **μη υποστηριζόμενες** διανομές με την τελευταία έκδοση του QGIS που υποστηρίχθηκε. Λάβετε υπόψη ότι αυτές ενδέχεται εν τω μεταξύ να έχουν παύσει να λειτουργούν.

{{<rich-content-end >}}

{{<rich-box-end >}}

Απλώς εγκαταστήστε το τελευταίο σταθερό QGIS ({{< param "version" >}}.x {{< param "codename" >}}) στο Debian ή Ubuntu σας χωρίς να χρειαστεί να επεξεργαστείτε αρχεία διαμόρφωσης.

{{<rich-box-start icon="🌀" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Αν και σε ορισμένα σημεία βλέπετε ‘Debian’, αυτό λειτουργεί και για ‘Ubuntu’, καθώς το ένα είναι στην πραγματικότητα symlink προς το άλλο στον διακομιστή μας.

{{<rich-content-end >}}

{{<rich-box-end >}}

Πρώτα εγκαταστήστε ορισμένα εργαλεία που θα χρειαστείτε για αυτές τις οδηγίες:
```
sudo apt install gnupg software-properties-common
```
Τώρα εγκαταστήστε το QGIS Signing Key, ώστε το λογισμικό QGIS από το αποθετήριο QGIS να θεωρείται αξιόπιστο και να εγκαθίσταται:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo wget -O /etc/apt/keyrings/qgis-archive-keyring.gpg https://download.qgis.org/downloads/qgis-archive-keyring.gpg
```
Προσθέστε το αποθετήριο QGIS για το τελευταίο σταθερό QGIS ({{< param "version" >}}.x {{< param "codename" >}}) στο `/etc/apt/sources.list.d/qgis.sources`. Ανοίξτε το αρχείο σε ένα πρόγραμμα επεξεργασίας κειμένου (π.χ. `sudo editor /etc/apt/sources.list.d/qgis.sources`) και επικολλήστε το ακόλουθο περιεχόμενο (αντικαταστήστε το `your-distributions-codename` με τον πραγματικό κωδικό ονομασίας της διανομής σας, δείτε [Διαθέσιμες ονομασίες](#available-codenames)):
```
Types: deb deb-src
URIs: https://qgis.org/debian
Suites: your-distributions-codename
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
{{<rich-box-start icon="💬" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Το `Suites` στις παραπάνω γραμμές εξαρτάται από τη διανομή σας. Η εντολή `lsb_release -cs` θα εμφανίσει το όνομα της διανομής σας.

Σε ορισμένες διανομές (όπως το Linux Mint), η εντολή `. /etc/os-release; echo "$UBUNTU_CODENAME"` θα εμφανίσει το σωστό όνομα διανομής.

Δείτε [Διαθέσιμες ονομασίες](#available-codenames).

{{<rich-content-end >}}

{{<rich-box-end >}}

Αποθηκεύστε και κλείστε το αρχείο, στη συνέχεια ενημερώστε τις πληροφορίες του αποθετηρίου σας:
```
sudo apt update
```
Για να εγκαταστήσετε το QGIS, εκτελέστε:
```
sudo apt install qgis qgis-plugin-grass
```
{{<rich-box-start icon="✍️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Προσθέστε το `qgis-server` στην παραπάνω γραμμή αν θέλετε επίσης να εγκαταστήσετε τον QGIS Server

{{<rich-content-end >}}

{{<rich-box-end >}}
### Αποθετήρια
Τα προεπιλεγμένα αποθετήρια λογισμικού Debian και Ubuntu περιέχουν συχνά παλαιότερες εκδόσεις του QGIS.

Για να έχετε νεότερες εκδόσεις, πρέπει να προσθέσετε εναλλακτικά αποθετήρια λογισμικού, προσθέτοντας μία από τις παρακάτω γραμμές deb στο αρχείο `/etc/apt/sources.list.d/qgis.sources`.

Το κύριο αποθετήριό μας περιέχει πολλές γραμμές πακέτων για αρκετές εκδόσεις **Debian και Ubuntu** με βάση τις εξαρτήσεις που παρέχουν οι μεμονωμένες διανομές.

Για το Ubuntu είχαμε επίσης παλαιότερα επιπλέον πακέτα σε ξεχωριστό αποθετήριο που βασίζονταν στο [ubuntugis](https://launchpad.net/~ubuntugis), το οποίο περιείχε πιο ενημερωμένες εκδόσεις άλλων πακέτων GIS από το ίδιο το Ubuntu για εκδόσεις LTS. Αν τα θέλετε, πρέπει επίσης να συμπεριλάβετε το ubuntugis-unstable ppa στο αρχείο /etc/apt/sources.list.d/qgis.list (δείτε την [τεκμηρίωση ubuntugis](https://trac.osgeo.org/ubuntugis/wiki/UbuntuGISRepository)).

{{<rich-box-start icon="💁" layoutClass="tips" mode="html" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Τα πακέτα έκδοσης παράγονται μόνο μία φορά, λίγο μετά την κυκλοφορία μιας νέας έκδοσης. Καθώς οι ασταθείς, μη κυκλοφορημένες εκδόσεις debian (testing) και το ubuntugis-unstable μπορούν να έχουν αλλαγές βιβλιοθηκών, τα πακέτα ενδέχεται αργά ή γρήγορα να χαλάσουν για αυτούς τους στόχους, όταν η ανάπτυξη στο debian, ubuntu ή ubuntugis-unstable προχωρά και αλλάζουν τα πακέτα τους που χρησιμοποιούνται ως εξαρτήσεις στο QGIS. Σε αυτή την περίπτωση μπορείτε είτε:
- να μεταβείτε σε μια σταθερή έκδοση debian και να χρησιμοποιήσετε τα κυκλοφορημένα πακέτα για αυτή,
- να περιμένετε την επόμενη διορθωτική έκδοση (προγραμματισμένη για {{< param "nextpointreleasedate" >}}), η οποία συμβαίνει κάθε μήνα και θα περιλαμβάνει τις ενημερωμένες εξαρτήσεις,
- να μεταβείτε σε ένα νυχτερινό αποθετήριο (διαθέσιμο για τους **δύο** κλάδους έκδοσης και το master) των οποίων τα πακέτα αναδομούνται τακτικά και θα αναλάβουν επίσης αυτόματα τις ενημερωμένες εξαρτήσεις ή
- να δημιουργήσετε το δικό σας σύνολο πακέτων (δείτε [build-debian-packages](https://github.com/qgis/QGIS/blob/master/INSTALL.md#310-building-debian-packages)).

{{<rich-content-end >}}

{{<rich-box-end >}}

Γραμμές πακέτων:
| Έκδοση | Έκδοση | Περιγραφή | Αποθήκη |
| --- | --- | --- | --- |
| Τελευταία Έκδοση | {{< param "version" >}}.x {{< param "codename" >}} {{< param "releasenote">}} | Έκδοση για **Debian και Ubuntu** | https://qgis.org/debian <br> https://qgis.org/ubuntu |
|  |  | Έκδοση με εξαρτήσεις ubuntugis-unstable | https://qgis.org/ubuntugis |
|  |  | Νυχτερινή έκδοση της επερχόμενης διορθωτικής έκδοσης για Debian και Ubuntu | https://qgis.org/debian-nightly-release <br> https://qgis.org/ubuntu-nightly-release |
|  |  | Νυχτερινή έκδοση της επερχόμενης διορθωτικής έκδοσης με εξαρτήσεις ubuntugis-unstable | https://qgis.org/ubuntugis-nightly-release |
| Αποθετήριο έκδοσης μακροχρόνιας υποστήριξης | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | Έκδοση για **Debian και Ubuntu** | https://qgis.org/debian-ltr https://qgis.org/ubuntu-ltr |
|  |  | Έκδοση με εξαρτήσεις ubuntugis-unstable | https://qgis.org/ubuntugis-ltr |
|  |  | Νυχτερινή έκδοση της επερχόμενης διορθωτικής έκδοσης για Debian και Ubuntu | https://qgis.org/debian-nightly-ltr <br> https://qgis.org/ubuntu-nightly-ltr |
|  |  | Νυχτερινή έκδοση της επερχόμενης διορθωτικής έκδοσης με εξαρτήσεις ubuntugis-unstable | https://qgis.org/ubuntugis-nightly-ltr |
| Αναπτυσσόμενη έκδοση | {{< param "devversion" >}} master | Νυχτερινή έκδοση για **Debian και Ubuntu** [[2]](#id2) | https://qgis.org/debian-nightly <br> https://qgis.org/ubuntu-nightly |
|  |  | Νυχτερινή έκδοση με εξαρτήσεις ubuntugis-unstable [[2]](#id2) | https://qgis.org/ubuntugis-nightly |

{{< footnote "2" >}} Οι νυχτερινές εκδόσεις είναι debug builds (συμπεριλαμβανομένης της εξόδου αποσφαλμάτωσης)

<small>
Επόμενη διορθωτική έκδοση: {{< param "nextpointreleasedate" >}}

Επόμενη έκδοση: {{< param "nextreleasedate" >}}

(Για περισσότερες ημερομηνίες δείτε το χρονοδιάγραμμα εκδόσεων στο [Οδικός χάρτης]({{< ref "resources/roadmap" >}})) </small>
#### Υποστηριζόμενες εκδόσεις διανομών:{#available-codenames }
| Διανομή | Έκδοση | Κωδική ονομασία | Μόνο LTR[[1]](#id1) | ubuntugis[[2]](#id2) |
| --- | --- | --- | --- | --- |
| Debian | 12.x (oldstable) | bookworm | ναι |  |
|  | 13.x (stable) | trixie[[3]](#id3) |  |  |
|  | unstable | sid |  |  |
| Ubuntu | 26.04 (LTS) | resolute[[5]](#id5) |  |  |
|  | 25.10 | questing[[4]](#id4) |  |  |
|  | 25.04 | plucky[[3]](#id3) |  |  |
|  | 24.04 (LTS) | noble | ναι | ναι |
|  | 22.04 (LTS) | jammy | ναι | ναι |

{{< footnote "1" >}} διαθέσιμες εξαρτήσεις στο debian/ubuntu που δεν είναι έτοιμες για QGIS 4 (Qt6 ή εξαρτημένο πακέτο, python ή sip πολύ παλιό)

{{< footnote "2" >}} builds με βάση τις εξαρτήσεις ubuntugis

{{< footnote "3" >}} από την 3.40.8/3.44.0 και μετά

{{< footnote "4" >}} από την 3.40.11/3.44.3 και μετά

{{< footnote "5" >}} από την 4.0.1/3.44.9 και μετά

Για να χρησιμοποιήσετε το αρχείο του QGIS, πρέπει πρώτα να προσθέσετε το δημόσιο κλειδί του αποθετηρίου του αρχείου:
```
wget https://download.qgis.org/downloads/qgis-archive-keyring.gpg
gpg --no-default-keyring --keyring ./qgis-archive-keyring.gpg --list-keys
```
Το αποτέλεσμα θα πρέπει να είναι:
```
./qgis-archive-keyring.gpg
--------------------------
pub   rsa4096 2022-08-08 [SCEA] [expires: 2027-08-08]
      2D7E3441A707FDB3E7059441D155B8E6A419C5BE
uid           [ unknown] QGIS Archive Automatic Signing Key (2022-2027) <qgis-developer@lists.osgeo.org>
```
Αφού επαληθεύσετε το αποτέλεσμα, μπορείτε να εγκαταστήσετε το κλειδί με:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo cp qgis-archive-keyring.gpg /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Εναλλακτικά, μπορείτε να κατεβάσετε απευθείας το κλειδί χωρίς χειροκίνητη επαλήθευση:
```
sudo mkdir -m755 -p /etc/apt/keyrings  # not needed since apt version 2.4.0 like Debian 12 and Ubuntu 22 or newer
sudo wget -O /etc/apt/keyrings/qgis-archive-keyring.gpg https://download.qgis.org/downloads/qgis-archive-keyring.gpg
```
Με το keyring στη θέση του μπορείτε να προσθέσετε το αποθετήριο. Δημιουργήστε ή ανοίξτε για επεξεργασία το αρχείο `/etc/apt/sources.list.d/qgis.sources` (π.χ. `sudo editor /etc/apt/sources.list.d/qgis.sources`) και προσθέστε το ακόλουθο περιεχόμενο (αντικαταστήστε τα `*repository*` και `*codename*` με τιμές από τον παραπάνω πίνακα):
```
Types: deb deb-src
URIs: *repository*
Suites: *codename*
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Παράδειγμα για την τελευταία έκδοση μακροχρόνιας υποστήριξης για Ubuntu 22.04 Jammy:
```
Types: deb deb-src
URIs: https://qgis.org/ubuntu-ltr
Suites: jammy
Architectures: amd64
Components: main
Signed-By: /etc/apt/keyrings/qgis-archive-keyring.gpg
```
Στη συνέχεια, πληκτρολογήστε τις παρακάτω εντολές για να εγκαταστήσετε το QGIS:
```
sudo apt update
sudo apt install qgis qgis-plugin-grass
```
Αν θέλετε να εγκαταστήσετε τον QGIS Server, πληκτρολογήστε:
```
sudo apt update
sudo apt install qgis-server --no-install-recommends --no-install-suggests
# if you want to install server Python plugins
apt install python3-qgis
```
{{<rich-box-start icon="💁" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Παρακαλώ αφαιρέστε όλα τα πακέτα QGIS και GRASS που ενδέχεται να έχετε εγκαταστήσει από άλλα αποθετήρια πριν από την ενημέρωση.

{{<rich-content-end >}}

{{<rich-box-end >}}
## Flatpak
{{<rich-box-start icon="💡" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Το Flatpak είναι μια καθολική μορφή πακέτου για όλες τις διανομές Linux. Τα πακέτα είναι απομονωμένα από το σύστημα, κάτι που μπορεί να έχει οφέλη ασφάλειας και σταθερότητας. Για παράδειγμα, μπορείτε να χρησιμοποιήσετε την τελευταία έκδοση του QGIS σε μια σταθερή διανομή.

Τα Flatpaks εγκαθίστανται προεπιλεγμένα για όλους τους χρήστες, αλλά μπορούν επίσης να εγκατασταθούν μόνο για έναν χρήστη με το όρισμα `--user`.

Μόνο χρήστες με δικαίωμα `sudo` μπορούν να αλλάξουν εφαρμογές και αποθετήρια Flatpak σε όλο το σύστημα, αλλά όλοι οι χρήστες μπορούν να τα ενημερώσουν. Αυτό μπορεί να είναι χρήσιμο σε διαχειριζόμενα μηχανήματα.

{{<rich-content-end >}}

{{<rich-box-end >}}

Υπάρχει ένα Flatpak που συντηρείται από την κοινότητα του Flathub μόνο για το QGIS Stable.

Για γενικές σημειώσεις εγκατάστασης, δείτε [τον ιστότοπο του Flathub](https://flatpak.org/setup).

[Εδώ μπορείτε να βρείτε το QGIS στο Flathub](https://flathub.org/apps/details/org.qgis.qgis).

Για εγκατάσταση:
```
flatpak install flathub org.qgis.qgis
```
Θα σας ζητηθεί η έκδοση του QGIS που θέλετε να χρησιμοποιήσετε.

Η εφαρμογή θα πρέπει να εμφανιστεί στο launcher εφαρμογών σας· εναλλακτικά, χρησιμοποιήστε αυτή την εντολή:
```
flatpak run org.qgis.qgis
```
Για να ενημερώσετε τις εφαρμογές Flatpak, συμπεριλαμβανομένου του QGIS:
```
flatpak update
```
Σε ορισμένες διανομές, μπορεί επίσης να χρειαστεί να εγκαταστήσετε τα πακέτα `xdg-desktop-portal`, μαζί με `xdg-desktop-portal-gtk`, `xdg-desktop-portal-kde` ή `xdg-desktop-portal-cosmic` προκειμένου να εμφανίζονται τα διάλογα αρχείων.

Δείτε τα [αρχεία Flathub εδώ](https://github.com/flathub/org.qgis.qgis) και [αναφέρετε προβλήματα εδώ](https://github.com/flathub/org.qgis.qgis/issues).
### Εμφάνιση έκδοσης runtime
Αν χρειάζεστε τις ακόλουθες προσθήκες, θέλετε να γνωρίζετε ποιο runtime χρησιμοποιεί το QGIS:
```
flatpak info org.qgis.qgis --show-runtime
```
### Υποστήριξη επεκτάσεων
Αν χρειάζεται να εγκαταστήσετε επιπλέον ενότητες Python, επειδή τις χρειάζεται ένα πρόσθετο, μπορείτε να εγκαταστήσετε την ενότητα με (εδώ εγκαθιστώντας την ενότητα `scipy`):
```
flatpak run --devel --command=pip3 org.qgis.qgis install scipy --user

# NOTE: you will likely get an error like: "error: runtime/org.kde.Sdk/x86_64/VERSION not installed" then also do:
flatpak install runtime/org.kde.Sdk/x86_64/VERSION
```
### Απόδοση HTML
Αν θέλετε να χρησιμοποιήσετε HTML, για παράδειγμα σε διατάξεις χαρτών, χρειάζεται το `QtWebkit`. Μπορείτε να το εγκαταστήσετε από τη γραμμή εντολών flatpak
```
flatpak install app/io.qt.qtwebkit.BaseApp/x86_64/VERSION
# ⚠️ WARNING: This is considered insecure and is therefore not provided by default.
```
## Fedora
{{<rich-box-start icon="🙋‍♂️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Δεν είναι συνηθισμένη πρακτική η εγκατάσταση τόσο πελατειακών όσο και διακομιστικών εφαρμογών στο ίδιο μηχάνημα.

{{<rich-content-end >}}

{{<rich-box-end >}}

Για να αποκτήσετε πακέτα για παραλλαγές Fedora χρησιμοποιώντας το `dnf`, πληκτρολογήστε:
```
sudo dnf install qgis python3-qgis qgis-grass qgis-server
```
Αν χρησιμοποιείτε **Fedora Atomic Desktops**, έχετε 3 επιλογές:
1. Εγκατάσταση του Flatpak

Το Flatpak είναι ο συνιστώμενος τρόπος εγκατάστασης πακέτων σε Fedora Atomic Desktops, [μεταβείτε απευθείας στις οδηγίες](#flatpak).
2. Εγκατάσταση του QGIS στο σύστημα

Αυτή είναι η ευκολότερη μέθοδος, εξοικονομεί δεδομένα και χώρο δίσκου, αλλά θα επιβραδύνει ελαφρώς τις ενημερώσεις του συστήματος
```
rpm-ostree install qgis python3-qgis qgis-grass qgis-server
```
3. Εγκατάσταση σε toolbox ή distrobox

Ακολουθήστε το `toolbx` και `distrobox` [οδηγίες](#distrobox--toolbx).

Το Fedora εναλλάσσεται μεταξύ της τρέχουσας έκδοσης του QGIS και των εκδόσεων LTR. Ο ασταθής κλάδος "Rawhide" θα κυκλοφορεί νεότερες αλλά ενδεχομένως buggy εκδόσεις του QGIS.
| Διανομή | Έκδοση | Έκδοση QGIS |
| --- | --- | --- |
| Fedora | 40 | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote" >}} |
|  | 41 | {{< param "ltrversion" >}}.x {{< param "ltrcodename" >}} {{< param "ltrnote">}} |
|  | 42 | {{< param "version" >}}.x {{< param "codename" >}} {{< param "releasenote">}} |

Πάντα ενημερωμένες πληροφορίες έκδοσης:
- [QGIS](https://packages.fedoraproject.org/pkgs/qgis/qgis)
- [QGIS-GRASS](https://packages.fedoraproject.org/pkgs/qgis/qgis-grass)

## NixOS
Τα τελευταία σταθερά πακέτα και τα πακέτα LTR είναι [διαθέσιμα στο nixpkgs](https://search.nixos.org/packages?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=qgis). Μπορείτε επίσης να εκτελέσετε εκδόσεις προγραμματιστών αιχμής με μία εντολή.
### Βασική εγκατάσταση
**Προσωρινή χρήση:**
```
nix-shell -p qgis --command qgis
```
ή
```
nix-shell -p qgis-ltr  --command qgis
```
**Ή προσθήκη στη διαμόρφωση NixOS configuration.nix ώστε να γίνει μέρος της εγκατάστασης του συστήματός σας:**

Για το LTR:
```  
  environment.systemPackages = [
    pkgs.qgis-ltr
  ];
```
Για την τελευταία σταθερή έκδοση:
```
environment.systemPackages = [
    pkgs.qgis
  ];
```
### Εκτέλεση στιγμιοτύπων προγραμματιστή - Απομακρυσμένα
Μπορείτε να εκτελέσετε εκδόσεις του QGIS υπό ανάπτυξη με μία εντολή απευθείας από το GitHub για οποιαδήποτε αναθεώρηση git (μετά τις 9 Ιουλίου 2025) από κλάδο ή PR. Το Nix θα δημιουργήσει και θα εκτελέσει αυτόματα την έκδοση που αναφέρετε.

Για να εκτελέσετε το QGIS από το τρέχον commit του κλάδου master:
```
nix run github:qgis/QGIS#qgis
```
Για να εκτελέσετε μια συγκεκριμένη αναθεώρηση:
```
nix run github:qgis/QGIS/<git revision>#qgis
```
Για να εκτελέσετε ένα Pull Request ή κλάδο:
```
nix run github:qgis/QGIS/<git branch>#qgis
```
### Εκτέλεση στιγμιοτύπων προγραμματιστή - Τοπικά
Αν έχετε τοπικό git checkout του QGIS, μπορείτε να εκτελέσετε το τοπικό δέντρο πηγαίου κώδικα:
```
nix run .#qgis
```
Μπορείτε επίσης να δημιουργήσετε ένα περιβάλλον προγραμματιστή εκτελώντας την ακόλουθη εντολή στον ριζικό κατάλογο του git checkout του QGIS:
```
nix develop
```
Αφού εκτελέσετε αυτή την εντολή, θα δείτε στο τερματικό επιπλέον οδηγίες για το build.
### Εκτέλεση με επιπλέον πακέτα python:
Λόγω της απομόνωσης των πακέτων Nix, πρέπει να παρακάμψετε το πακέτο αν θέλετε επιπλέον πακέτα python να είναι διαθέσιμα στο QGIS. Για παράδειγμα, για να εκτελέσετε το QGIS με τις βιβλιοθήκες Python numpy, geopandas και rasterio μπορείτε να κάνετε:

**Προσωρινή χρήση:**
```
nix-shell -p \
      'qgis.override { extraPythonPackages = (ps: [ ps.numpy ps.future ps.geopandas ps.rasterio ps.debugpy ]);}' \
      --command "qgis"
```
**Ή προσθήκη στη διαμόρφωση NixOS configuration.nix ώστε να γίνει μέρος της εγκατάστασης του συστήματός σας:**
```
{
  config,
  pkgs,
  ...
}: {
  environment.systemPackages = with pkgs; [
    (qgis.override {
      extraPythonPackages = ps:
        with ps; [
          numpy
          geopandas
          rasterio
        ];
    })
    # other packages
  ];
}

```
## SUSE / OpenSUSE
Τα τελευταία σταθερά πακέτα και τα πακέτα LTR με ονομασία `qgis` και `qgis-ltr` είναι διαθέσιμα στα ακόλουθα αποθετήρια:
| Διανομή | Αποθήκη |
| --- | --- |
| Tumbleweed | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Tumbleweed/ |
| Leap 15.2 | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Leap_15.2/ |
| Leap 15.1 | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Leap_15.1/ |
| Factory ARM | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Factory_ARM/ |
| Factory PowerPC | https://download.opensuse.org/repositories/Application:/Geo/openSUSE_Factory_PowerPC/ |
| SLE 15 SP1 Backports | https://download.opensuse.org/repositories/Application:/Geo/SLE_15_SP1_Backports/ |
| SLE 15 SP1 Backports debug | https://download.opensuse.org/repositories/Application:/Geo/SLE_15_SP1_Backports_debug/ |

Όλα τα πακέτα περιλαμβάνουν υποστήριξη GRASS και Python.

Όλα τα αποθετήρια openSUSE Geo μπορούν να βρεθούν εδώ: https://download.opensuse.org/repositories/Application:/Geo/

Εγκαταστήστε το QGIS με αυτή την εντολή:
```
sudo zypper in qgis qgis-plugin-grass 
```
Σε OpenSUSE microOS, Kalpa, Aeon και άλλες αμετάβλητες (immutable) παραλλαγές, ανατρέξτε στις [`distrobox` οδηγίες](#distrobox--toolbx). Η εγκατάσταση στο βασικό σύστημα είναι δυνατή αλλά δεν συνιστάται.
## Mandriva
### Σταθερό QGIS
Τρέχουσα:
```
urpmi qgis-python qgis-grass
```
## Slackware
### Σταθερό QGIS
Πακέτα στο https://slackbuilds.org/result/?search=qgis
## Arch Linux
### Σταθερό QGIS
Το σταθερό QGIS είναι διαθέσιμο στο επίσημο αποθετήριο Arch Linux : https://archlinux.org/packages/extra/x86_64/qgis/

Εγκατάσταση με:
```
pacman -S qgis
```
### QGIS LTR
Η έκδοση μακροχρόνιας υποστήριξης (Long Term Release) του QGIS είναι διαθέσιμη στο AUR (Arch User Repository).

Εγκατάσταση με yaourt ή άλλο διαχειριστή πακέτων που υποστηρίζει AUR:
```
yaourt -S qgis-ltr
```
Για σφάλματα και άλλη συμπεριφορά, διαβάστε τα σχόλια εδώ : https://aur.archlinux.org/packages/qgis-ltr/
### Δοκιμαστικό QGIS
Το δοκιμαστικό QGIS είναι διαθέσιμο στο AUR (Arch User Repository).

Εγκατάσταση με yaourt ή άλλο διαχειριστή πακέτων που υποστηρίζει AUR:
```
yaourt -S qgis-git
```
Για σφάλματα και άλλη συμπεριφορά, διαβάστε τα σχόλια εδώ : https://aur.archlinux.org/packages/qgis-git
## Spack
Το Spack είναι ένας διαχειριστής πακέτων ανεξάρτητος από διανομή για Linux, που αναπτύσσεται στο πλαίσιο υπολογιστών υψηλής απόδοσης.

Γενικές πληροφορίες για την εγκατάσταση του Spack: https://github.com/spack/spack

Πληροφορίες πακέτου QGIS στον ιστότοπο του Spack: https://packages.spack.io/package.html?name=qgis

Για εγκατάσταση:
```
spack install qgis
```
που δημιουργεί και εγκαθιστά το QGIS και **όλες** τις εξαρτήσεις από το μηδέν. Στη συνέχεια, το QGIS μπορεί να χρησιμοποιηθεί μέσω:
```
spack load qgis
```
Αν πρέπει να εγκατασταθούν επιπλέον πακέτα python, συνιστάται η χρήση περιβάλλοντος Spack. Για παράδειγμα:
```
spack env create myenv
spack env activate -p myenv
spack add qgis py-lz4
spack install
```
Τα σχετικά με το Spack ζητήματα πρέπει να αναφέρονται στο: https://github.com/spack/spack/issues
## Distrobox & Toolbx
Για να εγκαταστήσετε το QGIS σε οποιοδήποτε σύστημα Linux, μπορείτε επίσης να χρησιμοποιήσετε `distrobox` ή `toolbx`. Αυτά σας επιτρέπουν να εγκαταστήσετε κοινές διανομές όπως Fedora, OpenSUSE ή Ubuntu μέσα σε ένα container. Μπορεί να είναι διαφορετική έκδοση από το κύριο λειτουργικό σας σύστημα και έτσι σας επιτρέπει να έχετε μια νεότερη, δοκιμαστική ή πιο σταθερή έκδοση του QGIS.

{{<rich-box-start icon="🙋‍♀️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Το OpenSUSE και τα Fedora-based συστήματα του uBlue προεγκαθιστούν `distrobox`, το Fedora προεγκαθιστά `toolbx` στα "Atomic Desktops" του. Το `distrobox` επιτρέπει εύκολη γραφική ενσωμάτωση, ενώ για `toolbx` πρέπει να προσθέσετε μόνοι σας μια desktop entry. Μπορείτε να χρησιμοποιήσετε όλες τις διαθέσιμες εικόνες συστήματος με `distrobox` και `toolbx`, αν και το `distrobox` εμφανίζει περισσότερες διαθέσιμες επιλογές.

{{<rich-content-end >}}

{{<rich-box-end >}}

Για να ρυθμίσετε ένα distrobox, εδώ για παράδειγμα χρησιμοποιώντας OpenSUSE Tumbleweed:
```
distrobox-create box -i registry.opensuse.org/opensuse/toolbox:latest

distrobox-enter box
sudo zypper in qgis
distrobox-export --app qgis qgis-plugin-grass
```
Ενημέρωση του QGIS σε ένα distrobox:
```
distrobox upgrade --all
```
Για να δημιουργήσετε ένα toolbx:
```
toolbox create box -i registry.fedoraproject.org/fedora-toolbox:rawhide

toolbox enter box
sudo dnf install qgis qgis-grass python3-qgis
```
Ενημέρωση του QGIS σε ένα toolbx:
```
toolbx run -c box sudo dnf update
```
# Mac OS X / macOS
## Δυαδικά πακέτα (εγκαταστάτες)
Οι επίσημοι All-in-one, υπογεγραμμένοι και επικυρωμένοι (notarized) εγκαταστάτες για macOS μπορούν να κατεβούν από τη [σελίδα λήψης του QGIS]({{< ref "download" >}}). Είναι συμβατοί με High Sierra (10.14) και νεότερες για συσκευές Intel x64 και Apple silicon (ARM).

Αφού κατεβάσετε το QGIS, ανοίξτε το αρχείο DMG. Σύρετε και αποθέστε την εφαρμογή QGIS στο φάκελο Applications.
| Έκδοση | Έκδοση | Πακέτο | Εναλλακτικό |
| --- | --- | --- | --- |
| Τελευταία Έκδοση | {{< param "release" >}} {{< param "codename" >}} | [Εγκαταστάτης]({{< param "lr_dmg" >}}) [Checksum]({{< param "lr_dmg_sha" >}}) | [Torrent]({{< param "lr_dmg_torrent" >}}) [Magnet]({{< param "lr_dmg_magnet" >}}) [Metalink]({{< param "lr_dmg_meta4" >}}) |
| Μακροχρόνια Έκδοση (LTR) | {{< param "ltrrelease" >}} {{< param "ltrcodename" >}} {{< param "ltrnote" >}} | [Εγκαταστάτης]({{< param "ltr_dmg" >}}) [Checksum]({{< param "ltr_dmg_sha" >}}) | [Torrent]({{< param "ltr_dmg_torrent" >}}) [Magnet]({{< param "ltr_dmg_magnet" >}}) [Metalink]({{< param "ltr_dmg_meta4" >}}) |

## MacPorts
Το σύστημα διαχείρισης πακέτων [MacPorts](https://www.macports.org) προσφέρει τόσο την τελευταία έκδοση του QGIS 3.x (port `qgis3`) όσο και την έκδοση μακροχρόνιας υποστήριξης (port `qgis3-ltr`). Αυτό θα εγκαταστήσει το QGIS με native αρχιτεκτονική, Intel x64 ή Apple silicon. Οι κύριες εξαρτήσεις λογισμικού όπως GDAL, PDAL και GRASS GIS είναι συνήθως η τελευταία διαθέσιμη έκδοση.

[Εγκατάσταση του MacPorts και ενημέρωση](https://guide.macports.org) του και τα _ports_ γίνονται με το _Terminal_. Το QGIS όμως εγκαθίσταται ως app bundle στο `/Applications/MacPorts/QGIS3.app`.

Λήψη πληροφοριών για ένα port:
```
sudo port info qgis3
```
Εγκατάσταση port, π.χ. με GRASS GIS:
```
sudo port install qgis3 +grass
```
Ενημέρωση:
```
sudo port selfupdate
sudo port upgrade outdated
```
{{<rich-box-start icon="👩‍💻" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Η ταυτόχρονη εγκατάσταση Homebrew και MacPorts δεν είναι συμβατή και θα οδηγήσει σχεδόν σίγουρα σε συγκρούσεις. Αν επιλέξετε να εγκαταστήσετε ένα από τα δύο συστήματα πακέτων, πρέπει να απεγκαταστήσετε το άλλο.

{{<rich-content-end >}}

{{<rich-box-end >}}
## Παλαιές εκδόσεις
Προηγούμενες εκδόσεις του επίσημου εγκαταστάτη μπορούν να κατεβούν από https://qgis.org/downloads/macos/.

Προηγούμενες εκδόσεις του εγκαταστάτη kyngchaos μπορούν να κατεβούν από https://www.kyngchaos.com/software/archive/qgis/. Οι παλαιότεροι εγκαταστάτες υποστηρίζουν macOS 10.4 Tiger.
# FreeBSD
## Σταθερό QGIS
Για να εγκαταστήσετε το QGIS από δυαδικά πακέτα, πληκτρολογήστε
```
pkg install qgis
```
Ή για να προσαρμόσετε τις επιλογές μεταγλώττισης, μπορείτε να το δημιουργήσετε από FreeBSD ports
```
cd /usr/ports/graphics/qgis
make install clean
```
## QGIS LTR
Για να εγκαταστήσετε το QGIS από δυαδικά πακέτα, πληκτρολογήστε
```
pkg install qgis-ltr
```
Ή για να προσαρμόσετε τις επιλογές μεταγλώττισης, μπορείτε να το δημιουργήσετε από FreeBSD ports
```
cd /usr/ports/graphics/qgis-ltr
make install clean
```
# OpenBSD
Σταθερό QGIS

Για να εγκαταστήσετε το QGIS από πακέτο τρίτου κατασκευαστή
```
pkg_add qgis
```
Δείτε:
- https://openbsd.app/?search=qgis για -stable OpenBSD
- https://openbsd.app/?search=qgis&current=on για -current OpenBSD

# Εικόνες container
Πειραματικές multi-arch εικόνες container JupyterLab QGIS (επιτάχυνση GPU).
- Τρέχοντα `os/arch`: `linux/amd64`, `linux/arm64/v8`
  - Εκτέλεση σε Apple M series χρησιμοποιώντας [Docker Desktop](https://www.docker.com/products/docker-desktop/)
  - ή χρησιμοποιώντας [Podman Desktop](https://podman-desktop.io) (rootless mode).
- Βασικές εικόνες: [Debian](https://hub.docker.com/_/debian) και [Ubuntu](https://hub.docker.com/_/ubuntu)
  - Οι εικόνες με επιτάχυνση GPU βασίζονται σε [CUDA](https://hub.docker.com/r/nvidia/cuda) (Ubuntu).
- [TurboVNC](https://turbovnc.org): έκδοση VNC υψηλής ταχύτητας
  - Οι εικόνες με βάση CUDA εκτελούν [VirtualGL](https://virtualgl.org) για επιτάχυνση εφαρμογών OpenGL.
- Μόνο Python – χωρίς [Conda](https://github.com/conda/conda) / [Mamba](https://github.com/mamba-org/mamba)

{{<rich-box-start icon="🧑‍💻" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Οι εικόνες container `linux/arm64/v8` JupyterLab QGIS είναι γνωστό ότι καταρρέουν τυχαία σε Apple M series.

Η επιτάχυνση GPU απαιτεί NVIDIA GPU, το πρόγραμμα οδήγησης NVIDIA Linux και το NVIDIA Container Toolkit.

{{<rich-content-end >}}

{{<rich-box-end >}}

Για περαιτέρω πληροφορίες, δείτε <https://github.com/b-data/jupyterlab-qgis-docker-stack>.
## Σταθερό QGIS
Για να εκτελέσετε το container με την τελευταία σταθερή έκδοση του QGIS, εντολή
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base
```
Για να εκτελέσετε το container με επιτάχυνση GPU με την τελευταία σταθερή έκδοση του QGIS, εντολή
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base
```
## QGIS LTR
Για να εκτελέσετε το container με την τελευταία έκδοση QGIS LTR, εντολή
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base:ltr
```
Για να εκτελέσετε το container με επιτάχυνση GPU με την τελευταία έκδοση QGIS LTR, εντολή
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base:ltr
```
## Έκδοση QGIS
Για να εκτελέσετε ένα container με συγκεκριμένη έκδοση του QGIS, εντολή
```shell
docker run -it --rm \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/qgis/base:MAJOR[.MINOR[.PATCH]]
```
{{<rich-box-start icon="🐳" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Οι εικόνες container στο Quay είναι διαθέσιμες για εκδόσεις του QGIS ≥ 3.40.4.

Για εκδόσεις του QGIS 3.28.4 έως 3.40.3 χρησιμοποιήστε `glcr.b-data.ch/jupyterlab/qgis/base:MAJOR[.MINOR[.PATCH]]`.

{{<rich-content-end >}}

{{<rich-box-end >}}

Για να εκτελέσετε ένα container με επιτάχυνση GPU με συγκεκριμένη έκδοση του QGIS, εντολή
```shell
docker run -it --rm \
  --gpus 'device=all' \
  -p 8888:8888 \
  -v jupyterlab-jovyan:/home/jovyan \
  quay.io/bedata/jupyterlab/cuda/qgis/base:MAJOR[.MINOR[.PATCH]]
```
{{<rich-box-start icon="🔥" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-1" >}}
##### Σημείωση
Οι εικόνες container με επιτάχυνση GPU στο Quay είναι διαθέσιμες για εκδόσεις του QGIS ≥ 3.40.4.

Για εκδόσεις του QGIS 3.34.0 έως 3.40.3 χρησιμοποιήστε `glcr.b-data.ch/jupyterlab/cuda/qgis/base:MAJOR[.MINOR[.PATCH]]`.

{{<rich-content-end >}}

{{<rich-box-end >}}
# Προειδοποίηση δοκιμαστικού QGIS
{{<rich-box-start icon="⚠️" layoutClass="tips" >}}

{{<rich-content-start themeClass="coloring-6" >}}
##### Προειδοποίηση
Τα πακέτα δοκιμαστικού QGIS παρέχονται για ορισμένες πλατφόρμες επιπλέον της σταθερής έκδοσης του QGIS. Το δοκιμαστικό QGIS περιέχει λογισμικό που δεν έχει κυκλοφορήσει και βρίσκεται υπό ανάπτυξη. Παρέχονται μόνο για σκοπούς δοκιμής σε early adopters για να ελέγξουν αν έχουν επιλυθεί σφάλματα και ότι δεν έχουν εισαχθεί νέα. Αν και προσπαθούμε προσεκτικά να αποφεύγουμε διακοπές λειτουργίας, ανά πάσα στιγμή ενδέχεται να μην λειτουργεί ή να κάνει κακά πράγματα στα δεδομένα σας. Προσοχή. Σας προειδοποιούμε!

{{<rich-content-end >}}

{{<rich-box-end >}}
# Εγκατάσταση από τον πηγαίο κώδικα
Ανατρέξτε [στις σημειώσεις εγκατάστασης προγραμματιστή](https://github.com/qgis/QGIS/blob/master/INSTALL.md) για σημειώσεις σχετικά με το πώς να δημιουργήσετε και να εγκαταστήσετε το QGIS από τον πηγαίο κώδικα για τις διαφορετικές πλατφόρμες που υποστηρίζουμε.

{{<content-end >}}
