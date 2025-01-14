SuperLotto, ein Synonym für eine Gruppe von Lotterien (Bspw. EuroJackpot, PowerBall), sind Lotterien wo der Spieler x Anzahl an Zahlen aus y Anzahl an Zahlen wählt sowie nochmal z Anzahl an Zahlen aus t Anzahl an Zahlen.<br>
Beispielsweise im PowerBall aus USA kann der Spieler aus 5 aus 69 sowie 1 aus 26 gewählt werden. In Deutschland wwürde man im EuroJackpot die 1 aus 26 SuperZahlen nennen, daher der Name "SuperLotto" (Lotto ist die Standartlotterie in Deutschland).

Alle super Lottos werden im Ordner LuckLottery > Lottery > SuperLotto abgelegt. Standartmäßig gibt es ein vordefiniertes super Lotto, dass "PowerBall.yml".
Es können unbegrenzt neue super Lotterien hinzugefügt werden. Die einzige Begrenzung ist, diese müssen in diesem Ordner abgelegt werden. Es funktioniert nicht, wenn es in einem Unterordner von ClassicLotto abgelegt wurde. Tipp: Nicht gewünschte Lotterien können somit in einen Unterordner gelegt werden, wenn sie deaktiviert sein sollen.

Das Teilnehmen an einer super Lotterie ist einfach. Standartgemäß nutzt man den Befehl /superlotto play PowerBall.<br>
Der Rest wird nun im Chat erklärt, wobei man dort die gewünschten Zahlen anklicken kann um sie auszuwählen.

Die Standart SuperLotto "PowerBall" sieht so aus:
```
file-version: 1
#
#Name der Lotterie. Dieser MUSS einzigartig sein!
LotteryName: PowerBall
#
#Die Beschreibung sollte das Spiel in ein paar Sätzen erklären.
Description: <yellow>Die Super Lotterie. Ausgewählt werden 5 Zahlen aus 69 sowie 1 Zahl aus 26. Gewinnchance ist 1:292.201.338
#
#Die Mindestmenge an Geld im Jackpot.
StandartPot: !!float '4.0E7'
#
#Die Menge an Geld wie hoch der Jackpot maximal werden kann.
MaximumPot: !!float '1.7976931348623157E308'
#
#Die Menge an Geld, die dem JackPot hinzugefügt wird, wenn keiner die höchste Gewinnklasse gewinnt.
#Dabei wird der Teil des Pots genommen, der nicht gewonnen wurde um dieser Menger addiert.
AmountToAddToThePotIfNoOneIsWinning: !!float '1.0E7'
#
#Die Menge an Geld, was ein Los dieser Lotterie kostet.
CostPerTicket: 2.0
#
#Die Menge an Lose ein Spieler für ein Lotteriedurchgang kaufen kann. -1 ist Unendlich.
MaximalAmountOfTicketWhichCanAPlayerBuy: -1
#
#Deklariert die Erste Zahl aus den zu wählenden Zahlen.
FristNumberToChooseFrom: 1
#
#Deklariert die Letzte Zahl aus den zu wählenden Zahlen.
LastNumberToChooseFrom: 69
#
#Deklariert wieviele Zahlen man aus den zu wählenden Zahlenbereich wählen darf.
AmountOfChoosedNumber: 5
#
#Deklariert die Erste Zahl aus den zu wählenden additionalen Zahlen.
AdditionalFristNumberToChooseFrom: 1
#
#Deklariert die Letzte Zahl aus den zu wählenden additionalen Zahlen.
AdditionalLastNumberToChooseFrom: 26
#
#Deklariert wieviele Zahlen man aus den zu wählenden additionalen Zahlenbereich wählen darf.
AdditionalAmountOfChoosedNumber: 1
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
- 1-MONDAY-22-59
- 1-WEDNESDAY-22-59
- 1-SATURDAY-22-59
- 2-MONDAY-22-59
- 2-WEDNESDAY-22-59
- 2-SATURDAY-22-59
- 3-MONDAY-22-59
- 3-WEDNESDAY-22-59
- 3-SATURDAY-22-59
- 4-MONDAY-22-59
- 4-WEDNESDAY-22-59
- 4-SATURDAY-22-59
- 5-MONDAY-22-59
- 5-WEDNESDAY-22-59
- 5-SATURDAY-22-59
WinningClass:
  '1':
    #
    #Der PayoutType kann aus folgenden Werten bestehen: LUMP_SUM oder PERCENTAGE
    #LUM_SUM gibt allen Gewinnern dieser Gewinnklasse den selben Pauschalbetrag.
    #PERCENTAGE nimt vom Gesamtpot den Prozentwert und teil diesen unter allen Gewinnern der Gewinnklasse.
    #Was gilt wird in in dem Pfad 'WinningClass.Zahl.Payout' dann definiert.
    PayoutType: PERCENTAGE
    #
    #Lotto zahlt vom Jackpot immer eine gewissen Prozenzanteil an die Gewinner einer Gewinnklasse aus.
    #Dabei teilen sich alle Gewinner der Gleichen Gewinnklasse diesen Anteil.
    #Umso höher das Level der Gewinnklasse umso weniger gewinnt man etwas.
    Payout: 45.0
    #
    #Die Anzahl an Lottozahlen, die den vom Spieler gewählten Zahlen gleicht um den Preis in dieser Gewinnklasse zu erhalten.
    #=> https://www.powerball.com/powerball-prize-chart
    NumberMatchToWin: 5
    #
    #Die Anzahl an additionalen Lottozahlen (meist SuperZahlen genannt),
    #die den vom Spieler gewählten additionalen Zahlen gleicht um den Preis in dieser Gewinnklasse zu erhalten. (In Kombination mit den normalen Zahlen)
    AdditionalNumberMatchToWin: 1
    #
    #ExecutableCommand ist eine Liste aus Befehlen, welche beim gewinnen der Gewinnklasse per Konsole ausgelöst werden. Diese Liste muss nicht bei allen Gewinnklassen dabei stehen.
    #Dabei ist diese Liste wie folgt aufgebaut:
    #Der erste Parameter ist entweder SPIGOT oder PROXY. Es deklariert wo der Befehl von der Konsole ausgelöst werden soll. Achtung! VELOCITY ist nur möglich wenn ein Drittplugin das Interface CommandToVelocity über IFH bereitstellt.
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
      Displayname: '&cGewinnschein der &f%lotteryname% &cLotterie'
      Lore:
      - '&eDu hattest %matchchoosennumberamount% & %matchadditionalchoosennumberamount% Richtige! Deine Zahlen: &f%itemmatchchoosennumber% &f| %itemmatchadditionalchoosennumber%'
      - '&eDu hast die Gewinnklasse %wc1level% gewonnen!'
      - '&eDatum &f%drawtime%'
      - '&eDein Preis &r&f%winningclass1payout%'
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
    Payout: 22.0
    NumberMatchToWin: 5
    AdditionalNumberMatchToWin: 0
  '3':
    PayoutType: PERCENTAGE
    Payout: 12.0
    NumberMatchToWin: 4
    AdditionalNumberMatchToWin: 1
  '4':
    PayoutType: PERCENTAGE
    Payout: 9.0
    NumberMatchToWin: 4
    AdditionalNumberMatchToWin: 0
  '5':
    PayoutType: PERCENTAGE
    Payout: 5.0
    NumberMatchToWin: 3
    AdditionalNumberMatchToWin: 1
  '6':
    PayoutType: PERCENTAGE
    Payout: 4.0
    NumberMatchToWin: 3
    AdditionalNumberMatchToWin: 0
  '7':
    PayoutType: PERCENTAGE
    Payout: 3.0
    NumberMatchToWin: 2
    AdditionalNumberMatchToWin: 1
  '8':
    PayoutType: LUMP_SUM
    Payout: 5.0
    NumberMatchToWin: 1
    AdditionalNumberMatchToWin: 1
  '9':
    PayoutType: LUMP_SUM
    Payout: 2.5
    NumberMatchToWin: 0
    AdditionalNumberMatchToWin: 1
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