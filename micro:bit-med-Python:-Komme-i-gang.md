![Smartby med micro:bit og Bit:bot XL](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/Smartby-med-microbit-og-Bitbot.jpg)

## Innledning

I denne veilederen forklarer vi hvordan du kommer i gang med å programmere micro:bit med Python i Visual Studio Code for Windows. Visual Studio Code er en kildekode-editor, det vil si et program som brukes til å skrive tekstbasert programkode. Å komme i gang krever litt forarbeid, men gir en løsning som er godt egnet for elever som bruker skjermleser og for elever med moderat og alvorlig synssvekkelse som leser visuelt. For veldig mange av disse elevene er tekstbasert programmering det eneste som fungerer. Men løsningen passer også fint for normalt seende elever som ønsker å bruke tekstbasert programmering.

For å komme i gang må du først gå gjennom kapittelet om installasjon. Tilleggene er nyttige for å få mer ut av programmeringen og micro:bit, men ikke strengt tatt nødvendige for å ta fatt på oppgavene.

micro:bit kan brukes alene eller sammen med forskjellige tilbehør. I forbindelse med prosjektet [super:bit](https://www.vitensenter.no/superbit/) er roboten Bit:bot veldig aktuell. Dette dokumentet beskriver derfor også hvordan du kan komme i gang med Bit:bot. Det er viktig at micro:bit programmeres slik at den gir mening for elever som ikke ser. LED-matrisen på micro:bit er derfor ikke interessant å bruke, i hvert fall ikke alene. Derimot kan lyd, både i form av musikk og syntetisk tale, samt bevegelse være spennende.

Husk at denne veilederen ikke gir noen innføring i bruk av Python. Grunnleggende kunnskap om tekstprogrammering eller Python anbefales. Det finnes mange ressurser som kan gi deg en god introduksjon til dette programmeringsspråket. Det finnes også tilbud om videreutdanning flere steder. Et eksempel er Universitetet i Oslos tilbud ProFag. ProFag tilbyr etterutdanning i programmering med kursrekke for henholdsvis ungdomsskolen og videregående skole. Alle ressursene til kursene ligger åpne på [universitetets nettsider](https://www.mn.uio.no/kurt/livslang-lering/profag/index.html).

### Hvorfor Python og Visual Studio Code?

Python er et av de mest utbredte programmeringsspråkene og brukes mye som introduksjon til tekstbasert programmering. Det regnes som et språk det er enkelt å komme i gang med. Det brukes i veldig mange sammenhenger og er derfor et naturlig valg. Men blokkbasert programmering blir ofte ansett som enklere enn tekstbasert. Man slipper å forholde seg direkte til programkoden. I stedet trenger man bare velge blokker med ferdig kode. Som en konsekvens av det, vil man ikke få syntaksfeil i koden. Men tekstbasert programmering trenger ikke være så vanskelig. Dessuten har blokkbasert programmering sine ulemper. Fordelen ved å slippe syntaksfeil i koden er samtidig en stor ulempe. Det å finne og rette feil er en veldig viktig del av å programmere. Alle skriver feil i programkoden, også profesjonelle. Dessuten er blokkbasert programmering uansett bare en start. Skal man fortsette med programmering, vil man før eller siden møte et tekstbasert programmeringsspråk. Det er dette som brukes profesjonelt og i høyere utdanning. Tekstbasert programmering er faktisk like morsomt som blokkbasert. For elever som bruker leselist, er blokkbasert programmering umulig. Det gjelder også for mange elever med alvorlig synssvekkelse som leser visuelt. Flere av de mest kjente løsningene for blokkbasert programmering har dårlige tilpasningsmuligheter, det vil si mangelfulle muligheter for forstørring og kontrastforbedringer.

I Norge har vitensentrene en nøkkelrolle i prosjektet super:bit. Det er vitensentrene som gir opplæring i programmering av micro:bit til elever og lærere. Og det du får er opplæring i bruk av blokkbasert programmering med [MakeCode](https://makecode.microbit.org/). Men MakeCode kan også brukes til å programmere micro:bit med Python. Hvorfor ikke da like gjerne la eleven bruke MakeCode som Visual Studio Code? Jo, det er mulig, men Visual Studio Code vil likevel være den beste løsningen for elever som bruker leselist og for mange elever med alvorlig synssvekkelse som leser visuelt. Grunnen er at programmet har langt bedre tilpasningsmuligheter, flere hurtigtaster og vil fungere bedre med hjelpemiddelteknologien. Både Visual Studio Code og MakeCode fungerer brukbart sammen med skjermleseren JAWS, men aller best med skjermleseren NVDA.

**NB! For eleven er det viktig at skolen velger enten Visual Studio Code eller MakeCode. Python-koden for micro:bit og Bit:bot vil se forskjellig ut i de to løsningene. Det er derfor ingen god idé å veksle mellom disse. Vi anbefaler at kildekode-editor velges i samarbeid med rådgiver fra Statped.**


## Installasjon
Denne installasjonen vil gi deg et utviklingsmiljø som gjør det enkelt for eleven å komme i gang med å programmere micro:bit i Python.

Det første du trenger er selve Python-systemet. Det er en verktøykasse som inneholder forskjellige standard Python-verktøy. Uten den kan ikke datamaskinen forstå Python. Når Python er på plass, kan du installere Visual Studio Code som brukes til å skrive programmene dine. Deretter må du opprette en mappe i Visual Studio Code der programmene dine skal ligge. Og til slutt trenger du to extensions som danner en kobling mellom Visual Studio Code og Python-systemet. Extensions er utvidelser til Visual Studio Code som gir deg funksjonalitet som programmet ikke har som standard.

### Python

![Installasjonsveiviser for Python](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/python.png)

1. Last ned Python 3 fra [python.org/downloads](https://python.org/downloads).
2. Kryss av for **Add Python to PATH**.
3. Kjør installasjonen ved å velge **Install Now**.
4. Velg **Close** når installasjonen er ferdig.

### Visual Studio Code

![Startskjerm for Visual Studio Code](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/Visual%20Studio%20Code.png)

#### Installasjon
1. Last ned Visual Studio Code fra [code.visualstudio.com](https://code.visualstudio.com).
2. Kjør installasjonen.
3. Velg **I accept the agreement** og behold standardvalgene gjennom hele veiviseren.
4. Åpne programmet.

![Knappen Open Folder i Visual Studio Code](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/VSCode%20Open.png)

#### Legg til mappe
5. Åpne Explorer (**Ctrl+Shift+E**) og legg merke til at du får fram et nytt felt til venstre i programvinduet.
6. I Explorer-feltet vil det stå: «You have not yet opened a folder».
7. Velg knappen **Open Folder** eller bruk **Ctrl+K** etterfulgt av **Ctrl+O**.

![Åpne-dialog i Visual Studio Code](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/Open%20dialog.png)

8. Du får fram en dialogboks. Opprett en ny mappe og gi den et beskrivende navn, for eksempel koding, programmering e.l. **Unngå mappenavn som Microbit og Bitbot**. Gå inn i den nye mappen og velg deretter knappen **Velg mappe**.

![Explorer-feltet i Visual Studio Code](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/VSCode%20Explorer.png)

9. Mappen du valgte åpnes nå i Explorer-feltet i Visual Studio Code. Alle filer du oppretter blir lagret i denne mappen.

![Extension-feltet i Visual Studio Code](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/VSCode%20Extension.png)

#### Legg til extensions
10. Åpne nå Extensions (**Ctrl+Shift+X**). Dette gir deg et nytt felt til venstre i programvinduet.
11. Søk etter «python» fra søkefeltet øverst i dette feltet. Installer utvidelsen **Python** fra **Microsoft** ved å velge den grønne Install-knappen.
12. Gå tilbake til søkefeltet og søk etter «micro:bit». Installer utvidelsen **micro:bit** fra **Statped**.
13. Start Visual Studio Code på nytt.

### Forbered for micro:bit og Bit:bot

Nå har du installert alt som er nødvendig. Kjør nå en kommando i Visual Studio Code for å forberede systemet. Denne kommandoen gjør klar en del filer og innstillinger:

- Åpne Command Palette (**Ctrl+Shift+P**).
- Søk etter og velg kommandoen **micro:bit Prepare**.
- Når du har fått beskjed om at dette var vellykket, trykk **Ctrl+Shift+P** og velg kommandoen **Reload Window**.

Du har nå laget et utviklingsmiljø for programmering av micro:bit i Python. Om du ikke forsto alt, så spiller ikke det noen rolle. Men hvis du ønsker å lære mer, finner du mye informasjon på [code.visualstudio.com](https://code.visualstudio.com). Hensikten med denne installasjonsveiviseren, er å gjøre det så enkelt som mulig for eleven.


## Komme i gang med programmering

Vi anbefaler å bruke [oppgavene i super:bit-oppdraget](https://github.com/oivron/komme-i-gang-microbit) for å øve på å programmere micro:bit og Bit:bot.

## Tillegg A: Hurtigtaster
<details>
<summary>Klikk for å utvide.</summary>

Visual Studio Code har mange hurtigtaster, men strengt tatt trenger man ikke så mange for å bruke programmet.

### Generelle

| Kommando | Hurtigtast |
| ----------- | ----------- |
| Ny fil | **Ctrl+N** |
| Lagre fil | **Ctrl+S** |
| Åpne fil | **Ctrl+O** |
| Overføre program til micro:bit | **Ctrl+F5** |
| Problems (feil og advarsler) | **Ctrl+Shift+M** |
| Gå til terminal | **Ctrl+Ø** |
| Gå til editor (fil) | **Ctrl+1** |

### Tillegg for elever som leser visuelt

| Kommando | Hurtigtast |
| ----------- | ----------- |
| Color Theme (fargeoppsett) | **Ctrl+K, Ctrl+T** |
| File Icon Theme (visning av ikoner) | **Ctrl+Shift+P**, søk etter “file icon theme” |
| Zoom | **Ctrl++/Ctrl+-** |
| Zen mode (enkelt oppsett) | **Ctrl+K, Z** |
| Sidebar vis/skjul | **Ctrl+B** |
| Panel vis/skjul | **Ctrl+J** |

Visual Studio Code hurtigtaster: [code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf).
</details>

## Tillegg B: Rette feil i programmet
<details>
<summary>Klikk for å utvide.</summary>

Alle som driver med programmering, skriver feil i programkoden. Derfor er det viktig å lære hvordan man kan finne og rette de feilene som oppstår.

![Visual Studio code feilretting](https://github.com/oivron/komme-i-gang-microbit/blob/master/img/VSCode%20Linter.png)

### Problems

I panelet Problems (**Ctrl+Shift+M**) vises en liste over advarsler og feil i programkoden din. Dette er feil og advarsler som dukker opp mens du programmerer. Bruk pil opp eller ned for å se advarslene i lista. Trykk Enter for å gå direkte til det stedet i programkoden som advarselen viser til.

Vær klar over at lista viser feil og advarsler for alle åpne filer i Visual Studio Code. Det kan derfor lønne seg å bare ha en fil åpen av gangen.

**NB!** Under Problems vil du ikke få fram feil i koden som er knyttet til modulene music og speech.
</details>

## Tillegg C: Dokumentasjon
<details>
<summary>Klikk for å utvide.</summary>

Nedenfor finner du lenker til beskrivelse av funksjonene og metodene som er tilgjengelig for micro:bit og Bit:bot XL. I tillegg er det nyttig å ha litt grunnleggende kunnskap om Python.

- micro:bit: [microbit-micropython.readthedocs.io/en/latest/index.html](https://microbit-micropython.readthedocs.io/en/latest/index.html)
- Bit:bot XL: [github.com/oivron/bitbotxl](https://github.com/oivron/bitbotxl) eller under

### Bit:bot XL dokumentasjon

Alle metodene under tilhører Python-modulen for Bit:bot XL. For å bruke disse metodene, må du først skrive bitbot, etterfulgt av punktum og så navn på metoden.

Husk at Bit:bot XL består av to elektromotorer – en på hvert hjul. Slike motorer er ustabile og gir ikke alltid det resultatet en forventer. Motorene kan for eksempel trekke ulikt slik at roboten drar mot høyre eller venstre. Svært lave hastigheter bør unngås. Det kan bety at roboten ikke beveger seg i det hele tatt. Og du vil også legge merke til at roboten kan kjøre med en annen hastighet bakover enn den gjør forover, selv om du har oppgitt at den skal kjøre med samme fart.

#### bias

```
# Direction: LEFT eller RIGHT.
# Percent: 0-100%.
bias(direction, percent)
```

Brukes for å korrigere Bit:bot slik at den ikke drar mot høyre eller venstre, men følger en rett linje. Hvis roboten drar mot høyre med for eksempel 10 cm over en distanse på 1 meter, kan dette korrigeres ved å velge direction=left og percent=10:

```
bitbot.bias(LEFT, 10)
```

bias-metoden trenger du bare å bruke én gang i programmet ditt. Sett den øverst, rett etter import-setningene.

#### go

```
# Direction: FORWARD eller REVERSE.
# Speed: 0-100%.
go(direction, speed)
```

Kjører roboten forover eller bakover med en bestemt hastighet. Retningen bestemmes med direction og hastigheten med speed. Speed oppgis i prosent. Å kjøre roboten forover med 40% hastighet, skrives slik:

```
bitbot.go(FORWARD, 40)
```

#### goms

```
# Direction: FORWARD eller REVERSE.
# Speed: 0-100%.
# Duration: i millisekunder.
goms(direction, speed, duration)
```

Samme som go, men spesifiserer også hvor lenge roboten skal kjøre. Å kjøre roboten bakover med 60% hastighet i 2 sekunder skrives slik:

```
bitbot.goms(REVERSE, 60, 2000)
```

#### spin

```
# Direction: LEFT eller RIGHT.
# Speed: 0-100%.
spin(direction, speed)
```

Brukes for å snu eller rotere roboten. Retningen bestemmes av direction og hastigheten med speed. Når roboten roterer, vil det ene hjulet gå forover, mens det andre går bakover. Den vil med andre ord rotere uten å bevege seg forover eller bakover. For å snu roboten mot høyre med hastighet 30%, må vi skrive:

```
bitbot.spin(RIGHT, 30)
```

#### spinms

```
# Direction: LEFT eller RIGHT.
# Speed: 0-100%.
# Duration: i millisekunder.
spinms(direction, speed, duration)
```

Samme som spin, men spesifiserer også hvor lenge roboten skal rotere. Å rotere roboten mot venstre med 50% hastighet i et halvt sekund skrives slik:

```
bitbot.spinms(LEFT, 50, 500)
```

#### buzz

```
# Duration: i millisekunder.
buzz(duration)
```

Buzz brukes for å la roboten lage et pipesignal. Hvis vi vil la roboten pipe i et tidels sekund, skriver vi:

```
bitbot.buzz(100)
```

#### linesensor

```
# Directon: LEFT eller RIGHT.
linesensor(direction)
```

Brukes til å lese av linjesensoren. Bit:bot XL har egentlig to linjesensorer, en foran på hver side. Begge sensorene vil registrere endringer, enten at de havner utenfor en linje, eller ved at de kommer inn på en linje. Vi kan utnytte dette og få roboten til å følge en linje eller å kjøre mellom to linjer. Hvis roboten er i ferd med å forlate linja og dra ut mot venstre, må vi korrigere retningen ved å rotere roboten mot høyre. Slik kan du sjekke om roboten kjører for mye til venstre (dvs. at den forlater linja den har fulgt):

```
if (bitbot.linesensor(RIGHT) == 1):
    # Korriger retningen slik at roboten kjører mer mot høyre.
```

I eksemplet over må du erstatte kommentaren (merket med #) med koden som er nødvendig for å få roboten tilbake til linja.

For å lage linjer som roboten skal følge, bruker du tapen som følger med micro:bit klassesettet. Men du kan like gjerne bruke vanlig svart tape.

#### sonar

```
# Returnerer avstand i cm.
sonar()
```

Brukes for å finne avstanden til det nærmeste objekt foran roboten. Metoden returnerer avstanden i cm. Følgende setning vil sjekke om avstanden til nærmeste objekt er mindre enn 10 cm.

```
if bitbot.sonar() < 10:
    # Korriger retningen så ikke roboten krasjer med det som er foran.
```

NB! Sonar-metoden forutsetter at sonar-enheten er montert på Bit:bot XL. Denne følger med Bit:bot XL som standard og monteres i sporet helt foran på roboten.

#### stop

```
stop()
```

Stopper roboten.

Vær oppmerksom på at de metodene som har duration som parameter, automatisk vil bruke metoden stop. Du trenger for eksempel ikke bruke stop etter at du har brukt spinms. spinms stopper roboten automatisk etter angitt tid.
</details>

## Tillegg D: Ressurser
<details>
<summary>Klikk for å utvide.</summary>

- Visual Studio Code hurtigtaster: [https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf)
- micro:bit dokumentasjon: [https://microbit-micropython.readthedocs.io/en/latest/index.html](https://microbit-micropython.readthedocs.io/en/latest/index.html)
- Bit:bot XL dokumentasjon: [https://github.com/oivron/bitbotxl](https://github.com/oivron/bitbotxl)
- Superbit: [https://www.vitensenter.no/superbit/](https://www.vitensenter.no/superbit/)
</details>