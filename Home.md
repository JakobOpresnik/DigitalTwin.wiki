# DOMAČA STRAN

## Projektne specifikacije

### 1. Opredelitev namena študentskega projekta

> Namen študentskega projekta Digitalni dvojček je, da se študentje temeljito seznanimo s konceptom projektnega oz. timskega dela na področju razvoja programskih rešitev. 
> Poleg enakomerne razdelitve dela med člane ekipe in medsebojnega sodelovanja tekom razvoja, smo se naučili uporabljati tudi orodja, ki nam olajšajo postopen razvoj znotraj ekipe - torej dodeljevanje nalog in podnalog v orodju Jira, ter določanje internih rokov teh nalog. 
> Za usklajen razvoj pa smo se seznanili z uporabo tehnologije Git za verzioniranje kode.


### 2. Opis rešitve

> Naša ekipa se je pri razvoju digitalnega dvojčka osredotočila na kolesarstvo in vse, kar je v mestu Maribor z njim povezano.


### 3. Namen aplikacije

> Namen naše aplikacije je to, da uporabnikom omogoča hiter pregled lokacij povezanih s kolesarstvom na zemljevidu Maribora, pa tudi filtriranje teh lokacij, za lažji pregled. Z vizualizacijo podatkov v obliki grafov in tortnega diagrama uporabnikom omogoča pregled nad podrobnostmi posameznih lokacij, za katere se zanimajo.


### 4. Predvideni uporabniki

> Naša rešitev je namenjena kolesarejem v mestu Maribor in komurkoli, ki si želi v Mariboru olajšati pregled nad informacijami o kolesarskih postajališčih in ostalih lokacijah.


### 5. Predvidena uporaba in ključne funkcionalnosti

> Uporabnik se mora najprej registrirati, po uspešni registraciji računa pa še prijaviti, da lahko začne uporabljati našo rešitev.
> Na začetni strani aplikacije se uporabniku prikaže zemljevid mesta Maribor in na desni strani se nahaja filter z imeni kolesarskih lokacij, pri čemer lahko le-te s klikom na potrditveno polje filtrira po svoji volji.
>
> V navigacijski vrstici se poleg zemljevida nahaja še stran z grafi, kjer si uporabnik lahko ogleda trenutno zasedenost vsakega posameznega postajališča MBajk. Na naslednji strani pa imamo prikazan tudi tortni diagram, pri katerem smo združili lokacije na istih ulicah in tako za vsako ulico podamo skupne podatke za vse lokacije znotraj te ulice.
>
> Dodali smo tudi administrativni vmesnik, pri katerem lahko uporabnik, ki mora biti označen kot administrator (skrbnik), upravlja s podatki lokacij v sami podatkovni bazi.


### 6. Pregled po predmetih semestra

> V sklopu predmeta <u>**Spletno programiranje**</u> smo ustvarili spletno aplikacijo, na kateri smo na zemljevidu mesta s pomočjo filtrov prikazovali različne lokacije povezane s kolesarstvom (MBajk izposojališča, kolesarnice, stojala za kolesa, kolesarske steze ipd.), poleg tega smo vključili tudi grafični prikaz statistike teh postajališč v obliki grafov in tortnega diagrama. 
>
> V sklopu predmeta <u>**Principi programskih jezikov**</u> smo vzpostavili podatkovno bazo za hranjenje podatkov o lokacijah, ter jih iz spletnega API-ja in drugih obstoječih datotek, ki smo jih našli na spletu, pridobili, pretvorili v naš specifičen format, ter jih shranili v bazo.
>
> Pri predmetu <u>**Sistemska administracija**</u> smo našo spletno aplikacijo namestili na spletno storitev Heroku, pri čemer gostitelj naše aplikacije ni bila več naša naprava (kot do sedaj), temveč je zdaj imela unikaten URL naslov znotraj storitve Heroku.
>
> Za konec pa smo pri predmetu <u>**Prevajanje programskih jezikov**</u> izdelali še lasten domensko specifičen jezik za opis mesta in naših poudarjenih lokacij, ki nam vrne lokacije v GeoJSON formatu, ki je primeren za izris lokacij na zemljevid. Jezik nam bo načeloma prišel prav šele naslednji semester, ko bomo z njegovo pomočjo morali mesto izrisati.
>
> Kot že prej rečemo pa smo celoten razvoj organizirali, usklajevali in spremljali s pomočjo orodij GitHub in Jira, kot je bilo to zahtevano pri predmetu <u>**Projektni praktikum**</u>.


### 7. Domneve in odvisnosti

> Za uporabo naše rešitve bo uporabnik seveda potreboval namizni računalnik ali prenosnik ter dostop do internetne povezave in poljubnega spletnega brskalnika.
>
> Aplikacija temelji na spletnem API-ju uradne spletne strani MBajk, torej bi lahko izpad na njihovi strani povzročil težave s prikazom najnovejših podatkov o lokacijah tudi na naši spletni strani.


### 8. Cilj aplikacije

> Omogočiti intuitiven, vizualen pregled nad kolesarskimi lokacijami in njihovo podrobnejšo statistiko.