# wvkbd-norsk

Et fullt norsk tastatur-layout (æ, ø, å på riktige taster) for
[wvkbd](https://github.com/jjsullivan5196/wvkbd) — det virtuelle
skjermtastaturet for wlroots-baserte Wayland-compositors (Hyprland, Sway, osv).

Bygget som en variant av `deskintl`-oppsettet (fullstørrelse skjermtastatur),
med kun tastene som fysisk er annerledes på et norsk tastatur endret:

| Tast (fysisk posisjon) | US-layout | Norsk layout |
|---|---|---|
| Til høyre for P | `[` `{` | `å` `Å` |
| Til høyre for L | `;` `:` | `æ` `Æ` |
| Til høyre for det igjen | `'` `"` | `ø` `Ø` |

Testet og i daglig bruk på Arch Linux + Hyprland.

## Installasjon

### 1. Installer byggeavhengigheter

```bash
sudo pacman -S --needed wayland libxkbcommon pango cairo scdoc base-devel
```

> **Viktig:** pakken heter `libxkbcommon` i Arch sine pakkebrønner, **ikke**
> `xkbcommon` (det siste er kun navnet på selve `pkg-config`-modulen internt
> i byggeprosessen, ikke det faktiske pakkenavnet — lett å gå i den fella).

### 2. Klon `wvkbd` og legg inn layout-filene

```bash
mkdir -p ~/Prosjekter/Norsk-tastatur
cd ~/Prosjekter/Norsk-tastatur
git clone https://github.com/jjsullivan5196/wvkbd.git .

git clone https://github.com/archruud/wvkbd-norsk.git /tmp/wvkbd-norsk
cp /tmp/wvkbd-norsk/*.h .
```

### 3. Bygg og installer

```bash
make LAYOUT=norsk
sudo make LAYOUT=norsk install
```

Dette installerer en binær kalt `wvkbd-norsk` i `/usr/local/bin/`. Selve
`wvkbd`-kildekode-mappen (`~/Prosjekter/Norsk-tastatur/`) kan slettes etter
dette hvis du vil — den er kun brukt til bygging, den ferdige binæren
lever nå sitt eget liv i systemet.

### 4. Test direkte

```bash
wvkbd-norsk
```

Et tastatur skal dukke opp forankret til bunnen av skjermen, full bredde.
Test æ/ø/å i en tekstboks. Lukk med `Ctrl+C` i terminalen.

Juster høyden med `-L` (landscape/liggende skjerm) eller `-H` (portrett):

```bash
wvkbd-norsk -L 320   # prøv deg frem til riktig høyde for din skjerm
```

## Bruk med Hyprland

I `hyprland.lua`, autostart tastaturet skjult ved oppstart, og bruk et
signal for å vise/skjule det med en tastebinding:

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd("wvkbd-norsk -L 320 --hidden")
end)

hl.bind("SUPER + T", hl.dsp.exec_cmd("pkill --signal SIGRTMIN wvkbd-norsk"))

-- Valgfritt: sprett opp fra bunnen av skjermen ved toggle, i stedet for å
-- bare dukke opp/forsvinne momentant:
hl.layer_rule({
    match = { namespace = "wvkbd" },
    animation = "slide",
})
```

`SIGRTMIN` toggler synlighet av en allerede kjørende instans - det starter
ikke en ny prosess for hvert trykk, det viser/skjuler den som allerede
kjører skjult i bakgrunnen.

## Lag ditt eget språk-layout

Denne oppskriften følger nøyaktig samme metode som ble brukt for å lage
det norske layoutet, og kan gjenbrukes for ethvert språk med noen få
avvikende taster fra US-layoutet (svensk, dansk, tysk, fransk, osv).

### 1. Kopier utgangspunktet

```bash
cd wvkbd
cp keymap.deskintl.h keymap.DITTSPRÅK.h
cp layout.deskintl.h layout.DITTSPRÅK.h
cp config.deskintl.h config.DITTSPRÅK.h
```

### 2. Finn XKB-keysym-navnene for dine spesialtegn

Alle standard Unicode-bokstaver har et fast, dokumentert XKB-navn (dette er
ikke noe man gjetter seg til — de er definert i X11 sin `keysymdef.h` og har
vært stabile i flere tiår). Noen eksempler:

| Bokstav | XKB-navn (liten) | XKB-navn (stor) |
|---|---|---|
| æ / Æ | `ae` | `AE` |
| ø / Ø | `oslash` | `Ooblique` |
| å / Å | `aring` | `Aring` |
| ü / Ü | `udiaeresis` | `Udiaeresis` |
| ñ / Ñ | `ntilde` | `Ntilde` |
| ç / Ç | `ccedilla` | `Ccedilla` |

Full liste: kjør `grep -i "^#define XK_" /usr/include/X11/keysymdef.h` på
en hvilken som helst Linux-maskin med X11-headere installert.

### 3. Endre `xkb_symbols`-seksjonen i keymap-filen

Finn linjen for tasten du vil endre (søk etter den fysiske tastposisjonen,
f.eks. `<AC10>` for tasten til høyre for L). Formatet er:

```
key <AC10>               {	[       semicolon,           colon ] };\
```

Bytt ut med ditt tegn (husk: TAB-tegnet mellom `{` og `[`, ikke mellomrom
eller `\t` som tekst - bruk et lite Python-script for å garantere riktig
byte-format i stedet for å redigere for hånd):

```python
with open('keymap.DITTSPRÅK.h', 'r', encoding='utf-8') as f:
    lines = f.readlines()
TAB = '\t'
lines[LINJENUMMER - 1] = f'        key <AC10>               {{{TAB}[                  ae,              AE ] }};\\\n'
with open('keymap.DITTSPRÅK.h', 'w', encoding='utf-8') as f:
    f.writelines(lines)
```

**Viktig:** denne teksten er en del av én sammenhengende C-streng som
strekker seg over tusenvis av linjer. Hver linje MÅ ende med nøyaktig étt
`\`-tegn (linjefortsettelse) - ikke null, ikke to. Bruk `cat -A filnavn.h`
for å sammenligne linjeslutten din mot en uendret linje i samme fil før du
er fornøyd.

### 4. Endre den synlige knapp-teksten i layout-filen

Finn samme fysiske tast i `layout.DITTSPRÅK.h` (søk etter samme
`KEY_SEMICOLON`/`KEY_APOSTROPHE`/etc. - scancode-navnet, ikke keysym-navnet):

```c
{";", ":", 1.0, Code, KEY_SEMICOLON},
```
blir:
```c
{"æ", "Æ", 1.0, Code, KEY_SEMICOLON},
```

### 5. Bygg og test

```bash
make LAYOUT=DITTSPRÅK
./wvkbd-DITTSPRÅK   # test direkte, uten å installere først
```

Dukker riktig tegn opp når du trykker på riktig knapp? Da er du ferdig -
`sudo make LAYOUT=DITTSPRÅK install`.

### Bidra tilbake

Har du laget et layout for et annet språk? Lag gjerne en pull request med
dine `keymap.DITTSPRÅK.h` / `layout.DITTSPRÅK.h` / `config.DITTSPRÅK.h`-filer
i dette repoet, så samler vi flere språk på ett sted.

## Lisens

Layout-filene i dette repoet er avledet fra `wvkbd` sitt eget
`deskintl`-oppsett og følger samme lisens som oppstrøms-prosjektet
(se `LICENSE`/`COPYING` i [jjsullivan5196/wvkbd](https://github.com/jjsullivan5196/wvkbd)).
