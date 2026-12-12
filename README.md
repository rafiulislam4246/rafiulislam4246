# Rafiul Islam

AI engineer. Conversational AI, voice agents, and production workflow automation.
Dhaka, Bangladesh. I work full US business hours as routine, not as an exception.

I build voice and chat agents that verify who is calling, complete the action against a system of record, and refuse to guess when the answer is not in the source material. I work from the model layer up: I have trained my own speech models, and I have shipped the orchestration, the backend and the compliance rules on top of them.

## Two assistants you can talk to right now

Both are test environments with sample data. They answer out loud in your browser. Nothing is dialled and no number is called.

Home services: https://keystone-hvac-demo.vercel.app

Real estate: https://realty-enhanced-demo.vercel.app

On the real estate one, ask for the lowest price the seller would take. It gives you the list price and hands you to a person. Ask whether a neighborhood suits a certain kind of family. It declines and returns to the property facts. Those two boundaries are written into the rules, not left to the model.

Same engine, two industries. A new vertical is a config file, not a fork.

## Speech, measured stage by stage

| Stage | Measured median |
| --- | --- |
| Ear, STT on CTranslate2 and faster-whisper | 259 ms |
| Mouth, IndicF5 at 12 denoising steps | 544 ms |
| Mouth, VITS fine-tuned onto one speaker | 44 to 74 ms |
| Brain, self-hosted 27B model over a private VPN | 195 to 448 ms |
| First sound, ear to first audible syllable | 1,012 to 1,864 ms |
| Cached greeting | 2 ms, against 717 ms synthesised fresh |

## The platform underneath

Most voice agents are an orchestration layer over speech models built by somebody else. I built the model layer too. The reason was commercial, not academic: per-minute vendor pricing made the margin permanently thin, and a three concurrent call cap put a ceiling on revenue no rate card could lift.

Three services and a console, one virtualenv, no containers. Python, faster-whisper, CTranslate2, IndicF5, VITS and Coqui, a self-hosted 27B model over a private VPN, LiveKit, Convex, Next.js.

I benchmarked the incumbent vendor from call recordings produced by that vendor: 34 turns, caller and agent on separate channels. Median 2,235 ms and 2,515 ms, with not one turn under 1,500 ms. That is a measurement of a competitor, not a marketing claim about myself.

Status, stated exactly: deployed to production and it has handled real calls. There is no paying client on it yet. The platform repositories are private. The public proof of the speech work is https://github.com/rafiul-byte/bangla-tts-train and I am happy to screen share the running system.

## What is actually in these repositories

125 n8n workflows and about 1,900 nodes across nine public repositories, readable end to end. Node counts are in each repository description. No screenshots.

## How I build

One boundary per external system, so the mock and the production system are interchangeable. Idempotent writes. Timeout budgets derived from declared upstream timings. Fault injection across normal, slow, failing and silent states. Quiet hours resolved from the area code of the recipient, not the server clock. Identity policy in a table the compliance team can edit, not in code they have to file a ticket to change.

No API keys in workflows or code. Client-owned accounts. Append-only audit trails.

## Stack

Python, TypeScript, Next.js, Node.js, Convex, Supabase, Qdrant, Docker.
faster-whisper, CTranslate2, IndicF5, VITS and Coqui, LiveKit.
Retell AI, Vapi, Twilio, GoHighLevel, HubSpot, Close, Follow Up Boss.
n8n at scale, 200+ production workflows across client work.

## Reach me

Portfolio and case studies: https://rafiul-dev.vercel.app

Email: mdrafiulislam4246@gmail.com
