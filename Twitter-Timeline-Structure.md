Το `feature_row` αναπαριστάται από ένα `<div class="feature__wrapper">` στη CSS. Το wrapper αυτό είναι δομημένο ώστε να περιέχει διαφορετικά `<div class="feature__items">`, τα οποία αναπαριστούν τις στήλες που εμφανίζονται στην αρχική σελίδα. Ένα feature item, με τη σειρά του, περιέχει ένα άλλο item (συνήθως `<div classs="archive__item">`) με το περιεχόμενο. Σημαντικό είναι να αναφερθεί πως το feature row δε φαίνεται να προβλέπει τη χρήση εμφωλευμένων δομών. Δηλαδή, ένα feature wrapper αναμένεται να περιέχει μια συλλογή από feature items, και όχι άλλο wrapper. Η σωστή χρήση του feature row θα έχει ως αποτέλεσμα μία δομή σε CSS αντίστοιχη της ακόλουθης:
```
<div class="feature__wrapper">
</div>
<div class="feature__wrapper">
    <div class="feature__items"> ... </div>
    <div class="feature__items"> ... </div>
    <div class="feature__items"> ... </div>
</div>
```
Διαφορετικά, είναι πιθανό να προκύψουν προβλήματα κατά την εμφάνιση, ιδιαίτερα σε mobile συσκευές (βλ. [#116](https://github.com/ioniodi/site-gr/issues/116)).