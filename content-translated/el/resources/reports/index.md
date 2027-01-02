---
Reviewed: 5 June 2024
Reviewer: Tim Sutton
draft: false
sidebar: true
subtitle: ''
title: Αναφορές
type: page

---
{{<content-start >}}
# Ημερήσιες αναφορές
Δημιουργούμε αναφορές σε καθημερινή βάση για να παρακολουθούμε την κατάσταση του QGIS Server.
## Πιστοποίηση OGC
Ο QGIS Server 3.28 είναι επί του παρόντος πιστοποιημένος για WMS 1.3.0 (δείτε [OGC Reference Implementation](http://www.opengeospatial.org/resource/products)).

![](qgis_server_wms_ogc_badge.png)

Προκειμένου να ανιχνευθούν παλινδρομήσεις (regressions), οι δοκιμές OGC εκτελούνται σε καθημερινή βάση στον κλάδο **master**. Δημιουργούνται αναφορές για αρκετές OGC testsuites:
- WMS 1.3.0 : http://test.qgis.org/ogc_cite/wms_130/
- OGC API Features (aka WFS 3) : http://test.qgis.org/ogc_cite/ogcapif/
- WFS 1.1.0 : http://test.qgis.org/ogc_cite/wfs_110/

Οι τελευταίες αναφορές είναι [WMS 1.3.0](http://test.qgis.org/ogc_cite/wms_130/latest/report.html) και [WFS 1.1.0](http://test.qgis.org/ogc_cite/wfs_110/latest/report.html).
## Επίδοση
Προς το παρόν, δύο εργαλεία είναι διαθέσιμα για δοκιμή και δημιουργία αναφορών επίδοσης.

Το πρώτο είναι [MS-Perfs](https://github.com/camptocamp/ms_perfs) που υποστηρίζει τη σύγκριση του QGIS Server με άλλους map servers (όπως GeoServer ή MapServer). Οι αναφορές δημιουργούνται εβδομαδιαία και είναι διαθέσιμες [εδώ](http://test.qgis.org/perf_test/ms_perf/).

Το δεύτερο είναι [Graffiti](https://github.com/pblottiere/graffiti), που υποστηρίζει τη σύγκριση εκδόσεων του QGIS Server και/ή συγκεκριμένων επιλογών έργου (παράλληλη απόδοση, επιλογή trust κ.λπ.). Οι αναφορές δημιουργούνται επίσης σε καθημερινή βάση και είναι διαθέσιμες [εδώ](http://test.qgis.org/perf_test/graffiti/). Σημειώστε ότι το [QGIS-Server-PerfSuite](https://github.com/Oslandia/QGIS-Server-PerfSuite) παρέχει την υποδομή ανάπτυξης για την εκτέλεση του Graffiti σε continuous integration.
## Ασφάλεια
Μια συνολική επισκόπηση της ασφάλειας μας μπορεί να βρεθεί χρησιμοποιώντας το [OpenSSF Scorecard report tool](https://securityscorecards.dev/viewer/?uri=github.com/qgis/QGIS).

Αυτό δίνει μια γρήγορη επισκόπηση των βέλτιστων πρακτικών που χρησιμοποιούνται στο έργο QGIS. Ορισμένες πρακτικές όμως δεν εφαρμόζονται σε ένα desktop GUI, όπως Fuzz testing ή Pinned Dependencies.

Η ασφάλεια είναι μια μόνιμη διαδικασία· περισσότερες λεπτομέρειες για την προσέγγισή μας στην ασφάλεια είναι διαθέσιμες [στην αφιερωμένη σελίδα μας](/resources/support/security/).

{{<content-end >}}
