# Systems
---

The Pegasus Project plays host to many different tools available for the every day MU* administrator.  Currently we are working on implementing the following systems, and more will be added as we go.  Keep a close watch on this page!


##### Doc Definitions

|Term|Definition|
|:--:|:--------:|
Ooc|Out of Character (this is all server/RL information) 
Ic|In character (pertaining to the people/places/things in the game environment.)
User|A person who connects to the game - account level in Evennia
Player|Character being enacted (puppeted) by the User
BuildeR|User with building/story creating permissions
Admin|User with administrative permissions for dealing with OOC & IC situations
Owner|The person that owns the game
Maintainer|The person who maintains the code base (Jamie Crosby <[taladan@gmail.com](mailto://taladan@gmail.com)>)
Contributor|A person who has contributed time, money, effort, support, pizza or other goodies

##### Priority

Currently the priority system works like this:
0 - Highest priority (and will likely take the most work)
1 - High priority
2 - Medium priority
3 - Low Priority
4 - Not a necessity, but would'nt it be nice to have?



Table of Contents
===

##### BASE OOC SYSTEMS: 0


|System|Priority|What it does|
|:-----|:------:|-----------:|
[Jobs](#jobs-1)|1|A task management system inspired by Anomaly Jobs
[BBS](#bbs-1)|1|Handles users to post public or semi-public info for other users to see and comment on
[Mail](#mail:-2)|2|Allow Users to @mail one another
[Weather](#weather:-3)|3|Weather systems for zones
[Calendar](#calendar:-3)|3|Handles day, night, month, and year operations
[Game Info](#game-info:-0)|0|Commands to get general info about the game or players
[Events](#events:-2)|2|Allow Users to schedule events, rp, or plots
[Orgs](#orgs:-3)|3|Staff or Player organizations
[Notepad](#notepad:-4)|4|Allow Users to keep lists, notes, or journals

#####  BASE CHARACTER SYSTEMS: 1

|System|Priority|What it does|
|:-----|:------:|-----------:|
[Chargen](#chargen:-0)|0|Allow User to generate a character
[Languages](#language-system:-3)|3|Allow Characters to speak in different languages/understand different languages
[Mapping](#mapping-system:-2)|2|Allow Characters to access map ingame (and website)
[+Sheet](#+sheet-system:-0)|0|Allow Characters to see/use +sheet
[Combat](#combat-system:-1)|1|Handles combat functionality for Characters

##### BASE AGMIN (GM) SYSTEMS: 1

|System|Priority|What it does|
|:-----|:------:|-----------:|
[NPC System](#npc-system:-2)|2|Allow Admin (GM's) To create & puppet NPC characters
[+Sheet](#admin-+sheet-system:-0)|0|Allow Admin (GM's) to manipulate sheets
[Combat](#admin-combat-system:-1)|1|Handles combat functionality for Admin
[GM Ambience](#gm-ambience:-3)|3|Handle GM info ambience in rooms/objects
  
---

---

# Project Details

---

BASE OOC SYSTEMS  0
===

These systems are for general utility purpose within the game,
 handling communications and passing information to the Users.

Jobs: 1
----------

##### Description

 This system is designed to handle the creation and organization of different IC/OOC tasks, requests, feature requests, admin issues/discussions (such as theme development, plot development, and other tasks that require a collaborative environment. This should be similar enough to the BBS that it should feel like a discussion that can be closed/archived.  The idea and inspiration for this system is Anomaly Jobs:

##### Relevant Links

[Code](https://tinyurl.com/ycs3b5za)
[Howto](https://tinyurl.com/yd46volk)


##### Commands

Please note these commands may be changing as we plan & develop.  These are the commands as they exist on Anomaly Jobs.  I've taken out the +job/credits command because they will be credited on the project page in their entirety.


|Syntax|Action|
|:-----|-----:|
<code>+job/all, mine, or new</code>|List all/yours/new jobs
<code>+job/sort bucket, priority, modified |Lists jobs by bucket/priority/modified
<code>+job/act #</code>|Display actions on a job
<code>+job/add # = comment</code>|Add comments to a job
<code>+job/all #</code>|Displays all comments in a job
<code>+job/approve # = comment</code>|Approve a player request
<code>+job/assign # = player or None</code>|Assign a job to player or unassign a job
<code>+job/catchup</code>|Clears new jobs
<code>+job/checkin #</code>|Checks in a job
<code>+job/checkout #</code>|Checks out a job
<code>+job/claim #</code>|Assign a job to yourself
<code>+job/clean</code>|Remove non-players from job data
<code>+job/clone #</code>|Clones a job
<code>+job/complete # = comment</code>|Complete a job
<code>+job/compress</code>|Compresses job list (Wiz)
<code>+job/create <bucket>/<title> = comment</code>|Create a job manually
<code>+job/delete #</code>|Delete a job (Wiz)
<code>+job/deny # = comment</code>|Deny a player request
<code>+job/due # = <date or none></code>|Set job due date
<code>+job/edit #/<entry#> = <old>/<new></code>|Edits a job
<code>+job/esc # = <green &#124 ;yellow &#124; red></code>|Escalate a job's priority
<code>+job/help #</code>|Display help for a job's bucket
<code>+job/last # = X</code>|List last X entries in #
<code>+job/list bucket</code>|List all jobs in <bucket>
<code>+job/lock #</code>|Locks a job and prevents changes
<code>+job/log #</code>|Logs a job
<code>+job/mail # = Message/Code|Mails opener with Message
<code>+job/merge source = destination</code>|Merge <source> into <destination>
<code>+job/name # = name</code>|Rename a job
<code>+job/overdue</code>|List overdue jobs
<code>+job/publish # = comment</code>|Publishes a job or comment
<code>+job/query players/title = query</code>|Sends a query to <players>
<code>+job/reports \[report type\]</code>|Get a report - optional report type 
<code>+job/search pattern</code>|Search jobs for <pattern>
<code>+job/select expression</code>|List jobs matching <expression>
<code>+job/set # = status</code>|Set progress status on a job
<code>+job/source # = player, list</code>|Changes opened-by to <player list>
<code>+job/summary #</code>|Views a job's header & SUMMARY
<code>+job/sumset #/set = value</code>|Changes a job SUMMARY setting
<code>+job/tag # = <player></code>|Tags a job for <player>
<code>+job/tag #</code>|Tags a job for you
<code>+job/trans # = bucket</code>|Transfer (or undelete) a job
<code>+job/unlock #</code>|Unlocks a job
<code>+job/untag # = player, list</code>|Untags a job for <player list>
<code>+job/untag #</code>|Untags a job
<code>+job/who <player></code>|Lists jobs assigned to player
<code>+jobs #</code>|Review job #

<sup>_[TOC](#table-of-contents)_<\sup>

###### Buckets

The following commands exist (and function!) for buckets:

|Syntax|Action|
|:-----|-----:|
+bucket/info bucket|Returns info about a particular bucket
+bucket/monitor bucket|Toggles monitoring of a bucket for jobs posted
+bucket/create bucket=description|Create a new bucket
+bucket/delete bucket|Delete a bucket<sup>1</sup>
+bucket/access bucket/action=player|Grant a player access to a bucket
+bucket/check player|Check which buckets and actions a player has access to
+bucket/set bucket/setting=value|Sets a setting on a bucket.

<sup>1</sup - Note that a bucket may not be deleted while it still has jobs on it. Deleting a bucket is irreversable.


<sup>_[TOC](#table-of-contents)_<\sup>


BBS: 1
----------

##### Description: 

The Bulletin Board System operates as a static forum that allows group discussion, questions, advertisements, etc. between all Users.

##### Relevant Links

[Inspiration](https://tinyurl.com/y92b4x6n) - Myrrdin's BBS 
[Flaskbb](https://tinyurl.com/y7hu2mjm) - Potential inspiration.  A Python based bbs for websites 



<sup>_[TOC](#table-of-contents)_<\sup>

Mail: 2
----------

##### Description 

The mail system coordinates the sending and recieving of in-game mail.  This is modeled after the standard email system (SMTP) in spirit.  In practicality it is based off the MUX mail system and other similar mailers like BrandyMail, etc. that are widely known by players of mu*'s.

##### Commands


|Command|What it does|
|:------|-----------:|
`+mail/abort`|Abandon (and delete) current message
`+mail/archive`|archive mail messages
`+mail/bcc`|Blind Carbon Copy
`+mail/cc`|Carbon Copy
`+mail/clear`|Clear messages for deletion
`+mail/delete`|Allow Characters to delete their own mail
`+mail/edit`|change text in message before sending
`+mail/expire`|Set expiration duration for folders
`+mail/folders`|Allow Characters to organize mail into folders/categories
`+mail/forward`|Forward message to another Character
`+mail/proof`|Proofread draft before sending
`+mail/purge`|Purge messages marked as Clear
`+mail/quote`|Quote text of message to reply
`+mail/replyall`|Reply to all recipients
`+mail/reply`|Reply to message sender
`+mail/retract`|Allow Characters to retract sent messages that haven't been read
`+mail/safe`|Set mail to be safe from expiration
`+mail/smtp`|smtp integration allows a user to email another user from within the game if the target allows out of game mail
`+mail/tag`|Tag messages belonging to same/similar category

##### Relevant Links

[Mail Example](https://github.com/evennia/evennia/blob/master/evennia/contrib/mail.py)



<sup>_[TOC](#table-of-contents)_<\sup>

Weather: 3
----------

##### Description:
 
Handle weather emits, storing a bank of appropriate emits configured by zone - think of this more as an Ambiance system not only a weather system (should handle interior rooms as well). 

##### Commands:

##### Relevant Links:


<sup>_[TOC](#table-of-contents)_<\sup>

Calendar: 3
----------

##### Description:

Handle the passage of time, day/night cycle, as well as the seasonal cycle.  Should display events from the +events system in calendar format as well. 
 
##### Commands:

##### Relevant Links:


<sup>_[TOC](#table-of-contents)_<\sup>

Game Info: 0
----------

##### Description:

This system handles allowing Users to query the game, staff and other Users for OOC Game information.
 
##### Commands:

|Syntax|Action|
|:-----|:-----|
+finger/+profile|Allowing players to share info (offline accessible) with others 
+who|Shows who is currently connected with idle times and loc if jumpok 
+where|Show the locations of characters grouped if they're together in the same location. 
+idle|Show who sorted by idle times 
+staff|Show all staffers along with connected staff, busy/free/offduty
+watch|Allow users to add Characters to a watchlist for when they (dis)connect

##### Relevant Links:



<sup>_[TOC](#table-of-contents)_<\sup>

Events: 2
----------
##### Description:

Allow users to schedule and run events - (rp, plots, festivals, other gatherings of Users).  Should tie in with the calendar for displaying upcoming events IC'ly.


Please note, the current syntax is as the events system exists in various permutations already on MU* servers - this may change as we develop.
 
##### Commands:

**`+event` Player Switches**

|Syntax|Action|
|:-----|-----:|
+event <#>|View details about a specific event already happened
+event/add|This command adds an event to the system. It will ask you to give details about your event, and then it will populate it in the list as well as announce it on a bboard
+event/leave ##|This command allows you to leave an event you've signed up for. If you were already confirmed, then it will notify the creator by @mail
+event/signup ##|Places you on a waitlist for the event The event creator will then confirm you if you are going to be attending. If the event is an all-come event then you probably do not have to wait for a confirmation
+event/view ##|View details about a specific event 
+events|Lists all public events in the system. The red ones have


**`+event` Organizer switches**

|Syntax|Action|
|:-----|-----:|
desc # = desc|This command lets you reset the description of your event 
loc # = loc|This command lets you reset the location of your event 
time # = time|This command lets you reset the time you will run your event 
levels # = lev|This command lets you change the level range posted for your event 
rename # = name|This command lets you rename your event 
delete #|This command deletes your event 
conf # = Name|This command lets you confirm someone from the waitlist 
unconf # = name|This command lets you send someone back to the waitlist

##### Relevant Links:



<sup>_[TOC](#table-of-contents)_<\sup>


Orgs: 3
----------

##### Description:

Player or Staff run organizations.  Each organization will get a Bulletin Board, a Jobs bucket, a mailing list with tie ins to event notifications, as well as inventory sharing capabilities with the organization vault.
 
##### Commands:

##### Relevant Links:



<sup>_[TOC](#table-of-contents)_<\sup>

Notepad: 4
----------

##### Description:

A notepad system for Users to be able to keep track of notes, lists, etc
 
##### Commands:

##### Relevant Links:


<sup>_[TOC](#table-of-contents)_<\sup>


## BASE CHARACTER SYSTEMS  2

### What do these systems do?

These systems handle the Character level information including all IC stating information, combat resolution character generation, setting, handling and display of sheet information as well as RP commands to enhance the roleplay experience.


<sup>_[TOC](#table-of-contents)_<\sup>

Chargen: 0
----------

##### Description:

Handle the creation and recording of each Character object within the game.  This system handles setting up the +sheet info as well as any other necessary character creation steps such as setting +finger/+profile information, etc.
 
##### Commands:

##### Relevant Links:


<sup>_[TOC](#table-of-contents)_<\sup>

Language System: 3
----------

##### Description:

Allow Characters to speak in different languages and translates languages into non-sensible series of appropriate syllables for non-speakers of the language.  Should be blind-toggleable so that people with screenreaders don't have to listen to the gobbledygook.

Blind capable: (Ex: Taladan says a lengthy sentence in Elvish, Taladan says something in Elvish, Taladan says a few words in Elvish)
 
##### Commands:

##### Relevant Links:

Lang system for evennia -  https://tinyurl.com/y6uwmnhl


<sup>_[TOC](#table-of-contents)_<\sup>


Mapping System: 2
----------

##### Description:

Allows Characters/Users to display any pertinent mapping info that is available to them.
 
##### Commands:

##### Relevant Links:


<sup>_[TOC](#table-of-contents)_<\sup>

+Sheet System: 0
----------

##### Description:

Displays Character information to the User so they may track Character progress within the game.
 
##### Commands:

##### Relevant Links:


<sup>_[TOC](#table-of-contents)_<\sup>

Combat System: 1
----------

##### Description:

Handles combat resolution (fighting/spellcasting/healing/etc) as well as information about opponents. 

##### Commands:

##### Relevant Links:


<sup>_[TOC](#table-of-contents)_<\sup>

## BASE AGMIN (GM) SYSTEMS 

### What do these systems do?

These systems handle administrative commands as they 1 pertain to managing RP scenes, character needs, plot running.


<sup>_[TOC](#table-of-contents)_<\sup>

NPC System: 2
----------

##### Description:
Allows Admin (GM's) to create & puppet NPC characters for the purposes of roleplay, scenes, plot, etc.  This system should handle and track all pertinent NPC information so as to allow any Admin to be able to use any NPC that is available should the need arise. Also should keep a roster of NPC's available for use.

###### +Roster
Maintain a roster of available NPCs with details of who created the NPC, the plots it was used in, and a brief writeup of the NPC for RP purposes.
 
##### Commands:

##### Relevant Links:



<sup>_[TOC](#table-of-contents)_<\sup>


Admin +Sheet System: 0
----------

##### Description:

Allows Admin (GM's) to manipulate sheets of npcs and Characters, viewing them, fixing them, and using them to resolve RP/Combat questions. 
 
##### Commands:

##### Relevant Links:


<sup>_[TOC](#table-of-contents)_<\sup>

Admin Combat System: 1
----------

##### Description:
  Allows Admin (GM's) to run combat within an RP scene in a manner that allows the Admin to puppet the NPC's and handle combat resolution in a sensible manner (no automated bots in scenes).
  
###### Queueing

A system of aggregating groups of npcs/monsters to use in a RP scene/plot.  Inspiration: https://improved-initiative.com
 
##### Commands:

##### Relevant Links:



<sup>_[TOC](#table-of-contents)_<\sup>

GM Ambience: 3
----------

##### Description:

  Each room should be able to have information set on it to notify access to any GM/Admin commands available in the room.  This system will be settable with a +runplot command or similar to change active status of the GM to 'Plotting', reveal the ambience notifiers in the room, temporarily remove non-admin channels and give access to any other tools.
 
##### Commands:

##### Relevant Links:


<sup>_[TOC](#table-of-contents)_<\sup>

________________________________________________________________________________
________________________________________________________________________________

GENERAL IDEA CRUFT:
________________________________________________________________________________
________________________________________________________________________________

##### Plot system     

The ability to 'snapshot' pc's so that they can resume an event that paused with the same +sheet info they've been using so that it merges together with any changes in their current sheet by the end of the adventure

                  
##### GM Stuff

I'd like to allow players to become GM's in their own right - as per the FATE ruleset.  Allowing them to run as they wish will free up the need to hire/recruit GM's.  This system should have a voting/reward for people who GM and are voted up by the other players.  This will urge more people to GM who are able to and eventually lend them to perhaps wanting to staff/contribute.

Perhaps a system of 'reward' pools for GMs who level their GM status so that they open up over time as the person GMs, allowing more powerful ingame rewards available to give the players, as well as aspects they can access in a scene.  
                  
Note: We will be developing first for the Pathfinder Ruleset, then I'd like to implement a FATE ruleset


##### Rumors network
NPC's spread public rumors, org npcs and players in orgs can spread rumors within an org.  Perception style check to 'overhear' rumor between NPC/PC or PC/PC.

##### Lore system
Maybe similar to rumors but for more esoteric world lore.  Could have different levels of lore that need to be unlocked before the higher levels can be accessed.  Tiered.

<sup>_[TOC](#table-of-contents)_<\sup>

