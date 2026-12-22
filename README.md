# KrishiVani — Voice for Bharat

A 10-day voice agent workshop project exploring a Hindi-oriented agricultural information assistant. KrishiVani demonstrates realtime conversational audio, domain-data tool integration, memory, agent handoff, outbound call experiments and human escalation. The final integrated prototype lives in [day10](./day10/README.md).

## Engineering highlights

- LiveKit for realtime audio and agent orchestration; Deepgram Nova-3 speech recognition, Gemini generation, and Murf Falcon text-to-speech.
- Domain functions for weather and market-rate lookup, persistent SQLite memory and human escalation.
- Next.js dashboard/frontend, browser session UI, call analytics and a specialist handoff demonstration.
- The daily directories are workshop iterations rather than one shared production environment.

## Progress and repository map

| Iteration | Focus | Directory |
| --- | --- | --- |
| Day 1 | Basic voice session | [day1](./day1) |
| Day 2 | Persona, boundaries and safety | [day2](./day2) |
| Day 3 | Frontend customization | [day3](./day3) |
| Day 4 | Memory and function tools | [day4](./day4) |
| Day 5 | Domain-data integrations | [day5](./day5) |
| Day 6 | Outbound call prototype | [day6](./day6) |
| Day 7 | Escalation workflow | [day7](./day7) |
| Final integration | Analytics and specialist-agent handoff, as documented in the final build | [day10](./day10) |

## Local quick start

See [day10/README.md](./day10/README.md) for the detailed prerequisites and setup.

```bash
cd day10/backend
pip install -e .
python src/server.py
# In a separate terminal:
python src/agent.py dev
# In another terminal, from day10/frontend:
npm install
npm run dev
```

Configure the appropriate LiveKit, Deepgram, Google, Murf and backend environment settings locally. Never place real API credentials, caller details, call logs, or persistent user-memory files in a public repository.

## Responsible use

This is an experimental workshop demonstration, not a deployed advisory service or a verified source of agricultural advice. Provider data can be stale, incomplete or simulated. Human review is necessary for consequential crop-management decisions. Use test phone endpoints and synthetic caller profiles; do not place unattended calls or send escalations without appropriate consent.
