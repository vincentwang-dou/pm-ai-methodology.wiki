## First Principle

Don't ask "how many agents do I need" — ask "what is the information dependency structure of this task?"

Splitting a task across multiple agents has both benefits and costs. Benefits: parallel processing and clean context. Costs: information loss between agents and coordination overhead. Splitting only makes sense when benefits exceed costs.

Key addition: A task's information dependency structure isn't "discovered" — it's "designed." The same task can be modeled as sequential (competitive analysis first, then solution based on conclusions, then PRD based on solution) or parallel (competitive, user research, and technical assessment each independent, synthesized at the end). How you decompose is itself a high-cognition judgment. **Multi-agent amplifies your clarity — the clearer your understanding of task structure, the better multi-agent works; if your understanding is vague, multi-agent actually makes it worse.**

## Underlying Mechanism

Why does this problem exist? Because current AI has a structural constraint: **context degradation.**

The more tokens in the context window, the worse the model's ability to accurately recall and follow instructions. This is an inherent limitation of transformer architecture (n² attention relationships). When a single agent handles complex tasks, context accumulates and quality becomes increasingly unstable — "more likely to forget, more likely to go off-script."

Multi-agent's core value is bypassing this problem: each sub-agent gets a clean, focused context window, does deep reasoning within its own small scope, and only passes back compressed conclusions (typically 1000-2000 tokens) to the main agent.

Anthropic's empirical data: Multi-agent research systems outperformed single-agent by 90.2% (BrowseComp benchmark), where **token usage alone explained 80% of the performance variance**. It's not division of labor that makes it better — it's greater search coverage that makes it better.

## Selection Decision Tree

### Static Selection: Look at Information Dependency Structure

```
What is your task?
      |
      +-- Are subtasks sequentially dependent?
      |   (Each step needs the full context of the previous)
      |         |
      |      Yes -> Single Agent + good context engineering
      |           compaction / structured notes / just-in-time retrieval
      |           Examples: complex design docs, continuous reasoning, consistent code
      |
      +-- Are subtasks independently parallel?
      |   (Can explore simultaneously, results don't depend on each other)
      |         |
      |      Yes -> Multi-Agent parallel
      |           Each agent has clean context, only passes back compressed conclusions
      |           Examples: competitive research, multi-source info gathering, multi-angle reviews
      |
      +-- Mixed?
            |
            -> Main Agent (sequential decision chain) + Sub-agents (parallel exploration)
              orchestrator-worker pattern
```

**Default to single agent.** Anthropic's own principle is "do the simplest thing that works" — if single agent + good context engineering can solve it, don't use multi-agent. When uncertain, single agent is the safer default — incorrect multi-agent decomposition (information loss + coordination overhead + 15x tokens) is more expensive than not decomposing.

### Dynamic Switching: Look at Task Phase

The decision tree above is static, but in reality, the same task's information dependency structure changes across phases. The optimal strategy isn't "choose single or multi-agent" — it's dynamically switching with task phases:

```
  Diverge (parallel) -> Converge (sequential) -> Execute (parallel)
  Multi-Agent           Single Agent              Multi-Agent
  Breadth search        Deep reasoning            Parallel output
```

This maps to the classic three phases of decision science (Simon's Decision Model):

| Decision Phase | Info Structure | Agent Strategy | Example |
|---------------|---------------|---------------|---------|
| **Intelligence Gathering** | Parallel independent | Multi-agent breadth search | Simultaneously research competitors, user data, technical constraints |
| **Solution Design** | Sequential dependent | Single-agent deep reasoning | Synthesize all information for trade-off analysis |
| **Choice & Execution** | Parallel independent | Multi-agent parallel output | Simultaneously generate PRD, communication doc, technical proposal |

### Handoff Quality: The Key to Phase Transitions

During dynamic switching, the "handoff" quality between phases determines the ceiling of the entire process. After multi-agent divergent search completes and hands off to single agent for convergence, if the handoff loses key information, the convergence phase will make judgments based on incomplete information.

Practical principle: Every phase transition must have a **structured handoff document** — not the raw sub-agent output, but input compressed and reorganized according to the next phase's needs. Compression isn't losing information — it's reorganizing information structure according to downstream requirements.

Poor handoff quality triggers **error cascades**: Sub-agent A produces 85% correct conclusions, Sub-agent B produces 90% correct conclusions, the main agent makes a combined judgment based on two imperfect inputs — final accuracy is 85% × 90% = 76.5%. Errors compound multiplicatively, not additively.

## Multi-Agent Activation Signals

When the following signals appear, consider switching from single to multi-agent:

1. **Context degradation signal** — Single agent starts "forgetting" early instructions, or output quality declines as conversation lengthens
2. **Parallelizability** — Task has clearly independently explorable subtasks
3. **Auditability need** — You need to see intermediate outputs at each step, not just the final result
4. **Role conflict** — Same agent both produces and checks, with poor results ("can't verify your own output")

## Four Permanent Values of Multi-Agent

These values don't disappear as model capabilities improve:

| Value | Why It's Permanent |
|-------|-------------------|
| **Parallel efficiency** | Exploring 10 paths simultaneously is always faster than one by one — this is a physical property of computation, same logic as multi-core vs single-core CPU |
| **Auditability** | Each agent's intermediate output can be independently inspected, not a black box. Especially important for high-stakes decisions |
| **Localizable failure** | Single-agent failure is diffuse (gradually drifts, you don't know where it went wrong); multi-agent failure is discrete (a specific sub-agent has a problem, locatable and replaceable) |
| **Modular iteration** | Each agent's KB/Skill/Prompt can be independently optimized — changing one doesn't affect others. This is the underlying reason for "each grows independently" |

## What Model Progress Will Dissolve

These are intermediate states that will gradually ease with next-generation model capabilities:

| Current Problem | Why It Will Be Dissolved |
|----------------|------------------------|
| **Context length insufficient** | Model context windows continue to grow |
| **Context degradation** | Attention mechanism architecture improvements will enhance long-context utilization efficiency |

**But note**: Even if these problems are fully solved, the four permanent values above still exist. So multi-agent won't disappear — the reason for using it will shift from "have to" to "it's better."

## Cost Awareness

Multi-agent isn't a free lunch:

- Single-agent token consumption is roughly **4x** normal conversation
- Multi-agent token consumption is roughly **15x** normal conversation
- Coordination overhead can cause sequential reasoning performance to drop **39-70%**

**Decision criterion**: Is the task's value worth this cost? Research analysis, critical decisions — worth it. Daily documents, simple Q&A — not worth it.

There's also a hidden cost: **When your understanding of task structure isn't clear enough, multi-agent sub-agent instructions will also be vague, and output quality actually drops.** Vague division of labor = vague output = error cascade. Before you've figured out how to decompose the task, use single agent to clarify your thinking first.

## Structural Relationship with PM×AI Collaboration Methodology

The single vs multi-agent choice has a natural mapping to the three-layer structure of the PM×AI Collaboration Methodology:

| PM×AI Layer | Core Action | Natural Agent Architecture | Why |
|------------|------------|--------------------------|-----|
| **Elevate Efficiency** (do faster) | Do | Single Agent | Task structure is clear, templateable, context needs are small |
| **Elevate Quality** (do better) | Check | Dual Agent (separate production + verification) | "Can't verify your own output" — production and verification agents must be separate, otherwise thinking paths overlap |
| **Elevate Cognition** (think better) | Think | Multi-Agent (parallel multi-perspective) | Redefining problems requires multiple framework collisions — multiple agents with different analytical frameworks examining the same problem |

This isn't coincidence — it's two faces of the same underlying logic: what level of work you want AI to help with determines what architecture you need.

More importantly, switching between the three architectures can be driven by **cognitive triggers**: During "doing" (single agent for efficiency), AI detects inconsistency between output and problem definition → triggers "checking" (dual agent for quality) → if the found issue is directional → triggers "thinking" (multi-agent for cognition). Agent architecture automatically switches as cognitive level escalates.

## Case Studies

**Scenario suited for multi-agent:** PM needs to do a product direction review, covering competitive analysis, user data, and technical feasibility simultaneously. Three sub-agents research independently, then the main agent synthesizes three compressed reports to make a judgment. Each sub-agent's context is clean and focused — competitive information doesn't interfere with user data analysis.

**Scenario suited for single agent:** PM writes a complex design document requiring end-to-end logical consistency and multiple cross-references. Splitting into multi-agent actually loses global consistency. Use single agent + compaction (periodic context compression) + structured notes (key decisions recorded externally) for better results.

**Dynamic switching scenario:** PM making a build vs. buy decision. Phase 1 (intelligence gathering): spawn two sub-agents to separately research the build option's technical assessment and the buy option's vendor evaluation — parallel and independent. Phase 2 (solution design): main agent receives two compressed reports, makes trade-offs within a single context to form a decision. Phase 3 (execution): once the decision is made, spawn multiple sub-agents for parallel output — PRD, engineering team communication doc, management decision summary. Three phases, agent architecture naturally switches from multi → single → multi.

## One-line Summary

Look at the information dependency structure: sequential dependency uses single agent, parallel independence uses multi-agent, dynamically switch across phases of the same task. Default to starting simple — multi-agent amplifies your clarity — think clearly before splitting.
