# LLM Instruction Keywords

## A practical guide to telling a language model what you actually want

Large language models are remarkably capable, but they are not mind readers.

That sounds obvious. In practice, though, many prompts rely on vague verbs such as *understand*, *process*, *improve* or *ingest*. Those words feel clear to a human because we instinctively fill in the missing intent. A model has to infer it.

Sometimes it guesses well. Sometimes it wanders off into the weeds carrying a clipboard.

The simplest way to improve a prompt is to choose a verb that describes an observable action.

Instead of:

> Ingest these documents.

Write:

> Read, analyse and synthesise these documents into a unified working model.

The second instruction tells the model what to examine, what kind of thinking to perform, and what sort of result to produce.

This guide collects useful instruction keywords, explains what they tend to do, and shows how to combine them into stronger prompts.

---

## Contents

1. Reading and inspection  
2. Extraction and retrieval  
3. Summarisation and compression  
4. Analysis and interpretation  
5. Synthesis and integration  
6. Comparison and relationship mapping  
7. Evaluation and judgement  
8. Verification and validation  
9. Risk, failure and error detection  
10. Organisation and structure  
11. Creation and development  
12. Rewriting and transformation  
13. Implementation and execution  
14. Iteration and improvement  
15. Scope and constraint control  
16. Evidence and reasoning  
17. Decision-making  
18. Planning and process  
19. Output modifiers  
20. Weak or ambiguous instructions  
21. Compound prompt patterns  
22. Instruction order  
23. General-purpose prompt templates  
24. Final principles  

---

# 1. Reading and Inspection

These verbs tell the model how closely to examine the material before doing anything else.

| Keyword | What it usually means |
|---|---|
| **Read** | Examine the supplied material before responding. |
| **Review** | Examine material for quality, relevance, consistency or problems. |
| **Inspect** | Look closely at specific details, structures or components. |
| **Examine** | Study something carefully before explaining or judging it. |
| **Survey** | Gain a broad overview without inspecting every detail. |
| **Scan** | Search quickly for particular terms, features or errors. |
| **Parse** | Break structured material into identifiable parts. |
| **Trace** | Follow an idea, dependency, event or change through the material. |
| **Locate** | Find a specific passage, rule, item or piece of information. |
| **Observe** | Report what is present with minimal interpretation. |

### Example

> Review the document and identify any sections that contradict the stated design rules.

**Read** is neutral. **Review** implies judgement. **Inspect** suggests closer scrutiny.

That distinction matters.

---

# 2. Extraction and Retrieval

Use these when the task is to pull information out rather than explain it.

| Keyword | What it usually means |
|---|---|
| **Extract** | Pull out specified facts, rules, names, figures or passages. |
| **Identify** | Find important features, patterns, risks, gaps or errors. |
| **List** | Present items with little or no explanation. |
| **Collect** | Gather relevant information from one or more sources. |
| **Capture** | Preserve useful information in a reusable form. |
| **Isolate** | Separate a particular element from surrounding material. |
| **Select** | Choose information that meets stated criteria. |
| **Filter** | Remove irrelevant or disallowed information. |
| **Retrieve** | Find and return requested information. |
| **Tabulate** | Arrange extracted material into a table. |
| **Index** | Create a reference showing where information appears. |
| **Catalogue** | Record items systematically, often with descriptions or metadata. |

### Example

> Extract every rule affecting character creation and organise the results by category.

A useful distinction:

- **Extract** means pull out.
- **Identify** means find and name.
- **Catalogue** means record systematically.
- **Index** means make the material easier to navigate later.

---

# 3. Summarisation and Compression

These instructions shorten material, but they do not all shorten it in quite the same way.

| Keyword | What it usually means |
|---|---|
| **Summarise** | Reduce material to its essential points. |
| **Condense** | Shorten while preserving central meaning. |
| **Abstract** | Produce a compact overview of purpose, method and findings. |
| **Outline** | Present the main structure without full detail. |
| **Distil** | Reduce complex material to its most useful principles. |
| **Compress** | Make material substantially shorter. |
| **Paraphrase** | Restate the same meaning in different language. |
| **Simplify** | Make something easier to understand. |
| **Translate** | Convert material into another language or representational form. |
| **Recap** | Briefly restate information already discussed. |

### Example

> Distil the report into ten operational principles. Do not summarise it section by section.

A summary often follows the source. A distillation does not have to.

It can reorganise the material around what matters most.

---

# 4. Analysis and Interpretation

This is where the model moves beyond retrieval and starts working out how the parts fit together.

| Keyword | What it usually means |
|---|---|
| **Analyse** | Break information into parts and explain relationships or causes. |
| **Interpret** | Explain likely meaning or significance. |
| **Explain** | Make a concept, process or result understandable. |
| **Infer** | Draw a conclusion that is supported but not directly stated. |
| **Deduce** | Reach a conclusion through logic. |
| **Diagnose** | Identify the likely cause of a problem. |
| **Deconstruct** | Break something apart to expose how it works. |
| **Contextualise** | Explain information in relation to its wider setting. |
| **Characterise** | Describe the defining qualities of something. |
| **Model** | Represent how a system, process or concept works. |
| **Map** | Show relationships, stages, dependencies or connections. |
| **Trace causality** | Identify how one event or decision leads to another. |

### Example

> Analyse why the workflow fails when several active rules conflict.

**Interpret** is particularly useful with ambiguous material. **Diagnose** suits faults, failures and system behaviour. **Map** is better when relationships matter more than prose explanation.

---

# 5. Synthesis and Integration

These are among the most useful prompt verbs, and among the most commonly blurred together.

| Keyword | What it usually means |
|---|---|
| **Synthesise** | Combine information into a coherent new understanding. |
| **Integrate** | Incorporate new material into an existing system or document. |
| **Consolidate** | Merge overlaps and remove duplication. |
| **Reconcile** | Resolve conflicting information where evidence permits. |
| **Unify** | Bring separate elements into one consistent framework. |
| **Combine** | Join material together without necessarily resolving differences. |
| **Merge** | Join multiple sources or versions into one output. |
| **Cross-reference** | Connect related information found in different places. |
| **Correlate** | Identify meaningful relationships between separate pieces of information. |
| **Triangulate** | Compare several sources to find the most reliable conclusion. |
| **Normalise** | Convert inconsistent terminology or formats into a common standard. |
| **Harmonise** | Make related rules, styles or systems work together consistently. |

## The important distinctions

- **Merge** joins material.
- **Consolidate** joins material and removes duplication.
- **Integrate** places new material inside an existing structure.
- **Synthesise** creates a broader understanding from several sources.
- **Reconcile** deals with disagreement.
- **Harmonise** makes the resulting parts work together.

### Example

> Synthesise the findings into a unified model. Consolidate duplicates, reconcile contradictions where possible, and preserve meaningful differences.

This is much stronger than:

> Ingest all of this.

---

# 6. Comparison and Relationship Mapping

These instructions are useful when the task is not simply to describe items, but to place them beside one another.

| Keyword | What it usually means |
|---|---|
| **Compare** | Identify similarities and differences. |
| **Contrast** | Focus mainly on differences. |
| **Differentiate** | Explain how apparently similar things differ. |
| **Relate** | Explain how elements connect. |
| **Cross-check** | Compare information from separate places for consistency. |
| **Benchmark** | Compare performance against a standard or reference point. |
| **Rank** | Place items in order using defined criteria. |
| **Cluster** | Group items by shared characteristics. |
| **Classify** | Assign items to defined categories. |
| **Associate** | Identify connections between items or ideas. |
| **Distinguish** | Preserve important boundaries between concepts. |

### Example

> Compare the three proposed systems against cost, reliability, maintainability and implementation difficulty.

Do not ask a model to “compare” without giving it criteria unless broad comparison is genuinely what you want. Otherwise, it may compare whatever happens to be most obvious.

---

# 7. Evaluation and Judgement

These verbs ask the model to make a judgement, not merely describe what it sees.

| Keyword | What it usually means |
|---|---|
| **Evaluate** | Judge quality or effectiveness against stated criteria. |
| **Assess** | Estimate condition, value, risk or suitability. |
| **Critique** | Identify strengths, weaknesses, assumptions and limitations. |
| **Appraise** | Make a structured judgement of value or quality. |
| **Rate** | Assign a score using a scale. |
| **Score** | Apply numerical or categorical measures. |
| **Prioritise** | Order items by importance, urgency or usefulness. |
| **Recommend** | Select the strongest option and explain why. |
| **Justify** | Give reasons and evidence for a decision. |
| **Defend** | Present the strongest case for a position. |
| **Challenge** | Test whether a claim or assumption survives scrutiny. |
| **Stress-test** | Examine behaviour under difficult or unusual conditions. |
| **Interrogate** | Question the assumptions and logic behind a claim or system. |
| **Weigh** | Balance competing benefits, risks and costs. |

### Example

> Evaluate each option against the stated requirements. Recommend one, but preserve any unresolved trade-offs.

Evaluation requires criteria.

Without criteria, “best” is usually just hidden guesswork wearing a tie.

---

# 8. Verification and Validation

These terms are often used as if they mean the same thing. They do not.

| Keyword | What it usually means |
|---|---|
| **Verify** | Check whether facts, calculations, references or claims are correct. |
| **Validate** | Confirm that an output meets requirements or serves its intended purpose. |
| **Fact-check** | Check factual claims against reliable evidence. |
| **Cross-verify** | Confirm a claim using more than one source or method. |
| **Test** | Check behaviour under defined conditions. |
| **Audit** | Systematically inspect an entire system or body of work. |
| **Check** | Perform a general correctness review. |
| **Proofread** | Find spelling, grammar and punctuation errors. |
| **Lint** | Check material against mechanical rules or conventions. |
| **Recalculate** | Repeat calculations independently. |
| **Replicate** | Repeat a method to see whether it produces the same result. |
| **Confirm** | Establish whether a particular condition is true. |
| **Falsify** | Try to prove a claim wrong rather than merely support it. |

## Verification versus validation

- **Verification:** Was it built or stated correctly?
- **Validation:** Is it the right thing for the intended purpose?

### Example

> Verify every factual claim, then validate the completed output against the project requirements.

A technically correct answer can still fail the actual brief. That is why both checks matter.

---

# 9. Risk, Failure and Error Detection

These prompts shift the model from helpful collaborator to suspicious inspector.

Useful, especially when optimism is the enemy.

| Keyword | What it usually means |
|---|---|
| **Detect** | Find errors, anomalies or unexpected behaviour. |
| **Flag** | Clearly mark issues that require attention. |
| **Diagnose** | Determine the likely cause of a problem. |
| **Troubleshoot** | Investigate and resolve a practical fault. |
| **Audit** | Inspect systematically for problems or omissions. |
| **Stress-test** | Test under extreme or unusual conditions. |
| **Red-team** | Deliberately search for weaknesses or exploits. |
| **Challenge assumptions** | Test whether underlying beliefs are justified. |
| **Find edge cases** | Identify unusual conditions where the system may fail. |
| **Identify failure modes** | Describe the ways a system could break. |
| **Assess risk** | Estimate likelihood and severity of failures. |
| **Trace regressions** | Find where a later change damaged earlier behaviour. |
| **Check cascades** | Identify secondary problems caused by a change. |
| **Check dependencies** | Determine which other components are affected. |

### Example

> Red-team the proposal. Identify hidden assumptions, edge cases, cascade failures and likely misuse.

For technical work, **trace regressions** and **check cascades** are particularly valuable. They stop the model treating each edit as though it exists in a vacuum.

---

# 10. Organisation and Structure

These instructions control how information is arranged.

| Keyword | What it usually means |
|---|---|
| **Organise** | Arrange material into a clearer order. |
| **Structure** | Create a deliberate hierarchy or framework. |
| **Categorise** | Group information by type or purpose. |
| **Classify** | Assign items to predefined categories. |
| **Sequence** | Arrange steps or events in order. |
| **Prioritise** | Arrange items by importance or urgency. |
| **Group** | Place related items together. |
| **Nest** | Arrange material into parent and child levels. |
| **Index** | Create a navigable reference structure. |
| **Tag** | Attach labels for retrieval or classification. |
| **Format** | Present information in a specified form. |
| **Modularise** | Divide a large system into reusable parts. |
| **Normalise** | Standardise inconsistent terms, structures or formats. |

### Example

> Organise the findings by theme rather than by source order.

This single instruction can rescue a weak synthesis. Models often follow the order of the source material unless told not to.

---

# 11. Creation and Development

These verbs ask the model to produce something new.

| Keyword | What it usually means |
|---|---|
| **Generate** | Create new material from requirements. |
| **Draft** | Produce an initial working version. |
| **Develop** | Expand an idea into a fuller form. |
| **Design** | Create a planned structure or solution. |
| **Construct** | Build something from defined components. |
| **Formulate** | Express an idea, rule or solution precisely. |
| **Propose** | Present one or more possible solutions. |
| **Invent** | Create something substantially new. |
| **Ideate** | Generate several possible concepts or directions. |
| **Prototype** | Produce an early version for testing. |
| **Specify** | Define requirements or behaviour precisely. |
| **Architect** | Design the high-level structure of a complex system. |
| **Operationalise** | Turn an abstract idea into a practical process. |
| **Instantiate** | Produce a concrete example from a general model. |
| **Simulate** | Model how something may behave under defined conditions. |

### Example

> Design a storage schema, then instantiate it with one complete worked example.

**Develop** is broader than **draft**. **Architect** belongs at system level. **Instantiate** is one of the best words when a model keeps explaining a framework but never shows what a finished example looks like.

---

# 12. Rewriting and Transformation

These instructions alter existing material rather than create from nothing.

| Keyword | What it usually means |
|---|---|
| **Rewrite** | Produce a new version with improved language or structure. |
| **Revise** | Make meaningful changes to an existing version. |
| **Refine** | Improve without rebuilding unnecessarily. |
| **Edit** | Correct or improve selected parts. |
| **Restructure** | Change organisation while preserving content. |
| **Reframe** | Present the same subject from a different perspective. |
| **Adapt** | Modify material for another audience, purpose or format. |
| **Convert** | Change from one format or representation to another. |
| **Transform** | Make a broader change in form or function. |
| **Expand** | Add useful development or explanation. |
| **Condense** | Reduce length while preserving meaning. |
| **Simplify** | Make material easier to understand. |
| **Formalise** | Make wording or structure more rigorous. |
| **Humanise** | Make language sound more natural. |
| **Localise** | Adapt wording and conventions for a region. |
| **Standardise** | Make terminology or presentation consistent. |

### Example

> Rewrite the material for a technical audience, preserving all requirements while removing repetition.

A good rewrite prompt states what should change and what must survive.

Otherwise the model may polish the paintwork and accidentally remove the staircase.

---

# 13. Implementation and Execution

These verbs move from theory into use.

| Keyword | What it usually means |
|---|---|
| **Implement** | Turn requirements into a working system or output. |
| **Execute** | Carry out the defined steps. |
| **Apply** | Use a method, rule or framework on supplied material. |
| **Operationalise** | Convert an idea into a usable process. |
| **Deploy** | Put a completed system into use. |
| **Configure** | Set parameters for a specific purpose. |
| **Instantiate** | Create a working instance from a specification. |
| **Populate** | Fill a structure with content or data. |
| **Migrate** | Move information or behaviour into a new system. |
| **Automate** | Replace manual steps with a repeatable process. |
| **Orchestrate** | Coordinate several processes or components. |
| **Enforce** | Ensure rules are followed consistently. |

### Example

> Implement the approved schema and populate it with the extracted relationships.

Be careful with **implement**. It implies action, not merely explanation.

If the model cannot actually execute the task, ask for an implementation plan, specification or code instead.

---

# 14. Iteration and Improvement

These instructions are useful when one pass is unlikely to be enough.

| Keyword | What it usually means |
|---|---|
| **Iterate** | Improve through repeated review and correction. |
| **Refine** | Improve precision, quality or usability. |
| **Optimise** | Improve performance according to criteria. |
| **Calibrate** | Adjust behaviour against a reference or target. |
| **Tune** | Make smaller adjustments to improve results. |
| **Rework** | Substantially revise weak material. |
| **Correct** | Fix known errors. |
| **Repair** | Restore broken behaviour or structure. |
| **Strengthen** | Improve weak reasoning, evidence or implementation. |
| **Extend** | Add capabilities without replacing the core. |
| **Generalise** | Make a solution work across more cases. |
| **Harden** | Make a system more resistant to failure or misuse. |
| **Simplify** | Remove unnecessary complexity. |
| **Deduplicate** | Remove repeated content or functionality. |

### Example

> Iterate until all identified errors are corrected, then repeat the validation pass.

Iteration works best when the stopping condition is clear.

Without one, “keep improving” can become endless cosmetic tinkering.

---

# 15. Scope and Constraint Control

These words tell the model where the fences are.

| Keyword | What it usually means |
|---|---|
| **Preserve** | Keep specified meaning, details or structures unchanged. |
| **Retain** | Keep particular content in the output. |
| **Exclude** | Deliberately leave out defined material. |
| **Omit** | Remove or avoid including something. |
| **Limit** | Restrict scope, length or quantity. |
| **Constrain** | Require the output to remain within stated boundaries. |
| **Focus on** | Give priority to a particular subject. |
| **Ignore** | Do not use specified material. |
| **Use only** | Restrict the model to supplied sources or methods. |
| **Do not infer** | Prevent conclusions beyond explicit evidence. |
| **Do not invent** | Prevent unsupported detail. |
| **Preserve uncertainty** | Keep unresolved ambiguity visible. |
| **Maintain compatibility** | Avoid breaking an existing system. |
| **Minimise changes** | Make only the necessary changes. |
| **Remain within scope** | Avoid unrelated additions. |

### Example

> Preserve existing terminology and behaviour. Change only the sections affected by the new rule.

Negative constraints are often necessary, but they work better when paired with a positive instruction.

Weak:

> Do not ramble.

Better:

> Keep each section focused on one function and limit examples to those that clarify implementation.

---

# 16. Evidence and Reasoning

These instructions make conclusions easier to inspect.

| Keyword | What it usually means |
|---|---|
| **Cite** | Provide the source supporting a claim. |
| **Attribute** | State where information or an idea came from. |
| **Support** | Provide evidence or reasoning. |
| **Substantiate** | Strengthen a claim with adequate evidence. |
| **Demonstrate** | Show that a claim is true through evidence or example. |
| **Show your basis** | Explain what supports the conclusion. |
| **Separate fact from inference** | Distinguish direct evidence from interpretation. |
| **State assumptions** | Make necessary assumptions explicit. |
| **State confidence** | Indicate certainty or uncertainty. |
| **Qualify** | Add limits or conditions to avoid overstatement. |
| **Source** | Find supporting references. |
| **Ground** | Base the response in supplied or verified information. |

### Example

> Separate verified facts, reasonable inferences and unsupported possibilities.

That one instruction can improve trustworthiness dramatically.

---

# 17. Decision-Making

These verbs move the model towards a conclusion.

| Keyword | What it usually means |
|---|---|
| **Recommend** | Choose the strongest option and explain why. |
| **Select** | Choose using defined criteria. |
| **Prioritise** | Decide what should be addressed first. |
| **Rank** | Order options from strongest to weakest. |
| **Shortlist** | Reduce many options to a smaller group. |
| **Eliminate** | Remove options that fail requirements. |
| **Decide** | Reach a conclusion using the supplied criteria. |
| **Resolve** | Settle a defined question or conflict. |
| **Optimise for** | Make one objective the priority. |
| **Balance** | Consider several competing objectives. |
| **Trade off** | Explain what is gained and lost by each choice. |

### Example

> Rank the options by reliability, cost and maintenance burden, then recommend the strongest overall choice.

A recommendation without trade-offs is often just a sales pitch.

Ask for the losses as well as the gains.

---

# 18. Planning and Process

These instructions are useful when the output needs to become a sequence of work.

| Keyword | What it usually means |
|---|---|
| **Plan** | Define the steps required to reach an outcome. |
| **Sequence** | Put actions in the correct order. |
| **Schedule** | Assign actions to times or stages. |
| **Decompose** | Divide a large task into manageable parts. |
| **Scope** | Define what is and is not included. |
| **Estimate** | Approximate effort, cost, complexity or duration. |
| **Allocate** | Assign resources or responsibilities. |
| **Stage** | Divide implementation into phases. |
| **Roadmap** | Describe longer-term development stages. |
| **Checkpoint** | Define moments for review. |
| **Gate** | Require conditions to be met before proceeding. |
| **Rollback** | Define how to reverse a failed change. |

### Example

> Decompose the project into implementation stages, with validation gates between each stage.

A plan becomes much more useful when it includes dependencies, checkpoints and rollback conditions. Otherwise it is often little more than a tidy list of intentions.

---

# 19. Output Modifiers

These are not primary task verbs. They shape the character of the response.

| Modifier | Effect |
|---|---|
| **Concise** | Use fewer words while remaining complete. |
| **Comprehensive** | Cover the full relevant scope. |
| **Structured** | Use clear hierarchy and sections. |
| **Actionable** | Produce steps that can be carried out. |
| **Specific** | Avoid vague statements. |
| **Concrete** | Use defined details and examples. |
| **Evidence-based** | Ground conclusions in reliable support. |
| **Source-bound** | Use only supplied sources. |
| **Critical** | Examine weaknesses rather than accepting claims. |
| **Neutral** | Avoid persuasive or emotional framing. |
| **Technical** | Use precise specialist language. |
| **Beginner-friendly** | Explain terms and avoid assumed expertise. |
| **Implementation-ready** | Include enough detail to begin building. |
| **Machine-readable** | Use formats such as JSON, YAML or CSV. |
| **Human-readable** | Optimise for clarity and navigation. |
| **Deterministic** | Reduce unnecessary variation. |
| **Minimal-change** | Preserve existing material wherever possible. |
| **Adversarial** | Search actively for flaws. |
| **Chronological** | Arrange information by time. |
| **Thematic** | Arrange information by subject. |

### Example

> Produce a concise, implementation-ready specification in human-readable Markdown.

Modifiers should not contradict one another.

“Comprehensive and extremely brief” may be possible for a narrow topic. For a large one, it usually creates compressed mush.

---

# 20. Weak or Ambiguous Instructions

Some common prompt words sound useful but leave too much undecided.

## Ingest

**Ingest** usually means receive or load information. It does not explain what should happen next.

Weak:

> Ingest these files.

Stronger:

> Read and synthesise these files into a coherent working model.

---

## Process

**Process** says almost nothing about the intended transformation.

Weak:

> Process this document.

Stronger:

> Extract the requirements, classify them by function, and flag contradictions.

---

## Understand

Understanding is not directly observable.

Weak:

> Understand this system.

Stronger:

> Analyse the system and explain its components, dependencies and failure modes.

---

## Improve

Better in what sense?

Weak:

> Improve this text.

Stronger:

> Rewrite this text for clarity, remove repetition, preserve technical meaning and retain the original tone.

---

## Optimise

Optimise for what?

Weak:

> Optimise the system.

Stronger:

> Optimise the system for reliability and maintainability without increasing hardware requirements.

---

## Fix

What is broken, and how much may change?

Weak:

> Fix this code.

Stronger:

> Identify the defect, apply the smallest safe correction, and verify that existing behaviour has not regressed.

---

## Continue

Continue in which direction?

Weak:

> Continue.

Stronger:

> Continue from the existing structure, developing the next unfinished section without revising completed sections.

---

## Expand

Expansion can easily become padding.

Weak:

> Expand this section.

Stronger:

> Add one worked example, implementation detail and known limitation. Do not repeat existing explanations.

---

## Research

Research needs depth, boundaries and standards.

Weak:

> Research this topic.

Stronger:

> Research the current state of the topic using primary and authoritative sources. Compare the strongest positions and identify unresolved questions.

---

# 21. Compound Prompt Patterns

The strongest prompts usually combine several operations in a deliberate order.

## Research

> Locate authoritative sources, extract the relevant evidence, compare competing claims, synthesise the findings, and cite each substantive conclusion.

## Document review

> Review the document, identify contradictions and omissions, classify issues by severity, propose corrections, and validate the revised version.

## Integration

> Analyse the new material, compare it with the existing system, consolidate overlaps, reconcile contradictions, and integrate only the relevant changes.

## Coding

> Inspect the code, reproduce the fault, identify the root cause, implement the smallest safe fix, test affected behaviour, and report any remaining risks.

## Design

> Extract the requirements, identify constraints and dependencies, propose several approaches, evaluate the trade-offs, and develop the strongest option into an implementation-ready design.

## Writing

> Analyse the original meaning and tone, restructure weak passages, remove repetition, clarify ambiguous wording, and preserve all factual content.

## Audit

> Audit the complete system for inconsistencies, broken dependencies, stale references, missing requirements and regression risks. Correct each issue, then repeat the audit.

## Synthesis

> Read, analyse and synthesise all supplied material. Consolidate overlapping information, preserve meaningful distinctions, reconcile contradictions where evidence permits, and flag unresolved gaps.

---

# 22. Instruction Order Matters

A reliable prompt usually follows a simple progression.

## 1. Input action

What should the model inspect?

> Read, review, retrieve, inspect.

## 2. Reasoning action

What should it do with the information?

> Analyse, compare, classify, evaluate, synthesise.

## 3. Transformation action

What should it produce?

> Rewrite, consolidate, integrate, design, implement.

## 4. Constraints

What must remain unchanged or excluded?

> Preserve, limit, omit, use only.

## 5. Output form

How should the result be presented?

> Table, report, JSON, Markdown, checklist, specification.

## 6. Validation

How should the result be checked?

> Verify, test, audit, cross-check.

### Full example

> Review the supplied files. Extract all behavioural requirements, classify them by component, synthesise overlaps into unified rules, and flag contradictions. Preserve unique requirements. Output the result as a Markdown specification, then validate it against the original files.

The order helps because each stage narrows the next.

---

# 23. General-Purpose Prompt Templates

## High-precision general prompt

> Read and analyse all supplied material before producing the answer. Extract the important facts, rules, relationships and constraints. Synthesise overlapping information into a coherent whole rather than summarising each source separately. Preserve meaningful distinctions, reconcile contradictions where the evidence permits, and clearly flag unresolved gaps, assumptions or uncertainty. Organise the result according to the subject matter rather than the order of the sources. Do not invent missing information. Check the completed output against the original requirements before finalising it.

## Project integration prompt

> Review the existing project and the new material as one connected system. Identify what is genuinely new, what duplicates existing content, what conflicts with current rules, and what creates downstream dependencies. Consolidate overlaps, preserve intentional distinctions, and integrate approved changes with the smallest necessary disruption. Trace affected references, examples, schemas and linked components. Correct cascade errors and regressions, then repeat the validation pass until no unresolved internal contradictions remain.

## Compact workflow

> Read → extract → analyse → compare → synthesise → integrate → validate.

Expanded:

> Read the material, extract what matters, analyse how the parts relate, compare conflicts and overlaps, synthesise a coherent model, integrate it into the required structure, and validate the result.

## Prompt formula

> **[Action]** the **[material]** to achieve **[goal]**, using **[criteria]**. Preserve **[important constraints]**, exclude **[unwanted material]**, output as **[format]**, then **[validation step]**.

### Example

> Analyse the supplied technical notes to produce an implementation-ready specification, using reliability and maintainability as the main criteria. Preserve all verified requirements, exclude speculative features, output the result as structured Markdown, then validate every section against the source material.

---

# 24. Final Principles

The best instruction verb describes an action that can be observed in the output.

Weak:

> Understand this.

Stronger:

> Explain this.

Better:

> Analyse the system, map its dependencies, identify failure modes, and explain the result with one worked example.

A reliable prompt usually answers six questions:

- What material should be used?
- What operation should be performed?
- What must be preserved?
- What should be excluded?
- What should the output look like?
- How should the result be checked?

The point is not to decorate a prompt with impressive vocabulary.

It is to remove unnecessary guessing.

A good instruction gives the model somewhere specific to go, a reason for going there, and a way to recognise when it has arrived.
