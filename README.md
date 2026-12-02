# What Does *Wudsy* Mean?

A browser game that lets you take the concept-learning experiment from **Piantadosi, Tenenbaum & Goodman (2016)**, then compares your results with those of humans and LLMs reported in **Loo, Pavlick & Feiman (2025)**, *LLMs model how humans induce logically structured rules*.

## How to play

*Wudsy* is a word in an alien language. It applies to some objects in a set, and whether an object is wudsy can depend on the other objects in that set.

1. You see **25 sets** of 1–5 objects. Each object has one of 3 shapes, 3 colours and 3 sizes.
2. Mark the objects you think are wudsy, then check your answers.
3. The correct answers are shown and stay on screen. Every mistake costs a **5-second wait**.
4. After sets 5, 10 and 25, write down what you think wudsy means.
5. At the end, the hidden rule is revealed.

## Features

- **112 rules** from Loo et al. (34 propositional, 78 first-order logic), with colours and shapes scrambled in every game, as in the original study.
- Choose any rule: only propositional rules, only FOL rules, rules where humans beat most LLMs, or rules that have Experiment 2 data.
- **Results:** overall, first-quarter and last-quarter accuracy, chance level, and accuracy for each set.
- **Humans vs LLMs:** for the rule you played, the median human last-quarter accuracy is compared with 12 LLMs (GPT-4, GPT-3.5, Llama2, Mixtral, Gemma, GPT2) and with your own score.
- **Experiment 2 result:** GPT-4's stated rule at the final set and the Bayesian pLoT model's most likely rule, shown next to your own guess.
- A single self-contained `index.html` file, with no build step or dependencies.

## Run

Open `index.html` in any modern browser.

You can try web version: [link](https://claude.ai/artifact/VnoVw6pkZeQYfjXKzsBMgp)

## Differences from the original experiment

- **Random sets:** each game draws new random sets, while PTG16 used two fixed lists per rule. Comparisons with the paper's results are therefore approximate.
- **Rule definitions:** rules are implemented from their English wording, and a few ambiguous ones (e.g. hg58, hg75, hg100) use a best-guess interpretation.
- **Answer format:** objects default to "not wudsy" and you click to toggle them. PTG16 required an explicit Yes or No for every object.
- **Experiment 2 coverage:** GPT-4's final rule is available for 75 of the 78 FOL rules and for the 13 propositional examples in Table 2 of Loo et al.

## References

- Piantadosi, S. T., Tenenbaum, J. B., & Goodman, N. D. (2016). The logical primitives of thought: Empirical foundations for compositional cognitive models. *Psychological Review*, 123(4), 392–424.
- Loo, A., Pavlick, E., & Feiman, R. (2025). LLMs model how humans induce logically structured rules. arXiv:2507.03876.

All human and model results come from the two papers above. This project only reproduces the task interactively, for demonstration purposes.

## Data

Human and LLM results and GPT-4's elicited rules come from the authors' public repository:
[[LINK TO THEIR GITHUB REPO]](https://github.com/mariebiscuit/calibration-rule-learning). All credit for the data goes to the original authors. This project only reproduces the task interactively, for teaching purposes.

## AI disclaimer
The game was vibecoded using [CLAUDE](https://claude.ai/).
