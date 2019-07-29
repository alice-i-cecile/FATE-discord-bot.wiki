# Game

Name: Globally unique string

Current_Issues: List of strings

Impending_Issues: List of strings

Aspects: Globally unique list of strings

Skill_Cap: Small positive integer

Character_Refresh: Small positive integer

Character_Initial_Stunts: Small positive integer

Stress_Tracks: Set of strings

Default_Stress_Boxes: Small positive integer

Consequence_Slots: Unique ascending list of small positive integers

Consequence_Slot_Healing: Unique weakly ascending list of {Scene < Session < Scenario < Milestone}, of the same length as Consequence_Slots.

Skill_List: Set of strings

Character_Initial_Skill_Points: Small positive integer

Initiative_Skills: Dictionary of lists which contain strings which match those found within Skill_List, the keys corresponding to Stress_Tracks.

Stress_Skills: Dictionary of strings which match those found within Skill_List, the keys corresponding to Stress_Tracks.

# Scene

Name: Globally unique string

Aspects: Globally unique list of strings

# Character

Name: Globally unique string

Player_Character: Boolean

Description: String

Aspects: Globally unique list of strings

Skills: Dictionary with the associated Game's Skill_List as keys, and small positive integers as values

Stunts: Table with column one as a unique string listing the name, column two as a small positive integer describing its refresh cost, column three as a small positive integer describing its activation cost in fate points and column four as a string with the stunt's description. 

Extras: List of strings

Fate points: Small positive integer

Refresh: Small strictly positive integer

Max_*_Stress: Small strictly positive integer

Current_*_Stress: List of boolean values up to the maximum stress of the corresponding type

Consequence_Slots: Unique ascending list of small positive integers

Healing_Consequences: List of boolean values equal in size to Consequence_Slots. Each boolean defaults to False.

Current_Consequences: List of strings equal in size to Consequence_Slots. Each string defaults to "".