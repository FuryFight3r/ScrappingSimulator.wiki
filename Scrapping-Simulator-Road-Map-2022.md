![Scrapping Simulator](https://i.imgur.com/6zjckQl.png)

## Road Map - 2022

It has been a long time coming but I have finally put together some form of Road Map taking notes from my goals for the game I have been jotting down in a notebook, this should hopefully give the Community some guidance on what my plans for the future of Scrapping Simulator are.

This Road Map shouldn't be construed as a strict guideline that only the things on this list are going to be implement because that is not the case, there are many, many things in-between that will be added, adjusted, modified along the way, I could spend years writing down all my hopes and dreams for the game, however for now I am just listing things that are highly likely to be making their way into the game within 2022, including optimisation and bug fixes where needed. Also many of these things are subject to change, from minor to major due to limitations of performance and many other factors that come into play when implementing 'ideas' into a game.

I will try my best to keep these in order of release time, though there is just too much uncertainty as to times and dates as many unpredictable things can happen so release dates and times have been purposely left out to avoid setting myself unmanageable deadlines, however the way these have been listed is my personal priority of things or areas that I believe need attention, again this may change due to limitations, suggestions, feedback etc.

##

## Chemical Refining Overhaul

First thing to kick of 2022 I really want to do a little overhaul of the Chemistry Refining mechanic and finally add Silver Ingots to the game, along with this I would also like to add the feature to smelt 10x 100g Gold/Silver Ingots to form 1x 1kg Ingot to the Furnace.

## Furnace Overhaul

Next on the list would be to overhaul the Furnace mechanics, which would include Individualised cooling times for Ingots, i.e. 700° Alum will be a lot less, then the 1800° Iron to cool down which is a bit more realistic, this overhaul will also include the implementation of Ingot Purity and improving Iron's Profit/cost ratio, this means Alum, Brass and Copper bars will need to be smelted twice to receive a 99.9% Pure Ingot if it is only smelted once you will receive a 75% Pure Ingot which will be less profitable than that of a 'pure' Ingot, which Iron will be made 99.9% pure on it's first smelt from Raw to Ingot form, the Gas Usage rate will also have to be lowered to compensate for this change.

## Mini-Games

I would love to add some more 'Mini-Game' style features into the game such as Fishing and or Metal Detecting, with Fishing add some sort of Fisherman's Market where you would purchase your First Rod, some Bait, a Fishing Licence and a place where you can sell your catches for a little extra side cash. With Metal Detecting, you would purchase the Metal Detector from the Pawn Shop you can then traverse the beach to find things like Gold/Silver Coins and Rings, Aluminium Cans, Pieces of Iron etc which will be added directly to your Raw Materials. In later updates this will be refined further to find Rare Items like Rare Jewellery, Rare Relic Coins for example which could be sold to the pawnshop for a big payday.

## The Waste Management Facility

The Waste Management has been something that has been put on hold for a while, a place that you can take your waste material, pay a small fee and have it refined into small portions of metals that you may have missed while Scrapping, while also disposing of the waste product at the same time. The fee will be a similar price the to Scrap Yard cost, the benefit being that you gain extra raw materials from going here apposed to paying the scrap yard to dispose of it with nothing in return. The material pay out value should be between 75% and 150% of what you payed to Refine the Waste Material.

## The Day & Night Cycle

This will conclude of say 30min = 24hrs, you will have an energy meter which will go down by doing tasks, running, jumping etc, you can go to Bed at any time to awake at 8am the next day with full energy. This is also going to change the way a lot of things work in the game, like the Metal Price Market Change, will change daily rather than every 10 minutes, E-Waste will only spawn when you go to bed, which will help with performance and keep a somewhat steady pace of object flow rather than it being random, Power Bills will also be changed to a weekly basis rather than every 20 minutes etc.

## The Banking and ATM System

The Banking and ATM System will change the way a few things work in the game, things like paying bills which will use your Bank Account Currency no longer Cash, receiving money from the Scrap Yard will yield you a Check which will need to be Cashed-In at the Bank during operating hours and ATMs will be spread out across the map for ease of Withdrawing cash from your account, however to Deposit money into your account you must visit the bank during operating hours.

## The Major One

'The Major One' is the ill-performant, slow and somewhat unstable Saving and Loading System, my intentions for this is (if and when funds become available) hire a paid worker to design a Saving and Loading System that specifically works and is suited to the games every need, the main problem with the current saving and loading system is that for example 1x Windox PC may contain 100+ individual objects that make up the entirety of that one object, half of these objects may just be decoration and only contain things like an Active State, Position, Rotation, Size, Mesh (the object itself) and a Texture (a picture that covers the mesh), where others like Inner Components such as Transformers themselves contain all the decoration parts, while also containing extra scripts and amongst other things, all of this data is Saved and Loaded (as well as many other things like the Player Data, Player Position, Cash etc) and each E-Waste object takes up about 500kb of the save file which is truly horrendous and is the cause for the Freeze/Hang-ups while Saving/Loading the Game and certainly needs something done about it.

## The Major One #2

'The Major One #2' is of course the Open World Map and Drivable Vehicles, which not only is creating a Map a monumental task, it also forces a lot of restructuring of the game, it also means to spend a lot of time working on other mechanics like Working Drivable Vehicles, which is another monumental task, other smaller tasks like adding a car dealership to purchase said Drivable Vehicles, designing a Town where you would live, find small amounts of E-Waste and begin your journey as an E-Waste Scrapper, a City where you would find a lot of E-Waste, Jobs Tasks, Shops and more. 
I have since come to the realisation that the Map creation side of things is just too much of a task for myself and myself only to handle, I intend to hire a paid worker (if and when funding becomes available) to take my map design (drawing) and turn it into a workable 3D Terrain that already has trees, bushes, grass, water, rivers etc, then I could add all the buildings and everything else on top of it, as I seem to really lack the ability to make nature look authentic mostly due to that grain of perfectionist in me, which never bodes well when designing environments and nature.


## Other Objects to Scrap

There will always be new items to add to the game ranging from Phones, PC/Laptop/Console Variants and many, many more. The main factor holding me back at present is the limitations of keeping the game available for as many systems as possible, with each new Item added to the game decreases performance due to it's complexity and many components contained within, which is why a lot of other games in similar styles completely restrict the amount of 'High Detail' objects that can be brought into the game at a given time, PC Building Simulator for example only allows you to have 3 Active High Detail PCs showing in the world at one given time, which is how the game gets away with having such great quality while also being performant and playable on many systems. This is one downfall of having everything in the world space rather than being hidden behind an inventory, though it is something I intend to keep within Scrapping Simulator having all objects being right where you left them and exactly how you left them, you could have a nice neat pile, you you could have an unorganised pile stacking up to the roof of your house, that is what I like about the way Scrapping Simulator, the choice is yours, you are not restricted or being forced by the game to only have 1, 2 maybe 3 Objects in the world at a time. It's just up to the player to know when their PC is becoming stressed and that means start getting rid of objects to bring the FPS back up, so its really a Win-Lose, you win because your not limited by the game, however you lose, because the more items you bring into the game, the more it will lag.

## Big thank you to a great community!

A lot of these future plans would not even exist if it weren't for the amazing community that has helped this game grow to its current state and provided amazing feedback, great suggestions and constructive criticism to help it grow even further for the future. Thank you! :)