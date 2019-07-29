# Game

Name: Globally unique string

Characters: List of Characters

Scenes: List of Scenes

Current_Issues: List of strings

Impending_Issues: List of strings

Aspects: Globally unique list of strings

Skill_Cap: Small positive integer

Character_Refresh: Small positive integer

Character_Initial_Stunts: Small positive integer

Stress_Tracks: Set of strings

Default_Stress_Boxes: Small positive integer

Default_Consequence_Slots: Dictionary mapping unique, small, positive integers to one of {Scene < Session < Scenario < Milestone} such that the mapping is monotonically nondecreasing. 

Skill_List: Set of strings

Character_Initial_Skill_Points: Small positive integer

Initiative_Skills: Dictionary of lists which contain strings which match those found within Skill_List, the keys corresponding to Stress_Tracks.

Stress_Skills: Dictionary of strings which match those found within Skill_List, the keys corresponding to Stress_Tracks.

# Scene

Name: Game unique string

Aspects: Globally unique list of strings

Challenges: List of Challenges

Contests: List of Contests

Conflicts: List of Conflicts

# Character

Name: Game unique string

Player_Character: Boolean

Description: String

Aspects: Globally unique list of strings

Skills: Dictionary with the associated Game's Skill_List as keys, and small positive integers as values

Stunts: Table with column one as a unique string listing the name, column two as a small positive integer describing its refresh cost, column three as a small positive integer describing its activation cost in fate points, column four with its recharge period, column five as a string with the stunt's description and column six as whether the ability is on cooldown. 

Extras: List of strings

Fate_Points: Small positive integer

Boosts: Small positive integer

Invoke_Count: Small positive integer

Free_Invocations: Dictionary mapping aspect names to small strictly positive integers

Total_Refresh: Small strictly positive integer

Current_Refresh: Small strictly positive integer

Stress: Dictionary mapping stress types to a max and current integer

Consequence_Slots: Dictionary mapping Game.Default_Consequence_Slots.keys to strings, interpreting "" as no consequence. 