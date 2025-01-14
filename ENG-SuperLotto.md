SuperLotto, a synonym for a group of lotteries (e.g. EuroJackpot, PowerBall), are lotteries where the player chooses x number of numbers from y number of numbers and z number of numbers from t number of numbers.<br>
For example, in the PowerBall from the USA, the player can choose from 5 out of 69 and 1 out of 26. In Germany, the 1 out of 26 would be called Super Numbers in the EuroJackpot, hence the name "SuperLotto" (Lotto is the standard lottery in Germany).

All super lotteries are stored in the LuckLottery > Lottery > SuperLotto folder. By default, there is a predefined super lotteries called "PowerBall.yml".

An unlimited number of new super lotteries can be added. The only limitation is that they must be stored in this folder. It will not work if it is stored in a subfolder of ClassicLotto. Tip: Lotteries you don't want can be put in a subfolder if you want them to be deactivated.

Participating in a super lottery is easy. The standard command is /superlotto play PowerBall.<br>
The rest is now explained in the chat, where you can click on the numbers you want to select them.

The standard SuperLotto "PowerBall" looks like this:
```
file-version: 1
#
#Name of the lottery. This MUST be unique!
LotteryName: PowerBall
#
#The description should explain the game in a few sentences.
Description: <yellow>The super lottery. 5 numbers from 69 and 1 number from 26 are selected. The chance of winning is 1:292,201,338
#
#The minimum amount of money in the jackpot.
StandardPot: !!float '4.0E7'
#
#The maximum amount of money the jackpot can be.
MaximumPot: !!float '1.7976931348623157E308'
#
#The amount of money that is added to the jackpot if no one wins the highest prize category.
#The part of the pot that was not won is taken and added to this amount.
AmountToAddToThePotIfNoOneIsWinning: !!float '1.0E7'
#
#The amount of money that a ticket for this lottery costs.
CostPerTicket: 2.0
#
#The amount of tickets a player can buy for one lottery round. -1 is infinite.
MaximalAmountOfTicketWhichCanAPlayerBuy: -1
#
#Declares the first number from the numbers to be chosen.
FristNumberToChooseFrom: 1
#
#Declares the last number from the numbers to be chosen.
LastNumberToChooseFrom: 69
#
#Declares how many numbers you can choose from the number range to be chosen.
AmountOfChoosedNumber: 5
#
#Declares the first number from the additional numbers to be chosen.
AdditionalFristNumberToChooseFrom: 1
#
#Declares the last number from the additional numbers to be chosen.
AdditionalLastNumberToChooseFrom: 26
#
#Declares how many numbers you can choose from the additional number range to be chosen.
AdditionalAmountOfChoosedNumber: 1
#
#The server where the draw should take place. If only one Spigot/Paper/etc. is running, you can ignore this.
#
#The server where the draw should take place. If only one Spigot/Paper/etc. is running, you can ignore this. DrawOnServer: hub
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
Winning Class:
 '1':
 #
 #The PayoutType can consist of the following values: LUMP_SUM or PERCENTAGE
#LUM_SUM gives all winners of this prize category the same lump sum.
#PERCENTAGE takes the percentage value from the total pot and divides it among all winners of the prize category.
#What applies is then defined in the path 'WinningClass.Number.Payout'.
PayoutType: PERCENTAGE
#
#Lotto always pays out a certain percentage of the jackpot to the winners of a prize category.
#All winners of the same prize category share this share.
#The higher the level of the prize category, the less you win.
Payout: 45.0
#
#The number of lottery numbers that match the numbers chosen by the player to receive the prize in this prize category.
#=> https://www.powerball.com/powerball-prize-chart
NumberMatchToWin: 5
#
#The number of additional lottery numbers (usually called super numbers),
#that match the numbers chosen by the playeralen numbers to receive the prize in this prize category. (In combination with the normal numbers)
AdditionalNumberMatchToWin: 1
#
#ExecutableCommand is a list of commands that are triggered via the console when the prize category is won. This list does not have to be included for all prize categories.
#This list is structured as follows:
#The first parameter is either SPIGOT or PROXY. It declares where the command should be triggered by the console. Attention! PROXY is only possible if a third-party plugin provides the CommandToVelocity interface via IFH.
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
Display name: '&cWinning ticket of the &f%lotteryname% &cLottery'
Lore:
- '&eYou got %matchchoosennumberamount% & %matchadditionalchoosennumberamount% right! Your numbers: &f%itemmatchchoosennumber% &f| %itemmatchadditionalchoosennumber%'
- '&eYou won the prize category %wc1level%!'
- '&eDate &f%drawtime%'
- '&eYour price &r&f%winningclass1payout%'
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
 #If 'true' then the message will be sent.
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
```