# Class 5: Intentionality, mind-reading and machine creativity

## Three stances
| Stance | Use | Example |
|---|---|---|
| **Physical** | Predict by physics | Two balls dropped from a tower |
| **Design** | Predict from purpose | Alarm rings at 7 because designed to |
| **Intentional** | Treat as rational agent with beliefs and desires | What the person next to you wants |

- Dennett, *The Intentional Stance* (1987): work out the beliefs and desires it ought to have given its situation -> predict it acts to get what it wants in light of what it believes
- Works on people, dogs, chess programs, thermostats (badly). A tool, not proof of a real inner mind
- Pick whichever stance predicts best. Thermostat: design stance already suffices; intentional stance earns its keep when the system is too complex to predict otherwise

## Intentionality
- **Intentionality** = aboutness: a mental state points at something (belief that it will rain -> umbrella)
- Watch out: not "being able to intend". Intending is one state beside believing, fearing, wanting, doubting. An intentional system has states *about* things

## Theory of Mind (ToM)
- Reasoning about others' beliefs, wants, intentions. Classic test **Sally-Anne**: Sally puts ball in box and leaves, Anne moves it to basket; answering "the box" = understanding Sally's **false belief**
- Studied by Uta Frith, Alison Gopnik, Rebecca Saxe: development, why harder for some autistic people, link to moral judgement
- 2023 study: 11 language models on ToM tasks (sarcasm-like non-literal language, nested beliefs "A thinks B believes C wants..."), freshly rewritten items against memorisation, compared with children aged 7-10
    - Only large instruction-tuned models did well; plain pretrained mostly failed
    - GPT-4 beat the children on most items
    - Open questions ("Why will she look there?") harder than yes/no
- Does GPT-4 *have* ToM? Maybe instruction tuning rewards cooperative communication that tracks the other person (what ToM is for); or it matches patterns of human reasoning without the inner thing
- Watch out: passing a test shows behaviour, not understanding; text may resemble training data and models fail on small rewordings
- Links to earlier classes:
    - Descartes: own mind is the only one inspectable from inside
    - Noë: consciousness like a dance between brain, body, world
    - Brooks: no neutral spot to check whether others experience the world as you do; worse with a very different sensory world
- Takeaway: mind is something we experience and use to predict, with no clear edge; whether an AI "has" it depends partly on its behaviour in context, partly on us

## Creativity (Boden)
- Creative = ideas or artefacts that are **new, surprising, valuable**
    - New: *psychologically* (to the person, child inventing the wheel) vs *historically* (to everyone)
    - Surprising: unlikely new example in a familiar style, or looked impossible
    - Valuable: by whose standard?

| Type | What happens | Example |
|---|---|---|
| Combinational | Unfamiliar mix of familiar ideas | Poem comparing a tax form to a tide |
| Exploratory | Explore an existing "style space" | New piece in a known painter's manner |
| Transformational | Change the rules of the space | Painter abandons realism |

- Computers do the first two readily; the hard part is **recognising** which candidates are good. Generate is cheap, evaluate is the bottleneck
- Model writing a song "in the style of the Beatles" = exploratory
- Watch out: "produced something new" does not settle "creative"; also valuable, by whom, could the system tell
- **Torrance-style tests**: fluency (how many ideas), flexibility (how many categories), elaboration (detail), originality (rarity). Measure output, so a model can score well; says more about the test than the model

## Where chatbots fit
1. **Pretraining**: hide random tokens in huge text, learn to predict them
2. **Tuning**: human-written examples + human rankings of answers (reward model + reinforcement learning)
- "Magic": easier learning from few examples, unplanned abilities (zero-shot, in-context learning)
- "Trick" (limits): data dated, generic, biased, ungrounded; tuned to be *plausible and pleasing* -> **hallucination**; assumes user knows what to ask and means well (hence jailbreaks)
- Gary Marcus: persistent trouble with counting, arithmetic, world knowledge, reasoning about thoughts. Yet they write code, fix mistakes when told, pass many exams
- Multimodal: text, images, audio, video; from separate diffusion models toward unified token-based models

## Practice
??? question "Distinguish the physical, design and intentional stance, and say when the intentional one is worth using."
    ??? success "Answer"
        Physical: predict from physics (dropped balls). Design: predict from purpose (an alarm rings at 7). Intentional: treat the thing as a rational agent with beliefs and desires and predict it acts to get what it wants given what it believes. Use whichever predicts best; the intentional stance pays off when the system is too complex for the others (people, chess programs). It does not prove a real mind (Dennett).

??? question "Using Boden's three types, explain why generating creative candidates is easy for AI but judging them is not."
    ??? success "Answer"
        Combinational and exploratory creativity (mixing familiar ideas, exploring a style space) are produced readily by computers, and transformational candidates can be generated too. The bottleneck is recognising which are valuable, since "valuable" depends on whose standard. Generate is cheap, evaluate is hard. Output-based tests (Torrance: fluency, flexibility, elaboration, originality) can be scored well by a model, which says more about the test.
