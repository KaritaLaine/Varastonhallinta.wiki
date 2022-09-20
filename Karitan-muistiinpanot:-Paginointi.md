# Paginointi
![paginointi](https://i.imgur.com/nXRqfUz.gif)

## Views
Tehdään tarvittavat importit ja siirrytään muokkaamaan sen sivun näkymää, johon paginointi halutaan.

```python
# Ladataan sivutukseen tarvittavat importit
from django.core.paginator import Paginator
from django.db.models import F

# Lainaussivun näkymä.
def lainattavat(request):
    # Asetetaan paginointi, johon tulee kaikki Tuote-taulun tuotteet, ja
    #    jossa näytetään 20 itemiä per sivu.
    tuotelista = Tuote.objects.all()
    per_page = 20
    paginator = Paginator(tuotteet, per_page)
    # GET-pyyntö, joka pitää kirjaa sivuista.
    sivut = request.GET.get('sivu')
    tuotteet = paginator.get_page(sivut)

    # Context-sanakirja, johon tallennetaan kaikki palautettavat muuttujat.
    context = {
        'tuotelista':tuotteet, 
        'paginator':paginator,
        'sivut': int(sivut),
    }

    # Palautetaan context ja HTML-näkymä.
    return render(request, 'lainattavat.html', context)
```

## HTML
Sitten lisätään paginointi HTML-näkymään.

```html
        <nav>   
            <div id="pagination">
                <!-- Jos tuotelistalla on edellinen sivu, tulostuu nuoli vasemmalle: «. -->
                {% if tuotelista.has_previous %}
                    <a href="?sivu={{ tuotelista.previous_page_number }}"> &laquo</a>
                {% endif %}

                <!-- Käydään läpi ja tulostetaan jokainen sivunumero. -->
                {% for i in paginator.page_range %}
                    <!-- Jos sivu on auki, siihen lisätään is-active-class, 
                         jota kautta sen ulkonäköä voidaan muokata normaalista poikkeavaksi. -->
                    {% if i == sivut %}
                        <a class="is-active" href="?sivu={{ i }}"> {{i}} </a>
                    <!-- Muuten sivunumerot tulostetaan normaalisti. -->
                    {% else %}
                        <a href="?sivu={{ i }}"> {{i}} </a>
                    {% endif %}
                {% endfor %}

                <!-- Jos tuotelistalla on seuraava sivu, tulostuu nuoli oikealle: ». -->
                {% if tuotelista.has_next %}
                    <a href="?sivu={{ tuotelista.next_page_number }}">&raquo</a>
                {% endif %}
            </div>
        </nav>
```