# Character prompts

Source: [`canon/01_bible_addendum.md`](../canon/01_bible_addendum.md) §2. If the two ever differ, the canon wins: fix this file.

**Rule:** copy the LOCK word for word. Never paraphrase it, never drop a detail.

## Step 1 — Reference sheets (make these first, once)

Generate one sheet per character, pick the best, keep it in `references/` (not in this repo if the files are large), and feed it as an image reference to every later generation.

Reference sheet pattern:

```
character reference sheet of [LOCK], three views: front, side profile, back, full body, neutral standing pose, plain light grey background, even studio lighting, consistent proportions, highly detailed, realistic fantasy, Disney-level expressive face, no text, no labels
```

Add a second sheet for faces:

```
expression sheet of [LOCK], six head close-ups: neutral, smiling, angry, surprised, sad, determined, plain light grey background, even studio lighting, no text, no labels
```

## Step 2 — LOCK prompts

### KAEL
```
Kael, 18-year-old young man, lean athletic build, light tan skin with faint soot marks, messy jet-black hair, bright blue eyes, small thin scar above his left eyebrow, brown leather tunic, leather bracers, dark blue hooded cloak, brown leather boots, old bronze round pendant with a cracked glowing cyan crystal at its center and seven tiny symbols engraved around its rim
```
Gift in use: add `his eyes and pendant glowing cyan, floating luminous blue particles around him`.

### NYX
Base:
```
Nyx, small black dragon, sleek black scales with deep blue iridescent reflections, glowing bright blue eyes, two short curved horns swept back, thin glowing cyan lines along the wing membranes, expressive cute face, long tail with a small leaf-shaped tip
```
Add the size for the episode range:

| Episodes | Add |
|---|---|
| S01E10 – S01E30 | `hatchling the size of a cat, perched on Kael's shoulder` |
| S01E31 – S02E08 | `young dragon the size of a large wolf` |
| S02E09 – S02E39 | `adult dragon the size of a large horse, eight-meter wingspan, rideable` |
| S02E40 | `huge majestic dragon, King of the Dragons, faint cyan crown-like glow on his horns` |

Egg (before hatching):
```
a dragon egg made of black stone-like shell with thin glowing cyan cracks, faint blue light pulsing from inside
```

### LYRA
```
Lyra, 18-year-old princess, warm sun-kissed skin, long wavy golden hair in a single side braid, amber-gold eyes, elegant white and gold light armor with a sun emblem on the chest plate, short white cape with golden trim, slender silver sword with a sun-shaped guard
```
Magic in use: `warm golden light pouring from her hands, her eyes glowing gold`.

### ELIA
```
Elia, 18-year-old girl, fair skin with freckles, short copper-red bob haircut, bright green eyes, round brass-rimmed glasses, plum-purple mage robe with many small pouches, leather satchel overflowing with old books, ink stains on her fingers
```
Magic in use: `books and objects floating around her with a soft violet-pink glowing outline`.

### DARIUS
```
Darius, 19-year-old knight, tall and very broad-shouldered, dark brown skin, short black hair shaved on the sides, brown eyes, strong jaw, polished steel armor with a royal blue and gold Solaria tabard, large round steel shield and heavy broadsword
```
Magic in use: `silver steel sheen spreading across his skin and armor`.

### MORDRAK
```
Mordrak, towering figure over seven feet tall, massive jagged black armor with cracks leaking violet light, tall horned helmet hiding most of his face, only two burning violet eyes visible, tattered black cape that dissolves into smoke, gauntleted hands crackling with violet and crimson corrupted energy
```
Season 1 (sealed): add `chained by glowing blue runic seals in a dark throne hall, mostly in shadow, only his eyes and hands lit`.

### THE FOUR GENERALS

**IGNOR**
```
Ignor, huge muscular warrior, dark grey skin with glowing lava cracks, beard made of living flames, black and molten-orange armor, giant flaming battle axe, faint violet corrupted glow in his eyes
```

**CRYOS**
```
Cryos, tall gaunt figure, pale blue skin, long white hair, crown of jagged ice spikes, frost-covered silver armor, long ice spear, cold mist around his feet, faint violet corrupted glow in his eyes
```

**VESPERA**
```
Vespera, slender elegant woman, long black hair, silver mask covering the left half of her face, black and violet hooded armored gown, shadow tendrils curling from her cloak, twin curved daggers
```

**SKARN**
```
Skarn, giant hulking humanoid made of grey rock, moss in the cracks, glowing violet eyes, massive stone fists
```

### SECONDARY

**MASTER TORVIN**
```
Master Torvin, old dwarf blacksmith, long braided white beard, bald head, burn-scarred forearms, heavy leather apron, kind eyes
```

**KING ALDRIC**
```
King Aldric of Solaria, middle-aged king, golden crown, short greying blond beard, white and gold royal robes, stern face
```

**ELDER MAREN** — Keeper of the Crystal (Emberfall)
```
Elder Maren, elderly woman, long silver hair in a single braid, deep-set grey eyes, weathered tan skin, long dark red ceremonial robe embroidered with golden flame patterns, carved wooden staff topped with a small clear crystal
```

**EMBERFALL VILLAGERS** (crowd)
```
villagers of Emberfall, men and women of all ages in simple wool and leather clothes, soot-stained aprons, a few blacksmiths
```

## Variants

**KAEL — pendant hidden** (S01E01 and any scene where the pendant must stay unseen). Same LOCK, pendant replaced by its cord:
```
Kael, 18-year-old young man, lean athletic build, light tan skin with faint soot marks, messy jet-black hair, bright blue eyes, small thin scar above his left eyebrow, brown leather tunic, leather bracers, dark blue hooded cloak, brown leather boots, a thin leather cord around his neck disappearing under his tunic
```
When the hidden pendant glows: add `a faint cyan glow shining through the leather of his tunic at his chest`.

## Creatures and objects

**THE ANCIENT DRAGON** (Season 1: never fully shown)
```
colossal ancient dragon asleep inside a giant translucent crystal, only the outline of its huge horned head visible in the darkness, dark bronze scales
```
Eye close-up:
```
enormous reptilian eye with a glowing golden iris and a vertical slit pupil, dark bronze scales around it, reflecting pulsing cyan light
```

**THE AETHER CRYSTAL** (Awakening Ceremony)
```
the Aether Crystal, a tall clear crystal obelisk about two meters high standing on a round carved stone pedestal, soft white inner glow
```
Element colors when touched: fire `red`, light `gold`, nature `green`, ice `ice blue`, lightning `white-blue`, water `deep blue`, shadow `violet`.

## Group shots

AI tools mix up characters in group shots. Limit to **two characters per shot** when possible, describe each with its LOCK, and place them explicitly: `on the left: [LOCK A]; on the right: [LOCK B]`.
