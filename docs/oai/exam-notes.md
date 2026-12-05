# Orientation AI: exam notes

## Thinkers and claims
| Thinker | Claim |
|---|---|
| Heider and Simmel (1944) | People read intentions into moving shapes |
| Hobbes (1655) | Reasoning = computation |
| La Mettrie (1748) | Humans are machines |
| Lovelace | Machines handle symbols, but only do what we order |
| McCulloch and Pitts (1943) | Neuron = simple logical unit |
| Turing (1950) | Replace "can machines think?" with imitation game; educate a "child" machine |
| Dartmouth (1956) | Intelligence describable precisely enough to simulate |
| Dennett | Intentional stance (1987); Turing test good if unrestricted (1985); Chinese Room = faulty intuition pump |
| Dijkstra | Machines thinking is as uninteresting as submarines swimming |
| Searle (1980) | Chinese Room: syntax is not semantics -> programs alone do not make minds; brains cause minds |
| Descartes (1637, 1641) | Doubt senses, dreams, demon; only "I think, I am" survives; rationalist |
| Putnam (1981) | Argument that we can rule out being a brain in a vat |
| Bostrom (2003) | Simulation trilemma; also value alignment is hard (Midas, paperclips) |
| Plato | Cave: everyday picture may be shadows |
| Noë | Consciousness is something we do (brain, body, world), not produced by brain |
| Carney (2020) | 4E cognition: embodied, embedded, enactive, extended |
| Rorty (1979) | Brain is not a mirror of nature; models from interaction |
| Brooks (1991) | Intelligence without representation; world as its own model; layered creatures |
| Boden | Creativity = new, surprising, valuable; three types |
| Frith, Gopnik, Saxe | Study development of Theory of Mind |
| Amara | Overestimate tech short run, underestimate long run |
| I. J. Good (1965) | Ultraintelligent machine -> intelligence explosion, "last invention" |
| Vinge (1993) | Singularity: afterwards unpredictable; if it can happen, it will |
| Kranzberg | Technology neither good, bad, nor neutral |
| Obermeyer et al. (2019) | Cost-based health algorithm under-served Black patients |
| Bender et al. (2021) | "Stochastic parrots" |
| Marcus | LLMs still fail at counting, arithmetic, reasoning about thoughts |
| Sutton (2019) | Bitter lesson: general methods + compute beat hand-built knowledge |
| Sandberg and Bostrom (2011) | Survey: human-level AI dates spread over decades |

## Key concepts
### Mind and AI types
- **Intentional stance**: predict by treating thing as rational agent with beliefs and desires; a tool, not proof of a mind. Stances: physical, design, intentional
- **Intentionality** = aboutness (not "intending")
- **Operational** (behaviour) vs **attributional** (inside) definition of intelligence
- **Quick-probe assumption**: passing a tough open test needs wide real ability. Restricted test -> **Potemkin village**
- **Weak AI** (simulation = model) vs **strong AI** (simulation = mind); narrow vs general; symbolic vs connectionist
- **Syntax vs semantics**; **intuition pump**; Chinese Room replies: systems, brain simulator, connectionist, robot
- Chinese Room argument: programs are formal; minds have meaning; syntax alone is not enough for semantics -> a program is neither enough for nor the same as a mind. Dennett: room pictured far too simple, and the person is like the CPU (intelligence is in the program)
- Russell and Norvig: thinking/acting x human/rational; Turing test = acting humanly

### Knowledge and world
- **Epistemology**; rationalism vs empiricism; scepticism vs idealism
- **Evil demon**, **cogito**, brain in a vat, Matrix, simulation argument
- **Archimedean point** = **God's eye view**; works in closed worlds, fails in open ones
- **Grounding problem**: how symbols connect to what they are about

### Evolved and embodied mind
- Brains exist to steer a body (sea squirt digests its brain once settled)
- **Homunculus problem**; evolution = bottom-up, costly, **emergence**
- Dualism vs materialism
- 4E: embedded (leans on environment), extended (tool is part of mind), enactive (acting brings forth a world), embodied (body shapes thinking); calculator example
- **Merkwelt**, **graceful degradation**, decomposition by activity not function
- Specialised vs general-purpose vs general

### Ethics
- **Value alignment** != obedience; misspecified objectives
- EU expert group (2019) seven requirements: human agency and oversight; robustness and safety; privacy and data governance; transparency; diversity and fairness; societal and environmental well-being; accountability
- Bias enters via data, labels and **target**, not only inputs
- White box vs black box (LIME); MYCIN showed reasoning chain
- AI Act risk levels: prohibited (social scoring, manipulative systems, untargeted face scraping, emotion recognition at work/school); high risk (hiring, education, credit, insurance, law enforcement, migration, justice, critical infrastructure); general-purpose models (duties on providers); limited/minimal (transparency, voluntary codes)
- **EU AI Act** (in force 1 Aug 2024): regulates uses by risk; fines up to 35 million euro or 7% turnover; "Brussels effect"
- Harms: disinformation/hallucination, power concentration, hidden labour (RLHF), energy and water, skills erosion

### Creativity, ToM, LLMs
- **Theory of Mind**; Sally-Anne tests false belief; 2023 study: only large instruction-tuned models did well, GPT-4 beat children aged 7-10
- Boden: new (psychologically vs historically), surprising, valuable; combinational / exploratory / transformational; generate easy, evaluate hard
- Torrance: fluency, flexibility, elaboration, originality
- LLM recipe: pretraining (predict hidden tokens) + tuning (human examples, rankings, reward model + RL). Limits: dated, biased, ungrounded; **hallucination**; jailbreaks
- Scaling laws, train-time vs test-time scaling, **reasoning models**, world models, agents
- **Singularity**: point where models of the future stop working

## Positions compared
| Question | Position A | Position B |
|---|---|---|
| Is behaviour enough for thinking? | Dennett: passes unrestricted test -> intelligent | Searle: syntax gives no semantics, no understanding |
| Whole vs part (Chinese Room) | Systems reply: the room understands | Searle: memorise the book, still no understanding |
| Where is the mind? | Brain produces it (brain-centred, ~ vat) | Noë / 4E: brain + body + world |
| Does the brain mirror reality? | Representational view | Rorty: models from interaction, no mirror |
| How to build AI? | Symbolic world models (Shakey) | Brooks: layered creatures, world as own model |
| Singularity | Good, Vinge: self-improvement explosion | Bottlenecks; intelligence not one dial; Amara |
| What wins in AI? | Hand-built knowledge | Sutton: general methods + compute |

## Classic mistakes
- Turing test measures behaviour, not thought; restricted test is gameable
- Searle does not say machines can never think; he says a program alone is not enough. Parallel/serial irrelevant
- Descartes does not deny the outside world; he says the senses cannot prove it
- Intentionality is not intending
- "Without representation" is not "without inner states"; target = top-down human-designed models
- Alignment != obedience; bias is not only from explicit race input
- Something new is not automatically creative (value, by whom)
- Passing ToM tests or maths tests = behaviour/performance, not proof of understanding or human-like reasoning
- One strong result is not the singularity (needs self-accelerating loop)
- Plausible is not correct; check the source (study with AI: overview -> real source -> differences -> self-test)
