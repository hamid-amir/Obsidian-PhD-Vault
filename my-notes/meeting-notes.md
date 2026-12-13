
Nov 18, 2026


- ~~agentic setups collousin between agents (cowork with other agents without human notice, hidden communication, helps them achive their goal. communications can happen using images, texts, (signals, watermark)~~
- ~~matryoshka representation: reduce dimension.~~
- ~~multi agent communicatio chaneel is covert. if access to shared embedding access and human can see, show same retrieval accuracy~~
- ~~general rag, agents can communicate throgh embedding dimensions~~
- ~~its an attack idea because of agents can use matrysjka  embedding dims to communicate~~


- ~~defense idea: John morris papers~~
- ~~in a matry setup,~~ 
----

Nov 27, 2026

- [google doc]([google doc](https://docs.google.com/document/d/1ETdji8HxIWtyHUpsEQ3g15Qb2uW-rsEzGT8c4kCXnUk)) for sharing and discussing ideas

- **Chain of thought monitorability:** train smaller models/agents that look into the reasoning traces of frontier models to detect intention for misbehave.
	- frontier models don't expose weights/logits, so classic interp doesn't apply; small model acts as a "mirror" on the CoT.

- **Human-agents collaboration:** develop methods/benchmarks/measures for the people's offloading their thinking to the agents in long-horizon tasks.
	- offloading paper: measure how much of the cognitive thinking, a human has given to the agent.
	- use interpretability methods to investigate signals in the model that incentivize the offloading, or how to disincentivize it
	- for example design a RL pipeline or sft training method that decrease this offloading score of the model (increases human agency)
	- offloading paper = [Offloading Score: Measuring AI Reliance Through Counterfactual Workflows](https://arxiv.org/abs/2605.29392) (Diyi Yang's lab, Stanford; NeurIPS 2026 oral; [project page](https://vishakhpk.github.io/measuring-reliance/)). estimates a counterfactual human-only workflow, offloading = fraction of steps saved by the tool. execution most offloaded, but feedback is too.
	- [SWE-Together: Evaluating Coding Agents in Interactive User Sessions](https://arxiv.org/abs/2606.29957) (Meta; [togetherbench.com](https://togetherbench.com), [code](https://github.com/Togetherbench/SWE-Together)): real human–coding-agent sessions turned into Docker tasks. Anmol's master student uses it to find the "pivotal action" (intervene on each step, roll out counterfactual, measure test/task reward).
	- agent memory / compaction as a causal variable of offloading → e.g. RL agents to save memory so the human isn't cut out.
	- multi-agent version: how does human agency change when working with a swarm of agents (losing track of subagents)?
	- general-purpose methods + benchmarks first, domain-specific later. Irina is interested in this.


---

Dec 2, 2026

- Multimodal agents memory

----

Dec 9, 2026

Pre meeting notes:
- I'm a little skeptical about the Multimodal agents memory direction.
- It is a very crowded area. We need a specific angle.
	- Implicit invalidation is not being captured by the existing benchmarks. i.e when and image quietly invalidate a previous stored memory. However, I don't think its a very practical and abundant issue (?)
- No taste of multi agents. Most works are focused on a single model/agent.
- At some point it needs vision background. Also not very theory supported field. Mostly empirical methods.

- What about each one of us go and examine a separate direction to some good extend and come up with a short (the problem, what's done, what we can done). The idea is to diversify our possible direction as much as possible, and also narrow down them further.


Post meeting notes:

- clearing the Motivation

---

Dec 14, 2026

- How does SIGs work? Can we join any of them and discuss about the related topics?
- ~~Feel separated, want to know more about UKP staff. Possible to have a short visit to Darmsdat early next year?~~
- I'm concerned about my unofficial and weak ties with TUDa. When should we do the registering in TUDa?

- spent more time on the directions rather than finding the exact gap and approach
- two parallel projects instead of one. each leading by me or sina, supervised by anmol -> increase our chance, explore more,