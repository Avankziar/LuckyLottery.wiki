ScratchCard, Englisch für Rubbellos, sind Lotterien wo der Spieler x Anzahl an Felder zum freirubbel(klicken) bekommt. Sobald alle Gewinne der Felder frei erkennbar sind, wird der Gewinn oder die Gewinne ausgewertet.<br>
Dabei spielt es eine Rolle, wie viele Felder den gleichen Gewinn aufzeigen müssen um gewonnen zu werden.
Beispiel mit schon frei gerubbelten Felder:<br>
![lly scratchcard win](https://github.com/user-attachments/assets/d5cecaf4-2bcd-43f7-b817-5fbe8635d916)<br>
Hier sieht man, dass es 8 Felder gibt. In diesen 8 Feldern kam die 22$ und die 88$ jeweils zwei mal vor.<br>
And der darunter liegenden Rechnung erkennt man, dass man (2-2+1) 2 mal gezogen hat, minimum 2 mal ziehen muss plus 1 und den Preis zu erhalten, was einen gesamt Gewinn von 110$ ergibt.

Alle Rubbellose werden im Ordner LuckLottery > Lottery > ScratchCard abgelegt. Standartmäßig gibt es ein vordefiniertes Rubbellos, dass "Silver8.yml" (Ein tatsächlich frei erfundenes Rubbellos). Es können unbegrenzt neue Rubbellos Lotterien hinzugefügt werden. Die einzige Begrenzung ist, diese müssen in diesem Ordner abgelegt werden. Es funktioniert nicht, wenn es in einem Unterordner von ScratchCard abgelegt wurde. Tipp: Nicht gewünschte Lotterien können somit in einen Unterordner gelegt werden, wenn sie deaktiviert sein sollen.

Das Teilnehmen an einer Rubbellos Lotterie ist einfach. Standartgemäß nutzt man den Befehl /scratchcard play Silver8.
Der Rest wird nun im Chat erklärt, wobei man dort die gewünschten Zahlen anklicken kann um sie auszuwählen.

Die Standart SuperLotto "Silver8" sieht so aus:
```
file-version: 1
#
#Name der Lotterie. Dieser MUSS einzigartig sein!
LotteryName: Silver8
#
#Die Beschreibung sollte das Spiel in ein paar Sätzen erklären.
Description: <yellow>Das Rubbellos Silver8. 8 Felder zum freirubbeln. Gewinnchance 1:40.000
#
#Die Menge an Geld, was ein Los dieser Lotterie kostet.
CostPerTicket: 2.5
#
#Die Gesamtanzahl aller Rubbelfelder der Lotterie.
AmountOfField: 8
#
#Die Anzahl des selben Feldes um den beschriebenen Preis zu gewinnen.
AmountOfSameFieldToWin: 2
Display:
  #
  #Definiert, wieviele von den Felder pro Chatreihe dargestellt werden soll.
  #Mit 3 X, geht in Minecraft bis zu 7 mal. Mit 4 X, 6 Mal. Mit 5 X, 5 Mal etc.
  FieldPerLine: 4
  #
  #Definiert die Line über den Rubbelfeldern.
  HeadLine: ''
  #
  #Definiert die Line zwischen den Rubbelfeldern.
  BetweenLine: ''
  #
  #Definiert die Line unter den Rubbelfeldern.
  BottomLine: ''
  #
  #Dies ist das Rubbelfeld, welches im Chat angezeigt wird, wenn ein Feld nocht nicht frei gerubbelt worden ist.
  #Die X sind an den höchsten ganzzahliegen Geldwert anzupassen (plus Währungssymbol! wenn gewünscht). Sowie auch dann die - oben und unten.
  FieldUnscratched: '<red>→</red>XXXXXX<red>←</red> '
  #
  #Hier wird aus Vereinfachung alles, was im FieldUnscratched beschrieben worden ist genommen und auf ein einzeles X reduziert zum ersetzten der aufgedecken Zahlenwerte.
  FieldScratched: '<light_purple>→</light_purple>X<light_purple>←</light_purple> '
ScratchCardField:
  '1':
    #
    #Beschreibt einen der zu gewinnenen Preise. Ein Joker muss den Wert -1.0 haben.
    #Ein oder mehrere Joker heben die Anzahl des höchsten Wert, welcher aufgedeckt wird.
    #Bspw. wenn man als höchsten Wert 1000.0 und 2 Joker aufgedeckt hat, wird es so gehandhabt das die 1000.0 drei mal gezogen wurde.
    WinningAmount: 88888.0
    #
    #Beschreibt, wie hoch die Wahrscheinlickeit in Prozent (0.0 bis 100.0) ist, dass der Wert als Feld erscheint.
    #Achtung! Damit eine Zahl tatsächlich gezogen wird, müssen zwei Dinge geschehen.
    #Zu einem wählt der Zufallsgenerator als ALLEN ScratchCardFields eine aus. Die Wahrscheinlichkeit richtet sich danach, wieviele ScratchCardFields generell vorhanden sind.
    #Erst danach prüft es die angegebene Wahrscheinlichkeit. Sollte die Wahrscheinlichkeit nicht zutreffen, so fängt das System erneut an. Bis zu 42 Mal hintereinander.
    #Beim letzten Mal, wird das gewählte Element einfach so genommen, aus Sicherheitsgründen.
    Chance: 0.1
    #
    #Dies ist der Ersatz für das einzelne X in FieldScratched.
    #Falls Farben etc. benutzt werden, wäre es für ästhetische Gründe besser diese wieder zu schließen.
    Display: <gold>88888$</gold>
  '2':
    WinningAmount: 44444.0
    Chance: 0.5
    Display: <light_purple>44444$</light_purple>
  '3':
    WinningAmount: 22222.0
    Chance: 1.0
    Display: <light_purple>22222$</light_purple>
  '4':
    WinningAmount: 11111.0
    Chance: 2.0
    Display: <light_purple>11111$</light_purple>
  '5':
    WinningAmount: 8888.0
    Chance: 4.0
    Display: <blue> 8888$</blue>
  '6':
    WinningAmount: 4444.0
    Chance: 5.0
    Display: <blue> 4444$</blue>
  '7':
    WinningAmount: 2222.0
    Chance: 12.0
    Display: <blue> 2222$</blue>
  '8':
    WinningAmount: 1111.0
    Chance: 16.0
    Display: <blue> 1111$</blue>
  '9':
    WinningAmount: 888.0
    Chance: 20.0
    Display: <green> 888$ </green>
  '10':
    WinningAmount: 444.0
    Chance: 28.0
    Display: <green> 444$ </green>
  '11':
    WinningAmount: 444.0
    Chance: 28.0
    Display: <green> 444$ </green>
  '12':
    WinningAmount: 222.0
    Chance: 36.0
    Display: <green> 222$ </green>
  '13':
    WinningAmount: 111.0
    Chance: 44.0
    Display: <green> 111$ </green>
  '14':
    WinningAmount: 88.0
    Chance: 52.0
    Display: <green>  88$ </green>
  '15':
    WinningAmount: 44.0
    Chance: 60.0
    Display: <green>  44$ </green>
  '16':
    WinningAmount: 22.0
    Chance: 68.0
    Display: <green>  22$ </green>
  '17':
    WinningAmount: 11.0
    Chance: 76.0
    Display: <green>  11$ </green>
  '18':
    WinningAmount: 8.0
    Chance: 84.0
    Display: <white>  8$  </white>
  '19':
    WinningAmount: 4.0
    Chance: 92.0
    Display: <white>  4$  </white>
  '20':
    WinningAmount: 2.0
    Chance: 100.0
    Display: <white>  2$  </white>
  '21':
    WinningAmount: -1.0
    Chance: 0.01
    Display: <red>  Joker</red>
Advertising:
  '1':
    #
    #Wenn 'true', dann wird die Nachricht gesendet.
    IsActive: true
    #
    #Der Boolean, welcher definiert, ob Spieler mit dem toggeln des Ingamebefehls diese Nachricht ausblenden kann oder nicht.
    CanIgnore: false
    #
    #Die Nachricht, welchen allen auf dem Server Spielern gesendet werden soll von dieser Lotterie.
    Message:
    - <#d2b773>...}/=== <white>%lotteryname% <#d2b773>===\{...
    - <gold>JackPot bis zu <white>%jackpotamount%<gold>!
    - <red>Heute schon Lotto gespielt? <click:run_command:'%classiclottobet%%lotteryname%'><white><yellow>Klicke {hier}</click>
    - <#d2b773>...}/=====  ^^^^^^^^^^  =====\\{...
    #
    #Die Zeiten, wann diese Nachrichten den Spieler geschickt werden soll. Gleiches Prinzip wie bei 'DrawTime'.
    Time:
    - 1-MONDAY-14-00
    - 1-TUESDAY-14-00
    - 1-WEDNESDAY-14-00
    - 1-THURSDAY-14-00
    - 1-FRIDAY-14-00
    - 1-SATURDAY-14-00
    - 1-SUNDAY-14-00
    - 2-MONDAY-14-00
    - 2-TUESDAY-14-00
    - 2-WEDNESDAY-14-00
    - 2-THURSDAY-14-00
    - 2-FRIDAY-14-00
    - 2-SATURDAY-14-00
    - 2-SUNDAY-14-00
    - 3-MONDAY-14-00
    - 3-TUESDAY-14-00
    - 3-WEDNESDAY-14-00
    - 3-THURSDAY-14-00
    - 3-FRIDAY-14-00
    - 3-SATURDAY-14-00
    - 3-SUNDAY-14-00
    - 4-MONDAY-14-00
    - 4-TUESDAY-14-00
    - 4-WEDNESDAY-14-00
    - 4-THURSDAY-14-00
    - 4-FRIDAY-14-00
    - 4-SATURDAY-14-00
    - 4-SUNDAY-14-00
    - 5-MONDAY-14-00
    - 5-TUESDAY-14-00
    - 5-WEDNESDAY-14-00
    - 5-THURSDAY-14-00
    - 5-FRIDAY-14-00
    - 5-SATURDAY-14-00
    - 5-SUNDAY-14-00
```