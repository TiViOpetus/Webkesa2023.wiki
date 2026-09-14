# Ohjelmistoeditori vs. sovelluskehitin
Nykyaikaisen dynaamista dataa hyödyntävän ja responsiivisen sivuston voi tehdä minimimäärällä ohjlemakoodia käyttämällä editoria ja sopivia kirjastoja, kuten **node.js**- tai **Django**-kirjastoa. Sivuston ulkoasun hienosäätäminen saattaa viedä kuitenkin runsaasti aikaa, jos html- ja css-tiedostoja kirjoitetaan käsin. Markkinoilla on runsaasti sovelluksia, joilla voidaan rakentaa sivustoja valmiiden tai puolivalmiiden mallineiden (template) perusteella. Esim. **WordPress** mahdollistaa monien eri tyyppisten sivustojen luomisen ilman ohjelmointikokemusta. Mallien muokkaaminen taas vaatii usein ohjelmointiosaamista ja perehtymistä sovelluskehittimen käyttämään teknologiaan. Eräs vaihtoehto on Github Student Pack -työkaluihin kuuluva **Bootstrap Studio**. Se tarjoaa lähes **WYSIWYG**-ympäristön (What You See Is What You Get) www-sivujen luomiseen ja muokaamiseen. Työkalu tarjoaa valmiita muokattavia komponentteja sivujen sisällön rakentamiseen. Omaa ohjelmakoodia voi halutessaan myös muuntaa komponenteiksi, jolloin sivustoa varten luodut elementit ja niiden html-, css- ja javascript-koodi on käytettävissä myös myöhemmin luotavilla sivustoilla.

# Bootstrap Studio
Työkalun voi ladata Githubin kautta tai suoraan valmistajan sivujen kautta. Lataamiseen tarvitaan koulun myöntämä sähköpostiosoite. Asennuksen jälkeen voidaan aloittaa sivuston luominen. Yksinkertaisissa pienyrityksen sivustoissa voi usein hyödyntää valmiita mallipohjia ja muokata niitä vastaamaan yrityksen graafista ilmettä. Sivuston voi myös luoda tyhjästä, jolloin Bootstrap-koodin määrä jää varsin vähäiseksi.

## Käyttöliittymä
Sovelluksen käyttöliittymä koostuu ikkunasta, joka on jaettu useisiin ruutuihin, joiden kokoa voi muuttaa kulloisenkin tarpeen mukaan:

<img alt="BSS1" src="https://github.com/user-attachments/assets/fdec8a14-22fd-4dd6-859b-25894bc7b053" />

_Työstettävä sivu  näkyy työtilassa (1). Komponentit valitaan komponenttiluettelosta (2). Sivun rakenne näkyy yleiskuvaruudusta (3). Komponenttien ulkonäköä ja ominaisuuksia säädetää ikkunan oikeasta yläreunasta (4). Ulkoiset resurssit, kuten kuvat tai fontit otetaan käyttöön Design-ruudun kautta (5). Koodimuokkauksia voidaan tehdä html-editorissa (6) ja css-editorissa (7). Komponenttien toimintoja ja näyttökokoja voi muuttaa yläpalkista käsin. Sen kautta myös vaihdetaan ja lisätään muokattavia sivuja (8)._

## Projektin aloittaminen tyhjästä
Omintakeisen sivun luominen aloitetaan usein ilman mallipohjaa, koska silloin suunnittelijalle jää vapaat kädet sovelluksen ulkonäön muokkaamiseen asiakkaan toivomusten ja graafisen ohjeistuksen mukaiseksi.

<img alt="BSS2" src="https://github.com/user-attachments/assets/83d90f2a-64e7-49e3-ae04-03912be0f457" />

_Annetaan projektille sopiva nimi (1), valitaan mitä Bootstrap-versiota käytetään (2). Tämä valinta vaikuttaa siihen, mitä valmiita komponentteja on käytettävissä. Valitaan tyhjä malli (3) ja luodaan projketi (4)._

### Asiakkaan kuvat ja fontit
Jos asiakkaalla on valmis graafinen ohjeistus ja sivuston yleisilmeeseen kuuluvat kuvatiedostot, ne kannattaa ladata heti projektia aloitettaessa. Lataaminen tehdään hiiren 2-painikkeen avulla `Design`-ruudussa.

<img alt="BSS3" src="https://github.com/user-attachments/assets/436e6163-cb45-435a-8175-65dc38052b67" />

_Rasekon leipätekstifontin käyttöönotto fonttihakua hyödyntämällä_

Ladatut fontteja ja kuvia voi esikatsella pitämällä hiirtä `Design`-ruudussa olevan kohteen päällä.

<img alt="BSS4" src="https://github.com/user-attachments/assets/415a5510-1bc7-4533-9285-aec1cc36a668" />

_Asiakkaan logon esikatselu_

> 💡  Joskus asiakkaalla ei ole omaa kuvamateriaalia, jolloin voi hyödyntää kuvapankkien vapaasti käytettäviä aineistoja. Valitsemalla komponenteista `Image` - `Image` ja vetämällä sen työtilaan näkyviin tulee dialogi-ikkuna, josta pääsee hakemaan kuvapankkikuvia. Jos käytössäsi on tekoälyohjelmistojen API-avaimia, `Assistant`-ruudusta löytyy myös mahdollisuus kuvien luontiin tekoälyn avulla.

## Responsiivisen sivuston luominen
Nykyisin valtaosa ihmisistä käyttää internetsivustoja älypuhelimesta käsin, ja siksi vallitseva suunnittelufilosofia on **Mobile First**. Seuraavassa esimerkissä luodaan responsiivinen sivusto käyttämällä ruudukkoa ja määrittelemällä kuvamateriaalille tätä tukevat kokosäännöt.

<img alt="image" src="https://github.com/user-attachments/assets/93d43534-d76f-4b55-bc4b-556282242bf4" />

_Asiakkaan toivomus aloitussivuksi älypuhelimen näytöltä katsottuna_



<img alt="image" src="https://github.com/user-attachments/assets/37690c68-580b-4053-bd2a-4ee0dc31d103" />

_Sama sivu keskikokoiselta kannettavan tietokoneen näytöltä nähtynä_

Sivustoa lähdetään rakentamaan luomalla kontti (container-elementti) sivun `body`-osan sisälle. Se mahdollistaa erilaisten responsiivisuusasetusten tekemisen. Kontin sisälle luodaan rivejä ja sarakkeita. Navigointia varten on kontin sisälle on luotu rivi ja siihen yksi sarake, johon valikkokomponentti on sijoitettu. Valikkokomponentti on itsessään responsiivinen: se näkyy hampurilaisvalikkona pienissä näytöissä ja valikkopalkkina suurempia näyttöjä käytettäessä. Valikon alapuolelle on lisätty toinen rivi, jossa on kaksi saraketta. Pienissä näytöissä käytetään kuitenkin vain yhtä saraketta ja toinen sarake sijoietaan alapuolelle, mikäli näyttö on tablettikokoa pienempi.

<img alt="image" src="https://github.com/user-attachments/assets/30157302-9c0d-4f28-b2af-a638e32e2157" />

_Rakenne, jossa sivu koostuu valikosta ja kahdesta sarakkeesta. Toisen rivin ensimmäisessä sarakkeessa on kuva ja toisessa otsikko sekä leipätekstiä. Testaamiseen sopivaa täytetekstiä voi lisätä kirjoittamalla ikkunan ylälaiden etsintäruutuun komennon `lorem 100`, joka tuottaa sata sanaa täytetetkstiä._

Toisella rivillä on kuva ja tekstiä. Niiden sijoittelu riippuu näytön koosta. Vierekkäin näkyvien sarakkeiden määrää voidaan säätää siirtymällä rivin `Options`-asetuksiin. Seuraavassa kuvassa oletukseksi on määritelty 1 saraketta vierekkäin. Myös pienissä näytöissä `SM` määräksi on asetettu 1. Muissa näytöissä sarakkeita on 2. Työtilassa näkyvä koko on ilmoitettu sinisellä pallolla.

<img alt="image" src="https://github.com/user-attachments/assets/c1c422d8-339e-47cb-abe9-6ba0c9c23191" />

_Rinnakkain näkyvien Sarakkeiden määrät eri kokoisilla näytöillä_

> ⚠️ Valmiissa komponenteissa saattaa olla marginaali- ja täyteasetuksia, joita joudutaan muokkaamaan, jotta komponentit näkyisivät halutun levysinä kontin sisällä. Ne löytyvät `Appearance`-asetuksista kohdasta `Layout`. 

### Kuvien responsiivisuus
Kuvien kokoa voidaan säätää ja tarvittaessa käyttää eri kuvia eri näyttökokojen kanssa. Kuvan käyttäytymistä hallitaan `Options`-asetuksista valitsemalla `Image Options`. Ruudukkoa käytettäessä tärkeimmät asetukset ovat `Responsive` ja `Automatic Dimension`. Jos on tapeen määritellä erilaisia asetuksia näyttökoon mukaan, voi käyttää eri `Options`-asetusten alta löytyviä näyttökokoja ja määritellä niihin perustuvia sääntöjä.

<img alt="image" src="https://github.com/user-attachments/assets/9ee11265-4a11-4747-8703-dc3b28496bcb" />

_Kuvaan liittyviä asetuksia_
