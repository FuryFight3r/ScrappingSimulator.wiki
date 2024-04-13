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
>
> ## Increasing Number of Unrepeatable Bugs appearing.
>
> More so recently a growing number of Bug Reports have been coming in with Bugs that just aren't as Straight Forward or as Easy to replicate on every Machine, without Logs, or a Detailed description I have no way of knowing what [[Bug Type]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-%27Root-Bug%27-%28vs.%29-a-%27End-Result-Bug%27#different-bug-types-explained) this could potentially be, or where I should even begin looking.
>
> Some of you may (or may not) notice I try my absolute best to go above and beyond to ensure every player can play the game to the best of their ability for over 3 years now, taking immediate action against any and all bug reports (if I can come up with a solution), even accepting Players Save Files, individually Fixing each and every one and sending it back to them after either an Update breaks it or even Self Inflicted mistakes to ensure players can get back to scrapping without loss of progress ASAP.
>
> In saying this, I am just one very inexperienced person, trying to fill a wide variety of Roles, and doing this all for the very first time properly in a wide public setting, No prior Expert Training, No experience, Young and dumb thinking I could make it in the world by chasing a dream. 
>It has been and still is incredibly challenging, so please, if you feel your report may be a little lack lustre, or notice that you haven't, or maybe forgot to provide Logs/Repro Steps etc, Please help me out a little bit by doing so, Help me in Helping You.
>
>I am further creating more Systems for making Bug Reports more Streamlined and easier for users by creating the [F8] In-Game Bug Reporting Feature, which Automatically Packs your **Save File** and **Player Logs** into a **Zip File** - Saving you previous time, in finding/packing them yourself when Creating Reports. you can then Simply just _Drag & Drop_ the _Auto Gen Zip File _ into your Bug Report with ease. 
> 
> More recently a growing number of reports and Bugs in General just aren't as Straight Forward or as Easily Reproducible, lately with a growing number of reports generally Boasting a brief description, no media, no Player Logs, no Reproduction Steps and no Save File make it incredibly difficult and time consuming, to not only Find a Bug given limited Information, but also to try get back in contact with the OP to provide more information/logs etc, which often results in radio silence, which can result in wasting my time and precious development time for Scrapping Sim, Which I know seems a bit far fetched but often to me these reports come across as a sugar coated, PC variant of: 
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

# Different 'Bug Types' Explained

Keep in mind, these Bug types are in a different League to that of Root and End Bugs, where these Bug category types, will each have their own Root and End Bug results/characteristics within the Categories, sometimes the same sometimes not, as explained below for each.

> [!IMPORTANT]
> ### Global Bug
> - A Global Bug is referred to as such, due to is nature of being exactly that, 'Global'. If a Global Bug is active on Scrapping Simulator, absolutely every single player that plays the game will all experience that same single global bug/series of global bugs, or at least having the opportunity to trigger it. Global bugs are incredibly easy to track down, because any ol' Joe/Joan could stumble across it by accident, or even on purpose by simply just pressing 'Play' for example, Finding them is Incredibly easy... Fixing them? Ehhh sometimes not so straight forward - IE Prop Surfing, Jittery Carrying, Trolley Flips, Jank Chem Refining, do I need to go on? :P
>
> ### User/Save Specific Bug
> - A Save File/User Specific Bug is a Bug that has somehow manifested on a Sole Users Save File, which may be the Result of an [End Bug] from eons ago that has somehow carried it's way to the present, An Update causing damage to the Unique Save File, Self inflicted (Fell through the map and quickly saved to see what would happen, Exploit hunting, Toying with Bug Commands, etc) - This type of bug 'may' never appear or manifest on anyone else's Save Files unless they follow, sometimes very specific steps to get there.
>
> ### Region/Language Specific Bug
> - These bugs are very new and vague to me at the moment, They are similar to a User/Save Bug, but instead of being, limited to one Sole User it's a group of players all experience the same/similar bug, but will ONLY happen to that group - From my limited understanding these Bugs Originate from the fact that Region Specific or Language Settings on Windows are Hi-Jacking and changing the Inputted Code Values for the Game (IE Game Version changes from v0.37.1 to v0,37,1 and Cash from $499.95 to $499,95), to suit the End Users Region/Language Preference, which when Scrapping Sim attempts to save, it goes 'Hey! I'll be taking those values back now thank you, oh? they've changed and are now unusable. now what do I do?', which from the limited reports received about these bugs, most of which being VERY severe cases; of Loading Issues, Saving Issues, Purchase/Selling Issues, basically pure Game Breaking stuff, unfortunately with such reports, it's been incredibly difficult to get Logs and Details or back in touch with Report Posters, seeing as most if not all of these types Bugs are just ***not*** readily reproduceable on my or many other users systems they are Incredibly Difficult to find and fix.. 
> Because a Fix in this sense is not actually something within the code that needs to be 'Fixed' in the sense that it's broken or contains a fault.. what likely needs to happen is an Additional system that can handle 'all' the workings of and making sure that when the game Requests these Hi-Jacked values back it ensures that those values are of the correct format for my English/C# System/Coding to understand and utilize - Which many previous attempts at solving this for good have failed unfortunately.
>
> ### Computer Specs
> - Well this one should have been expected, good ol' system specs, isn't it amazing how many hundreds of thousands, if not millions of different combinations there could potentially be for PC builds out there? Imagine trying to design a Game that 'Just Works' on each and every single varying instance out there? Now imagine; only having access to One maybe even 2 if your very fortunate Specific Unique PC Build(s)/Laptop, In one specific region, using one specific language and 1 Single entity, used to create one singular Game. now we're cooking, that's what I call a Challenge! Unfortunately even Dreams I don't think could imagine this far ahead. 
>
>But jokes aside, this can be a big determining factor and can Make or Break your experience with Scrapping Simulator, though very, VERY rare, actually from memory only 1 maybe 2 Spec related issues (besides FPS Issues) have ever crossed by me since Scrapping Sim has been live very early on. Which would likely contain more Visual Glitches, Shader Issues, Water Not Rendering, Rain and other Particle effects not being Visible and potentially full Game Crashes in general say more from RAM Issues to a CPU/GPU or PSU issue - However any Graphical Glitches that isn't just the Game being Globally Broken in the sense (Like an over sized Microwave, or Jumbo Fish for example) but more so Visual Taring, Flickers, Flashes etc would more likely be the fault of an Incompatible GPU Driver, or a Faulty GPU in general. 