# Projektin aloitus

Aloitimme projektin yhteisellä suunnittelulla. Ensimmäisen UI-prototyypin valmistuttua päätimme luoda tarvittavat branchit projektiin ja aloittaa yhdessä venvin ja djangon asennuksella. Sen jälkeen jakauduimme tekemään projektia itsenäisesti omiin brancheihin.

| Projektisuunnittelu | Linkki |
|--- | ---|
| UI-prototyyppi | [Marvel](https://marvelapp.com/prototype/i0e0574/screen/85674304) |
| Projektisuunnitelma | [Word-tiedosto](https://raseko-my.sharepoint.com/:w:/g/personal/44746_edu_raseko_fi/EfniOkP793xHrvPWQVd20icBH_e79VKSTnZPf0sgWO6kYA?e=xbX0YK)|
| Projektin sidosryhmät, SWOT, PESTE, riskianalyysi | [Powerpoint-esitys](https://raseko-my.sharepoint.com/:p:/g/personal/44746_edu_raseko_fi/EXGHTnLveVtMpy2W6k8FKvEBPTrCTce6YB9c0lqJ81zDYQ?e=iZNi4g) |
| Käyttäjäprofiileja ja käyttäjäpolkuja | [Powerpoint-esitys](https://raseko-my.sharepoint.com/:p:/g/personal/44746_edu_raseko_fi/Efv-S8HTD-9Ao3u_b1HhutwBSemyUMQq52tVr7-WWRW4bg?rtime=mLGuukAd2kg) |
| Lisää suunnitelmia ja muistiinpanoja | [GitHub Projects](https://github.com/KaritaLaine/Varastonhallinta/projects/1) |


# WIP Karitan muistiinpanot

## Base

Aloitin luomalla projektin perusrakenteen erilliseen base.html-tiedostoon. `Base`, eli pohja toimii kehyksenä kaikille sovelluksen sivuille. Siinä asetetaan esim. header, sekä footer ja se tarjoaa muokattavan rungon kaikille sivuille. Sen avulla meidän ei tarvitse kopioida samaa koodia uudelleen jokaiselle sivulle.

Esim. jotta header ja footer näkyisi lainaussivulla siten, ettei koodia tarvitse toistaa, olen määrittänyt base.html:n sisälle `block content` headerin ja footerin väliin. Blockit mahdollistavat niiden sisällä olevan datan periytymisen.

```html   
<header> 
    <p> header </p> 
</header>

{% block content %} {% endblock %}

<footer> 
    <p> footer </p> 
</footer>
```

Sitten siirrytään lainaus.html-tiedostoon. Käyttämällä `extends-komentoa` lainaussivu perii base.html:n mallin. Sen jälkeen block content voidaan täyttää tiedolla, jota halutaan headerin ja footerin sisään.

```html   
{% extends "base.html" %}
{% block content %}
<body>
    <h1>Etusivu</h1>
</body>
{% endblock %}
```


# Lainaussivu 

## Scroll-ominaisuus
<img src="https://i.imgur.com/ftU0CA0.gif" width="1000">

### HTML & CSS

## Hakuominaisuus

<img src="https://i.imgur.com/6Gf1bfu.gif" width="1000">

### Näkymät ja linkkaaminen

### HTML

### JavaScript