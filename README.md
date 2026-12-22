# Diät-Coach mit Widget

Ein Plugin für Claude: Du schickst Fotos von deinem Essen, Claude schätzt Kalorien und Protein, gibt dir jeden Morgen Feedback und hält ein Widget auf deinem iPhone oder iPad aktuell.

![Das Widget in Klein, Mittel und Groß mit Beispielwerten](bilder/widget.png)

Die Werte im Bild sind erfunden.

## Was du brauchst

- Claude mit einem Pro-, Max- oder Ultra-Abo. Im kostenlosen Tarif gibt es keine Widgets.
- Ein iPhone oder iPad mit iOS/iPadOS 26.4 oder neuer und die neueste Claude-App.
- Für die Einrichtung einen Browser, am besten am Computer, oder die Claude-Desktop-App.

## Einrichten

Du musst nichts herunterladen, der Link genügt.

1. **Code-Ausführung einschalten:** auf [claude.ai](https://claude.ai) unter *Settings > Capabilities* den Punkt *Code execution and file creation* aktivieren, falls er aus ist.
2. **Link einfügen:** [Customize > Plugins](https://claude.ai/customize/plugins) öffnen, *Add > Add marketplace* wählen und diesen Link einfügen:
   ```
   https://github.com/davegodschalk/diaet-coach-widget
   ```
3. **Plugin hinzufügen:** auf derselben Seite unter *Discover* den Eintrag *diaet-coach-widget* öffnen und auf *Add* klicken.
4. **Projekt anlegen und Chat starten:** in Claude ein neues Projekt anlegen, darin einen Chat öffnen und schreiben:
   > Richte mir den Diät-Coach mit Widget ein.

   Claude fragt nach Größe, Alter, Gewicht und Zielen und baut dann dein eigenes Widget.
5. **Widget auflegen:** die Claude-App auf dem iPhone oder iPad einmal öffnen. Dann den Home-Bildschirm gedrückt halten, *Bearbeiten > Widget hinzufügen > Claude* wählen, zu *Widgets* in der gewünschten Größe wischen und hinzufügen. Danach auf *Auswählen* tippen und „Tageswerte Diät“ nehmen.

Je nach Sprache und App-Version können die Menüs etwas anders heißen. Offizielle Hilfe: [Plugins](https://support.claude.com/en/articles/13837440-use-plugins-in-claude), [Widgets](https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios).

## Im Alltag

- **Morgens** Gewicht in den Chat schreiben oder ein Foto der Waage schicken. Du bekommst Feedback und Punkte zum Vortag.
- **Bei jedem Essen und Trinken** ein Foto schicken. Ein Tipp aufs Widget öffnet Claude.
- **Im großen Widget** blättert der grüne Pfeil durch bis zu drei Vorschläge für die nächste Mahlzeit.

iOS entscheidet, wann das Widget neu lädt. Neue Werte können deshalb verzögert erscheinen.

## Gut zu wissen

- Dein Widget und deine Werte liegen in deinem eigenen Claude-Konto, nicht in diesem Repository.
- Kalorien aus Fotos sind Schätzungen. Der Skill ersetzt keine medizinische Beratung.

## Inhalt

- `diaet-coach-widget/`: das Plugin mit dem Skill (`skills/diaet-coach-widget/SKILL.md`).
- `.claude-plugin/marketplace.json`: sorgt dafür, dass Claude das Plugin über den Link findet.
- `vorlage/`: Code und Beispieldaten des Widgets, wie sie auch im Skill stehen.
