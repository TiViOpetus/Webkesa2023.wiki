# Web-ohjelmointi

Internet-sivustot ja yhä useammat suoraan laitteesta käytettävät sovellukset hyödyntävät **html**-kieltä, **css**-tyylejä sekä **javascript**-ohjelmointikieltä. Ne tarjoavat yhtenäisen ja helpon tavan rakentaa käyttöliittymiä. Luomalla selaimen kautta käytettäviä sovelluksia yksinkertaistetaan niiden asentamista ja päivittämistä. Toisin kuin perinteisissä työpöytäsovelluksissa työasemaan tai muuhun päätelaitteeseen ei tarvitse asentaa erillistä sovellusta, selaimen perustoiminnot huolehtivat käyttöliittymän muodostamisesta ja tiedonsiirrosta asiakkaan ja palvelimen välillä. Sovellus luodaan palvelimelle ja päivityksiä tarvitsee tehdä vain palvelimella sijaitsevaan ohjelmakoodiin. Näin sovelluksen käyttäjällä on aina tuore versio sovelluksesta käytössään.

## Protokollat
Seuraavassa taulukosta löytyvät keskeiset web-sovelluksen protokollat ja standardit:

| Protokolla | Käyttötarkoitus |
| --- | --- |
HTML (HyperText Markup Language) | Tekstin, hyperlinkkien, kuvien ja muiden media elementtien sijoittelu sivulle
CSS (Cascaded Style Sheets) | Menetelmä tekstin ja muiden mediaelementtien ulkoasun muokkaamiseen 
javascript | Ohjelmointikieli ohjelmakoodin suorittamiseen selaimessa, voidaan käyttää myös Node.js-pohjaisissa palvelimissa
HTTP (HyperText Trasfer Protocol) | Tiedonsiirto selaimen ja palvelinsovelluksen välillä, liikennettä ei salata
HTTPS (HyperText Trasfer Protocol Secure) | Tiedonsiirto selaimen ja palvelinsovelluksen välillä, liikenne salataan ja palvelin tunnistetaan sähköisellä henkilöllisyystodistuksella (certificate)
TCP (Transmission Control Protocol) | Huolehtii yhteydellisestä tiedonsiirrosta ja vastaanotetun datan kuittaamisesta asiakaslaitteen ja palvelinlaitteen välillä
IP (Internet Protocol) | Huolehtii laitteiden loogisten osoitteiden määrittelystä ja reitityksestä internettiin kytkettyjen verkkojen välillä

## Keskeisiä termejä
Seuraavassa taulukokkoon on kerätty keskeisiä web-teknologioihin liittyviä termejä:

| Termi | Selitys |
|---|---|
API (Application Interface) | Sovellusrajapinta on  määritys siitä, missä muodossa palvelin- ja asiakassovellus keskustelevat keskenään.
Microservice | Mikropalvelu: sovellus rakennetaan lukuisten pienten palvelinkomponenttien avulla.
CI/CD (Continuous Integration and Delivery) | Ketterään sovelluskehitykseen liittyvä ajatusmalli jatkuvasta uusien mikropalveluiden tuottamisesta ja integroinnista sovellukseen.
Request | Pyyntö on asiakassovelluksen palvelimelle lähettämä viesti, jonka avulla haetaan web-sivu tai mikropalvelun tuottamaa dataa tai lähetetään dataa mikropalvelulle.
Response | Palvelimen vastaus asiakkaalle, sivu, data tai virheilmoitus.
MVC (Model, View, Controller) | Arkkitehtuuri, jossa sovelluksen koodi jaetaan siten, että malli (model) määrittelee tietovarastoon liittyvän osan, näkymä (view) käyttöliittymän ja kontrolleri (controller) tiedonsiirron asiakkaan ja palvelimen välillä.
Cookie | Eväste on asiakaskoneeseen tallennettava tiedosto, johon tallennetaan sovelluksen tai käyttäjän asetuksia.
Static web page | Staattinen sivu, jonka sisältö on kirjoitettu suoraan html-koodiin.
Dynamic web page | Dynaaminen sivu, sisältö päivittyy esim. tietokantaan tallennettujen tietojen perusteella. 
Responsive web page | Responsiivinen sivu, jonka ulkonäkö muuttuu käyttäjän laitteen mukaan.
Front end | Edustasovellus: Web-sivuston navigoinnin ja ulkonäön määritykset, koostuu HTML-, CSS- ja javascript-tiedostoista.
Back end | Taustasovellus: Tuottaa sivuston dynaamisen sisällön, esim. tietokanta ja ohjelmakoodia, joka mahdollistaa tiedon siirron edustasovellukseen.
Intermediate code | Ohjelmointikieli tai kirjasto, jonka avulla muutetaan taustasovelluksen tiedot edustasovelluksen käyttöön. Django ja Node.js ovat yleisimmät Rasekon opinnoissa käytettävät kirjastot.
Proxy | Välityspalvelin, joka varastoi ja haluttaessa suodattaa web-sivuja latausaikojen parantamiseksi.
Reverse Proxy | Välityspalvelin, joka ohjaa liikennettä toisille web-palvelimille. Tarkoituksena peittää palvelun todellinen rakenne ja mahdollistaa kuormituksen tasaus jakamalla liikenne useammalle identtiselle palvelimelle.
url (Uniform Resource Locator) | protokolla ja osoite, johon halutaan muodostaa yhteys, esim `https://meripelastus.fi/yhteys/toimisto-ja-laskutusosoite/` internet-liikenteessä käytetty **uri**-tyyppi
uri (Uniform Resource Identifier) | nimiavaruus (skeema) ja siihen liittyvä osoite ja mahdolliset parametrit, esim. `https://jakke.jayna@www.raseko.fi:8080/forum/questions/?tag=ohjelmointi&order=newest#top` yleinen määritys eri palveluissa käytettävistä osoitteista. Mukana voi olla käyttäjätunnuksia (jakke.jayna), koneiden nimiä (www.raseko.fi), TCP- tai UDP-porttinumeroita (8080), polkuja (forum/questions/ sekä kyselyiden ohjaustietoja (tag=ohjelmointi&order=newest) ja mahdollisesti ns. fragmentti (top), joka esimerkin koodissa olisi antanut esim. 10 riviä vastauksia.

## Tyypillinen dynaaminen web-palvelu

Useimmat nykyaikaiset web-palvelut on rakennettu siten, että tietovarastona toimii jokin tietokanta. Sivupyyntöjen vastaanottajana toimii jokin web-palvelinsovellus ja se tarjoaa HTML 5 ja CSS 3 standardien mukaisia web-sivuja, jotka näkyvät lähes samalla tavalla kaikissa moderneissa selaimissa.

![Websystem drawio](https://github.com/TiViOpetus/Webkesa2023/assets/24242044/2c950031-48c8-46e4-a521-d122c0071c3c)

Kuvassa näkyy yleisimpien sovellusten logoja. Selaimista yleisimmät ovat **Google Chrome**, **Microsoft Edge**, **Mozilla Firefox** ja **Safari**. Yleisimmät web-palvelimet ovat **Apache2**, **NGINX** (Engine X), **Internet Information Server** ja erilaiset **Node.js** kirjastoon perustuvat erikseen ohjelmoidut palvelinsovellukset. Web-sovellusten tietokantoina käytetään usein **PostgreSQL**, **Maria DB**, **Mongo DB** ja **MySQL** palvelimia. 

## Web-palvelun tekninen toteutus

Web-palveluita toteutetaan monilla eri tavoilla. Virtualisointi ja reverse proxy -ratkaisut ovat osa modernia www-arkkitehtuuria. Seuraavassa kuvassa eräs toteutus, jossa yhden palvelimen kautta käytetään useamman muun palvelimen tarjoamia sovelluksia. Käyttäjän näkökulmasta hän asioi ainoastaan yhden web-palvelimen kanssa.

![Nginx4](https://github.com/TiViOpetus/Webkesa2023/assets/24242044/81c0fcb1-c2e1-4a54-bed6-71b234492c52)

Kuvassa on järjestelmätuen harjoituksena rakentama esimerkkiratkaisu. Siinä on palomuuri, jonka säännöt sallivat asiakkaiden suoran liikenteen ainoastaan palvelimeen **www.sysmaintenance.intra**. Se muodostaa yhteyden palvelimiin **www1**, **www2** ja **www3** ja välittää tiedot edelleen asiakkaalle **NGINX**-välityspalvelimen avulla. www1-palvelimella on **Apache2**-palvelin, jossa on staattisia sivuja. www2-palvelimella on sekä staattisia sivuja että **Docker**-pohjainen dynaaminen sivusto. www3-palvelimella on **Java**-pohjainen **TomCat**-web-palvelin ja siihen integroitu **Geoserver** paikkatietojen julkaisupalvelin.

## HTTP-pyynnöt
Web-palvelut toimivat siten, että selain tai tai sovellus lähettää HTTP-pyynnön (request) palvelimelle. Seuraavassa taulukossa on lyhyesti kuvattu pyynnöt, jotka vastaavat tietovarastojen yhteydessä käytettyä CRUD-terminologiaa (Create, Read, Update, Delete seuraavasti:

| Pyyntö | Käyttötarkoitus |
|---|---|
GET | Pyyntö sivun tai datan lataamiseksi -> Read
POST | Pyyntö datan tallentamiseksi -> Create
PUT | Pyyntö datan päivittämiseksi, koko tietue, esim. lomakkeen kaikki kentät -> Update
PATCH | Pyyntö datan päivittämiseksi, yksittäinen tieto, esim. lomakkeen kenttä -> Update
DELETE | Pyyntö datan poistamiseksi -> Delete

[Tarkempaa tietoa MDN-dokumentaatiosta](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)

## HTTP-vastaukset
Pyyntöön annetaan vastauksena sivu tai mikropalvelun tuottamaa dataa. Jos pyyntö on virheellinen tai sitä ei voida jostakin syystä täyttää, annetaan virheilmoitus. Seuraavassa taulukossa on yhteenveto yleisimmistä paluukoodeista ja niiden tarkoituksista.

| Alue | Käyttötarkoitus |
|---|---|
100 - 199 | Informatiiviset viestit, kuten 101 "Switching Protocols",
200 - 299 | Pyyntö onnistunut, kuten 200 "OK"
300 - 399 | Uudelleenohjaus toiseen URI-osoitteeseen, kuten 301 "Moved Permanently"
400 - 499 | Asiakasohjelmiston virhe: pyyntö virheellinen, kuten 404 "Not Found"
500 - 599 | Palvelinohjelmiston virhe: toimintoa ei ole tuettu palvelimessa, kuten 501 "Not Implemented"

[Tarkempaa tietoa MDN-dokumentaatiosta](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

Postman-sovelluksen avulla voi testata erialisia API-rajapintoja ja mikropalveluita tai tutkia palvelimen lähettämiä vastauksia. Myös Visual Studio Code -editoriin voi ladata tarkoitukseen sopivia laajennuksia. Myös komentopohjaisia työkaluja on saatavilla. Niistä käytetyin lienee Linuxin varusohjelmiin kuuluva Curl.

![image](https://github.com/TiViOpetus/Webkesa2023/assets/24242044/8453d576-fb64-4209-aca7-0fc121ec30e5)


![image](https://github.com/TiViOpetus/Webkesa2023/assets/24242044/79dea141-66ee-458b-8aab-922fbbb1176a)

