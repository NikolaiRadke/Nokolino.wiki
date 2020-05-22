# Sprachset aufspielen

Nokolino ist vielseitig. Mit einem neuen Sprachset wird aus ihm eine Nokolina. Oder etwas ganz anderes. Wie Sprachsets auf den Nokolino kommen und was es mit den Sprachsets auf sich hat, wird hier beschrieben. 

## Was gibt es für Sprachsets?
  
Bisher gibt es zwei. **Nokolino** und **Nokolina**. Weitere sollen folgen. Beide wurden von professionellen Schauspielkollegen eingesprochen. Nokolino ist auf dem MP3-Modul vorinstalliert. Gesprochen hat ihn **Carsten Caniglia**. Nokolina bekam von **Norma Anthes** ihre Stimme.  

![Carsten](http://www.nikolairadke.de/Nokolino/carsten.jpg)![Norma](http://www.nikolairadke.de/Nokolino/norma.jpg)  
[Agentur Carsten](https://neidig.org/carsten-caniglia) | [Homepage Norma](http://www.norma-anthes.de/)  
  
Weitere Sprachsets sind in Planung. Wer ein individuelles Sprachset haben möchte, kann ein professionell erstelltes bekommen. Die Kosten liegen bei 200€. 

### Moment mal!
  
Der Erbauer ist doch Schauspieler! Warum spricht er nicht selber was ein? Die Anwort ist ganz einfach: Er will nicht von sich selber beschimpft werden...   
  
## Wie erstelle ich ein eigenes Sprachset?  
  
Die Sets bestehen aus **164** Dateien. **40** Lacher für die Taste, **123** allgemeine Pöbelleien und ein **Piep**, das kommt, wenn Nokolino eingeschaltet wird oder die Batterie zur Neige geht. Wer nun eigene erstellen will, kann entweder diese 164 Dateien selber erzeugen oder aber vor dem Zusammenbau die **Programmierung**, wie im vorherigen [Kapitel](Attiny_programmieren) beschrieben, anpassen: Zeile **34** definiert die Anzahl der Dateien, die beim Drücken des Knopfes abgespielt werden und Zeile **35** die Nummer der letzten Datei mit zeitbasierten Kommentaren. Die darauffolgende Nummer sollte stets der **Piep**-Ton sein.  
  
Die Dateien müssen im **MP3-Format** vorliegen. Alle zusammen sollten nicht mehr als **4 Megabyte** groß sein, denn mehr passt nicht auf den Speicher im JQ8400-Modul. Das Modul unterstützt alle gängigen Raten von **8 - 48 kHz**. Natürlich auch Stereo, was aber bei nur einem Lautsprecher reichlich sinnlos ist. Als Bearbeitungssoftware empfehle ich stets das kostenlose [Audacity](http://www.audacity.de).  
  
## Weiter
  
