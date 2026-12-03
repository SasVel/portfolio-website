+++
title = "Update 1.0.0 — Internal Logic, External Shine!"
date = "2026-11-26T18:15:56+02:00"
dateFormat = "02-01-2006" 
cover = "img/koz/koz_update_1.0.0_cover.gif"
coverCredit = ""
tags = ["game-dev", "koz", "update"]
keywords = ["", ""]
description = "From a prototype to an actual game!"
showFullContent = false
readingTime = true
+++

This update focuses on making the gameplay experience as smooth as possible, but I couldn’t stop myself from adding *some* new stuff. That’s why you’re here!


## Suits

![koz suits](/img/koz/koz_suits.png)

Since the game is based on a real card game, I wanted to tie the gameplay to the four card suits. In Bulgarian, “Koz” (Коз) means the trump suit in card games—in other words, the leading suit in the game. Many card games in Bulgaria use this mechanic, including Sixty-Six (one of my all-time favorites) and Belote Coinche.

### Koz Suit

![koz suit screen](/img/koz/koz_suit.png)

Every room in Koz has a randomly selected “Koz Suit,” which shifts the rules of the game in favor of cards matching that suit. Currently, a card matching the Koz Suit gets a 30% increase to all stats. I’d like to integrate it more deeply into the flow of the game as more content is added. As a first step, you can enjoy the Foretold Conclusion and Shifting Fates cards (more on those below).

![koz suit screen](/img/koz/kozzed_card.png)

## Four new action cards!

- **Foretold Conclusion**  
    Draws cards matching the Koz Suit.

- **Shifting Fates**  
    Shifts the Koz Suit to the next suit in the sequence: 
    *Spades → Clubs → Diamonds → Hearts.*

- **Purify**  
    Removes two stacks from all status effects.

- **Cleanse**  
    Clears all status effects.

## Quality of life improvements and bug fixes

### Improvements

All classes now have funky little icons and unique hands to hold their tools. They’ve got way more personality! In the next update, I’d like to add an ability for each class that interacts with the suits in some way. Currently, only the Knight’s ability is implemented, since it’s the most straightforward. The list below is a work in progress and may change before the update:

- **Knight:** His ability makes his draws sequential, so he doesn’t shuffle cards after each turn. This lets him order cards to his liking and build reliable combos.
- **Rogue:** In contrast, the Rogue could have an ability that repeats the attack phase when attacks are repeated, creating wild, random combos with the extra tempo and cards that combo off the attack phase.
- **Mercenary:** The Mercenary could have an ability based on some kind of control mechanic - stunning the enemy if all attacks are blocked, or gaining bonuses when debuffs are applied to enemies.

### User Interface

The class menu has been reworked to make it easier to read and navigate.

![Bandit Class Panel Showcase](/img/koz/bandit_class_screen.png)

I’m slowly but surely replacing every asset in the game with a hand-drawn equivalent, since the art direction calls for everything to feel hand-drawn, messy, and natural. UI panels, transitions, and health and block bars are now fully scribbled or use a handmade, tileable texture. The texture reuses the sprite made for the [itch.io page](https://sasvel.itch.io/koz).


### Shaders!

A bunch of small shaders have been added here and there to spice up the environment and enemies. Older shaders, like the card-pickup tilt, have also received a few fixes and tweaks. I’ve also added more shadows and outlines to make the scene easier to read.

### Bug fixes

There have been many small bug and inconsistency fixes, including (but not limited to):

- Drawing, sorting, and activating cards
- More interactive card animations
- A dedicated scene switcher for smoother transitions
- Fixed logic for choosing and replacing actions and tools
- Fixes to effect activation
- Reworked event flow so events always wait for one another
- And much more that I can’t remember. I try to separate and list all the changes I make, but some still fall through the cracks.

And that's that! Go [play the game](https://sasvel.itch.io/koz) and tell me what you think!
Also would be greatly appreciated to [Rate & Review](https://sasvel.itch.io/koz/rate)!

> [Read more about koz development!](/posts/koz-intro)