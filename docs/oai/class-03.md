# Class 3: Minds that evolve, act and reach into the world

## What intelligence is for
- Sea squirt larva swims to find a rock, attaches, digests most of its own brain -> nerve tissue is expensive; brains exist to **steer a body through the world**
- **Homunculus problem**: explaining mind by a little observer in the head explains nothing (who is in that head?). No magic entity at any level
- **Evolution**: variation + selection pressure + inheritance (giraffe neck)
    - Each extra bit of nerve tissue must pay for itself
    - **Bottom-up**, complexity at higher levels nobody planned (**emergence**); not top-down design
    - Primates: pressures from tricky foraging and busy social life

## Where is the mind?
- Noë, *Out of Our Heads*: against "brain produces mind like liver produces bile". Consciousness is something we **do**, like dancing (a dance is in the interaction, not in one dancer); like a dollar's value, found in a whole system, not the paper
- Brain-in-skull view ~ brain-in-a-vat: body becomes the vat -> swaps one mystery for another
- Neuroscience alone too optimistic; many disciplines needed ("environmentally plugged-in brain")

| | Supernatural | Natural |
|---|---|---|
| **Dualism** (mind and body different stuff) | Descartes, religious views | "Natural dualism" (brain-only view still leaving a mystery) |
| **Materialism** (all physical) | | Brain-centred neuroscience; 4E: physical system bigger than the brain |

## 4E cognition
- Carney (2020): cognition is not only in the head; it is embodied, embedded, enacted or extended through structures outside the skull
- Standard view contrasted: brain stores internal **representations**, manipulates them like symbols. 4E: the loop runs through body and world
- Shared core: mind = **dynamic self-regulating system of brain, body and world**; the four overlap, definitions vary

| E | Meaning | Calculator/budget example |
|---|---|---|
| **Embedded** | Thinking leans on the environment | Calculator makes sums easy |
| **Extended** | Tool is *part* of the cognitive system | Calculator is part of my mind |
| **Enactive** | Acting brings forth a meaningful world | Budgeting shows things as affordable or not |
| **Embodied** | Body shape shapes thinking | Ten fingers -> decimal arithmetic |

- Arithmetic on paper: embedded (paper supports from outside) or extended (paper is a working part); depends on counting tools as mind

## Rorty (1979), *Philosophy and the Mirror of Nature*
- Brain is not a mirror of reality. Brain is for steering a body to survive -> evolved step by step under ecological and social pressure -> no reason to mirror nature accurately
- Result: no privileged mirror-perfect knowledge (no God's eye view), only **models emerging from interaction and communication**

## Brooks (1991), *Intelligence without Representation* (written 1987)
- Target: early AI like Shakey (world-model, reasoning over symbols); and AI split into subproblems (vision, language, knowledge representation) hoping they snap together, though pieces and interfaces are unknown
- Proposal:
    - **Build incrementally**, bottom-up, decentralised
    - **Complete creatures** at each step in the real world with real sensing and acting; less lets us fool ourselves
    - **Decompose by activity, not function**: many parallel behaviours (avoid obstacles, wander, head for goal) wired sensing -> acting, competing and layering; not perception -> planning -> action modules
- Thesis: "better to use the world as its own model"; **representation is the wrong unit of abstraction** for the bulk of an intelligent system (it mainly gave modules and papers a tidy interface)
- Timeline argument: evolution spent most time on simple reactive life, little on reasoning and language -> base layer is the hard part
- **Merkwelt**: the world as a given creature perceives it; a robot's differs from ours
- **Graceful degradation**: parallel behaviours in alien situations fade gradually, not collapse
- Test in the real messy world, not a simplified one
- Watch out: "without representation" is not "without inner states". Target = top-down human-designed symbolic world models; representations found bottom-up are allowed
- Scaling: behaviour-based robotics had real successes; Brooks later allowed more memory and learning, beyond purely reflexive agents
- Lesson: AI should not rely on humans to supply all representations (changing or partly known environments, e.g. Perseverance rover); it must develop and repair its own, rules found bottom-up
- Example: fixed-map vacuum with per-room plan vs bump-turn-wander layered vacuum -> second is Brooks' creature

## Specialised vs general
- **Specialised**: chess programs. **General purpose**: many tasks but human specifies setup. **General**: flexibly handles novel problems
- Open: does general intelligence exist as one thing, who has it, do benchmarks measure it; fuels the singularity debate (2023 "pause giant AI experiments" letter). Primary source: [Vinge's essay](https://edoras.sdsu.edu/~vinge/misc/singularity.html)

## Practice
??? question "Explain why 'intelligence = a small inner observer' is a bad explanation of mind."
    ??? success "Answer"
        It is the homunculus problem: the inner observer would itself need intelligence to explain, so the explanation regresses forever. Evolution offers a bottom-up alternative: small costly steps under selection, with higher-level complexity emerging unplanned.

??? question "Compare Brooks' approach with early symbolic AI, and say what 'the world as its own model' means."
    ??? success "Answer"
        Early systems (Shakey) reasoned over a human-designed symbolic world model, with AI split into modules (perception, planning, action). Brooks builds complete creatures incrementally, decomposed by activity: parallel layered behaviours wired from sensing to acting, tested in the real world. "World as its own model": the creature consults the world directly instead of a stored representation. Representation is the wrong unit of abstraction, though bottom-up discovered representations are allowed.
