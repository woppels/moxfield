===accordion
===panel: Core Combos

**Tecton, Malignant Ruin — 90 active C configurations and 8 active T configurations (98 total).**

- 91 conditionally repeatable configurations; 7 finite sequences.
- 77 retained catalog entries + 21 recycler/reducer configurations (C137–C157).
- 30 alternate Gravecrawler assembly routes are documented separately in [appendix.md](appendix.md). They are not counted as core combos.
- Baseline: December 22 list with Grim Tutor replaced by Hoarding Broodlord and Clock of Omens replaced by Canoptek Scarab Swarm. Walking Ballista, Dark Confidant and Ripples of Undeath remain. Tecton is commander.
- Active means the named cards are in this deck, with the listed conditions. The retained entries are inherited from the supplied catalog; this is a delta audit, not a new complete Oracle certification or an exhaustive search.

**Important commander constraint:** Tecton's sacrifice-triggered draw is mandatory for every other permanent sacrificed, including Treasures and tokens. Ordinary C loops are evaluated without Tecton on the battlefield unless otherwise specified. If Tecton is present, repeated draws are library-limited unless each draw is safely handled. Out of the Tombs returns a creature instead of an empty-library draw and causes a game loss if no creature is available; it can also interfere with artifact recursion targets. T loops explicitly use the replacement engine. Do not assume Skullclamp's two draws or additional triggers are automatically funded. Repeated creature entries are not repeated casts. The Tecton configurations use preview card text and are contingent on its release/legality or Rule 0 permission.

Existing C and T IDs remain stable. Four HB assembly routes are documented separately; 102 total active core/assembly entries. Historical archive: [archived-combos.md](archived-combos.md). New C IDs map to N001–N021 from the previous audit. Historical family notes (F01–F24) are in the appendix and do not supersede current prerequisites.

<a id="c001"></a>
===accordion
===panel: C001: Gravecrawler + Phyrexian Altar

[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Phyrexian Altar]]

Prerequisites:
- Gravecrawler and Phyrexian Altar on the battlefield.
- You control an additional Zombie.

Steps:
1. Sacrifice Gravecrawler to Phyrexian Altar.
2. Resolve the relevant triggers and obtain [[symbol:b]] from Phyrexian Altar. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Additional Zombie required. Net zero mana; repeatable creature deaths/casts. No artifact event intrinsically, so Ultron alone does not make this line lethal.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion

<a id="c002"></a>
===accordion
===panel: C002: Sensei's Divining Top + Aetherflux Reservoir + Bolas's Citadel

[[symbol:b]]

Cards Required:
- [[Sensei's Divining Top]]
- [[Aetherflux Reservoir]]
- [[Bolas's Citadel]]

Prerequisites:
- All permanents on the battlefield.
- Your life total is at least 2.
- Your library is nonempty. Stop before an attempted draw from an empty library.

Steps:
1. With at least one card left in your library, tap Top to draw a card, then put Top on top of your library.
2. Cast Top from your library, paying 1 life through Bolas's Citadel.
3. Resolve all entry/cast payoffs. Fleshraker deals one damage for the Spawn and one for Top entering. Reservoir gains life according to the spell count if present.
4. Repeat only while library cards remain. With Reservoir, pay 50 life for each desired damage activation while retaining enough life to survive. This line is finite without an added replenishment/replacement effect.

Results:
- Finite repeated card access / resource conversion as described in the steps.
- Not an unbounded loop: library or graveyard fuel is consumed.
- Finite direct damage or Reservoir lethal potential, subject to remaining resources.

Classification: Finite sequence.

Audit Notes:
- Finite: nonempty library, life >= 2. N <= starting library size; net life formula and Reservoir damage budget are in F02.

===endpanel
===endaccordion

<a id="c003"></a>
===accordion
===panel: C003: Warren Soultrader + Aetherflux Reservoir + Gravecrawler

[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Aetherflux Reservoir]]
- [[Gravecrawler]]

Prerequisites:
- All permanents on the battlefield.
- Your life total is at least 2.

Steps:
1. Sacrifice Gravecrawler to Warren Soultrader by paying 1 life.
2. Resolve the relevant triggers and obtain a Treasure from Warren Soultrader. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Life >= 2; Warren is the other Zombie. Reservoir life gain grows on every cast; directly lethal through Reservoir.

===endpanel
===endaccordion

<a id="c004"></a>
===accordion
===panel: C004: Gravecrawler + Pitiless Plunderer + Altar of Dementia

[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]

Prerequisites:
- Pitiless Plunderer and Altar of Dementia on the battlefield.
- You control another Zombie.
- Gravecrawler is on the battlefield, or [[symbol:b]] is available for its first graveyard cast.

Steps:
1. Sacrifice Gravecrawler to Altar of Dementia.
2. Resolve the relevant triggers and obtain a Treasure from Pitiless Plunderer. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Repeatable mill; actual cards milled are library-bounded, and emptying a library is not by itself immediate elimination.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Start Gravecrawler on battlefield, or pay initial [[symbol:b]] to cast from graveyard. Additional Zombie required. Treasure pays each recast; net zero.

===endpanel
===endaccordion

<a id="c005"></a>
===accordion
===panel: C005: The Ghoul, Gunslinger + Gravecrawler + Altar of Dementia

[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Altar of Dementia]]

Prerequisites:
- All permanents on the battlefield.

Steps:
1. Sacrifice Gravecrawler to Altar of Dementia.
2. Resolve the relevant triggers and obtain a Treasure from The Ghoul, Gunslinger, targeting yourself. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Repeatable mill; actual cards milled are library-bounded, and emptying a library is not by itself immediate elimination.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- The Ghoul supplies the additional Zombie; target yourself for its Treasure. Accumulate two rad counters per loop. Avoid taking a later rad upkeep if it would be dangerous; win first.

===endpanel
===endaccordion

<a id="c006"></a>
===accordion
===panel: C006: Pitiless Plunderer + Altar of Dementia + Stridehangar Automaton

[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]
- [[Stridehangar Automaton]]

Prerequisites:
- All permanents on the battlefield.
- You control another creature.

Steps:
1. Sacrifice an extra suitable creature to Altar of Dementia.
2. Pitiless Plunderer creates a Treasure. Stridehangar replaces that event with a Treasure plus a Thopter; the Thopter is 2/2 with its anthem.
3. Resolve the outlet ability and any Station untap triggers. Sacrifice the replacement Thopter through the same outlet.
4. Repeat. Keep Plunderer, Stridehangar and any creature outlet alive. Retain Treasures or sacrifice them for colored mana; do not count a spent Treasure twice.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Repeatable mill; actual cards milled are library-bounded, and emptying a library is not by itself immediate elimination.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra starter creature; artifact creature for Ravager/KCI/Grinding. Keep Plunderer, Stridehangar and any creature outlet alive. Treasures accumulate; outlet outputs are in F03.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion

<a id="c007"></a>
===accordion
===panel: C007: Pitiless Plunderer + Stridehangar Automaton + Arcbound Ravager

[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Arcbound Ravager]]

Prerequisites:
- All permanents on the battlefield.
- You control another artifact creature.

Steps:
1. Sacrifice an extra suitable creature to Arcbound Ravager.
2. Pitiless Plunderer creates a Treasure. Stridehangar replaces that event with a Treasure plus a Thopter; the Thopter is 2/2 with its anthem.
3. Resolve the outlet ability and any Station untap triggers. Sacrifice the replacement Thopter through the same outlet.
4. Repeat. Keep Plunderer, Stridehangar and any creature outlet alive. Retain Treasures or sacrifice them for colored mana; do not count a spent Treasure twice.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily many +1/+1 counters on the surviving counter source.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra starter creature; artifact creature for Ravager/KCI/Grinding. Keep Plunderer, Stridehangar and any creature outlet alive. Treasures accumulate; outlet outputs are in F03.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion

<a id="c009"></a>
===accordion
===panel: C009: Gravecrawler + Pitiless Plunderer + Ashnod's Altar

[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Ashnod's Altar]]

Prerequisites:
- All permanents on the battlefield.
- You control an additional Zombie.

Steps:
1. Sacrifice Gravecrawler to Ashnod's Altar.
2. Resolve the relevant triggers and obtain a Treasure from Pitiless Plunderer. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Additional Zombie required; net two colorless per Gravecrawler recast after spending Treasure for [[symbol:b]].

===endpanel
===endaccordion

<a id="c010"></a>
===accordion
===panel: C010: The Ghoul, Gunslinger + Gravecrawler + Ashnod's Altar

[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Ashnod's Altar]]

Prerequisites:
- All permanents on the battlefield.

Steps:
1. Sacrifice Gravecrawler to Ashnod's Altar.
2. Resolve the relevant triggers and obtain a Treasure from The Ghoul, Gunslinger, targeting yourself. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- The Ghoul supplies Zombie and Treasure. Net two colorless; two rad counters per loop targeting yourself.

===endpanel
===endaccordion

<a id="c011"></a>
===accordion
===panel: C011: Imotekh the Stormlord + Nim Deathmantle + Ashnod's Altar

[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Nim Deathmantle]]
- [[Ashnod's Altar]]

Prerequisites:
- All permanents on the battlefield.
- You control at least one nontoken artifact creature.
- [[symbol:2]] available

Steps:
1. Sacrifice another nontoken artifact creature to Ashnod's Altar, adding [[symbol:c]][[symbol:c]].
2. Pay [[symbol:4]] as Nim Deathmantle's trigger resolves, using the initial [[symbol:2]] buffer for the first return. Return the body and attach Deathmantle.
3. Imotekh triggers because an artifact card left your graveyard; create two Necrons.
4. Sacrifice one Necron to Ashnod's Altar for [[symbol:c]][[symbol:c]], then repeat the body sacrifice and return. Retain the other Necron, or sacrifice both for surplus mana. Preserve Imotekh.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Additional nontoken artifact body and initial [[symbol:2]]. Preserve Imotekh. Retain one Necron per neutral cycle, or sacrifice both for net two mana.

===endpanel
===endaccordion

<a id="c012"></a>
===accordion
===panel: C012: Nim Deathmantle + Ashnod's Altar + Marionette Apprentice

[[symbol:b]]

Cards Required:
- [[Nim Deathmantle]]
- [[Ashnod's Altar]]
- [[Marionette Apprentice]]

Prerequisites:
- All three named permanents are on the battlefield.
- You control a Servo created by Apprentice’s fabricate ability. Choose the Servo mode each time Apprentice returns.
- No additional mana is needed once the Servo is present.

Steps:
1. Sacrifice the Servo to Ashnod’s Altar, adding [[symbol:c]][[symbol:c]]. Apprentice triggers; each opponent loses 1 life.
2. Sacrifice Apprentice to Ashnod’s Altar, adding another [[symbol:c]][[symbol:c]]. Nim Deathmantle triggers.
3. Pay [[symbol:4]] as Deathmantle’s trigger resolves, returning Apprentice and attaching Deathmantle to it.
4. Resolve fabricate 1, choosing a Servo rather than a +1/+1 counter.
5. Repeat from step 1. Each cycle restores Apprentice plus Servo and drains every opponent.

Results:
- Arbitrarily many creature deaths, sacrifices, entries and artifact-token deaths.
- Lethal life loss to each opponent.
- Mana-neutral: four generated and four spent per cycle.

Classification: Unbounded resource loop.

Audit Notes:
- Restored from Archive for the Bowmasters → Apprentice swap. C013 is now archived.
- Apprentice does not trigger for its own death; the Servo death supplies the guaranteed drain.
- This is not a KCI substitution: Apprentice is not an artifact and cannot ordinarily be sacrificed to KCI.

===endpanel
===endaccordion

<a id="c014"></a>
===accordion
===panel: C014: Ultron the Annihilator + Nim Deathmantle + Ashnod's Altar

[[symbol:b]]

Cards Required:
- [[Ultron the Annihilator]]
- [[Nim Deathmantle]]
- [[Ashnod's Altar]]

Prerequisites:
- All permanents on the battlefield.
- Ultron the Annihilator has created a 2/2 Robot Villain artifact creature token.

Steps:
1. Sacrifice the Robot to Ashnod's Altar for [[symbol:2]] while Ultron is present; resolve its drain.
2. Sacrifice Ultron to Ashnod's Altar for [[symbol:2]], leaving it in the graveyard.
3. Pay [[symbol:4]] to Deathmantle, return Ultron, attach Deathmantle, then resolve its ETB to create the replacement Robot.
4. Repeat; two sacrifices exactly fund each return.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- A Robot already present; leave Ultron in graveyard for Deathmantle. Two sacrifices fund [[symbol:4]]; neutral and directly lethal.

===endpanel
===endaccordion

<a id="c015"></a>
===accordion
===panel: C015: Out of the Tombs + Skullclamp + Ashnod's Altar

[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Ashnod's Altar]]

Prerequisites:
- All permanents on the battlefield.
- Your library is empty.
- You control two suitable nontoken creatures that can be sacrificed.
- [[symbol:1]] available for the initial Skullclamp equip.
- Use recyclable bodies that survive Skullclamp unless the entry explicitly uses a 1-toughness auto-dying carrier.

Steps:
1. Pay [[symbol:1]] to equip Skullclamp to a recyclable body that survives its -1 toughness.
2. Sacrifice BOTH recyclable bodies to Ashnod's Altar before Clamp's draw trigger resolves.
3. Resolve resource triggers first, then resolve Clamp. Out of the Tombs replaces its two draws separately by returning both creature cards. Do not remove those cards with another recursion trigger first.
4. Spend one generated mana or Treasure on the next equip and repeat. Both bodies must return each cycle.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Empty library; two other recyclable nontoken bodies surviving Clamp (both artifacts for KCI), [[symbol:1]] equip seed. Four generated minus one equip = net three colorless.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion

<a id="c016"></a>
===accordion
===panel: C016: Pitiless Plunderer + Ashnod's Altar + Stridehangar Automaton

[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Ashnod's Altar]]
- [[Stridehangar Automaton]]

Prerequisites:
- All permanents on the battlefield.
- You control another creature.

Steps:
1. Sacrifice an extra suitable creature to Ashnod's Altar.
2. Pitiless Plunderer creates a Treasure. Stridehangar replaces that event with a Treasure plus a Thopter; the Thopter is 2/2 with its anthem.
3. Resolve the outlet ability and any Station untap triggers. Sacrifice the replacement Thopter through the same outlet.
4. Repeat. Keep Plunderer, Stridehangar and any creature outlet alive. Retain Treasures or sacrifice them for colored mana; do not count a spent Treasure twice.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra starter creature; artifact creature for Ravager/KCI/Grinding. Keep Plunderer, Stridehangar and any creature outlet alive. Treasures accumulate; outlet outputs are in F03.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion

<a id="c017"></a>
===accordion
===panel: C017: The Ooze + Stridehangar Automaton + Ashnod's Altar

[[symbol:c]]

Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Ashnod's Altar]]

Prerequisites:
- All permanents on the battlefield.
- You control another creature with at least one +1/+1 counter on it.
- [[symbol:1]] available.

Steps:
1. Sacrifice the extra countered body to Ashnod's Altar. Ooze creates a Mutagen; Stridehangar adds a Thopter.
2. During your main phase with an empty stack, spend [[symbol:1]], tap and sacrifice Mutagen to put a +1/+1 counter on the Thopter.
3. Sacrifice that countered Thopter to Ashnod's Altar, creating the replacement Mutagen and Thopter through Ooze and Stridehangar.
4. Repeat the counter transfer and sacrifice. Each Mutagen activation must wait for an empty stack.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra countered creature (artifact for KCI), your main phase/empty stack for Mutagen. Generate two, spend one per repeated countered-body death: net one colorless.

===endpanel
===endaccordion

<a id="c018"></a>
===accordion
===panel: C018: Gravecrawler + Pitiless Plunderer + Blasting Station

[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Blasting Station]]

Prerequisites:
- Pitiless Plunderer and Blasting Station on the battlefield.
- You control another Zombie.
- Gravecrawler is on the battlefield, or [[symbol:b]] is available for its first graveyard cast.

Steps:
1. Sacrifice Gravecrawler to Blasting Station.
2. Resolve the relevant triggers and obtain a Treasure from Pitiless Plunderer. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Start Gravecrawler on battlefield, or pay initial [[symbol:b]] to cast from graveyard. Additional Zombie required. Treasure pays each recast; net zero.

===endpanel
===endaccordion

<a id="c019"></a>
===accordion
===panel: C019: The Ghoul, Gunslinger + Gravecrawler + Blasting Station

[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Blasting Station]]

Prerequisites:
- All permanents on the battlefield.

Steps:
1. Sacrifice Gravecrawler to Blasting Station.
2. Resolve the relevant triggers and obtain a Treasure from The Ghoul, Gunslinger, targeting yourself. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- The Ghoul supplies the additional Zombie; target yourself for its Treasure. Accumulate two rad counters per loop. Avoid taking a later rad upkeep if it would be dangerous; win first.

===endpanel
===endaccordion

<a id="c020"></a>
===accordion
===panel: C020: Pitiless Plunderer + Blasting Station + Stridehangar Automaton

[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Blasting Station]]
- [[Stridehangar Automaton]]

Prerequisites:
- All permanents on the battlefield.
- You control another creature.

Steps:
1. Sacrifice an extra suitable creature to Blasting Station.
2. Pitiless Plunderer creates a Treasure. Stridehangar replaces that event with a Treasure plus a Thopter; the Thopter is 2/2 with its anthem.
3. Resolve the outlet ability and any Station untap triggers. Sacrifice the replacement Thopter through the same outlet.
4. Repeat. Keep Plunderer, Stridehangar and any creature outlet alive. Retain Treasures or sacrifice them for colored mana; do not count a spent Treasure twice.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Direct lethal damage or life loss through the named payoff.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra starter creature; artifact creature for Ravager/KCI/Grinding. Keep Plunderer, Stridehangar and any creature outlet alive. Treasures accumulate; outlet outputs are in F03.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion

<a id="c021"></a>
===accordion
===panel: C021: Gravecrawler + Pitiless Plunderer + Carrion Feeder

[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Carrion Feeder]]

Prerequisites:
- Pitiless Plunderer and Carrion Feeder on the battlefield.
- Gravecrawler is on the battlefield, or [[symbol:b]] is available for its first graveyard cast.
- Carrion Feeder supplies the additional Zombie needed for Gravecrawler.

Steps:
1. Sacrifice Gravecrawler to Carrion Feeder.
2. Resolve the relevant triggers and obtain a Treasure from Pitiless Plunderer. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Arbitrarily many +1/+1 counters on the surviving counter source.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Carrion Feeder itself supplies the additional Zombie; no third Zombie is required. Treasure pays recasts; net zero mana.

===endpanel
===endaccordion

<a id="c022"></a>
===accordion
===panel: C022: The Ghoul, Gunslinger + Gravecrawler + Carrion Feeder

[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Carrion Feeder]]

Prerequisites:
- All permanents on the battlefield.

Steps:
1. Sacrifice Gravecrawler to Carrion Feeder.
2. Resolve the relevant triggers and obtain a Treasure from The Ghoul, Gunslinger, targeting yourself. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Arbitrarily many +1/+1 counters on the surviving counter source.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- The Ghoul supplies the additional Zombie; target yourself for its Treasure. Accumulate two rad counters per loop. Avoid taking a later rad upkeep if it would be dangerous; win first.

===endpanel
===endaccordion

<a id="c023"></a>
===accordion
===panel: C023: Pitiless Plunderer + Stridehangar Automaton + Carrion Feeder

[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Carrion Feeder]]

Prerequisites:
- All permanents on the battlefield.
- You control another creature.

Steps:
1. Sacrifice an extra suitable creature to Carrion Feeder.
2. Pitiless Plunderer creates a Treasure. Stridehangar replaces that event with a Treasure plus a Thopter; the Thopter is 2/2 with its anthem.
3. Resolve the outlet ability and any Station untap triggers. Sacrifice the replacement Thopter through the same outlet.
4. Repeat. Keep Plunderer, Stridehangar and any creature outlet alive. Retain Treasures or sacrifice them for colored mana; do not count a spent Treasure twice.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily many +1/+1 counters on the surviving counter source.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra starter creature; artifact creature for Ravager/KCI/Grinding. Keep Plunderer, Stridehangar and any creature outlet alive. Treasures accumulate; outlet outputs are in F03.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion



<a id="c027"></a>
===accordion
===panel: C027: Sensei's Divining Top + Mystic Forge + Cloud Key

[[symbol:c]]

Cards Required:
- [[Sensei's Divining Top]]
- [[Mystic Forge]]
- [[Cloud Key]]

Prerequisites:
- All permanents on the battlefield (Cloud Key with "Artifact" chosen).
- Your library is nonempty. Stop before an attempted draw from an empty library.

Steps:
1. With at least one card left in your library, tap Top to draw a card, then put Top on top of your library.
2. Cast Top from your library, paying [[symbol:0]] through Mystic Forge and the cost reducer.
3. Resolve all entry/cast payoffs. Fleshraker deals one damage for the Spawn and one for Top entering. Reservoir gains life according to the spell count if present.
4. Repeat only while library cards remain. With Reservoir, pay 50 life for each desired damage activation while retaining enough life to survive. This line is finite without an added replenishment/replacement effect.

Results:
- Finite repeated card access / resource conversion as described in the steps.
- Not an unbounded loop: library or graveyard fuel is consumed.

Classification: Finite sequence.

Audit Notes:
- Finite: Key names Artifact; library nonempty. Zero recast cost, but each cycle draws one real card.

===endpanel
===endaccordion

<a id="c030"></a>
===accordion
===panel: C030: Sensei's Divining Top + Foundry Inspector + Mystic Forge

[[symbol:c]]

Cards Required:
- [[Sensei's Divining Top]]
- [[Foundry Inspector]]
- [[Mystic Forge]]

Prerequisites:
- All permanents on the battlefield.
- Your library is nonempty. Stop before an attempted draw from an empty library.

Steps:
1. With at least one card left in your library, tap Top to draw a card, then put Top on top of your library.
2. Cast Top from your library, paying [[symbol:0]] through Mystic Forge and the cost reducer.
3. Resolve all entry/cast payoffs. Fleshraker deals one damage for the Spawn and one for Top entering. Reservoir gains life according to the spell count if present.
4. Repeat only while library cards remain. With Reservoir, pay 50 life for each desired damage activation while retaining enough life to survive. This line is finite without an added replenishment/replacement effect.

Results:
- Finite repeated card access / resource conversion as described in the steps.
- Not an unbounded loop: library or graveyard fuel is consumed.

Classification: Finite sequence.

Audit Notes:
- Finite: Inspector makes Top free; library nonempty. Drawing a finite library prevents an unbounded loop.

===endpanel
===endaccordion

<a id="c031"></a>
===accordion
===panel: C031: Sensei's Divining Top + Glaring Fleshraker + Mystic Forge

[[symbol:c]]

Cards Required:
- [[Sensei's Divining Top]]
- [[Glaring Fleshraker]]
- [[Mystic Forge]]

Prerequisites:
- All permanents on the battlefield.
- [[symbol:1]] available
- Your library is nonempty. Stop before an attempted draw from an empty library.

Steps:
1. With at least one card left in your library, tap Top to draw a card, then put Top on top of your library.
2. Cast Top from your library, paying [[symbol:1]]; Fleshraker creates a Spawn, which you sacrifice for [[symbol:c]] to pay for the NEXT Top cast.
3. Resolve all entry/cast payoffs. Fleshraker deals one damage for the Spawn and one for Top entering. Reservoir gains life according to the spell count if present.
4. Repeat only while library cards remain. With Reservoir, pay 50 life for each desired damage activation while retaining enough life to survive. This line is finite without an added replenishment/replacement effect.

Results:
- Finite repeated card access / resource conversion as described in the steps.
- Not an unbounded loop: library or graveyard fuel is consumed.
- Finite direct damage or Reservoir lethal potential, subject to remaining resources.

Classification: Finite sequence.

Audit Notes:
- Finite: library nonempty and [[symbol:1]] seed. Spawn funds the next cast. Spawn AND Top entries each trigger damage: two to every opponent per iteration.

===endpanel
===endaccordion

<a id="c032"></a>
===accordion
===panel: C032: Gravecrawler + Pitiless Plunderer + Umbral Collar Zealot

[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]

Prerequisites:
- Pitiless Plunderer and Umbral Collar Zealot on the battlefield.
- You control another Zombie.
- Gravecrawler is on the battlefield, or [[symbol:b]] is available for its first graveyard cast.

Steps:
1. Sacrifice Gravecrawler to Umbral Collar Zealot.
2. Resolve the relevant triggers and obtain a Treasure from Pitiless Plunderer. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Repeatable surveil events; actual card access is library-bounded.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Start Gravecrawler on battlefield, or pay initial [[symbol:b]] to cast from graveyard. Additional Zombie required. Treasure pays each recast; net zero.

===endpanel
===endaccordion

<a id="c033"></a>
===accordion
===panel: C033: Warren Soultrader + Gravecrawler + Sephiroth, Fabled SOLDIER

[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Sephiroth, Fabled SOLDIER]]

Prerequisites:
- All permanents on the battlefield.
- Your life total is at least 2.

Steps:
1. Sacrifice Gravecrawler to Warren Soultrader by paying 1 life.
2. Resolve the relevant triggers and obtain a Treasure from Warren Soultrader. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Life >= 2; Warren supplies the other Zombie. Resolve the death-drain life gain before continuing; net zero mana and direct lethal drain.

===endpanel
===endaccordion

<a id="c034"></a>
===accordion
===panel: C034: The Ghoul, Gunslinger + Gravecrawler + Umbral Collar Zealot

[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Umbral Collar Zealot]]

Prerequisites:
- All permanents on the battlefield.

Steps:
1. Sacrifice Gravecrawler to Umbral Collar Zealot.
2. Resolve the relevant triggers and obtain a Treasure from The Ghoul, Gunslinger, targeting yourself. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Repeatable surveil events; actual card access is library-bounded.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- The Ghoul supplies the additional Zombie; target yourself for its Treasure. Accumulate two rad counters per loop. Avoid taking a later rad upkeep if it would be dangerous; win first.

===endpanel
===endaccordion

<a id="c035"></a>
===accordion
===panel: C035: Warren Soultrader + Gravecrawler + Zulaport Cutthroat

[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Zulaport Cutthroat]]

Prerequisites:
- All permanents on the battlefield.
- Your life total is at least 2.

Steps:
1. Sacrifice Gravecrawler to Warren Soultrader by paying 1 life.
2. Resolve the relevant triggers and obtain a Treasure from Warren Soultrader. Resolve the life-gain trigger before continuing if using Sephiroth or Zulaport. Resolve any outlet damage, mill, counter, or surveil ability.
3. Use [[symbol:b]] from the Altar or sacrifice the Treasure for [[symbol:b]], then cast Gravecrawler from your graveyard while you control the other Zombie.
4. Resolve Reservoir life gain if present; Gravecrawler entering untaps Blasting Station if present. Repeat. The real Sephiroth transforms on its fourth death-trigger resolution; its emblem then maintains the drain.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Life >= 2; Warren supplies the other Zombie. Resolve the death-drain life gain before continuing; net zero mana and direct lethal drain.

===endpanel
===endaccordion

<a id="c037"></a>
===accordion
===panel: C037: Imotekh the Stormlord + Nim Deathmantle + Krark-Clan Ironworks

[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Nim Deathmantle]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- All permanents on the battlefield.
- You control at least one nontoken artifact creature.
- [[symbol:2]] available

Steps:
1. Sacrifice another nontoken artifact creature to Krark-Clan Ironworks, adding [[symbol:c]][[symbol:c]].
2. Pay [[symbol:4]] as Nim Deathmantle's trigger resolves, using the initial [[symbol:2]] buffer for the first return. Return the body and attach Deathmantle.
3. Imotekh triggers because an artifact card left your graveyard; create two Necrons.
4. Sacrifice one Necron to Krark-Clan Ironworks for [[symbol:c]][[symbol:c]], then repeat the body sacrifice and return. Retain the other Necron, or sacrifice both for surplus mana. Preserve Imotekh.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Additional nontoken artifact body and initial [[symbol:2]]. Preserve Imotekh. Retain one Necron per neutral cycle, or sacrifice both for net two mana.

===endpanel
===endaccordion

<a id="c038"></a>
===accordion
===panel: C038: Tortured Existence + Phyrexian Altar + Imotekh the Stormlord

[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Phyrexian Altar]]
- [[Imotekh the Stormlord]]

Prerequisites:
- All permanents on the battlefield.
- You have two artifact creature cards, one in your graveyard and one in your hand; alternate them so EACH return from the graveyard triggers Imotekh.
- [[symbol:b]] available

Steps:
1. Begin with [[symbol:b]] available.
2. Activate Tortured Existence for [[symbol:b]]: target the artifact creature card already in your graveyard and discard the other artifact creature card as the cost. Return the target to hand.
3. Resolve Imotekh to create two Necrons.
4. Sacrifice one Necron to Phyrexian Altar for the next [[symbol:b]]; retain the other or sacrifice it for surplus mana.
5. Repeat with the hand/graveyard cards exchanged. Do not cast the exchanged cards.

Results:
- Arbitrarily many artifact-card returns and Necron-token creation events.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Two additional artifact creature cards alternate hand/graveyard; [[symbol:b]] seed. Two Necrons appear per exchange; sacrifice one for the next [[symbol:b]], retaining one, or both for surplus mana.

===endpanel
===endaccordion

<a id="c039"></a>
===accordion
===panel: C039: Ultron the Annihilator + Nim Deathmantle + Krark-Clan Ironworks

[[symbol:b]]

Cards Required:
- [[Ultron the Annihilator]]
- [[Nim Deathmantle]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- All permanents on the battlefield.
- Ultron the Annihilator has created a 2/2 Robot Villain artifact creature token.

Steps:
1. Sacrifice the Robot to Krark-Clan Ironworks for [[symbol:2]] while Ultron is present; resolve its drain.
2. Sacrifice Ultron to Krark-Clan Ironworks for [[symbol:2]], leaving it in the graveyard.
3. Pay [[symbol:4]] to Deathmantle, return Ultron, attach Deathmantle, then resolve its ETB to create the replacement Robot.
4. Repeat; two sacrifices exactly fund each return.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- A Robot already present; leave Ultron in graveyard for Deathmantle. Two sacrifices fund [[symbol:4]]; neutral and directly lethal.

===endpanel
===endaccordion

<a id="c040"></a>
===accordion
===panel: C040: Out of the Tombs + Skullclamp + Krark-Clan Ironworks

[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- All permanents on the battlefield.
- Your library is empty.
- You control two suitable nontoken artifact creatures that can be sacrificed.
- [[symbol:1]] available for the initial Skullclamp equip.
- Use recyclable bodies that survive Skullclamp unless the entry explicitly uses a 1-toughness auto-dying carrier.

Steps:
1. Pay [[symbol:1]] to equip Skullclamp to a recyclable body that survives its -1 toughness.
2. Sacrifice BOTH recyclable bodies to Krark-Clan Ironworks before Clamp's draw trigger resolves.
3. Resolve resource triggers first, then resolve Clamp. Out of the Tombs replaces its two draws separately by returning both creature cards. Do not remove those cards with another recursion trigger first.
4. Spend one generated mana or Treasure on the next equip and repeat. Both bodies must return each cycle.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Empty library; two other recyclable nontoken bodies surviving Clamp (both artifacts for KCI), [[symbol:1]] equip seed. Four generated minus one equip = net three colorless.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion

<a id="c041"></a>
===accordion
===panel: C041: Pitiless Plunderer + Stridehangar Automaton + Krark-Clan Ironworks

[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- All permanents on the battlefield.
- You control another artifact creature.

Steps:
1. Sacrifice an extra suitable creature to Krark-Clan Ironworks.
2. Pitiless Plunderer creates a Treasure. Stridehangar replaces that event with a Treasure plus a Thopter; the Thopter is 2/2 with its anthem.
3. Resolve the outlet ability and any Station untap triggers. Sacrifice the replacement Thopter through the same outlet.
4. Repeat. Keep Plunderer, Stridehangar and any creature outlet alive. Retain Treasures or sacrifice them for colored mana; do not count a spent Treasure twice.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra starter creature; artifact creature for Ravager/KCI/Grinding. Keep Plunderer, Stridehangar and any creature outlet alive. Treasures accumulate; outlet outputs are in F03.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion

<a id="c042"></a>
===accordion
===panel: C042: The Ooze + Stridehangar Automaton + Krark-Clan Ironworks

[[symbol:c]]

Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- All permanents on the battlefield.
- You control another artifact creature with at least one +1/+1 counter on it.
- [[symbol:1]] available.

Steps:
1. Sacrifice the extra countered body to Krark-Clan Ironworks. Ooze creates a Mutagen; Stridehangar adds a Thopter.
2. During your main phase with an empty stack, spend [[symbol:1]], tap and sacrifice Mutagen to put a +1/+1 counter on the Thopter.
3. Sacrifice that countered Thopter to Krark-Clan Ironworks, creating the replacement Mutagen and Thopter through Ooze and Stridehangar.
4. Repeat the counter transfer and sacrifice. Each Mutagen activation must wait for an empty stack.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra countered creature (artifact for KCI), your main phase/empty stack for Mutagen. Generate two, spend one per repeated countered-body death: net one colorless.

===endpanel
===endaccordion

<a id="c043"></a>
===accordion
===panel: C043: Sensei's Divining Top + Mystic Forge + Semblance Anvil

[[symbol:c]]

Cards Required:
- [[Sensei's Divining Top]]
- [[Mystic Forge]]
- [[Semblance Anvil]]

Prerequisites:
- All permanents on the battlefield (Semblance Anvil with an artifact card exiled).
- Your library is nonempty. Stop before an attempted draw from an empty library.

Steps:
1. With at least one card left in your library, tap Top to draw a card, then put Top on top of your library.
2. Cast Top from your library, paying [[symbol:0]] through Mystic Forge and the cost reducer.
3. Resolve all entry/cast payoffs. Fleshraker deals one damage for the Spawn and one for Top entering. Reservoir gains life according to the spell count if present.
4. Repeat only while library cards remain. With Reservoir, pay 50 life for each desired damage activation while retaining enough life to survive. This line is finite without an added replenishment/replacement effect.

Results:
- Finite repeated card access / resource conversion as described in the steps.
- Not an unbounded loop: library or graveyard fuel is consumed.

Classification: Finite sequence.

Audit Notes:
- Finite: Anvil imprints an artifact card; library nonempty. Top is free, but actual draws still consume the library.

===endpanel
===endaccordion

<a id="c044"></a>
===accordion
===panel: C044: Out of the Tombs + Skullclamp + Phyrexian Altar

[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Phyrexian Altar]]

Prerequisites:
- All permanents on the battlefield.
- Your library is empty.
- You control two suitable nontoken creatures that can be sacrificed.
- [[symbol:1]] available for the initial Skullclamp equip.
- Use recyclable bodies that survive Skullclamp unless the entry explicitly uses a 1-toughness auto-dying carrier.

Steps:
1. Pay [[symbol:1]] to equip Skullclamp to a recyclable body that survives its -1 toughness.
2. Sacrifice BOTH recyclable bodies to Phyrexian Altar before Clamp's draw trigger resolves.
3. Resolve resource triggers first, then resolve Clamp. Out of the Tombs replaces its two draws separately by returning both creature cards. Do not remove those cards with another recursion trigger first.
4. Spend one generated mana or Treasure on the next equip and repeat. Both bodies must return each cycle.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Empty library; two other recyclable nontoken bodies surviving Clamp; [[symbol:1]] seed. Two generated minus one equip = net one colored mana.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion

<a id="c045"></a>
===accordion
===panel: C045: Pitiless Plunderer + Phyrexian Altar + Stridehangar Automaton

[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Phyrexian Altar]]
- [[Stridehangar Automaton]]

Prerequisites:
- All permanents on the battlefield.
- You control another creature.

Steps:
1. Sacrifice an extra suitable creature to Phyrexian Altar.
2. Pitiless Plunderer creates a Treasure. Stridehangar replaces that event with a Treasure plus a Thopter; the Thopter is 2/2 with its anthem.
3. Resolve the outlet ability and any Station untap triggers. Sacrifice the replacement Thopter through the same outlet.
4. Repeat. Keep Plunderer, Stridehangar and any creature outlet alive. Retain Treasures or sacrifice them for colored mana; do not count a spent Treasure twice.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra starter creature; artifact creature for Ravager/KCI/Grinding. Keep Plunderer, Stridehangar and any creature outlet alive. Treasures accumulate; outlet outputs are in F03.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion

<a id="c046"></a>
===accordion
===panel: C046: The Ooze + Stridehangar Automaton + Phyrexian Altar

[[symbol:c]]

Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Phyrexian Altar]]

Prerequisites:
- All permanents on the battlefield.
- You control another creature with at least one +1/+1 counter on it.

Steps:
1. Sacrifice the extra countered body to Phyrexian Altar. Ooze creates a Mutagen; Stridehangar adds a Thopter.
2. During your main phase with an empty stack, spend [[symbol:1]], tap and sacrifice Mutagen to put a +1/+1 counter on the Thopter.
3. Sacrifice that countered Thopter to Phyrexian Altar, creating the replacement Mutagen and Thopter through Ooze and Stridehangar.
4. Repeat the counter transfer and sacrifice. Each Mutagen activation must wait for an empty stack.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra countered creature; own main phase/empty stack for Mutagen. One Altar mana funds one Mutagen activation: neutral.

===endpanel
===endaccordion

<a id="c047"></a>
===accordion
===panel: C047: Pitiless Plunderer + Umbral Collar Zealot + Stridehangar Automaton

[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Stridehangar Automaton]]

Prerequisites:
- All permanents on the battlefield.
- You control another creature.

Steps:
1. Sacrifice an extra suitable creature to Umbral Collar Zealot.
2. Pitiless Plunderer creates a Treasure. Stridehangar replaces that event with a Treasure plus a Thopter; the Thopter is 2/2 with its anthem.
3. Resolve the outlet ability and any Station untap triggers. Sacrifice the replacement Thopter through the same outlet.
4. Repeat. Keep Plunderer, Stridehangar and any creature outlet alive. Retain Treasures or sacrifice them for colored mana; do not count a spent Treasure twice.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Repeatable surveil events; actual card access is library-bounded.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra starter creature; artifact creature for Ravager/KCI/Grinding. Keep Plunderer, Stridehangar and any creature outlet alive. Treasures accumulate; outlet outputs are in F03.


Optional Payoff:
- [[Marionette Apprentice]] on the battlefield turns the repeated creature/artifact deaths in this engine into lethal life loss to every opponent. Keep Apprentice alive as the observer.
- Apprentice’s fabricate Servo can provide starter fodder where an expendable artifact creature is needed; it does not replace a required recyclable nontoken body or the additional Zombie for Gravecrawler.
- This is an optional finishing extension, not another independently counted core configuration.

===endpanel
===endaccordion

<a id="c048"></a>
===accordion
===panel: C048: Warren Soultrader + Stridehangar Automaton + Sephiroth, Fabled SOLDIER

[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Stridehangar Automaton]]
- [[Sephiroth, Fabled SOLDIER]]

Prerequisites:
- All permanents on the battlefield.
- You control at least one additional creature
- Your life total is at least 2.

Steps:
1. Pay 1 life and sacrifice the extra creature to Warren Soultrader.
2. Resolve the death-drain trigger, refunding the life and draining opponents. The real Sephiroth transforms into its emblem engine on its fourth death-trigger resolution.
3. Resolve Warren to create Treasure plus a Stridehangar Thopter.
4. Sacrifice the replacement Thopter to Warren and repeat. Keep the life-gain source alive; Treasures accumulate.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra creature and life >= 2. Warren life cost refunded; keep drain source and Stridehangar alive. One Treasure accumulated per death; direct lethal drain.

===endpanel
===endaccordion

<a id="c049"></a>
===accordion
===panel: C049: Warren Soultrader + Zulaport Cutthroat + Stridehangar Automaton

[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Zulaport Cutthroat]]
- [[Stridehangar Automaton]]

Prerequisites:
- All permanents on the battlefield.
- You control at least one additional creature
- Your life total is at least 2.

Steps:
1. Pay 1 life and sacrifice the extra creature to Warren Soultrader.
2. Resolve the death-drain trigger, refunding the life and draining opponents. The real Sephiroth transforms into its emblem engine on its fourth death-trigger resolution.
3. Resolve Warren to create Treasure plus a Stridehangar Thopter.
4. Sacrifice the replacement Thopter to Warren and repeat. Keep the life-gain source alive; Treasures accumulate.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Extra creature and life >= 2. Warren life cost refunded; keep drain source and Stridehangar alive. One Treasure accumulated per death; direct lethal drain.

===endpanel
===endaccordion

<a id="c050"></a>
===accordion
===panel: C050: Metalwork Colossus + Warren Soultrader + Pitiless Plunderer + Aetherflux Reservoir

[[symbol:b]]

Cards Required:
- [[Metalwork Colossus]]
- [[Warren Soultrader]]
- [[Pitiless Plunderer]]
- [[Aetherflux Reservoir]]

Prerequisites:
- Metalwork Colossus in hand.
- All other permanents on the battlefield.
- The total mana value of noncreature artifacts you control is at least 11.

Steps:
1. Cast Metalwork Colossus for [[symbol:0]], maintaining at least 11 mana value of noncreature artifacts. Resolve Reservoir's life gain.
2. Pay 1 life and sacrifice Colossus to Warren. Resolve the token creation: two Treasures with Plunderer, or Treasure plus Thopter with Stridehangar.
3. Sacrifice those two artifacts to Colossus's graveyard-return ability; return it to hand. The sacrificed Treasures are not also spent for mana.
4. Repeat free casts, growing Reservoir's life gains. Pay 50 life per Reservoir shot once sufficiently funded.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Corrected threshold: >= 11 maintained mana value of noncreature artifacts, not 10. Colossus begins in hand; cast free each time. Sacrifice both newly created artifacts to return it, not for mana.

===endpanel
===endaccordion

<a id="c051"></a>
===accordion
===panel: C051: Metalwork Colossus + Warren Soultrader + Aetherflux Reservoir + Stridehangar Automaton

[[symbol:b]]

Cards Required:
- [[Metalwork Colossus]]
- [[Warren Soultrader]]
- [[Aetherflux Reservoir]]
- [[Stridehangar Automaton]]

Prerequisites:
- Metalwork Colossus in hand.
- All other permanents on the battlefield.
- The total mana value of noncreature artifacts you control is at least 11.

Steps:
1. Cast Metalwork Colossus for [[symbol:0]], maintaining at least 11 mana value of noncreature artifacts. Resolve Reservoir's life gain.
2. Pay 1 life and sacrifice Colossus to Warren. Resolve the token creation: two Treasures with Plunderer, or Treasure plus Thopter with Stridehangar.
3. Sacrifice those two artifacts to Colossus's graveyard-return ability; return it to hand. The sacrificed Treasures are not also spent for mana.
4. Repeat free casts, growing Reservoir's life gains. Pay 50 life per Reservoir shot once sufficiently funded.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Corrected threshold: >= 11 maintained mana value of noncreature artifacts, not 10. Colossus begins in hand; cast free each time. Sacrifice both newly created artifacts to return it, not for mana.

===endpanel
===endaccordion

<a id="c052"></a>
===accordion
===panel: C052: Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Altar of Dementia

[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Pitiless Plunderer]]
- [[Imotekh the Stormlord]]
- [[Altar of Dementia]]

Prerequisites:
- All permanents on the battlefield.
- You have an artifact creature card in hand
- You have a SECOND artifact creature card in your graveyard.
- [[symbol:b]] available

Steps:
1. Begin with [[symbol:b]] available.
2. Activate Tortured Existence for [[symbol:b]]: target the artifact creature card already in your graveyard and discard the other artifact creature card as the cost. Return the target to hand.
3. Resolve Imotekh to create two Necrons.
4. Sacrifice both Necrons to Altar of Dementia; resolve Plunderer to make two Treasures. Spend one Treasure for the next [[symbol:b]]. With Blasting Station, use its two separate untap triggers to fund two activations.
5. Repeat with the hand/graveyard cards exchanged. Do not cast the exchanged cards.

Results:
- Arbitrarily many artifact-card returns and Necron-token creation events.
- Repeatable mill; actual cards milled are library-bounded, and emptying a library is not by itself immediate elimination.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Two additional artifact creature cards alternate hand/graveyard; [[symbol:b]] seed. Sacrifice both Necrons for two Treasures; spend one for the next exchange. C070 uses both separate Station untap triggers.

===endpanel
===endaccordion

<a id="c053"></a>
===accordion
===panel: C053: Out of the Tombs + Skullclamp + Pitiless Plunderer + Altar of Dementia

[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]

Prerequisites:
- All permanents on the battlefield.
- Your library is empty.
- You control two other suitable nontoken creatures.
- [[symbol:1]] available for the initial Skullclamp equip.
- Use recyclable bodies that survive Skullclamp unless the entry explicitly uses a 1-toughness auto-dying carrier.

Steps:
1. Pay [[symbol:1]] to equip Skullclamp to a recyclable body that survives its -1 toughness.
2. Sacrifice BOTH recyclable bodies to Altar of Dementia before Clamp's draw trigger resolves.
3. Resolve resource triggers first, then resolve Clamp. Out of the Tombs replaces its two draws separately by returning both creature cards. Do not remove those cards with another recursion trigger first.
4. Spend one generated mana or Treasure on the next equip and repeat. Both bodies must return each cycle.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Repeatable mill; actual cards milled are library-bounded, and emptying a library is not by itself immediate elimination.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Empty library; two other recyclable nontoken bodies, [[symbol:1]] seed. Both artifact creatures for Ravager. Two Treasures minus one equip = one surplus Treasure.

===endpanel
===endaccordion

<a id="c055"></a>
===accordion
===panel: C055: Out of the Tombs + Skullclamp + Pitiless Plunderer + Arcbound Ravager

[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Arcbound Ravager]]

Prerequisites:
- All permanents on the battlefield.
- Your library is empty.
- You control two other suitable nontoken artifact creatures.
- [[symbol:1]] available for the initial Skullclamp equip.
- Use recyclable bodies that survive Skullclamp unless the entry explicitly uses a 1-toughness auto-dying carrier.

Steps:
1. Pay [[symbol:1]] to equip Skullclamp to a recyclable body that survives its -1 toughness.
2. Sacrifice BOTH recyclable bodies to Arcbound Ravager before Clamp's draw trigger resolves.
3. Resolve resource triggers first, then resolve Clamp. Out of the Tombs replaces its two draws separately by returning both creature cards. Do not remove those cards with another recursion trigger first.
4. Spend one generated mana or Treasure on the next equip and repeat. Both bodies must return each cycle.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily many +1/+1 counters on the surviving counter source.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Empty library; two other recyclable nontoken bodies, [[symbol:1]] seed. Both artifact creatures for Ravager. Two Treasures minus one equip = one surplus Treasure.

===endpanel
===endaccordion

<a id="c059"></a>
===accordion
===panel: C059: Glaring Fleshraker + Ashnod's Altar + Myr Retriever + Junk Diver

[[symbol:c]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Ashnod's Altar]]
- [[Myr Retriever]]
- [[Junk Diver]]

Prerequisites:
- Glaring Fleshraker and Ashnod's Altar on the battlefield.
- Myr Retriever and Junk Diver in hand or in your graveyard.
- One of the artifact creatures must be in your hand while the other is in your graveyard
- You have enough mana to cast the artifact card in your hand.

Steps:
1. Cast the recycler in hand. Fleshraker creates a Spawn; resolve its entry damage, then let the artifact creature enter for a second damage trigger.
2. Sacrifice the artifact creature to Ashnod's Altar; return the other recycler from graveyard to hand.
3. Sacrifice the Spawn to Ashnod's Altar for [[symbol:2]].
4. Cast the other recycler and repeat the exchange.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- One recycler in hand, other in graveyard; fund first cast (three always suffices). Sacrifice Spawn to Ashnod, not its intrinsic ability: eight generated minus five spent per pair = net three.

===endpanel
===endaccordion

<a id="c060"></a>
===accordion
===panel: C060: Glaring Fleshraker + Ashnod's Altar + Junk Diver + Workshop Assistant

[[symbol:c]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Ashnod's Altar]]
- [[Junk Diver]]
- [[Workshop Assistant]]

Prerequisites:
- Glaring Fleshraker and Ashnod's Altar on the battlefield.
- Junk Diver and Workshop Assistant in hand or in your graveyard.
- One of the artifact creatures must be in your hand while the other is in your graveyard
- You have enough mana to cast the artifact card in your hand.

Steps:
1. Cast the recycler in hand. Fleshraker creates a Spawn; resolve its entry damage, then let the artifact creature enter for a second damage trigger.
2. Sacrifice the artifact creature to Ashnod's Altar; return the other recycler from graveyard to hand.
3. Sacrifice the Spawn to Ashnod's Altar for [[symbol:2]].
4. Cast the other recycler and repeat the exchange.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Diver/Assistant start hand/graveyard; three-mana seed. Sacrifice Spawns to Ashnod: eight generated minus six spent = net two colorless per pair.

===endpanel
===endaccordion

<a id="c062"></a>
===accordion
===panel: C062: Glaring Fleshraker + Ashnod's Altar + Myr Retriever + Workshop Assistant

[[symbol:c]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Ashnod's Altar]]
- [[Myr Retriever]]
- [[Workshop Assistant]]

Prerequisites:
- Glaring Fleshraker and Ashnod's Altar on the battlefield.
- Myr Retriever and Workshop Assistant in hand or in your graveyard.
- One of the artifact creatures must be in your hand while the other is in your graveyard
- You have enough mana to cast the artifact card in your hand.

Steps:
1. Cast the recycler in hand. Fleshraker creates a Spawn; resolve its entry damage, then let the artifact creature enter for a second damage trigger.
2. Sacrifice the artifact creature to Ashnod's Altar; return the other recycler from graveyard to hand.
3. Sacrifice the Spawn to Ashnod's Altar for [[symbol:2]].
4. Cast the other recycler and repeat the exchange.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- One recycler in hand, other in graveyard; fund first cast (three always suffices). Sacrifice Spawn to Ashnod, not its intrinsic ability: eight generated minus five spent per pair = net three.

===endpanel
===endaccordion

<a id="c064"></a>
===accordion
===panel: C064: Imotekh the Stormlord + Junk Diver + Myr Retriever + Ashnod's Altar

[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Junk Diver]]
- [[Myr Retriever]]
- [[Ashnod's Altar]]

Prerequisites:
- Junk Diver in your graveyard.
- All other permanents on the battlefield.

Steps:
1. Sacrifice the battlefield recycler to Ashnod's Altar; return its partner from graveyard to hand.
2. Imotekh creates two Necrons. Sacrifice a Necron if needed to fund the partner's cast.
3. Cast that partner and sacrifice it to Ashnod's Altar; return the original recycler and create two more Necrons.
4. Recast the original. Repeat, choosing which surplus Necrons to keep or convert to mana.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- One recycler on battlefield, other in graveyard. Sacrificing both Necrons per return gives 12 total per pair minus five casts = net seven; retain tokens instead if desired.

===endpanel
===endaccordion

<a id="c065"></a>
===accordion
===panel: C065: Imotekh the Stormlord + Junk Diver + Workshop Assistant + Ashnod's Altar

[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Ashnod's Altar]]

Prerequisites:
- Junk Diver in your graveyard.
- All other permanents on the battlefield.

Steps:
1. Sacrifice the battlefield recycler to Ashnod's Altar; return its partner from graveyard to hand.
2. Imotekh creates two Necrons. Sacrifice a Necron if needed to fund the partner's cast.
3. Cast that partner and sacrifice it to Ashnod's Altar; return the original recycler and create two more Necrons.
4. Recast the original. Repeat, choosing which surplus Necrons to keep or convert to mana.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- One of Diver/Assistant on battlefield, other in graveyard. Both Necron pairs can be sacrificed: 12 generated minus six casts = net six colorless.

===endpanel
===endaccordion

<a id="c067"></a>
===accordion
===panel: C067: Imotekh the Stormlord + Myr Retriever + Workshop Assistant + Ashnod's Altar

[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Ashnod's Altar]]

Prerequisites:
- Myr Retriever in your graveyard.
- All other permanents on the battlefield.

Steps:
1. Sacrifice the battlefield recycler to Ashnod's Altar; return its partner from graveyard to hand.
2. Imotekh creates two Necrons. Sacrifice a Necron if needed to fund the partner's cast.
3. Cast that partner and sacrifice it to Ashnod's Altar; return the original recycler and create two more Necrons.
4. Recast the original. Repeat, choosing which surplus Necrons to keep or convert to mana.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- One recycler on battlefield, other in graveyard. Sacrificing both Necrons per return gives 12 total per pair minus five casts = net seven; retain tokens instead if desired.

===endpanel
===endaccordion

<a id="c070"></a>
===accordion
===panel: C070: Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Blasting Station

[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Pitiless Plunderer]]
- [[Imotekh the Stormlord]]
- [[Blasting Station]]

Prerequisites:
- All permanents on the battlefield.
- You have an artifact creature card in hand
- You have a SECOND artifact creature card in your graveyard.
- [[symbol:b]] available

Steps:
1. Begin with [[symbol:b]] available.
2. Activate Tortured Existence for [[symbol:b]]: target the artifact creature card already in your graveyard and discard the other artifact creature card as the cost. Return the target to hand.
3. Resolve Imotekh to create two Necrons.
4. Sacrifice both Necrons to Blasting Station; resolve Plunderer to make two Treasures. Spend one Treasure for the next [[symbol:b]]. With Blasting Station, use its two separate untap triggers to fund two activations.
5. Repeat with the hand/graveyard cards exchanged. Do not cast the exchanged cards.

Results:
- Arbitrarily many artifact-card returns and Necron-token creation events.
- Direct lethal damage or life loss through the named payoff.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Two additional artifact creature cards alternate hand/graveyard; [[symbol:b]] seed. Sacrifice both Necrons for two Treasures; spend one for the next exchange. C070 uses both separate Station untap triggers.

===endpanel
===endaccordion

<a id="c072"></a>
===accordion
===panel: C072: Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Carrion Feeder

[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Pitiless Plunderer]]
- [[Imotekh the Stormlord]]
- [[Carrion Feeder]]

Prerequisites:
- All permanents on the battlefield.
- You have an artifact creature card in hand.
- You have a SECOND artifact creature card in your graveyard.
- [[symbol:b]] available.

Steps:
1. Begin with [[symbol:b]] available.
2. Activate Tortured Existence for [[symbol:b]]: target the artifact creature card already in your graveyard and discard the other artifact creature card as the cost. Return the target to hand.
3. Resolve Imotekh to create two Necrons.
4. Sacrifice both Necrons to Carrion Feeder; resolve Plunderer to make two Treasures. Spend one Treasure for the next [[symbol:b]]. With Blasting Station, use its two separate untap triggers to fund two activations.
5. Repeat with the hand/graveyard cards exchanged. Do not cast the exchanged cards.

Results:
- Arbitrarily many artifact-card returns and Necron-token creation events.
- Arbitrarily many +1/+1 counters on the surviving counter source.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Two additional artifact creature cards alternate hand/graveyard; [[symbol:b]] seed. Sacrifice both Necrons for two Treasures; spend one for the next exchange. C070 uses both separate Station untap triggers.

===endpanel
===endaccordion

<a id="c073"></a>
===accordion
===panel: C073: Out of the Tombs + Skullclamp + Pitiless Plunderer + Carrion Feeder

[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Carrion Feeder]]

Prerequisites:
- All permanents on the battlefield.
- Your library is empty.
- You control two other suitable nontoken creatures.
- [[symbol:1]] available for the initial Skullclamp equip.
- Use recyclable bodies that survive Skullclamp unless the entry explicitly uses a 1-toughness auto-dying carrier.

Steps:
1. Pay [[symbol:1]] to equip Skullclamp to a recyclable body that survives its -1 toughness.
2. Sacrifice BOTH recyclable bodies to Carrion Feeder before Clamp's draw trigger resolves.
3. Resolve resource triggers first, then resolve Clamp. Out of the Tombs replaces its two draws separately by returning both creature cards. Do not remove those cards with another recursion trigger first.
4. Spend one generated mana or Treasure on the next equip and repeat. Both bodies must return each cycle.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily many +1/+1 counters on the surviving counter source.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Empty library; two other recyclable nontoken bodies, [[symbol:1]] seed. Both artifact creatures for Ravager. Two Treasures minus one equip = one surplus Treasure.

===endpanel
===endaccordion

<a id="c083"></a>
===accordion
===panel: C083: Glaring Fleshraker + Myr Retriever + Junk Diver + Krark-Clan Ironworks

[[symbol:c]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Myr Retriever]]
- [[Junk Diver]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- Glaring Fleshraker and Krark-Clan Ironworks on the battlefield.
- Myr Retriever and Junk Diver in hand or in your graveyard.
- One of the artifact creatures must be in your hand while the other is in your graveyard
- You have enough mana to cast the artifact card in your hand.

Steps:
1. Cast the recycler in hand. Fleshraker creates a Spawn; resolve its entry damage, then let the artifact creature enter for a second damage trigger.
2. Sacrifice the artifact creature to Krark-Clan Ironworks; return the other recycler from graveyard to hand.
3. Sacrifice the Spawn to its own ability for [[symbol:c]]; KCI cannot sacrifice the nonartifact Spawn.
4. Cast the other recycler and repeat the exchange.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- One recycler in hand, other in graveyard; fund first cast. Spawn is NOT an artifact: sacrifice itself for one. Six generated minus five cast cost per pair = net one colorless.

===endpanel
===endaccordion

<a id="c084"></a>
===accordion
===panel: C084: Glaring Fleshraker + Junk Diver + Workshop Assistant + Krark-Clan Ironworks

[[symbol:c]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- Glaring Fleshraker and Krark-Clan Ironworks on the battlefield.
- Junk Diver and Workshop Assistant in hand or in your graveyard.
- One of the artifact creatures must be in your hand while the other is in your graveyard
- You have enough mana to cast the artifact card in your hand.

Steps:
1. Cast the recycler in hand. Fleshraker creates a Spawn; resolve its entry damage, then let the artifact creature enter for a second damage trigger.
2. Sacrifice the artifact creature to Krark-Clan Ironworks; return the other recycler from graveyard to hand.
3. Sacrifice the Spawn to its own ability for [[symbol:c]]; KCI cannot sacrifice the nonartifact Spawn.
4. Cast the other recycler and repeat the exchange.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Diver/Assistant start hand/graveyard; three-mana seed. Each body + intrinsic Spawn yields three: six generated and six spent per pair, neutral.

===endpanel
===endaccordion

<a id="c086"></a>
===accordion
===panel: C086: Glaring Fleshraker + Myr Retriever + Workshop Assistant + Krark-Clan Ironworks

[[symbol:c]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- Glaring Fleshraker and Krark-Clan Ironworks on the battlefield.
- Myr Retriever and Workshop Assistant in hand or in your graveyard.
- One of the artifact creatures must be in your hand while the other is in your graveyard
- You have enough mana to cast the artifact card in your hand.

Steps:
1. Cast the recycler in hand. Fleshraker creates a Spawn; resolve its entry damage, then let the artifact creature enter for a second damage trigger.
2. Sacrifice the artifact creature to Krark-Clan Ironworks; return the other recycler from graveyard to hand.
3. Sacrifice the Spawn to its own ability for [[symbol:c]]; KCI cannot sacrifice the nonartifact Spawn.
4. Cast the other recycler and repeat the exchange.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- One recycler in hand, other in graveyard; fund first cast. Spawn is NOT an artifact: sacrifice itself for one. Six generated minus five cast cost per pair = net one colorless.

===endpanel
===endaccordion

<a id="c089"></a>
===accordion
===panel: C089: Imotekh the Stormlord + Junk Diver + Myr Retriever + Krark-Clan Ironworks

[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Junk Diver]]
- [[Myr Retriever]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- Junk Diver in your graveyard.
- All other permanents on the battlefield.

Steps:
1. Sacrifice the battlefield recycler to Krark-Clan Ironworks; return its partner from graveyard to hand.
2. Imotekh creates two Necrons. Sacrifice a Necron if needed to fund the partner's cast.
3. Cast that partner and sacrifice it to Krark-Clan Ironworks; return the original recycler and create two more Necrons.
4. Recast the original. Repeat, choosing which surplus Necrons to keep or convert to mana.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- One recycler on battlefield, other in graveyard. Sacrificing both Necrons per return gives 12 total per pair minus five casts = net seven; retain tokens instead if desired.

===endpanel
===endaccordion

<a id="c090"></a>
===accordion
===panel: C090: Imotekh the Stormlord + Junk Diver + Workshop Assistant + Krark-Clan Ironworks

[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- Junk Diver in your graveyard.
- All other permanents on the battlefield.

Steps:
1. Sacrifice the battlefield recycler to Krark-Clan Ironworks; return its partner from graveyard to hand.
2. Imotekh creates two Necrons. Sacrifice a Necron if needed to fund the partner's cast.
3. Cast that partner and sacrifice it to Krark-Clan Ironworks; return the original recycler and create two more Necrons.
4. Recast the original. Repeat, choosing which surplus Necrons to keep or convert to mana.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- One of Diver/Assistant on battlefield, other in graveyard. Both Necron pairs can be sacrificed: 12 generated minus six casts = net six colorless.

===endpanel
===endaccordion

<a id="c092"></a>
===accordion
===panel: C092: Imotekh the Stormlord + Myr Retriever + Workshop Assistant + Krark-Clan Ironworks

[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- Myr Retriever in your graveyard.
- All other permanents on the battlefield.

Steps:
1. Sacrifice the battlefield recycler to Krark-Clan Ironworks; return its partner from graveyard to hand.
2. Imotekh creates two Necrons. Sacrifice a Necron if needed to fund the partner's cast.
3. Cast that partner and sacrifice it to Krark-Clan Ironworks; return the original recycler and create two more Necrons.
4. Recast the original. Repeat, choosing which surplus Necrons to keep or convert to mana.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Arbitrarily high spell count from repeated casts.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- One recycler on battlefield, other in graveyard. Sacrificing both Necrons per return gives 12 total per pair minus five casts = net seven; retain tokens instead if desired.

===endpanel
===endaccordion

<a id="c098"></a>
===accordion
===panel: C098: Ultron the Annihilator + Nim Deathmantle + Phyrexian Altar + Pitiless Plunderer

[[symbol:b]]

Cards Required:
- [[Ultron the Annihilator]]
- [[Nim Deathmantle]]
- [[Phyrexian Altar]]
- [[Pitiless Plunderer]]

Prerequisites:
- All permanents on the battlefield.
- Ultron the Annihilator has created a 2/2 Robot Villain artifact creature token.

Steps:
1. Sacrifice the Robot to Phyrexian Altar for one mana. Resolve Ultron's drain and Plunderer's Treasure creation.
2. Sacrifice Ultron to Phyrexian Altar for one mana, leaving it in the graveyard. Stack Plunderer above Deathmantle and create the second Treasure first.
3. Sacrifice both Treasures for two more mana. Pay [[symbol:4]] to Deathmantle, return Ultron and attach Deathmantle.
4. Resolve Ultron's ETB to create a new Robot; repeat.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Direct lethal damage or life loss through the named payoff.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Robot present. Put the Plunderer trigger from Ultron dying above Deathmantle so the second Treasure resolves first. Two Altar mana plus two Treasure mana pay [[symbol:4]].

===endpanel
===endaccordion

<a id="c099"></a>
===accordion
===panel: C099: Out of the Tombs + Skullclamp + Pitiless Plunderer + Umbral Collar Zealot

[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]

Prerequisites:
- All permanents on the battlefield.
- Your library is empty.
- You control two other suitable nontoken creatures.
- [[symbol:1]] available for the initial Skullclamp equip.
- Use recyclable bodies that survive Skullclamp unless the entry explicitly uses a 1-toughness auto-dying carrier.

Steps:
1. Pay [[symbol:1]] to equip Skullclamp to a recyclable body that survives its -1 toughness.
2. Sacrifice BOTH recyclable bodies to Umbral Collar Zealot before Clamp's draw trigger resolves.
3. Resolve resource triggers first, then resolve Clamp. Out of the Tombs replaces its two draws separately by returning both creature cards. Do not remove those cards with another recursion trigger first.
4. Spend one generated mana or Treasure on the next equip and repeat. Both bodies must return each cycle.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Repeatable surveil events; actual card access is library-bounded.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Empty library; two other recyclable nontoken bodies, [[symbol:1]] seed. Both artifact creatures for Ravager. Two Treasures minus one equip = one surplus Treasure.

===endpanel
===endaccordion

<a id="c100"></a>
===accordion
===panel: C100: Out of the Tombs + Skullclamp + Warren Soultrader + Sephiroth, Fabled SOLDIER

[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Warren Soultrader]]
- [[Sephiroth, Fabled SOLDIER]]

Prerequisites:
- All permanents on the battlefield.
- Your library is empty.
- You control two other suitable nontoken creatures.
- Your life total is at least 3.
- [[symbol:1]] available for the initial Skullclamp equip.
- Use recyclable bodies that survive Skullclamp unless the entry explicitly uses a 1-toughness auto-dying carrier.

Steps:
1. Pay [[symbol:1]] to equip Skullclamp to a recyclable body that survives its -1 toughness.
2. Sacrifice BOTH recyclable bodies to Warren Soultrader before Clamp's draw trigger resolves; pay 1 life for each Warren activation and resolve drain triggers to refund those payments.
3. Resolve resource triggers first, then resolve Clamp. Out of the Tombs replaces its two draws separately by returning both creature cards. Do not remove those cards with another recursion trigger first.
4. Spend one generated mana or Treasure on the next equip and repeat. Both bodies must return each cycle.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Direct lethal damage or life loss through the named payoff.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Empty library, two other recyclable nontoken bodies, [[symbol:1]] seed, life >= 3. Two Warren life costs are refunded by two drain triggers. One surplus Treasure per pair.

===endpanel
===endaccordion

<a id="c101"></a>
===accordion
===panel: C101: Out of the Tombs + Skullclamp + Warren Soultrader + Zulaport Cutthroat

[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Warren Soultrader]]
- [[Zulaport Cutthroat]]

Prerequisites:
- All permanents on the battlefield.
- Your library is empty.
- You control two other suitable nontoken creatures.
- Your life total is at least 3.
- [[symbol:1]] available for the initial Skullclamp equip.
- Use recyclable bodies that survive Skullclamp unless the entry explicitly uses a 1-toughness auto-dying carrier.

Steps:
1. Pay [[symbol:1]] to equip Skullclamp to a recyclable body that survives its -1 toughness.
2. Sacrifice BOTH recyclable bodies to Warren Soultrader before Clamp's draw trigger resolves; pay 1 life for each Warren activation and resolve drain triggers to refund those payments.
3. Resolve resource triggers first, then resolve Clamp. Out of the Tombs replaces its two draws separately by returning both creature cards. Do not remove those cards with another recursion trigger first.
4. Spend one generated mana or Treasure on the next equip and repeat. Both bodies must return each cycle.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Direct lethal damage or life loss through the named payoff.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Empty library, two other recyclable nontoken bodies, [[symbol:1]] seed, life >= 3. Two Warren life costs are refunded by two drain triggers. One surplus Treasure per pair.

===endpanel
===endaccordion

<a id="c104"></a>
===accordion
===panel: C104: Out of the Tombs + Skullclamp + Pitiless Plunderer + Blasting Station + Stitcher's Supplier

[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Blasting Station]]
- [[Stitcher's Supplier]]

Prerequisites:
- All permanents on the battlefield.
- Your library is empty.
- You control another suitable nontoken creature in addition to Stitcher's Supplier.
- Blasting Station is untapped.
- [[symbol:1]] available for the initial Skullclamp equip.

Steps:
1. Pay [[symbol:1]] to equip Skullclamp to Stitcher's Supplier. Its reduced toughness makes it die; Clamp and Plunderer trigger.
2. Before resolving Clamp, tap Blasting Station and sacrifice the second recyclable body. Resolve damage and both Treasure triggers first.
3. Resolve Clamp's two draws separately: Out of the Tombs replaces each by returning one of the two creature cards. Returning creatures untap Blasting Station.
4. Use one Treasure to fund the next equip; repeat. Supplier's mills do nothing to the empty library.

Results:
- Arbitrarily many creature deaths, sacrifice events and creature entries, under the stated prerequisites.
- Direct lethal damage or life loss through the named payoff.
- Artifact entries/deaths or graveyard events as specified; Ultron adds lethal drain when the repeating artifact-to-graveyard events occur while it is present.
- Mana, life and token surplus: see the accounting note below; repeated production does not always accumulate those resources.

Classification: Unbounded resource loop.

Audit Notes:
- Empty library; Supplier and another nontoken recyclable body, Station untapped, [[symbol:1]] seed. Clamp auto-kills Supplier; use Station on the second body before Clamp resolves. Direct lethal damage; one surplus Treasure.

===endpanel
===endaccordion

<a id="c120"></a>
===accordion
===panel: C120: Marionette Apprentice + Nim Deathmantle + Phyrexian Altar + Pitiless Plunderer

[[symbol:b]]

Cards Required:
- [[Marionette Apprentice]]
- [[Nim Deathmantle]]
- [[Phyrexian Altar]]
- [[Pitiless Plunderer]]

Prerequisites:
- All four named permanents are on the battlefield.
- You control a Servo from Apprentice; choose fabricate’s Servo mode on every return.
- Keep Pitiless Plunderer on the battlefield throughout the loop.

Steps:
1. Sacrifice the Servo to Phyrexian Altar for one mana. Resolve Apprentice’s drain and Plunderer’s trigger to create a Treasure.
2. Sacrifice that Treasure for a second mana while Apprentice is still on the battlefield. Apprentice triggers again, draining every opponent.
3. Sacrifice Apprentice to Phyrexian Altar for a third mana. Both Deathmantle and Plunderer trigger; put Plunderer above Deathmantle.
4. Resolve Plunderer, creating a second Treasure. Sacrifice it for a fourth mana.
5. Pay [[symbol:4]] to Deathmantle’s trigger, returning Apprentice and attaching Deathmantle.
6. Resolve fabricate to create a new Servo. Repeat.

Results:
- Lethal life loss to every opponent: two guaranteed Apprentice triggers per cycle with this ordering.
- Arbitrarily many creature deaths, entries, Treasure creations and artifact sacrifices.
- Mana-neutral: two Altar mana plus two Treasure mana pay the four-mana return.

Classification: Unbounded resource loop.

Audit Notes:
- Net-new configuration enabled by Apprentice in this list.
- The second Treasure is sacrificed while Apprentice is absent, so do not count an Apprentice trigger for that Treasure in this sequence.

===endpanel
===endaccordion

<a id="c121"></a>
===accordion
===panel: C121: Marionette Apprentice + Warren Soultrader + Gravecrawler

[[symbol:b]]

Cards Required:
- [[Marionette Apprentice]]
- [[Warren Soultrader]]
- [[Gravecrawler]]

Prerequisites:
- All three named creatures are on the battlefield.
- Warren Soultrader supplies the additional Zombie required to cast Gravecrawler from the graveyard.
- You have enough life for the finite number of required cycles; at least 21 life suffices against opponents at 40 life each.

Steps:
1. Pay 1 life and sacrifice Gravecrawler to Warren Soultrader. Apprentice triggers, causing each opponent to lose 1 life.
2. Resolve Warren’s ability to create a Treasure.
3. Sacrifice the Treasure for [[symbol:b]]. Apprentice triggers again, causing each opponent to lose another life.
4. With Warren still on the battlefield, cast Gravecrawler from the graveyard for [[symbol:b]].
5. Repeat only while you can pay the life cost safely. Stop when the opponents have lost; the last recast is unnecessary if the Treasure trigger already ends the game.

Results:
- Finite life-limited lethal sequence when the stated life budget suffices.
- Each full cycle costs you 1 life and causes each opponent to lose 2 life.
- Mana-neutral after setup; repeated Gravecrawler casts and creature/artifact sacrifice events.

Classification: Finite sequence.

Audit Notes:
- This is life-limited, not an infinite loop: Apprentice causes life loss but does not gain you life.
- If the highest opposing life total is H, at most ceil(H/2) cycles are needed, and you need more life than that number to pay Warren’s costs safely.
- Against three opponents at 40 life, 20 cycles drain all three for 40 while costing you 20 life; start the sequence with at least 21 life after setup.
- Creature death and Treasure sacrifice are two separate events. A single artifact-creature death triggers Apprentice only once.

===endpanel
===endaccordion

<a id="c122"></a>
===accordion
===panel: C122: Marionette Apprentice + Warren Soultrader + Stridehangar Automaton

[[symbol:b]]

Cards Required:
- [[Marionette Apprentice]]
- [[Warren Soultrader]]
- [[Stridehangar Automaton]]

Prerequisites:
- All three named creatures are on the battlefield.
- You control another creature to sacrifice. Apprentice’s fabricate Servo can supply this starter.
- At least 21 life after setup suffices against three opponents at 40 life each.

Steps:
1. Pay 1 life and sacrifice the starter creature to Warren. Apprentice triggers, causing each opponent to lose 1 life.
2. Resolve Warren’s ability. Create a Treasure plus an additional Thopter through Stridehangar’s replacement effect.
3. Sacrifice the Treasure for one mana. Apprentice triggers again, causing each opponent to lose another life.
4. Sacrifice the replacement Thopter to Warren and repeat while the life budget permits. Stridehangar remains on the battlefield.
5. Stop when all opponents have lost. Surplus mana may be generated, but the number of cycles remains limited by your life total.

Results:
- Finite life-limited lethal sequence when the stated life budget suffices.
- Each full cycle costs you 1 life, causes each opponent to lose 2 life, and adds one mana.
- Repeated token creation and artifact-creature/Treasure sacrifice events.

Classification: Finite sequence.

Audit Notes:
- This is life-limited, not an infinite loop: Apprentice causes life loss but does not gain you life.
- If the highest opposing life total is H, at most ceil(H/2) cycles are needed, and you need more life than that number to pay Warren’s costs safely.
- Against three opponents at 40 life, 20 cycles drain all three for 40 while costing you 20 life; start the sequence with at least 21 life after setup.
- Creature death and Treasure sacrifice are two separate events. A single artifact-creature death triggers Apprentice only once.

===endpanel
===endaccordion

<a id="c137"></a>
===accordion
===panel: C137: Myr Retriever + Junk Diver + Ashnod's Altar + Cloud Key

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Junk Diver]]
- [[Ashnod's Altar]]
- [[Cloud Key]]

Prerequisites:
- [[Ashnod's Altar]] and [[Cloud Key]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Junk Diver]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Cloud Key has Artifact (or Creature) chosen.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Target [[Junk Diver]] with its death trigger and return that card to your hand.
2. Cast [[Junk Diver]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Junk Diver]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:1]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 1 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N001. Two sacrifices generate 4; two casts cost 3; net 1 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c138"></a>
===accordion
===panel: C138: Myr Retriever + Junk Diver + Ashnod's Altar + Foundry Inspector

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Junk Diver]]
- [[Ashnod's Altar]]
- [[Foundry Inspector]]

Prerequisites:
- [[Ashnod's Altar]] and [[Foundry Inspector]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Junk Diver]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Target [[Junk Diver]] with its death trigger and return that card to your hand.
2. Cast [[Junk Diver]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Junk Diver]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:1]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 1 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N002. Two sacrifices generate 4; two casts cost 3; net 1 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c139"></a>
===accordion
===panel: C139: Myr Retriever + Junk Diver + Ashnod's Altar + Semblance Anvil

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Junk Diver]]
- [[Ashnod's Altar]]
- [[Semblance Anvil]]

Prerequisites:
- [[Ashnod's Altar]] and [[Semblance Anvil]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Junk Diver]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Semblance Anvil has an artifact or creature card imprinted; neither recycler is the imprinted card.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Target [[Junk Diver]] with its death trigger and return that card to your hand.
2. Cast [[Junk Diver]] for [[symbol:1]] using the reduction; let it resolve.
3. Sacrifice [[Junk Diver]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:0]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 3 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N003. Two sacrifices generate 4; two casts cost 1; net 3 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c140"></a>
===accordion
===panel: C140: Myr Retriever + Junk Diver + Krark-Clan Ironworks + Cloud Key

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Junk Diver]]
- [[Krark-Clan Ironworks]]
- [[Cloud Key]]

Prerequisites:
- [[Krark-Clan Ironworks]] and [[Cloud Key]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Junk Diver]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Cloud Key has Artifact (or Creature) chosen.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Target [[Junk Diver]] with its death trigger and return that card to your hand.
2. Cast [[Junk Diver]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Junk Diver]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:1]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 1 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N004. Two sacrifices generate 4; two casts cost 3; net 1 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c141"></a>
===accordion
===panel: C141: Myr Retriever + Junk Diver + Krark-Clan Ironworks + Foundry Inspector

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Junk Diver]]
- [[Krark-Clan Ironworks]]
- [[Foundry Inspector]]

Prerequisites:
- [[Krark-Clan Ironworks]] and [[Foundry Inspector]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Junk Diver]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Target [[Junk Diver]] with its death trigger and return that card to your hand.
2. Cast [[Junk Diver]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Junk Diver]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:1]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 1 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N005. Two sacrifices generate 4; two casts cost 3; net 1 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c142"></a>
===accordion
===panel: C142: Myr Retriever + Junk Diver + Krark-Clan Ironworks + Semblance Anvil

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Junk Diver]]
- [[Krark-Clan Ironworks]]
- [[Semblance Anvil]]

Prerequisites:
- [[Krark-Clan Ironworks]] and [[Semblance Anvil]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Junk Diver]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Semblance Anvil has an artifact or creature card imprinted; neither recycler is the imprinted card.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Target [[Junk Diver]] with its death trigger and return that card to your hand.
2. Cast [[Junk Diver]] for [[symbol:1]] using the reduction; let it resolve.
3. Sacrifice [[Junk Diver]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:0]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 3 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N006. Two sacrifices generate 4; two casts cost 1; net 3 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c143"></a>
===accordion
===panel: C143: Myr Retriever + Junk Diver + Phyrexian Altar + Semblance Anvil

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Junk Diver]]
- [[Phyrexian Altar]]
- [[Semblance Anvil]]

Prerequisites:
- [[Phyrexian Altar]] and [[Semblance Anvil]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Junk Diver]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Semblance Anvil has an artifact or creature card imprinted; neither recycler is the imprinted card.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Phyrexian Altar]], adding one mana of any color. Target [[Junk Diver]] with its death trigger and return that card to your hand.
2. Cast [[Junk Diver]] for [[symbol:1]] using the reduction; let it resolve.
3. Sacrifice [[Junk Diver]] to [[Phyrexian Altar]], adding one mana of any color. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:0]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much mana of chosen colors (net 1 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N007. Two sacrifices generate 2; two casts cost 1; net 1 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c144"></a>
===accordion
===panel: C144: Myr Retriever + Workshop Assistant + Ashnod's Altar + Cloud Key

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Ashnod's Altar]]
- [[Cloud Key]]

Prerequisites:
- [[Ashnod's Altar]] and [[Cloud Key]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Cloud Key has Artifact (or Creature) chosen.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:1]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 1 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N008. Two sacrifices generate 4; two casts cost 3; net 1 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c145"></a>
===accordion
===panel: C145: Myr Retriever + Workshop Assistant + Ashnod's Altar + Foundry Inspector

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Ashnod's Altar]]
- [[Foundry Inspector]]

Prerequisites:
- [[Ashnod's Altar]] and [[Foundry Inspector]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:1]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 1 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N009. Two sacrifices generate 4; two casts cost 3; net 1 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c146"></a>
===accordion
===panel: C146: Myr Retriever + Workshop Assistant + Ashnod's Altar + Semblance Anvil

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Ashnod's Altar]]
- [[Semblance Anvil]]

Prerequisites:
- [[Ashnod's Altar]] and [[Semblance Anvil]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Semblance Anvil has an artifact or creature card imprinted; neither recycler is the imprinted card.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:1]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:0]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 3 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N010. Two sacrifices generate 4; two casts cost 1; net 3 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c147"></a>
===accordion
===panel: C147: Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Cloud Key

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]
- [[Cloud Key]]

Prerequisites:
- [[Krark-Clan Ironworks]] and [[Cloud Key]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Cloud Key has Artifact (or Creature) chosen.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:1]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 1 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N011. Two sacrifices generate 4; two casts cost 3; net 1 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c148"></a>
===accordion
===panel: C148: Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Foundry Inspector

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]
- [[Foundry Inspector]]

Prerequisites:
- [[Krark-Clan Ironworks]] and [[Foundry Inspector]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:1]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 1 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N012. Two sacrifices generate 4; two casts cost 3; net 1 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c149"></a>
===accordion
===panel: C149: Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Semblance Anvil

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]
- [[Semblance Anvil]]

Prerequisites:
- [[Krark-Clan Ironworks]] and [[Semblance Anvil]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Semblance Anvil has an artifact or creature card imprinted; neither recycler is the imprinted card.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:1]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:0]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 3 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N013. Two sacrifices generate 4; two casts cost 1; net 3 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c150"></a>
===accordion
===panel: C150: Myr Retriever + Workshop Assistant + Phyrexian Altar + Semblance Anvil

[[symbol:c]]

Cards Required:
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Phyrexian Altar]]
- [[Semblance Anvil]]

Prerequisites:
- [[Phyrexian Altar]] and [[Semblance Anvil]] on the battlefield.
- [[Myr Retriever]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Semblance Anvil has an artifact or creature card imprinted; neither recycler is the imprinted card.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Myr Retriever]] to [[Phyrexian Altar]], adding one mana of any color. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:1]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Phyrexian Altar]], adding one mana of any color. Return [[Myr Retriever]] with its death trigger.
4. Cast [[Myr Retriever]] for [[symbol:0]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much mana of chosen colors (net 1 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N014. Two sacrifices generate 2; two casts cost 1; net 1 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c151"></a>
===accordion
===panel: C151: Junk Diver + Workshop Assistant + Ashnod's Altar + Cloud Key

[[symbol:c]]

Cards Required:
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Ashnod's Altar]]
- [[Cloud Key]]

Prerequisites:
- [[Ashnod's Altar]] and [[Cloud Key]] on the battlefield.
- [[Junk Diver]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Cloud Key has Artifact (or Creature) chosen.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Junk Diver]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Return [[Junk Diver]] with its death trigger.
4. Cast [[Junk Diver]] for [[symbol:2]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Mana-neutral: no accumulating mana.

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N015. Two sacrifices generate 4; two casts cost 4; net 0 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c152"></a>
===accordion
===panel: C152: Junk Diver + Workshop Assistant + Ashnod's Altar + Foundry Inspector

[[symbol:c]]

Cards Required:
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Ashnod's Altar]]
- [[Foundry Inspector]]

Prerequisites:
- [[Ashnod's Altar]] and [[Foundry Inspector]] on the battlefield.
- [[Junk Diver]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Junk Diver]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Return [[Junk Diver]] with its death trigger.
4. Cast [[Junk Diver]] for [[symbol:2]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Mana-neutral: no accumulating mana.

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N016. Two sacrifices generate 4; two casts cost 4; net 0 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c153"></a>
===accordion
===panel: C153: Junk Diver + Workshop Assistant + Ashnod's Altar + Semblance Anvil

[[symbol:c]]

Cards Required:
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Ashnod's Altar]]
- [[Semblance Anvil]]

Prerequisites:
- [[Ashnod's Altar]] and [[Semblance Anvil]] on the battlefield.
- [[Junk Diver]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Semblance Anvil has an artifact or creature card imprinted; neither recycler is the imprinted card.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Junk Diver]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:1]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Ashnod's Altar]], adding [[symbol:c]][[symbol:c]]. Return [[Junk Diver]] with its death trigger.
4. Cast [[Junk Diver]] for [[symbol:1]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 2 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N017. Two sacrifices generate 4; two casts cost 2; net 2 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c154"></a>
===accordion
===panel: C154: Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Cloud Key

[[symbol:c]]

Cards Required:
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]
- [[Cloud Key]]

Prerequisites:
- [[Krark-Clan Ironworks]] and [[Cloud Key]] on the battlefield.
- [[Junk Diver]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Cloud Key has Artifact (or Creature) chosen.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Junk Diver]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Return [[Junk Diver]] with its death trigger.
4. Cast [[Junk Diver]] for [[symbol:2]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Mana-neutral: no accumulating mana.

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N018. Two sacrifices generate 4; two casts cost 4; net 0 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c155"></a>
===accordion
===panel: C155: Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Foundry Inspector

[[symbol:c]]

Cards Required:
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]
- [[Foundry Inspector]]

Prerequisites:
- [[Krark-Clan Ironworks]] and [[Foundry Inspector]] on the battlefield.
- [[Junk Diver]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Junk Diver]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:2]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Return [[Junk Diver]] with its death trigger.
4. Cast [[Junk Diver]] for [[symbol:2]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Mana-neutral: no accumulating mana.

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N019. Two sacrifices generate 4; two casts cost 4; net 0 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c156"></a>
===accordion
===panel: C156: Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Semblance Anvil

[[symbol:c]]

Cards Required:
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]
- [[Semblance Anvil]]

Prerequisites:
- [[Krark-Clan Ironworks]] and [[Semblance Anvil]] on the battlefield.
- [[Junk Diver]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Semblance Anvil has an artifact or creature card imprinted; neither recycler is the imprinted card.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Junk Diver]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:1]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Krark-Clan Ironworks]], adding [[symbol:c]][[symbol:c]]. Return [[Junk Diver]] with its death trigger.
4. Cast [[Junk Diver]] for [[symbol:1]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Arbitrarily much colorless mana (net 2 per two casts).

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N020. Two sacrifices generate 4; two casts cost 2; net 2 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- With Walking Ballista available, accumulated mana can be converted into damage. This payoff is not counted as a new core.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

<a id="c157"></a>
===accordion
===panel: C157: Junk Diver + Workshop Assistant + Phyrexian Altar + Semblance Anvil

[[symbol:c]]

Cards Required:
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Phyrexian Altar]]
- [[Semblance Anvil]]

Prerequisites:
- [[Phyrexian Altar]] and [[Semblance Anvil]] on the battlefield.
- [[Junk Diver]] on the battlefield and [[Workshop Assistant]] in your graveyard. The reverse starting arrangement also works with appropriate seed mana.
- Your main phase with an empty stack; both recursion targets can enter the graveyard and return to hand.
- Semblance Anvil has an artifact or creature card imprinted; neither recycler is the imprinted card.
- No additional mana is needed for the stated arrangement.

Steps:
1. Sacrifice [[Junk Diver]] to [[Phyrexian Altar]], adding one mana of any color. Target [[Workshop Assistant]] with its death trigger and return that card to your hand.
2. Cast [[Workshop Assistant]] for [[symbol:1]] using the reduction; let it resolve.
3. Sacrifice [[Workshop Assistant]] to [[Phyrexian Altar]], adding one mana of any color. Return [[Junk Diver]] with its death trigger.
4. Cast [[Junk Diver]] for [[symbol:1]]; let it resolve. The original battlefield/graveyard arrangement is restored.
5. Repeat, resolving each recursion trigger before the next cast.

Results:
- Arbitrarily many artifact-creature entries, deaths, sacrifices, graveyard-to-hand returns and spell casts.
- Mana-neutral: no accumulating mana.

Classification: Unbounded resource loop

Audit Notes:
- Previous audit ID: N021. Two sacrifices generate 2; two casts cost 2; net 0 per restored cycle.
- Both recyclers can return the other regardless of mana value. They cannot return themselves with their own death trigger.
- Keep Tecton off the battlefield for the unrestricted version, or account for every mandatory draw. Do not assume Out of the Tombs can replace those draws without disrupting the intended recursion targets.
- Ultron the Annihilator, Marionette Apprentice or Zulaport Cutthroat can provide separate lethal payoff extensions when kept on the battlefield.

===endpanel
===endaccordion

===endpanel
===endaccordion

===accordion
===panel: Tecton / Out of the Tombs configurations

**8 active outlet configurations.** Tecton is commander; the recyclable nontoken creature is an additional required resource. Keep Tecton on the battlefield, and resolve each mandatory draw replacement before continuing.

<a id="t001"></a>
===accordion
===panel: T001: Tecton, Malignant Ruin + Out of the Tombs + Ashnod's Altar

[[symbol:b]]

Cards Required:
- [[Tecton, Malignant Ruin]]
- [[Out of the Tombs]]
- [[Ashnod's Altar]]

Prerequisites:
- All three named permanents are on the battlefield.
- Your library is empty, and no replacement effect prevents Out of the Tombs from returning a creature card.
- You control **another nontoken creature** that can be sacrificed to the outlet and returned from your graveyard. It must survive as a card in the graveyard until the draw replacement resolves.
- Tecton remains on the battlefield and is not the sacrificed creature.
- Any necessary outlet tap/untap setup is available for the first activation.

Steps:
1. Sacrifice the returned nontoken creature to Ashnod's Altar for {C}{C}.
2. Sacrificing that other permanent triggers Tecton's mandatory draw ability.
3. Resolve Tecton's trigger. Since your library is empty, apply Out of the Tombs' replacement effect to return the sacrificed creature card from your graveyard to the battlefield instead of drawing.
4. The returned creature restores the initial creature resource. Repeat, retaining any surplus mana, counters or other results.

Results:
- Infinite colorless mana (+2 per cycle).

Classification: Unbounded resource loop.

Audit Notes:
- Requires an empty library and an additional recyclable nontoken body. This is an outlet configuration, not a distinct independent engine. Out of the Tombs makes you lose if no creature card can be returned for a replacement draw. Return is not a cast. Avoid extra sacrifices/draws without sufficient returnable bodies.

===endpanel
===endaccordion

<a id="t002"></a>
===accordion
===panel: T002: Tecton, Malignant Ruin + Out of the Tombs + Krark-Clan Ironworks

[[symbol:b]]

Cards Required:
- [[Tecton, Malignant Ruin]]
- [[Out of the Tombs]]
- [[Krark-Clan Ironworks]]

Prerequisites:
- All three named permanents are on the battlefield.
- Your library is empty, and no replacement effect prevents Out of the Tombs from returning a creature card.
- You control **another nontoken artifact creature** that can be sacrificed to the outlet and returned from your graveyard. It must survive as a card in the graveyard until the draw replacement resolves.
- Tecton remains on the battlefield and is not the sacrificed creature.
- Any necessary outlet tap/untap setup is available for the first activation.

Steps:
1. Sacrifice the returned nontoken artifact creature to Krark-Clan Ironworks for {C}{C}.
2. Sacrificing that other permanent triggers Tecton's mandatory draw ability.
3. Resolve Tecton's trigger. Since your library is empty, apply Out of the Tombs' replacement effect to return the sacrificed creature card from your graveyard to the battlefield instead of drawing.
4. The returned creature restores the initial creature resource. Repeat, retaining any surplus mana, counters or other results.

Results:
- Infinite colorless mana (+2 per cycle).

Classification: Unbounded resource loop.

Audit Notes:
- Requires an empty library and an additional recyclable nontoken body. This is an outlet configuration, not a distinct independent engine. Out of the Tombs makes you lose if no creature card can be returned for a replacement draw. Return is not a cast. Avoid extra sacrifices/draws without sufficient returnable bodies.

===endpanel
===endaccordion

<a id="t003"></a>
===accordion
===panel: T003: Tecton, Malignant Ruin + Out of the Tombs + Phyrexian Altar

[[symbol:b]]

Cards Required:
- [[Tecton, Malignant Ruin]]
- [[Out of the Tombs]]
- [[Phyrexian Altar]]

Prerequisites:
- All three named permanents are on the battlefield.
- Your library is empty, and no replacement effect prevents Out of the Tombs from returning a creature card.
- You control **another nontoken creature** that can be sacrificed to the outlet and returned from your graveyard. It must survive as a card in the graveyard until the draw replacement resolves.
- Tecton remains on the battlefield and is not the sacrificed creature.
- Any necessary outlet tap/untap setup is available for the first activation.

Steps:
1. Sacrifice the returned nontoken creature to Phyrexian Altar for one mana of any color.
2. Sacrificing that other permanent triggers Tecton's mandatory draw ability.
3. Resolve Tecton's trigger. Since your library is empty, apply Out of the Tombs' replacement effect to return the sacrificed creature card from your graveyard to the battlefield instead of drawing.
4. The returned creature restores the initial creature resource. Repeat, retaining any surplus mana, counters or other results.

Results:
- Infinite mana of chosen colors (+1 per cycle).

Classification: Unbounded resource loop.

Audit Notes:
- Requires an empty library and an additional recyclable nontoken body. This is an outlet configuration, not a distinct independent engine. Out of the Tombs makes you lose if no creature card can be returned for a replacement draw. Return is not a cast. Avoid extra sacrifices/draws without sufficient returnable bodies.

===endpanel
===endaccordion

<a id="t004"></a>
===accordion
===panel: T004: Tecton, Malignant Ruin + Out of the Tombs + Altar of Dementia

[[symbol:b]]

Cards Required:
- [[Tecton, Malignant Ruin]]
- [[Out of the Tombs]]
- [[Altar of Dementia]]

Prerequisites:
- All three named permanents are on the battlefield.
- Your library is empty, and no replacement effect prevents Out of the Tombs from returning a creature card.
- You control **another nontoken creature** that can be sacrificed to the outlet and returned from your graveyard. It must survive as a card in the graveyard until the draw replacement resolves.
- Tecton remains on the battlefield and is not the sacrificed creature.
- Any necessary outlet tap/untap setup is available for the first activation.

Steps:
1. Sacrifice the returned nontoken creature to Altar of Dementia, targeting a player. The mill effect is bounded by that player's library.
2. Sacrificing that other permanent triggers Tecton's mandatory draw ability.
3. Resolve Tecton's trigger. Since your library is empty, apply Out of the Tombs' replacement effect to return the sacrificed creature card from your graveyard to the battlefield instead of drawing.
4. The returned creature restores the initial creature resource. Repeat, retaining any surplus mana, counters or other results.

Results:
- Arbitrarily many creature ETBs and deaths; finite mill of a chosen player.

Classification: Unbounded loop with finite library-dependent output.

Audit Notes:
- Requires an empty library and an additional recyclable nontoken body. This is an outlet configuration, not a distinct independent engine. Out of the Tombs makes you lose if no creature card can be returned for a replacement draw. Return is not a cast. Avoid extra sacrifices/draws without sufficient returnable bodies.

===endpanel
===endaccordion

<a id="t005"></a>
===accordion
===panel: T005: Tecton, Malignant Ruin + Out of the Tombs + Carrion Feeder

[[symbol:b]]

Cards Required:
- [[Tecton, Malignant Ruin]]
- [[Out of the Tombs]]
- [[Carrion Feeder]]

Prerequisites:
- All three named permanents are on the battlefield.
- Your library is empty, and no replacement effect prevents Out of the Tombs from returning a creature card.
- You control **another nontoken creature** that can be sacrificed to the outlet and returned from your graveyard. It must survive as a card in the graveyard until the draw replacement resolves.
- Tecton remains on the battlefield and is not the sacrificed creature.
- Any necessary outlet tap/untap setup is available for the first activation.

Steps:
1. Sacrifice the returned nontoken creature to Carrion Feeder; put a +1/+1 counter on Carrion Feeder.
2. Sacrificing that other permanent triggers Tecton's mandatory draw ability.
3. Resolve Tecton's trigger. Since your library is empty, apply Out of the Tombs' replacement effect to return the sacrificed creature card from your graveyard to the battlefield instead of drawing.
4. The returned creature restores the initial creature resource. Repeat, retaining any surplus mana, counters or other results.

Results:
- Arbitrarily many +1/+1 counters on Carrion Feeder and creature ETBs/deaths.

Classification: Unbounded resource loop.

Audit Notes:
- Requires an empty library and an additional recyclable nontoken body. This is an outlet configuration, not a distinct independent engine. Out of the Tombs makes you lose if no creature card can be returned for a replacement draw. Return is not a cast. Avoid extra sacrifices/draws without sufficient returnable bodies.

===endpanel
===endaccordion

<a id="t006"></a>
===accordion
===panel: T006: Tecton, Malignant Ruin + Out of the Tombs + Arcbound Ravager

[[symbol:b]]

Cards Required:
- [[Tecton, Malignant Ruin]]
- [[Out of the Tombs]]
- [[Arcbound Ravager]]

Prerequisites:
- All three named permanents are on the battlefield.
- Your library is empty, and no replacement effect prevents Out of the Tombs from returning a creature card.
- You control **another nontoken artifact creature** that can be sacrificed to the outlet and returned from your graveyard. It must survive as a card in the graveyard until the draw replacement resolves.
- Tecton remains on the battlefield and is not the sacrificed creature.
- Any necessary outlet tap/untap setup is available for the first activation.

Steps:
1. Sacrifice the returned nontoken artifact creature to Arcbound Ravager; put a +1/+1 counter on Ravager.
2. Sacrificing that other permanent triggers Tecton's mandatory draw ability.
3. Resolve Tecton's trigger. Since your library is empty, apply Out of the Tombs' replacement effect to return the sacrificed creature card from your graveyard to the battlefield instead of drawing.
4. The returned creature restores the initial creature resource. Repeat, retaining any surplus mana, counters or other results.

Results:
- Arbitrarily many +1/+1 counters on Arcbound Ravager and artifact-creature ETBs/deaths.

Classification: Unbounded resource loop.

Audit Notes:
- Requires an empty library and an additional recyclable nontoken body. This is an outlet configuration, not a distinct independent engine. Out of the Tombs makes you lose if no creature card can be returned for a replacement draw. Return is not a cast. Avoid extra sacrifices/draws without sufficient returnable bodies.

===endpanel
===endaccordion

<a id="t007"></a>
===accordion
===panel: T007: Tecton, Malignant Ruin + Out of the Tombs + Blasting Station

[[symbol:b]]

Cards Required:
- [[Tecton, Malignant Ruin]]
- [[Out of the Tombs]]
- [[Blasting Station]]

Prerequisites:
- All three named permanents are on the battlefield.
- Your library is empty, and no replacement effect prevents Out of the Tombs from returning a creature card.
- You control **another nontoken creature** that can be sacrificed to the outlet and returned from your graveyard. It must survive as a card in the graveyard until the draw replacement resolves.
- Tecton remains on the battlefield and is not the sacrificed creature.
- Any necessary outlet tap/untap setup is available for the first activation.

Steps:
1. Tap Blasting Station and sacrifice the returned nontoken creature to deal 1 damage. Its return to the battlefield triggers Station to untap.
2. Sacrificing that other permanent triggers Tecton's mandatory draw ability.
3. Resolve Tecton's trigger. Since your library is empty, apply Out of the Tombs' replacement effect to return the sacrificed creature card from your graveyard to the battlefield instead of drawing.
4. The returned creature restores the initial creature resource. Repeat, retaining any surplus mana, counters or other results.

Results:
- Arbitrarily large damage to any targets and creature ETBs/deaths.

Classification: Unbounded resource loop.

Audit Notes:
- Requires an empty library and an additional recyclable nontoken body. This is an outlet configuration, not a distinct independent engine. Out of the Tombs makes you lose if no creature card can be returned for a replacement draw. Return is not a cast. Avoid extra sacrifices/draws without sufficient returnable bodies.

===endpanel
===endaccordion

<a id="t009"></a>
===accordion
===panel: T009: Tecton, Malignant Ruin + Out of the Tombs + Umbral Collar Zealot

[[symbol:b]]

Cards Required:
- [[Tecton, Malignant Ruin]]
- [[Out of the Tombs]]
- [[Umbral Collar Zealot]]

Prerequisites:
- All three named permanents are on the battlefield.
- Your library is empty, and no replacement effect prevents Out of the Tombs from returning a creature card.
- You control **another nontoken creature** that can be sacrificed to the outlet and returned from your graveyard. It must survive as a card in the graveyard until the draw replacement resolves.
- Tecton remains on the battlefield and is not the sacrificed creature.
- Any necessary outlet tap/untap setup is available for the first activation.

Steps:
1. Sacrifice the returned nontoken creature to Umbral Collar Zealot using its sacrifice ability, without requiring it to tap or consume mana each iteration.
2. Sacrificing that other permanent triggers Tecton's mandatory draw ability.
3. Resolve Tecton's trigger. Since your library is empty, apply Out of the Tombs' replacement effect to return the sacrificed creature card from your graveyard to the battlefield instead of drawing.
4. The returned creature restores the initial creature resource. Repeat, retaining any surplus mana, counters or other results.

Results:
- Arbitrarily many sacrifice events and associated Zealot effects.

Classification: Unbounded resource loop.

Audit Notes:
- Requires an empty library and an additional recyclable nontoken body. This is an outlet configuration, not a distinct independent engine. Out of the Tombs makes you lose if no creature card can be returned for a replacement draw. Return is not a cast. Avoid extra sacrifices/draws without sufficient returnable bodies.

===endpanel
===endaccordion

===endpanel
===endaccordion

===accordion
===panel: Card Index

Active configurations only, alphabetically sorted by named required card; generic fodder and optional payoffs are not indexed. Broodlord routes are indexed separately below. Historical archive: [archived-combos.md](archived-combos.md).

===accordion
===panel: Aetherflux Reservoir

- [C002](#c002): Sensei's Divining Top + Aetherflux Reservoir + Bolas's Citadel
- [C003](#c003): Warren Soultrader + Aetherflux Reservoir + Gravecrawler
- [C050](#c050): Metalwork Colossus + Warren Soultrader + Pitiless Plunderer + Aetherflux Reservoir
- [C051](#c051): Metalwork Colossus + Warren Soultrader + Aetherflux Reservoir + Stridehangar Automaton

===endpanel
===endaccordion

===accordion
===panel: Altar of Dementia

- [C004](#c004): Gravecrawler + Pitiless Plunderer + Altar of Dementia
- [C005](#c005): The Ghoul, Gunslinger + Gravecrawler + Altar of Dementia
- [C006](#c006): Pitiless Plunderer + Altar of Dementia + Stridehangar Automaton
- [C052](#c052): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Altar of Dementia
- [C053](#c053): Out of the Tombs + Skullclamp + Pitiless Plunderer + Altar of Dementia
- [T004](#t004): Tecton, Malignant Ruin + Out of the Tombs + Altar of Dementia

===endpanel
===endaccordion

===accordion
===panel: Arcbound Ravager

- [C007](#c007): Pitiless Plunderer + Stridehangar Automaton + Arcbound Ravager
- [C055](#c055): Out of the Tombs + Skullclamp + Pitiless Plunderer + Arcbound Ravager
- [T006](#t006): Tecton, Malignant Ruin + Out of the Tombs + Arcbound Ravager

===endpanel
===endaccordion

===accordion
===panel: Ashnod's Altar

- [C009](#c009): Gravecrawler + Pitiless Plunderer + Ashnod's Altar
- [C010](#c010): The Ghoul, Gunslinger + Gravecrawler + Ashnod's Altar
- [C011](#c011): Imotekh the Stormlord + Nim Deathmantle + Ashnod's Altar
- [C012](#c012): Nim Deathmantle + Ashnod's Altar + Marionette Apprentice
- [C014](#c014): Ultron the Annihilator + Nim Deathmantle + Ashnod's Altar
- [C015](#c015): Out of the Tombs + Skullclamp + Ashnod's Altar
- [C016](#c016): Pitiless Plunderer + Ashnod's Altar + Stridehangar Automaton
- [C017](#c017): The Ooze + Stridehangar Automaton + Ashnod's Altar
- [C059](#c059): Glaring Fleshraker + Ashnod's Altar + Myr Retriever + Junk Diver
- [C060](#c060): Glaring Fleshraker + Ashnod's Altar + Junk Diver + Workshop Assistant
- [C062](#c062): Glaring Fleshraker + Ashnod's Altar + Myr Retriever + Workshop Assistant
- [C064](#c064): Imotekh the Stormlord + Junk Diver + Myr Retriever + Ashnod's Altar
- [C065](#c065): Imotekh the Stormlord + Junk Diver + Workshop Assistant + Ashnod's Altar
- [C067](#c067): Imotekh the Stormlord + Myr Retriever + Workshop Assistant + Ashnod's Altar
- [C137](#c137): Myr Retriever + Junk Diver + Ashnod's Altar + Cloud Key
- [C138](#c138): Myr Retriever + Junk Diver + Ashnod's Altar + Foundry Inspector
- [C139](#c139): Myr Retriever + Junk Diver + Ashnod's Altar + Semblance Anvil
- [C144](#c144): Myr Retriever + Workshop Assistant + Ashnod's Altar + Cloud Key
- [C145](#c145): Myr Retriever + Workshop Assistant + Ashnod's Altar + Foundry Inspector
- [C146](#c146): Myr Retriever + Workshop Assistant + Ashnod's Altar + Semblance Anvil
- [C151](#c151): Junk Diver + Workshop Assistant + Ashnod's Altar + Cloud Key
- [C152](#c152): Junk Diver + Workshop Assistant + Ashnod's Altar + Foundry Inspector
- [C153](#c153): Junk Diver + Workshop Assistant + Ashnod's Altar + Semblance Anvil
- [T001](#t001): Tecton, Malignant Ruin + Out of the Tombs + Ashnod's Altar

===endpanel
===endaccordion

===accordion
===panel: Blasting Station

- [C018](#c018): Gravecrawler + Pitiless Plunderer + Blasting Station
- [C019](#c019): The Ghoul, Gunslinger + Gravecrawler + Blasting Station
- [C020](#c020): Pitiless Plunderer + Blasting Station + Stridehangar Automaton
- [C070](#c070): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Blasting Station
- [C104](#c104): Out of the Tombs + Skullclamp + Pitiless Plunderer + Blasting Station + Stitcher's Supplier
- [T007](#t007): Tecton, Malignant Ruin + Out of the Tombs + Blasting Station

===endpanel
===endaccordion

===accordion
===panel: Bolas's Citadel

- [C002](#c002): Sensei's Divining Top + Aetherflux Reservoir + Bolas's Citadel

===endpanel
===endaccordion

===accordion
===panel: Carrion Feeder

- [C021](#c021): Gravecrawler + Pitiless Plunderer + Carrion Feeder
- [C022](#c022): The Ghoul, Gunslinger + Gravecrawler + Carrion Feeder
- [C023](#c023): Pitiless Plunderer + Stridehangar Automaton + Carrion Feeder
- [C072](#c072): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Carrion Feeder
- [C073](#c073): Out of the Tombs + Skullclamp + Pitiless Plunderer + Carrion Feeder
- [T005](#t005): Tecton, Malignant Ruin + Out of the Tombs + Carrion Feeder

===endpanel
===endaccordion


===accordion
===panel: Cloud Key

- [C027](#c027): Sensei's Divining Top + Mystic Forge + Cloud Key
- [C137](#c137): Myr Retriever + Junk Diver + Ashnod's Altar + Cloud Key
- [C140](#c140): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Cloud Key
- [C144](#c144): Myr Retriever + Workshop Assistant + Ashnod's Altar + Cloud Key
- [C147](#c147): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Cloud Key
- [C151](#c151): Junk Diver + Workshop Assistant + Ashnod's Altar + Cloud Key
- [C154](#c154): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Cloud Key

===endpanel
===endaccordion

===accordion
===panel: Foundry Inspector

- [C030](#c030): Sensei's Divining Top + Foundry Inspector + Mystic Forge
- [C138](#c138): Myr Retriever + Junk Diver + Ashnod's Altar + Foundry Inspector
- [C141](#c141): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Foundry Inspector
- [C145](#c145): Myr Retriever + Workshop Assistant + Ashnod's Altar + Foundry Inspector
- [C148](#c148): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Foundry Inspector
- [C152](#c152): Junk Diver + Workshop Assistant + Ashnod's Altar + Foundry Inspector
- [C155](#c155): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Foundry Inspector

===endpanel
===endaccordion

===accordion
===panel: Glaring Fleshraker

- [C031](#c031): Sensei's Divining Top + Glaring Fleshraker + Mystic Forge
- [C059](#c059): Glaring Fleshraker + Ashnod's Altar + Myr Retriever + Junk Diver
- [C060](#c060): Glaring Fleshraker + Ashnod's Altar + Junk Diver + Workshop Assistant
- [C062](#c062): Glaring Fleshraker + Ashnod's Altar + Myr Retriever + Workshop Assistant
- [C083](#c083): Glaring Fleshraker + Myr Retriever + Junk Diver + Krark-Clan Ironworks
- [C084](#c084): Glaring Fleshraker + Junk Diver + Workshop Assistant + Krark-Clan Ironworks
- [C086](#c086): Glaring Fleshraker + Myr Retriever + Workshop Assistant + Krark-Clan Ironworks

===endpanel
===endaccordion

===accordion
===panel: Gravecrawler

- [C001](#c001): Gravecrawler + Phyrexian Altar
- [C003](#c003): Warren Soultrader + Aetherflux Reservoir + Gravecrawler
- [C004](#c004): Gravecrawler + Pitiless Plunderer + Altar of Dementia
- [C005](#c005): The Ghoul, Gunslinger + Gravecrawler + Altar of Dementia
- [C009](#c009): Gravecrawler + Pitiless Plunderer + Ashnod's Altar
- [C010](#c010): The Ghoul, Gunslinger + Gravecrawler + Ashnod's Altar
- [C018](#c018): Gravecrawler + Pitiless Plunderer + Blasting Station
- [C019](#c019): The Ghoul, Gunslinger + Gravecrawler + Blasting Station
- [C021](#c021): Gravecrawler + Pitiless Plunderer + Carrion Feeder
- [C022](#c022): The Ghoul, Gunslinger + Gravecrawler + Carrion Feeder
- [C032](#c032): Gravecrawler + Pitiless Plunderer + Umbral Collar Zealot
- [C033](#c033): Warren Soultrader + Gravecrawler + Sephiroth, Fabled SOLDIER
- [C034](#c034): The Ghoul, Gunslinger + Gravecrawler + Umbral Collar Zealot
- [C035](#c035): Warren Soultrader + Gravecrawler + Zulaport Cutthroat
- [C121](#c121): Marionette Apprentice + Warren Soultrader + Gravecrawler

===endpanel
===endaccordion

===accordion
===panel: Imotekh the Stormlord

- [C011](#c011): Imotekh the Stormlord + Nim Deathmantle + Ashnod's Altar
- [C037](#c037): Imotekh the Stormlord + Nim Deathmantle + Krark-Clan Ironworks
- [C038](#c038): Tortured Existence + Phyrexian Altar + Imotekh the Stormlord
- [C052](#c052): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Altar of Dementia
- [C064](#c064): Imotekh the Stormlord + Junk Diver + Myr Retriever + Ashnod's Altar
- [C065](#c065): Imotekh the Stormlord + Junk Diver + Workshop Assistant + Ashnod's Altar
- [C067](#c067): Imotekh the Stormlord + Myr Retriever + Workshop Assistant + Ashnod's Altar
- [C070](#c070): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Blasting Station
- [C072](#c072): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Carrion Feeder
- [C089](#c089): Imotekh the Stormlord + Junk Diver + Myr Retriever + Krark-Clan Ironworks
- [C090](#c090): Imotekh the Stormlord + Junk Diver + Workshop Assistant + Krark-Clan Ironworks
- [C092](#c092): Imotekh the Stormlord + Myr Retriever + Workshop Assistant + Krark-Clan Ironworks

===endpanel
===endaccordion

===accordion
===panel: Junk Diver

- [C059](#c059): Glaring Fleshraker + Ashnod's Altar + Myr Retriever + Junk Diver
- [C060](#c060): Glaring Fleshraker + Ashnod's Altar + Junk Diver + Workshop Assistant
- [C064](#c064): Imotekh the Stormlord + Junk Diver + Myr Retriever + Ashnod's Altar
- [C065](#c065): Imotekh the Stormlord + Junk Diver + Workshop Assistant + Ashnod's Altar
- [C083](#c083): Glaring Fleshraker + Myr Retriever + Junk Diver + Krark-Clan Ironworks
- [C084](#c084): Glaring Fleshraker + Junk Diver + Workshop Assistant + Krark-Clan Ironworks
- [C089](#c089): Imotekh the Stormlord + Junk Diver + Myr Retriever + Krark-Clan Ironworks
- [C090](#c090): Imotekh the Stormlord + Junk Diver + Workshop Assistant + Krark-Clan Ironworks
- [C137](#c137): Myr Retriever + Junk Diver + Ashnod's Altar + Cloud Key
- [C138](#c138): Myr Retriever + Junk Diver + Ashnod's Altar + Foundry Inspector
- [C139](#c139): Myr Retriever + Junk Diver + Ashnod's Altar + Semblance Anvil
- [C140](#c140): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Cloud Key
- [C141](#c141): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Foundry Inspector
- [C142](#c142): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Semblance Anvil
- [C143](#c143): Myr Retriever + Junk Diver + Phyrexian Altar + Semblance Anvil
- [C151](#c151): Junk Diver + Workshop Assistant + Ashnod's Altar + Cloud Key
- [C152](#c152): Junk Diver + Workshop Assistant + Ashnod's Altar + Foundry Inspector
- [C153](#c153): Junk Diver + Workshop Assistant + Ashnod's Altar + Semblance Anvil
- [C154](#c154): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Cloud Key
- [C155](#c155): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Foundry Inspector
- [C156](#c156): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Semblance Anvil
- [C157](#c157): Junk Diver + Workshop Assistant + Phyrexian Altar + Semblance Anvil

===endpanel
===endaccordion

===accordion
===panel: Krark-Clan Ironworks

- [C037](#c037): Imotekh the Stormlord + Nim Deathmantle + Krark-Clan Ironworks
- [C039](#c039): Ultron the Annihilator + Nim Deathmantle + Krark-Clan Ironworks
- [C040](#c040): Out of the Tombs + Skullclamp + Krark-Clan Ironworks
- [C041](#c041): Pitiless Plunderer + Stridehangar Automaton + Krark-Clan Ironworks
- [C042](#c042): The Ooze + Stridehangar Automaton + Krark-Clan Ironworks
- [C083](#c083): Glaring Fleshraker + Myr Retriever + Junk Diver + Krark-Clan Ironworks
- [C084](#c084): Glaring Fleshraker + Junk Diver + Workshop Assistant + Krark-Clan Ironworks
- [C086](#c086): Glaring Fleshraker + Myr Retriever + Workshop Assistant + Krark-Clan Ironworks
- [C089](#c089): Imotekh the Stormlord + Junk Diver + Myr Retriever + Krark-Clan Ironworks
- [C090](#c090): Imotekh the Stormlord + Junk Diver + Workshop Assistant + Krark-Clan Ironworks
- [C092](#c092): Imotekh the Stormlord + Myr Retriever + Workshop Assistant + Krark-Clan Ironworks
- [C140](#c140): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Cloud Key
- [C141](#c141): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Foundry Inspector
- [C142](#c142): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Semblance Anvil
- [C147](#c147): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Cloud Key
- [C148](#c148): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Foundry Inspector
- [C149](#c149): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Semblance Anvil
- [C154](#c154): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Cloud Key
- [C155](#c155): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Foundry Inspector
- [C156](#c156): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Semblance Anvil
- [T002](#t002): Tecton, Malignant Ruin + Out of the Tombs + Krark-Clan Ironworks

===endpanel
===endaccordion

===accordion
===panel: Marionette Apprentice

- [C012](#c012): Nim Deathmantle + Ashnod's Altar + Marionette Apprentice
- [C120](#c120): Marionette Apprentice + Nim Deathmantle + Phyrexian Altar + Pitiless Plunderer
- [C121](#c121): Marionette Apprentice + Warren Soultrader + Gravecrawler
- [C122](#c122): Marionette Apprentice + Warren Soultrader + Stridehangar Automaton

===endpanel
===endaccordion

===accordion
===panel: Metalwork Colossus

- [C050](#c050): Metalwork Colossus + Warren Soultrader + Pitiless Plunderer + Aetherflux Reservoir
- [C051](#c051): Metalwork Colossus + Warren Soultrader + Aetherflux Reservoir + Stridehangar Automaton

===endpanel
===endaccordion

===accordion
===panel: Myr Retriever

- [C059](#c059): Glaring Fleshraker + Ashnod's Altar + Myr Retriever + Junk Diver
- [C062](#c062): Glaring Fleshraker + Ashnod's Altar + Myr Retriever + Workshop Assistant
- [C064](#c064): Imotekh the Stormlord + Junk Diver + Myr Retriever + Ashnod's Altar
- [C067](#c067): Imotekh the Stormlord + Myr Retriever + Workshop Assistant + Ashnod's Altar
- [C083](#c083): Glaring Fleshraker + Myr Retriever + Junk Diver + Krark-Clan Ironworks
- [C086](#c086): Glaring Fleshraker + Myr Retriever + Workshop Assistant + Krark-Clan Ironworks
- [C089](#c089): Imotekh the Stormlord + Junk Diver + Myr Retriever + Krark-Clan Ironworks
- [C092](#c092): Imotekh the Stormlord + Myr Retriever + Workshop Assistant + Krark-Clan Ironworks
- [C137](#c137): Myr Retriever + Junk Diver + Ashnod's Altar + Cloud Key
- [C138](#c138): Myr Retriever + Junk Diver + Ashnod's Altar + Foundry Inspector
- [C139](#c139): Myr Retriever + Junk Diver + Ashnod's Altar + Semblance Anvil
- [C140](#c140): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Cloud Key
- [C141](#c141): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Foundry Inspector
- [C142](#c142): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Semblance Anvil
- [C143](#c143): Myr Retriever + Junk Diver + Phyrexian Altar + Semblance Anvil
- [C144](#c144): Myr Retriever + Workshop Assistant + Ashnod's Altar + Cloud Key
- [C145](#c145): Myr Retriever + Workshop Assistant + Ashnod's Altar + Foundry Inspector
- [C146](#c146): Myr Retriever + Workshop Assistant + Ashnod's Altar + Semblance Anvil
- [C147](#c147): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Cloud Key
- [C148](#c148): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Foundry Inspector
- [C149](#c149): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Semblance Anvil
- [C150](#c150): Myr Retriever + Workshop Assistant + Phyrexian Altar + Semblance Anvil

===endpanel
===endaccordion

===accordion
===panel: Mystic Forge

- [C027](#c027): Sensei's Divining Top + Mystic Forge + Cloud Key
- [C030](#c030): Sensei's Divining Top + Foundry Inspector + Mystic Forge
- [C031](#c031): Sensei's Divining Top + Glaring Fleshraker + Mystic Forge
- [C043](#c043): Sensei's Divining Top + Mystic Forge + Semblance Anvil

===endpanel
===endaccordion

===accordion
===panel: Nim Deathmantle

- [C011](#c011): Imotekh the Stormlord + Nim Deathmantle + Ashnod's Altar
- [C012](#c012): Nim Deathmantle + Ashnod's Altar + Marionette Apprentice
- [C014](#c014): Ultron the Annihilator + Nim Deathmantle + Ashnod's Altar
- [C037](#c037): Imotekh the Stormlord + Nim Deathmantle + Krark-Clan Ironworks
- [C039](#c039): Ultron the Annihilator + Nim Deathmantle + Krark-Clan Ironworks
- [C098](#c098): Ultron the Annihilator + Nim Deathmantle + Phyrexian Altar + Pitiless Plunderer
- [C120](#c120): Marionette Apprentice + Nim Deathmantle + Phyrexian Altar + Pitiless Plunderer

===endpanel
===endaccordion

===accordion
===panel: Out of the Tombs

- [C015](#c015): Out of the Tombs + Skullclamp + Ashnod's Altar
- [C040](#c040): Out of the Tombs + Skullclamp + Krark-Clan Ironworks
- [C044](#c044): Out of the Tombs + Skullclamp + Phyrexian Altar
- [C053](#c053): Out of the Tombs + Skullclamp + Pitiless Plunderer + Altar of Dementia
- [C055](#c055): Out of the Tombs + Skullclamp + Pitiless Plunderer + Arcbound Ravager
- [C073](#c073): Out of the Tombs + Skullclamp + Pitiless Plunderer + Carrion Feeder
- [C099](#c099): Out of the Tombs + Skullclamp + Pitiless Plunderer + Umbral Collar Zealot
- [C100](#c100): Out of the Tombs + Skullclamp + Warren Soultrader + Sephiroth, Fabled SOLDIER
- [C101](#c101): Out of the Tombs + Skullclamp + Warren Soultrader + Zulaport Cutthroat
- [C104](#c104): Out of the Tombs + Skullclamp + Pitiless Plunderer + Blasting Station + Stitcher's Supplier
- [T001](#t001): Tecton, Malignant Ruin + Out of the Tombs + Ashnod's Altar
- [T002](#t002): Tecton, Malignant Ruin + Out of the Tombs + Krark-Clan Ironworks
- [T003](#t003): Tecton, Malignant Ruin + Out of the Tombs + Phyrexian Altar
- [T004](#t004): Tecton, Malignant Ruin + Out of the Tombs + Altar of Dementia
- [T005](#t005): Tecton, Malignant Ruin + Out of the Tombs + Carrion Feeder
- [T006](#t006): Tecton, Malignant Ruin + Out of the Tombs + Arcbound Ravager
- [T007](#t007): Tecton, Malignant Ruin + Out of the Tombs + Blasting Station
- [T009](#t009): Tecton, Malignant Ruin + Out of the Tombs + Umbral Collar Zealot

===endpanel
===endaccordion

===accordion
===panel: Phyrexian Altar

- [C001](#c001): Gravecrawler + Phyrexian Altar
- [C038](#c038): Tortured Existence + Phyrexian Altar + Imotekh the Stormlord
- [C044](#c044): Out of the Tombs + Skullclamp + Phyrexian Altar
- [C045](#c045): Pitiless Plunderer + Phyrexian Altar + Stridehangar Automaton
- [C046](#c046): The Ooze + Stridehangar Automaton + Phyrexian Altar
- [C098](#c098): Ultron the Annihilator + Nim Deathmantle + Phyrexian Altar + Pitiless Plunderer
- [C120](#c120): Marionette Apprentice + Nim Deathmantle + Phyrexian Altar + Pitiless Plunderer
- [C143](#c143): Myr Retriever + Junk Diver + Phyrexian Altar + Semblance Anvil
- [C150](#c150): Myr Retriever + Workshop Assistant + Phyrexian Altar + Semblance Anvil
- [C157](#c157): Junk Diver + Workshop Assistant + Phyrexian Altar + Semblance Anvil
- [T003](#t003): Tecton, Malignant Ruin + Out of the Tombs + Phyrexian Altar

===endpanel
===endaccordion

===accordion
===panel: Pitiless Plunderer

- [C004](#c004): Gravecrawler + Pitiless Plunderer + Altar of Dementia
- [C006](#c006): Pitiless Plunderer + Altar of Dementia + Stridehangar Automaton
- [C007](#c007): Pitiless Plunderer + Stridehangar Automaton + Arcbound Ravager
- [C009](#c009): Gravecrawler + Pitiless Plunderer + Ashnod's Altar
- [C016](#c016): Pitiless Plunderer + Ashnod's Altar + Stridehangar Automaton
- [C018](#c018): Gravecrawler + Pitiless Plunderer + Blasting Station
- [C020](#c020): Pitiless Plunderer + Blasting Station + Stridehangar Automaton
- [C021](#c021): Gravecrawler + Pitiless Plunderer + Carrion Feeder
- [C023](#c023): Pitiless Plunderer + Stridehangar Automaton + Carrion Feeder
- [C032](#c032): Gravecrawler + Pitiless Plunderer + Umbral Collar Zealot
- [C041](#c041): Pitiless Plunderer + Stridehangar Automaton + Krark-Clan Ironworks
- [C045](#c045): Pitiless Plunderer + Phyrexian Altar + Stridehangar Automaton
- [C047](#c047): Pitiless Plunderer + Umbral Collar Zealot + Stridehangar Automaton
- [C050](#c050): Metalwork Colossus + Warren Soultrader + Pitiless Plunderer + Aetherflux Reservoir
- [C052](#c052): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Altar of Dementia
- [C053](#c053): Out of the Tombs + Skullclamp + Pitiless Plunderer + Altar of Dementia
- [C055](#c055): Out of the Tombs + Skullclamp + Pitiless Plunderer + Arcbound Ravager
- [C070](#c070): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Blasting Station
- [C072](#c072): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Carrion Feeder
- [C073](#c073): Out of the Tombs + Skullclamp + Pitiless Plunderer + Carrion Feeder
- [C098](#c098): Ultron the Annihilator + Nim Deathmantle + Phyrexian Altar + Pitiless Plunderer
- [C099](#c099): Out of the Tombs + Skullclamp + Pitiless Plunderer + Umbral Collar Zealot
- [C104](#c104): Out of the Tombs + Skullclamp + Pitiless Plunderer + Blasting Station + Stitcher's Supplier
- [C120](#c120): Marionette Apprentice + Nim Deathmantle + Phyrexian Altar + Pitiless Plunderer

===endpanel
===endaccordion

===accordion
===panel: Semblance Anvil

- [C043](#c043): Sensei's Divining Top + Mystic Forge + Semblance Anvil
- [C139](#c139): Myr Retriever + Junk Diver + Ashnod's Altar + Semblance Anvil
- [C142](#c142): Myr Retriever + Junk Diver + Krark-Clan Ironworks + Semblance Anvil
- [C143](#c143): Myr Retriever + Junk Diver + Phyrexian Altar + Semblance Anvil
- [C146](#c146): Myr Retriever + Workshop Assistant + Ashnod's Altar + Semblance Anvil
- [C149](#c149): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Semblance Anvil
- [C150](#c150): Myr Retriever + Workshop Assistant + Phyrexian Altar + Semblance Anvil
- [C153](#c153): Junk Diver + Workshop Assistant + Ashnod's Altar + Semblance Anvil
- [C156](#c156): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Semblance Anvil
- [C157](#c157): Junk Diver + Workshop Assistant + Phyrexian Altar + Semblance Anvil

===endpanel
===endaccordion

===accordion
===panel: Sensei's Divining Top

- [C002](#c002): Sensei's Divining Top + Aetherflux Reservoir + Bolas's Citadel
- [C027](#c027): Sensei's Divining Top + Mystic Forge + Cloud Key
- [C030](#c030): Sensei's Divining Top + Foundry Inspector + Mystic Forge
- [C031](#c031): Sensei's Divining Top + Glaring Fleshraker + Mystic Forge
- [C043](#c043): Sensei's Divining Top + Mystic Forge + Semblance Anvil

===endpanel
===endaccordion

===accordion
===panel: Sephiroth, Fabled SOLDIER

- [C033](#c033): Warren Soultrader + Gravecrawler + Sephiroth, Fabled SOLDIER
- [C048](#c048): Warren Soultrader + Stridehangar Automaton + Sephiroth, Fabled SOLDIER
- [C100](#c100): Out of the Tombs + Skullclamp + Warren Soultrader + Sephiroth, Fabled SOLDIER

===endpanel
===endaccordion

===accordion
===panel: Skullclamp

- [C015](#c015): Out of the Tombs + Skullclamp + Ashnod's Altar
- [C040](#c040): Out of the Tombs + Skullclamp + Krark-Clan Ironworks
- [C044](#c044): Out of the Tombs + Skullclamp + Phyrexian Altar
- [C053](#c053): Out of the Tombs + Skullclamp + Pitiless Plunderer + Altar of Dementia
- [C055](#c055): Out of the Tombs + Skullclamp + Pitiless Plunderer + Arcbound Ravager
- [C073](#c073): Out of the Tombs + Skullclamp + Pitiless Plunderer + Carrion Feeder
- [C099](#c099): Out of the Tombs + Skullclamp + Pitiless Plunderer + Umbral Collar Zealot
- [C100](#c100): Out of the Tombs + Skullclamp + Warren Soultrader + Sephiroth, Fabled SOLDIER
- [C101](#c101): Out of the Tombs + Skullclamp + Warren Soultrader + Zulaport Cutthroat
- [C104](#c104): Out of the Tombs + Skullclamp + Pitiless Plunderer + Blasting Station + Stitcher's Supplier

===endpanel
===endaccordion

===accordion
===panel: Stitcher's Supplier

- [C104](#c104): Out of the Tombs + Skullclamp + Pitiless Plunderer + Blasting Station + Stitcher's Supplier

===endpanel
===endaccordion

===accordion
===panel: Stridehangar Automaton

- [C006](#c006): Pitiless Plunderer + Altar of Dementia + Stridehangar Automaton
- [C007](#c007): Pitiless Plunderer + Stridehangar Automaton + Arcbound Ravager
- [C016](#c016): Pitiless Plunderer + Ashnod's Altar + Stridehangar Automaton
- [C017](#c017): The Ooze + Stridehangar Automaton + Ashnod's Altar
- [C020](#c020): Pitiless Plunderer + Blasting Station + Stridehangar Automaton
- [C023](#c023): Pitiless Plunderer + Stridehangar Automaton + Carrion Feeder
- [C041](#c041): Pitiless Plunderer + Stridehangar Automaton + Krark-Clan Ironworks
- [C042](#c042): The Ooze + Stridehangar Automaton + Krark-Clan Ironworks
- [C045](#c045): Pitiless Plunderer + Phyrexian Altar + Stridehangar Automaton
- [C046](#c046): The Ooze + Stridehangar Automaton + Phyrexian Altar
- [C047](#c047): Pitiless Plunderer + Umbral Collar Zealot + Stridehangar Automaton
- [C048](#c048): Warren Soultrader + Stridehangar Automaton + Sephiroth, Fabled SOLDIER
- [C049](#c049): Warren Soultrader + Zulaport Cutthroat + Stridehangar Automaton
- [C051](#c051): Metalwork Colossus + Warren Soultrader + Aetherflux Reservoir + Stridehangar Automaton
- [C122](#c122): Marionette Apprentice + Warren Soultrader + Stridehangar Automaton

===endpanel
===endaccordion

===accordion
===panel: Tecton, Malignant Ruin

- [T001](#t001): Tecton, Malignant Ruin + Out of the Tombs + Ashnod's Altar
- [T002](#t002): Tecton, Malignant Ruin + Out of the Tombs + Krark-Clan Ironworks
- [T003](#t003): Tecton, Malignant Ruin + Out of the Tombs + Phyrexian Altar
- [T004](#t004): Tecton, Malignant Ruin + Out of the Tombs + Altar of Dementia
- [T005](#t005): Tecton, Malignant Ruin + Out of the Tombs + Carrion Feeder
- [T006](#t006): Tecton, Malignant Ruin + Out of the Tombs + Arcbound Ravager
- [T007](#t007): Tecton, Malignant Ruin + Out of the Tombs + Blasting Station
- [T009](#t009): Tecton, Malignant Ruin + Out of the Tombs + Umbral Collar Zealot

===endpanel
===endaccordion

===accordion
===panel: The Ghoul, Gunslinger

- [C005](#c005): The Ghoul, Gunslinger + Gravecrawler + Altar of Dementia
- [C010](#c010): The Ghoul, Gunslinger + Gravecrawler + Ashnod's Altar
- [C019](#c019): The Ghoul, Gunslinger + Gravecrawler + Blasting Station
- [C022](#c022): The Ghoul, Gunslinger + Gravecrawler + Carrion Feeder
- [C034](#c034): The Ghoul, Gunslinger + Gravecrawler + Umbral Collar Zealot

===endpanel
===endaccordion

===accordion
===panel: The Ooze

- [C017](#c017): The Ooze + Stridehangar Automaton + Ashnod's Altar
- [C042](#c042): The Ooze + Stridehangar Automaton + Krark-Clan Ironworks
- [C046](#c046): The Ooze + Stridehangar Automaton + Phyrexian Altar

===endpanel
===endaccordion

===accordion
===panel: Tortured Existence

- [C038](#c038): Tortured Existence + Phyrexian Altar + Imotekh the Stormlord
- [C052](#c052): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Altar of Dementia
- [C070](#c070): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Blasting Station
- [C072](#c072): Tortured Existence + Pitiless Plunderer + Imotekh the Stormlord + Carrion Feeder

===endpanel
===endaccordion

===accordion
===panel: Ultron the Annihilator

- [C014](#c014): Ultron the Annihilator + Nim Deathmantle + Ashnod's Altar
- [C039](#c039): Ultron the Annihilator + Nim Deathmantle + Krark-Clan Ironworks
- [C098](#c098): Ultron the Annihilator + Nim Deathmantle + Phyrexian Altar + Pitiless Plunderer

===endpanel
===endaccordion

===accordion
===panel: Umbral Collar Zealot

- [C032](#c032): Gravecrawler + Pitiless Plunderer + Umbral Collar Zealot
- [C034](#c034): The Ghoul, Gunslinger + Gravecrawler + Umbral Collar Zealot
- [C047](#c047): Pitiless Plunderer + Umbral Collar Zealot + Stridehangar Automaton
- [C099](#c099): Out of the Tombs + Skullclamp + Pitiless Plunderer + Umbral Collar Zealot
- [T009](#t009): Tecton, Malignant Ruin + Out of the Tombs + Umbral Collar Zealot

===endpanel
===endaccordion

===accordion
===panel: Warren Soultrader

- [C003](#c003): Warren Soultrader + Aetherflux Reservoir + Gravecrawler
- [C033](#c033): Warren Soultrader + Gravecrawler + Sephiroth, Fabled SOLDIER
- [C035](#c035): Warren Soultrader + Gravecrawler + Zulaport Cutthroat
- [C048](#c048): Warren Soultrader + Stridehangar Automaton + Sephiroth, Fabled SOLDIER
- [C049](#c049): Warren Soultrader + Zulaport Cutthroat + Stridehangar Automaton
- [C050](#c050): Metalwork Colossus + Warren Soultrader + Pitiless Plunderer + Aetherflux Reservoir
- [C051](#c051): Metalwork Colossus + Warren Soultrader + Aetherflux Reservoir + Stridehangar Automaton
- [C100](#c100): Out of the Tombs + Skullclamp + Warren Soultrader + Sephiroth, Fabled SOLDIER
- [C101](#c101): Out of the Tombs + Skullclamp + Warren Soultrader + Zulaport Cutthroat
- [C121](#c121): Marionette Apprentice + Warren Soultrader + Gravecrawler
- [C122](#c122): Marionette Apprentice + Warren Soultrader + Stridehangar Automaton

===endpanel
===endaccordion

===accordion
===panel: Workshop Assistant

- [C060](#c060): Glaring Fleshraker + Ashnod's Altar + Junk Diver + Workshop Assistant
- [C062](#c062): Glaring Fleshraker + Ashnod's Altar + Myr Retriever + Workshop Assistant
- [C065](#c065): Imotekh the Stormlord + Junk Diver + Workshop Assistant + Ashnod's Altar
- [C067](#c067): Imotekh the Stormlord + Myr Retriever + Workshop Assistant + Ashnod's Altar
- [C084](#c084): Glaring Fleshraker + Junk Diver + Workshop Assistant + Krark-Clan Ironworks
- [C086](#c086): Glaring Fleshraker + Myr Retriever + Workshop Assistant + Krark-Clan Ironworks
- [C090](#c090): Imotekh the Stormlord + Junk Diver + Workshop Assistant + Krark-Clan Ironworks
- [C092](#c092): Imotekh the Stormlord + Myr Retriever + Workshop Assistant + Krark-Clan Ironworks
- [C144](#c144): Myr Retriever + Workshop Assistant + Ashnod's Altar + Cloud Key
- [C145](#c145): Myr Retriever + Workshop Assistant + Ashnod's Altar + Foundry Inspector
- [C146](#c146): Myr Retriever + Workshop Assistant + Ashnod's Altar + Semblance Anvil
- [C147](#c147): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Cloud Key
- [C148](#c148): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Foundry Inspector
- [C149](#c149): Myr Retriever + Workshop Assistant + Krark-Clan Ironworks + Semblance Anvil
- [C150](#c150): Myr Retriever + Workshop Assistant + Phyrexian Altar + Semblance Anvil
- [C151](#c151): Junk Diver + Workshop Assistant + Ashnod's Altar + Cloud Key
- [C152](#c152): Junk Diver + Workshop Assistant + Ashnod's Altar + Foundry Inspector
- [C153](#c153): Junk Diver + Workshop Assistant + Ashnod's Altar + Semblance Anvil
- [C154](#c154): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Cloud Key
- [C155](#c155): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Foundry Inspector
- [C156](#c156): Junk Diver + Workshop Assistant + Krark-Clan Ironworks + Semblance Anvil
- [C157](#c157): Junk Diver + Workshop Assistant + Phyrexian Altar + Semblance Anvil

===endpanel
===endaccordion

===accordion
===panel: Zulaport Cutthroat

- [C035](#c035): Warren Soultrader + Gravecrawler + Zulaport Cutthroat
- [C049](#c049): Warren Soultrader + Zulaport Cutthroat + Stridehangar Automaton
- [C101](#c101): Out of the Tombs + Skullclamp + Warren Soultrader + Zulaport Cutthroat

===endpanel
===endaccordion

===endpanel
===endaccordion


===accordion
===panel: Hoarding Broodlord — deterministic assembly routes

Four documented routes: two self-contained payoff variants and two conditional routes. Not included in the 98 core count.

<a id="hb001"></a>
===accordion
===panel: HB001: Broodlord into Zulaport Cutthroat / Gravecrawler

[[symbol:b]]

Cards Required:
- [[Hoarding Broodlord]]
- [[Saw in Half]]
- [[Buried Alive]]
- [[Victimize]]
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Zulaport Cutthroat]]

Prerequisites:
- Broodlord has just entered untapped; other named cards are in the library.
- Six generic mana; at least two life; main phase; no opposing interaction or graveyard restrictions.
- Tecton absent or all mandatory draws safely handled.

Visual sequence:

```text
                  Hoarding Broodlord
                          │
                     ETB: Tutor
                          │
                     Saw in Half
                  Convoke + pay {2}
                          │
              ┌───────────┴───────────┐
              │                       │
       Broodlord Copy 1        Broodlord Copy 2
              │                       │
         ETB: Tutor              ETB: Tutor
              │                       │
         Buried Alive              Victimize
      Convoke + pay {2}       Convoke + pay {2}
              │                       │
     ┌────────┼────────┐              │
     │        │        │              │
   Warren   Zulaport  Gravecrawler    │
 Soultrader Cutthroat      │          │
     │        │            │          │
     └────────┴────────────┴──► Graveyard
                                   │
                          Resolve Victimize
                          Sacrifice one copy
                                   │
                       ┌───────────┴──────────┐
                       │                      │
                Warren Soultrader      Zulaport Cutthroat
                       │                      │
            Sacrifice remaining copy          │
                       │                      │
                   Treasure              Life drain
                       │
                  Generate {B}
                       │
                Cast Gravecrawler
                       │
              ┌────────▼─────────┐
              │   Gravecrawler   │◄─────────┐
              └────────┬─────────┘          │
                       │                    │
              Sacrifice to Soultrader       │
                  Pay 1 life                │
                       │                    │
              ┌────────┴────────┐           │
              │                 │           │
          Treasure       Zulaport trigger   │
              │                 │           │
         Generate {B}     Gain 1 life       │
              │          Opponents lose 1   │
              │                             │
              └──── Recast Gravecrawler ────┘

                     REPEAT UNTIL LETHAL
```

Steps:
1. Exile Saw in Half with Broodlord. Tap Broodlord for the black portion and pay two generic to cast Saw targeting it.
2. Create two untapped 4/3 Broodlord copies. Exile Buried Alive and Victimize with their triggers.
3. Tap one copy and pay two generic to cast Buried Alive; put Warren Soultrader, Gravecrawler and Zulaport Cutthroat into the graveyard.
4. Tap the other copy and pay two generic to cast Victimize targeting Soultrader and the drain creature. Sacrifice one copy on resolution; return both creatures tapped.
5. Sacrifice the surviving copy to Soultrader, paying one life. Resolve the drain trigger to regain one life, then create a Treasure.
6. Sacrifice Treasure for black mana and cast Gravecrawler from the graveyard (Soultrader is a Zombie).
7. Repeat Soultrader sacrifice, drain, Treasure payment and Gravecrawler cast.

Results:
- Arbitrarily many death, sacrifice, cast and entry triggers; lethal life loss. No net mana or life surplus.

Classification: Deterministic winning assembly route.

Audit Notes:
- Jet Medallion reduces the six generic to three. Extra untapped creatures each pay one generic, down to zero. Soultrader does not tap. The surviving Broodlord is sacrificed only after Victimize resolves. This is a variant of the same assembly family, not a new independent core.

===endpanel
===endaccordion

<a id="hb006"></a>
===accordion
===panel: HB006: Broodlord into Sephiroth, Fabled SOLDIER / Gravecrawler

[[symbol:b]]

Cards Required:
- [[Hoarding Broodlord]]
- [[Saw in Half]]
- [[Buried Alive]]
- [[Victimize]]
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Sephiroth, Fabled SOLDIER]]

Prerequisites:
- Broodlord has just entered untapped; other named cards are in the library.
- Six generic mana; at least two life; main phase; no opposing interaction or graveyard restrictions.
- Tecton absent or all mandatory draws safely handled.

Steps:
1. Exile Saw in Half with Broodlord. Tap Broodlord for the black portion and pay two generic to cast Saw targeting it.
2. Create two untapped 4/3 Broodlord copies. Exile Buried Alive and Victimize with their triggers.
3. Tap one copy and pay two generic to cast Buried Alive; put Warren Soultrader, Gravecrawler and Sephiroth, Fabled SOLDIER into the graveyard.
4. Tap the other copy and pay two generic to cast Victimize targeting Soultrader and the drain creature. Sacrifice one copy on resolution; return both creatures tapped.
5. Sacrifice the surviving copy to Soultrader, paying one life. Resolve the drain trigger to regain one life, then create a Treasure.
6. Sacrifice Treasure for black mana and cast Gravecrawler from the graveyard (Soultrader is a Zombie).
7. Repeat Soultrader sacrifice, drain, Treasure payment and Gravecrawler cast.

Results:
- Arbitrarily many death, sacrifice, cast and entry triggers; lethal life loss. No net mana or life surplus.

Classification: Deterministic winning assembly route.

Audit Notes:
- For Sephiroth, decline the optional ETB sacrifice; target opponents and transform on the fourth resolved death trigger, then use the emblem. Jet Medallion reduces the six generic to three. Extra untapped creatures each pay one generic, down to zero. Soultrader does not tap. The surviving Broodlord is sacrificed only after Victimize resolves. This is a variant of the same assembly family, not a new independent core.

===endpanel
===endaccordion

<a id="hb007"></a>
===accordion
===panel: HB007: Broodlord with established drain payoff

[[symbol:b]]

Cards Required:
- [[Hoarding Broodlord]]
- [[Saw in Half]]
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Zulaport Cutthroat]]

Prerequisites:
- Zulaport already on battlefield; Broodlord enters untapped; Saw, Soultrader and Gravecrawler in library.
- Four generic mana using only Broodlord copies for convoke; at least two life; Tecton absent or draws managed.

Steps:
1. Tutor Saw; convoke Broodlord and pay two generic to destroy it.
2. Tutor Soultrader and Gravecrawler with copies.
3. Convoke one copy and pay two generic to cast Soultrader.
4. Convoke other copy to cast Gravecrawler for zero mana.
5. Sacrifice Gravecrawler to Soultrader, resolve drain, use Treasure to recast it. Repeat.

Results:
- Lethal drain.

Classification: Deterministic winning assembly route.

Audit Notes:
- Conditional route, not a Broodlord-only start. Sephiroth front face or emblem can substitute for Zulaport. Jet Medallion reduces cost to two generic. The existing untapped Zulaport can itself reduce the cost by one generic, and other untapped creatures reduce it further.

===endpanel
===endaccordion

<a id="hb008"></a>
===accordion
===panel: HB008: Broodlord with Gravecrawler already available

[[symbol:b]]

Cards Required:
- [[Hoarding Broodlord]]
- [[Saw in Half]]
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Zulaport Cutthroat]]

Prerequisites:
- Gravecrawler in hand or graveyard; Broodlord enters untapped; other named cards in library.
- Five generic mana; at least two life; Tecton absent or draws managed.

Steps:
1. Tutor Saw; convoke Broodlord and pay two generic.
2. Tutor Soultrader and Zulaport with copies.
3. Convoke one copy and pay two generic for Soultrader; convoke other copy and pay one generic for Zulaport.
4. Sacrifice a copy to Soultrader; drain offsets life cost; use Treasure to cast Gravecrawler.
5. Repeat sacrifice, drain and recast loop.

Results:
- Lethal drain.

Classification: Deterministic winning assembly route.

Audit Notes:
- Conditional route. Jet Medallion reduces cost to two generic. Sephiroth is a substitute at one additional generic. Not an independent engine.

===endpanel
===endaccordion

===endpanel
===endaccordion

===accordion
===panel: Scarab Swarm — finite resource extensions

- [CS001](#cs001): Krark-Clan Ironworks
- [CS002](#cs002): Ashnod's Altar
- [CS003](#cs003): Deathmantle / Ashnod's Altar
- [CS004](#cs004): Deathmantle / KCI
- [CS005](#cs005): Saw in Half
- [CS006](#cs006): Glaring Fleshraker
- [CS007](#cs007): Stridehangar Automaton
- [CS008](#cs008): Hoarding Broodlord
- [CS009](#cs009): Skullclamp
- [CS010](#cs010): Tecton / Out of the Tombs

<a id="cs001"></a>
===accordion
===panel: CS001: Canoptek Scarab Swarm + Krark-Clan Ironworks

Cards Required:
- [[Canoptek Scarab Swarm]]
- [[Krark-Clan Ironworks]]

Steps:
- Cast Swarm; exile a target player’s graveyard and create N Insects for qualifying cards. Sacrifice Swarm and Insects to KCI.

Results:
- 2(N+1) colorless mana; net 2N−2 after the unreduced casting cost.

Classification: Resource extension; not an additional independent core combo.

===endpanel
===endaccordion

<a id="cs002"></a>
===accordion
===panel: CS002: Canoptek Scarab Swarm + Ashnod's Altar

Cards Required:
- [[Canoptek Scarab Swarm]]
- [[Ashnod's Altar]]

Steps:
- Cast Swarm; exile a target player’s graveyard and create N Insects. Sacrifice Swarm and Insects to the Altar.

Results:
- 2(N+1) colorless mana; net 2N−2 after the unreduced casting cost.

Classification: Resource extension; not an additional independent core combo.

===endpanel
===endaccordion

<a id="cs003"></a>
===accordion
===panel: CS003: Canoptek Scarab Swarm + Deathmantle / Ashnod's Altar

Cards Required:
- [[Canoptek Scarab Swarm]]
- [[Nim Deathmantle]]
- [[Ashnod's Altar]]

Steps:
- With Swarm and an Insect in play, sacrifice Swarm, then sacrifice the Insect while Deathmantle’s trigger is pending. Pay four to return Swarm and resolve its ETB. Repeat while qualifying graveyard fuel or spare Insects remain.

Results:
- Repeated ETBs and graveyard exile; finite without replenishment.

Classification: Resource extension; not an additional independent core combo.

===endpanel
===endaccordion

<a id="cs004"></a>
===accordion
===panel: CS004: Canoptek Scarab Swarm + Deathmantle / KCI

Cards Required:
- [[Canoptek Scarab Swarm]]
- [[Nim Deathmantle]]
- [[Krark-Clan Ironworks]]

Steps:
- With Swarm and an Insect in play, sacrifice Swarm, then the Insect while Deathmantle’s trigger is pending. Pay four to return Swarm and resolve its ETB. Repeat while fuel remains.

Results:
- Repeated ETBs and graveyard exile; finite without replenishment.

Classification: Resource extension; not an additional independent core combo.

===endpanel
===endaccordion

<a id="cs005"></a>
===accordion
===panel: CS005: Canoptek Scarab Swarm + Saw in Half

Cards Required:
- [[Canoptek Scarab Swarm]]
- [[Saw in Half]]

Steps:
- Cast Saw targeting Swarm. If it dies, create two copies and resolve their ETBs, targeting different graveyards where useful.

Results:
- Two additional ETBs and N Insects; with KCI or Ashnod’s Altar, 2(N+2) colorless mana before Saw’s cost. Supply black mana separately.

Classification: Resource extension; not an additional independent core combo.

===endpanel
===endaccordion

<a id="cs006"></a>
===accordion
===panel: CS006: Canoptek Scarab Swarm + Glaring Fleshraker

Cards Required:
- [[Canoptek Scarab Swarm]]
- [[Glaring Fleshraker]]

Steps:
- Keep Fleshraker in play as Swarm and its Insects enter.

Results:
- One damage to each opponent per other colorless permanent entering; lethal only with enough entries.

Classification: Resource extension; not an additional independent core combo.

===endpanel
===endaccordion

<a id="cs007"></a>
===accordion
===panel: CS007: Canoptek Scarab Swarm + Stridehangar Automaton

Cards Required:
- [[Canoptek Scarab Swarm]]
- [[Stridehangar Automaton]]

Steps:
- Resolve Swarm’s ETB with Automaton in play and at least one qualifying card exiled.

Results:
- One additional Thopter per qualifying artifact-token creation event, not per Insect.

Classification: Resource extension; not an additional independent core combo.

===endpanel
===endaccordion

<a id="cs008"></a>
===accordion
===panel: CS008: Canoptek Scarab Swarm + Hoarding Broodlord

Cards Required:
- [[Canoptek Scarab Swarm]]
- [[Hoarding Broodlord]]

Steps:
- Resolve Swarm’s ETB, then tap available creatures to convoke Broodlord or spells cast from exile while Broodlord is present.

Results:
- Each untapped colorless creature pays one generic mana, not black or explicit colorless mana.

Classification: Resource extension; not an additional independent core combo.

===endpanel
===endaccordion

<a id="cs009"></a>
===accordion
===panel: CS009: Canoptek Scarab Swarm + Skullclamp

Cards Required:
- [[Canoptek Scarab Swarm]]
- [[Skullclamp]]

Steps:
- Equip an unbuffed 1/1 Insect for one mana; it dies from zero toughness. Repeat with available Insects.

Results:
- Two cards per Insect; state-based death is not a sacrifice.

Classification: Resource extension; not an additional independent core combo.

===endpanel
===endaccordion

<a id="cs010"></a>
===accordion
===panel: CS010: Canoptek Scarab Swarm + Tecton / Out of the Tombs

Cards Required:
- [[Canoptek Scarab Swarm]]
- [[Tecton, Malignant Ruin]]
- [[Out of the Tombs]]

Steps:
- With empty library and a free creature sacrifice outlet, sacrifice Swarm and resolve Tecton’s draw replacement to return it. Resolve its ETB, avoiding your own recursion fuel. Repeat as desired.

Results:
- Repeatable ETBs through an existing engine; graveyard exile output is finite.

Classification: Resource extension; not an additional independent core combo.

===endpanel
===endaccordion

===endpanel
===endaccordion

===accordion
===panel: Broodlord route card index

- [[Buried Alive]]: [HB001](#hb001), [HB006](#hb006)
- [[Gravecrawler]]: [HB001](#hb001), [HB006](#hb006), [HB007](#hb007), [HB008](#hb008)
- [[Hoarding Broodlord]]: [HB001](#hb001), [HB006](#hb006), [HB007](#hb007), [HB008](#hb008)
- [[Saw in Half]]: [HB001](#hb001), [HB006](#hb006), [HB007](#hb007), [HB008](#hb008)
- [[Sephiroth, Fabled SOLDIER]]: [HB006](#hb006)
- [[Victimize]]: [HB001](#hb001), [HB006](#hb006)
- [[Warren Soultrader]]: [HB001](#hb001), [HB006](#hb006), [HB007](#hb007), [HB008](#hb008)
- [[Zulaport Cutthroat]]: [HB001](#hb001), [HB007](#hb007), [HB008](#hb008)

===endpanel
===endaccordion

Sources for targeted audit: [Wizards MOM release notes](https://media.wizards.com/2023/downloads/MOM_Release_Notes/EN_MTGMOM_ReleaseNotes_20230412.pdf), [Broodlord rulings](https://mtg.wtf/card/mom/360/Hoarding-Broodlord), [Sephiroth loop](https://commanderspellbook.com/combo/2577-5670-6578/), [Wizards 40K release notes](https://magic.wizards.com/en/news/feature/warhammer-40000-commander-release-notes-2022-09-19).
