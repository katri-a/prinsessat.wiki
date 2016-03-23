### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Tasakka
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 23.3.2016

### Päivityshistoria

*versio 1.0 23.3.2016

### Testin kuvaus

Häkki sulkeutuu puhelimesta tai häkistä painaessa. Häkin tulee sulkeutua sopivalla nopeudella ja sen on tunnistettava, että eläin ei jää portin väliin.

### Testin tavoite

Portti toimii kuten pitääkin. Häkin pitää myös olla tarpeeksi kestäbä

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [Sulkeutuva häkki](https://github.com/katri-a/prinsessat/wiki/Ominaisuudet---Sulkeutuva-h%C3%A4kki)

### Alkutilanne (Pre-state): 

Sovellus on asennettu ja valmiina sulkemaan häkki. Häkin oma nappi on valmiina häkissä. Häkki on liitetty verkkoon.

### Testiaskeleet (Test Steps)

1. Painetaan häkissä olevaa nappia, että sulkeutuu ja avautuu.
2. Testataan samaa puhelimen kautta.
3. Tutkitaan kuinka nopeasi häkki sulkeutuu.
4. Laitetaan portin väliin jotain ja katsotaan huomaako se sitä ja avautuu.
5. Testataan onko portti kestävä.

### Huomioitava testin aikana

Kaikki toimii.

### Testin lopputilanne (End-State)

Kaikki toimii odotetusti.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

