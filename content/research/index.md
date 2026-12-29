---
title: Research
date: 2024-01-01
type: landing

sections:
  - block: markdown
    content:
      title: ''
      subtitle: ''
      text: |
        Suppose a developer says that a model is safe to deploy. Who can check that claim, and what would they need to know? Answering this takes more than one kind of research. We need to understand how a system works, know when and why it fails, find ways for people outside its developer to verify what they are told, and ask what happens to society as we rely on it.

        Our work follows these four questions, from fundamental research on neural networks through to governance. Each depends on the others: if we cannot understand or reliably test a system, it is much harder to assess claims about its safety or to govern it meaningfully. Members of the Lab publish at NeurIPS, ICML, ICLR, ACL, EMNLP, FAccT and other peer-reviewed venues.

        ## Mechanistic Interpretability

        **How do AI systems work?**

        We want to know how a neural network produces a particular behaviour. Which features and circuits are responsible for it? If we change one of them, do other behaviours also change? Query Circuits ([Wu and Barez, ICML 2026](https://arxiv.org/abs/2509.24808)) takes up this question for individual user questions.

        Finding a circuit is only part of the problem. We also have to decide what counts as a useful explanation. Too much detail tells us very little; too little can give us a neat story that the evidence does not support. We think explanations should also be judged by whether they help someone make better decisions more quickly, or intervene in a model's behaviour ([Orgad, Barez et al., ICML 2026](https://arxiv.org/abs/2605.11161)).

        We often study a model after training is complete, but that misses part of the story: how did it come to learn a behaviour in the first place? In Don't Just "Fix it in Post" ([Biderman et al., ICML 2026](https://arxiv.org/abs/2606.06533)), we argue that a science of AI needs to study training as it happens. Studying how models learn complements our understanding of how trained models behave.

        ## AI Safety and Alignment

        **When and why do they fail?**

        We are interested in the gap between passing a safety test and being safe in use. Models can maximise reward in unintended ways ([Denison et al., 2024](https://arxiv.org/abs/2406.10162)). They can do well on safety benchmarks yet confidently give incorrect answers ([Simhi et al., EMNLP 2025](https://arxiv.org/abs/2502.12964)), relearn something that had apparently been removed ([Lo et al., ACL 2024](https://arxiv.org/abs/2401.01814)), or develop hard-to-detect biases from seemingly benign training data ([Schrodi et al., ICLR 2026](https://arxiv.org/abs/2509.23886)). Even a model's ability to reason can be turned against its safeguards ([Zhao et al., ICLR 2027](https://arxiv.org/abs/2510.26418)).

        We also study how to monitor models while they are being used ([Oldfield et al., ICLR 2026](https://arxiv.org/abs/2509.26238)). When an intervention appears to work, we want to know whether it is robust to changes in the model and the environment.

        ## Technical AI Governance

        **How can safety claims be independently verified?**

        We work on evaluations, audits, safety cases and benchmarks with this question in mind. We have examined what it takes to build a rigorous benchmark for AI agents ([Zhu et al., NeurIPS 2025](https://arxiv.org/abs/2507.02825)), and tested agents in less familiar professional software, where the best one completed 28.2% of tasks and non-expert people completed over 80% ([Vysotskyi et al., ICLR 2027](https://arxiv.org/abs/2606.14397)). Our research agenda on interpretability-driven auditing and control ([Barez, 2026](https://aigi.ox.ac.uk/publications/automated-interpretability-driven-model-auditing-and-control-a-research-agenda/)) sets out how evidence from inside a model might also help assess and correct its behaviour.

        Technical evidence has to be usable by the people making decisions about deployment. We study how independent scrutiny could work in practice, including where international cooperation may be possible even between countries that disagree on other political matters ([Bucknall et al., FAccT 2025](https://arxiv.org/abs/2504.12914)).

        ## AI and Society

        **What happens when we delegate increasingly consequential decisions to them?**

        People and institutions may hand decisions to AI gradually, without ever making one clear choice to give up control. We want to know where this is happening, who gains power as a result, and who can intervene when a system gets something wrong.

        Our work includes AI's possible effects on the economy ([Irwin, Wu and Barez, ICML 2026](https://arxiv.org/abs/2603.04555)) and its potential to strengthen authoritarian control ([Barez et al., 2025](https://aigi.ox.ac.uk/publications/toward-resisting-ai-enabled-authoritarianism/)). We want to understand how people can question and contest consequential decisions made with AI. If they lose that ability, we risk weakening the democratic institutions and freedoms those decisions should serve.
    design:
      columns: '1'
---
