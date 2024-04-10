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
> As explained in the [[Difference Between Closing/Reloading]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-Closing-&-Relaunching-the-Game-vs.-Exiting-to-Menu-and-Returning%3F), now that the game has been restarted more than once, the first 'Root Bug' Error Log is now gone, and may never be able to be re-produced again without very specific Steps involved to reproduce it.

## Example of a Bug Report with a skewed Description/Report on why the Bug Happened due to not noticing/forgetting about the Root Bug
> [!IMPORTANT]
>So in this fake scenario creating a user bug report, the Report may be more directed in a fashion of;
>```Screw driver is broken, I've tried everything to fix it, but nothing works, the screw driver wont let me take any screws off at all - The only error I saw in the Logs is a spam of: ERROR: Null reference exception - Scripts/Tool_Scripts/Phillips_Head_Screwdriver_Script.cs - Tools Item Transform was Null - No other errors were found within the logs so it HAS to be the Screw Driver that is broken```
>
> These types of reports often lead me to think: ```Well that's very odd, there should be no reason the Screw Driver just break like that for no reason - Nevertheless I'll test it on my end and see what happens``` - ```After testing vigorously, the Screw driver appears to work as expected, and no errors are produced on my end. After hours of testing and not being able to reproduce the error given the details in the Report``` - I then often comment on the report attempting to get to the Bottom of the Bug, Asking for the Log Files, Add to description/Reproduction Steps in order to get the same outcome and just pray the the Player can remember what the initial cause was and steps they took when initially discovering the FIRST Error, not just the End Result Bug.

> [!TIP]
> Here is an Image Reference if you are struggling to follow;
![End Bug vs Root Bug](https://github.com/FuryFight3r/ScrappingSimulator/assets/44615800/af129e04-d963-46f1-800e-4e35291cbc06)
---

> [!IMPORTANT]
> ### Band-Aid Patches Explained
> This is how we end up with 'Band-Aid' patches where the End Result can be patched up with a bit of cheap sticky tape as that is the only error been provided/noticed and reported by the User facing the Problem, but the Root Bug is still at large and is still causing issues for potentially every User, and the Above Band-Aid Patch is constantly needed to be re-ran in code (munching your precious computing power) in order to Fix the repeating Root Bug that hasn't yet been discovered/found - Which in this fake scenario could have been avoided if the User hadn't tried self remedy techniques of Restarting the Game and Destroying the only evidence of the Root Bug that may have existed.

> [!IMPORTANT]
> Now with that being said, in this scenario, if that End Bug was patched and is the one and only End Bug from the Root Bug, now that a Band-Aid has been applied, this Error may never get noticed again by Players, despite that 1x Screw attached to the PC still being Broken and still causing the Screw Driver to become Bugged, now every time a Player clicks that Broken Screw, it may still produce an error in regards to; 'Hey i'm still broken, plz fix me', but the Patch code is detecting that the Screw Driver has become Bugged after the fact of this Random Undiscovered Root Bug and repairs the Screw Driver... Not the Broken Screw, and Following users may never notice that an issue had actually ever even occurred as the Band-Aid Patch kept their game from breaking due to the End Bug popping into existence and the Patch catching/Fixing it.

>[!IMPORTANT]
> This is why Finding and Fixing the Root Bug is most important of all as Fixing this one Singular Root Bug can close the door to many End Result Bugs, the Band-Aid can then finally be pulled off of all affected End Result Bugs, As the passageway to get to the End Result bug(s) was severed and can no longer be accessed.

---

> [!NOTE]
> ### Rant about Self Help Techniques & How it can be a Nightmare to deal with the mess they can create
> - Bare in mind, sometimes Self Help Remedies may not always be the best solution in the Case of Scrapping Simulator, they can at times open a can of worms that just digs you into a deeper hole and creates further Complications with your Save File or the Game's Behaviour - So please only attempt these after first checking for a potential Root Bug and creating a Bug Report for it if needed.
> 
> If this leaves you thinking 'Well, if you don't want me to fix a bug myself, then what do I do when I encounter a Bug?' refer to [[What should I do if I encounter a Bug?]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/What-should-I-do-if-I-encounter-a-Bug%3F) is my best advice.
>
> Granted if any Bug is a [[Global Bug]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-%27Root-Bug%27-%28vs.%29-a-%27End-Result-Bug%27#different-bug-types-explained) that I can easily replicate it, given any brief description, or by simply just playing the game it will be fixed regardless, whenever I happen to stumble across on it or figure out how to go about fixing it once found. But please keep in mind that not always is a fixing Bug so straight forward that I can just say 'Yep, no worries I'll have that fixed and uploaded in a silent hotfix patch for you within the hour or two', sometimes, maybe, but always? It's not possible unfortunately. 
>
> ## Increasing Number of Unrepeatable Bugs appearing.
>
> More so recently a growing number of Bug Reports have been coming in with Bugs that just aren't as Straight Forward or as Easy to replicate on every Machine as on, say maybe, your Machine in your specific circumstances in the Game, you may very well have a completely different outcome than someone over the other side of the world for example, given potentially Different Languages, Varying Region Specifics, PC Differences, potentially Number Formatting Differences, and of course the different Unique Data on your Save File etc, and without Logs, or a Detailed description I have no way of knowing what [[Bug Type]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-%27Root-Bug%27-%28vs.%29-a-%27End-Result-Bug%27#different-bug-types-explained) this could potentially be and where I should even begin looking.
>
> Some of you may (or may not) notice I try my absolute best to go above and beyond to ensure every player can play the game to the best of their ability for over 3 years now, even accepting Players Save Files, individually Fixing each and every one and sending it back to them after either an Update breaks it or even Self Inflicted mistakes to ensure players can get back to scrapping without loss of progress ASAP.
>
> In saying this, I am just one very inexperienced person, trying to fill a wide variety of Roles, but at the time before beginning this venture I could never have fathomed the pressure and stress not only Developing/Coding the game in general which I felt I understood and recognised what was to come, but I wasn't even close, and doing this all for the very first time properly in a wide public setting, all eyes on me, No prior Training, No experience, and young and dumb thinking I could make it in the world, by chasing a dream. It has been and still is incredibly challenging, so please, if you feel your report may be a little lack lustre, or notice that you haven't, or maybe forgot to provide Logs/Repro Steps etc, Please help me out a little bit by doing so - In Short, Help me in Helping You.
>
> Don't get me wrong, I appreciate any and all attempts at helping Improve Scrapping Simulator with Bug Reports and Suggestions, etc and there are a great number of users that I could never fault and have usually always provided on point reports, however as of late I am noticing a growing amount of rather lack lustre reports that just do not seem to accurately describe what the player is _**actually**_ experiencing or how I can go about achieving the same result on my end. 
> 
> More often than not, these select few, but growing reports generally Boasting a very brief description, no media, no Player Logs and no Reproduction Steps, make it incredibly difficult and time consuming, to not only Find the Bug given limited Information, but also to try get back in contact with the OP to provide more information/logs etc, which often results in radio silence, wasting my time and precious development time, Which I know seems a bit far fetched but often to me these reports come across as a sugar coated, PC variant of: 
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

If you really do only prefer to type a 1 sentence message (and feel that one sentence is suffice enough information for me to investigate) and do not wish to waste your Time Providing Logs, Steps, Media etc. Then jump on our [[DefectGaming Discord Channel]](https://discord.gg/Rw5qxNqfBT) and post it in the [[#Scrapping Simulator General Chat]](https://discord.com/channels/790875603338919937/831021344346341416) - But as a Heads Up you may get asked/directed to the GitHub Bug Report, if More Information such as Logs and Reproduction steps are required in-order to Find and Patch the Bug.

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