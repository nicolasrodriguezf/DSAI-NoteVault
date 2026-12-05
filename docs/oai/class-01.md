# Class 1: Can machines think? Turing test and Chinese Room

## Seeing minds everywhere
- Heider and Simmel (1944): people tell stories (bully, scared circle) about moving shapes -> mind-reading habit fires on almost anything
- Kismet (1990s expressive robot head), Senster (early 1970s sound-following sculpture) work by triggering it
- **Intentional stance** (Dennett, 1987): treat the thing as a rational agent -> work out the beliefs and desires it *ought* to have -> predict it acts to get what it wants given what it believes
  - Works on chess programs, people, thermostats (badly)
  - A prediction strategy, not proof of a real mind. Gap: "can be described as thinking" vs "thinks"
- **Algorithmic imaginary**: folk picture of what algorithms are and do; shapes trust and fear of AI

## Old roots
| Who | Claim |
|---|---|
| Hobbes (1655) | Reasoning = adding and subtracting = computation |
| La Mettrie (1748), *L'Homme machine* | Humans are machines too, very elaborate |
| Ada Lovelace (1815-1852) | Machine can manipulate symbols, not just numbers; but only does what we order |
| McCulloch and Pitts (1943) | Neuron modelled as a simple logical unit (origin of connectionism) |
| Turing (1950) | Build a "child" machine and educate it (= machine learning) |
| Dartmouth workshop (1956) | Gave the field its name. Bet: every feature of intelligence can be described precisely enough to simulate. Topics: language, neural nets, self-improvement, abstraction, randomness, creativity |

| Family | Idea | Example |
|---|---|---|
| **Symbolic AI** | Rules and logic over explicit symbols | Expert systems, logic reasoners |
| **Connectionist AI** | Learning in networks of simple units | Neural nets, deep learning |

## Turing Test
- Turing 1950, *Computing Machinery and Intelligence*: skip "what is thinking?" (too slippery), play a game
- Interrogator chats by text with two hidden parties (human, machine), must say which is which. Text-only on purpose: no face, voice, appearance prejudice
- **Operational** definition: intelligence = what shows in behaviour. Opposite: **attributional** (look at what happens inside, like a depth psychologist vs a behaviourist)
- Dennett, "Can Machines Think?" (1985): a computer that regularly fools a discerning judge is intelligent "beyond any reasonable doubt"
  - Reason: **quick-probe assumption** -> nothing can pass such a test without endless other intelligent abilities (jokes, poems, grief, chess, what to do with a brick)
  - **Restricted** test (one topic, 5 minutes) can be gamed -> **Potemkin villages** (impressive front, nothing behind). Only the **unrestricted** test earns confidence
- Watch out: the test measures behaviour. Passing shows it *acts* human, not whether it *is*, *models* or *imitates* a mind

## Vocabulary
| Pair | Meaning |
|---|---|
| **Weak AI** | Correct simulation is a useful *model* of a mind |
| **Strong AI** | Correct simulation *is* a mind |
| **Narrow AI** | Good at one task (chess, translation) |
| **General AI** | Flexible across tasks like a person |
| Symbolic / connectionist | Rules and logic vs learning networks |

- Spectrums, not boxes
- Russell and Norvig grid: thinking or acting x like a human or rationally. Turing test = "acting humanly"
- Dijkstra: whether a computer can think is no more interesting than whether a submarine can swim (just a word choice). Searle disagrees: the word matters

## Searle's Chinese Room (1980)
- Person with no Chinese in a room, English rule-book: "this squiggle in -> that squiggle out". Outsiders think they talk to a fluent speaker -> passes the Turing test for Chinese, understands nothing
- A computer is in the same position: **syntax** (rules over symbols) without **semantics** (meaning)
- Argument:
    1. Programs are formal: pure symbol manipulation, doable in any medium
    2. Minds have meanings (thoughts are *about* things)
    3. Syntax alone is not enough for semantics
    4. So running a program is neither enough for nor the same as having a mind -> strong AI is false
- Positive claim: brains **cause** minds through their biology; a simulation is not the real thing (simulated digestion digests nothing, simulated fire burns nothing)
- Watch out: he does NOT say machines can never think (humans are biological machines) nor that only biology can. He says implementing a program is not what makes something think; an artificial thinker would need the brain's causal powers
- Watch out: not about speed or stupidity; grant perfect behaviour and he still denies understanding

## Dennett strikes back
- Chinese Room = **intuition pump** (story that pumps an intuition, proves nothing); a faulty one
  - Room far too simple: a real unrestricted-test-passing program would be astronomically complex; picturing a small book makes "no understanding" feel obvious
  - If it passes every behavioural test of understanding, denying understanding needs a reason beyond gut feeling
  - Wrong level: the person is like the CPU; intelligence is in the *program*

| Reply | Gist | Searle's comeback |
|---|---|---|
| Systems | Whole room understands, not you | Memorise the rule-book: you are the system, still no understanding |
| Brain simulator | Simulate a Chinese speaker's neurons | Still simulation, not duplication |
| Connectionist | Neural nets differ | Parallel vs serial irrelevant ("Chinese gym"); serial machine computes the same |
| Robot | Connect inputs/outputs to the world | Further question; sensors do not settle it |

## Practice
??? question "Explain why Searle thinks passing the Turing test is not enough."
    ??? success "Answer"
        Passing shows only correct input-output behaviour. In the Chinese Room a person following a rule-book passes for Chinese yet understands nothing. Programs are syntax (formal symbol manipulation), minds need semantics, and syntax alone does not give semantics. So running the right program neither suffices for nor equals a mind; strong AI is false.

??? question "Why does the Chinese Room worry apply to a program but, for Searle, not to a brain? What must be named for the contrast to work?"
    ??? success "Answer"
        Searle says brains have causal powers that produce understanding, while a program is formal symbol manipulation (syntax only). A simulated storm wets nothing, so a simulated mind need not understand. Weak point: 'biological' or 'causal powers' must name a concrete property, otherwise it is a promise, not an explanation. Dennett adds that wholes can have properties parts lack.
