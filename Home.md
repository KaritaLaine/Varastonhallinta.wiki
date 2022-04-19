# Projektin aloitus

Aloitimme projektin yhteisellä suunnittelulla. Alla olevien suunnitelmien valmistuttua loimme Githubin puolelle tarvittavat branchit, ja asensimme yhdessä venvin ja djangon. [Loimme myös modelit ja yhdistimme ne admin näkymään.](https://github.com/KaritaLaine/Varastonhallinta/wiki#tietokantojen-luominen) Sen jälkeen jakauduimme tekemään projektia itsenäisesti omiin brancheihin.

| Projektisuunnittelu | Linkki |
|--- | ---|
| UI-prototyyppi | [Marvel](https://marvelapp.com/prototype/i0e0574/screen/85674304) |
| Projektisuunnitelma | [Word-tiedosto](https://raseko-my.sharepoint.com/:w:/g/personal/44746_edu_raseko_fi/EfniOkP793xHrvPWQVd20icBH_e79VKSTnZPf0sgWO6kYA?e=xbX0YK)|
| Projektin sidosryhmät, SWOT, PESTE, riskianalyysi | [PowerPoint-esitys](https://raseko-my.sharepoint.com/:p:/g/personal/44746_edu_raseko_fi/EXGHTnLveVtMpy2W6k8FKvEBPTrCTce6YB9c0lqJ81zDYQ?e=iZNi4g) |
| Käyttäjäprofiileja ja käyttäjäpolkuja | [PowerPoint-esitys](https://raseko-my.sharepoint.com/:p:/g/personal/44746_edu_raseko_fi/Efv-S8HTD-9Ao3u_b1HhutwBSemyUMQq52tVr7-WWRW4bg?rtime=mLGuukAd2kg) |
| Lisää suunnitelmia ja muistiinpanoja | [GitHub Projects](https://github.com/KaritaLaine/Varastonhallinta/projects/1) |
| Tietokantasuunnitelma | [Google Drive](https://drive.google.com/file/d/1-wqowYi-yPCYEafHNdTzWsUV80RWQTeJ/view)

## Tietokantojen luominen

Loimme yhdessä taulut ja kentät tietokantaan models.py-tiedostossa. Alla näkyvässä esimerkissä on Tuote-taulu, jossa on kaksi kenttää, nimike ja kappelemaara.

```python
# models.py

class Tuote(models.Model):
    nimike = models.CharField(max_length=50)
    kappalemaara = models.IntegerField(validators=[MinValueValidator(1)], default=1)

    def __str__(self):
        return self.nimike
```

Sen jälkeen teimme tarvittavat migraatiot ja yhdistimme Tuote-taulun admin näkymään, jotta voisimme lisätä sen kenttiin tietoa.

```python
# admin.py

from .models import Tuote

@admin.register(Tuote)
class TuoteAdmin(admin.ModelAdmin):
    pass
```

# WIP Karitan muistiinpanot

## Base

Aloitin luomalla projektin perusrakenteen erilliseen base.html-tiedostoon. `Base`, eli pohja toimii kehyksenä kaikille sovelluksen sivuille. Siinä asetetaan esim. header, sekä footer ja se tarjoaa muokattavan rungon kaikille sivuille. Sen avulla meidän ei tarvitse kopioida samaa koodia uudelleen jokaiselle sivulle.

Esim. jotta header ja footer näkyisi lainaussivulla siten, ettei koodia tarvitse toistaa, olen määrittänyt base.html:n sisälle `block content` headerin ja footerin väliin. Blockit mahdollistavat niiden sisällä olevan datan periytymisen.

```html   
<header> 
    <p> header </p> 
</header>

{% block content %} {% endblock content %}

<footer> 
    <p> footer </p> 
</footer>
```

Sitten siirrytään lainaus.html-tiedostoon. Käyttämällä `extends-komentoa` lainaussivu perii base.html:n mallin. Sen jälkeen block content voidaan täyttää tiedolla, jota halutaan headerin ja footerin sisään.

```html   
{% extends "base.html" %}
{% block content %}
<body>
    <h1> Lainaussivu </h1>
</body>
{% endblock content %}
```


## Lainaussivu 

### Taulukon luominen
![Taulukon luominen](https://i.imgur.com/rau3fQU.png)

#### Views ja HTML
Lisäsin lainaus näkymään tuotteet nimisen muuttujan, johon tallennetaan objects.all()-komennon avulla kaikki Tuote-taulun sisällä olevat tiedot. Tuotteet lisätään context-dictionaryyn, eli sanakirjaan ja se palautetaan.

```python
# views.py

def lainaus(request):
    tuotteet = Tuote.objects.all()
    context = {'tuotteet':tuotteet,}
    return render(request, 'lainaus.html', context)
```

Sitten loin taulun. Alla olevassa esimerkissä taulukon headeriin on lisätty yksi otsikko, Nimike. Taulukon bodyyn tulostetaan jokainen Tuote-taulun sisällä oleva nimike.

```html
<!-- lainaus.html -->

<table>
    <thead>
        <tr>
           <th>Nimike</th>
        </tr>
    </thead>
    <tbody>
        {%for tuote in tuotteet%}
           <tr>
              <th>{{tuote.nimike}}</th>
           </tr>
        {%endfor%}
    </tbody>
</table>
```

### Scroll-ominaisuus
![Scroll-ominaisuus](https://i.imgur.com/ftU0CA0.gif)

#### HTML ja CSS
Scroll-ominaisuus hoituu helposti pelkän CSS:n ja HTML:n avulla. Ekaksi luodaan html-tiedostoon divi objektin ympärille, johon halutaan scroll. Tässä tapauksessa se halutaan taulukkoon.

```html
<div class="scroll-wrapper">
    <table>
        <thead>
             <tr>
                <th>objekti..</th>
             </tr>
         </thead>
         <tbody>
             <tr>
                <th>objekti..</th>
             </tr>
         </tbody>
    </table>
</div>
```

Sitten siirrytään CSS-tiedostoon, jossa määritellään diville korkeus ja annetaan overflow-y:lle arvo scroll, mikä tarkoittaa, että elementille luodaan scroll jos divin sisällä olevat elementit vuotavat yli ylä- tai alareunasta.

```css
.scroll-wrapper {
    overflow-y: scroll;
    height: 560px;
}
```

### Hakuominaisuus
![Hakuominaisuus](https://i.imgur.com/6Gf1bfu.gif)

#### Views ja urls
Aloitetaan lisäämällä tarvittavat json-importit ja luomalla uusi näkymä, `tuotehaku`.

```python
# views.py

import json
from django.http import JsonResponse
from .models import Tuote

def tuotehaku(request):
    if request.method=='POST':
        haku_str = json.loads(request.body).get('hakuteksti')
        tuotteet = Tuote.objects.filter(nimike__icontains=haku_str)
    data = tuotteet.values()
    return JsonResponse(list(data), safe=False)
```

`Haku_str`-muuttujaan tallennetaan python dictionaryksi muutettu hakuteksti. `Tuotteet`-muuttujaan tallennetaan hakuteksti, joka sisältää Tuote-taulussa olevaa sisältöä. Sitten tiedot tallenetaan data-muuttujaan, joka `palautetaan JSON-muodossa`.

Linkataan näkymä urls.py-tiedostoon. `Csrf_exempt` vastaanottaa tietoja lainaussivulta POST-pyynnön kautta.

```python
# urls.py
from django.views.decorators.csrf import csrf_exempt

urlpatterns = [
    path('tuotehaku/', csrf_exempt(views.tuotehaku), name="tuotehaku"),
]
```

#### HTML

Lisätään lainaus.html-tiedostoon tekstikenttä, jonka `id`:ksi asetetaan "hakukentta".

```html
<body>
    <input type="text" id="hakukentta" placeholder="Hae"/>
</body>
```

![tekstikenttä](https://i.imgur.com/0BCnJmH.png)

Luodaan toinen samallainen [lainaus taulu](https://github.com/KaritaLaine/Varastonhallinta/wiki#taulukon-luominen). Asetetaan molempien ympärille erinimiset divit.

![Toinen taulu](https://i.imgur.com/x0874Dl.png)

Alla esimerkki toisesta taulusta, eli `tulos-taulusta`, joka tulee näkyville kun löytyy hakua vastaavia tuloksia. Lisätään taulukon bodyyn vielä `table-body`-class, joka täytetään JavaScript-tiedostossa.

```html
<div class="tulos-taulu">
    <table>
        <thead>
             <tr>
                <th>Nimike</th>
             </tr>
         </thead>
         <tbody>
             <tr class="table-body">
                <!-- Tänne tulostuu hakukentta.js-tiedostosta 
                            Tuote-taulun objekteja -->
             </tr>
         </tbody>
    </table>
</div>
```

Ladataan staattiset tiedostot ja linkataan `hakukentta.js`-tiedosto scripts-blockin sisälle.

```html
{% load static %}
{%block scripts%}
    <script src="{% static 'hakukentta.js' %}"></script>
{%endblock scripts%}
```

#### JavaScript
Jotta lainaussivu toimisi oikein, aloitetaan piiloittamalla tulostaulukko. Tulostaulukko-muuttujaan tallennetaan `document.querySelector`:n avulla lainaus.html-tiedostossa sijaitsevan tulostaulukon sisältö. Sen jälkeen se poistetaan näkyviltä `.style.display = "none"` avulla.

```JavaScript
const tulosTaulukko = document.querySelector('.taulukko-tulos');
taulukkoTulos.style.display = "none";
```

Sitten luodaan tapahtumakuuntelija, jota kutsutaan joka kerta, kun hakukenttään kirjoitetaan jotain. Sen seurauksena suoritetaan event-funktio (e).

```JavaScript
hakukentta.addEventListener('keyup', (e) => {
    const hakuarvo = e.target.value;
```


Trimmataan kenttään annetusta hakuarvosta tyhjät osat eli välilyönnit `.trim()`-komennon avulla ja tarkistetaan onko sen pituus isompi kuin 0.
Jos on, tehdään api-pyyntö fetch()-menetelmän avulla, joka pyytää tiedot palvelimelle ja lataa ne verkkosivulle. `Json.stringify()`-menetelmä muuntaa JavaScript-arvot JSON-merkkijonoksi

```JavaScript
    if(hakuarvo.trim().length > 0) {
        fetch("/tuotehaku/", {
            body: JSON.stringify({ hakuteksti: hakuarvo }),
            method: 'POST',
        })
```

Yhdistetään jsoniin ja palautetaan data (hakuteksti, hakuarvo). Jos hakua vastaavaa dataa on, palautetaan tulostalukko block-elementin avulla ja alkuperäinen lainaustaulukko piilotetaan.

```JavaScript
            .then((res) => res.json())
            .then((data) => {
                taulukkoTulos.style.display = "block";
                lainausTaulukko.style.display = "none";
```

Jos hakua vastaavaa dataa ei ole, palautetaan sivulle eiTulosta block. Muutoin piilotetaan eiTulosta block ja lisätään jokaisen hakua vastaavan tuotteen tiedot tbody-classiin.

```JavaScript
                if (data.length === 0) {
                    eiTulosta.style.display = "block";
                    taulukkoTulos.style.display = "none";
                } else {
                    eiTulosta.style.display = "none";
                    data.forEach((tuote) => {
                        tbody.innerHTML += `
                        <tr>
                            <td>${tuote.tuotekuva}</td>
                            <td>${tuote.nimike}</td>
                            <td>${tuote.kappalemaara}</td>
                            <td> - </td>
                        </tr>`;
                    });
                }
```

Kun hakuarvo on pienempi kuin 0, palataan normaaliin näkymään (piiloitetaan tulostaulukko).

```JavaScript
} else {
        taulukkoTulos.style.display = "none";
        lainausTaulukko.style.display = "block";
        eiTulosta.style.display = "none";
    }
});
```

## Hyvä tietää..

### CSS ja HTML
#### Yhdistäminen CSS-tiedostoon
`Load static` lataa staattiset tiedostot, mitkä voivat olla esim. kuvia, JavaScript- tai CSS-tiedostoja. Sen avulla voidaan linkata esim. CSS-tiedosto html-tiedostoon.

```html  
<head>
    {% load static %}
    <link rel="stylesheet" href="{% static 'base.css'%}"> 
</head>   
```

#### Flexboksit

Flexboksit tekevät elementtien asettelusta sivulla helppoa. Kuva on poimittu [css-tricks](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)-sivulta, jossa on myös hyviä ohjeita niiden käytöstä.

![flexboksit](https://i.imgur.com/ofVNFvJ.png)

Esimerkki simppelistä header-flexboksista:

```css 
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

Flexbox luodaan ensin `display`-elementillä, jolla headerille annetaan flex-ominaisuudet. `Justify-content: space-between` tasaa flexin sisällä olevat elementit niin, että niiden väliin jää mahdollisimman paljon tilaa. `Align-items: center` keskittää flexin sisällä olevat elementit.

Alla vielä kuvaesimerkki erilaisista `justify-content` tasauksista.

![align-items](https://i.imgur.com/bSdWaM7.png)


#### Wrapper
Wrapper on vähän niinkuin pussi, jonka sisälle kaikki elementit tulevat. Wrappereillä voi helposti esim. keskittää tai tasata sen sisällä olevia elementtejä. Alla olevassa esimerkissä oleva wrapper lisätään base.html-tiedostoon block contentin ympärille, jotta voidaan helposti optimoida sivun kokoa ja muita yleisiä asetuksia CSS:n puolella. 

```html 
<div class="wrapper">
    {%block content%} {%endblock content%}
</div>
```
