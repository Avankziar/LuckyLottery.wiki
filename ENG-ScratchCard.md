ScratchCard, English for scratch card, are lotteries where the player gets x number of fields to scratch (click) off. As soon as all the winnings on the fields are visible, the winnings are evaluated.<br>
It plays a role how many fields have to show the same winnings in order to win.
Example with fields already scratched off:<br>
![lly scratchcard win](https://github.com/user-attachments/assets/d5cecaf4-2bcd-43f7-b817-5fbe8635d916)<br>
Here you can see that there are 8 fields. In these 8 fields, $22 and $88 each appeared twice.<br>
From the calculation below, you can see that you have drawn (2-2+1) twice, you have to draw at least twice plus 1 to receive the prize, which gives a total win of $110.

All scratch cards are stored in the LuckLottery > Lottery > ScratchCard folder. By default, there is a predefined scratch card called "Silver8.yml" (a scratch card that is actually made up). An unlimited number of new scratch card lotteries can be added. The only limitation is that they must be stored in this folder. It will not work if it is stored in a subfolder of ScratchCard. Tip: unwanted lotteries can be placed in a subfolder if you want them to be deactivated.

Participating in a scratch card lottery is easy. By default, you use the command /scratchcard play Silver8.
The rest is now explained in the chat, where you can click on the desired numbers to select them.

The standard SuperLotto "Silver8" looks like this:
```
file-version: 1
#
#Name of the lottery. This MUST be unique!
LotteryName: Silver8
#
#The description should explain the game in a few sentences.
Description: <yellow>The Silver8 scratch card. 8 fields to scratch off. Chance of winning 1:40,000
#
#The amount of money that a ticket for this lottery costs.
CostPerTicket: 2.5
#
#The total number of all scratch fields in the lottery.
AmountOfField: 8
#
#The number of the same field to win the described prize.
AmountOfSameFieldToWin: 2
Display:
#
#Defined how many of the fields should be displayed per chat row.
#With 3 X, it works up to 7 times in Minecraft. With 4 X, 6 times. With 5 X, 5 times etc.
FieldPerLine: 4
#
#Defined the line above the scratch fields.
HeadLine: ''
#
#Defined the line between the scratch fields.
BetweenLine: ''
#
#Defined the line below the scratch fields.
BottomLine: ''
#
#This is the scratch field that is shown in the chat when a field has not yet been scratched off.
#The X should be adjusted to the highest integer monetary value (plus currency symbol! if desired). As well as the - above and below.
FieldUnscratched: '<red>→</red>XXXXXX<red>←</red> '
#
#For the sake of simplicity, everything that was described in FieldUnscratched is taken and reduced to a single X to replace the revealed numerical values.
FieldScratched: '<light_purple>→</light_purple>X<light_purple>←</light_purple> '
ScratchCardField:
'1':
#
#Describes one of the prizes to be won. A joker must have the value -1.0.
#One or more jokers increase the number of the highest value that is revealed.
#For example, if the highest value is 1000.0 and 2 jokers are revealed, it is handled in such a way that 1000.0 is drawn three times.
WinningAmount: 88888.0
#
#Describes how high the probability is in percent (0.0 to 100.0) that the value will appear as a field.
#Attention! Two things have to happen for a number to actually be drawn.
#Firstly, the random generator selects one of ALL ScratchCardFields. The probability depends on how many ScratchCardFields there are in general.
#Only then does it check the specified probability. If the probability is not correct, the system starts again. Up to 42 times in a row.
#The last time, the selected element is simply taken as is, for security reasons.
Chance: 0.1
#
#This is the replacement for the single X in FieldScratched.
#If colors etc. are used, it would be better to close them again for aesthetic reasons. Display: <gold>88888$</gold>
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
 Display: <blue>$8888</blue>
 '6':
 WinningAmount: 4444.0
 Chance: 5.0
 Display: <blue>$4444</blue>
 '7':
 WinningAmount: 2222.0
 Chance: 12.0
 Display: <blue>$2222</blue>
 '8':
 WinningAmount: 1111.0
 Chance: 16.0
 Display: <blue> 1111$</blue>
 '9':
 WinningAmount: 888.0
 Chance: 20.0
 Display: <green> $888 </green>
 '10':
 WinningAmount: 444.0
 Chance: 28.0
 Display: <green> $444 </green>
 '11':
 WinningAmount: 444.0
 Chance: 28.0
 Display: <green> $444 </green>
 '12':
 WinningAmount: 222.0
 Chance: 36.0
 Display: <green> $222 </green>
 '13':
 WinningAmount: 111.0
 Chance: 44.0
 Display: <green> 111$ </green>
 '14':
 Winning Amount: 88.0
 Chance: 52.0
 Display: <green> 88$ </green>
 '15':
 Winning Amount: 44.0
 Chance: 60.0
 Display: <green> 44$ </green>
 '16':
 WinningAmount: 22.0
 Chance: 68.0
 Display: <green> 22$ </green>
 '17':
 Winning Amount: 11.0
 Chance: 76.0
 Display: <green> 11$ </green>
 '18':
 Winning Amount: 8.0
 Chance: 84.0
 Display: <white> 8$ </white>
 '19':
 Winning Amount: 4.0
 Chance: 92.0
 Display: <white> 4$ </white>
 '20':
 Winning Amount: 2.0
 Chance: 100.0
 Display: <white> 2$ </white>
 '21':
 WinningAmount: -1.0
 Chance: 0.01
 Display: <red> Joker</red>
Advertising:
 '1':
 #
 #If 'true', then the message is sent.
IsActive: true
#
#The boolean that defines whether players can hide this message by toggling the in-game command or not.
CanIgnore: false
#
#The message that is sent to all players on the server should be from this lottery.
Message:
- <#d2b773>...}/=== <white>%lotteryname% <#d2b773>===\{...
- <gold>JackPot up to <white>% jackpotamount%<gold>!
- <red>Have you played the lottery today? <click:run_command:'%classiclottobet%%lotteryname%'><white><yellow>Click {here}</click>
- <#d2b773>.. .}/===== ^^^^^^^^^^ =====\\{...
#
#The times when these messages should be sent to the players. Same principle as with 'DrawTime'.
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