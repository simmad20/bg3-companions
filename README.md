# BG3 Companions

Persönliche Companion-Seiten für *Baldur's Gate 3* – Checkliste, Build-Wege, Level-Guide, Ausrüstung mit Upgrade-Pfaden, Alchemie, Kampf-Referenz und Atlas.

**Übersicht:** https://simmad20.github.io/bg3-companions/

| Companion | Seite | Ordner |
|---|---|---|
| Droughnir – Roter Drachenblütiger, Eidbrecher-Paladin | https://simmad20.github.io/bg3-companions/droughnir/ | `droughnir/` |
| Sylvaran – Druide (Beschwörer & Gestaltwandler) | https://simmad20.github.io/bg3-companions/sylvaran/ | `sylvaran/` |
| Tenzin – Waldelf, Mönch der offenen Hand 9 / Dieb 3 (Hundert Hände) | https://simmad20.github.io/bg3-companions/tenzin/ | `tenzin/` |

## Party: Allein oder Mehrspieler

Oben in jeder App wählst du über „Allein“/„Mehrspieler“ die Party:

- **Allein:** drei Begleiter neben deinem Charakter – wählbar aus Schattenherz, Gale, Astarion, Lae'zel, Karlach und Wyll, jeweils mit Level-Guide (Stufe 1–12), Startausrüstung und Ausrüstungsbaum.
- **Mehrspieler:** ein Begleiter für dich; dein Mitspieler (Name und Klasse einstellbar: Barbar oder Zauberer – Standard bei Droughnir Kirim, zwergischer Berserker-Barbar; bei Tenzin Aeravyn, elfischer Zauberer mit Gale) und sein Begleiter erscheinen in „Kampf & Team“. In „Ausrüstung“ gibt es für ihn eine eigene Spalte mit Items pro Akt – Konflikte (Items, die ihr beide wollt) sind rot markiert, mit Ausweich-Empfehlung für beide.
- **Kampf & Team:** Party-Karten mit Rollen und Abdeckung, Zugplan pro Runde (nach Stufenbereich) und Boss-Taktiken pro Akt für genau deine Party.

## Aufbau

- `index.html` – Startseite: zeigt alle Companions mit Bild, Stufe, Weg und Checklisten-Fortschritt (liest den lokalen Speicher der Apps).
- `<name>/index.html` – die komplette App, eine eigenständige Datei.
- `droughnir/droughnir.png` – Droughnirs Charakterbild.
- `.nojekyll` – GitHub Pages liefert die Dateien 1:1 aus.

Jede App hat oben links den Button „Übersicht“ zurück zur Startseite. Alle Daten bleiben lokal im Browser; jeder Companion speichert unter eigenen Schlüsseln (`droughnir-bg3-…`, `druid-bg3-…`, `tenzin-bg3-…`).

## Neuer Companion

Neuen Ordner anlegen (z. B. `magier/index.html`), eigene Speicher-Schlüssel verwenden und eine Karte in der Startseite ergänzen.
