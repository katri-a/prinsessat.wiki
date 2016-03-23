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

esim: Palvelu saavutettavissa, Kuormitusgeneraattori asennettu, kirjautumistunnus luotu, ajanmittaus mahdollista

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Aseta palvelun kuormitus
 2. Mittaa kirjaantumiseen kuluva aika
 3. Kirjaudu ulos palvelusta

### Huomioitava testin aikana

esim
 * *Huomioi:* esim. Kirjautumisen aikana näyttö ei välky
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)

esim.
 - Jokainen kirjaantuminen onnistui

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kirjaantumiseen kului aikaa =< 3 sekuntia
FAIL Kirjaantumiseen kului aikaa  > 3 sekuntia
