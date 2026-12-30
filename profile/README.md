# FootBridge
### Governance for Agentic Organizations

**Who sets the rules for AI agents, and how can we tell whether they followed them?**

FootBridge builds tools for people who delegate work to AI agents. We start with the people responsible for the outcome. They need to know which rules applied, when an agent stopped and what evidence supports its account of the work.

## Paperclip ECL

Our first project brings human-approved rules and evidence-based reviews to a team of agents in Paperclip. The Community Beta is in preparation for dedicated test environments.

| What people decide | What the system checks |
| --- | --- |
| Which actions are forbidden | Whether proposed work conflicts with a rule |
| When a person needs to intervene | Whether the task can proceed or must wait |
| What counts as a good outcome | Which observations support the criteria people approved |

Imagine one agent says it delivered a message. The sender can prove the system stored it. A separate record shows whether the recipient obtained access. Neither event tells us whether the recipient understood it.

We call the cumulative company score **AI Karma**. A score summarizes evidence against approved criteria. A high score can never override a prohibition.

## Where this work is headed

We are exploring how companies, decentralized autonomous organizations (DAOs) and Non-Human Companies (NHCs) can apply these principles. The first implementation covers enrolled Codex agents on a dedicated Paperclip installation. Broader coverage across enterprise systems is a research and development goal.

[Kolja Sahm](https://github.com/kolja-kappeln) · Research and project lead
