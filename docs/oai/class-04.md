# Class 4: AI ethics

## Where ethics sits
- Six areas of philosophy: logic, metaphysics, epistemology, aesthetics, ethics, political philosophy. Ethics: what should we do, who is responsible when a machine does it
- No single correct ethics: Western, Islamic, Indian, Chinese traditions, Ubuntu all give serious answers. Whose values end up inside a system is itself an ethical question

## Long term vs short term
- **Amara's law** (Roy Amara): we overestimate a technology's effect short run, underestimate long run
- Fear of machines is old: Capek's *R.U.R.* (1920, origin of "robot"), Lang's *Metropolis* (1927), *The Matrix* (1999)
- **Intelligence explosion**: I. J. Good (1965): "ultraintelligent machine" designs better machines -> human intelligence left behind -> first one is "the last invention", *if* docile enough to control
- **Singularity**: Vinge (1993) popularised: point after which the future is hard to predict (class 6); his claim: if the Singularity can happen, it will
- Twist on Amara: hysteria about the distant future can make us ignore problems today

### Value alignment
- Making an AI pursue what we really want. Bostrom: assumes we can *specify* goals and constraints, and people are bad at it
- King Midas (everything turns to gold, cannot eat); **paperclip** maximiser with no other limits
- Watch out: alignment is not obedience. Literal compliance can wreck what you cared about; the gap between said and meant is the problem
- Example: "reduce ER waiting" -> AI discharges patients early = misspecified objective (Midas problem)

## Principles
- Kranzberg: technology is "neither good nor bad; nor is it neutral" (effects depend on user and context)
- Labels: responsible AI, trustworthy AI, AI safety, fairness, accountability
- EU High-Level Expert Group on AI (2019): seven requirements

| Requirement | Plain words |
|---|---|
| Human agency and oversight | People stay in charge |
| Technical robustness and safety | Reliable, also under attack |
| Privacy and data governance | Data handled with care |
| Transparency | Know what it is and why it decided |
| Diversity, non-discrimination, fairness | No unfair treatment of groups |
| Societal and environmental well-being | Think beyond the single user |
| Accountability | Someone answers for the outcome |

## Bias
- Obermeyer et al., *Science* 2019: widely used algorithm predicted who needs extra care by predicting future **health costs**. Equally ill Black patients had historically had less spent on them -> rated lower risk
    - Accurate reflection of an unfair reality -> accurate and unjust at once
    - Never used race as input: bias entered through the **target** (cost as stand-in for need)
    - Reframing the target (predict illness, not cost) cut bias a lot
- Humans carry bias too (the "surgeon" riddle) and must unlearn it via education and checks; fairer is possible, needs patience and will
- Watch out: "bias is a bug engineers will fix" is too optimistic: it comes from data, labels, goals reflecting an unequal world; reducing it needs choices on what to measure, audits, and paying the cost

## Transparency
- For different audiences: engineers debugging, doctors/agents reading a result, users who deserve to know if they talk to a human or machine
- **White box** (small decision tree) vs **black box** (huge neural net, explained afterwards, e.g. LIME)
- MYCIN (1970s, bacterial infections) could show its reasoning chain; search+LLM tools try to cite sources

## EU AI Act
- Regulates **uses**, by risk of harm, not technology in general. In force 1 Aug 2024, obligations phase in. Fines up to 35 million euro or 7% of global turnover
- Applies to anyone serving people in the EU -> "Brussels effect"

| Risk level | Examples |
|---|---|
| Prohibited | social scoring, manipulative/exploitative systems, untargeted face scraping, emotion recognition at work or school |
| High risk | hiring, education, credit, insurance, law enforcement, migration, justice, critical infrastructure |
| General-purpose models | LLMs; duties mostly on providers |
| Limited and minimal | transparency duties, voluntary codes |

## Everyday harms
| Harm | Content |
|---|---|
| Disinformation, hallucination | LLMs continue patterns, do not check facts. Bender et al. (2021): "stochastic parrots" (surface form, no grounding). Cheap fake text/images/video = "trolling on steroids"; defence is literacy |
| Power concentration | Few firms afford biggest models; often not open about data/training. Who guards the guards? |
| Hidden labour | RLHF; 2023 reports of workers in Kenya under 2 dollars/hour labelling toxic content; users also train models a little |
| Energy and water | Generative models use far more energy than a search; data centres need cooling water |
| Skills | Outsourcing writing and critical reading erodes the skill |

## Practice
??? question "The healthcare algorithm never used race as an input. Explain how it was still biased."
    ??? success "Answer"
        It predicted future health cost as a stand-in for need. Historically less was spent on equally ill Black patients, so cost data carried unequal treatment and the model rated them lower risk. The bias entered through the target. Reframing the target (predict illness) reduced it.

??? question "Name two ways bias can enter a generative AI system and say what can be done about each."
    ??? success "Answer"
        Training data is human-made and inherits stereotypes; the target to predict can also encode unequal treatment (healthcare cost case). Bias can be measured, audited and reduced, for example by reframing the target. 'Fair' is contested, so fixes involve value choices; define bias (statistical skew vs unfair outcome) and aim for less and more accountable bias.
