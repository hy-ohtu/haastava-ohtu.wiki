Haastavaohtu on 1op kurssi, joka sisältää syksyn 2015 Ohjelmistotuotanto -kurssin uudet haastavat tehtävät. Kurssi on tarkoitettu ohtun peruslaskarit tehneille tai ennen syksyä 2015 ohtun käyneille. Tehtyäsi kaikki lähetä maili luukkaiselle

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

##8 Webissä toimiva uutislukija ja Continuous deployment pipeline

Tehtävänä on toteuttaa [Spark-sovelluskehysen](http://sparkjava.com/) avulla [uutislukijasta](https://github.com/hy-ohtu/UutisLukija) webissä toimiva versio. Ohjelma voi näyttää esimerkiksi seuraavalta https://spark-testi.herokuapp.com/

Ei haittaa vaikka et olisi tehnyt elämäsi aikana vielä yhtään web-sovellusta, Spark on hyvin yksinkertainen ja itse ohjelma ei vaadi kovin montaa riviä koodia.

Ohjelmoinnin sijaan pääpaino tehtävässä on konfiguroinnilla. Tehtävässä tulee toteuttaa [continuous deployment pipeline](http://martinfowler.com/bliki/DeploymentPipeline.html), jonka avulla jokainen testit läpäisevä githubiin pushattu versio deployataan automaattisesti [herokuun](https://www.heroku.com/)

Automatisoidun testauksen tulee olla kattavaa, rivikattavuudeltaan mielellään vähintään 90%. Pelkkä automatisoitu yksikkötestaaminen ei riitä, ohjelmaa tulee testata myös selaimen tasolla (katso viheitä testaamiseen [täältä](https://github.com/hy-ohtu/ohtu2015/wiki/Laskari-4-haastava#vihjeit%C3%A4)). Ohjelman testiraportin pitää olla nähtävissä Coverallsissa. Travis- ja Coveralls-badget tulee olla näkyvillä projektin repositorion readmessa. Readmesta tulee myös löytyä linkki ohjelman herokuun deployattuun versioon.

Palauta tehtävä laittamalla palautelomakkeen kommenttiosaan linkki ohjelman repositorioon. 

Tehtävä voi olla osin haastava, kysy apua jos juutut. Muista kuitenkin lukea ensin [http://sparkjava.com/](http://sparkjava.com/) documentation ja tutorial.

**Rastien määrä**
* Kaikki toimii, testit olemassa ja raportit coverallsissa 8 rastia
* ei coverallsia -1 rasti
* ei testejä -2 rastia
* alhainen testikattavuus -1 rasti
* travis ei toimi -3 rastia

### Vihjeitä:
* Ohjeita selaimen tasolla testaamiseen löytyy [täältä](https://www.learnhowtoprogram.com/lessons/integration-testing-with-fluentlenium-tuesday-homework), katso myös [tämä](https://github.com/nhurion/spark-it).
* Jos et tehnyt viikon 1 viimeistä tehtävää, voit ottaa Travis-konfiguraatioon mallia [tästä](https://github.com/hy-ohtu/UutisLukija).
* heroku suorittaa projektiasi antamalla juurihakemistossa komennon <code>java -jar ./target/jartiedostonnimi.jar </code> sen jälkeen kun on generoitu jar komennolla <code>maven assembly:assembly</code>. Ennen deployasta herokuun kannattaa kokeilla että sama toimii lokaalisti!
* suorita deployaaminen travisista maven-pluginin avulla suorittamalla onnistuneen tiestien suorituksen jälkeen komento <code>mvn heroku:deploy</code>
* jotta travis pystyisi deployaamaan sovelluksesi herokuun, on sille määriteltävä _HEROKU_API_KEY_ komentoriviparametrina, ks ohje komentoriviparametrin määrittelemiseen [täältä](http://docs.travis-ci.com/user/environment-variables/)

## 9. Hello Maven!

Selvitä itsellesi mitä Maven-pluginilla tarkoitetaan:
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-programming-maven.html#writing-plugins-what-is-plugin

Tehtyäsi tämän tehtävän olet tehnyt yksinkertaisen Maven pluginin, joka tulostaa syöttämäsi merkkijonon info-lokiin. Tehtävä tarjoaa perustan myös paljon haastavamman pluginin kirjoitukseen.

Plugin Descriptor määrittelee mm. Maven pluginin _Mojot_, niiden käyttäytymisen ja paljon muuta. Emme kirjoita tässä tehtävässä omaa descriptoria vaan annamme Mavenin generoida descriptorin puolestamme. Tutustu silti päälipuolisesti seuraavan sivun sisältöön:
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-plugin-descriptor.html

Maven -plugin koostuu joukosta Mojoja, joista jokainen on oma javaluokkansa. Mojoa vastaava javaluokka sisältää joukon annotaatioita, jotka kertovat Mavenille kuinka pluginia vastaava descriptori luodaan.

Ennen kuin voimme aloittaa Mojojen koodauksen on luotava uusi Maven projekti. Maven _Archetype pluginin generate_ -goal luo tyhjän pluginille sopivan projektin:
```
mvn archetype:generate \
        -DgroupId=GROUPID \
        -DartifactId=PLUGININ_NIMI-maven-plugin \
        -DarchetypeGroupId=org.apache.maven.archetypes \
        -DarchetypeArtifactId=maven-archetype-mojo
```
Jos nimeämiskäytännöt ovat sinulle vielä epäselviä niin lue tämä:
https://maven.apache.org/guides/mini/guide-naming-conventions.html

Huom! ArtifactId tulee määritellä muodossa:
PLUGININ_NIMI-maven-plugin, tai maven-PLUGININ_NIMI-plugin

Uusi projektisi sisältää nyt POM:in ja esimekki-Mojon. Tärkeimpänä huomiona POM:n elementti &lt;packaging&gt;, joka määrittelee pakkauksen olevan muotoa maven-plugin. Elementti muuttaa Mavenin lifecycleä siten, että Plugin Descriptor luodaan automaattisesti ajamalla _mvn install_ projektin kansiossa. Lue lisää aiheesta täältä:
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-custom-plugin.html#writing-plugins-sect-creating-plugin-project

Kirjoitetaan seuraavaksi pluginimme ensimmäinen Mojo! Luo samaan kansioon esimerkki-Mojon kanssa luokka <code>ViestiMojo.java</code>:
```
public class ViestiMojo {
    //...
}
```

Jokaisen pluginin on toteutettava rajapinta <code>org.apache.maven.plugin.Mojo</code>.
Me toteutamme rajapinnan perimällä luokan <code>org.apache.maven.plugin.AbstractMojo</code>.

```
public class ViestiMojo extends AbstractMojo {
    //...
}
```

Selvitä itsellesi, mitkä tärkeät metodit AbstractMojo tarjoaa:
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-custom-plugin.html#writing-plugins-simple-java-mojo

Ja ota selvää loggauksen eri tasoista:
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-custom-plugin.html#writing-plugins-sect-logging

Lisätään Mojoon attribuutti _viesti_ ja metodi, jolla viesti lähetetään info-lokiin.

```
//...
private Object viesti = "Hello maven!;

public void execute() throws MojoExecutionException, MojoFailureException {
    getLog().info(viesti.toString());
}
//...
```

Mojostamme puuttuu vielä annotaatio, jonka perusteella Maven generoi plugin descriptorin. Maven-pluginit annototoidaan hieman erikoisella tavalla kommenttien sisään. Tehdään annotaatiot, jotka määrittelevät Mojollemme goalin sekä sen, että goalin suoritus ei vaadi projektia:

```
//...
/**
 * Määritellään mojon goaliksi lahetys:
 *
 * @goal lahetys
 * @requiresProject false
 * 
 */
public class ViestiMojo //...
```

Mene plugin projektisi juureen ja aja:
```
$ mvn install
```

Plugin on nyt valmiina suoritettavaksi!

Voit nyt suorittaa pluginisi seuraavalla komennolla:
```
$ mvn GROUPID:ARTIFACTID:VERSIO:lahetys
```
Voimme suorittaa pluginin missä tahansa hakemistossa, myös sellaisissa joissa ei ole pom.xml-tiedostoa, koska määrittelimme, että lahetys-goal ei tarvitse projektia toimiakseen.

Miksi plugin toimii nyt yhtäkkiä koneesi jokaisessa hakemistossa? Kun asennat pluginin komennolla _mvn install_ tallentuu pluginista generoitu jar-tiedosto koneesi hakemistossa _.m2_-sijaitsevaan lokaaliin maven-repositorioon. Kun suoritat pluginin, maven etsii pluginin koodia ensisijaisesti lokaalista repositoriosta.

## 2 Pluginin parametrit

Useat Maven pluginit vaativat käyttäjältä parametreja. Voimme määritellä annotaatioden avulla, että pluginimme goal _laheta_ ottaa parametrin nimeltään _viesti_, jonka oletusarvo on "Hello Mojo!". Huomaa että parametrillä on sama nimi kuin aiemmin määrittelemällämme attribuutilla.

```
public class ViestiMojo // 
  /**
  * Olio, joka tulostetaan logiin.
  *
  * @parameter 
  *      expression="${lahetys.viesti}" 
  *      default-value="I'm the default Hello maven"    
  */
  //...
}
```

Voit suorittaa parametrin ottavan maven goalin muutamalla eri tavalla.

Parametrin arvo komentoriviltä määritellään seuraavasti:
```
$ mvn GROUPID:ARTIFACTID:VERSIO:lahetys -Dlahetys.viesti="Hello Maven!"
```

Jos olet liittänyt pluginisi johonkin projektiisi voit muokata parametrin arvoa esimerkiksi seuraavilla tavoilla:

```
<project>
    ...
        <properties>
                <lahetys.viesti>Hello Maven</lahetys.viesti>
        </properties>
</project>
```

...tai määrittelemällä suoraan pluginin konfiguraation kautta:
```
<project>
    ...
        <build>
            <plugins>
                <plugin>
                    <groupId>GROUPID</groupId>
                    <artifactId>PLUGINISI_NIMI-maven-plugin</artifactId>
                    <version>VERSIO</version>
                    <configuration>
                        <viesti>Hello Maven!</viesti>
                    </configuration>
                </plugin>
            </plugins>
        </build>
    ...
</project>
```

Selvitä kuinka voit lyhentää komennon muotoon: ```$ mvn PLUGININ_NIMI:lahetys``` 
http://books.sonatype.com/mvnref-book/reference/writing-plugins-sect-custom-plugin.html#writing-plugins-sect-plugin-prefix

Eli jos pluginisi artifactId on viesti-maven-plugin tulisi pluginin toimia komennolla:
```
$ mvn viesti:lahetys -Dlahetys.viesti="Hello Maven!"
```

*Laajenna* pluginiasi nyt siten, että sille voi antaa _kaksi_ parametria, joilla molemmilla on default-arvo. Laajennuksen jälkeen pluginisi tulisi toimia seuraavasti (epäoleellinen poistettu tulostuksesta):

```
mluukkai@melkki:~$ mvn viesti:lahetys
[INFO] Hello maven
mluukkai@melkki:~$ mvn viesti:lahetys -Dlahetys.tervehdys="Hei"
[INFO] Hei maven
mluukkai@melkki:~$ mvn viesti:lahetys -Dlahetys.tervehdys="Auf wiedersehen" -Dlahetys.viesti="plugin"
[INFO] Auf wiedersehen plugin
```

## 10 code-plugin

Tehdään plugin, jonka avulla käyttäjän on mahdollista tehdä erilaisia kyselyjä projektin lähdekoodiin.  Pluginistasi siis tulee tehdä sellainen, että se toimii ainoastaan projektin yhteydessä.

Tee ensin goal _tree_, joka näyttää unixin tree-komennon tavoin mitä koodi- ja testitiedostoja ohjelman src-hakemiston alta löytyy:

<pre>
melkki$  mvn code:tree               
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building OhtuVarasto 1.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO]   ohtu
[INFO]       ohtuvarasto
[INFO]           Main.java
[INFO]           Varasto.java
[INFO] 
[INFO]   ohtu
[INFO]       ohtuvarasto
[INFO]           VarastoTest.java
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] ------------------------------------------------------------------------
</pre>

Tee seuraavaksi goal _todo_, joka etsii projektin lähdekoodista kaikki paikat, joissa lukee _// TODO:_ ja näyttää rivin jälkeiset 5 riviä allaolevan esimerkin mukaan:

<pre>
melkki$ mvn code:todo
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building OhtuVarasto 1.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] Main.java
[INFO] 
[INFO]   6          // TODO: kokeile paremmilla syötteillä
[INFO]   7          Varasto mehua = new Varasto(100.0);
[INFO]   8          Varasto olutta = new Varasto(100.0, 20.2);
[INFO]   9  
[INFO]  10          System.out.println("Luonnin jälkeen:");
[INFO]  11          System.out.println("Mehuvarasto: " + mehua);
[INFO] 
[INFO] 
[INFO] Varasto.java
[INFO] 
[INFO]   9      // TODO: kutsu täältä 2 parametrista konstruktoria
[INFO]  10      
[INFO]  11      public Varasto(double tilavuus) {
[INFO]  12          if (tilavuus > 0.0) {
[INFO]  13              this.tilavuus = tilavuus;
[INFO]  14          } else {
[INFO] 
[INFO]  75      // TODO: tulostus englanniksi
[INFO]  76      
[INFO]  77      public String toString() {
[INFO]  78          return ("saldo = " + saldo + ", vielä tilaa " + paljonkoMahtuu());
[INFO]  79      }
[INFO]  80  }
[INFO] 
[INFO] 
[INFO] ------------------------------------------------------------------------
</pre>

Tee todo-goalissa näytettävien rivien määrä konfiguroitavaksi:

<pre>
melkki$ mvn code:todo -Dtodo.rows=2
[INFO] Scanning for projects...
[INFO]                                                                         
[INFO] ------------------------------------------------------------------------
[INFO] Building OhtuVarasto 1.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO] 
[INFO] Main.java
[INFO] 
[INFO]   6          // TODO: kokeile paremmilla syötteillä
[INFO]   7          Varasto mehua = new Varasto(100.0);
[INFO]   8          Varasto olutta = new Varasto(100.0, 20.2);
[INFO] 
[INFO] 
[INFO] Varasto.java
[INFO] 
[INFO]   9      // TODO: kutsu täältä 2 parametrista konstruktoria
[INFO]  10      
[INFO]  11      public Varasto(double tilavuus) {
[INFO] 
[INFO]  75      // TODO: tulostus englanniksi
[INFO]  76      
[INFO]  77      public String toString() {
[INFO] 
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
</pre>

## 11 Hello gradle

[Gradle](http://gradle.org/) on mavenia uudempi, erityisesti Android-maailmassa suosittu projektinhallinta/buildi-järjestelmä. 

Tutustu gradleen ja muuta [Ohtuvarasto](https://github.com/mluukkai/ohtu2015/blob/master/viikko1/OhtuVarasto.zip) gradle-muotoon. 

Selvitä mitä kaikkia gradle-taskeja java-pluginilla on. 

Kokeile ainakin seuraavia:
* käännä projekti
* aja testit
* riko joku testi ja katso miten gradle raportoi tilanteen
* luod projektista jar, jonka voi suorittaa komentoriviltä

Jos olet NetBeansin käyttäjä, asenna NB:hen gradle-plugin.

## 12 Spark with gradle

Tee viime viikon webissä toimivasta uutislukijasta gradlella buildattava versio. Riittää, että pystyt kääntämään koodin, ajamaan testit ja generoimaan kaikki riippuvuudet sisältävät jar-tiedoston, jonka voi suorittaa seruaavaan tapaan:

<pre>
melkki$ java -jar spark_gradle-all.jar
</pre>

Jos et tehnyt tehtävää, voit ottaa pohjaksesi [esimerkkivastauksen](https://github.com/mluukkai/sparc_test)

##13 REST-api ja mikropalveluarkkitehtuuri

<em>Tehtävässä on osat 1-7. </b> </em> 

Yksi viime aikoijen hypetermeistä ohjelmistokehityksessä on ollut _microservices_ eli suomeksi mikropalvelut. Wikipedian [määritelmä](https://en.wikipedia.org/wiki/Microservices):
> In computing, microservices is a software architecture style in which complex applications are composed of small, independent processes communicating with each other using language-agnostic APIs. These services are small, highly decoupled and focus on doing a small task, facilitating a modular approach to system-building.

Jos haluat tietää lisää mikropalveluista, lue [http://martinfowler.com/articles/microservices.html](http://martinfowler.com/articles/microservices.html) 

Teemme tässä tehtävässä ohjelman tai ohjelmiston, joka koostuu muutamasta pieneen asiaan keskittyvästä palvelusta, eli mikropalvelusta sekä näiden kanssa kommunikoivasta asiakasohjelmasta. Palvelut pyörivät webissä ja kommunikointi niiden kanssa tapahtuu HTTP-protokollaa käyttäen, seuraten _RESTful_-periaatteita. Palvelumme ovat siis REST-apeja.

Emme mene nyt sen tarkemmin siihen mitä kaikkea termi REST pitää sisällään (googlaa jos kiinnostaa), tarkastelemme ainoastaan yhtä tapaa tehdä HTTP REST -apeja. Apimme toimivat seuraavien periaatteiden mukaan
* tieto siirretään [json-muodossa](https://fi.wikipedia.org/wiki/JSON)
* jos apikutsu ei muuta palvelun tilaa, se tehdään HTTP:n pyyntötyypillä GET
* jos apikutsu muuttaa palvelun tilaa, esim. luo palveluun uuden resurssin (eli esim. rivin tietokantaan), tehdään se HTTP:n pyyntötyypillä POST

Hieman yksinkertaistaen, kun mennään normaalisti katsomaan web-sivun sisältöä, tehdään GET-pyyntö johonkin urliin. Esim HTTP GET osoitteeseen [https://ohtustats-s2015.herokuapp.com/submissions/public.json](https://ohtustats-s2015.herokuapp.com/submissions/public.json) näyttää kurssin tehtävien palautukset json-muodossa. Myös linkkien klikkaus selaimessa aiheuttaa GET-pyynnön. Pyynnön vastauksena siis lähetetään yleensä jotain dataa, eli html-koodi selaimelle näytettäväksi tai json-muotoista "raakadataa". Palautettua dataa sanotaan pyynnön vastauksen (engl. response) _body_ksi. Bodyn mukana lähetetään myös pyynnön [statuskoodi](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes). Tuttuja statuskoodeja ovat 200, eli onnistunut pyyntö ja 404 eli document not found.

Myös POST-pyyntö kohdistuu tiettyyn url:iin. Pyynnön mukana lähtee viesti eli _body_, joka voi sisältää jollakin tavoin enkoodattua tietoa. Selain lähettää websivuilla olevien formien tiedot HTTP POST:illa. Lisää HTTP:n pyyntötyypeistä esim. osoitteessa [http://www.w3schools.com/tags/ref_httpmethods.asp](http://www.w3schools.com/tags/ref_httpmethods.asp) 

### osa 1: warmup ja workflow

Kloonaa Person-palvelun sisältämä repositorio [https://github.com/mluukkai/PersonService](https://github.com/mluukkai/PersonService) 

Palvelumme persistoivat oliot [MongoDB](https://www.mongodb.org/)-tietokantaan. Mongo on ns. dokumenttitietokanta. Hoidamme olioiden käsittelyn [Morphia](http://mongodb.github.io/morphia/)-kirjaston avulla, ja mongosta tehtävässä ei tarvitse tietää oikeastaan mitään. Jos et halua asentaa Mongoa koneellesi, valitse itsellesi vapaa tietokantainstanssi [täältä](https://github.com/hy-ohtu/ohtu2015/wiki/MongoDB). 

Person-palvelu on toteutettu  [Spark](http://sparkjava.com/)-frameworkilla. Palvelu (ks. tiedosto [App.java](https://github.com/mluukkai/PersonService/blob/master/src/main/java/com/mycompany/App.java)) on rekisteröitynyt kuuntelemaan seuraavia urleja eli "routeja":
* _GET /ping_ palauttaa tietoja palvelusta
* _GET /persons_ palauttaa kaikki järjestelmään rekisteröityneet käyttäjät. Ennen routen suorittamista suoritetaan kuitenkin _before_-filtteri, joka tarkastaa että käyttäjä on tunnistautunut 
  * tunnistautuminen tapahtuu pyynnön mukana lähetettävän Authorization-[headerin](http://code.tutsplus.com/tutorials/http-headers-for-dummies--net-8039) sisältönä lähetetyn _tokenin_ eli satunnaisen merkkijonon avulla 
  * jos autentikaatiotoken ei ole, palauttaa, palautetaan käyttäjälle statuskoodi 401 ja asianmukainen virheilmoitus.
* _POST /persons_ luo pyynnön mukana lähetettävän jsonin perusteella uuden käyttäjän
  * jos käyttäjäolion luominen jostain syystä epäonnistuu, palautetaan statuskoodi 400 ja virheilmoitus
* _POST /session_ saa parametriksi jsonin, jossa on käyttäjätunnus ja salasana. Jos samat löytyvät tietokannasta, luodaan, ja palautetaan _autentikaatiotoken_, jonka avulla asiakas voi jatkossa suorittaa autentikaatiota vaativia toimenpiteitä (kuten GET /persons)
* HTTP:llä kommunikoitaessa on hyvä määritellä vastausten enkoodausmuoto. Tämä tapahtuu asettamalla vastaukseen _Content-Type_-headeri. Headerin asettaminen tapahtuu _after_-filtterissä, joka suoritetaan _jokaisen_ routen suorittamisen jälkeen.

Sovellus käyttää siis [tokeneihin perustuvaa autentikaatiota](https://scotch.io/tutorials/the-ins-and-outs-of-token-based-authentication), jossa periaatteena on se, että operaatiot jotka eivät ole kaikille sallittuja on suojattu siten, että pyyntöihin on lisättävä mukaan validi autentikaatiotoken. Token välitetään pyynnön Authorization-headerin arvona. Tokenin saa haltuunsa kirjautumalla, eli sovelluksessamme lähettämällä käyttäjätunnuksen ja salasanan POST-pyynnöllä osoitteeseen '/session'. Tokenautentikaatio on nimenomaan se tapa, millä REST-apien kanssa tapahtuva kommunikaatio tapahtuu. Sovelluksessamme toteutus on suoraviivainen ja noudattaa melkien [OAuth 2.0](https://en.wikipedia.org/wiki/OAuth)-standardin [Resource Owner Password Credentials Grant](http://tools.ietf.org/html/rfc6749#section-4.3)-flowta. Person-palvelu tallettaa generoidut validit tokenit muistiin, eli _token säilyy niin kauan validina kuin palvelu on päällä_, uudelleenkäynnistyksen jälkeen vanhat tokenit eivät ole enää voimassa.

Käynnistä sovellus. Käynnistyksen helpottamista varten projektin juuressa on skripti <code>run_person.sh</code>, joka suorittaa pari tuttua maven-komentoa. Sovellus käynnistyy porttiin 4567

Kokeile eri urleja selaimella, [curlilla](http://curl.haxx.se/) ja postmanilla [https://www.getpostman.com/] Selain on lähes käyttökelvoton apien testailemiseen. Ehkä tarkoitukseen paras työkalu on postman. Tee seuraavat:
* luo käyttäjä, pyynnön mukana menevän jsonin oletetaan olevan muotoa

<pre>
{
    "name": "pihla",
    "username": "pihla",
    "password": "salainen",
    "address": "mannerheimintie"
}
</pre>
* kirjaudu järjestelmään
* kokeile listata käyttäjät ilman autentikaatiotokenia
* listaa käyttäjät siten että autentikaatiotoken on määritelty
* tee koodiin _esifiltteri_, jonka avulla jokaisesta pyynnöstä tulostuu alla olevan esimerkin tapaan _metodi, headerit ja body_ eli pyyntöön liittyvä data

<pre>
---------------------
POST
Accept = */*
Accept-Encoding = gzip, deflate
Accept-Language = en-US,en;q=0.8,fi;q=0.6
Authorization = 39defbca-f5d3-472b-b2d9-c87d8c36c2ad
CSP = active
Cache-Control = no-cache
Connection = keep-alive
Content-Length = 110
Content-Type = text/plain;charset=UTF-8
Host = localhost:4567
Origin = chrome-extension://fhbjgbiflinjbdggehcddcbncdddomop
Postman-Token = 25767dce-6cd2-50d8-eac0-74bd17cbdb58
User-Agent = Mozilla/5.0 (Macintosh; Intel Mac OS X 10_8_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/43.0.2357.132 Safari/537.36
{
    "name": "pihla",
    "username": "pihla",
    "password": "salainen",
    "address": "mannerheimintie"
}
</pre>

Pidä koko ajan myös silmällä mitä konsolissa tapahtuu. **HUOM** jos/kun teet muutoksia koodiin, palvelu täytyy uudelleenkäynnistää, jotta muutokset saadaan voimaan.

### osa 2: client

Kloonaa repositoriossa [https://github.com/mluukkai/ApiClient](https://github.com/mluukkai/ApiClient) oleva Person-sovellusta käyttävä komentoriviohjelma itsellesi. Ohjelmassa on tällä hetkellä toiminnallisuus valmiina sisäänkirjautumiseen ja kaikkien käyttäjien listaamiseen. **Toteuta ohjelmaan uuden käyttäjän rekisteröinti.**

Ohjelma kommunikoi Person-palvelun kanssa käyttäen [Apache HTTPClientin](https://hc.apache.org/httpcomponents-client-ga/) uutta hienoa [fluent-apia](https://hc.apache.org/httpcomponents-client-ga/tutorial/html/fluent.html) 

Huomaa, että projektin juuressa on jälleen ohjelman suoritusta helpottava skripti.

### osa 3: kirjaston eriytys

Molemmissa projekteissa, ApiClient ja PersonService on copypastettuna suuri määrä samoja luokkia. **Eriytä yhteiset luokat projektiiksi** nimeltään esim. _DomainLib_ jonka liität ApiClientin ja PersonServicen riippuvuudeksi.

### osa 4: Product-palvelu

Ohjelmistomme on osa verkkokauppaa (Amazon on kuuluisa ja varhainen esimerkki [mikroarkkitehtuurin soveltamisesta](http://queue.acm.org/detail.cfm?id=1142065)). Tee nyt palvelu, joka vastaa myytävien tuotteiden listauksesta, anna palvelulle nimi ProductService. Palvelu toimii seuraavasti

* tuotteet talletetaan MongoDB:hen. Käytetään samaa tietokantaa mitä PersonService käyttää (Todellisuudessa kaikilla mikropalveluilla on todennäköisesti oma kanta.)
* _GET /ping_ palauttaa tietoja palvelusta (copypaste PersonServicestä)
* _GET /products_ palauttaa kaikkien tuotteiden listan
* _POST /product_ tallettaa uuden tuoteen
  * luotava tuote lähetetään viestin bodynä seuraavassa json-muodossa
<pre>
{
    "name": "Kevytmaito",
    "producer": "Valio",
    "price": 3,
    "inStock": 240
}
</pre>
  * tuotteen luominen onnistuu vain jos pyynnön Authorization-headerissa on validi autentikaatiotokeni
* palvelu varmistaa autentikaatiotokeni validiuden kysymällä asiasta PersonServiceltä
* tarvitset siis PersonServiceen uuden routen, joka mahdollistaa tokenin validiuden tarkastuksen, se voi olla esim muotoa GET '/tokens/:token_value' ja antaa vastauksen muodossa 

<pre>
{
    "token": "tokenvaluehere",
    "valid": true
}
</pre>

Laajenna ApiClientiä siten, että voit käyttä sen avulla uutta palvelua. Muista testauksen yhteydessä postman ja debugtulosteiden tekeminen konsoliin 

### osa 5: cleaner code

Huomaat että erityisesti HTTP-pyyntöjä tekevässä koodissa on paljon toisteisuutta, ja sama toisteisuus on levinnyt useaan projektiin. Eriytä toisteisuus kirjastoon nimeltään esim. RestLib, jonka käyttö voi näyttää esim. seuraavalta:

<pre>
// create the object that encapsulates communication with api endpoints
Http http = new Http();

// the library object has methods to get the urls used in app
String personService = http.endpointForPersons();

// use the method get (or post) to make the request
ApiResponse response = http.get(http.endpointForPersons());
  
// the response object has easy accessors for status and the returned message body              
if (response.ok()) {
   for (Person person : response.body(new Person[0])) {
      System.out.println(person);
   }
} else {
   System.out.println(response.error());    
}
</pre>

Esimerkissä <code>Http</code> ja <code>ApiResponse</code> ovat siis omatekemiä kirjastoluokkia, jotka piilottavat alemman tason apien käytön.

Muuta clientiä ja Product-palvelua siten että ne käyttävät uutta kirjastoa.

## seuraavat 3 eivät enää ole vaadittuja kurssin "normaalilaskareiksi", jos tavoittelet haastavien tehtävien lisäopintopisteitä, niin tee myös seuraavat

### osa 6: konfiguraatiopalvelu

Palveluiden ja asiakkaan, tai kirjaston koodissa on kovakoodattuna urleja, palvelun oma porttinumero ja tietokantakonfiguraatioita. Toteuta erillinen palvelu, _ConfigurationService_, jota käyttäen kaikki muut ohjelman komponentit saavat kaikki konfiguraatiotietonsa. Konfuguraatiopalvelin palauttaa ohjelmiston konfiguraatiot jsonina esim. seuraavaan tapaan:

<pre>
{
  endpoint: {
    persons: "http://localhost:4567/persons",
    products: "http://localhost:4568/products",
    session: "http://localhost:4567/session",
    token: "http://localhost:4567/tokens"
  },
  mongoUrl: "mongodb://ohtu:ohtu@ds055842.mongolab.com:55842/kanta1",
  mongoDb: "kanta1",
  productsPort: 4568,
  personsPort: 4567
}
</pre>

Voit kovakoodata konfiguraatiot ConfigurationServiceen, tai lukea ne esim. tiedostosta, tai tietokannasta.

Edes konfugraatiopalvelimen osoitetta ei saa kovakoodata muihin komponentteihin, vaan ne saavat osoitteen _ympäristömuuttujan_ ([environment variable](https://en.wikipedia.org/wiki/Environment_variable)) kautta.


### osa 7: Tokenin itsenäinen validointi 

Nyt jokainen pyyntö ProductServiceen, joka edellyttää tokenin käyttöä pyynnön autentikointiin saa aikaan sen, että ProductServicen on varmistettava tokenin voimassaolo PersonServiceltä. Jos sovelluksessa olevien palveluiden määrä kasvaisi suureksi, olisi se vaara, että tokenien validointi aiheuttaisi suorituskyvyn pullonkaulan. 

Muuta autentikoinnin toteutusta siten, jokaisen palvelun on itse mahdollista varmistaa onko autentikaatiotokeni voimassa. Tämä onnistuu esim. liittämällä tokeniin tieto sen voimassaoloajasta. Kun näin tehdään, tokenia ei kuitenkaan voi lähettää sellaisenaan, muutenhan asiakasohjelma voisi väärentää voimassaoloajan. Token, tai ainakin sen voimassaoloaika on siis salattava siten, että ainoastaan palvelimet voivat purkaa salauksen.

Voit toteuttaa tokenin salaamisen esim. [Jasypt](http://www.jasypt.org/)-kirjaston, metodin <code>StandardPBEStringEncryptor</code> avulla. Älä kovakoodaa _salausavainta_ palveluiden koodiin vaan välitä se esim. ympäristömuuttujan avulla.

### osa 8: testaus

Sovellukselle olisi kannattanut ehkä jo tehdä jonkinlaiset testit. Testejä voitaisiin tehdä monelle tasolle: yksikkötestejä luokille ja metodeille, HTTP API:n kautta suoritettavia testejä yksittäiselle palvelulle tai koko sovelluksen tasolla tapahtuvaa, asiakasohjelman toimintaa simuloivia, kaikkia palveluita käyttäviä testejä.

Yksikkötestejä kannattaa mirkopalveluihin tehdä ehkä vain siinä tapauksessa, jos palvelu sisältää monimutkaista toimintalogiikkaa. Palvelumme ovat triviaaleja, joten yksikkötestaus ei kannata. Yhden palvelun tasolla tapahtuva, API:n kautta suoritettava testaus on usein järkevää, jätämme kuitenkin senkin testaustason tällä kertaa välistä ja keskitymme koko sovelluksen testaamiseen.

Tee testejä varten oma projekti, esim. _ApiIntegrationTest_, ja toteuta sinne testit, joissa kommunikoit palvelujen kanssa samalla tavalla kuin kommunikointi ApiClientin ja palveluiden välillä tapahtuu. Emme tee nyt täydellisiä testejä, riittää että testaat esim. seuraavaat:
* kirjautuminen ei onnistu jos käyttäjää ei ole olemassa
* käyttäjän luominen onnistuu jos pyyntö on parametriensa puolesta validi
* käyttäjän kirjautuminen onnistuu jos salasana oiken
* kaikkien käyttäjien listaa ei näe ilman validin autentikaatiotokenin liittämistä pyynnön Authorization-headeriin
* kaikkien käyttäjien listaa näytetään jos pyynnön Authorization-headerissa on validin token

Testatessa emme halua käyttää "tuotantokäytössä" olevaa tietokantaa. Muuta ConfigurationServiceä siten, että se tarjoaa sekä tuotanto- että testausympäristön konfiguraatiot. Tarkoitus on ajaa testit siten, että kaikki palvelut on käynnistetty testausmoodiin (eli niille on annettu konfiguraatioapin testikonfiguraatiot tarjoava url). 

Käytetään testausta varten tietokantaa, jonka mongodb-url on <code>mongodb://ohtu:ohtu@ds035664.mongolab.com:35664/tests</code>.  Testien käyttämä tietokanta pitäisi pystyä tyhjentämään testiajojen välissä. Voit hoitaa tyhjentämisen seuraavalla koodilla:

```java
String mongoUrl = "mongodb://ohtu:ohtu@ds035664.mongolab.com:35664/tests";
MongoClientURI connectionString = new MongoClientURI(mongoUrl);
MongoClient mongoClient = new MongoClient(connectionString);

MongoDatabase database = mongoClient.getDatabase("tests");    
        
for (String collectionName : database.listCollectionNames()) {          
    if ( collectionName.equals("system.indexes")) continue;
        
    MongoCollection collection = database.getCollection(collectionName);
    collection.drop();
}
```

Koodi edellyttää että projektilla on riippuvuutena [MongoDB Java-driver](http://docs.mongodb.org/ecosystem/drivers/java/).
