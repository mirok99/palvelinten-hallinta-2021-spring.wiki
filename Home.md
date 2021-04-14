H2

Tein nyt tänne wikin puolelle niin on paremman näköinen, kuin tuolla projects välilehdellä.

a)
Tunnilla tehtiin state, joka asentaa SSH:n käyttämään eri porttia, kuin oletus. Päätin kokeilla terokarvinen.com:in h2 kohdassa mainittua apache2 konfiguraatiota. Eli oletussivu vaihdetaan saltin avulla.

Aloitin tekemällä /srv/salt kansioon uuden hakemiston nimeltä apache2. Tein sinne apache.sls tiedoston. Koska käytän minionina linux kurssilla luotua ubuntuserveriä, apache2 oli valmiiksi asennettu ja konfiguroitu kurssin tehtäviä varten. Päädyin käyttämään apt purge apache2 komentoa ja asentamaan apachen kokonaan uudestaan tätä tehtävää varten.

Sain apachen asennettua saltin avulla lisäämällä apache.sls:ssään pkg.installed staten. Tämän jälkeen aloin konfiguroimaan apacheen erilaista oletussivua. Tein apachelle uuden documentroot kansion, minne luon uuden oletussivun. Tein uuden hienon oletussivun apachelle. Kopioin tämän oletussivun masterille scp:llä. Lisäsin apache.sls stateen uuden file.managed staten tälle uudelle oletussivulle. Testasin ajaa staten ja se toimi oikein.

Tämän jälkeen konfiguroin apachen 000-default.confi:in tämän uuden documentrootin ja siellä olevan uuden oletussivun. Lisättyäni uuden documentrootin, kopioin myös 000-default.confin masterille. Lisäsin apache.sls:ssään uuden file.managed staten 000-default.confille. Kokeilin ja state toimi oikein.

Sitten aloin työstämään apachen uudelleenkäynnistämistä tiedoston muutoksen yhteydessä. Käytin mallina tunnilla tehtyä sshd.sls tiedostoa, jossa oltiin käytetty tätä statea(service.running). Pieniä ongelmia ilmeni. Sain virheviestin "mapping values are not allowed in this context". Aloitin ratkaisemaan ongelmaa menemällä saltstackin sivuille katsomaan dokumentaatiota salt.states.service:stä. [Täältä](https://docs.saltproject.io/en/latest/ref/states/all/salt.states.service.html#starting-or-restarting-of-services-and-daemons) katsomalla keksin kokeilla hakasulkuja pkg.installed:in eteen. Hakasulkujen lisäämisen jälkeen homma alkoi pelittää.

![](https://i.gyazo.com/b5270943bc89ca87ad1e2ac3d11612c4.png) Kuvankaappaus staten ajon jälkeen.
![](https://i.gyazo.com/c1852b88fef7ba4c153eeca518d12739.png) Kuvankaappaus uudesta default sivusta.
Kokeilin vielä poistaa 000-default.conf:in ja ajaa sen jälkeen staten.

![](https://i.gyazo.com/5c438f6326cb08dd3c3bb6a9f6f07225.png) Toimi hienosti.
![](https://i.gyazo.com/dade02e4c5875a3870ef8f0a5525aeaa.png) Kuva apache.sls tiedostosta


Lähteet:
[https://docs.saltproject.io/en/latest/ref/states/all/salt.states.service.html#starting-or-restarting-of-services-and-daemons](https://docs.saltproject.io/en/latest/ref/states/all/salt.states.service.html#starting-or-restarting-of-services-and-daemons)


b) Uutena ohjelmana päätin asentaa linux palvelimet kurssilta tutun Samban. Alotin taas poistamalla vanhan asennuksen minionilta. Tein /srv/salt kansioon uuden kansion nimeltä samba, ja sinne smb.sls tiedoston. Ajoin staten ja Samba asentui minionille.

Lisäsin smb.conf tiedostoon uuden sharen testausta varten. Kopioin smb.conf:in scp:llä. Lisäsin file.managed:in smb.conf tiedostolle.

Lisäsin service.running:in ja - watch smb.conf:ille. Testasin molemmat ja ne toimivat oikein.

Toiminnan testauksen jälkeen tutustuin file.find:iin paremmin. Menin [saltin dokumentaatioon](https://docs.saltproject.io/en/latest/ref/modules/all/salt.modules.file.html#salt.modules.file.find) tutkimaan. Kokeilin file.find:ia poistamalla /etc/samba/smb.conf:in minionilla ja ajamalle sen jälkeen smb.sls. Komennolla sudo salt '*' file.find /etc/samba mtime=10s print=path,mtime sain: ![](https://i.gyazo.com/07a5f15337a9114e73bf321c9c3aecd2.png)
Eli viimeisen kymmenen sekunnin aikana muokatut tiedostot ja aikaleimana järjestelmän tickit. Jos siis ymmärsin oikein mitä tulostin.

Lähteet: [https://docs.saltproject.io/en/latest/ref/modules/all/salt.modules.file.html#salt.modules.file.find](https://docs.saltproject.io/en/latest/ref/modules/all/salt.modules.file.html#salt.modules.file.find)

c) Aloitin tehtävän ajamalla c kohdassa esitellyn komennon sudo salt-call --local state.apply foo -l debug.
![](https://i.gyazo.com/10dd271358a1ad8daa24246f70fd2213.png) Kuvankaappaus debugista.

Salt aloittaa prosessin lukemalla minionin konfiguraatiot. Sen jälkeen ladataan [renderöijät](https://docs.saltproject.io/en/latest/ref/renderers/). Kun renderöijät on ladattu, voi salt lukea sls tiedoston sisällön. Sisällön luettuaan salt lataa tarvittavat statet eli file.managed tässä tapauksessa. Sitten salt ajaa sls tiedoston sisällön ja tulostaa vastauksen terminaaliin.

Lähteet: [https://docs.saltproject.io/en/latest/ref/renderers/](https://docs.saltproject.io/en/latest/ref/renderers/) (Ei varsinainen lähde mutta kävin täällä tutustumassa renderöijiin.)