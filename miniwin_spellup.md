<details><summary>Table Of Contents</summary>
<p>
<ul>
<li>[[Introduction|miniwin_spellup#introduction]]</li>
<li>[[Features|miniwin_spellup#features]]</li>
<li>[[Installation|miniwin_spellup#installation]]</li>
<li>[[Troubleshooting|miniwin_spellup#troubleshooting]]</li>
<li>[[Screenshots|miniwin_spellup#screenshots]]</li>
<ul>
<li>[[Summary Tab|miniwin_spellup#summary-tab]]</li>
<li>[[Affected Tab|miniwin_spellup#affected-tab]]</li>
<li>[[Self Tab|miniwin_spellup#self-tab]]</li>
<li>[[Other Tab|miniwin_spellup#other-tab]]</li>
<li>[[Spells Tab|miniwin_spellup#spells-tab]]</li>
</ul>
</ul>
</p></details>

# Introduction
- The miniwindow front end to the bast_spellup plugin

# Features
- can do most of the things from the spellup plugin through the miniwindow
- see [[bast_spellup]] for features and a walkthrough of the capabilities of the spellup plugin
- Everything that can be clicked has a hint that will popup when you mouseover the item

# Installation
- See the [[Installation]] Page
- The default command for this plugin is `mspell`

# Troubleshooting
- to show the window: `mspell spellup front` then `mspell spellup show`

# Tabs
## Summary Tab
- In both Full and Summary mode, the status can be clicked to pause/resume the spellups
- The left link, either an F or B, can be clicked to toggle between Brief/Full Mode
- The A/Add link can be clicked to go to the Spells tab
- Most items can be clicked in the window to go to other tabs
- Brief Summary mode (with titlebar turned off)<br>
[[images/spellup/brief.png]]
* The Numbers from left to write are:
 1.  Number of Good Spells/Skills
 2.  Number of Good Spells/Skills that will wear off in less than 60 seconds
 3.  Number of Bad Spells/Skills
 4.  Number of Spellups in requested list that have recoveries
 5.  Number of Total recoveries
 6.  Number of Pending spellups
 7.  Number of Requested Self Spellups
 8.  Number of Requested Self Spellups that can be activated
 9.  Number of Requested Other Spellups
 10. Number of Requested Other Spellups that can be activated

- Full Summary Mode (with titlebar turned off)<br>
[[images/spellup/summary.png]]

## Affected Tab
- Shows all spells/skills/recoveries that are currently active
- Each spell can be clicked on to get a menu
- For bad spells, you can right click on the spell for options
  - disrupt (if you have it)
  - if a spell to remove the affect is known, you can cast it from the menu<br>

 [[images/spellup/affected-menu.png]]<br>
 [[images/spellup/affected.png]]

## Self Tab

- Self tab for self requested spellups
- Column headers can be clicked to sort the output
  - P  = Pending - In the queue to be activated
  - B  = Blocked - Blocked by a recovery or another spell
  - D  = Disabled - this column can be clicked in the same row as an item to disable it
  - NP = Not Practiced
  - NL = Not Learned
  - C = Critical Spell - will show duration in the summary and brief mode<br>

[[images/spellup/self.png]]

## Other Tab
- Other tab for requested spellups on others
- Column headers can be clicked to sort the output
  - D  = Disabled - this column can be clicked in the same row as an item to disable it
  - NP = Not Practiced
  - NL = Not Learned<br>

[[images/spellup/other.png]]

## Spells Tab
- The spells tab were spells can be added to either self or other
- Right click menu for each item
- Column headers can be clicked to sort the output
  - R = Requested - this column can be clicked next to a spell to request it for self
  - S = Skill/Spell that is flagged as spellup on the mud side
  - C = this column can be clicked on to flag a skill/spell as a spellup through the client
  - CS = Clan Skill/Spell - set this skill to be a clan skill
  - RO = Requested Other - this column can be clicked on to request the spellup be cast on others with the other command
  - FO = Fast Other - this spell will be used if fast is used when casting on others<br>

[[images/spellup/spells.png]]
