The classic lottery (Lotto is a synonym for the German lottery) consists of x number of numbers which are chosen from a y number of numbers. For example, the German lottery is 6 out of 49. This means that the player chooses 6 numbers from 1 to 49. 6 numbers are then drawn in the draw.<br>
The more numbers drawn match the player's chosen numbers, the higher the prize won.

All classic lotteries are stored in the LuckLottery > Lottery > ClassicLotto folder. By default, there is a predefined classic lottery called "Lotto.yml".<br>
An unlimited number of new classic lotteries can be added. The only limitation is that they must be stored in this folder. It does not work if it is stored in a subfolder of ClassicLotto. Tip: Lotteries that are not wanted can be placed in a subfolder if they are to be deactivated.

The standard file looks like this:
```
file-version: 1
#
#Name of the lottery. This MUST be unique!
LotteryName: Lotto
#
#The description should explain the game in a few sentences.
Description: <yellow>The classic lotto, but without Superzahl/Super 6/Spiel 77/Glücksspirale is a draw of 6 out of 49. The process is pretty simple. You choose 6 non-repeating numbers from 1 to 49. The chance of winning is 1:13,983,816.
#
#The minimum amount of money in the jackpot.
StandartPot: 1000000.0
#
#The maximum amount of money the jackpot can reach.
MaximumPot: !!float '1.0E7'
#
#The amount of money that is added to the JackPot if no one wins the highest prize category.
#The part of the pot that was not won is taken and this amount is added.
AmountToAddToThePotIfNoOneIsWinning: 500000.0
#
#The amount of money that a ticket for this lottery costs.
CostPerTicket: 2.5
#
#The amount of tickets a player can buy for one lottery round. -1 is infinite.
MaximumAmountOfTicketWhichCanAPlayerBuy: -1
#
#Declares the first number from the numbers to be chosen.
FristNumberToChooseFrom: 1
#
#Declares the last number from the numbers to be chosen.
LastNumberToChooseFrom: 49
#
#Declares how many numbers you can choose from the number range to be chosen.
AmountOfChoosedNumber: 6
#
#The server where the drawing should take place. If you only have one spigot/paper/etc. running, you can ignore this.
#
#The server where the draw should take place. If only one Spigot/Paper/etc. is running, you can ignore this.
DrawOnServer: hub
#
#If `true`, then the lottery will only be solved via one command and the numbers will be drawn.
#
#If `true`, then the lottery will only be solved via one command and the numbers will be drawn.
DrawManually: false
#
#Declares when the lottery will be drawn. Multiple times can be specified.
#First the week of the month is always given as a number, then the day of the week in capital letters, then the hours and minutes.
#Remember that there are also months with 5 weeks. According to the ISO rule, however, December 1st, 2024, for example, belongs to the 4th week of November.
#Because wherever the first Thursday of the month is, the first week of the month is. DrawTime:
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
#The PayoutType can consist of the following values: LUMP_SUM or PERCENTAGE
#LUM_SUM gives all winners of this prize category the same lump sum.
#PERCENTAGE takes the percentage value from the total pot and divides it among all winners of the prize category.
#What applies is then defined in the path 'WinningClass.Number.Payout'.
PayoutType: PERCENTAGE
#
#The lower the level of the winning class, the less you win.
#In classic lotto, the number of winning classes is the same as the number of numbers the player can choose!
#In reality, the main prize in a lottery is always around 50%. However, anything except equal to or less than 0 is possible.
Payout: 51.0
#
#The number of lottery numbers that are equal to the numbers chosen by the player to receive the prize in this winning class.
#In reality, if more than 8 numbers are drawn, the first correct numbers are usually skipped in the poorer winning classes.
#This means that if you theoretically drew 8 numbers, you could only make 7 or 6 winning classes, so in order to win a prize, you have to have at least 3 correct numbers.
NumberMatchToWin: 6
#
#ExecutableCommand is a list of commands that are triggered via the console when the prize category is won. This list does not have to be included in all prize categories.
#This list is structured as follows:
#The first parameter is either SPIGOT or PROXY. It declares where the command is triggered from the consoleshould be solved. Attention! PROXY is only possible if a third-party plugin provides the CommandToVelocity interface via IFH.
#The second parameter determines a probability of 0 to 100%. This means that if you have already won the prize category, you could use it to determine an execution probability again.
#The third and fourth parameters are a random generator. If you need a number in the command, you can have the random generator roll it. The third is the start and the fourth is the end of the range of randomly generated numbers.
#Parameter five is a boolean that determines that if 'true' the random value of 3. & 4. should be displayed as a double. Aka the random number 12 becomes 12.0. If it should be an integer, the value remains false.
#The last parameter is the command itself. The replacers %playername% for the player name and %random% for the random number are accepted.
ExecutableCommand:
- SPIGOT;100;1;10;false;dummy %playername% %random%
- PROXY;100;1;10;false;dummy %playername% %random%
#
#The KeepsakeItem is a souvenir item that players should receive who have won this prize category.
KeepsakeItem:
Material: BEACON
Amount: 1
#
#Remember, the old color code should still be used for the display name and the lore.
Display name:
- '&cGewinnschein der &f%lotteryname% &cLotterie'
- '&cWinning ticket of the &f%lotteryname% &cLottery'
Lore:
- '&eYou had %matchchoosennumberamount% correct! Your numbers: &f%itemmatchchoosennumber%'
- '&eYou have won the prize category %wc1level%!'
- '&eDate &f%drawtime%'
- '&eYou got %matchchoosennumberamount% right! Your numbers: &f%itemmatchchoosennumber%'
- '&eYou have won the prize category %wc1level%!'
- '&eDate &f%drawtime%'
- '&eYour price &r%winningclass1payout%'
#
#=> https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/meta/ItemMeta.html#getEnchantmentGlintOverride()
EnchantmentGlintOverride: 'null'
#
#=> https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html
#As well as the level of the enchantment behind the ;
Enchantment:
 - PROTECTION;2
 - THORNS;1
 #
 #=> https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html
 ItemFlag:
 - HIDE_ADDITIONAL_TOOLTIP
 -HIDE_ENCHANTS
 '2':
 PayoutType: PERCENTAGE
 Payout: May 25th
 NumberMatchToWin: 5
 '3':
 PayoutType: PERCENTAGE
 Payout: 12.56
 NumberMatchToWin: 4
 '4':
 PayoutType: PERCENTAGE
 Payout: 6,252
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
#If 'true', then the message is sent.
IsActive: true
#
#The boolean that defines whether the player can hide this message by toggling the in-game command or not.
CanIgnore: false
#
#The message that should be sent to all players on the server about this lottery.
Message:
- <#d2b773>...}/=== <white>%lotteryname% <#d2b773>===\{...
- <gold>Current jackpot up to <white>%actualpot%<gold>!
- <aqua>Top prize <white>%highestwinningclass%<aqua>!
- <red>Have you played the lottery today? <click:run_command:'%classiclottobet%%lotteryname%'><white><yellow>Click {here}</click>
- <#d2b773>...}/===== ^^^^^^^^^^ =====\\{...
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