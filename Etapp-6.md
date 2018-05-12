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
![Testitud failid](https://imgur.com/w7tAPib)
