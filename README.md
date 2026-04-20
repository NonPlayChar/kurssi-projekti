# Keskustelu palsta verkkosivusto

## Asennusohjeet

### Vaatimukset
- Python 3.7 tai uudempi (Tested on 3.14.3)
- pip (Pythonin pakettienhallinta)

### Asennus

1. **Pura projekti**
   ```bash
   unzip tietokone-forum.zip
   cd tietokone-forum
   ```

2. **Luo ja aktivoi virtuaaliympäristö**
   ```bash
   python -m venv venv
   # Windows:
   .\venv\Scripts\Activate.ps1
   # macOS/Linux:
   source venv/bin/activate
   ```

3. **Asenna riippuvuudet**
   ```bash
   pip install -r requirements.txt
   ```

5. **Käynnistä sovellus**
   ```bash
   flask run
   ```

6. **Avaa web-sovellus**
   - Avaa selain ja siirry osoitteeseen `http://127.0.0.1:5000`

---

## Sovelluksen toiminnot

- Käyttäjän luominen ja poistaminen
- Sovelluksessa voi luoda tietokohteita, sekä muokata ja poistaa niitä
- Tietokohteita voidaan luokitella
- Tietokohteista löytyy tilastoja <i>(Vierailija laskin, tykkäykset)</i>
- Tietokohteisiin voidaan linkittää uusia tietokohteita, sekä poistaa niitä
- Alkuperisen tietokohteen poistuessa, SQL:n mukaan siihen viitanneet tietokohteet poistuvat myös tietokannasta <i>(Postauksen poistuessa, siihen liittyvät kommentit, kävijätiedot ja tykkäykset poistuvat)</i>
- Tietokohteita voidaan hakea vastaavalla merkkijonon ja/tai tietokohteen luokittelun perusteella


## Sovelluksen testaaminen

1. Kotisivulta `http://127.0.0.1:5000` oikeasta ylänurkasta voi rekisteröidä uuden käyttäjän.
2. Käyttäjänimi tulee olla uniikki, sekä salasana on kirjoitettava kahdesti mahdollisten kirjoitusvirheiden karsimiseksi
3. Rekisteröinnin jälkeen on mahdollista kirjautua käyttäjänimellä ja salasanalla. Sisäänkirjautumis sivu löytyy joko oikeasta ylänurkasta tai onnistuneen rekisteröinnin jälkeisen sivun keskeltä nappia painamalla
4. Sisäänkirjauduttua käyttäjä voi luoda uuden `postauksen` tai vierailla omalla käyttäjäsivulla
5. Postaus koostuu pakollisesta otsikosta ja laajemmasta tekstikentästä, sekä valinnaisesta luokittelusta `flag`
6. Postauksen luotua käyttäjä voi avata postauksen ja tykätä ja kommentoida tätä
7. Kuka tahansa voi tykätä ja kommentoida mitä tahansa postausta. Tykkäyksen tai kommentin voi myös poistaa
8. Postausten ja käyttäjäsivujen avaaminen kasvattaa vierailija tilastoa käyttäjistä, jotka eivät ole sivun omistaja
9. Postausten hakutoiminto löytyy kotivalikosta `Haku` kohdasta. Postauksia voidaan hakea merkkijonon ja/tai postauksen luokittelun perusteella
10. Postauksen poistaminen ja muokkaaminen onnistuu sekä postauksen omalta sivulta, että käyttäjäsivulta


<br><br>

# Todo
Sivustossa on vielä paljon asioita jotka tulee käsitellä ennen lopullista palautusta.<br>


- Profile photos
- Post link, photo, mention
- Post include author
- Post link shows comments count
- Post show flag
- Limiting lists of pages to pages
- Links to userpages
- More search categrories
- add regex
- Add the ability to make profiles private
- Make `base.css` more readable and organized
- Changing userdata and delete userdata
- Check for vulnerabilities
- Update `readme.md`

```
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

<br><br><br>
***
<sub>Ominaisuuksia päivitetään sitä mukaan kun ideoita tulee ja muistuu mieleen</sub>
