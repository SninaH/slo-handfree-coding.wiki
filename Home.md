# Dokumentacija Slo-handsfree-coding

### seznam vseh ukazov je na voljo tu: [](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02/ukazi%20za%20Slo-handsfree-coding%202c2c47b671204f4283765995d2a1cbfc.md)

[ukazi za Slo-handsfree-coding](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02/ukazi%20za%20Slo-handsfree-coding%202c2c47b671204f4283765995d2a1cbfc.csv)

[Tutorial in navodila za testiranje za Slo-handsfree-coding](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02/Tutorial%20in%20navodila%20za%20testiranje%20za%20Slo-handsfre%20efa7e71ce44947f8a1090f534f4ef72f.md)

# Uvod

Slo-handsfree-coding je priljuček za Virtual Studio Code oz. na kratko VScode. Namenjen je programiranju z govorjenimi ukazi. S tem priključkom lahko narekujete kodo, jo urejate, navigirate po njej, upravljate vgrajen terminal od VScode, debagirate in uporabljate mnogo drugih funkcionalnosti, ki jih VScode ponuja, vse samo z govorjenjem. Je zelo prilagodljiv, saj lahko vsakemu ukazu spremenite ali dodate ime, lahko pa tudi dodate ukaze. Namenjen je za pisanje v programskem jeziku Python, je pa večina funkcionalnosti na voljo tudi za ostale jezike. Za vsak ukaz je zapisano, če je omejen le na Python na seznamu vseh ukazov na zgornji povezavi. 

# Namestitev

- Kot prvo potrebujete urejevalnik Virtual Studio Code: https://code.visualstudio.com/
- Nato si naložite priključek s končnico .vsix iz https://github.com/SninaH/slo-handfree-coding/releases
- Za namestiti priključek v VScode lahko:
    1. Pojdite na Extensions view 
        
        ![extensions-popular.png](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02/extensions-popular.png)
        
    2. Kliknite **Views and More Actions...**
        
        ![extensions-popular.png](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02/extensions-popular%201.png)
        
    3. Označite **Install from VSIX...**
    
    ali pa v terminalu poženite:
    
    ```
    # if you use VS Codecode --install-extension my-extension-0.0.1.vsix# if you use VS Code Insiderscode-insiders --install-extension my-extension-0.0.1.vsix
    ```
    
- Priključek je namenjen uporabi z razpoznavalnikom https://github.com/clarinsi/Slovene_ASR_e2e. Za to boste potrebovali docker.
    - če imate težave z namestitvijo poskusite https://github.com/ppisljar/Slovene_ASR_e2e/tree/master
    - Ko vam dela, v nastavitvah pod `slo-handsfree-coding.transcriberLinkTranscribe` in `slo-handsfree-coding.transcriberLinkHealthCheck` preverite, da je povezava pred /api/ enak povezavi na kateri docker poganja razpoznavalnik (default je http://localhost:8000)
- Za snemanje govora imate dve možnosti:
    - (Priporočeno) uporabite python sistem:
        - Si naložite python knjižnice https://pypi.org/project/PyAudio/, https://pypi.org/project/SpeechRecognition/, ter https://pypi.org/project/requests/
        - V nastavitvah pod `slo-handsfree-coding.speechRecorder` izberete python (je default opcija tako da bi moralo biti že izbrano)
    - Uporabite od Serenade speech-recorder
        - V nastavitvah pri slo-handsfree-coding.speechRecorder izberite serenade
        - Pride skupaj z priključkom, tako da vam ga ni treba posebi naložiti. 
        (Najdete ga lahko na https://github.com/serenadeai/speech-recorder)
- Zato da lahko uporabite vse funkcionalnosti priključka, si naložite na vaš sistem python: https://www.python.org/downloads/

# Uporaba

## Aktivacija in deaktivacija

Priključek se bo avtomatično aktiviral, ko odprete python datoteko v VScode. Spodaj desno v urejevalniku na tool bar se bo pokazala ikona z mikrofonom. 

Za začeti snemati preko mikrofona vaše ukaze lahko pritisnete na ikono od mirkofona, ali pa pritisnete tipki `shift+space` na vaši tipkovnici. 

Bližnjica `shift+space` bo delovala tudi če priključek še ni aktiviran.

Za ustaviti snemanje lahko rečete `*stop*` ali `*nehaj*` oz. ime, ki ste nastavili za `STOP`, ali pa pritisnete gumb `stop poslušanje` zraven ikone mikrofona. Če pritisnete gumb bo snemal le trenutni stavek in ne bo začel poslušati naslednjega.

## Osnove

Ukaze čim bolj jasno izgovarjajte (predstavljajte si, da ste novinarji dnevnika na radiju)

Ko narekujete ukaze, bo program automatsko končal snemati in začel procesirati vaš ukaz, ko zazna, da ste nehali govoriti. Po izvedbi ukaza bo avtomatično začel ponovno snemati, razen če je bil zadnji ukaz `STOP` ali če je bil pritisnjen gumb `nehaj snemanje`.

### Ukazi

Obstajata dve vrsti ukazov: ukazi z in ukazi brez parametrov.

- Ukazi brez parametrov imajo prednost, a bodo procesirani le če se ime ukaza popolnoma ujema s transkripcijo
- Če ni bil zaznan noben ukaz brez parametrov bo priključek preveril ali se v transkripciji nahaja ukaz in procesiral vso besedilo, ki je po ukazu
- Nekateri ukazi s parametri imajo tudi funkcionalnost brez parametrov, npr. ukaz SELECT. (Za več info preverite seznam vseh ukazov; povezava je na začetku te dokumentacije).

To omogoča, da imajo ukazi brez parametrov in ukazi s parametri enaka imena. Priporočeno je da vseeno pazite, da se imena ne prekrivajo.

<aside>
💡 Pri ukazih brez parametrov se mora ukaz popolnoma ujemati s transkripcijo

</aside>

<aside>
💡  Pri ukazih s parametri morajo biti vsi parametri po ukazu

</aside>

### Najpogosteje uporabljeni ukazi:

- `novo` : `NEW`
    
    Doda v novo vrstico parametre. 
    
    Če je parameter python element bo dodal v novo vrstico template nove definicije tega elementa.
    
    Podrobneje delovanje vsakega parametra si oglejte v [***seznamu vseh ukazov***](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02/ukazi%20za%20Slo-handsfree-coding%202c2c47b671204f4283765995d2a1cbfc.md). 
    
- `dodaj` : `ADD`
    
    Ta ukaz doda parametre na mestu kazalca. 
    Pretvori posebne znake in števila kot je razloženo tu: [Sistem števil](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02.md), [Posebni znaki](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02.md).
    Smiselno doda elemente urejevalnika (vstica, stolpec, ..) ki jih najdete v nastavitvah pod `slo-handsfree-coding.vscodeObjectsName`.
    Elemente python kode doda z imenom, če je podan, po standardnem lepopisu od pythona. 
    Namenjen je večinoma za že definirane elemente. 
    Python elemente lahko dodate največ enega za vsak tip elementa (ne morete npr. reči `dodaj funkcija prva funkcija druga` 
    Podrobneje delovanje vsakega parametra si oglejte v [***seznamu vseh ukazov***](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02/ukazi%20za%20Slo-handsfree-coding%202c2c47b671204f4283765995d2a1cbfc.md). 
    Primer: `dodaj slovar moj slovar ključ pet` (tokenizirano postane `ADD` `DICTIONARY` `moj slovar` `KEY` `5`) bo na mestu kazalca v dokumentu dodalo `moj_slovar[5]`.
    
- `pojdi` : `GO`
    
    Pri programiranju je seveda pomembno tudi navigacija po kodi in urejevalniku. S tem ukazom lahko premikate kazalec (cursor) na poljubno mesto dokumenta, se premikate med zavihki odprtih dokumentov, ali pa celo skočite na definicijo funkcije na kateri je trenutno kazalec.
    Lahko narekujete le smer, le element python kode, objekt datoteke ali urejevalnika, le številko ali pa kombinirate. `*pojdi gor*` bo premaknil kazalec za 1 vrstico gor, `*pojdi tri gor*` bo za 3 vrstice gor, `*pojdi desno*` bo za del besede desno, `*pojdi konec dokumenta*` na konec dokumenta, pojdi dva pet nič bo na vrstico 250, pojdi vrstica 3 znak 10 bo pa premaknilo kazalec na 10. znak v 3. vrstici. 
    Pri kombiniranju vrstni red parametrov za en premik ni pomemben: `pojdi gor tri` ali `pojdi tri gor` bo imelo enak efekt
    Ukaze lahko tudi večkrat ponovite npr. `pojdi gor gor gor` bo premaknilo kazalec za 3 vrstice gor.
    Premike lahko rečete tudi več hkrati: `pojdi 3 gor 5 desno` bo isto delovalo kot če rečete `pojdi 3 gor` in nato še `pojdi 5 desno` 
    Podrobneje delovanje vsakega parametra si oglejte v [***seznamu vseh ukazov***](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02/ukazi%20za%20Slo-handsfree-coding%202c2c47b671204f4283765995d2a1cbfc.md)
    Če narekujete več premikov bo izvajal po največjo izvedljivo skupino parametrov po vrsti npr. `pojdi dva desno tri vrstice gor` bo najprej šlo 2 besedi desno in nato 3 vrstice gor, `pojdi vrstica 5 gor 3` pa bo šlo za 5 vrstic gor in nato na vrstico 3.
    
    <aside>
    💡 GO bo vse besede, ki niso imena parametrov ali števil ignoriral, tako da bo `pojdi za tri vrstice gor` isto delovalo kakor če bi rekli `pojdi tri vrstica gor`
    
    </aside>
    
- `označi` : `SELECT`
    
    S tem ukazom označite tekst v dokumentu in deluje tudi brez parametrov. 
    Če ukaz ne dobi nobenega parametra bo uporabilo od VScode smartSelect za logično označiti element na katerem je kazalec, oz. če je že označen tekst v dokumentu bo označbo povečalo za smiselno enoto (poenostavljeno najprej označi besedo, čez še nekaj klicev tega ukaza nato vrstico, nato celotno funkcijo v kateri je vrstica). 
    Lahko pa seveda podate parametre ukazu. `označi več` deluje natanko isto kot če ne podate parametrov, `označi manj` pa bo z uporabo smartSelect smiselno pomanjšal označeno območje.
    Obstajajo tudi druge uporabne funkcionalnosti npr. `označi vse` bo označilo celoten dokument, `označi vrstco` bo označilo vrstco na katerem je kazalcu, `označi do konca` bo označil od kazalca do konca vrstice itd.
    Poseben tip parametrov sta `od`:`FROM` in `do`:`TO`, kjer so parametri med `FROM` in `TO` (oz. do konca transkripcije) parametri za začetek označbe, kot bi jih podali za ukaz  `GO` za premik kazalca in podobno od `TO` do konca transkripcije. 
    Podrobneje delovanje vsakega parametra si oglejte v [***seznamu vseh ukazov***](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02/ukazi%20za%20Slo-handsfree-coding%202c2c47b671204f4283765995d2a1cbfc.md)
    
- `izbriši` : `DELETE`
    
    Ukaz bo izbrisal označeno besedilo. Če ni ničesar označenega bo izbrisal znak pred kazalcem, kot če bi pritisnil BackSpace na tipkovnici.
    Trenutno še ne sprejema nobenih parametrov.
    

splošni ukazi urejevalnikov kot so `naprej` : `REDO`, `nazaj` : `UNDO`, `kopiraj` : `COPY`, `prilepi` : `PASTE`

## Načini

Obstajajo 4 načini procesiranja transkripcije:

- **splošni**
    
    To je osnovni način, kjer priključek išče v transkripcijah ukaze in jih izvede.
    
- **način narekovanja**
    
    Pri tem načinu v datoteko na mestu kazalca priključek izpiše transkripcijo, kjer so imena posebnih znakov in števil pretvorjena v posebne znake in števila. Pri tem načinu se zazna kot ukaz le `*nehaj`* ter `*nehaj narekovati`* oz. imena za `STOP` ter `STOP_DICTATING`.
    
- **način narekovanja brez posebnih znakov**
    
    Na mestu kazalca priključek izpiše transkripcijo takšno kot je, brez urejanja. Pri tem načinu se zazna kot ukaz le `*nehaj`* ter `*nehaj narekovati`* oz. imena za `STOP` ter `STOP_DICTATING`.
    
- **črkovanje & črkovanje z velikimi**
    
    Pri tem načinu bo izpisal le prvo črko vsake besede transkripcije. Primer: za `*torta igla most ekvator*` bo izpisalo v načinu črkovanja `time`, v načinu črkovanja z velikimi pa `TIME`.  Pri tema načinoma se zazna kot ukaz le `*nehaj`* ter `*nehaj narekovati`* oz. imena za `STOP` ter `STOP_DICTATING`.
    

## Sistem števil

Števila narekujete tako, da rečete vsako števko posebi. Torej, če rečete `*sedem tri pet*`, boste dobili `735`. Ta sistem se uporablja v vseh primerih, kjer so potrebna števila, tako pri narekovanju kot pri premikanju kazalca.

Če boste v nastavitvah dodali ostala števila, jih bo priključek še zmeraj zaznal kot števko, npr. če dodate par `“šestnajst” : ”16”`, in rečete `*šestnajst nič*`, boste dobili `160` (in ne `16 0`)

## Posebni znaki

Posebni znaki kot so `!` ali `[` imajo določena imena v nastavitvah pod `slo-handsfree-coding.specialCharactersName`. Če rečemo ime posebnega znaka pri načinu narekovanja ali kot parameter ukaza `dodaj` oz. `ADD`, ga bo pretvoril v tisti znak in zapisal. “Posebni znak”  je lahko besedilo sestavljeno iz unicode znakov ki ne presega kapacitete javascript niza (kar je 1024 znakov), torej lahko ta sistem izkoristite tudi za pogosto uporabljene besede, ki jih razpoznavalnik ne prepozna npr. ime uvoženih knjižnjic ali funkcij iz teh knjižnjic. 

# Nastavitve

Za odpreti nastavitve priključka recite ukaz “nastavitve” oz. ime, ki ste dali za ukaz SETTINGS.

Za ročno odpreti nastavitve pojdite **File > Preferences > Settings** in nato v iskalnik napišite **slo-handsfree-coding**.

## Splošne nastavitve

### slo-handsfree-coding.transcriberLinkTranscribe

Povezava za api za pretvorbo wav audio datoteke govora v tekst. 

Če ste namestili razpoznavalnik od slovene-ASR-e2e preko docker pazite le da je število po [localhost](http://localhost): pravo.

Če želite poskusiti delovanje s kakim drugim razpoznavalnikom spremenite povezavo na api za pretvorbo wav audio datoteke v text vašega razpoznavalnika, ter nastavite ime json parametra kjer je rezultat zapisa v nastavitvah pri `slo-handsfree-coding.transcriptionResultJSONName`

### slo-handsfree-coding.transcriberLinkHealthCheck

Povezava do api za healthcheck razpoznavalnika. Uporablja se za preverjanje ali razpoznavalnik deluje in pošlje uporabniku opozorilo, če ni.

Če ste namestili razpoznavalnik od slovene-ASR-e2e preko docker pazite le da je število po [localhost](http://localhost): pravo.

Če želite poskusiti delovanje s kakim drugim razpoznavalnikom spremenite povezavo na api za pretvorbo wav audio datoteke v text vašega razpoznavalnika, ter nastavite ime json parametra kjer je rezultat zapisa v nastavitvah pri `slo-handsfree-coding.transcriptionResultJSONName`

### slo-handsfree-coding.transcriptionResultJSONName

Ime ključa od JSON objekta, ki ga vrne razpoznavalnik, kjer je rezultat zapisa. Če uporabljate razpoznavalnik slovene-ASR-e2e pustite `result`

### slo-handsfree-coding.speechRecorder

Tu izberete kateri sistem snemanja govora želite uporabiti. Na voljo sta iz python modula SpeechRecognition in od serenade sheech-recorder. Za navodila namestitve poglejte [Za snemanje govora imate dve možnosti:](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02.md), za podrobne informacije o sistemih pa [Sistem za snemanje govora](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02.md) 

### slo-handsfree-coding.transcriberTimeout

Maksimalen čas v sekundah za posneti in predelati z razpoznavalnikom. Privzeta vrednost je 120 sekund.

### slo-handsfree-coding.delimiters

Vsebina med tema znakoma ne bo procesirana. Znaka morata biti točno dva: znak za začetek in znak za konec vsebine, ki naj ne bo procesirana. Privzeta vrednost sta `<` ter `>` 

### slo-handsfree-coding.transcriptionToLowercase

Ali naj bo zapis razpoznavalnika pretvorjen vse v male črke pred procesiranjem. 

## Nastavitve imena ukazov

Za razlago delovanja vsakega ukaza poglejte  [](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02/ukazi%20za%20Slo-handsfree-coding%202c2c47b671204f4283765995d2a1cbfc.md) 

Vse skupine nastavitev so sestavljene na enak način:

- Na levi strani so imena ukazov, ki jih izrečete, na desni pa ime ukaza v katerega se preslika in program nato procesira.
- Za spremeniti ime ukaza, pritisnite ikono za urejati na skrajno desni strani vrstice z ukazom, ki ga želite spremeniti. Spreminjajte vrednosti le leve strani. Ime ne sme vsebovati velikih črk, številk ali posebnih znakov
- Če ne želite da zazna ukaza, spremenite ime v znak, ki ni v abecedi kot je `_`, (oz. v primeru da uporabljate drug razpoznavalnik, spremenite ime v znak, ki ga razpoznavalnik nikoli ne izpiše)
- dva različna ukaza ne smeta imeti popolnoma enakega imena
- ukazi so lahko sestavljeni iz več besed. Prednost imajo daljši ukazi:
    - npr. če imamo ukaza `“nehaj” : ”STOP”` in `“nehaj narekovati” : “STOP_DICTATING”`, bo priključek najprej preveril ali je razpoznavalnik vrnil tekst z `nehaj narekovati` in če se ne ujema bo pogledal ali tekst vsebuje `nehaj`.
- Ko dodajate/spreminjate imena, pazite, da vključite vse oblike besede, ki boste uporabili (sklanjatve, spregatve, …), kot nova imena, saj priključek drugače ne ve, da je to ista beseda le v drugi obliki (npr. če ukaz `NEW` ima le ime `nova`, ko kličete ukaz kot `novi`, ne bo zaznal kot ukaz)

### slo-handsfree-coding.commandsName

Imena za ukaze, ki nimajo parametrov. Zato, da bo sistem zaznal ta ukaz se mora celoten izpis govora uporabnika ujemati z ukazom.

### slo-handsfree-coding.commandsWithParametersName

Imena za ukaze, ki potrebujejo parametre. Parametri morajo biti za ukazom. Priključek bo procesiral od kjer najde ime ukaza v tekstu, ki ga vrne razpoznavalnik, do konca teksta. 

## Nastavitve imen parametrov

### slo-handsfree-coding.pythonObjectsName

Imena parametrov, ki predstavljajo elemente v python kodi. Te parametre se lahko uporabi z ukazi in ADD, NEW. Z ukazom GO deluje trenutno samo PARAMETER.

### slo-handsfree-coding.vscodeObjectsName

Imena parametrov, ki predstavljajo elemente urejevalnika VScode. Uporablja se za ukaze GO, SELECT, ADD, NEW.

### slo-handsfree-coding.directionsName

Imena parametrov, ki predstavljajo smeri. Uporablja se za ukaza GO in SELECT.

### slo-handsfree-coding.selectionName

Imena parametrov, ki se uporablja z ukazom SELECT

### slo-handsfree-coding.terminalActionsName

Imena parametrov, ki se uporablja z ukazom TERMINAL

### slo-handsfree-coding.suggestionName

Imena parametrov, ki se uporablja z ukazom SUGGESTION

## ostalo

### slo-handsfree-coding.specialCharactersName

Tu lahko določite imena posebnih znakov, črk ali besedil v katere priključek pretvori pri ukazih DICTATE ter ADD.

### slo-handsfree-coding.numbersName

Tu lahko spremenite imena števil. Za opis sistema narekovanja števil poglejte [Sistem števil](Dokumentacija%20Slo-handsfree-coding%20af0ce55507834d5d84fd278590377f02.md) 

### slo-handsfree-coding.terminalOperationName

Imena operacij, za izvesti v terminalu. Uporabite jih kot parameter za ukaz EXECUTE. Deluje tako kot da bi operacijo oz. desno stran tabele v nastavitvah kopirali, prilepili v terminal od VScode in pritisnili enter oz. return.

### slo-handsfree-coding.vscodeCommandsName

Imena parametrov za ukaz COMMAND. Tu lahko dodajate ukaze od VScode, ki se jih da izvesti z `vscode.commands.executeCommand`. Ukaze lahko najdete npr. na https://code.visualstudio.com/docs/getstarted/keybindings#_basic-editing

# Podrobno o uporabljenih orodji in modulih za ta projekt

## Sistem za snemanje govora

Slo-handsfree-coding deluje z dvemi sistemi za snemanje govora: z uporabo [npm modula od serenade](https://www.npmjs.com/package/speech-recorder) in z uporabo python knjižnjice [SpeechRecognition](https://pypi.org/project/SpeechRecognition/).

### Speech Recorder (serenade)

speech-recorder je avtohton(native) dodatek za Node.js za pridobivanje iz mikrofona tok zvoka in pridobivanje iz njega le tisti del, kjer zazna da neka oseba govori. 
Ker razpoznavalnik sprejema le wav format, je za pretvorbo zvočnega posnetka uporabljen v Slo-handsfree-coding npm modul wavefile: https://www.npmjs.com/package/wavefile
Uradna spletna stran od Serenade: https://serenade.ai/, GitHub od Serenade: https://github.com/serenadeai/serenade, povezava do Speech Recorder: https://www.npmjs.com/package/speech-recorder
Je že vključen v priključek in ga zato ni potrebno posebi nalagati.

### SpeechRecogniton (python)

To je python knjižnjica za razpoznavanje govora, ki podpira več različnih razpoznavalnikov. 
Slo-handsfree-coding uporablja razreda Recognizer in Microphone iz te knjižnjice za sistem snemanja iz mikrofona, ki automatično konča snemati ko zazna tišino. Za to je potrebna tudi knjižnjica PyAudio https://pypi.org/project/PyAudio/ (verzijo 0.2.11+)

## Razpoznavalnik

Slo-handsfree-coding je narejen za uporabo z razpoznavalnikom https://www.clarin.si/repository/xmlui/handle/11356/1740

Njegovo delovanje lahko testirate na https://slovenscina.eu/ (pritisnete gumb **Preizkusite** pod **Razpoznavalnik.**

Če želite uporabiti drug razpoznavalnik, si pod nastavitvami nastavite pravilno povezavo do api za pretvarjanje audio v tekst (`slo-handsfree-coding.transcriberLinkTranscribe`, `slo-handsfree-coding.transcriberLinkHealthCheck`), ter imena vseh ukazov primerno ponastavite. Ne pozabite tudi nastaviti pravilno ime ključa, kjer je shranjen zapis govora (`slo-handsfree-coding.transcriptionResultJSONName`). 

<aside>
💡 Slo-handsfree-coding je **case sensitive** in predpostavlja da so vse besede v zapisu, ki ga vrne razpoznavalnik, z malimi črkami, brez posebnih znakov in števil.

</aside>

## Moduli

Python-shell

vscode extension