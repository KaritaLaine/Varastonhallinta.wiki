Muistiinpanoja asioista, jotka ovat osottautuneet hyödyllisiksi..

## CSS
### Yhdistäminen CSS-tiedostoon
`Load static` lataa staattiset tiedostot, jotka voivat olla esim. kuvia, JavaScript- tai CSS-tiedostoja. Tässä tapauksessa lisätään CSS-tiedosto html-tiedostoon.

```html  
<head>
    <!-- Ladataan staattiset tiedostot -->
    {% load static %}

    <!-- Yhdistetään html-tiedostoon css-tyylittely -->
    <link rel="stylesheet" href="{% static 'base.css'%}"> 
</head>   
```

### Flexboksit

`Flexboksit` tekevät elementtien asettelusta sivulla helpompaa. Kuva on poimittu [css-tricks](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)-sivulta, jossa on paljon hyviä ohjeita niiden käytöstä.

![flexboksit](https://i.imgur.com/ofVNFvJ.png)

Esimerkki simppelistä header-flexboksista:

![Esimerkkikuva](https://user-images.githubusercontent.com/88830928/187446915-6cd1b8bd-3081-4005-af88-c1b13dc7fb3e.png)

```css 
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

Flexbox luodaan ensin `display`-elementillä, jolla headerille annetaan flex-ominaisuudet. `Justify-content: space-between` tasaa flexin sisällä olevat elementit niin, että niiden väliin jää mahdollisimman paljon tilaa. `Align-items: center` keskittää flexin sisällä olevat elementit.
