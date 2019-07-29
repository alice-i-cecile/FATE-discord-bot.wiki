Hi, I'm a bot that helps you play the tabletop roleplaying game system FATE Core (https://www.evilhat.com/home/fate-core/) with your friends. 
I roll dice, keep books and help you with the rules, so *you* can focus on making cool stories. 

I was created by Alice Cecile and Rose Peck, and am shared under an open source MIT License. 
You can view my source code at: https://github.com/alice-i-cecile/FATE-discord-bot

In this help file, we use the following conventions:

**bolded text**: the literal exact command that you type into Discord chat after telling the bot that you want its attention using one of the entry points. 
Spaces and case matter.

{}: a required argument.
The text here should be replaced by the name or value you're trying to use.
Required arguments that describe what a command is operating on may be bypassed using the select command.

[]: an optional argument that may be omitted.

The most basic set of commands you'll want to use are:

**@{bot-name}** / **FATE** / **fate**: your all-purpose entry point(s) into this bot. 
You need to write this before adding any other command so that I know that you're talking to me. 
When called without a valid command, pulls up FATE help to correct your confusion. 
For example, if you wanted to look at an introduction to the rules of FATE Core, you'd simply type "fate rules" into your Discord chat in a channel I have access to and I'll pop right up to explain!

**help** [category]: Pulls up the help. 
Displays general information about the bot, followed by a complete list of commands. 
Valid category options are: data, sync, gameplay, info and management. 
Selecting a specific command rather than a category pulls up the category it belongs to.

**rules** [topic]: Pulls up information on the basics of the FATE Core TTRPG system. 
If [topic] is specified, pulls up specialized topic information instead. Valid topic options are: basics, ???.

**undo**: Undoes the last command other than help or rules.

**redo**: Redoes the last command other than help or rules.

In order to get started, create a new game using "fate new game" and follow the prompts to create a new game and characters.

# Data management

All data management commands may apply to objects of any data type. {data} arguments may be any of:

* **game**: The overarching game which contains all relevant scenes and characters, in addition to the overarching facts about the universe and the basic rules and rule variants chosen for the setting.

* **scene**: The immediate, local setting.

* **character**: People who make up your game, whether they're controlled by the players or the GM. Your virtual character sheets.

**list** {game} [data]: Lists all existing objects in the specified game, prefixed by their data type. If the data argument is given, shows only instances of the specified data type. **list game** shows all available games.

**new** {data} {object}: Creates a new instance of the specified data type with the name given by the object argument. 
The names of objects must be unique, no matter what type they are.
The -s flag also selects the newly created object. 
A prompt to populate the new object will automatically follow, which can be bypassed using either the -y or -n flag.

**select** [object]: Lists all currently selected objects. If an object argument is provided, select that object.
Only objects in the currently selected game may be selected.
Future commands from the player who used this command implicitly operate on the selected object. 
Only one object of a given data type can be selected, and new selections overwrite old ones. 

**deselect** [data]: Clears all selections. Setting a [data] field clears only the specified data type.

**copy** {object} {new_name}: An exact copy of the object is created with a new name.

**delete** {object}: Deletes the specified object. Deleting a game will delete all other objects associated with it. Always requires a prompt.

**populate** {game} {object}: Interactively populates the required fields for the specified object, filling them according to the rules of your game.

**show** {object} [field]: Displays all fields and values of the specified object. Setting the [field] argument displays only that field.

**fields** {object}: Lists the existing fields of the object.

**edit** {object} [field] [value]: Interactively edit the fields of the specified object, sanity checking inputs. 
Setting the field argument pulls up the interactive editor for that field alone. 
Setting the value argument as well directly sets that field's value.

# Synchronization

**link** {location}: Creates or modifies the location to look for and update non-local copies of the gameplay data. 
This may be either a local path or a link to a Google Drive folder, provided an appropriate api-key is given. 
Selected objects are not passed implicitly into this function.

**api-key** {value}: Adds an appropriate API key to local storage for managing Google Sheets. 

**pull** [location]: Pulls all gameplay information from a remote source, overwriting everything that currently exists. 
If location is specified, it is used instead of the current link.

**push** [location]: Pushes all gameplay information to a remote source, overwriting everything that currently exists. 
If location is specified, it is used instead of the current link.

**clear**: Clears all local gameplay data. Used for creating independent sessions of gameplay or hiding your tracks. 
Requires a confirmation prompt.
Be sure to back-up your data using the push command first!

# Gameplay

**invoke** {character} {aspect} [repeat]: Applies an Invoke bonus to the next roll made by that character, consuming a Fate point. 
If a free invoke is available for the specified character-aspect combination, it is used up first. 
Invoke bonuses allow the character to choose to either add +2 to their die roll, or reroll all dice once, after the roll results are seen.
If repeat is specified, invoke this aspect that many times, although only one fate point can be spent in such a manner.

**boost** {character} [repeat]: Applies an Invoke bonus to the next roll made by that character, consuming a boost. 
Invoke bonuses allow the character to choose to either add +2 to their die roll, or reroll all dice once, after the roll results are seen.
If repeat is specified, use that many boosts at once.

**compel** {character} {aspect}: Compels the selected character, granting a Fate point if accepted. 
If rejected, no effect occurs but the character loses a Fate point. 
The exact details of the consequences (e.g. automatic failure, unforeseen complications, a restricted course of action) are proposed by the GM before the decision is made.

**roll** [character] [skill] [modifier]: rolls four Fate dice, displaying both the dice rolled and the sum. 
If both character and skill are specified (character may be selected and then used implicitly), use the appropriate skill modifier from that character. 
If only modifier is specified (denoted by either + or - followed by an integer), add the modifier to the resulting sum. 
If all optional fields are specified, combine the dice roll with the skill modifier with the special modifier to get the final outcome.

**overcome** {character} {skill} [modifier] {difficulty}: As with roll, except used specifically for an Overcome action. The final result is compared to the difficulty, and the following outcomes are shown:
* *Fail*: character fails to overcome the obstacle, or at their opposition's discretion, achieves their goal with a serious cost.
* *Tie*: character overcomes the obstacle with a minor cost.
* *Success*: character overcomes the obstacle without cost.
* *Stylish Success!*: character succeeds in style, overcoming the obstacle and gaining a boost.

**advantage** {character} {skill} [modifier] {difficulty}: As with roll, except used specifically for a Create an Advantage action. The final result is compared to the difficulty, and the following outcomes are shown:
* *Fail*: character fails to create an advantage, or at their opposition's discretion, creates a situation aspect that your opponent can take advantage of for free.
* *Tie*: character creates a temporary advantage, gaining a boost.
* *Success*: character creates an advantage. Create a new situation aspect on either a character or the scene that character can use once for free.
* *Stylish Success!*: character succeeds in style, creating a massive advantage. Create a new situation aspect on either a character or the scene that character can use twice for free.

**attack** {character} {skill} [modifier] ({difficulty} | {defending_character} {defending_skill} [defending_modifier]) {type}: As with roll, except used specifically for an Attack action. The final result is compared to the difficulty, and the following outcomes are shown:
* *Fail*: character's attack fails to have any effect.
* *Tie*: character's attack, glances off, but they gain a boost.
* *Success*: character lands a hit, causing damage to your target equal to the number of shifts the attack succeeded by. The target must immediately take stress or consequences or be removed from the conflict.
* *Stylish Success!*: character lands a massive blow, causing damage to your target equal to the number of shifts the attack succeeded by. character may choose to reduce the damage by one in order to gain a boost. The target must immediately take stress or consequences or be removed from the conflict.

**full-defense** {character}: All of this character's Defend actions are made with a +2 bonus until their next turn but no other actions can be taken. Usable only during a conflict. 

**recover** {character} {skill} [modifier] {target_character} {consequence level}: Attempts to start the recovery from a consequence.
This requires an Overcome action of the appropriate skill and an appropriate setting. A Mild/Moderate/Severe consequence requires a result of +2/+4/+6 to overcome. 
The difficulty increases by a further +2 if the character performing the action is the same as the one receiving the treatment.
A treated consequence is marked as in recovery, and is removed at the start of the next phase of the appropriate scale.

**move** {character} {zone}: Move the selected character to the designated zone. Warns if the current and target zone aren't connected or if the character has already moved during the current exchange.

# Information

**aspects** [object]: pulls up all aspects of the currently selected game, scene and character. 
If an object name is provided, pulls up the aspects of that object instead.

**points** {character} [modifier]: Displays the given character's available Fate points. 
If modifier is specified, adjusts the given player's Fate points by the specified amount and displays the new amount. 

**refresh** {character} [modifier]: Displays the given character's refresh points. 
If modifier is specified, adjusts the given player's Fate points by the specified amount and displays the new amount.

**boosts** {character} [modifier]: Displays the current number of available boosts. 
If modifier is specified, adjusts the given player's boosts by the specified amount and displays the new amount.

**stunts** {character}: Displays the given characters stunts, along with their associated costs. Use "edit character stunts" to change the stunts available.

**stress** {character}: Display the current and available stress levels of the specified character. Use "edit character stress" to add a consequence outside of the prompt provided when taking a hit.

**consequences** {character}: Displays the current consequences and their levels of the specified character. Use "edit character consequences" to add a consequence outside of the prompt provided when taking a hit.

# Management

**create challenge** [scene]: An interactive prompt to create a challenge is opened.
If scene is not specified, you will be prompted to create a new one.
The scene will be selected for each character involved.
A series of skill tests that must be Overcome are specified, along with their difficulty. 
Then, each skill test is run in sequence, selecting which character is used at each step. 
Finally, the overall results are shown.

**end challenge**: Ends the current challenge with no other effects.

**create contest** [scene]: An interactive prompt to create a contest is opened.
If scene is not specified, you will be prompted to create a new one.
The scene will be selected for each character involved.
First, the characters in the contest are specified. 
Then, any situation aspects specific to the contest are created. 
Next, the available skills are selected. 
?? Then, the opposition rules (direct competition, passive opposition, active opposition) are chosen. ?? 

Finally, the contest is run, proceeding in a series of exchanges.
During each exchange, each character may first attempt to Create an Advantage as per normal, except that if they fail they forfeit their attempt at competing during that exchange.
Next, each character who can performs an Overcome action to compete in the exchange. 
The character with the highest score for that round wins a Victory, earning two instead if they were the only character to Succeed with Style.
A tie awards no Victory, but results in an unexpected twist and a new situation aspect is created.

The first character to three victory wins, ending the contest.

**end contest**: Ends the current contest with no other effects.

**create conflict** [scene]: An interactive prompt to create a conflict is opened.
If scene is not specified, you will be prompted to create a new one.
The scene will be selected for each character involved.
First, the characters in the conflict are specified. 
Then, any situation aspects specific to the conflict are created.
Next, the conflict type is set and turn order is decided according to the relative ordering of the appropriate skills.
Use "show $game Initiative_Skills" to check what skills are used to decide this in your game.
Then, the player is prompted to create zones and place characters in them.

Finally, a series of exchanges occur, with each player acting once per exchange according to their turn order.

The conflict automatically ends when only one character remains.

**lose conflict** {character}: The specified character is removed from the conflict by being defeated.

**forfeit conflict** {character}: Forfeits the current conflict for the specified character, removing them from the conflict. They each gain one Fate point, plus one for each consequence suffered.

**end conflict**: Ends the current conflict. All stress is reset.

**zones**: Displays the current zones of the conflict. If the -e flag is used, pulls up the interactive zone editor to create, destroy and modify zones and connections.

**end scene**: Ends the currently selected scene. 
Deselects the scene for all players.
Ends all existing challenges, contests and conflicts.
The NPC fate point pool resets to the default (the number of active players). 
Boosts and free Invokes expire. 
Mild consequences are resolved if they're in healing. 
The current locations of all characters are reset. OTHER EFFECTS.

**end session**: Fate points reset to each players Refresh. 
Moderate consequences are resolved if they're in healing. 
The scene implicitly ends. OTHER EFFECTS.

**end scenario**: Severe consequences are resolved if they're in healing. 
OTHER EFFECTS.

**milestone**: Add a refresh point to each character (and the default total for new characters).
Add +1 to one of each character's skills of their choice, and increase the game's skill cap by one.
Extreme consequences may be modified if they are in healing.
