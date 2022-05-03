# Tuotetiedot Kahdessa Erillisessä Modelissa

Tuomaksen ehdotuksessa Tuote model ja yksittäinen tuote olisivat erillisissä modeleissa...

**TUTKITAAN TARKEMMIN EHKÄ MYÖHEMMIN, MUTTA KOKEILLAAN YHDELLÄ "Tuote" MODELILLA ENSIN!**

```python
# Django models.py
class TuoteNimike(models.Model):
    # SIIRRÄ FORMIN PUOLELLE
    # def hankintapaiva_validaattori(arvo):
    #     if arvo > datetime.date.today():
    #         raise ValidationError("Hankintapäivä ei voi olla tulevaisuudessa")
    #     return arvo

    nimi = models.CharField(max_length=100)
    valmistaja = models.CharField(max_length=100, null=True, blank=True)
    tuotekuva = models.ImageField(upload_to="tuotekuvat", null=True, blank=True)
    tuoteryhma = models.ForeignKey(Tuoteryhma, on_delete=models.RESTRICT)

    class Meta:
        verbose_name_plural = "Tuotteet"

    def __str__(self):
        return self.nimike


class Tuote(models.Model):
    nimike = models.ForeignKey(TuoteNimike, on_delete=models.RESTRICT)
    viivakoodi = models.CharField(max_length=30)
    # kappalemaara = models.PositiveIntegerField(
    #     validators=[MinValueValidator(1)], default=1,
    #     verbose_name="kappalemäärä", help_text="Omistusten kokonaismäärä")
    hankintapaikka = models.CharField(max_length=100, null=True, blank=True)
    hankintapaiva = models.DateField(null=True, blank=True, verbose_name="hankintapäivä")
    hankintahinta = models.DecimalField(validators=[MinValueValidator(0)], decimal_places=2, max_digits=8, null=True, blank=True)
    laskun_numero = models.IntegerField(null=True, blank=True)
    kustannuspaikka = models.CharField(max_length=30, null=True, blank=True)
    takuuaika = models.DateField(null=True, blank=True, verbose_name="takuun päättymispäivä")
```

## TOINEN PUOLISKO

```python
class Varastotapahtuma(models.Model):
    tyyppi = models.CharField(max_length=10, choices=[
        ('lainaus', 'Lainaus'),
        ('palautus', 'Palautus'),
        ('poistot', 'Poistot'),
        ('lisays', 'Lisäys'),
        ])
    tuote = models.ForeignKey(Tuote, on_delete=models.RESTRICT)
    maara = models.IntegerField(
        verbose_name="määrä",
        help_text="Lainauksille ja poistoille negatiivinen, lisäyksille ja palautuksille positiivinen")
    arkistotunnus = models.CharField(max_length=50)
    varasto = models.ForeignKey(Varasto, on_delete=models.RESTRICT)
    aikaleima = models.DateField(default=datetime.date.today) # mielummin ehkä -> auto_now=True
    asiakas = models.ForeignKey(Henkilo, related_name="asiakas", on_delete=models.RESTRICT)
    varastonhoitaja = models.ForeignKey(Henkilo, related_name="varastonhoitaja", on_delete=models.RESTRICT)

    class Meta:
        verbose_name_plural = "Varastotapahtumat"

    def __str__(self):
        if self.tyyppi == 'lainaus':
            return f"{self.asiakas} lainasi tuotteen {self.tuote}"
        elif self.tyyppi == 'palautus':
            return f"{self.asiakas} palautti tuotteen {self.tuote}"
        elif self.tyyppi == 'poistot':
            return f"{self.varastonhoitaja} poisti tuotteen {self.tuote}"
        else:
            return f"{self.varastonhoitaja} lisäsi tuotteen {self.tuote}"


class Lainaus(models.Model):
    tuote = models.ForeignKey(Tuote, on_delete=models.RESTRICT)
    lainaaja = models.ForeignKey(Henkilo, on_delete=models.RESTRICT)
    lainaustapahtuma = models.ForeignKey(Varastotapahtuma, on_delete=models.RESTRICT)
    palautuspaiva = models.DateField(
        verbose_name="palautuspäivä",
        help_text="Päivä jona tuote tulisi viimeistään palauttaa")
```