# WRITEUP

**What was built.** A free AI assistant for residential real-estate agents, running inside Claude Projects with no install and no cost beyond Claude. Five jobs (listing copy · buyer-fit matching · pricing bands · showing notes · services lookup) against four populated markets (Jerusalem · Novato · Khao Lak · Lisbon). Plain markdown files in folders — no code, no API keys, no separate runtime.

**The design decision worth surfacing.** Five jobs, hard scope boundary. The README is explicit about what the assistant will not do: cold outreach, client emails, market predictions. Generic LLM output gets bounded into discrete agent workflows; local context is populated once via the region case-study pattern, then reused. The scope refusal is what makes the assistant trustworthy in a domain where confident generic guesses cost real money — discipline over breadth.

**What's next.** The README mentions v2.x and v3 without specific feature roadmap. The architecture is flagged as transferable to commercial real estate if a contributor forks and rebuilds the framework files. Community contribution surface is region case studies (`CONTRIBUTING.md` documents the path). A paid hosted-wizard tier is under consideration (Option C selected by operator 2026-05-12; implementation deferred).
