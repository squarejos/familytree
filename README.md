# Družinsko drevo

Preprosto orodje za risanje družinskega drevesa iz Excelove datoteke.
Podatke vpišeš v `.xlsx`, spletna stran ti iz njih nariše drevo in ga lahko shraniš kot PDF.

**Spletna stran:** https://squarejos.github.io/familytree/

## Kako se uporablja

1. S strani prenesi **prazno predlogo** `Druzinsko_drevo_predloga.xlsx`.
2. Izpolni list **Podatki** (navodila so na listu *Navodila* v isti datoteki):
   - `Ime`, `Priimek`
   - `Vloga` – `otrok od` ali `partner od` (prvi prednik pusti prazno)
   - `Od koga` – izbereš iz spustnega seznama
   - `Datum rojstva`, `Datum smrti` – kakor koli: `1950`, `3.1950`, `1.1.1950`
   - `Kraj bivanja`, `Opombe`
   - `Generacija (auto)` se izračuna sama – **ne piši vanjo**
3. Na strani klikni **Odpri Excel datoteko** in izberi svojo datoteko.
4. Drevo shraniš prek **Natisni / PDF**. Ime datoteke PDF je enako imenu tvoje `.xlsx` datoteke.

## Zasebnost

Datoteka se prebere in nariše **v tvojem brskalniku**. Nič se ne naloži na strežnik.
Stran lahko preneseš (gumb *Ta stran (.html)*) in jo uporabljaš brez internetne povezave –
je ena sama datoteka brez zunanjih knjižnic.

## Vsebina repozitorija

| Pot | Kaj je |
|---|---|
| `docs/index.html` | spletna stran = celoten pregledovalnik (brati zna `.xlsx` sam, brez knjižnic) |
| `docs/Druzinsko_drevo_predloga.xlsx` | prazna predloga za vnos |
| `primer/Podatki_Test-13.xlsx` | izpolnjen primer (37 oseb, 6 generacij) |

Stran gostuje GitHub Pages iz mape `docs/`.

## Opombe za razvoj

- Delovni zvezek je grajen z **neposrednim urejanjem XML**, ne z openpyxl.
  Odpiranje in shranjevanje v LibreOffice Calc ga lahko prepiše (pogojno oblikovanje,
  besedilni format datumov, spustni seznam). Za urejanje uporabljaj MS Excel.
- Stolpec `Generacija (auto)` uporablja formulo, ki sama ugotovi svojo vrstico
  (`INDEX(...,ROW())`), da razvrščanje in filtriranje ne premešata generacij.
- Generacije se v pregledovalniku **računajo znova** iz stolpcev `Vloga`/`Od koga`;
  stolpec `Generacija` se pri risanju ne upošteva.
