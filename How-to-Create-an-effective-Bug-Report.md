## First step - Searching for Existing Bug Reports

> [!TIP]
> Looking out for Identical Reports to the Bug you Intend on Reporting & Assisting Scrappers alike with their Reports by commenting on or Reacting To them if your experiencing the same Issue/Bug is a great way to grow together as a community and get users conversing about Suggestions/Bugs and potentially confirming that said Bug may not have been a Once off, or User Specific Issue.

Already searched for a duplicate bug but didn't find one matching your own? Feel free to proceed to the [[Posting Your Bug Report]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/How-to-Create-an-effective-Bug-Report#posting-your-bug-report) Section

> [!TIP]
> Already read over this Updated/Revised version of [[How to Create an Effective Bug Report]]() and just looking for a Refresher on something Specific? Checkout the Hierarchy over to the Right >>>> which breaks this entire documents contents into Linkable Sections for you to digest and review.

The first thing to look into before posting your own Bug Report is to check if someone else has already posted it, or similar enough that it doesn't warrant a secondary Issue.

You can check if the Bug has already been posted by [Clicking Here](https://github.com/FuryFight3r/ScrappingSimulator/issues?q=is%3Aissue+label%3ABUG) (using the [Middle Mouse Button] or [CTRL] + [LMB] to open in a new tab) and searching for similar Terms to your experienced Issue in the Search Bar, along with your search terms also consider disabling the 'isopen' and enabling the 'Bugs' filters to only show Bug Reports, including Closed Reports which Closed 'Pending More Info' Reports may be waiting for someone just like you to provide the missing puzzle piece in solving the unsolvable.

### Example Search Terms might include:

```
'Time Frozen'/'Slow Time'/'Fast Time'

'PC Vanished'/'Item Vanished'

'Floating Item'/'Im flying'/'Stuck in air'/'Item surfing'.

'Hardware Store wont Open'/'Shops wont open'/'Shops remain closed', etc
```

## When should I comment on someone else's Report rather than Creating my own?

If you find that someone else has already posted your bug or something similar, instead of creating an identical/duplicate issue or brushing it of as a 'Meh they've reported it no need for me to do anything' you could add your information/experience of the bug as a comment to the already existing Bug Report to further bump the issue's priority and help fix the issue by potentially including Never before seen bug details.

### Commenting something as simple as; 

```Can Confirm, having the same issue as @Such&Such and I too have Decimals Displayed with Comma's not Dot points```

Would suffice enough, even as effortless as as an Emoji, signifying you would have Created an similar Report by giving a 'Thumbs Up' on the OPs Report.

### Example of a detailed comment on another Users Report could be something akin to:

```
I too am having the same/similar to issue @Such&Such, my 'X' does then same thing when attempting to do 'Y'.
I noticed OP has selected the Comma Decimal selection, I also have my Decimal Number Symbol Displayed as a Comma
Could this mean this bug is only occurring to Euro Users (and others that use Comma Decimals)?

Seeing as OP hasn't provided any logs for this issue, here is mine which appears to have a few errors linked to this
issue; stating something about v0,36 could not be converted into a usable number or something along those lines.

[Player.log] + [Player-prev.log] + [Scrapping_Simulator_Data.es3]
```

> [!TIP]
> If you do happen to find a similar Bug Report to what you would have created, providing your Logs alongside the OPs Logs can help tremendously, which can lead to finding alternate paths to an [End Bug](https://github.com/FuryFight3r/ScrappingSimulator/wiki/How-to-Create-an-effective-Bug-Report#example-of-a-final-result-bug), or potentially resolving the Missing Piece of the [Root Cause](https://github.com/FuryFight3r/ScrappingSimulator/wiki/How-to-Create-an-effective-Bug-Report#example-of-a-root-bug) of the Bug, which could be the determining factor between a Bug that sits unfixed for Months and a Bug that can be fixed in a few Minutes.

## Should I report/flag another Users Issue Report if they are Lacking Information or Logs?  

> [!IMPORTANT]
> No, you shouldn't Report or Flag other Users issue if you feel they haven't provided tangible information, the 'Pending More Info' & 1 Week Closure Time should be suffice enough to minimise the growing amount of Reports that don't provide enough usable information for me to find and create a logical Fix
>
> A week of waiting for a response I feel gives ample time for the OP to provide missing info, as well as Other Users that may be experiencing this same bug to fill in some blanks should they choose. While more importantly keeping me progressing forward with the game Content and Global Bugs..

> [!CAUTION]
> Unless the conveyed Text/Images/Videos are Inappropriate or if they breach GitHub's TOS in any form then please report these types of issues immediately so I can remove the offending User(s) and Post(s) from the platform promptly, Depending on the Severity, please try reach out to me (FuryFight3r) on Other Platforms if the offending Post(s) are not removed promptly and pose risk to the Community and others alike.

## Some Helpful Tips that may Fix your Problem without the Need of a Bug Report

> [!TIP]
> If your bug report pertains to an Object disappearing or falling through the ground, have you considered checking the Lost & Found Box adjacent to your Personal Computer inside your House?
>
> Do keep in mind this Lost & Found Box is a Safety Net Feature incorporated to avoid players Losing Objects forever and never being able to retrieve them, though repeated behaviour of objects falling through the map and transported to the Lost & Found Box is certainly not intended or normal and if it was more than just a Random Once off and is repeatedly happening or if you've found a way to force it to happen, please create a report on this Bug, Including how the object began continually falling through the map, or how you were able to make the object continually fall through the map.

## Describing the Command Panel - Which can fix some Known/Common Bugs

> [!TIP]
> Additionally, for other select Bug occurrences, you can try accessing the Commands panel via [F1] or Tilde [~/`] by Default In-Game, which offers solutions for some known/common bugs, with a List of available commands for you to enter within the UI.
> 
> Some Commands may now be redundant as patches have rolled out over the years of this Commands Panels existence and likely won't do anything unless you are affected by the entered commands linked bug in most cases.
> 
> Nothing bad 'should' happen from entering any and all available commands, though keep in mind this system has functions/commands that physically modify and attempt to correct Stored Data in your Save File and some Commands Modify Current Active Real-Time Game Data and honestly anything is possible in the world of Game Dev/Programming so use at your own risk, or at least make a back-up of your Save File before toying around with Bug Fix Commands as most commands are permanent and irreversible and are executed the very next frame after you click 'Enter Command' without warning, so make sure you are aware of the Commands Actions you are executing, before executing it.

## Creating a Save File Backup

> To safely play around with commands and minimising Risk in damaging your save file and progress, Copy and Paste your Current Save File to create a Duplicate Copy (Essentially Creating a Backup that cannot be Used or Modified by the Game), Scrapping Simulator will only EVER Read, Edit and Replace the File named 'Scrapping_Simulator_Data.es3' if this file is named anything else it will not be detected or modified by the game what so ever, you can have as many back ups as you like, again the only File that will be Used, Read and Modified is 'Scrapping_Simulator_Data.es3' all other files/backups will remain in their exact state they were in when being created.

> [!TIP]
> If you believe you've discovered the reproduction steps to a Bug linked on the Commands Panel or to any bug for that matter, please share this and Create a Bug Report to hopefully solve the Root Cause of potentially a Long Lost Mystical Phantom Bug, rather than relying on a Command/Reload Band-Aid to temporarily & repeatedly fix the issue.

> [!IMPORTANT]
> Persistent issues requiring frequent command usage for a resolution is not typical. Commands are intended as a one-time use to correct/fix broken data, code death loops, player stuck instances and certain fixes for players returning from very early Game Saves etc, rather than to serve as a recurring means of repair. If you encounter such issues, consider creating a bug report in relation to this issue.

## Posting your Bug Report

### Closure of Report if Lacking Information

> [!WARNING]
> Reports donned with the tag ***'Pending More Info'*** will be ***closed*** after 1 week of last comment if the missing Steps/Info/Logs are not Provided or no response is received within the week, keep in mind 'Closed' is not the same as 'Deleted', being closed the OP and other users Signed into GitHub can add Comments, however only the OP can Edit & Re-Open issues and Admins of course.
> 
> This Closure of lacking Reports is to help reduce clutter and the 'Fix my issue... K THX BYEEE' attitude on the Open Issue Board and keep a priority bias toward ***Well Described/Thorough Manual Reports*** and ***Thorough In-Game [F8] Bug Reports***. In short, Help me in helping you, which helps keep development moving forward rather than being stuck on a mysterious phantom bug for an unknown amount of time.

> [!CAUTION]
> Reports donned with the 'Pending More Info' Tag will not be looked into any further than a simple reproduction attempt on my end based of the limited information, if the issue doesn't arise on my system there is nothing further I can do without wasting precious time guessing, chasing Phantom Bugs, until either yourself or another user is able to provide some tangible evidence of the occurrence that can be used to Find, Patch and Fix the Issue at hand.
>
> The cause of receiving this Tag and potentially having your Report closed without a resolution is due to the Tags Obvious name. The report is Lacking Crucial Information, whether that be Log Files, Reproduction Steps and/or lack of Attempt at the description. I will generally be pretty clear and straight forward about what is missing in a report with my Responding Comment to the report.
> 
> Without this crucial information, Fixing bugs based off of lacking Report details often becomes akin to chasing shadows

> [!WARNING]
> If affected by Report Closure, don't fret, simply Editing your Issue and including the missing information and then Re-Opening the Issue at your convenience, to bump it's priority again will put it back on track for being fixed asap, otherwise consider trying again with the ***In-Game Report [F8] Feature*** to help reduce the ability of lacking information as this system does half the work for you and also helps limit the need for back and forth communication if you prefer to just report the bug and get back to life
> 
> If for some reason you prefer not to provide Detailed Information or at a bare minimum the Logs; That's cool, but you may as well just hold off on creating a bug report and wait until another player has the time to Create a Bug Report Similar to yours, feel free to add confirmation comments to other Users Bugs reports if you too are experiencing them, if you prefer not to take the time in creating your own.

### Providing Detailed Information within your Report

> [!TIP]
> It is always advised to provide as much information as possible when creating a Bug Report, much like I've done here with this Guide on How to Create an Effective Report, but of course there's no need for these types extremes. Granted it may take you a few minutes longer making a Detailed report, but keep in mind it could shave weeks or even months in some severe cases, off the time it takes to fix the problem and reduces the need for back and forth communication in order to get the full story of the bug and to get to the bottom of the cause.
>
> When addressing bug reports and fixing Bugs, providing me with a Detailed Report allows me to digest your Information and find a solution to come up with a logical fix and patch The Bug, then not only to find and patch the root Bug that causes said issue, but also find the broken data in players save files and create a secondary patch that resolves players data affected by this issue which avoids them potentially needing to Delete their Progress and Start over again.

> [!TIP]
> Player Logs are incredibly valuable to a Bug Report and provide a Basic run down of what has happened throughout your current Game Launch Play Through

> [!TIP]
> Player Logs (Player.log) are basically a history of what has happened since you launched the Game last, which Player-prev.log contains the previous launch's history.
>
> Now with that being said, if you've restarted the game a Hundred times trying to fix a problem, the initial bug or what has been deemed the 'Root Bug' or 'Root cause' of the bug has now been lost and blown away in the wind due to the Player.log and Player-prev.log Files being wiped and replaced after each launch of the Game.

> [!TIP]
> Doing this and providing Logs with a Bug Report will leave myself, and likely yourself confused as to what the initial cause of the bug was, as all we have to go off now is ***only*** the end bug or in other words the end result of a series of events that led to this end bug.
>
> Even if this 'End Result' or 'Secondary Patch/Bug' is Fixed and Patched it still leaves the Pathway (Root Cause/Bug) to the bug vulnerable and now may leave certain players including yourself in a death loop of; Fall into Bug, Fix Bug, Fall into Bug, Fix Bug, Fall into Bug etc in an Endless cycle, munching into your Systems precious resources, or the need of a Command to repeatedly resolve the issue.

>[!TIP]
>So please be mindful about restarting your game excessively trying to fix a problem, if Restarting didn't fix it the first time, the Second, third, fourth, fifth and so on is not going to make a difference. Doing this is only going to destroy crucial evidence that could have been used to fix the Bug unless you have a great memory and are more than willing explaining in ***Great Detail*** the Specific events that Lead up to the event of the Reported Bug.

## What is the Difference Between Closing & Relaunching the Game vs. Exiting to Main Menu and Reloading my Save?

> [!IMPORTANT]
> Another helpful tip/fun fact in regards to Player Logs and 'Re-Loading' your Game is that returning to the Main Menu and then Re-Loading your Save is the exact same Result as fully exiting and Relaunching the entire Game (Unless of course the Bug in question has originated from the Main Menu itself, which Is highly unlikely)
>
> The amazing upside and benefit to only returning to the Main Menu instead of Fully Exiting and Relaunching the Game is that it will maintain integrity of the Player Log Files in Full, including each re-load attempt and subsequent Error Logs that may have followed with the re-load attempts, which avoids loss of the initial Bug Error Log when attempting multiple Re-Loads, As remaining on an active singular launch continues to dump Error Logs into to the already Existing Log File, rather than Disposing of the file and starting a fresh one after each launch.
>
>Keep in mind that Exiting and NOT relaunching the game will keep Both Log Files intact as they were prior to exiting. Until your next Game Launch which will then Dispose of the Previous History of Logs (Player-prev.log) and replace that previous file with what use to be the Current (Player.log) one, and the New Current (Player.log) one will be a fresh clean slate ready for new Logs of your Current Launch.

> [!TIP]
> Only fully exit and Relaunch as an absolute last resort and only do it once if you intend on creating an effective Bug Report. Be doubly sure to include your [Player-prev.log] along with your [Player.log] in this scenario if creating a Report, as the [Player-prev.log] will Contain the Initial Bug and its path way/reasoning for why the Bug Happened and what Initially Broke to cause the bug/error, and the Current [Player.log] likely will NOT contain this Same Error Log as it had previously upon the first appearance of the bug, this error will be more akin to an 'end result' Bug which I may be able to describe better in my example below.

## What is the Difference Between a 'Initial/Root/Pathway Bug' vs. an 'End/Final Result Bug'

> [!IMPORTANT]
> ### What is a Root/Pathway Bug? 
> A Root or Pathway Bug is an Initial Bug or a Sequence of Events that allow/create a pathway to an End Result Bug, but not to be Confused with an End/Final Result Bug, a Root/Pathway Bug is Often the Most important Error Log/Bug to Catch before it vanishes. As patching this Root Bug permanently removes all Possible Pathways to End Result Bug(s).

> [!IMPORTANT]
> ### What is an End/Final Result Bug? 
> A End/Final Result Bug is typically referred this way due to such a Bug requires an Initial, Separate Bug in order to generate this Secondary Final Result Bug, and could not have possibly came to existence otherwise, Which typically happens with Users that attempt their own remedies to their Game/Save in order to fix the initial issue.

> [!NOTE]
> As a complete Dream Word Scenario I am making up an Exaugurated example how Both Varying Root and End Result Bugs could play a Part in a Series of events leading to further breakages and complications and mass confusion.

> [!IMPORTANT]
> ### Example of a Root Bug:
> An example of a Root Bug could be that; ```while disassembling a PC, Tool equipped and clicking on a Screw Attached to a CD Drive, the Screw Driver Moves toward the Screw, but then Becomes frozen and doesn't react to any further input``` - This has now entered the territory/realm deemed as a 'Root Bug', or Pathway Bug as it is the Initial bug which has likely produced it's own unique Error. If no fix attempts are made, and nothing further is done by the user after this first initial Bug, If they were to check the Error Logs [F5] they would likely see only ONE Error stating something like; ```ERROR: Null reference exception - Scripts/ItemScript.cs - Small_Screw was Null```

> [!NOTE]
> - Your first thought as a player may be, "no matter I'll just simply Exit Disassembly Mode and Re-Enter to Fix the Issue" - Which at first glance may seem like its all back to normal and working properly again after that little remedy.

> [!CAUTION]
> The best advice I can give is, the Moment you Notice something break or any unintended action happen; STOP; Take a moment and relax, no need to start spamming buttons, or getting frustrated trying to fix something that likely can't be fixed by the End User - Take a moment and chill - Scrapping Simulator is suppose to be a relaxing game after all, Take a deep breath and try understand what has just happened to you and HOW it happened to you, which can greatly help you in creating a Thorough and Detailed Bug Report.
>
> ***BEFORE*** trying ***ANY*** self help remedy tricks of Re-Loading, Restarting Game, Trying this, Trying that etc, take a moment to Look at the Debug Logs [F5] and check to make sure you haven't just stumbled across the Holy Grail known as a Root Bug - If you have, Great Job! You should create a Bug Report that will allow me to Fix the Root Bug and Subsequently all following End/Final Bugs that came with it.
>
> After filing a Root Bug report, you can freely try your self help remedies without fear of Losing this precious Root Bug Error Log and becoming confused once a sea of random other unrelated Final Bug errors start coming in Due to the Initial Root Bug 
>
> If the Root Bug wasn't noticed initially then the wave of errors that generally follow a Root Bug can and will skew your theory/thesis on why the Bug Happened in the first place - And as an end result often leads to inaccurate Bug Reports, or Bug Reports missing the Key Piece being the actual Root Bug - Which results in similar bug reports to my brief [Skewed Example](https://github.com/FuryFight3r/ScrappingSimulator/wiki/How-to-Create-an-effective-Bug-Report#example-of-a-bug-report-with-a-skewed-thesis-on-why-the-bug-happened-due-to-not-noticing-the-root-bug).

> [!NOTE]
> This is where we begin to enter the realm of End/Final Result Bugs/Errors, where now that the Root Bug error has already been, gone and done it's damage, never to be seen again, we will now begin to encounter Final/End Result Bugs/Errors.

> [!IMPORTANT]
> ### Example of a Final Result Bug: 
> In this fake scenario after encountering the Root Bug, you return to Scrapping, Pickup the Screw driver and attempt to remove another Screw to find that now Nothing at all works, nothing can be interacted with and you cannot click or remove any Screws whatsoever, you also notice a Huge Sea of Spammed errors being produced by the Screw Driver stating that something is wrong with the Screw Driver. 

> [!NOTE]
> The spam of errors produced by the Screw Driver caused by the Faulty Screw earlier might be something along the lines of; ```ERROR: Null reference exception - Scripts/Tool_Scripts/Phillips_Head_Screwdriver_Script.cs - Tools Item Transform was Null```
>
> At this stage you may be thinking; ```Well a game restart should fix the issue, that usually fixes everything``` - You load back in to find nope, the Screw Driver is still broken. ```One more restart shouldn't hurt```, after a second restart doesn't fix the issue, you may think; ```well, its broken, I'll create a bug report```

> [!IMPORTANT]
>As explained above in the [[Difference Between Closing/Reloading]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/How-to-Create-an-effective-Bug-Report#what-is-the-difference-between-closing--relaunching-the-game-vs-exiting-to-main-menu-and-reloading-my-save) now that the game has been restarted more than once, the first 'Root Bug' Error Log is now gone, and may never be able to be re-produced again without very specific Steps involved to reproduce it.

### Example of a Bug Report with a skewed Thesis on why the Bug Happened due to not noticing the Root Bug
> [!IMPORTANT]
>So in this fake scenario creating a user bug report, the Report may be more directed in a fashion of;
>```Screw driver is broken, I've tried everything to fix it, but nothing works, the screw driver wont let me take any screws off at all - The only error I saw in the Logs is a spam of: ERROR: Null reference exception - Scripts/Tool_Scripts/Phillips_Head_Screwdriver_Script.cs - Tools Item Transform was Null - No other errors were found within the logs so it HAS to be the Screw Driver that is broken```
>
> These types of reports often lead me to think: ```Hmm that's very odd, there is no reason the Screw Driver should just break like that for no reason - Nevertheless I'll test it on my end and see if the Screw Driver Works``` After testing vigorously, the Screw driver appears to work as expected, and no errors are produced on my end. After hours of testing and not being able to reproduce the error given the details in the Report - I then often comment on the report attempting to get to the Bottom of the Bug, Asking for the Full Log Files, More Descriptive, Reproduction Steps in order to get the same outcome and Just hope and pray the the Player can actually remember what the initial cause was and steps they took when initially discovering the FIRST Error, not just the End Result Error.

> [!IMPORTANT]
> This is how we end up with 'Band-Aid' patches where the End Result can be patched up with a bit of cheap sticky tape as that is the only error been provided/noticed and reported by the User facing the Problem, but the Root Bug is still at large and is still causing issues for potentially every User, and the Above Band-Aid Patch is constantly needed to be re-ran in code (munching your precious computing power) in order to Fix the repeating Root Bug that hasn't yet been discovered/found - Which in this fake scenario could have been avoided if the User hadn't tried self remedy techniques of Restarting the Game and Destroying the only evidence of the Root Bug that may have existed.
>
> Now with that being said, in this fake scenario, if that End Bug was patched and is the one and only Pathway/End Bug from from the Root Bug, now that a Band-Aid has been applied, this Error may never get noticed again, despite that 1x Screw attached to the PC still being Broken and causing the Screw Driver to become Bugged, now every time a Player clicks that Broken Screw, it may still produce an error in regards to; 'Hey i'm still broken, plz fix me', but the Patch code is detecting that the Screw Driver has become Bugged after the fact of this Random Undiscovered Root Bug and repairs the Screw Driver... Not the Broken Screw, and Following users may never notice that an issue had actually occurred as the Band-Aid Patch kept their game from breaking due to the End Bug popping into existence and the Patch catching/Fixing it.

## Some helpful examples of Bug Reports

> [!NOTE]
> Here are some helpful examples of some Exaugurated Bug Reports, which may give you some ideas on how you might want to present your own Bug Report:
>
> [[Manual Bug Report Example_0]]()
>
> [[Manual Bug Report Example_1]]()
>
> [[In-Game Bug Report Example_0]]()
>
> [[In-Game Bug Report Example_1]]()

## Ready to Report a Bug?

You can create a Bug Report by [Clicking Here](https://github.com/FuryFight3r/ScrappingSimulator/issues/new/choose) and choosing the 'Bug Report Template' and filling in as much information as you can think of that will help fix the error.