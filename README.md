# Cramrade

An AI tutor and study planner. It builds your revision plan around your real exam dates, reminds you to study, and lets your study group quiz each other with questions made from your own notes. Every AI-written question is checked against your notes before you see it.

**Live:** https://cramrade.expo.app · *(Beta. The source code is private; this repo shows how it is built.)*

## Architecture

<img src="assets/architecture.svg" alt="Cramrade architecture: Expo app to Supabase edge functions (extract-text, make-questions, quote-check, build-schedule, calendar-feed, notch-chat tutor, ai-guard, group quiz) with PostgreSQL and row-level security, an AI router to OpenAI, Gemini and Anthropic, and Azure Speech / ElevenLabs voice" width="100%"/>

1. **Upload notes** → `extract-text` cuts them into 300-500 word chunks → `make-questions` writes questions → `quote-check` rejects any answer that is not quoted from the notes.
2. **Plan by exam date** → `build-schedule` spreads revision before each exam → `calendar-feed` publishes an `.ics` feed and sends reminder emails.
3. **Ask the tutor or quiz friends** → `notch-chat` goes through `ai-guard` (jailbreak rules + per-user AI budget) → the AI router picks a model per task. Group quizzes use race-safe timing so every player gets the same clock.

## Results

| Check | Result |
|---|---|
| Automated tests | ~700 (schedule engine, quiz timing, quote check, guards) |
| Database | 24 PostgreSQL tables, row-level security on every table |
| Red-team: multi-turn jailbreaks on the live tutor | 26 attempts, answers withheld 92% of the time |
| Root cause of the 2 leaks | 1 guard rule, fixed |

## Notes: what broke and how I fixed it

* **Two `extract-text` functions collided.** Both developers built one on the same day. I merged them: the teammate's streaming upload (file never stored, size checked as it arrives) with my chunking and failure tracking. Then I turned on branch protection so nobody merges their own PR.
* **The tutor leaked answers twice under multi-turn pressure.** Both leaks came from one guard rule. Fixing that rule fixed both, and the 26 attacks are now a regression set.
* **One model is not right for every task.** The AI router reads each task's provider and model from config, so the tutor can change models without touching question writing.

## Stack

Expo / React Native (web + iOS + Android) · Supabase (Postgres, Auth, Deno Edge Functions) · TypeScript · OpenAI, Gemini, Anthropic · Azure Speech, ElevenLabs · GitHub Actions
