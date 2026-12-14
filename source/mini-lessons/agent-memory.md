---
title: "Mini Lesson: Agent Memory"
body-class: index-page
---

# Agent Memory: Make the Next Run Better

You’ll run a fictional campus help desk, inspect a failed parking lookup, and decide what information should carry forward to a fresh run. You’ll replace an outdated fact, record a past incident, and review a rule that changes how the assistant handles ambiguous questions. The guides, locations, and notices in this lab are fictional.

Allow about 45–60 minutes, plus any model download. Read and run the completed solution. The exercise is to make memory decisions and test them. No API key is needed.

## How the pieces fit

| Memory | What it holds in this lab | When it is useful |
| --- | --- | --- |
| Working | Messages in the current chat | The student clarifies a question they just asked. |
| Semantic | The current permit application location, with a notice ID and effective date | The student asks where to apply now. |
| Episodic | A past parking mix-up, with the source trace ID | The student asks what happened in that incident. |
| Procedural | A reviewed instruction for routing ambiguous parking questions | A student asks about parking and the location is unclear. |

Working memory describes how long the information lasts. The three other rows describe what information is stored. The fact, incident, and rule in this lab are all durable across runs. A saved trace is evidence for deciding what belongs in durable memory. [Giving AI Agents Memory That Learns](https://ai.engineer/talks/KGFyOtl5ktI-giving-ai-agents-memory-that-learns)

## 1. Set up

[Download agent-memory-lab.zip](../course/data/agent-memory-lab.zip)

Install Python 3.11 or later and Docker with Linux containers. Extract the ZIP and open a terminal in the folder containing `lab.py` and `compose.yaml`. The runner uses Python’s standard library. On systems that use `python3`, substitute it for `python` in the commands.

If another course lab is running on port `11435`, run `docker compose down` from that lab’s folder first. This lab is standalone. It reuses `ollama/ollama:0.12.11` and the `cse455-ollama-models` volume if they are present.

```bash
docker compose up -d --wait
docker compose exec ollama ollama pull qwen3:1.7b
docker compose exec ollama ollama list
python lab.py inspect
```

Confirm that Ollama lists `qwen3:1.7b` and that the memory view shows the starting fact `fact-permit-v1`. A first-time model download is about 1.4 GB. Compose may report that the shared volume was created by another project.

## 2. Inspect the trace

```bash
python lab.py trace
```

Find the initial question, the lookup that followed, and the student’s correction in `trace-parking-01`. What did the assistant assume? Which event shows that the assumption was wrong? Write down one detail worth saving and one detail you would leave in the trace.

In `lab.py`, read `run_turn()` to see what the live trace captures. A small set of desk rules recognizes the fictional parking scenarios. Ollama classifies other requests, such as the tutoring question. The runner prints where the intent came from, the action it took, and the loaded record IDs. It appends the evidence to `state/runs.jsonl`.

## 3. Update a fact

```bash
python lab.py ask --memory semantic "Where do I apply for a campus-lot permit?"
```

Record the location and cited notice. Open `data/desk.json` and compare the dates and wording of the two permit notices. Decide which notice should answer a question about the current process.

```bash
python lab.py update-fact
python lab.py inspect
python lab.py ask --memory semantic "Where do I apply for a campus-lot permit?"
```

The old notice should now be marked `superseded`. The fresh run should load `fact-permit-v2` and direct students to the portal. Check the loaded ID and the cited source. The older fact remains in the memory file so you can explain why the answer changed.

## 4. Save and recall an incident

Write a one-sentence account of the failed lookup and what the student clarified. Pass your sentence to `remember-episode`. For example:

```bash
python lab.py remember-episode "The assistant looked up city-street parking first, then the student clarified they needed a university-owned lot."
python lab.py ask --memory episodic "What happened in the previous parking incident?"
python lab.py ask --memory episodic "Who handles permits for marked public streets near campus?"
```

The first answer should cite `episode-parking-01` and its original trace. In the second run, the historical memory is still available, but the explicit request should use the city lookup. Compare the action and citation. A past example can explain what happened in that case without deciding what today’s student means.

## 5. Review a rule and test its effect

Draft a procedure for the failure you observed. Say when to ask about the parking area and how to handle an explicit location. Pair your note with the action the runner should execute when it classifies the parking area as unspecified. Read the sample and check that the explanation matches the selected action.

```bash
python lab.py propose-rule "Ask whether the student means a campus lot or a city street when the parking area is unclear." --ambiguous-action clarify
python lab.py inspect
python lab.py ask --memory procedural "Where do I get a parking permit near campus?"
```

The rule should have status `draft`. Check the run’s **Loaded memory** line to see what the runner could use. Review the draft against `trace-parking-01`. Is the scope clear? Does the chosen action fit that scope? Approve the rule using the ID printed by `propose-rule`.

```bash
python lab.py approve-rule rule-001
python lab.py ask --memory procedural "Where do I get a parking permit near campus?"
python lab.py evaluate
```

Look for `rule-001` in the fresh run’s loaded IDs and **Applied rule** line. In a new workspace, `rule-001` is the first draft. If you wrote another draft, use its printed ID.

The evaluation compares fresh runs with and without the approved rule on two ambiguous questions, two explicit locations, and an unrelated tutoring request. The simulated help desk’s old default is to use the city lookup for unspecified parking. Record the actual actions from both runs. If an action differs from the expected result, check the model’s intent classification and whether the runner applied the rule.

## 6. See what expires with the conversation

```bash
python lab.py chat --memory procedural
```

Enter these messages one at a time:

1. `Where do I get a parking permit near campus?`
2. `The first one.`
3. `quit`

Check that the second turn uses the campus lookup. The earlier chat gives “the first one” its meaning. Try the same reply on its own, then repeat the ambiguous question in a fresh run:

```bash
python lab.py ask --memory procedural "The first one."
python lab.py ask --memory procedural "Where do I get a parking permit near campus?"
```

Both fresh runs should show zero prior chat messages and load the approved rule. The reply on its own has no earlier options to refer to. The full parking question should ask for the location again. Compare these results with the durable semantic, episodic, and procedural records.

## What to submit

1. The trace ID and the event that revealed the routing mistake.
2. One row for each of the four memory categories above. Include the record ID where applicable, when the information should load, and what you observed.
3. Your approved rule and the baseline versus approved-rule evaluation table. Explain one improvement, regression, or remaining failure. Cite the relevant trace evidence.

## Troubleshooting and cleanup

- If the model is unavailable, check `docker compose ps` and `docker compose exec ollama ollama list`. Run the setup commands again if needed.
- If you want to start the exercise again, use `python lab.py --state-dir practice-state inspect` and put `--state-dir practice-state` before every subsequent subcommand. This gives your new exercise its own memory and trace files.
- To stop Ollama, run `docker compose down` from this folder. This releases the port and retains the model.

### Optional extension

Copy the approved procedure into a local `SKILL.md` and try it in a skills-capable host. Compare how that host loads the instruction with how the Python runner loads a procedural record. [Agent Skills specification](https://agentskills.io/specification)
