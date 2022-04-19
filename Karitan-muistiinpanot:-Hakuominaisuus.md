# Hakuominaisuus
![Hakuominaisuus](https://i.imgur.com/6Gf1bfu.gif)


## Views ja urls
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

## HTML

Lisätään lainaus.html-tiedostoon tekstikenttä, jonka `id`:ksi asetetaan "hakukentta". Classien tai id:n avulla on helppo käsitellä objekteja JavaScriptin puolella.

```html
<body>
    <input type="text" id="hakukentta" placeholder="Hae"/>
</body>
```

![tekstikenttä](https://i.imgur.com/0BCnJmH.png)

Luodaan lainaussivulle toinen samallainen lainaustaulu. Asetetaan molempien ympärille divit, joilla on eriniminen class.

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

Lisätään vielä `ei-tulosta`-div, joka näytetään jos hakua vastaavaa tulosta ei löydy.

```html
<div class="ei-tulosta">
    <p> Ei hakutulosta </p>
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
                    taulukkoTulos.style.display = "none";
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
