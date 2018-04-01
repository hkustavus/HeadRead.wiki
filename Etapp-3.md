
### Meldimise järel näidatakse lehte, millele kasutaja soovis minna
Peale sisselogimist suunatakse kasutaja avalehele tagasi.

### CDN failide test
Veebilehel kasutatavat Jquery teeki küsitakse esmalt välisest ajax.googleapis.com CDN-st. Kui veebist laadimine ei õnnestu, laetakse kohalik teek.

### Automaatteavitus
Esmakordse sisselogimise puhul (kui kasutajat pole andmebaasis) saadetakse liitumise teade meilitsi. Kui FB-st ei õnnestu kasutaja emaili leida või email ei valideeru, siis ei saadeta. Kiri liigitatakse hetkel spam kausta: testitud yandex.com ja gmail kirjakastid.

### Faililaadimisevorm
Kasutaja saab laadida üles pildifaili (jpg, jpeg, png, gif) formaadis ning see kuvatakse kasutaja lehel. Üleslaetud faili saab ka kustutada.
### Pangalingi kasutamine
Kasutaja saab teha 5€ annetuse projekti meeskonnale kommi ostmiseks. Annab teate, kas tehing õnnestus või mitte. Pangalink kasutab Swedbanga kofiguratsiooni/testpanka.
### Külastajate statistika kogumine
Külastajate kohta kogutakse viimane sisselogimise aeg, IP-aadress. Lisaks näidatakse, mitu kasutajat on hetkel keskkonda registreerunud.

### Jooksvad võtted
DOCTYPE muutsime XHTML-st HTML5-ks.

Testitud WGA 2.0 AA, HTML5 ja CSS kehtivust ja valideerimisvigu ei esinenud lehekülgedel:

http://46.101.78.158/index.php

http://46.101.78.158/success.php

http://46.101.78.158/contact.php

http://46.101.78.158/user.php

http://46.101.78.158/statistics.php
