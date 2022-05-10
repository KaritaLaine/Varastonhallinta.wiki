# PROTO

Tässä pieni proto versiosta jossa voi olla monta samaa tuotetta, ja lainassa & koululla olevista tuotteista voi molemmista pitää kirjaa. **VASTA PROTO, EI TÄYDELLINEN!**

## models.py

```python
class Tuote(models.Model):
    viivakoodi = models.CharField(max_length=30)
    nimike = models.CharField(max_length=100)
    valmistaja = models.CharField(max_length=100, null=True, blank=True)
    kappalemaara = models.PositiveIntegerField(
        validators=[MinValueValidator(1)],
        default=1, verbose_name="kappalemäärä")
    kappalemaara_lainassa = models.PositiveIntegerField(default=0, verbose_name="kappalemäärä lainassa")
    tuotekuva = models.ImageField(upload_to="tuotekuvat", default="default.png", null=True, blank=True)
    tuoteryhma = models.ForeignKey(Tuoteryhma, on_delete=models.RESTRICT)
    hankintapaikka = models.CharField(max_length=100, null=True, blank=True)
    hankintapaiva = models.DateField(null=True, blank=True, verbose_name="hankintapäivä")
    hankintahinta = models.DecimalField(
        validators=[MinValueValidator(0)], decimal_places=2,
        max_digits=8, null=True, blank=True)
    laskun_numero = models.IntegerField(null=True, blank=True)
    kustannuspaikka = models.CharField(max_length=30, null=True, blank=True)
    takuuaika = models.DateField(null=True, blank=True, verbose_name="takuun päättymispäivä")

    def validoi_kappalemaarat(self):
        if self.kappalemaara_lainassa > self.kappalemaara:
            raise ValidationError("Varastossa ei ole tarpeeksi tätä tuotetta lainausta varten!")

    def save(self, *args, **kwargs):
        self.validoi_kappalemaarat()
        return super().save(*args, **kwargs)

    class Meta:
        verbose_name_plural = "Tuotteet"

    def __str__(self):
        return self.nimike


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
    arkistotunnus = models.CharField(max_length=50, null=True, blank=True)
    varasto = models.ForeignKey(Varasto, on_delete=models.RESTRICT)
    aikaleima = models.DateField(auto_now_add=True)
    asiakas = models.ForeignKey(Henkilo, related_name="asiakas", on_delete=models.RESTRICT, null=True, blank=True)
    varastonhoitaja = models.ForeignKey(Henkilo, related_name="varastonhoitaja", on_delete=models.RESTRICT)
    palautuspaiva = models.DateField(
        verbose_name="palautuspäivä",
        help_text="Päivä jona tuote tulisi viimeistään palauttaa", null=True, blank=True)
    palautettu = models.BooleanField(null=True, blank=True)

    class Meta:
        verbose_name_plural = "Varastotapahtumat"

    def __str__(self):
        if self.tyyppi == 'lainaus':
            return f'"{self.asiakas}" lainasi tuotteen "{self.tuote}" päivämäärällä {self.aikaleima.strftime("%d.%m.%Y")}'
        elif self.tyyppi == 'palautus':
            return f'"{self.asiakas}" palautti tuotteen "{self.tuote}" päivämäärällä {self.aikaleima.strftime("%d.%m.%Y")}'
        elif self.tyyppi == 'poistot':
            return f'"{self.varastonhoitaja}" poisti tuotteen "{self.tuote}" päivämäärällä {self.aikaleima.strftime("%d.%m.%Y")}'
        else:
            return f'"{self.varastonhoitaja}" lisäsi tuotteen "{self.tuote}" päivämäärällä {self.aikaleima.strftime("%d.%m.%Y")}'
```

## forms.py

```python
class LainaaTuoteForm(forms.ModelForm):
    def __init__(self, *args, **kwargs):
        super(LainaaTuoteForm, self).__init__(*args, **kwargs)

        self.fields['asiakas'].required = True
        self.fields['palautuspaiva'].required = True

        self.fields['tuote'].disabled = True
        self.fields['arkistotunnus'].disabled = True

        self.piilota_label = ('tyyppi', 'varastonhoitaja', 'varasto',)
        for field in self.piilota_label:
            self.fields[field].label = ''

    class Meta:
        model = Varastotapahtuma
        fields = '__all__'
        widgets = {
            'tyyppi': forms.HiddenInput(),
            'varastonhoitaja': forms.HiddenInput(),
            'varasto': forms.HiddenInput(),
            'palautuspaiva' : forms.DateInput(format=('%Y-%m-%d'), attrs={'type' : 'date'}),
        }

    def clean_maara(self):
        maara = self.cleaned_data['maara']
        if maara <= 0:
            raise forms.ValidationError('Tämän arvon on oltava vähintään 1!')
        return maara


class PalautaTuoteForm(forms.ModelForm):
    def __init__(self, *args, **kwargs):
        super(PalautaTuoteForm, self).__init__(*args, **kwargs)

        self.fields['tuote'].disabled = True
        self.fields['arkistotunnus'].disabled = True

        self.piilota_label = ('tyyppi', 'varastonhoitaja', 'varasto', 'palautuspaiva',)
        for field in self.piilota_label:
            self.fields[field].label = ''

    class Meta:
        model = Varastotapahtuma
        fields = '__all__'
        widgets = {
            'tyyppi': forms.HiddenInput(),
            'varastonhoitaja': forms.HiddenInput(),
            'varasto': forms.HiddenInput(),
            'palautuspaiva' : forms.HiddenInput(),
        }
```

## views.py

```python
class LainaaTuoteView(VarastonhoitajatUserMixin, CreateView):
    model = Varastotapahtuma
    form_class = LainaaTuoteForm
    template_name = 'suorita-lainaus.html'
    success_url = '/lainaus/'

    def get_initial(self):
        varastonhoitaja = self.request.user
        tuote = get_object_or_404(Tuote, pk=self.kwargs.get('pk'))
        varasto = Varasto.objects.get(nimi="Lainassa")
        return {
            'tyyppi' : 'lainaus',
            'tuote' : tuote,
            'maara' : 1,
            'varasto' : varasto,
            'arkistotunnus' : "Arkistotunnus Tähän!",
            'varastonhoitaja' : varastonhoitaja,
        }

    def form_valid(self, form):
        try:
            tuote = get_object_or_404(Tuote, pk=self.kwargs.get('pk'))
            maara = form.cleaned_data['maara']
            tuote.kappalemaara_lainassa += maara
            tuote.save()
            messages.success(self.request, f'Lainaus tehty!')
            return super().form_valid(form)
        except ValidationError:
            messages.error(self.request, f'Varastossa ei ole tarpeeksi tätä tuotetta lainausta varten!')
            return self.render_to_response(self.get_context_data(form=form))


class PalautaTuoteView(VarastonhoitajatUserMixin, CreateView):
    model = Varastotapahtuma
    form_class = PalautaTuoteForm
    template_name = 'suorita-palautus.html'
    success_url = '/lainaus/'

    def get_initial(self):
        varastonhoitaja = self.request.user
        tuote = get_object_or_404(Tuote, pk=self.kwargs.get('pk'))
        varasto = Varasto.objects.get(nimi="Koululla")
        return {
            'tyyppi' : 'palautus',
            'tuote' : tuote,
            'maara' : 1,
            'varasto' : varasto,
            'arkistotunnus' : "Arkistotunnus Tähän!",
            'varastonhoitaja' : varastonhoitaja,
        }

    def form_valid(self, form):
        tuote = get_object_or_404(Tuote, pk=self.kwargs.get('pk'))
        maara = form.cleaned_data['maara']
        tuote.kappalemaara_lainassa -= maara
        tuote.save()
        messages.success(self.request, f'Palautus tehty!')
        return super().form_valid(form)
```