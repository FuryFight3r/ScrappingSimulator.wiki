# What is the Difference Between a 'Initial/Root Bug' vs. a 'Final/End Result Bug'

> [!IMPORTANT]
> ### What is a Initial/Root Bug? 
> A Root Bug or Initial Bug is a Single event, or Sequence of Events that create a pathway to an End Result Bug (or many), but not to be Confused with an End/Final Result Bug, a Root Bug is Often the Most important Error Log/Bug to Catch before it vanishes. As patching this Root Bug permanently removes all Possible Pathways to End Result Bug(s).

> [!IMPORTANT]
> ### What is an End/Final Result Bug? 
> A End/Final Result Bug is typically referred this way due to such a Bug requires an Initial, Separate Bug in order to generate this Secondary Final Result Bug, and could not have possibly came to existence otherwise, Which more typically than not happens when Users attempt their own remedies to their Game/Save in order to fix a Root Bug.

#  Example Scenario about Root and End Bugs

> [!NOTE]
> As a Dream World Scenario I am making up an Exaugurated example how Both Varying Root and End Result Bugs could play a Part in a Series of events leading to further breakages, random errors, complications and confusion.

> [!IMPORTANT]
> ### Example of a Root Bug:
> An example of a Root Bug could be that; ```while disassembling a PC, Tool equipped and clicking on a Screw Attached to a CD Drive, the Screw Driver Moves toward the Screw, but then Becomes frozen and doesn't react to any further input```
> 
> This has now entered the territory/realm deemed as a 'Root Bug', which has more than likely produced it's own unique Error. If nothing further is done by the user after this first initial Bug, If they were to check the Error Logs [F5] they would likely see an Error stating something like; ```ERROR: Null reference exception - Scripts/ItemScript.cs - Small_Screw Tool Position was Null```

> [!NOTE]
> - Your first thought as a player may be, "No matter I'll just simply Exit Disassembly Mode and Re-Enter to Fix the Issue" - Which at first glance may seem like everything is all back to normal and working properly again.

> [!IMPORTANT]
> This is where we begin to enter the realm of End/Final Result Bugs/Errors, where now that the Root Bug error has already been, gone and done it's damage, never to be seen again, we will now begin to encounter Final/End Result Bugs/Errors.

> [!IMPORTANT]
> ### Example of a Final Result Bug: 
> In this fake scenario after encountering the Root Bug, you return to Scrapping, Pickup the Screw driver and attempt to remove another Screw to find that now Nothing at all works, nothing can be interacted with and you cannot click or remove any Screws whatsoever, you also notice a Huge Sea of Spammed errors being produced by the Screw Driver stating that something is wrong with the Screw Driver. 

> [!NOTE]
> The spam of errors produced by the Screw Driver caused by the Faulty Screw earlier might be something along the lines of; ```ERROR: Null reference exception - Scripts/Tool_Scripts/Phillips_Head_Screwdriver_Script.cs - Tools Item Transform was Null```
>
> At this stage you may be thinking; ```Well a game restart should fix the issue, that usually fixes everything``` - You load back in to find nope, the Screw Driver is still broken. ```One more restart shouldn't hurt```, after a second restart doesn't fix the issue, you may think; ```well, its broken, I'll create a bug report```

> [!IMPORTANT]
> As explained in the [[Difference Between Closing/Reloading]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-Closing-&-Relaunching-the-Game-vs.-Exiting-to-Menu-and-Returning%3F), now that the game has been restarted more than once, the first 'Root Bug' Error Log is now gone, and may never be able to be re-produced again without sometimes very specific Steps involved (in the case of this example, knowing exactly what Screw is throwing the Root Error) to reproduce it.

## Example of a Bug Report with a Description/Report more based on an End Bug rather than the more Important Root Bug
> [!IMPORTANT]
>So in this fake scenario creating a user bug report, the Report may be more directed in a fashion of;
>```Screw driver is broken, I've tried everything to fix it, but nothing works, the screw driver wont let me take any screws off at all - The only error I saw in the Logs is a spam of: ERROR: Null reference exception - Scripts/Tool_Scripts/Phillips_Head_Screwdriver_Script.cs - Tools Item Transform was Null - No other errors were found within the logs so it HAS to be the Screw Driver that is broken```
>
> Which in turn leads me attempting to find an End Bug without first knowing what the Root Bug is that caused it.

> [!TIP]
> Here is an Image Reference, to help better explain the potential cascading effects of an Initial Root bug;
![End Bug vs Root Bug](https://github.com/FuryFight3r/ScrappingSimulator/assets/44615800/af129e04-d963-46f1-800e-4e35291cbc06)
---

> [!IMPORTANT]
> ### Band-Aid Patches Explained
> This is how we can end up with 'Band-Aid' patches where the End Result can be patched up with a bit of cheap sticky tape, but the Root Bug is still at large and is still causing issues for potentially every User. In short a Band-Aid Patch is a Fix that is repeatedly fixing an End Bug, without first addressing the Root Bug that is causing the End Bug(s).
> This is why Finding and Fixing the Root Bug is most important of all as Fixing this one Singular Root Bug can close the door to many End Result Bugs.
---

> [!NOTE]
> ### Sometimes Restarting or Reloading isn't the best solution
> - Bare in mind, sometimes Self Help Remedies, such as Restarting, Reloading, etc, may not always be the best solution in the Case of Scrapping Simulator, they can at times open a can of worms that just dig you into a deeper hole and creates further Complications with your Save File or the Game's Behaviour - I urge that you first check for a potential Root Bug and creating a Bug Report for it if found (or even getting media to help avoid forgetting about the initial Root Bug problem) if you intend on creating a Bug Report in the first place that is, then do all the Self Help Remedies you like on your end to fix the Bug, however again, keep in mind this can cause further problems and may produce other less important errors that may skew a Bug Report, which can prolong fixing the Initial Root Bug.
> 
> If this leaves you thinking 'Well, if you don't want me to fix a bug myself, then what do I do when I encounter a Bug?' refer to [[What should I do if I encounter a Bug?]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/What-should-I-do-if-I-encounter-a-Bug%3F) is my best advice.
>
> If any Bug is a [[Global Bug]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-%27Root-Bug%27-%28vs.%29-a-%27End-Result-Bug%27#different-bug-types-explained) that I can easily replicate it, given any brief description, or by simply just playing the game it will be fixed regardless of a Bug Report, whenever I happen to stumble across on it or figure out how to go about fixing it.

> [!IMPORTANT]
>But please keep in mind that not always is a fixing Bug so straight forward that I can just say 'Yep, no worries I'll have that fixed and uploaded in a silent hotfix patch for you within the hour or two'. Sometimes? Maybe, but always? It's not possible unfortunately, especially with certain Bugs not being easily Reproducible or even not being Reproduceable at all ([[User/Save Specific Bugs]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-%27Root-Bug%27-%28vs.%29-a-%27End-Result-Bug%27#different-bug-types-explained) & [[Region/Language Specific Bugs]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-%27Root-Bug%27-%28vs.%29-a-%27End-Result-Bug%27#different-bug-types-explained)) for that matter, on my side. 

> [!IMPORTANT]
> ## Increasing Number of Unrepeatable Bugs appearing.
>
> Some of you may (or may not) notice I try my absolute best to go above and beyond to ensure every player can play the game to the best of their ability for over 3 years now, taking immediate action against any and all bug reports (if I can come up with a solution), even accepting Players Save Files, individually Fixing each and every one and sending it back to them after either an Update breaks it or even Self Inflicted mistakes to ensure players can get back to scrapping without loss of progress ASAP.
>
> In saying this, I am just one very inexperienced person, trying to fill a wide variety of Roles, and doing this all for the very first time properly in a wide public setting, No prior Expert Training, No experience, Young and dumb thinking I could make it in the world by chasing a dream. 
>It has been and still is incredibly challenging, so please, if you feel your report may be a little lack lustre, or notice that you haven't, or maybe forgot to provide Logs/Repro Steps etc, Please help me out a little bit by doing so, in Short, Help me in Helping You.
>
>I am creating and improving upon Systems for making Bug Reports more Streamlined and easier for users by creating the [F8] In-Game Bug Reporting Feature, which Automatically Packs your **Save File** and **Player Logs** into a **Zip File** - Saving you previous time when Creating Reports. you can then Simply just _Drag & Drop_ the _Auto Gen Zip File_ into your Bug Report with ease. 
> 
> More recently a growing number of reports and Bugs in General just aren't as Straight Forward or as Easily Reproducible, lately with a growing number of reports Boasting a brief description, no media, no Player Logs, no Reproduction Steps and no Save File make it incredibly difficult and time consuming, to not only Find a Bug given limited Information, but also to try get back in contact with the OP to provide more information/logs etc, which often results in radio silence, which can result in wasting my time and precious development time for Scrapping Sim, Which I know seems a bit far fetched but often to me these reports come across as a sugar coated, PC variant of: 
>
>```Title: "Games Broke"```
>
>```Description: "Here's my problem, Fix it"```
>
>```Media: "No thanks, not gonna waste my time"```
>
>```Reproduction Steps: "You made the game.. you figure out how I got in this mess."```
>
>```Player Logs: "Nope, couldn't be bothered"```
>
> Reports as such will simply have the 'Pending More Info' label attached to them and I will not look any further into them besides a reproduction attempt if even possible given the details, until more information can be provided to avoid me wasting any more time and further prolonging Scrapping Simulators Release

---

If you really do only prefer to type a **1 sentence message** (and feel that one sentence is suffice enough information for me to investigate) for bringing awareness to a Bug and do not wish to waste your Time Providing Logs, Steps, Media etc. Then jump on our [[DefectGaming Discord Channel]](https://discord.gg/Rw5qxNqfBT) and post it in the [[#Scrapping Simulator General Chat]](https://discord.com/channels/790875603338919937/831021344346341416) - But as a Heads Up you may get asked/directed to the GitHub Bug Report, if More Information such as Logs and Reproduction steps are required in-order to Find and Patch the Bug.

---