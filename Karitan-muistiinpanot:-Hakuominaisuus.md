# Hakuominaisuus
![Hakuominaisuus](https://i.imgur.com/6Gf1bfu.gif)


## Views ja urls
Aloitetaan käymällä läpi hakuominaisuuteen tarvittavat näkymät ja osoitteet. Hakuominaisuus toimii `ajax`:illa, jonka avulla voidaan lähettää verkkopyyntöjä selaimen ja palvelimen välillä. Se mahdollistaa nettisivun päivitymisen ilman, että koko sivua ladataan uudelleen.  

```python
# Tarvittavat json-modulit
import json
from django.http import JsonResponse
from .models import Tuote

# Käytetään XMLHttp-apia ajax-pyyntöjen luomiseen.
def is_ajax(request):
    return request.META.get('HTTP_X_REQUESTED_WITH') == 'XMLHttpRequest'

# Luodaan näkymä hakutulokset.
def hakutulokset(request):
    if is_ajax(request=request):
        # Haku-muuttujaan tallennetaan käyttäjän antama tuote-hakuteksti.
        haku = request.POST.get('tuote')
        # Tuotteet-muuttujaan tallennetaan hakutulokset, eli haut jotka vastaavat Tuote-taulussa olevaa nimikettä.
        tuotteet = Tuote.objects.filter(nimike__icontains=haku)
        
        # Tallennetaan jokaisesta hakutuloksesta pk, nimike, tuotekuva ja kappalemäärä item-sanakirjaan.
        if len(tuotteet) > 0 and len(haku) > 0:
            data = []
            for pos in tuotteet:
                item = {
                    'pk': pos.pk,
                    'nimike': pos.nimike,
                    'tuotekuva': str(pos.tuotekuva.url),
                    'kappalemaara': pos.kappalemaara,
                }
                # Lisätään itemit data-listaan ja sen jälkeen response-muuttujaan.
                data.append(item)
            response = data
        
        # Jos hakutuloksia ei ole, tallennetaan response-muuttujaan "Ei hakutulosta.."-teksti.
        else:
            response = '</br> <b>Ei hakutulosta..</b>'
        
        # Response-muuttuja palautetaan.
        return JsonResponse({'data': response})
    return JsonResponse({})
```

Ja linkataan näkymä urls.py-tiedostoon. 

```python
urlpatterns = [
    path('haku/', views.haku_tulokset, name='haku'),
]
```

## HTML

Lisätään lainaus.html-tiedostoon hakukenttä, jonka `id`:ksi asetetaan "hakusyote". Sen avulla sitä voidaan käsitellä helposti JavaScriptin puolella.

```HTML
<form id="haku-form">
     <input type="text" id="hakusyote" placeholder="Hae"/>
</form>
```

![hakukenttä](https://i.imgur.com/0BCnJmH.png)

Luodaan lainaussivulle toinen samallainen lainaustaulu. Asetetaan molempien ympärille divit, joilla on eriniminen class.

![Toinen taulu](https://i.imgur.com/x0874Dl.png)

Alla esimerkki toisesta taulusta, eli `tulos-taulusta`, joka tulee näkyville, kun löytyy hakutuloksia. Lisätään taulukon bodyyn vielä `table-body`-class, joka täytetään JavaScript-tiedostossa.

```html
<div class="tulos-taulu">
    <table>
        <thead>
            <tr> <th>Nimike</th> </tr>
        </thead>
        <tbody class="table-body">
             <!-- Tänne tulostuu hakukentta.js-tiedostosta 
                  Tuote-taulun itemejä -->
        </tbody>
    </table>
</div>
```

Lopuksi ladataan staattiset tiedostot ja linkataan `hakukentta.js`-tiedosto scripts-blockin sisälle.

```html
{% load static %}
{%block scripts%}
    <script src="{% static 'hakukentta.js' %}"></script>
{%endblock scripts%}
```

## JavaScript
Jotta lainaussivu toimisi oikein, aloitetaan piiloittamalla tulostaulukko. Tulostaulukko-muuttujaan tallennetaan `document.querySelector`:n avulla lainaus.html-tiedostossa sijaitsevan tulostaulukon sisältö. Sen jälkeen se poistetaan näkyviltä `.style.display = "none"` avulla.

```JavaScript
const tulosTaulukko = document.querySelector('.taulukko-tulos');
taulukkoTulos.style.display = "none";
```

Sitten luodaan tapahtumakuuntelija, eli `addEvent.Listener`, jota kutsutaan joka kerta, kun hakukenttään kirjoitetaan jotain. Sen seurauksena suoritetaan event-funktio (e).

```JavaScript
hakukentta.addEventListener('keyup', (e) => {
    const hakuarvo = e.target.value;
```


Trimmataan kenttään annetusta hakuarvosta tyhjät osat eli välilyönnit `.trim()`-komennon avulla ja tarkistetaan onko sen pituus isompi kuin 0.
Jos on, tehdään api-pyyntö `fetch()`-menetelmän avulla, joka pyytää tiedot palvelimelle ja lataa ne verkkosivulle. `Json.stringify()`-menetelmä muuntaa JavaScript-arvot JSON-merkkijonoksi.

```JavaScript
    if(hakuarvo.trim().length > 0) {
        fetch("/tuotehaku/", {
            body: JSON.stringify({ hakuteksti: hakuarvo }),
            method: 'POST',
        })
```

Yhdistetään jsoniin ja palautetaan `data` (hakuteksti, hakuarvo). Jos hakua vastaavaa dataa on, palautetaan tulostalukko block-elementin avulla ja alkuperäinen lainaustaulukko piilotetaan.

```JavaScript
            .then((res) => res.json())
            .then((data) => {
                taulukkoTulos.style.display = "block";
                lainausTaulukko.style.display = "none";
```

Jos hakua vastaavaa dataa ei ole, palautetaan sivulle `eiTulosta` block. Muutoin piilotetaan eiTulosta block ja lisätään jokaisen hakua vastaavan tuotteen tiedot tbody-classiin.

```JavaScript
                if (data.length === 0) {
                    eiTulosta.style.display = "block";
                } else {
                    eiTulosta.style.display = "none";
                    data.forEach((tuote) => {
                        tbody.innerHTML += `
                        <tr>
                            <td>${tuote.nimike}</td>
                        </tr>`;
                    });
                }
```

Kun hakuarvo on pienempi kuin 0, palataan normaaliin näkymään (piiloitetaan tulostaulukko).

```JavaScript
} else {
        taulukkoTulos.style.display = "none";
        lainausTaulukko.style.display = "block";
    }
});
```
