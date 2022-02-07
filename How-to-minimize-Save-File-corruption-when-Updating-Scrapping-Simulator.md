<p align="center">
  <img src="https://i.imgur.com/Sp4qz2X.png" alt="DefectGaming">
  <img src="https://i.imgur.com/6zjckQl.png" alt="ScrappingSimulator">
</p>

### This is a small guide on getting the best chances to avoid Save File Corruption upon updating to a newer Version of Scrapping Simulator.
_This is a temporary fix until Fixes/Patches are released as the errors are diagnosed and patched_


_You can safely Load your Save File to test whether your Save File has been affected by an update (you will find in most cases that when a Save File has become corrupt, you will spawn at the starting position in your bedroom, starting back at $50 cash, missing all materials and potentially missing some eWaste Objects, you will need to click the Bag Icon and then Close the Inventory Panel the allow your character to move), in this case **NEVER** save your game if you notice something is broken or you are missing objects/cash/materials as this will permanently erase the data that could have been salvageable and replace it with the now missing/broken data that is very, very hard, if not impossible to fix. So again if you notice something is wrong with your save file since updating the game exit the game **WITHOUT** saving (using ALT+F4 is the safest method to avoid accidentally clicking 'Yes' to save when exiting) and following the below steps:_

If you have found that your Save File has been affected by the update and is corrupt and you have made sure **NOT** to Save the game while its broken, you can 'opt-in' to the 'previous_version' build on steam to go back to how everything was before, you can then remove the items that have been affected by the update, which if the offending object(s) are known they will be listed when starting up the game on the 'Scrapping Simulator has been Updated' Panel (on the New Version Only) otherwise the safest way is to just Scrap or Sell every eWaste Object you own.. Ingots, QOL Objects, Chemicals etc, should be fine but eWaste is the troublesome area at the moment.

![](https://i.imgur.com/qYGGgow.gif)

Once removed the Affected Items of the new update, you should then be able to 'opt-out' of the 'previous_version' build on steam and return back to 'none' which will be the latest version of Scrapping Simulator and load your Save File normally. If still no luck, please help us fix these annoying issues by sending in a [Bug Report](https://github.com/FuryFight3r/ScrappingSimulator/wiki/How-to-Create-an-effective-Bug-Report)

If you were unfortunate enough to have missed the Steam News Warning, Discord Warning and the Game Start-up Warning about the possibility of your save file becoming corrupt and still decided to save your game anyway, the only way to correct your save file and remove the corrupted and broken data is to send your save-file through to the Developer which _may_ be able to fix _some_ issues, alternatively you can continue on the corrupted save with the risk of it breaking further down the line, or start a new game.

***


The Reason this is happening:

If I were to update an animation on the GPU of a PC for example, once I upload that update, if anyone has a Saved PC with a GPU, it will contain both the Old/Original GPU that was saved on the players Save File which becomes corrupt/broken as the Game no longer recognizes the old ID associated with that GPU and the New one with the new animation should work as expected, however the Motherboard is still waiting for the Old GPU to be removed which it cannot be removed as its corrupt, so again the best way to avoid errors as such and being forced to sell the bugged object at the Pawn Shop, is to save your game with as little eWaste items as possible.

_Please Note: This only happens sometimes with objects that are Saved to the Players Save File & ***NOT*** objects that have been brought into the world after the update ie from Deliveries, Picking up Street eWaste or buying form the PawnShop, these objects will all be their newly updated, non-corrupt self, however if for some reason a 'newly created' object(s) seem to be broken then this is certainly an issue with the Object Prefab itself and not a Save File Corruption issue, which may need a Bug report produced to track down the issue._ 

**eWaste objects that have the 'Blue' Particle Effects out in the streets are not counted as a proper eWaste object and are not saved as such, however upon looking at these 'Street eWaste Objects' (even if you don't pick it up) they then immediately turn into a 'Real' eWaste Object which contains all the Parts inside and are Saved/Loaded where they lie**

Nevertheless these errors and bugs are being diagnosed and worked on and this may become redundant in the future as patches are released to fix these corruption errors.

Another benefit to minimizing the amount of eWaste items that are active in the scene is, it will increase performance and decrease Saving/Loading Times.

This is certainly not a strict guideline and the Main point of Scrapping Simulator I'd love to keep is the fact the player has free-will to literally fill their entire house with eWaste Objects and Parts if they so choose, however I am just bringing awareness that doing so will eventually have a performance impact and could possibly crash the game as well as increasing the chances of things going wrong upon Saving and Loading especially when Updating to a newer version of the game.
As the game updates and evolves it will only become more and more demanding as more and more Inner Components, eWaste Objects, Parts, Mechanics and Systems are added, nevertheless upon adding new content usually optimizations are made to counter the addition of the new content to minimise performance impact and keep the game running smoothly on as many systems as possible.