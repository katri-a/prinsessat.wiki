### Testitapaus ID  : 

  * Testitapauksen suunnittelija: Katri
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 23.3.2016

### Päivityshistoria

versio 1.0 23.3.2016 Testaus

### Testin kuvaus

Kameran tulee toimia myös huonolla internet yhteydellä. Kameraa voi kääntää 160 astetta ja sen pystyy tekemään PetCapsule sovelluksella ja vain kirjautuneena. Testataan kuinka ulkopuolinen voi kaapata kuvan.

### Testin tavoite

Tarkistetaan että kamera toimii, eikä kuva mene poikki huonollakaan yhteydellä. Kameraa pystyy kääntämään sovelluksen avulla. Kamera sammuu kun sen sulkee eikä ulkopuolinen voi kaapata kuvaa ja korjataan löydetyt heikkoudet.

### Linkit
   
  * Ominaisuus: [Kamera](https://github.com/katri-a/prinsessat/wiki/Ominaisuudet---kamera)

### Alkutilanne (Pre-state): 

Sovellus asennettu puhelimeen, tablettiin tms., luotu käyttäjätunnus ja kirjauduttu sisään. Häkki on yhdistetty verkkoon. 

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet yhteyksillä hyvä, huonompi, huonoin
 1. Kokeile eri nettiyhteydellä.
 2. Tee havainnot, onko kuvan laatu eri tai katkeileeko yhteys.
 3. Sulje kamera.

 1. Hakkeroida kamera
 2. Tee havainnot tietoturvariskeistä


### Huomioitava testin aikana

esim
 * *Huomioi:* Käytä tarpeeksi monta eri verkonnopeutta
 * *Huomioi:* Heikkeneekö tai katkeileeko kuva
 * *Huomioi:* Kääntyykö kamera ja millä nopeudella
 * *Huomioi:* Millaisia titetoturvariskejä



### Testin "tuomio"/tulos (Pass/Fail Criteria):

Kameran kääntymisnopeutta täytyy parantaa.
