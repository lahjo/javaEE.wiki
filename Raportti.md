### Ohjelma lyhyesti
Ohjelmalla on mahdollisuus pitää yllä henkilörekisteriä, joka on suunnattu enemmän henkilöstö tietojen ylläpitoon. Ohjelmaan voi lisätä sekä poistaa henkilöitä ja päivitää heidän tietojaan. Ohjelmaan on myös lisätty api rajapinta joka mahdollistaa kyseisen henkilörekisterin käyttön myös muissa ohjelmissa.

--------------------------------------------------------------------------------------------------------------------
### Asennus & Järjestelmä vaatimukset
Java projekti on tehty spring mvc käyttäen ja tarvittavien jar paketienhallinta on toteutettu maven:llä. Ohjelmistoa joutuu ajamaan esim eclipse:ssä jossa käytetään esimerkiksi tomcat serveriä tai springin omassa tool suite työkalussa jossa on valmiina määritelty serveri. Tarvittavat jar paketit pystytään latamaan/päivittämään maven:llä.

--------------------------------------------------------------------------------------------------------------------
### Ohjelmisto & Toiminta
Ohjelmisto on rakennettu käyttäen kolmikerros arkkitehtuuria, jolloin ylläpitäminen ja ohjelmiston päivittäminen olisi jatkokehityksen kannalta helpompaa.

![code map](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/codeMap.png)

Ohjelmassa pääasiallisena Application programming interfacena käytetännn Yahoon tarjoamaa YQL rajapintaa, mutta tueksi on laitettu Googlen finance rajapinta siltä varalta jos Yahoon rajapinta kaatuu tai antaa vajaavaista tietoa.
Yahoosta tai Googlesta haetaan osakeyhtiön osakekurssi, päivän ylin ja alin osake heilahdus sekä haetaan yrityksen markkina-arvo. Samalla myös noudetaan yrityksen osake kurssi tiedot maksimissaan vuoden ajalta. Tämä siitä syystä koska Application programming interface on julkinen rajapinta jossa on rajoitettu kutsu määrä ja tätä kutsumäärää pyritään pitämään mahdollisimman alhaisen mutta silti saada tarvittava tieto.

![Osake kurssi](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/quote.png)
![Mennyt osake kurssi](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/chartHistoricData.png)

Ohjelma hakee uutiset Yahoon RRS feedistä jonka jälkeen feedi parsetaan ja listataan sivustolle. Uutiset heitetään IBM bluemixiin jossa niille tehdään Sentiment analyysi sekä etsitään tärkeimmät avainsanat jonka jölkeen saatu tulos liitetään kuhunkin uutiseen.

![uutiset](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/news.png)

![avainsanat](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/keywords.png)

Yrityksen tuotiedot haetaan Morningstar's rajapinnasta ja tiedot esitetään sivustolla taulukko muodossa sekä kaaviona.

![Tulot](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/incomeStatement.png)

Haku toiminto on toteutettu Markit On Demand Application programming interfacen avulla josta noudetaan tekstikenttään suotetyn tekstin mahdollisia yritys ehdottuksia.

![Haku](https://github.com/lahjo/aspNet-harjoitustyo-YahooFinance-stock-market/blob/master/wiki-kuvat/search.png)

Viimeinen Application programming interface jota on käytetty on DBpedian josta noudetaan yrityksen lyhyt kuvaus.

--------------------------------------------------------------------------------------------------------------------
### Jatkokehitys
Mahdollisina jatkokehityksinö voisi olla oman tietokannan pystytys johon tieto kerättäisiin data mining tyyppiseen data lake ajattelu mallin tapaan, näin myös Application programming interfacejen jatkuva kysely ja kuormitus vähenisi koska tieto saataisiin omasta tietokannasta ja vain uusi data louhittaisiin Application programming interfacejen avulla omaan tietokantaan.

Myös ohjelmaan voisi lisätä osake hakua rajapinnan laajutta, tällä hetkellä ei välttämättä esim Helsingin pörssiin kuuluvien yhtiöiden tietoja saada noudettua toivotulla tavalla koska käytetyt Application programming interfacet ovat suuntautuneita Amerikan pörssiosake kurssi seurantaan pääsääntöisesti.

--------------------------------------------------------------------------------------------------------------------
### Loppuajatukset
Itse olen tyytyväinen lopputulokseen ja harjoitus oli sopivan haastava eri Apien hallinnan kannalta ja datan esittämisestä Single page tyyppiselle ohjelmalle.

Tunteja tyhön käytetty keskimäärin noin 40h.

