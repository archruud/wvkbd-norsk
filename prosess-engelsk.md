# How wvkbd-norsk was made

A technical walkthrough of the process behind `keymap.norsk.h`,
`layout.norsk.h`, and `config.norsk.h` — the three files that give `wvkbd`
a full Norwegian keyboard layout. Written to document *how*, not just
*what*, so the method can be reused or verified by others.

## Starting point

`wvkbd` ships with two ready-made setups: `mobintl` (compact,
mobile-oriented) and `deskintl` (full-size, meant for desktop/tablet use).
Neither has a Norwegian layout.

The choice fell on building on top of `deskintl`, since it's already
shaped like a regular full-size keyboard — nearly identical key layout to
a physical Norwegian keyboard, just with the wrong letters on three keys.

```bash
cp keymap.deskintl.h keymap.norsk.h
cp layout.deskintl.h layout.norsk.h
cp config.deskintl.h config.norsk.h
```

The reason for copying instead of writing from scratch: `keymap.deskintl.h`
is ~2900 lines and `layout.deskintl.h` is ~1000 lines, most of it
boilerplate (keyboard geometry, a Cyrillic alternate layout, dead-key
combo popup menus for accented characters). Writing this by hand would
have been both time-consuming and an unnecessary source of errors. Only
the keys that actually needed to be different required changing.

## How wvkbd actually works internally

Two files control two different things, and both have to agree:

- **`keymap.norsk.h`** contains an entire XKB keyboard definition (the
  same text format as `/usr/share/X11/xkb/`) embedded as one large,
  line-continued C string. This is what the keyboard *actually sends*
  when a physical (or virtual) key is pressed — what turns a keypress
  into the letter "æ" in the system.
- **`layout.norsk.h`** contains `keys_full[]` — a C array describing the
  *visible* keyboard: what text is shown on each button, how wide it is,
  and which hardware scancode (e.g. `KEY_SEMICOLON`) it sends when you
  press it.

In other words: `layout.norsk.h` decides *where you click*, and
`keymap.norsk.h` decides *what happens* when that scancode reaches the
rest of the system. Both need to be changed in tandem for the same
physical key, or you end up clicking a button labeled "æ" that in
practice sends ";".

## Finding the correct physical key position

A real Norwegian keyboard differs from a US layout in three places, all
on the same physical row as the letters:

| Physical position (XKB name) | Scancode (Linux) | US character | Norwegian character |
|---|---|---|---|
| Right of P | `<AD11>` | `KEY_LEFTBRACE` | å / Å |
| Right of L | `<AC10>` | `KEY_SEMICOLON` | æ / Æ |
| Right of that | `<AC11>` | `KEY_APOSTROPHE` | ø / Ø |

These positions aren't something you guess at — they're standard XKB
naming (the same abbreviations are used in any Linux system's keyboard
configuration) and match the physical layout of a real Norwegian keyboard.

## Finding the correct XKB names for æ, ø, å

Every Unicode letter has a fixed, documented name in X11's `keysymdef.h`
— stable names that have existed for decades:

```
æ → ae      Æ → AE
ø → oslash  Ø → Ooblique
å → aring   Å → Aring
```

## Editing the xkb_symbols section (keymap.norsk.h)

In the large XKB text block, three lines needed changing:

```
BEFORE: key <AD11>  { [ bracketleft,  braceleft ] };
AFTER:  key <AD11>  { [      aring,      Aring ] };

BEFORE: key <AC10>  { [  semicolon,      colon ] };
AFTER:  key <AC10>  { [         ae,        AE ] };

BEFORE: key <AC11>  { [ apostrophe,   quotedbl ] };
AFTER:  key <AC11>  { [    oslash,  Ooblique ] };
```

### The pitfall: byte format in a line-continued C string

The first attempt at editing these lines with `sed` and a text string
containing `\t` (to insert a tab character) went wrong in a sneaky way:
`sed` inserted the two *characters* `\` and `t` into the file, not an
actual tab character. Similarly, the line-ending `\` (line continuation,
critical for the C compiler to understand that the string continues on
the next line) got inserted twice instead of once.

This is easy to miss because the terminal displays `\t` and a real tab
character deceptively similarly in many fonts. The fix was to verify
byte-for-byte using `cat -A`, which shows hidden characters explicitly
(tab shows as `^I`, line ending as `$`):

```bash
sed -n '1203p' keymap.norsk.h | cat -A
#        key <AD11>   {^I[   aring,   Aring ] };\$
#                       ^tab character           ^ exactly one backslash
```

The edits were ultimately made with a small Python script instead of
`sed`, to guarantee exact control over every single byte:

```python
TAB = '\t'
lines[1202] = f'        key <AD11>               {{{TAB}[               aring,           Aring ] }};\\\n'
```

## Editing the visible button labels (layout.norsk.h)

Three corresponding lines in the `keys_full[]` array, this time plain,
simple C syntax without the same byte-sensitivity:

```c
// BEFORE:
{"[", "{", 1.0, Code, KEY_LEFTBRACE},
{";", ":", 1.0, Code, KEY_SEMICOLON},
{"'", "''", 1.0, Code, KEY_APOSTROPHE, &layouts[ComposeBracket]},

// AFTER:
{"å", "Å", 1.0, Code, KEY_LEFTBRACE},
{"æ", "Æ", 1.0, Code, KEY_SEMICOLON},
{"ø", "Ø", 1.0, Code, KEY_APOSTROPHE, &layouts[ComposeBracket]},
```

The scancode name (`KEY_SEMICOLON` etc.) is deliberately *not* changed —
it's the same physical key that stays the same, only the displayed text
and the symbol ultimately sent (via `keymap.norsk.h`) changes.

## Verification before delivery

Two independent tests were run before the files were considered ready:

**1. Actual compilation** via the project's own `Makefile`:
```bash
make LAYOUT=norsk
```
This builds a real, runnable binary (`wvkbd-norsk`) using the exact same
toolchain any other user of `wvkbd` would use. The only reliable test of
whether the code actually works in practice.

**2. Independent XKB syntax check** with a small C test program that
loads the XKB text directly via `libxkbcommon` (the same library `wvkbd`
uses internally), to catch any syntax errors in the keyboard definition
itself that a regular C compiler wouldn't flag (since it's just a text
string from C's point of view).

This second test produced a somewhat ambiguous result — documented openly
in the deliverable itself rather than glossed over, since being honest
about uncertainty matters more than appearing fully confident. What
mattered was that the actual `make` build (test 1) completed without
errors, and that the user confirmed æ, ø, and å worked correctly in
practical use after installation.

## Height adjustment (separate from the layout itself)

Finally, the request for a shorter on-screen keyboard height was solved
*without* touching any of the three files at all — `wvkbd` has a built-in
command-line flag for this:

```bash
wvkbd-norsk -L 320   # height in pixels, landscape screen orientation
```

No compilation needed for this adjustment — just a flag added to the
startup command.
