===accordion
===panel: Current Audit Summary

**Tecton, Malignant Ruin — current assembly routes and audit appendix**

Latest confirmed list: Scrap Trawler removed; Dark Confidant added. Sidisi, Vile Entomber, Will of the Abzan and Ultron the Annihilator are retained in the 99.

| Category | Count |
|---|---:|
| Active core configurations (C) | 92 |
| Active Tecton outlet configurations (T) | 8 |
| Total named configurations | 100 |
| Conditionally repeatable | 92 |
| Finite | 8 |
| New recycler/reducer configurations (C137–C157) | 21 |
| New Vile Entomber assembly routes | 15 |
| New Sidisi assembly routes | 15 |
| Total current tutor assembly routes | 30 |
| Active Voq routes | 0 |
| Archived Voq routes | 156 |
| Archived core configurations in combos.md | 55 |

The 30 assembly routes are separate from the 100 named configurations; do not add them and call the total independent combos. The 21 new recycler lines include 16 with net-positive mana and five mana-neutral lines. The earlier 365 extension entries have not been newly audited and are not included here.

Current rules caveats:
- Tecton has a mandatory draw trigger for each other permanent sacrificed. For ordinary C loops, leave Tecton off the battlefield or account for every draw and its replacement; no automatic infinite card draw is assumed.
- Out of the Tombs replaces an empty-library draw with a creature return. If no creature can be returned, you lose. Extra Treasure/token sacrifices and Skullclamp draws require separate accounting.
- Dark Confidant puts the revealed card into your hand, not via drawing. It does not trigger Out of the Tombs' draw replacement and has no new deterministic core identified here.
- Warren Soultrader with Marionette Apprentice alone as the payoff is finite, not life-neutral; life is paid on every cycle. C121 and C122 retain their life budget.
- Sidisi can exploit herself, but that removes her Zombie role. Vile Entomber must stay if it supplies the Zombie permission. Other core prerequisites and the first black mana remain necessary.
- Lively Dirge can put Sidisi in the graveyard, but its reanimation mode cannot return a mana-value-five creature. It can return Vile Entomber alone.
- Tecton is listed as unreleased until February 5, 2027 in the card reference checked for this update; these configurations assume preview rules text and casual permission until legal.

Scope: this update reconciles the uploaded templates to the previous delta audit and checks new mana accounting, named sets, IDs, and route links. It does not re-certify every inherited interaction against every Oracle text, prove exhaustive completeness, or recalculate historical payoff extensions.

Sources: supplied `combos(20261129-170932).md`, `appendix(2).md`, previous `tecton_rules_assembly_audit.md`, and latest confirmed decklist. Targeted card references: [Tecton](https://www.mtg.wtf/card/nau/121/Tecton-Malignant-Ruin), [Out of the Tombs](https://t-deck.com/card/out-of-the-tombs), [Ultron](https://mtg.wtf/card/msc/668/Ultron-the-Annihilator).

===endpanel
===endaccordion

===accordion
===panel: Gravecrawler Tutor Assembly Routes

**30 active conditional assembly routes (A001–A030).** The Cards Required section includes the tutor and all named core cards, including the searched Gravecrawler. These are not new engines.

<a id="a001"></a>
===accordion
===panel: A001: Vile Entomber finding Gravecrawler — C001

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[Gravecrawler]]
- [[Phyrexian Altar]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C001](combos.md#c001) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C001](combos.md#c001) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The tutor can supply the otherwise-generic additional Zombie while remaining on the battlefield.

===endpanel
===endaccordion

<a id="a002"></a>
===accordion
===panel: A002: Sidisi, Undead Vizier finding Gravecrawler — C001

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[Gravecrawler]]
- [[Phyrexian Altar]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C001](combos.md#c001) still apply.
- To use Sidisi as the additional Zombie, control another expendable creature to exploit. If Sidisi exploits herself, a different Zombie must remain available.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C001](combos.md#c001) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The tutor can supply the otherwise-generic additional Zombie while remaining on the battlefield.

===endpanel
===endaccordion

<a id="a003"></a>
===accordion
===panel: A003: Vile Entomber finding Gravecrawler — C003

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[Warren Soultrader]]
- [[Aetherflux Reservoir]]
- [[Gravecrawler]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C003](combos.md#c003) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C003](combos.md#c003) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a004"></a>
===accordion
===panel: A004: Sidisi, Undead Vizier finding Gravecrawler — C003

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[Warren Soultrader]]
- [[Aetherflux Reservoir]]
- [[Gravecrawler]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C003](combos.md#c003) still apply.
- A named base creature already supplies the Zombie requirement; Sidisi may exploit herself. Alternatively exploit expendable fodder, keeping essential pieces alive.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C003](combos.md#c003) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a005"></a>
===accordion
===panel: A005: Vile Entomber finding Gravecrawler — C004

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C004](combos.md#c004) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C004](combos.md#c004) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The tutor can supply the otherwise-generic additional Zombie while remaining on the battlefield.

===endpanel
===endaccordion

<a id="a006"></a>
===accordion
===panel: A006: Sidisi, Undead Vizier finding Gravecrawler — C004

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C004](combos.md#c004) still apply.
- To use Sidisi as the additional Zombie, control another expendable creature to exploit. If Sidisi exploits herself, a different Zombie must remain available.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C004](combos.md#c004) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The tutor can supply the otherwise-generic additional Zombie while remaining on the battlefield.

===endpanel
===endaccordion

<a id="a007"></a>
===accordion
===panel: A007: Vile Entomber finding Gravecrawler — C005

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Altar of Dementia]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C005](combos.md#c005) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C005](combos.md#c005) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a008"></a>
===accordion
===panel: A008: Sidisi, Undead Vizier finding Gravecrawler — C005

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Altar of Dementia]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C005](combos.md#c005) still apply.
- A named base creature already supplies the Zombie requirement; Sidisi may exploit herself. Alternatively exploit expendable fodder, keeping essential pieces alive.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C005](combos.md#c005) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a009"></a>
===accordion
===panel: A009: Vile Entomber finding Gravecrawler — C009

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Ashnod's Altar]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C009](combos.md#c009) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C009](combos.md#c009) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The tutor can supply the otherwise-generic additional Zombie while remaining on the battlefield.

===endpanel
===endaccordion

<a id="a010"></a>
===accordion
===panel: A010: Sidisi, Undead Vizier finding Gravecrawler — C009

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Ashnod's Altar]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C009](combos.md#c009) still apply.
- To use Sidisi as the additional Zombie, control another expendable creature to exploit. If Sidisi exploits herself, a different Zombie must remain available.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C009](combos.md#c009) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The tutor can supply the otherwise-generic additional Zombie while remaining on the battlefield.

===endpanel
===endaccordion

<a id="a011"></a>
===accordion
===panel: A011: Vile Entomber finding Gravecrawler — C010

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Ashnod's Altar]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C010](combos.md#c010) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C010](combos.md#c010) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a012"></a>
===accordion
===panel: A012: Sidisi, Undead Vizier finding Gravecrawler — C010

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Ashnod's Altar]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C010](combos.md#c010) still apply.
- A named base creature already supplies the Zombie requirement; Sidisi may exploit herself. Alternatively exploit expendable fodder, keeping essential pieces alive.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C010](combos.md#c010) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a013"></a>
===accordion
===panel: A013: Vile Entomber finding Gravecrawler — C018

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Blasting Station]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C018](combos.md#c018) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C018](combos.md#c018) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The tutor can supply the otherwise-generic additional Zombie while remaining on the battlefield.
- Blasting Station must be untapped for its first activation; Gravecrawler entering can supply the untap.

===endpanel
===endaccordion

<a id="a014"></a>
===accordion
===panel: A014: Sidisi, Undead Vizier finding Gravecrawler — C018

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Blasting Station]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C018](combos.md#c018) still apply.
- To use Sidisi as the additional Zombie, control another expendable creature to exploit. If Sidisi exploits herself, a different Zombie must remain available.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C018](combos.md#c018) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The tutor can supply the otherwise-generic additional Zombie while remaining on the battlefield.
- Blasting Station must be untapped for its first activation; Gravecrawler entering can supply the untap.

===endpanel
===endaccordion

<a id="a015"></a>
===accordion
===panel: A015: Vile Entomber finding Gravecrawler — C019

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Blasting Station]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C019](combos.md#c019) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C019](combos.md#c019) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.
- Blasting Station must be untapped for its first activation; Gravecrawler entering can supply the untap.

===endpanel
===endaccordion

<a id="a016"></a>
===accordion
===panel: A016: Sidisi, Undead Vizier finding Gravecrawler — C019

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Blasting Station]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C019](combos.md#c019) still apply.
- A named base creature already supplies the Zombie requirement; Sidisi may exploit herself. Alternatively exploit expendable fodder, keeping essential pieces alive.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C019](combos.md#c019) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.
- Blasting Station must be untapped for its first activation; Gravecrawler entering can supply the untap.

===endpanel
===endaccordion

<a id="a017"></a>
===accordion
===panel: A017: Vile Entomber finding Gravecrawler — C021

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Carrion Feeder]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C021](combos.md#c021) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C021](combos.md#c021) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a018"></a>
===accordion
===panel: A018: Sidisi, Undead Vizier finding Gravecrawler — C021

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Carrion Feeder]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C021](combos.md#c021) still apply.
- A named base creature already supplies the Zombie requirement; Sidisi may exploit herself. Alternatively exploit expendable fodder, keeping essential pieces alive.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C021](combos.md#c021) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a019"></a>
===accordion
===panel: A019: Vile Entomber finding Gravecrawler — C022

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Carrion Feeder]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C022](combos.md#c022) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C022](combos.md#c022) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a020"></a>
===accordion
===panel: A020: Sidisi, Undead Vizier finding Gravecrawler — C022

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Carrion Feeder]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C022](combos.md#c022) still apply.
- A named base creature already supplies the Zombie requirement; Sidisi may exploit herself. Alternatively exploit expendable fodder, keeping essential pieces alive.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C022](combos.md#c022) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a021"></a>
===accordion
===panel: A021: Vile Entomber finding Gravecrawler — C032

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C032](combos.md#c032) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C032](combos.md#c032) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The tutor can supply the otherwise-generic additional Zombie while remaining on the battlefield.

===endpanel
===endaccordion

<a id="a022"></a>
===accordion
===panel: A022: Sidisi, Undead Vizier finding Gravecrawler — C032

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C032](combos.md#c032) still apply.
- To use Sidisi as the additional Zombie, control another expendable creature to exploit. If Sidisi exploits herself, a different Zombie must remain available.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C032](combos.md#c032) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The tutor can supply the otherwise-generic additional Zombie while remaining on the battlefield.

===endpanel
===endaccordion

<a id="a023"></a>
===accordion
===panel: A023: Vile Entomber finding Gravecrawler — C033

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Sephiroth, Fabled SOLDIER]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C033](combos.md#c033) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C033](combos.md#c033) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a024"></a>
===accordion
===panel: A024: Sidisi, Undead Vizier finding Gravecrawler — C033

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Sephiroth, Fabled SOLDIER]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C033](combos.md#c033) still apply.
- A named base creature already supplies the Zombie requirement; Sidisi may exploit herself. Alternatively exploit expendable fodder, keeping essential pieces alive.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C033](combos.md#c033) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a025"></a>
===accordion
===panel: A025: Vile Entomber finding Gravecrawler — C034

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Umbral Collar Zealot]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C034](combos.md#c034) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C034](combos.md#c034) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a026"></a>
===accordion
===panel: A026: Sidisi, Undead Vizier finding Gravecrawler — C034

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Umbral Collar Zealot]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C034](combos.md#c034) still apply.
- A named base creature already supplies the Zombie requirement; Sidisi may exploit herself. Alternatively exploit expendable fodder, keeping essential pieces alive.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C034](combos.md#c034) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a027"></a>
===accordion
===panel: A027: Vile Entomber finding Gravecrawler — C035

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Zulaport Cutthroat]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C035](combos.md#c035) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C035](combos.md#c035) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a028"></a>
===accordion
===panel: A028: Sidisi, Undead Vizier finding Gravecrawler — C035

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Zulaport Cutthroat]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C035](combos.md#c035) still apply.
- A named base creature already supplies the Zombie requirement; Sidisi may exploit herself. Alternatively exploit expendable fodder, keeping essential pieces alive.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C035](combos.md#c035) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same conditional repeatable resource engine as the base; no new core counted.

Classification: Conditional assembly route (repeatable base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.

===endpanel
===endaccordion

<a id="a029"></a>
===accordion
===panel: A029: Vile Entomber finding Gravecrawler — C121

[[symbol:b]]

Cards Required:
- [[Vile Entomber]]
- [[Marionette Apprentice]]
- [[Warren Soultrader]]
- [[Gravecrawler]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Vile Entomber is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C121](combos.md#c121) still apply.
- Keep Vile Entomber on the battlefield if it is supplying the additional Zombie.

Steps:
1. Cast Vile Entomber for [[symbol:2]][[symbol:b]][[symbol:b]], or return it to the battlefield using a legal recursion effect.
2. Resolve its enters trigger, searching your library for Gravecrawler and putting that card into your graveyard; shuffle.
3. With another Zombie under your control (Vile Entomber qualifies), cast Gravecrawler from your graveyard for [[symbol:b]].
4. Execute [C121](combos.md#c121) with the other named pieces. Retain any required Zombie.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same output and life limit as the finite base; this tutor does not remove the limit.

Classification: Conditional assembly route (finite base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.
- Marionette Apprentice does not refund Warren’s life cost; 20 cycles require at least 21 life to drain opponents at 40 life each.

===endpanel
===endaccordion

<a id="a030"></a>
===accordion
===panel: A030: Sidisi, Undead Vizier finding Gravecrawler — C121

[[symbol:b]]

Cards Required:
- [[Sidisi, Undead Vizier]]
- [[Marionette Apprentice]]
- [[Warren Soultrader]]
- [[Gravecrawler]]

Prerequisites:
- Gravecrawler is in your library, and the other named base cards are on the battlefield (or you can establish them before starting the loop).
- Sidisi, Undead Vizier is in hand with its casting cost available, or an appropriate reanimation effect can return it from your graveyard.
- You have [[symbol:b]] available for the first Gravecrawler cast and can cast creatures in your main phase.
- All applicable prerequisites and resource limits in [C121](combos.md#c121) still apply.
- A named base creature already supplies the Zombie requirement; Sidisi may exploit herself. Alternatively exploit expendable fodder, keeping essential pieces alive.

Steps:
1. Cast Sidisi for [[symbol:3]][[symbol:b]][[symbol:b]], or return her to the battlefield using a legal recursion effect.
2. Resolve exploit, sacrificing a suitable creature as described above. Resolve the resulting tutor trigger and put Gravecrawler into your hand; shuffle.
3. Cast Gravecrawler from your hand for [[symbol:b]]. Keep a different Zombie on the battlefield for subsequent graveyard casts.
4. Execute [C121](combos.md#c121) with the other named pieces and all applicable prerequisites.

Results:
- Access Gravecrawler without naturally drawing it; tutor is an additional named card, not a new repeatable engine.
- Same output and life limit as the finite base; this tutor does not remove the limit.

Classification: Conditional assembly route (finite base)

Audit Notes:
- Tutor route, not an independent combo. Other named cards and any setup resources remain necessary.
- A tutor resolving does not grant additional mana. Account separately for the first Gravecrawler cast and the core’s setup.
- The base already includes Zombie permission; the tutor is for access rather than mandatory tribal support.
- Marionette Apprentice does not refund Warren’s life cost; 20 cycles require at least 21 life to drain opponents at 40 life each.

===endpanel
===endaccordion

===endpanel
===endaccordion

===accordion
===panel: Assembly Route Index

===accordion
===panel: Sidisi, Undead Vizier

- [A002](#a002): [C001](combos.md#c001) — Gravecrawler + Phyrexian Altar
- [A004](#a004): [C003](combos.md#c003) — Warren Soultrader + Aetherflux Reservoir + Gravecrawler
- [A006](#a006): [C004](combos.md#c004) — Gravecrawler + Pitiless Plunderer + Altar of Dementia
- [A008](#a008): [C005](combos.md#c005) — The Ghoul, Gunslinger + Gravecrawler + Altar of Dementia
- [A010](#a010): [C009](combos.md#c009) — Gravecrawler + Pitiless Plunderer + Ashnod's Altar
- [A012](#a012): [C010](combos.md#c010) — The Ghoul, Gunslinger + Gravecrawler + Ashnod's Altar
- [A014](#a014): [C018](combos.md#c018) — Gravecrawler + Pitiless Plunderer + Blasting Station
- [A016](#a016): [C019](combos.md#c019) — The Ghoul, Gunslinger + Gravecrawler + Blasting Station
- [A018](#a018): [C021](combos.md#c021) — Gravecrawler + Pitiless Plunderer + Carrion Feeder
- [A020](#a020): [C022](combos.md#c022) — The Ghoul, Gunslinger + Gravecrawler + Carrion Feeder
- [A022](#a022): [C032](combos.md#c032) — Gravecrawler + Pitiless Plunderer + Umbral Collar Zealot
- [A024](#a024): [C033](combos.md#c033) — Warren Soultrader + Gravecrawler + Sephiroth, Fabled SOLDIER
- [A026](#a026): [C034](combos.md#c034) — The Ghoul, Gunslinger + Gravecrawler + Umbral Collar Zealot
- [A028](#a028): [C035](combos.md#c035) — Warren Soultrader + Gravecrawler + Zulaport Cutthroat
- [A030](#a030): [C121](combos.md#c121) — Marionette Apprentice + Warren Soultrader + Gravecrawler

===endpanel
===endaccordion

===accordion
===panel: Vile Entomber

- [A001](#a001): [C001](combos.md#c001) — Gravecrawler + Phyrexian Altar
- [A003](#a003): [C003](combos.md#c003) — Warren Soultrader + Aetherflux Reservoir + Gravecrawler
- [A005](#a005): [C004](combos.md#c004) — Gravecrawler + Pitiless Plunderer + Altar of Dementia
- [A007](#a007): [C005](combos.md#c005) — The Ghoul, Gunslinger + Gravecrawler + Altar of Dementia
- [A009](#a009): [C009](combos.md#c009) — Gravecrawler + Pitiless Plunderer + Ashnod's Altar
- [A011](#a011): [C010](combos.md#c010) — The Ghoul, Gunslinger + Gravecrawler + Ashnod's Altar
- [A013](#a013): [C018](combos.md#c018) — Gravecrawler + Pitiless Plunderer + Blasting Station
- [A015](#a015): [C019](combos.md#c019) — The Ghoul, Gunslinger + Gravecrawler + Blasting Station
- [A017](#a017): [C021](combos.md#c021) — Gravecrawler + Pitiless Plunderer + Carrion Feeder
- [A019](#a019): [C022](combos.md#c022) — The Ghoul, Gunslinger + Gravecrawler + Carrion Feeder
- [A021](#a021): [C032](combos.md#c032) — Gravecrawler + Pitiless Plunderer + Umbral Collar Zealot
- [A023](#a023): [C033](combos.md#c033) — Warren Soultrader + Gravecrawler + Sephiroth, Fabled SOLDIER
- [A025](#a025): [C034](combos.md#c034) — The Ghoul, Gunslinger + Gravecrawler + Umbral Collar Zealot
- [A027](#a027): [C035](combos.md#c035) — Warren Soultrader + Gravecrawler + Zulaport Cutthroat
- [A029](#a029): [C121](combos.md#c121) — Marionette Apprentice + Warren Soultrader + Gravecrawler

===endpanel
===endaccordion

===endpanel
===endaccordion

===accordion
===panel: Additional Assembly Mechanisms and Recycler Crosswalk

These are reusable setup tools, not additional individually counted routes:

- [[Entomb]] / [[Vile Entomber]] → missing creature in the graveyard → [[Reanimate]], [[Will of the Abzan]], or [[Victimize]] (two targets and expendable creature).
- [[Tortured Existence]] returns a creature to hand for one black mana and a discarded creature; cast the returned card separately.
- [[Volrath's Stronghold]] puts a creature on top of the library; draw it and cast it separately.
- [[Sidisi, Undead Vizier]] → unrestricted tutor to hand. [[Reanimate]] can return Sidisi for one black mana and five life, allowing another exploit.
- [[Lively Dirge]] tutors a card to the graveyard and can reanimate creature cards with combined mana value at most four; pay both mode costs when choosing both.
- General tutors are not multiplied across every possible missing card or ordering.

New recycler accounting and ID crosswalk:

| Prior audit ID | Current ID | Net mana per full two-cast cycle |
|---|---|---:|
| N001 | [C137](combos.md#c137) | +1 |
| N002 | [C138](combos.md#c138) | +1 |
| N003 | [C139](combos.md#c139) | +3 |
| N004 | [C140](combos.md#c140) | +1 |
| N005 | [C141](combos.md#c141) | +1 |
| N006 | [C142](combos.md#c142) | +3 |
| N007 | [C143](combos.md#c143) | +1 |
| N008 | [C144](combos.md#c144) | +1 |
| N009 | [C145](combos.md#c145) | +1 |
| N010 | [C146](combos.md#c146) | +3 |
| N011 | [C147](combos.md#c147) | +1 |
| N012 | [C148](combos.md#c148) | +1 |
| N013 | [C149](combos.md#c149) | +3 |
| N014 | [C150](combos.md#c150) | +1 |
| N015 | [C151](combos.md#c151) | +0 |
| N016 | [C152](combos.md#c152) | +0 |
| N017 | [C153](combos.md#c153) | +2 |
| N018 | [C154](combos.md#c154) | +0 |
| N019 | [C155](combos.md#c155) | +0 |
| N020 | [C156](combos.md#c156) | +2 |
| N021 | [C157](combos.md#c157) | +0 |

===endpanel
===endaccordion

===accordion
===panel: Archive — Voq Assembly Routes

**0 active; 156 archived.** Voq is absent from the current deck. Preserve prior V IDs. Old T-prefixed Soulcleaver references are redirected to C126–C136 where applicable; they do not refer to the current Tecton T IDs.

**Archived V001 — missing: Voq, Torchbearer**

<a id="v001"></a>
===accordion
===panel: V001: Voq copying Warren Soultrader — C003


[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Aetherflux Reservoir]]
- [[Gravecrawler]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C003](combos.md#c003) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type and the life-payment sacrifice ability.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V002 — missing: Voq, Torchbearer**

<a id="v002"></a>
===accordion
===panel: V002: Voq copying Pitiless Plunderer — C004


[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C004](combos.md#c004) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V003 — missing: Voq, Torchbearer**

<a id="v003"></a>
===accordion
===panel: V003: Voq copying The Ghoul, Gunslinger — C005


[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Altar of Dementia]]
- [[Voq, Torchbearer]]

Prerequisites:
- The Ghoul, Gunslinger is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C005](combos.md#c005) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type, supplying Gravecrawler permission; target yourself for Treasure.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V004 — missing: Voq, Torchbearer**

<a id="v004"></a>
===accordion
===panel: V004: Voq copying Pitiless Plunderer — C006


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C006](combos.md#c006) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V005 — missing: Voq, Torchbearer**

<a id="v005"></a>
===accordion
===panel: V005: Voq copying Stridehangar Automaton — C006


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C006](combos.md#c006) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V006 — missing: Voq, Torchbearer**

<a id="v006"></a>
===accordion
===panel: V006: Voq copying Arcbound Ravager — C007


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Arcbound Ravager]]
- [[Voq, Torchbearer]]

Prerequisites:
- Arcbound Ravager is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C007](combos.md#c007) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V007 — missing: Voq, Torchbearer**

<a id="v007"></a>
===accordion
===panel: V007: Voq copying Pitiless Plunderer — C007


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Arcbound Ravager]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C007](combos.md#c007) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V008 — missing: Voq, Torchbearer**

<a id="v008"></a>
===accordion
===panel: V008: Voq copying Stridehangar Automaton — C007


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Arcbound Ravager]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C007](combos.md#c007) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V009 — missing: Dross Scorpion, Retrofitter Foundry, Voq, Torchbearer**

<a id="v009"></a>
===accordion
===panel: V009: Voq copying Dross Scorpion — C008


[[symbol:b]]

Cards Required:
- [[Dross Scorpion]]
- [[Retrofitter Foundry]]
- [[Ashnod's Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- Dross Scorpion is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C008](combos.md#c008) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V010 — missing: Voq, Torchbearer**

<a id="v010"></a>
===accordion
===panel: V010: Voq copying Pitiless Plunderer — C009


[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Ashnod's Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C009](combos.md#c009) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V011 — missing: Voq, Torchbearer**

<a id="v011"></a>
===accordion
===panel: V011: Voq copying The Ghoul, Gunslinger — C010


[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Ashnod's Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- The Ghoul, Gunslinger is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C010](combos.md#c010) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type, supplying Gravecrawler permission; target yourself for Treasure.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V012 — missing: Voq, Torchbearer**

<a id="v012"></a>
===accordion
===panel: V012: Voq copying Imotekh the Stormlord — C011


[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Nim Deathmantle]]
- [[Ashnod's Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C011](combos.md#c011) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V013 — missing: Orcish Bowmasters, Voq, Torchbearer**

<a id="v013"></a>
===accordion
===panel: V013: Voq copying Orcish Bowmasters — C013


[[symbol:b]]

Cards Required:
- [[Nim Deathmantle]]
- [[Ashnod's Altar]]
- [[Orcish Bowmasters]]
- [[Voq, Torchbearer]]

Prerequisites:
- Orcish Bowmasters is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of C013 (historical base not included in supplied templates) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard through every return. Deathmantle returns Voq as Bowmasters; sacrifice each Army before the next amass.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. After each return of Voq, choose the still-present template again; continue the base sequence.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V014 — missing: Voq, Torchbearer**

<a id="v014"></a>
===accordion
===panel: V014: Voq copying Ultron the Annihilator — C014


[[symbol:b]]

Cards Required:
- [[Ultron the Annihilator]]
- [[Nim Deathmantle]]
- [[Ashnod's Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- Ultron the Annihilator is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C014](combos.md#c014) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard through every return. Deathmantle returns the nonartifact Voq card; on entering it copies the graveyard Ultron again and is an artifact on the battlefield.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. After each return of Voq, choose the still-present template again; continue the base sequence.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V015 — missing: Voq, Torchbearer**

<a id="v015"></a>
===accordion
===panel: V015: Voq copying Pitiless Plunderer — C016


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Ashnod's Altar]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C016](combos.md#c016) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V016 — missing: Voq, Torchbearer**

<a id="v016"></a>
===accordion
===panel: V016: Voq copying Stridehangar Automaton — C016


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Ashnod's Altar]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C016](combos.md#c016) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V017 — missing: Voq, Torchbearer**

<a id="v017"></a>
===accordion
===panel: V017: Voq copying Stridehangar Automaton — C017


[[symbol:b]]

Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Ashnod's Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C017](combos.md#c017) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V018 — missing: Voq, Torchbearer**

<a id="v018"></a>
===accordion
===panel: V018: Voq copying Pitiless Plunderer — C018


[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Blasting Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C018](combos.md#c018) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V019 — missing: Voq, Torchbearer**

<a id="v019"></a>
===accordion
===panel: V019: Voq copying The Ghoul, Gunslinger — C019


[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Blasting Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- The Ghoul, Gunslinger is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C019](combos.md#c019) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type, supplying Gravecrawler permission; target yourself for Treasure.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V020 — missing: Voq, Torchbearer**

<a id="v020"></a>
===accordion
===panel: V020: Voq copying Pitiless Plunderer — C020


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Blasting Station]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C020](combos.md#c020) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V021 — missing: Voq, Torchbearer**

<a id="v021"></a>
===accordion
===panel: V021: Voq copying Stridehangar Automaton — C020


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Blasting Station]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C020](combos.md#c020) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V022 — missing: Voq, Torchbearer**

<a id="v022"></a>
===accordion
===panel: V022: Voq copying Carrion Feeder — C021


[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Carrion Feeder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C021](combos.md#c021) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V023 — missing: Voq, Torchbearer**

<a id="v023"></a>
===accordion
===panel: V023: Voq copying Pitiless Plunderer — C021


[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C021](combos.md#c021) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V024 — missing: Voq, Torchbearer**

<a id="v024"></a>
===accordion
===panel: V024: Voq copying Carrion Feeder — C022


[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Carrion Feeder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C022](combos.md#c022) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V025 — missing: Voq, Torchbearer**

<a id="v025"></a>
===accordion
===panel: V025: Voq copying The Ghoul, Gunslinger — C022


[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- The Ghoul, Gunslinger is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C022](combos.md#c022) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type, supplying Gravecrawler permission; target yourself for Treasure.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V026 — missing: Voq, Torchbearer**

<a id="v026"></a>
===accordion
===panel: V026: Voq copying Carrion Feeder — C023


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Carrion Feeder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C023](combos.md#c023) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V027 — missing: Voq, Torchbearer**

<a id="v027"></a>
===accordion
===panel: V027: Voq copying Pitiless Plunderer — C023


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C023](combos.md#c023) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V028 — missing: Voq, Torchbearer**

<a id="v028"></a>
===accordion
===panel: V028: Voq copying Stridehangar Automaton — C023


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C023](combos.md#c023) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V029 — missing: Voq, Torchbearer**

<a id="v029"></a>
===accordion
===panel: V029: Voq copying Imotekh the Stormlord — C024


[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Clock of Omens]]
- [[Tortured Existence]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C024](combos.md#c024) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V030 — missing: Retrofitter Foundry, Voq, Torchbearer**

<a id="v030"></a>
===accordion
===panel: V030: Voq copying Stridehangar Automaton — C025


[[symbol:b]]

Cards Required:
- [[Retrofitter Foundry]]
- [[Clock of Omens]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C025](combos.md#c025) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V031 — missing: Voq, Torchbearer**

<a id="v031"></a>
===accordion
===panel: V031: Voq copying Stridehangar Automaton — C026


[[symbol:b]]

Cards Required:
- [[The Ooze]]
- [[Clock of Omens]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C026](combos.md#c026) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and finite limit as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V032 — missing: Dross Scorpion, Retrofitter Foundry, Voq, Torchbearer**

<a id="v032"></a>
===accordion
===panel: V032: Voq copying Dross Scorpion — C028


[[symbol:b]]

Cards Required:
- [[Dross Scorpion]]
- [[Retrofitter Foundry]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Dross Scorpion is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C028](combos.md#c028) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V033 — missing: Dross Scorpion, Retrofitter Foundry, Voq, Torchbearer**

<a id="v033"></a>
===accordion
===panel: V033: Voq copying Dross Scorpion — C029


[[symbol:b]]

Cards Required:
- [[Retrofitter Foundry]]
- [[Dross Scorpion]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Dross Scorpion is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C029](combos.md#c029) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V034 — missing: Dross Scorpion, Retrofitter Foundry, Voq, Torchbearer**

<a id="v034"></a>
===accordion
===panel: V034: Voq copying Stridehangar Automaton — C029


[[symbol:b]]

Cards Required:
- [[Retrofitter Foundry]]
- [[Dross Scorpion]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C029](combos.md#c029) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V035 — missing: Voq, Torchbearer**

<a id="v035"></a>
===accordion
===panel: V035: Voq copying Foundry Inspector — C030


[[symbol:b]]

Cards Required:
- [[Sensei's Divining Top]]
- [[Foundry Inspector]]
- [[Mystic Forge]]
- [[Voq, Torchbearer]]

Prerequisites:
- Foundry Inspector is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C030](combos.md#c030) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and finite limit as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V036 — missing: Voq, Torchbearer**

<a id="v036"></a>
===accordion
===panel: V036: Voq copying Glaring Fleshraker — C031


[[symbol:b]]

Cards Required:
- [[Sensei's Divining Top]]
- [[Glaring Fleshraker]]
- [[Mystic Forge]]
- [[Voq, Torchbearer]]

Prerequisites:
- Glaring Fleshraker is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C031](combos.md#c031) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and finite limit as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V037 — missing: Voq, Torchbearer**

<a id="v037"></a>
===accordion
===panel: V037: Voq copying Pitiless Plunderer — C032


[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C032](combos.md#c032) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V038 — missing: Voq, Torchbearer**

<a id="v038"></a>
===accordion
===panel: V038: Voq copying Umbral Collar Zealot — C032


[[symbol:b]]

Cards Required:
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Voq, Torchbearer]]

Prerequisites:
- Umbral Collar Zealot is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C032](combos.md#c032) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V039 — missing: Voq, Torchbearer**

<a id="v039"></a>
===accordion
===panel: V039: Voq copying Sephiroth, Fabled SOLDIER — C033


[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Sephiroth, Fabled SOLDIER]]
- [[Voq, Torchbearer]]

Prerequisites:
- Sephiroth, Fabled SOLDIER is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C033](combos.md#c033) apply, except Voq replaces the specified battlefield role.
- Copy front face; Voq cannot transform, earns no emblem, and keeps the death-drain ability for the entire loop. Decline its optional ETB sacrifice.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V040 — missing: Voq, Torchbearer**

<a id="v040"></a>
===accordion
===panel: V040: Voq copying Warren Soultrader — C033


[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Sephiroth, Fabled SOLDIER]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C033](combos.md#c033) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type and the life-payment sacrifice ability.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V041 — missing: Voq, Torchbearer**

<a id="v041"></a>
===accordion
===panel: V041: Voq copying The Ghoul, Gunslinger — C034


[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Umbral Collar Zealot]]
- [[Voq, Torchbearer]]

Prerequisites:
- The Ghoul, Gunslinger is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C034](combos.md#c034) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type, supplying Gravecrawler permission; target yourself for Treasure.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V042 — missing: Voq, Torchbearer**

<a id="v042"></a>
===accordion
===panel: V042: Voq copying Umbral Collar Zealot — C034


[[symbol:b]]

Cards Required:
- [[The Ghoul, Gunslinger]]
- [[Gravecrawler]]
- [[Umbral Collar Zealot]]
- [[Voq, Torchbearer]]

Prerequisites:
- Umbral Collar Zealot is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C034](combos.md#c034) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V043 — missing: Voq, Torchbearer**

<a id="v043"></a>
===accordion
===panel: V043: Voq copying Warren Soultrader — C035


[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Zulaport Cutthroat]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C035](combos.md#c035) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type and the life-payment sacrifice ability.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V044 — missing: Voq, Torchbearer**

<a id="v044"></a>
===accordion
===panel: V044: Voq copying Zulaport Cutthroat — C035


[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Gravecrawler]]
- [[Zulaport Cutthroat]]
- [[Voq, Torchbearer]]

Prerequisites:
- Zulaport Cutthroat is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C035](combos.md#c035) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V045 — missing: Grinding Station, Voq, Torchbearer**

<a id="v045"></a>
===accordion
===panel: V045: Voq copying Pitiless Plunderer — C036


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Grinding Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C036](combos.md#c036) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V046 — missing: Grinding Station, Voq, Torchbearer**

<a id="v046"></a>
===accordion
===panel: V046: Voq copying Stridehangar Automaton — C036


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Grinding Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C036](combos.md#c036) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V047 — missing: Voq, Torchbearer**

<a id="v047"></a>
===accordion
===panel: V047: Voq copying Imotekh the Stormlord — C037


[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Nim Deathmantle]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C037](combos.md#c037) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V048 — missing: Voq, Torchbearer**

<a id="v048"></a>
===accordion
===panel: V048: Voq copying Imotekh the Stormlord — C038


[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Phyrexian Altar]]
- [[Imotekh the Stormlord]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C038](combos.md#c038) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V049 — missing: Voq, Torchbearer**

<a id="v049"></a>
===accordion
===panel: V049: Voq copying Ultron the Annihilator — C039


[[symbol:b]]

Cards Required:
- [[Ultron the Annihilator]]
- [[Nim Deathmantle]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Ultron the Annihilator is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C039](combos.md#c039) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard through every return. Deathmantle returns the nonartifact Voq card; on entering it copies the graveyard Ultron again and is an artifact on the battlefield.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. After each return of Voq, choose the still-present template again; continue the base sequence.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V050 — missing: Voq, Torchbearer**

<a id="v050"></a>
===accordion
===panel: V050: Voq copying Pitiless Plunderer — C041


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C041](combos.md#c041) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V051 — missing: Voq, Torchbearer**

<a id="v051"></a>
===accordion
===panel: V051: Voq copying Stridehangar Automaton — C041


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C041](combos.md#c041) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V052 — missing: Voq, Torchbearer**

<a id="v052"></a>
===accordion
===panel: V052: Voq copying Stridehangar Automaton — C042


[[symbol:b]]

Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C042](combos.md#c042) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V053 — missing: Voq, Torchbearer**

<a id="v053"></a>
===accordion
===panel: V053: Voq copying Pitiless Plunderer — C045


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Phyrexian Altar]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C045](combos.md#c045) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V054 — missing: Voq, Torchbearer**

<a id="v054"></a>
===accordion
===panel: V054: Voq copying Stridehangar Automaton — C045


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Phyrexian Altar]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C045](combos.md#c045) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V055 — missing: Voq, Torchbearer**

<a id="v055"></a>
===accordion
===panel: V055: Voq copying Stridehangar Automaton — C046


[[symbol:b]]

Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Phyrexian Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C046](combos.md#c046) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V056 — missing: Voq, Torchbearer**

<a id="v056"></a>
===accordion
===panel: V056: Voq copying Pitiless Plunderer — C047


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C047](combos.md#c047) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V057 — missing: Voq, Torchbearer**

<a id="v057"></a>
===accordion
===panel: V057: Voq copying Stridehangar Automaton — C047


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C047](combos.md#c047) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V058 — missing: Voq, Torchbearer**

<a id="v058"></a>
===accordion
===panel: V058: Voq copying Umbral Collar Zealot — C047


[[symbol:b]]

Cards Required:
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Umbral Collar Zealot is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C047](combos.md#c047) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V059 — missing: Voq, Torchbearer**

<a id="v059"></a>
===accordion
===panel: V059: Voq copying Sephiroth, Fabled SOLDIER — C048


[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Stridehangar Automaton]]
- [[Sephiroth, Fabled SOLDIER]]
- [[Voq, Torchbearer]]

Prerequisites:
- Sephiroth, Fabled SOLDIER is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C048](combos.md#c048) apply, except Voq replaces the specified battlefield role.
- Copy front face; Voq cannot transform, earns no emblem, and keeps the death-drain ability for the entire loop. Decline its optional ETB sacrifice.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V060 — missing: Voq, Torchbearer**

<a id="v060"></a>
===accordion
===panel: V060: Voq copying Stridehangar Automaton — C048


[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Stridehangar Automaton]]
- [[Sephiroth, Fabled SOLDIER]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C048](combos.md#c048) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V061 — missing: Voq, Torchbearer**

<a id="v061"></a>
===accordion
===panel: V061: Voq copying Warren Soultrader — C048


[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Stridehangar Automaton]]
- [[Sephiroth, Fabled SOLDIER]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C048](combos.md#c048) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type and the life-payment sacrifice ability.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V062 — missing: Voq, Torchbearer**

<a id="v062"></a>
===accordion
===panel: V062: Voq copying Stridehangar Automaton — C049


[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Zulaport Cutthroat]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C049](combos.md#c049) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V063 — missing: Voq, Torchbearer**

<a id="v063"></a>
===accordion
===panel: V063: Voq copying Warren Soultrader — C049


[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Zulaport Cutthroat]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C049](combos.md#c049) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type and the life-payment sacrifice ability.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V064 — missing: Voq, Torchbearer**

<a id="v064"></a>
===accordion
===panel: V064: Voq copying Zulaport Cutthroat — C049


[[symbol:b]]

Cards Required:
- [[Warren Soultrader]]
- [[Zulaport Cutthroat]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Zulaport Cutthroat is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C049](combos.md#c049) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V065 — missing: Voq, Torchbearer**

<a id="v065"></a>
===accordion
===panel: V065: Voq copying Pitiless Plunderer — C050


[[symbol:b]]

Cards Required:
- [[Metalwork Colossus]]
- [[Warren Soultrader]]
- [[Pitiless Plunderer]]
- [[Aetherflux Reservoir]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C050](combos.md#c050) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V066 — missing: Voq, Torchbearer**

<a id="v066"></a>
===accordion
===panel: V066: Voq copying Warren Soultrader — C050


[[symbol:b]]

Cards Required:
- [[Metalwork Colossus]]
- [[Warren Soultrader]]
- [[Pitiless Plunderer]]
- [[Aetherflux Reservoir]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C050](combos.md#c050) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type and the life-payment sacrifice ability.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V067 — missing: Voq, Torchbearer**

<a id="v067"></a>
===accordion
===panel: V067: Voq copying Stridehangar Automaton — C051


[[symbol:b]]

Cards Required:
- [[Metalwork Colossus]]
- [[Warren Soultrader]]
- [[Aetherflux Reservoir]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C051](combos.md#c051) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V068 — missing: Voq, Torchbearer**

<a id="v068"></a>
===accordion
===panel: V068: Voq copying Warren Soultrader — C051


[[symbol:b]]

Cards Required:
- [[Metalwork Colossus]]
- [[Warren Soultrader]]
- [[Aetherflux Reservoir]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C051](combos.md#c051) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type and the life-payment sacrifice ability.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V069 — missing: Voq, Torchbearer**

<a id="v069"></a>
===accordion
===panel: V069: Voq copying Imotekh the Stormlord — C052


[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Pitiless Plunderer]]
- [[Imotekh the Stormlord]]
- [[Altar of Dementia]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C052](combos.md#c052) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V070 — missing: Voq, Torchbearer**

<a id="v070"></a>
===accordion
===panel: V070: Voq copying Pitiless Plunderer — C052


[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Pitiless Plunderer]]
- [[Imotekh the Stormlord]]
- [[Altar of Dementia]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C052](combos.md#c052) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V071 — missing: Voq, Torchbearer**

<a id="v071"></a>
===accordion
===panel: V071: Voq copying Pitiless Plunderer — C053


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C053](combos.md#c053) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V072 — missing: Voq, Torchbearer**

<a id="v072"></a>
===accordion
===panel: V072: Voq copying Arcbound Ravager — C055


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Arcbound Ravager]]
- [[Voq, Torchbearer]]

Prerequisites:
- Arcbound Ravager is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C055](combos.md#c055) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V073 — missing: Voq, Torchbearer**

<a id="v073"></a>
===accordion
===panel: V073: Voq copying Pitiless Plunderer — C055


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Arcbound Ravager]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C055](combos.md#c055) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V074 — missing: Scrap Trawler, Voq, Torchbearer**

<a id="v074"></a>
===accordion
===panel: V074: Voq copying Foundry Inspector — C058


[[symbol:b]]

Cards Required:
- [[Scrap Trawler]]
- [[Myr Retriever]]
- [[Ashnod's Altar]]
- [[Foundry Inspector]]
- [[Voq, Torchbearer]]

Prerequisites:
- Foundry Inspector is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C058](combos.md#c058) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V075 — missing: Voq, Torchbearer**

<a id="v075"></a>
===accordion
===panel: V075: Voq copying Glaring Fleshraker — C059


[[symbol:b]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Ashnod's Altar]]
- [[Myr Retriever]]
- [[Junk Diver]]
- [[Voq, Torchbearer]]

Prerequisites:
- Glaring Fleshraker is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C059](combos.md#c059) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V076 — missing: Voq, Torchbearer**

<a id="v076"></a>
===accordion
===panel: V076: Voq copying Glaring Fleshraker — C060


[[symbol:b]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Ashnod's Altar]]
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Voq, Torchbearer]]

Prerequisites:
- Glaring Fleshraker is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C060](combos.md#c060) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V077 — missing: Scrap Trawler, Voq, Torchbearer**

<a id="v077"></a>
===accordion
===panel: V077: Voq copying Glaring Fleshraker — C061


[[symbol:b]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Ashnod's Altar]]
- [[Myr Retriever]]
- [[Scrap Trawler]]
- [[Voq, Torchbearer]]

Prerequisites:
- Glaring Fleshraker is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C061](combos.md#c061) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V078 — missing: Voq, Torchbearer**

<a id="v078"></a>
===accordion
===panel: V078: Voq copying Glaring Fleshraker — C062


[[symbol:b]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Ashnod's Altar]]
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Voq, Torchbearer]]

Prerequisites:
- Glaring Fleshraker is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C062](combos.md#c062) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V079 — missing: Voq, Torchbearer**

<a id="v079"></a>
===accordion
===panel: V079: Voq copying Imotekh the Stormlord — C064


[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Junk Diver]]
- [[Myr Retriever]]
- [[Ashnod's Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C064](combos.md#c064) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V080 — missing: Voq, Torchbearer**

<a id="v080"></a>
===accordion
===panel: V080: Voq copying Imotekh the Stormlord — C065


[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Ashnod's Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C065](combos.md#c065) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V081 — missing: Scrap Trawler, Voq, Torchbearer**

<a id="v081"></a>
===accordion
===panel: V081: Voq copying Imotekh the Stormlord — C066


[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Scrap Trawler]]
- [[Myr Retriever]]
- [[Ashnod's Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C066](combos.md#c066) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V082 — missing: Voq, Torchbearer**

<a id="v082"></a>
===accordion
===panel: V082: Voq copying Imotekh the Stormlord — C067


[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Ashnod's Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C067](combos.md#c067) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V083 — missing: Voq, Torchbearer**

<a id="v083"></a>
===accordion
===panel: V083: Voq copying Imotekh the Stormlord — C070


[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Pitiless Plunderer]]
- [[Imotekh the Stormlord]]
- [[Blasting Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C070](combos.md#c070) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V084 — missing: Voq, Torchbearer**

<a id="v084"></a>
===accordion
===panel: V084: Voq copying Pitiless Plunderer — C070


[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Pitiless Plunderer]]
- [[Imotekh the Stormlord]]
- [[Blasting Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C070](combos.md#c070) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V085 — missing: Voq, Torchbearer**

<a id="v085"></a>
===accordion
===panel: V085: Voq copying Carrion Feeder — C072


[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Pitiless Plunderer]]
- [[Imotekh the Stormlord]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Carrion Feeder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C072](combos.md#c072) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V086 — missing: Voq, Torchbearer**

<a id="v086"></a>
===accordion
===panel: V086: Voq copying Imotekh the Stormlord — C072


[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Pitiless Plunderer]]
- [[Imotekh the Stormlord]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C072](combos.md#c072) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V087 — missing: Voq, Torchbearer**

<a id="v087"></a>
===accordion
===panel: V087: Voq copying Pitiless Plunderer — C072


[[symbol:b]]

Cards Required:
- [[Tortured Existence]]
- [[Pitiless Plunderer]]
- [[Imotekh the Stormlord]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C072](combos.md#c072) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V088 — missing: Voq, Torchbearer**

<a id="v088"></a>
===accordion
===panel: V088: Voq copying Carrion Feeder — C073


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Carrion Feeder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C073](combos.md#c073) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V089 — missing: Voq, Torchbearer**

<a id="v089"></a>
===accordion
===panel: V089: Voq copying Pitiless Plunderer — C073


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C073](combos.md#c073) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V090 — missing: Grinding Station, Voq, Torchbearer**

<a id="v090"></a>
===accordion
===panel: V090: Voq copying Stridehangar Automaton — C075


[[symbol:b]]

Cards Required:
- [[The Ooze]]
- [[Clock of Omens]]
- [[Stridehangar Automaton]]
- [[Grinding Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C075](combos.md#c075) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and finite limit as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V091 — missing: Spine of Ish Sah, Voq, Torchbearer**

<a id="v091"></a>
===accordion
===panel: V091: Voq copying Imotekh the Stormlord — C076


[[symbol:b]]

Cards Required:
- [[Spine of Ish Sah]]
- [[Imotekh the Stormlord]]
- [[Krark-Clan Ironworks]]
- [[Cloud Key]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C076](combos.md#c076) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V092 — missing: Spine of Ish Sah, Voq, Torchbearer**

<a id="v092"></a>
===accordion
===panel: V092: Voq copying Foundry Inspector — C079


[[symbol:b]]

Cards Required:
- [[Spine of Ish Sah]]
- [[Imotekh the Stormlord]]
- [[Krark-Clan Ironworks]]
- [[Foundry Inspector]]
- [[Voq, Torchbearer]]

Prerequisites:
- Foundry Inspector is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C079](combos.md#c079) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V093 — missing: Spine of Ish Sah, Voq, Torchbearer**

<a id="v093"></a>
===accordion
===panel: V093: Voq copying Imotekh the Stormlord — C079


[[symbol:b]]

Cards Required:
- [[Spine of Ish Sah]]
- [[Imotekh the Stormlord]]
- [[Krark-Clan Ironworks]]
- [[Foundry Inspector]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C079](combos.md#c079) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V094 — missing: Scrap Trawler, Voq, Torchbearer**

<a id="v094"></a>
===accordion
===panel: V094: Voq copying Foundry Inspector — C080


[[symbol:b]]

Cards Required:
- [[Scrap Trawler]]
- [[Myr Retriever]]
- [[Krark-Clan Ironworks]]
- [[Foundry Inspector]]
- [[Voq, Torchbearer]]

Prerequisites:
- Foundry Inspector is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C080](combos.md#c080) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V095 — missing: Spine of Ish Sah, Voq, Torchbearer**

<a id="v095"></a>
===accordion
===panel: V095: Voq copying Foundry Inspector — C081


[[symbol:b]]

Cards Required:
- [[Spine of Ish Sah]]
- [[Sculpting Steel]]
- [[Krark-Clan Ironworks]]
- [[Foundry Inspector]]
- [[Voq, Torchbearer]]

Prerequisites:
- Foundry Inspector is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C081](combos.md#c081) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V096 — missing: Spine of Ish Sah, Voq, Torchbearer**

<a id="v096"></a>
===accordion
===panel: V096: Voq copying Glaring Fleshraker — C082


[[symbol:b]]

Cards Required:
- [[Spine of Ish Sah]]
- [[Imotekh the Stormlord]]
- [[Krark-Clan Ironworks]]
- [[Glaring Fleshraker]]
- [[Voq, Torchbearer]]

Prerequisites:
- Glaring Fleshraker is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C082](combos.md#c082) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V097 — missing: Spine of Ish Sah, Voq, Torchbearer**

<a id="v097"></a>
===accordion
===panel: V097: Voq copying Imotekh the Stormlord — C082


[[symbol:b]]

Cards Required:
- [[Spine of Ish Sah]]
- [[Imotekh the Stormlord]]
- [[Krark-Clan Ironworks]]
- [[Glaring Fleshraker]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C082](combos.md#c082) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V098 — missing: Voq, Torchbearer**

<a id="v098"></a>
===accordion
===panel: V098: Voq copying Glaring Fleshraker — C083


[[symbol:b]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Myr Retriever]]
- [[Junk Diver]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Glaring Fleshraker is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C083](combos.md#c083) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V099 — missing: Voq, Torchbearer**

<a id="v099"></a>
===accordion
===panel: V099: Voq copying Glaring Fleshraker — C084


[[symbol:b]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Glaring Fleshraker is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C084](combos.md#c084) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V100 — missing: Scrap Trawler, Voq, Torchbearer**

<a id="v100"></a>
===accordion
===panel: V100: Voq copying Glaring Fleshraker — C085


[[symbol:b]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Myr Retriever]]
- [[Scrap Trawler]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Glaring Fleshraker is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C085](combos.md#c085) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V101 — missing: Voq, Torchbearer**

<a id="v101"></a>
===accordion
===panel: V101: Voq copying Glaring Fleshraker — C086


[[symbol:b]]

Cards Required:
- [[Glaring Fleshraker]]
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Glaring Fleshraker is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C086](combos.md#c086) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V102 — missing: Spine of Ish Sah, Voq, Torchbearer**

<a id="v102"></a>
===accordion
===panel: V102: Voq copying Glaring Fleshraker — C087


[[symbol:b]]

Cards Required:
- [[Spine of Ish Sah]]
- [[Sculpting Steel]]
- [[Krark-Clan Ironworks]]
- [[Glaring Fleshraker]]
- [[Voq, Torchbearer]]

Prerequisites:
- Glaring Fleshraker is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C087](combos.md#c087) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V103 — missing: Voq, Torchbearer**

<a id="v103"></a>
===accordion
===panel: V103: Voq copying Imotekh the Stormlord — C089


[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Junk Diver]]
- [[Myr Retriever]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C089](combos.md#c089) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V104 — missing: Voq, Torchbearer**

<a id="v104"></a>
===accordion
===panel: V104: Voq copying Imotekh the Stormlord — C090


[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Junk Diver]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C090](combos.md#c090) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V105 — missing: Scrap Trawler, Voq, Torchbearer**

<a id="v105"></a>
===accordion
===panel: V105: Voq copying Imotekh the Stormlord — C091


[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Scrap Trawler]]
- [[Myr Retriever]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C091](combos.md#c091) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V106 — missing: Voq, Torchbearer**

<a id="v106"></a>
===accordion
===panel: V106: Voq copying Imotekh the Stormlord — C092


[[symbol:b]]

Cards Required:
- [[Imotekh the Stormlord]]
- [[Myr Retriever]]
- [[Workshop Assistant]]
- [[Krark-Clan Ironworks]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C092](combos.md#c092) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V107 — missing: Spine of Ish Sah, Voq, Torchbearer**

<a id="v107"></a>
===accordion
===panel: V107: Voq copying Imotekh the Stormlord — C093


[[symbol:b]]

Cards Required:
- [[Spine of Ish Sah]]
- [[Imotekh the Stormlord]]
- [[Krark-Clan Ironworks]]
- [[Semblance Anvil]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C093](combos.md#c093) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V108 — missing: Voq, Torchbearer**

<a id="v108"></a>
===accordion
===panel: V108: Voq copying Pitiless Plunderer — C098


[[symbol:b]]

Cards Required:
- [[Ultron the Annihilator]]
- [[Nim Deathmantle]]
- [[Phyrexian Altar]]
- [[Pitiless Plunderer]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C098](combos.md#c098) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V109 — missing: Voq, Torchbearer**

<a id="v109"></a>
===accordion
===panel: V109: Voq copying Ultron the Annihilator — C098


[[symbol:b]]

Cards Required:
- [[Ultron the Annihilator]]
- [[Nim Deathmantle]]
- [[Phyrexian Altar]]
- [[Pitiless Plunderer]]
- [[Voq, Torchbearer]]

Prerequisites:
- Ultron the Annihilator is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C098](combos.md#c098) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard through every return. Deathmantle returns the nonartifact Voq card; on entering it copies the graveyard Ultron again and is an artifact on the battlefield.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. After each return of Voq, choose the still-present template again; continue the base sequence.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V110 — missing: Voq, Torchbearer**

<a id="v110"></a>
===accordion
===panel: V110: Voq copying Pitiless Plunderer — C099


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C099](combos.md#c099) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V111 — missing: Voq, Torchbearer**

<a id="v111"></a>
===accordion
===panel: V111: Voq copying Umbral Collar Zealot — C099


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Voq, Torchbearer]]

Prerequisites:
- Umbral Collar Zealot is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C099](combos.md#c099) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V112 — missing: Voq, Torchbearer**

<a id="v112"></a>
===accordion
===panel: V112: Voq copying Sephiroth, Fabled SOLDIER — C100


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Warren Soultrader]]
- [[Sephiroth, Fabled SOLDIER]]
- [[Voq, Torchbearer]]

Prerequisites:
- Sephiroth, Fabled SOLDIER is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C100](combos.md#c100) apply, except Voq replaces the specified battlefield role.
- Copy front face; Voq cannot transform, earns no emblem, and keeps the death-drain ability for the entire loop. Decline its optional ETB sacrifice.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V113 — missing: Voq, Torchbearer**

<a id="v113"></a>
===accordion
===panel: V113: Voq copying Warren Soultrader — C100


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Warren Soultrader]]
- [[Sephiroth, Fabled SOLDIER]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C100](combos.md#c100) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type and the life-payment sacrifice ability.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V114 — missing: Voq, Torchbearer**

<a id="v114"></a>
===accordion
===panel: V114: Voq copying Warren Soultrader — C101


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Warren Soultrader]]
- [[Zulaport Cutthroat]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C101](combos.md#c101) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type and the life-payment sacrifice ability.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V115 — missing: Voq, Torchbearer**

<a id="v115"></a>
===accordion
===panel: V115: Voq copying Zulaport Cutthroat — C101


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Warren Soultrader]]
- [[Zulaport Cutthroat]]
- [[Voq, Torchbearer]]

Prerequisites:
- Zulaport Cutthroat is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C101](combos.md#c101) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V116 — missing: Voq, Torchbearer**

<a id="v116"></a>
===accordion
===panel: V116: Voq copying Pitiless Plunderer — C104


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Blasting Station]]
- [[Stitcher's Supplier]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C104](combos.md#c104) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V117 — missing: Voq, Torchbearer**

<a id="v117"></a>
===accordion
===panel: V117: Voq copying Stitcher's Supplier — C104


[[symbol:b]]

Cards Required:
- [[Out of the Tombs]]
- [[Skullclamp]]
- [[Pitiless Plunderer]]
- [[Blasting Station]]
- [[Stitcher's Supplier]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stitcher's Supplier is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C104](combos.md#c104) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard through every return. Tombs returns Voq, which copies Supplier, then Clamp kills the 1-toughness copy again. Two real nontoken cards must be available for the two replacement draws.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. After each return of Voq, choose the still-present template again; continue the base sequence.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V118 — missing: Scrap Trawler, Voq, Torchbearer**

<a id="v118"></a>
===accordion
===panel: V118: Voq copying Scrap Trawler — C105


[[symbol:b]]

Cards Required:
- [[Scrap Trawler]]
- [[Myr Retriever]]
- [[Krark-Clan Ironworks]]
- [[Sol Ring]]
- [[Junk Diver]]
- [[Voq, Torchbearer]]

Prerequisites:
- Scrap Trawler is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C105](combos.md#c105) apply, except Voq replaces the specified battlefield role.
- C105 Trawler is stationary. Its copied mana value/ability work; only the real Retriever/Diver/Ring recycle.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V119 — missing: Animation Module, Voq, Torchbearer**

<a id="v119"></a>
===accordion
===panel: V119: Voq copying Carrion Feeder — C106


[[symbol:b]]

Cards Required:
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Carrion Feeder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C106](combos.md#c106) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V120 — missing: Animation Module, Voq, Torchbearer**

<a id="v120"></a>
===accordion
===panel: V120: Voq copying Pitiless Plunderer — C106


[[symbol:b]]

Cards Required:
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Carrion Feeder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C106](combos.md#c106) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V121 — missing: Animation Module, Super Shredder, Voq, Torchbearer**

<a id="v121"></a>
===accordion
===panel: V121: Voq copying Super Shredder — C107


[[symbol:b]]

Cards Required:
- [[Animation Module]]
- [[Ashnod's Altar]]
- [[Super Shredder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Super Shredder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C107](combos.md#c107) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V122 — missing: Animation Module, Super Shredder, Voq, Torchbearer**

<a id="v122"></a>
===accordion
===panel: V122: Voq copying Super Shredder — C108


[[symbol:b]]

Cards Required:
- [[Animation Module]]
- [[Phyrexian Altar]]
- [[Super Shredder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Super Shredder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C108](combos.md#c108) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V123 — missing: Animation Module, Voq, Torchbearer**

<a id="v123"></a>
===accordion
===panel: V123: Voq copying Arcbound Ravager — C109


[[symbol:b]]

Cards Required:
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Arcbound Ravager]]
- [[Voq, Torchbearer]]

Prerequisites:
- Arcbound Ravager is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C109](combos.md#c109) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V124 — missing: Animation Module, Voq, Torchbearer**

<a id="v124"></a>
===accordion
===panel: V124: Voq copying Pitiless Plunderer — C109


[[symbol:b]]

Cards Required:
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Arcbound Ravager]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C109](combos.md#c109) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V125 — missing: Animation Module, Super Shredder, Voq, Torchbearer**

<a id="v125"></a>
===accordion
===panel: V125: Voq copying Super Shredder — C110


[[symbol:b]]

Cards Required:
- [[Animation Module]]
- [[Krark-Clan Ironworks]]
- [[Super Shredder]]
- [[Voq, Torchbearer]]

Prerequisites:
- Super Shredder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C110](combos.md#c110) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V126 — missing: Voq, Torchbearer, Yawgmoth, Thran Physician**

<a id="v126"></a>
===accordion
===panel: V126: Voq copying Yawgmoth, Thran Physician — C111


[[symbol:b]]

Cards Required:
- [[Yawgmoth, Thran Physician]]
- [[Out of the Tombs]]
- [[Zulaport Cutthroat]]
- [[Voq, Torchbearer]]

Prerequisites:
- Yawgmoth, Thran Physician is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C111](combos.md#c111) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V127 — missing: Voq, Torchbearer, Yawgmoth, Thran Physician**

<a id="v127"></a>
===accordion
===panel: V127: Voq copying Zulaport Cutthroat — C111


[[symbol:b]]

Cards Required:
- [[Yawgmoth, Thran Physician]]
- [[Out of the Tombs]]
- [[Zulaport Cutthroat]]
- [[Voq, Torchbearer]]

Prerequisites:
- Zulaport Cutthroat is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C111](combos.md#c111) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V128 — missing: Voq, Torchbearer, Yawgmoth, Thran Physician**

<a id="v128"></a>
===accordion
===panel: V128: Voq copying Sephiroth, Fabled SOLDIER — C112


[[symbol:b]]

Cards Required:
- [[Yawgmoth, Thran Physician]]
- [[Out of the Tombs]]
- [[Sephiroth, Fabled SOLDIER]]
- [[Voq, Torchbearer]]

Prerequisites:
- Sephiroth, Fabled SOLDIER is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C112](combos.md#c112) apply, except Voq replaces the specified battlefield role.
- Copy front face; Voq cannot transform, earns no emblem, and keeps the death-drain ability for the entire loop. Decline its optional ETB sacrifice.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V129 — missing: Voq, Torchbearer, Yawgmoth, Thran Physician**

<a id="v129"></a>
===accordion
===panel: V129: Voq copying Yawgmoth, Thran Physician — C112


[[symbol:b]]

Cards Required:
- [[Yawgmoth, Thran Physician]]
- [[Out of the Tombs]]
- [[Sephiroth, Fabled SOLDIER]]
- [[Voq, Torchbearer]]

Prerequisites:
- Yawgmoth, Thran Physician is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C112](combos.md#c112) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V130 — missing: Animation Module, Super Shredder, Voq, Torchbearer**

<a id="v130"></a>
===accordion
===panel: V130: Voq copying Pitiless Plunderer — C115


[[symbol:b]]

Cards Required:
- [[Super Shredder]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C115](combos.md#c115) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V131 — missing: Animation Module, Super Shredder, Voq, Torchbearer**

<a id="v131"></a>
===accordion
===panel: V131: Voq copying Super Shredder — C115


[[symbol:b]]

Cards Required:
- [[Super Shredder]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]
- [[Voq, Torchbearer]]

Prerequisites:
- Super Shredder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C115](combos.md#c115) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V132 — missing: Animation Module, Super Shredder, Voq, Torchbearer**

<a id="v132"></a>
===accordion
===panel: V132: Voq copying Pitiless Plunderer — C116


[[symbol:b]]

Cards Required:
- [[Super Shredder]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Blasting Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C116](combos.md#c116) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V133 — missing: Animation Module, Super Shredder, Voq, Torchbearer**

<a id="v133"></a>
===accordion
===panel: V133: Voq copying Super Shredder — C116


[[symbol:b]]

Cards Required:
- [[Super Shredder]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Blasting Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Super Shredder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C116](combos.md#c116) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V134 — missing: Animation Module, Grinding Station, Super Shredder, Voq, Torchbearer**

<a id="v134"></a>
===accordion
===panel: V134: Voq copying Pitiless Plunderer — C117


[[symbol:b]]

Cards Required:
- [[Super Shredder]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Grinding Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C117](combos.md#c117) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V135 — missing: Animation Module, Grinding Station, Super Shredder, Voq, Torchbearer**

<a id="v135"></a>
===accordion
===panel: V135: Voq copying Super Shredder — C117


[[symbol:b]]

Cards Required:
- [[Super Shredder]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Grinding Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Super Shredder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C117](combos.md#c117) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V136 — missing: Animation Module, Super Shredder, Voq, Torchbearer**

<a id="v136"></a>
===accordion
===panel: V136: Voq copying Pitiless Plunderer — C118


[[symbol:b]]

Cards Required:
- [[Super Shredder]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C118](combos.md#c118) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V137 — missing: Animation Module, Super Shredder, Voq, Torchbearer**

<a id="v137"></a>
===accordion
===panel: V137: Voq copying Super Shredder — C118


[[symbol:b]]

Cards Required:
- [[Super Shredder]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Voq, Torchbearer]]

Prerequisites:
- Super Shredder is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C118](combos.md#c118) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V138 — missing: Animation Module, Super Shredder, Voq, Torchbearer**

<a id="v138"></a>
===accordion
===panel: V138: Voq copying Umbral Collar Zealot — C118


[[symbol:b]]

Cards Required:
- [[Super Shredder]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Voq, Torchbearer]]

Prerequisites:
- Umbral Collar Zealot is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C118](combos.md#c118) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V139 — missing: Animation Module, Voq, Torchbearer**

<a id="v139"></a>
===accordion
===panel: V139: Voq copying Pitiless Plunderer — C119


[[symbol:b]]

Cards Required:
- [[The Ooze]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Phyrexian Altar]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C119](combos.md#c119) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V140 — missing: Animation Module, Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v140"></a>
===accordion
===panel: V140: Voq copying Pitiless Plunderer — C126


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C126](combos.md#c126) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V141 — missing: Animation Module, Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v141"></a>
===accordion
===panel: V141: Voq copying Pitiless Plunderer — C127


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Blasting Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C127](combos.md#c127) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V142 — missing: Animation Module, Grinding Station, Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v142"></a>
===accordion
===panel: V142: Voq copying Pitiless Plunderer — C128


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Grinding Station]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C128](combos.md#c128) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V143 — missing: Animation Module, Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v143"></a>
===accordion
===panel: V143: Voq copying Pitiless Plunderer — C129


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C129](combos.md#c129) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V144 — missing: Animation Module, Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v144"></a>
===accordion
===panel: V144: Voq copying Umbral Collar Zealot — C129


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]
- [[Voq, Torchbearer]]

Prerequisites:
- Umbral Collar Zealot is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C129](combos.md#c129) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V145 — missing: Animation Module, Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v145"></a>
===accordion
===panel: V145: Voq copying Warren Soultrader — C130


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Animation Module]]
- [[Warren Soultrader]]
- [[Zulaport Cutthroat]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C130](combos.md#c130) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type and the life-payment sacrifice ability.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V146 — missing: Animation Module, Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v146"></a>
===accordion
===panel: V146: Voq copying Zulaport Cutthroat — C130


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Animation Module]]
- [[Warren Soultrader]]
- [[Zulaport Cutthroat]]
- [[Voq, Torchbearer]]

Prerequisites:
- Zulaport Cutthroat is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C130](combos.md#c130) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V147 — missing: Animation Module, Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v147"></a>
===accordion
===panel: V147: Voq copying Sephiroth, Fabled SOLDIER — C131


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Animation Module]]
- [[Warren Soultrader]]
- [[Sephiroth, Fabled SOLDIER]]
- [[Voq, Torchbearer]]

Prerequisites:
- Sephiroth, Fabled SOLDIER is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C131](combos.md#c131) apply, except Voq replaces the specified battlefield role.
- Copy front face; Voq cannot transform, earns no emblem, and keeps the death-drain ability for the entire loop. Decline its optional ETB sacrifice.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V148 — missing: Animation Module, Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v148"></a>
===accordion
===panel: V148: Voq copying Warren Soultrader — C131


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Animation Module]]
- [[Warren Soultrader]]
- [[Sephiroth, Fabled SOLDIER]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C131](combos.md#c131) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type and the life-payment sacrifice ability.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V149 — missing: Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v149"></a>
===accordion
===panel: V149: Voq copying Pitiless Plunderer — C132


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Walking Ballista]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Warren Soultrader]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C132](combos.md#c132) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V150 — missing: Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v150"></a>
===accordion
===panel: V150: Voq copying Warren Soultrader — C132


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Walking Ballista]]
- [[Gravecrawler]]
- [[Pitiless Plunderer]]
- [[Warren Soultrader]]
- [[Voq, Torchbearer]]

Prerequisites:
- Warren Soultrader is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C132](combos.md#c132) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type. T010 uses it only as the other Zombie, never to pay life for sacrifices.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V151 — missing: Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v151"></a>
===accordion
===panel: V151: Voq copying The Ghoul, Gunslinger — C133


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Walking Ballista]]
- [[Gravecrawler]]
- [[The Ghoul, Gunslinger]]
- [[Voq, Torchbearer]]

Prerequisites:
- The Ghoul, Gunslinger is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C133](combos.md#c133) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role. Retains Zombie type, supplying Gravecrawler permission; target yourself for Treasure.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V152 — missing: Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v152"></a>
===accordion
===panel: V152: Voq copying Pitiless Plunderer — C134


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Walking Ballista]]
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C134](combos.md#c134) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V153 — missing: Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v153"></a>
===accordion
===panel: V153: Voq copying Stridehangar Automaton — C134


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Walking Ballista]]
- [[Pitiless Plunderer]]
- [[Stridehangar Automaton]]
- [[Voq, Torchbearer]]

Prerequisites:
- Stridehangar Automaton is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C134](combos.md#c134) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V154 — missing: Animation Module, Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v154"></a>
===accordion
===panel: V154: Voq copying Pitiless Plunderer — C135


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Walking Ballista]]
- [[Animation Module]]
- [[Pitiless Plunderer]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C135](combos.md#c135) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V155 — missing: Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v155"></a>
===accordion
===panel: V155: Voq copying Imotekh the Stormlord — C136


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Walking Ballista]]
- [[Tortured Existence]]
- [[Imotekh the Stormlord]]
- [[Pitiless Plunderer]]
- [[Voq, Torchbearer]]

Prerequisites:
- Imotekh the Stormlord is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C136](combos.md#c136) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

**Archived V156 — missing: Tarrian's Soulcleaver, Voq, Torchbearer**

<a id="v156"></a>
===accordion
===panel: V156: Voq copying Pitiless Plunderer — C136


[[symbol:b]]

Cards Required:
- [[Tarrian's Soulcleaver]]
- [[Walking Ballista]]
- [[Tortured Existence]]
- [[Imotekh the Stormlord]]
- [[Pitiless Plunderer]]
- [[Voq, Torchbearer]]

Prerequisites:
- Pitiless Plunderer is a creature card in your graveyard when Voq enters.
- Voq is in hand with [[symbol:3]][[symbol:b]] available, or another explicitly supplied effect returns Voq to the battlefield.
- All prerequisites of [C136](combos.md#c136) apply, except Voq replaces the specified battlefield role.
- Template stays in your graveyard. Voq remains on battlefield in the copied role.

Steps:
1. Cast or return Voq. As it enters, choose the specified graveyard creature card to copy.
2. Resolve any required copied enters ability, then establish the starter resources of the base entry.
3. Execute the base entry's sequence with Voq performing the copied role.
4. Keep Voq on the battlefield throughout the loop. Its copied abilities supply the template's role.

Results:
- Same resource engine and unbounded classification as the base entry.
- Historical alternate assembly route; inactive and excluded from current counts.

Audit Notes:
- Voq reverts to a nonartifact Voq creature card in the graveyard. Do not substitute artifact-only retrieval for the base's permitted return mechanism.

===endpanel
===endaccordion

===endpanel
===endaccordion

===accordion
===panel: Historical Appendix Notes (Original)

The following archived, merged, rejected, card-history and family-audit sections describe older Ultron builds. Their historical counts and card-presence claims are NOT current. The new summary and active catalog take precedence. C012 is now active in combos.md; its older appendix version is kept solely for provenance.

===endpanel
===endaccordion

===accordion
===panel: Archive (historical)

Combos with required cards no longer present in the deck move here, retain their original IDs and full entries, and are excluded from active counts. List the missing card(s). Dependent Voq routes become inactive as well. Restore a combo only once all its cards return and its rules/resource conditions still pass.

<a id="c012"></a>
===accordion
===panel: C012: Nim Deathmantle + Ashnod's Altar + Marionette Apprentice


[[symbol:b]]


**Historical superseded entry.** [[Marionette Apprentice]] is now in the deck; use the current [C012](combos.md#c012) instead.

[[symbol:b]]

Cards Required:
- [[Nim Deathmantle]]
- [[Ashnod's Altar]]
- [[Marionette Apprentice]]

Prerequisites:
- All permanents on the battlefield.
- [[symbol:2]] available

Steps:
1. Activate Ashnod's Altar by sacrificing Marionette Apprentice, adding [[symbol:c]][[symbol:c]].
2. When Marionette Apprentice dies, Nim Deathmantle triggers, causing you to pay [[symbol:4]] to return Marionette Apprentice from your graveyard to the battlefield and attach Nim Deathmantle to it.
3. When Marionette Apprentice enters, it triggers, creating a creature token.
4. Activate Ashnod's Altar by sacrificing a creature token, adding [[symbol:c]][[symbol:c]].
5. When the creature token dies, Marionette Apprentice triggers, causing each opponent to lose 1 life.
6. Repeat.

Results:
- Infinite creature LTB
- Infinite creature ETB
- Infinite creature sacrifice triggers
- Infinite death triggers
- Infinite lifeloss

**Choice required:** Choose the Servo-token mode of Marionette Apprentice's fabricate ability, not the +1/+1-counter mode.

===endpanel
===endaccordion

===endpanel
===endaccordion

===accordion
===panel: Merged Extensions

These configurations contain an already functioning smaller engine. They are preserved for reference but are not counted again.

<a id="c054"></a>
===accordion
===panel: C054: The Ooze + Stridehangar Automaton + Pitiless Plunderer + Altar of Dementia


[[symbol:b]]


Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Pitiless Plunderer]]
- [[Altar of Dementia]]

Base Engine: [C006](combos.md#c006).

Audit Notes:
- Same functioning loop already exists as C006 without The Ooze. Keep as an optional extension, not another engine.
- The Ooze can add counter/Mutagen utility, but it is not necessary for the existing repeatable token engine.

===endpanel
===endaccordion

<a id="c056"></a>
===accordion
===panel: C056: The Ooze + Stridehangar Automaton + Pitiless Plunderer + Arcbound Ravager


[[symbol:b]]


Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Pitiless Plunderer]]
- [[Arcbound Ravager]]

Base Engine: [C007](combos.md#c007).

Audit Notes:
- Same functioning loop already exists as C007 without The Ooze. Keep as an optional extension, not another engine.
- The Ooze can add counter/Mutagen utility, but it is not necessary for the existing repeatable token engine.

===endpanel
===endaccordion

<a id="c069"></a>
===accordion
===panel: C069: The Ooze + Stridehangar Automaton + Pitiless Plunderer + Ashnod's Altar


[[symbol:b]]


Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Pitiless Plunderer]]
- [[Ashnod's Altar]]

Base Engine: [C016](combos.md#c016).

Audit Notes:
- Same functioning loop already exists as C016 without The Ooze. Keep as an optional extension, not another engine.
- The Ooze can add counter/Mutagen utility, but it is not necessary for the existing repeatable token engine.

===endpanel
===endaccordion

<a id="c071"></a>
===accordion
===panel: C071: The Ooze + Stridehangar Automaton + Pitiless Plunderer + Blasting Station


[[symbol:b]]


Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Pitiless Plunderer]]
- [[Blasting Station]]

Base Engine: [C020](combos.md#c020).

Audit Notes:
- Same functioning loop already exists as C020 without The Ooze. Keep as an optional extension, not another engine.
- The Ooze can add counter/Mutagen utility, but it is not necessary for the existing repeatable token engine.

===endpanel
===endaccordion

<a id="c074"></a>
===accordion
===panel: C074: The Ooze + Stridehangar Automaton + Pitiless Plunderer + Carrion Feeder


[[symbol:b]]


Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Pitiless Plunderer]]
- [[Carrion Feeder]]

Base Engine: [C023](combos.md#c023).

Audit Notes:
- Same functioning loop already exists as C023 without The Ooze. Keep as an optional extension, not another engine.
- The Ooze can add counter/Mutagen utility, but it is not necessary for the existing repeatable token engine.

===endpanel
===endaccordion

<a id="c088"></a>
===accordion
===panel: C088: The Ooze + Stridehangar Automaton + Pitiless Plunderer + Grinding Station


[[symbol:b]]


Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Pitiless Plunderer]]
- [[Grinding Station]]

Base Engine: [C036](combos.md#c036).

Audit Notes:
- Same functioning loop already exists as C036 without The Ooze. Keep as an optional extension, not another engine.
- The Ooze can add counter/Mutagen utility, but it is not necessary for the existing repeatable token engine.

===endpanel
===endaccordion

<a id="c095"></a>
===accordion
===panel: C095: The Ooze + Stridehangar Automaton + Pitiless Plunderer + Krark-Clan Ironworks


[[symbol:b]]


Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Pitiless Plunderer]]
- [[Krark-Clan Ironworks]]

Base Engine: [C041](combos.md#c041).

Audit Notes:
- Same functioning loop already exists as C041 without The Ooze. Keep as an optional extension, not another engine.
- The Ooze can add counter/Mutagen utility, but it is not necessary for the existing repeatable token engine.

===endpanel
===endaccordion

<a id="c102"></a>
===accordion
===panel: C102: The Ooze + Stridehangar Automaton + Pitiless Plunderer + Phyrexian Altar


[[symbol:b]]


Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Pitiless Plunderer]]
- [[Phyrexian Altar]]

Base Engine: [C045](combos.md#c045).

Audit Notes:
- Same functioning loop already exists as C045 without The Ooze. Keep as an optional extension, not another engine.
- The Ooze can add counter/Mutagen utility, but it is not necessary for the existing repeatable token engine.

===endpanel
===endaccordion

<a id="c103"></a>
===accordion
===panel: C103: The Ooze + Stridehangar Automaton + Pitiless Plunderer + Umbral Collar Zealot


[[symbol:b]]


Cards Required:
- [[The Ooze]]
- [[Stridehangar Automaton]]
- [[Pitiless Plunderer]]
- [[Umbral Collar Zealot]]

Base Engine: [C047](combos.md#c047).

Audit Notes:
- Same functioning loop already exists as C047 without The Ooze. Keep as an optional extension, not another engine.
- The Ooze can add counter/Mutagen utility, but it is not necessary for the existing repeatable token engine.

===endpanel
===endaccordion

===endpanel
===endaccordion

===accordion
===panel: Rejected Entries

<a id="c063"></a>
===accordion
===panel: C063: Glaring Fleshraker + Ashnod's Altar + Scrap Trawler + Workshop Assistant


[[symbol:c]]


**Rules-invalid — not active and not an absent-card archive entry.**

Cards Required:
- [[Glaring Fleshraker]]
- [[Ashnod's Altar]]
- [[Scrap Trawler]]
- [[Workshop Assistant]]

Audit Notes:
- Invalid recursion: Scrap Trawler and Workshop Assistant both have mana value 3. Trawler cannot return Assistant when Trawler dies. Extra mana or an Eldrazi Spawn does not fix this zone/target failure.

===endpanel
===endaccordion

===endpanel
===endaccordion

===accordion
===panel: Card Change History (historical)

Deck changes are listed in chronological order based on the builds discussed. This records the working decklist decisions, not purchase dates.

### Original 108-core build

- The earlier catalog included [[Doctor Doom, Unrivaled]] + [[Tainted Pact]] as a standalone alternate win condition.
- The earlier decklist also contained [[Bloodline Recollector]] and [[Liliana the Repentant]] before the draw/self-mill experiment.

### Graveyard and card-access package

- **Out:** [[Bloodline Recollector]], [[Liliana the Repentant]]
- **In:** [[Mesmeric Orb]], [[Yawgmoth, Thran Physician]]
- **Reason:** Strengthen self-mill, artifact-to-graveyard triggers with Ultron, sacrifice utility, and repeatable card draw.
- **Combo impact:** Two conditional [[Yawgmoth, Thran Physician]] + [[Out of the Tombs]] configurations were subsequently documented, using [[Zulaport Cutthroat]] or [[Sephiroth, Fabled SOLDIER // Sephiroth, One-Winged Angel]] to offset life payments.

### Artifact-counter combo package (current list)

- **Out:** [[Doctor Doom, Unrivaled]], [[Tainted Pact]]
- **In:** [[Super Shredder]], [[Animation Module]]
- **Reason:** Favor synergistic artifact-creature sacrifice loops and +1/+1 counter production over the Doom/Pact library-empty win condition.
- **Combo impact:** The original Doom/Pact core was retired; five Animation Module combinations appeared in the newer Commander Spellbook export.

### Catalog rebuild and review

- The original 108-core baseline was reconciled with the current decklist.
- The incomplete two-card Nim Deathmantle + Ashnod's Altar entry was retired; separate, complete Deathmantle loops remain.
- Seven further conditional Module/Ooze/Shredder outlet configurations were identified during the later rules review.
- All retained configurations were **renumbered C001–C119**, and the card index was regenerated. The total counts configurations, not necessarily independent minimal win conditions.

### Not part of the confirmed changes

[[Bitter Ordeal]], [[Agatha's Soul Cauldron]], and a potential [[Darksteel Citadel]] substitution were discussed as options, but **none is included in the current submitted decklist**. [[Jet Medallion]] remains in the list.

### Latest supplied decklist

- **Out:** [[Hex Parasite]], [[Overflow Submatrix]]
- **In:** [[Tarrian's Soulcleaver]], [[Voq, Torchbearer]]
- [[Dross Scorpion]] and [[Retrofitter Foundry]] remain.
- This file uses the latest supplied 99 plus [[Ultron the Annihilator]]; no deck changes were made during formatting.
- [[Marionette Apprentice]] is absent; C012 is retained in Archive.
- Historical descriptions above refer to earlier builds, not additional changes to the latest list.

===endpanel
===endaccordion

===accordion
===panel: Audit Notes and Limitations (historical Ultron audit)

# Ultron the Annihilator — revised combo catalog and audit

Audited against the latest 99-card list supplied in this conversation; commander: Ultron the Annihilator. Source: `combos(20261105-051133).md`, entries C001–C119. Decklist unchanged. Original IDs are retained so every disposition can be traced. New Soulcleaver entries use T001–T014; Voq assembly routes use V IDs.

## Audit result

| Measure | Count |
|---|---:|
| Original entries | 119 |
| Archived: missing required card | 1 |
| Rejected: invalid recursion | 1 |
| Merged optional extensions | 9 |
| Retained source configurations | 108 |
| Of those, unbounded resource loops | 101 |
| Of those, finite sequences | 7 |
| New Soulcleaver configurations | 14 |
| Revised distinct base configurations | 122 |
| Unbounded configurations in revised base catalog | 115 |
| Finite configurations in revised base catalog | 7 |
| Grouped mechanical families | 24 |
| Conditional Voq role substitutions | 156 |
| Voq routes for unbounded bases | 152 |
| Voq routes for finite bases | 4 |

**Interpretation:** The answer under this audit's explicit counting convention is **122 distinct base configurations: 115 unbounded loops and 7 finite sequences**, plus the separately enumerated Voq assembly routes. These are not 122 independent mechanisms or 122 guaranteed wins. The configurations group into **24 mechanical families** (22 with unbounded engines and two consisting of finite sequences). A family is a practical explanation grouping, not a mathematically canonical definition of independence. Alternate outlets/reducers within a family remain separate configurations; optional supersets are merged.

This is a bounded audit of the supplied catalog plus the explicitly described Tarrian/Voq routes. It does not claim exhaustive enumeration of every interaction in the 100-card deck, every generic fuel choice, all opposing graveyards, tutors, Sculpting Steel/Mycosynth Gardens substitutions, or added payoff permutations. The earlier 150–180 projection was not an audited number and should be retired. Do not add Voq routes to 122 and label the result “independent combos.”

## Counting and execution conventions

- **Unbounded:** For any chosen finite number of repetitions, the line restores the resources needed for the next repetition without consuming a finite library, graveyard supply, or life total. Actual play uses finite loop shortcuts. A directly lethal line ends the game before a literal infinite number is performed.
- **Finite:** The stated engine consumes library/graveyard cards or another unreplenished resource. Finite does not mean weak; some finite lines are lethal with enough remaining resources.
- **Lethal:** Enough direct damage or life loss for the remaining opponents under ordinary conditions. Opposing prevention/replacement effects, interaction, hexproof where targets are needed, and effects preventing loss can change this. Mill empties a library; it normally does not eliminate a player until a later failed draw.
- **Required cards:** Every named base/template card is in the supplied list except rejected C012. Extra starter bodies, Zombies, mana artifacts, imprint cards, noncreature-artifact mana value, or empty libraries are explicit requirements even when not included in a legacy entry's title. Consequently a “three-card configuration” is not necessarily a self-contained three-card combo.
- **Deduplication:** Count one exact named card set once; merge a larger engine if the same loop already works after deleting its optional card. Keep alternative mana outlets, reducers, and substantially different resource architectures as distinct configurations. Generic interchangeable fuel bodies do not create more configurations. Some generic bodies can accidentally complete smaller engines; select the specified ordinary fuel if claiming minimality.
- **Setup:** Named permanent engines are on your battlefield unless stated otherwise. You control all fodder and tokens. Initial casting/equip costs have already been paid unless an entry explicitly describes a first cast. No graveyard-exile replacement or effect prevents necessary entries, sacrifices, casting, activation, or life gain. Triggers may be ordered as indicated; opponents receive normal opportunities to respond.
- **Timing:** Repeat creature/artifact casts in your main phase with the stack empty; equip and Mutagen activation are sorcery-speed. Tapping fresh noncreature artifacts for their own abilities is legal. Clock's tap-two-artifacts cost works with newly entered artifact creatures, because it is not those creatures' tap-symbol ability.
- **Outputs:** Repeated token creation does not necessarily accumulate tokens; repeated gain-life events can merely offset a cost. A life-neutral engine does not create an arbitrarily high life total. Choose whether to keep surplus tokens or convert them into mana; do not count the same token as spent twice.

## Material corrections

1. **C012 archived:** Marionette Apprentice is absent. It cannot become available merely by adding Voq unless an opponent's graveyard is assumed; this audit does not assume one.
2. **C063 rejected:** Workshop Assistant and Scrap Trawler have equal mana value, three. Trawler cannot retrieve Assistant. This is an invalid loop, not a mana-seed issue.
3. **Nine Ooze supersets merged:** C054, C056, C069, C071, C074, C088, C095, C102, C103 retain optional utility but are already functioning Plunderer/Stridehangar loops without The Ooze.
4. **Seven finite sequences separated:** C002, C026, C027, C030, C031, C043, C075. Top actually draws a library card each iteration; Ooze/Clock has finite exile feed.
5. **C050/C051 repaired:** Colossus costs eleven; ten total mana value of noncreature artifacts is insufficient for repeated free casts.
6. **Artifact identity matters:** Voq is an artifact on the battlefield when copying an artifact creature, but is a nonartifact Voq card again in the graveyard. Artifact-only return loops cannot blindly recycle him. Deathmantle and Out of the Tombs can return creature cards regardless of artifact type.
7. **The Ooze cannot be copied by Voq:** It is a noncreature artifact, as are Spine, the Altars, Clock, Module, and the Equipment. The earlier suggestion that Voq could copy The Ooze was incorrect.
8. **Soulcleaver triggers once per artifact-creature death:** The wording is one “artifact or creature” trigger. Treasure sacrifices give additional counter events. Its “another” excludes the Equipment itself, not its host.
9. **Ballista must survive paying its ability:** Maintain two initial counters for the Gravecrawler lines and three for Stridehangar's buffed 2/2 Thopter line. At zero toughness Ballista dies before a restoring trigger can save it.
10. **Seed and mana improvements:** C082 needs one floating mana before casting the seven-mana Spine; its Spawn arrives too late to fund that same cast. C059–C062 may sacrifice Spawns to Ashnod for two; KCI cannot sacrifice those nonartifact Spawns. C021's Carrion Feeder already supplies its additional Zombie. C031 deals damage on both Top and Spawn entering.

## Mechanical families and validated procedures

The following procedures are part of every corresponding entry. They replace the older file's steps/results wherever those conflict. Each entry below specifies its exact named cards and any further setup or resource correction; read it together with its family procedure.

### F01 — Gravecrawler recasting

Entries: C001, C003, C004, C005, C009, C010, C018, C019, C021, C022, C032, C033, C034, C035.

Gravecrawler is the repeating body. Keep a different Zombie on the battlefield whenever casting it from the graveyard; Carrion Feeder, The Ghoul, and Warren Soultrader can supply this role when present. Otherwise an additional Zombie is a real extra requirement, not a two- or three-card self-contained combo. Start with Gravecrawler on the battlefield, or supply [[symbol:b]] for its first cast.

Sacrifice Gravecrawler, fund [[symbol:b]], then recast it in your main phase with the stack empty. Phyrexian Altar alone supplies [[symbol:b]]; Pitiless Plunderer supplies a Treasure; The Ghoul supplies a Treasure when its death trigger targets YOU. The Ghoul sees the nontoken Zombie Gravecrawler, not arbitrary Servos, and adds two rad counters each cycle. Warren Soultrader is a Zombie and supplies a Treasure but costs one life: Reservoir, Zulaport, or Sephiroth must offset that cost. With Reservoir, gain life from the recast before paying the next life. With Sephiroth, resolve the drain before continuing; the real card transforms on the fourth death-trigger resolution and its emblem continues the engine. Decline optional Sephiroth ETB/attack sacrifices.

Ashnod's Altar variants with Plunderer/Ghoul net [[symbol:c]][[symbol:c]]; nonmana outlets spend the Treasure to recast and are mana-neutral. Each cycle casts a spell and produces one creature death/ETB. Blasting Station untaps when Gravecrawler enters and deals direct damage. Altar of Dementia mills two per sacrifice. Carrion Feeder grows. Zealot surveils; library contents are finite, but the sacrifice loop can continue. Gravecrawler itself is not an artifact: Ultron needs the Treasure sacrifice or another artifact event to drain. C001 alone does not trigger Ultron.

### F02 — Top engines — finite library

Entries: C002, C027, C030, C031, C043.

Tap Top: draw a real card, then put Top on the library. Recast Top using Forge, or Citadel in C002. Do not activate after the library has become empty. If the starting library contains L cards, at most L safe iterations occur without an added draw replacement/replenishment effect. These are finite sequences, not unbounded cast/draw engines.

Cloud Key naming Artifact, Foundry Inspector, or Anvil imprinting an artifact makes Top free through Forge. In C031, float [[symbol:1]]; each Top cast creates a Spawn that can sacrifice itself for [[symbol:c]] to fund the next cast. Both the Spawn and Top entering trigger Fleshraker, dealing two damage to each opponent per iteration. The Spawn is not an artifact. Top has no summoning-sickness restriction.

In C002, start at two or more life and a nonempty library. Citadel costs one life per Top cast; Reservoir refunds the spell-count amount. If s spells preceded the loop, N iterations give net N*s + N*(N-1)/2 life. Reservoir shots cost 50 each, and paying to zero life normally loses the game; reserve at least one life. This can be lethal well before exhausting the library, but available library and life determine its damage budget.

### F03 — Plunderer / Stridehangar token replacement

Entries: C006, C007, C016, C020, C023, C036, C041, C045, C047.

Keep Plunderer and Stridehangar alive. Sacrifice an extra creature (an artifact creature for Ravager, Grinding Station, or KCI). Plunderer creates a Treasure; Stridehangar's replacement effect adds a Thopter to that same token-creation event. Sacrifice that Thopter and repeat. Stridehangar is not a trigger and does not recursively replace its own added Thopter.

The Thopter is effectively 2/2 while Stridehangar remains, because of its anthem. Every cycle adds a Treasure that may be retained or sacrificed for colored mana; the number of deaths/entries is unbounded. Ashnod/KCI additionally produce two colorless, Phyrexian Altar one colored, per sacrificed Thopter. Ravager/Feeder gain counters; Blasting Station deals one damage and untaps on the replacement creature entering; Grinding Station untaps on artifact entry and mills three. Dementia mills two per Thopter. Mill can empty libraries but is not, by itself, immediate player elimination; Zealot's surveil has finite card access. Ultron present makes the artifact deaths lethal.

### F04 — Dross Scorpion / Foundry Servo recycling

Entries: C008, C028.

Have Foundry untapped and [[symbol:2]]. Pay [[symbol:2]], tap Foundry to create a Servo. Sacrifice it to the named two-mana outlet. Its death triggers Scorpion; target Foundry and untap it. The [[symbol:2]] is recovered exactly, so the loop is mana-neutral. It creates repeated artifact-creature entries/deaths, not a growing token army or surplus mana. Scorpion remains on the battlefield. Ultron supplies a lethal payoff if present.

### F05 — Imotekh / Deathmantle artifact-body recycling

Entries: C011, C037.

Besides the three named cards, control a nontoken artifact creature and float [[symbol:2]]. Sacrifice that body for [[symbol:c]][[symbol:c]]. Let Deathmantle's trigger resolve, paying [[symbol:4]] to return it. Because an artifact card leaves your graveyard, Imotekh creates two Necrons. Sacrifice one Necron for [[symbol:c]][[symbol:c]], then sacrifice the body again and pay [[symbol:4]]; this retains one Necron each cycle with no further seed mana.

Alternatively sacrifice both Necrons each cycle: generate [[symbol:6]], spend [[symbol:4]], net [[symbol:c]][[symbol:c]], without accumulating the tokens. Mix these choices to obtain any finite requested amounts of mana and tokens. Do not sacrifice Imotekh as the repeating body: it would not be on the battlefield to see its own return. Deathmantle's cost is paid while its trigger resolves, not by activating the Equipment. Generic body, graveyard access, and seed mana remain required.

### F06 — Deathmantle / creature ETB token

Entries: C013, C014, C039, C098.

For Bowmasters, start with no Army and [[symbol:2]]. Sacrifice Bowmasters for [[symbol:2]], pay [[symbol:4]] through Deathmantle using the seed, return Bowmasters, resolve its ETB for one damage and a 1/1 Army. Sacrifice that Army for [[symbol:2]]; this funds half the next return, and Bowmasters supplies the other half. Sacrifice the Army before the next amass so a fresh token is created each cycle. Mana-neutral and directly lethal.

For Ultron with Ashnod/KCI, start with its Robot. Sacrifice Robot for [[symbol:2]] while Ultron sees its death, then sacrifice Ultron for [[symbol:2]]. Leave the commander in the graveyard and pay [[symbol:4]] to Deathmantle. Ultron returns and creates the next Robot. Mana-neutral, one Robot death drain per cycle. Ultron does not trigger for its own death.

C098 uses Phyrexian Altar plus Plunderer: Robot + Ultron sacrifices yield two Altar mana and two Treasures. Resolve the Plunderer trigger above Deathmantle's trigger when Ultron dies; sacrifice both Treasures for the remaining two mana before paying [[symbol:4]]. Ultron drains for the Robot and for a Treasure sacrificed while it is still present. Resources are recycled, not stockpiled. Casts/storm do not increase from reanimation.

### F07 — Skullclamp / empty-library recycling

Entries: C015, C040, C044, C053, C055, C073, C099, C100, C101, C104.

Require an empty library and two OTHER nontoken creature cards that can be repeatedly returned. Both must be artifact creatures for KCI/Ravager. Use a body that survives Clamp's -1 toughness for the conventional two-sacrifice line; e.g. Metalworker and Workshop Assistant are available 2-toughness artifact bodies. Alternatively let a 1-toughness Clamp carrier die as a state-based action and sacrifice the other body before Clamp resolves, but recheck the mana budget because that first body did not go through the outlet.

Pay [[symbol:1]] to equip Clamp in your main phase with an empty stack. Sacrifice BOTH bodies before the Clamp trigger resolves. Order optional/artifact-return triggers so they do not remove fuel from the graveyard first. Out of the Tombs replaces the two draws separately and returns both bodies. These are replacement events, not draws. If either replacement lacks a creature card, you lose. Repeat the equip. Ashnod/KCI generate four mana per two deaths, spending one (net three); Phyrexian Altar generates two, spending one (net one colored). With Plunderer and a free outlet, two Treasures fund one equip and leave one surplus.

With Warren Soultrader, pay two life for the two sacrifices, offset it with Zulaport/Sephiroth, create two Treasures, and spend one per equip (start at least three life). C104 specifically uses Supplier as an auto-dying Clamp body and Blasting Station for the second death; resolve Station damage/Plunderer before Clamp, then returning bodies untaps Station. Supplier's mills are harmless on the empty library. Decline optional Sephiroth sacrifices; the real Sephiroth transforms and its emblem takes over. All bodies must be restored on every cycle; a token cannot substitute for a returning card.

### F08 — The Ooze / Stridehangar countered-body recycling

Entries: C017, C042, C046.

Start with another creature already carrying at least one +1/+1 counter (artifact creature for KCI). Sacrifice it to the outlet. The Ooze creates a Mutagen, and Stridehangar adds a Thopter. During your own main phase with an empty stack, spend [[symbol:1]], tap and sacrifice Mutagen, targeting the Thopter with a +1/+1 counter. Sacrifice that countered Thopter and repeat.

Ashnod/KCI generate [[symbol:2]] per death and spend [[symbol:1]] for Mutagen, net [[symbol:1]]; Phyrexian Altar generates one and spends one, net zero. No continuing graveyard exile is needed after the initial countered creature. If the starter has more counters, extra Mutagens may be produced; the proof needs only one. The Ooze is a noncreature artifact and is not sacrificed. Token production counts events, not a growing creature army; Ultron adds lethal artifact-death triggers. Clear all intervening triggers before each sorcery-only Mutagen activation.

### F09 — Tortured Existence / Imotekh exchange

Entries: C024, C038, C052, C070, C072.

Keep two artifact creature cards alternating between hand and graveyard. Choose the current graveyard card as target, pay [[symbol:b]], and discard the other as the cost. Return the target to hand. Imotekh sees an artifact card leave your graveyard and creates two Necrons. Repeat with the two cards exchanged; tokens are resources, not the exchanged cards.

Clock variant additionally needs an untapped artifact that taps for [[symbol:b]]; Vault of Whispers in this list is a concrete choice. Tap it for [[symbol:b]], exchange cards, then tap the two new Necrons to Clock to untap Vault. Summoning sickness does not stop paying Clock's tap-two-artifacts cost. Necrons accumulate tapped. The Phyrexian Altar version sacrifices one of the two Necrons for the next [[symbol:b]], retaining one each cycle, or sacrifices both for surplus mana. Other versions use Plunderer: sacrifice both Necrons through the outlet, create two Treasures, spend one for the next [[symbol:b]]. Blasting Station's two untap triggers can be resolved separately with an activation between them to sacrifice both Necrons. These lines do not cast the exchanged cards, so no storm increase; library mill is finite card removal.

### F10 — Foundry / Stridehangar Thopter conversion

Entries: C025, C029.

Begin with an untapped Foundry and a Thopter. Tap Foundry and sacrifice that Thopter to create a Construct; Stridehangar adds a replacement Thopter. In C025, tap both new artifact tokens to Clock to untap Foundry. You accumulate tapped Constructs; the replacement Thopter may also be tapped when sacrificed. In C029, Scorpion sees the Thopter die and untaps Foundry before its token-making ability resolves; Constructs accumulate untapped. Neither line uses Foundry's [[symbol:2]] Servo ability or requires ongoing mana. Ultron turns the Thopter deaths into lethal drain. Without a payoff, a token army is not automatically an immediate win or an extra combat step.

### F11 — The Ooze / Clock — finite graveyard feed

Entries: C026, C075.

Tap The Ooze, exile an existing targetable graveyard card, and create Mutagen plus a Stridehangar Thopter. Tap those two artifacts to Clock to untap The Ooze. C026 can do this only once per available graveyard card; it does not refresh the fuel.

C075 taps Grinding Station and sacrifices a tapped Mutagen after the Clock payment to mill three, then uses a newly milled card as the next exile fuel. New artifacts entering untap Station. This can empty libraries, but each cycle consumes actual library/graveyard cards, so it remains finite without another replenishing mechanism. If milling another player, they must have cards in the library when that feed is needed. No Mutagen activated ability is used here, so its sorcery-only restriction does not govern the sacrifice-to-Station step. The Ooze is not a creature and can use its own tap ability the turn it enters.

### F12 — Warren / Stridehangar / life offset

Entries: C048, C049.

Start at two or more life with an extra creature. Pay one life and sacrifice it to Warren. Resolve Zulaport/Sephiroth's death drain to regain that life, then resolve Warren to create a Treasure and, through Stridehangar, a Thopter. Sacrifice the Thopter and repeat. The Thopter survives the anthem as a 2/2; its size does not affect Warren's cost. Treasures accumulate and can generate arbitrary colored mana. Zulaport drains every opponent, Sephiroth/emblem one target per death; both lines are directly lethal. On the real Sephiroth's fourth death trigger it transforms and supplies its emblem; Voq copying the front cannot transform but retains its working drain trigger. Maintain a valid drain target while an opponent remains.

### F13 — Metalwork Colossus / Warren / Reservoir

Entries: C050, C051.

Metalwork Colossus costs [[symbol:11]], not [[symbol:10]]. Maintain at least 11 total mana value of noncreature artifacts, excluding any temporary fodder you need to sacrifice, so EACH cast is free. Begin with Colossus in hand and enough life to pay Warren after Reservoir resolves.

Cast Colossus for zero, resolve Reservoir's growing life gain, then pay one life to sacrifice Colossus to Warren. With Plunderer get two Treasures; with Stridehangar get a Treasure and a Thopter. Sacrifice those two artifacts to Colossus's graveyard ability to return it to hand. They are sacrificed as the cost, so the two Treasures cannot also be sacrificed for mana. Recast and repeat. Life and storm grow; Reservoir becomes lethal. Colossus is an artifact in its graveyard, but Voq copying it is not: Voq does not gain the graveyard-return permission after dying and does not become a zero-mana Colossus spell in hand.

### F14 — Reduced-cost Trawler / Retriever exchange

Entries: C057, C058, C068, C077, C080, C094, C097.

Start with Retriever on the battlefield and Trawler in the graveyard. Sacrifice Retriever, returning Trawler to hand. Cast Trawler; sacrifice it, using its own death trigger to return the lower-mana-value Retriever. Cast Retriever, restoring the start. Cloud Key chooses Artifact or Creature; Inspector reduces artifact costs; Anvil imprints an artifact or creature. For this pair the cast totals are [[symbol:2]]+[[symbol:1]]=3 with a one-mana reducer, or [[symbol:1]]+[[symbol:0]]=1 with Anvil.

Ashnod/KCI generate four per full two-body cycle, net one or three respectively. Phyrexian Altar generates two; with Anvil it spends one and nets one mana of any color. The initial Retriever sacrifice pays for Trawler (two or one); no extra seed is required in that starting arrangement. Targets must be in the graveyard when triggered abilities are stacked. Trawler can return Retriever (2 < 3) but cannot return an equal-value 3-mana artifact. Voq cannot replace either repeating artifact card in these lines, because it reverts to a nonartifact in the graveyard.

### F15 — Fleshraker / two artifact-creature exchange

Entries: C059, C060, C061, C062, C083, C084, C085, C086.

Keep Fleshraker and the outlet on the battlefield. One recycler starts in hand, the other in the graveyard; fund the first cast in full. Cast the hand card, create a Spawn from Fleshraker's colorless-cast trigger, then let the artifact creature enter. Each entry deals one damage to each opponent, totaling two per cast. Sacrifice the artifact creature to return the other card to hand; repeat with roles exchanged.

Myr Retriever pairs with Junk Diver, Workshop Assistant, or Scrap Trawler. Junk Diver also pairs with Workshop Assistant. These work because Diver/Assistant/Retriever can return another artifact, and Trawler can return the lower-value Retriever. The Trawler/Assistant pair does not work and is excluded as C063.

Ashnod's Altar can sacrifice both the artifact creature AND the nonartifact Spawn for four mana per cast: over a two-cast cycle this is eight, spending five for a Retriever/3-mana pair (net three) or six for Diver/Assistant (net two). KCI cannot sacrifice a Spawn; use the Spawn's own mana ability for one plus KCI's two, totaling six per two-cast cycle (net one or zero). A three-mana first-cast seed always suffices. Direct damage is unbounded without drawing cards. Voq may replace stationary Fleshraker, not either recycled artifact card.

### F16 — Imotekh / two artifact-creature exchange

Entries: C064, C065, C066, C067, C089, C090, C091, C092.

Start one recycler on the battlefield and the other in the graveyard. Sacrifice the battlefield card for two mana and return its partner to hand. Imotekh creates two Necrons. Sacrifice a Necron if necessary to pay the partner's full cost; cast that partner and sacrifice it to return the original. Another pair of Necrons appears. Recast the original and repeat.

Each full two-cast cycle produces four Necrons and the two artifact sacrifices. If all Necrons are sacrificed, Ashnod/KCI produce 12 mana; casting costs total five for Retriever plus a 3-mana card, or six for Diver/Assistant, net seven or six. Retain some Necrons instead of converting all to mana if desired. No initial mana is needed when starting with a recycler on the battlefield: its two plus one Necron's two pay even a 3-mana partner. Voq can replace stationary Imotekh; it cannot replace the recycled cards because their artifact identity in the graveyard matters. No Trawler/Assistant pair is admitted.

### F17 — Spine / Imotekh / KCI

Entries: C076, C079, C082, C093.

Sacrifice Spine for two, resolve its self-return trigger, then Imotekh creates two Necrons because an artifact card left the graveyard. Sacrifice both Necrons for four, producing six total. Recast Spine and resolve its destruction trigger. Cloud Key naming Artifact or Inspector makes Spine cost six: neutral. Anvil imprinting an artifact makes it cost five: net one.

Fleshraker instead leaves Spine at seven; maintain one floating mana before the cast, spend seven from the available seven, then the cast trigger creates a Spawn. Sacrifice that Spawn for one to restore the floating seed. The Spine and Spawn entries also provide two damage to each opponent per cast. You cannot use a not-yet-created Spawn to pay the cost of the spell that will create it.

Destruction of opposing permanents is bounded by targets, but the engine can continue: target your own Spine with its ETB trigger and sacrifice Spine to KCI in response; that destruction trigger then has an illegal target. This avoids destroying a permanent needed for the loop. Voq can replace stationary Imotekh, Inspector, or Fleshraker as applicable, but not noncreature Spine.

### F18 — Sculpting Steel copying Spine

Entries: C078, C081, C087, C096.

Keep a real Spine on the battlefield as the copy template. Start Steel in hand and fund its first cast: two with Key/Inspector, one with Anvil, or three with Fleshraker. Steel enters copying Spine, including the ETB and self-return death abilities. Sacrifice Steel to KCI for two. Its copied death trigger can find that same card in the graveyard and returns Steel to hand, even though its copied characteristics have reset there.

Recast for two with Key/Inspector (neutral), one with artifact-imprinted Anvil (net one), or three with Fleshraker (two KCI plus one from the cast-generated Spawn, neutral). Fleshraker adds two damage per cycle. To keep repeating after opponents run out of destructible permanents, target the Steel-as-Spine with its own ETB trigger and sacrifice it in response. This is a leaves-the-battlefield self-return effect, not a requirement that Steel still be named Spine in the graveyard. Voq cannot copy either noncreature artifact template but can replace stationary Inspector/Fleshraker.

### F19 — Stationary Trawler / KCI / Sol Ring exchange

Entries: C105.

C105 begins with Trawler, Retriever and KCI on the battlefield; Sol Ring and Junk Diver in the graveyard. Sacrifice Retriever for two. Retriever returns Diver, while Trawler returns Sol Ring (1 < 2). Cast Ring for one, tap it for two, then sacrifice it for two. Cast Diver for three and sacrifice it for two; Diver returns Retriever, while Trawler returns Ring (1 < 3). Recast Ring for one, tap for two and sacrifice for two. Cast Retriever for two. The starting zones are restored.

The cycle generates 12 and spends seven, net five colorless, with four casts and artifact deaths. Resolve target triggers in the stated order; do not try to move a card from hand to graveyard using Trawler. Voq may copy the STATIONARY Trawler because it never has to be an artifact in the graveyard here. Retriever and Diver remain real artifact cards. Ring is not a creature, so its tap ability works immediately after each cast.

### F20 — Animation Module / inherent counter source

Entries: C106, C107, C108, C109, C110, C115, C116, C117, C118.

With Feeder/Ravager plus Plunderer, sacrifice suitable creature fodder through the creature's own ability; resolve Plunderer first to get the Treasure, then the counter ability. Module spends that Treasure to make a replacement Servo. Feeder takes creatures; Ravager takes artifacts. Both stay alive. This is mana-neutral and grows the outlet.

With Super Shredder, a qualifying other permanent leaving puts a counter on Shredder; Module pays one to replace the sacrificed Servo. Ashnod/KCI provide two (net one); Phyrexian Altar provides one (neutral). Extra creature starter is needed; KCI requires artifact fodder. C115–C118 instead use Plunderer to pay Module and a nonmana outlet, so each cycle is neutral. Order Plunderer above the Shredder trigger to have its Treasure available, or use a floating one-mana buffer. Sacrificing the Treasure causes another Shredder trigger, so decline extra Module payments unless funded. Blasting and Grinding Stations untap on the Servo's entry. Dementia/Grinding empty libraries; Blasting deals direct lethal damage; Zealot is card-access bounded although deaths/counters can continue. Adding Shredder to C106/C109 is not a new minimal engine.

### F21 — Yawgmoth / empty-library life-neutral return

Entries: C111, C112.

Besides the named three cards, control another nontoken creature. Have an empty library and at least two life. Pay one life and sacrifice that body to Yawgmoth, choosing no target for the optional -1/-1 counter. Resolve Zulaport/Sephiroth's death drain first to regain one life. Resolve Yawgmoth; Out of the Tombs replaces the draw with returning the body. Repeat.

No -1/-1 counter need be placed, so you do not shrink a needed creature or require a target. Without the life-offset ability the line is life-limited. The real Sephiroth transforms into its emblem engine after the fourth death-trigger resolution; decline optional ETB sacrifices. This is direct lethal drain and repeated creature deaths/ETBs, not actual card draw or spellcasting. If a recycled body would cause extra mandatory draws on entry, check that sufficient additional creature cards remain to replace them; choose a plain body instead. Voq can replace stationary Yawgmoth or the drain creature with its template left in the graveyard.

### F22 — The Ooze / Animation Module counter transfer

Entries: C113, C114, C119.

With Ashnod/KCI, start with an extra body (artifact creature for KCI), an untapped Ooze, one targetable graveyard card, and two mana. Tap Ooze to exile that card and create Mutagen. During your main phase with an empty stack, spend one to activate Mutagen targeting the starter; spend one on the resulting Module trigger to create a Servo. Sacrifice the countered starter for two; Ooze creates Mutagen. Spend those two to put a counter on the Servo and make a new Servo, then sacrifice the countered Servo and repeat.

Each cycle generates two and spends two: mana-neutral. Each countered body produces one Mutagen; each Module payment produces one Servo, both consumed in the next cycle. C119 uses Phyrexian Altar plus Plunderer instead: the sacrifice produces one Altar mana and a Treasure, together funding the same two expenses. It is also neutral, not surplus mana. Every Mutagen activation waits for an empty stack; seed graveyard fuel is not needed again after the first countered sacrifice. Ultron adds lethal artifact-death drains to the repeatable engine.

### F23 — Soulcleaver / Module Servo replacement

Entries: T001, T002, T003, T004, T005, T006, T007, T008, T009.

T001–T009 each use Soulcleaver already attached to a creature that remains alive. Casting Equipment costs [[symbol:1]] and equipping costs [[symbol:2]]; these are setup costs, not loop expenses. A dead artifact creature triggers Soulcleaver once, not twice. The Equipment itself must remain on the battlefield; its word “another” excludes Soulcleaver itself, not the equipped creature. If its host dies, it cannot put useful counters on that departed host. Each separate Treasure sacrifice can create a further counter event and hence a separate optional Module trigger; this is why trigger ordering and declining unpaid extras matter.

T001/T002 generate two and spend one; T003 generates and spends one. T004–T007 use Plunderer's Treasure to pay Module after a nonmana outlet kills a Servo. T008/T009 use Warren's Treasure and a drain creature to cover its life payment. All restore creature fodder; no finite library or graveyard fuel is consumed by the sustained loop. Each entry below gives exact outlet prerequisites. Equipment variants with Feeder/Ravager plus Plunderer contain existing C106/C109, so they are extensions, not added cores. Adding Ooze, another payoff, or another Equipment to a working smaller loop is likewise not counted again.

### F24 — Soulcleaver / Walking Ballista resource recycling

Entries: T010, T011, T012, T013, T014.

T010/T011 use Ballista as the repeatable Gravecrawler-killing outlet. T013 applies the same two-counter-restored/one-counter-spent idea to a Module-created Servo, paying Module with Plunderer's Treasure. Ballista must retain a counter before any trigger resolves: use at least TWO initial counters. The spare counter each cycle can hit opponents.

T012 kills Stridehangar's 2/2 Thopter; T014 kills Imotekh's 2/2 Necrons. Each kill spends two counters and must start with THREE, leaving one while damage resolves. Creature death and Treasure sacrifice restore two counters; the Treasure's mana funds the resource engine and leaves surplus. Convert mana through Ballista's [[symbol:4]] counter ability to damage opponents. These are five explicit outlet configurations within one explanation family, not five independent mechanisms. Only T013 requires Animation Module. Voq copying Ballista normally enters with zero counters (X=0) and dies before it can be equipped; that is not an accepted substitution.



## Sources and rules consulted

Primary evidence is printed card text and Wizards' rules/release notes. Several newer cards were checked from their printed-card images because the relevant release-note page did not list the card. The following are verification links, not an assertion that every card has a specific official combo ruling. The loop proofs and classification are this audit's deductions from those rules and texts.

- [Star Trek release notes — Voq entry-copy text](https://magic.wizards.com/en/news/feature/star-trek-release-notes).
- [Comprehensive Rules, effective September 25, 2026](https://media.wizards.com/2026/downloads/MagicCompRules%2020260925.txt): 400.7 (new zone object), 707.2 (copiable values), 701.27c (single-faced permanents do not transform), 704 (state-based actions), 605 (mana abilities), 121 (individual draws), 702.6 (equip).
- [Kaladesh release notes](https://magic.wizards.com/en/news/feature/kaladesh-release-notes-2016-09-16): Animation Module and Metalwork Colossus.
- [Aether Revolt release notes](https://magic.wizards.com/en/news/feature/aether-revolt-release-notes-2017-01-06): Scrap Trawler and Walking Ballista.
- [Warhammer 40,000 release notes](https://magic.wizards.com/en/news/feature/warhammer-40000-commander-release-notes-2022-09-19): Out of the Tombs and separate draw replacements.
- [Teenage Mutant Ninja Turtles release notes](https://magic.wizards.com/en/news/feature/teenage-mutant-ninja-turtles-release-notes): The Ooze and the sorcery-only Mutagen ability.
- [Aetherdrift release notes](https://media.wizards.com/2025/downloads/DFT_Release_Notes_n3YgBw67Ww/EN_MTGDFT_ReleaseNotes_20241111.pdf): Stridehangar replacement effect and anthem.
- [FINAL FANTASY release notes](https://media.wizards.com/2025/downloads/FIN_Release_Notes_3O87RLY5EO/EN_FIN_Release_Notes_2025_1_15.pdf): Sephiroth's transformation and emblem.
- Printed Wizards card images, reproduced by a card index: [Ultron](https://mtg.wtf/cards/msc/668.png), [Super Shredder](https://mtg.wtf/cards/tmt/83.png), [The Ghoul](https://mtg.wtf/cards/sld/2448.png). Soulcleaver's card text was checked against its printed card and [Gatherer record](https://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=636987); the latter returned access denied during this session, so no unobserved Gatherer ruling is asserted.

## Audit limits

This is a manual rules-and-resource audit with programmatic checks of card presence, ID coverage, exact named-set duplication, and count reconciliation. It is not a game-engine simulation, formal proof of all interactions, exhaustive combo search, win-rate measurement, or verification against every possible opposing board. The generic-fuel convention prevents a unique absolute count of mathematically minimal complete card sets. The reported 122 is reproducible for the specified catalog and new entries under the conventions above. Creature cards in opponents' graveyards and unrequested deck changes were excluded.


### Format and maintenance

- Original accordion/panel markers, wiki card links, C anchors, numbered Steps, Results and Card Index are retained.
- Source C IDs remain stable; new equipment entries use T IDs and Voq alternate routes use V IDs.
- Archive is mandatory whenever a required card leaves the deck. Rules-invalid lines and redundant extensions remain separately labeled.

===endpanel
===endaccordion
