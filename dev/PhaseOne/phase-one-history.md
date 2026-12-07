[Overview](#overview) [Timeline](#timeline) [The Knight](#knight) [The Wizard](#wizard) [The Rogue](#rogue) [The Dragon](#dragon) [The Lich King](#lich) [Ideas carried forward](#carried) [Numbers](#numbers) [Lessons](#lessons) [Terms](#terms)

Dungine · Phase One

# Five card games, one studio notebook

From 30 November to 3 December 2026, the studio built five small card games one after another. Each game started from the one before it, and each left a diary of what was decided, what broke and what was learned. This page turns those diaries into one story.

Overview

## What was built

Each game is a card battle. Two sides each have a life total, a deck of cards and a row of slots. Players drag creatures into slots, cast spells at the other side's creatures, and try to reduce the other side's life to zero. The games were built in C# with MonoGame, a free toolkit for making games, and the code was kept in a shared project history so every change could be traced.

Phase One was meant as a series of stepping stones. The Knight's final chapter describes the series as one that "builds toward a complex card RPG". Each game took what worked from the last, and each one was then changed.

How the games were linked

**The Knight**Game 1 · 22 chapters

*→*Engine, studio intro, title screen, tests

**The Wizard**Game 2 · 12 chapters

*→*Everything, with all art and characters

**The Rogue**Game 3 · 14 chapters

*→*Engine and content as the starting point

**The Dragon**Game 4 · 41 chapters

*→*Engine and content as the starting point

**The Lich King**Game 5 · 25 chapters

Each game began as a copy of the last game's project, under a new name. The notes count 114 chapters in all.

#### Who wrote the notes

Each chapter is a diary entry written while the work was happening. The owner chose what to build. An AI coding assistant made most of the changes and wrote each chapter, and the notes say what was run, what was seen on screen and what was not checked. This page keeps those limits.

Timeline

## Five games in four days

The notes are dated from 30 November to 3 December 2026. The Knight and the Wizard were started on the first day. The Dragon was the longest, running across three days.

[](#knight)

### The Knight

30 Nov · a studio intro, a title screen and a first battle

[](#wizard)

### The Wizard

30 Nov to 1 Dec · new rules, spells and animations

[](#rogue)

### The Rogue

1 Dec · a dark board, coloured cards and instants

[](#dragon)

### The Dragon

1 to 3 Dec · the largest game, with many sets and monsters

[](#lich)

### The Lich King

3 Dec · official card types, a second set and a review

Game 1 · 30 November 2026 · 22 chapters

## The Knight

A first card battle, a studio intro, and the foundation every later game was built on.

The Knight began with an empty folder. Before any game code was written, the team set out a home for it: folders for code, documentation and the world's lore, a licence, and written instructions for the AI assistants that would help build it.

The studio intro came next. A silhouetted woman walks in from the left, dragging a shovel. She turns, lifts the shovel and strikes the ground, and the studio name appears where it lands. It took several chapters to get right. The walk changed from stiff steps to a heel-to-toe stride, and the outline was smoothed so the hips, shoulders and hair read clearly.

![A black silhouette of a woman walks onto a white screen dragging a shovel, lifts it and strikes the ground. The studio name appears at the point of impact.](img/knight-intro.gif)

![The title screen: THE in small black letters above KNIGHT in heavy black letters, with a black Play button below.](img/knight-title-play.png)

![The first card battle board, with portraits for Sir Roderick and the Rats and rows of placeholder cards.](img/knight-board.png)

#### What is a data file?

A data file is a plain text file holding numbers, names and settings. The game reads it when it starts. The Knight's chapter 011 moved the window settings, colours and title layout into these files, so a designer can change 20 to 25 and the game changes with it, without any programming.

If a setting is missing or misspelled, the game stops and names the file. That rule came early, and every later game kept it.

### Key moments

1.  001

    A home for the project: folders, a licence and rules for the AI assistants.

2.  002

    The first window opens. The game is a MonoGame project, built to run on both Windows and macOS.

3.  004–007

    The studio intro is drawn in code. The silhouette walks, turns and strikes, and its outline is refined over four chapters.

4.  009–010

    The intro leads to a title screen. The heavy title lettering is made from images, and a Play button follows.

5.  011

    Settings move into data files, so the code becomes the engine and the files define the game.

6.  018

    The first complete card battle. Each side has 20 life, five slots, a 40-card deck and a Mana Well that grows each turn.

7.  021

    The game packs into one file of about 50 MB that runs without installing anything else.

![A card battle board in which a blocking creature is being destroyed by an attacker.](img/knight-attack.png)

### Carried forward

Almost all of the engine went into The Wizard: the scene system, the data loader, the studio intro, the title screen, text drawing and the tests. The Knight's last chapter listed its open rules, such as whether casting should spend mana. Those questions were answered as the next games were built.

Game 2 · 30 November to 1 December 2026 · 12 chapters

## The Wizard

New rules, real decks, and the first animations. Dragging a card onto the board replaces clicking.

The Wizard began by copying the Knight's foundation. Its own rules came next, and they changed how the game played. Casting a card spends mana from the Mana Well. The first player is picked at random. A new creature cannot attack on the turn it arrives. Damage stays on a creature from one turn to the next, shown by a defence number that turns orange once it has been hurt.

Cards became a collection. The first set grew to 100 cards, with each side drawing only from its own. A card is played by dragging it onto a slot, and a glowing outline shows where it can go. A spell is dragged onto a target.

![A battle against the Rats. Damaged creatures show orange defence numbers.](img/wiz-damaged.png)

![The victory screen, with a Next Battle button.](img/wiz-won.png)

![A creature card being dragged over a glowing empty slot.](img/wiz-drag.png)

![A newly cast creature card with a cartoon cloud and the letters Zzz over its picture.](img/wiz-asleep.png)

### Key moments

1.  002

    Mordenhalden, a wizard, becomes the hero. Beating the Rats leads to the Zombies.

2.  003

    Spells arrive. A spell hits one enemy creature and then goes to its caster's discard pile. Fireball's cost was set later, and the owner lowered it from 4 to 3 in chapter 005.

3.  004

    Dragging replaces clicking. A new creature's sleep cloud was redrawn several times, until it faded in once when cast and out once when the turn ended.

4.  005

    The first real set reaches 100 cards. A throwaway program played 4,000 computer games for each pairing. The notes say the Zombies were meant to be harder but were about as hard as the Rats.

5.  006–007

    Fireball flies across the board and explodes. Zap and Lightning Bolt get their own cast and impact effects.

6.  009

    When something fails to load, an error box names the file and, for broken JSON, the line. Before this, a mistake in an edited file stopped the game without saying why.

7.  010

    A short synthesized clunk plays as the title screen appears.

8.  011

    The data moves out of the program. The published game file drops from 112.7 MB to 40.5 MB, and the data sits in a 71.9 MB pack beside it.

9.  012

    A new rule of the series: every game starts with the studio intro, then the Dungine splash, then the title screen.

### Try the effects

#### Fireball in flight

A recreation of the effect described in chapter 006: a bright core, a trailing flame, then a burst of fire and embers. The flight and the impact each take 0.6 seconds.

Cast Fireball

Press the button to cast.

#### The sleeping creature

A recreation of chapter 004: a cloud and black "Zzz" letters over a creature that was just cast. The letters pop up and drift away in a loop.

Cinder Dog

Creature · Dog  
Sleeps until its side's turn ends.

1/2

ZzzZzzZ

#### Sound

The notes describe two sounds: a sharp clunk with a low knock as the title appears (chapter 010), and a thunderclap with a fading rumble for Lightning Bolt (chapter 007). These are close recreations made for this page, not the game's own files.

Play the title clunk Play the thunderclap

Sound needs a press first, because browsers block sound until then.

#### What is a Mana Well?

The Mana Well is the pool a side can spend each turn. It starts small and grows. A card can only be cast if its cost fits in the well. The Wizard was the first game to make casting use that pool up.

### Carried forward

The Wizard's notes name what the next games should keep: the scene system, the data loader and its clear errors, the data pack, rounded shapes and on-screen text, and the splash sequence. Its own warning was that a card could only do damage or add defence, and that a larger card game would need card effects planned early.

Game 3 · 1 December 2026 · 14 chapters

## The Rogue

A copy of the Wizard that looked different. A dark board, coloured cards, a hand you can point at, and a second set of cards with instants.

The Rogue began as an untouched copy of the template, filled with The Wizard's engine, tests and every character. The owner asked for all of the art to come across, so the game began with about 142 MB of data. Its own story was left for the owner to write, so it still played as The Wizard, with Mordenhalden against the Rats and then the Zombies.

Most of the Rogue's work was about how the board looks and feels. The board went dark and the cards went off-white. The opponent's hand was hidden. Each card colour got its own frame, and the End Turn button became a small round control.

![A battle between Mordenhalden and the Rats in a window titled The Rogue.](img/rogue-first.png)

![A dark board with off-white cards, Mordenhalden against the Rats.](img/rogue-dark.png)

![The Rats&#39; cards in a purple frame, on both sides of the board.](img/rogue-colors.png)

![A card rising from a half-hidden hand, then being dragged with a gentle float.](img/rogue-hand.gif)

### Key moments

1.  002

    Portraits are shrunk to 512 pixels in the packed game only. The data pack falls from 144.6 MB to 98.9 MB, and the source art stays full size.

2.  003

    The window stays a fixed size on the intros and title screen, so they always look the same.

3.  006

    The board takes the colour of the old card face, and the cards become off-white. Buttons stay light so they are not lost on the dark board.

4.  008

    Each card now has a colour. Six frames (Purple, Red, White, Blue, Green and Colourless) are drawn once, and the game writes the card's name and numbers on top at run time.

5.  009

    Tamora joins as a rogue, with a dark leather look and a dagger. Her backstory starts with a merchant who will not pay her.

6.  010

    The End Turn button becomes a circle with three looks: dim when the turn cannot end, dim with a light moving around it when it can end but a card can still be cast, and bright when nothing is left to do.

7.  011

    Mobs (the monsters) now carry their own cards in their own files.

8.  012

    A new set of 150 cards, in White, Blue and Green. Instants can be cast on either side's turn. They go onto a stack, and the newest one resolves first.

9.  013

    A card in hand grows when pointed at, and the old status line at the top of the board is removed.

10. 014

    The game closes at version 1.0.0.0, with its changelog, release notes, roadmap and known issues filled in.

![A blue hand and two instants waiting on a stack in the middle of the board.](img/rogue-stack.png)

![A blue card in hand, enlarged to twice its size, over the board.](img/rogue-hover.png)

#### What is a stack?

A stack is a pile of cards waiting to take effect. The newest card on top resolves first, just as the last plate placed on a pile is the first one taken off. This lets an interrupt answer something that was just cast. The Rogue added the stack, and every later game kept it.

### Carried forward

The Rogue's notes list the parts to keep: the rules engine, which has no drawing code in it, the card sets, and the spell animations. Its warning for later games was that the board screen mixed layout, drawing, input and timing in one large class. That split came in The Lich King. The Rogue also left its lore empty for the owner to write.

Game 4 · 1 to 3 December 2026 · 41 chapters

## The Dragon

The longest game in Phase One. It added a Red colour, sets of cards, a ladder of opponents, a studio intro with new animation, and a board that began to look finished.

The Dragon started as a copy of The Rogue. Its first days went into two things at once. One was the studio intro and the Dungine splash, a short dungeon film that opens the game. The other was a long run of changes to the card board. The notes record the board changing many times, sometimes after a single request.

### The intros, refined again

The silhouette got new legs and feet, a stopping step, a smoother stride, and a fuller bust. One change, a 200 percent bust increase, was tried and then reverted, with the previous shape restored (chapter 007).

The Dungine splash was then made from a dungeon film. Its frames were turned to grayscale, with the torch flames kept in colour (chapter 008). They were then redrawn in one-bit black and white dots (chapter 009). The title in the splash became two lines of white pixel lettering on black (chapter 010).

#### What is one-bit dithering?

A one-bit picture has only two values for each pixel: black or white. To show shades of grey, a picture can use patterns of dots, which is the same idea older printed newspapers used. The chapter 009 splash is drawn this way, with fire kept in colour.

### Bringing the monsters to life

Chapters 013 to 021 gave the monsters decks. Each of the Bats, Hags, Kobolds, Ogres, Skeletons, Skeleton Warriors, Spiders and five kinds of Slime got 40 cards and the same opponent behaviour as the Rats and Zombies. Chapter 022 then gave each monster a colour, which shows as a ring around its portrait.

| Monster                         | Cards                          | Portrait colour                           |
|---------------------------------|--------------------------------|-------------------------------------------|
| Rats                            | Purple                         | Purple and Red                            |
| Zombies                         | Purple (cards unchanged)       | All five: Purple, Red, Green, Blue, White |
| Bats                            | Purple                         | Purple                                    |
| Hags                            | Purple, Red                    | Purple                                    |
| Kobolds                         | Red                            | Red                                       |
| Ogres                           | Green, Purple                  | Red                                       |
| Skeletons                       | Purple                         | Purple                                    |
| Skeleton Warriors               | Purple, Red                    | Purple                                    |
| Blue, Green, Purple, Red Slimes | One colour each                | Each slime in its own colour              |
| Rainbow Slime                   | Two cards each of five colours | Red, for now                              |
| Spiders                         | Green, Purple, Red             | Green                                     |

### A board that shows its state

Many chapters, from 023 to 039, changed the board itself. The text was redrawn sharply at any size with a real font. Each portrait gained a ring of colour, a life badge and a mana band that curves around the portrait. The deck, discard and destroyed counts became a set of numbers beside the portrait. The portraits moved into the window's corners. A hand of cards fans out along the bottom, and a card in hand grows when pointed at. A right click enlarges a card in the middle of the screen.

Life changes were made easy to read. When a side loses life, a red flash runs along its band once for each point, and a number such as "-3" fades in beside it. Try it below.

#### A change in life

A recreation of chapter 039: the band flashes once for each point lost, and the change fades in and out beside it. Flashes speed up for big changes, so no more than 15 are shown.

20

-3

Lose 3 life Gain 2 life

### Turn phases

Chapter 039 added a strip of eight phases between the two sides: Start, Draw, Mana, Primary, Combat, Secondary, Cleanup and End. Only three of them are real steps in the game: Primary, Combat and End. The others are shown for now, and the chapter says so. Try moving through the turn.

#### The phase strip

The glowing box slides to the next phase. A dot marks the three real steps.

Dot = a real game step: Primary, Combat and End.

Next phase

### Sets, codes and reprints

Sets became named collections. The Dragon's sets were first called D003 and D004 (chapter 031), then named The Rogue and The Dragon, with four-letter codes such as DRGN (chapter 033). A card's id combines the code and the name, for example DRGN-Flint_Urchin. A rule was written down: a card with the same name in two sets must have the same numbers. Chapter 033 explains the reason. The loader checks it when the game starts.

#### What is a set code?

A set code is a short label that tells one card collection from another. Because a card's id starts with its set code, the same card name can exist in two sets without a clash.

### Abbazagorath, Alpha One and the zombie ladder

Abbazagorath became the player, with a 40-card Red deck built from the Dragon's cards (chapter 032). Chapter 037 added a set called Alpha One. It has 276 cards, each with a new name but the same colour, cost and stats as a card in the first set of Magic: The Gathering, from a copy of that set's list. Each spell got a single simple effect, which was the game's own addition. The Zombies became the first opponent, and the owner gave them all five colours on their portrait ring (chapter 038). Chapter 039 then gave Abbazagorath a deck of Red cards from Alpha One.

### The hand, and the sort controls

The hand was made into a fan, with the cards overlapping. Eight cards fill the width of the five slots. Two plain controls at the bottom of the screen sort the hand by name, colour, cost, type, attack, defence or rarity, with an arrow for ascending or descending. A card in hand is shown in a compact form at rest, with a larger name and numbers, and creatures keep a notch for attack and defence. It shows the whole card when raised, dragged or enlarged.

![A close-up of the round End Turn button at full brightness, with its light moving around the circle.](img/rogue-endclose.png)

#### A change that was not made by the same tool

Chapter 039 records that the fonts were swapped by a different AI tool, ChatGPT, and not by the assistant that wrote the notes. The new fonts, Emberkeep Sans, are a renamed copy of Liberation Sans. The notes say this changed the look of the card text, which now uses a proportional sans-serif, and that some rules text now wraps to a second line.

### Key moments

1.  001

    The Rogue's engine and all its content come across under the new name. The game becomes The Dragon.

2.  012

    The published pack falls from about 100 MB to 13 MB, by leaving out the front and side views the game does not use yet.

3.  013–021

    The Bats, Hags, Kobolds, Ogres, Skeletons, Skeleton Warriors, Spiders and five kinds of Slime each get a 40-card deck.

4.  024–030

    Portraits gain rings of colour. Life, mana and the pile counters become badges and curved bands around each portrait.

5.  033

    Set names, four-letter codes and card ids are written down as rules, with a check at load time.

6.  037

    Alpha One adds 276 cards with new names.

7.  039

    Hover and zoom sizes are exact at any window size. Counter bands take the curve of the portrait. A life change is shown with a flash.

8.  040

    The phase strip, hand limit, sets with icons and art, and life feedback are finished. The game is closed as the end of its iteration.

### Carried forward

The Dragon's notes name the engine as the part to keep: the hand, the phase strip, the board drawing and the sets with their codes. The notes also list what to leave behind: the placeholder set icons, the unused fonts, and the rarity sort, which had no data behind it yet. The Dragon's project files hold no pictures, so this page shows none of its own for it.

Game 5 · 3 December 2026 · 25 chapters

## The Lich King

The game where the work turned to quality: official card types and rarities, a second set of 277 cards, a review of the whole project, and a long tidy-up that moved more of the game into data.

The Lich King began from The Dragon's engine and content, under a new name, with a new title that reads "THE LICH KING". Its first changes were to names and rules. The first set became Alpha. Its card types became Creature, Interrupt, Ritual, Charm and Relic. Rarities arrived as a list in a data file: Common, Uncommon, Rare and Epic (chapters 002 to 004).

Beta, a second set, followed. It holds 277 cards. Most of its names and numbers match cards in Alpha, and one card is new. Shagobeth replaced Abbazagorath as the player, with a Purple deck from Beta (chapters 005 and 006).

#### What is a reprint?

A reprint is the same card printed again in another set. In this game a reprint keeps the same name, cost and stats, but its id changes, so it reads as BETA- and not ALPH-. The loader checks that the two copies really match.

### A review, and a split

A review of the whole project found nine things worth fixing. None had broken the game, but most would have broken on the next change to the data. The board screen had grown to 2,424 lines, mixing input, layout, sorting, drawing and animation. It was split into smaller parts, leaving 1,685 lines in the screen itself. The rest moved into card text, card drawing, arithmetic, life-change tracking and sleep icons. All tests passed after the split, including nine new ones for the new parts.

Before

Screen after

2,424 lines before; 1,685 after. The lighter part is the code moved into new files.

### Engineering the game to last

The rest of the iteration tidied the engine. The board works out its layout once per match, not many times a frame. The game reads each set and mob file once per match instead of twice. The memory used by text is capped, so a long window drag cannot grow it without limit. A creature on the board now has its own number, so a copy of the same card cannot be mistaken for the one an interrupt aimed at. Game values such as window settings and colours moved from code into data.

### Key moments

1.  002

    The set becomes Alpha. The window stops being locked to the board's shape, so it can be maximised, and F11 gives full screen.

2.  003

    Creature, Interrupt, Ritual, Charm and Relic become the official card types. Charm and Relic are refused until they have rules.

3.  004

    Common, Uncommon, Rare and Epic become the official rarities, listed in data.

4.  005

    Beta is added: 277 cards, with rarities taken from the original game's common, uncommon and rare cards. It has no lands.

5.  007

    Each rarity gets a colour, and the set icon on a card is painted in it.

6.  008–010

    Large cards get bigger rules text. The window keeps the board's shape, and black bars show only in full screen.

7.  012

    Esc asks before a forfeit or before leaving the title screen. The sort arrow is drawn smoothly.

8.  013

    A review finds nine issues, and each is fixed with a test.

9.  021–023

    Packages are pinned so every machine restores the same versions. Unused code and fonts are removed.

10. 024–025

    The game closes at version 1.0.0.0. Its final notes say that the game had not been played on screen since chapter 012, and list the checks it did run.

#### What is an interrupt?

An interrupt can be played at almost any moment, including on the other side's turn. It waits on the stack, so the newest card resolves first. The Rogue introduced instants, and The Lich King renamed them interrupts.

### Carried forward

The Lich King's notes name the engine to keep: the scene system, the question screens, the rules and their tests, the board drawing, the sort control and the text drawing. They also name what to leave behind, including the destroyed count, which is always 0 until it has a mechanic, and the Close button, which ends a match without asking. The notes say that the next game should check its layout on screen, not only in tests.

Across all five games

## Ideas that carried forward

Some ideas started in one game and were used in every game after it. The table shows where they began and where they went.

| Idea                                                      | First appeared                                | Where it went next                                                                              |
|-----------------------------------------------------------|-----------------------------------------------|-------------------------------------------------------------------------------------------------|
| Define the game in data files, and let the code read them | The Knight, ch. 011                           | Used in every game. The Lich King moved the last game-specific values into data (ch. 022).      |
| One scene per screen (intro, title, board)                | The Knight, ch. 009                           | Kept through The Lich King, which added question screens (ch. 012).                             |
| Errors that name the file and line                        | The Wizard, ch. 009                           | Kept in every game. The Dragon's version stamp was added to the same kind of message (ch. 013). |
| Publishing as one file, then a data pack                  | The Knight, ch. 021, then The Wizard, ch. 011 | The Rogue shrank the pack (ch. 002), and The Dragon left out unused images (ch. 012).           |
| The studio intro and the Dungine splash                   | The Knight, ch. 004; The Wizard, ch. 012      | The splash became a series rule. It is shown in every game.                                     |
| Rules kept apart from drawing                             | The Knight, ch. 022 (a lesson)                | Used by The Wizard, The Rogue and The Lich King, and tested without a window.                   |
| The stack, where the newest card resolves first           | The Rogue, ch. 012                            | Kept as interrupts in The Lich King (ch. 003).                                                  |
| Cards with set codes and ids                              | The Dragon, ch. 033                           | Used by Alpha and Beta in The Lich King, which checks reprints against each other.              |
| Mobs own their cards                                      | The Rogue, ch. 011                            | The Dragon gave the monsters decks, and their colours came from data (ch. 022).                 |
| Rarity as a list in data                                  | The Lich King, ch. 004                        | Rarity colours on the set icon (ch. 007), and a sort by rarity.                                 |

By the numbers

## How much was made

### Chapters per game

The Knight22

The Wizard12

The Rogue14

The Dragon41

The Lich King25

### Automated checks passing at the close of each game

These are the last test counts each game's notes give. Each test is a program that checks the game still works, such as playing a computer-against-computer match to the end.

The Knight17

The Wizard34

The Rogue52

The Dragon62

The Lich King89

### The size of the published game

| Game          | What changed                                        | Size                                                      |
|---------------|-----------------------------------------------------|-----------------------------------------------------------|
| The Wizard    | Data moved out of the program file (ch. 011)        | Program 112.7 MB → 40.5 MB, with a 71.9 MB pack beside it |
| The Rogue     | Portraits shrunk in the pack only (ch. 002)         | Pack 144.6 MB → 98.9 MB                                   |
| The Dragon    | Front and side views left out of the pack (ch. 012) | Pack about 100 MB → 13 MB                                 |
| The Lich King | Final published build (ch. 024)                     | Pack about 16 to 17 MB                                    |

Sizes are as the notes record them, and were measured on the machine each chapter describes.

What the notes say

## Lessons from the notes

### Write the data first

Each game was defined by files its code read. Changing a number meant editing a file, not finding it in the code (The Knight, ch. 011 and 022).

### Check before writing

Once, a script overwrote two files the owner had added while the work was under way. The notes record it, and the rule became: check before writing (The Wizard, ch. 002).

### Look at the screen

Test pictures caught layout and font faults that tests could not. The Wizard's notes say that making that screen check a repeatable tool is still worth doing (ch. 012).

### Ask which layout is meant

Several controls on The Dragon's board moved three or four times, because a request could be read two ways. The notes advise asking before moving things.

### Test the published game

Packaging faults only showed in the published file, run from an empty folder (The Wizard, ch. 012). Old data beside a new build caused several problems, so later checks used a fresh copy (The Dragon, ch. 040 and 041).

### Playing is the real check

The Lich King's notes say that after chapter 012, the game was not played on screen. A game is not fully checked until someone has played it, and the notes say so plainly.

Reference

## Words used on this page

Engine  
The shared code that runs a game: screens, drawing, input and the rules. Each game was built on one.

Scene  
One screen of the game, such as the studio intro, the title screen or the board.

Data file  
A plain text file of numbers, names and settings, read by the game when it starts. The folder that holds them is called AppData.

Repository  
The project's folder, with its full history. Each saved step in that history is a commit.

Test  
An automatic check that runs the game's code, for example a computer playing a full match.

Publish  
Packing the game so it runs on another computer without a developer's tools.

Data pack  
A compressed file, named AppData.pak, that holds the game's data and sits beside the game.

Mana Well  
The pool a side spends each turn to cast cards. It grows over time.

Creature, spell, interrupt  
Card types. A creature stays on the board. A spell takes effect and goes to the discard pile. An interrupt can be cast at almost any moment.

Stack  
A pile of cards waiting to take effect. The newest card resolves first.

Set and set code  
A named collection of cards, with a short code such as DRGN that starts each card's id.

Reprint  
The same card, with the same name and numbers, in another set.

Rarity  
How common a card is: Common, Uncommon, Rare or Epic in The Lich King.

Silhouette  
A shape filled in one solid colour, with no inner detail. The studio intro is drawn this way.

Dithering  
Making shades of grey from a pattern of black and white dots.

Frame  
One still picture in an animation. A 24-frames-per-second film shows 24 of them each second.

This page is built from the "Making of" notes in the five game folders: 114 chapters, dated 30 November to 3 December 2026. Where a chapter said something was not checked on screen or on a platform, this page keeps that. The sound and the animations on this page are recreations made from the notes' descriptions, not the games' own files.
