### Automaattestid

Testimisel on kasutatud fiktiivset Facebooki kasutajat.

[Testide raport](https://rawgit.com/hounapuu/HeadRead/master/automaattestid/Test%20Results%20-%20RunTests.html)

* pageNavigationNotLoggedInTest

Navigeeritakse sisse logimata rakenduse lehtedele. Testitakse, et peale navigeerimist on lehel õige <title> sisu.
Statistika ja Kasutaja lehtele navigeerimine peab olema kättesaadav ainult sisselogitult. Nendelt suunatakse avalehele.

* pageNavigationLoggedInTest

Navigeeritakse sisse logimata rakenduse lehtedele. Testitakse, et peale navigeerimist on lehel õige <title> sisu.


* loginLogoutTest

Sisselogimise ja väljalogimise kontrollid. Peale tegevusi kontrollitakse veebilehe sisu.

* bankLinkTest

Fiktiivne test lingi töötamiseks, kontrollitakse, kas pangalingi vajutamise järel minnakse "http://localhost:3480/banklink/swedbank" url-le.

* loginNameTest

Kontrollitakse viimase logimise kasutajanime.
* uploadAvatarNoFileSelectedTest
* uploadAvatarExistsTest
* uploadAvatarTest
* deleteExistingAvatarTest
* deleteNonExistingAvatarTest

Kontrollitakse, kas tegevus annab vastavad dialoogiaknad. Eduka pildi ülelaadimise järel ka pildifaili nime sisaldumist veebilehe sisus.

* languageSwitchTest

Peale keelevahetust kontrollitakse veebilehe sisu.

### Jõudlustestid
Testimiseks kasutati Apache JMeter (4.0 r1823414).
Jõudlustestid sooritati neljas iteratsioonis järgnevatel failidel (http://46.101.78.158.. lähtuvalt):

![Testitud failid](https://i.imgur.com/w7tAPib.jpg)

**Esimene iteratsioon**
* Kasutajate arv: 20
* Periood: 10 sekundi tagant
* Teostuste arv: 100

**Tulemus**

![Esimese iteratsiooni tulemus](https://i.imgur.com/kwl3ANp.jpg)

![Esimese iteratsiooni response time](https://i.imgur.com/TN4uLPO.jpg)

**Analüüs:**
Keskmine response time jäi alla 350 ms, mis on antud rakenduse jaoks hetkel täiesti sobilik. Kõige kauem response time esines user.php ja statistics.php failil, mis on mõistetav, sest seal toimub võrreldes teiste lehtedega palju andmebaasiga suhtlust. Keskmiselt kõige suurem vastuse maht kuulub qm.png failile, (millega muidu seostub ka AJAX ning hilisem laadimine). 


**Teine iteratsioon**
* Kasutajate arv: 100
* Periood: 5 sekundi tagant
* Teostuste arv: 100

![Teise iteratsiooni tulemus](https://i.imgur.com/L6wbqEW.jpg)

![Teise iteratsiooni response time](https://i.imgur.com/SX8N0IY.jpg)

**Analüüs:**
Rohkem koormava jõudlustesti läbi viimiseks suurendasime kasutajate arvu 100-le ning vähendasime teostusperioodi 10-lt sekundilt 5-le. Tulemusena keskmine response time ei muutunud, kuigi max response time peaaegu kahekordistus mõnel failil (nt statistics.php, contact.php). Ka keskmine standardhälve ei muutunud oluliselt, mis viitab sellele, et rakendus suudab ka suuremat hulka päringuid käsitleda. Et rakenduse jõudlust suurendada, tuleks optimeerida failisuurusi väiksemaks (nt image compression) ja minimiseerida CSS-faili.

### Optimiseerimine
Optimiseerimise käigus töödeldi ümber lehed index.php ja contact.php. Iga lehe optimiseerimise eesmärgiks oli saada PageSpeed skooriks vähemalt 85 (või siis Good tulemus).

**index.php**

**Enne optimiseerimist**

![Mobiilivaade enne optimiseerimist](https://i.imgur.com/VHI7rbC.jpg)
![Töölauavaade enne optimiseerimist](https://i.imgur.com/sezpyxX.jpg)

**Optimiseeritavad kohad**
![1](https://i.imgur.com/us8CQPs.jpg)
![2](https://i.imgur.com/0YfIFvZ.jpg)
![3](https://i.imgur.com/UswouHu.jpg)

**Peale optimiseerimist**

![Mobiilivaade peale optimiseerimist](https://i.imgur.com/mHgJJjE.jpg)
![Töölauavaade peale optimiseerimist](https://i.imgur.com/oWiXiut.jpg)

**contact.php**

**Enne optimiseerimist**

![Mobiilivaade enne optimiseerimist](https://i.imgur.com/OhZgAzh.jpg)

**Optimiseeritavad kohad**
![1](https://i.imgur.com/hvMRBSm.jpg)
![2](https://i.imgur.com/nzjUF7p.jpg)

**Peale optimiseerimist**

![Mobiilivaade peale optimiseerimist](https://i.imgur.com/oSQNsAR.jpg)

**Analüüs:**
Mõlemal lehel eemaldati render-blocking Javascript. Muud muudatused ei läinud käiku, kuna siis oli juba saavutatud püstitatud eesmärk (saada skoor 85+).

