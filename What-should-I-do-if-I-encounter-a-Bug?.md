> [!TIP]
> The best advice I could give is, the _moment_ you notice something break or any unintended action happen; ***Stop***; Take a moment and try understand what has just happened and ***how*** it happened to you, which can greatly help you in creating a Thorough and Detailed Bug Report.

> [!NOTE]
> ***BEFORE*** trying ***any*** self help remedy tricks of Re-Loading, Restarting Game, etc, take a moment to Look at the Debug Logs [F5] and check to make sure you haven't just stumbled across the Holy Grail known as a [[Root Bug]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-'Root-Bug'-(vs.)-a-'End-Result-Bug')
>
> If you do notice a 'Red Error' in [F5] Debug Logs, Great Job! You now are the proud owner of the Golden Ticket to create an Award Winning Bug Report, creating such a Report should allow me to Fix the Root Bug and Subsequently all following End/Final Bugs that came with it in record time.

> [!CAUTION]
> When first encountering a Bug I advise you should only attempt Self Help Remedies _after_ first checking for a [[Root Bug]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-'Root-Bug'-(vs.)-a-'End-Result-Bug') in the Logs [F5], as sometimes self help remedies can cause more problems than they solve.
> This can skew the outcome of how you may portray your Bug Report, potentially leading you to base your Report off of an [[End Bug]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-'Root-Bug'-(vs.)-a-'End-Result-Bug') rather than the Initial and far more important [[Root Bug]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-'Root-Bug'-(vs.)-a-'End-Result-Bug') as a result.

> [!NOTE]
> A rare occurrence, but an occurrence nonetheless may be that you encounter a Bug that produces no error at all, Some of the more obvious Bugs in this category may include, the Player becoming stuck on an obstacle, or an Item getting stuck on a roof for example.
>
> This is more commonly associated to a function not yet existing within the Code to Remedy this Bug, also the Game itself and Unity's Error Logging cannot detect a bug of this nature and the game hasn't been able to detect that anything has actually gone wrong.

> [!TIP]
> On rare occasions if it's a Physical Game Breaking Bug, or a Failed System, or a Certain Mechanic not working properly or at all that hasn't produced any Error, this may be more akin to a Safety Net put in by me at an attempt to allow 1 Broken feature to fall, while allowing the rest of the game and all it's Features and Function (if they don't rely on this broken failed feature) to all continue operating correctly without fully crashing the game.
>
> This likely would be a spot in the Code where I have failed to put some form of Error Log Print out, if these parameters causing this failure weren't predicted or any Error Log attached to the Failure side of the Code.
>
> If this is the case, your bug report should rely more so on a detailed Description and Reproduction Steps rather than the just the Player Logs themselves, as with these sort of rare Bugs where no errors are produced I wont be able to make _too_ much use of your Player Logs provided with your report, which would Involve me following your Reproduction Steps to a tee and getting the Same end result as you Describe in your report
>
>Doing this I can then create a Safety net that Catches this and actually produces an Error when it should if this were to ever happen again with this specific function/mechanic etc, along with this finding and patching the [[Root Bug]](https://github.com/FuryFight3r/ScrappingSimulator/wiki/Difference-Between-a-'Root-Bug'-(vs.)-a-'End-Result-Bug') that allows access to this breakage (In terms used below for clarity, finding out why 'such&such' was NULL in the first place when it should have never been NULL).

> [!TIP]
>In code this may show as something like:
>
>`if such&such is NOT NULL  
>    then perform these actions as normal  
>end`
>
>This small segment of code shows that said action will run when and ***ONLY*** when 'such&such' is not equal to NULL - however you may notice there is no exception to the fact.. What happens if 'such&such' IS NULL? Nothing... Literally nothing, no Log Print Outs, No Errors, No Visible Failures, only that what ever was suppose to happen if those parameters _were_ met never happened - And as far as the Game/Code are concerned is everything is working perfectly, It's just sitting there waiting patiently for 'such&such' to not equal NULL, which may never come.