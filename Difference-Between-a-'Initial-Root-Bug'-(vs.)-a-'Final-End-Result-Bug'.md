# What is the Difference Between a 'Initial/Root Bug' vs. a 'Final/End Result Bug'

> [!IMPORTANT]
> ### What is a Initial/Root Bug? 
> A Root Bug or Initial Bug is a Single event, or Sequence of Events that create a pathway to an End Result Bug (or many), but not to be Confused with an End/Final Result Bug, a Root Bug is Often the Most important Error Log/Bug to Catch before it vanishes. As patching this Root Bug permanently removes all Possible Pathways to End Result Bug(s).

> [!IMPORTANT]
> ### What is an End/Final Result Bug? 
> A End/Final Result Bug is typically referred this way due to such a Bug requires an Initial, Separate Bug in order to generate this Secondary Final Result Bug, and could not have possibly came to existence otherwise, Which typically happens with Users that attempt their own remedies to their Game/Save in order to fix the initial issue.

> [!NOTE]
> As a Dream World Scenario I am making up an Exaugurated example how Both Varying Root and End Result Bugs could play a Part in a Series of events leading to further breakages, random errors, complications and confusion.

> [!IMPORTANT]
> ### Example of a Root Bug:
> An example of a Root Bug could be that; ```while disassembling a PC, Tool equipped and clicking on a Screw Attached to a CD Drive, the Screw Driver Moves toward the Screw, but then Becomes frozen and doesn't react to any further input``` - This has now entered the territory/realm deemed as a 'Root Bug', This is the Initial bug that has likely produced it's own unique Error. If no fix attempts are made, and nothing further is done by the user after this first initial Bug, If they were to check the Error Logs [F5] they would likely see only ONE Error stating something like; ```ERROR: Null reference exception - Scripts/ItemScript.cs - Small_Screw was Null```

> [!NOTE]
> - Your first thought as a player may be, "no matter I'll just simply Exit Disassembly Mode and Re-Enter to Fix the Issue" - Which at first glance may seem like its all back to normal and working properly again after that little remedy.


> [!CAUTION]
> ### My Advice
> The best advice I can give is, the moment you notice something break or any unintended action happen; STOP; Take a moment and relax, no need spam buttons, or get frustrated trying to fix something that likely can't be fixed by the End User - Take a moment and chill - Scrapping Simulator is suppose to be a relaxing game after all and I understand Bugs are Frustrating, Take a deep breath and try understand what has just happened to you and HOW it happened to you, which can greatly help you in creating a Thorough and Detailed Bug Report.
>
> ***BEFORE*** trying ***ANY*** self help remedy tricks of Re-Loading, Restarting Game, Trying this, Trying that etc, take a moment to Look at the Debug Logs [F5] and check to make sure you haven't just stumbled across the Holy Grail known as a Root Bug - If you have, Great Job! You should create a Bug Report that will allow me to Fix the Root Bug and Subsequently all following End/Final Bugs that came with it.
>
> After filling out a Bug report for your Discovered Root Bug, feel free try your self help remedies without fear of Losing track of, or forgetting how you went about achieving this precious Root Bug and becoming lost and confused once a sea of random other Final Bug errors start coming in - Keep in mind this can lead to further Issues and Complications with your Save File and Game Operation if you Continue to prod at a Root Bug.
>
> If the Root Bug wasn't noticed initially then the wave of errors that generally follow a Root Bug can and has skewed players theory/thesis on why the Bug Happened in the first place - And as an end result often leads to inaccurate Bug Reports, or Bug Reports missing the Key Piece being the actual Root Bug - Which results in similar bug reports to my brief [Skewed Example](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-'Initial-Root-Bug'-(vs.)-a-'Final-End-Result-Bug'#example-of-a-bug-report-with-a-skewed-thesis-on-why-the-bug-happened-due-to-not-noticing-the-root-bug) Below.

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
> As explained in the [[Difference Between Closing/Reloading]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-Closing-&-Relaunching-the-Game-vs.-Exiting-to-Menu-and-Returning%3F) now that the game has been restarted more than once, the first 'Root Bug' Error Log is now gone, and may never be able to be re-produced again without very specific Steps involved to reproduce it.

### Example of a Bug Report with a skewed Thesis on why the Bug Happened due to not noticing the Root Bug
> [!IMPORTANT]
>So in this fake scenario creating a user bug report, the Report may be more directed in a fashion of;
>```Screw driver is broken, I've tried everything to fix it, but nothing works, the screw driver wont let me take any screws off at all - The only error I saw in the Logs is a spam of: ERROR: Null reference exception - Scripts/Tool_Scripts/Phillips_Head_Screwdriver_Script.cs - Tools Item Transform was Null - No other errors were found within the logs so it HAS to be the Screw Driver that is broken```
>
> These types of reports often lead me to think: ```Hmm that's very odd, there is no reason the Screw Driver should just break like that for no reason - Nevertheless I'll test it on my end and see if the Screw Driver Works``` After testing vigorously, the Screw driver appears to work as expected, and no errors are produced on my end. After hours of testing and not being able to reproduce the error given the details in the Report - I then often comment on the report attempting to get to the Bottom of the Bug, Asking for the Full Log Files, More Descriptive, Reproduction Steps in order to get the same outcome and Just hope and pray the the Player can actually remember what the initial cause was and steps they took when initially discovering the FIRST Error, not just the End Result Error.

> [!IMPORTANT]
> ### Band-Aid Patches Explained
> This is how we end up with 'Band-Aid' patches where the End Result can be patched up with a bit of cheap sticky tape as that is the only error been provided/noticed and reported by the User facing the Problem, but the Root Bug is still at large and is still causing issues for potentially every User, and the Above Band-Aid Patch is constantly needed to be re-ran in code (munching your precious computing power) in order to Fix the repeating Root Bug that hasn't yet been discovered/found - Which in this fake scenario could have been avoided if the User hadn't tried self remedy techniques of Restarting the Game and Destroying the only evidence of the Root Bug that may have existed.

> [!IMPORTANT]
> Now with that being said, in this fake scenario, if that End Bug was patched and is the one and only End Bug from the Root Bug, now that a Band-Aid has been applied, this Error may never get noticed again by Players, despite that 1x Screw attached to the PC still being Broken and still causing the Screw Driver to become Bugged, now every time a Player clicks that Broken Screw, it may still produce an error in regards to; 'Hey i'm still broken, plz fix me', but the Patch code is detecting that the Screw Driver has become Bugged after the fact of this Random Undiscovered Root Bug and repairs the Screw Driver... Not the Broken Screw, and Following users may never notice that an issue had actually ever even occurred as the Band-Aid Patch kept their game from breaking due to the End Bug popping into existence and the Patch catching/Fixing it.

>[!IMPORTANT]
> This is why Finding and Fixing the Root Bug is incredibly important as Fixing this one Singular Root Bug can close the door to many End Result Bugs, the Band-Aid can then finally be pulled off of all affected End Result Bugs, As the passageway to get to the End Result bug(s) was severed and can no longer be accessed.

> [!NOTE]
> - Bare in mind, sometimes Self Help Remedies aren't the best solution in the Case of Scrapping Simulator, they can at times open a can of worms that just digs you into a deeper hole and creates further Complications with your Save File or the Game's Behaviour - So attempt them at your own Risk.
> 
> If this leaves you think 'Well, if you don't want me to fix a bug myself, then what do I do when I encounter a Bug?' refer to [[My Advice]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-%27Initial-Root-Bug%27-%28vs.%29-a-%27Final-End-Result-Bug%27/_edit#my-advice) is my best advice, if you do not wish to waste the time creating a Bug Report, That's fine, but don't expect me to waste my time fixing your Save File if it becomes broken due to self fix attempts or Loss of the Root Bug. In that case it would be better for you to just start a new Save, or Wait until someone that else that finds the Root Bug to report the Issue for you.
>
> Granted if this is a Global Bug that I can easily replicate it, given any brief description, or by simply just playing the game it will be fixed regardless. But if it's a 'You Problem' that was self inflicted then demanding me to fix a 'You Problem' without providing sufficient Steps/Logs/Description in order to fix 'Your Problem' is not on my not on my List of things to accomplish for Scrapping Simulator. 
>
> Some of you may (or may not) notice I try my absolute best to go above and beyond to ensure every player can play the game to the best of their ability, even going as far to accepting Players Save Files, individually Fixing each and every one and sending it back to them after either an Update breaks it or even Self Inflicted mistakes to ensure players can get back to scrapping ASAP, even when Players were waiting for a bug fix/patch to be released, yet I'd accept and fix their Save Files to ensure they didn't have to wait around for the patch. It would be nice if some reciprocation was returned in regards to Bug Reports and a bit more effort put into them - In Short, Help me in Helping You.
>
> Don't get me wrong, I appreciate any attempt at helping me Improve Scrapping Simulator and there are some veteran users that I could never fault and have always provided on point reports, but as of late I am noticing a growing amount of lack lustre reports that just do not accurately describe what the player is ACTUALLY experiencing. More often than not Boasting a very brief description, no media, no Player Logs and no Reproduction Steps, which makes it incredibly difficult and time consuming, not only to Find a Bug given limited Information, but also to try get back in contact with the OP to provide more information which often results in radio silence, wasting my time and precious development time, I often see these reports as a sugar coated version of: 
>
>```Title: "Games Broke"```
>
>```Description: "Here's my problem, Fix it"```
>
>```Media: "No thanks, not wasting my time"```
>
>```Reproduction Steps: "You made the game.. you figure out how I got here."```
>
>```Player Logs: "Nope, couldn't be bothered"```
>
> Reports as such will simply have the 'Pending More Info' label attached to them and I will not look any further into them until more information can be provided to avoid me wasting any more time and further prolonging Scrapping Simulators Release.

