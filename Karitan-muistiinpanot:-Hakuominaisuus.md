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
    path('haku/', views.hakutulokset, name='haku'),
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
<div class="tulos-taulu piilossa">
    <table>
        <thead>
            <tr> <th>Nimike</th> </tr>
        </thead>
        <tbody class="tulokset>
             <!-- Tänne tulostuu hakukentta.js-tiedostosta 
                  haun tulokset -->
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
Aloitetaan piiloittamalla tulostaulu, jotta lainaussivulla ei näy kahta taulua samanaikaisesti.

```JavaScript
// Tallenetaan html-tiedoston taulukko-tulos classin sisältö tulosTaulu muuttujaan.
const tulosTaulu = document.querySelector('.taulukko-tulos');

// Piilotetaan tulostaulu
tulosTaulukko.style.display = "none";
```

Tulostaulu tuodaan näkyviin ja toinen piilotetaan, kun käyttäjä syöttää tekstiä hakukenttään.

```JavaScript
// Luodaan tapahtumakuuntelija, eli `addEvent.Listener`, jota kutsutaan joka kerta,
//     kun hakukenttään kirjoitetaan jotain. Sen seurauksena suoritetaan event-funktio (e).
hakusyote.addEventListener('keyup', e=>{
    // Tulokset ja tulostaulu tuodaan näkyviin ja alkuperäinen lainaustaulu piilotetaan.
    if (tulokset.classList.contains('piilossa')){
        tulokset.classList.remove('piilossa')
        tulosTaulu.style.display = "none";
        lainausTaulu.style.display = "none";
    }
    // Siirretään event data lahetaHakuData-funktioon.
    lahetaHakuData(e.target.value);
})
```

Jonka jälkeen työstetään ajax-ominaisuutta ja täytetään tulokset.

```JavaScript
const lahetaHakuData = (tuote) => {
    // Avataan Ajax-metodi ja määritellään tarvittavat tiedot, 
    //     kuten aikaisemmin määritetty osoite.
    $.ajax({
        type: 'POST',
        url: '/haku/',
        data: {
            'tuote': tuote,
        },

        // Success-funktioon tallenetaan näkymistä palautettu response-muuttuja.
        success: (response)=> {
            const data = response.data 
            
            // Jos tuloksia on, lisätään ne tulostauluun `innerHTML`:n avulla.
            if (Array.isArray(data)) {
                tulosTaulu.innerHTML = ""
                    data.forEach(tuote=> {
                        tulokset.innerHTML += `
                            <tr>
                                <td> <img src="${tuote.tuotekuva}" class="tuotekuva" alt="Tuotekuva"> </td>
                                <td> ${tuote.nimike} </td>
                                <td> ${tuote.kappalemaara} </td>
                                <td> <button type="button" class="palautus-nappi"><a href="${url}suorita-lainaus/${tuote.pk}"> Lainaa </a></button> </td>
                            </tr>
                        `
                    })
            // Jos hakukentässä on tekstiä ja tuloksia ei löydy, tulostetaan
            //  näkymissä määritelty "Ei hakutulosta.." teksti.
            } else {
                if (hakusyote.value.length > 0) {
                    tulosTaulukko.innerHTML = `<b>${data}</b>`
                // Jos käyttäjä on poistanut tekstin hakukentästä, tulostaulu ja tulokset piilotetaan,
                //  ja alkuperäinen lainaustaulu laitetaan näkyviin.
                } else {
                    tulosTaulu.classList.add('piilossa')
                    tulokset.style.display = "none";
                    lainausTaulukko.style.display = "block";
                }
            }
        },
        // Jos tapahtuu virhe, errorfunktio tulostaa konsoliin virhekoodin
        error: (error) => {
            console.log(error)
        },
    })
}
```