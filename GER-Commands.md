# Vorwort
Alle Befehle und Befehlszugehörigen Permissions sind änderbar! Alles was folgt sind die Standarteinstellungen!<br>
<b>Tipp: Falls für eine Permissiongruppe nur jeweils eine Permission vergeben werden soll, um alles etwas einfacher zu machen, kann man in commands.yml bei allen Befehlen diese einsetzten. So sparrt man sich Arbeit. Einfach die Yaml dann auf die anderen Server rüberziehen.</b>

# Bedeutung von Zeichen
Bei Befehlen werden immer Zeichen eingesetzt um Zustände zu beschreiben. Hier folgt deswegen eine Liste zum Verständnis.
* [] = Argument ist optional
* <> = Argument muss eingesetzt sein
* [<> <> []] = Argumentenreihe ist optional, jedoch falls genutzt sind Argument 1 und 2 pflicht, Argument 3 ist weiterhin optional
* <[] <>> [] [] = Argumentenreige ist Plicht, jedoch bei einer Angabe von 2 Argumenten, ist das 1 Argument nicht mehr optional.
* Seitenzahlen fangen immer bei 0 an.

# Befehle
Folgend sind die **Standart** Befehle:
|Benutzung|Beschreibung|Für Admins?|Konsoleeingabe|
|---------|---------|---------|---------|
|/lly|InfoBefehl für alle Befehle des LLY Plugins, welche man selbst die Permission für hat.|||
|||||
|/classiclotto [classiclotto] |Listet alle Klassischen Lotterien auf und bei optionalen Argument gibt detailierte Information.|||
|/classiclotto addpot &lt;classiclotto&gt; &lt;MengeZumHinzufügen&gt; [-broadcast]|Fügt dem aktuellen Pot den angegebenen Betrag hinzu. Optional mit Broadcast für alle Onlinespieler.|X||
|/classiclotto drawnow &lt;classiclotto&gt; [Nummern.../reopen]|Zieht die Lotterie jetzt. Optional können die geltenden Zahlen mit angegeben werden und oder Wiedereröffnung der Lotterie nach der Ziehung für maneuell gezogene Lotterien.|X|X|
|/classiclotto giveticket &lt;classiclotto&gt; [AnzahlDerTickets]|Gibt allen online Spieler ein Ticket in der Lotterie. Optional mit Anzahl an zu vergebenden Tickets und/oder einem einzelen Spieler.|X|X|
|/classiclotto nextdraws &lt;classiclotto&gt;|Zeigt alle nächsten Ziehungen der Lotterie.|||
|/classiclotto open &lt;classiclotto&gt;|Öffnet eine Lotterie. Sofern die Lotterie manuell gezogen wird, muss dies dann auch über einen Befehl erfolgen.|X||
|/classiclotto play &lt;classiclotto&gt; [Nummer] [boolean Wiederholung] [bestätigen]|Spielt in der angegeben Lotterie.|||
|/classiclotto repeat &lt;classiclotto&gt; &lt;id&gt;|Setzt das Ticket auf wiederholung der Zahlen. Sollte die Ziehung schon abgelaufen sein, wird ein neues Ticket erstellt.|||
|/classiclotto setpot &lt;classiclotto&gt; &lt;MengeZumSetzten&gt; [-broadcast]|Setzt den Pot der Lotterie neu fest. Optional mit Broadcast für alle Onlinespieler.|X||
|/classiclotto ticketlist &lt;classiclotto&gt; [Seite]|Listet die letzten 10 Tickets des Spielers der angegebenen Lotteriea auf.|||
|||||
|/superlotto [superlotto]|Listet alle super Lotterien auf und bei optionalen Argument gibt detailierte Information.|||
|/superlotto addpot &lt;superlotto&gt; &lt;MengeZumHinzufügen&gt; [-broadcast]|Fügt dem aktuellen Pot den angegebenen Betrag hinzu. Optional mit Broadcast für alle Onlinespieler.|X||
|/superlotto drawnow &lt;superlotto&gt; [Nummern.../a und die Nummern.../reopen]|Zieht die Lotterie jetzt. Optional können die geltenden Zahlen mitangegeben werden (Superzahlen mit a vor der Zahl) und oder Wiedereröffnung der Lotterie nach der Ziehung für maneuell gezogene Lotterien.|X|X|
|/superlotto giveticket &lt;superlotto&gt; [AnzahlAnTickets]|Gibt allen online Spieler auf dem gleichen Server ein Ticket in der Lotterie. Optional mit Anzahl an zu vergebenden Tickets und/oder einem einzelen Spieler.|X|X|
|/superlotto nextdraws &lt;superlotto&gt;|Zeigt alle nächsten Ziehungen der Lotterie.|||
|/superlotto open &lt;superlotto&gt;|Öffnet eine Lotterie. Sofern die Lotterie manuell gezogen wird, muss dies dann auch über einen Befehl erfolgen.|X||
|/superlotto play &lt;superlotto&gt; [Nummer/a und die Nummer] [boolean Wiederholung] [bestätigen]|Spielt in der angegeben Lotterie.|||
|/superlotto repeat &lt;superlotto&gt; &lt;id&gt;|Setzt das Ticket auf wiederholung der Zahlen. Sollte die Ziehung schon abgelaufen sein, wird ein neues Ticket erstellt.|||
|/superlotto setpot &lt;superlotto&gt; &lt;MengeZumSetzten&gt; [-broadcast]|Setzt den Pot der Lotterie neu fest. Optional mit Broadcast für alle Onlinespieler.|X||
|/superlotto ticketlist &lt;superlotto&gt; [Seite]|Listet die letzten 10 Tickets des Spielers der angegebenen Lotterie auf.|||
|||||
|/scratchcard [scratchcard]||||
|/scratchcard &lt;scratchcard&gt; [AnzahlVonTickets] [boolean] [Spielername]|Gibt allen online Spieler ein Ticket in der Rubbellos Lotterie. Optional mit Anzahl an zu vergebenden Tickets und/oder ob alle Felder schon freigerubbelt sind und/oder einem einzelen Spieler.|X|X|
|/scratchcard &lt;scratchcard&gt; [Nummer/-a]|Spielt in der angegeben Rubbellose. -a für alles schon frei gerubbelt.|||