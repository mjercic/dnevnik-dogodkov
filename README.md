# Dnevnik dogodkov – vaja A: Beri, zaženi, spremeni

Repozitorij za vajo A pri predmetu **Spletno programiranje (SP)**, Alma Mater Europaea, 2026/27. Aplikacija je ista kot v predavanjih, le da so v `script.js` **tri napake**.

Vse delate v brskalniku: na GitHubu (spletni vmesnik) in v DevTools (F12). Ničesar ni treba nameščati.

## 1. Pripravite svojo kopijo

1. Prijavite se v GitHub in zgoraj desno kliknite **Fork** > **Create fork**. Repozitorij je zdaj na vašem računu.
2. V svojem repozitoriju: **Settings > Pages**, Source: *Deploy from a branch*, Branch: `main`, mapa `/ (root)`, **Save**.
3. Po minuti ali dveh je aplikacija na naslovu `https://<vaše-uporabniško-ime>.github.io/dnevnik-dogodkov/`. Odprite jo v Chromu in pritisnite F12.

Datoteko urejate tako, da jo na GitHubu odprete in kliknete ikono svinčnika. Ko končate, spodaj napišete sporočilo in kliknete **Commit changes**. Vsak commit je ena shranjena sprememba. Objavljena stran se posodobi v minuti ali dveh.

## 2. Najdite in popravite tri napake

| Napaka | Kaj opazite |
| --- | --- |
| 1 | Seznam se ne prikaže, v Console je rdeče sporočilo. |
| 2 | Dodate dogodek in osvežite stran (F5): dogodka ni več, v Console je napaka. Poglejte tudi Application > Local storage. |
| 3 | Dogodki niso urejeni po datumu, čeprav bi morali biti. |

Vsako napako popravite v **svojem commitu**. Sporočilo pove, kaj ste popravili, na primer »Popravi selektor seznama«.

Pomagajo vam: sporočilo v Console (klik na ime datoteke in vrstico), prelomna točka v Sources, Application > Local storage in komentarji v kodi. AI smete uporabiti, vendar morate vsak popravek razumeti in razložiti.

## 3. Dodajte polje »lokacija«

Dogodek naj ima poleg naziva in datuma tudi lokacijo (na primer »Maribor« ali »spletno«):

- polje z oznako `label` v obrazcu (`index.html`),
- lokacija se shrani skupaj z dogodkom (`script.js`),
- lokacija se izpiše v seznamu.

Preverite: dodate dogodek z lokacijo, osvežite stran, lokacija ostane.

## 4. Zapišite, kaj ste naredili

Tukaj v README (ikona svinčnika) izpolnite tabelo:

| Napaka | Vzrok | Popravek | Kako sem preveril |
| --- | --- | --- | --- |
| 1 | napačen DOM selektor | predpona selektorja (sigil) ".seznam" (class) → "#seznam" (ID) | DevTools Console: brez TypeError na seznam.replaceChildren() |
| 2 | manjkajoč JSON.stringify(dogodki) v shrani(), zaradi česar se je v localStorage shranil "[object Object]" namesto veljavnega JSON-a | poziv JSON.stringify(dogodki) | dodajanje dogodkov je pričelo delovati |
| 3 | seznam dogodkov se je v funkciji prikazi() sortiral po .naziv namesto .datum atributu | spremenjeno iz dogodek.naziv v dodgodek.datum | dodani dogodki so si pričeli slediti v kronološkem vrstnem redu glede na vnešen datum in ne vrstni red samega vnosa podatkov |

Če ste uporabljali AI, dodajte kratek **dnevnik rabe AI**: datum, orodje, povzetek poziva, kaj ste prevzeli in kako ste preverili.

## 5 Povzetek rabe AI

Celotna konverzacija je potekala **20. 12. 2026**, uporabljeno orodje pa je bil **Gemini** z različnimi modeli (**Helium**, **Neon** in **Carbon**).

### 1. napaka (napačen DOM selektor)

**Poziv:**
- kaj pomeni napaka `script.js:51 Uncaught TypeError: Cannot read properties of null (reading 'replaceChildren') at prikazi (script.js:51:10) at script.js:87:1`

- daj mi namig na kaj naj bom v izvorni kodi pozoren glede te napake

**Odgovor:**
Napaka pomeni, da v vrstici 51 (`seznam.replaceChildren()`) poskušaš poklicati metodo na spremenljivki, katere vrednost je `null` namesto HTML-elementa. Do tega pride, ko brskalnik z ukazom `document.querySelector(...)` na strani ne najde elementa, ki bi ustrezal podanemu selektorju.

Pozoren bodi na vrh datoteke `script.js`, kjer izbiraš DOM-elemente: primerjaj selektor, ki si ga zapisal v `script.js`, z atributom ustreznega elementa v `index.html` (predvsem na razliko med predpono `.` za razred in `#` za ID).

**Kaj se je prevzelo v rešitev:**
V `script.js` sem preveril definicijo spremenljivke `seznam` in zamenjal napačen selektor za razred (`.seznam`) s selektorjem za ID (`#seznam`), v `index.html` je uporabljen `<ul id="seznam">`.

**Kako se je preverilo:**
Stran sem ponovno naložil v brskalniku in v Chrome DevTools (**Console**) preveril, da ni več te napake.

### 2. napaka (`localStorage` in serializacija)

**Poziv:**
- kaj pomeni napaka:
`Uncaught SyntaxError: Unexpected token 'o', "[object Obj"... is not valid JSON (at VM882:1:2)
    at JSON.parse (<anonymous>)
    at nalozi (script.js:23:27)
    at script.js:18:15`

- daj mi namig na kaj naj bom v izvorni kodi pozoren glede te napake

**Odgovor:**
Poglej v DevTools (**Application → Local storage**). Pozoren bodi na to, kaj se dejansko zapiše pod ključem `dogodki-vajaA`: `localStorage` lahko hrani samo besedilo (nize), zato preveri, ali funkcija `shrani()` seznam objektov pred zapisom pretvori v JSON obliko.

**Kaj se je prevzelo v rešitev:**
V **Application → Local storage** sem opazil vrednost `[object Object]` zato sem v funkciji `shrani()` dodal pretvorbo seznama z `JSON.stringify(dogodki)` in pred ponovnim testiranjem počistil pokvarjen stari zapis.

**Kako se je preverilo:**
Dodal sem nov dogodek, osvežil stran (`F5`) in v **Local storage** preveril, da je shranjen veljaven JSON ter da vnos po osvežitvi ostane na seznamu brez napak v konzoli.

### 3. napaka (semantična napaka pri sortiranju)

**Poziv:**
ali je abecedno soritranje enako "varno" tudi za datume v javascript-u

**Odgovor:**
Pri datumih zapisanih v mednarodni obliki ISO (`YYYY-MM-DD`, npr. `2026-12-02` in `2026-12-11`), ki jo vrača `<input type="date">`, je abecedno urejanje z `localeCompare()` varno in se ujema s kronološkim redom.

**Kaj se je prevzelo v rešitev:**
V funkciji `prikazi()` sem spremenil kriterij v `.sort(...)`, da se dogodki namesto po `a.naziv` sortirajo po `a.datum.localeCompare(b.datum)`.

**Kako se je preverilo:**
Vnesel sem več dogodkov z različnimi datumi in potrdil, da se po vsakem vnosu in osvežitvi razvrstijo kronološko (najprej najzgodnejši).


### 4. Zapis: novo/dodatno polje »Lokacija«

**Poziv:**
- za dodatno polje "lokacija":
    - prikaži seznam datotek, ki jih je potrebno popraviti
    - podaj seznam funkcij v script.js, ki jim je potrebno dodati obravnavo novega atributa lokacija

- namig na kaj ne smem pozabiti oz. na katere začetniške napake moram biti pozoren

**Odgovor:**
    Popraviti moraš dve datoteki:
        - `index.html` (dodati `<label>` in `<input>` z `id="lokacija"`) in
        - `script.js`.

    V `script.js` je treba na vrhu dodati referenco na novo DOM-polje, nato pa prilagoditi funkciji `dodajDogodek()` (sprejem in shranjevanje novega atributa v objekt) in `prikazi()` (izpis lokacije v `<span>`), ter klic `dodajDogodek(...)` v poslušalcu za dogodek `submit`.

    Pazi na tri pogoste pasti:
      1. da v `dodajDogodek(...)` ne pozabiš dodati parametra `lokacija`, sicer se bo namesto besedila iz polja lahko ujel globalni HTML-element (`[object HTMLInputElement]`),
      2. da znotraj zanke v `prikazi()` ne deklariraš ponovno že obstoječe spremenljivke `const besedilo`,
      3. da upoštevaš starejše zapise v `localStorage`, ki še nimajo polja `lokacija` (da se ne izpiše `undefined`).
  
**Kaj se je prevzelo v rešitev:**
V `index.html` sem dodal obvezno polje `<input id="lokacija" ...>` z ustrezno oznako `<label for="lokacija">`.

V `script.js` sem dodal `poljeLokacija`, dopolnil `dodajDogodek(naziv, datum, lokacija)`, razširil klic ob `submit` z `poljeLokacija.value.trim()` in v `prikazi()` dodal izpis lokacije s pogojnim preverjanjem (`d.lokacija ? ... : ''`).

**Kako se je preverilo:**
Po brisanju starih testnih zapisov sem dodal nov dogodek z nazivom, datumom in lokacijo, osvežil stran (`F5`) ter preveril, da se lokacija pravilno shrani v **Local storage** in prikaže v seznamu (brez `[object HTMLInputElement]` ali `undefined`).


## 6. Oddaja

V Moodle (naloga »Vaja A«) do **23:59 na dan vaje** oddate povezavo do svojega repozitorija (`https://github.com/<vaše-uporabniško-ime>/dnevnik-dogodkov`). Upošteva se tudi prepozna oddaja. Oddana vaja prinese +0,25 k končni oceni.

Kdor GitHuba res ne more uporabljati, odda ZIP s popravljenimi datotekami in izpolnjeno tabelo.

## Licenca

MIT – glejte `LICENSE`.
