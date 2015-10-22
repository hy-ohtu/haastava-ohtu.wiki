Toistaiseksi kaikki tehtävät samalla sivulla.

##1 Travis

##Oletetut esitiedot 
* Tässä tehtävässä ei esitietovaatimuksia

Travis on toinen Continuous Integration -järjestelmä ohtussa käsitellyn Jenkinsin lisäksi. Kirjaudu sisään Github -tunnuksillasi osoitteessa https://travis-ci.org/. 

Käytämme esimerkkinä Uutislukija -mavenprojektia, jolla on oma github-repositorio. UutisLukija on käyttöliittymä Päivän Uutiset -rajapinnan toteuttavien uutishakuohjelmien uutisten lukemiseen. UutisLukija käyttää maven-riippuvuutenaan Päivän Uutiset -rajapinnan toteuttavaa [HackerNewsUutiset-repositoriota](https://github.com/hy-ohtu/HackerNewsUutiset), jolla taas on maven-riippuvuutena 
[Päivän Uutiset -rajapinnan repositorio](https://github.com/hy-ohtu/PaivanUutiset)

Forkkaa https://github.com/hy-ohtu/UutisLukija githubissa. Ota selvää miten repositorion lisääminen githubista travisiin tapahtuu ja triggeröi ensimmäinen buildi. 

Huomasit varmaankin, että buildi ei mennyt läpi ja muuttui punaiseksi. Virheilmoitusta lukemalla saat selville, mistä se johtuu. Ratkaise tilanne käyttämällä .travis.yml-tiedoston before_install asetuksia niin, että lopulta olet asentanut travisissa etukäteen riippuvuuksina tarvittavat repositoriot. 

##2 Git cherrypick & NetBeans Refactor 
## Esitietovaatimukset: osaat käyttää git log -komentoa 

* Lue http://git-scm.com/docs/git-cherry-pick
* cherry-pickillä saa siis haettua tiettyjen commitien muutoksia nykyiseen tilanteeseen 

Forkkaa [Hacker news -repo](https://github.com/hy-ohtu/HackerNewsUutiset) ja tee siihen uusi branchi.
* Lisää repoon System.out.println("") -rivejä joita ei todellakaan haluta tuotantovalmiiseen softaan lopulta. 
* Committaa
* Avaa NetBeansilla HTTPClient -luokka (sama kuin https://github.com/hy-ohtu/HackerNewsUutiset/blob/master/src/main/java/com/mycompany/hackernewsuutiset/HTTPClient.java). 
* Harjoitellaan NB:n metodien refaktorointia, callURL -metodi on nimittäin aika pitkä. Maalaa jokin alue jonka mielestäsi voisi eristää omaan metodiinsa (esimerkiksi if-lause), paina oikealla näppäimellä ja valitse Refactor -> Introduce -> Method. 
* Committaa
* Poista kaikki tässä tehtävässä tekemäsi muutokset manuaalisesti. Siis sekä System.out.println -rivit että metodin refaktorointi. 
* Committaa 
* Nyt kuitenkin haluaisit refaktoroinnin takaisin koska se oli hyväksi softalle, mutta et halua System.out.println -rivejä. 
* Cherry-pick auttaa, cherry-pickaa siis commit joka sisältää refaktorointimuutoksen. 
* Jos tuli konflikti, ratkaise se. Tarkista vielä, että cherry-pickisi toi ainoastaan refaktorointimuutoksen takaisin. 
* Cherry-pickaa refaktorointicommit myös masteriin

Tee Pull Request refaktorointimuutoksesta. Kaikki repoon liian paljon konflikteja aiheuttamattomat, aikaisemmin tekemättömät refaktoroinnit hyväksytään. 

##3 Versionhallinnan sisäinen toiminta

Ohjelmistokehittäjän yleissivistykseen kuuluu myös tietää, miten git toimii sisäiseltä rakenteeltaan. Lue https://git-scm.com/book/en/v2/Git-Internals-Git-Objects. 

Git on melko monimutkainen joten emme ota suoraan mallia siitä, vaan koodaamme oman yksinkertaisemman  OhtuVersionhallinta -ohjelman. Ohjelmointikieli on vapaa ja speksit ovat: 

* <code>ohtuv init</code> luo .ohtuv -kansion nykyiseen kansioon jos sitä ei ole 
* <code>ohtuv save tiedostonnimi</code> tallentaa tiedostosta kopion .ohtuv -kansioon. Tiedostolle annetaan nimeksi timestamp ja tiedostonnimi yhdistettynä tyyliin "6.9.2015.15:34.ekatiedosto". Jos nykyisessä hakemistossa ei ole .ohtuv -kansiota, ohjelma lähtee hakemaan ylähakemistoista kansiota ja tallentaa kopion ensimmäisenä löytyvään. Jos .ohtuv -kansiota ei löydy edes juuresta, ohjelma ilmoittaa ettei löytänyt ohtuv -repositoriota. 
* esimerkiksi <code>ohtuv restore 6.9.2015 ekatiedosto</code> palauttaa 6.9.2015.15:34.ekatiedosto -tiedoston nykyiseksi ekatiedostoksi. Jos päivältä 6.9.2015 on useita eri kopioita, ohjelma listaa jokaisen niistä nimen ja pyytää käyttäjää spesifioimaan tarkemmin. 

Tee forkattuun ohtu2015 -repoosi kansio viikko2 ja lisää ohjelmasi koodit sinne.

## 4. Coveralls

[Coveralls](https://coveralls.io/) on raportointityökalu joka on yhteensopiva Travisin kanssa. 

Tämä tehtävä vaatii että sinulla on forkattu https://github.com/hy-ohtu/UutisLukija ja sille pystytetty Travis-CI, tee siis edellisen viikon tehtävä 10 jos ei ole. 

Nyt konffaamme Uutislukijalle Coveralls -raporttityökalun. Kirjaudu sisään github-tunnuksillasi. Seuraa coverallsin ohjeita niin, että lopulta Uutislukijan sivusi näyttää [tältä](http://i.imgur.com/TuuPkiO.png?1) mutta hieman tyhjemmältä. Älä siis jätä sivua "There have been no builds for this repo." -tilaan. 

Konfiguroi Uutislukijan README näyttämään coverallsin README -badge, markdown-tägi löytyy edellisen kuvan oikealta laidalta. 

##5 Johdantoa lisensseihin

Open Source Initiative on voittoa tuottamaton organisaatio, joka perustettiin vuonna 1998 muinaisen Netscape Communicatorin lähdekoodin julkaisun innoittamana viralliseksi avoimen lähdekoodin asioita ajavaksi organisaatioksi. OSI on aktiivisesti osallistunut avoimen lähdekoodin yhteisön rakennukseen, julkiseen näkyvyyteen sekä koulutukseen. 

Lue http://opensource.org/faq ja http://opensource.org/docs/osd. Määrittele 1 lauseella jokainen termeistä: 
* copyleft
* contributor agreement
* public domain
* permissive open source licence

Sekä vastaa kysymykseen: kun olet löytänyt sopivan lisenssin, mitä teet kun haluat julkaista koodisi sillä? 

Lisää tiedosto forkatun ohtu2015 -reposi kansioon viikko2. 

##6 Lisenssit

[Tmc-netbeans](https://github.com/testmycode/tmc-netbeans) on epäyhteensopiva [eclipsen](https://eclipse.org/legal/eplfaq.php) kanssa. Miksi? Kirjoita syy tiedostoon ja lisää se ohtu2015 -reposi viikko2-kansioon. 

##7 Wiremockitus

[Wiremock](http://wiremock.org/) on työkalu nettiä käyttävien softakomponenttien mockitukseen. Tässä tehtävässä testaamme ja  mockitamme [Hacker News Uutiset](https://github.com/hy-ohtu/HackerNewsUutiset) niin, ettei testaus tarvitse enää nettiyhteyttä. 

* Forkkaa repo jos sinulla ei vielä ole forkkia
* Kirjoita Hacker News Uutisille JUnit-testit niin että testikattavuus on mahdollisimman lähellä 100%. Muuta tarvittaessa koodia paremmin testattavaksi. 
* Kirjoita yksikkötestit myös PaivanUutisille ja UutisLukijalle joiden repot löytyvät [täältä](https://github.com/hy-ohtu/). Forkkaa repot ja aseta travis käyttämään forkkejasi 
* Wiremockita ja testaa että testit toimivat kun laitat nettiyhteyden pois päältä
* **Huom. älä yritä lisätä get-stubille "Accept"-headeria!**