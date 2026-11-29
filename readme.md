# inklect

_Flow_:

1. plans, readings, and other content sent to a tablet as PDFs.
2. Once a user has read and annotated them, it is processed by this tool and sends back a new version with answers to questions, edits to plans, marks to quizzes, etc.
3. Repeat.

## Motivation

I've been using my e-ink tablet for a while for math problems -- notes were always made from scratch and were mostly rough working out.

I wanted a way to enhance the use of my tablet (annotating technical plans, answering quizzes, reading latest news via e-ink, etc), with an AI agent that can read and respond to notes in a feedback loop.

When using AI tools to learn, the friction was that it only happened in a chat window, and was not portable: I had to stay at my keyboard. I envision inklect to let me take my tablet somewhere and study properly, and to make me think more critically, instead of constantly prompting an AI in a chat window with questions (just gives me more time to think basically and is in a nice form factor).

Also, building it to learn event-driven pipelines, state + idempotency (intriguied me from sicp readings), and other cool stuff that comes up. Eventually I want to build the sync process myself, rather than rely on syncthing's abstraction.

## How it works

Mac (Python Server) ⇄ synced folder ⇄ tablet

See `architecture.md`

Currently testing on a Boox 10.3 Go Gen II, using syncthing -- any tablet with some sort of sync between devices should work.
