# FreeGEOS Test

**Hilfe neu gesetzt (2. Januar 2027):** Inhaltsverzeichnis mit eingerückten blauen Pfeilen, Schrift und Abstände wie in den Originalhilfen. Die Taste F1 und das Fragezeichen öffnen sie wie bisher. Am Programm ändert sich nichts, es genügt, `fertig/FGTESTH.000` nach `USERDATA\HELP` zu kopieren. Der Text steht in `hilfe/freegeos-test.txt`, gebaut wird mit
`python3 tools/hilfe.py hilfe/freegeos-test.txt "FreeGEOS Test Hilfe" fertig/FGTESTH.000`.

**Version 1.4.8 (2. Januar 2027):** F1 öffnet jetzt wirklich die Hilfe zur aktuellen Seite, genau wie H und ?, nicht mehr nur das Inhaltsverzeichnis. Dafür trägt das Programm das Thema kurz vorher an der Ansicht ein (`ATTR_GEN_HELP_CONTEXT`) und benutzt denselben Weg wie das Fragezeichen, statt `HelpSendHelpNotification()` zu rufen.

**Version 1.4.7 (29. Dezember 2026):** Ursache des Schraffurbands beim wiederholten Info-Öffnen gefunden und behoben: Der GString des Info-Logos fehlte die Endemarke `GSEndString()` (die Programmsymbole hatten sie schon). Minimal-App unter ISUI 1280×1024: ohne Endemarke 8/8 Varianten mit Artefakten ab dem 2. Öffnen, mit Endemarke zweimal 5× pixelgleich sauber, Logo sichtbar und transparent; PackBits, Moniker in Interface, ohne Maske, color4, kleineres Logo und GIT_NOTIFICATION blieben alle fehlerhaft. Nur diese eine Zeile im Logo plus Versionsnummer geändert, sonst unverändert. Lokal, nichts hochgeladen; Johannes' Retest entscheidet.

> **Version 1.4.5** (29. Dezember 2026): Info-Fenster nicht mehr modal (Muster Wimmelbildpuzzle 1.1.4, eigene ESC-Klasse GTDialogClass). Bei Johannes fror 1.4.4 beim ersten Info-Öffnen ein (untere Hälfte leer), nach Neustart Schraffurband. Ohne GIA_MODAL deaktiviert/schraffiert die Oberfläche das Hauptfenster nicht; Eingaben sperrt das Programm selbst (infoModal), ESC/Fensterkreuz schließen nur die Info. Hilfe `fertig/FGTESTH.000` unverändert nach `USERDATA\HELP`, alte „FGTest Hilfe“ dort löschen. Lokal, nichts hochgeladen; Johannes' Retest entscheidet.
>
> **Version 1.4.4** (29. Dezember 2026): Schraffurband samt Diagonale auch in 1.4.3 noch sichtbar (Johannes' Screenshot, zweites Info-Öffnen). In Basebox mit 3000 Zyklen reproduziert: Jede Größenmeldung der Ansicht invalidierte die Seite, auch ohne Größenänderung beim Info-Öffnen/-Schließen; die Oberfläche schraffiert die ungültige Fläche, bis das verzögerte Neumalen läuft. Jetzt invalidiert nur eine echte Größen-/Dokumentänderung; dazu kein BringToTop/Voll-Neuzeichnen beim Info-Schließen und kein Voll-Neuzeichnen bei Seitenwechsel/Status bei offener Info. Info bei 3000 Zyklen dreimal sauber, ESC/Seite 2/F1 geprüft. Hilfe `fertig/FGTESTH.000` unverändert nach `USERDATA\HELP`, alte „FGTest Hilfe“ dort löschen. Lokal, nichts hochgeladen; Johannes' Retest entscheidet.

**Systeminformation und Vorführung des FreeGEOS-SDK** – geschrieben in GOC/C für FreeGEOS (PC/GEOS 2.x und neuer).

FreeGEOS Test liest aus, auf welchem Rechner oder Emulator FreeGEOS läuft (DOSBox, Basebox, 86Box, QEMU …), zeigt alles auf zehn Seiten an, speichert, kopiert und druckt den Bericht und führt dabei vor, was mit dem FreeGEOS-SDK möglich ist.

Es ist die FreeGEOS-Ausgabe von *GeoWorks 1.x Test* (GWTEST.GEO) für GeoWorks Ensemble 1.2.

## Seiten

| Taste | Seite | Inhalt |
|---|---|---|
| 1 | Übersicht | Rechner/Emulator, Prozessor, Speicher, Grafik, Versionen, Datum |
| 2 | System | CPU (auch CPUID), Koprozessor, BIOS-Kennung, Emulator, Schnittstellen, DOS |
| 3 | Speicher | INT 12h, CMOS, INT 15h, XMS, EMS, GEOS-Speicherverwaltung |
| 4 | Bildschirm | GEOS-Bildschirmtreiber, VESA-BIOS, Auflösung, Farbtiefe |
| 5 | GEOS | Kernel-/UI-Version, Verzeichnis, Oberfläche, Geräte aus der GEOS.INI |
| 6 | Leistung | Schleifen/s, Geschwindigkeitsindex, Gleitkomma, Grafik, Speicher, Datei – mit Animation |
| 7 | Grafik | 16 Farben, RGB-Verläufe, Formen, Muster, Schriften, gedrehter Text, Bitmaps 1/4/24 Bit |
| 8 | Eingabe | Tastencodes, Maus, Mausrad, Malfläche (eigene Vis-Klasse mit Mausgriff) |
| 9 | Schriften | alle Schriften mit Datei, ID, Art (Bitmap/Nimbus/TrueType) und Muster, mit dem echten Rollbalken der Oberfläche |
| 0 | Klang | Ton, Tonleiter, Melodie, Akkord über die Sound-Bibliothek |

Weitere Tasten: N/P blättern, Pfeile, +/-, Bild auf/ab, Pos1/Ende, Mausrad rollen, M messen, S speichern, K kopieren, H/?/F1 Hilfe, I Info (Esc schließt das Info-Fenster), Esc Übersicht.

## Vorgeführte SDK-Teile

- eigene Vis-Klasse mit Mausgriff in einer GenView, skaliert auf die Fenstergröße; auf der Schriftenseite ist das Dokument höher als die Ansicht, damit der echte Rollbalken der GenView die Liste rollt (in jeder UI in deren eigenem Stil), während Reiter, Kopf- und Fußzeile feststehen
- Bildschirmschrift nur noch PC/GEOS-Systemschriften (Berkeley für Texte und Werte, Esquire für Reiter, Beschriftungen und Fußzeile, University für Titel und Überschriften, Bison für die Tastenliste), in echten Bitmap-Größen gezeichnet, damit sie bei jeder Fenstergröße scharf bleibt; URW nur noch im Druck und als Beispiel auf der Grafikseite
- GenPrimary mit Menüs, Info-Dialog mit Logo, Programmsymbole aus einem PCX
- PrintControl (mehrseitiger Bericht), Zwischenablage, Datei-Ein-/Ausgabe
- GEOS.INI, Laendereinstellungen (`LocalFormatDateTime`, `LocalGetNumericFormat`)
- `GrEnumFonts`, Bitmap-Größen aus den `.FNT`-Dateien, TrueType-Namen aus den `.TTF`-Dateien
- Sound-Bibliothek (`SoundAllocMusic`), Math-Bibliothek, Timer
- echte GeoWrite-Hilfe `fertig/FGTESTH.000` (Langname „FreeGEOS Test Hilfe“, Kontexte TOC und je Seite, dazu Bedienung, Bericht und Begriffe), alle Texte in einer Ressource für den ResEdit
- BIOS-, DOS-, VESA-, XMS- und EMS-Abfragen, CPUID per Watcom `#pragma aux`

## Installation

`fertig/gtsfree.geo` (oder die Fehlerprüf-Version `gtsfreeec.geo`) in den Ordner `WORLD` der FreeGEOS-Installation kopieren und die echte GeoWrite-Hilfe `fertig/FGTESTH.000` (Langname „FreeGEOS Test Hilfe“; alte „FGTest Hilfe“ in `USERDATA\HELP` löschen) in den Ordner `USERDATA\HELP`; dann öffnen das Fragezeichen in der Titelleiste das Inhaltsverzeichnis (TOC, mit anklickbaren Themennamen) und H/?/F1 die Hilfe zur jeweiligen Seite. Gebaut gegen FreeGEOS CI-latest (Nov. 2026).

## Bauen

Mit dem FreeGEOS-SDK aus [bluewaysw/pcgeos](https://github.com/bluewaysw/pcgeos):

```
copy GTSFree %LOCAL_ROOT%\Appl\GTSFree
cd %LOCAL_ROOT%\Appl\GTSFree
mkmf
pmake                (gtsfreeec.geo)
pmake gtsfree.geo    (normale Version)
```

`GTSFree/gtsfree.goc` ist im GEOS-Zeichensatz (Mac Roman) gespeichert. Zum Lesen und Bearbeiten liegt dieselbe Datei in UTF-8 unter `quelle-utf8/`; `tools/to_geos.sh` wandelt sie zurück.

## Ordner

| Ordner | Inhalt |
|---|---|
| `GTSFree/` | Projekt für das SDK (gtsfree.goc, gtsfree.gp, Icons, Logo) |
| `quelle-utf8/` | Quelltext in UTF-8 |
| `fertig/` | fertige gtsfree.geo und gtsfreeec.geo (nach `WORLD`) sowie FGTESTH.000, die echte GeoWrite-Hilfe (nach `USERDATA\HELP`) |
| `hilfe/` | Quelle der Hilfedatei „FreeGEOS Test Hilfe“ mit allen Kontexten (`freegeos-test.txt`, gebaut mit `tools/hilfe.py`) |
| `icon/` | Programmsymbol GTS1ICON.PCX |
| `bilder/` | Hilfe-Screenshots (hilfe-toc.png, hilfe-system.png, farbkorrigiert) |
| `tools/` | pcx2goc.py (PCX → GEOS-Moniker), to_geos.sh |

Ausführliche Beschreibung: [LIESMICH.TXT](LIESMICH.TXT)

## Kennung

Token `GTSF`, Hersteller-ID 16506.

## Lizenz

MIT – © 2026 by Möllerjaner, Johannes Möller, Syhra
