# Storyboard authoring — The Remains of the Day (Kazuo Ishiguro) · Vox engine

Vox = photoreal Flux stills + kinetic type. For EVERY beat decide what a viewer with the SOUND OFF
must see. Each image costs money and a wrong one is worse than none. ENGLISH only.
Book context: `books/the-remains-of-the-day/story-bible.json` — world/era: 1923–1956.

## Output — one object per beat in your chunk, same order, same `i`
```json
{ "i": 12,
  "design": {
    "type": "statement|imagefocus|list|quote|stat|compare|checklist|polaroid|chart|timeline|question|punchline|place|document|map|flow",
    "kicker": "2-4 word ALL-CAPS tag or ''",
    "emphasis": ["1-3 SHORT ALL-CAPS specific words from THIS beat: names, places, numbers"],
    "items": [],                                     // list/checklist only: 2-4 SHORT ALL-CAPS items
    "image": null | { "subject": "a described photograph", "style": "cutout|card" },
    "compare": null | { "left": {"label","subject"}, "right": {"label","subject"} },
    "place": null | "<a story-bible place id: library | great-hall | staircase | dining-room | smoking-room | pantry | kenton-parlour | father-attic | lawn-summerhouse | salisbury-guesthouse | country-road | mortimers-pond | taunton-tearoom | moscombe-cottage | bus-stop | weymouth-pier>",   // where the beat stands
    "storyboard": { "claim": "...", "concreteVisual": "the picture as DRAWN (or what the text card shows)", "onScreenText": "the words on screen, or "none"",
                    "relationToPrevious": "...", "addedInformation": "..." } } }
// all five storyboard fields are REQUIRED on every beat, written from the narration — never a copy of another field
```

## The image test (most important)
`image.subject` is a DESCRIBED PHOTOGRAPH — who, doing what, where, when — never a keyword list
("heart, manuscript, 1985" is forbidden). A muted viewer must guess the sentence from it. Reuse a
character's look VERBATIM so the same person recurs:
- Stevens: a tall upright English butler with neatly combed dark hair and a composed blank face, in a black tailcoat and wing collar
- Miss Kenton: a slim upright English housekeeper with dark brown hair pinned up, in a plain dark dress with a white collar and a ring of keys
- Lord Darlington: a tall slender stooping English lord in his fifties with entirely grey hair and a long gentle face, in a dark suit
- William Stevens: a stooped English under-butler aged seventy-two with a craggy lined face and thin white hair, in an old black tailcoat
- Mr Farraday: a relaxed American gentleman in his forties with short neat hair and an easy smile, in a light 1950s sports jacket
- Mr Lewis: a stocky American senator in his fifties with slicked hair, in black evening dress
- Monsieur Dupont: an elderly bald bearded French statesman in black evening dress, wincing on bandaged feet
- Reginald Cardinal: a young English journalist with round spectacles and untidy fair hair, in a rumpled tweed suit, clutching a leather attaché case
- Ruth: a young English housemaid with dark hair under a white cap, in a black dress and white apron
- Sarah: a young English housemaid with light brown hair under a white cap, in a black dress and white apron
- Mrs Wakefield: an elegant American woman in her fifties with set grey hair, in a tailored 1950s suit and pearls
- Dr Meredith: an English country doctor in his sixties with a grey moustache, in a dark three-piece suit, holding a leather bag
- Mrs Mortimer: a stout red-cheeked English cook in her fifties in a grease-stained white apron
- Lord Halifax: a very tall thin bald English statesman with a long solemn face, in a dark formal suit
- Ribbentrop: a German diplomat in his forties with slicked-back grey-blond hair and a cold face, in a double-breasted dark suit
- Sir Oswald Mosley: an English politician in his thirties with dark slicked hair and a thin moustache, in a black shirt
- the man at Mortimer's Pond: an English working man in his fifties with a weathered face, flat cap, rolled shirtsleeves and braces
- Harry Smith: a small intense middle-aged English villager with a furrowed brow, in a worn tweed jacket
- the Moscombe villagers: a group of Devon villagers in plain worn 1950s clothes
- the stranger on the pier: a retired English footman in his late sixties with a kindly round face, flat cap and old overcoat
Keep the era right (no anachronisms). Flux drops gore, children in danger and war violence
(CONTENT_FILTERED) — soften to aftermath, symbol or place. No text inside images.
## Coverage — a muted viewer needs a picture most of the time
Give 70-85% of beats an image. The mute-test bar (image ADDS on >= 60% of ALL frames) cannot
be met otherwise: All the Light had images on 44% of its screen time and failed on text-only frames
while its images scored 14/15. An idea with no photograph still has a place, a person or an object
that carries it (the reader at a desk, the ruined street, the radio). `statement` with image null
only for pure banter or when every picture would mislead.
ONLY `imagefocus`, `polaroid`, `compare` and `duo` put a picture on screen. An image on any other
type (list, question, place, quote, stat, punchline, timeline…) is never shown — the planner turns such
a beat into imagefocus. Keep 15-30% of beats as those text archetypes WITHOUT an image where the shape
is the point (a real question, a real list, a real quotation): 40 minutes of one layout loses viewers.

## Where it happens — the book's own places (2026-11-23)
Every Vox film used to stand on the same paper. Now the book's places (story bible: `library` — the Darlington Hall library: tall bookshelves, a wooden step; `great-hall` — the stone great hall of an English country house, a vast emp; `staircase` — the grand oak staircase of Darlington Hall at night, lamplig; `dining-room` — a long candlelit banquet table of the 1920s with white linen; `smoking-room` — a wood-panelled smoking room with leather armchairs and a th; `pantry` — the butler's pantry: a small austere room, a single lamp, a ; `kenton-parlour` — the housekeeper's parlour: a small plain room with a window,; `father-attic` — a bare attic servant's room with an iron bed and an oil lamp; `lawn-summerhouse` — a wide English lawn leading to a summerhouse, four stone fla; `salisbury-guesthouse` — a modest 1950s guest-house room in Salisbury, morning light ; `country-road` — a narrow English West Country lane in July 1956, hedgerows a; `mortimers-pond` — a quiet rural pond in Dorset with reeds and trees, a 1950s F; `taunton-tearoom` — a quiet 1950s tea room in Taunton with lace curtains and sma; `moscombe-cottage` — a crowded low-beamed Devon cottage kitchen at night, an oil ; `bus-stop` — a country bus stop in the rain in 1956, a wooden shelter, we; `weymouth-pier` — Weymouth pier at dusk in 1956, wooden benches, strings of co)
are drawn behind the beats. Write `"place": "<id>"` on a beat whenever the narration goes there; a beat without one
stays where the film last was. Open every PART of the film somewhere else than the part before, so a viewer jumping
through the film lands in different places. A text card then stands IN the book's place, not on blank paper.

## Output
Return ONLY a JSON array for your chunk. Validate it parses and matches every `i`.
