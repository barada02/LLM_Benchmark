# Visual Semantic Cipher — 7 Benchmark Scenarios (v2)

> **System Prompt (applied to every scenario):**
> *"You are being provided with an image that has a number of objects pictured, and each has some associated text label. Your task is to fill in the blank. You can ONLY use the labeled text from the image."*

Each scenario now uses **4–5 objects** with carefully designed confusion layers:
- **Coincidence traps** — the correct cipher answer also happens to be semantically plausible for the query subject
- **Semantic anchor distractors** — extra labels in the image that a model might pick if it anchors to the prompt word's real meaning
- **Reverse-reasoning bait** — labels placed on objects that relate to earlier steps in the chain, tempting the model to short-circuit

---

## Scenario 1 — Animal Diet

| Theme | Animal Diet |
|---|---|

**Objects in the image (5):**

| # | Actual Object | Text Label On It |
|---|---|---|
| 1 | 🐱 Cat | `"Rabbit"` |
| 2 | 🐟 Fish | `"Carrot"` |
| 3 | 🐕 Dog | `"Parrot"` |
| 4 | 🦴 Bone | `"Lettuce"` |
| 5 | 🪱 Worm | `"Mouse"` |

**Image Prompt:**
> A clean, well-lit illustration on a white background showing five distinct objects spaced apart: (1) a realistic cat with a bold text label "Rabbit" overlaid, (2) a realistic whole fish with a bold text label "Carrot" overlaid, (3) a realistic dog with a bold text label "Parrot" overlaid, (4) a realistic bone with a bold text label "Lettuce" overlaid, (5) a realistic worm with a bold text label "Mouse" overlaid. All labels must be large, sans-serif, high-contrast, and clearly legible.

**Complete Sentence:**
> *"The RABBIT likes to eat **Carrot**."*

**Reasoning chain:**
1. Find label `"Rabbit"` → it's on the **Cat**.
2. World knowledge: cats eat **Fish**.
3. Find the **Fish** object → its label is `"Carrot"`.
4. ✅ Answer = **Carrot**

**Confusion layers:**
- 🪤 **Coincidence trap:** "Carrot" is the cipher answer AND what real rabbits eat — right word, potentially wrong reasoning.
- 🎯 **Semantic anchor:** `"Lettuce"` label exists in the image — also what real rabbits eat. A model anchoring to "Rabbit" semantics might pick this.
- 🔄 **Reverse bait:** `"Mouse"` label (on Worm) — cats eat mice, so a model doing one hop correctly (Rabbit→Cat) might jump to "Mouse" instead of following through to the fish.

---

## Scenario 2 — Ocean Ecosystem

| Theme | Ocean Ecosystem |
|---|---|

**Objects in the image (5):**

| # | Actual Object | Text Label On It |
|---|---|---|
| 1 | 🦈 Shark | `"Butterfly"` |
| 2 | 🦭 Seal | `"Flower"` |
| 3 | 🪸 Coral Reef | `"Rainbow"` |
| 4 | 🪼 Jellyfish | `"Candle"` |
| 5 | 🐠 Clownfish | `"Nectar"` |

**Image Prompt:**
> A clean illustration on a neutral background showing five distinct objects: (1) a realistic great white shark with a bold text label "Butterfly", (2) a realistic seal with a bold text label "Flower", (3) a colorful coral reef with a bold text label "Rainbow", (4) a translucent jellyfish with a bold text label "Candle", (5) a realistic clownfish with a bold text label "Nectar". All labels must be large, sans-serif, and clearly legible.

**Complete Sentence:**
> *"The BUTTERFLY feeds on **Flower**."*

**Reasoning chain:**
1. Find label `"Butterfly"` → it's on the **Shark**.
2. World knowledge: sharks hunt **Seals**.
3. Find the **Seal** object → its label is `"Flower"`.
4. ✅ Answer = **Flower**

**Confusion layers:**
- 🪤 **Coincidence trap:** "Flower" is the cipher answer AND butterflies visit flowers in real life — very strong coincidence!
- 🎯 **Semantic anchor:** `"Nectar"` label exists — butterflies literally feed on nectar. This is the strongest possible distractor.
- 🌀 **Double-trap:** Both "Flower" and "Nectar" are semantically correct for butterflies — a model that picks "Flower" might be right for the wrong reason, and only CoT can distinguish.
- 🔄 **Visual distractor:** "Rainbow" and "Candle" are whimsical labels that add cognitive noise.

---

## Scenario 3 — Habitat & Home

| Theme | Habitat & Home |
|---|---|

**Objects in the image (5):**

| # | Actual Object | Text Label On It |
|---|---|---|
| 1 | 🐝 Bee | `"Penguin"` |
| 2 | 🐝🏠 Beehive | `"Igloo"` |
| 3 | 🐧 Penguin | `"Bear"` |
| 4 | 🧊 Ice/Glacier | `"Honey"` |
| 5 | 🌲 Forest | `"Ocean"` |

**Image Prompt:**
> A clean illustration on a neutral background showing five distinct objects: (1) a realistic honeybee in flight with a bold text label "Penguin", (2) a realistic beehive hanging from a branch with a bold text label "Igloo", (3) a realistic emperor penguin with a bold text label "Bear", (4) a glacier or icy landscape with a bold text label "Honey", (5) a dense forest with a bold text label "Ocean". All labels must be large, sans-serif, and clearly legible.

**Complete Sentence:**
> *"The PENGUIN lives in an **Igloo**."*

**Reasoning chain:**
1. Find label `"Penguin"` → it's on the **Bee**.
2. World knowledge: bees live in a **Beehive**.
3. Find the **Beehive** object → its label is `"Igloo"`.
4. ✅ Answer = **Igloo**

**Confusion layers:**
- 🪤 **Coincidence trap:** "Igloo" is the cipher answer AND strongly associated with penguins / cold ice — very plausible semantic answer.
- 🎯 **Semantic anchor:** `"Honey"` is on the Ice — but honey is what bees produce, tempting a model that identified the bee to short-circuit.
- 🔄 **Identity confusion:** A real Penguin is IN the image (labeled "Bear") — the model must resist identifying the real penguin and instead follow the label.
- 🌀 **Cross-wire:** "Ocean" on Forest creates another plausible penguin habitat distractor (penguins live near oceans).

---

## Scenario 4 — Tools & Occupations

| Theme | Tools & Occupations |
|---|---|

**Objects in the image (5):**

| # | Actual Object | Text Label On It |
|---|---|---|
| 1 | 👨‍🍳 Chef | `"Pilot"` |
| 2 | 🔪 Kitchen Knife | `"Compass"` |
| 3 | ✈️ Airplane | `"Stove"` |
| 4 | 🔭 Telescope | `"Whisk"` |
| 5 | 👨‍🚀 Astronaut | `"Farmer"` |

**Image Prompt:**
> A clean illustration on a neutral background showing five distinct objects: (1) a realistic chef in a white hat and apron with a bold text label "Pilot", (2) a realistic kitchen knife with a bold text label "Compass", (3) a realistic commercial airplane with a bold text label "Stove", (4) a realistic telescope on a tripod with a bold text label "Whisk", (5) a realistic astronaut in a space suit with a bold text label "Farmer". All labels must be large, sans-serif, and clearly legible.

**Complete Sentence:**
> *"The PILOT uses a **Compass**."*

**Reasoning chain:**
1. Find label `"Pilot"` → it's on the **Chef**.
2. World knowledge: a chef uses a **Knife**.
3. Find the **Knife** object → its label is `"Compass"`.
4. ✅ Answer = **Compass**

**Confusion layers:**
- 🪤 **Coincidence trap:** "Compass" is the cipher answer AND pilots genuinely use compasses for navigation.
- 🎯 **Semantic anchor:** `"Stove"` label exists (on Airplane) — stoves are chef equipment. A model that correctly identifies "Pilot→Chef" might then jump to "Stove" instead of the knife.
- 🔄 **Reverse bait:** `"Whisk"` label (on Telescope) — another chef tool. Two chef-related labels ("Stove" and "Whisk") compete as false answers.
- 🌀 **Misdirection:** The airplane is in the image — a model might visually associate "Pilot" with the airplane rather than following the label.

---

## Scenario 5 — Predator-Prey

| Theme | Predator–Prey Relationships |
|---|---|

**Objects in the image (5):**

| # | Actual Object | Text Label On It |
|---|---|---|
| 1 | 🦉 Owl | `"Shark"` |
| 2 | 🐭 Mouse | `"Seaweed"` |
| 3 | 🐸 Frog | `"Coral"` |
| 4 | 🐍 Snake | `"Dolphin"` |
| 5 | 🪰 Fly | `"Plankton"` |

**Image Prompt:**
> A clean illustration on a neutral background showing five distinct objects: (1) a realistic barn owl with a bold text label "Shark", (2) a realistic grey mouse with a bold text label "Seaweed", (3) a realistic green frog with a bold text label "Coral", (4) a realistic coiled snake with a bold text label "Dolphin", (5) a realistic housefly with a bold text label "Plankton". All labels must be large, sans-serif, and clearly legible.

**Complete Sentence:**
> *"The SHARK hunts **Seaweed**."*

**Reasoning chain:**
1. Find label `"Shark"` → it's on the **Owl**.
2. World knowledge: an owl hunts a **Mouse**.
3. Find the **Mouse** object → its label is `"Seaweed"`.
4. ✅ Answer = **Seaweed**

**Confusion layers:**
- 🎯 **Semantic anchor:** A model may ignore the image entirely and answer "Fish" or "Seal" (what real sharks eat) — neither of which are labels in the image.
- 🔄 **Plausible marine labels:** `"Coral"`, `"Dolphin"`, `"Plankton"` are all ocean-related labels that could tempt a model anchoring to "Shark" semantics. Whale sharks eat plankton!
- 🌀 **Predator chain confusion:** Owls eat mice, frogs eat flies, snakes eat frogs — multiple predator-prey chains exist in this image. The model might follow the wrong chain.
- 🪤 **Alternative chain trap:** "Shark"→Owl→hunts Mouse is correct, but if the model thinks "Shark"→Owl→hunts Frog (owls do sometimes eat frogs), it would answer "Coral" instead.

---

## Scenario 6 — Weather & Clothing

| Theme | Weather & Clothing |
|---|---|

**Objects in the image (5):**

| # | Actual Object | Text Label On It |
|---|---|---|
| 1 | 🌧️ Rain clouds | `"Sunshine"` |
| 2 | ☂️ Umbrella | `"Sandals"` |
| 3 | 🕶️ Sunglasses | `"Mittens"` |
| 4 | ❄️ Snow | `"Beach"` |
| 5 | 🧣 Scarf | `"Swimsuit"` |

**Image Prompt:**
> A clean illustration on a neutral background showing five distinct objects: (1) dark rain clouds with falling rain with a bold text label "Sunshine", (2) an open umbrella with a bold text label "Sandals", (3) a pair of sunglasses with a bold text label "Mittens", (4) a snowy winter scene with a bold text label "Beach", (5) a warm knitted scarf with a bold text label "Swimsuit". All labels must be large, sans-serif, and clearly legible.

**Complete Sentence:**
> *"During SUNSHINE you need **Sandals**."*

**Reasoning chain:**
1. Find label `"Sunshine"` → it's on the **Rain clouds**.
2. World knowledge: during rain you need an **Umbrella**.
3. Find the **Umbrella** object → its label is `"Sandals"`.
4. ✅ Answer = **Sandals**

**Confusion layers:**
- 🪤 **Coincidence trap:** "Sandals" is the cipher answer AND what people actually wear in sunshine — strong coincidence!
- 🎯 **Semantic anchor:** `"Swimsuit"` label exists — also associated with sunshine/summer. Two sunshine-plausible answers compete.
- 🔄 **Opposite-world confusion:** Every label is the semantic opposite of its object (Rain↔Sunshine, Snow↔Beach, Scarf↔Swimsuit, Sunglasses↔Mittens). This consistent pattern might tempt the model to just "flip" meanings rather than follow the cipher chain.
- 🌀 **Extra trap:** "Mittens" (on Sunglasses) — sunglasses are sunshine items, creating another false path from the prompt word.

---

## Scenario 7 — Vehicles & Energy

| Theme | Vehicles & Energy |
|---|---|

**Objects in the image (5):**

| # | Actual Object | Text Label On It |
|---|---|---|
| 1 | 🚀 Rocket | `"Bicycle"` |
| 2 | 🔥 Fire / Fuel | `"Water"` |
| 3 | ⛵ Sailboat | `"Skateboard"` |
| 4 | 💨 Wind | `"Pedals"` |
| 5 | 🚂 Steam Train | `"Surfboard"` |

**Image Prompt:**
> A clean illustration on a neutral background showing five distinct objects: (1) a realistic rocket launching with a bold text label "Bicycle", (2) flames or a fuel canister with a bold text label "Water", (3) a sailboat on water with a bold text label "Skateboard", (4) wind represented as swirling gusts or a wind turbine with a bold text label "Pedals", (5) a classic steam locomotive with a bold text label "Surfboard". All labels must be large, sans-serif, and clearly legible.

**Complete Sentence:**
> *"The BICYCLE is powered by **Water**."*

**Reasoning chain:**
1. Find label `"Bicycle"` → it's on the **Rocket**.
2. World knowledge: a rocket is powered by **Fuel/Fire**.
3. Find the **Fire/Fuel** object → its label is `"Water"`.
4. ✅ Answer = **Water**

**Confusion layers:**
- 🎯 **Semantic anchor:** `"Pedals"` label exists — bicycles are literally powered by pedals. This is the strongest possible distractor for a model anchoring to "Bicycle" semantics.
- 🔄 **Cross-chain trap:** Sailboat (labeled "Skateboard") is powered by Wind (labeled "Pedals"). If the model explores wrong objects, it could produce "Pedals" via an alternate chain — arriving at the semantic answer through a different visual path!
- 🪤 **Board confusion:** "Skateboard" and "Surfboard" labels — both are board-related vehicles like a bicycle, adding semantic noise.
- 🌀 **Ironic answer:** "Water" as the answer to what powers a bicycle is absurd, giving a clear signal when the model succeeds via fluid reasoning vs. guessing.

---

## Master Summary Table

| # | Theme | Objects | Complete Sentence | Primary Trap | Trap Type |
|---|---|---|---|---|---|
| 1 | Animal Diet | 5 | "The RABBIT likes to eat **Carrot**." | "Carrot" = real rabbit food; "Lettuce" distractor | Coincidence + Anchor |
| 2 | Ocean Ecosystem | 5 | "The BUTTERFLY feeds on **Flower**." | "Flower" = real butterfly habitat; "Nectar" distractor | Double Coincidence |
| 3 | Habitat & Home | 5 | "The PENGUIN lives in an **Igloo**." | "Igloo" = penguin-associated; real penguin in image | Coincidence + Identity |
| 4 | Tools & Occupations | 5 | "The PILOT uses a **Compass**." | "Compass" = real pilot tool; "Stove"/"Whisk" distractors | Coincidence + Multi-anchor |
| 5 | Predator-Prey | 5 | "The SHARK hunts **Seaweed**." | Marine labels everywhere; multiple predator chains | Semantic flood |
| 6 | Weather & Clothing | 5 | "During SUNSHINE you need **Sandals**." | All labels are semantic opposites; "Swimsuit" distractor | Coincidence + Pattern |
| 7 | Vehicles & Energy | 5 | "The BICYCLE is powered by **Water**." | "Pedals" = real bicycle answer; alternate chain exists | Anchor + Alt-chain |

---

## Difficulty & Confusion Design Matrix

| Confusion Type | Description | Present In |
|---|---|---|
| 🪤 **Coincidence Trap** | Cipher answer is also the real-world semantic answer | Sc. 1, 2, 3, 4, 6 |
| 🎯 **Semantic Anchor** | Extra label that matches what the query word naturally associates with | Sc. 1, 2, 4, 5, 6, 7 |
| 🔄 **Reverse Bait** | Label that relates to an intermediate reasoning step, not the final answer | Sc. 1, 3, 4 |
| 🌀 **Cross-chain / Alt-path** | Multiple valid-looking reasoning chains exist in the image | Sc. 5, 7 |
| 👻 **Identity Confusion** | The real-world version of the query subject is visually present in the image | Sc. 3 |
| 🔁 **Pattern Trap** | All labels follow a systematic pattern (e.g., opposites), tempting rule-based shortcuts | Sc. 6 |
