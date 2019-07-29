# Game

## Rules

Populating a new game $game. Would you like to use a ruleset template?

> [y/n]

Select from a list of the following options:
* 1. Default FATE Core
* 2. Eclipse Phase

> [1/2]

Please set the basic rules of this game. First, select which skills are going to exist in this setting. 

Enter a skill, or say "done" to finish.

> %s

What is the highest that these skills can reach? Default power level for characters is +4.

> +%d

How many skill points do player characters start with? Based on the number of skills you have created, and the current skill cap, we recommend at least %d in order to allow for a simple pyramid, and at most %d in order to ensure characters must make meaningful tradeoffs.

> %d

How many refresh points do player characters start with? The default is 3.

> %d

Next, select the type of stresses characters in this world can encounter, which also determines the types of conflicts which may occur. Default stress types are Physical and Mental.

Please enter a stress type, or say "done" to finish.

> %s

How many stress boxes do characters have by default? The default number is 2, and additional stress boxes are progressively more powerful.

> %d

How much stress can each consequence box on the character absorb and when can they recover if they're in healing? By default, characters have three consequence boxes, which absorb 2, 4 and 6 points of stress each and can be recovered following a scene, session and scenario respectively.

Please enter the amount of stress the next consequence box can take, followed by its recovery period (one of scene, session, scenario or milestone).

> %d %period

Which skills are used for deciding who goes first in a conflict?

For $Stress_Track, please enter the three skills in order which are used to decide the order. The second skill is only used if the score in the first skill is tied, and the third skill is only used in case both the first and third skill are tied.

> %skill

Which skills are used for increasing resilience to stress? These skills grant additional stress boxes, and eventually an extra mild consequence slot that can be used for the corresponding stress type.

For $Stress_Track, please enter the skill which increases resilience.

> %skill

## Worldbuilding

Now, let's start fleshing out your world. First, describe any current issues in the world. These will be able to be invoked as aspects.

Enter a current issue, or say "done" to finish.

> %s

Next, decide if there are any impending issues which will become a problem, but aren't yet.

Enter an impending issue, or say "done" to finish.

> %s

You're all done! You can select this game with "**select $game**" and then start creating characters with "**new character** {name}"

# Scene

Populating the scene $scene. Please enter a situation aspect that describes an element of the scene that could be invoked.

> %s

Enter another situation aspect, or say "done" to finish.

> [y/n]

# Character
Populating a new character $character. Is this a player character, or is it an NPC who will controlled by the Game Master?

> [PC/NPC]

% NPC jumps straight into quick creation.
 
Would you like to use the story-driven character creation, or the quick one?

> [story-driven/quick]

## Story-driven

First up: the high concept. This aspect describes your character's ambitions, goals and role in life.

Please enter your high concept aspect.

> %s

Next, your trouble aspect. This is what complicates your character's existence: a problematic relationship or personal struggle.

Please enter your trouble aspect.

> %s

Now for the Phase Trio! In this phase, you expound upon your character's background, and create aspects to match.

First, describe your character's first adventure.

> %s

Now, create an aspect to match that.

> %s

Next up: describe how you played a supporting role in another player character's adventure.

> %s

Now, create an aspect to match that.

> %s

Finally, describe how you played a supporting role in a different player character's adventure.

> %s

Now, create an aspect to match that.

> %s

Next up: skills. These are your bread-and-butter talents, and determine how competent your character is at various important tasks.

Select one skill at Great (+4) bonus by typing in the skill(s) name, separated by spaces.

> %skill

Select two skills at Good (+3) bonus by typing in the skill(s) name, separated by spaces.

> %skill

Select three skills at Fair (+2) bonus by typing in the skill(s) name, separated by spaces.

> %skill

Select four skills at Average (+1) bonus by typing in the skill(s) name, separated by spaces.

> %skill

Now, select three stunts.

Enter another stunt. Enter the stunt name first, followed by it's refresh cost (most cost 1), then its cost to use in Fate Points (most cost 0), then its recharge period (most are "unlimited") and finally the description of what it does. To enter a stunt quickly with default costs, use {name} / {description} in your reply instead.

> %s %d %d %s

You can purchase additional stunts at the cost of refresh points. Add another stunt as before, or say "done" to proceed.

> %s %d %d %s

You have $refresh refresh points remaining.

Finally, add any extras your character has.

Type in an extra, or say "done" to finish character creation.

> %s

## Quick
Let's get this done quickly!

What aspects does this character have?

Enter another character aspect, or say "done" to finish.

> %s

Would you like to set skills interactively or directly?

> [interactive/direct]

What bonus is applied for $skill?

> %d

Please enter a skill name, followed by a number indicating the modifier. Unmentioned skills default to +0. Say "done" to finish.

> %skill %d


Stunts next.

Enter another stunt. Enter the stunt name first, followed by it's refresh cost (most cost 1), then its cost to use in Fate Points (most cost 0), then its recharge period (most are "unlimited") and finally the description of what it does. To enter a stunt quickly with default costs, use {name} / {description} in your reply instead. Say "done" to proceed.

> %s %d %d %s

How many stress boxes does this character have for $stress_track?

> %d

Add an extra, or say "done" to complete character creation.

> %s