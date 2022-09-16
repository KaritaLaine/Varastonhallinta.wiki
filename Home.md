# Projektin aloitus

Aloitimme projektin yhteisellä suunnittelulla. Alla olevien suunnitelmien valmistuttua loimme Githubin puolelle tarvittavat branchit, ja asensimme yhdessä venvin ja djangon. [Loimme myös modelit ja yhdistimme ne admin näkymään.](https://github.com/KaritaLaine/Varastonhallinta/wiki#tietokantojen-luominen) Sen jälkeen jakauduimme tekemään projektia itsenäisesti omiin brancheihin.

| Projektisuunnitelma                               | Linkki                                                            |
|---------------------------------------------------| ------------------------------------------------------------------|
| UI-prototyyppi                                    | [Marvel](https://marvelapp.com/prototype/i0e0574/screen/85674304) |
| Projektisuunnitelma                               | [Word-tiedosto](https://raseko-my.sharepoint.com/:w:/g/personal/44746_edu_raseko_fi/EfniOkP793xHrvPWQVd20icBH_e79VKSTnZPf0sgWO6kYA?e=xbX0YK)|
| Projektin sidosryhmät, SWOT, PESTE, riskianalyysi | [PowerPoint-esitys](https://raseko-my.sharepoint.com/:p:/g/personal/44746_edu_raseko_fi/EXGHTnLveVtMpy2W6k8FKvEBPTrCTce6YB9c0lqJ81zDYQ?e=iZNi4g) |
| Käyttäjäprofiileja ja käyttäjäpolkuja             | [PowerPoint-esitys](https://raseko-my.sharepoint.com/:p:/g/personal/44746_edu_raseko_fi/Efv-S8HTD-9Ao3u_b1HhutwBSemyUMQq52tVr7-WWRW4bg?rtime=mLGuukAd2kg) |
| Lisää suunnitelmia ja muistiinpanoja              | [GitHub Projects](https://github.com/KaritaLaine/Varastonhallinta/projects/1) |
| Tietokantasuunnitelma                             | [Google Drive](https://drive.google.com/file/d/1-wqowYi-yPCYEafHNdTzWsUV80RWQTeJ/view) |



## Tietokantojen luominen

Loimme puhelun kautta yhdessä taulut ja kentät tietokantaan models.py-tiedostossa. Alla näkyvässä esimerkissä on Tuote-taulu, jossa on kaksi kenttää, nimike ja kappelemaara.

```python
# Luodaan Tuote-taulu
class Tuote(models.Model):

    # Lisätään tauluun kaksi kenttää, nimike ja kappalemaara
    nimike = models.CharField(max_length=50)
    kappalemaara = models.IntegerField(validators=[MinValueValidator(1)], default=1)
```

Sen jälkeen teimme tarvittavat migraatiot ja yhdistimme Tuote-taulun admin näkymään, jotta voisimme lisätä sen kenttiin tietoa.

```python
# Ladataan admin.py-tiedostoon Tuote-taulu
from .models import Tuote

# Yhdistetään Tuote-taulu admin näkymään
@admin.register(Tuote)
class TuoteAdmin(admin.ModelAdmin):
    pass
```


***


# Karitan muistiinpanot

## Base

Loin projektin perusrakenteen erilliseen base.html-tiedostoon. `Base`, eli pohja toimii kehyksenä kaikille sovelluksen sivuille. Siinä asetetaan esim. header, sekä footer ja se tarjoaa muokattavan rungon kaikille sivuille. Sen avulla meidän ei tarvitse kopioida samaa koodia uudelleen jokaiselle sivulle.

Esim. jotta header ja footer näkyisi lainaussivulla siten, ettei koodia tarvitse toistaa, olen määrittänyt base.html:n sisälle `block content` headerin ja footerin väliin. Blockit mahdollistavat niiden sisällä olevan datan periytymisen.

```html   
<header> header </header>

{% block content %} {% endblock content %}

<footer> footer </footer>
```

Sitten siirrytään lainaus.html-tiedostoon. Käyttämällä `extends-komentoa` lainaussivu perii base.html:n mallin. Sen jälkeen block content voidaan täyttää tiedolla, jota halutaan headerin ja footerin sisään.

```html   
{% extends "base.html" %}

<!-- Tähän peritään header -->

{% block content %}
    <body>
        <h1> Lainaussivu </h1>
    </body>
{% endblock content %}

<!-- Ja tähän footer. Block contentin sisälle lisätään kaikki sen väliin haluttava "koodi". -->
```



## Lainaus- palautus- ja hallintasivut

### Taulukon luominen
![Taulukon luominen](https://i.imgur.com/rau3fQU.png)

#### Views ja HTML
Lisäsin views.py-tiedostoon `tuotteet` nimisen muuttujan, johon tallennetaan `objects.all()`-komennon avulla kaikki Tuote-taulun sisällä olevat tiedot. Tuotteet lisätään `context-dictionaryyn`, eli sanakirjaan ja se palautetaan.

```python
# Lainaussivun näkymä
def lainaus(request):

    # Tallennetaan koko Tuote-taulun sisältö tuotteet muuttujaan, ja lisätään se context-sanakirjaan.
    tuotteet = Tuote.objects.all()
    context = {'tuotteet':tuotteet,}
    return render(request, 'lainaus.html', context)
```

Sitten loin taulun lainaussivun html-tiedostoon. Alla olevassa esimerkissä taulukon `headeriin` on lisätty yksi otsikko, Nimike. Taulukon `bodyyn` tulostetaan jokainen Tuote-taulun sisällä oleva nimike.

```html
<table>
    <thead>
        <tr>
           <th>Nimike</th>
        </tr>
    </thead>
    <tbody>
        <!-- Käydään läpi jokainen tuote tuotteet-sanakirjassa -->
        {%for tuote in tuotteet%}
           <tr>
              <!-- Tulostetaan jokainen tuotteet-sanakirjassa oleva nimike -->
              <th>{{tuote.nimike}}</th>
           </tr>
        {%endfor%}
    </tbody>
</table>
```

### Scroll-ominaisuus
![Scroll-ominaisuus](https://i.imgur.com/ftU0CA0.gif)

#### HTML ja CSS
Scroll-ominaisuus hoituu helposti pelkän CSS:n ja HTML:n avulla. Ekaksi luodaan html-tiedostoon `wrapper-div` objektin ympärille, johon halutaan scroll. Tässä tapauksessa se halutaan taulukkoon.

```html
<div class="scroll-wrapper">
    <table>
        <!-- taulun sisältö.. -->
    </table>
</div>
```

Sitten siirrytään CSS-tiedostoon, jossa määritellään diville korkeus ja annetaan `overflow-y:lle` arvo `scroll`, mikä tarkoittaa, että elementille luodaan scroll jos divin sisällä olevat elementit vuotavat yli ylä- tai alareunasta.

```css
.scroll-wrapper {
    overflow-y: scroll;
    height: 560px;
}
```



### Hakuominaisuus

![Hakuominaisuus](https://i.imgur.com/6Gf1bfu.gif)

Hakuominaisuuden dokumentointi on kirjoitettu [erilliselle wiki-sivulle](https://github.com/KaritaLaine/Varastonhallinta/wiki/Karitan-muistiinpanot:-hakuominaisuus). 



### Pagination
![Pagination](https://i.imgur.com/nXRqfUz.gif)

Paginoinnin dokumentointi on myös kirjoitettu [erilliselle wiki-sivulle](https://github.com/KaritaLaine/Varastonhallinta/wiki/Karitan-muistiinpanot:-Paginointi).



## Etusivu 

### Suunnitelma

Ideana oli luoda mahdollisimman yksinkertainen ja käyttäjäystävällinen etusivu. Tein suunnitelman paintissa, mikä ei ole paras tapa, mutta riitti idean välittämiseen ryhmäläisille. Käytetyt ikonit ovat flaticonista, eivätkä sovellu kaupalliseen käyttöön.

![Etusivun suunnitelma](https://i.imgur.com/kWLtPvL.png)

Ryhmän kesken pohdimme, että ovatko suunnitelmassa olevat linkki-napit turhia. Periaatteessa koko neliö-elementti voisi toimia nappina. Päätin tehdä kaksi eri versiota, joista voisimme sitten päättää, että kumpi on järkevämpi. Napilla, vai ilman.

![Vertailukuva](https://i.imgur.com/4t5n5Am.png)


### Lopputulos 

Päädyimme napilliseen ratkaisuun, jotta käyttäjä varmasti ymmärtäisi objektien olevan klikattavia. Lisäsin myös kuviin polun niitä vastaaville sivuille.

![Lopputulos](https://i.imgur.com/9WnD2XW.gif)


## Muuta css-taiteilua
Tässä myös pari lisäesimerkkiä ulkonäön suunnittelusta. Tästä tuli myös ideana, että projektiin voisi tulevaisuudessa kehittää light/dark moden. Lisäsin näihin tyhjempiin näkymiin tumman taustan, koska halusin säästää omia ja käyttäjän silmiä. Muut sivut ovat kuitenkin nyt aika vaaleita tähän verrattuna.

### Suorita lainaus -näkymä
![Suorita lainaus-näkymä](https://i.imgur.com/lOTY5xt.png)

### Poiston vahvistamisnäkymä
![Poiston vahvistamisnäkymä](https://i.imgur.com/YGTgFmK.png)

### Lisää.. 
[Lisää muistiinpanoja](https://github.com/KaritaLaine/Varastonhallinta/wiki/Karitan-muistiinpanot:-Lis%C3%A4%C3%A4) css asioista, jotka ovat auttaneet minua.