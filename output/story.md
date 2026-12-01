# Story: Below the Bellstone

## 1. Premise

The hill town of Ashwick was built on top of the Bellstone, an old vault whose
great bell kept the things below asleep. One night the bell went silent, and
now creatures are crawling up through the chapel floor. You are Pell, the
town's last warden. You must go down through three warded chambers: the
Cellar, the Cisterns, and the Bell Hall. Each chamber's door is sealed by a
ward that breaks only when every creature inside is destroyed. Clear all
three, reach the bottom, and the bell will ring again. Fall, and Ashwick has
no one left to send.

## 2. Characters

- **Pell, the Warden (player):** The last keeper of Ashwick's chapel, armed
  with a short blade and stubbornness. Shown as the blue square hero.
- **Mire Blob (Slime):** A lump of living cellar mud that wakes when someone
  comes close and slowly oozes after them. Slow, but it hurts to touch.
- **Bone Archer (Archer):** A brittle skeleton that keeps its distance,
  backing away when you get close and loosing a bolt every few seconds.
- **Bellguard Brute (Brute):** A hulking guardian of the Bell Hall, found only
  in the last chamber. It flashes before it charges, then stands dazed
  after.
- **The Bellstone:** The silent bell at the bottom of the vault. It is a
  place, not a character, but everything in the story points toward it.

## 3. Tone and style guide

- Dark but warm: the dungeon is grim, yet the voice is calm and plain, never
  gory.
- Second person, present tense ("You", "The door opens"). The hero's name
  appears only in this document, not on screen.
- Short, concrete sentences. Name the enemy and say what it does so text
  doubles as a gameplay hint.
- Keep prompts purely functional ("Press Enter to ..."); keep flavor for
  titles, intros, and end screens.

## 4. In-game text

### Title screen
- [GAME TITLE]: "Below the Bellstone"
- [TITLE SUBTITLE]: "Clear three chambers beneath the silent bell"
- [TITLE START PROMPT]: "Press Enter to begin"
- [CONTROLS HINT TEXT]: "WASD or Arrow keys to move, Space to attack, Esc to pause"

### Level intro screens
- [LEVEL LABEL]: "Chamber"
- [LEVEL 1 INTRO TEXT]: "The cellar under the chapel stinks of mud. Mire Blobs ooze in the dark and a Bone Archer watches from the hall. The door below stays warded until every creature falls."
- [LEVEL 2 INTRO TEXT]: "Deeper down, the old cisterns twist into narrow doorways. More blobs gather here, and two archers guard separate rooms. Fight them one at a time if you can, and keep moving when bolts fly."
- [LEVEL 3 INTRO TEXT]: "The Bell Hall. Two Bellguard Brutes stomp among the archers. When a Brute flashes yellow, it is about to charge, so step aside, then strike while it recovers. The last door waits beyond them."
- [CONTINUE PROMPT]: "Press Enter to descend"

### HUD
- [HP LABEL]: "Health"
- [ENEMIES LABEL]: "Foes"
- [EXIT LOCKED LABEL]: "Door sealed"
- [EXIT OPEN LABEL]: "Door open"
- [EXIT OPEN MESSAGE]: "The ward breaks. Find the door."

### Pause overlay
- [PAUSED TEXT]: "Paused"
- [PAUSED PROMPT]: "Press Esc to resume"

### Level complete overlay
- [LEVEL COMPLETE TEXT]: "Chamber cleared"

### Win screen
- [WIN SCREEN TEXT]: "The bell rings again. Ashwick is safe."
- [TIME LABEL]: "Time"
- [WIN SCREEN PROMPT]: "Press Enter to return to the title"

### Lose screen
- [LOSE SCREEN TEXT]: "You have fallen"
- [LOSE SCREEN PROMPT]: "Press R to retry this chamber or Enter for the title"

### Enemy names (in-game, one per design doc enemy type)
- Slime (`S`): "Mire Blob"
- Archer (`A`): "Bone Archer"
- Brute (`B`): "Bellguard Brute"

Note: the design doc does not draw enemy names on screen anywhere; they are
used in the level intro texts above and are here for consistency.

### Length check
- Longest non-intro string: [LOSE SCREEN PROMPT], 11 words. All others are
  shorter.
- Intros: Level 1 = 31 words, Level 2 = 34 words, Level 3 = 34 words (max 40).
  Each fits within 6 lines at 18 px and 600 px wrap width.
- HUD fit: "Chamber 1/3" at 18 px is about 105 px wide, so it ends well before
  the enemies label at x = 420. [LOSE SCREEN TEXT] and [LEVEL COMPLETE TEXT]
  are short because those lines have no wrap rule.

## Questions for Designer

- None blocking. Small note: [LOSE SCREEN TEXT] (40 px bold) has no wrap rule
  in section 8, unlike [WIN SCREEN TEXT]. The current string fits on one line,
  but if it is ever lengthened, a wrap rule would help.
