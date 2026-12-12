# Muutosloki

Sivuston versio näkyy puhelimen valikossa ja Evästeet-sivulla. Versio on määritelty tiedostossa `js/menu.js` (`SITE_VERSION`) ja tiedoston `tools/rakenna.py` vakiossa `VERSIO`.

Numerointi: **pää.osa.korjaus**. Kokonaan uusi ulkoasu tai rakenne nostaa pääversiota, uusi sivu tai osio osaversiota ja pieni korjaus korjausversiota.

## 2.11.7

- Fonttien päällekkäiset ääriviivat yhdistetty (`tools/fontit.py`, skia-pathops): vanha Safari piirsi ne reikinä, esim. pisteenä e-kirjaimen sisällä.
- Logo pelkkänä PNG:nä: Edge 18 ei näyttänyt WebP-logoa.

## 2.11.6

- Vanhojen selainten tuki (BrowserStack-tarkistus): logo myös PNG:nä (Safari < 14 ei näytä WebP:tä), karttakuviot PNG:nä ja `inset`/`min()`-varamääritykset, `clamp()`-koille varakoot ja vanhoille selaimille kiinteät otsikkokoot leveillä näytöillä. Uusissa selaimissa ulkoasu ei muutu.

## 2.11.5

- Ruotsiksi Virpin titteli GIS-specialist (alan käytäntö, esim. Gispo).

## 2.11.4

- Ruotsin sanasto kuntien omista teksteistä (Pedersöre, Kronoby, Pargas, Lovisa): frågeformulär till fastighetsägarna (ei enkäter), fältinventering (ei terrängkontroller); kiinteistöveroselvityksen kuvaukseen myös kuntien käyttämät nimet fastighetskartläggning ja fastighetsskatteprojekt.

## 2.11.3

- Ruotsinkieliset evästetekstit kuntien (Cookiebot) tapaan: cookies eikä kakor, kytkin Statistikcookies, Cookie-inställningar, osoite /sv/cookies/.

## 2.11.2

- Ruotsinkielinen sanasto kaksikielisten kuntien (Kemiönsaari, Parainen) mukaiseksi: paikkatieto on geografisk information tai GIS (ei geodata), palvelusivu GIS-tjänster (osoite /sv/gis-tjanster/), valikossa Kartor och GIS, materiaali kart- och GIS-material.

## 2.11.1

- Luottamus ja tietoturva -sivu yhtenäistetty ERPin tarjoustyökalun henkilötietoliitteen kanssa: JYSE/JIT Henkilötiedot 2025 -ehdot ja käsittelytoimien kuvaus tarjouksen liitteenä, aineistot kunnan Teamsissa tai sovitussa projektialustassa (ei sähköpostilla), henkilötunnukset vain rekisteripoiminnoissa eikä tulosaineistoissa, käsittelijänä vain omat työntekijät ja alihankkijana tarvittaessa sähköisen kyselyn palveluntarjoaja.
- Tekoäly: työkalut tehdään testiaineistolla, kunnan aineisto ei päädy ulkoisiin tekoälypalveluihin, ja käytössä on suljettu paikallinen tekoälyympäristö.

## 2.11.0

- Luottamus ja tietoturva -sivu (trust center) ja tietosuojaseloste suomeksi ja englanniksi: kuntien aineistojen käsittely, tietoturvakäytännöt, palvelut ja alihankkijat, paikkatiedon varautuminen, verkkosivusto, poikkeamien ilmoittaminen ja asiakirjat pyynnöstä. Piilossa, kunnes tiedot on vahvistettu (noindex, ei valikossa eikä sitemapissa).
- Generaattori: `"piilossa"`-sivut ja sivut, joilla ei ole kaikkia kieliversioita.
- Tekstitaulukot muuttuvat korteiksi jo tabletilla, ja taulukon viimeisen sarakkeen sanat eivät katkea.
- Uudet ikonit (lucide-static 1.66.0): key-round, trash-2, user-check, file-lock, bot-off.

## 2.10.0

- Ruotsinkielinen versio osoitteessa /sv/ (kaikki sivut, lomake, evästeilmoitus ja Analyskakor-kytkin). Piilossa, kunnes käännös on tarkistettu: noindex, ei sitemapissa eikä suomen- ja englanninkielisten sivujen kielivalinnassa. Julkaisuohje README:ssä.
- Kun kielivalinnassa on kolme kieltä, yrityksen nimi piilotetaan yläpalkista alle 420 px leveällä näytöllä, jotta palkki pysyy yhdellä rivillä.

## 2.9.13

- Sisältöturvakäytäntö (Content-Security-Policy) kaikille sivuille: selain lataa vain sivuston omat tiedostot sekä Google Analyticsin ja Microsoft Clarityn. Testattu oikealla sivustolla evästeet hyväksyttynä: ei estettyjä latauksia, ja vieraat osoitteet estyvät.
- Tietoturva: `.github/dependabot.yml` (npm ja pip viikoittain), `SECURITY.md`, `tools/requirements.txt` ja README:n Tietoturva-kohta.
- Tarkistus: `npm audit` ja `pip-audit` eivät löytäneet haavoittuvuuksia; CISA:n KEV-luettelossa (25.11.2026) ei ole sivuston kirjastoja.

## 2.9.12

- Fontit kiinteinä painoina (Inter 400–700, Manrope 600–800) muuttuvien fonttien sijaan: vanhojen iPhonejen Safari näyttää muuttuvat fontit puutteellisesti. Tiedostot tehdään skriptillä `tools/fontit.py`.

## 2.9.11

- Evästeet-sivun "Lain mukaan" -kohdan tilalle lain nimi linkkinä Finlexiin: sähköisen viestinnän palveluista annettu laki (917/2014) 205 § (englanniksi lain käännös).

## 2.9.10

- Evästeilmoitus pysyy näkyvissä, kunnes kävijä valitsee, myös kun ilmoituksen linkistä siirrytään Evästeet-sivulle. Sivun alalaitaan varataan ilmoituksen korkuinen tila, jotta kaiken tekstin voi vierittää esiin.
- Tietosuojaosion teksti päivitetty kytkimen mukaiseksi.

## 2.9.9

- Evästeet-sivun Analytiikkaevästeet-kytkin otsikon "Sivuston evästeet" alle (puhelimella heti otsikon alla ennen tekstiä).

## 2.9.8

- Evästeasetukset-nappi vaihdettu Analytiikkaevästeet-kytkimeksi (Evästeet-sivu ja puhelimen valikko): päällä = seuranta hyväksytty, pois = hylätty tai ei valittu. Kytkin muuttaa valinnan suoraan.

## 2.9.7

- Evästeet-sivun valintalaatikko poistettu: tila näkyy Evästeasetukset-napissa (väri ja teksti), josta ilmoitus aukeaa. Kelluva ilmoitus ei edelleenkään aukea Evästeet-sivulla itsestään.

## 2.9.6

- Referenssit- ja Evästeet-sivujen otsikkopaneeleissa karttakuvio vasemmassa reunassa (Referenssit terrakotta, Evästeet vihreä) ja teksti oikealle tasattuna tietokoneella; Evästeet-sivun alareunan kuvio vaihdettu samaan tyyliin.

## 2.9.5

- Referenssit-sivun otsikkopaneeliin karttakuvio terrakotan sävyssä (`img/kartta-terra.webp`) ja Evästeet-sivun otsikkopaneeliin vihreä karttakuvio, molemmissa peilattuna vasempaan reunaan ja teksti oikealla (`.panel--kartta-vasen`).

## 2.9.4

- Evästeasetukset-napin väri kertoo tilan: vihreä = hyväksytty, terrakotta = hylätty, hiekka = ei valintaa (lisäksi pallo ja teksti).

## 2.9.3

- Evästeasetukset-nappi (Evästeet-sivun alalaita ja puhelimen valikko) näyttää oikealta napilta ja kertoo nykyisen valinnan: hyväksytty, hylätty tai ei valintaa. Evästeet-sivulla nappi vie sivun omaan valintalaatikkoon.

## 2.9.2

- Evästeet-sivulla oma valintalaatikko (nykyinen valinta ja Hyväksy/Hylkää): kelluva evästeilmoitus ei enää aukea sivulle ja peitä tekstiä, kun ilmoituksen linkistä tullaan Evästeet-sivulle.

## 2.9.1

- Evästeet-sivulle tietosuojaosio (Microsoft Clarityn ohjeen mukainen kuvaus: mitä kerätään, mihin, käsittelijät, EU:n ulkopuolinen käsittely, Microsoftin ja Googlen tietosuojalinkit, suostumuksen peruminen, rekisterinpitäjä).
- Evästeilmoituksen linkki "Evästeet ja tietosuoja".
- Evästetaulukko puhelimella korteiksi (nimet eivät enää pilkkoudu), taulukkoroolit säilyvät ruudunlukijalle.

## 2.9.0

- Microsoft Clarity (lämpökartat ja istuntotallenteet, `zho2cm3xyq`): latautuu vasta evästeiden hyväksynnän jälkeen, `consentv2`-signaali, hylkäys poistaa myös Clarityn evästeet (`_clck`, `_clsk`).
- Evästeilmoituksen ja Evästeet-sivun tekstit mainitsevat Clarityn; evästetaulukkoon Clarityn evästeet ja ulkoasuvalinta (`vlindata-teema`).

## 2.8.4

- Virpin LinkedIn-profiili yhteystietoihin (etusivu ja Yhteystiedot-sivu, suomeksi ja englanniksi), hakukonetietoihin (`sameAs`) ja llms.txt:hen.

## 2.8.3

- Etusivun osiopalat kapeammilla näytöillä: tabletilla ja kapealla tietokoneella kaksi täyttä riviä (4 + 3), puhelimella viimeinen pala koko leveydelle. Värit vuorottelevat, eikä riville jää yksinäistä palaa.

## 2.8.2

- Kumppanikortti (Oskari Summanen, summanen.org) myös etusivun Miksi VLiNdATA? -paneelin nostoihin.

## 2.8.1

- Hakukonetiedoissa (JSON-LD) Oskari Summanen merkitty VLiNdATA Oy:n kumppaniksi (`affiliation`), kuvaus ja kuva kumppanikortin mukaan.
- llms.txt: kumppanirivi suomeksi ja englanniksi.

## 2.8.0

- Yritys-sivun VLiNdATA Oy -nostoihin neljäs kortti: kumppanina Oskari Summanen (kuva, lyhyt kuvaus ja linkki summanen.orgiin). Nostot neljässä sarakkeessa leveällä näytöllä ja kahdessa keskikokoisella.

## 2.7.2

- Oletuksena aina vaalea ulkoasu: tumma tulee käyttöön vain yläpalkin kuu-napista, ei enää laitteen asetuksesta. Selaimen pakotettu tummennus estetty taas (`color-scheme: only light`).
- Evästeet-sivun "Ulkoasu laitteen asetuksen mukaan" -nappi poistettu.

## 2.7.1

- Puhelimella ja tabletilla valikkonappi yläpalkin oikeaan reunaan (järjestys: logo, teemanappi, kielivalinta, valikko).

## 2.7.0

- Oma tumma ulkoasu Virpin väreillä: syvä metsänvihreä pohja, luonnonvalkoinen teksti, paneeleissa tummat sävyt vihreästä, hiekasta, savesta ja salviasta, terrakotta korostuksena. Yrittäjäpaneeli ja metsänvihreät pinnat kääntyvät vaaleiksi. Kontrastit 5,4–13,5:1.
- Sivu seuraa laitteen asetusta (vaalea/tumma), joten selaimet eivät enää tummenna sitä omalla tavallaan (korvaa 2.6.7:n `only light` -eston).
- Yläpalkissa kuu/aurinko-nappi kielivalinnan vieressä (tietokone ja puhelin). Valinta jää selaimen muistiin; Evästeet-sivun "Ulkoasu laitteen asetuksen mukaan" palauttaa automaattisen tilan.
- Puhelimen yläpalkki tiivistetty, jotta logo, nappi, valikko ja kielivalinta mahtuvat yhdelle riville (alle 380 px leveydellä yrityksen nimi piiloutuu logon vierestä).

## 2.6.7

- Selaimen pakotettu tumma tila estetty: `color-scheme: only light` (meta-tagi ja CSS). Sivu näkyy vaaleana myös, kun puhelin on tummassa tilassa.

## 2.6.6

- Etusivun vaakavierityksen kaistoissa, etenemisilmaisimessa ja aloituksen paneelilaatoissa samat lyhyet nimet kuin valikossa: Kiinteistövero ja Paikkatieto (Property tax, GIS).

## 2.6.5

- Valikossa lyhyemmät nimet: Kiinteistövero ja Paikkatieto (englanniksi Property tax ja GIS). Sivujen otsikot, murupolut ja hakukonetiedot pysyvät pitkinä (`SIVUT`-kohdan uusi `valikko`-kenttä).

## 2.6.4

- Korjattu selaimen varoitus "yhteys ei ole täysin turvallinen": yhteydenottolomakkeella oli mailto-osoite lähetyskohteena, jota selain pitää salaamattomana. Lomake avaa viestin edelleen sähköpostiohjelmassa JavaScriptillä; ilman JavaScriptiä näytetään sähköpostiosoite.

## 2.6.3

- Favicon ja sovelluskuvakkeet tehty oikeasta logosta: kehys, kartta ja VL-merkki ilman alaosan VLiNdATA-tekstiä, valkoisella pohjalla (`favicon.ico` 16/32/48, `apple-touch-icon.png`, `img/icons/`). Vanha tekstipohjainen `favicon.svg` poistettu.

## 2.6.2

- Kuntien logot tarkistettu läpinäkyvyyden osalta: Liedon logon valkoinen tausta muutettu läpinäkyväksi ja rajattu, Naantalin SVG siivottu (Inkscapen metatiedot pois, väri suoraan polussa). Muut logot olivat jo läpinäkyviä.

## 2.6.1

- Julkaisu Domainhotellin kotisivutilaan: `.htaccess` (https- ja www-ohjaus, 404-sivu, tiedostotyypit, pakkaus, välimuisti, tietoturvaotsakkeet, ylläpitotiedostojen esto) ja julkaisuskripti `tools/julkaise.ps1` (WinSCP).

## 2.6.0

- Etusivulle oma Varautuminen-paneeli (04, salvianvihreä) Paikkatietopalvelujen jälkeen: otsikko, kaksi kappaletta, kolme korttia ja painike Varautuminen-sivulle. Paneelivalitsimeen uusi laatta, numerot 04–08.
- Paikkatietopalvelut-paneelin neljäs kortti poistettu (korvattu omalla paneelilla).
- Vaakavierityksen kaistat kavennettu 58 px → 50 px, jotta kahdeksan paneelia mahtuu.

## 2.5.0

- Uusi palvelusivu "Paikkatiedon jatkuvuus" (`/paikkatiedon-jatkuvuus/`, englanniksi `/en/gis-continuity/`), valikossa nimellä Varautuminen / Preparedness Kiinteistöveroselvitysten ja Paikkatietopalvelujen rinnalla: ongelma, toiminta neljänä vaiheena, mitä kunta saa (käyttöönotto, ylläpito, tuki varautumiseen), taustaa ja tarjouspyyntö. Tuotenimeä tai opinnäytetyötä ei mainita.
- Etusivun Paikkatietopalvelut-paneeliin neljäs kortti, joka vie uudelle sivulle.
- Yläpalkki levennetty (enintään 1440 px sisältöä) ja valikon tiivis tila 1180–1600 px näytöille, jotta valikko mahtuu yhdelle riville.
- Hakukonetiedot (Service), sitemap.xml ja llms.txt päivitetty.

## 2.4.7

- Vaakavierityksen paneelit tiivistetty, jotta ne mahtuvat näkymään ilman sisäistä pystyvieritystä (tietokoneen näytöt noin 1440 × 900 ja suuremmat):
  - Referenssit kahdessa sarakkeessa: lainaus vasemmalla, teksti, logot ja painike oikealla.
  - Yhteystietojen lomake tiiviimmäksi (nimi ja organisaatio rinnakkain, matalampi viestikenttä).
  - Yleisesti pienemmät välit, ingressit ja korttien täytteet vaakatilassa.

## 2.4.6

- Evästeet-sivulta poistettu Etusivulle-painike.
- Yhteystiedoissa (etusivu ja Yhteystiedot-sivu) verkkosivu linkkinä muodossa vlindata.fi ja Y-tunnus linkkinä YTJ:n yritystietoihin.

## 2.4.5

- Evästeet-sivun toteutusriville pieni pyöreä kuva ja nimi: "Tekninen toteutus: Oskari Summanen, summanen.org".

## 2.4.4

- Evästeet-sivun alalaita samaan tyyliin kuin puhelimen valikko: Evästeasetukset, © ja versio, tekninen toteutus omilla riveillään. Erillinen "Muuta evästevalintaa" -painike korvattu Evästeasetukset-linkillä.

## 2.4.3

- Puhelimen valikossa "Tekninen toteutus: summanen.org" omalle rivilleen.

## 2.4.2

- "Toteutus: summanen.org" → "Tekninen toteutus: summanen.org" (englanniksi "Technical implementation") Evästeet-sivulla ja puhelimen valikossa.

## 2.4.1

- Yhteistyössä-kortti poistettu Yritys-sivulta (ja kuva `img/oskari-summanen.webp`). Toteutusmaininta Evästeet-sivulla, puhelimen valikossa ja hakukonetiedoissa säilyy.

## 2.4.0

- Yritys-sivulle "Yhteistyössä"-kortti: Oskari Summanen, summanen.org – kumppani, joka tekee rekisterivertailut ja analyysit sekä toteuttaa ja ylläpitää sivuston. Kuva `img/oskari-summanen.webp`.
- Toteuttajamaininta "Toteutus: summanen.org" Evästeet-sivun alalaitaan ja puhelimen valikon alariville.
- Hakukonetietoihin sivuston tekijä (`creator`): Oskari Summanen, summanen.org.

## 2.3.0

- Kiinteistöveroselvitykset-sivulle uusi osio "Raportit kunnan johdolle" (`#raportit`): kiinteistöveroanalyysi ja kiinteistöveroprojektin vaikuttavuusseuranta (kolme kertaa vuodessa), tekstit Virpiltä. Kummassakin "Kysy raportista" -painike Yhteystiedot-sivulle.
- Sama englanniksi ("Reports for municipal management") ja llms.txt-tiedostoon.

## 2.2.0

Virpin muutospyynnöt (marraskuu 2026).

- Alatunniste poistettu kaikilta sivuilta. Evästeet-linkki on yläpalkin valikossa; puhelimen valikossa myös Evästeasetukset, © ja versio. Tietokoneella versio näkyy Evästeet-sivulla. Valikko tiivistyy 1180–1440 px näytöillä, jotta se mahtuu yhdelle riville.
- Y-tunnus etusivun Yhteystiedot-paneeliin ja Yhteystiedot-sivulle.
- Etusivun yrittäjäpaneeli: "VLiNdATA Oy:n yrittäjä", tausta "kuntien paikkatiedosta, rekistereistä ja maankäytöstä".
- Kiinteistöveroselvitykset: listaan "Vuosittainen kiinteistöverokertymän raportointi"; "Miten yhteistyö etenee?" neljänä korttina otsikoineen ja selityksineen; lause koko rakennuskannan selvityksestä poistettu.
- Paikkatietopalvelut: viisi osiota yhdistetty kolmeksi korostetuksi laatikoksi (tuottaminen ja päivittäminen, analyysit ja käsittely, asiantuntija-apu ja toimintatapojen kehittäminen).
- Yritys: tekstimuutokset ja kaksi uutta kappaletta (viranhaltijoiden lempeä potkiminen, yhteistyöverkostot).
- Referenssit: uusi Auran kunnan tapauskuvaus, vaiheet aikajanana (2024, 2024–2026, 2025–2026) ja tavoiteosio; otsikko leipätekstin yläpuolelle; logojen johdanto uudistettu.
- Versionumero rakennusskriptissä yhdessä vakiossa (`VERSIO`), sivupohjissa merkintä `{{versio}}`.

## 2.1.1

- Virpin kuvat vaihdettu keskenään: metsäkuva aloitukseen ja yhteystietoihin, kalliokuva yrittäjäosioon ja Yritys-sivulle.
- Vaakavierityksessä ohitetut paneelit jäävät vasempaan reunaan samanlaisina kaistoina (numero ja nimi) kuin tulevat paneelit oikealla. Kaistaa napsauttamalla pääsee takaisin paneeliin.

## 2.1.0

Etusivun vaakavieritys Virpin toteutusohjeen mukaan.

- Tietokoneella (vähintään 1180 × 620 px) etusivun seitsemän väripaneelia ovat vierekkäin. Tavallinen vieritys hiiren rullalla, kosketuslevyllä tai näppäimillä avaa seuraavan paneelin koko näkymän kokoiseksi, ja edellinen kapenee sivuun. Taaksepäin vierittäminen toimii samoin.
- Tulevat paneelit näkyvät oikeassa reunassa kaistoina, joissa on numero ja nimi; kaistaa napsauttamalla pääsee suoraan paneeliin. Alareunassa näkyy, monesko paneeli on auki.
- Jos paneelin sisältö on näkymää korkeampi, vieritys näyttää ensin sisällön loppuun ennen seuraavaa paneelia, joten mitään ei ohiteta.
- Sivuttainen pyyhkäisy kosketuslevyllä vierittää samaan suuntaan.
- Näppäimistöllä fokus avaa paneelin, jossa fokusoitu kohta on. Ankkurilinkit (esim. Ota yhteyttä) vievät oikeaan paneeliin.
- Puhelimella, tabletilla, matalalla näytöllä ja kun kävijä on pyytänyt vähemmän liikettä, etusivu pysyy tavallisena pystyvierityksenä.
- HTML ei muutu, joten hakukoneet ja ruudunlukijat lukevat sisällön kuten ennenkin.

## 2.0.0

Uusi ulkoasu ja sisältö Virpin toteutusohjeen mukaan.

### Rakenne ja sisältö
- Omat sivut: Kiinteistöveroselvitykset, Paikkatietopalvelut, Yritys, Referenssit ja Yhteystiedot. Selkeät osoitteet (esim. `/kiinteistoveroselvitykset/`).
- Etusivu seitsemänä värillisenä paneelina: aloitus, kiinteistöveroselvitykset, paikkatietopalvelut, miksi VLiNdATA, referenssit, yrittäjä ja yhteystiedot. Aloituksessa paneelivalitsin, josta pääsee suoraan osioon.
- Tekstit sanatarkasti toteutusohjeesta, englanninkieliset käännökset kaikille sivuille.
- Kari Tuohin (Auran kunta) lainaus etusivulla ja referenssisivulla.
- Yhteydenottolomake (nimi, kunta tai organisaatio, sähköposti, viesti) avaa viestin kävijän sähköpostiohjelmassa. Tietoja ei tallenneta sivustolle.
- Hinnat poistettu, koska niitä ei ole uusissa teksteissä.
- Vanhat osoitteet `evasteet.html` ja `en/cookies.html` ohjautuvat uusiin.

### Ulkoasu
- Virpin valokuvasta poimittu väripaletti: salvianvihreä, vaalea vihreä, metsänvihreä, hiekka, luonnonvalkoinen ja terrakotta.
- Otsikot Manrope, leipäteksti Inter (omalta palvelimelta).
- Kaksi valokuvaa: kallio (aloitus, yhteystiedot) ja metsä (yrittäjä, yritys). Karttakuvio tehosteena.
- Uudet jakokuvat.

### Ylläpito
- Sivut kootaan skriptillä `tools/rakenna.py` tekstitiedostoista `tools/sivut/fi` ja `tools/sivut/en`. Yhteinen yläpalkki, alatunniste ja hakukonetiedot ovat yhdessä paikassa.
- sitemap.xml tehdään samalla skriptillä.

### Saavutettavuus ja hakukoneet
- Tarkistettu axe-työkalulla (WCAG 2.2 AA) kaikilla sivuilla tietokoneen ja puhelimen leveydellä: ei virheitä.
- Murupolku ja BreadcrumbList alasivuilla, Service-tieto palvelusivuilla.

## 1.0.0

Ensimmäinen versio ilman Mobirisea. Ulkoasu ja tekstit ovat samat kuin aiemmalla vlindata.fi-sivulla.

- Sivu rakennettu uudelleen puhtaaksi HTML-, CSS- ja JavaScript-koodiksi ilman Mobirisea ja Bootstrapia.
- Evästeilmoitus (Google Consent Mode v2): GA4 latautuu vasta hyväksynnän jälkeen.
- Hakukonetiedot, jakokuvat, favicon, manifesti, robots.txt, sitemap.xml, llms.txt ja 404-sivu.
- Englanninkielinen etusivu ja evästesivu.
- Saavutettavuuskorjaukset (otsikkotasot, kontrastit, näppäimistökäyttö).
