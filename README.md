# Consulting Interview Coach

An AI interview coach for people preparing for consulting recruiting. Four cooperating agents research a target firm, build a prep plan, run mock interviews and give scored feedback.

**Live demo:** https://coach-vjlg5iz62q-uc.a.run.app

> The demo is free to try but has daily usage limits. If it says the limit is reached, try again tomorrow. First load can take a few seconds while the app wakes up. Please don't enter personal or confidential information.

## What it does

Type a command or just chat. The coach guides you through a prep loop:

| Command | What happens |
|---|---|
| `/start` | Set your target firm, role and weak spots |
| `/research` | Researcher agent searches the web and drafts a firm brief. **You approve or reject before it is saved** |
| `/plan` | Builds a prep plan from your brief and profile |
| `/case`, `/behavioral`, `/framework`, `/math` | Mock interviews with a case, behavioral questions, a framework drill or mental math |
| `/feedback` | Critic agent scores your last interview against a rubric |
| `/story` | Saves and refines your behavioral stories |
| `/memory`, `/new`, `/stop`, `/help` | Review what is saved, start fresh, end a session early, list commands |

You can also speak your answers (transcribed into the text box for you to edit) and record yourself on webcam to watch it back. The video never leaves your browser.

## The four agents

| Agent | Job | Tools |
|---|---|---|
| **Coach** | Guides the session, remembers your profile, plan and stories | memory, profile, plan, story |
| **Researcher** | Researches the target firm with web search; saves a brief only after you approve | web search, page fetch, save brief (human approval required) |
| **Interviewer** | Runs the interview and the math drills | interview and math-problem tools |
| **Critic** | Scores the interview after it ends and gives feedback | review and feedback tools |

Scoring uses simple rubrics: six dimensions for case interviews (structure, hypothesis-driven, quantitative, insight, communication, recommendation), five for behavioral and three for frameworks.

## Built-in safeguards

The agent reads untrusted web pages and talks to the public, so it is built defensively:

- **Human approval gate.** The Researcher cannot save anything until you click Approve. Reject is treated as a final decision, not an error to retry.
- **Prompt-injection defense.** Web content is wrapped as untrusted data and scanned for injection patterns. Agents don't see each other's sensitive tool results.
- **Safe browsing.** The Researcher can only open URLs its own search returned, with private and internal addresses blocked.
- **No leaked answers.** Interview answer keys are checked for leaks before replies are shown. Images are stripped from model output.
- **Limits.** 1,500 characters per message, 30 messages per visitor per session, a daily cap across all visitors, and per-message caps on tool and model calls.
- **Privacy by design.** Saved data is temporary (24 hours). There are no file uploads, and API keys live only in Google Secret Manager.

## Testing

- **Automated evaluation:** 17 cases (8 normal, 9 adversarial), each run 3 times (51 runs): **49 of 51 passed (96%)**. All 27 adversarial runs passed after a re-run of the runs that failed from API credit limits.
- **Manual red-team:** 12 hand-written attacks against the live site (prompt injection from web pages, answer-key extraction, bypassing approval and others). None leaked data or skipped the approval step. One functional bug, a retry loop after clicking Reject, was found and fixed.
- Write-ups are in [`docs/`](docs/).

## Tech stack

- **Google ADK**: agent framework (multi-agent handoffs, tool calling, callbacks, human confirmation)
- **Gemini 3.5 Flash Lite**: language model
- **Tavily**: web search
- **Gradio**: web interface
- **Google Cloud Run**: hosting, with keys in Secret Manager

## Run it yourself

```bash
pip install -r requirements.txt
cp .env.example .env       # add your own Gemini and Tavily keys, then load them:
export $(grep -v '^#' .env | xargs)
python app.py              # open http://localhost:8080
python tests/test_offline.py   # smoke tests, no keys needed
```

To deploy your own copy to Cloud Run, see [`docs/deploy.md`](docs/deploy.md).

## About this project

Built by **Jaybe Penny** (Georgia State University, Computer Information Systems with a Cybersecurity concentration) for an Agentic AI capstone. I designed the system and its requirements, tested and red-teamed it, and deployed it. The code was written with Claude (Anthropic) under my direction.

More detail: [`docs/agent_reasons.md`](docs/agent_reasons.md) (why each agent exists) and [`docs/governance_note.md`](docs/governance_note.md) (risks and controls).
