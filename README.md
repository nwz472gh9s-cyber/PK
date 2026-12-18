# Περίμετρος κεφαλής (WHO, INTERGROWTH-21st, Φλάνδρα, UK90)

Υπολογιστής z-score και εκατοστημορίου περιμέτρου κεφαλής για την ηλικία, με τη μέθοδο LMS και τους επίσημους ημερήσιους πίνακες των WHO Child Growth Standards.

**Μη πιστοποιημένο εργαλείο.** Βοήθημα για εκπαίδευση και γρήγορο έλεγχο, όχι ιατροτεχνολογικό προϊόν.

Η σελίδα είναι ένα μόνο αρχείο (`index.html`). Δεν στέλνει και δεν αποθηκεύει δεδομένα: όλοι οι υπολογισμοί γίνονται τοπικά στον browser, και η πολιτική ασφαλείας (CSP) της σελίδας μπλοκάρει κάθε σύνδεση στο διαδίκτυο.

## Δεδομένα και επαλήθευση

Οι τιμές L, M, S (ημέρες 0–1826) προέρχονται από το αρχείο `data-raw/growthstandards/hcanthro.txt` του επίσημου πακέτου [WorldHealthOrganization/anthro](https://github.com/WorldHealthOrganization/anthro) (GPL-3). Για την περίμετρο κεφαλής L = 1, άρα z = (X/M − 1)/S. Οι τιμές ελέγχθηκαν έναντι των δημοσιευμένων μηνιαίων πινάκων z-score του WHO (0–60 μήνες, δύο φύλα): 853/854 τιμές SD συμπίπτουν στο 0,1 cm (η μία διαφορά είναι οριακή στρογγυλοποίηση).

## 5–18 ετών και παρακολούθηση (έκδοση 2.0)

Ο WHO δεν έχει καμπύλες περιμέτρου κεφαλής μετά τα 5 έτη. Για 5–18 ετών χρησιμοποιούνται οι αναφορές της Φλάνδρας (Roelants M, Hauspie R, Hoppenbrouwers K. Ann Hum Biol. 2009;36(6):680–94, PMID 19919503), με ετήσιες τιμές L, M, S από το πακέτο R [childsds](https://github.com/mvogel78/childsds) (GPL-3) και μονοτονική κυβική παρεμβολή. Η καρτέλα «Παρακολούθηση» τοποθετεί διαδοχικές μετρήσεις στην ίδια καμπύλη. Οι μετρήσεις μένουν μόνο στη μνήμη του browser και χάνονται με το κλείσιμο της σελίδας.

## Νεογνό / πρόωρο και UK90 (έκδοση 3.0)

Η καρτέλα «Νεογνό / πρόωρο» χρησιμοποιεί τα πρότυπα INTERGROWTH-21st: μέγεθος στη γέννηση 24+0 έως 42+6 εβδομάδες (Villar 2014, PMID 25209487· πολύ πρόωρα <33 εβδ., Villar 2016, PMID 26898853) και μεταγεννητική ανάπτυξη πρόωρων 27–64 εβδομάδες μετά τη σύλληψη (Villar 2015, PMID 26475015). Οι συντελεστές προέρχονται από το πακέτο R [gigs](https://github.com/ropensci/gigs) (LSHTM, GPL-3) και ελέγχθηκαν έναντι των δημοσιευμένων πινάκων z-score (μέγιστη απόκλιση z 0,05, λόγω στρογγυλοποίησης 0,1 cm).

Ως εναλλακτική αναφορά μετά την ηλικία WHO υπάρχει το UK90 (Cole 1998, PMID 9496720), όπως στις καμπύλες UK-WHO: WHO ως τα 4 έτη και UK90 μετά (κορίτσια ως 17 έτη). Οι τιμές LMS προέρχονται από το πακέτο R [sitar](https://github.com/statist7/sitar) του T. J. Cole (GPL ≥ 2) και συμπίπτουν με το αντίγραφο της RCPCH.

## Βιβλιογραφία

1. WHO Multicentre Growth Reference Study Group. WHO Child Growth Standards: Head circumference-for-age… Methods and development. Geneva: WHO; 2007.
2. WHO MGRS Group. WHO Child Growth Standards based on length/height, weight and age. Acta Paediatr Suppl. 2006;450:76–85. PMID 16817681.
3. de Onis M, et al. The WHO Multicentre Growth Reference Study: planning, study design, and methodology. Food Nutr Bull. 2004;25(1 Suppl):S15–26. PMID 15069916.
4. Cole TJ, Green PJ. Smoothing reference centile curves: the LMS method and penalized likelihood. Stat Med. 1992;11:1305–19. PMID 1518992.
5. Ashwal S, et al. Practice parameter: evaluation of the child with microcephaly. Neurology. 2009;73:887–97. PMID 19752457.
