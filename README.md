# Družinsko drevo / Family tree

Preprosto orodje za risanje družinskega drevesa iz Excelove datoteke.
Podatke vpišeš v `.xlsx`, spletna stran ti iz njih nariše drevo in ga lahko shraniš kot PDF.

**Spletna stran:** https://squarejos.github.io/familytree/

Stran je dvojezična – gumb **English / Slovenščina** v orodni vrstici preklopi jezik.
Izbira se zapomni. S preklopom se zamenja tudi to, **katero predlogo in kateri primer**
ponudita gumba za prenos.

---

## Kako se uporablja

1. Na vstopni strani klikni **Prenesi in odpri testni primer** – datoteka se shrani
   na računalnik in se hkrati nariše. Za lasten vnos prenesi **prazno predlogo**
   z dna strani. Dobiš tisto različico, ki ustreza izbranemu jeziku.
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

> Prenesena stran deluje samostojno, gumba za prenos predloge in za testni primer pa
> v njej ne delujeta – kažeta na relativni poti, ki ju na disku ni. Predlogo si prenesi posebej.

## Vsebina repozitorija

| Pot | Kaj je |
|---|---|
| `docs/index.html` | spletna stran = celoten pregledovalnik (bere `.xlsx` sam, brez knjižnic) |
| `docs/Prazna predloga.xlsx` | prazna predloga, slovenska struktura |
| `docs/Testni primer.xlsx` | izpolnjen primer, slovenski (26 oseb, 5 generacij) |
| `docs/Blank template.xlsx` | prazna predloga, angleška struktura |
| `docs/Sample file.xlsx` | izpolnjen primer, angleški |

Za vsak jezik obstaja svoj par datotek, ker je jezikovno odvisna **struktura zvezka**,
ne samo besedilo: imena listov (`Podatki`/`Imena`/`Navodila` proti `Data`/`Names`/`Instructions`),
glave stolpcev, spustni seznam vlog (`otrok od`/`partner od` proti `child of`/`partner of`),
formula za generacijo in pravila pogojnega oblikovanja. Ime datoteke postane naslov drevesa
in ime shranjenega PDF-ja, zato je tudi to prevedeno.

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

- Pregledovalnik prepozna podatkovni list po imenu `Podatki` **ali** `Data`.
- Gumbi za prenos in tiskanje so v nogi strani, gumb za testni primer na vstopni strani.
  Pod 640 px se orodna vrstica in noga preložita v en stolpec (telefon).
