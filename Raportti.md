### Ohjelma lyhyesti
Ohjelmalla on mahdollista pitää yllä henkilörekisteriä, joka on suunnattu enemmän henkilöstö tietojen ylläpitoon. Ohjelmaan voi lisätä sekä poistaa henkilöitä ja päivittää heidän tietojaan. Ohjelmaan on myös lisätty api rajapinta joka mahdollistaa kyseisen henkilörekisterin käytön myös muissa ohjelmissa.

--------------------------------------------------------------------------------------------------------------------
### Asennus & Järjestelmä vaatimukset
Java projekti on tehty spring mvc käyttäen ja tarvittavien jar pakettienhallinta on toteutettu maven:llä. Ohjelmistoa joutuu ajamaan esim eclipse:ssä jossa käytetään esimerkiksi tomcat serveriä tai springin omassa tool suite työkalussa jossa on valmiina määritelty serveri. Tarvittavat jar paketit pystytään latamaan/päivittämään maven:llä.

Ohjelma vaatii MySQL tietokannan jotta ohjelmisto saataisiin toimimaan. Tietokannan luontilause löytyy "Ohjelmisto & Toiminta" osiosta.

--------------------------------------------------------------------------------------------------------------------
### Ohjelmisto & Toiminta
Ohjelmisto on toteutettu kolmikerros arkkitehtuurilla jossa käytetään springin mvc ratkaisua. Tietokantaa käytetään DAO luokan kautta, ohjelmisto hyödyntää controllereita oikean sivun määrittelyssä ja asetuksille on oma konfiguraatio tiedosto.

Tietokanta pitää sisällään henkilön tietoja jota haetaan, poistetaan tai muokataan ohjelmassa. Kanta on hyvin yksinkertainen ja sisältää vain yhden taulun.

> CREATE TABLE IF NOT EXISTS `henkilorekisteri`.`henkilot` (
>   `id` INT NOT NULL AUTO_INCREMENT,
>   `etunimi` VARCHAR(45) NOT NULL,
>   `sukunimi` VARCHAR(45) NOT NULL,
>   `puhelinnumero` VARCHAR(20) NULL,
>   `henkilotunnus` VARCHAR(11) NOT NULL,
>   `tilinumero` VARCHAR(19) NULL,
>   `tyosuhdealkanut` DATE NOT NULL,
>   `veronumero` VARCHAR(13) NOT NULL,
>   `sahkoposti` VARCHAR(45) NULL,
>   PRIMARY KEY (`id`),
>   UNIQUE INDEX `henkilotunnus_UNIQUE` (`henkilotunnus` ASC))
> ENGINE = InnoDB



Aloitussivulla listataan kaikki henkilöt, jotka löytyvät tietokannasta. Sivulla voidaan joko hakea henkilöitä käyttäen haku toimintoa tai siirtyä henkilöiden muokkaus sivulle jossa voidaan päivittää henkilön tietoja.
![Aloitussivu](https://github.com/lahjo/javaEE/blob/master/Kuvat/home.PNG)

Henkilöitä voidaan suodattaa nimen perusteella. Haku kenttään käy sekä suku- että etunimet.
![Henkilöhaku](https://github.com/lahjo/javaEE/blob/master/Kuvat/filter.png)

Henkilön tietoja voidaan muokata lomakkeen avulla. Samassa näkymässä henkilö voidaan myös poistaa mikäli painaa lomakkeen alakulmassa olevaa ruksia. Henkilötiedot haetaan tietokannasta henkilötunnuksen perusteella.
![Tietojen muokkaus](https://github.com/lahjo/javaEE/blob/master/Kuvat/edit.PNG)

Uusia henkilöitä voidaan lisätä käyttäen kuvan mukaista lomaketta. Lomakkeeseen syötetään vaadittavat tiedot, jotka tallennetaan tietokantaan.
![Henkilön lisääminen](https://github.com/lahjo/javaEE/blob/master/Kuvat/add.PNG)

Ohjelmaan on toteutettu haku api, jonka avulla henkilöitä voidaan hakea tietokannasta. Alla olevassa kuvassa henkilö on haettu nimen perusteella. Url: henkilorekisteri/api/{nimi}
![Api nimi haku](https://github.com/lahjo/javaEE/blob/master/Kuvat/api-name.PNG)

Apin on myös toteutettu henkilöhaku henkilötunnuksen perusteella. Url: henkilorekisteri/api/henkilotunnus/{henkilötunnus}
![Api henkilötunnus haku](https://github.com/lahjo/javaEE/blob/master/Kuvat/api-snn-filter.PNG)

--------------------------------------------------------------------------------------------------------------------
### Jatkokehitys
Jatkokehityksenä voisi olla kirjautumis ominaisuus järjestelmään. Ohjelmistoon olisi hyvä lisätä asetuskohta josta voisi määritellä asetuksia kuten onko api toiminnassa vai ei sekä luoda apille oma apikey.

Apia voisi laajentaa niin että se käyttäisi apikey:tä sekä olisi rajapintoja henkilön lisäämiseen, poistamiseen ja muokkaamiseen. Tämä ominaisuus ei olisi hankala toteutaa ja vaatisi vain hieman logiikan tekemistä ja controlleriin lisättäisiin uusia polkuja.

--------------------------------------------------------------------------------------------------------------------
### Loppuajatukset
Projektityö onnistui mielestäni hyvin ja toteutus vastaa kutakuinkin suunniteltua lopputulosata. Joitain asioita on jätetty pois ajan puutteen vuoksi.

Ryhmätyöskentely projektissa alkoi hyvin, mutta pari jonka kanssa tein projektia jätättäyityi pois kesken kaiken alkuvaiheessa joten jouduin teemään projektin loppujen lopuksi yksin.

Tunteja käytetty kokonaisuudessaan projektiin n.70h
