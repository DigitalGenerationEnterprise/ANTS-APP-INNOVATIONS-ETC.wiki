Welcome to the ANTS-APP-INNOVATIONS-ETC wiki!
This one is specifically designed to sit after CHRISTOPHER-FRESH-KUBUNTU.sh.

It audits OpenClaw again, creates the council, gives the agents persistent project context, enables agent-to-agent/session visibility where supported, adds browser control, model/provider fallback routing, mission decomposition, QA loops, and a bounded continuous-improvement loop. OpenClaw's current docs explicitly support cross-agent sessions, sessions_send, sessions_history, sessions_spawn, and configurable tools.agentToAgent/session visibility.

It also uses OpenClaw's current managed browser capabilities rather than inventing a fake browser layer: the browser can navigate, snapshot, screenshot, click and type, and OpenClaw supports isolated managed profiles plus configured Chrome profiles.

Download

CHRISTOPHER-OPENCLAW-COUNCIL.sh

README

What this creates
                    CHRISTOPHER
                         │
                    DIRECTOR
                         │
             ┌───────────┼───────────┐
             ▼           ▼           ▼
        STRATEGIST    RESEARCHER   OPERATOR
             │           │           │
             └───────────┼───────────┘
                         ▼
                      BUILDER
                         │
                         ▼
                         QA
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
           SYSTEMS     MEDIA      SOCIAL
              │          │          │
              └──────────┼──────────┘
                         ▼
                       MEMORY

And the mission loop is:

YOUR OBJECTIVE
      ↓
CHRISTOPHER
      ↓
"WHAT ARE WE REALLY TRYING TO ACHIEVE?"
      ↓
STRATEGIST
      ↓
RESEARCH
      ↓
BREAK INTO TASKS
      ↓
DELEGATE
      ↓
EXECUTE
      ↓
VERIFY
      ↓
QA
      ↓
FAILED?
 ┌────┴─────┐
 YES         NO
 │            │
 ▼            ▼
DIAGNOSE     COMPLETE
 │
 ├─ local model
 ├─ OpenAI
 ├─ Claude
 ├─ Codex
 ├─ CLI
 ├─ browser
 ├─ alternate tool
 ├─ install missing tool
 └─ human handoff
And the browser part is real

After installation, for example:

~/AI-PC/christopher/bin/christopher-browser start
~/AI-PC/christopher/bin/christopher-browser open https://chatgpt.com/
~/AI-PC/christopher/bin/christopher-browser snapshot

So OpenClaw can operate a web page rather than merely talking about how to operate it. The current OpenClaw browser documentation specifically describes managed browser profiles and click/type automation.

I've also included a Chrome extension scaffold, but I'm deliberately not putting passwords or Gateway tokens into an extension. OpenClaw already has a proper Chrome profile/extension route, so we'll use that rather than building a fragile second authentication system.

The big one: "improve Anthony's life"

I built a bounded christopher-improve loop.

For example:

CHRISTOPHER_MAX_ROUNDS=5 \
~/AI-PC/christopher/bin/christopher-improve

Christopher can then investigate:

unfinished projects
broken software
GitHub projects
useful apps to build
articles
media
automation
infrastructure
repetitive work
AI workstation improvements
new opportunities

But it doesn't blindly publish, message people, spend money, delete things, change credentials or expose services. That's the right boundary for an agent that is otherwise intended to be extremely proactive.

First thing I'd do after the fresh Kubuntu install

Run the first installer:

./CHRISTOPHER-FRESH-KUBUNTU.sh

Reboot/resume until the machine passes its checks.

Then:

./CHRISTOPHER-OPENCLAW-COUNCIL.sh

Then:

~/AI-PC/christopher/bin/christopher-doctor

Then unleash the first test:

~/AI-PC/christopher/bin/christopher-council \
  "Inspect this computer and decide what we should do next. Ask Strategist to challenge the objective, research the best options, break the work into tasks, execute the first useful task, have QA test it, and tell Anthony what happened."

That is the moment we're looking for: Christopher, Builder, Strategist and QA actually having a conversation and doing work instead of you being the bloody telephone exchange. 😄

The current OpenClaw architecture is particularly suitable for this because its session system can list/search/read/send across visible sessions and spawn sub-agents, while the browser gives the agents an actual computer-use surface.