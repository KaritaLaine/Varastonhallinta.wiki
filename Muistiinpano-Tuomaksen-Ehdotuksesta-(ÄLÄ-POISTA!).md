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