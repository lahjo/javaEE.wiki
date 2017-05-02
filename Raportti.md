### Ohjelma lyhyesti
Ohjelmalla on mahdollisuus pitää yllä henkilörekisteriä, joka on suunnattu enemmän henkilöstö tietojen ylläpitoon. Ohjelmaan voi lisätä sekä poistaa henkilöitä ja päivitää heidän tietojaan. Ohjelmaan on myös lisätty api rajapinta joka mahdollistaa kyseisen henkilörekisterin käyttön myös muissa ohjelmissa.

--------------------------------------------------------------------------------------------------------------------
### Asennus & Järjestelmä vaatimukset
Java projekti on tehty spring mvc käyttäen ja tarvittavien jar paketienhallinta on toteutettu maven:llä. Ohjelmistoa joutuu ajamaan esim eclipse:ssä jossa käytetään esimerkiksi tomcat serveriä tai springin omassa tool suite työkalussa jossa on valmiina määritelty serveri. Tarvittavat jar paketit pystytään latamaan/päivittämään maven:llä.

Ohjelma vaatii MySQL tietokannan jotta ohjelmisto saataisiin toimimaan. Tietokannan tiedot löytyvät "Ohjelmisto & Toiminta" osiosta.

--------------------------------------------------------------------------------------------------------------------
### Ohjelmisto & Toiminta
Tietokanta pitää sisällään henkilön tietoja jota haetaan, poistetaan tai muokataan ohjelmassa. Kanta on hyvin yksinkertainen ja sisältää vain yhden taulun.

```CREATE TABLE IF NOT EXISTS `henkilorekisteri`.`henkilot` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `etunimi` VARCHAR(45) NOT NULL,
  `sukunimi` VARCHAR(45) NOT NULL,
  `puhelinnumero` VARCHAR(20) NULL,
  `henkilotunnus` VARCHAR(11) NOT NULL,
  `tilinumero` VARCHAR(19) NULL,
  `tyosuhdealkanut` DATE NOT NULL,
  `veronumero` VARCHAR(13) NOT NULL,
  `sahkoposti` VARCHAR(45) NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `henkilotunnus_UNIQUE` (`henkilotunnus` ASC))
ENGINE = InnoDB```

![Aloitussivu](https://github.com/lahjo/javaEE/blob/master/Kuvat/home.PNG)
![Henkilöhaku](https://github.com/lahjo/javaEE/blob/master/Kuvat/filter.png)
![Tietojen muokkaus](https://github.com/lahjo/javaEE/blob/master/Kuvat/edit.PNG)
![Henkilön lisääminen](https://github.com/lahjo/javaEE/blob/master/Kuvat/add.PNG)
![Api nimi haku](https://github.com/lahjo/javaEE/blob/master/Kuvat/api-name.PNG)
![Api henkilötunnus haku](https://github.com/lahjo/javaEE/blob/master/Kuvat/api-snn-filter.PNG)

--------------------------------------------------------------------------------------------------------------------
### Jatkokehitys

--------------------------------------------------------------------------------------------------------------------
### Loppuajatukset

