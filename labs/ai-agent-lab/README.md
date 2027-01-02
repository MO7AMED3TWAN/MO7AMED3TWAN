# AI Agent Lab

**Design brief · Experiment 01**

A customer says “Move my appointment to Thursday.” The booking service saves the change, but the response times out. What should the agent do next?

I want to compare a fixed workflow with a tool-calling agent using a fake calendar and a clock I can control. Both get the same tools and the same failure scenarios.

## The first four tests

| Scenario | Expected behavior |
| --- | --- |
| Two appointments match | Ask which one before changing anything. |
| The slot disappears after confirmation | Offer available alternatives and wait for a new choice. |
| The update succeeds but the response is lost | Read the booking back before retrying. Never create a duplicate. |
| The user only asks about availability | Return open slots without writing to the calendar. |

## How I'll score a run

I'll compare the calendar before and after each conversation, then inspect the tool calls. A confident reply with the wrong calendar state counts as a failure. For successful runs I'll compare latency, model cost and unnecessary calls.

The first release will include the mock service, replayable conversations and a trace of one failure from each approach. No real calendars or credentials are needed for the planned tests.

[When should a chatbot become an AI agent?](https://www.3twan.com/blog/agentic-ai/)
