# Quote Desk

An agent-ready quoting platform built for local service trades (Supabase Select 2026 Hackathon — *"Build something agents want"*).

Quote Desk exposes a structured MCP endpoint so AI agents (such as Claude) can submit photo-backed job packets to service businesses, receive firm condition-aware quotes (or trigger owner voice-to-rule pricing clarification), rank options, and confirm bookings with Stripe.

## Architecture

- **MCP & Backend (`supabase/`):** Supabase Postgres with Row-Level Security (RLS), Auth (OAuth server), Storage, Realtime, and Deno Edge Functions (`mcp`, `quote-engine`, `speech-to-rules`, `answer-question`, `confirm-booking`) powered by the Claude API.
- **Web App (`web/`):** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, and shadcn/ui for the business owner dashboard and live quote board.
- **Design Docs (`docs/`):** Solution design (`docs/quote-desk-solution-design.md`) and data contract (`docs/contract.md`).
