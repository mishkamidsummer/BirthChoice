# BirthChoice

**Mishka Midsummer · The Sims 2 · v0.7.0**  
**Programming languages** · [C (C11)](./BirthChoice-0.7.0-Source.zip) and inline x86 assembly for the ASI · Python for packaging and tests · Bash for builds

[English](#english) · [Deutsch](#deutsch)

## English

Decide whether to keep the gender the game picked for each newborn or switch it before the game finishes creating the baby. Twins get a separate choice for each baby.

BirthChoice now uses the original **GenderChoice** module and the four UI themes from [Genesis 0.11.0](https://github.com/mishkamidsummer/Genesis/releases/tag/v0.11.0). It works on its own. Hair, eyes, skin and facial inheritance stay with the game unless you install other modules.

> **Already using Genesis 0.11.0 with GenderChoice?** You already have this update. Keep your ASI and INI. A second copy can interfere with the dialog.

## Download

| Windows edition | Game version | Installation ZIP |
| --- | --- | --- |
| Ultimate Collection | 1.17.0.66 | **[Download UC](https://github.com/mishkamidsummer/BirthChoice/releases/download/v0.7.0/BirthChoice-0.7.0-UC.zip)** |
| EA App / Origin Legacy | 1.18.0.189 | **[Download EA / Origin Legacy](https://github.com/mishkamidsummer/BirthChoice/releases/download/v0.7.0/BirthChoice-0.7.0-EA-Legacy.zip)** |
| Steam Legacy | 1.18.0.187 | **[Download Steam Legacy · 0.6.3](https://github.com/mishkamidsummer/BirthChoice/releases/download/v0.6.3/BirthChoice-0.6.3-Steam-Legacy.zip)** |

**Steam Legacy only** · Use the [separate 0.6.3 release](https://github.com/mishkamidsummer/BirthChoice/releases/tag/v0.6.3). Close the game and place `MishkaMidsummer_BabyGenderChoice.asi` in your 32-bit ASI loader’s plugin folder. Keep just one copy. This version uses the original dialog and has no INI. Skip the 0.7.0 installation and theme instructions below.

**UC and EA / Origin Legacy** · Each 0.7.0 ZIP contains one ASI and one English INI. Choose only the ZIP for your edition. GitHub’s automatic “Source code” downloads are for developers.

[Release notes](https://github.com/mishkamidsummer/BirthChoice/releases/tag/v0.7.0) · [English INI](./MishkaMidsummer_Genesis.ini) · [SHA-256 checksums](./SHA256SUMS.txt)

## At birth

The Classic previews show version 0.7.0. Steam Legacy 0.6.3 has the earlier interface.

![Classic English dialog offering to keep the girl the game chose or switch to a boy](./BirthChoice-Classic-EN.png)

- **Keep** accepts the result shown. Pressing Escape or closing the window with **X** also keeps it.
- **Change** switches a girl to a boy or a boy to a girl. The choice applies to this baby only.
- The window title says **Genesis** because BirthChoice ships the same module. The dialog uses English by default and switches to German when you play in German.

*Both Classic previews use the compiled dialog layout and example data. Windows scaling can affect the in-game appearance.*

<details>
<summary>Steam Legacy · 0.6.3</summary>

<img src="./BirthChoice-Steam-EN.png" width="560" alt="Keep the game’s choice or change to a boy in the original BirthChoice dialog">

*Original dialog preview for Steam Legacy.*

</details>

## Install or update 0.7.0

1. Close the game and back up your neighborhood. A working 32-bit ASI loader is required separately.
2. Remove older copies of BirthChoice, including `BabyGenderChoice.asi` and `MishkaMidsummer_BabyGenderChoice.asi`. Use just one gender module. Keep unrelated ASIs in place.
3. Extract the matching ASI into the folder your ASI loader scans. Keep its original filename. UC uses `MishkaMidsummer_Genesis_GenderChoice_UC.asi`. EA / Origin Legacy uses `MishkaMidsummer_Genesis_GenderChoice_Legacy.asi`.
4. Place `MishkaMidsummer_Genesis.ini` beside the ASI. **If that file already exists, keep it and edit the two settings below in their existing sections.** Replacing the file can reset your other Genesis settings.
5. Start the game. Restart after any changes to the INI.

## Choose a theme in 0.7.0

```ini
[UI]
Theme=Classic

[Dialogs]
Gender=1
```

| Theme | Appearance |
| --- | --- |
| `Classic` | Original blue, the default |
| `Starship` | Dark |
| `Clean` | Light |
| `Pink` | Rose |

Theme names are case-insensitive. Missing or unknown values use Classic. All Genesis modules in the same folder share this setting. Set `Gender=0` to accept the game’s choice automatically without opening the window.

## Source and verification

[BirthChoice 0.7.0 source and offline tests](./BirthChoice-0.7.0-Source.zip) · [Genesis 0.11.0](https://github.com/mishkamidsummer/Genesis/releases/tag/v0.11.0)

The ASIs match the corresponding Genesis release files byte for byte. Offline checks covered both game profiles, both languages, all four themes, the INI settings and button handling. This standalone package has not had a separate in-game playtest.

The [BirthChoice 0.6.3 source archive](./BirthChoice-0.6.3-Source.zip) and [birth_choice.c](./birth_choice.c) document the previous implementation. The 0.6.3 Steam gameplay report applies only to that version.

## Deutsch

![Deutscher Classic-Dialog mit der Wahl, einen Jungen beizubehalten oder zu einem Mädchen zu wechseln](./BirthChoice-Classic-DE.png)

Bei jeder Geburt zeigt das Spiel seine ursprüngliche Auswahl an. **Beibehalten**, Escape oder **X** übernehmen sie. **Ändern** wechselt direkt zum anderen Geschlecht. Bei Mehrlingen entscheidest du für jedes Baby einzeln.

**Steam Legacy 1.18.0.187** · [Version 0.6.3 herunterladen](https://github.com/mishkamidsummer/BirthChoice/releases/download/v0.6.3/BirthChoice-0.6.3-Steam-Legacy.zip). Bei geschlossenem Spiel nur die ASI in den aktiven Plugin-Ordner des 32-Bit-ASI-Loaders legen. Die ältere Version hat keine INI. Die folgenden Schritte gelten für 0.7.0.

Wer Genesis 0.11.0 mit GenderChoice nutzt, hat diese Version bereits. Der Fenstertitel „Genesis“ und die Dateinamen sind korrekt.

1. Spiel schließen und Nachbarschaft sichern. Nur die ZIP für die Ultimate Collection oder EA/Origin Legacy herunterladen. Steam Legacy wird in Version 0.7.0 nicht unterstützt.
2. Die alte BirthChoice-ASI entfernen. Die neue ASI mit unverändertem Namen in den aktiven Ordner des 32-Bit-ASI-Loaders legen.
3. Die englische INI daneben ablegen. Eine vorhandene `MishkaMidsummer_Genesis.ini` behalten und die Einträge darin anpassen.
4. Unter `[UI]` das Design über `Theme` wählen. `Classic` ist voreingestellt. `Gender=0` unter `[Dialogs]` überspringt die Abfrage. Änderungen werden beim nächsten Spielstart wirksam.

---

> **AI disclosure** · AI generated the mod-specific code, tests and documentation for this update. Mishka Midsummer designed the features. The source archive includes MinHook and HDE notices and font credits.
>
> **KI-Hinweis** · Der mod-spezifische Code, die Tests und die Dokumentation dieses Updates wurden mit KI erstellt. Konzept und Funktionsvorgaben stammen von Mishka Midsummer. Die Hinweise zu MinHook, HDE und der Schrift stehen im Quellarchiv.
