# Class 6: State of the art and the singularity

## Moving target
- Gibson: "The future is already here, it is just not very evenly distributed"
- Below = late-2024 snapshot; product names are examples of trends, they age in weeks. Check the date on any "latest AI" claim
- AI is already science: 2024 Nobel Physics to Hopfield and Hinton (neural network foundations); half of Chemistry to Hassabis and Jumper (AlphaFold, protein structure) with Baker (protein design)

## Bitter lesson (Sutton, 2019)
- Biggest lesson of ~70 years of AI: general methods that exploit computation win by a large margin, since computation keeps getting cheaper
- "Bitter": researchers build in knowledge (chess, language, vision), it helps for a while, then a simpler method with more compute overtakes it; human insight was not what mattered
- Example: hand-written grammar rules vs a network fed far more text and compute -> second wins long run (hand-built knowledge plateaus, costly to maintain)

## Scaling
- **Scaling laws**: bigger model + more data + more compute = better. Late 2024: flattening?
    - Running out of good internet text?
    - Scaling the right thing? Remark by an OpenAI co-founder: 2010s = age of scaling, now an age of discovery again
    - **Train-time vs test-time scaling**: let the model "think longer" at answer time
- **Reasoning models**: long chain of intermediate steps before answering (OpenAI o1; DeepSeek, Alibaba QwQ). Better at maths and code, slower and pricier
- Watch out: "reasoning model" describes training and use (extra step-by-step compute), not that it reasons like a person. Higher maths score shows performance, not understanding (class 1 question)

| Direction | Idea | Late-2024 examples |
|---|---|---|
| Video generation | Text to short clips | Sora, Veo, open-source Tencent model |
| World models | Interactive 3D environments from an image | World Labs, Genie 2 |
| Science | AI beats classical simulation | GenCast weather forecasting |
| Open models | Inspectable weights and data | OLMo 2 |
| Agents | Model operates a computer: click, type, browse | Claude computer access, other agents |
| Cloud entrants | More firms ship own foundation models | Amazon Nova |

- Common thread: from text to everything, from answering to acting; each step raises class 4 questions (who controls, who is misled, who pays)

## Link to class 1
- Searle: **weak AI** (computer as tool for studying minds) vs **strong AI** (right program *is* a mind). Turing test asks about behaviour
- A passing model: behaves like, simulates, or is a mind? Capability progress sharpens the question, does not answer it

## Singularity
| Who | Claim |
|---|---|
| I. J. Good (1965) | Ultraintelligent machine surpasses all intellectual activity; designing machines is one -> designs better ones -> intelligence explosion |
| Vinge (1993) | Superhuman intelligence, probably within decades, ends the human era as we know it; cannot predict afterwards. If the Singularity can happen, it will. Essay: [The Coming Technological Singularity](https://edoras.sdsu.edu/~vinge/misc/singularity.html) |
| Sandberg and Bostrom (2011 survey) | Year of 50% chance of human-level machines: answers spread over decades -> little knowledge |

- Word "singularity": point where usual rules break down (black-hole centre); here, where models of the future stop working
- Best argument for: each tool generation helps build the next, compute gets cheaper, no obvious law caps intelligence at human level
- Best objection: intelligence is not one dial; bottlenecks (data, energy, hardware, physical world); improvements often slow; "better at tests" is not "better at everything". Amara's law: long run may surprise, not on hype's timetable
- Watch out: one strong result (chatbot beats doctors on an exam) = capability, not a self-accelerating loop of machines improving machines

## Practice
??? question "State Sutton's bitter lesson and explain why it is 'bitter'."
    ??? success "Answer"
        Over about 70 years, general methods that exploit computation beat approaches built on human knowledge by a large margin, because compute keeps getting cheaper. Bitter because researchers' hand-built insight (about chess, language, vision) helps for a while and is then overtaken by a simpler method with more compute.

??? question "Why is one impressive AI result not yet a singularity? Say what extra ingredient is needed."
    ??? success "Answer"
        Singularity means models of the future stop working, via a self-accelerating loop (Good: machines design better machines). A strong result, such as a chatbot beating doctors on an exam, is capability only. Humans still design, train, fund and deploy the systems, and bottlenecks (data, energy, hardware) remain. Define the term first: fast progress is not runaway self-improvement.
