# Kyle Simons

AI engineer and software developer in Calgary, Alberta. I build software for people who work in the field, from the first measurement on a phone to the last invoice in the office.

At MAG Solar, I built **HeatReach** and **Heatsink** from scratch. One problem I keep coming back to is how to let someone correct a model without making them redo the work. For example, a lighting installer can measure one section of a roofline and use it to calibrate the rest of a photo.

## Selected projects

| Project | What you can try |
| --- | --- |
| [Agent Harness Workshop](https://github.com/kksimons/agent-harness-workshop) | Build an agent in TypeScript across 28 modules, from a single tool call to permission checks, evaluation and recovery. |
| [Fizzy MCP](https://github.com/kksimons/fizzy-mcp) | Connect an AI assistant to boards, cards, comments and tags through the Model Context Protocol. |
| [Bit](https://github.com/kksimons/bit) | Talk to a desktop companion that transcribes speech locally and answers out loud with a yes or no. |
| [DesignRun](https://github.com/kksimons/designrun-lab) | Test system design decisions in 120 scenarios and replay the same events to compare trade-offs. |
| [BeatSpike Audio](https://github.com/kksimons/beatspike-audio) | Follow a synthetic click track through a Swift signal processing pipeline and see how it finds the beat. |
| [React Practice](https://github.com/kksimons/react-practice) | Debug stale state, race conditions and form handling in a local JSX editor with 25 exercises. |

## From a photo to a job

A simplified view of the design workflow I built for field teams. The production code and customer data stay private.

```mermaid
flowchart LR
    A[Site photo] --> B[Estimate rooflines and depth]
    B --> C[Rep checks measurements]
    C --> D[Preview and quote]
    D --> E[Customer signs]
    E --> F[Create installation job]
    C -->|Correct one length| B
```

I work primarily in Python, Rust and TypeScript, with PostgreSQL, React Native and Google Cloud.

[Portfolio](https://kylesimons.ca) · [LinkedIn](https://www.linkedin.com/in/kylejsimons)
