# Talk to the ElevenLabs Docs

> Unofficial voice-native developer docs assistant for ElevenLabs. Built on ElevenAgents, grounded in ElevenLabs' real documentation. A weekend project to supplement my application for the [Growth Generalist](https://elevenlabs.io/careers) role.

**Talk to it (embedded widget):** https://farobank.github.io/elevenlabs-talk-to-docs/
**Talk to it (direct link):** https://elevenlabs.io/app/talk-to?agent_id=agent_3901ksjx78v3fx0s1jvx3xp9t7hk
**60-sec demo:** _Fill in after recording._

## The thesis

ElevenLabs' primary growth engine is developer-led — every API adopter is a potential enterprise champion. The biggest leak in that funnel isn't pricing or model quality; it's **time-to-first-successful-API-call**. Devs get stuck in the docs and churn before they ever ship a working agent.

Text-based docs-AI tools (kapa.ai, Mintlify, Inkeep) exist for the "I can't find the right page" problem. None of them are voice-native — which is a strange gap for a voice-first AI company to leave on its own docs.

This is one shot at that gap: a voice-native developer onboarding aid, on ElevenLabs' actual docs, built in a couple of evenings on ElevenAgents. The thesis it tests: *voice-assisted onboarding meaningfully cuts time-to-first-call vs. silent doc-reading.*

It's also a repeatable template — every dev-tools company ElevenLabs sells ElevenAgents to has the same activation leak, so this isn't just a self-demo, it's a vertical play.

## How it works

- **Agent:** ElevenAgents (no-code dashboard config)
- **LLM:** Claude Opus 4.7
- **RAG:** ElevenLabs' real docs (URLs listed below) auto-indexed via the Conversational AI knowledge base
- **Front-end:** the 2-line Convai widget on a static page (`index.html`), hosted on GitHub Pages
- **System prompt:** answer-from-docs-only, sub-30-second spoken answers, smallest-working-snippet for code questions — full text in [`system-prompt.md`](./system-prompt.md)

## Knowledge-base sources

- https://elevenlabs.io/docs/eleven-agents/overview
- https://elevenlabs.io/docs/eleven-api/quickstart
- https://elevenlabs.io/docs/eleven-agents/customization/knowledge-base/rag
- https://elevenlabs.io/docs/agents-platform/customization/tools
- https://elevenlabs.io/docs/eleven-agents/customization/widget
- https://elevenlabs.io/docs/eleven-agents/libraries/java-script
- https://elevenlabs.io/agents/integrations
- https://elevenlabs.io/blog/conversational-ai-2-0
- https://elevenlabs.io/blog/introducing-batch-calling-for-elevenlabs-conversational-ai

## Try it

Open the live URL above in Chrome, grant mic permission, click the widget, and ask:

- "How do I add a server-side tool to my agent?"
- "Can the agent call a webhook mid-conversation?"
- "What's the simplest way to embed this on a website?"

## What I'd build next (if this were real product work, not an application supplement)

- **Activation telemetry:** post-call webhook → log every conversation transcript + the doc pages cited → join against API-key first-call-success events to actually measure the time-to-first-call lift the thesis claims.
- **A/B harness:** half of new signups get voice + text docs, half get text-only. Compare 7-day activation rates.
- **Multilingual:** ElevenAgents auto-detects language; flip it on for the doc audience (significant non-English dev population, especially in EU + APAC).
- **MCP server companion:** so the agent can actually *call* the API on the dev's behalf during onboarding, not just describe how.

## Disclaimer

Unofficial, independent project. Not affiliated with ElevenLabs. Built by [Bill Yang](https://www.linkedin.com/in/billjyang/) as a supplement to my Growth Generalist application — because the application form explicitly asked.

## License

MIT — see [`LICENSE`](./LICENSE).
