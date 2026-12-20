<div align="center">

# Eval-Gated Agent

**An evaluation harness that gates an LLM agent's output: seven checks (five deterministic, two LLM judges) exposed as a tool and driving a ReAct revision loop, demonstrated on trip planning**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-validation-E92063?logo=pydantic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1-412991?logo=openai&logoColor=white)
![Pattern](https://img.shields.io/badge/pattern-ReAct%20%2B%20LLM--as--judge-555555)

</div>

An LLM can write an itinerary that reads well and still breaks the rules: it goes over budget, schedules an outdoor event in a thunderstorm, invents an event that isn't on the calendar, or ignores what the traveler asked for. This project builds the evaluation layer first and makes the agent answer to it: a planner drafts a plan, a harness of seven checks scores it, and a ReAct agent calls the harness as a tool and fixes what failed. Trip planning is the demo application, chosen because its rules are easy to state and easy to break.

## At a glance
| | |
|---|---|
| **Problem** | Make an LLM's travel plan trustworthy: within budget, grounded in real events, safe for the weather, and faithful to the traveler's feedback. |
| **Approach** | A chain-of-thought planner drafts a Pydantic-validated plan. Seven checks evaluate it: five deterministic code checks and two LLM judges. A ReAct revision agent calls the checks as a tool and revises until they pass. |
| **Result** | The first plan failed 1 of 7 checks. The agent diagnosed it, pulled the missing day's events, recomputed the cost and submitted a plan that passed 7 of 7 at 125 of a 130 budget. |
| **Stack** | Python, Pydantic, OpenAI models (GPT-4.1, GPT-4.1-mini, GPT-4.1-nano), Jupyter |

## How it works
```mermaid
flowchart LR
    A["Traveler details,<br/>weather, events"] --> B["Planner<br/>chain of thought"]
    B --> C["Seven checks<br/>5 code, 2 LLM judges"]
    C -->|"failures as feedback"| D["ReAct revision agent<br/>4 tools"]
    D -->|"run_evals_tool"| C
    D -->|"all checks pass"| E["final_answer_tool"]
```
1. **Plan.** The itinerary agent reasons step by step from the traveler's budget, interests and dates, the forecast and the city's event calendar. Its output must validate against a `TravelPlan` model.
2. **Evaluate.** Five checks are plain code: the dates match, the total cost is computed correctly, the cost is within budget, every activity matches a real event on that day, and the plan covers the traveler's interests. Two are LLM judges: one decides whether each activity is compatible with the forecast weather, and one checks that the traveler's feedback was applied.
3. **Revise.** A ReAct agent with four tools (look up activities by date, a calculator, run the evaluations, submit the final answer) works through the failures. It has at most 15 steps, and its prompt tells it to submit only right after an evaluation run passes.

## Design decisions
- **Code where the rule is exact, a judge where it needs judgment.** Budget math and "does this event exist" are deterministic, so they're code. "Is a rooftop concert safe in a thunderstorm" and "did the plan reflect the feedback" need reading comprehension, so they're LLM judges.
- **Evaluation as a tool.** The agent calls `run_evals_tool` itself and reads the structured failures, so it fixes specific problems instead of rewriting the whole plan.
- **Right-sized judges.** The weather judge runs on GPT-4.1-nano, the feedback judge on GPT-4.1, and the planner and agent on GPT-4.1-mini, each matched to how hard its task is.
- **Grounding check.** Every activity must match a record in the event calendar, which catches invented events.
- **Typed outputs.** Plans and tool calls are validated with Pydantic before anything acts on them.

## Results
| Stage | Activities per day | Total cost (budget 130) | Checks passed |
|---|---|---|---|
| First plan, from the planner | 2 / 3 / 1 | 110 | 6 of 7: the feedback check failed because the last day had one activity |
| Revised plan, from the agent | 2 / 3 / 2 | 125 | 7 of 7 |

The agent took five steps: run the evaluations (failed), look up the last day's activities, compute the new cost (110 + 15 = 125), run the evaluations again (passed), then submit. The last day had a thunderstorm forecast, so it picked an outdoor event that moves indoors in case of rain, and the weather judge cleared it.

## Limits
- One end-to-end run, so this shows the loop working rather than a measured success rate.
- The two LLM judges haven't been checked against human labels.
- The "finish only after a pass" rule lives in the prompt, not in code.

## What I'd do next
- Label about 30 plans by hand and measure how often each judge agrees, with Cohen's kappa.
- Run the loop across many traveler profiles and report how often it converges, and in how many steps.
- Enforce the finish rule in code as well as in the prompt.

## Files
| File | What it is |
|---|---|
| `eval_gated_agent.ipynb` | Prompts, evaluations, tools and both agents, with outputs |
| `project_lib.py` | Helper library for the project |

Originally a Udacity course project (Agentic AI Nanodegree, February 2026); Udacity provided the base notebook and mock data. I wrote this README in collaboration with Claude.

---
<sub>Built by <b>Shane Lester</b>. <a href="https://www.linkedin.com/in/shane-l">LinkedIn</a> · <a href="https://github.com/Shane-Lester100">GitHub</a></sub>
