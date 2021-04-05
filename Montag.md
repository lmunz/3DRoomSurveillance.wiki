Der erste Tag des Sprints ist der Sprintmontag. An diesem Tag sind nach [_Knapp_](https://www.thesprintbook.com/) folgende Aufgaben zu erledigen:

_"Die strukturierten Diskussionen, die am Montag geführt werden, ebnen den Weg für die Sprint-Woche. Am Morgen **beginnen Sie mit dem Ende** und einigen sich auf ein langfristiges Ziel. Als Nächstes erstellen Sie einen Routenplan, eine Landkarte, die Sie zum Ziel führt. Am Nachmittag bitten Sie die **Experten** Ihres Unternehmens, der Gruppe ihr Wissen zu vermitteln. Und schließlich wählen Sie ein **Ziel** aus: ein ehrgeiziges, aber machbares Teilstück des Problems, das Sie in einer Woche lösen können."_

Entsprechend der von Knapp beschriebenen Vorgehensweise wurde zu Beginn ein, auf die Aufgabenstellung des Project Owners abgestimmte, [Sprintziel](https://github.com/lmunz/3DRoomSurveillance/wiki/Montag#sprintziel-long-term-goal) festgelegt. Im Anschluss an die Formulierung des Ziels wurden [Sprintfragen](https://github.com/lmunz/3DRoomSurveillance/wiki/Montag#sprintfragen) entwickelt, welche es während des Design Sprints zu beantworten gilt. Durch das Erstellen eines [Routenplans](https://github.com/lmunz/3DRoomSurveillance/wiki/Montag#routenplan-user-journey-map), konnten die Interaktionen von Nutzern mit dem System aufgezeigt werden, sowie der Bereich der in diesem Design Sprint genauer betrachtet werden soll festgelegt werden. Ein [Experteninterview](https://github.com/lmunz/3DRoomSurveillance/wiki/Montag#experteninterview) lieferte dann neue Impulse, die bei darauffolgenden Schritten des Design Sprints berücksichtigt werden müssen.


## Artefakte

### Sprintziel (Long Term Goal)
|[[/images/p1/montag/longterm.png]]|
|:--:|
|Auswahl des Sprintziels|

### Sprintfragen
|[[/images/p1/montag/sprintquestions.png]]|
|:--:|
|Aufstellen der Sprintfragen|

### Routenplan (User Journey Map)
|[[/images/p1/montag/routemap.png]]|
|:--:|
|Entwickelter Routenplan|

### Experteninterview
Für das Experteninterview wurde der Geschäftsführer der **IDS Imaging Development Systems GmbH**, Jan Hartmann, befragt. Dabei wurden folgende Fragen aus dem zuvor erarbeiteten Leitfaden gestellt:

* Können Sie uns eine kurze persönliche Übersicht über Ihr Unternehmen geben?
* Warum haben Sie sich für Stereokamerasysteme entschieden, im Vergleich zu anderen 3D-Erfassungssystemen?
* Was hebt Ihre Systeme über ihre Konkurrenz?
* Wir haben auf Ihrer Website gesehen, dass Sie sich auch mit Sicherheit und Gebäudetechnik beschäftigen, können Sie das etwas spezifizieren? In Bezug auf folgende Punkte:
  * Geht es dabei um die Erkennung von Personen?
  * Funktioniert das Tracking von Objekten?
  * Welche Anwendungsbeispiele können Sie uns nennen?
* Was für Einschränkungen haben Ihre Kameras?
  * Speziell für das Themengebiet der Deformation (Objekterkennung), da viele Supermarktprodukte einfach zu deformieren sind.
  * Gibt es Daten zu der Ganauigkeit?
  * Was sind dabei die tragenden Faktoren?
* Was ist das durchschnittliche Preissegment pro Kamera?
* Haben Sie noch Anmerkungen zu unserem Projekt?

Ein vollständiges Transskript des Experteninterview lässt sich über diesen Link abrufen: [Experteninterview](https://th-koeln.sciebo.de/s/MJKA6RYbgtQSw3k)

Zusammenfassend lässt sich sagen, dass wir zwei wichtige Kernaussagen aus dem Interview entnehmen konnten:
  * Beleuchtung ist ein wichtiges Thema. Auch wenn die Time-of-Flight-Kameras in Dunkelheit funktionieren braucht die RGB-Kamera dennoch Licht. Dies ist einerseits für die Nachvollziehbarkeit durch einen Menschen hilfreich, wenn er das System überwacht, aber andererseits auch eine Notwendigkeit für die Objektrekonstruktion, da ohne RGB-Bild keine Textur erschaffen werden kann.
  * Time-of-Flight-Kameras sind sehr gut geeignet für Prototyping und bieten ausreichende Genauigkeit für die meisten Zwecke. Sofern keine  millimetergenaue Präzision gefordert ist, reichen die meisten Handelsüblichen Time-of-Flight-Kameras aus. Das Preis-/Leistungsverhältnis ist deutlich besser als bei Konkurrenztechnologien. Dennoch sind umfangreiche Nachforschungen anzustellen, da die verschiedenen Time-of-Flight-Kameras natürlich dennoch Unterschiede aufweisen.