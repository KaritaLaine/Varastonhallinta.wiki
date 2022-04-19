# Hyvä tietää..
Muistiinpanoja asioista, jotka ovat auttaneet minua projektin ohessa.

## CSS ja HTML
### Yhdistäminen CSS-tiedostoon
`Load static` lataa staattiset tiedostot, mitkä voivat olla esim. kuvia, JavaScript- tai CSS-tiedostoja. Sen avulla voidaan linkata esim. CSS-tiedosto html-tiedostoon.

```html  
<head>
    {% load static %}
    <link rel="stylesheet" href="{% static 'base.css'%}"> 
</head>   
```

### Flexboksit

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


### Wrapper
Wrapper on vähän niinkuin pussi, jonka sisälle kaikki elementit tulevat. Wrappereillä voi helposti esim. keskittää tai tasata sen sisällä olevia elementtejä. Alla olevassa esimerkissä oleva wrapper lisätään base.html-tiedostoon block contentin ympärille, jotta voidaan helposti optimoida sivun kokoa ja muita yleisiä asetuksia CSS:n puolella. 

```html 
<div class="wrapper">
    {%block content%} {%endblock content%}
</div>
```