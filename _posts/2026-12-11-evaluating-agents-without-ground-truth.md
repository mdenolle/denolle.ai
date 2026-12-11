---
layout: default
title: "Evaluating agents for a science without ground truth"
date: 2026-12-11
excerpt: "We released AgentSeismo, an agent system that builds earthquake catalogs from the literature up. On top of discovering earthquakes, my favorite takeaway is that expert seismologists all agreed on only 48.5% of the events."
tags: [AI, science, agents, evaluation, seismology, reproducibility, workflows, metascience]
series: agents-for-academic-practice
paper_url: "https://doi.org/10.31223/X5H248"
---

{% comment %}
DRAFT, 2026-12-11. Open items before moving to _posts/:
1. Report PDF is hosted in Denolle-Lab/cascadia_obs_ensemble (PR #68, docs/reports/). Add its Zenodo DOI when you have it (text and References). Its title block links to the unpublished Dec 7 post on denolle.ai.
3. TODO-agu: how many AGU 2026 agentic abstracts you sampled (no record of the sampling in metascience-and-AI).
4. github.com/iamZhihanZhang/AgentSeismo returned 404 on 2026-12-11; the code link uses huggingface.co/AgentSeismo until it is public.
{% endcomment %}

Last week we posted AgentSeismo on EarthArXiv ([Zhang et al., 2026](https://doi.org/10.31223/X5H248)). It is an agent system that builds earthquake catalogs. You ask an earthquake question in plain language. A planning model searches a chosen corpus of open-access catalog papers and the web to choose the processing: which waveforms, which phase picker and which trained weights, which detection threshold, which association parameters and velocity model. It records a source for every value. Then it sends the request to a catalog engine that runs SeisBench and PyOcto (domain-expert tools by Jannes Münchmeyer and the community) with no language model in the loop. The engine sits behind an MCP server, so Claude Code or ChatGPT can call it too. In the paper's case study I typed *"Analyze seismicity around Gibraltar from 2010 to 2011"*, and the system returned over 5,000 events, more than twice what the Spanish national bulletin lists. Great, more earthquakes using deep learning models. We all knew that already.

The best moment was discovering another aspect of the project: expert seismologists disagreed on the task of real event vs false detection. Sometimes, the agreement was just above 50%!

I have been reflecting on this for months, because building agents that are *evaluated* for science turned out to be the hardest part of the project, and the part that changed my own standards most with respect to agentic research. This post is longer than usual and I have four topics to bring up: the expert practice we never write down in papers, the confusion between evaluation and validation of agent products, what an evaluation actually is and costs, and what I learned from logging my own research inside a general-purpose agent.

## The expert know-how we never write down

Every earthquake catalog starts with human choices made to process sensor data, analyze its features, combine the features to identify the earthquake location, size, and more dynamical properties. These choices are as specific as which frequency band to filter the raw sensor data, which phase picker method and what model weights we want for these deep learning pickers, which detection threshold, how many picks make an event, which velocity model is used for event location. Each of these controls everything downstream: the magnitude distribution, the depth distribution, whether we can see a fault or not, whether we interpret these as cascading events or fluid-driven seismicity. Few papers report these parameters in full. Some are not reported at all, because the person who chose them did it the way their advisor did, the way their group always does, the way the field "knows" to do it.

I call this *scientific culture*. It travels through lab meetings and through code handed from one student to the next, and it rarely reaches the methods section. It is one of the main obstacles to reproducible research, and it is also completely ordinary. I do it too. The consequence is quiet but serious: we produce research products (a catalog, a dv/v time series, a tomographic model) that carry no uncertainty from those choices. Because we rarely know which processing step drives which feature of the result, the products are hard to evaluate and harder to validate.

Building AgentSeismo forced us to look at this directly. To teach the agent how to set PyOcto association parameters, we went to the papers that use it. Of 55 papers citing PyOcto, 15 actually applied it, and most of those used the default velocity model without justification. Most of the cases where the agent's choice disagreed with the published one involved parameters reported only in paywalled papers. For picker weights, on our Pacific Northwest test the agent chose the STEAD-trained weights and our team seismologist chose INSTANCE, and the two performed about the same. Two defensible choices, two different experts, and in the literature usually no record of why.

The same pattern shows up in my environmental seismology research. In a pilot encoding of 19 papers that relate seismic velocity changes (dv/v) to groundwater, we counted 14 distinct processing workflows, and every paper left out at least one choice needed to reproduce it: the lapse-time window, or how groundwater was measured. A model did that coding and I have not yet checked it paper by paper, so read it as a pilot. It matches what I described in [June](/blog/2026/06/28/agentic-research-spring-update/), when Claude scanned about 110 monitoring papers and found a wide spread of "best-practice" parameters.

Expert disagreement has been documented before. [Silberzahn et al. (2018)](https://doi.org/10.1177/2515245917747646) gave 29 teams one dataset and one hypothesis: 20 found a significant effect while 9 did not. ([Botvinik-Nezer et al., 2020](https://doi.org/10.1038/s41586-020-2314-9)) gave 70 teams one neuroimaging dataset; on average a fifth of them disagreed with the majority on each hypothesis, which they summarized as "Our findings show that analytical flexibility can have substantial effects on scientific conclusions". Geoscience has one of the cleanest examples, because it had a known answer: shown a synthetic seismic section, only 21% of 412 geoscientists named the correct tectonic setting ([Bond et al., 2007](https://doi.org/10.1130/GSAT01711A.1)). Benchmarking methods against synthetic or known data sets continues to highlight scientists' diverse analyses lead to different outcomes for the same problem and data ([Mai et al., 2016](https://doi.org/10.1785/0220150231)).

Here is the opportunity I see in agentifying research. If we could uncover all of the scientific inquiry and "culture", agents could reproduce human scientists' diversity. If you find it problematic that analytical diversity leads to different scientific outcomes, I agree with you and we have opportunities and maybe duties as scientists to fix it. Until we get there, I propose that we start documenting every choice, as we would do if we cared about reproducibility, but now with the goal that human and agent scientists can fully reproduce the proposed work. That is a higher bar of reproducibility than most of my own papers have met. It also turns the diversity of expert practice into something we can measure. That diversity is information. It is an epistemic uncertainty we would then be able to propagate in downstream analysis.

## Evaluation is not validation

Evaluating agents is, today, almost absent from scientific practice. At AGU 2026, I read through a sample of the many abstracts that describe agentic systems for geoscience. None of the ones I read reported any evaluation of the agent, yet many presented "multi-agent systems with MCP and domain expert tooling". In 2020 we packaged our methods as Python software. In 2026 we package them as a language model that calls the same Python packages. It is the same act of packaging, with one more layer that is less deterministic and more brittle.

Part of the problem is vocabulary. For many people the difference between evaluation and validation is a semantic detail. In Earth science I think the distinction carries real weight, so here is how I use the words.

- **Evaluation** asks whether the agent does the task as a competent expert would. A prompt goes in, an output comes out, and it is scored against a reference that experts produced or at least curated.
- **Validation** asks whether the scientific product is true to the Earth's processes.

[Oreskes, Shrader-Frechette and Belitz (1994)](https://doi.org/10.1126/science.263.5147.641) made the case thirty years ago that models of natural systems cannot be fully verified or validated, because natural systems are open. What we can do is confirm them partially, within a stated scope. Geoscience rarely has ground truth. We draw conclusions from incomplete observations and incomplete knowledge of the processes at play. Nobody knows how many earthquakes occurred near Gibraltar in 2010. The 5,419 events are not "better" than the 2,088 because there are more of them. They are better to the extent that independent checks hold: the completeness magnitude dropped from 1.6 to 1.4, events in the Antequera swarm relocate coherently with HypoDD, and I verified every interpretive claim the agent made before it went into the paper. Those checks are partial confirmation in the Oreskes sense. They are not ground truth.

So AgentSeismo, like any agent for geoscience, is *evaluated* against experts, and evaluation inherits expert disagreement. For event verification, the four experts agreed unanimously on 48.5% of 200 events, and pairwise agreement ranged from 51.5% to 94.0%. Our distilled 4B verifier reached a precision of 0.875 against the expert majority on a held-out dataset, where the best individual human reached 0.855. That sounds like the model beat the experts. What it actually beat was each expert's agreement with a consensus that is itself uncertain. The reference is a vote among four people.

This is why I think of what is coming as an AI and Science revolution, in both directions. Most AI research grew up on benchmarks with answers: the code passes the tests, the proof checks, the label is right. Science pushes evaluation into a regime where the answer is unknown, the experts disagree, and the processes are only partly understood. That is a hard problem for AI research, and an interesting one, and geoscience is a good place to work on it.

My thinking evolved through extensive discussion and collaborative work with computer-science colleagues, Zhihan Zhang and Vikram Iyer in particular at UW, which meant working with people who expected thorough evaluation from the first week. AgentSeismo has seven benchmark tasks, more than 8,000 annotations and over 300 hours of expert effort behind its evaluation. Watching them design it raised my own standards for reproducibility and rigor when I use AI in science.

<figure style="text-align:center; margin: 2em 0;">
  <img src="{{ '/assets/images/eval-vs-validation.svg' | relative_url }}" alt="Diagram: a prompt goes into an agent that combines a language model with deterministic scientific code, and produces an output (text, code, or a table of numbers). Evaluation compares that output with an expert reference: labels, published parameters, ratings. This can be measured but inherits expert disagreement. Validation compares the scientific product with the Earth, which is rarely possible because observations are incomplete and the system is open. A human curates the expert reference, drafted with AI help, and feeds it back into the evaluation set." style="max-width:100%;">
  <figcaption style="font-size:0.9em; color:#555; margin-top:0.5em;">Evaluation scores an agent against what experts would do. Validation would score the science against the Earth, and in geoscience that comparison is rarely available. Most of what we can build is the top loop.</figcaption>
</figure>

## What an evaluation is for research agents

An evaluation is simple to define. A prompt goes in. The agent returns an output: some text, a snippet of code, or a table of floats if the agent processes data. A scoring rule compares that output with a reference. Simple, and yet hard, because each of the three parts needs an expert. Here is what that looked like for AgentSeismo (all numbers from [Zhang et al., 2026](https://doi.org/10.31223/X5H248)).

| Task | Reference | Result |
|---|---|---|
| Picker-weight selection | Expert top-3 ranking of 9 SeisBench weight sets, 55 regions | +9.1 to +32.7 points top-1 accuracy over the base model with web search |
| Association parameters | Values published in 15 studies that applied PyOcto | Exact match up to 52.2% (+35.5 points over the base model); expert grades 0.50–0.73 vs 0.27–0.37 |
| Event verification | Majority of 4 expert seismologists | Precision 0.875 vs 0.855 for the best human, 60 test events |
| Learning from feedback | Expert labels in 55 feedback regions, 45 held out | Below 60% top-3 uninstructed; 76.4% with expert-written instructions; above 95% after 30 labels |

The last row is the one that taught me most. An agent with no instructions chose picker weights poorly. Instructions I and others wrote helped. Thirty expert labels helped more than any instructions we wrote. Expert judgment, written down as labeled examples, is the scarce resource. This is also why entire companies now exist to connect frontier AI labs with domain scientists, and the labs spend considerable budgets to build evaluation datasets.

None of the possible sources of evaluations is clean. Human science is imperfect. Human evaluations are imperfect. Evaluations written by agents are imperfect too, and probably narrow: a model that writes the test, takes the test and grades the test will drift toward what models find easy to check. Models trained recursively on model output lose the tails of the distribution ([Shumailov et al., 2024](https://doi.org/10.1038/s41586-024-07566-y)), and in one study of automated research assistants, automated reviewers scored papers 6.1 out of 10 where human reviewers gave 3.8 ([Schmidgall et al., 2025](https://doi.org/10.18653/v1/2025.findings-emnlp.320)).

The pragmatic path I have settled on is: draft with AI, curate by humans. In the Cascadia project I describe next, agents turned our own past failures into small planted test cases, and humans decide which of them belong in the test set. AI makes drafting evaluations cheap. Deciding what counts as correct stays with us human scientists.

## Logging exploratory research workflow with general-purpose agents

AgentSeismo is a specialized agent. Most of my research this fall ran on a general-purpose one: Claude Code, calling deterministic scientific code that we write and test. General-purpose agents are excellent, and they still need to improve, especially for scientific interpretation. They also do something I did not expect to value as much as I do: they log everything. My postdoc Maleen Kidiwela has been tracking his own work this way for several months, and I have just started doing the same.

Scientific interpretation does not run in a straight roadmap or an oversimplified "hypothesis test" in a "discovery loop". We iterate a lot. We go down rabbit holes together. Whether "We" is a graduate student, a postdoc or a colleague and I, or whether it is an AI agent and I, it is the same experience. I step back to get perspective and we backtrack. That iteration, and in particular the failed experiments, almost never appears in a research paper, even though one gets glimpses of it in open review discussions. The difference now is that the agent keeps the trace, so that the whole workflow, dead ends included, can be reconstructed.

That matters for two reasons. Published papers report research workflows very incompletely. In a pilot of nine Earth-science papers for which we also had the process documents, 122 of 126 recorded iterations could not be read as iterations in the published paper (my group's unpublished analysis; the next post is about encoding research workflows, so I will leave the details for then). And the many AI co-scientist systems now in high-impact journals cover a narrow slice of what researchers actually do. Google's Co-Scientist runs its loop inside hypothesis generation, against the literature, without new data ([Gottweis et al., 2026](https://doi.org/10.1038/s41586-026-10644-y)). ScienceAgentBench draws 102 tasks from 44 papers, but each task hands the agent the difficult choices that the original authors had already made ([Chen et al., 2025](https://proceedings.iclr.cc/paper_files/paper/2025/hash/f12b4df26344f3be803c06b555252efe-Abstract-Conference.html)). Neither one sees the backtracking, the failed experiments, the iterations that scientists spend most of their time on.

### Distilling seven weeks of agentic research

From October 19 to December 7 I ran the Cascadia ocean-bottom-seismometer catalog project ([cascadia_obs_ensemble](https://github.com/Denolle-Lab/cascadia_obs_ensemble)) almost entirely through Claude Code. By early December I was tired of iterating. We had built catalog version after catalog version, our offshore earthquakes kept coming out too deep, and I wanted to understand why before running anything else. So I wrote one request: distill what we learned into better subagents, and document the experiments that failed and the ones that looped. The orchestrating agent turned it into a workflow of mining agents, which read the decision logs, workflow journals and my own messages, and skeptic agents, which checked what the mining agents wrote against the primary files.

That distillation prompt was the most useful prompt I wrote this year. The [prompt](https://github.com/mdenolle/academic-practice-agents/blob/distill-prompt/v1.0/research/distillation-prompts-gaia-2026.md) is public, and the [technical report (PDF)](https://github.com/Denolle-Lab/cascadia_obs_ensemble/blob/main/docs/reports/denolle-2026-distilling-agentic-research.pdf) has the full record: the depth timeline, the ledger, the decision trees, the anti-patterns with their stop rules, and the prompt itself in Appendix A. Agents drafted the report from the project record, and it is not peer reviewed.

| What the record held (Oct 19 – Dec 7, 2026) | Count |
|---|---|
| Claude Code sessions | 18 (11 with me, 7 unattended) |
| Agents launched | 436 |
| Tool calls | 38,935 |
| Commits | 794 |
| Experiments in the reconstructed ledger | 306 |
| …that worked / partly worked | 84 / 71 |
| …that were unresolved, superseded, or paused | 46 |
| …that failed / looped / were abandoned | 67 / 26 / 12 |
| Ledger entries checked by a skeptic / corrected | 159 / 66 |

The report rebuilt six decision trees (building the catalog, validating it, the velocity model, offshore magnitudes, interpretation, and when to break a failing iteration) and showed where our branches diverged. It is the first time I have seen a geoscience workflow laid out with its failures in place. A 0.5 Hz high-pass rerun made our magnitudes worse and lost 21% of the events. One depth result implied faults breaking in rock hotter than 1,000 °C, and for a while we treated it as a possible headline. We tried about eight paper framings in 14 days, each set by the latest result on a catalog that was not yet settled. None of this would ever reach a journal. We almost never publish failed experiments, and other fields have measured how much that hides ([Franco et al., 2014](https://doi.org/10.1126/science.1255484)). Hydrologists even proposed a "Court of Miracles" for failure stories ([Andréassian et al., 2010](https://doi.org/10.1080/02626667.2010.506050)). Yet those failures are a large part of how the scientific inquiry actually evolved.

The central lesson for me, building an interpretable earthquake catalog in Cascadia ties back to validation. Our offshore depths are (still!) 13 to 35 km too deep, while our AI-aided acceptance checks kept passing. Our agents checked their work all the time, but almost always against our own products: misfit, quality tiers, agreement with the previous version. Peer-reviewed ocean-bottom depths that would have caught the problem had been in our bibliography from the beginning. I had not set up the agent to verify intermediate results against already published work. The agents were evaluating (not me ... oops, I let it loose!); nobody was validating against anything outside the pipeline (note that reading full scientific text in an agentic pipeline is very token-hungry!).

## Learning from my failures with AI

I want to be explicit about the limits of my observations (as I like to do in this blog):

- **Experts disagree.** Every AgentSeismo score inherits the spread among the experts who made the reference. A score of 0.875 against a 4-expert majority is not a statement about the Earth; it is about how human scientists have inherited diverse analytical practice and cultures.
- **The agent is not good without experts.** Uninstructed, AgentSeismo chose picker weights below 60% top-3. Pretrained pickers generalize poorly to new tectonic settings, vision-language models cannot yet pick arrivals to community precision, and fine-tuning plateaus near expert level because labels are expensive. In the Gibraltar case, the agent's first interpretation stayed at regional scale; I narrowed the question, directed the tests and verified every claim (that was a tedious and lengthy process). The paper releases the decision log of the claims we kept and the ones we retracted for full transparency of AI usage in scientific inquiry.
- **Agents checking agents is still agents.** In the Cascadia distillation, agents wrote the record and agents checked it, and 147 of the 306 ledger entries were never checked by a skeptic. The distillation itself repeated one of our mistakes: it named a root cause before anyone had fixed it and measured whether the error shrank. The skeptic caught it. The planted test cases have not been run yet. I need to look more closely at these agent-to-agent arguments and know when to stop them.
- **The full research workflow is not a methods section in a paper.** 38,935 tool calls make a laboratory notebook for computational analysis. Distilling them into a retrospective "metascientific" analysis took a workflow of its own (see the [distillation prompt](https://github.com/mdenolle/academic-practice-agents/blob/distill-prompt/v1.0/research/distillation-prompts-gaia-2026.md) and the [report](https://github.com/Denolle-Lab/cascadia_obs_ensemble/blob/main/docs/reports/denolle-2026-distilling-agentic-research.pdf)).
- **I am part of the failure mode!** In 65 of 71 multiple-choice questions the agent asked me, I chose the option it had marked "Recommended". I caught several physical implausibilities before the agents did, and I also mostly followed their lead (too much multitasking).

## Positive outlook

Agentifying a scientific workflow forces our hidden expert practice into the open, as explicit, sourced inputs, and that is a real gain for reproducibility. But an agent is only as well evaluated as the expert references we can afford to build, and in geoscience those references are themselves records of expert disagreement. Evaluation is the part we can measure; validation against the Earth remains partial, as it always was, calling for further and novel field data collection and laboratory experimentation. What changes is that we can now see, and log, how much of our result came from our choices. With lots of tokens.

## Open question

If four experts all agree on less than half of the events, what should a scientific agent be evaluated against: the majority vote, the full spread of expert answers, or an Earth we cannot fully observe? And if a good evaluation of one agent costs 300 hours of expert time, who in our field pays for it, and who gets credit for doing it? We had trouble attracting researchers to participate in our evaluation exercise. My hope is that 2027 will raise the awareness and interest in agentic evaluation for geoscience.

## References

- Andréassian, V., et al. (2010). The Court of Miracles of Hydrology: can failure stories contribute to hydrological science? *Hydrological Sciences Journal*, 55(6), 849–856. [doi:10.1080/02626667.2010.506050](https://doi.org/10.1080/02626667.2010.506050)
- Bond, C., Gibbs, A., Shipton, Z., & Jones, S. (2007). What do you think this is? "Conceptual uncertainty" in geoscience interpretation. *GSA Today*, 17(11), 4. [doi:10.1130/GSAT01711A.1](https://doi.org/10.1130/GSAT01711A.1)
- Botvinik-Nezer, R., et al. (2020). Variability in the analysis of a single neuroimaging dataset by many teams. *Nature*, 582, 84–88. [doi:10.1038/s41586-020-2314-9](https://doi.org/10.1038/s41586-020-2314-9)
- Breznau, N., et al. (2022). Observing many researchers using the same data and hypothesis reveals a hidden universe of uncertainty. *PNAS*, 119(44), e2203150119. [doi:10.1073/pnas.2203150119](https://doi.org/10.1073/pnas.2203150119)
- Chen, Z., et al. (2025). ScienceAgentBench: Toward rigorous assessment of language agents for data-driven scientific discovery. *ICLR 2025*. [proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/hash/f12b4df26344f3be803c06b555252efe-Abstract-Conference.html)
- Denolle, M., with Claude Code agents (2026). Distilling seven weeks of agentic research. Technical report, not peer reviewed. [PDF](https://github.com/Denolle-Lab/cascadia_obs_ensemble/blob/main/docs/reports/denolle-2026-distilling-agentic-research.pdf). Distillation prompt: [academic-practice-agents](https://github.com/mdenolle/academic-practice-agents/blob/distill-prompt/v1.0/research/distillation-prompts-gaia-2026.md)
- Franco, A., Malhotra, N., & Simonovits, G. (2014). Publication bias in the social sciences: Unlocking the file drawer. *Science*, 345(6203), 1502–1505. [doi:10.1126/science.1255484](https://doi.org/10.1126/science.1255484)
- Gottweis, J., et al. (2026). Accelerating scientific discovery with Co-Scientist. *Nature*. [doi:10.1038/s41586-026-10644-y](https://doi.org/10.1038/s41586-026-10644-y)
- Mai, P. M., et al. (2016). The Earthquake-Source Inversion Validation (SIV) Project. *Seismological Research Letters*, 87(3), 690–708. [doi:10.1785/0220150231](https://doi.org/10.1785/0220150231)
- Oreskes, N., Shrader-Frechette, K., & Belitz, K. (1994). Verification, validation, and confirmation of numerical models in the Earth sciences. *Science*, 263(5147), 641–646. [doi:10.1126/science.263.5147.641](https://doi.org/10.1126/science.263.5147.641)
- Schmidgall, S., et al. (2025). Agent Laboratory: Using LLM agents as research assistants. *Findings of EMNLP 2025*. [doi:10.18653/v1/2025.findings-emnlp.320](https://doi.org/10.18653/v1/2025.findings-emnlp.320)
- Shumailov, I., et al. (2024). AI models collapse when trained on recursively generated data. *Nature*, 631, 755–759. [doi:10.1038/s41586-024-07566-y](https://doi.org/10.1038/s41586-024-07566-y)
- Silberzahn, R., et al. (2018). Many analysts, one data set: Making transparent how variations in analytic choices affect results. *Advances in Methods and Practices in Psychological Science*, 1(3), 337–356. [doi:10.1177/2515245917747646](https://doi.org/10.1177/2515245917747646)
- Zhang, Z., Ni, Y., Lyu, J., Yuan, J., Metzger, A., Ding, J., Kim, Y., Gao, L., Mencin, D., Abowd, G. D., Patel, S., Jaques, N., Iyer, V., & Denolle, M. (2026). Accelerating data-driven seismic discovery with artificial intelligence agents. *EarthArXiv* (preprint, not peer reviewed). [doi:10.31223/X5H248](https://doi.org/10.31223/X5H248). Models and datasets: [huggingface.co/AgentSeismo](https://huggingface.co/AgentSeismo)
