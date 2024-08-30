# Tutorial in navodila za testiranje za Slo-handsfree-coding

Hvala vam za sodelovanje pri testiranju mojega izdelka za diplomsko nalogo. Slo-handsfree-coding je priključek za urejevalnik kode VScode, ki govor pretvori v python kodo.

Kot prvo si najprej naložite priključek Slo-handsfree-coding in vsa potrebna orodja pri tem. 
Če imate bash na računalniku priporočam, da si kar lepo naložite raje iz pullrequesta razpoznavalnik, ker un uradni je mal whacky https://github.com/ppisljar/Slovene_ASR_e2e/tree/master
In poženete datoteko start.sh (vrjemte vam bo veliko preglavic prišparal)
uradno bom pa tako rekla:
Navodila za naložitev najdete v dokumentaciji: [Namestitev](../Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02.md) 

Če imate kej časa si malo oglejte dokumentacijo: [Dokumentacija Slo-handsfree-coding](../Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02.md) 

Sedaj pa začnimo z našo vadnico (tutorial). Vse nastavitve, ki jih bom omenjala najdete tako da greste v VScode pod **File > Preferences > Settings** oz uporabite bližnjico `ctrl+,` (ali `cmd+,` na mac) in v iskalnik napišete ime nastavitve. 

Za začetek poskusimo ali vse deluje: 

1. V dockerju poženite najprej razpoznavalnik.
2. Odprite VScode in pritisnite na tipkovnici `shift+presledek` 
    1. Če se pojavi v kotu desno spodi mikrofonček pomeni, da se je priključek uspešno aktiviral.
    2. Če je mikrofon le obrobljen in dobite sporočila o napaki, verjetno snemalnik govora ne deluje. 
    3. Snemalnik je avtomatično nastavljen na sistem za snemanje od python. Priporočam uporabo tega snemalnika. Za delovanje si namestite python knjižnici PyAudio in SpeechRecognition. Če želite uporabiti priložen sistem za snemanje, pojdite v  
    **File > Preferences > Settings** in v iskalnik napišite 
    `slo-handsfree-coding.speechRecorder`, ter nastavite na `serenade`
3. Poskusite reči `nova datoteka` . Morala bi se odpreti nov prazen dokument brez naslova.
Za ustaviti snemanje preprosto recite `nehaj`.
    1. Če dobite sporočilo *Napaka pri povezavi s strežnikom* pomeni, da se priključek ni mogel povezati z razpoznavalnikom. Preverite da razpoznavalnik na dockerju deluje. Če ni napake pri razpoznavalniku pa preverite še v nastavitvah, če je link pravi: 
        1. pojdite na **File > Preferences > Settings**
        2. napišite v iskalnik `slo-handsfree-coding.transcriberLinkTranscribe`in preverite, da so številke po **localhost** iste kot od razpoznavalnika v dockerju.
        3. napišite v iskalnik `slo-handsfree-coding.transcriberLinkHealthCheck`in preverite še tu, da se številki ujemata

Sedaj, ko smo preverili, da vse deluje, poskusimo napisati preprosto funkcijo v Pythonu.
Najprej bomo shranili trenutno odprto datoteko kot python datoteko. Zato da čim bolj minimiziramo uporabo rok, bomo prvo znotraj datoteke narekovali ime in nato uporabili ukaz shrani, da se bo shranilo pod tistim imenom. (Tako tudi malo zvadimo narekovanje 😉)

- Če ste ustavili snemanje ponovno poženite snemanje s pritiskom na ikonco mikrofona v kotu desno spodaj, ali pa pritisnite tipki `shift+space`.
- Če trenutno ni kazalca (cursorja) v odprti datoteki kliknite nanjo.
- Recite `narekuj`. Sedaj ste v načinu narekovanja. To pomeni, da vsako besedo, ki jo boste rekli, bo zapisal na mestu kazalca. Če je rečena beseda ime posebnega znaka, bo najprej pretvoril to besedo v znak. Edine besede, ki bodo zaznane kot ukaz bodo imena za ukaze `STOP` ter `STOP_DICTATING` (`nehaj` in `nehaj narekovanje`). Imena za te ukaze lahko spremenite v nastavitvah pod `slo-handsfree-coding.commandsName`. Odprete jih preprosto tako, da rečete `nastavitve`, medtem ko je poslušanje aktivirano in ste v osnovnem načinu (torej ne v načinu narekovanja). Tam boste našli vse nastavitve za Slo-handsfree-coding. Seznam vseh ukazov in njihovih delovanj je na [](ukazi%20za%20Slo-handsfree-coding%202c2c47b671204f4283765995d2a1cbfc.md)
- Datoteko bomo shranili kot testiranje.py. Pojdite v način narekovanja, če niste več in recite `testiranje`. Na mestu kazalca se vam bo izpisalo `testiranje`.  
Sedaj recite še `pika pe ipsilon`. Izpisalo se vam bo s kakim presledkom preveč in verjetno kako napačno črko.
- Zato da uredimo izpis bomo najprej šli ven iz načina narekovanja. Recite `nehaj narekovanje`
- Sedaj ste ponovno v osnovnem načinu. Spremenite tisto, kar je zapisano v urejevalniku tako, da bo pisalo `testiranje.py`
- Za urediti tisto, kar ste napisali boste najprej morali premakniti kazalec. Za to bomo uporabili ukaz `GO` oz. `pojdi`.
Poskusite reči `pojdi levo`. Kazalec se bo premaknil za besedo ali del besede levo. 
Podobno deluje `pojdi desno`. 
Za premakniti za točno število znakov npr. za 3 znake levo lahko rečete
`pojdi tri znake levo` ali `pojdi tri levo` ali preprosto `pojdi levo levo levo`.
- Za izbrisati en znak pred kazalcem preprosto recite `izbriši`. Za izbrisati več kot en znak boste morali najprej označiti tisto kar želite izbrisati. Če rečete `označi` ali `označi več` se bo aktivrial od VScode *smart selection*, ki označi po logičnih enotah (najprej del besede, nato celotno besedo, nato celotno vrstico, nato npr. celotno funkcijo itd.). Za označiti manj recite `označi manj`. Lahko tudi označite bolj specifično tako da rečete označi od <p1> do <p2>, 
kjer so <p1> in <p2> parametri za ukaz za premikanje (npr. `označi od tri levo do desno` bo najprej premaknilo kazalec za 3 levo in od tam označilo za en znak desno,
`označi od vrstica dva dva znak pet do vrstica dva tri znak ena nič` bo označilo od 22. vrstice 5. stolpec do 23. vrstice 10. stolpec).
Ko imate označeno, tisto kar želite izbrisati preprosto recite `izbriši`
- Za razveljaviti zadnje dejanje recite `nazaj` (isto kot ctrl+z) za ponovno uveljaviti pa `naprej`. 
Za kopirati označeno `kopiraj` (ctrl+c), za prilepiti `prilepi` (ctrl+v), 
za izrezati `izreži` (ctrl+x)
- Za dodajanje ne da greste v način narekovanja uporabite ukaz `dodaj` oz. `ADD`
(npr. `dodaj primer` bo zapisalo `primer`. POZOR: z razliko od načina narekovanja bo `ADD` dodal presledek na začetku, če zazna, da je nek znak pred kazalcem.
- Ko vam uspe urediti, da bo pisalo `testiranje.py` recite `shrani` za shraniti datoteko. Pojavilo se vam bo okence, za shranjevanje. Izberite poljubno lokacijo, kjer želite shraniti, preverite, da je končnica datoteke .py in shranite.

Sedaj se lahko spravimo pisanja kode. Napišimo funkcijo za računanje n! (https://sl.wikipedia.org/wiki/Fakulteta_(funkcija)).
Izbrišimo najprej kar smo napisali v dokumentu. Recite `označi vse`, počakajte, da je v urejevalniku celotno besedilo označeno, in recite `izbriši`.
Sedaj imamo prazno python datoteko yay :D Zdaj pa veselo na delo.

- Recite `nova funkcija fakulteta parameter en`. Dobili boste

```python
def fakulteta(en):
    # Function definition
    pass
```

Vam ni všeč ime parametra? Recite `pojdi parameter` in bo kazalec skočil do parametra. Spremenite ga poljubno kot znate. 

Ampak a ne bi blo fajn če bi lahko parameter poimenoval preprosto n? Ja res bi bilo a kaj čmo ko pa razpoznavalnik ne zna dobro razločiti če rečeš n… Ne skrbeti imamo kar dve rešitvi!

1. **Uporabimo način črkovanja**! Kaj je to me sprašuješ? No se spomniš načina narekovanja? Podobno je to način, ki ga rabiš aktivirati. Reci `črkuj` in boš v načinu črkovanja, kjer za vsako besedo, ki rečeš bo napisal le prvo črko. Torej če hočeš napisat sam `n` lahko rečeš `nosorog` in bo izpisalo `n`. Za končati način črkovanja preprosto recite `nehaj črkovati` ali `nehaj narekovati`.
2. **Izkoristimo nastavitve imen za posebne znake**: ja no a zdej bomo pa mogl v nastavitve… ja mi je žal mi ni uspelo še implementirat, da bi se dalo narekovati nastavitve, tako da jih bo treba kar na roko pisat…(to govorim za verzijo 1.0.0.0 alfa tko da mogoce bo ze implementiran - poglej za vec info v dokumentacijo alpa seznam vseh ukazov - povezava v dokumentaciji)
OK kako to deluje je: recite `nastavitve`, in poskrolajte dokler ne pridete do `slo-handsfree-coding.specialCharactersName` (ni tezko najdt k je tabelca z ogromn razlicnih znakov kokr ! “ # itd). V to tabelco dodajte novo vrednost: na desni napisete `n` na levi pa poljubno ime k hocte da ma npr. `en` (pri tem pazite, da je ime vse z malo napisano). Sedaj boste lahko napisali `n` tako kot bi `!` torej da rečeš `dodaj en` ali pa greste v način narekovanja in rečete `en`.

Sedaj mamo funkcijo fakulteta s parametrom n, ki nič ne naredi. Dodajmo še celotno funkcionalnost: napišimo rekurzivno funkcijo za izračun fakultete. 
Najprej napišimo ustavitveni pogoj. 

- Pojdite v vrstico kjer piše `pass` (recite npr. `pojdi vrstica štiri`).
- Recite  `novi če`.
- Če vas moti komentar in pass od funkcije, recite `označi od vrstica tri začetek do dol konec`, počakajte da označi te dve vrstici in recite `izbriši`. Z ukazom `pojdi` oz. `GO` se premaknite do `condition` in recite `označi`.
- Sedaj recite `dodaj en dvojni enačaj nič` (namesto en recite ime parametra, ki ste izbrali, če ste izbrali kaj drugega).
- Pojdite sedaj do pass znotraj if stavka in recite `označi` , nato `dodaj vrni ena`.
- Z uporabo ukazov označi in izbriši lahko poskusite odstraniti vse komentarje. 
Sedaj bi morali imeti nekaj podobnega temu:

```python
def fakulteta(n):
    if n == 0:
        return 1

```

Sedaj pa še napišimo rekurzivno zvezo.

- premaknite kazalec do konca `return 1`. To lahko storite tako da rečete npr. `pojdi konec dokumenta`.
- recite `novi sicer`
- izbrišimo tisti komentar in pass. Preverite, da ste na koncu vrstice s pass in recite `označi od gor začetek`, ter nato `izbriši`.
- sedaj pa dodajmo rekurzivno zvezo `n * fakulteta(n - 1)`.
- Recite `dodaj vrni en krat funkcija fakulteta`.  S tem smo dodali `n * fakulteta()`
- Dodajmo še argumente funkciji. Če kazalec ni v oklepaju od funkcije, recite še `pojdi noter`. Ta ukaz je uporaben za se premakniti znotraj oklepajev ali narekovajev v isti vrstiic. Sedaj recite `dodaj en minus ena`.
Sedaj bi moral vaš dokument izgledati nekaj takega:

```python
def fakulteta(n):
    if n == 0:
        return 1
    else:
        return n * fakulteta(n - 1)
```

Čestitke! Napisali ste vašo prvo funkcijo, ne da bi tipkali!
Poskusimo tudi uporabiti to funkcijo.

- Pojdite do zadnje vrstice funkcije in recite `nova prazna vrstica`
- Pojdite do zadnje ustvarjene vrstice (npr. `pojdi konec dokumenta`)
- Recite `nova spremenljivka vrednost`, nato `označi` za označiti `None`, 
sedaj pa še `dodaj je enako funkcija fakulteta` in nato `dodaj pet`.
- Poskusimo še izpisati vrednost. Recite `novi izpiši`.
- Za premakniti kazalec znotraj oklepaja od `print()` recite `pojdi dol` in nato `pojdi noter`.
- Recite `dodaj vrednost`.
Dobili boste nekaj takega:

```python
def fakulteta(n):
    if n == 0:
        return 1
    else:
        return n * fakulteta(n - 1)

vrednost = fakulteta(5)
print(vrednost)

```

Sedaj pa poskusimo pognati našo kodo. Poskusimo to naresti na dva načina:

1. **z uporabo razhroščevalnika:** če imate naložen microsoftov priključek za Python, recite `začni razhroščevanje`. Pognal se vam bo razhroščevalnik za Python od VScode. 

Če nimate naložen microsoftov priključek za Python pa lahko “na roke” oz. “na glas” poženete kodo
2. **z uporabo ukazov za terminal:**
    1. Priključek zna avtomatično pognati python program, če datoteko trenutno urejate. Preprosto recite `izvedi` in v terminalu se bo pognalo `python3 PATH_DO_KODE_KI_IMATE_ODPRTO_V_UREJEVALNIKU`.
    2. Ta prejšnja metoda deluje le če poganjate python3 kodo brez argumentov. Za bolj splošni način pa lahko naredite tako:
        1. `recite terminal pokaži`. Pokazal se vam bo terminal znotraj VScode.
        2. recite `nova datoteka`. V njo bomo napisali tekst, ki ga želimo pognati v terminalu.
        3. Z znanjem, ki ste ga pridobili do sedaj napišite `cd PATH`in zamenjajte PATH tako, da bo terminal v mapi z našo python skripto. 
        4. Sedaj recite `izvedi`. Celotno besedilo v novem dokumentu se bo prepisalo v terminal in izvedlo.
        5. Sedaj v novo vrstico v dokumentu narekujte še `python3 testiranje.py` (oz. ukaz, ki bo izvedel skripto v testiranje.py)
        6. Tokrat pa označite vrstico, kjer piše `python3 testiranje.py` in recite `izvedi označeno`.

Za skriti terminal preprosto recite `terminal skrij`.

Če vam program v terminalu izpiše120, ste uspešno zaključili tutorial.
Če vas zanima delovanje še drugih ukazov si lahko ogledate [](ukazi%20za%20Slo-handsfree-coding%202c2c47b671204f4283765995d2a1cbfc.md), več informacij o samem programu pa tudi na [Dokumentacija Slo-handsfree-coding](../Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02.md) ter https://github.com/SninaH/slo-handfree-coding 

## Še nekaj uporabnih ukazov

V pomoč pri pisanju kode vam bo lahko tudi ukaz `zamakni` oz. `SHIFT`, ki označeno besedilo zamakne desno.

Za zamakniti levo uporabite `zamakni levo` oz. `SHIFT_LEFTS`.

Če imate naložen Github Copilot, lahko za sprejemanje predlogov (inline suggestions) uporabite ukaz `predlog sprejmi` oz. `SUGGESTION` `ACCEPT`.

Ukaz `pojdi` oz. `GO` ima kot možen parameter tudi `definicija`/`DEFINITION` in `parameter`/`PARAMETER`. 
Ukaz `pojdi na definicijo` bo skočil na definicijo od python elementa na katerem je kazalec (če je kazalec npr. med f in a od fakulteta(5), bo kazalec skočil na definicijo funkcije fakulteta). Za skočiti nazaj recite `pojdi nazaj`. 
Če uporabite ukaz `pojdi na parameter` medtem ko ste znotraj definicije neke funkcije, bo premaknil kazalec na konec zadnje definicije parametra te funkcije. Podobno deluje ukaz `novi parameter` in `novi parameter <ime parametra>`.

Večina konstrukcij v pythonu se lahko doda z ukazom `dodaj` ali `novi`. Poglejte si v [seznamu ukazov](ukazi%20za%20Slo-handsfree-coding%202c2c47b671204f4283765995d2a1cbfc.md). Pri iskanju ukazov v seznamu si lahko pomagate, če pritisnete na ikonco filter desno zgoraj (izgleda kot nekaj vodoravnih črtic) in filtrirate po imenih žetonov.

# Naloga

Sedaj ko ste se malo spoznali s programiranjem z govorom, poskusite še samostojno implementirati algoritem **dvojiško iskanje** oz. **binary search**. https://sl.wikipedia.org/wiki/Dvojiško_iskanje

Lahko ga implementirate rekurzivno ali iterativno. 

Ne prepisujte nobene kode.

Ko uporabljate VScode, ne uporabiti tipkovnice ali miške razen za aktiviranje Slo Handsfree Coding ter za spreminjanje nastavitev. 

Delovanje vašega algoritma tudi stestirajte.

Če se ne spomnite kakšnega ukaza, si lahko pomagate z [dokumentacijo](../Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02.md) ali [seznamom ukazov](ukazi%20za%20Slo-handsfree-coding%202c2c47b671204f4283765995d2a1cbfc.md).

### Ko končate prosim še **izpolnite anketo**: https://docs.google.com/forms/d/1dkfuxkteEOQz1zqmGFxk17FSabCgxPf2ArzWXAGmqVw/edit