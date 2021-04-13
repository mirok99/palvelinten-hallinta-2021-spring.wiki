H2

Tein nyt tänne wikin puolelle niin on paremman näköinen, kuin tuolla projects välilehdellä.

a)
Tunnilla tehtiin state, joka asentaa SSH:n käyttämään eri porttia, kuin oletus. Päätin kokeilla terokarvinen.com:in h2 kohdassa mainittua apache2 konfiguraatiota. Eli oletussivu vaihdetaan saltin avulla.

Aloitin tekemällä /srv/salt kansioon uuden hakemiston nimeltä apache2. Tein sinne apache.sls tiedoston. Koska käytän minionina linux kurssilla luotua ubuntuserveriä, apache2 oli valmiiksi asennettu ja konfiguroitu kurssin tehtäviä varten. Päädyin käyttämään apt purge apache2 komentoa ja asentamaan apachen kokonaan uudestaan tätä tehtävää varten.

Sain apachen asennettua saltin avulla komennolla sudo salt '*' state.apply apache2.apache. Tämän jälkeen aloin konfiguroimaan apacheen erilaista oletussivua. Tein apachelle uuden documentroot kansion, jonne luon uuden oletussivun. Tein uuden hienon oletussivun apachelle. Kopioin tämän oletussivun masterille scp:llä. Lisäsin apache.sls stateen uuden file.managed käskyn tälle uudelle oletussivulle. Testasin ajaa staten ja se toimi oikein.

Tämän jälkeen konfiguroin apachen 000defaultconfiin tämän uuden documentrootin ja siellä olevan uuden oletussivun. Lisättyäni uuden documentrootin, kopioin myös 000-default.confin masterille. Lisäsin apache.sls:ssään uuden file.managed käskyn 000-default.confille. Kokeilin ja käsky toimi oikein.

Sitten aloin työstämään apachen uudelleenkäynnistämistä tiedoston muutoksen yhteydessä. Käytin mallina tunnilla tehtyä sshd.sls tiedostoa, jossa oltiin käytetty tätä käskyä. Pieniä ongelmia ilmeni. Sain virheviestin "mapping values are not allowed in this context". Aloitin ratkaisemaan ongelmaa menemällä saltstackin sivuille katsomaan dokumentaatiota salt.states.service:stä. [Täältä](https://docs.saltproject.io/en/latest/ref/states/all/salt.states.service.html#starting-or-restarting-of-services-and-daemons) katsomalla keksin kokeilla hakasulkuja pkg.installed:in eteen. Hakasulkujen lisäämisen jälkeen homma alkoi pelittää.

![](https://i.gyazo.com/b5270943bc89ca87ad1e2ac3d11612c4.png) Kuvankaappaus staten ajon jälkeen.
![](https://i.gyazo.com/c1852b88fef7ba4c153eeca518d12739.png) Kuvankaappaus uudesta default sivusta.
Kokeilin vielä poistaa 000-default.conf:in ja ajaa sen jälkeen staten.
![](https://i.gyazo.com/5c438f6326cb08dd3c3bb6a9f6f07225.png) Toimi hienosti.