## First step

> [!TIP]
> Looking out for Identical Reports to the Bug you Intend on Reporting & Assisting/Enhancing Scrappers alike with their Reports if your experiencing the same Issue/Bug

Already searched for a duplicate bug but didn't find one matching your own? Feel free to proceed to the [[Posting Your Bug Report]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/How-to-Create-an-effective-Bug-Report#posting-your-bug-report) Section

The first thing to look into before posting your own Bug Report is to check if someone else has already posted it, or similar enough that it doesn't warrant a secondary Issue.

You can check if the Bug has already been posted by [Clicking Here](https://github.com/FuryFight3r/ScrappingSimulator/issues?q=is%3Aissue+is%3Aopen+label%3ABUG) and searching for similar Terms to your Issue.

### Example Search Terms might include:
```
'Time Frozen'/'Slow Time'/'Fast Time'

'PC Vanished'/'Item Vanished'

'Floating Item', etc.
```

If you find that someone else has already posted your bug or something similar, instead of creating an identical/duplicate issue or brushing it of as a 'Meh they've reported it no need for me to do anything' you could add your information as a comment to the already existing Bug Report to further bump the issue's priority and help fix the issue by potentially including further info.

### Even something as simple as; 
```Can Confirm, having the same issue as @Such&Such and I too have Decimals Displayed with Comma's not Dot points```

Would suffice enough to confirm it's happening to more than one person and there may be some System/Region Link as to why the Bug is occurring, also explaining why it may not be happening on other systems that the game is typically tested on.

If you do notice the OPs report is missing Logs or even just providing your Logs alongside the Ops or.. (wishful thinking I know) if you have the time to not only look into your own Errors within the Logs but also the OPs Logs and find any discrepancies between the errors received, it would greatly help if you could provide your logs also, to hopefully find alternate paths to the end bug, or potentially resolving the Missing Piece of the 'Root Cause' of the Bug.

### Example:
```
I too am having the same/similar to issue @Such&Such, my 'X' does then same thing when attempting to do 'Y'.
I noticed OP has selected the Comma Decimal selection, I also have my Decimal Number Symbol Displayed as a Comma
Which could potentially mean this Bug is only happening to 'Comma Decimal Users'?

Seeing as OP hasn't provided any logs for this issue, here is mine which appears to have a few errors linked to this
issue; stating something about v0,36 could not be converted or something along those lines.

[Player.log] + [Player-prev.log]
```

Otherwise if you feel your Report is unique enough to warrant its own Issue feel free to continue on.
 
## Posting your Bug Report

> [!WARNING]
> Reports donned with the tag ***'Pending More Info'*** will be ***closed*** after 1 week of last comment if the missing Steps/Info/Logs are not Provided or no response is received within the week, keep in mind 'Closed' is not the same as 'Deleted', being closed the OP and other users Signed into GitHub can add Comments, however only Admins and the OP can re-open the issue.
> 
> This is to help reduce clutter and the 'Fix my issue... BYEEE' attitude on the Open Issue Board and keep a priority bias toward ***Well Described/Thorough Manual Reports*** and ***Thorough In-Game [F8] Bug Reports***. In short, Help me in helping you, which helps keep development moving forward rather than being stuck on a mysterious phantom bug for an unknown amount of time.

> [!WARNING]
> If affected by Report Closure, don't fret, simply include the missing information and Re-Open the Issue at your convenience, otherwise consider trying again with the ***In-Game Report [F8] Feature*** to help reduce the ability of lacking information as this system does half the work for you and also helps limit the need for back and forth communication, if you prefer to just report the bug and get back to life.
---
> [!TIP]
> If your bug report pertains to an Object disappearing or falling through the ground, have you considered checking the Lost & Found Box adjacent to your Personal Computer? Do keep in mind this Lost & Found Box is a Safety net to avoid Losing Objects forever and never being able to retrieve them, though repeated behaviour of objects falling through the map is not certainly not normal and if it was more than just a Once off and is repeatedly happening, please create a report on this Bug, Including how the object began continually falling through the map

> [!TIP]
> Additionally, for other select Bug occurrences, you can try accessing the Commands panel via [F1] or Tilde [~/`] by Default In-Game, which offers solutions for some known/common bugs
> 
> Some Commands may now be redundant as patches have rolled out in the past and won't do anything unless you are affected by the entered commands linked bug in most cases. Nothing bad should happen from entering all available commands, though keep in mind this system has functions/commands that physically modify data in your Save File and Current Active Game Data and honestly anything is possible so use at your own risk, or at least make a back-up of your Save File before toying around with Bug Fix commands.

> [!TIP]
> If you believe you've discovered the reproduction steps to a Bug linked on the Commands Panel or to any bug for that matter, please share this and Create a Bug Report to hopefully solve the Root Cause of a Long Lost Mystical Phantom Bug, rather than relying on a Command Band-Aid to temporarily & repeatedly fix the issue.

> [!IMPORTANT]
> Persistent issues requiring frequent command usage for a resolution is not typical. Commands are intended as a one-time use to correct/fix broken data, code death loops, player stuck instances, fixes for players returning from very early Game Saves etc, rather than to serve as a recurring means of repair. If you encounter such issues, consider creating a bug report in relation to this issue.

> [!TIP]
> It is always advised to provide as much information as possible when creating a Bug Report, it may take a few minutes longer making the report, but could shave weeks off the time it takes to fix the problem and reduces the need for back and forth communication in order to get the full story and to the bottom of the cause of the bug.
>
>In Saying this; this is where ***Player Logs*** play a huge part in helping explain what has happened, and how it happened, to allow me to come up with a logical fix and patch it, not only to find and patch the root Bug that causes said issue, but also find and create a secondary patch that resolves players data affected by this issue to avoid them potentially needing to start their Save over again and losing progress.

> [!NOTE]
> There is now well over 500 lines of Code that runs within the Loading process that checks what version each player is loading in from and applies patches/fixes/updates to objects/purchases/data changes, etc. All to save players from having to start over on mostly all Updates and preserving your progress, even players returning from as early update as ~v0.27 Update over 3 Years ago can also return at anytime continuing on from their previous save with little to no data loss/issues, which this small 60 Line segment of code has remained dormant for most it's life (3 Years) within this Fixing Method inside the Loading Process, since now most active/new users have already well and truly transitioned past this Update Number in their Save File and will never encounter this portion of code ever again in-game unless you can get your hands on an old Save File.
>
> Truthfully I didn't have to go through the hard work of creating these systems, and some indie games I've seen just avoid it all together and tell users to start over and start fresh each major update, which in turn can trick steam into thinking the game has great re-playability by constantly making players start over however; for the sake of preserving what little community we've built and from my own previous frustrations with games not doing this what seems like at first a simple feature, I felt it would be better to incorporate such a system, which over time has been refined massively to fix a vast majority of problems that you may not even know is happening in the background when your loading your Save File unless you Slow down and investigate each Loading Prompt Frame-by-Frame and or Check the Logs.

> [!TIP]
> Player Logs (Player.log) are basically a history of what Happened since you launched the Game last, which Player-prev.log contains the previous launch's history.
>
> Now with that being said, if you've restarted the game a Hundred times trying to fix this problem, the initial bug or what has been deemed the 'Root Bug' or 'Root cause' of the bug has now been lost and blown away in the wind due to the Player.log and Player-prev.log Files being replaced after each launch, now all I, and likely yourself have to go off is ***only*** the end bug, or the as deemed above 'Secondary Patch/Bug'

> [!NOTE]
> Here are some helpful examples of some exaggerated Bug Reports, which may give you some ideas on how you might want to present your own Bug Report:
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