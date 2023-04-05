### Makro starten

Um das Macro zu starten, wird in der Menüleiste von Fiji `Plugins -> Macros -> Edit...` angeklickt und die zuvor heruntergeladene Macro-Datei ausgewählt. Im neu geöffneten Fenster sollte im Menü bei `Language` die Option `ImageJ Macro` ausgewählt sein. Dann kann man unten links auf den `Run` Button klicken und das folgende Fenster sollte erscheinen:

![GUI des Macros](https://github.com/Deichmatrix/physiology-batch-processing/blob/f626ba821071d794f8657d19d1284a9407543378/docs/MacroGUI.PNG)

### Nutzeroberfläche

**Ordner Bilder:** Hier wird der Pfad zum Ordner, welcher die zu analysierenden Bilder enthält, ausgewählt. Dies müssen die kombinierten Bilder mit allen Farbkanälen (*Channel 4*) sein.

**Ordner Ergebnisse:** Hier wird die Ergebnistabelle abgespeichert.

**Name Ergebnisse:** Dateiname der Ergebnisstabelle. 

> *Achtung:* Dieses Feld muss nach jedem Durchlauf geändert werden, wenn man nicht möchte, dass die vorherige Ergebnisdatei überschrieben wird.

**Messmodus:** Legt den Modus fest, nach dem die Bilder analysiert werden. (Diese werden im Nachfolgenden noch erklärt.)

**Kanal Nuclei:** Bestimmt den Farbkanal, in dem die Nuclei zu finden sind. (Bei DAPI-Färbung üblicherweise `blue`.)

**Kanal Marker:** Bestimmt den Farbkanal, in dem der zu messende Marker zu finden ist. (Bei Phalloidin beispielsweise `red`.)

> Achtung: Nuclei und Marker können nicht im gleichen Farbkanal liegen.

**Nuclei min. Size (µm²):** Bei der Selektion von Nuclei werden teilweise Artefakte als Nuclei erkannt. Mit dieser Option kann ein Filter eingestellt werden, welcher solche Objekte unter einer physiologisch sinnvollen Größe aus der Selektion herausfiltert.

**Beobachtungsmodus:** Erlaubt das An- und Ausschalten des Beobachtungsmodus. Ist dieser an, werden die einzelnen Bearbeitungsschritte angezeigt. Dies ist langsamer, aber beim ersten Durchlauf eine gute Kontrolle, ob auch alles richtig funktioniert.

**Ordner Ilastik:** Legt den Ordner fest, in dem Ilastik installiert ist. (*Nur im Messmodus "AB count" relevant. Funktioniert nur unter Linux*)

**Ilastik Project (.ilp):** Legt den Dateipfad zum Ilastik-Projekt fest, welches zur Auswertung verwendet wird.  (*Nur im Messmodus "AB count" relevant. Funktioniert nur unter Linux*)

Zum Start des Makros muss `OK` gedrückt werden.
