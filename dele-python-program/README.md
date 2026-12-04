# Del Python-programmet ditt med folk som ikke koder

Du har laget et spill eller et program i Python. Nå vil du at mormor, lillebror eller vennen som aldri har åpnet en terminal skal kunne prøve det. De skal **laste ned én fil og dobbeltklikke**, uten å installere Python.

Denne guiden viser hvordan du lager:

- `mittspill-windows.exe` for Windows
- `mittspill-mac.zip` for Mac

Filene legges på GitHub-siden til prosjektet ditt, under **Releases**. Et ferdig eksempel finner du på [terminal_dungeon](https://github.com/hausnes/terminal_dungeon/releases/latest).

---

## Slik fungerer det

Verktøyet **PyInstaller** pakker programmet ditt, Python selv og alle bibliotekene du bruker inn i én programfil. Den som laster ned, trenger altså ikke noe annet.

PyInstaller har én begrensning: **det lager bare programfiler for det operativsystemet du kjører det på.** På en Mac får du en Mac-fil, og på en Windows-PC får du en `.exe`. For å slippe å låne en PC og en Mac bruker vi **GitHub Actions**. Det er gratis maskiner hos GitHub som bygger programmet for både Windows og Mac hver gang du pusher.

```
Du pusher koden ─► GitHub Actions bygger på Windows og Mac ─► Filene havner under «Releases»
```

## Dette trenger du

- [ ] Programmet ligger i et **repo på GitHub**, og du kan pushe til det.
- [ ] Programmet startes fra **én fil**, for eksempel `main.py`.
- [ ] Programmet virker når du kjører det på din egen maskin.

---

## Steg 1: Gjør koden klar

De fleste programmer trenger noen små endringer før de kan pakkes. Gå gjennom punktene under.

### 1a. Bilder, lyd og andre filer: bruk riktig filsti

Dette er den **vanligste feilen**. Kode som dette virker hos deg, men ikke i den ferdige programfila:

```python
bilde = pygame.image.load("assets/spiller.png")   # ❌ virker ikke etter pakking
```

Når noen dobbeltklikker på programmet, leter Python etter `assets/` i feil mappe, ofte i hjemmemappa til brukeren. Løsningen er å lage en liten hjelpefunksjon i **hovedfila** (`main.py`) som alltid finner riktig mappe:

```python
import sys
from pathlib import Path

def ressurs(sti):
    """Finner filer både når vi kjører main.py og når programmet er pakket."""
    mappe = Path(getattr(sys, "_MEIPASS", Path(__file__).resolve().parent))
    return mappe / sti
```

Bruk den overalt der du åpner en fil som følger med programmet:

```python
bilde = pygame.image.load(ressurs("assets/spiller.png"))   # ✅
lyd   = pygame.mixer.Sound(ressurs("assets/hopp.wav"))     # ✅
with open(ressurs("data/ord.txt"), encoding="utf-8") as f: # ✅
    ordliste = f.read().splitlines()
```

> 💡 Legg alle bilder, lyder, fonter og datafiler i **én mappe** (for eksempel `assets/`) ved siden av `main.py`. Da trenger du bare å fortelle byggeskriptet om den ene mappa.

> ⚠️ Har du `ressurs()` i en annen fil enn `main.py`, peker `__file__` til den fila sin mappe. Det enkleste er å ha funksjonen i `main.py` og importere den derfra.

### 1b. Lagrer programmet noe? Skriv til hjemmemappa

Highscore, lagrede spill og innstillinger kan ikke lagres inne i programfila. Den blir pakket ut på nytt hver gang programmet starter. Lagre heller i hjemmemappa til brukeren:

```python
from pathlib import Path

HIGHSCORE_FIL = Path.home() / ".mittspill_highscore.json"   # ✅ blir liggende
```

Punktumet foran filnavnet gjør fila skjult, så den ikke roter til hjemmemappa.

### 1c. Lag en `requirements.txt` hvis du bruker bibliotek fra `pip`

Bruker du for eksempel `pygame`, `rich` eller `requests`, må byggemaskinene få vite det. Lag fila `requirements.txt` ved siden av `main.py`, med ett bibliotek per linje:

```text
pygame
rich
```

Bruker du **`curses`**, trengs en ekstra pakke på Windows. Legg til denne linja (nøyaktig slik):

```text
windows-curses; sys_platform == "win32"
```

Bruker du bare ting som følger med Python (`random`, `time`, `tkinter`, `json` osv.), trenger du ikke `requirements.txt`.

### 1d. Terminalprogram? Ikke lukk vinduet med en gang

Når et terminalprogram er ferdig, lukkes vinduet med en gang på Windows. Den som spiller, rekker ikke å se sluttresultatet. Legg til dette helt til slutt:

```python
input("\nTrykk Enter for å avslutte ...")
```

### 1e. (Valgfritt) Test lokalt først

Du kan sjekke at pakkingen virker på din egen maskin før du involverer GitHub:

```bash
pip install pyinstaller
pyinstaller --onefile main.py                            # terminalprogram
pyinstaller --onefile --windowed main.py                 # vindusprogram (pygame/tkinter)
pyinstaller --onefile --add-data "assets:assets" main.py # med assets-mappe
```

Programfila havner i mappa `dist/`. Start den **fra en annen mappe** eller med dobbeltklikk. Da ser du om filstiene fra steg 1a er riktige.

Legg til disse linjene i `.gitignore`, slik at byggefilene ikke havner i repoet:

```text
build/
dist/
*.spec
```

---

## Steg 2: Legg til byggeskriptet

1. Lag mappene `.github/workflows/` i roten av repoet ditt. Husk punktumet foran `github`.
2. Kopier fila [`bygg.yml`](bygg.yml) fra denne mappa inn dit, slik at du får `.github/workflows/bygg.yml`.
3. Åpne fila og endre de fire linjene under `env:`:

```yaml
env:
  APP_NAME: mittspill  # Navnet på programfila. Bare bokstaver, tall, - og _
  ENTRY: main.py       # Fila du starter programmet med
  MODE: terminal       # «terminal» (print/input/curses) eller «vindu» (pygame, tkinter, ...)
  DATA: ""             # Mappe med bilder/lyd/fonter, f.eks. "assets". Tom om du ikke har en.
```

| Programmet ditt bruker ... | `MODE` |
|---|---|
| `print()` og `input()` | `terminal` |
| `curses`, `rich`, `blessed` eller andre terminalbibliotek | `terminal` |
| `pygame`, `tkinter`, `arcade`, `customtkinter` | `vindu` |

Eksempel for et pygame-spill med bildene i `assets/`:

```yaml
env:
  APP_NAME: romkrig
  ENTRY: main.py
  MODE: vindu
  DATA: "assets"
```

Repoet ditt ser da omtrent slik ut:

```
mittspill/
├── .github/
│   └── workflows/
│       └── bygg.yml
├── assets/
│   ├── spiller.png
│   └── hopp.wav
├── .gitignore
├── main.py
└── requirements.txt
```

---

## Steg 3: Push og sjekk at byggingen virker

```bash
git add .
git commit -m "Bygg programfiler med GitHub Actions"
git push
```

1. Gå til repoet på GitHub og trykk på fanen **Actions**.
2. Der ser du en kjøring som heter *Bygg programmet*. Det tar 2–5 minutter.
3. ✅ Grønn hake: alt virker. Trykk på kjøringen og scroll ned til **Artifacts**. Der kan du laste ned og teste filene.
4. ❌ Rødt kryss: trykk på kjøringen, så på jobben som feilet (Windows eller Mac), og se hvilket steg som ble rødt. Se [Feilsøking](#feilsøking) under.

---

## Steg 4: Lag en release som andre kan laste ned

Når programmet er klart til å deles, lager du en **versjonstag**. Taggen **må** starte med `v`:

```bash
git tag v1.0.0
git push origin v1.0.0
```

Etter noen minutter ligger en ny release under **Releases** på forsiden av repoet. Den har begge filene og en kort bruksanvisning for den som skal laste ned.

Neste gang du har forbedret programmet, pusher du som vanlig og lager en ny tag: `v1.0.1`, `v1.1.0` osv.

> 💡 Du kan også lage taggen på GitHub: **Releases → Draft a new release → Choose a tag** → skriv `v1.0.0` → **Create new tag** → **Publish release**.

Del lenken til `https://github.com/BRUKERNAVN/REPO/releases/latest`. Den peker alltid på den nyeste versjonen.

---

## Steg 5: Fortell brukerne hva de skal gjøre første gang

Programmet ditt er ikke «signert», for det koster penger hos Apple og Microsoft. Derfor viser både Windows og Mac en advarsel første gang. Det er helt normalt. Releasen inneholder allerede denne teksten, men det er lurt å ha den i `README.md` også:

```markdown
## Last ned og spill

Last ned fra [Releases](https://github.com/BRUKERNAVN/REPO/releases/latest). Du trenger ikke installere Python.

| System | Fil | Første gang |
|---|---|---|
| Windows | `mittspill-windows.exe` | Ved advarselen «Windows beskyttet PC-en»: trykk *Mer info → Kjør likevel*. |
| Mac (M1 eller nyere) | `mittspill-mac.zip` | Pakk ut og dobbeltklikk. Trykk *Ferdig*, gå til *Systeminnstillinger → Personvern og sikkerhet*, rull ned og trykk *Åpne likevel*. |
```

---

## Feilsøking

| Problem | Årsak og løsning |
|---|---|
| `FileNotFoundError` når programmet starter | Du åpner en fil uten `ressurs()`, se **1a**. Sjekk også at `DATA` i `bygg.yml` peker på riktig mappe. |
| `ModuleNotFoundError: No module named 'pygame'` (eller et annet bibliotek) | Biblioteket mangler i `requirements.txt`, se **1c**. |
| `ModuleNotFoundError: No module named '_curses'` på Windows | Legg til `windows-curses; sys_platform == "win32"` i `requirements.txt`. |
| Vinduet blinker og forsvinner | Terminalprogram: legg til `input()` på slutten, se **1d**. Ellers krasjer programmet. Start det fra en terminal, så ser du feilmeldingen: `.\mittspill-windows.exe` på Windows og `./mittspill` på Mac. |
| Highscore blir borte | Du lagrer ved siden av programmet. Lagre i `Path.home()`, se **1b**. |
| Et svart konsollvindu åpner seg bak pygame-vinduet | Sett `MODE: vindu`. |
| Ingen release dukker opp | Taggen må starte med `v` (`v1.0.0`, ikke `1.0.0`), og du må pushe taggen: `git push origin v1.0.0`. |
| Release-jobben feiler med «403» eller «Resource not accessible» | På GitHub: **Settings → Actions → General → Workflow permissions** → velg **Read and write permissions**. |
| Antivirus stopper eller sletter `.exe`-fila | PyInstaller-filer blir av og til feilaktig flagget. Prøv en ny versjon (ny tag), eller la mottakeren legge fila til som unntak. |
| Programmet bruker noen sekunder på å starte | Det er normalt. Fila pakker seg selv ut før den starter. |
| «Feil arkitektur» eller programmet starter ikke på en gammel Mac | Mac-fila er laget for Mac med M1 eller nyere. Se ekstrapunktet under. |
| Steget «Installer PyInstaller ...» feiler | Ofte er et navn i `requirements.txt` feil stavet. Sjekk at `pip install -r requirements.txt` virker hos deg. |

## Ekstra (valgfritt)

**Eget ikon:** Lag `ikon.ico` (Windows) og `ikon.icns` (Mac), og legg til `ARGS+=(--icon ikon.ico)` eller `ARGS+=(--icon ikon.icns)` i byggesteget i `bygg.yml`. Bruk en `if`-test på `$RUNNER_OS` slik som de andre linjene der.

**Eldre Mac med Intel-prosessor:** Legg til en tredje maskin under `include:` i `bygg.yml`. Da får releasen også fila `mittspill-mac-intel.zip`:

```yaml
          - os: macos-15-intel
            label: Mac-Intel
            fil: mac-intel.zip
```

**Kjøre testene først:** Har du tester med `unittest`, kan du legge inn et steg før «Bygg programfil». Da blir det ikke laget noen release hvis testene feiler:

```yaml
      - name: Kjør tester
        run: python -m unittest -v
```

---

## Sjekkliste

- [ ] Alle filer som følger med, åpnes med `ressurs(...)`.
- [ ] Lagring skjer i `Path.home()`.
- [ ] `requirements.txt` inneholder alle bibliotek fra `pip`.
- [ ] `.github/workflows/bygg.yml` er kopiert inn, og `APP_NAME`, `ENTRY`, `MODE` og `DATA` er endret.
- [ ] Actions viser grønn hake.
- [ ] Jeg har lastet ned filene fra **Artifacts** og testet minst én av dem.
- [ ] Jeg har pushet en tag som `v1.0.0`, og releasen har to filer.
- [ ] `README.md` forklarer hvordan man laster ned og åpner programmet første gang.
