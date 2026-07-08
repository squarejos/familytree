# Družinsko drevo / Family tree

Preprosto orodje za risanje družinskega drevesa iz Excelove datoteke.
Podatke vpišeš v `.xlsx`, spletna stran ti iz njih nariše drevo in ga lahko shraniš kot PDF.

**Spletna stran:** https://squarejos.github.io/familytree/

Stran je dvojezična – gumb **English / Slovenščina** v orodni vrstici preklopi jezik.
Izbira se zapomni. Jezik podatkov v Excelu se s tem ne spremeni.

---

## Kako se uporablja

1. S strani prenesi **prazno predlogo** `Druzinsko_drevo_predloga.xlsx`
   (ali **testni primer**, če hočeš najprej videti, kako izgleda).
2. Izpolni list **Podatki** (navodila so na listu *Navodila* v isti datoteki):
   - `Ime`, `Priimek`
   - `Vloga` – `otrok od` ali `partner od` (prvi prednik pusti prazno)
   - `Od koga` – izbereš iz spustnega seznama
   - `Datum rojstva`, `Datum smrti` – kakor koli: `1950`, `3.1950`, `1.1.1950`
   - `Kraj bivanja`, `Opombe` (opombe se pokažejo, ko se z miško ustaviš nad osebo)
   - `Generacija (auto)` se izračuna sama – **ne piši vanjo**
3. Na strani klikni **Odpri Excel datoteko** in izberi svojo datoteko.
4. Drevo shraniš prek **Natisni / PDF**. Ime datoteke PDF je enako imenu tvoje `.xlsx` datoteke.

Otroci so v vsaki generaciji razvrščeni **po starosti**, od najstarejšega levo
proti najmlajšemu desno. Osebe brez datuma rojstva pridejo na konec.

## Zasebnost

Datoteka se prebere in nariše **v tvojem brskalniku**. Nič se ne naloži na strežnik.
Stran lahko preneseš (gumb *Ta stran (.html)*) in jo uporabljaš brez internetne povezave –
je ena sama datoteka brez zunanjih knjižnic.

> Prenesena stran deluje samostojno, gumba za prenos predloge in primera pa v njej
> ne delujeta – kažeta na relativni poti, ki ju na disku ni. Predlogo si prenesi posebej.

## Vsebina repozitorija

| Pot | Kaj je |
|---|---|
| `docs/index.html` | spletna stran = celoten pregledovalnik (bere `.xlsx` sam, brez knjižnic) |
| `docs/Druzinsko_drevo_predloga.xlsx` | prazna predloga za vnos |
| `docs/Testni primer.xlsx` | izpolnjen primer (26 oseb, 5 generacij) |

Stran gostuje GitHub Pages iz mape `docs/`. Vse, kar mora biti dostopno na spletu,
mora ležati v `docs/` – karkoli zunaj te mape je v repozitoriju, na strani pa vrne 404.

## Opombe za razvoj

- Delovni zvezek je grajen z **neposrednim urejanjem XML**, ne z openpyxl.
  Odpiranje in shranjevanje v LibreOffice Calc ga lahko prepiše (pogojno oblikovanje,
  besedilni format datumov, spustni seznam). Za urejanje uporabljaj MS Excel.
- Stolpec `Generacija (auto)` uporablja formulo, ki sama ugotovi svojo vrstico
  (`INDEX(...,ROW())`), da razvrščanje in filtriranje ne premešata generacij.
  Preizkušeno v MS Excel na Windows.
- Generacije se v pregledovalniku **računajo znova** iz stolpcev `Vloga`/`Od koga`;
  stolpec `Generacija` se pri risanju ne upošteva.
- Stolpci se iščejo **po imenu glave**, ne po zaporedni številki, zato je vseeno,
  kje v tabeli stoji stolpec `Generacija`. Prepoznajo se tudi angleška imena glav
  (`Name`, `Surname`, `Role`, `Birth date`, …) in angleški vlogi `child of` / `partner of`.
- Otrok, vpisan pod partnerja (npr. »otrok od« matere, ki je vpisana kot partnerka),
  se samodejno poveže na krvno linijo. V testnem primeru to preizkuša *Vid Novak*.
