# Foreword
All commands and command-related permissions can be changed! Everything that follows are the standard settings!<br>
<b>Tip: If only one permission should be assigned for a permission group, to make everything a little easier, you can use this for all commands in commands.yml. This saves you work. Simply transfer the YAML to the other servers.</b>

# Meaning of characters
Characters are always used in commands to describe states. Here is a list for your understanding.
* [] = argument is optional
* <> = argument must be used
* [<> <> []] = argument sequence is optional, but if used, arguments 1 and 2 are mandatory, argument 3 is still optional
* <[] <>> [] [] = argument sequence is mandatory, but if 2 arguments are specified, the 1st argument is no longer optional.
* Page numbers always start at 0.

# Commands
The following are the **standard** commands:
|Usage|Description|For admins?|Console input|
|---------|----------|---------|---------|
|/lly|InfoCommand for all commands of the LLY plugin that you have permission for.|||
|||||
|/classiclotto [classiclotto] |Lists all classic lotteries and with optional arguments gives detailed information.|||
|/classiclotto addpot &lt;classiclotto&gt; &lt;AmountToAdd&gt; [-broadcast]|Adds the specified amount to the current pot. Optionally with broadcast for all online players.|X||
|/classiclotto drawnow &lt;classiclotto&gt; [numbers.../reopen]|Draws the lottery now. Optionally, the applicable numbers can be specified and/or the lottery can be reopened after the draw for manually drawn lotteries.|X|X|
|/classiclotto giveticket &lt;classiclotto&gt; [NumberOfTickets]|Gives all online players a ticket in the lottery. Optionally with the number of tickets to be awarded and/or a single player.|X|X|
|/classiclotto nextdraws &lt;classiclotto&gt;|Shows all the next draws of the lottery.|||
|/classiclotto open &lt;classiclotto&gt;|Opens a lottery. If the lottery is drawn manually, this must also be done via a command.|X||
|/classiclotto play &lt;classiclotto&gt; [number] [boolean repetition] [confirm]|Plays in the specified lottery.|||
|/classiclotto repeat &lt;classiclotto&gt; &lt;id&gt;|Sets the ticket to repeat the numbers. If the draw has already ended, a new ticket is created.|||
|/classiclotto setpot &lt;classiclotto&gt; &lt;AmountToBet&gt; [-broadcast]|Resets the lottery pot. Optionally with broadcast for all online players.|X||
|/classiclotto ticketlist &lt;classiclotto&gt; [Page]|Lists the player's last 10 tickets for the specified lottery.|||
|||||
|/superlotto [superlotto]|Lists all super lotteries and, with optional arguments, provides detailed information.|||
|/superlotto addpot &lt;superlotto&gt; &lt;AmountToBeAdd&gt; [-broadcast]|Adds the specified amount to the current pot. Optionally with broadcast for all online players.|X||
|/superlotto drawnow &lt;superlotto&gt; [numbers.../a and the numbers.../reopen]|Draws the lottery now. Optionally, the applicable numbers can be specified (super numbers with a in front of the number) and/or reopens the lottery after the draw for manually drawn lotteries.|X|X|
|/superlotto giveticket &lt;superlotto&gt; [numberoftickets]|Gives all online players on the same server a ticket in the lottery. Optionally with the number of tickets to be awarded and/or a single player.|X|X|
|/superlotto nextdraws &lt;superlotto&gt;|Shows all the next draws of the lottery.|||
|/superlotto open &lt;superlotto&gt;|Opens a lottery. If the lottery is drawn manually, this must also be done via a command.|X||
|/superlotto play &lt;superlotto&gt; [number/a and the number] [boolean repeat] [confirm]|Plays in the specified lottery.|||
|/superlotto repeat &lt;superlotto&gt; &lt;id&gt;|Sets the ticket to repeat the numbers. If the drawing has already ended, a new ticket is created.|||
|/superlotto setpot &lt;superlotto&gt; &lt;AmountToBeSet&gt; [-broadcast]|Resets the lottery pot. Optionally with broadcast for all online players.|X||
|/superlotto ticketlist &lt;superlotto&gt; [page]|Lists the player's last 10 tickets for the specified lottery.|||
|||||
|/scratchcard [scratchcard]||||
|/scratchcard &lt;scratchcard&gt; [NumberOfTickets] [boolean] [PlayerName]|Gives all online players a ticket in the scratchcard lottery. Optionally with the number of tickets to be awarded and/or whether all fields have already been scratched off and/or to an individual player.|X|X|
|/scratchcard &lt;scratchcard&gt; [Number/-a]|Plays in the specified scratchcard. -a for everything already scratched off.|||