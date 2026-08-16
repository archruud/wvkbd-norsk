# Hvordan wvkbd-norsk ble laget

En teknisk gjennomgang av prosessen bak `keymap.norsk.h`, `layout.norsk.h`
og `config.norsk.h` — de tre filene som gir `wvkbd` et fullt norsk
tastatur-layout. Skrevet for å dokumentere *hvordan*, ikke bare *hva*, slik
at metoden kan gjenbrukes eller etterprøves.

## Utgangspunktet

`wvkbd` leveres med to ferdige oppsett: `mobintl` (kompakt, mobil-orientert)
og `deskintl` (fullstørrelse, tenkt for skrivebord/nettbrett). Ingen av dem
har norsk layout.

Valget falt på å bygge videre på `deskintl`, siden det allerede er formet
som et vanlig fullstørrelses tastatur — nærmest identisk rekketilling som
et fysisk norsk tastatur, bare med feil bokstaver på tre taster.

```bash
cp keymap.deskintl.h keymap.norsk.h
cp layout.deskintl.h layout.norsk.h
cp config.deskintl.h config.norsk.h
```

Grunnen til å kopiere i stedet for å skrive fra bunnen: `keymap.deskintl.h`
er ~2900 linjer og `layout.deskintl.h` er ~1000 linjer, mesteparten
boilerplate (tastaturgeometri, cyrillisk alternativ-layout, dead-key-combo
popup-menyer for aksenttegn). Å skrive dette for hånd ville vært både
tidkrevende og en unødvendig kilde til feil. Kun de tastene som faktisk
skal være annerledes, trengte å endres.

## Hvordan wvkbd faktisk fungerer internt

To filer styrer to forskjellige ting, og begge må stemme overens:

- **`keymap.norsk.h`** inneholder en hel XKB-tastaturdefinisjon (samme
  tekstformat som `/usr/share/X11/xkb/`) bakt inn som én stor,
  linjefortsatt C-streng. Dette er det tastaturet *faktisk sender* når en
  fysisk (eller virtuell) tast trykkes — det som gjør at et tastetrykk
  blir til bokstaven "æ" i systemet.
- **`layout.norsk.h`** inneholder `keys_full[]` — et C-array som beskriver
  det *synlige* tastaturet: hvilken tekst som vises på hver knapp, hvor
  bred den er, og hvilken maskinvare-scancode (f.eks. `KEY_SEMICOLON`) den
  sender når du trykker på den.

Med andre ord: `layout.norsk.h` bestemmer *hvor du klikker*, og
`keymap.norsk.h` bestemmer *hva som skjer* når den scancode-en når resten
av systemet. Begge må endres samstemt for samme fysiske tast, ellers
klikker du på en knapp merket "æ" som i praksis sender ";".

## Fant riktig fysisk tastposisjon

Et ekte norsk tastatur skiller seg fra US-layout på tre steder, alle på
samme fysiske rad som bokstavene:

| Fysisk posisjon (XKB-navn) | Scancode (Linux) | US-tegn | Norsk tegn |
|---|---|---|---|
| Til høyre for P | `<AD11>` | `KEY_LEFTBRACE` | å / Å |
| Til høyre for L | `<AC10>` | `KEY_SEMICOLON` | æ / Æ |
| Til høyre for det igjen | `<AC11>` | `KEY_APOSTROPHE` | ø / Ø |

Disse posisjonene er ikke noe man gjetter seg til — de er standard
XKB-navngivning (samme forkortelser brukes i ethvert Linux-system sin
tastatur-konfigurasjon) og matcher fysisk plassering på et ekte norsk
tastatur.

## Fant riktig XKB-navn for æ, ø, å

Hver Unicode-bokstav har et fast, dokumentert navn i X11 sitt
`keysymdef.h` — stabile navn som har eksistert i flere tiår:

```
æ → ae      Æ → AE
ø → oslash  Ø → Ooblique
å → aring   Å → Aring
```

## Endret xkb_symbols-seksjonen (keymap.norsk.h)

I den store XKB-teksten, tre linjer trengte endring:

```
FØR:  key <AD11>  { [ bracketleft,  braceleft ] };
ETTER: key <AD11>  { [      aring,      Aring ] };

FØR:  key <AC10>  { [  semicolon,      colon ] };
ETTER: key <AC10>  { [         ae,        AE ] };

FØR:  key <AC11>  { [ apostrophe,   quotedbl ] };
ETTER: key <AC11>  { [    oslash,  Ooblique ] };
```

### Fallgruven: byte-format i en linjefortsatt C-streng

Første forsøk på å redigere disse linjene med `sed` og en tekststreng som
inneholdt `\t` (for å sette inn et tab-tegn) gikk galt på en snikete måte:
`sed` satte inn de to *tegnene* `\` og `t` i filen, ikke et faktisk
tab-tegn. Tilsvarende ble linjeslutten `\` (linjefortsettelse, kritisk for
at C-kompilatoren skal forstå at strengen fortsetter på neste linje) satt
inn dobbelt i stedet for enkelt.

Dette er lett å overse fordi terminalen viser `\t` og et ekte tab-tegn
tilsynelatende likt i mange skrifttyper. Løsningen var å verifisere
byte-for-byte med `cat -A`, som viser skjulte tegn eksplisitt (tab vises
som `^I`, linjeslutt som `$`):

```bash
sed -n '1203p' keymap.norsk.h | cat -A
#        key <AD11>   {^I[   aring,   Aring ] };\$
#                       ^tab-tegn                ^ nøyaktig én backslash
```

Endringene ble til slutt gjort med et lite Python-script i stedet for
`sed`, for å garantere eksakt kontroll over hvert enkelt byte:

```python
TAB = '\t'
lines[1202] = f'        key <AD11>               {{{TAB}[               aring,           Aring ] }};\\\n'
```

## Endret den synlige knappteksten (layout.norsk.h)

Tre tilsvarende linjer i `keys_full[]`-arrayet, denne gangen ren og enkel
C-syntaks uten samme byte-følsomhet:

```c
// FØR:
{"[", "{", 1.0, Code, KEY_LEFTBRACE},
{";", ":", 1.0, Code, KEY_SEMICOLON},
{"'", "''", 1.0, Code, KEY_APOSTROPHE, &layouts[ComposeBracket]},

// ETTER:
{"å", "Å", 1.0, Code, KEY_LEFTBRACE},
{"æ", "Æ", 1.0, Code, KEY_SEMICOLON},
{"ø", "Ø", 1.0, Code, KEY_APOSTROPHE, &layouts[ComposeBracket]},
```

Scancode-navnet (`KEY_SEMICOLON` osv.) endres bevisst *ikke* — det er
selve den fysiske tasten som forblir den samme, kun teksten som vises og
symbolet som til slutt sendes (via `keymap.norsk.h`) endres.

## Verifisering før levering

To uavhengige tester ble kjørt før filene ble ansett som klare:

**1. Faktisk kompilering** via prosjektets egen `Makefile`:
```bash
make LAYOUT=norsk
```
Dette bygger en ekte, kjørbar binær (`wvkbd-norsk`) med nøyaktig samme
verktøykjede som en hvilken som helst annen bruker av `wvkbd` ville brukt.
Eneste pålitelige test av om koden faktisk fungerer i praksis.

**2. Uavhengig XKB-syntaks-sjekk** med et lite C-testprogram som laster
selve XKB-teksten direkte via `libxkbcommon` (samme bibliotek `wvkbd`
bruker internt), for å fange opp eventuelle syntaksfeil i selve
tastatur-definisjonen som en vanlig C-kompilator ikke ville reagert på
(siden det bare er en tekststreng sett fra C sin side).

Denne andre testen ga et litt tvetydig resultat — det er dokumentert
åpent i selve leveransen i stedet for å bli underslått, siden ærlighet om
usikkerhet er viktigere enn å fremstå skråsikker. Avgjørende var at den
faktiske `make`-byggingen (test 1) gikk feilfritt, og at brukeren selv
bekreftet at æ, ø og å fungerte korrekt i praktisk bruk etter installasjon.

## Høyde-justering (separat fra selve layoutet)

Til slutt ble ønsket om en lavere skjermtastatur-høyde løst *uten* å røre
noen av de tre filene i det hele tatt — `wvkbd` har et innebygd
kommandolinje-flagg for dette:

```bash
wvkbd-norsk -L 320   # høyde i piksler, liggende skjermorientering
```

Ingen kompilering nødvendig for denne justeringen — kun et flagg lagt til
i oppstarts-kommandoen.
