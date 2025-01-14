Die klassische Lotto (Lotto steht hier als Synonym für die deutsche Lotterie) bestehlt aus Anzahl x an Zahlen welche aus einem y Anzahl an Zahlen gewählt werden.<br>
Beispiel das deutsche Lotto sind 6 aus 49. Bedeutet der Spieler wählt 6 Zahlen aus 1 bis 49. Es werden bei der Ziehung dann 6 Zahlen ebenso gezogen.<br>
Umso mehr gezogene Zahlen mit den gewählten Zahlen des Spielers übereinstimmen, umso höher ist der gewonnene Preis.

Alle klassischen Lottos werden im Ordner LuckLottery > Lottery > ClassicLotto abgelegt. Standart mäßig gibt es ein vordefiniertes klassischen Lotto, dass "Lotto.yml".<br>
Es können unbegrenzt neue klassische Lotterien hinzugefügt werden. Die einzige Begrenzung ist, diese müssen in diesem Ordner abgelegt werden. Es funktioniert nicht, wenn es in einem Unterordner von ClassicLotto abgelegt wurde. Tipp: Nicht gewünschte Lotterien können somit in einen Unterordner gelegt werden, wenn sie deaktiviert sein sollen.

Das Teilnehmen an einer klassischen Lotterie ist einfach. Standartgemäß nutzt man den Befehl /classiclotto play Lotto.<br>
Der Rest wird nun im Chat erklärt, wobei man dort die gewünschten Zahlen anklicken kann um sie auszuwählen.

Die Standart Datei sieht so aus:
```
file-version: 1
#
#Name der Lotterie. Dieser MUSS einzigartig sein!
LotteryName: Lotto
#
#Die Beschreibung sollte das Spiel in ein paar Sätzen erklären.
Description: <yellow>Das klassische Lotto, aber ohne Superzahl/Super 6/Spiel 77/Glücksspirale ist eine Ziehung von 6 aus 49. Der Ablauf ist ziemlich einfach. Du wählst dir 6 sich nicht wiederholende Zahlen aus 1 bis 49. Die Gewinnchance ist 1:13.983.816.
#
#Die Mindestmenge an Geld im Jackpot.
StandartPot: 1000000.0
#
#Die Menge an Geld wie hoch der Jackpot maximal werden kann.
MaximumPot: !!float '1.0E7'
#
#Die Menge an Geld, die dem JackPot hinzugefügt wird, wenn keiner die höchste Gewinnklasse gewinnt.
#Dabei wird der Teil des Pots genommen, der nicht gewonnen wurde um dieser Menger addiert.
AmountToAddToThePotIfNoOneIsWinning: 500000.0
#
#Die Menge an Geld, was ein Los dieser Lotterie kostet.
CostPerTicket: 2.5
#
#Die Menge an Lose ein Spieler für ein Lotteriedurchgang kaufen kann. -1 ist Unendlich.
MaximalAmountOfTicketWhichCanAPlayerBuy: -1
#
#Deklariert die Erste Zahl aus den zu wählenden Zahlen.
FristNumberToChooseFrom: 1
#
#Deklariert die Letzte Zahl aus den zu wählenden Zahlen.
LastNumberToChooseFrom: 49
#
#Deklariert wieviele Zahlen man aus den zu wählenden Zahlenbereich wählen darf.
AmountOfChoosedNumber: 6
#
#Der Server, wo die Ziehung erfolgen soll. Solltest nur ein Spigot/Paper/etc. laufen, kannste das ignorieren.
#
#The server where the draw should take place. If only one Spigot/Paper/etc. is running, you can ignore this.
DrawOnServer: hub
#
#Wenn `true`, dann wird das Lotto nur über einen Befehl aufgelöst und die Zahlen gezogen.
#
#If `true`, then the lottery will only be solved via one command and the numbers will be drawn.
DrawManually: false
#
#Deklariert, wann die Lotterie gezogen wird. Es können mehrere Zeiten festgelegt werden.
#Dabei wird zuerst immer die Woche des Monats als Zahl genannt, dann der Wochentag in Großbuchstaben, dann die Stunden und Minutenzahl.
#Bedenke, dass es auch Monate mit 5 Wochen gibt. Nach der ISO Regel ist aber bspw. der 1. Dezember 2024 zum 4. Woche des November gehörend.
#Da immer dort wo der erste Donnerstag im Monat ist, die erste Woche des Monats ist.
DrawTime:
- 1-WEDNESDAY-20-00
- 1-SATURDAY-20-00
- 2-WEDNESDAY-20-00
- 2-SATURDAY-20-00
- 3-WEDNESDAY-20-00
- 3-SATURDAY-20-00
- 4-WEDNESDAY-20-00
- 4-SATURDAY-20-00
- 5-WEDNESDAY-20-00
- 5-SATURDAY-20-00
WinningClass:
  '1':
    #
    #Der PayoutType kann aus folgenden Werten bestehen: LUMP_SUM oder PERCENTAGE
    #LUM_SUM gibt allen Gewinnern dieser Gewinnklasse den selben Pauschalbetrag.
    #PERCENTAGE nimmt vom Gesamtpot den Prozentwert und teil diesen unter allen Gewinnern der Gewinnklasse.
    #Was gilt wird in in dem Pfad 'WinningClass.Zahl.Payout' dann definiert.
    PayoutType: PERCENTAGE
    #
    #Umso niedriger das Level der Gewinnklasse umso weniger gewinnt man etwas.
    #Beim Klassischen Lotto ist die Anzahl der Gewinnklasse die gleiche, wie die Anzahl an Zahlen der Spieler wählen darf!
    #In der Realität ist der Hauptgewinn eine Lotterie immer um die 50%. Jedoch ist alles außer gleich oder weniger als 0 möglich.
    Payout: 51.0
    #
    #Die Anzahl an Lottozahlen, die den vom Spieler gewählten Zahlen gleicht um den Preis in dieser Gewinnklasse zu erhalten.
    #In der Realität kann es sein, dass wenn mehr als 8 Zahlen gezogen werden, dass meist in den schlechteren Gewinnklassen die ersten Richtigen übersprungen werden.
    #Bedeutet, wenn man theoretisch 8 Zahlen ziehen würde könnte man nur 7 oder 6 Gewinnklassen machen, dass somit um einen Preis zu gewinnen zu können, man mindestens 3 richtige Zahlen haben muss.
    NumberMatchToWin: 6
    #
    #ExecutableCommand ist eine Liste aus Befehlen, welche beim gewinnen der Gewinnklasse per Konsole ausgelöst werden. Diese Liste muss nicht bei allen Gewinnklassen dabei stehen.
    #Dabei ist diese Liste wie folgt aufgebaut:
    #Der erste Parameter ist entweder SPIGOT oder PROXY. Es deklariert wo der Befehl von der Konsole ausgelöst werden soll. Achtung! PROXY ist nur möglich wenn ein Drittplugin das Interface CommandToVelocity über IFH bereitstellt.
    #Der zweite Parameter determiniert eine Wahrscheinlichkeit von 0 bis 100%. D.h. dass wenn man die Gewinnklasse schon gewonnen hat, könnte man damit nochmal eine Ausführungswahrscheinlichkeit determinieren.
    #Der dritte und vierte Parameter ist ein Randomgenerator. Sollte man im Befehl eine Zahl benötigen, kann man diese vom Randomgenerator auswürfeln lassen. Der Dritte ist dabei der Start und der vierte das Ende des Bereichs der random generierten Zahlen.
    #Parameter Fünf ist ein boolean, der bestimmt dass wenn 'true' der RandomWert von 3. & 4. als Double dargestellt werden soll. Aka aus der random Zahl 12 wird dann 12.0. Wenn es eine Ganzzahl sein soll, bleibt der Wert auf false.
    #Der letzte Parameter ist der Befehl an sich. Dabei werden die Replacer %playername% für den Spielernamen und %random% für die Randomzahl akzeptiert.
    ExecutableCommand:
    - SPIGOT;100;1;10;false;dummy %playername% %random%
    - PROXY;100;1;10;false;dummy %playername% %random%
    #
    #Das KeepsakeItem ist ein Andenkitem, welches Spieler bekommen sollen, die die Spieler bekommen sollen, welche diese Gewinnklass gewonnen haben.
    KeepsakeItem:
      Material: BEACON
      Amount: 1
      #
      #Bedenkt, beim Displayname und der Lore ist weiterhin der alte ColorCode zu nutzen.
      Displayname:
      - '&cGewinnschein der &f%lotteryname% &cLotterie'
      - '&cWinning ticket of the &f%lotteryname% &cLottery'
      Lore:
      - '&eDu hattest %matchchoosennumberamount% Richtige! Deine Zahlen: &f%itemmatchchoosennumber%'
      - '&eDu hast die Gewinnklasse %wc1level% gewonnen!'
      - '&eDatum &f%drawtime%'
      - '&eDein Preis &r%winningclass1payout%'
      - '&eYou got %matchchoosennumberamount% right! Your numbers: &f%itemmatchchoosennumber%'
      - '&eYou have won the prize category %wc1level%!'
      - '&eDate &f%drawtime%'
      - '&eYour price &r%winningclass1payout%'
      #
      #=> https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/ItemMeta.html#getEnchantmentGlintOverride()
      EnchantmentGlintOverride: 'null'
      #
      #=> https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html
      #Sowie das Level der Verzauberung hinter dem ;
      Enchantment:
      - PROTECTION;2
      - THORNS;1
      #
      #=> https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html
      ItemFlag:
      - HIDE_ADDITIONAL_TOOLTIP
      - HIDE_ENCHANTS
  '2':
    PayoutType: PERCENTAGE
    Payout: 25.5
    NumberMatchToWin: 5
  '3':
    PayoutType: PERCENTAGE
    Payout: 12.56
    NumberMatchToWin: 4
  '4':
    PayoutType: PERCENTAGE
    Payout: 6.252
    NumberMatchToWin: 5
  '5':
    PayoutType: LUMP_SUM
    Payout: 3.1255
    NumberMatchToWin: 2
  '6':
    PayoutType: LUMP_SUM
    Payout: 1.5625
    NumberMatchToWin: 1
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
    - <gold>Aktueller JackPot bis zu <white>%actualpot%<gold>!
    - <aqua>Hauptgewinn <white>%highestwinningclass%<aqua>!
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
